# DeepSeek Harness（dsh）

| 源仓库 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) |
|---|---|
| 协议 | MIT |
| 主语言 | TypeScript |
| 笔记基准 | commit `5cbf6b8d61`（2026-12-15） |

DeepSeek Harness（简称 dsh）是 DeepSeek 官方开源的 agent harness：一套让 AI 智能体（agent）真正"跑起来"的完整支撑系统，管的是模型怎么被调用、工具怎么被执行、对话怎么被记录、危险动作怎么被拦截。它用 TypeScript 写成，是一个 monorepo（一个仓库里装很多独立发布的小包），`packages/` 目录下有近 300 个功能包、几十万行代码，底层构建在自带的插件框架 Cordis 之上。它目前处于 developer preview 阶段（跟进到 0.2.2-alpha 版本线），官方明说会有破坏性变更。它最大的标签是 **everything-is-a-plugin（一切皆插件）**：框架里没有写死的核心，连模型适配、工具注册、对话记录、智能体循环本身都是插件，理论上每一个都能被配置换掉。

这份笔记按问题组织，不按 dsh 的开发时间线：每个问题讲清它现在是怎么解的、为什么这么解、代价是什么。讲法上，每个特性都把"一次调用、一次启动、一次恢复"从头走到尾。项目演进过程放在文末修订记录里。笔记起于官方 0.1.6-alpha.2（commit `ddefc45fbc`，2026-09-21），跟进到 commit `5cbf6b8d61`（2026-12-15）。

## 它要解决什么问题

这一章回答两个问题：harness 这个词指什么；面对这个领域的共同麻烦，dsh 给出了什么答案。

先解释 harness 这个词。原意是"马具"，也就是套在马身上让人能驾驭马的那套皮带和挽具。放到 AI 领域，模型是那匹马：它只会根据输入生成文字，本身不会读文件、不会执行命令、不会记住上次的对话。harness 就是套在模型外面的那套"挽具"——把模型的一句话输出变成"调用工具、观察结果、再决定下一步"的完整循环，并把安全、记录、界面这些支撑设施补齐。

这个领域的多数框架有一个共同麻烦：核心是写死的。循环怎么运行、提示词怎么拼、工具怎么注册，都埋在框架代码里；想换个行为，只能去改框架源码，改完还要跟着上游版本维护补丁。框架作者预想的扩展点就那么几个，预想之外的需求很难塞进去。

dsh 对这个问题的回答很彻底：把"核心"取消掉。它的架构文档有一句纲领——模型适配器、工具注册表、会话日志、agent 循环本身，全都是插件，全部可以从配置替换。没有一处是"改不了的黑盒"，想扩展就是把一个新插件挂到其他插件旁边，而不是去修补某个特权核心。

它运行的形态有五种，对应五种运行方式（官方叫 profile，后面细讲）：`web`（浏览器界面）、`headless`（无界面的一次性运行）、`sdk`（给开发者程序调用的库）、`acp`（Agent Client Protocol，编辑器接 agent 的开放协议；这里只运行自动化的协议服务端）、外加一个 Electron（用网页技术打包桌面应用的框架）桌面应用。同一个内核，套不同的外壳。桌面版的做法也能看出这套架构的省力程度：Electron 里运行一个私有的 Desktop Host，Host 调用的就是同一个 `dsh` CLI 启动器和同一套网页界面，桌面进程只负责把本地页面和 Host 连起来——没有第二个"桌面版内核"要维护。

## 插件树是怎么拼起来的

一个运行中的 dsh 是一棵插件树。这一章讲这棵树的四个问题：插件机制靠什么框架支撑、一个可替换的能力怎么拆、启动时怎么按层叠规则组合、重名的注册怎么裁决。贯穿的约束是"可替换"与"可撤销"：任何一段功能都要能被配置换掉，换掉后不留残留。

### Cordis：底下的插件框架

dsh 的插件机制不是自己发明的，它建立在一个 vendored（把外部项目源码收进仓库统一维护）的开源框架 Cordis 之上。理解 Cordis 只需要五个概念：

1. **插件（plugin）**：一个实现 `Service` 接口的对象，往系统里装一段功能，也能拆下来。
2. **上下文（context）和服务**：context 是一个"服务仓库"，每个服务认领一个固定的 key，比如 `ctx.tools`、`ctx.llm`、`ctx.sessions`。别的插件按 key 找服务，而不是直接 import 某个具体实现——这是"可替换"能在类型层面成立的关键。
3. **`inject` 声明依赖**：插件写明自己需要哪些服务，框架等这些服务就绪后再装载它。装载顺序由依赖关系决定，不需要手工排启动清单。
4. **类型化事件**：插件之间不直接调用，而是声明事件、监听事件。事件有五种派发模式（见下表），派发模式是事件公开契约的一部分。
5. **注册即效果，可撤销**：插件做的每件事（注册一个提示词分节、一个工具、一个监听器）都登记成"效果"，插件卸载时这些事自动撤销，不留残留。

| 派发模式 | 是否等待 | 顺序 | 有返回值 | 典型用途 |
|---|---|---|---|---|
| `emit` | 否 | 按注册顺序 | 无 | 广播通知，听众多半只观察 |
| `waterfall` | 否 | 按注册顺序 | 有 | 拦截和改写，见下文 |
| `parallel` | 是 | 并行 | 无 | 互不相关的收尾动作 |
| `serial` | 是 | 按注册顺序 | 有 | 需要按顺序执行的步骤 |
| `bail` | 否 | 按注册顺序，有人出手即停 | 有 | "谁能答谁答"，答了就不再问别人 |

其中 waterfall（瀑布）最常用，值得把它的协议完整讲一遍。一个 waterfall 事件的每个监听器会拿到一个 `next()` 函数，整个链条这样走：

```mermaid
flowchart LR
    E["waterfall 事件派发"] --> L1["监听器 1"]
    L1 -->|"调 next()，可先改内容"| L2["监听器 2"]
    L2 -->|"调 next()"| L3["监听器 3"]
    L3 -->|"调 next()"| DONE["链尾：事件完成"]
    L1 -.->|"不调 next() 直接返回"| TAKE1["监听器 1 接管，2、3 不执行"]
    L2 -.->|"不调 next()"| TAKE2["监听器 2 接管，3 不执行"]
```

调用 `next()` 表示"我改完了（或我只是看看），请传给下一站"；不调用 `next()` 直接返回，表示"这个决定我接管了"，后面的监听器根本不会执行。像流阈值上每个质检台拿到产品，可以盖个章放行（改一改再 `next()`），也可以直接拦下（不调 `next()`）。审批、请求拦截、提示词组装用的都是这个模式。

### 能力挂载点：三段式拆分

dsh 组织功能的基本单元叫 capability seam（官方用词，可以理解成"能力的挂载点"）。一个可替换的能力要拆成三个角色：

- **Service Definition（服务定义）**：声明接口和 `ctx.<key>`，只说"这里能干什么"，不带实现。
- **Service Provider（服务提供方）**：真正干活的实现，可以随时换一个。
- **Consumer（使用方）**：用这个能力的代码，常常是一个模型能调用的工具。

三个角色的关系，加上三个真实能力的例子：

```mermaid
flowchart LR
    DEF["Service Definition 服务定义<br/>声明接口与挂到 ctx 的键名，不带实现"] -->|"提供方实现它，可随时换"| PROV["Service Provider 服务提供方<br/>真正干活的实现"]
    PROV -->|"使用方调用"| CONS["Consumer 使用方<br/>常常是模型能调的工具"]
    DEF -.->|"例"| EX["ctx.fs + 本地实现 + read/write 工具<br/>ctx.compaction + 压缩后端 + /compact 命令<br/>ctx.skills + 多种提供方 + skill 工具"]
```

官方文档明确要求：新增一个能力就要把三个角色都设计出来，只写其中一个不算数。这样拆的回报是"换一处、动全身"：文件系统和子进程共享同一个"执行世界"，把它们的提供方指向一台远程沙箱，Bash、PTY（伪终端，模拟一个真实终端窗口让程序以为自己处在交互式终端里）、代码导航（LSP，语言服务器协议，编辑器查定义、补全用的标准协议）就全部跟着搬到沙箱里运行，不需要为每个功能单独写远程版。

### Profile 与 Bundle：组合的层叠规则

启动时按层叠规则组装出的那棵树，就是实际运行的 dsh。组合涉及三个概念：

- **Bundle（插件包）**：一批插件和配置打包成的分发单位，类似"安装包"。`dsh-base` 是最基础的包，提供模型适配、工具、持久化、沙箱与审批策略、设置、凭据、遥测这些几乎所有运行方式都要的东西；`dsh-web-app` 在它之上加浏览器界面，`dsh-headless` 加无界面运行器，以此类推。有个刻意留下的例外：`sdk-minimal` 是一个自足的最小包，不叠加 `dsh-base`，专门给想要极简依赖树的 SDK 用户。
- **Profile（运行配置）**：一个有名字的组合方案，写明叠加哪些 bundle、额外装哪些插件，还可以带自己的补丁文件。官方自带 `web`、`headless`、`sdk`、`sdk-minimal`、`acp` 五个。
- **Patch（补丁）**：以 id 为目标，整行替换某个插件的配置，或者插入新行。

启动时这些配置按固定顺序叠加，越靠后优先级越高，最后得到的那棵树就是实际运行的系统：

```mermaid
flowchart TD
    B1["第 1 层：各 bundle 的配置<br/>按 profile 列出的顺序依次应用"] --> B2["第 2 层：profile 自带的 cordis.patch.yml"]
    B2 --> B3["第 3 层：用户主目录级的补丁"]
    B3 --> B4["第 4 层：命令行 --patch 传入的补丁"]
    B4 --> TREE["最终插件树（实际生效的配置）"]
    TREE -.->|"dsh --profile web --dump-config"| SHOW["整棵树完整打印，每行都能被你自己的补丁替换"]
```

插件装上之后由 `plugin-manager` 服务管理运行期的增删改：装一个 bundle（底层走 pnpm，失败会自动还原 `package.json` 和锁文件）、启用停用某个插件、热重载（HMR，hot module replacement，改了代码不重启就换上新版本）配置和模块。面对多个可用的公共插件注册表时，它选择第一个能正常响应的——装插件"从哪拿"不写死，哪个源可用就用哪个，一个源不可用不会卡住整个安装。

装插件还有一道**兼容性检查**：安装插件和 profile 启动时，对照插件声明支持的 dsh 版本范围（peer 依赖）检查运行时版本，范围不匹配的插件**拒绝加载**，除非用户显式确认精确版本豁免——豁免用 `version-exemptions` / `allow-version` / `revoke-version` 管理并持久化。拒绝时给出的是类型化的理由（typed refusal，"为什么不让装"是明确的原因而不是一句笼统的报错），而且不兼容提示里不暗示"可以让 agent 自行开豁免"——豁免是用户自己的决定，不甩给模型。

组合包还能声明自己支持的宿主操作系统：`package.json` 里的 `dsh.bundle.platforms` 是一个非空的 Node 平台名列表（比如 `["darwin"]`），启动器在读取组合包 patch 之前就校验它（`packages/boot/app-boot/src/bundle-platform.ts`）——宿主不在列表里时跳过整个配置层、保留已保存的选择、经 `skippedBundles` 报告原因，其他层照常生效，省略字段则允许所有平台（commit id: eb8efe）。plugin-manager 在保存启用选择之前做同一检查、不支持时返回 `unsupported-platform`，包操作后的自动启用也查（commit id: c7b6fb）；`listBundles` 按展示声明与宿主平台支持生成 `listedByDefault`，不支持的组合包默认不出现在主列表或"更多"里，profile 显式安装的依赖与已保存的选择仍可管理、显示平台原因并允许关闭，官方离线目录携带同一份包级平台声明，不用解析提供方代码就能检查未安装的条目（commit id: 205a46；`packages/boot/plugin-manager/README.zh.md:42-44`）。这条机制的第一个使用者是只在 macOS 上有原生提供方的 Computer Use 组合包（见"审批与安全"）。

`--dump-config` 的价值要说透：系统没有隐藏的组合过程，你机器上实际启动的整棵插件树会被完整打印出来，所见即所得。排配置问题时，不用猜"到底哪层补丁生效了"，打印出来一层层对。

插件树的周边还有两块。**插件市场**：Discover 标签页读取配置里声明的插件市场索引（format-1 校验、内联图标上限 32 KiB），宿主抓取 http(s) 索引后在 worker 线程解析并缓存，搜索用模糊的多语言匹配，安装时选定版本并检查 `engines.dsh` 兼容性；Creator 模式有 `plugin_market` 工具列索引、插件与版本；整包是显式的 opt-in 实验（commit id: 3de3a9）。**宿主版本门控**：浏览器页面只应用"启动自己所处版本"的宿主图与重建帧——宿主升级到另一个 release 后，页面收到的一切热替换都被忽略，弹一次"重新加载以使用新版本"的对话框；用户拒绝后停在旧版本，宿主再换 release 才会再次询问，页面只在内存里记住上次拒绝的 release（commit id: f52abc；release 是宿主的版本身份，由版本号加可选的源码提交号组成）。

### scope 与分层注册表

那么多插件往共享的 `ctx` 里注册东西，名字撞了怎么办？dsh 的答案是**按作用域（scope）分层**，而不是全局一刀切。

每个注册（一个工具、一个提示词分节、一个技能提供方）都会落到某一"层"：宿主和仓库自带的插件落在**全局层**；由某个 agent 预设（preset，一种"给特定智能体预置一组插件和配置"的机制）挂载的插件，落在**那个预设自己的层**。规则是：名字只在同一层内保证唯一，不要求全进程唯一。读取时，系统把全局层和当前作用域的层按链条合并，**离得近的那层直接赢**——当前层注册了同名工具，全局那个就被盖住。

好比公司总部有个规章叫"报销流程"，销售部自己也有一个"报销流程"。员工在销售部办公，按部门的走；名字重复没关系，因为裁决发生在具体的语境里。这让"特定场景特事特办"成为常态机制，而不是需要绕过的冲突。实现上这是 `packages/core/scope` 里的一个纯库（不依赖框架）：`ScopeKey` 是一个只比较身份的不透明对象，运行中的 dsh 直接拿活的 Agent 对象当 key；全局层始终存在，每个作用域的层按需创建，读取时按插入序合并、按作用域遮蔽。

预设的归属也可以事后定。日志里没有记录预设的会话——导入的 DeepSeek 聊天、或 profile 没有 roster 时建的会话——打开后带着既有回合，此前没有任何入口选一个预设。现在注册表在这样一个会话的首个回合开始前允许补选：回合开始时注册表按记录的预设固定归属，并把组合好的预设记录在案；活动 agent 的组合预设可以从 Remote 读取；Web 输入框在回合开始前一直显示预设选择器，回合开始后头部标签改显示预设名（commit id: e439866cb8）。SDK profile 也有了自己的预设挂载形态：`sdk-preset` 档把 Web 的 agent 预设装进 SDK 运行（commit id: 25e1c366a0）。

### 事件的三类分工

官方架构文档说："事件就是扩展点，改大多数东西之前，第一个要决定的就是选哪类事件。"事件分三类：

- **会话事件（session events）**：持久的事实，追加到会话日志里，重启后还在。比如"用户说了什么""工具返回了什么"。
- **智能体事件（`agent/*`）**：携带活着的 Agent 对象，用来观察或拦截正在进行的工作。比如 `agent/pre-step`（某一步开始前）、`agent/request`（即将请求模型）。这些是活的、短暂的。
- **能力事件（`fs/*`、`tools/*`、`telemetry/*`）**：给某个具体能力挂策略和适配器。比如 `tools/pre-execute` 在每个工具执行前给安全策略一个放行或拦截的机会。

隐含的原则是：**"要留给以后查的"和"正在发生、要实时响应的"必须分开存储、分开传播**。混在一起，系统很快就分不清哪些是要留档的事实、哪些是转瞬即逝的现场。

这个区间新增了一整块子系统：**IM 接入**（即时消息平台接入，实验包）。底层在 `vendor/im`：Adapter/Mode 抽象、流式发送与编辑、重试与幂等语义，配上 Lark、QQ、Telegram 三个适配器；`dsh-im` 提供平台无关的宿主——存已接收消息、跑消息瀑布、托管会话、带持久化回执地发消息，模型侧挂 `im_read`/`im_send` 等工具；`im-markdown` 注册 `<markdown>` 元素让同一段模型输出在各平台按各自方言序列化；`im-session-commands` 提供 `/stop`、`/clear`、`/new`、`/status`、`/compact` 等透传命令。架构随后收敛为**运行时 bots**（commit id: 77cd986a32 等）：平台插件注册"怎么运行一个 bot"，`im-connector` 存 bot 记录与密钥（QQ、飞书都靠扫码绑定），每个启用的 bot 向 `ctx.im.sources.provide` 提供自己的准入规则与派发会话，插件页随时增删（`packages/experimental/im/src/index.ts:1-7` 的契约、`im-connector/src/index.ts:85`）。代价写实：每条平台请求都有传输超时，媒体抓取只允许已准入的 URL 并受字节与 DNS 截止时间约束。Telegram 侧另有一个 MTProto 适配器（`vendor/im/adapter-telegram`，基于 mtcute 库）：支持 bot 与用户两种身份、相册、inline keyboard、草稿与编辑两种流式驱动、跨数据中心下载，授权密钥作为凭据持久化、更新游标与 peer 缓存放在可重建的存储域——但它目前只在树里、没有任何 bundle 接入它（提交时的挂载行在后续架构重构中被移除），Telegram 平台尚未接入运行时 bots 注册。Client（浏览器端）插件的运行环境也分了层（commit id: f5d022c58e 等 12 处）：常驻插件包可以申请脚本隔离的执行环境——同源 iframe 实现（`IFrameScriptRealm`，`packages/client/script-realm-iframe/src/client/iframe.ts:1,13`）给每个包一个隔离的全局环境、同时共享普通对象引用，脚本放置在加载时决定并固定到页面重载为止；包根复用 `./client` 类型的地方强制走 `/client` 子路径，脚本工具做静态检查；新增 document portal 与 viewport hooks 让业务插件拿文档级挂载点，选择加入的包样式挂到既有 slot 根上做作用域隔离；客户端整体升到 React 19。桌面端发布渠道收敛成一套明确的规则（commit id: 4418bd1ba0 等 12 处）：设置迁移到 v1 格式，未解锁的渠道锁死 stable（选择器要连点五次版本号才显示），公开 develop 渠道默认走 development feed，打包渠道与发布目标渠道解耦，生产发布自动化为 nightly-only；新增 `ctx.remoteConfig` 只读远程配置服务——后台拉取固定配置端点、版本化存储域缓存、支持订阅配置变化、拒绝的快照在刷新时重建（`packages/boot/remote-config/src/index.ts:1,25-27`）。桌面媒体的帧通道搭好了基础（commit id: 5cff6056ba 等 6 处）：`ctx.sharedTexture` 让 Host 进程向呈现宿主提交 GPU 支持帧的独占声明（带支持能力检查与拒绝原因、同一纹理的导入跨帧复用），`frameForwarding` 在其上提供通道语义——生产者开通道、渲染器应用 viewport 并跟随通道状态；Office 预览已用这条帧通道把文档页送进渲染器。语音两个实验包随后上架：read-aloud 把回复按句子/子句切段（UTF-16 单元上限 100、强弱停顿标记）逐段合成朗读，读到一半停止不提交后续段，bundle 详情里可选音色试听（`packages/experimental/read-aloud/src/segments.ts:1-4`）；语音输入新增 DeepSeek 云端识别器——录音送 `/v1/tools/asr`、经 `ctx.deepseekAuth` 认证、登录后可用（`packages/experimental/speech-to-text-deepseek/src/index.ts:2,25`）。

## 主轴：没有写死的核心，一切皆插件

上面这些机制拼起来，就是 dsh 对"框架写死"这个问题的完整回答，值得把因果链串一遍。

Cordis 让"可替换"在类型层面成立：服务按 `ctx.<key>` 查找而不是直接 import，换实现不用改调用方。三段式拆分（定义/提供方/使用方）把每个能力切成可独立替换的三瓣，换来"换一处、动全身"——把文件系统和子进程的提供方指向远程沙箱，整批能力跟着搬家。Profile/Bundle/Patch 让"怎么组合"本身成为可配置、可复现、可审计的对象，`--dump-config` 把组合结果完整打印。scope 分层让重名不冲突，特定场景可以特事特办。事件三类分工把扩展点标清楚，waterfall 模式给每个扩展点标准的拦截协议。

这条主轴的极致演示是 **Claude Code mods 兼容层**（实验性）：把 Claude Code（Anthropic 的编码 agent）的 mods（mod，Claude Code 生态里对 agent 行为的修改包）以 DSH 插件的形态运行起来。一个 mod 用 `defineMod()` 构建成标准 DSH 插件，围绕 `register(on, options)` 组织；桥接层是 ClaudeCodeMods 服务（`ctx.claudeCodeMods`），保管已加载的 mods 并转发它们的事件。设计上有几处克制：`prompt.submit` 的上下文改为追加在用户自己的 prompt 消息后面的文本块，桥接层不新增消息来源类型，持久化记录和重新生成的 schema 都因此省掉；mod 画的界面（Web band，用 Claude Code 的 Box/Text/Button 组件词汇画在 DSH 的主题 token 上）经 watchBand/pressBand 往返，按钮点击带着绘制时的代次号回去，防止点了上一个画面的按钮算到这一代的头上；官方兼容文档逐条列出 mod 经桥接与在原生环境里行为的差异（打包、事件、链、`$` 成员、绘制、测试），覆盖通读源码评估过的四个官方 mods。

plugin.json/hooks.json 专用加载器、插件目录检测和动态 import 这套旧装载机制已全部废弃——"修改包"就是插件，不再有第二套装载机制。用插件框架兼容竞品生态，等于把"扩展从哪来"的选择权交给用户。

代价也要说清：没有特权核心，就没有"改一行就好"的中心。任何功能都要走"定义、提供方、使用方"的完整拆分，简单改动的路径更长。dsh 用配套设施补偿：`--dump-config` 让组合可见，文档和类型同源校验让约定不漂移（见"可复用的做法"）。

## Agent 循环

这一章讲 agent 一次工作的完整过程：一轮工作怎么切级、从输入进来到回合关闭中间有哪些可挂扩展点的位置、插件怎么向一个正在工作的 agent 投递消息、工具调用的结果何时才算发布。约束是拦截点要细、取消与收尾要可追溯。

dsh 把 agent 的一次工作过程切成两级：

- **step（步）**：一次"问模型 + 执行模型要的工具"的完整往返。
- **turn（回合）**：零个或多个 step 的集合，从输入被认领开始，到没有任何欠着的事为止。

一个回合从输入进收件箱开始，到 `agent/turn-stopping` 之后关闭为止，中间的每个环节都是一个可挂扩展点的位置：

```mermaid
flowchart TD
    INBOX["收件箱（Agent 句柄上）<br/>next-turn：排队普通输入，各自开新回合<br/>next-step：急件，当前回合最近的 step 边界插入<br/>inject：只注入模型可见上下文、不唤醒驱动器"]
    INBOX --> CLAIM["认领输入"]
    CLAIM --> ASM["组装系统提示词和工具清单"]
    ASM --> PRE["agent/pre-step：决定放行哪些消息"]
    PRE --> REQ["请求模型（经 llm-pi-ai 走 pi-ai 统一 API）"]
    REQ --> STREAM["流式接收回复"]
    STREAM --> P1["tools/pre-execute（工具审批插在这）"]
    P1 --> P2["tools/execute"]
    P2 --> P3["tools/post-execute"]
    P3 --> MORE{"工具结果需要再问模型？"}
    MORE -->|"是，开下一步"| PRE
    MORE -->|"否"| STOP["agent/turn-stopping 后关闭回合"]
    ERR["agent/request-error<br/>请求出错时决定要不要重试"] -.-> REQ
    CANCEL["cancel 带原因（用户 / 父级 / 钩子 / 销毁）<br/>记进 turn/end 事件"] -.-> STOP
```

分两级的理由是**拦截点可以精确到步**。"工具执行前先过审批"插在 `tools/pre-execute` 就行，不用碰循环本身；"模型请求出错后决定要不要重试"有专门的 `agent/request-error`。粒度切细了，扩展点才能又多又稳。模型请求经 `llm-pi-ai` 包走 pi 项目的统一模型 API（pi-ai）发出，适配层支持 pi-ai 的会话级提示词更新与工具更新——会话中途的提示词与工具变更按 pi-ai 的语义传下去；请求头也有挂载点（2026-10-31 合并，（commit id: a05a0d）、d54475a681）：waterfall 事件 `llm-pi-ai/request-headers`（`packages/llm/llm-pi-ai/src/index.ts:99`）让插件在每次推理请求发出前准备头部，监听器只能改请求自有的头、改完必须调 `next()` 传下去；harness 的归属头（attribution，告诉模型服务"这是哪个应用发起的"）在所有监听器之后强制覆盖——插件的头可以加，身份不能冒；监听器抛出的 TypeError 细节与非 Error 值替换为安全指引后才对用户可见，错误细节不当作泄密通道。借标准适配层的实际好处在这：上游协议演进，下游跟着升级就行。适配器与 OAR 运行时随后升到 pi-ai 1.10.0（commit id: 3ccebaa518）——模型目录随上游更新，桌面端的运行时补丁策略同步核对。回合的驱动侧随后多了一个持久收件箱的认领恢复（commit id: 85bd14a72c 等）：重启后把"已认领、未派发"的用户消息找回来（`packages/core/agent-loop/src/inbox.ts` 的收件箱投影、`agent.ts:400` 的 returnClaims），回合结算没有落袋时归还认领——排队消息不再因为一次重启凭空消失。时间的读取也统一包进 `<system-reminder>` 帧注入（`packages/context/time-context/src/index.ts:220`），与 todo 过期提醒走同一套注入通道。

### Agent 句柄与收件箱

插件（界面、钩子、编排器）编程时面对的是 `Agent` 句柄，它身上挂着会话、选项、状态和最关键的**收件箱（inbox）**。收件箱是两条有序的待处理消息队列，语义不同：

- `next-turn`：排队的普通输入，每条会在**自己的新回合**里被处理（`followup()` 投到这里）。
- `next-step`：急件，会在**当前回合最近的 step 边界**插进去（`steer()` 投到这里），像开车时乘客喊一句"前面路口右转"，不用等这趟到了再说。

还有第三种投递 `inject()`：只注入模型可见的上下文（文件变更通知、技能内容之类），**不唤醒**驱动器——agent 空闲时就先放着，下次被别的事情唤醒时捎上。取消（`cancel`）则带一个原因（用户取消、父级取消、钩子取消、销毁），这个原因会作为回合结束原因记进日志的 `turn/end` 事件，事后能查清"这回合为什么停"。回合之外的退出路径有自己的规矩（commit id: 0e5c47、681d947cad、dd54a745a6）：取消与静默 teardown（生命周期收尾，把零散的停止动作归成一个安静的终点）彼此隔离，teardown 期间迟到的唤醒被拦下，驱动器要求显式的生命周期信号、收尾期间的唤醒一并覆盖——关闭过程不再被半路来的事件拽起来；关机期间保存的权限与计划变更照常报告、不静默丢弃（commit id: 9fc22a）。

根 agent 的创建方式收敛成一条（commit id: e98d408df1、06cb453d25）：声明式的 agents 配置（写一段配置让循环自动建根 agent 的旧路径）整体移除，根 agent 一律经 `ctx.agents.create()` 由插件创建，配套的 config-start-failed 事件随之删除；启动时遇到残留的 `agents` 配置键明确拒绝（commit id: 833b74ff42），随后放宽了一档（commit id: fa95a067ea）：废弃的 agents 配置在启动时忽略而非拒绝、空的 legacy 列表直接接受——存量部署不再被旧的空配置拦住。测试侧的注册面也收编（commit id: 9cdde3d782 起 4 条）：测试专用 Agent 的注册从公共方法移到 `@deepseek-ai/dsh-agent/testing` 入口的 `registerTestAgent`——`AgentRegistry.register` 这个记录已构造 agent 的公共方法删除，测试夹具随后要求真实的运行时 Agent（commit id: 687f19ded1），注册的最终归属是 agent-loop-testkit（commit id: f64ef0b8bf），升级指南随版本线 v0.3.0-rc.2 更新（commit id: 347c985b42）。

**工具调用的三段 pipeline 把"结果何时发布"定清楚了。** `prepare`、`dispatch`、`complete` 三段分工（`packages/core/tools/src/pipeline.ts:306`）：dispatch 只执行 `tools/execute` 瀑布与工具体，返回"还需后处理"或"已是最终结果"；complete 先 `projectContent`、再 `tools/post-execute`，最后由 `:394` 的 `finish` 物化并通知 `tools/result`。成功结果的发布因此落在后处理策略结算之后——中间件改写了内容或值，观察者看到的是最终值（commit id: 25927c）。未注册工具的结果继续走同步发布，不为未知工具多等一轮后处理（commit id: 53dc37）。发布被拒绝的结果之前先等本次调用范围内的清理完成，清理失败先于结果对外可见（commit id: 99ecef）。取消语义是标准语义（commit id: ffbdd6）：取消后成功一律转成 `ABORTED`，未开始执行转成 `ABORTED_BEFORE_DISPATCH`；曾有一版提供过 `preserveSuccessOnCancellation`，让"消息已被目标收件箱接受"这类成功回执在调用方取消后仍报成功，现已收回。代价是结果发布多了一层等待，且 pipeline 不能强制终止同进程代码——工具体必须自己观察取消信号。

**PTC 的默认执行模式是持久内存运行时。** `executionMode` 的默认值为 `persistent-in-memory`，函数体与 REPL 语法统一走它，`replScoped` 默认开启（`packages/ptc-runtime/ptc-runtime-node/src/config.ts:42`、`configuration.ts:13`）。scoped 的语义是：同一个 Agent 保留一个进程与 REPL，后续调用拿到的是此前顶层绑定的副本，而不是共享的可变对象——跨调用有连续性，一次调用改坏的变量不会污染下一次。一次 `run_code` 新建 Node 进程的启动代价太高，这是默认值落在持久模式上的直接理由；代价是持久进程常驻内存，堆上限与输出上限必须显式约束，跨调用状态需要显式 `release(agent)` 退出，环境初始化器只能在持久模式下注册（`index.ts:63`），模式切换会让注册失败。

## 工具系统

工具是 AI 的手脚：读文件、执行命令、查网页，都是工具。dsh 里每个工具注册成一个 `ToolDefinition`。这一章回答的问题：模型能看到的工具信息怎么受限、一次调用经过哪些检查环节、失败用什么语言表达、代码怎么直接编排工具、联网与 MCP 能力怎么管理、工作目录与沙箱边界在哪。贯穿的约束是"能力与默认行为分开"——工具提供能力，开不开、给不给模型由部署决定。

### 两副面孔：模型可见的说明书与内部实现

工具有两副面孔，两副面孔被硬性隔开：

- **给模型看的**只有名字、描述、参数说明三样（`ToolSchema`）。注册表在生成这份"说明书"时用显式白名单，只放行 `name`/`description`/`parameters` 三个字段。
- **程序内部用的**——真正干活的 `execute` 函数、输出声明 `output`、超时 `timeoutMs`、并发分类器、界面展示回调——一个字都不许混进发给模型的内容。

为什么这么严？发给模型的每个字都占用它的注意力，内部细节漏出去轻则带偏模型，重则被恶意构造的内容利用。超时时间跟模型毫无关系，模型知道了只会分心。

### 执行 pipeline 与并发过滤

一次调用要走一条带检查环节的 pipeline，从模型发起调用到不可变的最终结果，每一站都有明确的职责：

```mermaid
flowchart TD
    CALL["模型发起工具调用"] --> PRE["tools/pre-execute<br/>可重排的放行/拒绝/询问瀑布，审批就挂在这"]
    PRE --> GUARD["注册的单向守卫"]
    GUARD --> EXEC["tools/execute<br/>工具在此执行，超时策略作为包装器挂在这里"]
    EXEC --> POST["tools/post-execute<br/>检查或替换结果"]
    POST --> FIN["工具自带的收尾回调"]
    FIN --> FINAL["不可变的最终结果"]
```

想给所有工具统一加一道检查，写一个插件挂上事件即可，不用逐个改工具。

两个实用设计。工具可以声明自己是"并发安全"的：模型一次发出多个工具调用时，声明安全的调用可以并行执行，没声明的独占执行；正式名单包括 glob、grep、job_list、list_agents、list_subagent_models、schedule_list、schedule_view、team_task_list、team_task_get、cordis_inspect_list、cordis_inspect_query 与三个 MCP 资源工具——它们只读状态、不改父会话，兄弟调用允许重叠（commit id: 270e7c）。`ToolRestriction` 允许一个作用域对自己继承来的工具做 allow/deny 过滤（给 subagent 裁剪工具时用），而被作用域自己注册的工具不受过滤影响——裁剪别人的，不裁自己的。工具调用随后带上了执行环境（commit id: f4a6cb3993 等 6 处）：`ToolDefinition` 新增 `environment` 声明——不声明表示只能本地跑，指错环境直接以 `ENVIRONMENT_UNSUPPORTED` 失败；`bound` 表示在每次调用目标的环境里跑、从调用的 `exec.environment` 读句柄（`run_code` 就声明为 bound）；`explicit` 与 `independent` 不接受环境目标。环境注册表派生的工具副本用 `origin` 指回源定义，`resolveEnvironment` 在策略检查之前解析调用的目标机器与工作目录（`packages/core/tools/src/contracts.ts:122,190`）。实验包 `dsh-environment` 把工具体拆成守护进程侧输入输出与宿主侧状态变更两半，经具名环境与协议版本协商通信、支持 local 与 SSH 两种传输；`dsh-tool-environment` 再提供 switch/parameter/prefix 三种环境选择风格，`change_host` 工具记录会话级选择（默认关）。

### 带码的错误

无效的工具参数从此按可重试失败处理（commit id: 1cb8a4，PR 9396）：适配器把无效工具参数报为 `INVALID_TOOL_ARGUMENTS` 码化失败——模型传错参数时，上层重试与错误统计看到的是同一类可重试信号，脱离各适配器自行判定。todo 工具提醒 agent 调和过期的任务清单（commit id: 88e9fa）：任务列表与实际进度脱节时提醒更新，避免清单变成摆设；重复的 subagent 与 job 等待不再反复提醒（commit id: 9195 附近的修正）。模型适配层这一轮也有几处定形（commit id: b7fdfb6ab4 等 12 处）：pi-ai 统一后端升到 1.8.0，失败分类改为按 pi-ai 上报的响应错误判定，Gemini 的 MALFORMED_RESPONSE 不再默认重试（`packages/llm/llm-pi-ai/package.json:56`）；DeepSeek 推理请求开始带归因头——`x-deepseek-harness-session-type: subagent` 与 `x-deepseek-harness-subagent-parent-session-id` 经插件注册的扩展点统一加注、路由凭据排在其后（`packages/session/session-log-deepseek/src/index.ts:212-218`），会话日志上传同时限制为只发 deepseek.com 与显式列出的自定义端点（`:220-226`）；推理档位的 `off` 不再带 harness 自定义含义、改为跟随提供方语义，UI 选择器隐藏 off，Gemini 路由补上 xhigh 档。

工具的失败有一套统一语言：**带码的错误**。它取代了早期"一条裸消息、靠字符串猜原因"的失败形态，各子系统的失败收进类型化的 HarnessError，每个错误带机器可读的码与稳定名字（commit id: 5393d6、2c45f0d705、255c58d8b0、09bb00b640、d015886ce6、98e08f2fa2、4929e5fe64、e327098b9e、91a9ca82e5、6b3023d888 等）。各子系统的码与异常类型：技能工具的无效名字、未知技能、不供模型调用分别报 SKILL_INVALID_NAME / SKILL_NOT_FOUND / SKILL_NOT_MODEL_INVOCABLE，注册表校验失败报 SKILL_INVALID_DEFINITION，宿主读 SKILL.md 失败报 SKILL_READ_FAILED 并把系统错误作为 cause；create_worktree 报 WorktreeError；plugin-manager 的锁超时带码；plugin_market 只声明自己产出的码；mod 工具无人应答报 ModUnansweredError；钩子的拒绝与阻断记 HookError 码；CUA 驱动调用失败报 CuaDriverError；run_code 与 PTC 运行时失败带码；SubagentError 收成闭集的码、不再复用。

调用面逐个接上同一套语言：MCP 工具与资源失败分类（commit id: 274ca9），打到已关闭代次的调用报 MCP_SERVER_UNAVAILABLE（commit id: a2a30e），违反输出 schema 的结构化结果报 MCP_INVALID_RESULT（commit id: d2973c）；web_search / web_fetch 的参数失败带码（commit id: 6b87d9），web_fetch 的传输失败分类并在界面行里显示本地化的原因（commit id: c20a2b、02e5c89fdd）；terminal 工具失败分类（commit id: f0e23d）；pi-ai 提供方的失败按打头的 HTTP 状态分类（commit id: d17118）；bash/pwsh/fs/ptc 的未声明参数在配对与审批之前就按 ToolArgsError 拒绝（commit id: efc62d、bb1c5afcb0、a10f0eb7a0、95b08637ad）；plan 模式的读取者未就绪报 PlanModeError（commit id: 82c195）；ask-user 与 workflow 的参数与上下文失败统一分类（commit id: 5a8dc5）；取消被工具包装器抛出时也按取消分类、不伪装成工具失败（commit id: 9b4b27、5e5ef5091f）；liveshare 的每种拒绝在守卫与工具两侧共用一个身份（commit id: 996ed3、e5e44f473e）。这条线的动机与 PTC 的 fail loud 一脉相承：失败要能被程序认出来，模型与人才能对症处理。

### PTC：程序化工具调用

dsh 还支持 PTC 模式（programmatic tool calling，程序化工具调用）：让一段代码在运行环境里直接编排多个工具调用，每个工具无需绕模型一圈。安全上有一条硬规则：PTC 模式下只有"带父调用的子派发"允许执行真正的工具名，模型直接发起的调用会被拒绝——编排权收进沙箱里，模型只能递任务单，不能直接下手。PTC 程序的执行方式有三档（`packages/ptc-runtime/ptc-runtime-node/README.zh.md:12`、`:49`）：`per-call` 在全新 Node 进程里运行一个异步函数体；`vm-script` 把程序当 Script 求值、支持顶层 await，配 `scriptPersistence: true` 时按所有者保留 context——顶层声明、函数与对象身份（包括经顶层 `await` 初始化的值）留给后续调用，函数局部变量仍只在函数内有效（commit id: 7745b3、1f45e38279）；显式启用的 `persistent-in-memory` 为每个 agent 保留一个受限的 REPL（read-eval-print loop，交互式解释器，输入一行代码立刻执行看结果）。

临时进程与保留进程由同一套进程管理（commit id: c3473d）。无论哪一档，文件系统、网络与子进程操作仍是 Node 操作、受所选 OS 沙箱约束，PTC 工具调用保留注册表的可见性、排序、日志与审批规则，运行程序不改变 Session 的常设策略，被拒绝后也不自动重放程序（`README.zh.md:68`）。PTC 程序里的动态 import 由本地的接管入口处理（commit id: 091f00）：运行器代码可以给 `runNodeMain()`/`runPersistentMain()` 传一个 `ProgramImportHandler`，编译后的程序每次动态 import，处理器收到模块说明符、导入属性与程序的绝对编译文件名，然后三选一——`default` 交给 Node 的加载器、`redirect` 换一个说明符再交给加载器、`module` 把一个导出对象直接当成模块（`packages/ptc-runtime/ptc-runtime-node/README.md` 的"Runner import handling"节）。

程序的 Node 面可以整体收窄（commit id: f5e7e2fefc，PR 9631）。`disableNodeApi`（`packages/ptc-runtime/ptc-runtime-node/src/config.ts:54`，默认 false）开启时，运行器密封全局对象、禁用模块加载、禁止字符串代码生成（commit id: b213a353b1），`process` 全局不再暴露（`process.ts:204` 的条件挂载），Web 与网络 API 一并不可用（commit id: 8cb3cf99c2）——程序只剩编排工具这一件事可做；per-call 模式不支持这个开关，配置了直接报错（`config.ts:86`）。

导出值可以是任意运行器本地对象——原型、私有字段、闭包、循环引用都保持正常行为；处理器抛出就拒绝那次 `import()`，不回退。AsyncFunction 与 REPL 共享同步的 `registerHooks` 与符号键的全局导出桥，VM Script 走 `importModuleDynamically` 与 `SyntheticModule`——三种执行档各按自己的机制接管，处理器只有一份。

子调用有量与停两方面的控制。限额方面（commit id: d3e3a2、9ac3ef2ca7、21aa215092）：一个程序每分钟至多1024次子调用（`maxSubCallsPerMinute` 默认值），上限随运行超时放大——按超时的分钟数折算；计数发生在派发之前、失败的调用同样耗额度，耗尽即抛 `ToolCallLimitExceededError` 终止程序（`packages/core/tool-executor-ptc/src/config.ts:7`、`packages/core/tool-executor-ptc/src/ptc.ts:699-710`）。

宿主重置（commit id: 334922）：宿主不执行任何程序代码就能清空保留环境（retained environment，`vm-script` 档按所有者保留的那种），完成时向模型注入一条可见通知；重置失败抛 `CodeResetFailedError` 并挡住后续程序，直到重置重试成功。协作式取消（commit id: 9800c7）：取消或超时采用协作停止——运行时确认收到中断就保留变量、进程与状态原样都在；未确认则经3秒宽限（`stopGraceMs` 默认 3000，`packages/ptc-runtime/ptc-runtime-node/src/config.ts:44`）后终止进程并清空，错误消息写明变量是保留了还是清掉了（`packages/session/session-persistence-jsonl/src/worker.ts:163-168`）；中断清理期间的新调用排队等待。

persistent-in-memory 档的正式形态是 **scoped REPL**（`replScoped: true`，（commit id: 793ce7））。每次调用作为一个独立的 VM Script 在同一个保留 context 里执行，但每个程序从早前程序留下的顶层绑定的**副本**开始——后到的程序可以用任何关键字重新声明早前的名字，而早前的函数与仍在运行的代码保持自己持有的值，互不牵连。结果、顶层 await、错误与异步失败沿用既有 REPL 求值器；模块只经动态 `import()` 加载、以环境第一个程序所在目录为基准。指引把规则讲成程序的世界观（commit id: 3e1e50）：每个 `run_code` 调用在自己的顶层作用域运行一个程序，顶层声明与收到的名字是复制、引用不共享，程序要么使用复制的名字要么重新声明它；块级 var 不鼓励——它会改变后续程序复制到哪个值；失败的程序保留早前的值；import 基准固定在环境第一个程序，`process.cwd()` 跟随每个程序。

程序的呈现有固定形态：每个程序是首个目录下的隐藏文件（commit id: 5a398a），保留的绑定名不许占用（commit id: 968ea6）；程序输出可以用 `Harness.inspect` 选取、检查值以无损 JSON 渲染、嵌套图像经自定义检查收集（commit id: c1783e、b877eb6118、0191dbb0cf）；工具结果也能以它们的渲染文本进入检查（commit id: 500dcf）——模型看到过什么样的渲染，检查就拿什么样的文本。控制协议版本为 3。运行时只留 Node 一条线：Python PTC 支持与实验性 Python 运行时整体移除（commit id: 656533、d1cf1dede1），README 与指引同步收敛。保留环境的状态丢失也学会了主动说话（commit id: aa8992196b 等 12 处）：持久 PTC 环境（persistent-in-memory 的 run_code worker）失效时，运行时基类发出 `ptc-runtime/state-lost` 事件（`packages/ptc-runtime/ptc-runtime/src/index.ts:124-126` 的 `reportStateLoss`），PTC 工具注册层监听它，把对应 Agent 的程序状态标记为 pending，并在下一个可送达的模型步骤注入一条 `<system-reminder>`——告诉模型该入口的环境已重置，要重建变量与对象句柄、先核对文件和已完成的外部动作再重复工作（`packages/core/tool-registry-ptc/src/ptc.ts:225-227` 的监听、`:242-249` 的提醒文本）。提醒只在工具结果里给指引、跨提供方重载保持 pending、写进会话前不持久化，仅对保留状态的持久 PTC 生效；shell 侧配套上报新鲜的持久 Bash/PowerShell 状态，工作区切换会废弃旧 worker 并释放保留环境。

### 联网搜索工具

联网能力走 DeepSeek 自家的 Search 与 Fetch API（两组 web 工具，0.2.1-rc 线引入时整套放在设置开关后面、默认关闭，（commit id: fda98d）；0.2.2 线的设置页把 Search 与 Fetch 分成两个独立选择，Search 的默认改为 DeepSeek Search API（commit id: 385991））。实现里有个省 token 的细节：搜索分出的辅助 Messages 请求（给搜索接口做准备的内部请求）**显式关闭了 thinking**——这些辅助回合的生成正文会被 provider 丢弃，推理 token 根本没有读者；DeepSeek 模型默认开思考，不关的话每次搜索都白付一份延迟和输出 token（配套提交针对 #6099）。"谁会读这段输出"决定"要不要生成它"，这个判断对一切辅助请求都适用。

### MCP 服务器管理

MCP 服务器由设置驱动的管理器管理（commit id: 6acca4、6719b28294）。一个服务插件（`ctx.mcpServers`）拥有 mcp 设置命名空间，按设置文档调和一组 `dsh-mcp-client` 子实例：设置变了，条目就实时挂载、重建、禁用、卸载；组合入口（composition entry）是不可删的基层。增删改与启停走既有设置通道（修订号围栏、密钥脱敏），没有新增写 API；扁平的条目 schema 让标记为 secret 角色的 env/header 值可脱敏，写入时校验器直接拒绝无法服务的条目。`${env:NAME}` 与 `${credential:REF}` 模板在挂载时解析；凭据轮换会重建引用它的服务器，顺带治好此前解析失败的条目。

状态有聚合视图（`list()` 与 `mcp-manager/status` 事件），终态失败用 `restart()` 手动恢复，`probe()` 可以不动活集单独试一个条目。插件也能注册服务器并经远程通道管理（commit id: 6719b2）。MCP 的授权是 OAuth 一整套（commit id: 7d3567、b8d8b3b06c）：授权授予与被动刷新挂在 mcp-client（`packages/mcp/mcp-client/src/oauth.ts`），授权的发起、取消与登出经 `mcp-manager` 可操作。每个 agent 有按需工具加载（commit id: 7e1035）：每个服务器一个加载器，模型用到时才把该服务器的工具注册进来，目录无需一次全量铺开。

官方插件提供了两个样板（2026-11-19）：Notion 插件经 `ctx.mcpServers.register()` 为插件的生命周期注册 Notion 的托管 MCP 服务器（OAuth 接入），配一句固定的系统提示词句指名这个集成；工具默认按需加载，每个 agent 看到的是一份工具索引（commit id: 230c5f）。Linear 插件同一形态：托管服务器挂在共享管理器下（服务器名 `linear`、OAuth 凭据键 `mcp-client/linear`）、插件提供命名指引；两个插件的账号都经共享的连接器账号注册表面展示、注册动作归 Host（commit id: 4f1a8b、6ab1a6、fcbe0615b5、96381fc888）——账号的展示与生命周期收在一处（Linear 插件早期由 ui-mcp-account 显示在插件页）。管理器随后补了两块（commit id: 720075b06e 等 12 处）：SDK profile 挂载管理器后可以请求**启动等待**——每个客户端可要求等首批 MCP 服务器的首次连接尝试结束（`startupWaitMs`，管理器侧提供"无服务器处于首次连接尝试"的等待原语，`packages/mcp/mcp-manager/src/index.ts:238-242`、`packages/sdk/server/src/index.ts:30,43`），等待溢出会关闭运行时并明确报错；断连的过期连接保留到重连延迟结束，会话被服务器拒掉的调用在重连后重发。实验的 Connectors 标签页集中官方连接器：品牌图标、已装列表开关、从卡片安装、缺账号时推荐连接器卡片，DingTalk、腾讯会议、Linear 先后上架；自定义 MCP 服务器以 profile patch 的 MCP 行持久化，可增删改并按连接器行样式渲染；`dsh-mcp-account` 让连接器插件注册 OAuth 服务器、在插件页展示账号并走管理器的授权/登出/重启。

### 工作目录与沙箱边界

沙箱权限请求的强弱有了宽容规则（commit id: dad92a，PR 9381）：请求比当前更弱的 `sandbox_permissions` 被接受为无动作（no-op），不再报错——调用方按自己的策略模板发请求时，更弱的请求不应成为失败原因；`WIDER_MODES` 派生出"哪种请求算更弱"的判定。

**工作目录是受管的会话资源，模型不能随手改一个字符串了事**（2026-11-18）。会话有工作区根（workspace root）：移动工作目录由锚定重定位完成——新位置必须落在允许的根内，重定位后相对路径照常解析（commit id: a71975，`packages/session/working-directory/src/index.ts:88`）。边界更严：工作区的移动只允许经 Host 操作发生（commit id: ed30d2），历史日志里存的工作目录变更事件不再被读取路径采纳（commit id: ad70a7）——目录状态以服务当前值为准，日志只作记录。

工作区根是**描述项目与画写边界的统一读数**（commit id: b6aa7b）：凡是要向用户描述这个项目、或画出可写边界的地方，都读 `rootOf(session)` 而不是头部目录——workspace-write 的沙箱策略、工作区文件服务与桌面文件拖放、变更记录器、客户端 Files 树、交付物、open-in-app 动作与 Session 行、新侧栏终端、@ 文件候选、技能目录、项目指令发现、LSP 工作区，全在这份名单上；模型的相对路径解析跟同一个根。读取口收敛成一个（commit id: dac3cf）：`workingDirectory.recordedRootOf` 返回记录的根、不带部署回退，沙箱策略与工作区文件服务共用"有根用根、没根用头部、再不行各用各的回退"一条规则；`dsh-sandbox` 导出 `additionalWritableRoots` 作为工作区旁边的规范额外根，sandbox-local 用它生成 ACE 与 runner 参数，不从可写根列表里切片。

沙箱策略本身在收缩职责（commit id: e3cd2e、623093c712、e448da7597）：`resolve` 只为 Session 作答，维护类策略（worktree 的移除与恢复）由 worktree 服务自己构造；写权只认 Session 自己的目录、配置声明的目录与 Host 插件经 `registerWritableRoot` 登记的目录，从链接检出的 `.git` 指针推导共享 Git 目录并授予的旧做法已移除；`.git` 指针本身不可信（检出可写，模型可以把它指向文件系统根），推导因此只接受 Git 为链接 worktree 写下的布局——指针指名 `<common>/worktrees/<名字>`、commondir 解析回 `<common>`、gitdir 指回检出自己的 `.git`、公共目录绝不包含根。

**工具执行环境子系统定名为 exec-host**（commit id: c753c36ca1，PR 10038）。此前的"tool execution environment"名下各处（包名、门禁 ID `verify-environment-functions`→`verify-exec-host-functions`、升级指南）统一改叫 exec-host。模型能不能自己换机器有了显式的说法（commit id: 6a80380574）：`ctx.toolExecHosts` 增加只读的 `allowHostSwitch` 与 `localAlias`——允许切换时，模型上下文给每条路径标出所在主机；不允许时，选中的执行主机就是这台 agent 唯一的机器，运行时上下文照此描述（commit id: 351939f960、f646f011ae）。`ExecHostContext` 上暴露了与 FileSystem 对齐的 files API（commit id: a67eda023c）：文件的读写走执行主机的文件系统接口，传输层按 64 KiB 分块流动（`packages/experimental/exec-host/src/byte-stream.ts:4` 的 `STREAM_CHUNK_BYTES`，帧上限之内取更小值，`protocol.ts:470`）。SSH 变体的远端安装脚本收进 `bootstrap/` 目录（commit id: 40bdf6a337、838adce48d）：二进制的引导设置只从 bootstrap 配置读取，固定版本的发布与静态安装器跨平台共享（commit id: 6998d41336、b58ff86eb8），Windows 安装器构建命令改用 deflate 压缩（commit id: 19ceb2cecd）。

**被人接管的终端可以还给 agent**（commit id: d1ee782e20，PR 10116）。人往 agent 的终端里敲过字，那个终端就被接管，agent 从此写不进去。侧栏现在在被接管终端的画面上提供"还给 agent"动作：terminal-controller 的 `handBack` 远程方法把输入控制交回 agent——shell 自己的进程组持有前台时直接执行，否则先要人确认；人自己打开的终端、已结束的终端、agent 已经用新的 `AgentTerminal.release()` 放弃的终端，返回 `unavailable`。交还之后 terminal-panel 的发送与信号恢复工作，人控制期间关闭终端会释放控制，指引与拒绝文案说明怎么交还。

### apply_patch 与默认关闭的能力

多文件修改有专用的 `apply_patch` 工具（2026-10-31 合并，PR 6747）：模型无需逐个调 read/write，提交一份 Codex 风格的补丁文本（参数名 `input` 也与 Codex 一致），一次描述对多个文件的增删改。执行分三个阶段：先解析补丁；再做整包预检——语法、改动块与目标文件的匹配、缺失文件一起查，任何一项不过就整包拒绝、一个字节都不写入（`packages/fs/tool-fs/src/apply-patch.ts:17` 的系统提示词把这条契约直接讲给模型："once applying starts, operations run in order, stop at the first failure, and are not rolled back"）；预检通过后按序提交，中途失败即停、不回滚——所以提示词同时要求模型在重试前重读受影响的文件。

要不要默认装，由部署决定：`packages/fs/tool-fs/src/index.ts:53` 的 schema 默认与 `packages/bundle/base/cordis.patch.yml:300` 里 dsh-base 组合的行都是关闭，把它交给模型是部署的显式动作——按自己的审批与回滚能力定。文件观察策略（fs-observation-policy，改前必读、写入带版本核对）同样默认关闭——write、edit 与 apply_patch 在所有 profile 下无条件变更，该包归为可选产品包；写入与编辑的指引不把观察策略说成默认，apply_patch 的指引要求足够的 hunk（补丁改动块）上下文。工具清单随后又动了三处（commit id: e0c79d0cd1 等 8 处）：`apply_patch` 进入 dsh-base、标准预设、ptc/cordis 预设与 PTC overlay，注册开关默认跟随 `edit` 的值（`packages/fs/tool-fs/src/index.ts:39`），工具说明写明"跨文件或分离区域的修改优先 apply_patch"；fs 层支持精确字节写入并用于暂存 IM 附件。Office 工具整体更名为 `document_render`/`document_convert`/`document_recalculate`（`packages/document/tool-document/src/index.ts:184,213,228`），office-kit 给 PDF 加了 Poppler 渲染器并排在 LibreOffice 之前（Poppler 只渲染 PDF，缺可执行文件时报 unavailable），LibreOffice Kit 升到 0.2.4 并按 glibc 选引擎。

工具提供的是能力，不是默认行为。

### action cards：模型到界面的结构化提案

模型与界面的交互还有一条结构化通道：`propose_action` 工具（`packages/experimental/action-cards`，2026-10 下旬，（commit id: 9980af））。一个实验包想在回答下方提供"要不要顺手创建一个个性化页面"这类可选动作，不需要自己加工具：模型先加载该实验的技能，再调 `propose_action` 提出提案；卡片在回合结束后出现在回答下方（浏览器半边在 `packages/experimental/client-ui-action-cards`），用户不点它就什么都不执行，用户的每次选择会被记录、在下一次请求时报告给模型。卡片类型（card kind）是可注册的——登记动作名、技能、详情 schema、动词与处理器，个性化页面与插件推荐都已改成这种类型（commit id: 9b04d7、fcb7340be1），两者现已合并为实验插件「个性化推荐」（commit id: d6d51b）。成本上有一条硬约束：会话里没有任何卡片技能加载之前，这个工具不出现——不占提示词，也不给模型空转的机会。卡片的出现方式有两条路，其一经 `propose_action` 工具，其二由回答里的 action-card 块围栏直接给出、由块本身向界面供卡（commit id: 945d00）。

### 系统提示词分节的日志化与增量接纳

**系统提示词是有名字、有顺序、可增删的分节。** 每个提示词贡献是一个 `PromptSection`，带名字、顺序、文本、完成标记与停止方式；组装时按名字去重，同名分节由更窄的 scope 覆盖。会话日志里写的不是一段拼接好的文本，而是 `system/message` 加上 `source.sections`——每个分节在 `content` 数组里的下标与停止说明的位置都记下来，文本与归属一起写进日志，重放时不必重新组装（`packages/core/system-prompt/src/index.ts`）。接纳走增量（`packages/core/system-prompt/src/admission.ts:87` 的 `assembleSystemAdmission`）：本次组装的分节与已提交的分节比对，只追加变化的那几段——新增分节追加一个文本块，停止的分节追加一条停止说明。插件可以在运行中增加、修改或停止提示词分节，而历史请求的前缀保持稳定，这正是分节化的目的。首次提交即使没有任何指令也写一个空系统头，后续追加才有稳定的插入位置。

读侧同样从日志折叠：`packages/core/system-prompt/src/projection.ts:67` 的 `sectionAdmissionsDefinition` 折出"已提交的分节集合"与 `needsRebuild`；`system/message` 没有 `source.sections` 时（旧版本会话、格式迁移、DeepSeek 导入）直接把 `needsRebuild` 置真，下一次模型尝试重建系统头。压缩是唯一必须重建的点——摘要把旧消息折进 `compaction/summary` 之后，旧分节的文本已经不在可见历史里，`index.ts:833` 的 `systemUpdates` 用新组装结果替换旧系统头并清掉后续已空的系统消息（`packages/compaction/compaction-basic/src/region.ts`）。代价有三条：`stateVersion` 升到 4，旧日志与导入会话统一走重建；重放实现要理解 `contentIndex`、`noticeIndex`、`retired` 与 `reset` 四种记录；压缩点的重建会改变请求前缀，那一点的缓存必然作废。

## 系统提示词

系统提示词是每次对话前程序悄悄发给模型的那段"公司规章"：你是谁、能用什么工具、要遵守什么规则。多数程序把这段话写死在代码里，dsh 把它做成了一套拼装系统：

- **分节注册**。每个插件可以贡献一段提示词（`PromptSection`），带名字和排序号 `order`。组装时按排序号从小到大拼接。一本员工手册不是一个人写的，HR 写考勤、技术部写规范、安全部写守则，最后按章节装订。
- **固定槽位**。"人设前缀"（`deployment:persona-prefix`）和"人设后缀"两个位置是预留的，全局配置和各插件都可以往里填，保证身份设定总出现在固定位置。
- **`complete` 节**。某个插件可以声明"我的这段就是完整提示词"。组装流程照常执行完毕（工具、变量还要解析），但最终只保留这一节。声明了两个以上就会报错——"谁说了算"必须唯一。
- **拼装结果也是事件**。拼好的提示词不是塞进请求字段，而是作为 `system/message` 事件记入日志（它排在表面的第 0 位），提示词变了就替换这个节点。于是"模型当时看到的规章是什么"也能从日志重放出来，和事件溯源体系完全一致。
- **`knownNames`：报错要能分清两种情况**。每个工具提供方除了交出本次可见的工具清单，还要交出"限制之前的全部工具名"。这样配置里写错工具名时，系统能区分"你拼错了"和"这个工具被故意藏起来了"——排查问题时这两种情况的处理方向完全不同。

## 审批与安全

审批子系统只回答一个问题：这个具体动作，现在能不能做？模型想执行一条命令、写一个文件，先问一遍。这一章讲审批本身的规则，以及两个最大的安全敏感面：让 agent 操作电脑的 Computer Use，和从别的设备连进来的远程访问。约束是 fail-closed——拿不到明确的允许就按拒绝处理。

一次审批从发起到落定，走过的路是：

```mermaid
flowchart TD
    REQ["动作请求（带 callId，指回已展示给用户的工具调用）"] --> POL{"会话审批策略"}
    POL -->|"never（CI 持续集成 / 定时任务）"| REJ2["直接拒绝，不问任何人"]
    POL -->|"ask（默认）"| HUMAN["找人应答"]
    HUMAN -->|"明确 allowed-once"| OK["放行这一次，下次再问"]
    HUMAN -->|"rejected"| REJ["明确拒绝"]
    HUMAN -->|"不在岗 / 非属主 / 应答抛异常"| UNAV["unavailable"]
    UNAV --> REJ
```

它的答案有几条硬规则：

- **结果是一个闭集**，只有四种：`allowed-once`（只放行这一次，下次再问）、`rejected`（明确拒绝）、`cancelled`（请求方撤回了）、`unavailable`（无人应答）。
- **fail-closed（失败即关闭）**：只要没有拿到明确的 `allowed-once`，一律按拒绝处理。应答的人不在岗、应答者不是这个 agent 的属主、应答过程抛了异常，统统归为 `unavailable` 然后拒绝。门卫不在岗，结果是"不许进"，绝不会因为"联系不上门卫"就放行。**没有明确的允许，就是不允许**——这是安全系统的铁律。
- **策略按场景切**。每个会话可配 `ask`（默认，去问人）或 `never`（不问任何人，所有请求直接拒绝）。后者给 CI、定时任务这类无人值守场景用：同一个框架，陪人用的时候问一下，全自动运行的时候一律拒绝。
- **审批过程本身也进日志**。`approval/asked`（问了）和 `approval/decided`（批了什么）作为一对审计事件记入会话日志（仅日志、不进模型上下文），还有独立的 ID 类型防止和工具调用的 ID 混淆。谁在什么时候批了什么，永久可查。
- **审批请求里故意不放工具参数**，而是带一个 `callId` 指回已经流式展示给用户的那个工具调用。界面把审批弹窗挂在那条调用上就行，不用再渲染一份参数副本——两份副本迟早改得不一样。

### Computer Use：操作电脑的授权与控制

**让 agent 操作电脑（Computer Use）时，授权分两层。** 实验性的 Computer Use 组合包（`packages/experimental/cua-bundle`，（commit id: 6ae9ce）；macOS 与 Windows 各有原生提供方）让 PTC 会话经生成的 SDK 与 `run_code` 调用 `cua` 控制桌面应用。它默认关闭，关闭时不准备本机组件、不注册 CUA 工具、不加模型指引；显式启用只做只读的系统权限检查、可能启动 helper，但不打开系统授权弹窗，权限页提供系统申请入口、设置跳转与自动检测，并经可选的系统查询显示 macOS 报告的责任应用（commit id: aa786c、36ec182e33）。第一层是系统权限，第二层是**按应用的用户同意**：任务访问某个应用之前要单独问用户，应用授权保存在按 profile 隔离的存储域中，会话授权跨回合、连接、dsh 重启与 Computer Use 启停保留、只在原对话中生效，同一页面可以撤销（commit id: 980293、9199e1a795）；持久同意可按可执行文件路径记录，macOS 上按应用的 bundle identifier 共享（commit id: f63da6、d3f054c45b）。关闭组合包会卸载提供方、从 agent 作用域撤回 CUA 工具，执行器配置、新会话默认值与已保存的授权保留（`cua-bundle/README.zh.md`）。授权面随后伸到了系统输入这一层（commit id: f0f39fc3fb 等 12 处）：配置新增 `blockSystemInput` 与 `requireSystemInputApproval`（默认 true，`packages/experimental/cua/src/config.ts:38-40`）——请求系统级鼠标键盘默认阻断，用户可在设置里显式允许、或在运行时批准；系统提示词把动作按干扰程度分成四档（系统输入 > 抢前台焦点 > 后台还原窗口 > 完全后台，`guidance.ts:12-23`），要求模型先选干扰最低的方案；审批持续到会话结束，subagent 一律不允许请求系统输入。macOS 侧为 show/activate/useSystemInput 三类动作配置"输入静默间隔"（`cua-macos/src/input-gap.ts:11-16`）：派发前确认桌面输入已停手并设准入截止时间，用户接管时取消进行中的手势。Windows 侧的 .NET helper 支持前台 SendInput 与后台 PostMessage 窗口消息（不抢焦点），已打进 Desktop 安装包与 npm 发布物（`cua-windows/native/entry/Input.cs:32,182`）。Computer Use 随后从实验包转正（commit id: 51a46e1545）：`cua` 进内置插件清单、内置插件设置里出现自己的卡片，可选组合包（cua-bundle）由内置 profile 设置取代，发布与客户端检查同步按转正包对待；`cua-mcp` 以 profile 模板的形态发布（commit id: 093b701ed1）——把电脑操作作为 MCP 服务器交给外部 agent 的模板进 profile 目录；npm 发布工作流为 cua helper 补上签名（commit id: d439d3696c）；macOS 的指针动画把拖拽排在滑动之前派发、冷却的起算越过按住或滑动（commit id: 0685b12dad，`cua-animations/native/macos/PointerMotion.swift`）——连续手势的节奏不再互相打断。

**没有 preset 的 agent 也有代码工具**（commit id: 8ab885）：preset 注册表是提供方的可选依赖——挂 preset 的 agent 拿裸 `cua`，其余一律拿 `cua_run_code`（早先不挂 preset 的组合如 SDK、headless、ACP 连代码工具都没有），注册表装载与卸载时逐个活 agent 重算工具形态。`cua_run_code` 不限于 PTC 模式、是常驻代码工具（commit id: b9966a），观察输出按执行模式分别说明（commit id: 7d57aa）。

**Computer Use 还包成了 MCP 服务器对外提供**（commit id: 7ed4b5、3147ec1596、14b826f062）：实验性的 `@deepseek-ai/dsh-cua-mcp` 组合包经 MCP stdio 向 Codex、Claude Code 等别的 harness 供 `cua_run_code` 与 `cua_reset`——一条连接拥有一个 agent，程序经 ctx.tools.execute 执行、无模型环节，首个结果携带 cua API 参考，`DSH_CUA_CONSENT` 选择无人值守批准或客户端问询，profile 经纯清单组合、按包声明初始化。

**Windows 宿主有原生提供方**。辅助功能遍历走 UIA（Windows 的 UI Automation 框架），元素标识用 UIA RuntimeId（commit id: 36496e），元素元数据外显、禁用态的拒绝延迟到交互时（commit id: 62894e）；原生 pattern 动作外显、界面状态显示 patterns（commit id: 91f70d、80510f7543），控制类型用原生名字（commit id: abb3c0）。截图走 WGC（Windows Graphics Capture）窗口捕获（commit id: e9f96c）。应用选择按 AUMID（应用的用户模型 id），未列入清单的可执行文件按路径选择，AUMID 经 Explorer 启动并有界观察（commit id: d4785e、f5ceca4b1d、1374429891）；默认调用与模拟点击分离（commit id: d0d24d）。键盘输入是无状态的单键事件（commit id: a6c7de）：修饰键按住时允许输入（commit id: 4b704a）、Win 键按名支持（commit id: 80e675）、Win 组合快捷键受限制并按操作文档化修饰键（commit id: 5bd4d6）、sendKeyEvent 拒绝修饰键（commit id: e6888b）、MouseMove 去掉键盘限制（commit id: e53644）。每次读取的遍历上限生效（commit id: 7e3161）并与 maxElement 配置同步（commit id: 61576d）。原生的辅助 helper 是 .NET Framework 实现、配打包流程与元数据校验（commit id: 662fb4、3d5794a545、3d80f2774d、4eb64b67b1）。鼠标动作另有 `toggleMouse`——按下与释放的显式控制，Windows 先行（commit id: 077a9c）。

**macOS 的辅助功能树读取学会了在残缺里工作**。树读取带类型化遍历选项（commit id: 91f9d1），遍历上限提高并按平台文档化（commit id: 6b3ed0、9425b6defe）；可读的子节点按范围恢复（commit id: 037410），至多五个子节点的失败范围按索引重读（commit id: 394476），不可读条目同样吃遍历上限（commit id: 786321）并保持兄弟顺序（commit id: 3fdea0）；无效的分支在观察中隔离（commit id: 54f7af）、无效的 AX 根在范围发现中隔离（commit id: ad6b89），输入目标的解析改用子节点恢复（commit id: f4fe0d）——"读不到"与"读完了但上限截断"从此可区分（commit id: 7a588f），不可读标记按子节点间隙落位（commit id: 77bee1、b05241df48）。

macOS 的键盘输入支持单次 `run_code` 执行内按住物理键（commit id: 89d374）、重叠按键（commit id: 636c34）、owner 键重复与冲突按住的说明（commit id: dd5cda）；物理键和弦在派发前校验（commit id: 5a0c6c），重叠的普通键留给 sendKeyEvent（commit id: ab9700）。**系统指针的移动也进了两层授权**（commit id: 946cc8、71cf14878d）：会话内移动系统指针（真实鼠标）前先问用户，会话批准后允许拖拽；同意归共享宿主管（commit id: ac5380），请求落在目标 mouse move 上（commit id: c51ecb），指针权限请求留给主任务（commit id: 3af549），原生拖拽事件留在自己的属主 actor（commit id: 297a7d）。鼠标按键事件下沉到窗口层（commit id: 62d53b、0da6ad9656）：macOS 与 Windows 都能把单独的按键按下与释放发给指定窗口，不抢占全局指针；macOS 另支持审批后的系统级按键按住（commit id: 15a3fd）——会话批准的动作里可以按住真实鼠标的某个键，完成拖拽这类时序敏感的操作。

**桌面操作里"按住不放"成了有明确生命周期的状态。** 原生 helper 是"哪个键或鼠标按钮仍被按住"的唯一权威，DSH 侧只记录每个 Agent 的输入所有者（`packages/experimental/cua/src/held-inputs.ts:27` 的 `InputOwner`、`:58` 的 `close` 经 `releaseHeldInputs` 释放并等确认）。程序成功结束时保留持握，把持握清单作为一条 `cua-held-inputs` 来源的系统提醒投进收件箱；程序失败、取消、超时或工具中间件同步抛错时释放，释放时删掉同来源的旧提醒、再投递一条"已释放"。清理失败时记 `agent/error` 并把该 Agent 的 CUA 操作整体禁用，错误码 `INPUT_CLEANUP_UNCONFIRMED`——宁可任务不能用 CUA，也不让一个按键在桌面上保持按下。系统级键鼠是单独权限（`system-input.ts:10` 的 `SystemInputControl`）：每个会话一次人工批准，subagent 直接拒绝（`SYSTEM_INPUT_UNAVAILABLE`），批准结果按 Agent 缓存。

最近活动提示解决"窗口在我上次看之后变过"（`packages/experimental/cua-macos/src/recent-activity.ts:32` 的 `watchWindowActivity`）：每次成功读取窗口时登记观察时间，在 `agent/pre-step` 最前面挂处理器，用登记过的窗口 ID 与观察时间调原生 `takeWindowActivity`，原生返回每个窗口的活动来源（`agent` 或 `external-input`）与距今秒数；确实有活动才在本次 step 前追加一条提醒，说明是另一代理还是用户/自动程序、在哪个窗口、多少秒前，以及"你的操作可能受到影响"（commit id: 6b6421）。提示的注入位置是下一个模型步骤之前（早先的形态是随工具返回附带），模型在决策前就看到变化；同一活动去重、默认回看10秒、系统睡眠时间计入活动年龄（commit id: d9f2e9、30c5b14a1c、b20dbfd8c3）。提示只覆盖代理实际读过的窗口，不泄露无关桌面内容；Windows 侧没有等价的活动监听，文档里记了这个缺口。

动作模式的查询也走原生侧（commit id: f5e2c7）：macOS 把 `AXAction`、参数类型与说明编码成 schema（`packages/experimental/cua-macos/native/Sources/CuaNative/ActionSchema.swift:4`），Windows 的 `PatternActions.cs` 同步生成，模型可以按元素查询"这个控件支持哪些动作、参数是什么"，不必按固定动作表猜。工具说明按调用方式分流：原始协议指引只给直接调用 `cua` 的调用方，`cua_run_code` 程序看不到重复内容。观测侧随后加了增量读取（commit id: e6b57d369f 等 12 处）：`getAccessibilityTree` 可选差异输出，macOS 原生端把可访问性树的变化渲染成带编号的插入与删除区间（`packages/experimental/cua-macos/native/Sources/CuaNative/AXTreeDifference.swift`），编号树跨读取重建有序结构、focus 元数据单独暴露；Windows 侧订阅 UI Automation 变更通知并给差分设数量上限。会话界面把每条 `cua` 调用渲染成动作行：本地化的动作标签加图标（光标/键盘/截图/窗口分组）、人类可读的按键与坐标记法、展开可见捕获截图，run_code 子调用折叠（`packages/experimental/cua/src/client/actions/ActionRow.tsx`）；目标名投影这个子特性曾上线又被撤掉（commit id: b02aa983da），以不带它为准。应用面统一了发现记录与身份、新增 `app.launch`、空查询列出全部应用；macOS 侧接入了 Stage Manager 堆叠识别、最小化窗口的后台还原与键盘焦点归还。

**委派 agent 的应用授权跟着根会话走**（commit id: 5983b7c13b、4d971f0a5f）。应用选择与否决此前各 agent 自己记录，委派出去的 agent 可能拿到与根 agent 不同的授权结论。现在决定权解析到会话：`consentSession`（`packages/experimental/cua/src/application-access.ts:444`）让委派 agent 用它活着的 subagent 树根的会话，普通、分叉与侧会话各用自己的；委派任务里应用审批不可用时，错误指引模型用 `send_message` 请根 agent 批准再重试（`:308`），已保存的授权在多个委派 agent 之间原子复用、并发选择共用一次会话修订。

**Windows 宿主学会了给用户输入让路**（commit id: 4ec0324030，PR 9602）。人在打字时 DSH 的键盘鼠标照发不误，两边输入会搅在一起。输入准入配置由原生提供方独立持有（`packages/experimental/cua-windows/src/input-gap.ts:16` 的 `InputGapConfig`）：`show`、`activate`、`useSystemInput` 三类动作各有自己的静默窗口（`quietForMs`）、最长等待（`maxWaitMs`）与事件范围（键盘或全部输入）——用户静默满窗口时长才派发，最多等到上限。窗口活动提醒与分动作输入空隙随后对齐 macOS 行为（commit id: 535e42eb00），观察者收进提供方内部（commit id: c5aae422f7），空隙提示默认关闭（commit id: ac11d25ca7）。

**窗口活动提醒合并成每次模型请求一条**（commit id: ce280984e3）。逐窗口提醒在活动多的桌面上会淹没对话；macOS 现在把一次模型请求周期内的窗口活动合并成一条提醒，附带的原始输入归因不再依赖全局钩子（commit id: 37a75fbc16）。

**界面给了视觉反馈层**（commit id: 630c5a4812，PR 9808）：受控窗口带边框与入场动画、屏幕上有虚拟指针，回合结束后边框与指针淡出（commit id: 56f9741c46），动画开关可关且实现移除了窗口轮询（commit id: 23bdbd78c1）——反馈本身不该吃性能。

**行为规则打包成 `computer-use` 技能**（commit id: 2353c52e8b，PR 9742）：`ui-cua` 入口在技能注册表挂载时注册运行时技能，规则文本随资源发布，覆盖免 UI 的路线、用户占用电脑时如何工作、何时问用户、只有用户能做或确认的动作、屏幕文本读取、隐私与痕迹、检查与汇报；打包运行时里也加载得到（commit id: a8532d8684）。

### 远程访问与调用身份

dsh 可以从别的设备连进来用（远程访问），权限与身份有两块设计：非所有者按资源放行的访问控制，以及连接两端的身份。

**非所有者的调用与事件按资源放行（RBAC，基于角色的访问控制：谁能碰哪个资源由声明好的规则决定）。** 远程调用不是"连上就能用一切"：每个远程方法可以在 Typert（dsh 的类型化远程协议层）里声明自己触碰的资源（比如某个会话、某个文件夹），网关在实际查找发生之前，就从已经过类型验证的参数里解析出这次调用涉及的资源（packages/api/gateway/src/access.ts 的 `callResources`，模块注释自述 "Resource resolution for non-owner access decisions"）；策略据此放行或拒绝非所有者的调用与转发事件（commit id: d7bd68，配套767行的网关访问测试）。资源来源有优先级：方法的 `resources` 读取器优先，其次各查找参数的声明与 Context 身份适配，最后落到默认字段；解析不出合法资源就按无效处理。

**连接的两端都带身份。** API 连接的握手按操作者（operator）作用域隔离：不同 API 操作者各有自己的连接语义，浏览器身份本身不受影响（commit id: 0f7ac5）；显式对端连接携带调用者主体，用户消息来源记录非所有者主体（peer-principal 设计记录）。

**把一个会话实时分享给别人看：liveshare。** 这个组合包的所有者侧有三块（commit id: 635d9c 的说明）：分享宿主把一个 Session 发布到一个中继（Relay，帮两边转发消息的中间服务）并对每个分享只应答一个查看者；所有者的凭据与授权记录；分叉注册表及其强制执行。查看者侧是只读视图，加上中继隧道 worker 与网关命令。它的测试覆盖列明了分享的发布与恢复、所有者登录与权限、分叉注册与强制、查看者的读取策略与 budget、回合请求者的折叠——分享出去的是只读视图，谁能发起回合由所有者一侧的记录决定。一个分享能向查看者开放哪些能力是声明化的（commit id: da7f9b）：分享侧先声明自己能服务什么，查看者拿到的就是声明过的范围。

远程浏览器访问有自己的认证与配对。浏览器会话用一个32字节 HMAC 密钥签发 Cookie（`packages/client/remote-connection/src/remote-auth.ts:132` 的 `RemoteBrowserAuth`）：密钥存在凭据存储的 `client-remote-connection/browser-session` 记录里，首次启动生成，丢失或格式不符直接抛 `REMOTE_AUTH_CREDENTIAL_CORRUPT`；Cookie 载荷含 authority、签发与过期时间，绑定到某个 Host authority，与令牌认证、运行时对端相互独立。

登录邀请是二维码里的随机32字节 token、放在 fragment，服务端只存摘要，一次只保留一张待用邀请，重新生成会替换旧邀请（`login-tickets.ts:22`）。浏览器配对是进程内有界的请求表（`pairing-requests.ts:35`）：浏览器本地生成身份与密钥，请求带码与 secret，服务端限制有效期、并发数、创建间隔与轮询间隔，批准后返回可重复读取的 Cookie，拒绝、取消、过期各有状态。多端口部署还有一处现实问题（commit id: 50fde0）：浏览器会把同一 hostname 的 Cookie 发给所有端口，每个 `dsh web` 端口各写一个30天 Cookie，约70个端口后请求头超过 16 KiB、Node 直接返回 431；根令牌交换成功时顺带过期其他 authority 的生成名 Cookie，只留最近签发的16个。

会话日志的校验是独立的纯函数（commit id: e25df0）：新增 `packages/core/session/src/validation.ts`，`checkSessionLog` 按构造函数原来的顺序检查头部、种子事件 envelope、surface 准入与继承切点，`validateSessionLog` 让导入器、会话查询与格式目录不必构造一个丢弃的 `Session` 就能校验日志，`buildSessionHeader` 单独构造新会话头。错误文本与检查顺序保持不变；代价是构造函数与校验函数必须长期保持同一顺序，两边由测试对照约束。沙箱策略随后认得了链接工作树（commit id: 9734c86e62 等）：`sandbox-policy-git` 插件为在链接 worktree（git worktree，同一仓库的多份检出）里工作的会话注册共享 Git 目录的可写根授权——授权跟随会话当前目录、从不持久化，绑定到目录与 Agent，并拒绝会话可写的指针文件；resume/clear/compact 之后授权保持。消息里的 `@` 菜单可以引用插件（commit id: 44cf4df49c 等）：被引用的插件以带包名与标签的消息源进入上下文，由解析器在被引用的步骤按当时 profile 读取（`packages/boot/plugin-manager/src/plugin-reference.ts:25,34,43`），列表读取失败降级为该引用自身的错误、整个步骤不失败，profile 读不出被引用插件时步骤照常运行。

SDK 侧有两件配套：`agent/disposed` 记录原因，整个运行时关闭、SDK 服务器关闭、只卸载 Agent loop 三种情况分开报告，运行时关闭时附上关闭前最后观察到的进程事件（`packages/sdk/server/src/server.ts:232`）——客户端要能分清"会话被主动结束"与"整个进程退出"，否则给不出正确的重试策略。`session/prompt` 与 `session/query` 接受可选的 `timeZone`，只接受 `UTC` 或合法的 IANA 区域名，非法值直接抛错（`:343`）；时区按每条用户输入单独上报，因为同一个会话可能跨时区使用。

连进来的设备本身也有了名册。实验性的 Device Hub（commit id: ea5a7f8701，PR 9127）：提供方把自己签发的已认证 peer 注册进设备目录，发布设备属性与在线状态，并处理自己签发的凭据的登出——哪些设备连着、什么时候在线、怎么踢掉，各提供方在同一个目录里管自己的那一部分；设备识别方式可替换，Web 设置页加了设备管理（commit id: 8926247915）。

## 持久化与恢复

这一章讲会话的记录怎么存、崩溃后怎么恢复、格式怎么迁移，以及读取、投影、统计这些周边设施怎么搭在同一份日志上。所有设计都服从一条主轴：日志是唯一正式记录。

**事件溯源（event sourcing）**是一个值得先讲清的通用模式：记录"发生过的每一件事"（流水），而不是只记录"当前状态"（余额）。存流水的好处是细节永不丢失，随时可以重放、审计，算法改进后还能用新逻辑重算历史。

dsh 的会话（Session）就是这样一条**只追加的日志（append-only log）**：只能往末尾加事件，已有的记录不许改。它是整个对话唯一的正式记录。最反直觉也最关键的一条设计是：**发给模型的消息历史不是单独存一份的，而是每次需要时从日志重新推导**（`deriveMessages()`）。日志里有 `turn/start`、`step/start`、`user/message`、`assistant/message`、`tool/call`、`tool/result` 等十几种核心事件类型，按序重放就得到当前该发给模型的完整上下文。一次对话在"日志"和"模型看到的"两个层面是这样对应的：

```mermaid
flowchart LR
    subgraph LOG["会话日志（只追加，十几种事件类型）"]
        E1["system/message（拼好的提示词）"] :::surf
        E2["user/message"] :::surf
        E3["turn/start、step/start（仅日志）"]
        E4["assistant/message"] :::surf
        E5["tool/call（仅日志）"]
        E6["tool/result"] :::surf
        E7["approval/asked、approval/decided（仅日志）"]
        E8["assistant/attempt（失败的尝试，仅日志）"]
    end
    LOG -->|"deriveMessages()：按序重放，只取表面事件"| CTX["发给模型的上下文"]
    classDef surf fill:#e8f4e8,stroke:#4a4;
```

几个关键细节：

- **四种"表面事件"与"仅日志事件"**。只有四种事件会产生模型可见的消息：`system/message`、`user/message`、`assistant/message`、`tool/result`。其余事件（比如回合边界标记 `turn/start`/`turn/end`、记录请求配置的 `request/header`）只进日志、不进模型上下文。这条边界在类型层面强制：仅日志事件想带表面元数据，编译都过不了。
- **失败尝试也不丢**。模型一次输出如果失败、被重试或中途取消，dsh 把它记成 `assistant/attempt`（附带原始流），不进模型上下文，但审计时能看到"当时模型实际输出了什么"；成功的那条 `assistant/message` 则把产生它的完整带时间戳的流嵌入事件本身。派生历史、界面增量、失败排查各取所需，互不污染。
- **派生历史的周边设施**。围绕这条日志还有一小组配套服务：会话查询（`session-query`）提供有边界的精确读取、关系追踪和全文搜索；会话投影（`session-projection`）让各功能把"已提交事件"增量折叠成自己要的内存状态（subagent 列表、任务板都靠它）；令牌计量（`token-meter`）负责估算和重放。它们全都只读日志、不做第二份存储。
- **`ignorable` 标记**。每个事件可以声明"读者如果不认识我这个类型，可以安全跳过"；没声明的，旧版程序读到不认识的事件必须拒绝重建会话，而不是悄悄扔掉——因为一个不认识的事件可能改变对后续日志的解释。宁可麻烦，不可读错。
- **"进了模型的就是记了日志"**。这是一条运行时不变量（程序自己反复断言的规则）：任何到达模型的输入都必须能从日志重建。想给模型塞一段新内容？必须先发明一种会话事件。这条规则把"日志是唯一正式记录"从口号变成了机器强制。

**存储格式与崩溃安全。** 日志可以写成 JSONL 文件（每行一个 JSON 事件，可选 zstd 压缩），带版本号（`session.v1.jsonl`）。已提交的文件永不重命名、永不改写；升级格式时，新文件在旧文件旁边"独占式"发布，读写两端各走一条相邻版本的迁移链。崩溃后重启，程序能认出"写了一半的尾巴"并按规则修复。原子写入配的**锁**也做了崩溃安全：锁记录里存持有进程的 PID、主机名和一个随机串（nonce，一次性随机标识），进程异常退出（Ctrl-C、崩溃、收尾时取消的安装）往往来不及删锁，后到的写入者不再无限等下去——发现"本主机的锁记录 + 进程存活检查确认持有者已不存在"，就通过一个专门的接管标记文件认领锁、重读确认后接管，旧版本留下的只有 PID 的锁记录也照样接管；空记录、不完整记录、别的主机的记录、持有者还活着的记录则继续等待。崩溃留下的锁从"要人工删"变成"自动交给活着的写入者"。

存储后端有第二条线：**SQLite 持久化（opt-in）**（2026-11-18）。JSONL 之外，会话可以存进一个 SQLite 库。存储层随后整体重构过一次（commit id: cbc6457226 等）：早期的"每帧一批行"布局被**每事件一行**取代——每条事件行的字段各自成列，大块内容以 JSON 或 Zstandard 帧入列，段（segment）用整数 id 配 segment_paths 表管理；一个"追加事务内合并短帧"的性能优化先合入又被撤掉（commit id: 6fd18391a2），行式布局整体取代了帧布局，最终形态以行式为准。model/tool 调用与压缩的派生表在事件事务内同步写入，缺失或版本变化时重建；schema 升到版本 2/3 且旧版本打不开（升级不可逆）。会话实现同期拆成三个包：`dsh-session-data` 定义会话数据（头、继承截断、事件日志加写句柄）与抽象服务，`dsh-session-store` 持有实现，`dsh-session-data-persisted` 提供持久化；Agent 循环改经抽象服务创建与恢复会话（新增按已有数据建会话的入口），读状态走投影的 apply 函数，fork 支持按包含 seq 切事件。两种格式共存，切换是显式动作：默认仍是 JSONL，要用 SQLite 由部署自己开（commit id: b467fa）；这个后端曾一度设为默认打开并自动导入旧的 JSONL 会话（commit id: a3c870），现已收回。

会话与工作区的列举是只读工具（commit id: c41f0d）：`list_workspace` 与 `list_session`（`packages/session-query/tool-session-list/src/index.ts:26`、`:51`）让模型不动写入路径就能看清有哪些工作区、哪些会话。并发写入的成本压了下来（commit id: 9340e5、55e96102ec）：并发的追加批次排队合进一次组提交（单组事件上限 `COMMIT_GROUP_MAX_EVENTS = 1024`），一个检查点每组付一次提交与 fsync，按写者各付一次；每次提交之后让出一次事件循环——否则逐步检查点的写者整条追加路径都运行在已结算的 Promise 与同步事务上，计时器、等其他写者的调用方与界面全部跟着挨饿。存储的增长有了两条排水道（commit id: 9d2a72）：闲置的 SQLite 会话按 `coldAfterDays`（默认 30 天）归档进冷存储，v2 到 v3 的升级保留派生视图、冷恢复的竞态加固；存储支持按需压缩（`compactStorage` 内部于 SQLite 持久化包），冷段里不可读的跳过，取消的暖条目被清理、写租约下复检冷状态。

**迁移是显式可见的。** 会话的存储格式状态可以查询：查一个还没加载的会话，能得知它是否 `migration-required`（需要先迁移才能用）。读取投影时，遇到这种旧格式会话不当场迁移，而是返回"需要迁移"的标记，附一份缓存的历史投影提示，让调用方自己决定下一步；分叉请求有 `allowMigration` 预检开关（默认 true）——设为 false 时，源会话尚未迁移就明确报 `session/migration-required`（"先打开源会话完成迁移再分叉"），而不是悄悄迁完再分。界面在展开会话前显示头部的迁移状态，客户端对需要迁移的分叉和 subagent 发现给出引导。老格式会话"看得见、可拒绝、受引导"，迁移不藏在读取路径里顺手发生。

会话的读取面做了整理。History、State 与 Web 三个控制器拆成共享 Session 作用域的普通类（commit id: 2f2caf）："先订阅再读"去掉了尾部修复，`events` 与 `page` 暴露带游标的历史读取，`observeEvent` 只做纯事件订阅，`follow` 除非请求激活否则保持被动；运行时投影的读取绑定到一个会话、投影句柄上暴露会话绑定的读取器（commit id: fcca54）；会话状态读取会采样网关的待处理远程事件，网关契约为此提供 `getPendingRemoteEvents()`（commit id: a1473d）。工具结果的持久形式有规定：会话持久化规范化后的工具结果值（commit id: 102b42），轨迹视图可以把原始结果与渲染结果上下堆叠显示、并记住你选的原始结果显示模式（commit id: 6287b3、22c2493322）。

轨迹的呈现细节有三条规则（2026-10-31 合并）：代码高亮只按录制时存下的语言标注走，不靠猜测二次推断——排查"当时高亮骗了我"这类问题先从源头堵住；失败的工具输出先按文本渲染、渲染不了再退到错误码，排查时先看到人能读的部分；嵌套调用（subcall）默认折叠，展开才看明细。存储格式的版本规则放宽到"兼容的整单元版本"（commit id: a3c3f1），失败的写入被限制在自身范围内，锁拒绝与每条记录的版本隔离有测试覆盖。

投影的传输与检查点各有一处修正。传输处（commit id: 945006）：每个已提交事件发一帧增量，帧里的变化以 key/val 条目表达，驱动失败之前已经变化的键也要投递到——读者不因一次驱动失败就漏掉已发生的变化。检查点处（commit id: eb1713）：Cordis rc.11 的卸载顺序是先 Web 层后 base 层，Session Controller 与 harness-dev-context 在活 Session 分离之前就释放了自己的投影单元，投影缓存写检查点时只包含仍注册的单元、把完整记录整个替换掉——重启后一个空白会话丢了会话列表元数据、显示成无题对话。已释放的单元现以 predecessor（前任）身份留在注册表：退出事件驱动、快照、恢复与变更通知，但检查点保留它——检查点记的是"曾经注册过的全部"，活着的子集才有资格替换它。

投影服务的两趟结构写成了正式契约（commit id: 7d239d5f14）：每个单元的状态由 `sessionData` 前置的 `session/event` 监听器在已提交事件上折叠（状态趟），`publishView` 再逐个比较客户端可见单元的状态与上次比较过的引用、按 `Object.is` 判定原始视图是否变化才通知变更流（视图趟，`packages/session/session-projection/src/index.ts:290-298`）——seq 语义定义为"值所反映到的日志位置"，`UnitCell` 的 previousState 属于视图趟、构造路径绝不写入它，watermark 只守 apply 那一趟。读者照契约使用就不会把视图趟的状态当成已提交状态。

**导入 DeepSeek 聊天记录的通道放宽了体积限制**（commit id: 09f21ddd71）：导出文件的接收默认上限提到 5 GiB，并读取 ZIP64 目录（zip64，突破 zip 格式 4 GiB 与 65535 条目上限的扩展格式）——大账号多年的聊天记录一次导得进来。

实验性的客户端回退包整包移除（commit id: 3b13fbfb3b）：`@deepseek-ai/dsh-client-ui-rewind` 从代码库删除，会话回退的界面能力不再以这个实验包形态存在。

失败回合可以手动续接（commit id: d82546）：对一个以失败收场的回合发送一条空消息（来源标记为 retry）就是续接请求。资格判定由一个专门的投影（conversationContinuation，状态版本 4、全量历史）完成：需要已准入的人工输入、最后一步以失败收场、且失败码属于可续的六类——限流、服务端错误、超时、传输失败、空响应、流中断；不合格的续接请求直接报 `session/agent-busy`。会话摘要暴露续接资格（commit id: bc98ce），界面统一把它叫 retry（commit id: c1ab3a）——这六类失败多半是环境的暂时毛病，人看一眼就可以让它接着执行，不必从头重发任务。追加的入口接受多批次（commit id: b5969f、748c53b865、b3d570cdf8）：`append` 一次接受多个事件、单个事件对象或位置元组，活追加的校验两侧共享、批量发布是正式 API（commit id: 143fab、1e7f265cfd），发布元数据只保留实际需要的字段（commit id: 7f6b7b）。配套的完整性规则：稀疏追加（事件序号之间留空洞）被拒绝（commit id: 5e77db），稀疏成员经可选索引读取（commit id: 92f614）——日志的"只追加、按序号连续"契约在批量路径上与单条路径同样成立。

同一份日志上有第二个只读视图：实验性的「统计」页签（`packages/experimental/client-ui-stats`，（commit id: 160ba9）起，经 Developer tools 发布（commit id: 310e94））。每轮一行，展开列出各步的上下文与输出 token 数、缓存命中率、首 token 延迟、模型与工具用时、输出速度和总用时条，「触发」列说明这一轮由什么触发（团队消息写明发送方），带图提问显示张数并可预览；它只读会话事件与提问里的持久图片，不注册工具、提示词段落或服务，六个 Conversation Definition 把事件窗口折叠成名为 `stats` 的视图节点（`client-ui-stats/README.zh.md`）。需要完整事件清单、请求头与工具正文时用「轨迹」页签，两者读同一份会话。

开发者工具的宿主位置升了一级：各诊断页签从独立的浮层挪进底部面板（commit id: 3580bb5343，PR 10080），随后加了 Slots 页签列出槽位注册（commit id: dc18110fb4，PR 10081）——插件往界面上挂了什么、挂在哪，开发时逐个可查；性能剖析器关闭时停掉心跳采样（commit id: 52d8e28cd6）。会话面板的活动区把进行中的活动按节渲染（commit id: 419451326b，`sessionPanelActivities` 数据源），活动条目带上各自的动作槽位（commit id: 0d2c7cba36）。侧聊的会话面板呈现也收了边界：没有用过的侧聊不再占会话面板的位置，关闭侧聊自动归档（commit id: 3308338cc1）；侧聊标签标题带运行中与等待中的状态点（commit id: 325e7ad23d）；从侧聊分支出去时发一条白话的撤回通知，说明刚才那段侧聊内容不再生效（commit id: cbd105ca75）。

app-cast（窗口预览的实验包）学会了记住你关过什么：同一个会话里 dismissed 的预览窗口记在内存里，下次不再自动弹出（commit id: 64d71e4d83）；窗口按句柄与当前属主进程识别（commit id: c2c24bdead），重试的远程调用去掉多余的线缆字段（commit id: de88f43e78）。

**图片的准备有两层界限：压缩目标与请求硬上限。** `imageTargetBytes` 是压缩希望达到的大小，`maxImageBytes` 是请求允许的上限，目标不得大于上限（`packages/attachment/attachment-local/src/request-image.ts:118`、`:134`、`:141`、`:146`）。曾只有一个数：要么请求被服务商拒绝，要么图片被无谓压小。pi-ai 路由的配置项固定为 `requestImageMaxBytes` 与 `requestImageMaxDimension`（`packages/llm/llm-pi-ai/src/config.ts:203`），每个模型的请求额度由 `resolveImageRequestBudget` 统一解析（`image-policy.ts:15`），`maxImageBytes` 只作内部字段、不允许在提供方配置里直接写。宽与高的默认上限随后分开命名、各有自己的配置（commit id: 7c4d8b6522，`config.ts`、`context.ts`）；模型上报的图片尺寸缺失时按 2000 像素的默认值参与 budget 计算（commit id: 3a35a9249d），budget 的默认口径在配置注释里写明（commit id: 31571df33d）。图片准备、保留图片收集与额度检查位于共享消息入口，DeepSeek 与 pi-ai 两条路由共用同一套检查。DeepSeek Files API 的上传不把 `FormData` 交给 `fetch`（commit id: c64f31）：multipart 在 `packages/llm/llm-deepseek/src/files-api.ts:135` 手工编码并显式给出 boundary——Node 的 `fetch` 会在分离的任务里复制 `FormData` 流，请求在启动后一个事件循环内被取消时该任务以未处理拒绝结束，启动器的致命处理会直接终止整个运行时进程。

## 上下文压缩

对话太长时，把旧内容浓缩成一份摘要腾地方，这就是上下文压缩（compaction）。dsh 的压缩是一个可选能力（三段式拆分，换摘要算法不用动核心），它的可靠性设计围绕一件事：**系统要能诚实地区分"没做完"和"做完了"**。这一章后半讲两个相关的加载机制：第三方 CLI 连接器与 Office 技能——它们决定哪些外部内容进入上下文。

一次压缩从头到尾的顺序，以及它为什么能防住"假装完成"：

```mermaid
sequenceDiagram
    participant T as 触发（对话太长）
    participant L as 会话日志
    T->>L: 1. compaction/start（记日志即获得锁）
    Note over L: 锁生效：同一会话不会两处同时压缩
    T->>T: 2.（可选）先执行工具结果剪枝器：过长的工具输出按头/中/尾截断替换（按 Unicode 码点切，避免切坏代理对字符）
    T->>L: 3. compaction/summary（摘要内容、覆盖范围、token 数）
    T->>L: 4. 以 user/message 落摘要，带 surfaceOp: replace（顶替选定旧内容）
    T->>L: 5. compaction/end（释放锁，整个操作的最后一步）
    Note over L: 若在第 5 步之前崩溃：日志留下 start 无配对 end——<br/>一眼看出这次压缩没做完，绝不留下"已完成"的假记录
```

关键的细节在于**锁的释放放在整个操作的最后**：先记 `start`，再做摘要、写摘要、替换表面历史，全部完成后才记 `end`。这样如果程序中途崩溃，日志里留下的是"有一个 `start` 但没有配对的 `end`"——一眼就能看出这次压缩没做完。反过来，如果把 `end` 提前写，崩溃时就会留下"压缩已完成"的假记录，而摘要其实没写完整。宁可留下清晰的半途记录，也不要伪造完成。

摘要怎么进对话？它不是单独存一份，而是作为一条 `user/message` 事件写入，附带一个"替换历史"的操作（`surfaceOp: { op: 'replace', startSeq, endSeq }`），把摘要顶替掉选定的旧内容。压缩后的摘要依然以事件的形式存在于日志里，和事件溯源体系一致——原始内容也没丢，还在日志深处，只是不再进入模型上下文。摘要发给谁有明确的准绳（commit id: 9ebb02）：一个溢出的请求也会先提交请求头，所以溢出恢复、`/compact` 与下一次换模型检查，曾把摘要请求发给**刚刚拒绝过这份历史**的那个模型——注定再次溢出；没有显式配置摘要模型时，用最新一条 assistant 消息的路由（从 token 计量既有的测量锚点读取）。每条 assistant 消息来源的 provider 与 model 由一个 host 专用投影记录（commit id: 77e491）。摘要的指令随后瘦了身（commit id: c845a21250）：检查点指令从固定的八节 Markdown 结构（主请求、文件与代码、错误与修复等）简化为一段四要点的交接摘要提示——进度与决策、约束与偏好、待办、关键数据（`packages/compaction/compaction-basic/src/summarizer.ts:36` 的新指令文本），README 与实现同步；八节模板试图让摘要有固定骨架，实际效果是模型把无关内容也填进每节，四要点把"接手的人需要什么"作为唯一标准。

### 第三方 CLI 连接器

**第三方 CLI 通过连接器插件接入，凭据始终留在 CLI 自己手里。** 共享基础层是 `packages/connector/cli-account/src/index.ts:42` 的 `CliAccounts` 服务：插件注册 CLI 与账号，注册时把 CLI 的绝对路径写进模型可见的运行时上下文（`:62`），账号显示注册到 Plugins 页；`CliAccountRuntime` 一次只执行一个账号操作，观察者读不到凭据、只读状态（`runtime.ts:59`）。执行器给不等用户的命令30秒默认期限、等浏览器授权的命令固定10分钟，stdout 上限 1 MiB、stderr 上限 4 KiB（`executor.ts:203`）。

上游技能的下载按固定内容与摘要来（`packages/connector/upstream-skills/src/archive.ts:93` 的 `digestFiles`、`:116` 的 `archiveUrl`）：选中的文件按排序后的路径与内容算 SHA-256 写进 pin，下载后校验大小与摘要，按 `$DSH_HOME/cache/<name>/<profile>` 发布，安装完成后删掉同目录下不再使用的旧 pin。五条线（飞书 lark-cli、企微 wecom-cli、钉钉 dws、腾讯会议 tmeet、腾讯文档托管 MCP）走的是同一套序列：插件安装固定版本或按平台下载归档 → 账号连接与状态检查 → 迁到共享 CLI account kit → Host 账号注册表 → bundle 折进插件包 → 补 Windows 可执行文件。

设计理由写在几处拒绝里：第三方 CLI 自己保存用户凭据，DSH 不复制密码或令牌，只负责启动命令、限制期限与输出、展示状态；腾讯会议那条明确拒绝 npm 包的 install script，因为它会执行 `tmeet auth logout`；钉钉那条不依赖会在 `~/.agents/skills` 写别的代理技能目录的 npm 包，改为从 GitHub Releases 或 Gitee 镜像下载固定版本。代价是每个插件各自维护命令、状态解析与失败分类，首次使用需要网络，每个 profile 各存一份 CLI 与指南。

### Office 技能

Office 技能收成一个入口（commit id: 457847、2f93052188、7f8e3720b8、b864a0b6fa）：技能目录只留一个 `office` 技能（`packages/skill/skill-office/assets/office/SKILL.md`），正文内联 Word、PowerPoint、Excel 的易错点，加载后让渲染、转换、重算三个工具从下一步可用；格式细节改成按需读取的资源文件，由 `read` 工具取——宿主不按扩展名注入整份说明，模型按任务选择，技能目录少一类噪音。代价是模型多一次读取，且 resume 或 fork 之后工具可能不在列表里，说明要求重新加载 `office`。

## 技能系统

技能（skill）是给 AI 准备的说明书：一个 Markdown 文件，教它"遇到这类事按这个章法办"，比如"周报的格式是这三段"。dsh 的技能系统值得学的是它管理"来源各异的技能"的章法：

- **来源可插拔**。`ctx.skills` 是服务定义；提供方可以是本地目录（官方本地提供方）、随程序打包的内置技能、也可以是远程技能库；使用方（`skill` 工具）负责把技能喂给模型。想加一种新来源，写一个新提供方挂进去即可。
- **本地目录有优先级**。项目根的 `.dsh/skills` 优先级最高（rank 100），然后是 `.agents/skills`、自定义目录、用户主目录，最后是打包内置（rank 600）。项目里的技能盖过用户级的——离你的代码越近的话越可信、越具体。
- **发现结果要诚实**。列出技能时，如果某个提供方查询失败了，系统记条日志，然后**从结果里省略它**，而不是整个崩掉；提供方还可以显式声明 `complete: false`——"我这次没查全，但这些先用着"。声明不完整的结果可以用，但**不会被缓存**，下次重新查。发现进行到一半、技能目录又变了，系统重试一次；再变就返回手头最新的候选并标记"不完整、不缓存"。系统不怕不完整，只怕假装完整。
- **变更通知只喊"变了"**。技能目录变化时发一个 `skills/change` 事件，这个事件不带任何 diff（不带"具体哪里变了"）。收到通知的使用方自己按需重查全量目录。附带 diff 的通知在多处变化交错时几乎必然出错；"收到通知就重查一遍"笨一点，但永远正确。
- **谁能调用也分层**。每个技能有两个独立开关：模型可调用（`modelInvocable`）和用户可调用（`userInvocable`）。会话开始时给模型注入一份技能目录（只有名字和描述，不带正文），模型想用某个技能时调 `skill` 工具加载完整内容——正文按需取，目录保持精简。

来源的一头有收紧（2026-11-18）：CLI 应用插件的上游技能从固定的 GitHub 提交下载（commit id: d25a48）——技能内容以 pin 住的版本为准，上游一改插件不会被动跟着变。

## 记忆系统

dsh 的核心没有记忆系统。按"没有写死的核心，一切皆插件"的主轴，跨会话记取什么、何时给出，同样交给扩展去回答：Harness 的扩展点不禁止一个记忆插件挂进来，但官方插件树里没有一个内置的记忆实现。

经验复用的职责由技能系统承担：来源各异的 SKILL.md 文件按优先级合并进目录、正文按需加载（见"技能系统"）——"遇到这类事按什么章法办"存在文件里，跨会话可用。会话状态的延续由转录持久化承担（见"持久化与恢复"）：日志写完才算回合完成，恢复等于重放，"上次进行到哪"由历史回答。记忆系统的其余问题——自动提炼、语义检索、受众隔离——在 dsh 里没有对应的机制；这个内核把执行授权做薄，记忆不在它的核心职责清单上。

## 并发与多任务

这一章讲一个程序里多个 agent 并发工作的四种形态：把活派给更小的 agent（subagent）、组队协作（agent-team）、把会话工作变成 PR（Forge）、定时自动化任务。约束是并发关系必须可追溯：谁能给谁发消息、谁在等谁，派发深度与并发容量各有上限。

### subagent

subagent 是一个 agent 把部分工作派给另一个更小的 agent 的机制。dsh 把它也做成一个可选能力，而且和 Bash 那种"只能有一个执行者"的能力不同——**subagent 允许多个提供方按名字共存**。官方自带六个后端：进程内派生（spawn）、进程内 fork（subagent 继承父对话历史的副本）、ACP 协议、以及对接 Codex、Claude Code、DSH SDK 三个外部产品。同一个程序里可以同时挂"自己引擎派生"和"调用外部工具"两种后端，按名字选用。

执行 subagent 的模型有了统一入口：Plugins 页可以选默认 Subagent 模型（commit id: 315d12），选择器与说明对齐、目录随选择刷新——默认模型此前散在各提供方配置里，页面上没有总开关。模型的持久化随后做实了（commit id: 219a05fe0d 等 7 处）：subagent 的模型选择从描述符里挪出来持久化存储，冷启动（维护恢复）与 Web 的可续接 subagent 都能选模型，`subagent.selectModel`/`selectModelByUser` 走远端校验、LLM 服务不可用时报 `MODEL_UNAVAILABLE`，选择结果有已确认与未确认两种持久化结局。本地 subagent 因错误终止或被用户停止时，父会话的结算通知带上 `SubagentResult.diagnostic`（取自记录的回合结束原因，`packages/subagent/subagent/src/index.ts:427,565-567`），父模型不再靠猜孩子为什么停了。

这个子系统有三条突出设计：

- **能力提前宣告，接不了就明确拒绝**。每个后端在承接前用一份静态描述符宣告自己支持什么：能不能自定义模型参数（`agentOptions`）、能不能约定输出格式（`outputSchema`）、能不能限制派发深度（`depthLimit`）、能不能裁剪工具（`toolFilter`）、能不能设人设（`persona`）。请求需要的功能如果选中的后端没宣告支持，立即抛出类型明确的错误（`UNSUPPORTED_CAPABILITY`），绝不"接了活然后悄悄跳过你不支持的部分"。官方原话叫 fail loud, no silent degradation——承接任务时当场说明承接不了，比假装接下、交付时才发现缺一块可靠得多。
- **派发深度有绝对上限**。subagent 自己还能再派 subagent，dsh 给"套娃层数"设了上限：每个 subagent 启动时计算自己的深度，超过上限直接拒绝。凡是"自己能生成自己"的机制，都要有深度或数量上限，否则 A 派 B、B 派 C 无限套下去耗尽资源。
- **可延续的 subagent（continuable）**。除了"一次性派活收结果"，还有一种 subagent：任务做完后会话留着，可以继续跟它对话。为此有一套"激活（Activation）"管理，一个持久会话对应的活动实例是这样来去的：

```mermaid
stateDiagram-v2
    s0: 需要时重建
    s1: 活动实例
    s2: 已释放
    [*] --> s0: 要跟这个 subagent 对话了
    s0 --> s1: 持久会话重建出活动实例
    s1 --> s1: 对话进行中
    s1 --> s2: 空闲 / 队列清空 / 子孙全部收尾
    s2 --> [*]: 持久会话仍在，下次要用时再重建
```

配套的纪律是**发消息只许发给直系亲属**——`send_message` 只能发给直接父代理或直接 subagent，不能越级给"叔叔"或"孙子"发。谁是你的上下级、谁能给谁下指令，关系必须清楚。中断（interrupt）subagent 同样要验明正身：要么是人拿着直系父会话的地址，要么是调用方确实在目标的祖先链上，否则拒绝。interrupt 工具在内置配置里默认关闭（commit id: 6cc45f，修 #7986）——打断另一个 agent 是强干预，要不要给模型这分权力由部署显式配置。

成员的**地址**有定形（commit id: 960705、ff563d07e0）。Session id 仍然是持久化与授权的身份，但模型协调时用名字：每个孩子在直接兄弟之间有一个唯一且不变的名字段——1到32个小写字母、数字或连字符，字母开头，`lead` 这个词留给根（`packages/subagent/subagent/src/names.ts:16`）；不指定时自动选第一个空闲的 `agent-N`。孩子的名字作为字段记进创建者的目录条目（catalog 条目版本 3，`packages/subagent/subagent/src/catalog.ts:22`、`:30`），成员的完整名字是从根往下拼的 slash 路径——根固定叫 `lead`，往下是 `lead/reviewer`、`lead/explore/alice`；历史条目没有名字的，模型看到的就是它的 Session id（`names.ts` 的 `agentAddress`）。

路径查找只读沿途各父级已有的目录记录，不需要任何中心登记；名字预留发生在派发给 provider 之前的同步点上、属于确切的活父，并发兄弟重名当场被拒绝，父目录追加成功才算创建落定，已提交的名字跨结算与重启保留。`list` 与 `send_message` 接受名字或路径、覆盖整棵树（`packages/subagent/tool-subagent-control/src/index.ts:79` 的 `resolveName`）。名字不授予任何权限——解析出路径能找到人，能发消息、能中断、能指派仍是各自的授权检查说了算。委托链里的归属与作者身份有明确规则（commit id: b48cfe、8ca5019928、10c8cf7bdf）：初始委托的任务记到发送者名下；委托上下文写明作者身份，子会话里的直接人类消息被如实识别——模型分得清哪句是用户亲口说的、哪句是父 agent 转述的。

**普通会话之间可以互相发消息。** 工具 `session_send_message` 注册在 Web 组合里（`packages/session/tool-session-control/src/index.ts:62`、`:96`），目标会话经 `SessionController.resolveAgent` 激活，发送者记为 `agent-message` 来源的 `senderSessionId`；消息前缀写成 `Session <id> sent a message: `，与 subagent `send_message` 的 `Agent <name>` 前缀区分——名字只在单棵 subagent 树内有意义，会话 ID 才能在任何接收方会话里唯一指回发送方。工具拒绝给自己发消息、拒绝归档会话、拒绝被 subagent 占用的目标（控制器返回 `session/agent-busy`）；取消只停止等待，已被收件箱接受的消息不撤回。工具描述只保留"仅在用户明确要求给另一个会话发消息时使用"，不把投递时机写进模型可见说明。这条能力只属于 Web 组合：Session 控制器已提供目标激活与所有权，无需共享服务加本地提供方的形态（commit id: 780423 起，6024ad514d 删服务、49c4b6766f 与 ffbdd6a670 清理并恢复标准取消语义）。

subagent 的并发容量可观察（commit id: d72d80）：`ActivationPool` 暴露当前占用槽位，subagent 树内任一成员看到的是同一份上限，`list_agents` 同时返回已占用与上限——父代理在派发前能看到共享容量，不会按"每个 subagent 各自有上限"的错误前提规划。观测不等于预留，观察之后并发派发仍可能占满。团队任务看板的诊断拆成两条（commit id: 4ae3cc）：`packages/team/agent-team/src/task-board.ts:144` 把"任务不是 pending"与"依赖未完成"分成两条错误，前者说明当前状态、后者说明必须先完成哪些依赖；写作用域与其他进行中任务重叠的提示只出现在 pending 或进行中的任务上，已完成任务不显示警告。

### agent-team 协作

一个 AI 做大任务容易顾此失彼，dsh（实验性功能）让多个 AI 组队：一个组长（Lead Session）带若干组员（teammates），大家并行工作、经组长汇总。它的工程内核是把协作建立在可靠的消息与任务机制上：

- **组员有确定的状态机**。每个组员有一份快照记录（名字、描述、模型、所处阶段），从 `provisioning`（准备中）出发，最终一定到达 `active`（活跃）或 `failed`（失败），没有第三种含糊状态。而"此刻忙不忙"（running/idle/inactive）是运行时另行推导出来的观察值，**绝不改写正式记录**——把"事实"和"观察"分开，恢复和判断才有依据。
- **持久化邮箱（durable mailbox）**。组员之间传消息走"先存后送，确认才删"：组长先把消息完整存下来，目标组员真正收到并确认后才算送达；公式是**已排队 − 已送达 = 待恢复邮箱**，中途崩溃后没送达的消息重启接着送，不会丢。投递方式看对方状态：忙的在下个 step 边界收，闲的收到就开新回合，长期不活跃的冷启动恢复。这是消息队列的经典做法（类比挂号信：先登记，签收后才销号）。
- **重试必然带来重复，重复靠去重消化**。既然"没送达就重发"，同一条消息就可能到两次。dsh 在收件箱和历史消息里都保留消息 ID 和发送者，作为去重键：同一条消息到第二遍时能被认出"已处理过"。支持重试的系统，幂等（同一操作做多次结果不变）是必备的配套。
- **共享任务板是一张有向无环图（DAG）**。任务之间可以声明"被谁阻塞"（`blockedBy`），系统保证不会成环；每次修改带版本号做 compare-and-set（比较后再写入，防止两人基于旧版本互相覆盖）；另外有"写入范围"（`writeScopes`）字段标注每个任务大概会动哪些路径——它是建议性的标注而非强制锁，用来提醒"这两个任务的改动范围有重叠，注意协调"。

0.2.2 归并了这条线（commit id: aa6a42）：**subagent 树就是 Team**。Team 曾有自己的花名册与等待机制，两套并行带来一串问题——历史花名册从过期记录里授予指派权限、Team 自己的等待会观察到无关成员的状态变化、等待还要求对方先活跃。归并后身份、发现、路由、生命周期与 `wait_agent` 全部归普通的 subagent 控制，任务板是可选的附件；`wait_agent` 先订阅再查调用者自己的下一步收件箱，有待处理输入立即返回、后续输入到达即结束——排队中的下一回合输入、别人的收件箱、单纯的状态变化都不结束等待；等待本身不取走输入、也不启动任何 agent。

任务通知走同一个收件箱：任务追加成功后，向其他活跃本地成员的收件箱投一条紧凑通知，同一块板的待定通知按收件箱 id 合并替换；通知不唤醒冷成员、不启动空闲回合——收到通知的人读当前任务，自己决定做不做；投递失败报告已提交的任务修订号与失败的接收者，调用方不能把它当成提交失败去重复创建。历史的花名册、邮箱与任务代际仍可读、永不改写。

root Team mode 经 Cordis 配置启用（commit id: e180fc，`apps/cli/config/examples/team-mode.yml`）。团队任务的归属人用名字（commit id: ff563d）：团队工具的 `owner` 参数收的是 agent 名字，模型可见的任务视图把归属人的 Session id 显示成名字、根显示 `lead`，历史无名条目回退显示 id；授权与内部存储仍用 Session id，持久化的任务记录带可选的 `ownerName`——认领与改派时捕获、归属清除时一并清掉，旧记录没有该字段也能读（commit id: a7f21a、bfc89ed4a9）。同一个模型调用里反复等待同一个人有护栏（commit id: 0cb47b）：`wait_agent` 记住本次根调用（root call，比如一个 run_code 程序）已经上报过的收件箱消息 id，再次等待同一个人时这些消息不结束等待——等待循环不会空转；换一次新的模型调用，全部消息重新可见。等待超时默认30秒，可在10秒到1小时之间配置（`packages/subagent/tool-subagent-control/src/wait-agent.ts:108-109`）。

### Forge：把会话工作变成 PR

**让一个 Session 在自己的 worktree 里工作、把结果变成 PR：Forge（实验性）。** forge 组合包（`packages/experimental/forge-bundle`、`client-ui-forge`、`forge-session`，（commit id: fc43a2））在右侧栏加一个面板，列出某个 Session 创建或推送过的 pull request，Session 头部有按钮与分支标签；新建 Session 的选项行里可以让它在自己的 Git worktree（同一仓库的另一个检出目录）里启动——多个 Session 并行改同一个仓库时互不踩脚。worktree 的名字由 Session 推出（`dsh-` 前缀加 Session id 中 UUID 的前八位十六进制再加四位随机，比如 `dsh-6b1f02c4-9a3e`，（commit id: accd5b））；worktree 还没建好时发出的消息先扣在收件箱里，面板建完再放行，失败或停止后消息保留（commit id: eea6d3）。

面板与变更请求（change request，GitHub 上就是 PR）之间的绑定靠证据：`gh pr view`、`gh pr edit`、`gh pr checkout` 这些命令的第一个参数 URL 与输出里打印的该 PR 的 URL 算绑定证据（来源记为 `referenced`），描述里的链接不算（commit id: e99272）。展开的卡片能把草稿标为可评审、按仓库允许的合并方式合并，提供方动作 `markReady` 与 `merge` 返回类型化的 `ForgeActionFailure`，注册表在动作结束后立即重新轮询该变更请求（commit id: 802540）；会话列表显示 worktree 与变更请求状态（commit id: 4916ce）。

worktree 的清理在大仓库里也成立（commit id: bafc36）：归档清理曾把整份 Git 清单读进 64 KiB 的输出上限，千文件以上的仓库里每个干净检出都结算为失败——流式读 `git status` 与 worktree 清单、读到第一条就够，含子模块管理目录的检出保留不删；提前到达的流式答案保留、清理的边界在文档里说明（commit id: fcc337）。worktree 的工具收敛为一个动作（2026-11-18）：create_worktree 并入 enter_worktree（commit id: 33371b，`packages/experimental/tool-worktree/src/index.ts:46`）——建与进是一个动作，不留"建了但没进"的悬空状态。

Forge 有完整的评审页（commit id: d0395d）：左侧导航新页列出已登录用户名下的开放变更请求（带计数角标），点开一份整页显示——描述、标签、卡片行、变更视图，以及一条评审对话；对话从一个匹配工作区的空白 Session 开始，首条消息发出时绑定该变更请求。列表与描述的读取走 viewer 能力（commit id: f71ee7）：`listForViewer` 与 `countForViewer` 读主机上评审请求、我创建、我参与三份开放列表，`readDescription` 读变更请求的 Markdown 描述、标签与浏览器可直接加载的图片地址；`ForgeFailure` 的错误码含 `rate-limited`。

Forge 面板的主线是**评审线程**（commit id: 256e1a、b02529e520）。读取侧：ForgeProvider 提供可选的 `readReview(ref, headSha)`——只有读到的还是 headSha 指的那颗提交才返回数据，否则报 stale；每条线程带两个位置——head 上的当前位置与书写时的原始位置。GitHub 提供方把线程、head 与查看者放在一次 GraphQL 查询里，线程分页至 maxReviewThreads、评论读到底，每个后续线程页都重查 head，所有分页受 maxOutputBytes 约束；只有 GitHub 仍标记为 current 且首评论落在 head 提交上的线程才算在 head 上。

写入侧：`writeReview` 覆盖回复、解决、评论的编辑与删除、查看者的 pending review（待提交的整批评审）；GitHub 在一条查询里核对 head 与既有 pending review，然后从 stdin 发出一条 GraphQL mutation 且从不重试——pending review 存在时拒绝立刻回复（GitHub 会把它并进那批评审）。面板把这套读写接成界面：在变更视图上叠加评审线程（commit id: a39bca）、回复/解决/编辑线程与提交 pending review（commit id: b1aa94）、按解决状态过滤线程（commit id: b07f93）、从文件头部的未解决计数逐条走线程（commit id: 4a6e0e）、被接受的变更公开宣布并指名 merge base（commit id: 1c21aa）；已看标记（viewed）经提供方读写、面板按卡片概览行动作（commit id: 0a4b8d、a71553a3fd、f5fd6ed8f9）；仓库可以在 .gitattributes 里声明评审分层（commit id: 0e9712）。

面板也开放了扩展点：Client 插件可以注册过滤 lens、标注与插槽（commit id: 0692b8、b60e5985ab），未确认的写入有报告、概览动作加护栏（commit id: ef22fb）。线程读取的缓存按 head 与更新时间记键、reviewRefreshMs 后重读——解决一条线程不会移动 PR 的 updatedAt，这一层缓存自恰地处理了这点（commit id: 256e1a）。评审的提供方还有 GitLab（commit id: cb44a3）：合并请求可以读取、评审与绑定，面板的线程与动作对 GitLab 的 merge request 同样成立。评审线随后加深了几步（commit id: 4955f3a631 等 12 处）：change request 获得规范身份（`forge:host/owner/name#n` 小写化，`packages/experimental/forge/src/keys.ts:12-14`）与活动流——评论、commit 列表可读，从活动行直接评论或打开 commit diff，并声明自动合并。本地改动视图支持按文件 stage、unstage、restore：新的 `forgePanel.localWrite` 远端在会话沙箱策略下执行 Git，拒绝改动与读时不一致的文件，staging/unstaging 返回索引树供通知里的 Undo 还原，restore 需要确认（`packages/deliverables/workspace-changes/src/git.ts`）；分支比较默认拿另一分支与当前会话自己的 HEAD 比；git 命令超时从 30 秒收紧到 3 秒；GitHub/GitLab 的主机地址可在插件页编辑。

### 定时自动化任务

**定时任务是 Host 级独立实体（2026-10-31 合并，PR 6189）。** 定时任务曾挂在会话里，会话没了任务也就没了；现在任务（standalone task）直接属于 Host，与会话同生共死的关系被拆开。触发时间用 RRULE 表达（iCalendar 标准的重复规则，"每周一早上九点"这类写成一条字符串），投递目标有三种（`packages/schedule/schedule/src/types.ts:352-393`）：`session` 每次都投给同一个已有会话；`new_once` 首次投递时建一个会话、之后都投给它；`new` 每次投递都开全新会话。会话内管理任务的工具是四个：`schedule_create`、`schedule_list`、`schedule_view`、`schedule_edit`（`packages/schedule/tool-schedule/src/index.ts:372-431`）——建、列、看、改各一个，改与删合并进 `schedule_edit`；浏览器界面有「Automation tasks」页，读写的是同一份 Host 级目录，会话里建的任务在页面上也管得到。后续方向已有提案（事件触发自动化，PR 7545，仍是 RFC（Request for Comments，公开征求意见的标准提案）评审状态、未实现）：任务除定时外还能由事件触发，提案里设计了提供方/触发器/智能体三层过滤、只读的判定轮与 notify 卡片、任务自有的判定 Session，并明确不做"结束工具"——判定轮只表达结论，不直接操纵世界。

## 启动流程与启动加速

启动分两层看。**流程层**：`app-boot` 包从 Harness 主目录读 profile 配置（`cordis.yml`），先加载 `.env` 环境变量，再按前文说的层叠顺序（bundle 依次、profile 补丁、主目录补丁、命令行补丁）组装插件树，启动失败时报清晰错误而不是甩一屏堆栈。**性能层**：0.1.6 版本线花了大量力气做启动提速，思路统一是**延迟加载**——不是所有东西都在启动时备好，而是用到的才加载。具体例子：类型系统（typert）生成的结构改成"第一次用到才构建"；可选的原生依赖（用 C/C++ 编写、导入很慢的组件）推迟到确认需要才导入；网页端的客户端组装也推迟了。判断标准不是"能延就延"，而是：启动路径上马上要用的必须提前备好，冷门和可选的才延。而且"延迟"本身有统一实现（一个相对调用方的延迟加载工具），不是各处自己造。

这条线上还有两个"崩溃/失败"场景的处理。一是**批量脚本失败要能恢复**：一个应用批次就是一个脚本，按顺序注册所有包，启动时只请求一次；如果这一下请求瞬时失败，整个批次的每一行都会跟着失败，还会通过依赖等待连累所有引用这些包的行。现在会从失败的批次脚本中恢复，并把导入错误记录下来。二是**致命错误要留下报告**：桌面端弹出"致命恢复"对话框之前，会先写一份崩溃报告文件——此前对话框只显示错误最后几行、并承诺"完整诊断在控制台里"，可打包安装的应用根本没有控制台。"报错要能被人真正看到"被当成一个要解决的问题来修，而不是想当然。异常收尾也补齐了：启动过程把**未捕获异常**（程序运行中没被任何代码接住的意外错误）统一按致命处理走 fail-loud 路径——此前只给"未处理的 Promise 拒绝"装了处理，从流式数据监听器里**同步抛出**的异常会掉进运行时的默认路径，只打印一下就退出，连释放钩子都不走。补上这个洞之后，"任何异常都走 fail-loud 收尾"才没有例外。

`loadLayeredEnv` 对 DeepSeek 端点的处理随后分清了对象（commit id: 2284e3）：`DEEPSEEK_BASE_URL` 与 `DEEPSEEK_SEARCH_BASE_URL` 此前被所有 `.env` 拒绝——包括用户自己写在 `$DSH_HOME/.env` 里的机器级端点，CLI 与桌面端因此启动即失败。拒绝的理由只对调用目录的 `.env` 成立：那个文件随 clone 进来，仓库不该决定带着用户 DeepSeek 凭据的请求往哪去；home 目录的文件是用户自己的，同目录的 profile 补丁本来就能以插件 `baseURL` 字段设这两个端点，拒绝它什么也保护不了。`HOME_LAYER_PROXY_NAMES` 随之改名 `HOME_LAYER_ROUTE_NAMES` 并纳入这两个端指名；项目目录的 `.env` 设置仍然拒绝启动，错误消息把 home 文件指为第二条路；`DSH_HOME` 仍只属于引导阶段，CA 与 TLS 相关的名字在任何 `.env` 里都拒。

请求认证随后长成了独立服务（2026-11-18）：`ctx.deepseekAuth`（`packages/account/deepseek-auth/src/index.ts:97`，（commit id: b9a616））把 DeepSeek 的两类凭据——API key 与账号登录——收进一个入口。使用方声明自己的 API 接受哪些凭据种类、按设置选哪种计费，服务对种类排序、把每种绑定到凭据所属的部署、用第一类有凭据的发出请求头；模型路由插件连接设置指名的部署（commit id: 284650），没有连接时 API key 走 `DEEPSEEK_API_KEY` 打官方 API、账号登录去 `DEEPSEEK_BASE_URL` 指名的部署。

内容安全审查加了开关（commit id: f250e2）：开启后每个官方 DeepSeek 请求带 `safety_check {level: high}`，模型的拒绝以新的不可重试 CONTENT_REFUSED 码收场。账号侧的边界各补一 处：凭据已签出的账号，其请求按失败终止（commit id: 1966a5）；API key 路由键只对本源的请求释放（commit id: bca49d）。CLI 插件的账号操作也抽成了公共机制（commit id: 1135aa）：`CliCommandExecutor` 在私有 Shell PATH 上按期限与输出上限跑一条命令，`CliAccountRuntime` 一次执行一个账号操作、在插件声明的可信主机上放授权链接、只在插件声明的阶段允许取消；连接器类账号共享一个 Host 注册表与 Plugins 页界面（commit id: a8f3ba）。

## 设计原则

- **没有特权核心，代价是没有"改一行就好"的中心**。一切皆插件换来极致的可替换性，但任何功能都要走"定义、提供方、使用方"的完整拆分，简单改动的路径变长了。dsh 用配套设施补偿：`--dump-config` 让组合可见，文档和类型同源校验让约定不漂移。
- **日志优先**。"进了模型的就是记了日志"这条不变量，让 fork（从某个回合分叉）、resume（恢复会话）、转写、遥测全部变成"从同一份日志做不同投影"，不用各存一份。代价是日志比"只存当前状态"大，dsh 用压缩、剪枝和"仅日志事件不进模型"的区分来控制。
- **两类失败，两种答案**。安全边界（审批）用 fail-closed：不明确允许即拒绝；能力边界（subagent 后端）用 fail loud：不支持就明确报错。两者的共同点是绝不静默：悄悄放行和悄悄降级是系统里最贵的两种 bug。
- **诚实暴露未完成**。压缩的锁最后释放，崩溃留下"有 start 没 end"的可检测痕迹；技能发现可以声明"不完整"且不缓存。系统不假装完成、不硬撑完整，把"未完成"做成一种可识别的正常状态。
- **冲突交给语境，细节留给需要的人**。重名工具和技能靠 scope 层"就近遮蔽"裁决，不搞全局唯一；变更通知只喊"变了"，diff 让使用方自己查。中心不做它做不好的裁决，只维护裁决规则。
- **事实与观察分离**。组员快照只存确定的生命周期事实，忙闲是推导值；会话日志是事实，投影（session projection）是观察。改观察不改事实，重放才永远对得上。

## 可复用的做法

- **对外接口白名单化**。工具"说明书"只放行三个字段，内部实现靠类型系统禁止泄漏。对外暴露最小够用的信息，是性能考虑也是安全考虑。
- **branded ID + 判别联合**。跨包传递的 ID 全部加"品牌"（`SessionId` 不能传给要 `ToolCallId` 的地方，虽然都是字符串）；可扩展的类型用"Map 接口 + `keyof` 派生联合"的模式，插件用声明合并（declaration merging，TypeScript 允许在别的模块里给已有接口补字段的语法）加新变体，不用改原包。类型层面的这些纪律，换来的是重构时的编译器护航。
- **文档与代码同源校验**。子系统文档里的类型声明用特殊代码块从源码粘贴，`pnpm run verify-type-equiv` 校验没有漂移；服务与事件参考由脚本从源码生成（`gen-cordis-catalog`），CI 校验新鲜度。文档烂掉的根源是"文档和代码是两份工"，让文档变成代码的另一种视图就断了这个根。
- **崩溃安全的时序设计**。"先记开始、最后记结束"这种顺序安排，成本为零，却决定了崩溃后系统分不分得清"没做完"和"做完了"。写任何有中间状态的操作（上传、迁移、构建）时都值得先想这一层。
- **版本化文件格式 + 只增不改**。会话文件带版本号，已提交文件永不改写，升级靠"旁边发布新版本 + 相邻迁移链"。这让任何时刻的磁盘数据都有明确的解释规则，回滚和排错都有据可依。
- **把"可观测性"做成产品功能**。`dsh --profile web --dump-config` 打印实际生效的插件树、审计事件记录每次审批、日志可完整重放对话——排错需要的信息不是靠翻日志碰运气，而是一等公民的输出。
- **约定式提交 + 按范围统计**。dsh 的提交信息全部遵循"类型(范围): 描述"格式（如 `fix(web)`、`feat(desktop)`），想看一个大版本的重心，按类型和范围分组统计提交即可。

## 修订记录

- 2026-09-21 初版：基于官方 0.1.6-alpha.2（ddefc45fbc）完整成文。
- 2026-09-23 基于 commit 00102833df 补充：官方大版本快进至 0.1.7-alpha.2（自 0.1.6-alpha.2 起约 19513 个提交，本地干净合并）。融入可见的发布信号：插件管理器自动选择第一个可响应的公共注册表、启动批次脚本失败可恢复并记录导入错误、致命错误先写崩溃报告文件、未捕获异常统一按致命走 fail-loud 路径。
- 2026-09-24 基于 commit 46a7f68b09 补充：官方版本线快进至 0.1.7-rc.1。插件装上强制 DSH peer 兼容性检查（范围不匹配拒绝加载，精确版本豁免需用户显式确认并持久化），拒绝理由类型化、不再暗示 agent 可自行豁免。
- 2026-09-25 基于 commit 477b4f4205 补充：官方版本线快进至 0.1.7-rc.2。原子写入的锁支持接管崩溃退出进程留下的锁（锁记录持 PID/主机名/随机串，进程探针确认持有者已消失即接管），崩溃遗留锁从"要人工删"变成"自动交接"。
- 2026-10-04 基于 commit 5badb15009 补充：官方版本线快进至 0.2.1-alpha.1。实验性 Claude Code mods 兼容层——mod 用 defineMod() 构建为标准 DSH 插件（专用加载器与动态 import 废弃）、ClaudeCodeMods 服务桥接事件、Web band 界面经 watchBand/pressBand 带代次号往返、兼容文档逐条列出与 Claude Code 原生行为的差异。
- 2026-10-11 基于 commit d743267388 补充：官方版本线快进至 0.2.1-alpha.2。旧格式会话的迁移改为显式可见——存储格式状态可查询、投影读取返回迁移标记加缓存提示而不当场迁移、分叉支持 allowMigration 预检（未迁移报 session/migration-required）、界面展开前显示迁移状态；llm-pi-ai 适配层支持 pi-ai 会话提示词与工具更新；实验性保留式 git 工作树；会话工作目录与目录上下文集中管理。
- 2026-10-17 基于 commit 1517a4dbca 补充：插件市场 Discover、宿主版本门控、cua 悬停线、模块级 await 禁令、profile 重组时按包文件变化…。
- 2026-10-20 基于 commit 687f282e86 补充（upstream 合并，官方版本线至 0.2.1-rc.2）：DeepSeek 官方 Search/Fetch 两组 web 工具（设置开关默认关），辅助搜索请求显式关闭 thinking（辅助回合正文会被丢弃，推理 token 无读者）。
- 2026-10-24 基于 commit 22ddee3792 补充（upstream 合并，官方版本线至 0.2.1-rc.3）：propose_action 工具与 action cards（实验包在回答下方提供可选动作：模型加载技能后提案、回合结束出卡片、用户不动不执行、选择记录并在下次请求回报、卡片类型可注册；个性化页面与插件推荐合并为「个性化推荐」插件）；自定义模型默认上限提高至 1M 上下文与 128K 输出；liveshare-protocol 拆为独立包（线协议重置 v1 发布）；会话导出新增 Session Markdown。
- 2026-10-26 基于 commit 22ddee3792 补充：Agent 循环节新增回合流阈值图（含收件箱与各拦截点），能力挂载点节新增三段式拆分图（内容取自正文已有机制，不引入新事实）。
- 2026-10-29 基于 commit f3803c9697 补充：基准后出现并回退的 5 组提交不涉既有正文）：Forge 实…、Computer Use 实验组合包、组合包平台声明 dsh.bundle.platforms、PTC 三档执行方式、liveshare 所有者宿主、查看者宿主、会话控制器拆为 History/State/Web、运行时投…、「统计」页签经 Developer tools 发布。另记小…、共享固定动作审批卡等。
- 2026-10-31 基于 commit ce7073d512 补充：定时自动化任务升级 Host 级独立实体、llm-pi-ai 请求头 waterfall 事件、轨迹呈现三项、事件触发自动化 RFC 进提案。
- 2026-11-04 基于 commit 8bd073392e 补充：dsh-mcp-manager、PTC 运行器本地 import 处理器、会话投影每事件一帧 key/val 增量且驱动失败前已变键照…、既有表述随改：web 设置页 Search 、Computer Use 以可选 bundle 进 Expe…、定时任务创建、composer 稳定 prefill API、cordis Loader rc.8 补齐并共享上游 Inc…等。
- 2026-11-05 基于 commit fcc0ad4621 补充：以树 diff 界定的实质增量如下）：subagent 命名…、团队任务归属人用名字、wait_agent 同根调用去重、PTC 子调用限额、宿主重置、宿主不执行代码清空保留环境、失败阻断后续程序、取消改协作停止、确认中断保留变量否则 3 秒宽限终止清空、失败回合手动续跑、改正两处昨日表述：apply_patch 的默认状态实为关闭等。
- 2026-11-16 基于 commit 39163dd30f 补充：工具失败带码化横切、只读工具并发安全名单、PTC scoped REPL、Python PTC 全量移除、CUA 扩围、Windows 原生提供方——UIA RuntimeId、p…、macOS AX 残缺恢复——类型化遍历选项、上限文档化、范…、会话批量追加等（1006 条提交）。
- 2026-11-18 基于 commit ca33fd6843 补充：会话存储新增 SQLite 后端、曾改默认打开并导入旧 JSONL、list_workspace 、会话工作区根、PTC 工具结果以渲染文本进入检查、MCP OAuth 授予、被动刷新、DeepSeek 请求认证服务 ctx.deepseekAu…、委托任务归属发送者等（519 条提交）。
- 2026-11-19 基于 commit 2e39e70496 补充：Notion 插件经共享 MCP 管理器注册托管服务器、工作区根成统一读数横切、CUA 鼠标窗口级按键、SQLite 组提交、Forge 评审页、客户端页面全局配置改经 synced plugin Conf…、DeepSeek 模型对话默认 Messages 搜索、桌面端操作历史保留轮转前任段等（139 条提交）。
- 2026-11-23 基于 commit 4b399c39a6 补充：系统提示词改为显式分节、工具三段 pipeline、会话日志校验拆成纯函数、图片压缩目标、CUA 持握输入、远程浏览器认证、连接器插件体系七十八处、跨会话消息八处等（550 条提交）。
- 2026-11-30 基于 commit 841f76d3c5 补充：SQLite 闲置会话归档与按需压缩、Subagent 默认模型选择、较弱沙箱权限请求为 no-op、无效工具参数报可重试码、todo 过期清单提醒、Client 包动态插件与 office 预览与视频帧转发（1150 条提交，revert 15 笔不计）。
- 2026-12-07 基于 commit da0d984253 补充：IM 子系统整体成形（vendor/im 引擎与 dsh-im 宿主与运行时 bots，Telegram MTProto 适配器在树未接线）、SQLite 行式存储重构与会话三包拆分（每帧一批行布局被取代）、CUA 系统输入授权与观测增量读取、工具执行环境声明与 dsh-environment、PTC 保留环境状态丢失提醒、Client iframe Realm 与 React 19、Forge change request 活动流与本地 staging、pi-ai 1.8.0 与 x-dsh 归因头与 effort 语义跟随提供方、MCP 启动等待与 Connectors 标签页、子代理模型持久化与停止诊断、inbox 认领恢复与压缩指令四要点化、apply_patch 进默认预设与 document_* 更名、shared texture 帧通道、read-aloud 与云端 ASR、sandbox-policy-git 与 @ 插件引用（1887 条提交；追加事务合并短帧一笔被撤按行式最终态计，CUA 目标名投影一笔被撤不计）。
- 2026-12-13 基于 commit bb6cdc3826 补充：CUA 委派授权跟根会话、Windows 分动作输入空隙与窗口活动合并成每请求一条、视觉反馈层与 computer-use 技能、exec-host 子系统定名与 allowHostSwitch 与 files API 64KiB 分块与 SSH bootstrap 收拢、被人接管终端的 handBack、PTC disableNodeApi 密封 Node 面、声明式 agents 配置移除（根 agent 一律 ctx.agents.create）、日志无预设会话的首回合前补选与 sdk-preset 档、session-projection 两趟契约成文、DeepSeek 聊天导入 5GiB 与 ZIP64、客户端回退包整包移除、Device Hub 设备名册、开发者工具进底部面板与 Slots 页签、侧聊面板边界与状态点与分支撤回通知、app-cast 记住关闭的预览窗口（765 条提交、非 merge 576 条；5 条实质 revert 按终态计：聊天导入应答顺序、exec-host 主机命名第一版、窗口活动细分文案、probe authorization 字段、ui-chat 工具分类）。
- 2026-12-15 基于 commit 5cbf6b8d61 补充：Computer Use 转正（cua 进内置插件清单、cua-bundle 换内置 profile 设置、cua-mcp 进 profile 模板、npm 发布签名、macOS 指针动画拖拽先于滑动）、声明式 agents 残留配置放宽为忽略与空列表接受、测试注册收编（@deepseek-ai/dsh-agent/testing 入口、testkit 归属、升级指南随 v0.3.0-rc.2）、llm-pi-ai 升 pi-ai 1.10.0、图片宽高默认上限分开命名与缺失尺寸按 2000 像素计 budget（108 条提交、非 merge 70 条；client-ui-connectors 的 MCP 导入两条无正文落点不计，模型清单日志降噪与评审归属脚本加固不计）。
