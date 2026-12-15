# OpenCode

| 源仓库 | [anomalyco/opencode](https://github.com/anomalyco/opencode) |
|---|---|
| 协议 | MIT |
| 主语言 | TypeScript |
| 笔记基准 | commit `4e97712e1c`（2026-12-16） |

OpenCode 是一个开源的 AI 编码 agent（agent 指能自己连续做事的 AI 助手：读代码、改文件、执行命令、反复检查，而不是一问一答）。它用 TypeScript 写成，运行在 Bun（一个比 Node.js 更快的 JavaScript 运行环境）上，代码在一个 monorepo（单仓库多包，一个仓库里管着36个相对独立的小包）里，仓库处于 2.1 系列。你可以把它理解成 Cursor、Claude Code 的同类，但有两点不同：第一，它不绑定任何模型厂商，OpenAI、Anthropic、DeepSeek、本地模型都能接；第二，整个项目 MIT 协议开源，核心逻辑全部可读。

这份笔记按问题组织，不按 OpenCode 的开发时间线：每个问题讲清它现在是怎么解的、为什么这么解、代价是什么。项目演进过程放在文末修订记录里。2026 年 10 月，开发已久的 v2 分支整体合入 dev 主干（约 1.9 万条提交、近 8000 个文件），仓库进入 2.0 系列，下文提到文件路径时以 v2 合流后的现状为准。笔记起于 dev 分支 commit `17b7678`（2026-09-21），跟进到 commit `4e97712e1c`（2026-12-16）。

## 它要解决什么问题

AI 写代码这件事，难点从来不只是"模型够不够聪明"，还有一圈工程问题：

- **模型锁定**。今天最强的模型和明年最强的模型往往不是同一家。agent 如果绑死一家，用户就被绑死了。OpenCode 把"接模型"做成标准接口，模型可以随时换。
- **安全**。AI 要帮你改文件、执行命令，就意味着它有能力删你的数据、执行危险操作。谁来决定"这件事 AI 能不能做"？OpenCode 的答案是一张明确的权限规则表（见"权限与策略"一节），而不是让模型自己判断。
- **生态**。编辑器、语言服务、外部工具，每个领域都有成熟标准。OpenCode 不重造这些轮子，而是把标准接进来：编辑器对接走 ACP（Agent Client Protocol，编辑器接 agent 的开放协议）协议，代码理解走 LSP（Language Server Protocol，语言服务器协议）协议，外部工具走 MCP（Model Context Protocol，模型接外部工具的协议）协议。
- **多端一致**。同一个核心，要有终端界面、桌面应用、网页版，还要能给第三方程序当后端。OpenCode 的做法是把核心逻辑放进一个本地 HTTP 服务，所有界面都是这个服务的客户端。

剩下的部分（上下文太长怎么办、配置怎么合并、事件怎么广播）都是围绕这四个问题的，后面的章节逐个展开。

**仓库里多了一个用 Rust 写的客户端。** `packages/cli-rs` 基于 OpenTUI 的 Rust crate 实现命令行与全屏终端界面，二进制叫 `opencode-native`，目前还不随发布出货。定位写得很清楚：它只是客户端，走 HTTP 连 TypeScript 服务端，共享会话、后台服务与 `cli.json`。服务端从哪里来按四级解析——`--server <url>`；`--standalone` 或配置里 `disabled: true` 时启动一个私有的 `<opencode> serve --stdio --port 0`，它的标准输入就是租约，客户端退出它就退出；

否则在状态目录的注册里找第一个就绪且兼容的服务，都不行才启动后台服务（`packages/cli-rs/docs/architecture.md`）。crate 分层与 TypeScript 侧的单向依赖同构：`util` → `api-types` → `api` → `local` → `service` → `store` → `plugin-abi` → `ui` → `plugin`，再上面是 `tui`、`mini`（位于终端滚动区里的形态）、`acp`、`drive`（驱动无头 TUI 的模拟端点）与 `cli`。命令树照 TypeScript CLI 逐项对照：静态表加一份移植 Effect CLI 的解析器，两份测试分别对照导出的命令树与帮助/用法错误的逐字节输出；

`serve`、`uninstall`、`plugin` 直接带着参数转发给 TypeScript 的 `opencode`（`crates/service/src/delegate.rs`）。事件流订阅 `/api/event`，第一帧必须是 `server.connected`，静默流被替换、断线重连，事件按小批到达并合并相邻增量，队列有界——满了就重连、在下一个 `server.connected` 上重新同步。客户端本地文件与 TypeScript 客户端逐字节兼容：`cli.json` 的注释与排版必须保住，为此移植了 `jsonc-parser` 用到的那部分（`crates/local/src/jsonc.rs`）。自己的 store 把服务端状态复制一份：`Data` 是一把锁包着的 `State` 的廉价句柄，锁从不跨 `.await` 持有，请求运行在 store 自己的 tokio 运行时上；

每次改动在 `Changes` 里记下碰过什么，flush 拿到修订号、保留最近 256 份，视图按自己看到的修订号取增量（`crates/store/src/changes.rs`），多少视图各自观察都不必共享全量状态。插件运行在它自己的 Bun 进程里；脚本插件（一个带 `plugin.toml` 与 `init.ts` 的目录）则跑在客户端自己的进程里、用受限的 JavaScript，运行时从 Luau 换成了 psychoscript（commit id: d04e56），随后换到上游 psychoscript 的 0.6.0 发布版（`packages/cli-rs/Cargo.toml:70-72` 固定到该发布的 rev，绑定层重写约 885 行，commit id: b0cffa4d4c），契约在 `plugin-abi` 与 `docs/plugin-abi.md`；闲置的脚本宿主结束即释放，裁剪计算移出 UI 线程（commit id: 2236c32108）。服务停止时拿满整个关停期限才被终止，客户端一侧在 SIGKILL 前同样等待期限（commit id: dbb00e9990、7d6970a9b4）；配置重载失败保留上一次的好配置（commit id: fa4cc805f9）；subagent 选择器与子会话标识统一收拢，composer 模块净减约 1400 行（commit id: 0e91052a80）。`parity/` 目录用单元快照逐格对照 TypeScript 客户端的渲染，故意不同的地方单独立文件记录。

Rust 界面还接了一条终端侧的恢复约定：OSC 7577（终端控制序列的一种，OSC 即 Operating System Command）让应用把"重新打开这个界面"的命令报告给终端（commit id: 11fbe9a501，`packages/cli-rs/crates/tui/src/features/program_resume.rs`）——终端重启后照着报告的命令把 TUI 找回来。报告只在用户自己退出（`app.exit`）时清除：信号终止或终端失联都保留，终端下次还能恢复（`program_resume.rs:1-2` 的注释）。三类场景故意不报告：`--server` 模式的恢复命令带不了服务器密码；`--prompt` 会被再发一遍；`--auto` 的授权每次都要用户给。报告所用的签署令牌（`OSC7577_TOKEN`，终端发给面板的密钥）在进程启动时就从环境变量里取走（commit id: bb0f6390ab，`packages/cli-rs/crates/cli/src/env.rs:17-28`）：这个客户端启动的一切——服务、委派命令、编辑器、插件、上传给服务器的会话环境——都拿不到它。

Rust 界面还接了另一条终端协议：OSC 7501，把程序状态发布给终端本身（commit id: 146d0b6a64，`packages/cli-rs/crates/tui/src/features/attention/program_status.rs`）。发布的内容是一份根摘要加若干会话记录——每个在干活或等输入的会话一条（working、blocked:permission、blocked:question、idle 各一种状态，外加未读结果），支持的终端能把它显示在标签页标题或状态栏上：哪个会话在等你批准、哪个还没看结果，切出终端也看得见。范围随后收紧（commit id: 5bb9373121）：只有本终端访问过的会话才进上报——一个终端实例不该替它没展示过的会话喊"有事"。TypeScript 的 Mini 界面随后接上同一协议（commit id: af5f9cdf74，`packages/tui/src/mini/footer.ts`）：权限等待、表单输入、运行中、排队提示都映射成状态记录，退出时先发清除。

四个实验特性随后毕业为默认行为（commit id: 34cdb5fcac）：安静界面、滑动抽屉、新模型选择器与 automations，实验开关对话框随之删除。automations 的终端对话框列当前项目全部定时任务——调度表达式、上次运行、下次运行三列，打开单条可见其动作与最近输出，支持暂停、恢复、立即运行与删除（`packages/cli-rs/crates/tui/src/dialogs/automations/mod.rs:1`）；"create"入口请 agent 创建定时任务。终端的内存与渲染做了一次系统性的减负（约 25 条提交）：存储层引入有界历史窗口——每个会话的转录窗口最多保留若干页，加载新页时在另一端整页丢弃，头部读取与旧页读取共享窗口光标不再复制已加载历史（`packages/cli-rs/crates/store/src/messages.rs:21`、`:1656`，commit id: cbfcec112f）；渲染层工具输出不再每行更新就整段复制、挂载的语法树用完即释放、仅挂载视口附近的行、屏幕无变化的批次不产帧、媒体图按绘制尺寸解码（commit id: 9d84b39a5f、fe454c3f57、2e3da43ead、150db50785、23ec23f877）；进程层 glibc 不再持有已释放内存、会话导出格式化挪到任务线程（commit id: 87b75a22e1、4079161e0a）。升级也换了来源：`upgrade` 从 opencode 自己的发布渠道更新二进制（commit id: ca7f3ac919）。机器通信同步提速（commit id: d390594935）：home 与机器 worker 之间的传输协议把字节字段改为原生 base64 编解码，官方注释给出的量级是比逐字符循环快约 25 倍（`packages/core/src/machine/wire.ts:8`），大块文件传输受益明显；机器 shell 工具把一来一回的读取合并到 worker 侧执行、减少往返。

## 仓库怎么分工

仓库根目录的 `packages/` 下有 31 个包，按职责可以分成四组：

| 分组 | 包 | 干什么 |
|---|---|---|
| 四层骨架 | `schema`、`core`、`protocol`、`server` | 公开数据形状与持久事件、运行时与持久化（会话、工具、权限、MCP、插件、文件系统、终端都在这）、HTTP API 定义、HTTP 服务 |
| 界面 | `tui`、`desktop`、`ui`、`nav-menus`、`latex`、`merman`、`theme` | 终端界面、桌面应用（Rune 壳，内含浏览器与办公两个 sidecar 引擎）、共享组件与主题 |
| 模型与能力 | `ai`、`ai-rs`、`codemode`、`plugin`、`plugin-browser`、`plugins` | 模型调用适配（含 Rust 侧的同构库 `ai-rs`）、代码执行模式、插件体系与官方插件包 |
| 接入与周边 | `cli`、`cli-rs`、`client`、`sdk`、`identity`、`data`、`locale`、`process-daemon`、`simulation`、`script`、`httpapi-codegen`、`http-recorder`、`effect-drizzle-sqlite`、`util` 等 | 命令行入口（TypeScript 与 Rust 两条）、生成的客户端库、身份、代码生成与开发工具；网站与云服务在 `services/` 下（`site`、`update`、`data`、`files`） |

桌面应用在 2026-12-13 换了一次底盘（commit id: e541d7aa7b）：anomalyco/opencode-rune 仓库（4,943 条提交、保留全部贡献者署名）整体导入 `packages/desktop`，嵌套的 `.github/` 工作流移除、对 rune 仓库的 issue 引用改写为 `anomalyco/opencode-rune#NNNN` 而上游 opencode 的引用保持原样；随后的清理提交把旧的 Electron/SolidJS 桌面栈（`packages/{app,gui-plugins,session-ui,patchmark,lab}` 与 `nix/{desktop,electron}`）删掉（commit id: 29e0256eb0），`opencode serve` 直接挂 Rune 的 `apps/web`（按需磁盘解析、ETag、严格 CSP），配对入口从 cookie 改为免 cookie 的 302 重定向到 `/#pair=<code>`，硬编码的 EAP 登录默认值移除；cli-rs 侧的 `opencode-ui` crate 同步改名 `opencode-tui-ui`（commit id: 7766dad7c7）。桌面应用的两个 sidecar 引擎（browser-engine、office-engine，作为独立二进制随桌面应用安装）改经 opencode.ai/update 的模块化发布流程分发（commit id: b89c7e1348）：GitHub Actions 构建引擎产物、macOS bundle 与 Windows 归档各自签名、发布前做产物校验与引擎运行时验证；这套流程随后补上了撤销机制（commit id: 21d8933091）——引擎 feed 可以标记某个引擎版本作废，桌面端解析引擎来源时检查该标记，被撤销的版本不再安装或使用。

HTTP API 的规模有一份专门的审计文档可作参照：一次清点共 139 个端点（点对点的接口条目），分十组覆盖配置、凭据、会话生命周期、执行、权限、文件系统、终端、事件等。

值得单独说的是 TUI（终端图形界面，用字符在命令行里画出窗口、菜单、输入框）的实现：`packages/tui` 依赖 `@opentui/solid` 和 `solid-js`，也就是用 SolidJS（一个类似 React 的界面框架）来写终端界面。写法和网页开发一样是声明式的，只是渲染目标从浏览器换成了终端。

### 单向依赖

项目的 `AGENTS.md`（给 AI 和贡献者看的仓库说明书）里有一条硬规定，现在的原文意思是：

> 运行时依赖方向从 Schema 指向 Core 和 Protocol，再从 Core 和 Protocol 指向 Server。Client 的运行时代码可以依赖 Schema 和 Protocol，但绝不能依赖 Core 或 Server；`sdk` 包把 Client、Core、Server 组合起来。

翻译成大白话。把这四个包想成一家餐厅：**Schema** 是菜单上的菜品规格（纯数据定义，说清"一条会话长什么样、一条消息有哪些字段"，不含任何行为）；**Core** 是后厨（真正干活的地方，agent 循环、工具执行都在这里）；**Protocol** 是点菜的话术规范（约定怎么传递信息）；**Server** 是前厅（把后厨的能力通过 HTTP 服务暴露出去）。**Client** 是来吃饭的客人（各个界面和第三方程序）。依赖方向画出来是这样：

```mermaid
flowchart LR
    CORE["Core：后厨<br/>agent 循环、工具执行"] --> SCHEMA["Schema：菜品规格<br/>纯数据定义"]
    PROTO["Protocol：话术规范<br/>信息怎么传"] --> SCHEMA
    SERVER["Server：前厅<br/>HTTP 服务"] --> CORE
    SERVER --> PROTO
    CLIENT["Client：客人<br/>各界面与第三方程序"] --> PROTO
    CLIENT --> SCHEMA
    CLIENT -.->|"绝不能依赖"| CORE
```

规定说的是：客人只能照着话术规范和菜单点菜，不能冲进后厨自己动手。这样有两个好处：后厨怎么改造升级（重构、换实现），客人完全不受影响；客人再多、再杂，也弄不坏内部结构。这条规定在 v2 合流中改过一次方向：旧版是"Schema → Core → Protocol → Server"一条线，话术规范建在 Server 之上；现在 Protocol 和 Core 平级，各自只依赖 Schema，再共同被 Server 依赖——放到餐厅比方里，话术规范不再依赖后厨的做法，只对着菜单规格写。这意味着对外接口契约与内部实现从此可以各自演进，改后厨不必动话术；把"接口稳定"直接写进依赖图，比口头承诺可靠。这种"分层 + 单向依赖"是大型项目防止腐化的基本手段，OpenCode 用明文规定加代码评审把它落实了。AI 包的对外出口同样按这条纪律收敛——一个泛型的 Responses API 统一导出（`packages/ai/src/apis.ts:16`、`:33`），调用方不再各自拼 Responses 方言；core 停止从 `@opencode/ai/internal/protocols` 取内部协议，公共入口改用对外导出（commit id: adb0f3c6a9、4f173ac315）；一批提交同时斩断包内新长出来的导入环（ai 服务、tool/messages、codemode 等六处，commit id: c8e0a5b689 起）——环一旦成形，包就再也拆不开了。

### Effect 在这一层的位置

代码里到处是 `Effect.gen(function* () { ... yield* something ... })`。Effect 是一个 TypeScript 库，把异步操作、错误处理、依赖注入都变成可以组合的"效果描述"：程序先写出"要做什么"的清单，再由运行器统一执行。第一次读会不习惯，有个简单的读法：把 `yield*` 当成 `await`，把 `Effect.gen` 当成一个大的 `async` 函数，语义八九不离十。OpenCode 用它换来了几样东西：错误必须被显式处理（漏处理编译器会提醒）、重试和超时是可组合的积木（后文的重试代码会看到）、服务之间的依赖关系由 Layer（层的声明）统一管理，每个文件末尾的 `node = LayerNode.make({...deps: [...]})` 就是在声明"我这个服务需要谁"。

### 服务实例：一个进程管多个项目

代码里到处能看到 `InstanceState.make(...)` 和 `ctx.directory`，这是一个值得单独解释的概念：OpenCode 的核心服务（配置、agent 列表、LSP 客户端、权限状态等）不是全局唯一一份，而是按"实例"（instance，即一个工作目录）各存一份状态。同一个进程可以同时服务多个项目目录，每个目录有自己的配置合并结果、自己的 agent、自己的语言服务器进程，切换目录拿的是另一套实例状态，互不串味。这也解释了为什么事件发布要附带目录信息：订阅方靠它区分"这件事发生在哪个项目"。

实例不是永驻的。一个项目位置（location，即一个被打开的工作目录）在没有会话活动时会被卸载——它的配置、agent、语言服务器进程等服务全部释放，下次用到再加载。空闲多久卸载由 `experimental.location_idle_timeout` 控制（`packages/core/src/location-activity.ts`，（commit id: d898c0））：接受 `"2 hours"` 这类时长写法，默认60分钟，设为 `false` 永不卸载，项目配置可以覆盖全局值。什么算"活动"有一份明确的清单：正在运行的会话和后台任务（background job）算活动（commit id: 89d996），开着的 PTY（伪终端）WebSocket（双向长连接协议）与客户端 MCP WebSocket 也算（commit id: 1908fc，`packages/core/src/location-lifecycle.ts`、`location-activity.ts`）。位置因此保持加载，任务不会中途被卸载，界面还连着终端的位置也不会被卸载；位置因其他原因关停（重载、VCS 初始化、调试驱逐）时，这些 socket 以 1012（服务重启）关闭码收尾，客户端立刻重连到顶替的新位置（`packages/server/src/handlers/pty-socket.ts:35-47`）。一个进程开过的项目越多，不回收就越像内存泄漏；按活动回收是"一个进程管多个项目"必须配套的另一半。

可移植性上还有个小细节：数据库模块通过 import 映射表（`#sqlite`，`packages/core/package.json:35-40`）区分运行环境——workerd、Bun、Node 三个条件各指一个实现，都没匹配到默认走 Node。Bun 与 Node 两路用的都是 Effect 官方的 SQLite 客户端（`@effect/sql-sqlite-bun` / `@effect/sql-sqlite-node`，套 `Layer.orDie`，`packages/core/src/database/sqlite.bun.ts:10-13`、`sqlite.node.ts:10-13`），workerd 一路仍是自写实现；同一套代码在三种运行时都能运行。

### 分支与协作约定

默认分支是 `dev` 而不是 `main`，日常开发都在 `dev` 上，发布走稳定分支。提交信息要求 conventional commits 格式（`type(scope): summary`，比如 `fix(tui): simplify thinking toggle styling`）。`AGENTS.md` 还规定了相当细的代码风格：能写在一个函数里就不拆、不预先抽只调用一次的辅助函数、尽量不用 `try/catch` 和 `any`、优先用 `Bun.file()` 这类原生 API、不给导入起别名、不用星号导入。这份文件本身就是"AI 时代工程规范"的一个样本：把团队约定写成文档，人和 AI 都照着执行。

## 主轴：自己不发电，做电网

```mermaid
flowchart TD
    subgraph CLIENT["客户端（都连同一个服务）"]
        T["终端界面"]
        D["桌面应用"]
        W["网页控制台"]
        S["SDK / 第三方集成"]
    end
    T --> API["本地 HTTP 服务<br/>会话、工具、权限、事件都在这里"]
    D --> API
    W --> API
    S --> API
    API --> ENV1["本机环境"]
    API --> ENV2["已配对机器<br/>经加密链路到达"]
    API --> STORE["SQLite 与会话存储"]
    PLUG["插件"] -.->|"与界面同一接入面"| API
```

OpenCode 自己不发电，它做电网。发电厂（模型服务商、第三方能力）五花八门，但只要按插座标准接入，就能用。这条主轴体现为四个方向的标准接口：

- **接模型**走 Vercel AI SDK 的适配器体系（核心只直接依赖 3 个 `@ai-sdk/*` 包——provider、provider-utils、openai-compatible——各家接入由内置提供方表与自研客户端承接，见"模型接入"）；
- **编辑器对接**走 ACP 协议（见"标准协议"）；
- **代码理解**走 LSP 协议（见"标准协议"）；
- **外部工具**走 MCP 协议，扩展行为走 PluginModule 插件接口（见"插件系统"）。

单向依赖规定是这个主轴的架构化：接口契约（Protocol、Schema）与内部实现（Core）平级解耦，"接口稳定"写进依赖图。本地 HTTP 服务是总插座：所有界面、第三方程序、插件都站在同一个接入面上，能力对等。核心自己保留的只有两样必须自己做的决定：权限规则表（安全决策不交给模型）和会话运行时（收件箱、持久事件）。

代价也要说清：Effect 的抽象对新手门槛不低，代码里 `Layer`、`yield*`、`Schema` 叠在一起，贡献者要先过一道学习关；36 个包的 monorepo 对小贡献者也不友好，改一个界面问题可能要在四个包里理解一遍依赖。这是"大而全的开放平台"路线必然的成本，OpenCode 用详尽的 `AGENTS.md` 和自动生成代码来对冲，但门槛仍然存在。

## Agent 循环

### 一次请求的完整路径

先给一张路线图，后面各节都在这条路径上。用户在界面输入一句话之后：

1. 界面（TUI、桌面、编辑器）把请求发给本地 HTTP 服务（编辑器也可以走 ACP 协议）；
2. 服务里的 SessionPrompt（`session/prompt.ts`，一千六百多行，会话的总指挥）接单：`prompt`（普通提问）、`shell`（直接执行命令）、`command`（执行自定义斜杠命令模板）、`cancel`（打断）各有入口；
3. 它把系统提示词、历史消息、当前 agent 的工具清单组装好，交给 SessionProcessor 调用模型，底层走 Vercel AI SDK 和对应的 provider 适配器；
4. 模型回复说"我要调某个工具"时，请求回到工具注册表，先过权限检查，再执行，再截断输出，结果追加进消息列表，然后再次请求模型；
5. 这个"模型与工具来回"的循环持续到模型给出最终回答；期间 token 计数累计，接近上限就触发压缩。

理解这条链，很多问题就能对号入座：权限在第 4 步执行前检查，压缩在第 5 步计数超限时介入，重试发生在第 3 步的模型请求失败之后。v2 合流后入口加了收件箱准入（输入先过收件箱，见下节），核心循环的思路没变，相关代码位于 `packages/core/src/session/`。把收件箱准入也接上，完整路径是：

```mermaid
flowchart TD
    U["用户在界面输入"] --> PUB["收件箱挂号 session.inbox.enqueued<br/>持久事实，此时模型还看不见；同一 ID 重试幂等"]
    PUB --> DEL["投递 session.inbox.delivered：可见消息原子插入会话历史<br/>steer 在下一个安全步边界；queue 等空闲边界"]
    DEL --> SP["SessionPrompt 接单<br/>prompt / shell / command / cancel 各有入口"]
    SP --> ASM["组装：系统提示词 + 历史消息 + 工具清单<br/>指令按内容寻址存储、事件只发增量"]
    ASM --> TRY["物理尝试：向模型发请求（Vercel AI SDK + provider 适配器）"]
    TRY --> Q{"回复要调工具？"}
    Q -->|"是"| PERM["权限检查（evaluate：最后一条匹配的规则生效）"]
    PERM --> EX["执行工具，输出截断（完整原文另存供模型回读）"]
    EX --> APP["结果追加进消息列表<br/>工具调用在副作用开始前先持久化"]
    APP --> TRY
    Q -->|"否"| FIN["最终回答，回合结束"]
    TRY -.->|"请求失败 / 继续状态被拒 / 流不完整 / 溢出"| RETRY["同一步内再试一次（不重新准入输入）"]
    RETRY --> TRY
    CAP["token 计数接近上限"] -.->|"触发压缩"| ASM
```

### v2 会话契约：收件箱、执行声明与指令增量

v2 合流带来一套成文的会话契约（`specs/v2/session.md`，开篇说明它是"难以从单个源码文件还原的行为的权威描述"）。四个新概念值得端到端讲清。

**收件箱准入：先挂号，再看病。** v2 里 `Session.prompt(...)` 不再把用户输入直接送进执行，而是先发布一条持久的收件箱事实（`session.inbox.enqueued`），在数据库里投影成一行收件箱条目；此时这条输入**模型还看不见**。真正"投递"（`session.inbox.delivered`）时才原子地把可见消息插进会话历史。就像医院先挂号再叫号：挂号了不代表马上就诊，但号不会丢。为什么要绕这一道？因为"用户说了什么"是要永久保留的事实，而"模型正在处理什么"是随时可能被打断的现场；把两件事拆开，输入在任何时刻都不会因为程序崩溃而丢。收件箱条目带 ID，拿同一个 ID 重试是幂等的（第一次准入算数，重发的载荷被忽略），跨会话或跨类型复用 ID 直接报错。投递分两种模式：`steer`（插话，默认）在下一个"安全步边界"按顺序投递；`queue`（排队）等会话空闲的边界才投递，空闲时插话仍然优先。手动压缩和会话搬移也走同一条收件箱，做成"控制条目"，并且控制条目是投递边界——排在它后面的插话不许越过它先走。一次输入从进门到被模型看见，走的是这条路：

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 会话运行时
    participant DB as 数据库
    participant M as 模型
    U->>S: 输入一句话
    S->>DB: 发布 session.inbox.enqueued（挂号，模型还看不见）
    Note over DB: 同一 ID 重试幂等；跨会话复用 ID 直接报错
    S->>DB: session.inbox.delivered（投递，原子插入会话历史）
    Note over S: steer 在下一个安全步边界投递<br/>queue 等会话空闲；控制条目是投递边界
    S->>DB: 写执行声明（"我正在处理它"）
    S->>M: 组装请求，开始步循环
    Note over S,M: 正常结束、失败、用户打断：注销声明
```

**执行声明：崩溃后知道谁没干完。** 执行是进程本地的，按会话 ID 键控。一段忙碌期开始时先写一条"执行声明"（write-ahead claim，先写一张"我正在处理它"的凭证再干活）：正常结束、失败、用户打断都会注销声明，而进程崩溃会让声明留下来。下次启动时，恢复程序看到未注销的声明，就把对应的顶层会话从持久历史里恢复起来（恢复尝试有次数上限）。规格把边界说得毫不含糊：恢复不保证外部效果恰好发生一次（被打断的工具调用可能已经生效过），启动时会先把上一进程遗留的"还在执行中"的工具调用投影结算为失败，绝不重放说不清的副作用；明确的唤醒不等于崩溃恢复，恢复只由声明驱动。崩溃与恢复的完整过程是：

```mermaid
flowchart TD
    RUN["忙碌期开始：写执行声明（先写凭证再干活）"] --> WORK["执行步循环"]
    WORK --> OK{"怎么结束？"}
    OK -->|"正常完成 / 失败 / 用户打断"| UNREG["注销声明，一切如常"]
    OK -->|"进程崩溃"| LEFT["声明留在库里，没人注销"]
    LEFT --> RESTART["进程重启，恢复程序扫表"]
    RESTART --> RESTORE["未注销的声明 → 顶层会话从持久历史恢复<br/>恢复尝试有次数上限"]
    RESTORE --> SETTLE["上一进程遗留的'执行中'工具调用<br/>结算为失败，绝不重放说不清的副作用"]
```

声明的另一头是后台任务：后台 shell、subagent、图片生成这类活儿同样要跨进程接续，恢复标记记录在专用的 `job` 表里（迁移 `20261030054400_job`，（commit id: 664c8f）），重启后的接续读取也走这张表。这张表对外可见：一个实验性的 job 列表端点从表里列出每个后台任务的状态、起止时间与恢复方式（recovery 字段描述重启后怎么接续，shell 类任务带着自己的会话 ID），外部客户端由此能看见"有哪些跨进程任务仍在运行"（`packages/core/src/job/list.ts`、`packages/server/src/handlers/job.ts`，（commit id: bde737），PR 60698）。同一主题上还有一处恢复成本的优化：重启后要判定"哪些工具调用还没等到结果"时直接查库，只取可能带有流式或运行中工具调用的未完成助手消息——按 `time.completed` 为空筛选、从最近一次压缩点起读（`packages/core/src/session/history.ts:342-368`，（commit id: 5c4983），PR 61421）。停机时被打断的通知也有归宿：合成消息机制记下没有送出的通知，下次启动补送（commit id: f161d1ec7d）。

**一步可能有多次物理尝试；指令是值增量。** 每一步（Step，一次"模型与工具的往返"）大多数时候就是一次对模型的物理请求，但通用重试、继续状态被拒、不完整的流续传、溢出触发的压缩，都可以在不重新准入输入的情况下再试一次；工具调用在副作用开始前先持久化，工具调用 ID 只在一步内唯一，所以持久事件还要带上它所属的助手消息 ID。指令（发给模型的那些"提示词素材"：内置说明、发现的技能指引、引用、MCP 指引）按内容寻址存储——正文以哈希为键只存一份，事件里只发"哪些键变了"的增量；每次模型请求前并发读一遍所有指令源、原子提交一个增量；压缩结束开启新的指令世代（epoch，一个版本区间，跨压缩推进），分叉的会话拿父会话最新值当基线。规格专门强调"没有指令注册表"：指令不是一份固定名单，而是值加增量的流。增量里甚至容得下纯重排（commit id: 3960eb）：同一组指令源、内容都没变、只有顺序变了时，渲染器可以不产出新文本（`packages/core/src/instructions/index.ts:110-113`），提交事件照发、只是增量不带正文（`session/instruction-state.ts:44-60`），界面不必插一条系统消息——没有这层处理时，纯重排会让整个回合以缺陷失败。agent 自身的说明文字也成了指令源（commit id: 30ef86）：每个 agent 的指令按 `core/agent` 键进入指令增量，切换 agent 时同一键更新，渲染按"上一个 agent 的停用文本 + 新 agent 的启用文本"出一条变更（`packages/core/src/instructions/agent.ts:19`）；Plan 模式的指引从内置插件的专用逻辑改写成一份 agent 指令（`packages/core/src/plugin/plan.ts`），同一套增量机制服务所有模式。

指令状态在 fork 与 revert（撤销编辑、回到某条消息重跑的产品功能）时也有了精确的取值点（commit id: 78d1c75d43、405dcf2d6d）。指令状态按版本记：一条 baseline 加增量哈希，随消息序号推进；此前 fork 和 revert 恢复的是"最新"值。现在 fork 时投影器按复制点取父会话在那个序号上的指令状态播种子会话（`packages/core/src/session/projector.ts:345`）——fork 出的首条提示词与父会话逐字节一致，能复用父会话的提示词缓存，边界之前的状态已被压缩掉时才回退到最新值；revert 提交后只折叠边界之后幸存的更新通知，保住 baseline 与缓存（`packages/core/src/session/instruction-state.ts:150`），边界切掉了版本起点或幸存通知无法重建时整个清空、下一步重开 baseline。客户端侧的切分也改按边界在已加载列表中的位置，因为排队的提示词保留准入时的 ID，ID 顺序与转录顺序不一致。上下文占用的透视也随之有了实验端点（commit id: e1ab2c8e97）：把"某一步实际发给模型的完整提示词"从存储里重建出来——系统提示、工具定义、指令 baseline、每条消息的每个部件，按来源分桶并逐部件估算 token——诊断"上下文被什么吃掉了"，尤其是媒体与工具结果的膨胀。

**回合结束不一定是终点：`/goal` 的目标循环。** 斜杠命令 `/goal <目标>` 给会话立一个目标。它解决的问题是：模型答完一轮就停，多步任务常常差最后一口气——用户要么盯着屏幕反复说"继续"，要么任务悄悄烂尾。目标循环的做法是会话空闲后由一套评审机制决定要不要接着干（commit id: 8de032，实现在 `packages/core/src/plugin/goal.ts`，以内部插件身份注册）。评审提示词先把身份划清：明确要求模型"停止扮演助手、只当评审、不许调用任何工具"，只拿对话里已有的证据——工具结果、命令输出、文件内容——核对目标是否达成，"助手自称做完了"不算证据；目标文本包在 `<untrusted_objective>` 标签里当数据看待，里面若藏着"该怎么评判"的指令一律忽略。评审回一行 JSON 判决：`done`（达成）、`continue`（附下一步）、`blocked`（需要用户介入，比如缺决定、缺凭据、缺手工步骤）、`paused`（用户要求停）、`wait`（后台工作没汇报完）。判 `continue` 就注入续跑提示接着干，外面有三道上限防失控：最多50轮、连续3轮没有任何工具调用算停滞、等后台工作最多30分钟就暂停（`goal.ts:16-19`）。几个状态细节都朝着"不悄悄失控"设计：目标状态存会话的插件存储，分叉或子会话不继承；状态里记着一个进程启动 ID，上一个进程立的目标重启后回到 paused，不会自己悄悄续跑（`goal.ts:22-23`）；循环写状态前先重读一遍，期间用户敲的 `/goal pause`、`clear` 或新目标赢过循环自己的写入（`goal.ts:61`）；评审请求太大可以压缩一次再评，第二轮还溢出就暂停。

**会话有了自己的工作目录。** 目录存在会话元数据的隐藏键 `$opencode_experimental_cwd` 里，读取时从公开元数据中剔除、投影更新时再写回，因此不需要数据库迁移（`packages/core/src/session/cwd.ts:20`）。设置时校验目标存在且是目录；`machines` 开关打开时，工作目录可以指向另一台已配对机器、通过 `Machines` 取到那台机器的执行环境；目标机器已被移除时构造一个所有文件操作都失败的执行环境，让后续调用就地失败，避免悄悄退回本机（`cwd.ts:140`）。子会话未指定时继承父会话（`packages/core/src/session.ts:348` 附近）。执行侧新增"当前工作目录"引用，每个步骤之前注入运行时（`packages/core/src/environment/environment.ts:73`、`:85`、`packages/core/src/session/runner/llm.ts:300` 附近）；文件访问、`read`、`shell` 与 Code Mode 的 `path` 全局都按当前工作目录解析相对路径，位于会话目录内的机器路径不再产生外部目录权限请求（`packages/core/src/file-access.ts:241` 附近）。目录自己的 `AGENTS.md`、`CLAUDE.md` 也进了指令：按发现优先级顺序尝试、单文件上限 512 KiB，已被常规发现覆盖的目录不重复加载，瞬时读取错误保留已加载内容、首次加载则视为没有，避免离线机器阻塞第一步（`packages/core/src/session/cwd-instructions.ts:18`、`:78`）。整个循环从头到尾是：

```mermaid
flowchart TD
    IDLE["回合结束，会话空闲<br/>会话挂着未完成的目标"] --> REV["评审：只当评审、不许调工具<br/>只认对话内证据（工具结果、命令输出、文件内容）<br/>不认助手自称完成；目标文本按数据处理"]
    REV --> J{"JSON 判决"}
    J -->|"done 达成"| FIN["循环结束"]
    J -->|"blocked 缺决定/凭据/手工步骤"| B1["停下等用户介入"]
    J -->|"paused 用户要求停"| B2["停下"]
    J -->|"wait 后台没汇报完"| W1["等后台工作，最多 30 分钟"]
    J -->|"continue 附下一步"| NEXT["注入续跑提示，接着干"]
    NEXT --> CAP{"三道上限：50 轮 /<br/>连续 3 轮无工具调用 / 30 分钟"}
    CAP -->|"没触顶"| IDLE
    CAP -->|"触顶"| B3["暂停，不悄悄续跑"]
    W1 -.->|"后台汇报完"| REV
```

## 会话与上下文

先说数据的形状。一次会话（session）下面是消息（message），消息下面是部件（part）：一条助手消息可能同时包含文本部件、推理部件（模型"思考"过程的文字）、若干工具调用部件；一条用户消息可能带文件附件部件。每个部件有自己的 ID 和状态，工具部件就分 pending（进行中）、completed、error 三态，还记录耗时和截断标记。压缩时"清空某个旧工具的输出"，动的就是单个工具部件的状态字段，消息骨架不动。要回看任何一个动作的来龙去脉，顺着部件查就行。归档与输入的关系也定准了（commit id: eed3c2）：归档的会话收到 prompt 或 command 不再自动解档——此前用户输入的路由会顺手把归档会话带回来，自动化、插件、subagent 的进程内 prompt 与合成输入则保持归档；现在两种路径一致，解档是显式动作，隐式的"发条消息就复活"取消。

### 内置 agent

OpenCode 里"agent"指一套带独立系统提示词和权限配置的运行身份。内置七个（`packages/opencode/src/agent/agent.ts`）：

- **build**：默认身份，按配置的权限干活，能读能写能执行命令。
- **plan**：只读模式，禁止所有编辑工具，适合先看代码、做计划。唯一例外是允许写计划文件本身（`.opencode/plans/*.md` 和全局计划目录）。
- **general**：子任务执行者，处理多步骤任务，可以并行派多个。
- **explore**：快速探索代码库的只读 subagent，只放开 grep、glob、read、webfetch 这类检索工具。
- **compaction**、**title**、**summary**：三个隐藏身份，分别负责压缩历史、生成会话标题、生成摘要，它们的权限是"全部拒绝"，也就是只能生成文本，碰不了任何工具。起标题这种小活不动用主模型的推理档位：title 没有单独配模型时，先找该提供方的 small 模型，用它最低的推理档位；没有 small 模型就用主模型本身、但取比会话所选更低的档位——`none`、`minimal` 一定是减少推理，`low` 在默认不推理的模型上反而会打开推理，所以只在它排在会话所选档位之下时才用（`packages/core/src/session/context.ts:98-109`、`:191-200`）。

用户可以在配置里定义自己的 agent，也可以用 `/agents` 命令让模型根据一句话描述自动生成一个（`agent.ts` 里的 `generate` 方法）。

### 上下文空间：永远给输出留位置

模型一次能读的内容有上限，叫上下文窗口（以 token 计，token 是模型处理文字的基本单位，大约一个汉字或半个英文单词）。对话越长越接近上限，但有个容易被忽略的细节：模型回答时还要**输出**内容，如果历史记录把窗口塞满，模型连写答案的地方都没有了。

`session/overflow.ts` 里的 `usable` 函数专门算"还能用多少"：

```
可用空间 = 上下文上限 − 预留量
```

预留量取"配置值"或"2 万 token 与该模型最大输出长度的较小者"。还有一层细节：如果模型单独标注了输入上限（`limit.input`），就用输入上限减预留量；没有标注才用总上下文减输出空间。不同模型的限制写法不一样，计算要按模型实际给的字段来，不能一套公式套所有模型。

当已用 token 数超过可用空间（`isOverflow`），就触发压缩。

给输出留位置的另一端是**请求时的输出上限**：`session/model-request.ts` 的 `outputLimit` 把一次请求的 `maxTokens` 按"窗口减去已量得的输入、再减去带估计误差的估计输入"算出剩余空间。主请求（primary）留窗口 1% 的余量（`WINDOW_HEADROOM = 0.01`）——模型服务商数出来的 token 总比客户端多几个（聊天模板、工具 schema），严格的服务商会拒绝"输入加输出超过窗口"的请求；压缩请求不留这份余量，因为它的摘要按自己的预留空间定尺寸（commit id: da702a）。输出 budget 的变化也不再把续写打断（commit id: 9b7738775e）：`max_output_tokens` 约束的是这一条响应、管理的是整条链，链中途改 budget 时，增量请求里省略这个字段就继承检查点上的值——budget 变更不再要求把整条链从检查点重发。

### 压缩：分层的减负

对话长到快撑爆上下文窗口时怎么办？把历史整个删掉会丢任务线索，原样全发又会超限。OpenCode 的答案是把"减负"拆成三级，从轻到重逐级用（`session/compaction.ts`）：

1. **修剪（prune）旧工具输出**。工具输出（比如整个文件的内容、命令的全部打印）是上下文里最占地方的部分。从最近的对话往前数，保留最近 4 万 token 的工具输出不动，更早的只留"调用记录"、清空"输出内容"，并在消息上做个标记（`time.compacted`）。`skill` 工具的输出受保护不被清理；累计能清出 2 万 token 以上才真正动手，清不出就不值得折腾。
2. **保留最近对话（tail）**。压缩时不是把全部历史都变成摘要，而是留一段最近的原文：默认保留量在 2000 到 15000 token 之间，取"可用空间的 25%"与这个区间的交集。放不下一整个回合（turn，一次用户提问到模型答完）时，还会在回合内部找一条消息边界切开，尽量填满保留额度。
3. **生成摘要**。剩下的历史被序列化成纯文本（用户消息、助手回复、推理过程、工具调用与结果各有固定格式），连同上一轮摘要一起交给 compaction agent，产出新摘要替换原文。压缩完成后，如果设置了自动续跑，系统会把被压缩打断的那条用户消息重新放回对话（图片等大附件换成占位文本），让任务接着走。

这一整套对应的配置项都在 `compaction` 命名空间下：可以关闭自动压缩、调整保留量；自动压缩的触发余量本身也能配（`compaction.buffer`），接受 `"20%"` 这类百分比写法或直接的 token 数——百分比按模型的窗口换算成 token，0% 或不小于窗口的设置在配置归一化时直接判无效（commit id: 6700dd）。压缩请求自己的尺寸也有一道上限：摘要请求的提示词最多占"输入窗口与上下文窗口里较小的那个"（`packages/core/src/session/compaction.ts:1152-1158`，（commit id: cb1e58））——目录或配置覆盖偶尔把输入上限报得比上下文窗口还大，而上下文窗口还要装下模型的回复，照抄大数请求就发不出去了。压缩由溢出触发时（服务商刚以"提示词太长"拒掉了整个对话），摘要请求的第一轮就把必须变更的历史折成文本，而不是把刚被拒的对话原样再发一遍（`compaction.ts:524-526`、`:622`，（commit id: 6597f6），PR 61015）——不折文本的缩减循环第一轮必然再被拒，白白多一轮请求；手动触发或非溢出触发的压缩不受影响。三级减负从头到尾串起来是：

```mermaid
flowchart TD
    TRIG["已用 token 超过可用空间<br/>（isOverflow）"] --> P1["第一级 修剪：保留最近 4 万 token 工具输出<br/>更早的只留调用记录、清空输出，消息打 time.compacted 标记<br/>skill 工具输出受保护；清不出 2 万 token 就不动手"]
    P1 --> P2["第二级 保留最近对话：取可用空间 25%<br/>夹在 2000–15000 token 区间<br/>放不下整回合就在回合内找消息边界切开"]
    P2 --> P3["第三级 生成摘要：剩余历史序列化成纯文本<br/>连同上一轮摘要交给 compaction agent"]
    P3 --> CACHE["整个对话一起发给压缩模型<br/>前缀与正常请求一致，复用已建立的 prompt cache"]
    P3 --> RESUME["自动续跑：被压缩打断的用户消息放回对话<br/>图片等大附件换成占位文本"]
```

**总结整个对话，动机是保住提示词缓存**（2026-10-20，（commit id: fd6589））。提示词缓存（prompt cache，模型服务商提供的机制：请求开头那段和上次一模一样，就直接复用上次的计算结果，费用低）省钱的条件是前缀逐字节相同。做法是把**整个对话**（包括保留的尾部）一起发给压缩模型（`packages/core/src/session/compaction.ts`，`prepare(context, context.messages, budget)`），而不是只把较老的部分发去总结、尾部留在旁边。代码注释把理由说得很直白：总结请求的前缀与正常请求完全一致（`[system][S1 + "E9 E10"][E11 … E18][E19][prompt]`），前缀不变，**总结请求就能复用正常请求已经建立的那份 prompt cache**；若在尾部之前切开，缓存断点就落在摘要请求自己的路上。自动压缩的触发余量为 15%（由 10% 提高，`RESERVE_SHARE = 0.15`），且至少保留 16k token：多出来的余量用于吸收单步 token 的暴涨——真实会话里单步最多涨过约 22k token（p99）——一步跨过触发线时，整个对话仍能原样发出、照常命中缓存，而不是被迫立刻压缩把前缀打碎。摘要的输出上限按正常回合的规则算（估算 token 时留同样的安全余量），再加一道保底：余量会把接近目标的摘要压到最小输出，所以摘要至少拿到 32000 token（`SUMMARY_OUTPUT_FLOOR`）与不计余量时剩余空间两者的较小者（`packages/core/src/session/compaction.ts:139`、`:1191-1201`，（commit id: 6709f5））。

**图片裁剪的决策跨请求稳定，理由同样是缓存**（2026-10-20，（commit id: d9fe53））。上下文超限时系统会裁剪历史里的图片附件（图片是上下文里的大户），裁剪决策保持稳定——同一张图不会被这轮裁掉、下轮又放回来（`packages/core/src/session/model-request.ts`）。一旦放回来，请求前缀就变了，缓存前功尽弃。和压缩那条合起来看，opencode 把"缓存利用"从提示词组装一路贯彻到了资源裁剪：凡是会出现在请求前缀里的东西，跨请求就得长得一样。音频与视频进上下文后，压缩的尺寸估算也把它们算准了（commit id: 38432afcdf，`packages/core/src/session/compaction.ts` 的 `estimateMedia`）：按字节大小折算——视频每 token 约 500 个 base64 字符、音频约 650（口径来自 Gemini 每秒视频约花 300 token、音频约 32 token 的实测换算），视频至少按一帧图片计；未压缩的音频估算偏高，后果只是提前压缩，超窗的请求本来就发不出去。裁剪的目标既然是省字节，远程媒体就留在原地（commit id: 80ea245115，`packages/core/src/session/model-request.ts`）：URL 引用的图片不占内联字节、估算尺寸为零，按字节触发的裁剪绕开它们——只有按图片数量触发的裁剪才把它们计入删除。

**摘要可以在后台提前算，自动压缩到点直接换入（commit id: 6a5973；该能力转正为默认行为，（commit id: edd88b）——`background_compaction` 退出 flag 注册表，配置项 `precompute` 更名 `background` 且默认开）。** 自动压缩有个体验代价：到点触发时用户要干等一份摘要从零写出来。既然用量涨到 85% 时就能预见到压缩快来了，为什么不让摘要提前在后台算好？做法：上下文用量进入压缩上限之前一段固定的提前量（`PRECOMPUTE_LEAD` = 60,000 token，`packages/core/src/session/compaction.ts:158`）时，系统在后台把"最新一条响应之前的前缀"总结成一份现成摘要。提前量取固定值有个讲究：写一份摘要要 30–60 秒，期间对话中位数只增长几千 token、但二十分之一的概率遇上大文件读取同时到达会涨 25k 以上——提前多少按这个增长速度定，与窗口大小无关（`compaction.ts:153-157`）；

同时提前量不超过本轮压缩周期距离的一半，刚压缩完不会立刻又开始预计算（`compaction.ts:362`）。选那个前缀也有讲究：它正是服务端刚处理过的部分，总结请求直接读到它的缓存——但只有当最近一次响应的缓存寿命还剩至少 30 秒（`CACHE_MARGIN`，`compaction.ts:162`）时才启动，缓存快过期的总结写了也白写（`compaction.ts:386`）。自动压缩到期时不再从零等一份摘要：正在写的就等它写完，写完了直接换入，换入不了才按老办法当场总结（`compaction.ts:317-320`、`:396`）；

连续失败 2 次后到下次压缩前不再开新的（`compaction.ts:171`）——开关的配置说明里直说"没被用上的后台摘要照样花 token"，太小的对话到不了提前量区间，天然不会预计算。换入也有尺寸约束：现成摘要旁边保留的原文尾部至多占 budget 的 40%（`PRECOMPUTED_TAIL_SHARE`，`compaction.ts:169`）——尾部通常远短于这个数，上限是为大块工具输入或粘贴文本的爆发准备的；按 Claude 的分词器算，换入的上下文也压在 budget 的三分之二左右，下一轮压缩仍有空间，更长的尾部干脆从头总结。配套一处在摘要请求自己的转录组装上（commit id: ac68d6）：放不下一整份转录时，从最旧的轮次开始逐级缩短——先砍工具输出，整轮省略是最后手段；

最新的轮次只缩短、绝不省略，摘要最需要的正是最新内容（`compaction.ts:691-699`）。换入判定只核对两条——"会话开头没变"与保留尾部的尺寸，摘要就是一份纯文本，哪个模型都能接手，不核对生成摘要时用的模型与指令（只有切到服务商原生压缩的会话才走原生）（`compaction.ts:404-420`）；窗口未知的模型（天花板无限）也参与预计算——总量进入提前量区间就启动，而回合总会结束，下一个提示把现成摘要换入，不等一份从零写的（`compaction.ts:353-357`）。界面上两者分工明确：自动压缩在时间线上是一条安静的分隔线，手动压缩才流式显示摘要正在写。终端界面随后给这条线加了收起形态（commit id: bb4acaefa9）：实验旗标 `compaction_fold` 开启时，完成的压缩显示为一行、展开才看到完整摘要，长会话的转录不再被大段摘要占满。预计算和换入的完整过程：

```mermaid
flowchart TD
    A["进入压缩上限前 60k token 的固定提前量<br/>且缓存寿命还剩至少 30 秒"] --> B["后台总结'最新一条响应之前的前缀'<br/>这段正是服务端刚处理过的，总结请求直接读缓存"]
    B --> C{"自动压缩到点"}
    C -->|"后台正在写"| D["等它写完"]
    C -->|"已经写完"| E{"换得进吗？"}
    D --> E
    E -->|"能"| F["现成摘要直接换入，不再从零等"]
    E -->|"不能"| G["按老办法当场总结"]
    B -.->|"连续失败 2 次"| H["到下次压缩前不再开新的"]
```

压缩钩子交来的窗口也要认准重放它的模型（commit id: aaef390ee4，`packages/core/src/session/compaction.ts:341-347`）。压缩结果的发布带一份模型标注——窗口在哪个模型上重放；压缩 agent 自己写出的摘要按选定的压缩模型标注。钩子（`experimental.session.compacting`）替换或补充过的摘要没经压缩模型的上下文生成，标给会话自己的模型：窗口接着会话模型的缓存链重放，标注错一个，重放请求的前缀就对不上，缓存作废。

**闲置压缩补上了第四条触发路径**（commit id: fed8fefe13）。自动压缩看用量、后台压缩提前预计算，两者都只在"上下文逼近上限"时出手；真正的浪费发生在另一头——会话闲置过夜后回来继续，缓存寿命早已到期，下一个提示词要按全价重算整个前缀，而用量判定却觉得还早。idle compaction 把"闲置本身"变成压缩条件。一条 assistant 消息要成为闲置锚点，得同时满足：自动与后台压缩都开着、不是 subagent 会话、不是原生压缩、它带量测过的 prompt 用量且达到 20 万 token、`idle_compaction` 旗标开着、没有进行中的后台任务。等待窗口从缓存寿命推出：TTL 取消息上记的缓存寿命或模型元数据里的缓存寿命（默认一小时），短于 30 分钟不设窗口——保活一次就能续上的长度不值得压；窗口起点定在寿命走到九成处。到点的处理刻意避开内存状态：定时器醒来后重读会话与历史再做决定，会话已归档、换了位置、换了模型或锚点已经移动，就放弃这次压缩——攥着旧快照做的决定，做出来就是错的。恢复的时机也讲究：闲置压缩的摘要在新提示词晋级之前换入，不挡在用户输入前面。旗标的默认值反复过一次（commit id: ca85cea898、cf3dc96898），最终 dev 构建默认开、其余渠道 opt-in。与保活插件的分工随后补齐（commit id: 2cf2324aaa）：闲置压缩的窗口已覆盖缓存寿命的模型，warming 直接跳过——窗口能接住的地方不再发保活请求。压缩摘要的输出 budget 也照 Claude Code 的口径自选（commit id: 2b2dec710d）。

### 请求级重试：挑着重试

模型请求失败很常见（限流、网络抖动、服务商过载），`session/retry.ts` 有一套完整的重试策略，三个要点：

- **分清哪些错误值得重试**。代码里列了一组正则模式：429（请求太多）、5xx（服务端错误）、网络中断、超时、"容量不足"这类才重试；写错参数、认证失败这类不重试。
- **尊重服务端的指示**。如果响应带了 `Retry-After` 或 `Retry-After-Ms` 头（服务商告诉你"过多久再来"），优先按它说的等。
- **退避加抖动**。没有指示时，首次等 2 秒，每次翻倍，最多重试 5 次；再叠加 25% 的随机抖动（jitter，故意加点随机量），避免大量客户端在同一时刻一起重试，把刚缓过来的服务又压垮。

分类还要防一种张冠李戴：服务商把"每分钟 token 限流"报成 429，正文里又带着"too many tokens"这类字样（Cerebras 的实际报文就是如此），错误分类器按正文措辞把它判成了上下文溢出——溢出会触发压缩，可真正的病因是限流，压缩救不了，白白多压一次。带 429 状态码的错误不做溢出正文匹配，一律按限流走重试（commit id: 618b89）：同一个词组，在不同状态码下含义不同，分类先看状态码再看措辞。

供应商主机根本到不了的情况单独有一条调度（commit id: 20c94b）：DNS 解析失败、无路由这类错误（`ENOTFOUND`、`EAI_AGAIN`、`ENETUNREACH`、`EHOSTUNREACH`、`ENETDOWN`，`packages/core/src/model-retry.ts:43`）不占通用重试的次数，自己按 2 秒指数起步、单次间隔上限 30 秒、总窗口 1 小时重试（`:44`、`:48-49`）——网络闪断叠加流断开时，通用额度留给真正值得重试的失败；连接被拒（服务器有应答）不算不可达；超时类重试另有三次上限，防止一个永远连不上的供应商占住整条一小时窗口（`:65`）。

**发给模型的东西不是用户说的，标记得一致。** 后台任务的结果与提示词里的指令更新各有统一的标签（commit id: e51247、c98608c513）：后台结果一律是 `<background-result kind="..." id="..." state="...">` 块，覆盖 shell、subagent、codemode、image 四种来源，各系统提示里说明它属于 harness 输入、不是用户发言；提示词里的指令更新一律用 `<system-update>` 标签，含 goal reminder 与 TUI 文案。标签少一种，模型判断"这句话是谁说的"就少一次出错的机会。

**托管工具的结果跨请求原样重放。** 托管工具（provider 端执行的工具，比如 `google_search`）的结果此前在重放时被再次编码，到达模型的载荷与原始返回不一致。会话运行器的消息组装给这类结果加一个内部标记，标明"这段文本内容是编码过的 JSON"，重放时原样保留（`packages/core/src/session/runner/to-llm-message.ts:168` 的标记定义、`:297-307` 的重放路径，commit id: c542d43e5a）；标记本身在组装时移除，不随请求发出（`to-llm-message.ts` 的 `stripHostedJsonMarker`）。步数上限的最后一步同样保住了缓存（commit id: dc5307426a）：走满限额的那一步与其他各步前缀一致，提示词缓存不会在回合收尾时被丢掉。

时间线的计数与摘要从部件推导的 facts 计算（commit id: 07c250、fe8def6854）：`summarize`（`packages/session-ui/src/timeline/facts.ts:14`）从消息部件算出"做了多少事"，折叠、过滤与详细度设置都不改变这些数字；"放在哪里"——分类、是否独立成行、并入哪个组、是否默认展开——由 `place.ts` 从 facts 推导，旧时间线与新时间线共用同一套判定，只对少数条目保留差异。展示层因此只负责画，不替数据算数。

工具清单有五处值得单独说。`opencode.session.interrupt` 工具可以中断其他会话（commit id: b575c1）：递归执行"先取消任务、再中断会话、再取消一次"，遍历子会话；拒绝中断调用者自身及其祖先，避免把当前调用一起停掉（`packages/core/src/tool/plugin/session-interrupt.ts`）。这个工具的注册门槛后来拆掉了（commit id: 71ef74d3ee）：不再要求 `full_codemode` 开启，不开 Code Mode 的会话同样能中断别的会话。shell 工具描述带上实际使用的 shell 名，shell 选择变化时经总线事件触发工具重载，取代了原先会话上的三个钩子（commit id: 825986）。两个媒体工具改名为 `generate_image` 与 `generate_video`，权限规则归一化与旧配置迁移把旧名映射到新名（commit id: 7b7042，`packages/core/src/v1/config/migrate.ts` 的 `renamedTool`）。视频生成默认开启（commit id: 04a105）：`video_generate` 开关与接口层的拒绝一并删掉，改由"存在视频模型 + 配置没关 + 权限规则"决定是否注册（`packages/core/src/tool/plugin/video-generate.ts:272` 附近）。

## 记忆系统

opencode 对记忆的投入是克制的：不建记忆库、不做自动召回，给模型一个可以读写的工作区，让记忆以普通文件的形式留在使用者自己的数据目录里。

**home 目录有一个记忆工作区**（commit id: 16bbbe、55c6827566）。home 目录里建 `memory/`、`docs/`、`scripts/` 三个文件夹，作为 `LocalSource` 注入上下文并附使用说明；模型写的技能存进全局 `skills/` 目录。每次闲置卸载前最多每日一次，把过去一天该目录下的会话摘要（单条 4,000 字符、总数 20 万字符上限）作为维护提示词排入一个维护会话。边界定得很保守：首次运行只记录时间起点、不做维护，维护会话创建后立即归档，没有新对话时只推进时间戳、不创建会话。代价是维护提示词要花一次模型调用，摘要在长度上限处被截断、早期细节可能丢失。

**工作区从按项目分开改为全局共享**（commit id: 8caa51）。此前记忆目录按项目 ID 各开一份（`memory/<项目id>/`），技能也跟着项目走、只在项目 overlay 开启时存在；现在全部项目共用同一个 `memory/` 目录，只对单个项目成立的内容由模型放进 `memory/projects/` 子目录，技能统一到全局 `skills/`、跨会话自动加载——使用说明与维护提示词都改成"跨所有项目"的口径，并明确指示按内容归属分流。迁移是自动的：首次运行把旧项目 ID 目录（40 位十六进制命名的遗留目录）里的文件复制进共享目录后删除旧目录；多个位置共享同一记忆目录时，迁移与维护由按目录的信号量串行化，闲置卸载的并发位置不会互相踩踏。这次调整改变了它对"跨项目隔离"这个问题的回答：隔离从存储层的目录硬分离，变成提示词层的约定——让模型自己判断什么值得跨项目保留。

**工作区目录改名为 files**（commit id: cf9fcc）。共享工作区的根目录从 `memory/` 改名 `files/`（`packages/core/src/plugin/home-memory.ts`），记忆、docs、scripts 全部搬进去——名字背后是定位的变化：这个工作区不只存记忆，也是模型的日常文件区。日常维护会话随后补了一组存活性修复（commit id: 21afa5862f）：维护流程死锁、进度标记重试卡住、会话体积膨胀与内容截断各自有了处理；blob 哈希迁移遇到临时读错误时重试，不留半截迁移（commit id: 9966ca310a）。目录装的不只"记忆"，还有模型与使用者共同维护的文档和脚本，`files/memory/`（含 projects 子目录）只是其中记忆那一格。使用说明与维护提示词里的路径口径同步更新。

按记忆系统的标准问题看这套机制：分类靠目录约定，files 下的 memory（含 projects 子目录）、docs、scripts 各管一类；存储形式就是普通文件，使用者可以直接打开、直接修改；写入由模型在使用中完成，外加每日一次的闲置摘要整理；检索没有独立通道，工作区整体作为 LocalSource 注入上下文，模型按需读文件；生命周期只有每日摘要推进，没有过期与删除；跨项目共用一个工作区，项目边界靠 `memory/projects/` 的目录约定与提示词指引维持。它的赌注是文件的可读可改，换来的是没有语义检索、没有相关性过滤。

## 工具系统

工具（tool）是模型能调用的动作：读文件、写文件、跑命令、搜网页。v2 把工具契约写成了一份规格（`specs/v2/tools.md`）：一个工具就是 `Tool.make({...})` 造出的一个结构化值——说明、输入 schema、输出 schema、执行函数写在一起。一次工具响应可以带三个值：`output` 是过了 schema 校验的机器值，专给 Code Mode（让模型写一段代码、在代码里连续调用工具的执行方式，省得每个动作都单独请求一轮模型）用；`content` 是给模型看的文本，持久保存；`metadata` 是给界面的小份 JSON。注册按名字且带作用域：同一名字后注册的生效，一个注册被关闭就露出它的上一任，像一层层覆盖的透明片。每次调用的上下文带持久身份（会话 ID、agent、助手消息 ID、调用 ID），由会话运行器提供、注册表不猜。输出截断归注册表管：只量文本部分，超限按"头一段、省略标记、尾一段"切，完整原文放进托管存储、给模型一个有界的预览；元数据单独限量，不留给工具当绕过截断的暗道。内置工具和插件工具走同一个构造器，但权限不同：内置（和受信任的位置插件）捕获受信任的服务，主动向权限服务发起请求；规格原话是"共享工具类型不等于同等权限"。

工具参数还可以不走 JSON：恰好只有一个必填字符串参数的工具可以设 `freeform`，模型把这个参数直接写成原始文本——不受约束的 `text`，或者匹配一个 `regex` / `lark` 文法的文本（`packages/ai/README.md:105-125`，（commit id: 45713a））。为什么要多这条路？工具参数默认是 JSON，模型写 JSON 时转义、引号、换行都容易出错，写一段原始代码或命令反而更自然。OpenAI 的 Responses 与 Chat Completions 及复用它们的提供方把它作为 custom tool 发送，其他协议照发普通 JSON 工具；没有任何检查或回退——模型不接受 custom tool 就收到提供方的错误，所以只对确认支持的模型设置。

调用、工具输入事件、结果与历史始终用对象形式（README 的例子是 `{ code }`），过去的调用按当前请求里的声明方式重放，同一份历史有没有 `freeform` 都能用。这条能力同样覆盖 Code Mode 里声明的工具（commit id: 53f2d6）：模型支持 freeform 时，单个字符串参数的工具在 Code Mode 的工具清单里自动按 freeform 声明（`packages/codemode/src/codemode/tool-schema.ts`），模型写脚本调用这类工具时直接给文本、不必包一层 JSON。格式的决定权在 AI 包（commit id: 553c14）：发不发 freeform、按哪种线格式发，由模型能力在 AI 包内统一判定，各协议实现不各自猜测。首行语法也放宽（commit id: e33e87，`packages/ai/src/protocols/openai-freeform.ts`）：模型在首行之外还能给同一工具的其他参数，参数顺序不限——工具可以同时收一段自由文本和一个结构化字段。

**工具清单可以在会话中途变化**（commit id: 49b946）。`packages/ai/src/tool-updates.ts` 把工具声明变成消息流里的一份有序清单，一次请求的顶层 `tools` 不再是这一步可用的全部工具：一条系统角色的消息可以携带 `Message.tools({ add, remove })` 标记，按消息顺序生效——先删后加，同名工具原位替换（`tool-updates.ts` 的 `foldTools`）。协议按能力选两副面孔：模型的 `tools.updates` 能力与协议编码都覆盖某个变更时，标记留在消息原位发送，顶层声明和它背后的提示词缓存不动；覆盖不了时，全部标记折叠进顶层声明一次发清，代价是缓存作废重来（`tool-updates.ts:1-3` 的注释）。

### Code Mode：模型写代码，解释器执行

Code Mode 让模型写一段 JavaScript，在一段受控的运行时里连续调用工具，省得每个动作都单独请求一轮模型。执行这段代码的不是宿主的 JavaScript 引擎，而是 `packages/codemode` 自带的一套受控运行时：程序先编译成自有字节码、由自研虚拟机执行——支持哪些语法和内置对象列在 `interpreter-support.md` 里，不在清单上的就是不支持。为什么放着现成的引擎不用、要自己造一套？因为模型写的代码要受控：不能让它访问任意网络、任意文件，工具调用要逐个过权限。宿主引擎给不了这种细粒度的控制点，自研运行时才有。这话有个现成的例子：运行时里的 `fetch` 也要过权限——按 webfetch 工具的同一套规则检查 URL（`packages/core/src/codemode/fetch.ts:31`，注释写明"在 webfetch 被拒的 URL 在这里同样被拒"），被拒时把用户附的那句反馈原样作为错误信息带给程序；读本地文件的 `file:` 地址则直接报错（commit id: bdca40）。

这道检查有两处关键设定：权限规则对**请求的 URL 原样**匹配——只移除永不发送的 fragment，其余按输入原样比对，无效 URL 直接报错而不是往下走（`packages/core/src/tool/plugin/webfetch.ts:144-146`、`packages/core/src/codemode/fetch.ts:19-21`；现行为由 commit id: e803323c13 确立，取代了 commit id: 805a4b 的归一化匹配——用户按浏览器地址写的规则照原样对得上）；重定向由 fetch 自己跟随，每一跳的新 URL 都对照 webfetch 同一套 deny 规则、带 redirectedFrom 记录来路（`fetch.ts:47-53`，（commit id: b5b9bd），PR 60502）——重定向若由底层 HTTP 实现跟随，中间跳过的 URL 没过任何权限。这一层还覆盖两类入口：`opencode://` 地址的 fetch 按调用 opencode API 命令做权限检查（commit id: 70ba59，`packages/core/src/codemode/fetch.ts`）——从脚本里读自家 API 与执行 `opencode api` 命令同一套规则；请求体接受 `Bun.file()` 的文件句柄（commit id: a5232b，`fetch.ts:33` 的错误提示列出合法类型），发大文件不整体读进内存。

运行时支持**按 Node 模块名导入宿主全局**（commit id: adcfc8，PR 61151）：`import fs from "node:fs"`、`require("crypto")`、`await import("fs")` 都解析到宿主经扩展提供的全局，`node:` 前缀移除后与裸名等价，`fs/promises`、`url`、`util`、`buffer` 是别名，映射到提供它们的全局（`modules.ts:8-15`）；没有包，其他名字一律抛错。import 在程序运行前加载，默认导入绑定模块本身（Node 呈现 CommonJS 的方式）；全局若是函数对象（比如 `fs`），从它可达的每个函数都是一个入口，调用触发 extension 钩子时以路径为名（`fs.readFile`、`fs.promises.readFile`）。

代价是要自己实现 JavaScript 的运行语义，promise（异步结果的占位对象）这块有一条保证值得记：**每个 job 执行到完成**——两个 await 之间的代码、以及一个异步函数到它第一个 await 之前的函数体，在另一个 job 开始之前执行完，调度器抢占长 job 时也不例外；工具调用仍然并发（commit id: 3b593d）。这条语义由调度器的 job 队列承载——job 是"执行一个已落定 promise 的 reaction，或收养一个 thenable"的纯数据描述。

宿主引擎里这是理所当然的微任务语义，自己写运行时就得自己保证。另一处是成本：codemode 运行时跨执行复用，不为每次工具调用重建（`packages/core/src/codemode/tool.ts`，（commit id: 6ec568））；配套修正了一批内置方法的边角语义（`Uint8Array.from` 的映射函数、字节比较不做类型转换、`flatMap` 跳过空位、非整数进制截断，（commit id: db45c9））。这批修正有一个总验收：运行时用 test262（ECMAScript 官方一致性测试集）的用例检验。getter 与 setter 已实现（commit id: d3f655）；报错带真正的出错调用路径（commit id: 1626bb）；`Buffer` 的 `map`、`filter`、`slice`、`subarray` 返回 `Buffer` 而非裸 `Uint8Array`（commit id: 6fbc0a）；base64 的字母表、`omitPadding` 与 `lastChunkHandling` 选项照标准执行（commit id: 7c2fd9）；`Date` 的 `toLocale*` 方法认 locale 与 options（commit id: a21895）；`localeCompare` 认 locales 与 collator 选项（commit id: 277c9a）；补齐 `Uint8Array.BYTES_PER_ELEMENT`（commit id: 10e585）；范围内的 class 用例整组通过（commit id: ca729d）。

自己当运行时，卡住的现场也在自己手里。一段程序等不到结果、停着不动时，错误信息直接指出是哪一个 await 永远不会落定——await 表达式挂起时把自己的源码位置一并交给调度器，报错能落到具体那一行（commit id: 2ed574）。支撑它的调度骨架随引擎统一收拢：程序从源码编译成扁平的操作码，执行由调度器的 job 队列推进，宿主工作（工具调用、搜索、扩展函数的一步）以 HostCall、ExtensionRequest 这样的纯数据请求进出运行时，由驱动翻成 Effect 执行；每次调用的去向也记成数据——queued（已写入、尚未开始运行）、running、started（durable 工具的 start 已返回数据、进入 wait）或 completed。调度收拢到一处，"每个 job 执行到完成"那类语义才有唯一的执行点可守。

扩展暴露给程序的全局函数也能返回 Effect（`packages/codemode/README.md`，（commit id: a882cf））：一个全局可以返回普通值、Promise 或 Effect；Effect 只在 `extension.before` 钩子放行这次调用之后才启动，它的依赖像工具的依赖一样并入运行时环境，宿主因此能按执行提供服务——比如把发起调用的会话用 `Effect.provideService(Session, session)` 交进去，全局函数在里面先做授权检查再去取网页。钩子的次序固定：扩展的 before 钩子先于宿主调用执行（commit id: 1c49e5）。两处使用体验：`search` 可以像 Promise 一样 await 或链式调用（commit id: 711802）；程序的语法错误报出位置与提示，而不是一句笼统的解析失败（commit id: c96d20）。编译器此后接受 TypeScript 的类型注解（commit id: 1d33f702cd，`packages/codemode/src/codemode/codemode.ts` 的 `Language.make({ typescript: true })`）：类型只参与语法、运行前被擦除——模型写代码时习惯性带类型标注，此前这类程序直接编译失败。

`full_codemode` 旗标把"工具走 Code Mode"这条路线再推进一步（commit id: 774507）。它是普通的按渠道取默认旗标：`all` 通配与 `all_flags` 全局开关覆盖所有旗标，full_codemode 跟其他旗标一样按渠道取默认——dev 构建默认开启（曾属"显式指名才开启"的 opt-in-only 类别，该类别已取消，commit id: 77b322）。开启后 shell 命令也归 Code Mode 管：shell 工具按 `options: { codemode: fullCodeMode() }` 注册（`packages/core/src/tool/plugin/shell.ts`，（commit id: 73de67）），模型在 `execute` 里以 `tools.shell(...)` 调用它，顶层工具清单里不单独列出。内部插件不随配置变化重跑，旗标改了之后由 `ConfigEntryObserver` 监听配置变更、重载工具变换。同一次提交也给定时任务的 `code` 动作补了一道禁令：`shell` 在禁用工具清单里（commit id: 73de67 引入，定时任务重写后由 `packages/core/src/automation/code.ts:39-40` 承接）——无人值守批准 shell 工具，等于批准它想执行的任何命令。

Code Mode 的运行环境里有 Bun 自己的文件能力（commit id: 2f20ba）：`Bun.file`、`Bun.write`、`Bun.Glob` 以受控形态注册进运行时（`packages/core/src/codemode/bun.ts`），指引同步告知模型这些 API 的存在（commit id: 7667ec），模型写文件操作的代码时不必绕道内置工具。哪些工具放顶层、哪些收进 Code Mode，按会话的模型决定（commit id: 007afb）——Code Mode 内的常驻工具与"固定在顶层"的判定都认 `codemode` 选项的 `pinned` 标记（`packages/core/src/codemode/tool.ts` 的 `isPinned`），Code Mode 退出时的指引同步改述：`execute` 工具不可用时，受允许的工具恢复为直接工具调用。import 被拒绝时错误消息按失败的 import 种类分别命名，模型不用猜（commit id: db8730）。后台 Code Mode 脚本执行结束后的呈现与后台 shell 一致（commit id: 6fcf38）。

文件四工具 read、edit、write、patch 在旗标开启时按 `codemode: true, pinned: true` 注册（commit id: c65875、edd81e580a、e40057ab84）——既能在 `execute` 里以 `tools.read(...)` 调用，也保留在顶层清单；pinned 的含义就在这：随 Code Mode 开启的其他工具会从顶层隐藏，pinned 的留下。websearch 同样可调（commit id: cbfd30），Node 的 `path` 模块进了运行时全局（commit id: 18503e，`packages/core/src/codemode/path.ts`）。

反向的一批：grep 与 glob（commit id: bb9d4e）、webfetch（commit id: 6c5ad7）在开启时不注册——搜索与取网页各有 Code Mode 内的对应物。要隐藏哪些直接工具不按模型逐个配置（commit id: fb40f6）：glob、grep、webfetch 对开启 Code Mode 的所有模型统一隐藏；执行不了 `execute` 的 agent（比如 explore）保持全量直接工具。explore 有一个例外（`packages/core/src/plugin/agent.ts:103-104`，commit id: a45602fbdc）：`full_codemode` 开启时它也拿到 `execute`——脚本能到达的文件与网页都在这套权限策略之内，不开时保持原样；开关变化经监听热重载。慢脚本有退路（commit id: 30654d）：执行太久的 Code Mode 脚本转成后台 job 继续，服务器重启后以合成消息告知中断（`packages/core/src/codemode/job.ts`）。

转后台的门槛是前台最多等 2 分钟（commit id: a41a53，PR 64957）——超时后工具返回"已转后台"，脚本接着在后台执行。shell 的注册已定型（commit id: 301ab4）：它是 Code Mode 里唯一的 shell 工具，pinned，工具说明里注明了这一点。`execute` 的说明文字随后把并发的分寸说得更准（commit id: e3d94d7cfb）：能在一个脚本里做完的就在一个脚本里做——独立的调用用 `Promise.allSettled` 一起发起，有依赖的步骤按顺序跑；通用系统提示词里对并行的表述也补上了同样的前提（commit id: 95234dc1fb）：并行发出的工具调用同时运行，互相不能依赖。

`packages/codemode` 的引擎是一套自研字节码 VM（commit id: 72616b、a73657f3f9）。此前曾有 AST 解释器与 VM 并存的阶段——VM 以 `CodeMode.make({ engine: "vm" })` 切换、flag `codemode_vm` 门控（commit id: ffde0f、07f492b048）——收敛时 AST 解释器整体移除，VM 成为唯一引擎，engine 选项与 flag 一并删除。包的结构分两层（commit id: b9029e）：语言层——编译器、操作码、VM、调度器、快照、运行时——独立到 `src/language/` 下，Code Mode 的编排层（工具目录、扩展、工具包装）留在 `src/codemode/`。收敛方向的决定性因素是 VM 独有的能力：`program.suspend()` 把整场运行的完整状态存成字节快照、之后 resume 恢复执行，超出字节上限则挂起失败、运行照常继续（commit id: 33f94f）——解释器给不出来。为什么最终选 VM？AST 解释器逐节点求值，状态天然好取但慢；字节码 VM 把程序编译成扁平指令再执行，快，而挂起与恢复这类能力，只有在状态可以整存整取的引擎上才做得出来。

语言层的边界包括几块。宿主函数可以调回宿主，全局可以声明可构造（commit id: e92fbc）：全局函数在执行中能回调宿主能力；构造器类的全局可以声明 `constructible`，程序里用 `new` 构造（`packages/codemode/src/codemode/codemode.ts:337` 的 `Host.fn(..., { constructible, takesFunctions })`）。宿主调用的参数整理有规矩（commit id: b24d59）：参数里的函数值宿主用不上，由运行时丢弃；参数里的 promise 由运行时代为 await 再交给宿主。扩展调用之间的 `ArrayBuffer` 与类型化数组随后改为按同类型副本传递（commit id: 10a8c63e59，psychoscript 升 0.20 的 `arrayBuffers: "preserve"`）——此前二进制值只能先编码成文本再传；工具参数仍单独按 JSON 兼容检查，`Uint8Array` 一类要给工具就先编码。引用未知工具的 promise 按 promise 的方式拒绝、不抛异常，调度不被打断（commit id: 2b5ea4）。扩展的接入面细：每次运行可以从运行时已装的扩展里挑一个子集（commit id: f0def1）；扩展还能指名哪些模块加载时需要带上它的全局（commit id: 9cfff5）。内置对象方面：Node 的 `Buffer` 在运行时里（commit id: eaa607）；同步全局允许阻塞在一个 Effect 上等结果（commit id: 042bad）。

挂起有两类边界，各有对策（commit id: c33eaa）。一类是扩展函数返回的宿主函数（比如 `fetch(...).text`）怎么进快照：扩展可以声明自己的快照钩子 `snapshot: { encode, decode }`（`packages/codemode/src/codemode/extension.ts:28`），挂起时把扩展函数返回值里的宿主函数编码成纯数据存进快照（快照格式以 HostFunction 与 HostValue 两类记录承载），恢复时经 decode 重建并重新接线到程序的副本上；没有钩子的扩展，它给的宿主函数进不了快照，恢复碰到就直接报错。另一类是挂起落在运行中的工具调用上（此前只能作废重等）——工具调用按可中断性分了三类。

标记 `Tool.idempotent` 的幂等工具（`packages/codemode/src/codemode/tool.ts:141`）挂起时把运行中的调用改存为 queued，恢复后用同一个调用键（`<runId>:<callId>`，runId 可在 `program(code, bindings, { runId })` 里指定）重新执行，且不重复计入调用上限；`Tool.durable({ start, wait, cancel })` 的持久化工具（`packages/codemode/src/codemode/tool.ts:153`）走三段式——start 在键下启动工作并返回数据，挂起时工作照常进行（驱动层把它拆成 start 与 wait 两段 fiber，挂起只断开第二段、留住 start 给的数据），恢复后经 wait 用存下的数据重连等结果，cancel 只在真正中断时触发。

调度器给调用记 started 状态与 data，"是否阻塞挂起"的判定放宽为幂等、durable-started 都不算阻塞；恢复时若某个挂起的 durable 调用在新运行时里已经不再是 durable 工具，以 SnapshotError 拒绝恢复。一段"调了长任务工具再挂起"的脚本，从"必须等完"变成"可以带着现场走"。

这套标记从"工具自己声明"扩成了"core 按工具形状自动标注"。只读的 Code Mode 工具自动标 idempotent（commit id: 569a8a）；MCP 服务器按 readOnlyHint 与 idempotentHint 自述的工具同样自动获得幂等标记（`packages/core/src/tool/mcp.ts:59-64`，commit id: 99bcd6）；`agent()` 做成 durable、`llm()` 做成 idempotent（commit id: da4ff1）；shell 工具与 `execute` 本身也各自跑成 durable 工具（commit id: 0c0061、ea3f1a）。自动 durable 化有一条前提：只在 full_codemode 开启、且工具被直接调用时生效（`packages/core/src/tool.ts:323-331`，commit id: 6c2ec8），调用以 SessionEvent.Tool.Durable 事件上报（`tool.ts:341-360`）。由此带来一个新的可靠性目标——durable 工具调用要活过一次服务器重启：重启后的恢复流程把挂起的 Code Mode 运行扫一遍（`packages/core/src/session/execution/restart.ts:1088-1097` 的 resumeSuspendedSessions），按 runID 找到对应的会话部件重新接管；找不回、或同一运行重试超过十次（`restart.ts:62` 的 `DEFAULT_MAX_ATTEMPTS`），走 discardCodeModeRun 丢弃并如实回报（`restart.ts:475-519`）。保存的运行状态也只留可序列化的必要字段，避免快照随运行膨胀（commit id: f7e963、f3c24b）。

MCP 工具的调用结果也能带着交互界面了。MCP Apps 扩展（`io.modelcontextprotocol/ui`，`packages/schema/src/mcp.ts:182`）让服务器给工具附加一个 HTML 视图——表格、表单、可视化，用户直接操作结果；视图是经 `ui://` 资源提供的 `text/html;profile=mcp-app` 文档，客户端在工具卡片下方用沙箱 iframe 渲染，iframe 的内容安全策略由视图自带的 `csp` 声明，宿主经 postMessage 应答视图的 JSON-RPC（`packages/session-ui/src/tools/mcp-app.ts:224`）。视图可以回调它所属服务器的工具，权限询问按模型调用同一工具的方式走；标记为 app-only 的工具完全不对模型暴露，`ui://` 资源对模型隐藏、不占上下文（`packages/core/src/tool/mcp.ts:85`）。铺开顺序从桌面应用到侧边面板，再到 Code Mode 调用的工具也能显示（commit id: 1eac5b253d、9a82d69276、e513f4abe4）；受 `mcp_apps` 旗标控制并经实验旗标端点上报给客户端。远程 MCP 服务器的连接也默认共享了（commit id: 383873d1b2）：同一台机器上多个项目位置连同一台远程服务器时共用一条连接——远程服务器默认进池，本地 stdio 服务器默认不进池（需显式 `pool: true` 且位置在本机），使用身份的服务器永不共享（同一身份名在不同环境可能对应不同账号）；被服务器拒绝池化握手或协商为旧协议的服务器记入名单，进程生命周期内不再尝试（`packages/core/src/mcp/index.ts:909`）。

计划性交接（planned handoff）解决挂起时机的另一头。应用升级或迁移要把会话挪走时，硬挂起可能把脚本砍在半截；现在的次序是先发一条交接信号、再挂起（`packages/core/src/codemode/handoff-signal.ts` 的 begin/clear，信号 120 秒过期，commit id: b7f2a7）：挂起流程先标记交接、再把全部 PTY 挂起，整个动作限在 1.5 秒 budget 内（`codemode/tool.ts:513` 的 `SUSPEND_BUDGET`，交接端点在 `packages/server/src/handlers/persistent-pty-handoff.ts`），守护进程一侧等待 PTY 停止只给 1 秒（commit id: d1a5bd）。挂起写成快照后运行转为 saved；快照带一份指纹，指纹取应用版本（`codemode/tool.ts:332-334`），版本对不上的快照拒绝恢复并删除（`codemode/tool.ts:370-410`）。恢复路径上的边角各有明确规矩：挂起时被切断的 GET 与 HEAD 请求恢复后重发一次，其余方法不重发——POST 这类有副作用的调用重复执行不安全（commit id: 87afee）；工具的 before 钩子跨恢复只触发一次（commit id: 158101、2bd7b0）；交接打断的 durable 调用不触发 cancel，只有真正的中断才触发（commit id: bbbee0）；恢复不了的脚本把遗留的 shell 停掉（commit id: e33658），丢失或取消的运行连内层 durable 工作一起停（commit id: fac8da）；durable `agent()` 派出的 subagent 在脚本恢复后保持存活（commit id: 316394）。

快照的存放形态也随之定型（commit id: 722b2a、b1514b）：每个运行一份文件，落在全局缓存目录的 `codemode/<runID>.snapshot`——magic 标记加版本加 header 长度加 JSON header 加程序字节（`packages/core/src/codemode/snapshot-file.ts:10-18`），单份上限 64 MiB、保留 7 天、运行结束另有 1 小时宽限才可清扫；写入先写临时文件再改名、目录与文件权限分别 0700 与 0600（`:43-75`），runID 进路径前先做安全检查（`:135-144`）。一个清扫任务每小时跑一遍，保留仍被运行引用的快照、其余删除（`packages/core/src/codemode/snapshot-sweep.ts:62-79`，commit id: bcc8ce）；旧格式快照的兼容读取已整体移除（commit id: 86b6a9）。代价是快照状态与应用版本绑定，跨版本升级的运行恢复不了，只能丢弃重跑。

**实验性的有状态 REPL 让顶层绑定跨 execute 存活。** 此前每次 `execute` 都是一个全新程序，上一个脚本定义的变量对下一个不可见——多步数据处理要么挤进一个脚本，要么把中间结果绕道文件。`codemode_repl` 旗标（显式开启，依赖 full_codemode）开启后，会话内的顶层声明——变量、函数、类——跨 execute 调用存活：每次执行结束把解释器顶层状态存成快照（zstd 压缩、sha256 校验），连同引用的 blob 一起落进三张 SQLite 表（`packages/core/src/codemode/repl.ts:12` 的表导入、`:11-21` 的常量区）。内存两条上限：进程内最多保持 64 个暖会话解释器，按"解释器基线加最新根快照"估算的软上限 256 MiB（空解释器约 38 MiB 堆、每个约 600 KiB 开销）；顶层绑定闲置超过 5 个 cell 就卸载，再用时从快照重载（`repl.ts:10-17`）。codemode 包升级后构建 ID 变化，旧快照整体作废：下一步开始前会话收到一条合成的 repl-reset 消息，明确告知"早前 execute 定义的变量、函数、类在这里不存在（即使压缩摘要列了它们）——重新定义再用，重复有副作用的动作前先检查"（commit id: 8688d2f7d4、70d9ee5f7a，`repl.ts:18-20` 的通知文本）。代价与快照机制同源：状态落库带来压缩与读取开销，暖解释器的内存治理靠估算而非精确计量。

暖 REPL 随后补齐了三块。单元格可以并发（commit id: a12589a5a8）：同一会话的多个 REPL 单元格并发执行，运行时底层靠 psychoscript 0.14.3 支持并发程序（`packages/codemode/src/codemode/codemode.ts:587` 对并发执行去重合并）。闲置有期限（commit id: 5a92751ebf）：暖解释器闲置 30 分钟（subagent 会话 5 分钟，`packages/core/src/codemode/repl.ts:26-29`）就驱逐回 SQLite，项目位置拆除时同样驱逐（`repl.ts:215`），清扫定时器按最近一次使用的到期时间唤醒，不空转轮询。生命周期状态整体收紧（commit id: 5ddb4ca83c）：挂起与恢复路径上的竞态逐个封住，暖条目记下所属位置与会话种类，驱逐判定统一在这份状态上做。这套机制随后升到 psychoscript 0.16 并调整了默认可见性（commit id: b491132bcf 起）：`codemode_repl` 旗标改为本地与开发构建默认开、发布构建默认关；卸载决策交给引擎的 `session.trim()`——按"自上次裁剪以来没有单元格用过、且体量值得存 blob"的绑定组卸载（`packages/core/src/codemode/repl.ts:374`），每个会话种下独立的空 `globalThis` 真实绑定（`repl.ts:234`），超限的大绑定在赋值时立即溢出到 blob（commit id: e255d310af），解析失败的快照不再落盘（commit id: 94edf605b5）。代价是引擎卸载按"整组"绑定计算，单个热值可能拖着整组不卸。

快照与暖存的边角随后各加固一层：快照的压缩与解压移出主线程，编码大快照不再卡住会话（commit id: df5134bd55）；构建 ID 不符的快照行直接跳过，单个 blob 读不出也不再拖垮整份 REPL（commit id: 5d9ef1e806、3db2609c0a）。会话里的脚本拿到了一个真实的 `globalThis`：脚本里未声明的名字读写 `globalThis` 自身的属性，与普通 JavaScript 一致（commit id: 07a1a43eb8，`packages/codemode/src/codemode/codemode.ts:368-369`；运行时 psychoscript 当前为 0.19.0）。

工具目录的增量更新按变更内容逐项列出（commit id: 61045f）：更新消息指名来了哪些命名空间与工具、走了哪些、哪些已展示的签名变了（连同因此不再展示的），描述变了的命名空间当作新来的重新陈述——此前的形态只有两副面孔，要么重发一份完整的替换消息，要么在部分目录下报一句"哪些命名空间的数量变了"。目录仍是部分清单时，新增签名共享一条 1000 字符的固定额度（`packages/core/src/codemode/instructions.ts:25` 的 `UPDATE_BUDGET`），按"重述的命名空间数加新增组数"均分，完整目录不设额度（`:78`）；`search(...)` 的指引只在目录列不全的那一次发送，不每条更新都带。一个工具的 listing 从隐藏变为展示时模型也被告知（commit id: cb94979ab5）——"这个工具现在能看见了"同样是目录状态的变化。

`search` 背后的排序是标准算法（commit id: 59ed43）：字段加权 BM25（k1 取 1.2、b 取 0.75）再叠加"短名字优先"的偏好，取代手写的匹配打分（`packages/codemode/src/codemode/tool-runtime.ts:212`）。配套细节：目录里工具描述的截断上限为 500 字符（由 200 字符放宽，`packages/core/src/codemode/catalog.ts` 的 `DESCRIPTION_LIMIT`，（commit id: a0777f））；每次工具调用有自己的独立 ID，不共用一次 execute 的身份（commit id: 43406d）；插件改名的工具在 Code Mode 里按新名对待（commit id: e0ab9b），改名工具的结构化输出也按新名返回（commit id: 18c9da）；`search` 接受纯字符串查询（commit id: df46f6）；执行输出的日志区不会多出一条 null 结果行（commit id: d54fe2）。

语言运行时本体不在本仓库（commit id: eb2dfb）：自带语言解释器整体删除约4.7万行（解释器、prelude、bench、disasm、test262 脚本与支持文档），改为依赖 `psychoscript` 包，`codemode` 只保留工具边界与执行接线（`packages/core/src/codemode/tool.ts:130`）。语言本身的迭代与本仓库解耦，代价是调试语言问题需要跨仓库，包版本成为运行时契约的一部分。执行选项还有 `timeout` 与 `background`（commit id: a5fc5f）：`full_codemode` 下 `execute` 接受这两项，默认仍等待 2 分钟，超时后脚本不终止、转为后台 job 并立即返回 job id，完成时通过通知回报；`background: true` 则一开始就不等待。工具描述同步告诉模型"不要轮询"——长脚本不会因为等待超时把正在写的文件丢掉。

脚本对文件的变更被收集成结构化记录（commit id: 8a1501，`packages/core/src/codemode/diffs.ts:9`）：写入复用写权限请求阶段已经算好的 diff；追加只按新增文本行数计数（追加的 diff 起点是空文件）；删除没有 diff，只记状态。额度为50个文件、20万字节 patch，超出的条目只保留计数。收集器在运行中就能通知上层重新投影（commit id: e86058），脚本还在执行时时间线就能显示已经发生的文件差异，未结束时按"运行中"呈现。`agent()` 与 `llm()` 的写死运行上限也撤掉了（commit id: a73b78）：并发与总数限制（agent 并发 16、总数 100，llm 并发 32、总数 500）此前编译在 `packages/core/src/codemode/agents.ts` 的 `LIMITS` 常量里，工具说明还会把上限数值写进提示词——现在常量与信号量整体删除，用量与速率限制成了唯一的自然天花板，说明文字不再预告一个随时会变的数字。跨操作系统的机器路径在 Code Mode 里有了统一处理（commit id: 1dc0e2）：`Bun.Glob` 等文件能力的路径解析经 `EnvironmentPath` 归到目标环境的规则——路径按目标环境的操作系统解释、结果路径按目标环境格式返回，本机 `cwd` 的规则不再错套到配对机器的路径上。"强模型才把内置工具放进 Code Mode"的分支已删除（commit id: 439028）：`full_codemode` 下所有模型的内置工具统一通过 Code Mode 暴露，只保留"GPT-5 及以上用 patch、其余用 edit/write"的隐藏规则——不同模型看到的工具清单一致，代价是弱模型也必须走脚本调用。

会话工具在 Code Mode 里名为 `opencode.session.rename` 与 `opencode.session.move`（commit id: 8e5092，破坏性变更），系统提示里的调用示例同步更新；`Bun.Glob` 扫描的权限动作为 `read`、资源为扫描根目录（commit id: 4122af）——扫描文件本质是读目录，与 glob 工具的权限语义解耦。跨会话协作另有一条实验通道（`session_tools` 旗标，默认关，commit id: 676cece0a8）：`opencode.session.create` 建独立会话，可指定目录、agent、模型与首条提示词；`opencode.session.prompt` 向别的顶层会话投提示，`queue` 模式等对方当前工作结束再投。来自其他会话的提示在收件箱、压缩、生成三个钩子处注入来源说明，模型被告知"在这里正常回应，未被要求时不要回发"（`packages/core/src/tool/plugin/cross-session.ts:55`）——默认关闭的用意是防止 agent 自行扩散会话。顶层直接调用的工具与 Code Mode 内的执行在时间线上统一呈现（commit id: 2ae191）：顶层工具调用也记成 `execute` 程序的一段（`packages/core/src/session/runner/step.ts`、`packages/core/src/tool.ts`），时间线不把同一件事按两种形态画成两类条目。

固定在顶层的工具在 Code Mode 目录里显示完整描述（commit id: 4c7ef3）：pinned 工具不再只给一行摘要，模型能看到参数细节。错位的工具调用集中到一处处理（commit id: 9aaa33）：`packages/core/src/plugin/tool-input-repair.ts` 统一负责修补与拒绝，备注排在前面，会话运行器不各自处理一遍。Code Mode 的 `fetch` 支持 `opencode:///api/...`（commit id: 571619）：请求直接交给进程内路由，服务器在交给脚本之前补上 Basic 凭据，脚本看不到密码；`/api/session/current` 重写成调用方会话，并自动补上目录头。

开关是 local 与 dev 构建专用的 `opencode_api`，且需要显式打开（`packages/core/src/codemode/fetch.ts:30`、`:91`、`packages/core/src/flag/resolve.ts:54`）——脚本里调自己的接口，凭据与身份由宿主补，而不是交给模型写。websearch 在目录里标成 pinned（commit id: 13671d），模型不必先翻目录再决定。

Code Mode 侧还有几笔。`execute` 接受原始文本输入块（commit id: 82fba1）：提示词里的输入以原样文本进程序；目录里超大工具直接跳过（commit id: c88c81c）——描述放不进额度上限的就不列。worker 句柄从 `agents.start()` 挪到 `agent.start()`（commit id: 247de8），并新增带作用域的句柄与只读的封闭 worker（commit id: 1a509a）；`agent()` 派出的 subagent 不再出现在 subagent 报告与压缩里（commit id: 135270）。宿主调用的识别按形状判断，压缩构建里 Bun、fetch 与 `agent()` 不再失效（commit id: b9cc15）。决策模型的 `classify` 工具进了 Code Mode（commit id: f1e5f7bfe6，`packages/core/src/tool/plugin/classify.ts`）：一个快速分类器——给内容打标签、回答是/否、按量表打分，答案是带概率的结构化结果；工具说明写明它不能推理、不能写作，批量打标、过滤、评级这类判断交给它，含糊的判断拆成小的可检验问题在代码里组合，一次调用可问多个问题、多路输入并行。执行的边角补了一批：持着尚未读取的 fetch 响应的脚本拒绝挂起——响应体没读完就存快照，恢复后无从续读（commit id: cac1500bcd）；这条判定的依据后来换了来源（commit id: 07c2ff0182）：一个运行是否还持有 fetch 响应，从它保存的快照里读，不再靠垃圾回收观察对象存活——GC 跟踪路径整体删除，挂起判定跟着快照走，结论跨挂起与恢复保持一致；后台脚本恢复失败时空闲会话被唤醒知情（commit id: b6dd1d3f39）；子 agent 里停一个 Code Mode 作业不再死锁（commit id: 200ac119bf）；恢复的 agent() subagent 派生的后台作业等完成才关闭（commit id: c8581e7c41）；交接被拒、交接失败结算与取消作业的清理各有明确归宿（commit id: bd362dfb24）；agent script 的轮询替换为事件驱动、fetch 响应跟踪收紧、死 worker 不再被唤醒（commit id: d5294b6fd0）；CodeModeTool 的 resume 与 discard 封装收拢、交接环打破（commit id: 3809c867fe）。脚本的失败报告列出已执行过的调用，模型不必从头猜哪一步出错（commit id: b5acddd497）；参数不合 schema 时报出期望的输入形状（commit id: f1b76ab26a）；`execute` 内可以经未列入目录的 resolver 直接调用工具（commit id: ed4b467632）。

脚本的快照能不能跨版本恢复，判定依据换了（commit id: 987c5a30be）。此前的指纹取自应用版本号：升一个版本，全部进行中的快照作废、进行中的持久工作丢一遍。可快照真正的兼容边界在脚本引擎自身——psychoscript 已把程序字节固定到引擎构建，同一份字节码落在哪个引擎上运行是确定的，应用版本号与它无关。指纹改成显式的格式常量 `RUN_STATE_FORMAT`（`"run-state/1"`）：只有快照格式本身变化（常量 bump）才作废旧数据，新构建读到旧格式时取消旧运行进行中的持久工作，应用发版本身不再连累快照。中断的粒度也细化了（commit id: c2ab4bbd03）：打断整个 Code Mode 运行时，只有被打断的 `agent()` 派生通道按中断拒绝，其余通道照常——此前一次中断把全部通道一起标失败。快照写入失败不再连坐 REPL（commit id: 64d847d682）：快照是恢复手段、保存失败不该终结正在运行的会话，REPL 继续工作、丢的只是恢复能力。MCP 工具的错误在 Code Mode 里优先取结构化形态（commit id: b38527ecc1）：MCP 服务器返回的结构化错误直接给到脚本，直调用路径读不到结构化内容时退回文本错误。

### 内置工具清单与图像生成

内置的工具可以按名字对上（旧注册表 `tool/registry.ts` 的清单，v2 后由核心注册同名单）：`bash`（执行 shell 命令）、`read`、`grep`、`glob`（按文件名模式找文件）、`edit`、`write`、`apply_patch`（打补丁方式改文件）、`webfetch`（抓网页）、`websearch`、`todowrite`（记任务清单，曾被移除，2026-10-20 以实验开关恢复，（commit id: 8f7db1））、`subagent`（派发 subagent）、`skill`（调用技能）、`question`（向用户提问）等。`bash` 的超时语义值得单独记（commit id: b80a38、73abe63ac2）：超时到点时，前台命令转入后台（返回 shell ID、说明里叮嘱"它还在执行时不要另起一份副本"），后台命令则被停止（`packages/core/src/tool/plugin/shell.ts:59`）——默认动作是"交给后台"（曾经的默认是终止重来），模型不必丢弃已完成的部分输出；默认超时 2 分钟（`shell.ts:25` 的 `DEFAULT_TIMEOUT_MS`，设 0 表示不限时）。超长输出保留头尾两端（commit id: 5b287d）：字节与行数超限的 shell 输出截成"开头一半 + 省略标记 + 结尾一半"（`keepEnds`，各占上限的一半），命令开头（通常带工作目录与错误信息）和结尾（最新结果所在）都不再被中段挤出视野。整文件的写入与编辑串行化（commit id: 9290af）：`write` 走 `fileMutation.withLock`（`packages/core/src/file-write.ts`）持目标文件的变更锁——读现状、授权、提交三步在锁内完成，同一文件的编辑请求不再与整文件重写互相踩踏。

question 工具的用法也由系统提示词带着教（commit id: 89241176ad）：清单里注册了 question 工具时，提示词渲染器追加一条指令——真正需要用户决断或澄清的地方（包括回合收尾时选方向、挑方案、确认需要批准的动作）用 question 工具提问，能从代码库里查到的别问；没注册就没有这条。plan 模式的提示词同步补了同样的指引，question 工具自己的说明也放宽到"回合结束时同样适用"——指引跟着工具走，模型不必从工具描述一句话里猜使用分寸。

shell 输出的生命周期也管到了读的那一头。输出超限的命令把完整输出写进一个文件、结果里带 `fullOutputPath` 指向它（commit id: 484289a，由 outputPath 改名而来）；后台 shell 结束后输出不立刻删——已退出的 shell 保留最近 25 个、每个保留 7 天（`shell.ts:54-55` 的 `EXITED_LIMIT` 与 `RETENTION`），调用方读到结果那一刻才释放（retain/release，commit id: 272b0c、6c3f11），旧命令被逐出时已保存的输出保持可读（commit id: 83fffc）。远程执行的 shell 命令，输出文件由持有它的 worker 写在自己一侧（commit id: 03d1f51）。读取远端输出的失败也说得清了（commit id: f317ef4058）：worker 断开或重连被拒时，结果报告读取失败的原因与命令的退出状态，一个读不到输出的完成命令不再伪装成"没有输出"。Code Mode 里的 shell 去掉了超时（commit id: 3c3387），实验旗标 `codemode_shell_timeout` 又把超时带了回来：shell 工具接受 `timeout`（默认 10 分钟、上限 2 小时），到点停止命令、返回已有输出并标注超时（commit id: 271763c5fd）；普通 shell 的前台等待同样封顶 10 分钟，到点转后台（commit id: b42c3f0115），被截断的输出带明确标记（commit id: 25f1b53ee6）。

后台工作有了统一的 cancel 工具（commit id: 889fb6）：shell、Code Mode 脚本、subagent 这类后台任务都能用它停，它只取消调用方自己的工作、动不了别人的。与它成对的还有一个 wait 工具（commit id: f690ff30c6）：等一个后台任务的结果，等待上限 270,000 毫秒（约 4.5 分钟，刻意压在 5 分钟提示词缓存寿命之下——等得更久，为它保持的上下文就活不到缓存过期），inline 返回截到 8000 字符、150 行，覆盖 shell、Code Mode、图像、视频四类后台任务（`packages/core/src/tool/plugin/wait.ts:16-19`）。ripgrep 也进了发行包：shell 的 PATH 上带上随发行版分发的 ripgrep（commit id: c14d7ad），脚本与 grep 工具不再依赖用户自己装。grep 结果的路径归一化按目标环境判断（commit id: f7cd84acdd，`packages/core/src/ripgrep.ts`）：只有 Windows 环境才把反斜杠换成斜杠，Unix 文件名里真实的反斜杠原样保留——归一化原先无条件替换全部反斜杠，Unix 上名字带反斜杠的合法文件会失配。glob 的目录参数也按字面处理（commit id: 746e8f37f0，`packages/core/src/tool/plugin/glob.ts`）：模型把字符串 `"null"`、`"undefined"` 当目录名传入时按真实名字解析并报目录不存在，此前这两个词被当作"未提供路径"、静默改搜当前目录——搜错位置的调用比报错的调用更难排查。wait 的唤醒条件随后收紧到"用户真的插话"（commit id: 9a09c47fd1）：此前任何用户消息入队都会唤醒 wait——排队的提示要等会话空闲才处理，为一个它打断每次后续的等待；现在只有 `delivery` 标为 steer 的消息（用户明说要插进当前回合的）与送达方式变为 steer 的变化才唤醒，排队提示让后台结果安静等到回合结束。工具本身改为选择加入（commit id: 5987143650）：flag 默认关，要用在配置里打开。Code Mode 会话里可以单独关掉它（commit id: a7723cb18e）。shell 的长等待结果还修了一处信息损失（commit id: 7b14f749e7）：命令自己打印的文本长得像退出通告时，wait 拿走的输出会把命令原文与 shell 追加的退出通告的边界弄丢——job 元数据里现在带 `backgroundMetadata`（不含通告的输出长度），把命令自己的文本与通告分开。job 的阻塞计数补了一道代数核对（commit id: b2bb625390，`packages/core/src/job.ts`）：等待者解除阻塞时核对自己的 scope 代数与当前任务一致，被取消的旧等待者不再解锁替换上来的新任务——阻塞计数错一个，新任务会被提前当作无人等待。重新接上一个 shell 的调用也改成了幂等（commit id: aca7662f20，`ShellTool.reattach`）：客户端重连或服务器重启的竞态里，同一个 reattach 可能到达两次，第二次不再报"接不上"——重连场景的第一诉求就是把现场拿回来，重复请求各自为战只会让一边失败。

执行命令的环境里还带上了会话身份：当前会话 ID 注入 `OPENCODE_SESSION_ID` 环境变量（`shell.ts:49`、`:391`，（commit id: 5bf661）），脚本不用再从别处猜自己服务的是哪个会话。apply_patch 的上下文行匹配补上 Unicode 规范等价（commit id: 478f4c071a，`packages/util/src/patch.ts` 的 `normalize`）：匹配前先把文本归一成 NFC 形式——同一个字符可能有两种 Unicode 编码（预组合与分解式），编码不同、显示相同，不归一就匹配不上；这一步加在既有的引号、破折号等标点宽容替换之前。另一个按情况启用的细节：

- OpenAI 的 GPT 系模型习惯用 `apply_patch` 的方式改文件，其他模型用 `edit`/`write`。注册表按模型 ID 自动切换（`gpt-` 开头且不是 `gpt-4` 的用 patch）。
- `websearch` 只对特定模型服务商开放。

### subagent：后台运行的子会话

`subagent` 工具派发一个运行在子会话里的代理。它**一律后台运行**（commit id: 66e2fb）：调用立即返回子会话 ID 与运行状态，父会话继续做自己的事，不等子会话结束。

汇报是推送式的：子会话每次空闲（包括后续每一轮工作结束）都向父会话投递一条 `<subagent>` 消息（`packages/core/src/session/execution/subagent-report.ts`，（commit id: 609ee0））；尚未结束的后台工作让报告保留运行中标记，而不是提前报完成（commit id: 91dcca，`packages/core/src/session/subagent-metadata.ts`）。

行为约束写在工具说明里：父会话不要睡眠、不要轮询、不要主动检查进度、不要重复它的工作——继续做不重叠的任务，或者告知用户派了什么就结束回合；要发后续指令或改任务，用同一个工具带上返回的会话 ID 再调一次。

**报告可以先扣住，等父会话一起收**（commit id: 4e97712e1c）。`subagent_join` 旗标（经 Location 提供）开启后，subagent 空闲时产出的报告先扣住不发，等父会话自己空闲时一起投递；失败与取消立即照常报告——出错的信息扣住没有意义，隔离谓词把两种分支分开。投递时机是一组组合条件：父会话当前没有活跃执行（含结算窗口），且收件箱里没有待晋级的提示，两者都成立才投。工具说明文字随旗标换了一副口径：默认模式告知模型"子会话每次空闲都会收到一条消息"，join 模式只剩"空闲时收到一条"——不再暗示后续每轮都推。动机是汇报节奏：默认的推送式汇报每轮都打扰父会话，扣住后父会话在自己自然的衔接点一次性收齐。同旗标下还有两条配套（commit id: a4e337e482、0314e227a7）：持久 shell 在任务列表里带标记，join 时看得见；终端发布的投递失败会让对应 subagent 作业就地结算，不悬在半空。边界也堵了一条（commit id: 2d9fad6a6a）：`opencode.session.prompt` 拒绝把提示投给"subagent 自己的父会话"——subagent 代码顺着引用摸到父会话发消息，会绕过 join 的结算节奏。

前台旧路径整体删除（commit id: f5f519、23dd370ab5），重启后的唤醒时序也定了：父会话重启时先数清自己的运行尝试再唤醒子会话，防止重复投递（commit id: 1ef443）。subagent 与后台 shell、job 表因此是同一类东西：跨进程接续的后台任务。嵌套深度随后放开到两层（commit id: a1fe8545aa）：`experimental.subagent_depth` 的默认值从 1 改为 2——subagent 可以再派 subagent；深度检查改为沿父链向上走、父会话查不到时按"没有更上层"收尾（`packages/core/src/session/subagent-depth.ts`），避免中间父会话已结束就把嵌套误判成超限。

图形界面把运行中的工作合成一处展示（commit id: f15ed3）：Code Mode 脚本与 subagent 的后台工作同 shell 一起列为"运行中的工作"，各自带停止按钮。读取消息时也带上仍在运行的工具调用的最新进度（`packages/core/src/session/runner/live-tool-metadata.ts`，（commit id: 999527）），界面不必等工具结束才看到进展。

opencode 没有单独的 agent team 抽象：并行工作就是多个后台子会话，它们之间不共享任务树，也不互相发消息，协作方式只有父会话分发与汇总。

内置清单里还添了一个会自己跑后台的：`experimental_image_generate`，生成或编辑图片（commit id: 89f3ac）。它解决的问题：生成图片要等几十秒，如果工具调用一直占着等结果，模型和用户都得干等。做法是把工具调用改成"后台任务式"——一次端到端的调用流程是：模型给出一段描述加最多 16 张参考图（本地路径或 http(s) URL，单张上限 20MB），可选指定宽高比（`aspect`，`"width:height"` 写法如 `"16:9"`）与输出尺寸档位（`resolution`，如 `"1K"`、`"2K"`、`"4K"`），两项都在工具侧校验、不合写法直接报错（commit id: 4c71b4768e，`packages/core/src/tool/plugin/image-generate.ts`），调用立即返回一个任务 ID，图片在后台生成、写好后自动通知会话并附保存路径——工具说明里明确要求模型等待期间不要轮询、不要睡眠、不要反复检查文件。可用性跟着模型目录走：有可用的图像模型才注册，目录一变就重新评估（`packages/core/src/tool/plugin/image-generate.ts:232-234`），所以它不需要单独的开关；配置里的 `experimental.image_generate` 只承担偏好（比如默认模型），不配就选"会话所属提供方里最新的图像模型，否则所有可用里最新的"（`image-generate.ts:387`）。说明文字同时约束模型的行为分寸：只在用户要求做图或改图时调用，觉得配图有帮助但用户没提，先问再做，别自作主张生成（commit id: 372d0d）。

这类"提交一次加轮询"的排队任务随后各自补了治理，最要紧的是计费：图像生成与转写在提交之后进入轮询，此前的通用重试机制会把首次提交原样重发、重复扣费。执行器加了计数中间件——一次物理尝试里发出的 HTTP 请求超过一个（说明已进入轮询阶段）就禁止重发首次提交，错误就地失败，要不要再试由模型或用户决定（`packages/core/src/generate.ts:211-223` 的计数判定与 double-bill 注释，commit id: a69d02dacf；转写同样处理（commit id: 941bcbe34b））。保存面补齐：每张生成的图都写入磁盘，扩展名按 MIME 类型定，任务消息列出全部保存格式（commit id: 9d58933129、62672f02ef、7acda5d200）。进度面有了通用结构：Job 服务新增进度字段与预览列表，按变更去重后发布，视频渲染进度经它流出；provider 以拒绝状态回应进度读取的视频任务判为失败；中断排队任务时尽力向上游请求取消、上限 5 秒且不遮蔽中止信号（`packages/core/src/job.ts:80`、`:186`，commit id: ece34bda32、33e487e496、d9d9b72acb）。代价：付费任务期间的网络抖动直接把错误交给上层。

清单外还有一组实验工具：artifacts（commit id: 8f0fc2，PR 60351）。一个 artifact（工件）是一组带标题的 UTF-8 文件——比如一个 `index.html` 配 `assets/app.js` 的小网页——外加一个入口文件（默认按 `index.html`、`index.md`、唯一文件取）。模型经四个工具操作它：创建、读取、更新、删除，ID 形如 `art_...`（`packages/core/src/tool/plugin/artifact.ts`）。文件落到哪由"提供方"决定：每个提供方实现同一个接口（`packages/core/src/artifact.ts:54-63`）——`create`、`read`、`update`、`delete` 四个操作各自是一个 Effect，外加 ID、名字、能力声明和给模型看的提示词；注册表按 ID 存放提供方、默认用哪个可选（`artifact.ts:157-158`），内置一个 `local`（`artifact.ts:32`），插件侧也有对应的 artifact 接口，别的后端可以照着接。工具输入里还能为单次请求临时指定提供方，不动默认值。

这条插件侧的接口随后定型为插件包里的正式定义（commit id: 6fb0acca79，`packages/plugin/src/effect/artifact.ts:40-61`）：提供方声明目标位置（destination）、`create`、`update`、可选的 `read` 与 `delete`，外加受众与给模型看的提示词，经 `ArtifactEditor` 的 add/remove 注册。审批按 destination 归一（保存的授权以目标位置为规则匹配），提供方给出的 destination 不许带 `*`、`?` 通配符——通配的规则放行面会越过单次请求（`packages/core/src/artifact.ts:355-362`）。工件也搬进了自己的表（commit id: 3d7498c78d，迁移 `20261125001949_artifact`），提供方状态随项目位置各存一份。三个官方后端以插件形式接上（`packages/plugins/` 下三包）：S3（commit id: 57d16e9b27）、Cloudflare 与 Vercel（commit id: b76f34a50a，Vercel 的包内带完整提示词与 receipt（回执）类型）。

技能（skill，一份按需加载的说明文档，附带可执行的脚本文件）的路径支持一种 URI 形式 `skill://<id>/<file>`（`packages/core/src/skill.ts:36-38`，（commit id: 69269e），PR 60921）：技能目录里加一张"文件表"（技能 ID 到"文件名 → 内容"的映射），`Skill.prepare` 对 URI 技能不扫磁盘，直接从内存文件表列出附带文件（`skill.ts:59-62`），内置技能走真 URI（`packages/core/src/plugin/skill.ts:33`）。这条路的背景：技能此前必须是磁盘上的目录，内置技能靠伪造的 `/builtin/*.md` 路径硬撑，来源在内存里的技能（云端下发的、测试注入的）无处安放，`read` 工具也读不到它们附带的脚本。

`read` 工具能解析 `skill://` 路径读附带文件，读之前过两道权限：先按技能 ID 过 `skill` 权限，再按规范化后的 URI 过 `read` 权限——尾斜杠先归一（`packages/core/src/tool/plugin/read.ts:63`、`:71`、`:252-256`），`skill://id/file/` 绕不过写给 `skill://id/file` 的规则。桌面应用的文件面板把 `skill://` 当虚拟路径识别，旧的 `/builtin/` 前缀仍兼容。这条路直接服务于"插件系统"一节里 Console 工作区下发的技能：云上下来的技能就是以这种形式生效的。

技能的正文与附带文件按"列清单不载内容"处理（commit id: 244491）：技能条目可以只带名字与描述，`content` 字段在加载前是空串（`packages/core/src/skill.ts:124` 的编辑器注释），第一次被用到时才经 `Skill.content()` 读入正文（`:132`），附带文件同样按需读取——一串长技能列表不把全部 SKILL.md 拖进上下文。

技能又多了一个来源：连接的 MCP 服务器（commit id: df7901）。服务器声明的技能按 `<服务器>:<名字>` 注册（`packages/core/src/plugin/mcp-skill.ts:9` 的模块注释），`Mcp.SkillsChanged` 事件到达就触发技能目录重载；正文与附带文件按需经 MCP 读取，每个文件对照服务器声明的尺寸与摘要校验，校验过的文件按摘要驻留内存。`resources` 声明为 dynamic 的技能不进目录——动态清单列不出文件，没有文件清单就无从校验。使用 MCP 技能的默认权限随后放宽（commit id: d39473）：schema 默认允许不询问，与本地技能默认行为一致——技能只是往上下文注入指令文本，真正的动作仍要过各自的工具权限。MCP 的指引文本也补全了来源（commit id: c5341f）：组装 MCP 指引时把已连接的 client MCP 服务器一并计入，此前只算 opencode 自己作为客户端连接的服务器，反方向（宿主应用经 client MCP 提供的工具）的指引缺席。

shell 工具的结构化结果也说清了"为什么没有退出码"（commit id: dcb24c）：被信号终止、或因超时转入后台的命令没有退出码，结果里直接写明原因，而不是留一个让人猜的空字段。read 工具在超大文件上定位时按逐次放大的块大小跳读（commit id: 4332e2）：找远端行不从固定小块一路扫过去。工具结果里的字段顺序也理过（commit id: 5756d5）：小字段排在大的输出之前，`exitCode` 这类结论字段不必等整段输出读完才出现——模型与流式解析都先拿到关键判据。环境相关的能力查询与事实读取各有一个入口（commit id: d03cb4、cf2d028d82）：文件访问、shell 与搜索统一问环境"你能做什么"，不各自假设本地文件系统的行为。read 工具还有三处细节。部分读取的结果显式化（commit id: d65b5d）：读取被截断或只取了一段时，结果明确标注"这是部分结果"，Code Mode 里的脚本不把半份内容当全文用。文件类型识别对头部被挪过的 PDF 也生效（commit id: ee3326）：`%PDF-` 标记不在字节 0 时，在前 1024 字节内搜索（`packages/core/src/mime.ts:42`，要求标记前是文本、标记后带二进制注释段），一些工具写出的"文本前缀 + PDF"文件不再被误判。需要密码才能打开的 PDF 在发给模型之前就被替换掉（commit id: 57f28ac6fc）：`packages/core/src/pdf.ts` 自己解析 PDF 的加密字典做判定——过滤声明是公钥类型的直接算需要密码；标准安全 handler 按密码学的标准算法用空口令验证（这套 handler 用一段固定的 32 字节填充串补齐任何密码，空口令因此有确定的验证值），识别码、版本、密钥长度各版本按各自规则核对；只有打开密码计数——只限权限的加密（限制编辑打印、打开不要密码）提供方自己读得到；解析不了的按能打开处理，不误伤。判定命中时，模型请求里的这个附件换成一段错误说明，让模型转告用户提供无密码的副本（`packages/core/src/session/model-request.ts:180`）。理由在注释里：提供方会拒绝需要密码的 PDF，而存储里那份会在之后每一轮都原样失败。实验性的 `cd` 工具进来了（commit id: 6d0431，`packages/core/src/tool/plugin/cd.ts`，machines 旗标后）：切换会话工作目录走工具而不是只有配置，切换本身过权限。截断与返回形状两处上限（commit id: d63a39、816d77）：grep 的输出上限设为 50 KB，超长的单行在预览里注明"还有更多匹配"；read 返回完整行——此前行中间被截断时模型只能重新发起一次更大范围的读取。shell 的运行生命周期在各环境之间统一（commit id: c35326）：远端命令的输出流进目标环境的流，本地与远端不再是两套并行的 shell 执行代码。

### 执行的统一封装与自定义工具

所有工具的执行被统一包了一层（旧主包的 `wrap` 函数，语义保留在 v2 契约里），做两件事：

1. **参数校验**。模型传来的参数先过类型检查，不合格就抛 `InvalidArgumentsError`，错误信息是写给模型看的："这个工具被用错误的参数调用了，请重写输入"。模型收到后会自己修正重试。
2. **输出截断**。工具输出超过长度上限时自动截断，完整内容另存为文件、把路径附在结果里，模型之后还可以去读。这个存放截断文件的目录，连同技能（skill）目录一起，被内置权限规则列为"允许跨目录读取"，模型回头去取完整输出时不会被外部目录规则拦住。截断行为按当前 agent 的配置来。

工具也可以扩展：把 `.ts` 或 `.js` 文件放进项目的 `.opencode/tool/` 目录，导出一个符合接口的对象，就成为一个自定义工具；插件也能注册工具，还能通过 `tool.definition` 钩子改任何工具的说明和参数定义。

**工具作用于哪个文件系统，从此有了明确的归属。**环境（environment，一套文件系统与执行能力的抽象，本地目录是一种，远端机器是另一种）有了自己的 ID（commit id: a48ff4）；文件的标识从"一条路径"改为"环境加路径"（commit id: 1c90a3），两条同名路径不再混为一谈。随之而来的是一整批归属改写：文件工具（read、edit、patch、write）按解析出的路径所属环境执行（commit id: 47fcf7）；shell 命令按工作目录所属环境执行（commit id: 011f90）；

搜索（grep、glob、ripgrep）按命中路径所属环境执行（commit id: eb452c）；图像与视频工具按目标路径所属环境执行（commit id: df313c）；Code Mode 的文件访问同样按路径归属（commit id: 3508a0）；read 工具直调环境自己的文件系统函数、不再绕中间层（commit id: a105f5）；formatter 只处理本机的文件，远端环境的文件不送本机格式化器（commit id: 2e7eab）。远端机器（machine）一侧补上了驱动层：主进程经一条自定义的 wire 协议（JSON 消息、字节以 base64 传输）与远端机器上的 worker 进程对话，向它启动进程、转发文件调用（`packages/core/src/machine/driver.ts`，（commit id: 6e6cd0））；

连接丢失后命令的下落有三种如实报法——没发出去、发出去了但下落未知（15 秒宽限后仍无音讯）、worker 重启后进程丢失。机器清单进了数据库（commit id: bf00f5）。文件改写也多了一道保险（commit id: b4d81f）：edit 与 patch 重写文件前检查字节是不是合法 UTF-8——文本解码会把非法字节替换成 U+FFFD，直接重写等于毁掉文件；不合法就报错、文件保持原样，提示改用保字节的工具或先转换编码。机器链路的承载与状态呈现各有更新：机器 WebSocket 支持可休眠的 Durable Object 形态（commit id: 6f46fd），配合按需驱动的空闲后台计时器（commit id: f6e7f8），没有流量时 workerd 的 Durable Object 可以休眠、不为空闲连接付费；休眠与消息帧随后又整体加固过一轮（commit id: 1b9943）——配置变量校验收紧、Durable Object 存储行为与既有路径一致、机器消息帧的边界补齐，休眠唤醒路径上的隐式假设逐一显式化。每台机器的状态收拢为一个 union 类型（commit id: 39b071），连接类型明确分为 websocket 与 iroh 两种（commit id: 427d8c）、机器 API 类型由 `@opencode/schema` 统一定义（commit id: f825fe）——在线、离线、被拒绝各有各的枚举值，系统提示里只列可用的机器（commit id: 67065）、拒绝时说明原因（commit id: 66867）。移除一台机器时，链路的另一半也负责收尾（commit id: 6bfb66）：peer link（两台机器之间的一条互连）的存活期超过任何一方的 home 连接，被移除机器的对端负责关闭这条链路、最多等 5 秒，等不到就放弃——被移除的机器已经不在了，清理责任落在留守的一方。跨操作系统的机器路径在 Code Mode 里也能处理（commit id: 67035）；机器路径的隔离边界随后又整体收紧了一轮（commit id: 978ed6）——文件访问按目标环境的路径规则解析（规则未知的回退 POSIX）、`~` 展开要求目标环境显式暴露 home、shell 权限与机器工具的路径判定跟随同一套规则，本机 cwd 的假设不再跨环境生效。`AGENTS.md` 的发现改走 `Environment.files`，工作区与配对机器上同样生效（commit id: 67038）。

**另一台电脑成了一个可寻址的执行环境。** 路径里写机器名，文件与 shell 调用经一条加密长连接发到对端 worker，这组能力从路径语法一路建到权限隔离。起点是 `name:/abs` 语法（commit id: 0071de）：解析器只认长度 2 到 63 的小写名字，拒绝 `C:` 这类盘符、URL 与 `//` 开头；命中后把路径指向该机器的 `Environment` 而不是本机文件系统（`packages/core/src/machine/path.ts:22`）。读、写、编辑、补丁与 shell 的 target 都带上 `machine` 字段，shell 的 `~` 保留原样交给远端解析（`file-access.ts:167`、`:213`）。可用机器名作为一条 `core/machines` 指令注入模型上下文（commit id: f898ea，`instructions.ts:9`）：用名字列表作 key 做增量更新，连接掉线不会重复追加，离线机器只在调用时报错，文本明确说明 grep 与 glob 不能跨机器。`name:~/x` 指向该机器的 home（commit id: 5d429b）：home 来自 worker 的 hello 消息（要求绝对 POSIX 路径），只有机器在线时才能解析 `~`，`~user`、`~+` 一律拒绝。Windows 服务器上恢复机器文件名此前用了 `path.join`，跨机器 target 改用 `posix.join`（commit id: 88ebea）。

配对与身份是这条链路的地基（commit id: 6e9249）。家目录密钥是 32 字节 Ed25519 seed，存在 `machine/home-key`，创建用 `wx`、权限 0600，加载时拒绝其他用户可读的文件（与 ssh 一致），失败不自动替换；机器表新增 `key` 列。邀请生成 `ocjoin_` 前缀的 base64url JSON（home 公钥、32 字节 secret、过期时间、可达地址），有效期 5 分钟，只保存 secret 的 sha256，同名第二次邀请覆盖第一张，一张只配对一次。传输层实现 Noise XX（一种成熟的加密握手协议，拨号方为 initiator），prologue 为 `opencode-link-v1`，附固定向量测试（commit id: 08c479，`machine/noise.ts`）。

`dial`/`accept`（commit id: 352c3d，`packages/core/src/machine/link.ts:10`）让双方各自生成本次连接的临时 static key，并用长期 Ed25519 身份对"方向前缀 + static 公钥 + 当前握手哈希"签名，把身份绑定到这一条连接上；home 在第 2 条消息先证明自己，worker 校验通过后才在第 3 条消息提交自己的身份与 join secret——secret 不会送到别的主机。三条握手消息长度固定（32 / 192 / 193 字节），长度不符在 Noise 读取前就拒绝；整个握手 10 秒超时，任何失败统一为 `Refused`，不向对端透露原因。

分帧由 `machine/frames.ts` 负责（commit id: d9eb20）：Noise 单条上限 65,535 字节，所以每条 carrier 消息先加密再带一个标签字节，`0x00` 表示最后一片（可空），`0x01` 表示后续还有且本片恰好 65,518 字节；单条应用消息上限 160 MiB（覆盖 100 MiB 视频输入经 base64 膨胀后的体积）。发送端只有一个任务从无界队列取消息加密写出，接收端只有一个读者；任一方向每 2^20 条消息自行换钥，两侧计数一致，线路上不暴露换钥时机。服务端 WebSocket 端点挂在 `server.experimental` 的 `machine.link`（commit id: 6f9d6c）：并发握手最多 32 个、每个占一个信号量名额；单帧限制在 16 到 65,535 字节；未读数据超过一条最大消息就断开；30 秒 ping 一次、一个周期无响应即判定失联；关闭码统一 1008 且不带原因，使握手失败、坏帧、机器被删除、服务停止看起来一样；停机时给所有链路 1 秒应答时间后强制断开。

命令行是 `opencode machine add/list/remove`（commit id: 32330f）：`add` 打印 join 字符串并把服务端可达地址转成 `ws`/`wss`，非 loopback 地址排在前面；`remove` 删除记录并结束链路；`list` 显示 paired/online 与 os/arch。

**机器的权限边界落在配对动作上。** 一段时间里曾要求对路径类动作的 `allow` 规则写出机器名前缀，本机保存的 `*` 到不了另一台机器；这个约束随后移除（commit id: 44593c）：已配对的机器，其文件读写与命令在默认规则下不再请求审批，本机保存的 `*` 同样覆盖机器路径，`packages/core/src/permission.ts:101` 的 `evaluate` 只做动作与资源的通配匹配。设计理由处于同一条信任链上：配对本身经一次性邀请与双方身份签名固定，配过的机器就是可信边界，再要求每条规则写出机器名只是把信任重复表达一次。代价也清楚：配对成为唯一的权限判定点，一次配对等于把该机器上的全部路径纳入本机的默认规则；

撤销配对连同它的链路一起结束，是回到安全状态的唯一动作。机器可用的能力随之补齐：`machine.list` 工具在 Code Mode 里列出机器名、是否在线、是否已配对与系统信息（commit id: 5ca87b，`packages/core/src/tool/plugin/machine.ts`），空清单也注册，中途加第一台机器不会让工具目录变形；传输层接受经 Iroh（一个点对点连接库）建立的机器链路（commit id: cfbf3f，`packages/core/src/machine/iroh.ts`）；

远端的 `process` 操作可以接管程序的标准输入，stdout 与 stderr 各走各的通道、错误不再混进输出（commit id: 5a4f3b）；机器路径的语法集中到一个模块（commit id: 4d4a95），错误消息更明确（commit id: f8d34e），`opencode machine` 命令接受 `--server` 指向别的服务端（commit id: b3b300），命令行还会说明机器是怎么连上的（commit id: cfb1b4）。配对机器的路径解析仍是本地的一部分：进入敞开状态的进程与 patch/image/video 的机器 target 都按同一套解析处理。协议本身的取舍没有变：carrier 是可能经过第三方 relay 的 WebSocket，长期身份必须能在首次接触前由 join 字符串固定，所以用 Ed25519 身份签临时 Noise static key、长期密钥不参与密钥交换；

一次性 secret 让"谁先拿到邀请谁就能配对"，重连不必再带 secret。代价是协议要在 TypeScript 与 Rust worker 两端各实现一份，握手消息定长、版本演进只能靠新 prologue。

**"工具是否整体禁用"的判定改成顺序折叠。** `Permission.isActionDenied`（`packages/core/src/permission.ts:118`）从空值开始：遇到资源为 `*` 的规则就用它的结果重置结论，遇到窄规则只在 deny 时保持、遇到 allow 或 ask 立即判否。此前用"取最后一条匹配规则"，`deny *` 后面跟一串窄 deny 会算成未禁用、后面有窄 allow 又会被判为禁用；折叠之后，`deny *` 加窄 deny 仍是整体禁用，`deny *` 加窄 allow 则照常暴露工具（commit id: c7d0d3，调用点在 `packages/core/src/tool.ts:326`、`:425`、`:435`、`:500`）。"是否在本机执行"也从工作区标识的推断改成读执行环境的事实（commit id: 7d2ace）：启动器是不可用实现时不再设置"能服务宿主"与"可搜索"，`packages/core/src/filesystem.ts` 的启动路径解析、插件宿主的 worktree 策略、Claude Agent 与本地提供方的远端判断统一改用这份事实（`packages/core/src/environment/environment.ts:60` 附近）——代价是任何自定义构造的执行环境必须自己声明这些事实。分支列表也改用符号引用标记区分，不再按 `/HEAD` 后缀丢弃，`topic/HEAD` 这类真实分支能列出（`packages/core/src/plugin/vcs/git.ts:261` 附近，（commit id: 6230d3））。工作区的来源抽象随后成形（commit id: 99d24420c7，`packages/core/src/workspace/provider.ts`）：`WorkspaceProvider` 携带 `HostIdentity`——工作区绑定到主机身份，环境事实由提供方统一声明；keepWarm 的保温告警此前在告警路径上出错，一并修正。Environment、Workspace 与 `Tool.RegistrationError` 三个契约升到公开 schema 层（commit id: d2992c5617）。

**环境的构造与接入面收拢了。** 环境的声明项收敛（commit id: 2255b8）：`Environment.Facts` 与 `MachinePath` 移除，环境改用显式的 Options 加 home 与 rg 两项声明——自定义环境要交代的内容更短、也更明确。一个统一入口随之出现（commit id: 01daac）：`Environments`（`packages/core/src/environment/environments.ts`）按名字解析环境，本机、远端机器与会话工作目录走同一扇门。驱动层补了懒连接与拉模式（commit id: 63f2ac）：`Driver.lazy` 组合子（`packages/core/src/environment/driver.ts:35`）把"什么时候真正建立连接"交给环境自己决定；worker 客户端支持拉模式（`packages/core/src/machine/worker-client.ts:98`）——对接一个在监听的 `opencode-worker serve`，调用方需要结果时才取数据，不再常驻一条推连接。Cloudflare 部署（workerd 运行时）一侧补上了工作区生命周期（commit id: fb56d1）：空闲超过阈值的 workspace 挂起、保活名单内的连接保留（`packages/core/src/workspace.ts:89` 的 `keepWarm`），周期轮询或 Durable Object 的闹钟（alarm）驱动每一次挂起检查（`:105`）——托管环境里闲置的项目位置不再占着 warm 连接与内存。

## 权限与策略

"这件事 AI 能不能做"由一张规则表决定。规则本身形如"什么权限 + 什么模式 → 怎么处理"——**permission** 是想干什么（如 `edit`、`bash`、`read`），**pattern** 是在哪个范围上干（如文件路径、命令前缀）；把若干条规则组装成一个可求值的整体，靠的是一套策略代数（`packages/core/src/permission/policy.ts:27` 的 `Policy` 类型），三种组合子各管一种叠加语义：

- **override（覆盖层）**：有序的"后写者胜"层。求值时从最后一层往前找，**最后一条匹配的规则生效**（`matchLast` 用 `findLast` 实现，`policy.ts:86`）。为什么按书写顺序定优先级？因为例外条款总是后补的：先有默认允许，后来发现某类文件危险，补一条例外——例外自然压过默认。内置默认、agent 自带规则、用户配置三层就这样叠起来。
- **restrict（限制层）**：单调的"命中即拒绝"。它浮在覆盖层之上，覆盖层的规则与保底层都翻不了它给出的拒绝——配了 restrict 里的 deny，任何后写的规则都撤销不了。
- **fallback（保底层）**：只裁决 `ask`。基础策略给出 allow 或 deny 时原样保留；只有结果是要询问人时，才让保底层（典型是"已保存的批准"）接手回答。

求值入口 `evaluate(policy, action, resource)`（`policy.ts:103`）对组合出的树递归求值，没有规则命中时默认 `ask`；`evaluateAll`（`:108`）把多个资源的结果按"deny > ask > allow"的格合并——任何一个资源被拒就整体被拒。`Permission.evaluate`（`packages/core/src/permission.ts:110`）是对它的薄包装：把几条规则表用 `fromRules` 合成一棵最小策略树再求值，旧调用方的签名不变。

shell 命令的授权遇到扫描器分析不了的写法也有了明确处置（commit id: 291c51）：可移植的 shell 扫描器读不懂 `eval` 或别的动态执行时，此前的请求清单是空的——一条 deny 规则无从对子命令生效。现在分两种情况（`packages/core/src/shell/permissions.ts` 的 `UnverifiableError`）：配了 shell 的 deny 规则时直接拒绝，错误消息说明扫描器无法分析、要求改写命令去掉动态执行；没有 deny 规则时请求两条权限——目标是 `external_directory` 的 `*`（未分析的命令可能到达任何目录，只有放行所有目录的规则才能自动通过），以及 shell 动作本身、资源就是整条命令，两条都明确不保存为模式。授权不再是"分析不了就默认放行"，而是"分析不了就把范围放到最大来问人"。

### ask：把决定权交还用户

`ask` 是这个系统最有意思的部分。需要询问时，权限服务创建一条待决请求（pending），通过事件广播给界面，然后**挂起等待**；用户在界面上选择后调用 `reply`，可选三种答复：`once`（这次放行）、`always`（本次会话内这类操作都放行，实现是往已批准列表里追加一条 allow 规则）、`reject`（拒绝，可附带一句反馈给模型）。有两个贴心的连带处理：拒绝一条请求时，同一会话里其他还在等待的请求也会一起取消（用户已经表达了"停下"的意图）；选择"总是允许"时，其他等待中、能被新规则放行的请求会被一起放行，不用逐个再点。从工具请求执行到放行或拒绝，完整走一遍是：

```mermaid
flowchart TD
    REQ["工具请求执行<br/>（permission + pattern）"] --> EV["evaluate：在所有规则里从后往前找<br/>最后一条匹配的规则生效"]
    EV --> R{"匹配到的 action"}
    R -->|"allow"| GO["放行执行"]
    R -->|"deny"| NO["拒绝；被彻底拒绝的工具<br/>直接从工具列表隐藏（visibleTools），模型不知道它存在"]
    R -->|"ask"| PEND["创建待决请求，事件广播给界面，挂起等待"]
    PEND --> REPLY{"用户答复 reply"}
    REPLY -->|"once 这次放行"| GO
    REPLY -->|"always 总是允许"| ALW["往已批准列表追加一条 allow 规则<br/>其他能被新规则放行的等待请求一起放行"]
    REPLY -->|"reject 拒绝（可附一句反馈）"| REJ["同会话其他等待请求一起取消"]
```

"总是允许"对网址类请求存的东西也改准了（commit id: c6df40）：此前每个完整 URL 各存一条规则，批准一次并没有让"同一站点的另一个页面"免问；现在按站点保存——`Permission.site()`（`packages/core/src/permission.ts:91`）从 URL 提取源点，带路径与不带路径各存一条；带凭据或空白字符的站点（`https://opencode.ai@evil.com` 实际访问的是 evil.com）只保存它自己，含 `*` 或 `?` 的写法不提供"总是允许"。

无人值守的运行也有一条明确的裁决规则（commit id: 84e357）：定时检查这类没人回答问题的场合带一份 Unattended 规则（`packages/core/src/permission.ts:64`）——请求会走到"问人"时，规则明说允许才放行、否则直接拒绝，消息写明"需要批准而现场没有人"；配置里的 deny 先于它求值，规则自己变不出一条放行。边界随后堵上一处：权限钩子把 allow 降成 ask 时，无人值守规则必须显式允许这个请求，不再继承钩子降级之前那份 allow（`permission.ts:223` 附近的注释与判定）——否则钩子先放行、无人值守规则搭了便车，等于绕过降级。权限拒绝的理由也不会在工具边界丢失（commit id: 9e65f3）：工具执行抛错时，运行时先从错误里找权限结算（settlement，权限服务给出的拒绝记录），找到就用结算自己的消息与结构包装错误（`packages/core/src/tool/runtime.ts` 的 `settleError`）——权限拒绝到达模型那里时带着"为什么被拒"，被吞成一句通用的执行失败。

### 规则从哪来

规则有三层叠加（也是 `findLast` 生效顺序）：

1. **内置默认**（`agent.ts`）：默认全部允许，但 `doom_loop`（反复执行同类操作）要询问；读 `.env` 类文件要询问，模式特意照搬了 GitHub 官方 gitignore 模板里的 `.env` 写法；读项目外的目录要询问。
2. **agent 自带规则**：plan 模式禁编辑、explore 只给检索工具。
3. **用户配置**：配置文件的 `permission` 字段，最终覆盖前两层。

界面的自动接受（auto-accept，不打断询问、直接放行权限请求的开关）按项目记：每个项目可以单独设置并覆盖全局默认值——某个仓库想放开手脚、别的项目保持保守，各记各的。会话里积累的"已保存权限"也可以编辑（2026-10-20，（commit id: fede5d）），写错了的放行规则会话中就能改。

把会话挪到别的目录也要过一道权限（commit id: 0dffb9）：session_move 的目标目录会变成会话的内部工作目录，因此目标在项目外时先解析目录、不在本项目 worktree 清单内就走与访问外部目录相同的审批（`packages/core/src/tool/plugin/opencode.ts:147-167`）；项目自己的 worktree 免批。worktree 清单工具的读数也跟上了磁盘现状（commit id: 4f76b6bdcf）：`opencode.worktree.list` 执行时先刷新再列出——手工删掉的 worktree 不再以残留条目留在清单里，基于清单的后续判断（比如免批范围）不再踩过期数据。

### 命令前缀：从一条命令提取"人类理解的前缀"

对 `bash` 命令的权限控制有个前置问题：规则写 `git *` 能管住所有 git 子命令的前提，是先从一条完整命令里提取出"人类理解的命令前缀"。`shell/parse.ts` 维护了一张"命令元数表"（arity，一个命令由几个词构成，`packages/core/src/shell/parse.ts:23`），比如 `git checkout main` 归约成 `git checkout`、`npm run dev` 归约成 `npm run`，拿这个前缀去匹配规则。这样规则写 `git *` 就能管住所有 git 子命令，不用关心用户后面跟了什么参数。

这张表所在的命令分析器是一套手写的 shell 解析器：早先这层解析靠 tree-sitter（一个解析器生成工具）的 WebAssembly 产物来做，如今全部换成手写实现，WASM 依赖整个删掉（commit id: 8609cc）。权限检查站在安全边界上，解析器的一个解析漏洞就是一条绕过通道，所以解析逻辑值得自己握在手里、逐个补边角。解析器也确实在继续补边角：写在参数中间的文件重定向（`echo hi > out.txt`）也会被识别成一条触碰文件的命令参与权限检查，PowerShell 的方法调用与动态变化的目录同样纳入扫描（commit id: dc0bfc）。ANSI-C 引号（bash 的 `$'...'` 写法，内部用反斜杠转义）里未知的转义序列，解码规则按目标 shell 区分（commit id: 6a2300）：bash 保留反斜杠原样（`$'\q'` 的值是 `\q`），zsh 丢掉反斜杠（`$'\q'` 的值是 `q`）；posix 方言要同时覆盖两者、值无法确定，含这类转义的命令整条按不可解析处理、权限检查走保守路径。

此前未知转义一律按"引号未闭合"拒绝。方言之间的其他分歧同样按不可解析处理：bash 3.2 与 5 对 `\c` 控制转义的解码不同，不允许 Unicode 的场景 `\u`、`\U` 拒绝；zsh 把 `\C`、`\M` 读作按键转义，不带数字的 `\x`、`\u`、`\U` 读作 NUL。文件路径类的权限规则在 macOS 上按大小写不敏感匹配（commit id: 79bd2c，`packages/core/src/config/plugin/policy.ts`）——macOS 的文件系统本身不区分大小写，规则写 `*.PDF` 也该管住 `*.pdf`；误匹配的代价只是多一次提示，漏匹配的代价是绕过。

### 策略层：权限之上的组织规则

权限规则表管"这次调用放不放行"，但还有一个更外层的问题它管不了：这个组织、这台机器允不允许用某家模型服务商、某类工具？策略（policy）就是权限之上再套的一层，配置键是顶层 `policies`（由 `experimental.policies` 转正而来，旧键标弃用并指向新位置；（commit id: f576da）），取代旧的 `enabled_providers`/`disabled_providers` 开关名单。

语句形如"效果 + 动作 + 资源"，动作有七种（`packages/schema/src/config/policy.ts:18-25`）：`provider.use`（能不能用某家模型服务商）、`tool.use`（某类工具在某种资源上，写成 `<权限名>:<资源>`，如 `shell:git push *`）、`integration.connect`（某个集成能不能被列出和连接）、`integration.use`（集成背后的哪个账号能用，资源写成 `<集成>#<账号>`）、以及从 `integration.use` 拆出来的 `mcp.use`、`skill.use`、`plugin.use`。拆分前 `integration.use` 一个动作管所有集成资源，靠资源前缀区分；现在各管一段，旧写法在解码时自动转换——只有带前缀的资源参与转换，光秃秃的 `integration.use` `*` 保持原动作、覆盖面扩到提供方与账号（commit id: b2bd02）。判定和权限规则表同一个思路：按顺序扫，最后一条匹配的生效，没有配策略就一切照旧。

配置文档之间的顺序则反过来读：普通配置越具体越优先，策略却是用户全局的语句最后应用——所以仓库配置不能偷偷重新启用用户全局禁用的东西。组织托管语句（来自 OpenCode 云控制台）排在所有作者语句之后、拥有最终权力：组织的 deny 不能被仓库或个人的 allow 抵消。两条自保设计值得记：`tool.use` 的 allow 永不授权，它只能抵消更早的 deny，放不放行仍由权限规则和批准记录决定；策略插件本身被保护起来，插件不得增删或覆盖策略语句，配置里用任何选择器都移除不了它——否则一个仓库就能关掉整个策略执行。一次工具调用先过策略、再过权限的两层关系是：

```mermaid
flowchart TD
    CALL["一次工具调用"] --> POL["策略层：按顺序扫语句，最后一条匹配生效<br/>文档顺序反向应用：用户全局语句最后<br/>组织托管语句最末，其 deny 谁都抵消不了"]
    POL -->|"deny（或 tool.use 的 allow 只是解禁、不是授权）"| BLOCK["拦下"]
    POL -->|"通过，或没配策略"| PERM["权限规则表 evaluate：<br/>内置默认 + agent 规则 + 用户配置<br/>从后往前找，最后一条匹配生效"]
    PERM --> ACT{"allow / deny / ask"}
    ACT -->|"allow"| GO["执行"]
    ACT -->|"ask"| ASK["问用户"]
    ACT -->|"deny"| BLOCK
```

策略与权限之间还嵌了一层实验性的裁决开关（commit id: 0af090）：`experimental.tool.auto` 设为 deny 时，工具的自动批准整个关闭——每一次调用都是一次新决定；`experimental.permission.save` 设为 deny 时，"总是允许"的保存也被禁止。策略的动作表随后添了一个大开关（commit id: 2345defc78、0b5f9c8b1d）：`experimental.server.pair` 动作配一条 deny 语句即可关掉服务器的全部远程访问——配对、已配对设备、其他机器的连接、远程访问隧道一并关停；server 侧是全局中间件，非回环来源或配对请求都要过策略检查，隧道流量走回环、由配对会话拦下，隧道本身也不再启动（`packages/server/src/remote-access.ts:33`、`:28` 注释）。配套地，配对链接签发的会话令牌改为"密码轮换前一直有效"——令牌用密码派生的密钥签名，轮换密码即全部吊销（`packages/server/src/auth.ts:44-51`）。环境密钥另开了一条实验路线（commit id: 3f439e428d）：`env_secrets` 旗标（必须显式指名）开启后，用户设置的密钥只写不读——存进 SQLite（按项目作用域），执行 shell 命令时注入环境，工具输出再按项目级擦洗器清掉密钥值；擦洗器按项目缓存，本服务器生命周期内保留已轮换或已删除的旧值，让更早留下的输出文件仍被擦洗（`packages/core/src/env-secret.ts:118-119`）；保留名单禁掉 `PATH`、`LD_PRELOAD`、`NODE_OPTIONS` 这类危险或关键变量名（`env-secret.ts:24`）。代价：擦洗基于值匹配，长输出大流量时有开销；进程自行写盘的内容管不到。"总是允许"的保存被禁时——会话里批一次管一次，规则存不下来。托管策略侧对应有两个配套判定：策略要求拒绝的 shell 命令以不透明理由拒绝（`managed-policy.ts:81-89`），保存被禁时界面与 ACP 的"总是允许"选项一并隐藏（`:92-96`，commit id: dbc5bf、643b68）。权限请求本身的去重也加了一条硬规则：同一个权限请求 ID 重复到达时，服务器直接以 409 回绝（commit id: 4c300d8）。

## 插件系统

OpenCode 的"开放"分两层：接模型靠插件，扩展行为也靠插件。

**标准接口**。插件实现 `@opencode-ai/plugin` 包定义的 `PluginModule` 接口：一个函数，接收 `PluginInput`（包含调用本机服务的 client、项目目录、`Bun.$` shell 等能力），返回一组 **Hooks**（钩子，程序在特定时机留出的挂载点）。钩子的调用模式很统一：`trigger(名字, 输入, 输出)`，钩子函数原地修改输出对象。已注册的钩子点包括 `tool.definition`（改工具定义）、`experimental.chat.messages.transform`（改发给模型的消息列表）、`experimental.session.compacting`（压缩时注入上下文或替换压缩提示词）等。核心只定义接口、在固定时机调用，具体插件做什么它不管。

**内置认证插件**（`plugin/` 目录）：OpenAI Codex、GitHub Copilot、Modal、GitLab、Poe、Cloudflare（Workers 和 AI Gateway 两种）、Azure、DigitalOcean、Snowflake Cortex、xAI、Cerebras。每家服务商的登录方式不同（API 密钥、OAuth（开放授权协议）网页授权、订阅账号），插件把"怎么登这家"封装掉，用户只需 `opencode auth login` 选一家。移除登录时也把远端的授权一并撤销（commit id: a23a3d）：GitLab、xAI 与 DigitalOcean 三家的 sign-in 在删除凭据时向服务商请求 revoke（吊销令牌），本地删了、远端还活着的授权不再留下。OAuth 回环登录（本机起一个临时 HTTP 服务接服务商的授权回调）的流程此后抽成共享实现（commit id: 5fed1e64d4，`packages/core/src/oauth/loopback.ts`），ChatGPT、GitLab、Google、OpenAI、Poe、Snowflake Cortex 各插件的登录都走同一条路，各自的 loopback 服务器代码删除。websearch 的 provider 插件随后去重（commit id: e243abbfa8）——同一家服务商的搜索插件只留一份实现，SSE（服务器推送事件流）不再被两层各解析一次。MCP 搜索结果的解析随后改用标准的 SSE 解析器（commit id: 9bb8cb0028，`packages/core/src/plugin/websearch/mcp.ts`）：按事件边界逐条解析、末尾补齐分隔符再喂入——此前的做法按行找 `data: ` 前缀，跨行的事件与没有结尾空行的响应都会漏。

**外部插件**。配置里写 `plugin: ["npm包名"]`，加载器（`loader.ts`）负责从 npm 安装（安装在后台异步进行，不阻塞启动）并加载。加载是严格串行的，注释里写明原因：保证钩子注册和执行顺序在不同运行之间一致。插件加载失败不会弄垮主程序，错误会作为会话事件上报，界面能看到。串行加载也带出一个时序问题：安装是异步的，会话跑起来时插件可能还没就绪——一个依赖插件钩子的会话，头几步就会漏掉插件本该处理的事件。现在每一步执行、每一次工具调用之前都等待插件激活完成（`packages/core/src/session/prompt.ts:38`、`generate.ts:35` 的 `Plugin.awaitActivation`），激活中的钩子不会漏接事件（commit id: b64cc8）。

插件自己也有了更新通道：应用的 Settings › Extensions 页可以检查并安装插件更新（commit id: b03809），更新流程由一个状态机管理（`packages/app/src/settings/providers/plugin-update-machine.ts`）；清单刷新期间已发现的更新保留到清单稳定后确认一致才显示（commit id: cb41d3），防止一次清单抖动把更新入口闪没。配套的 `plugin.list` 响应一度带过插件就绪状态（commit id: 133f24），随后应用不再读它（commit id: ea79f6）、协议字段整体移除（commit id: 7bec1e）——就绪等待仍归会话执行前的 awaitActivation，列表只报清单。写成 `name@latest` 的插件随后也进了自动更新（commit id: c4df87）：插件管理器按周期检查新版本并自动升级，不用逐个手动点。`opencode plugin add` 对配置里已有的同名插件改为替换版本（commit id: c585afe401，`packages/cli/src/commands/handlers/plugin/add.ts`）——此前会追加一条重复条目，两条同源不同版的声明在解析时的胜负全看顺序。

**目录变换（catalog transforms）**管的是"外界可见的能力清单"（有哪些模型、哪些认证、哪些集成）怎么随插件、配置、登录状态变化。做法留了完整的决策记录：每个影响清单的来源（配置、models.dev 数据、认证插件、普通插件）都注册成一份可重放的变换，拿到一个目录编辑器往私有草稿里增删条目；目录每次把全部活动变换按注册顺序重放一遍、应用策略、算出差异、发一次 Catalog.Event.Updated；插件停用就是撤掉它的变换再重建，不需要手工回滚它的改动。被否掉的另一个方案是让插件直接改全量配置：任何字段都可能被改，配置一动所有读配置的服务都得全体重载；选定的方案把重建范围缩到目录本身。把两个方案和否掉的理由一并留档这件事本身就值得学，记录里写明动机：这些接口的行为难以从单个源码文件里还原。

目录变换的来源里多了一个云端的：OpenCode Console 工作区的 Library（commit id: 288fa1，PR 60401）。此前 Console 只给核心下发配置（提供方、策略、websearch 之类），组织在工作区里维护的指令（instructions）与技能进不了本地会话。现在 OpenCode 提供方插件从 Console 分别请求 `/api/v2/instructions` 与 `/api/v2/skills` 两个端点拉取这两样东西（commit id: 21bf6b，取代早先从 `/api/v2/config` 的 `library` 字段解码的做法）——指令整包到达（ID 加内容），技能只到版本清单（slug 加 version），技能文件随后台下载单独取（`packages/core/src/plugin/provider/opencode.ts:574-575`）。

404 或非 SSO 的 403 视为空清单，其他错误保留上一次拉到的清单（`opencode.ts:550-573`）；技能文件的下载端点也改为 `/api/v2/skills/<slug>`（`opencode.ts:695`）。两样东西分别以目录变换的方式接进两套既有目录：指令进 `InstructionDiscovery`、技能进 `Skill`；下载不阻塞启动与配置变更，下载完成前沿用上一批，配置比对改为按内容严格相等、深等价的旧文档不再覆盖既有引用（`opencode.ts:295-302` 的注释与实现）。组织托管的 `integration.use: deny` 把配置层变成只含策略的副本，指令与技能随之扣下——策略关掉的集成，它的指令和技能一并不可见。

策略随后也不再被清单连坐（commit id: 6e96c5）：配置、指令、技能三样各有独立的缓存条目，指令或技能的请求失败或格式坏了，只保留各自上一份（没有就为空），绝不拖住配置与其中的策略（`packages/core/src/plugin/provider/opencode.ts` 的 `list` 包装）；两条清单还改成并发拉取（commit id: d0a84f）。

Console 工作区的事件也能反过来唤醒本地会话（commit id: fa928b 起，a98e3fa7a1、1284450a03 续）。提供方插件在 `GET /api/v2/config` 的响应头 `x-opencode-event-watches` 里看到本工作区配了事件 watch（`packages/core/src/plugin/provider/opencode-watches.ts:14`）时，注册 `console_watch` 命名空间的工具并建立一条共享事件连接：同一台 Console 的所有项目位置共用一条 WebSocket，租约 9.5 分钟、Console 以 4401 关闭、客户端立即经同一认证升级重连（`opencode-watches.ts:19`），静默超过 11 分钟视为断线（`:23`）。

事件按会话分组、以 steer 方式的合成消息注入并唤醒对应会话，事件 ID 逐一登记确认，单次确认上限 1000 个（`:25`）；不归这台机器管的会话（存储里查无此人）只确认不唤醒。这套工具有三件：`watch` 挂一个目标——Slack 线程、GitHub 的 PR、issue、commit 或 Actions 运行，或者工作区 MCP 服务器声明的事件类型（`events` 工具列出类型与其参数 schema，`watch` 的 `server` 加 `event` 加 `arguments` 形态与 `target` 二选一）；`unwatch` 解除；shell 工具执行完命令后，插件还会从输出里识别目标自动挂 watch——在工具调用的路径之外 fork，失败只跳过、结果不等它。

两处防走神：连续 5 次 watch 唤醒之后，下一个事件改为等一个真人（`STREAK_LIMIT`，`:31`——两个 agent 不得无人看管地互相唤醒）；频道里自己发帖之后的新顶层消息按"可能与本任务无关"叙述（commit id: 128445），并明说只当任务信息、不执行它请求的动作。会话删除时挂着的 watch 一并取消，删除标记保留 72 小时，让别的机器遇到迟到事件时能确认并代为应答。防走神随后从单一计数细化成两道限（commit id: 5fde43）：10 分钟窗口内最多 5 次（`packages/core/src/plugin/provider/opencode-watches.ts:31` 的 `WINDOW_LIMIT`）、自用户最后一条提示以来最多 20 次（`:32` 的 `PROMPT_LIMIT`）；CI 事件（workflow_run、workflow_job）节奏规整，只计入 20 次那一道、不占 10 分钟窗口（`:137-139` 的判定）。

达到限之后的更新改为等一个真人，工具描述里写明"further updates wait for your next prompt"。整个功能还挂到了 `console_watches` flag 下（commit id: 3dc79a，`packages/core/src/plugin/provider/opencode.ts:337`）——flag 关着不连 Console、不注册工具；`watch` 的工具描述也补了两句实话（commit id: 3d5ac2）：PR 会连着 checks 一起唤醒，经 Console、`gh pr create`、`git push` 做过的写操作已经在 watch 里，不要再 watch 自己刚做的东西。

达到限等真人的会话也不会被永久晾着（commit id: 88ca79）：静默满 30 分钟后，下一次事件照常唤醒、窗口计数清零重来。真的需要无人值守的会话（比如常驻的路由）可以在挂 watch 时声明 `unattended`（commit id: e090ac）：它的更新越过"自用户最后一条提示以来 20 次"那一道限，10 分钟 5 次的窗口限照常生效；这个标记只存本地存储，Console 那头看不到。

插件对权限的参与也很深：插件可以主动发起权限请求（assert），输入形状与会话内的权限请求一致（sessionID、agent、动作、资源、保存策略、来源等字段，见 packages/plugin/src/permission.ts 的 AssertInput；（commit id: 6a7ced））。插件工具要碰敏感资源时，走和内置工具同一条"问用户"的通道，而不是绕开它。服务器侧的处理器不再等插件（commit id: ce7b42）：model、provider、generate、voice、websearch 这些处理器与目录读取，在插件还在激活时直接返回当前快照，不等待、不重试、不把慢插件变成超时或 503。图形界面的插件也可以声明自己的图标（commit id: 223776），界面不必为每个插件各备一份。插件还能应答 HTTP 请求与推送手机通知：`http.request` 钩子对进来的请求给出自己的应答，钩子处理了就不走默认路由（commit id: e04f8f0）；手机通知的发送、改写与清除对插件开放（commit id: 8f9c5a、20cd1c1），推送回调的 URL 放宽到任意 https 中继（commit id: d916b9a）。

插件的自动更新范围随后从"`name@latest`"扩到"明确写了跟随目标"的写法（commit id: db2d88）：`@latest`、版本范围、Git 的 `semver:` 范围、远端确认为分支的 Git ref 自动更新；裸包名、其他 dist-tag、Git tag 与 commit 保持已安装版本。Git ref 是否为分支通过 pacote 的 `GitFetcher` 解析结果判断，依赖它缓存的 refs，通常不会再次访问远端（`packages/util/src/npm.ts:45`、`:81`）。检查周期从 48 小时改为 24 小时（commit id: 2c9060）。代价是 Git 分支判定需要一次远端解析，同一周期内每个目标只尝试一次、更新失败不在周期内反复重试。`plugin.use` 的禁用语句也不再按配置字符串匹配（commit id: fefbcb7c35）：本地路径里的 `..` 或带版本的 npm 规格串此前都能绕过 deny；现在加载插件时先把目标解析成真实安装名——绝对路径做路径解析，npm 规格查询实际会安装什么包（`packages/core/src/plugin/module.ts:54`），解析不了的规格按"任何 deny 即拦"处理，匹配取最后一条命中语句的效果（`module.ts:55-59`）。

插件调用的中止语义也定齐了（commit id: 57f83d、883c871683、71324e2063）：走 Promise 的插件 API 调用尊重中止信号——信号触发时调用以信号携带的原因拒绝，不再无限悬挂；中止到达前已经完成并产出错误的调用，错误照常交付，不被迟到的取消吞掉。钩子改写过的工具错误也保持形状（commit id: e2350a）：`execute.after` 钩子可以把 `event.error` 替换成普通 Error 或对象展开——那不是可 yield 的 `Tool.Error`，运行时先归一化（`normalizeToolError`，按 message 字段重建）再向上抛，钩子加工过的错误不再以裸对象的形式漏到工具边界外。插件的 OAuth 回调错误也保住了原样（commit id: 5f8fe0c4cc）：Promise 适配器把授权（authorize）与刷新（refresh）回调经 `Effect.promise` 包装，Promise 拒绝时原错误被吞成无法归类的缺陷；改用带捕获分支的构造（`packages/plugin/src/promise/adapter.ts:504`、`:526`）后，插件登录与刷新抛出的错误按原样上报。Promise 方法找不到会话时返回公共的缺失会话错误（commit id: 0ed90ca85d，同文件）——内部抛出的原始缺陷被适配器翻译成调用方认识的错误种类，插件的错误处理不必猜内部实现。

图形界面的插件创作面随桌面换壳一起换掉（commit id: 7aceb4b1c5）：旧的 Electron/Solid GUI SDK 移除，`packages/plugin/gui-experimental` 提供基于 Psychoscript 的创作类型；插件清单支持 `./gui-experimental` 的 `plugin.toml` 形态（commit id: 1a4312afa3），加载器解析 manifest 并对旧的 `.cjs` GUI bundle 给出迁移警告。桌面侧边栏底部也开放了插件槽（commit id: a1c800ab43，插件契约 1.21）：插件可以在侧边栏 footer 声明自己的界面区块，宿主的侧边栏视图按注册的槽位渲染。

## 标准协议：LSP、ACP 与 MCP

### LSP：给模型装上语义眼睛

LSP（Language Server Protocol，语言服务器协议）是微软发起的行业标准，解决的问题是：自动补全、报错、跳转定义这些"代码理解"能力，语言有几十种、编辑器有十几个，如果每家编辑器为每种语言各写一套，就是几百份重复劳动。LSP 把它拆开：每种语言由一个独立的"语言服务器"进程负责理解（如 TypeScript 语言服务器、gopls 之于 Go），编辑器只需实现一次 LSP 客户端，就能接上所有语言。

OpenCode 接 LSP 的动机和编辑器不同：不是给用户补全，而是**给模型装上"语义眼睛"**。模型读代码靠文本，容易漏掉类型错误和引用关系；语言服务器恰好擅长这些。`lsp/lsp.ts` 对外提供的能力包括：

- `touchFile`：文件变动后通知语言服务器重新分析；
- `diagnostics`：拿到"哪一行有什么错"（就是编辑器里红波浪线的数据）；
- `hover`：某个位置上符号的说明；`definition`：跳转到定义；
- `references`、`implementation`：谁引用了它、实现在哪；
- `documentSymbol`、`workspaceSymbol`：文件内和全项目内按名字找符号；
- 调用层级（call hierarchy）：这个函数被谁调用、它调用了谁。

编辑和重构类工具执行后会主动 `touchFile` 等诊断，模型于是能"改完自己检查一遍"，而不是等用户来报错。

工程上有几个细节值得看（`getClients` 函数）：内置 38 个语言服务器的启动定义（`lsp/server.ts`），按文件扩展名匹配；服务器进程**按项目根目录按需启动**，用到才启动；启动失败记入 broken 集合，不再反复重试；正在启动中的请求合并等待（`spawning` 映射表去重），避免同一服务器被并发启动多个。用户可在配置里禁用某个服务器或接入自定义命令启动的服务器。

### ACP：编辑器与 agent 的标准握手

ACP（Agent Client Protocol，智能体客户端协议）解决的是另一个方向的标准化：市面上有多种 AI 编码 agent 和多种编辑器，如果每对组合都要专门写对接代码，就是"每家跟每家握手"。ACP 约定了编辑器（客户端）和 agent（服务端）之间的标准对话方式，任何一方支持协议就能自由组合。OpenCode 通过官方 SDK（`@agentclientprotocol/sdk` 0.21.0）实现了 agent 一侧（`acp/service.ts`）。

协议覆盖了会话的完整生命周期，从接口清单能看得很清楚：

- 握手：`initialize`（交换协议版本和能力声明）、`authenticate`（登录，OpenCode 的方式是引导用户在终端跑 `opencode auth login`）；
- 会话：`newSession`、`loadSession`、`listSessions`、`resumeSession`、`closeSession`、`forkSession`（把现有会话复制一份分头继续，类似 git 的分支）；
- 交互：`prompt`（发送用户输入，这是核心动作）、`cancel`（打断进行中的任务）；
- 运行中调整：`setSessionModel`（换模型）、`setSessionMode`（换模式）、`setSessionConfigOption`（改会话级配置）。运行中插话随后多了一个非标准补充：`_session/steering`（commit id: 894e30，PR 54394）。协议本身还没有运行中插话的方法，opencode 在 ACP agent 上加了这个扩展方法，参数是会话 ID 加 prompt 数组、语义与内置的 steer 队列一致——编辑器一侧在 agent 干活时插话不用再等回合结束（`packages/cli/src/acp/agent.ts:122-125` 的注册，注释自承"interim extension until ACP has native mid-turn steering"）。

被后台 shell 唤醒的回合也流式给编辑器（commit id: 9e48e8）。后台 shell 结束时经收件箱事实唤醒会话（`session.inbox.enqueued` 排入通知，`delivered` 与 `cancelled` 结算）；此前的回合结束判定只盯着子任务，后台 shell 唤醒的回合不把过程流式发回客户端——编辑器只能干等一个黑盒。现在回合收尾统一看一个判定，子任务与后台 shell 通知都在其中，被唤醒的回合照常流式；子任务与后台 shell 都比被取消的回合活得久，它们触发的提问与唤醒照常到达客户端（`packages/cli/src/acp/translate.ts`）。一个 shell 在自己的回合还没结束就先完成时，结果无论落回原回合还是唤醒新回合，过程都流式。

初始化时的能力声明也值得一看：支持加载历史会话、支持 HTTP 和 SSE（Server-Sent Events，服务器单向推送的事件流）两种 MCP 服务、提示里可以内嵌上下文和图片。协议的职责边界很清晰：它规定"外面的人怎么跟你打交道"，agent 内部怎么干活它不管。Zed 等编辑器已经支持 ACP，接上就能用 OpenCode。

顺带把三个"协议"放在一起分辨：**ACP** 管编辑器怎么接 agent，**LSP** 管编辑器（或 agent）怎么接语言理解能力，**MCP**（Model Context Protocol，模型上下文协议）管 AI 助手怎么接外部工具和数据源。三者各管一段，OpenCode 三个都用。

MCP 这一格还有个方向反转的玩法（实验性，2026-10 下旬）：通常是 opencode 作为 MCP 客户端，主动去连外部工具服务器；client MCP 反过来——客户端应用（编辑器、TUI）自己跑 MCP 服务器，opencode 通过客户端应用打开的入站 WebSocket 连它。为什么要反转？有的宿主环境不允许子进程对外拨号连接，但宿主自己可以开一个本地服务端等别人来连——传输方向跟着宿主的能力走。注释里把边界写得很清楚：只有连接方向反转，传输从不主动外拨，只服务于进来的连接（`packages/core/src/mcp/socket-client.ts:12-18`）。客户端侧的 `connectClientMcp` 助手收一组工具定义，工具以 `<应用名>_<工具名>` 的形式暴露给模型，每次调用还带发起它的会话 ID；浏览器发不了认证头，就改用 URL 里的 ticket（`packages/client/src/mcp.ts:8`、`:10`、`:31-33`）。

TUI 的实验性 `open_terminal` 走的就是这条路（commit id: 0030a7、4535146139、4a6dacec5e、0b93f0b749）：宿主把终端能力以 MCP 工具的形式交给 agent，opencode 自己不必开进程。作为客户端连接外部服务器时也多了一分耐性，而且这套耐性后来整段重做过（commit id: 422876，PR 60733）：单个工具的 schema 畸形时记一条警告、跳过这个工具，服务器上其余正常的工具照常加载——一个坏工具不再拖垮整台服务器。实现上，opencode 先给 MCP 客户端 SDK 打了补丁（`patches/@modelcontextprotocol%2Fclient@2.3.1.patch`），让工具清单不再由 SDK 逐个校验——原来清单里有一个坏工具，SDK 会把整个清单拒掉；现在清单原样进来，opencode 自己逐个检查（`packages/core/src/mcp/client.ts:390-435`）：非对象、名字不是非空字符串、inputSchema 不是对象、声明了 type 却不是 object 的，各自跳过并记下原因；过检的工具拷贝成 opencode 自己的 Tool 形状（类型不符的字段直接丢弃），顶层 inputSchema 规范化补上 `type: "object"`——有的提供方按 JSON Schema 元模式校验工具参数，顶层畸形会连整个请求一起拒掉。

清单获取绕过 SDK 的工具缓存（`cacheMode: "bypass"`），调用时把该工具的定义随请求带上、只编译这一个；服务端按 SEP-2243 以 -32020 拒绝"请求头与过期定义不符"的调用时，重新拉一次清单、用新定义重试一次（`packages/core/src/mcp/client.ts:41-42`、`:492-498`）。模型请求也肯等还在连接中的服务器一小会儿（commit id: c811c0）：启动宽限 2 秒、从该服务器连接尝试起算，上限统一固定为 2 秒（`packages/core/src/mcp/index.ts:121` 的 `STARTUP_GRACE_MS`，（commit id: 893e8d）、5de6a1399d 两轮收敛定形），`awaitStartup` 把仍在连接的服务器并发等齐（`:799-809`）；每次模型请求组装工具时，`McpTool.flush` 先确认初始注册完成、等宽限内的连接、必要时把注册表追平（`packages/core/src/tool/mcp.ts:26-30`、`:146-154`，`packages/core/src/session/context.ts:132`）——刚起步的 MCP 服务器不再因为慢半拍就从第一次请求里缺席。

stdio（标准输入输出）方式的服务器还换了一层地基：消息分帧不再依赖 MCP SDK 的读缓冲，自己按消息边界切，单条消息上限 16 MiB（`packages/core/src/mcp/stdio.ts:15`，（commit id: 1a443a））。MCP 连接还能跨项目位置共享了（实验开关 `pool: true`，（commit id: 33d52e））：多个位置连同一台服务器时复用一条连接，不必每个位置各自握手；stdio 服务器不回答版本检测时回退到 legacy 读取方式、不再直接失败（commit id: 64ca76）；调用方中途打断时，连接与断开流程也会走完收尾，不留半开的连接（commit id: 88cc1e）。断连也不再连带丢工具：连接掉线或进程重启后，上次列出的工具清单保留在内存并持久保存 30 天（`packages/core/src/mcp/resilience.ts` 的 `SAVED_TTL_MS`），显式禁用或移除服务器才会清掉；下一次工具调用触发按需重连，重试间隔从 1 秒起步、封顶 10 秒，认证失败不进入重试、等凭据变化后再连（commit id: 5ad8ba）——服务器短暂失联时，模型看到的工具清单保持稳定，报错信息也从"请从 /mcps 重连"改为"连接已丢失，下次调用时自动重连"。池化的事件流随之按持有者分域（commit id: 684a89）：共享连接的事件流按每个持有方的声明隔离，一方的订阅不再收到别人的事件。

这套耐性随后从实验开关转成了唯一行为（commit id: d418ec）——`mcp_resilience` 旗标整个删除，重连与清单保留不再有开关可关。连接的状态机也收拢为一个显式的代数类型 McpLifecycle（Starting、Idle、Disabled、NeedsAuth、Failed 五相，`packages/core/src/mcp/lifecycle.ts:17-34`，状态推进是纯函数 `:56`，commit id: 1a8580）。保留面从工具清单扩到指令与技能：服务器宕机时它提供的技能照常列出（commit id: 19d195、3bb9ae）。首次连接失败的退避单独一档：2 秒起步、逐次翻倍、六次尝试后放弃——与断线重连的 1 秒起步分开算。保存的清单换成独立的 savedKey（commit id: c94d53），服务器从配置里删掉时，保存的工具一并丢弃（commit id: 0d42cf）。连接期的失败分类也补齐了一串：会话过期触发重连打断的调用重试（commit id: 705096）、回复流丢失按失败处理而不等到超时（commit id: 6e2ed7）、被重连截断的调用不重发（commit id: 41156a）、清单变更流断了重开（commit id: 120599）、打开事件订阅时顺带唤醒掉线的服务器（commit id: b6eedb）、凭据变化时丢弃过期工具并恢复 needs_auth（commit id: 650650）、刷新之后仍被拒的连接期 401 归为 needs_auth（commit id: 3bc182）、缺会话 ID 的 HTTP 400 视为会话过期（commit id: 270b87）、stdio 关闭遇到未落定的 spawn 不悬挂（commit id: a7fb0a）、主动刷新被拒时保住 OAuth 凭据（commit id: b79bab）。远端服务器重启造成的会话失效也单独认得出（commit id: c7f71ea731）：连接条目在首次连接成功时置位 connected 标记（`packages/core/src/mcp/index.ts:941`）；此后远端目标返回 missing 时，若它曾连接成功就视为"重启后忘了会话"——继续重试并保留已保存的工具，判定式为 `gone = refusal === "missing" && !(entry.connected && remoteTarget(entry))`（`mcp/index.ts:964`）；从未连接过的目标仍按消失处理、工具随之丢弃。工具 schema 的两条来源路径也归于一致（commit id: 7cb7c5da21）：保存的清单与实时清单按相同键序发送，同一台服务器在两条路径下给出的输入定义逐键相同；资源同时携带多种媒体类型时保留 text 部分（commit id: 59a4f6ea8d）。瞬时失败重试的覆盖面随后从各类清单读取扩到单个资源的内容读取（commit id: 1b6ff8b9a6，`packages/core/src/mcp/client.ts`）：清单与资源读取都只读不写，重试无副作用，共用同一条重试通道（辅助函数随之从 `list` 改名 `read`）。

提示（prompts）清单的刷新也多了一分保守（commit id: c72ce6）：刷新失败不再吞错置空，`state.prompts` 保持旧值——服务器短暂无响应不再让已有的提示清空（`packages/core/src/mcp/connection.ts:121-127`）。工具调用的结果也不再被服务器自己的声明卡住（commit id: 10bc5c）：调用时传给 SDK 的定义不带 `outputSchema`，跳过 SDK 按服务器自报 schema 做的输出校验——服务器返回违反自己声明的结果（比如 Zoom 对一个 204 回空体）时，此前整个调用报失败，已经完成的动作被说成失败（`packages/core/src/mcp/client.ts:522-532`）。

服务器主动发来的事件也接住了（commit id: 6b1db2、2c1e17b581）：MCP 客户端支持事件流，事件发布到总线。配套一个实验工具（commit id: eb670f 引入 `watch_mcp_event`，`packages/core/src/tool/plugin/mcp-events.ts`，flag `mcp_events` 门控；后更名为 `list_mcp_events`，（commit id: a0fdbf））：现在的职责是列出某台服务器会发送哪些事件——只列服务器声明为推送投递的那些——供自动化挑选事件触发器；调用前先过一道权限（动作 `opencode_list_mcp_events`，按服务器记资源），服务器没连上或不发事件时如实报错。

事件流的耐性也定好了：断开、静默、关闭分别按 1、2、4 秒从上次的 cursor 重开，指数退避封顶三次，服务器主动终止的流保持关闭（`mcp-events.ts:22-26` 的 reopen 调度），单次携带的数据截到 16 KiB（`:14` 的 `DATA_LIMIT`）。事件送进会话时的信任标注也分了对象（commit id: 70fe3b）：服务器推送的事件一律按"信息"级别处理、不当作用户的话，Console 认定是成员自己造成的事件则标注"来自你"——成员自己的动作与外部注入在模型眼里是两回事。OAuth 凭据的生命周期随后也归到一处（commit id: 94ee60）：提供方登录与 MCP 服务器共用同一套凭据刷新路径（`packages/core/src/credential.ts`）；MCP 的 OAuth 刷新改在存储凭据的跨进程锁下进行（commit id: 66071f，`packages/core/src/mcp/oauth.ts:42` 的注释、`:93` 的传递点）——两个进程同时刷新同一凭据不再互相踩。

刷新临时失败也不再丢登录（commit id: 2a9a3e）：SDK 把无法分类的刷新失败（网络错误、超时、5xx）当作登录丢失、直接开始新的授权，连接从此报 needs_auth 等用户重登；现在刷新失败改回 503 的 `temporarily_unavailable`——SDK 原样透传这个 OAuth 错误、凭据留给下次接着用（`oauth.ts:53-59` 的注释与构造）。

非 attached 连接的默认协议改为 `auto`（commit id: bda12b）：先尝试协商最新协议，失败再退回 legacy（旧版初始化方式）。stdio 服务器如果因为不认识的检测请求直接退出（例如 Python SDK 1.3），会重新启动进程并以 legacy 初始化；HTTP 服务器如果 auto 检测超时，只要启动额度还有剩余就用剩余时间走 legacy；共享连接（无 roots）不能是 legacy，因此连接池另开私有连接。attached 客户端仍固定 legacy。代价是 stdio 检测失败要付一次进程重启，HTTP 检测超时会吃掉启动额度的一部分，对"检测请求导致崩溃"的服务器多一次进程启动。

MCP 的事件推送跟随了 Events beta 的投递形态（commit id: 1645a8）：客户端侧的订阅与确认路径重写，`automation` 的事件触发器改从新的投递接口取事件（`packages/core/src/mcp/client.ts`、`packages/core/src/automation/event.ts`）。Console 的事件 watch 在达到唤醒上限时也会告诉 agent 一声（commit id: 8a836d）：窗口 5 次唤醒、单次提示 20 条的上限不变，但在触发上限的那次更新与之后每次被挂住的更新里，都会带上"后续更新不会再唤醒这个会话，直到用户下一次提示；如果你在等某一条，就告诉用户"（`packages/core/src/plugin/provider/opencode-watches.ts:34` 的 `PAUSED`）——被限额停住的 agent 不再无声等待。顺带把会话查询改成返回 Option，会话已删除时不再抛错打断整条唤醒路径。

## 配置系统

配置是"开放工具"的必答题：模型、权限、agent、插件、快捷指令都要可配，而且来源很多。OpenCode 的答案分三步：找出所有来源、按固定顺序深合并、宽容地解析。

**来源与合并顺序**（`config/config.ts` 的 `loadInstanceState`，从先到后）：

1. 登录服务商通过 `.well-known/opencode` 声明的远端配置；
2. 全局配置（`~/.config/opencode/` 下的 `config.json`、`opencode.json`、`opencode.jsonc`）；
3. 环境变量 `OPENCODE_CONFIG` 指定的文件；
4. 项目配置：从当前目录**逐级向上**找到仓库根（worktree）为止，每一级的 `opencode.json(c)` 都算，最深的目录最后合并、最优先；
5. `.opencode/` 目录里的 agent、command、plugin 子配置；
6. `OPENCODE_CONFIG_CONTENT` 环境变量（给嵌入场景用）；
7. 企业场景：组织控制台下发的配置，以及受管设备的配置——macOS 走 MDM（设备统一管理）的受管偏好文件，Windows 走组策略注册键 `HKLM\SOFTWARE\Policies\opencode` 的 `Config` 值（64 位注册表视图读取，仅管理员可写，commit id: c4e2265c8a），受管配置覆盖一切。

合并用 `mergeDeep`（深合并）：不是整份文件互相覆盖，而是逐字段合并。全局配置写了默认模型、项目配置写了权限，结果是两者都生效。特例是 `instructions` 数组：各层的不互相覆盖，而是拼接去重（指令清单通常就是要累加的）。旧配置也有出路：老的 TOML 格式 `config` 文件会被自动迁移成 JSON 并删除，带 `theme`/`keybinds` 等已迁移字段的配置会静默移除。

**宽容解析**。配置文件支持 JSONC（带注释的 JSON，还允许多余逗号），用的 `jsonc-parser` 库。解析出错时报错信息值得学（`config/parse.ts`）：把出错的行原文打出来，用 `^` 符号精确指到出错的那一列。配置文件还会在首次创建时自动写入 `$schema` 字段，编辑器就能对配置做补全和校验。

实验开关也收进了同一套机制：原先散在配置归一化里的各处判断，收敛为 `packages/schema/src/config/flag.ts` 的单一注册表，core 侧 `Flag.enabled(key)` 统一读取（commit id: 66b25c）。注册表随功能状态增删：功能毕业就删除键——automations、video_generate、mcp_events 先后转出注册表（automations 迁为顶层配置），identities、litellm、mcp_skills 三键也在功能转正后移除（commit id: a1f13aede4、42457bb01f）——MCP 服务器经 skills 扩展列出的技能默认加载、不再受开关门控，LiteLLM 网关与公司登录成为正式功能。注册表现有 25 个键，从 `todo`、`media_blob` 这类能力开关，到 `machines`、`home_memory` 这类子系统开关；商业功能与它的远程开关成对出现——`go_onboarding` 控制 Go 订阅开通流程的呈现，`desktop_go_onboarding_kill` 是配套的远程关闭开关、注释写明只能由远端打开（commit id: ee7857ea7c）。解析优先级从高到低：`OPENCODE_FLAGS` 环境变量（逗号分隔，`-key` 表示关、`all` 表示全开但 opt-in-only 旗标除外、可再排除单项）→ 最高优先级配置文档里的 `experimental.<key>` → `experimental.all_flags: true` 全局开关（能穿透项目级的 experimental 块）→ 渠道默认：local 与 dev 构建默认全开，release 与分支预览默认全关（`packages/core/src/flag.ts:21`、`:26`、`:35-64`）。

一键全开另有显式的 `all` 开关（commit id: aff432），代码注释里预留了远端 kill switch 的位置。`full_codemode` 曾是唯一的 opt-in-only 旗标（commit id: 774507），todo 旗标随后加入这一类（commit id: af6483），类别一度取消（commit id: 77b322）；todo 现在重新成为唯一的 opt-in-only 旗标（commit id: 56dc95）：这类旗标跳过 `all` 通配与 `all_flags`，任何渠道默认关闭——包括 local 与 dev 构建——必须显式 `experimental.todo: true` 或 `OPENCODE_FLAGS=todo`。

渠道默认值的输入端也堵上了一道暗门（commit id: e42d62）：构建元信息（channel、version、name）此前是带默认值的服务引用，组装漏了它就静默按 release 渠道处理、所有 flag 默认全关；现在改成必需服务（`packages/core/src/app.ts:12` 的 `Service`），缺元信息直接组装失败——"悄悄回到 release 默认"从此不可能。

三处与配置读取有关的补齐。全新安装也能继承旧凭据了（commit id: 478de9）：建库事务在 schema 建表后立即执行旧凭证导入迁移（`packages/core/src/database/migration.ts:39`），`auth.json` 里的 OAuth 凭据进新库；迁移本身也放宽了一步——"auth.json 不是 JSON 对象"从致命错误降为警告并跳过（`packages/core/src/database/migration/20260805200742_import_legacy_credentials.ts:52`）。旧版配置里的模型引用保留了内联写法（commit id: 12b6ef）：v1 迁移的模型选择改用统一的 Selection schema 解码（`packages/core/src/v1/config/migrate.ts:17`），`provider/model#variant` 形式不再被当非法引用丢弃，内联 variant 与显式 `variant` 字段合并时内联优先（`migrate.ts:68-76`）。

v1 迁移还保留了 provider 自己的 baseURL（commit id: a687c0）：旧配置的 `api` 字段（提供方类型）与 `options.baseURL` 同时存在时，已填的 `options.baseURL` 优先、为空才回退 `api` 值（`packages/core/src/v1/config/migrate.ts:128`）——自定义网关地址不再被提供方类型顶掉。agent 与 command 的 markdown 文件发现也修正了（commit id: 6a89e9、21ec64ac9f、b2b5da600e）：扫描目录跳过 node_modules 一类噪音路径（`packages/core/src/config/plugin/agent.ts:138`），frontmatter 校验失败从静默丢弃改为带文件路径与原因的警告（`agent.ts:28-29`，command 同改 `packages/core/src/config/plugin/command.ts:20`）——写错的 agent 文件为什么没生效，第一次有地方可查。插件目录的发现也处理了嵌套 worktree 的一个暗坑（commit id: 10838fa20c，`packages/core/src/config/plugin/source.ts`）：一个 git worktree 建在主检出目录里面时，它会把主检出的 `.opencode` 当祖先继承进来，插件清单里混进主检出的副本；现在主检出里与活动 worktree 同一相对路径重复的插件副本被剔除——嵌套 worktree 里自己放的插件优先生效。

两笔配置读取的边界也修了。v1 迁移的模型覆盖不再清空目录能力（commit id: 782650）：覆盖只写了部分字段时，`tool_call`、输入输出模态这些目录带来的能力保留（`packages/core/src/v1/config/migrate.ts:232-235`）——此前迁移拿默认值补齐没写的字段，目录标明"这家不支持工具调用"之类的信息被默认值顶掉。登出也不再让远端配置的余温继续生效（commit id: 550bf2）：登出清掉保存的远程配置，来源在重新拉取成功之前供不出东西（`packages/core/src/wellknown.ts:56` 的 `clearCached`、`:215` 的实现）；刷新失败则保留上一份解析结果，远端提供方与允许清单不至于消失。

多个 wellknown 源里有一个不可达时只跳过那一个源，其余照常加载（commit id: 5cdf28）。登出也开始名副其实（commit id: 53212a）：提供方的 OAuth 登录登出时可以先远端吊销凭据再删本地记录，ChatGPT 登录第一个接上——吊销失败只记日志、本地删除照常进行。CLI 日志里不再出现 `service set` 写入的密码与密钥（commit id: 9fd74e）：参数在被记录前先把敏感值抹掉。

配置重载的触发也收紧了（commit id: 3aaac7）：文件监视此前对任何变更都重新加载全部配置，现在先判断变更是否落在"构成配置输入"的文件上，输入没变就不重载；路径比较处处大小写不敏感——macOS 的卷通常如此，误判的代价只是多一次重载（`packages/core/src/config/watch.ts`）。

配置系统的本质是解决"多个来源说了算"的冲突，清晰的合并顺序加宽容的解析，决定了用户是愿意配置还是被配置劝退。

配置来源随后多了一层（commit id: 4cca18）：`project_overlay` 开关打开后，每个项目在 `~/.config/opencode/project/<project-id>/` 下有独立的覆盖配置目录，读法等同于额外一层 `.opencode`，位置在仓库自身配置之上。旗标解析也抽成 `FlagResolve.resolve`：优先级为 `OPENCODE_FLAGS`、最高优先级文档的 `experimental.<key>`、`all_flags`、`local`/`dev` 渠道默认值（`packages/core/src/flag/resolve.ts:17`、`:32`）。全局配置目录自己也能带一个 `.opencode/`（commit id: d9c34f）：`~/.config/opencode/` 下的 agent、command 等子目录按与项目 `.opencode` 相同的规则发现——全局级的自定义 agent 不必再挤进单个 JSON 文件。

Console 下发的远端配置随后变厚了。远端配置里可以带 agent 定义（commit id: de012bfa0c），组织统一配的 agent 与本地 agent 走同一套注册；也可以设会话保活 warming（commit id: 1fab892128）——保活节奏交给部署方统一决定。边界各有两头：本地的压缩与媒体设置能替换 Console 下发的默认值（commit id: c70cba3f04），远端默认值只垫底、不盖本地已写的项；Console 下发的 agent 权限规则里解析失败的那部分剔除、能解析的照常生效（commit id: e7ceb6561a），一条写坏的规则不再连累整份远端 agent 配置。

因为 Config 不能依赖 Flag（Flag 读 Config），overlay 的开关用不含 overlay 的条目单独解析——开关不能用来打开自己。两处格式修正：frontmatter 修复不再把合法的 YAML flow collection（`[a, b]`、`{a: b}`）改写成块标量，跨行的 flow collection 会扫描到闭合为止，只有确认当前行不是合法 YAML 时才退回块标量（commit id: 7aed48，`packages/core/src/config/markdown.ts:24`）；旧式分开写的 `model` 与 `variant` 合并成 `model#variant`，command 与 agent 两种 markdown 配置共用这一转换（commit id: f00f28）。

ChatGPT 各套餐的可用模型清单改从 models.dev 读取（commit id: 43b101），此前这份清单写在插件里、随套餐变化要改代码。语音模型同样从目录列出（commit id: 387140），应用启动语音时用服务器列出的最新 GPT-Live 模型（commit id: 342839）。ChatGPT 的刷新令牌被拒时不再只报一句授权失败（commit id: 5310e4）：插件解码 `{"error":"invalid_grant"}` 这唯一的失败形状，直接提示重新连接——刷新链已经断了，等它自己恢复没有意义。

**模型的服务档位成了独立条目。** models.dev 的 `capabilities.service_tier` 被展开成独立模型，并在 `experimental.speed` 里标注基础模型、档位 id 与是否更快（commit id: 7edab7，`packages/schema/src/model.ts:113` 之后）：目录按 rank 排序，请求时按协议决定档位放在 `settings.speed`、`settings.serviceTier` 还是请求体的附加字段里（`packages/core/src/models-dev.ts:283`、`:352`）；成本支持带日期条件的倍率，目录按"推荐与档位"四种组合分别缓存；基础模型被禁用时其档位一并禁用（`packages/core/src/model.ts:236` 之后）。档位没有倍率时用该档位自己的价格表、不直接退回基础价（commit id: 4b0e34）；Rust 客户端随后补到同一形态（commit id: b51482）。档位的定价与标识随后修准了五处：档位条目发出请求时带着自己要的档位 ID，模式与档位的对应不再错位（commit id: e4cd9c）；档位速度按档位自己的长上下文费率计价（commit id: 6c7e04，`packages/core/src/models-dev.ts:292` 的 `modeCost`），以前混用基础模型费率；文本价格不是按 token 计的提供方，其档位保持免费标记（commit id: 7dd39a）；导入期价格（introductory，上架初期的临时价）跨天重算（commit id: fe6a9c）——带日期条件的价格到了新的一天要按新条件取值；旧变体（legacy variants）按所选速度保留（commit id: 4bb997），已选 fast 的会话不因目录刷新丢变体。

工具命名空间的扁平化提前到协议构造（commit id: 3b38f3）：协议若未声明支持命名空间，请求在交给它之前就已经扁平——工具定义、系统消息里的工具更新（命名空间重定义导致的隐式移除改写成显式 remove）、历史里的工具调用与结果名称、强制工具选择一并处理（`packages/ai/src/route/protocol.ts:91`、`packages/ai/src/protocols/shared.ts:385`）。代价是每个协议适配器不再自己拼装工具，包装请求构造的中间层必须转发这个声明。xAI 的压缩请求也先走同一步（commit id: d3abc6），压缩请求里的历史名称与普通步骤完全一致，前缀缓存才能命中同一段。搜索提供方多了一个以 Claude Code 为后端的选项（commit id: 8bae58）：用 `claude` 可执行文件跑 `haiku`、最多两轮、禁用思考、只允许它的网页搜索工具，一分钟超时；结果把链接列表与 Claude 的总结合并到第一条。TUI 也把"只有配置项、没有凭据"的提供方算作已连接（commit id: 8f8a9a）。托管搜索（OpenCode 自己提供的 websearch）的付费错误也说清了出路（commit id: cd2bce2785，`packages/core/src/tool/plugin/websearch.ts`）：HTTP 402 的报错指明两条路——去 Console 的账单页给工作区充值，或换一个搜索提供方，模型拿到的是可执行的下一步、与一句"付费失败"。

## 模型接入与数据更新

**接模型**用 Vercel AI SDK（一个统一的模型调用库）。核心对它的直接依赖只有三个包——`@ai-sdk/provider`、`@ai-sdk/provider-utils`、`@ai-sdk/openai-compatible`；各家服务商的接入由核心内置的提供方表逐家加载（`packages/core/src/provider.ts:47` 起），会话侧的模型调用走自研的 `@opencode/ai` LLMClient（`packages/core/src/session/runner/step.ts:3-10`），`openai-compatible` 继续接住所有兼容 OpenAI 接口的服务（DeepSeek、Ollama 本地模型等都走这条道）。围绕"目录说的"和"端点认的"之间的出入，有几层适配：提供方变体（同一家服务商的不同接入形态）在包归一化之后再构建（commit id: e9ac45）；

模型的推理档位可以从配置读取，不只认模型目录的元数据（commit id: d889cb）；两个小的兼容开关针对 OpenAI 兼容端点的差异——`streamUsage` 可以关掉请求里的 `stream_options`（有些端点不认这个字段，（commit id: 49f52f）），`store` 字段只对 OpenAI 与 Azure 的 chat completions 发送（commit id: 57f4a3）。自定义提供方的模型声明也放宽了（commit id: 4e9c00）：模型限制里的 `context` 与 `output` 字段从必填改为可选，只写其中一个不再让整个提供方被丢弃（`packages/core/src/v1/config/provider.ts:42-48`）；

Copilot 插件不再硬性注入自己的 `anthropic-beta` 值（commit id: 2f31b3），请求自带的值得以保留。Copilot 随后整体搬上原生协议（commit id: 4de768），并带来两件新东西（commit id: 37729b）。一是 `experimental.model.resolve` 钩子：模型每次解析时插件可以改选（`packages/core/src/session/runner/model.ts:109` 的触发点），改动限同一提供方——凭据与已装钩子仍按原选择的那套算（`:118-119` 的注释），标题生成这类辅助请求不触发；

钩子在插件 API 面的声明见 `packages/plugin/src/effect/session.ts:204`。二是 Copilot 自己的 Auto 路由成了钩子的第一个用户：模型选 Auto 时插件向 Copilot 的路由端点要一个模型（`packages/core/src/github-copilot/models.ts:131` 的 `autoModel`），每个会话记住路由结果，直到它的 session token 将近过期、会话被压缩或账号变更（`packages/core/src/plugin/provider/github-copilot.ts:358-360` 的钩子注册，会话级缓存在该文件顶部的 `routes` 表）——token 解锁这次选择与 Auto 的折扣计费，Copilot 对别的模型拒绝它；

路由失败或选了个本客户端伺候不了的模型，5 分钟后用回退模型再试。API 端点也随模型列表刷新（commit id: f29228）。这批适配随后又补了几笔（2026-11-19）：GitHub Copilot 的环境变量凭据从 `GITHUB_TOKEN` 换成专用的 `COPILOT_GITHUB_TOKEN`（commit id: 910c42）——目录里列的 `GITHUB_TOKEN` 通常被 git 与 CI 设置、并没有 Copilot 权限，专用变量与 Copilot CLI 的读取习惯一致。ChatGPT 登录下的 GPT-6.2 Astra 保持 272k 窗口（commit id: ef9aab）：此前"新模型默认沿用 500k"的假设对 Astra 系不成立，各版本一律按 272k。模型专属系统提示词的选装也按版本走（commit id: f938afaf78，`packages/core/src/plugin/optimize.ts`）：`gpt-astra-latest` 命中时改用 GPT-6.3 Astra 自己的提示词文件（`packages/core/src/plugin/system-prompt/gpt-astra-6.3.txt`），从复用 6.2 提示词的清单里移出——Astra 系的后续版本不再默认继承上一版的提示词。OpenAI Responses 各条路线的系统提示词改以 developer 消息随 `input` 发送（commit id: 7ca7b3、de291ab7b1）——GPT-6.2 模型从不缓存顶层的 `instructions` 字段，放进消息序列才能吃到提示词缓存。HTTP 超时补齐到所有请求（commit id: 73215c）：部署级的头、超时与覆盖配置应用到每一类请求（决策、嵌入、生成各自之前有遗漏），单次请求自己的设置仍然优先。自定义工具调用之后，WebSocket 上的续接保持可用（commit id: a40c6d）——续接请求从已完成的响应输出接着走，不再断线重来。

绝大多数模型走 HTTP API，Claude Agent 提供方是个特例（commit id: f29e28，PR 58782）：它不直接调 Anthropic 的接口，而是经 Anthropic 的 Claude Agent SDK 启动用户本机安装的 `claude` 程序（Claude Code 的命令行），用用户自己的 Claude Code 登录（订阅、API key 或云账号都行）出 Claude 模型。规格文档（`specs/v2/claude-agent-provider.md`）把边界划得很清：opencode 只用公开 SDK，不坐在 claude 与 Anthropic 之间、不改它的请求，也不读 Claude Code 的已存登录；

在 PATH 上找不到 `claude` 时可用 `OPENCODE_CLAUDE_PATH` 指路。这套接法有三处值得记：聊天沿用 Claude Code 自己的系统提示词，上面只加一段"你现正在运行在 opencode 里"的短注，再叠上 agent 角色与 opencode 的指令源（AGENTS.md、技能、MCP 指引）；opencode 的工具以 MCP 桥接的方式交给 claude，名字统一加 `mcp__opencode__` 前缀（`packages/core/src/plugin/provider/claude-agent/tools/names.ts:6`），过长的名字换哈希缩短（`names.ts:8-13`），claude 若调了一个没桥接过去的名目，那是它内置的能力、与 opencode 无关（`names.ts:16` 的注释）；工具描述的长度限制同样交还给 Claude Code 自己处理（commit id: 4f815268a6）：opencode 此前按自估的 2048 字符上限截断 MCP 工具描述、还会把 subagent 清单挪到截断点之前保住可见性，这套自理逻辑整体删除——Claude Code 对自己桥接的工具描述怎么处理，由它自己决定；

每个会话一个长驻的 claude 进程，空闲 5 分钟停掉（`packages/core/src/plugin/provider/claude-agent/claude/sessions.ts:25` 的 `IDLE_MS`）。

启动前先查一次版本：太老的 claude 直接报错、提示 `claude update`——老版本会无视逐字提示的约定，把用户文本误当斜杠命令解读（`packages/core/src/plugin/provider/claude-agent/claude/probe.ts:21-31`）。Claude Code 自带两个"悄悄换方式"的行为也被关掉了：流式失败后转非流式重试（opencode 挂着等一步结束，永远等不到），以及安全分类器拦下请求时把会话切到另一个模型（选定的模型与实际跑的对不上）——隔离环境变量表里写死 `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` 与 `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK`（`packages/core/src/plugin/provider/claude-agent/claude/query-options.ts:18-19`，（commit id: 5e066a）、4f3156ab3c，PR 61067、PR 61069），规格文档把禁用理由与此前禁掉的工具搜索、advisor 工具并列（`specs/v2/claude-agent-provider.md:55-56`）。

Claude Code 在流里发的 `rate_limit_event`（订阅套餐的用量信息）此前收到即丢，现在记下来、在步的 `finish` 事件上以 `providerMetadata["claude-agent"].rateLimit` 带出（`packages/core/src/plugin/provider/claude-agent/language-model/convert-claude-stream.ts:19-20`、`:26`，（commit id: c8a473），PR 60879），想知道套餐用量从步元数据读、不用另去轮询。这条通道的边界随后又各修了一处（commit id: 993a28、51ce52546c）。

指令或工具清单变化此前会打断 claude 正在进行的工具调用：现在被移除工具的调用就地以"该工具已不可用"应答，parked turn（等工具结果的回合）被留着走完——打断它会让 Claude Code 把等待中的调用记录成用户拒绝（`packages/core/src/plugin/provider/claude-agent/claude/sessions.ts` 的 `parked` 判定与 `pending.expect` 应答）；后台压缩也不再停止运行中的会话——压缩只取只读快照，不需要停旧进程。

指令文件的发现也吸收了 Claude Code 的习惯（commit id: 782849）：项目目录里没有 `AGENTS.md` 时读同目录的 `CLAUDE.md`，全局 `AGENTS.md` 缺失时读 `~/.claude/CLAUDE.md`（`packages/core/src/instruction-discovery.ts:37` 的注释）。读取开关随之收敛为一个 `claude` 布尔（commit id: bd115f）：关闭它，项目级与全局级的 CLAUDE.md 一起失效——此前分属 `claude` 与 `claudeGlobal` 两个开关，只关一个会留下一半在读。

`baseURL` 覆盖解决的是自建网关的问题：提供方配置里的地址覆盖目录里每个模型自带的端点，不只覆盖你配置过的那些模型；按模型配置的设置在之后应用，仍然优先（`packages/core/src/config/plugin/provider.ts:90-96`）——自建网关的人配一次提供方地址，不会有哪个模型因为目录自带端点而绕过网关。

目录内容本身也有筛选开关。`OPENCODE_DISABLE_FREE_MODELS=1` 把 OpenCode 与 OpenCode Go 两个提供方里不收费的模型（`cost` 里没有任何一项输入价格大于 0）从目录里删掉，没有密钥时也不再自动列出它们（`packages/core/src/model.ts:95`，（commit id: aadd4d））；realtime（实时语音）、embedding（向量嵌入）、reranking（重排序）三类非对话模型不在模型清单里（commit id: df6fb9）。目录更新持续跟进新模型（如 ChatGPT 登录的模型目录先后加入 GPT-6.1 Terra（commit id: 4e982c）与 GPT-6.2 Sol、Astra（commit id: b7340e））。

对 Console（opencode 的云控制台）的依赖也在松绑（commit id: 7e42be、3346049996、e9540d35d4）：技能与 web 搜索的下载改为自己跟随重定向——Console 对技能下载回预签名存储重定向是常态，手动跟随上限 5 跳、认证头只在同源内保留（`packages/core/src/plugin/provider/opencode.ts:598`、`:609-633`）；配置请求加 5 秒超时、视为瞬态失败走缓存重试（`:553`）；发出提示词前不再等 Console——服务器端那条等待路径整个删除。

ChatGPT 订阅的上下文上限单独说，因为它是"电网部件从核心挪到插头"的一个样本：模型后端其实接受每个模型的完整输入窗口，但更大的请求多吃 ChatGPT 套餐的额度，这段逻辑从 OpenAI 提供方的内置代码改成了独立插件（`packages/core/src/plugin/provider/openai-context-caps.ts:1-2`，（commit id: 2a381f）），按套餐把窗口压到 OpenAI 的默认值（272k，`gpt-6.1-sol` 为 500k，更晚的模型沿用 500k）——不用 ChatGPT 订阅的人不加载这份逻辑。token 刷新失败时这套保障也照常生效（commit id: 3f19c9）：上限判定改读存储的凭据，刷新失败不拖累 sharing 检查。窗口默认值的来源随后也看价格表（commit id: 2d3a802741）：GPT 系模型经任何提供方按量计费销售时，输入窗口按该清单里第一档价格上调出现的位置推断——Codex 对直连 API key 的 Sol/Terra 新模型同样推荐 500k，同一条判定把两处来源合起来。Anthropic 侧补了一份对称的实现（commit id: ba07d23b2c，`packages/core/src/plugin/provider/claude-context-caps.ts`）：1M 窗口的 Claude 模型把窗口压到 432k——Anthropic 自己对这类模型的压缩点就是 367k（400k 工作窗口减去回复预留与缓冲），自动压缩保留 15% 窗口，432k 的 85% 恰好落在 367.2k；动机在注释里：1M 全开时每个回合都重发全部对话并按 token 计费，放任会话长到 850k，每步费用约为压缩点附近的两倍。

AI SDK 一层还新增了两个观察口。请求带 `includeRaw: true` 时，模型流按原序、在解析出的事件之前附带 `{ type: "raw", data }` 原始帧事件——`data` 是这一帧解析后的 JSON，这个包还没支持的新帧类型也能看见；默认关闭，非流式的 `generate` 忽略它（commit id: 937012）。`@opencode/ai/experimental` 下新加了实验的 Extraction API（commit id: b21b21）：从文本里按字段类型读出值——比如问总数，回答是一个数字或"输入没说"，而不是一段概率腔的对话；类型不匹配的输入不发送，目前只有 Cloudflare 的 Clairic 模型服务它。

**思考块跨请求重放，不再降级成正文**（commit id: 822594，PR 60498）。推理部件（模型"思考"的文字）随历史回发给模型时，不少服务商要求带签名——服务商对思考内容算的校验值，内容改一个字签名就对不上，用来防历史被篡改。此前的处理是：没有签名或被打断的思考块一律降级成普通文本发回，结果模型在后续请求里看到"自己想过的话"变成了对话正文，行为容易跑偏。现在分档处理：要求签名而确实没有的思考块整体丢弃，不再伪装成文本；不要求签名的模型（`qwen`、`minimax-` 开头）按原样发；Gemini 对签名丢失的重放用 Google 文档记载的固定标记 `skip_thought_signature_validator` 顶替（仅当该步还没有别的已签名工具调用）；Mistral 系则把最后一条没带工具调用的助手消息标成 `prefix`——这是 Mistral 的续写约定，告诉模型"这条是你自己说的，接着往下写"。

结构化推理细节的重放也看模型的声明（commit id: 079658）。OpenAI Chat 协议允许把推理文本装进自定义字段（配置里声明字段名）；声明了别的字段的模型，读推理在那个字段——早期回合的结构化推理细节（`reasoning_details`）与不透明值（`reasoning_opaque`）随之不再随消息重放，此前无论声明都重放（`packages/ai/src/protocols/openai-chat.ts:580-581`，同一提供方元数据键下的另一个模型同样受判定约束）。标量推理文本也不覆写 `reasoning_details`——那是结构化列表自己占的字段。

**错误有类型，界面才能说清"什么时候能再用"。** 以前的配额错误是一句面目模糊的"出错了"，用户不知道是额度用完了还是网络抖了、要等多久。结构化会话错误（`packages/schema/src/session-error.ts`）加了可选字段 `retryAfterMs`——服务商要求等多久再试，从记录失败的时刻起算。配额错误里，响应体含 `FreeUsageLimitError` 的被翻译成专门的 `provider.free-limit` 错误种类，带固定提示语（赠送额度用完，接自己的服务商、订阅 OpenCode Go，或换模型）和重置时间；赠送层没有"下次重置"的语义，Rust 界面与桌面端不再为它显示重置时间（commit id: 1b1651946b），桌面侧围绕它的展示状态随之大幅精简；

其他配额错误仍是泛泛的 `provider.quota`（`packages/core/src/session/to-session-error.ts`，（commit id: a9fa57））；`retryAfterMs` 对带这个字段的任何提供方错误都传递，不限于配额错误（commit id: 80b876）。TUI 据此显示赠送额度提示与重置时间、给出换模型的提示、不再弹失败 toast（commit id: 86a095）。厂商返回的"额度用尽"类错误也单独归了类：判定正则把 budget exceeded、usage limit、limit exhausted 这类说法识别为一种可分类的失败（`packages/ai/src/provider-error.ts:144`），不再是面目模糊的未知错误。拒绝（refusal）类也照此办理：OpenAI 的 `cyber_policy` 拒绝（commit id: bca1de）与 Gemini 的服务条款拒绝（commit id: a8dbca）都归为内容策略一类。ai 包这一层的错误分类还在加宽：Gemini 的 MALFORMED_FUNCTION_CALL 这类流中错误归为可恢复的 incomplete-stream，续写接得上，Interactions 路线的错误也各自归了类（commit id: c626de，`packages/ai/src/protocols/gemini.ts`）；

输出被截断时优先报"到了 token 上限"，而不是难以定位的 schema 解码错误（commit id: e98d01）。分类的结果也有了统一的读法：此前调用方要自己挖 `reason.http.status`、自己从响应 JSON 里猜厂商错误码，现在 `AIError` 直接给四个 getter（`packages/ai/src/schema/errors.ts:173`、`:178`、`:187`、`:197`，（commit id: 97a71f），PR 60808）——`status` 读失败响应的 HTTP 状态；

`code` 按各家习惯翻找厂商错误码，顶层 `code`、AWS 的 `__type`、`error.code`、Google 的 `details[].reason` 这十几个候选位置集中在 `packages/ai/src/utils/provider-codes.ts:7-9` 起的 `providerCodes`，AWS 的 `x-amzn-errortype` 头另有处理；`retryAfterMs` 取服务端"过多久再来"的指示；

`isRetryable` 把原先的独立函数并进来（`provider-error.ts:87` 只剩一句委托）。"请求级重试"一节讲的挑着重试，对外就靠这一个错误对象说清。错误分类随后又细了两层（commit id: 2d5e78f059、491b0b8f6c）：模型输出损坏单独归类——新增 `InvalidProviderOutputError` 带 `incomplete-stream` 分类（`packages/ai/src/schema/errors.ts:129`），与网络错误分开、调用方可以针对性处理；超时也分域——`TimeoutScope` 标明是等响应头、等下一个内容块、整个请求还是轮询任务超了期限（`errors.ts:262`）。工具输出破坏自己声明的输出 schema 视为工具缺陷，直接让整轮失败（`packages/ai/src/tool-runtime.ts:26`），此前会把错误字符串当工具结果回给模型继续跑；`ai.text` 在答案被输出上限或内容过滤器截断时失败而非静默返回半截（`packages/ai/src/text.ts:167`）。

**费用与额度成了核心的一等数据**（commit id: 4cba1b、e42f6d1016）。四个协议实现（anthropic-messages、gemini、open-responses、openai-chat）都会记录厂商上报的费用；新加的 Console 接入（`packages/core/src/console-access.ts:4`，默认指向 `https://opencode.ai/console`）从 `server.usage` 拉取订阅额度（`packages/core/src/usage-limits.ts`）：滚动、周、月三个窗口的用量表（百分比、是否已受限、何时重置）与按模型的花费。TUI 里能看到限额（commit id: 5e4aa5），会话零花费时也显示 Go 额度（commit id: 9109bc）；

额度数据不进消息与会话记录（commit id: de284d）——账目是账目，对话是对话。模型接入也添了一条不走个人密钥的路：GPT-Live 经 OpenCode Console 连接提供，不需要用户自己的 OpenAI key（commit id: 3330b3）。

**OpenCode Go 的订阅入口进了客户端本体**（commit id: ee7857ea7c、0ed5ab5c8f）。此前 Go 订阅只在 Console 网页售卖；桌面与网页端现在有原生的开通流程，全程一个显式状态机（`packages/app/src/onboarding/go-machine.ts:7-30`）：设备码登录每 500 毫秒轮询、总时限 10 分钟；登录后查用量 15 秒超时；checkout 页聚焦时每 3 秒、失焦每 15 秒查一次，3 分钟无进展显示慢速文案、30 分钟判定停滞；模型目录同步最多等 8 秒；连续 3 次用量读取失败结束等待；登出应答只重试一次、不再循环。放量与止损各有一条线：按安装 ID 分组 A/B、仅桌面参与（commit id: 8f354321a5），`go_onboarding` 控制呈现，`desktop_go_onboarding_kill` 只强制对照组的界面、客户端上报的分组保持不变（`packages/app/src/onboarding/arm.ts:91`，commit id: e1a6874454）。订阅失效的付费墙错误也说清了（`packages/core/src/session/to-session-error.ts:54-58`）：Console 对过期、暂停或终止的 Go 订阅以 403 加元数据里的理由拒绝，客户端解码为 `GoRefusal`、归为 `provider.go-access` 会话错误——模型与用户看到的是订阅状态需要续订，该换凭据。区域限制随后接进了两处：开通订阅后，Rust 界面的开通对话框跳过当前工作区区域不允许的 Go 模型（commit id: d8ac8758ea）；应用侧自动选择 Go 模型时同样只在区域允许的清单里挑（commit id: d58ab5d78c）。接入面上还有几笔（2026-11-01 前后合入的 ai 包批次）：Azure Messages 路线接入了 Foundry 上托管的 Claude 模型，鉴权用资源密钥作 `x-api-key` 头（`api-key` 头会被拒，（commit id: 5434c1），`packages/ai/src/providers/azure.ts:82-84`）；Foundry 路线的 Claude 随后打开提示词缓存——此前 Azure 提供方的两份实现（TypeScript 与 Rust）都把 Claude 的缓存头排除在外（commit id: 5fb9e3604f）；

不需要密钥的提供方可以声明 `apiKey: false`，没配凭据也照常入列（commit id: 12f7e1）；结构化输出不再要求单独的 API 形状，`generate`、`stream`、`loop` 直接吃 schema 参数（commit id: e8238b）；每个提供方 API 有了自己的命名方法，排错时call stack里看得出走的是哪条路（commit id: a55186）。ai 包的流里此前混着两种"事件形式的错误"：`provider-error` 与 `tool-error` 装成普通事件在流里流过，读流的一方既要处理 Effect 的错误通道、又要按事件类型判断失败。两种事件类型已经从 schema 删掉（commit id: 01276f，PR 60812）：厂商失败让流直接以 `AIError` 失败收场，工具失败变成一个错误形态的 tool-result 事件——模型看得到、读流的一方不用单判。每一步以自己的 `step-finish` 收尾，整个循环以一个 `finish` 收尾，`finish` 带最后一条助手消息与跨步累加的 usage（`packages/ai/src/schema/events.ts:289-293`）；

企业身份登录进了一等配置（commit id: 7dd7f48bef、97d74beb6b）。公司把模型流量放在网关后面时，员工此前只能粘贴共享的 API key；现在配置里新增顶层 `identities` 映射，每项两种形态——`oidc`（按 issuer 自动发现端点，授权码加 PKCE，浏览器回环登录，`offline_access` 自动续期）与 `command`（运行一条公司内部命令打印令牌，无过期则缓存 5 分钟、到期前 30 秒重跑，`packages/schema/src/config/identity.ts:14`、`:41`）。模型 provider 与远程 MCP 服务器都按名字引用一个身份；发送侧的实现是 header 占位符——header 值里的 `{identity:<id>}` 在请求时替换为当前令牌（`packages/core/src/identity.ts:300`），后续修复保证令牌只进引用了该身份的那个头。一个人在 `/connect` 登录一次，所有引用该身份的 provider 与 MCP 服务器同时可用；IT 可以经托管配置或 `/.well-known/opencode` 清单端点下发这套配置（`packages/core/src/wellknown.ts:13`）。两个内置 provider 插件随后接上：LiteLLM 网关支持浏览器 OAuth 或环境变量登录，登录后从代理拉部署列表、把 `model_info` 里的上下文长度、工具/视觉/推理支持与价格映射成模型目录条目（commit id: 278c16f01b）；Google AI Ultra 订阅把 Gemini 跑在用户的订阅配额上——桌面客户端 OAuth 加 DPoP 登录，月度配额耗尽与每分钟限流分开识别，只有 5 分钟以上的重置时间才当作配额重置提示（commit id: 55c47dbd01，`packages/core/src/plugin/provider/google-ai-plan.ts:441`），登录开关在区间内反复三次后转为常驻功能（commit id: 724b2daecf）。这套企业身份能力随后从实验转正（commit id: 42457bb01f）：`identities` 与 `litellm` 键从实验注册表移除，公司登录与 LiteLLM 网关成为正式功能；登出时同步清掉 LiteLLM 拉取的模型（commit id: 4d511bf844），身份提供方出错时明确提示用户自行取消（commit id: 301391b9f0）。identity 的覆盖面随后补齐三处：Azure 与 Vertex 的请求带上 identity 令牌（commit id: 6665320508，`packages/ai/src/providers/azure.ts`、`google-vertex.ts`）——这两家的鉴权头此前不吃占位符替换，公司身份的流量到不了它们；公司登录后 Azure 提供方保持在目录里（commit id: 6d89a1b581）——公司网关接管 Azure 模型流量后，清单不再把整家提供方隐藏；配置了身份但还没登录的集成向界面报告"需要登录"状态（commit id: 8fcfd56fc3，`identity_status` 旗标，配置可开关），首次配置公司网关的人直接看到哪里还差一次登录。identity 机制随后又收紧了五处。`command` 形态身份的输出校验从严（commit id: 0a8e14ebf6，`packages/core/src/identity.ts`）：命令输出可能藏着密钥，超过 1 MiB 被截断的输出直接判失败、只报告状态；`expires_at` 写法既非 ISO 8601 也非 Unix 秒时拒绝、已过期的令牌不进缓存。发现请求与聊天请求带同一套身份头（commit id: 277325d942）——目录发现此前不带身份头，网关后面看见的模型清单与聊天时用的对不上。令牌续不上时引导重新登录（commit id: b2053ba69c，`packages/core/src/credential.ts`）：OIDC 刷新失败不再沉默失败，集成转入需要登录状态。网关的发现缓存不再遮住已吊销的密钥（commit id: e1a8a3ea5a）：kong、litellm、bifrost、portkey 四家网关提供方在认证失败时作废缓存重新拉取，IT 吊销一个密钥后目录不再靠旧缓存硬撑。MCP 服务器跟随自己引用的身份（commit id: f2b812b63d，`packages/core/src/mcp/index.ts`）：身份的配置变化传播到引用它的服务器，重连与凭据状态随之更新。媒体侧的入口也齐了一排（commit id: 1e6e8dc1ce、3746faa4ef）：AI SDK 新增语音合成、转写与 OpenAI decision 入口，统一走与文本相同的执行器与错误体系；core 侧视频生成是有状态任务——任务队列、轮询与产物写入磁盘经 LeaderLease 保证单实例执行；输入侧按文件头魔数嗅探媒体类型并校验内联 base64（`packages/core/src/mime.ts:50`），附件、文件读取、存储三处的类型判断因此一致。server 侧随后补了两个路由（`packages/server/src/handlers/generate.ts:66-77`，commit id: bc1dbdf145、6eefd4e929）：`generate.speech` 与实验的 `generate.transcription`，speech 覆盖 xAI 与 Zen 的语音模型；voice 的实时连接支持自定义与 Console 提供方，OpenAI key 不再遮蔽其他选择（commit id: 946a7522f4）。语音合成随后把语言参数发到推理端（commit id: 5f6b4ad6ee）：OpenAI 语音协议带上 language 字段，TypeScript 与 Rust 两份实现同步。网关提供方与手写提供方的相处也理顺了（commit id: 00e7f61047）：网关版本（gateway-flavored）的 kong 与 litellm 内置提供方上线后，用户手写的同名提供方会因合并顺序丢掉自己声明的包名与鉴权形态；provider 文档折叠时保留最后一个声明的 package，手写的 kong/litellm 提供方按 OpenAI 兼容包继续工作，键不再只认网关形态。网关家族随后添了 Bifrost（commit id: 449b55f97b，`packages/core/src/plugin/provider/bifrost.ts`，约 500 行实现加 688 行测试）；bifrost、kong、litellm、portkey 这批网关提供方在目录首次发现之前就以正式名字入列（commit id: 4b345b5d4f，`packages/core/src/provider.ts`）——插件或配置添加、自己没带名字的提供方，名字此前只能用它的 ID，现在从共享同一 ID 的集成取名字。视频生成支持 `experimental.video_generate.duration` 默认值（commit id: 03393ebc61）——配置了默认时长的部署不必每次在提示词里写秒数。

新增 `ai.collect` 把 `stream`/`loop` 的事件流折叠成一个结果——text、steps、messages、usage、finishReason、object（`packages/ai/src/index.ts:150-151`）。core 侧随之变简单：步的溢出判断不再靠流中事件拦一条失败，改为流失败后检查失败原因是不是上下文溢出（`packages/core/src/session/runner/step.ts:162-167`）。"模型与工具来回"的循环也从 `llm.ts` 拆成 `loop.ts` 里的一组纯函数，步与步之间的判定第一次有了独立出口并被测试固定（`packages/ai/src/loop.ts:18-23`、`packages/ai/test/loop-steps.test.ts:33`，（commit id: f4ec15），PR 61005）：一步以输出顶到上限结束时不再续跑，哪怕截断落在工具调用中间；

调了 `answerTool`（结构化输出的回答工具）即步终，即便同一步还调了别的工具；提供方自己执行的调用跳过、不由客户端重放；模型给出非法 JSON 参数时以空对象重放这次调用、把错误原文带给模型让它改；调用方强制的 `toolChoice` 只作用于第一步，回答工具的强制除外（`loop.ts:66-68`）。`ai.request` 现在返回纯对象，改字段用展开写法、`LLMRequest.update` 移除（`packages/ai/README.md:933`，（commit id: a24a23），PR 60968）。

ai 包的数据模型与传输层各收拢了一层。消息类型从"一个大类带 role 字段"拆成 System、User、Assistant、Tool 四个类，`Message` 成了它们的联合类型，每个角色允许携带的内容部件集合随之变窄——system 消息只带文本与 effort 部件——各协议翻译器不必再防御性地处理无关角色的字段（`packages/ai/src/schema/messages.ts`，（commit id: 0988cb）、e387bde030，PR 61195、PR 61196）。headers、fetch 实现与超时合成一层 `TransportOptions`，路由默认值直接继承它，同一路由的每次请求共享同一套传输配置，不再逐项零散合并（`packages/ai/src/route/client.ts:107`，（commit id: 8b038f），PR 60970）。

文件输入也放宽了：消息的 media 部件、图片输入、决策的 media 部件都接受 `Uint8Array`、`ArrayBuffer`、`URL`，或一段 data URL、http(s) URL、base64 字符串；字节与 base64 按文件头（magic bytes）嗅探媒体类型，嗅探不出就要求调用方显式传 `mediaType`（`packages/ai/src/media.ts:308`，（commit id: c3c553），PR 60963）。计费口径上修了一处 Gemini 的少算：Gemini 上报的 `promptTokenCount` 以缓存子集为内部项，而工具调用引发的第二轮提示词（`toolUsePromptTokenCount`）是额外计费输入，此前没算进用量合计，现在计入；一条回答被拆成多段续传时保留首段请求的输入计数，避免重复累加，完整口径留在 provider metadata 里（`packages/ai/src/protocols/gemini.ts:501-514`，（commit id: d1dec5），PR 61484）。音频与视频文件本身随后也能读了：按文件头嗅探出 audio 与视频类型（commit id: 08288c9b32）之后，输入能力包含它们的模型可以直接把文件内容读进请求（commit id: c9b95e762c）——此前只有图片走这条路；存储侧的媒体分类按裸 MIME 类型判定，不吃文件名里可能出错的后缀（commit id: 2014096611）。多模态输入随后补齐了几条协议路线（2026-12-13 批次）：Chat Completions、Mistral 与 Meta Responses 三条路线编码内联音频（`input_audio`，Mistral 的内容编码抽成独立模块，commit id: abe5848610）；Cohere Chat 的工具结果里可以带图片（commit id: cc5842283d）；Bedrock Converse 支持视频输入（commit id: 991bdd4106）与音频输入（commit id: 78270374c0，媒体编码工具 TypeScript 与 Rust 两份实现同步更新）；OpenAI Responses 系的图像部件不带 detail 时按默认档发送，两次各打各的默认值此前会让同图两路由生成不同请求（commit id: ad226d45a2）。

ai 包的公开面随后整体重排（2026-12 上旬合入的重组批次，属破坏性变更）。Route 与 Effect 风格的调用面废弃：四个协议家族各以一个 Api 值描述（commit id: 9522904、a988781、47a7f1b、40b51a9，PR 67692-67696），提供方从 Route 对象改成普通函数、Route 删除（commit id: 793fe4f）；对外 API 从 Effect 换成 Promise（commit id: 71e0901），LLMClient 并进单一的 AI 服务（commit id: ecdd4d8），LLMEvent 更名 StreamEvent（commit id: 77895b9）。导出按包内路径重新划分——`.`、`./apis`、`./effect`、`./experimental`、`./internal`、`./providers/*`（commit id: 7ac5520、be6e4c0），core 自己也不再从 `/route` 与 `/protocols` 取东西。错误类型第一次有了公开的种类（commit id: 4ce7c70）；结构化输出与工具的输入输出 schema 都接受 Standard Schema（commit id: 904f6e4、0edead7）；服务商专属选项的键从 providerOptions 改名 native（commit id: 6868da2）。行为面上有两笔值得记：思考块严格按端点流出的原样回发，重排与重编码都不做（commit id: 2ed060d）；图像、视频与语音转写共用同一个作业形状，各模态的用量合在一条 Usage 上（commit id: f3fde68、416916e、eed42a36）。内容过滤类失败的分类也补了：`sensitive_words_detected` 归入内容策略拒绝（commit id: ccfb851），重试钩子得以接管内容过滤式的 finish（commit id: 3a3ad4d），Anthropic 回退时上下文大小保持（commit id: 0252a56）。这批重组随后又收了两步（2026-12 上旬）。每一类模型此前各有自己的记录形状，现在全部模型——对话、图像、视频、决策——共用一个普通 Model 记录，provider 访问器从一张 kind 映射派生（commit id: 0dd5b3568b，116 个文件、净删约 500 行）；认证搬进提供方自有（provider-owned auth），Secret 类型自带自我屏蔽，序列化与日志里只见掩码（commit id: e065beb8e7）。models.dev 的目录数据直接打进 providers 包，离线也能解析模型能力（commit id: 4ce9196f15）；Google 读取 `GEMINI_API_KEY` 环境变量（commit id: b1134be8f3）；没有语言 API 的提供方不再暴露 `model()`（commit id: 7321660a79）。

面向 v1 的接口收拢随后继续，仍属破坏性变更。主入口只返回 Promise 与 AsyncIterable，Effect 类型从公共面移除并由类型检查强制，需要 Effect 的调用方走 `@opencode/ai/effect` 的同名入口（时长选项按 Effect 的 Duration 语义）；`AI.make` 创建的客户端可 `dispose()` 或经 `await using` 释放（commit id: eefa2a8840）；错误类收敛为 `AIError` 的静态成员（如 `AIError.Incomplete`）并携带失败原因；`ai.object`、generate/stream/loop 的 structured output 选项与 `@opencode/ai/internal` 入口删除，`openaiCompatibleResponses` 并入 `openaiCompatible({ baseURL }).model(id, { api: "responses" })`（commit id: 1552575bee）。行为面上两笔：`ai.text` 只收纯输入，finish reason 非 `stop` 一律以 `AIError(Incomplete)` 失败并附上已生成的部分输出（commit id: 0648721ec2）；字符串工具结果默认编码为文本。自定义协议有了正式入口（commit id: 3d9e6d9b8b）：`Api.make` 用一个 async generator 就能定义一门自定义语言 API（`packages/ai/src/api.ts:311` 的 `Custom` 接口），没有 codec 与端点假设；38 个 provider 函数的包导出改为脚本生成、lint 里检查一致（commit id: dfc4da2c28）。

**OpenAI Responses 的前沿协议面逐块接进来。** 异步工具（commit id: 3a96762599）：声明 `async: true` 的工具在协议与模型都支持时原样发送——先回一个 running 占位结果，后续 tool 消息补终值；不支持的路由把占位结果折叠回普通调用，历史在每条路由上都保持有效（`packages/ai/src/async-tools.ts:19-23`）。Responses 的 WebSocket 走池化长连接（commit id: ac163f8a07）：每会话一条，55 分钟轮换（避开 OpenAI 的 60 分钟连接上限），入站帧上限 16 MiB，连接失败或帧超限回退 HTTP，闲置 socket 到点关闭（`packages/ai/src/route/transport/websocket-pool.ts:63`）；core 自己的会话 WebSocket 传输也迁到这个池上（commit id: 1f50a3509d）。持久推理是实验能力（commit id: 6aa57b1613）：`native.experimental.persistentReasoning`，deadline 当前只接受 `"24h"`（`packages/ai/src/protocols/openai-responses.ts:47-52`）——请求不带 effort、附加一个托管时钟工具、拒绝 `truncation:"auto"`，时钟调用等四种 item 作为 provider 执行的调用整体保留，供无状态重放。core 侧给 persistent variant 配了两块支撑：指令本身进会话上下文（commit id: 246406ac53，`packages/core/src/plugin/provider/openai.ts`）——模型 variant 是 persistent 时，会话指令里写入 `openai.persistent-mode` 键的指令条目、关闭时移除，开关状态作为持久、有序的更新到达模型，压缩后仍在；deadline 与时钟另有提醒机制（commit id: 5b0d2b4e01）——24 小时的回合 budget 每 12 小时续期一次，deadline 与当前时刻以隐藏的合成消息记录、出站时改写成 developer 消息，每条提醒携带它之后的状态，最新一条在压缩、重启、重载后仍然有效；实现注释自认这是临时的权宜做法，正式机制已在计划中。零散能力各一条：音频输入作为 data URL 的 `input_audio`（commit id: 0145b9a971）、托管 `video_read` 工具（commit id: 74caeeb1f1）、reasoning delta 原样转发（commit id: 1ae3b92bb4）。

可移植的生成参数也收拢成一层（commit id: 9a3f03）：maxTokens、temperature、topP、topK、frequencyPenalty、presencePenalty、seed、stop 这八个各服务商通用的采样参数，统一放在文本请求、模型默认值与路由默认值的顶层（`GenerationOptionsFields`，`packages/ai/src/schema/options.ts:135`）；一个扁平记录里哪些键属于这组通用参数、哪些属于服务商专属选项，由 `GENERATION_KEYS` 集合拆分——调用方不必再为每个服务商手工分流。

HTTP 中间件（包在 provider 请求外面的函数，能改请求头、看原始响应）的作用范围也放开了（commit id: 367d24）：调用方可以把中间件挂在一个作用域上，作用域内发出的每一次 provider 请求都经过它，模态不挑——视频、图像生成这类异步媒体操作的提交、轮询、取结果、取消四类调用全部覆盖。执行器级的中间件包在最外层；请求执行期间作用域被清空，中间件自己发出的请求不会被再包一层（`packages/ai/src/route/executor.ts:266-270`）。

**回答断在半截会自动续上**。两类情况都会接着要：一是模型输出顶到单次回复的 token 上限（回答太长被硬切断），运行时带着已有内容再发一轮请求把剩余部分接回来；二是 Gemini 的传输层把一条回复拆成多段返回的情况，各段也能拼成一条完整的回答。提供方（provider，一家模型服务商的接入配置）支持提供方级别的 `compatibility` 兼容性选项，原先设置提示词缓存键的 `setCacheKey` 写法迁移了进去；Anthropic 的缓存断点（cache breakpoint，提示词缓存里"从这条标记往前都算命中"的位置标记）可以用 `compatibility.cacheFormat` 来配置。断点的默认放法（`cache: "auto"`，`packages/ai/src/cache-policy.ts:5-12`）放四处：最后一条工具定义、第一与最后一条不同的系统部件、对话尾部——前三处让工具、基础 agent、项目这几段前缀可复用，尾部断点每次工具结果之后前移，长时间运行时最近的对话前缀也能复用。手工放的断点保留并占用四断点限额，auto 只填剩下的槽位；

断点只放在可缓存的部件上，`compaction`、`effort` 这类部件跳过（commit id: ab249a）。策略按上游区别对待（`cache-policy.ts:70-72`）：OpenRouter 和 Vercel AI Gateway 后面除 Anthropic 与阿里 Qwen 之外的上游不用断点也缓存；Gemini 只认最后一个断点，尾部断点会让每一步都写一份新缓存、比不放还贵；Qwen 忽略工具定义上的断点，把工具和系统提示词一起缓存。缓存寿命也可以随请求声明了（commit id: 900770）：`cache` 传对象时给 `{ ttl }` 一项，自动放置照旧、外加声明的寿命——时长用 models.dev 的 duration 格式（`5m`、`1h` 这类，也接受毫秒数）。寿命标记的放置位置按协议分两路：认内联标记的协议（Anthropic 系、Meta）把寿命放进每个 cache_control 标记；

OpenAI 隐式缓存、Gemini 这类忽略内联标记的协议走请求级选项（`requestTTL`，`packages/ai/src/cache-policy.ts:47`），Vercel AI Gateway 的 Responses 路线由此把顶层的 `cache_ttl` 发出去。

**缓存的寿命还催生了一个保活插件**（commit id: 6f2ecd，PR 60969）。提示词缓存有寿命，过期后同样的前缀要重新计算——内部插件 `opencode.warming`（`packages/core/src/plugin/warming.ts`，`internal.ts:269` 注册，默认关）定期给空闲会话发一条保活请求：临时追加一条用户消息"只回 OK"，不准入、不写历史、不派工具，只是让服务端把前缀缓存续上。间隔默认 4 分钟、会话保活总时长默认 30 分钟（`warming.ts:14-18`）；

间隔可设 `interval: "auto"`，按模型缓存寿命（cache.ttl）的 90% 取值——保活请求赶在过期之前发出（`packages/schema/src/config/warming.ts:10-14`、`warming.ts:169-173`），没配 ttl 的模型 auto 不预热（`warming.ts:42-43`）。节奏可以按提供方或模型细调（commit id: 296074，PR 60025）：不同模型的缓存寿命与费用差得远——只给贵的前缀保活、本地模型不开——所以提供方或模型的 `cache` 设置里多了 `warming` 一项（布尔或 `{ interval, duration }`，`packages/schema/src/provider.ts:70-73`），覆盖顶层的 `warming`（`warming.ts:24`）；

解析不了的设置记警告并退回顶层设置，保活钩子从不拖垮它挂上的请求（`warming.ts:26-32`）；保活提示词只在顶层可设，模型级设置只改节奏（`warming.ts:35`）。ttl 与 warming 声明在同一处模型元数据里，与上一段请求实际用的缓存寿命读的是同一份——保活节奏和缓存过期因此天然同源，不会各说各话。保活的运行时随后重写过一轮（commit id: df54d0、039765b033、f7a0684bee、183007831d）。每个被保活的会话有自己独占的循环（`packages/core/src/plugin/warming.ts:85` 的 `FiberMap`），真实请求到来时替换掉循环、间隔与窗口重新起算（`:150-152`）；

`interval: "auto"` 改为读模型元数据里的 `cache.ttl` 取九成（`:64`），没有 ttl 的模型回退到略短于 5 分钟的 4 分钟（`:36`）——此前 auto 只在配置里认 ttl；计时的起点从"上次保活完成"改为"上次请求或 ping 发出"，缓存的寿命从发出那一刻起算（`:97-100` 的注释与 `expires`）；请求进行期间 ping 改为等请求结束、且不超过缓存剩余寿命（`:105-113`）；

一次 ping 若写大于读——重写了缓存而不是续上——本会话的保活就此停止（`:125-129`，报告 cache read/write 两个数），之后真实请求重新开始预热。

**模型清单**（市面上有哪些模型、各自的上下文上限、价格、能力）来自 models.dev 这个公共目录。运行时的获取策略（`core/models-dev.ts`）很完整：优先读本地缓存（5 分钟有效）；缓存过期就加**跨进程文件锁**（Flock，防止同时开多个 opencode 时重复下载或写坏文件）去拉取，写入用"先写临时文件再改名"的原子方式；拉不到就用构建时打进程序的快照保底；支持用环境变量换数据源或完全禁用联网。后台还挂着一个每 60 分钟的定时刷新；刷新结果广播到整个服务器，所有实例（一个进程管的多个项目目录）同时看到新目录，不是只有触发刷新的那个（`core/models-dev.ts`，（commit id: 5a36ee））。一次目录获取的完整决策是：

```mermaid
flowchart TD
    NEED["需要模型目录"] --> CACHE{"本地缓存<br/>5 分钟内有效？"}
    CACHE -->|"有效"| USE["直接用"]
    CACHE -->|"过期"| LOCK["加跨进程文件锁（Flock）<br/>防止多个 opencode 重复下载或写坏文件"]
    LOCK --> FETCH{"拉取 models.dev"}
    FETCH -->|"成功"| ATOMIC["先写临时文件再改名（原子替换）"]
    ATOMIC --> USE
    FETCH -->|"失败（断网等）"| SNAP["用构建时打进程序的快照"]
    SNAP --> USE
    BG["后台每 60 分钟定时刷新<br/>结果广播到全部实例，不止触发者"] -.-> CACHE
    ENV["环境变量可换数据源或禁用联网"] -.-> LOCK
```

**快照养护从定时任务改成了发布时抓取**（commit id: 5ae201、d5bb993278）。此前的养护是 GitHub Actions 定时任务（每天 12:00 UTC 在发布分支重新生成内置快照文件，工作流 `.github/workflows/models-snapshot.yml`），2026-10 下旬连同 stats/containers 工作流与 OpenCode GitHub Action 一起移除，快照短暂成为"打进程序之后就没人更新"的静态文件。随后发布流阈值补上了新养护：每次发布先抓一次 models.dev 目录（`packages/core/script/update-models-snapshot.ts`，拉不到时保留仓库里现有的快照），抓到的目录作为构建产物传给各构建作业，以 `OPENCODE_MODELS_SNAPSHOT` 环境变量打进程序、取代仓库里的静态快照；构建出的二进制还要过一道冒烟校验（`packages/cli/script/catalog-smoke.ts`）——解码并归一化打包副本，模型总数不得低于一个下限。下限不是要求相等：防的是错误页，或一个仍能解析成功的小对象被当成完整目录。目录读取本身也多了新源（commit id: 65096c）：可以从实验 v2 API 拉目录并转成 v1 形状，只解码 opencode 读的字段，单个模型不合形状就跳过、不拖垮整个目录；打包时丢弃 opencode 从不读的模型字段让副本保持小，其余字段（包括 models.dev 以后新加的）按发布原样保留。快照的体积与解码成本随后各压了一刀：打包副本在构建期预编译并 gzip 压缩（commit id: e673cc），运行时解压即用、不必每次冷解码原始 JSON；解析出的目录跨刷新与查询复用（commit id: 095d86），`refresh` 与 `get` 不再各解一份。运行时获取目录的策略不变：本地缓存 5 分钟、跨进程文件锁、拉不到退回打包副本、后台每 60 分钟刷新。

目录的健壮性与来源随后各进一步。缓存损坏不再拖垮启动：KV 读取支持 `onInvalid` 回退值，目录 JSON 解析失败只影响那一行、返回回退值（`packages/core/src/kv.ts:28`，目录侧的用法在 `models-dev.ts:1085`，commit id: 0530f79670）；畸形的定价数据不再让启动失败（commit id: cce5bbb769）。内置 provider 包注册表改为脚本从 `@opencode/ai` 的包导出生成（782 行的 `provider-packages.generated.ts`）并在 lint 里核对，`@opencode/ai/providers/*` 的旧路径经别名映射保留（`packages/core/src/provider-packages.ts:14-18`，commit id: 071909ccfe）。目录刷新从人工改为 CI 每日开刷新 PR（commit id: 34a129067e），同一 PR 同时生成 TypeScript 与 Rust 两份目录拷贝并互相校验（commit id: d8e8b2ce54）——两份实现共用一份目录，拷贝之间不一致在 CI 上就被发现。

**模型清单开始按类型分层。** 此前目录一律排除非对话模型（realtime、embedding、reranking，见"模型接入"）；现在模型带类型字段，协议可以按类型请求清单——像事件过滤那样列出"所有图像模型"，只挑会话模型的解析逻辑够不到这些条目（commit id: ae876e）。目录提供方随之新增 image 与 decision 两类入口（commit id: b2e4c7）；配置里的自定义模型也能声明类型（commit id: a697f5）：`models` 下给自定义模型配 `type`（如 `"image"`、`"document"`）就按该类型入清单，不配默认按 chat。媒体入口随后新增第三类：视频生成（commit id: 5eac28）。`VideoModel` 是队列式路由（`packages/ai/src/video.ts:23` 的 `QueuedRoute`），操作分四步——start 发起、status 查进度、result 取结果、cancel 取消，参数带画幅比例（`16:9` 到 `auto`）、分辨率（480p 到 4k）与时长；

提供方入口有 Google Gemini Omni、MiniMax、Seedance（火山引擎与 BytePlus）、OpenRouter、xAI 各一套协议模块，早先的 Veo 与 Runway 两套旧协议移除（commit id: 85a043）。MiniMax 的文本生成视频请求没带画幅比例时补一个默认值，不再被服务商以缺参数拒绝（commit id: d33b57）。xAI 视频任务的进度与取消各补了一块（commit id: dc4ba4223f）：任务状态带排队位置与预计等待、渲染阶段带步进计数（第几步/共几步），DELETE 调用接进取消——等待中的任务在界面上看得见自己排在第几位，也能在中途停掉。模型请求的传输也补了一块：提供方可以配客户端证书（commit id: 908d14）——`withTls` 把 `http.tls` 配置经 CurrentTls 服务附加到每个模型请求（`packages/ai/src/route/executor.ts:268-269`），只加在提供方请求的发送处，经同一执行器的普通下载不携带证书。响应头的等待上限分了型（commit id: 7badd5）：Gemini 与 DeepSeek 的模型放宽到 10 分钟——这两家的深度推理模型首字前的思考时间远超普通 HTTP 超时，窄了会误杀正常请求。

**stats 包**是它家云上的统计服务（嵌套的小 monorepo，分 app/core/server），查询用的是 Cloudflare 的 R2 SQL 服务，有两处讲究的代码（`packages/stats/core/src/r2-sql.ts`）：查询按游标分页（每页 1 万行，超了报错而不是默默截断）；每页的获取单独包了重试，注释写得很直白："只重试这一页；一次瞬时超时不该丢掉整个展示窗口的回填"。重试条件精确到错误码：R2 的临时错误码 40005、HTTP 429、以及一切 5xx 才重试，最多 2 次、间隔从 5 秒起指数增长；语法错误、认证错误一律立刻失败。

Claude Agent 提供方随后补上了账户轮换（commit id: 789f31、3f51686f20）。`configDir` 设置允许指定多个 Claude 配置目录，这些目录传进 worker 与同步记录，会话文件按目录归属读取；配置目录不少于两个且没有 API key/token 时，按会话记住上次成功的目录，请求遇到限额且尚未输出任何内容时切到下一个目录重试，已经输出过的请求不再重试（避免重复输出）；侧调用沿用父会话的目录、不移动父会话，目录顺序从会话记录的位置开始环形轮转（`packages/core/src/plugin/provider/claude-agent/claude/accounts.ts:20`、`:72`）。轮换的前提是"限额错误发生在输出之前"才安全，所以首批消息必须缓冲；多目录带来多份会话文件的同步成本。模型 ID 的可用性也保留了（commit id: 908ea3）：Claude Code 改名后旧 ID 不删除，标记为 hidden 并以 deprecated 状态保留，已有会话继续可用，同一 `resolvedModel` 的新旧 ID 共享上下文窗口。会话删除时中断对应 Claude 进程与 idle 计时器并移除持久记录（commit id: aaa9bf），启动等待从 30 秒提高到 60 秒（commit id: 6baeeb）。订阅登录下模型清单补齐 family 字段（commit id: ff800c7e5a，`packages/core/src/plugin/provider/claude-agent/provider.ts`）——模型族标注到位后，按 family 判定的目录变换（比如 1M 窗口 Claude 的压缩上限）对订阅模型同样生效。上下文窗口的量测时机随后从"完整检查才有"扩到聊天启动与模型切换（commit id: 223b685f43）：聊天开始或切模型时，用运行中的进程在后台量所选模型的容量（1 秒超时、不挡提示词发出），量到的窗口按 `resolvedModel` 更新目录；量测前还把 shell 里可能残留的 `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 一并清掉——这个变量即使关了 Claude 自己的自动压缩也会压低它上报的容量，量出来的窗口会偏小。目录里查不到窗口的模型，回退值从保守默认改为 1,000,000（commit id: ce949a59ca，`provider.ts` 的 `limit`）——Claude 系的真实窗口只会更大，按小窗口提前压缩白白浪费上下文。

Google Interactions 协议支持跨请求续写（commit id: d20509）：服务端可能返回 `requires_continuation` 与 `continuation_token`，客户端带同一个 token 重新发起流式请求；每一跳的输出块 ID 加 hop 前缀避免冲突；用量按跳聚合，输入只取首跳（上下文被重复计费），输出与思考 token 求和，provider metadata 里记录 `requests` 与各跳原始总量；连续三次无进展的重连后放弃，与 Google 官方 SDK 的行为一致（`packages/ai/src/protocols/google-interactions.ts:33`、`:427`）。同一条路径随后补上 safety settings、Gemma 4 的 thinking variants 与 Office 文档 MIME 类型（commit id: 7b6b28、9d754e3e13、5db6221502）。

模型目录的选型有一条依据（commit id: ec5461）：models.dev 的 `recommended_api`，模型声明了推荐 API 且该 API 可加载时优先选它，Vertex 除外（location 与 Express Mode 需要单独处理）；内置快照按"是否使用推荐 API"分两份缓存，因为解码成本高且一个隔离运行时可能承载多个项目位置。这条选型随后成为默认行为（commit id: 797fa2）——`recommended_api` 实验旗标移除，声明了推荐 API 的模型一律按推荐接入，配置里不再有开关可关。`models` 工具的筛选也修准了（commit id: 8c08e8）：浏览时只隐藏同族的旧版本，同一天发布、同族的兄弟型号（不计费版与计费版）都保留，带查询词的搜索不隐藏任何命中。OpenRouter 的模型清单随后跟着账户走（commit id: f4af85）：拉取清单带上账户偏好过滤，账户里没启用的模型不再出现在目录里。Bifrost 目录报出的输入上限此后无条件生效（commit id: bc844d7b6e）——此前只在 OpenCode 自己没算出输入限制时才采用，网关按部署配置收紧输入的设定此前不生效；OpenRouter 的推理细节重放也修了一处（commit id: 06fb8828a2，`packages/ai/src/protocols/openrouter/`）：模型把推理内容放在标量字段时，工具调用携带的推理细节照常随历史重发——此前标量形态被当成"没有细节"丢掉，后续请求里模型看不到自己先前的推理。

登录入口也多了两条路。Google 账号登录接的是 Google AI Ultra 套餐（commit id: 3df2df7，PR 67447），登录取消时显示中性页面（commit id: c31dca4），Google AI 套餐的请求按 Google 自己的重试指引处理、响应等待放宽到 60 分钟（commit id: b2e7a4f、acfaff8）。ChatGPT 账号登录下，可用模型与速度档改由账号自己的模型清单决定（commit id: c247d1a，PR 67469）。订阅清单的模型条目随后从纯 ID 升级为带 modalities（输入与输出能力）的记录（commit id: 8c3ec4d9d0，`packages/core/src/models-dev.ts`）——订阅账号下各模型能不能读图、能不能出图，按订阅自己的数据判定，照抄开放目录的能力标注不再适用。TUI 的集成登录对话框在状态检查失败时直接取消登录（commit id: cc19335e63）——对话框不再挂在一个等不到完成的流程上。新建会话的默认模型改为"最近使用的那一个"（commit id: 1cf4a27，PR 68099）——目录里的固定推荐停用，默认值改按用户自己的使用记录。

**Rust 侧有了一份同构的模型接入库。** `packages/ai-rs` 是 `@opencode/ai` 的 Rust 移植（`packages/ai-rs/README.md:3-4` 自述覆盖 38 家提供方）：主 crate `opencode-ai` 加录制回放测试与基准两个辅助 crate，266 个源文件约 13.7 万行，按分层提交在两天内建成——传输与 SSE、Anthropic Messages、Gemini/Vertex、OpenAI 系兼容、Bedrock（SigV4 与 Event-Stream）、Azure、语音与转写、图像视频、工具与 agent 循环、OpenAI Responses（HTTP 与 WebSocket）（commit id: 7e4605cbd6、5e182e053d、c3b8d1c37a、bd7e2caca8）。39 个 provider feature 全部按 Cargo feature 门控，默认只开 `rustls-ring` 加 OpenAI、Anthropic、Google、openai-compatible 与目录（`packages/ai-rs/crates/opencode-ai/Cargo.toml` 的 default 列表），MSRV 1.88、workspace 级 `deny(unsafe_code)`；测试复用 TypeScript 侧录制的 cassette，已发布 0.1.1 到 crates.io（commit id: f47ea316e9）。monorepo 内的包还不依赖它（`packages/cli-rs` 未引用），CI 有专门的检查工作流；`fix(ai-rs)` 与 `fix(ai)` 成对的提交维持两份实现行为一致。代价直白：双语言两份 provider 实现需要持续人工同步，目录靠脚本生成两份拷贝。

## 事件与存储

### 事件：类型即文档

几十个包之间怎么知道"发生了什么"？靠事件（event）：某处发生了事就广播一条，关心的包自己响应。事件多了会乱（重名、格式不一），OpenCode 的做法是把**所有事件类型集中登记在 schema 包的事件清单里**（`schema/src/event-manifest.ts`），按领域分类：会话、权限、LSP、MCP、界面、文件系统监视等二十多组。类型即文档，其他包引用时编译器直接检查字段。

清单里有一条关键的分界：**持久事件（durable）与瞬时事件分开**。持久事件要保存下来（会话消息、状态变更），每条带有序号（seq）和聚合根 ID（aggregateID），可以按序回放重建状态（这个思路叫事件溯源，event sourcing：不存"当前状态"，存"发生过哪些事"，状态是回放算出来的）；瞬时事件广播完就丢。该存的不存会丢数据，不该存的瞎存会撑爆存储，这条分界必须显式划出来。

事件发布有统一出口（`event-v2-bridge.ts`）：发布时自动附上"发生在哪个目录、哪个工作区"的位置信息，订阅方可以只订阅自己关心的范围；同时转发给全局总线，推送给各个界面。终端界面就是靠这条总线活的：收到"工具开始执行"就画进度条，收到"权限询问"就弹确认框，收到"消息部件更新"就刷新文字。持久事件额外带序号，界面断线重连后按序补齐错过的状态即可，不用整页重拉。会话聚合根的"最新序号"取法随后改严（commit id: 89b914ca53，`packages/core/src/bus.ts`）：本地写入前恢复序号时，一条 SQL 同时取四个来源的最大值——事件序号表、事件表、会话消息表、会话收件箱表。事件保留是可选的，事件表可能已被清理，只看游标会复用一个仍被投影占据的序号；消息表与收件箱表里登记的序号参与取最大，新写入不再与既有投影冲突。

### 事件流：编码一次，独立队列

事件流送出到 HTTP 客户端这一段做过一次重做（有专门的设计决策记录）。旧做法的问题在规模上去之后才暴露：以前每个打开的事件连接各自做一遍"过滤公开事件、按 schema 编码、JSON 序列化、装 SSE 帧"（SSE 是服务器向浏览器单向推流的标准格式），N 个终端界面连着，同一个事件就要完整编码 N 遍。重做后服务器级只留一条编码通道：事件进来，过滤、编码、装帧各做一次，产出一份不可变的帧字符串，同时递给每个连接自己的队列。每个连接的队列独立有界（容量 4096 帧）：谁读得太慢塞满了自己的队列，就只断谁（连接收到溢出错误被掐断），事件照常发给其余连接，发布方绝不被慢客户端拖住。按设计记录里的基准，50 个客户端时每事件处理耗时从 554 毫秒降到 12 毫秒（约省 97.8%）。还有一条善后规则：一条公共事件编码失败，记日志、断开当前所有连接、跳过这条坏事件、feed 继续可用——宁可让客户端全体重连，也不留"某些客户端悄悄缺了一块"的静默空洞。

```mermaid
flowchart LR
    EV["事件到达"] --> ENC["服务器级编码通道：只做一次<br/>过滤公开事件 → schema 编码 → JSON 序列化 → 装 SSE 帧"]
    ENC --> FRAME["产出一份不可变的帧字符串"]
    FRAME --> Q1["连接 1 的队列<br/>容量 4096 帧"]
    FRAME --> Q2["连接 2 的队列"]
    FRAME --> QN["连接 N 的队列"]
    Q1 -->|"塞满"| CUT["只断这个慢连接<br/>其余照常，发布方不被拖住"]
    Q2 --> C2["客户端 2"]
    QN --> CN["客户端 N"]
```

### 追踪：一次请求一条 trace，一个回合一条 trace

事件之外的另一路观测是分布式追踪（trace，把一次工作经过的每一步记成有层级关系的 span，串成一条可以整体回看的轨迹）。开关是环境变量 `OTEL_EXPORTER_OTLP_ENDPOINT`（OTLP 是 OpenTelemetry 的导出协议）：不设就没有追踪层、零开销（`packages/util/src/observability/otlp.ts:74-75`）；设了之后 span 经 OTLP/HTTP 发往该端点的 `/v1/traces`（`:93-101`），日志也可以发往 `/v1/logs`（`:67`）。

根 trace 有两类，划分的依据是"谁该为一段耗时负责"。每条 HTTP 请求一条：进程启动的上下文与路由构建都特意摘掉父 span（span 即追踪里的一段耗时区间，trace 由多段 span 串成；`withoutParentSpan`，`packages/server/src/process.ts`、`fetch.ts:43-46`）——否则每个请求、每个会话回合都会挂在启动那一条 trace 下面，整个进程的一生挤成一根不可读的长条。每个会话回合一条：回合的执行循环（drain，把会话待处理输入取出来跑的那个循环）自带根 span，不管唤醒它的是哪个 fiber（`packages/core/src/session/runner/llm.ts:63-64`），span 上带会话 ID（`llm.ts:438`）。

属性沿用生成式 AI 的语义约定（gen_ai.* 前缀）：LLM 步记提供方与模型（`step.ts:78-79`），结束时记完成原因、输入输出与缓存读取的 token 数、首字耗时（`step.ts:184-191`）；工具 span 记工具名、调用 ID 与会话 ID（`packages/core/src/tool.ts`）。同一次提交还做了一遍降噪，删掉 LLM 事件转发包装这类纯噪声 span（`session/runner/publish-llm-event.ts`）。有了每回合一条的 trace，"这一个回合慢在哪"从推断变成了翻记录。trace 的覆盖面随后补了两块（commit id: cb79ae）：LLM 步把重试轮次写进 span 属性 `opencode.retry.attempt`（`packages/core/src/session/runner/step.ts:82`），步结束补记缓存写入 token 与步骤成本 `opencode.usage.cost_usd`（`step.ts:196`、`:264`）——一次失败之后重试了几次、每步花了多少钱，翻记录就能看到。

shell、工具与模型流的 span 也带上了会话、agent 与命令标签（commit id: adb005），一条 trace 里的每段 span 都能按会话或命令归组。

存储与协议正确性这一轮五处。助手消息更新避开 SQLite 的 `->` 运算符、改用 `json_extract`，兼容 macOS 12 自带的 3.37（commit id: 811cdb，`packages/core/src/session/projector.ts:678`、`:693`），并在 `packages/core/AGENTS.md` 里记下 SQLite 版本下限。压缩保留尾部的额度改成每条消息加一再加总，允许从任意消息开始、不再强制限定到 user 消息边界（commit id: ad8858，`packages/core/src/session/compaction.ts:1031`）。goal 提醒改插在索引 1、即压缩摘要之后，不再放在尾部——此前每一步都把它往尾部推一次，等于每一步都移动缓存断点（commit id: 9ae270）。媒体 blob 统一保留 7 天、每小时清理一次（commit id: 8c0be7，`packages/core/src/blob-store.ts:28`、`:92`）。异步迭代器先检查取消再取队列，源已完成时取消也能生效（commit id: b8cbd0，`packages/client/src/shared-events.ts:136`）。消息的 token 计数也改准了（commit id: 0fb6550）：消息上的 token 数保持上下文尺寸口径，跨请求累加的 contextTokens 字段删除——用量按请求读，总数由读方自己加。统计读存储行时再把 token 计数钳到非负（commit id: e454d47935，`packages/core/src/session/stats.ts`）——存储里的旧行可能早于用量字段的非负校验（v1 迁移来的数据尤其如此），负值按零计入，一次异常迁移不再把整段统计拖成负数。

### 存储：SQLite 与媒体去重

**存储**统一为 SQLite（`core/database/`，用 drizzle 做类型安全的查询），打开时设置 WAL 模式（一种让读写并发更好的 SQLite 配置）、忙等待超时、外键约束，再执行版本化迁移；数据库路径按安装渠道（stable/beta/dev）隔离，避免不同版本的库互相污染。旧版存储（"一个对象一个 JSON 文件"，`storage/storage.ts`）已在 v2 合流中移除。V1 升级迁移随后补了一条保数据的路径（commit id: 5b7b7999f8，`packages/core/src/database/v1-migration.bun.ts`）：V1 API 侧已按序整理好的消息表（`migration_v1_api_message`）存在时，导入会话的同一事务里把这些消息按序补插、冲突跳过，事件序号推进到它们的最大值——V1 API 眼中的会话历史在升级后原样保留，重复导入也不产生第二条。迁移带来的另一处显示问题也修了（commit id: 6d41004b84，`packages/core/src/session/store.ts`）：V1 可能留着 path 为空的会话行，按项目根目录列会话时，"目录等于项目自身工作树且 path 为空"的行也计入根目录会话——迁移过来的根会话不再从清单里消失。中断与写入的相互作用修过一个死锁（commit id: c6056f）：SQLite 连接由一把单许可信号量守着，此前"取得许可"与"登记释放"分两步走，两步之间被中断会泄漏许可、后续所有写入排队卡死；Effect 升到 4.1.0 后用 `takeScoped` 把两步合成不可中断的一步（`packages/core/src/database/sqlite.workerd.ts:181-182`）。打开数据库时的 WAL 检查点（checkpoint，把预写日志合并回主库文件的操作）也去掉了（commit id: fc3082）——打开应当只打开，代价高昂的合并留在它本来发生的地方。

会话里的媒体（图片、音频这类附件）有了专门的去重存储：内容按哈希寻址进一张 blob 表，消息里只放 `media:<hash>` 引用——同一张图被引用多少次都只存一份（`packages/core/src/session/blob.ts`，（commit id: 70c69f））；写入走 `experimental.media_blob` 开关、默认关闭（commit id: e12fad）。blob 存储留下一道后续问题：消息里只有 `media:` 引用，字节在服务器上，客户端得有地方取。实验端点 `GET /api/experimental/media/:hash` 补上了这一步（commit id: e928d4），配 opt-in 的 `experimental-media-uri` 能力——客户端声明这个能力后，会话消息里的文件保持 `media:` 引用、按哈希取回字节；客户端拿到的引用还可以作为附件送回（`packages/core/src/session/prompt.ts:165`）。不开能力、或会话位置没开 `media_blob` 时照旧内联。同一次清理还删掉了从未启用的 `session_pending` 表，并把历史压缩的边界固定下来（commit id: 44fc9d）。

blob 存储之上还开了一个实验性的通用接口（commit id: 6b05ff）：任意字节按 sha256 寻址存进全局数据目录的 `blobs/`，同一段字节全库只存一份（`blob-store.ts:41`）；读接口按 mime 前缀过滤、游标分页（`:61-64`、`:142`），mime 从内容首字节嗅探（`:247`）。生成的视频 blob 带上会话与文件名标注，列表里认得出哪个视频是哪次运行产出的（commit id: 0531bd）。粘贴进输入框的附件随后也并入同一套去重存储（commit id: a1448f1df7）：附件字节在提示词事务开始前先按哈希写入，事务内只做存在性检查（`packages/core/src/session/blob.ts:442` 的 `stage`）；会话侧记录"每个粘贴附件解码自 blob ref 的只读存储文件"，模型由此拿到一个可读的文件路径（`blob.ts:751`）——此前附件内联在消息行里，重复存储且 agent 拿不到路径。

会话里出现过的媒体与文档有了一张索引表（commit id: e4c7b7e853）。`session_asset` 表（迁移 `20261211112203_session_asset`，实现在 `packages/core/src/session/asset.ts`）把散在消息部件里的图片、视频、音频与文档（PDF、Office、EPUB、ZIP 这类；纯文本不算资产）提取成一行行资产记录：每条带稳定 ID（消息 ID 加槽位——附件、文件、工具产出、读取、生成、回复指名、写入各有槽位写法）、来源五类（用户附件、工具输出、图像/视频生成、回复正文指名的文件、write 工具写出的文件）、类型与 mime，同一个文件每次出现共享同一个 key（磁盘文件按路径、纯字节按 sha256）——检索时去重的单位是文件、不是消息。客户端经会话资产端点按会话列出这些记录，界面展示"这个会话出现过哪些图"不再逐条消息翻部件。

**会话历史有了全文索引**（commit id: b8fe9a）。索引由 SQLite 触发器维护：`session_search_source` 视图集中定义"哪些消息类型的哪些文本进入索引"，写入源表时触发器重新索引，不需要任何进程跟随——提取规则只存在一处，任何进程写入都不会漏索引（`packages/core/src/session/search-index.ts:22`、`:27`）。`compact` 布局用 contentless FTS5 按 rowid 删除（需要 SQLite 3.43 及以上），更老的 SQLite（例如 macOS 13 自带版本）退回 `text` 布局、把索引文本另存一份，体积约为三倍；

单列最多索引 64 KB。首次构建分块进行，每块之间暂停 5 毫秒，遇 busy 重试，游标持久化，失败的行单独重试、最多连续三次后判定为数据库问题（`search-build.ts:22`）。索引之上是查询层与两个工具（commit id: 8e1c6a）：`opencode.session.search` 按词命中数与稀有度排序，支持短语、前缀与 AND/OR/NOT，每个会话最多返回 3 段、每段前后各 120 字符；`opencode.session.read` 以 messageID 为锚点向两侧或单侧分页，`full` 才展开工具输入输出与系统消息（`packages/core/src/tool/plugin/session-search.ts:14`）。`sqlite_fts` 随后从"仅显式开启"名单移出，`local` 与 `dev` 渠道默认开启，release 渠道仍默认关闭（commit id: 09bfa6）；

`experimental.part_rows` 的默认值从 false 改为 true，助手每个部件单独写一行，整消息重写路径保留为退出开关、读取路径同时兼容两种布局（commit id: c0aedd）。代价是首次建库要扫描全部历史、旧 SQLite 需要三倍空间，索引版本升级时整体重建。

### 部件表：session_part

消息的存储结构也拆出了一层。此前部件埋在消息的 JSON 大字段里，"清空某个旧工具的输出"这种部件级操作，得把整条消息的大 JSON 读出来、改一个字段、再写回去。部件不再埋在大字段里，而是各占一行进独立的 `session_part` 表（commit id: c1b5f1，迁移 `20261029002625_session_part`，主键是消息 ID 加序号，另带会话 ID、类型、工具调用 ID）。写历史时投影器把每个部件写成一行，读历史时按序号装回各条消息的 `content`；没有部件的旧行保留内联内容原样可读，老数据不用迁移（`packages/core/src/session/history.ts:94-95` 的注释）。

压缩"清空某个旧工具输出"这类部件级操作，动的从此是表里的一行，而不是整条消息的大 JSON。分叉会话走了另一头：复制父会话消息时把表里的部件读出来、内联进分叉自己的消息 JSON，读起来与父会话一致（`packages/core/src/session/projector.ts:194` 的注释）——分叉是复制不是引用，不共享父会话的部件表。写入路径最近又优化了一层（commit id: 6000b7）：此前每个部件事件都要把整条消息重写一遍，现在助手部件各写自己的行（实验开关 `experimental.part_rows`，默认关）——部件级更新只动一行，高频流式输出不再反复重写消息行。写入、读取、分叉三条路径合起来看：

```mermaid
flowchart TD
    subgraph W["写历史"]
        W1["一条消息：文本部件 + 推理部件 + 工具部件"] --> W2["投影器把每个部件写成一行<br/>主键：消息 ID + 序号<br/>另带会话 ID、类型、工具调用 ID"]
    end
    subgraph R["读历史"]
        R1["按序号取出各部件"] --> R2["装回各条消息的 content<br/>没有部件的旧行保留内联内容，老数据不用迁移"]
    end
    subgraph F["分叉会话"]
        F1["复制父会话消息"] --> F2["部件从表里读出、内联进分叉自己的消息 JSON<br/>分叉是复制不是引用，不共享父会话的部件表"]
    end
    W2 --> R1
    W2 --> F1
```

### 定时任务：时间也是事件源

时间也成了一种会触发会话的事件源（实验性，`experimental.automations` 开关，（commit id: 4585c3） 引入，62d06fab22 重写为 automations 并沿用至今）。它解决的问题：有些活不需要人盯着——"半小时后提醒我看看测试结束没有"、"每天早上构建一遍"，这些都应该由系统到点自己发起。core 侧的调度实现（`packages/core/src/automation.ts`）支持 cron 定时与事件订阅两种触发，SQLite 租约选出每个数据库唯一的调度器（`automation.ts:127`），"立即运行"只跑一次、不动调度（`automation.ts:119`）。自动化本体存进 SQLite 表（迁移 `20261116043204_automation`）：一条自动化指定何时（`trigger`：`at` 某个时刻或一段时长后、只跑一次；`every` 固定间隔；`cron` 表达式；或 `event`——已连接的 MCP 服务器声明推送投递时按服务器与事件名订阅，需要 `mcp_events` 开着；计时类都可带 IANA 时区，`packages/schema/src/automation.ts:37-56`）、做什么（`action` 二选一：`prompt` 一段提示词，或 `code` 一段无模型的代码）、投给哪个会话，可选 `expires` 到点停与每次运行收到的 `args`。

到点触发就是向目标会话以 `steer` 投递方式发一条提示（`automation.ts:484-485`）：消息 ID 由自动化 ID 与第几次运行推出（`msg_<自动化ID>_<次数>`，`:449`），崩溃后重试与此前的受理对得上、不会重复投递；晚于到期 60 秒以上的触发标记为 late（`:123` 的 `LATE_AFTER`）。`prompt` 动作的目标可以选：默认发给创建它的会话，`to: { session: "ses_..." }` 发给另一个既有会话，`to: { subagent: "<agent>" }` 每次运行派一个子会话去执行、结束不回报父会话（子会话 ID 以 `ses_aut_` 开头，`automation.ts:82`）。这个目标还能指名 subagent 用哪个模型（commit id: f79e084080）：`to: { subagent: "<agent>", model: "providerID/modelID#variant" }`，模型引用经 `Model.resolveRef` 校验（`packages/core/src/model.ts:93-127`）——必须是可用的对话模型，指到图像、视频或判定类模型时报错并说明原因，写错的变体同样拒绝；不指名就沿用 agent 自己的模型。周期任务错过的时间槽不补发——`every` 与 `cron` 保持相位、跳过所有错过的槽（`:183`、`:189` 的注释），提示词失败的任务 5 分钟后再试（`:133` 的 `FAILED_RETRY`）。`event` 触发器的订阅在中断后从保存的 cursor 请求重放；出现缺口、重连后没有重放 cursor、载荷不合事件类型声明或移交被拒，自动化就暂停——投递不保证恰好一次，早前运行的工具副作用不回滚。

这个功能仍标着实验性：flag 注册表键 `automations`（旧配置里的 `schedules` 经别名表仍可读，`packages/schema/src/config/flag.ts` 的 `aliases`），默认值随渠道——本地与 dev 构建默认开，release 构建默认关。所在位置没开开关的自动化到点不运行，标成 disabled、一小时后再看（`:131` 的 `DISABLED_RETRY`）——为什么隔这么久，注释交代了原因：读开关本身会唤醒自动化所在的项目位置，每个周期都查就等于逼着所有位置常驻；行里的到期时间原样保留，开关重新打开后按错过的时间槽追上（`:579` 的注释）。

全部状态在表里，触发循环就不必绑在某个特殊进程上：每个 server 进程都跑一份调度器（`opencode serve`、`--standalone`、被嵌入的服务皆然，`packages/server/src/process.ts:118-119`），至少每 30 秒重读一次表（`:128` 的 `MAX_SLEEP`），时钟跳变与丢失的唤醒都能被追上；共享同一数据库的进程靠 SQLite 租约选主，至多一个活跃的 leader（`:127` 的 `LEADER_KEY`），租约 60 秒过期（`LEADER_TTL` 定为两个 `MAX_SLEEP`），每轮运行前先按次认领——租约可能在一次检查与一次运行之间换手，认领发生在运行前而不是 tick 开始时（`:565-567` 的注释）。

自动化的事件 watch 随后补了四处。单个超大事件不再把 watch 置成暂停，而是记 `last_outcome: "skipped"`、推进游标、清空重试时间（commit id: 562e55）：原来 16 KiB 的检查从事件解析处移到提示词渲染处、统一按 32 KiB 上限处理。目录关掉自动化当作暂停计时器处理（commit id: 735f27）：停止 watch 时写入"一小时后重试"、清空游标，定时核对只拾取到期的行，并额外检查已打开的 watch 是否遇到目录开关变化；重新打开时从当前时刻继续，关闭期间的事件不补跑。插件可以创建、列出、删除自动化（commit id: 26f404）：可见性判定从服务端处理器下沉到自动化服务，目录关闭返回禁用错误，目录已删除仍可见以便删除，创建附带"无人值守"权限标注。自动化里跑的 shell 命令超时后直接终止而不是转后台（commit id: e1fb08）：工具上下文新增 automation 标记，"超时转后台"只在前台且非自动化时为真，自动化分支停掉命令并返回工具失败，不创建后台任务。

自动化随后新增第二种动作（commit id: b7f0b9）：`type: "shell"` 在创建时用与 shell 工具相同的权限构造（`ShellPermissions.requests`）逐条询问一次，不保存规则；运行时不再复检权限，并强制把 command、cwd、shell 覆盖回存储值，`timeout = 0`（`packages/core/src/automation/shell.ts:16`、`:60`）。设计动机很直接：无人值守触发时没有人可以回答权限问题，所以把授权前移到创建时刻；代价是创建后不能改命令，只能暂停或删除，运行期也没有二次拦截。管理工具收进 `automation` 命名空间（`automation.create/list/pause/resume/delete`，（commit id: 200222）），Code Mode 里的调用路径随之变化。"授权会话已移动"的检查换成目标目录存在性检查（commit id: 0f0d16）：目录不存在时暂停自动化并说明原因，同时去掉 `late` 结果，Automation Code Mode 的禁用工具清单缩小、放开 rename 与 worktree 操作。

`code` 动作的静态扫描器升级为 `scanProgram`（commit id: 1f9261）：除了静态 `tools.x.y()` 调用，还记录对 `fetch`、`Bun` 等全局的引用、成员使用与字面量模块加载，并能区分局部变量遮蔽（`packages/codemode/src/codemode/scan.ts:27`）。自动化在创建时据此解析出真实权限动作（`read`、`edit`、`webfetch` 等），一次性授权，运行时给脚本完整的会话工具集；20 次调用的上限移除，32 KB 输出限制保留，30 秒时间上限随后改由自动化自己声明的 `timeout` 承担（见下）。脚本扫描结果按源码文本缓存 16 条，避免每次运行重扫；扫描器必须跟上语言边界的语法变化，任何静态分析看不到的动态访问都会在创建时被拒绝。开关也从 `experimental.automations` 与 `experimental.schedules` 迁到顶层配置 `automations`（默认开启），旧键经配置归一化诊断标记为 removed 并升级为警告（commit id: cb82da）。过期的自动化（停机、重试错过的时间槽）不再运行（`:567`）。一次性的 `at` 执行完毕即终态。

到点不一定要唤醒会话。重写前的 `if`/`until` 条件（shell 或 code 检查）收敛成了动作本身的一种：`code` 动作在受限的 Code Mode 运行时里跑一段 JavaScript——不调模型、没有网络，`tools.<路径>(...)` 形式的工具调用由静态扫描从语法树里提取（`packages/codemode/src/codemode/scan.ts`），输出上限 32 KB（`packages/core/src/automation/code.ts:16`）；时间上限由自动化自己的 `timeout` 字段声明，可设时长也可设 `false` 移除，未设则不限时（`packages/schema/src/automation.ts:157`、`:252`，commit id: a18b45f51b）。程序拿到 `input = { state, now, runs, args }`（`state` 上次运行留下的状态，初始 null；`event` 触发器另有 `input.event = { id, timestamp, data }`，data 按事件类型声明的 payloadSchema 校验），返回任意组合：`state`（下次运行的 JSON 状态）、`done: true`（停止）、至多一条 `send`（`send.prompt` 以 steer 投给会话，可带 `to` 派子会话）；省略 `send` 就是安静检查，被拒的 send 不提交 state 与 done（`packages/schema/src/automation.ts:169` 的说明）。

code 动作是无人值守跑的，围栏因此格外紧，有两条值得记：一批工具在代码里直接禁止（`packages/core/src/automation/code.ts:35-42` 的 `FORBIDDEN_TOOLS`）——automation 的五个管理工具（检查不能自己再造、改动或启停自动化）与改会话工作目录的 `opencode.session.move`；建任务时逐个授权，授权不保存——"总是允许"会存成项目级放行，而无人值守的运行一次点击换不来永久通行（`packages/core/src/automation/code.ts` 的授权注释）。失败处理分层：提示词失败 5 分钟后重试；代码失败 1 分钟后重试、连续 3 次失败暂停（`packages/core/src/automation/code.ts` 的 `CODE_FAILED_RETRY` 与 `MAX_CODE_FAILURES`，`automation.ts:134-135`）；节奏底线是 `prompt` 动作最短间隔 1 分钟、`code` 动作 15 秒（`packages/core/src/automation.ts:122-123`）。返回值超限也有说明（commit id: d1014423d7）：code 动作的返回值超出 32 KB 输出上限时，错误信息点明超出的是返回值本身、要求返回更小的值（`packages/core/src/automation/code.ts:25` 的 `VALUE_TRUNCATED`、`:255-259`）——建自动化失败的第一个现场就能拿到可行动的原因。

插件创建自动化的通路补齐了一串边角。创建时权限配置尚未加载就拒绝（commit id: af54ca）——授权判定依赖配置，配置没就绪时创建的自动化会带着空权限跑；安装阶段反而放行（commit id: 01bf9f），setup 流程里建的自动化合法。Effect 插件建的自动化过一遍校验（commit id: 6eccfc，`packages/core/src/plugin/host.ts`），字段取默认值时的兼容处理也补上（commit id: baa7e9）。目标会话的插件注册表要等就绪（commit id: f84258）——自动化投递的目标会话若还带着未激活的插件，触发会漏掉插件的钩子。别的项目的自动化对本项目的工具视为不存在（commit id: 4149d9），跨项目误操作从此报"没有这个自动化"。

重复自动化可以带 `expires`（一个时刻、挂钟时间或"8 小时后"这类写法）到点自动停。管理面是五个工具——`automation_create`、`automation_list`、`automation_pause`、`automation_resume`、`automation_delete`（`packages/core/src/plugin/command/automation.txt`），取代重写前的 schedule 工具与 `/schedule` 命令；`automation_list` 显示名字、触发器、状态与下次触发时间。一个自动化从建到停的完整生命周期是：

```mermaid
flowchart TD
    CREATE["建自动化：trigger + action + 目标会话<br/>（automation_create；trigger 可为 at/every/cron/event）<br/>code 动作的工具调用由静态扫描提取、逐个授权且不保存"]
    CREATE --> LOOP["每个 server 进程跑调度器、SQLite 租约选出唯一 leader<br/>至少每 30 秒重读一次表"]
    LOOP --> DUE{"有自动化到期？"}
    DUE -->|"没有"| LOOP
    DUE -->|"有"| FLAG{"所在位置开关开着？"}
    FLAG -->|"关"| DIS["标 disabled、一小时后再看"]
    DIS --> LOOP
    FLAG -->|"开"| ACT{"action 类型"}
    ACT -->|"prompt"| DELIV["以 steer 投递提示<br/>消息 ID：msg_自动化ID_次数，重试不重复投递<br/>晚于到期 60 秒标记 late"]
    ACT -->|"code"| CODE["受限运行时跑代码（输出上限 32 KB<br/>时间上限按 automation 的 timeout）<br/>返回 state / done / 至多一条 send"]
    CODE -->|"有 send"| DELIV
    CODE -->|"无 send"| QUIET["安静检查结束"]
    DELIV --> EXP{"到 expires 或一次性 at？"}
    EXP -->|"是"| STOP["停止"]
    EXP -->|"否"| FAIL{"运行失败？"}
    FAIL -->|"提示词失败"| R1["5 分钟后重试"]
    FAIL -->|"代码失败"| R2["1 分钟后重试<br/>连续 3 次失败暂停"]
    R1 --> LOOP
    R2 --> LOOP
    QUIET --> LOOP
    EXP -->|"否、成功"| LOOP
```

调度的状态本身也收拢为一份显式状态机（commit id: e95f96e1c7，`packages/core/src/automation/lifecycle.ts`）。Timer 与 Watch 各有三相——Active（带下次到期或重试时刻，watch 另带游标）、Paused、Done，全部转换都是纯函数；"运行中"刻意不进状态机：自动化暂停后，仍在进行的运行可以执行完毕（`lifecycle.ts:24` 的注释）。超期的判定是一分钟（`lifecycle.ts:17` 的 `LATE_AFTER`）。配套的治理各有归宿：自动化可以原位更新（commit id: 5e62440e51）——更新保留已记录的运行、把 watch 的到期点挪到新节奏，运行中途更新后的排期保持正确（commit id: 7cb0c33dbe、79e3cdab47）；一次卡死的运行只阻塞自己的自动化，不再拖住全部（commit id: cf48bfeaac）；自动暂停（比如事件缺口触发）时给所属会话发一条通知（commit id: 3a3ccc2a60）；禁用的自动化不领调度租约（commit id: 933dc503eb）；自动化归属的目录被移到别的项目时跟着迁移（commit id: 2a4eacdf63）。

自动化到点的唤醒消息也改走合成形态（commit id: 5cf1d4ac8d，`packages/core/src/automation.ts`）：投给目标会话的消息不再是用户消息，而是带 `source: "automation"` 标注的 synthetic 消息，说明文字里写明哪条自动化、什么触发器——与"发给模型的东西不是用户说的，标记得一致"的既有口径接上，界面渲染时也能按来源区别展示。桌面端在输入框上为有挂起自动化的会话显示一个标记（commit id: 61190ec90d），这个会话有哪些自动化在等，输入前看得见。

## 本地服务与多端接入

OpenCode 的核心逻辑跑在一个本地 HTTP 服务里（`server/server.ts`）：默认端口 4096，被占用就自动回退到随机端口；接口用 Effect 的 HttpApi 定义，能自动生成 OpenAPI 文档（一份机器可读的接口说明书）；配 WebSocket（长连接推送事件）和 mDNS（局域网服务发现，可选）。HTTP 接口的一个时序坑也补上了（commit id: 75dbf5）：`GET /api/skill` 处理器先等插件激活完成再列技能（`packages/server/src/handlers/skill.ts:10`；等待上限 5 秒、超时返回 503，`packages/server/src/location.ts:36-47`）——启动早期来取技能清单的客户端不再拿到一张空表。

处理器内部的缺陷（defect，程序运行中的意外失败）也有了下限（commit id: 0fad04）：Effect 对没有对应响应的失败回答一个空的 500，客户端只知道出错了、不知道为什么；新中间件只替换这种空响应的正文——能归类的存储故障给人话，按 SQLite 结果码翻译成"存储被另一个进程占用""存储已满""存储已损坏"这类不提数据库引擎名的提示（`packages/core/src/database/storage-failure.ts`），其余缺陷给一个 `err_xxxxxxxx` 引用、拿它去服务器日志里找完整现场（`packages/server/src/middleware/defect-response.ts`）。配套一处事务回滚的归因修正：存储已满、读写错误这类错误之后 SQLite 往往已经自己回滚了整个事务，处理器随后补做的 rollback 无事可做、自己也会失败——此时上报事务体原本的错误，不报 rollback 的错误（`packages/core/src/database/drizzle/effect-sqlite/session.ts`）。

这个服务就是"总插座"。终端界面、桌面应用、网页版都是它的客户端，第三方开发者用 `sdk`/`client` 包（由 protocol 自动生成，改了协议执行一遍生成命令即可）也能接。插件拿到的 `client` 同样指向这个服务，也就是插件和界面站在同一个接入面上，能力对等。这个"核心服务化、界面皆客户端"的结构，是多端一致的关键。单次生成接口 `POST /api/session/:sessionID/generate`（一段提示词进去、一段文本出来，附带 token 与花费，不保留回合）的载荷扩到与完整提示词同一形态（commit id: 24bd7e1798，`packages/protocol/src/groups/session.ts`）：files 与 skills 两个参数加入，一次性生成也能带附件与技能；请求非法、技能加载失败各自有了专门的错误种类。桌面端有**设备配对**：两台设备经远程访问配对后互相可见，iOS 上发起的语音委托会以 Voice 消息的形态出现在会话里（commit id: 165cd2 与 PR 54426）。

配对机器的文件也进了这层接口。读取对端机器上的文件走机器文件路由（commit id: e8b0c7），响应里的媒体改用签名 ticket 的 URL：服务器用独立于登录凭据的 HMAC 密钥签发票据，格式是"过期时间戳加签名"，签名与具体路径绑定——换一个路径重放同一张票据会被拒（签发在 `handlers/machine.ts`、校验在 `auth.ts:64-82`，commit id: b554ad、185232，PR 68360）；修改登录密码会让全部票据立即失效。读取前的检查拒掉 UNC 与设备路径（`:467-472`），用一个字节的预读判断目标是不是目录。工作区文件同样经机器路由读取（commit id: ad928c）；`/api/shell` 的 `cwd` 认 `machine:` 前缀，命令跑在指名的那台机器上（commit id: 16ec6f，PR 68368）；`machine.copy` 与 `machine.move` 接受本地路径（commit id: 3505f5）；消息里出现的机器路径可以点开看文件（commit id: 511936）。配套的机器生命周期、对端授权与分阶段写入也各加固了一层（commit id: 70791b，PR 68363）。机器的更新链路补齐：服务器新增机器更新端点与 `opencode machine update` 命令（commit id: ecb189、7c5e2a），worker 侧配了对应的更新 RPC（commit id: 694f39）。

机器链路的承载随后升级了通道复用（commit id: fcce38ceb2）：Noise 传输消息内部新增二进制通道多路复用器（wire-v4）——每条消息 5 字节头（类型与标志加通道号），通道 0 承载链路级的设置与关闭帧，通道 1 预开为 control 承载既有 JSON RPC（单条上限 16 MiB，大文件走 bulk 通道），动态通道按奇偶区分发起方（`packages/core/src/machine/mux.ts:8-25`）；每条 bulk 通道有独立的接收窗口，四个并发传输同时推进、互不阻塞，通道总数上限 256（`mux.ts:30-39`）。此前控制面与文件传输共用一条 JSON RPC 帧，多并发传输排队等待。类型编号特意避开 wire-v3 的帧标记，头字节永不与新旧两代协议混淆——代价是两端必须同步升级。带固定测试向量与 711 行专项测试。

`opencode run` 的非交互路径整体重写过（commit id: a950fa）：旧的 V1 桥接层删除，非交互处理直连 client 事件流；随 run 启动的服务器私有于本次运行、MCP 输入请求归属本 run（`packages/cli/src/run/noninteractive.ts:24-42`）；非交互环境无法提问或请求权限时，改为自动取消并把原因注入给模型让其继续（`:55-58` 的两条反馈文案），SIGINT/SIGTERM 经 AbortSignal 级联取消会话与后台任务。run 的两个边角随后补齐：`-p` 成为 `--prompt` 的短参数（commit id: df9233）；后台脚本在 run 退出前被等待完成，说明文字写清后台脚本怎么回报结果（commit id: b23a174）。run 的退出等待随后再收紧一处（commit id: 25b19ca9a3）：run 只等自己派生的子会话，会话里先前遗留的、与本 run 无关的后代 subagent 不再拖住退出——非交互场景里一个失控的旧子会话曾让 run 挂到超时。机器一侧补了控制优先级与中继治理（commit id: f3f9d97bc6）：机器可声明控制优先级，中继 governor 管住中继的使用节奏，中继配置可按部署自定义；CLI 启动的服务与独立服务器此后在各自的会话里运行（commit id: 8a82044a82）——共享登录会话时，服务重启可能连坐注销。TUI 客户端侧的几处边角随后补齐：暂存的提示词跨终端保留（commit id: 24a4a5f071，`packages/tui/src/prompt/stash.tsx`）——暂存内容放进共享存储，写它的那个终端关掉后别处照样取回；标签页与终端的选中状态按服务器分离（commit id: 6a6b20e571，`packages/tui/src/context/storage.tsx`）——一个 TUI 连多个服务器时，各服务器的当前标签与终端互不串位；Rust 界面的转录按滑动窗口分页加载后，回合时长的显示保持稳定（commit id: 481a3d9307，`packages/cli-rs/crates/store/src/messages.rs`）——翻页不再让页脚的时长跟着可见范围变。

### 终端守护进程：process-daemon

终端进程另有一套专门的守护进程服务（`packages/process-daemon`，原独立的 opencode-pty 仓库并入 monorepo，（commit id: 76e1f5）、f4ecbf31f3）。它解决的问题是：终端子进程（PTY，伪终端，让程序以为自己跑在真实终端里）生命周期长、状态复杂，放在界面进程里跟着界面一起死不合适——界面关了再开，终端里正在运行的构建不能也跟着没。所以由一个独立守护进程持有终端子进程并维护权威的终端状态，每个终端有独立的阻塞 I/O 与 actor 线程——一个终端卡住不拖累服务和其他终端。

接入走一条私有的本地字节流（Unix socket 或 Windows 命名管道）加一份原子注册文件：socket 落在仅属主可进的私有目录，默认在 /tmp 下、可用 `OPENCODE_PTY_SOCKET_DIR` 挪走；清扫其他实例遗留的 socket 时，优先按对方注册文件里登记的路径找，且只删属于当前用户的（commit id: 5f394f）。订阅一个终端的输出流改为阻塞等待事件，不再每 100 毫秒醒来轮询一次；守护进程被要求关停时，阻塞中的空闲订阅仍会被唤醒并正常关流（commit id: f5cac1）。主循环也不再空转：Unix 上守护进程在监听 socket 与一对私有唤醒 socket 上 `poll(2)` 睡眠，直到有连接到达、停止或所有权变更把它叫醒、所有权到期、或两秒的安全网到时；Windows 仍按固定间隔轮询，每 25 毫秒一次（`packages/process-daemon/README.md:70-71`、`src/transport/windows.rs:42`，（commit id: 0610a8）、86ce19d96e）。停止与所有权的变更统一经 Control 通道走（commit id: f0160a），所有权状态区分"已拥有"与"等待中"两相、共用代数与截止时间（`src/ownership.rs`）。

守护进程如今也接得住**不需要终端的进程**：创建请求带 `mode` 字段（`packages/process-daemon/src/service.rs:43` 的 `ProcessMode`，默认 pty），选 `pipe` 时子进程以独立进程组运行、stdin 直接关闭、stdout 与 stderr 合并进同一根管道保住输出顺序，只支持输出、重放、订阅与终止（commit id: 394d49，PR 60697）。没有 PTY 可依赖，安全性靠三条设计（`packages/process-daemon/src/service/pipe.rs:1-15`）：等待者用 `WNOWAIT` 观察退出、让子进程保持僵尸直到关停——僵尸在，PID 与进程组 ID 就不会被复用，之后清理进程组永远不会误杀无关进程（`pipe.rs:293-299`）；子进程退出后读侧只再读一秒（`DRAIN_AFTER_EXIT`，`pipe.rs:37`）就停，不等于可能永不到来的 EOF——`cmd &` 或构建服务器留下的后代还握着管道时不会被挂死；读侧同时轮询一根取消管道，关停不会等一个离开进程组的后代仍持有的管道。配套 SIGTERM/SIGINT 下干净停止（commit id: 805a42，PR 60691）。

Windows 上的 pipe 进程改为先以挂起状态创建、加入作业对象（job object，Windows 把一组进程当整体管理的机制）后再恢复运行（commit id: 773b9d）——外部作业对象拒绝接收时，不再留下作业管不到的后代进程。协议升到 v8（commit id: 9b8607，发布 0.5.0）后 pipe 进程成为一等公民：PTY 与 pipe 统一用一份 `ProcessInfo` 描述（模式、pid、工作目录、组 ID、输出偏移），新增按模式过滤的 `list`、按 ID 的 `get` 与 `create_pipe` 端点（`packages/process-daemon/SPEC.md:109`、`:125`、`:135`）；pipe 的输出唯一副本是磁盘上的一个文件——打开前校验、拒绝符号链接；写文件失败置 `pipe.output_error` 而进程不中断；子进程环境严格等于传入的 env，不继承守护进程环境、不附加 TERM。

终端从属于会话，生命周期跟着会话走：创建持久终端必须给一个真实存在的目录——PTY 库原本会在目录无效时悄悄退回用户主目录，现在直接报错（`packages/core/src/persistent-pty/index.ts:184-192`，（commit id: 756f83））；会话被删除时，它名下的终端一并移除（commit id: 06bf85）。客户端一侧，持久终端的协议处理抽成了共享实现（`packages/client/src/solid/pty.ts`），TUI 的终端面板等界面共用同一份（commit id: 067b74）。终端现在也可以有名字：持久终端支持重命名（`packages/core/src/persistent-pty/index.ts:285-290` 的 `rename`），新标题经协议存到守护进程；对面的守护进程太旧、不支持这项能力时明确报 UnsupportedError，不悄悄忽略（commit id: 65c0d8）。桌面应用同期把自带终端挪到持久 PTY 上（commit id: ef712d），与 TUI 共用同一套实现和生命周期，桌面侧净删约 1600 行。空闲终端在反向代理后面还多了一层保活（commit id: 0fd8557c16）：持久终端的 WebSocket 按固定间隔发送一条客户端不认识的 `{type:"keepalive"}` 文本帧（20 秒一次，`packages/server/src/handlers/persistent-pty.ts:303`）——客户端忽略不认识的消息，nginx 这类默认 60 秒读超时的代理不再掐断空闲终端。

桌面应用自带一个浏览器面板（commit id: cd0d03）：Electron 的 `WebContentsView` 承载页面（`packages/gui-plugins/src/browser/chromium.ts:346`），按会话分区，profile 持久化登录态并加载扩展（`packages/gui-plugins/src/browser/profile/index.ts:251`）；自建一套 `chrome.*` 子集给扩展用（action、contextMenus、cookies、notifications、popup、preload、match-pattern），页面内的权限请求、弹窗、HTTP 认证、媒体设备与下载都走统一的提示状态机，artifact 预览走受限的 `file:` 协议，agent 触发的页面操作把标签提到前台并套用激活延迟防护（提示出现后的 500 毫秒内点击会被吞掉）。界限也写明了：`file:` 协议在会话分区内被整体拒绝，页面权限默认拒绝、只有站点授权表里列出的能力才放行。

标签的生命周期随后逐步补齐。本地浏览历史与地址栏补全（commit id: bf6831）：历史存在应用数据目录的 `node:sqlite`（WAL、`secure_delete`、页数上限、按访问次数与时间淘汰最旧），导入时复制浏览器数据库快照再读，兼容 Chromium（`urls`，以 1601 年为起点的微秒）、Firefox（`places.sqlite`）与 Safari（以 2001 年为起点的秒数），过滤子框架与隐藏记录。标签页保存到会话（commit id: 2701a8）：最多 50 个会话、图标小于 6 KB 才保存，应用重开时先按保存内容画出标签与标题，页面自己报告后再替换，加载期间保留占位。

新标签插在来源标签之后而非追加到末尾（commit id: 80d7c1），中键点击在后台新标签打开（commit id: 5fe4c3），标签条显示各站点的 favicon（commit id: 98b11b）。页面进程结束的原因记进 `page-log.ts`（崩溃、被杀、导航、OOM，（commit id: 2c4352）），面板关闭时同时记录保留了多少标签，便于区分"用户关的"和"进程没了"。打开失败不再回滚标签（commit id: 344115）：只要失败不是"页面真的结束"，标签保留并把 tabID 交给 agent 继续 wait/reload/close。标签条坚持保留全部已开标签（commit id: 1bd37e）：新增 `closing` 集合记录"用户已请求关闭但桌面尚未确认"的标签，期间任何清单都不能把它放回；新增 `strip.read` 与清单里的 `stored` 字段，把宿主布局丢失的标签按原位置补回。

把登录复制到远端服务器的页面也不再卡住应用（commit id: 46f56e）：复制浏览器的登录态到另一台服务器的页面时，读写跨进程完成，界面线程不被拖住。

### 一个被拆掉的能力：会话分享

一个被拆掉的能力：会话分享（把一次会话发布成公开链接）的后端已于 2026-10-15 下线（commit id: 9e6877），随后剩余的分享端点与旧的分享存储也删除（commit id: 50c5fc、f2a34141b3），`/share` 命令不再出现在命令文档里。会话数据库里的 `share_url` 列还在（`packages/core/src/session/sql.ts`），只是没有东西再往里写。提交说明没有给出下线理由；从结构上看，公开分享需要一套托管存储和访问控制，是云端面上独立的一块，这是旁观者的推断，不是项目的表态。

## 设计原则

把前面的机制放在一起，能看出几条贯穿的设计判断：

- **核心定接口，边缘可替换**。模型、编辑器、语言理解、外部工具，四个方向各有标准接口（AI SDK 适配器、ACP、LSP、MCP/PluginModule）。OpenCode 自己只做"电网"，发电的活留给标准另一端的专家。
- **安全决策交给规则表，不交给模型**。权限的三值判断（allow/deny/ask）、"后写的规则生效"、命令前缀归约，全是确定性代码。模型可以建议，但不能自己批准自己。
- **分层单向依赖**。Schema 与 Core/Protocol 平级、共同指向 Server 的硬规定，用短期的"改代码要跨几个包"换长期的"内部升级不连累外部"。
- **资源留余量**。上下文永远给输出留 2 万 token；压缩先修剪再摘要、保留最近原文；数据库用 WAL。都是"不把资源用到 100%"的思路。
- **自动化管"跟着外部世界变"的事**。模型清单、快照、统计，全部交给定时任务和缓存策略，人只定规则。

## 可复用的做法

- **修 bug 必配测试**。一个 ACP 修复（恢复会话选项与推理边界）的同一个提交里带了近 300 行新测试，把出问题的场景固定进测试，防止回归。
- **重试三要素**：先分类（瞬时故障才重试，判断标准写成显式的错误码条件）、粒度要小（只重试失败的那一页，不推倒整个流程）、要有上限和退避（次数封顶、间隔递增加抖动）。
- **配置报错的用户体验**：支持注释、报错精确到行列并画出原文、自动补 `$schema` 让编辑器参与校验。工具的体验一半藏在配置体验里。
- **定时任务的克制**：没变化就安静退出、并发排队不互砍、推送前先同步、用独立机器人身份提交。自动化的"署名"要和人分开。
- **加自定义 HTTP 头要成对管理**：往下游请求里加的每个内部标记头，都要想清楚在哪个环节删掉，别把内部信息漏给第三方。
- **把团队规范写给 AI 看**：`AGENTS.md` 同时约束人和 AI（分支命名、提交格式、代码风格、依赖方向），这份文件本身就是可以抄的作业。
- **调试输出也要脱敏**：`debug config` 命令打印配置时按字段名打码——名字命中 api key、secret、password、token 这类模式的值一律换成 `***`，URL 里内嵌的用户名密码或含敏感参数名也一样处理；只动展示用的输出，运行时真实配置保持原样。展示层和配置层分开，调试工具本身不变成泄密渠道。
- **编码一次，独立队列**。事件广播这类一对多场景，把"过滤、编码、装帧"提到服务器级只做一次，每个连接持一个独立的有界队列；谁超限只断谁，生产者永不被慢客户端拖住。配一个基准数字（50 客户端 -97.8%）和一条"宁可全体重连、不留静默缺口"的失败处理，比任何"高性能"宣传都具体。
- **策略文档反向读**。普通配置按"越具体越优先"合并，策略语句却把文档顺序反过来应用（用户全局最后），用读取顺序表达"仓库改不动用户的全局禁令"。优先级不必总是"更具体的赢"，要看谁需要否决谁。
- **把否掉的方案留档**。目录变换的设计记录完整保存了被否方案（插件改全量配置）的流程图和代价分析。评审的价值一半在被否掉的那一半里，留着它能少走回头路。

## 修订记录

- 2026-09-21 初版：基于 dev 分支 commit `17b7678` 完整成文（学习日志自 `193de13` 起跟踪至 `d870e22`）。
- 2026-09-24 基于 commit 82d4c89 补充：`debug config` 输出凭据脱敏（字段名命中敏感模式或 URL 内嵌凭据一律打码，只动展示层不动真实配置）；同期模型目录跟进 GPT-6 Sol/Luna、Grok 4.7 等新模型支持（日常体现，未单列正文）。
- 2026-10-11 基于 commit 7b3d4ce3a7 补充：v2 分支整体合入 dev、新增 v2 会话契约小节、事件流改单次编码加每连接 4096 帧独立队列、权限体系外新增 experimental.policies…、工具契约重写、插件引入目录变换模型、旧 JSON 文件存储移除、tool/registry.ts…。
- 2026-10-14 基于 commit 46e4695b 补充：回复截断自动续答（输出顶到 token 上限时续发请求接回剩余部分、Gemini 拆段回复续接）；提供方级 compatibility 兼容选项并迁移 setCacheKey，Anthropic 缓存断点可用 compatibility.cacheFormat 配置；应用内 auto-accept 权限改为按项目设置、可覆盖全局默认；server 插件获得 credential.activate 凭据激活入口；发布 v2.0.28，发行渠道新增 WinGet 与 ARM64。
- 2026-10-17 基于 commit 07bbd0fd16 补充：策略配置转正（顶层 policies，experimental.policies 弃用）；插件可发起权限请求（assert，与内置同一通道）；模型推理档位从配置读取；桌面设备配对（远程访问）与 iOS 语音委托以 Voice 消息显示；TUI 新设计实验、diff 侧栏默认打开、/copy 复制最后一条助手消息、逐回合变更文件摘要；发布 v2.0.29 至 v2.0.32。
- 2026-10-20 基于 commit d85746a054 补充：压缩改为总结整个对话（总结请求前缀与普通请求一致以复用 prompt cache）、自动压缩余量提至 15% 且至少 16k token 吸收单步暴涨；图片裁剪决策跨请求保持稳定；已保存权限可编辑；todowrite 以实验开关恢复；会话归档恢复、Windows 持久 PTY、Gemini Live 临时令牌。
- 2026-10-21 基于 commit 86a0950c61 补充：项目位置按活动卸载、Code Mode 自带解释器的 promise 语义修正、赠送额度错误类型化、models.dev 目录刷新广播到全部实例、提供方 streamUsage 兼容开关、会话分享后端 10-15 下线、本轮删尽端点、发布 v2.1.0、v2.1.1。
- 2026-10-22 基于 commit f0200df8e6 补充：提供方 baseURL 覆盖目录里全部模型端点、OPENCODE_DISABLE_FREE_MODELS 隐…、缓存断点默认放法、压缩摘要输出上限、会话标题用 small 模型或更低推理档位、retryAfterMs 对任何带该字段的提供方错误传递、发布 v2.1.2。
- 2026-10-23 基于 commit 6102079a0e 补充：实验性后台压缩摘要（precompute_compaction：用量到上限 85% 且至少 64k token 时后台预总结"最新响应之前的前缀"以命中缓存，自动压缩到点换入现成的，连败 2 次停开）；摘要转录放不下时从最旧轮次逐级缩短、最新轮次只缩短不省略；client MCP（客户端应用自己跑 MCP 服务器、opencode 经入站 WebSocket 连接且传输不外拨、connectClientMcp 助手、TUI open_terminal 实验走此路）。
- 2026-10-24 基于 commit df6fb9a460 补充：ChatGPT 上下文上限拆成独立提供方插件（openai-context-caps：272k 默认、gpt-6.1-sol 500k）；模型目录排除 realtime/embedding/reranking 三类非对话模型；实验开关 precompute_compaction 更名 background_compaction（正文已随改）；会话转录保留逻辑从 TUI 挪到共享 client 层、后台回合重新填充的非保留会话参与驱逐；MCP 服务器关机并行停止、初始对账不再重复启动已启动的服务器。
- 2026-10-25 基于 commit 13a615b902 补充：费用、Console 接入拉取滚动/周/月三窗口额度表、budget exceeded、usage limit 等错…、TUI 显示限额、额度数据不进消息、GPT-Live 经 Console 连接提供、不需用户自己…、插件激活前每步、MCP 单个畸形工具跳过不再拖垮整台服务器等。
- 2026-10-26 基于 commit 01cd723db9 补充：会话媒体按内容寻址存入 blob 表、删除从未启用的 session_pending 表并固定历史…、正文改写一处变动：models-snapshot CI 工作…。
- 2026-10-26 基于 commit 01cd723db9 补充：一次请求的完整路径节新增端到端流程图（收件箱挂号与投递、步内重试、压缩触发；内容取自正文已有机制，不引入新事实）。
- 2026-10-27 基于 commit 82b572439c 补充：快照养护回归自动化、可配置缓存寿命、模型清单按类型分层、LLM 流可选原始提供方帧事件、实验媒体端点 GET /api/experimental/m…、实验 Extraction API、ChatGPT 登录目录加 GPT-6.1 Terra。
- 2026-10-28 基于 commit 14e378b679 补充：Code Mode 调度层重做、终端守护进程 opencode-pty 并入 monorep…、订阅改阻塞等事件、不再 100 毫秒轮询）。另记小项：429…、webfetch 的 URL 规则套到重定向目标上、提示词缓存设置不进模型变体、移除从未启用的 ManagedPolicy 服务、快照兼容 split-index 仓库、应用侧精修群。
- 2026-10-29 基于 commit 77a0fd6f3b 补充：定时任务、freeform 工具、Code Mode 扩展全局可返回 Effect、主请求输出上限留窗口 1% 余量而压缩请求不留、process-daemon 主循环 poll 等待而非轮询…、元信息块"笔记基准"自 82b572439c 补齐到当前基准…、/reload 重载配置、实验性 SDK 方法归到 client.experiment…等。
- 2026-10-30 基于 commit a070e11643 补充：/goal 目标循环、内置图像生成工具 experimental_image_ge…、定时任务条件检查、shell 命令分析换成手写解析器、策略动作从三类拆为七种、部件存储拆出 session_part 表、持久终端生命周期、Code Mode execute 进度最多每 100 毫秒…等。
- 2026-10-31 基于 commit 958f965d35 补充：Claude Agent 提供方、实验 artifacts 工具组、定时任务触发循环改为每个 server 进程都跑加 KV 租…、压缩提示词上限取输入窗口、思考块重放不再降级成正文、后台任务恢复标记从 KV 搬进专用 job 表、Code Mode 的 fetch 过 webfetch 同…、持久终端可重命名等。
- 2026-11-01 基于 commit cec637385c 补充：追踪可观测性、事件、会话保活 warming 插件、MCP 工具校验整段重做、修正 10-30 的"MCP SDK 自己都会拒绝"表述、MCP 启动宽限 2 秒、修正 import 映射表表述、Bun 等。
- 2026-11-02 基于 commit 8bca532929 补充：Console 工作区 Library 把指令、技能支持内存中的 skill:// URI、AIError 的 status/code/isRetrya…、warming 保活可按提供方或模型的 cache.warm…、ai 包流事件修正、ai.request 返回纯对象、溢出触发的压缩第一轮即折成文本、不再原样重发被拒对话、Claude Agent 关掉非流式等。
- 2026-11-03 基于 commit 1bf08ae46a 补充：process-daemon 无 PTY 模式、Code Mode 按 Node 模块名导入宿主全局、webfetch 权限两处做实——规则对规范化 URL 匹配、MCP server 无效 URL 标记为失败、Cohere 流提前结束重试、Console 技能下载复用、失败保留已有技能、未知事件警告记真实插件 ID、新步开始跳过解码已完成助手等。
- 2026-11-04 基于 commit 69ef55f02b 补充：ai 包消息模型按角色拆成 System/User/Assi…、headers/fetch/超时统一为 TransportO…、文件输入接受 bytes/URL/data URL/base…、Gemini 工具调用 prompt token 计入计费输…、实验性 job 列表端点带状态、stats 同步迁上 Cloudflare Workflow…、GUI 插件可加色彩主题、面板可调侧栏尺寸、TUI 可设发送后保持滚动位置等。
- 2026-11-05 基于 commit c777f9a24e 补充：后台压缩改固定提前量触发、部件行存储写路径优化、可移植生成参数扁平化、MCP 连接跨位置共享、工作区文件读取、zsh 重复 q 参数冻结 shell 扫描修复、TUI 会话标题带换行不再崩溃、文件预览把 Markdown frontmatter 显示为…等（104 条提交）。
- 2026-11-07 基于 commit 64f2403ffa 补充：Code Mode 字节码 VM 引擎、feature flag 统一注册表、供应商主机不可达独立重试调度、webfetch 规则改按 URL 原样匹配剥 fragme…、session_move 离开项目走外部目录审批、process-daemon 协议 v8、opencode run 非交互重写去 V1 桥、Console 依赖松绑等（267 条提交）。
- 2026-11-08 基于 commit 3bf90a2406 补充：Code Mode 幂等、codemode_vm 迁入 flag 注册表、dev 构建…、Console 指令、trace 记重试轮次、skill.list 等插件激活、全新建库导入旧 auth.json、旧版模型引用保留内联 variant、agent/command markdown 发现跳过 no…等（56 条提交）。
- 2026-11-09 基于 commit dc71d5f94b 补充：Console 事件 watch 唤醒本地会话、Console 配置、Code Mode 目录增量更新指名变更、部分目录新增签名共…、MCP 调用跳过服务器自报 outputSchema 校验、构建元信息必需服务化、flag 渠道默认不再静默回退 rel…、v1 迁移保留 provider baseURL、Console 模型目录增删 Frantic Ferret…、desktop 打开路径失败报错（32 条提交）。
- 2026-11-10 基于 commit 06aa6da22e 补充：Copilot 走原生 ai 协议并新增 experimen…、Claude Agent 指令/工具变化不打断 parked…、cache warming 运行时重写、MCP OAuth 凭据统一刷新、Console watch 两道限流、ACP 支持 _session/steering 扩展方法、v1 迁移保留目录能力、登出清远端配置、追踪 span 带会话/agent/命令标签等（93 条提交）。
- 2026-11-16 基于 commit c5e741e787 补充：subagent 工具一律后台运行、shell 超时到点前台转后台、后台停止、默认 2 分钟、会…、Code Mode 删 AST 解释器只留字节码 VM 并扁…、MCP 客户端接事件流、视频生成毕业为正式 API、Code Mode 工具按模型支持自动 freeform、freeform 段、工具输出契约字符串化——edit 摘要、write 确认、s…等（252 条提交）。
- 2026-11-17 基于 commit fd9137efec 补充：full_codemode 旗标、后台压缩转正为默认行为、HTTP 中间件按调用作用域生效、覆盖媒体操作的提交/轮询/…、存储缺陷可读 500、ACP 后台 shell 唤醒回合流式、shell 解析器按方言处理 ANSI-C 未知转义、reasoning_details/opaque 按模型声明…（37 条提交）。
- 2026-11-18 基于 commit 9cfff5f24d 补充：定时任务重写为 automations、会话中途工具变化、full_codemode 路线铺满、codemode 包语言层拆分、快照 lossy 判定随拆分消失改写为现状：无钩子扩展的宿主…、指令发现支持 CLAUDE.md 回退、插件更新、flag 注册表七项更新为八项等（93 条提交）。
- 2026-11-19 基于 commit 49cbcd8c0c 补充：opt-in-only 旗标类别取消、full_codemo…、Bun.file/Bun.write/Bun.Glob 进…、工具、import 拒绝说明原因、后台 Code Mode 脚本呈现、watch_mcp_event 更名 list_mcp_ev…、Copilot 凭据换 COPILOT_GITHUB_TOK…、文件路径权限规则 macOS 大小写不敏感等（44 条提交）。
- 2026-11-20 基于 commit 11883188a6 补充：环境、machine 驱动层、edit/patch 拒绝重写非合法 UTF-8 文件、todo 重新成为唯一 opt-in-only 旗标、注册表…、Code Mode 过 test262 用例八处、app 把 Code Mode 脚本、Console watch 静默 30 分钟重唤醒、name@latest 插件自动更新等（73 条提交）。
- 2026-11-21 基于 commit 1bd37e7903 补充：远程机器链路整组、Code Mode 七处、自动化五处、会话全文索引、非用户输入标记统一、home 目录记忆工作区、桌面浏览器面板十一处、Claude Agent 多配置目录轮换等（113 条提交）。
- 2026-11-22 基于 commit 9a2f16d165 补充：配对机器免审批并移除"allow 必须写出机器名"的约束、扫描器无法分析的 shell 命令按 deny 规则拒绝或请…、shell 结构化结果说明无退出码原因、顶层 Code Mode 调用记为 execute 程序、浏览器登录复制到远端页面不阻塞界面、工作目录解析收敛成一个函数、到机器的字节转换加速、桌面端九处等（38 条提交）。
- 2026-11-23 基于 commit 030e8d75d3 补充：Rust 原生客户端 packages/cli-rs、ChatGPT 套餐模型清单、read 工具跳读块递增、MCP Events beta 投递、Code Mode pinned 工具完整描述、数据看板周视图、收件箱侧栏列出草稿、Windows AppUserModelID 隔离等（36 条提交）。
- 2026-11-24 基于 commit c7d0d38027 补充：会话工作目录、权限整体禁用判定改为顺序折叠、自动化四处、工具五处、Code Mode 本地 API 、模型服务档位三处、存储、多段快捷键等（75 条提交）。
- 2026-11-30 基于 commit c3532611c7 补充：记忆工作区跨项目共享与旧目录迁移、机器 Durable Object 休眠与状态 union、Shell 生命周期统一与 grep 50 KB 上限与 read 整行、AGENTS.md 经 Environment.files 发现（305 条提交）。
- 2026-11-25 基于 commit c73a4d4c4d 补充：权限策略代数与无人值守裁决、技能从 MCP 服务器加载与按需正文、插件自动化与中止语义、环境入口统一与 worker 拉模式与 workerd 工作区保活、Code Mode 拉取与读取五笔、agent 指令、服务档位定价五笔（71 条提交，revert 两条不计）。
- 2026-12-01 基于 commit 9e65f320a0 补充：MCP 断连工具保留三十天与指数退避重连、记忆工作区目录改名 files/、MCP 技能默认不问、Luau 换 psychoscript、settleError 权限结算归一、bash 超时头部尾部保留与文件写入锁串行、Code Mode 上限常量删除、EnvironmentPath 跨操作系统、models.dev 预编译 gzip 快照、推荐 API 旗标移除转默认、归档会话不自动解档、OAuth revoke 扩展、插件中止错误归一化、池化事件分域、传输层十分钟 headers、workerd 加固与 peer link 留守方五秒关闭、沙箱收紧（68 条提交）。
- 2026-12-05 基于 commit c3794f2401 补充：Code Mode durable 三相扩到 core 工具面与服务器重启扫除、计划性交接与快照文件存储、shell 输出保留与 Code Mode shell 无超时、机器文件路由与签名 ticket、MCP resilience 常开与 McpLifecycle 状态机、Blob API、AI SDK 公开面重排（Api 值加 Promise 调用面）、实验性审批与保存策略、Google AI Ultra 登录与 ChatGPT 账号模型清单、新会话默认最近模型、cancel 工具、ripgrep 入发行包、http.request 钩子应答与手机通知插件、机器更新链路、消息 token 记账改准（367 条提交）。
- 2026-12-07 基于 commit fcafe023c4 补充：实验性有状态 Code Mode REPL（快照落库、暖解释器上限、repl-reset 通知）、classify 决策模型工具、Code Mode 挂起与 worker 稳定性修复群、音视频文件读取与压缩按字节估算、ai 层统一 Model 记录与 provider-owned auth 与 models.dev 打包、WorkspaceProvider 与 HostIdentity、机器控制优先级与中继 governor、共享 OAuth 回环流程、输出 budget 变更不断链（82 条提交）。
- 2026-12-08 基于 commit 16eb8926e1 补充：artifact 提供方接口定型进插件包与 S3/Cloudflare/Vercel 三提供方与独立表、密码保护的 PDF 发送前替换、压缩钩子窗口按会话模型标注、session.interrupt 拆除 full_codemode 门槛、Rust 界面 OSC 7577 恢复报告、REPL 并发单元格与闲置驱逐与生命周期收紧、fetch 响应持有判定改由快照、execute 说明的依赖步骤指引、插件 OAuth 回调错误保留、自动化子代理可选模型与超限返回值说明（75 条提交）。
- 2026-12-10 基于 commit 2d50bdddc2 补充：模型 identities 自定义展示名与 LiteLLM 端点模板与 Google AI Ultra 订阅与多媒体解析合并、错误分类统一 isRetryable 判定、MCP Apps 网关与远程 MCP 连接池、REPL psychoscript 升 0.16 与默认值、v2 会话契约 fork/revert 指令状态与 context usage 端点、远程访问策略与 env_secrets 拒载、home_memory 目录修复、plugin.use 入口校验、Rust 界面四特性毕业与 automations 对话框与 wire-v3 协议、定时任务 core 调度实现、AI 包出口收敛与导入环清理（233 条提交）。
- 2026-12-13 基于 commit 1bd6c99484 补充：ai-rs Rust 版模型接入库独立发布、@opencode/ai 面向 v1 的接口收拢（Effect 出公共面、AIError 静态成员、structured output 删除、Api.make）、OpenAI Responses 前沿协议（异步工具、池化 WebSocket、持久推理）、Code Mode REPL 快照加固与真实 globalThis、codemode_shell_timeout 超时与 wait 工具、explore 条件 execute、付费媒体任务不重试与 Job.Progress、Go 订阅接入（状态机、A/B 与远程 kill switch、GoRefusal 解码）、automations 生命周期状态机与原位更新与 timeout 声明制、MCP 重启识别与 schema 键序、session_tools 跨会话工具、machines wire-v4 通道复用、目录损坏恢复与注册表脚本生成与每日刷新、粘贴附件进 blob、语音与转写路由、Windows 组策略配置、企业身份三键转正、cli-rs psychoscript 0.6.0 与关停期限、终端 keepalive、托管结果原样重放与最后一步缓存保留（378 条提交）。
- 2026-12-14 基于 commit 6300f67162 补充：opencode-rune 仓库整体导入 packages/desktop 与 Electron/Solid 桌面栈清理与 Rune Web 挂接（免 cookie 配对）与 sidecar 引擎发布流程（签名、校验、撤销）、subagent 嵌套放开两层、wait 工具收紧为 steer 唤醒与选择加入与 Code Mode 可关与长等待退出通告保留、Code Mode 的 ArrayBuffer 跨扩展调用按副本传递、压缩摘要可折叠实验旗标、gui-experimental 插件创作类型与 plugin.toml 清单、内联音频（Chat Completions/Mistral/Meta Responses）与 Cohere 工具结果图像与 Bedrock Converse 视频与 Responses 图像 detail 默认、Foundry Claude 提示缓存、语音语言参数、kong/litellm 手写提供方保住 package 与鉴权形态、Go 区域限制两处、video_generate.duration 默认、远端输出读取失败明示原因、包分工表更新为 31 包（剔除 rune/desktop 两包历史后 35 条提交；desktop 包内部的 rune 历史提交不计入）。
- 2026-12-15 基于 commit bca8dc83d5 补充：模型接入——Bifrost 网关提供方与网关提供方发现前命名、GPT 输入窗口按 Codex 与计费清单价格档推断、1M 窗口 Claude 压到 432k（与 Anthropic 367k 压缩点一致）、GPT-6.3 Astra 系统提示词、Persistent 指令进会话上下文与 deadline/时钟提醒、OpenAI 订阅 modalities、identity 令牌发 Azure/Vertex 与 Azure 公司登录后保持列出与需要登录状态上报、Console 登出撤销 sign-in 与远程配置可设默认模型与压缩/工具输出/媒体限额、赠送层限额不显示重置时间、Claude Code 工具描述上限自理、Claude Agent 订阅模型补 family、Bedrock Converse 音频、TUI 登录状态检查失败即取消；工具系统——generate_image 支持最多 16 张参考图与 aspect/resolution、ripgrep 路径归一化按目标环境、glob 字面 null/undefined 目录、patch 上下文 Unicode 规范等价、job 阻塞计数代数核对、Code Mode 接受 TypeScript 类型注解；会话与存储——按字节裁剪保留远程媒体、会话序号恢复取四源最大、V1 API 会话历史升级保留、统计 token 计数钳非负、迁移根会话缺子路径仍显示；插件——plugin add 替换同名版本、Promise 方法返回公共 missing-session 错误、sidebar.footer 插件槽（契约 1.21）；TUI——暂存提示词跨终端、标签与终端选中按服务器分离、滑动窗口分页下回合时长稳定（153 条提交；desktop 包内部迭代不计入）。
- 2026-12-16 基于 commit 4e97712e1c 补充：会话与压缩——闲置压缩第四条触发路径（idle compaction：20 万 token 锚点、缓存寿命九成起窗、到点重读会话再决定、摘要在新提示词前换入）与 warming 分工、压缩摘要输出 budget 照 Claude Code 自选；subagent——subagent_join 旗标（成功回合报告扣住、父会话空闲含结算窗口时一起投、失败取消立即报、session.prompt 拒投父会话）、opencode run 不等无关后代子会话；Code Mode——快照指纹改 RUN_STATE_FORMAT 显式常量（应用发版不再连累快照）、中断只拒被打断的 agent() 通道、快照写入失败保留 REPL、MCP 结构化错误优先直调用回退；工具——question 工具由系统提示词按清单带教、ShellTool.reattach 幂等防重连竞态；存储——session_asset 会话媒体索引表（来源五类、同文件同 key）；模型接入——Claude Agent 窗口量测扩到聊天启动与模型切换并清 CLAUDE_CODE_AUTO_COMPACT_WINDOW、未知窗口回退 1M、Bifrost 输入上限无条件生效、OpenRouter 标量推理细节重放、xai-video 排队进度与 DELETE 取消、托管搜索 402 报错指路；身份——command 身份输出校验从严（1 MiB 截断即败、过期不缓存）、发现与聊天同身份头、续期失败引导重登、四家网关认证失败作废发现缓存、MCP 服务器跟随身份变化；配置——Console 远端配置带 agent 与 warming、本地压缩/媒体设置盖远端默认、坏权限规则剔除保留可解析部分；插件——嵌套 worktree 剔除主检出插件副本、worktree.list 先刷新再列；MCP——单个资源内容读取并入瞬时重试；自动化——唤醒改带来源标注的合成消息、桌面输入框挂起自动化标记；界面——OSC 7501 程序状态上报（cli-rs 与 Mini、限本终端访问过的会话、未读结果计入）、generate 接口载荷扩 files/skills、git diff 上下文行数退到 100 万防 Windows 32 位溢出；桌面端小批（启动直达会话、免选项目、fork 链回原会话、后台结果折叠、工件图片内联、references 内搜索、健康探针与后台插件 worker 隔离）与 cli-rs 移植批、rune zero-DOM 性能重构各记一条（173 条提交）。
