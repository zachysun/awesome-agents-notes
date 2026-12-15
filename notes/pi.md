# Pi

| 源仓库 | [earendil-works/pi](https://github.com/earendil-works/pi) |
|---|---|
| 协议 | MIT |
| 主语言 | TypeScript |
| 笔记基准 | commit `f3c297ded`（2026-12-16） |

Pi 是 earendil-works 开源的 AI agent 工具包，TypeScript 写的，monorepo（一个仓库里放多个软件包）组织在 `packages/` 下，现在 12 个包，GitHub 上 star 数很高（旧笔记记录为 10.8 万）。它最出名的产品是 `pi` 这个终端编码 agent——在命令行里对话、读写代码的 AI 助手，同类有 codex、opencode、Claude Code。但它的定位不止于此，README 里的词是 "agent harness"（套件/外壳），意思是给你一套搭 agent 的现成骨架：从统一大模型接口、agent 运行时、终端界面库，到持久化运行时，一层一层都能单独拿出来用。

这份笔记按问题组织，不按 pi 的开发时间线：每个问题讲清 pi 现在是怎么解的、为什么这么解、代价是什么。讲法上，每个特性都从"它面对什么情况"讲起，把一次调用、一次提交、一次崩溃恢复从头走到尾，让不了解这个项目的人也能顺着读完。项目演进过程放在文末修订记录里。笔记起于 commit `c7cdb46`（2026-09-21），跟进到 commit `f3c297ded`（2026-12-16）。

## 它要解决什么问题

做一个编码 agent，绕不开四件事：接模型、驱动工具循环、做终端界面、存会话。市面上每个产品都自己造一遍轮子，而且造法互相不兼容。这一章回答的问题是：pi 把这四件事拆成了什么、每一层能不能单独用。它的做法是全部拆成独立的库：只想要"一套代码调所有大模型"，用 `pi-ai`；想要"能调工具、能出流式事件的 agent 引擎"，用 `pi-agent-core`；想要终端里的 AI 编程助手，装 `pi-coding-agent`，也就是 `pi` 命令；想自己写界面，用 `pi-tui`。

拆分的约束是它对"agent 该长什么样"有一套明确的态度：核心保持极简，别人家内置的功能——subagent（派出去处理子任务的独立 agent 实例）、计划模式、权限弹窗、记忆——它一概不做，改用扩展机制让你自己搭，或者"让 pi 自己给自己写扩展"。这个取舍是否合理见仁见智，但好处很具体：核心代码少、行为可预期、想改哪里都有明确的挂载点。

## 12 个包怎么分工

下面这张表回答的是：pi 的 12 个包各自负责什么、成熟到什么程度。读表的钥匙是依赖方向：包之间的依赖是单向的，下层不知道上层的存在——这决定了改任何一层时，需要担心的影响范围在哪里。

| 包 | 一句话职责 | 成熟度 |
|---|---|---|
| `ai` (pi-ai) | 统一多厂商大模型 API | 核心，已发布 |
| `schema` (pi-schema) | 无依赖的 JSON Schema 构建器与无 eval 的校验器，也能为 TypeBox 写的 schema 推静态类型 | 已被 ai、agent、durable、chord 采用 |
| `agent` (pi-agent-core) | agent 循环与工具调用（瘦身后只剩 Agent、循环、代理流和类型） | 核心，已发布 |
| `coding-agent` (pi-coding-agent) | `pi` 命令本身：交互式编码 agent CLI | 核心，已发布 |
| `tui` (pi-tui) | 终端 UI 库，特色是差分渲染 | 核心，已发布 |
| `telemetry` (pi-telemetry) | 与厂商无关的可观测性契约 | 已发布 |
| `durable` (pi-durable) | 持久化的会话/任务/文档运行时（内部代号 Pico） | 演进中 |
| `env` (pi-env) | SSH 远程执行环境，配一个 Rust 守护进程 | 新独立 |
| `chord` | 应用组合运行时 | 独立项目，只依赖 pi-schema 与 pi-telemetry |
| `codemode` | 沙箱化的 JavaScript 执行环境，脚本唯一的能力是调用注入的工具 | 服务于 coding-agent |
| `mcp` | 独立的 MCP 客户端包 | 服务于 coding-agent |
| `evals` | Pi 编码 agent 的行为评测 | 内部工具 |

依赖关系具体是：coding-agent 指向 agent-core 再指向 ai；durable 引用 chord 的类型与 delta、ai 的类型；chord 只依赖 schema 与 telemetry；telemetry 被 ai 和 agent-core 引用，自己不依赖它们。`schema` 包给的是"底下再垫一层"：自己无任何依赖，位置在 pi-ai 与 chord 之下、两者互为兄弟。schema 对 TypeBox 的替换已经完成（commit id: 6536f8、be039fb3，决定记录 `packages/chord/docs/decisions.md:2130-2139`）：ai、agent-core、durable 与 chord 的运行时依赖里都是 `@earendil-works/pi-schema`（各自 `package.json` 的 dependencies），TypeBox 在 pi-ai 退为开发依赖（`packages/ai/package.json:104`），主入口也不再导出 `Type`/`Static`/`TSchema`。

pi-schema 自身的能力面：与 TypeBox 的能力差已补齐（commit id: af79b0）——`unsafe<T>()` 为任意 schema 附加静态类型、`recursive<T>()` 用 $defs 加根 $ref 表达递归类型、`Validator.validate()` 只查错误不做强制转换、新增 `bigint()` 与 `equal`（deepEqual）；校验与强制转换支持 BigInt 与 Undefined，`Static` 支持 Enum、Tuple、BigInt、Undefined（`packages/schema/src/builders.ts:162`、`:177`）。数值检查收紧为 `Number.isFinite`，NaN 与 Infinity 不再通过 num（commit id: 55a5c6，`packages/schema/src/checks.ts:10`）。单向依赖的好处因此是具体的：你在 `pi-ai` 里改一个协议实现，不用关心上面两层会受什么影响——它们只用统一的接口。

有两个边界值得单独说：chord 的运行时只依赖自己的 delta 模块与 Node/浏览器内置能力，外加这两个 Pi 包（`packages/chord/docs/design.md`），任何应用都能拿去用；agent-core 在 2026-10-01 做过一次大瘦身，实验性 harness、会话存储、压缩、技能全移出去了，包里只剩 `Agent`、循环、代理流和类型——连 SQLite 后端都单独分包过，就是为了不拖上需要编译本地 C 代码的原生依赖，如今这个顾虑随存储一并移交 durable。这种"每个包各管一摊、依赖只朝一个方向流"的布局，跟 opencode 的 monorepo 思路一致，是大型 TypeScript 项目的常见章法。

## 主轴：进程随时会死，任务怎么接着跑

大多数 agent 项目没有认真对待一个问题：进程死了，任务怎么办。常见的场景是：任务进行到一半终端关了、机器休眠了、部署重启了，回来发现活儿没了。聊天式的 agent 无所谓，用户重开一个会话就行。但 pi 的定位是 harness，给长时间运行的 agent 搭骨架：一个自主任务可能运行几个小时、几天，中间宿主进程因为部署、崩溃、休眠随时消失。这时问题就来了：活做到哪了？从哪里继续？"三小时后重试"这种等待谁来记得？进程都不在了，谁负责叫醒它？

pi 对这个问题给出了一条贯穿全部包的答案：**把执行过程变成提交日志**。agent 的每一步——一条输入、一次工具调用、一个任务状态变更——都作为不可变条目原子地写进存储；进程回来后重放日志，就知道从哪继续。这个决策派生出几件事：等待本身是持久状态（任务带着检查点睡在数据库里，进程死了也不丢）；定时可以外包给宿主（Cloudflare 的 alarm 这类机制负责按点唤醒）；连 trace——一次执行的观测轨迹——也随任务持久化，崩溃不断链。"持久化与恢复"一节是这条主轴的完整展开，其余各节讲到的机制（流式响应怎么存、压缩怎么触发、定时怎么外包）都可以回溯到这条主轴上。

主轴之下还有一组配套的判定与协议工作，这一章一并记录：模型目录里的分类器协议、供应商错误的可重试判据、协议兼容与凭据状态判据。

**分类器成了目录里的一类一等模型，协议也有了。** `pi-classifier` 协议是单个 `POST <baseUrl>/classify`，请求体是模型、上下文与选项，响应是答案与可选用量（commit id: c2f3a5）。实现逐字段校验答案：选择题必须命中给定的候选、概率与置信度必须在 0 到 1 之间、分数必须在合法区间，任一不符即整体失败、不做部分接受（`packages/ai/src/api/pi-classifier.ts:151`）；用量缺失时用既有计价函数补算。Radius 提供方的 `/v1/config` 里的 `classifiers[]` 解析成分类器模型，`getModels()` 仍只返回聊天模型，另给 `getAllModels()` 与 `classify()`；离线时分类器随凭据一起持久化与恢复（commit id: f25aec，`packages/ai/src/providers/radius.ts`）。

供应商错误的分类覆盖三处此前漏判的情形。Google 生成式接口与 Vertex 在没有任何候选、也没有结束原因时，保留提示词被拦截的原因与安全评分、格式化成明确错误（commit id: 117eac，`packages/ai/src/api/google-shared.ts:503`）——这类错误不再被当成可重试的空流，真正的中断则报出收到的块数。Mistral 不再在错误消息里附加"服务器错误"，可重试判定移到共享的重试模式表、适配器只报告事实（commit id: 4f3d2b，`packages/ai/src/utils/retry.ts:131`）。重试表新增 "rate increased too quickly"，覆盖 Codex 的 429 与 Qwen 的同类措辞（commit id: 0888fd，`retry.ts:50`）。Codex 的思考等级也固定成初始选择（commit id: a588a7）：输入、顶层工具与等级基线合并进请求准备，从保留的回复里重建基线、只在等级真的变化时追加更新（`packages/ai/src/api/openai-responses-shared.ts:204`、`:296`）——这样既保住提示词缓存与前缀续接，也避开"先发中档再发高档更新"导致的推理缺失。

协议兼容三处：非严格 Anthropic 工具保留声明的 `$schema`，Draft 7 的元组写法不会在裁剪根关键字时丢掉方言（commit id: 4245b0，`packages/ai/src/api/anthropic-messages.ts:1913` 附近）；Cloudflare Workers AI 的四个模型打开"助手内容不可为 null"，只有工具调用的助手消息发送空字符串（commit id: b8be10）；MCP 客户端把服务器回显的十进制字符串 id 归一化成整数再匹配，进度令牌同样处理，服务器发来的请求 id 保持原样（commit id: c717e6，`packages/mcp/src/protocol/jsonrpc.ts:7`）。凭据状态的判据也统一了（commit id: 585648、71356387）：存储型凭据解析失败报告为未配置，登录状态改成"已配置或缺解"的标签联合并显示"存储的密钥未能解析"；写入 `!command` 键时丢弃该命令的缓存结果，让紧随其后的可用性刷新真正重跑命令，但读取路径不会重跑命令、失败的 `!command` 也不会每次查凭据都阻塞（`packages/coding-agent/src/core/model-runtime.ts:655`–`:661`）。

## 模型接入

先看一次最普通的调用：你的程序想问模型一句话，从发起到拿到回答，中间要经过什么。LLM（Large Language Model，大语言模型）就是 ChatGPT、Claude、Gemini 背后的模型，麻烦在于每家的调用接口都不一样：请求格式不同、流式返回的事件不同、参数名不同。直接对接意味着换一家模型就重写一遍调用代码。pi-ai 的解法是三层抽象，一次请求从上到下穿过它们：

```mermaid
flowchart TD
    APP["调用方（agent 循环 / 你的应用）"] -->|"统一格式的一次请求"| MODELS["Models 集合（最上层）<br/>按 (provider, model id) 路由"]
    MODELS -->|"找到对应 Provider"| PROV["Provider（中间层）<br/>模型目录 + 认证方式 + 所用实现"]
    PROV -->|"交给协议实现"| API["API 实现（最底层）<br/>每种线上协议一个模块，共 9 个<br/>anthropic-messages / openai-completions / …"]
    API -->|"翻译成该协议的实际 HTTP 请求"| VENDOR["模型厂商"]
    VENDOR -->|"流式响应"| API
    API -->|"翻译回统一事件流"| APP
```

最底层的每个协议模块只导出 `stream` 和 `streamSimple` 两个函数，职责单一：把统一格式翻译成该协议的实际请求，再把厂商的流式响应翻译回统一的事件流。中间层的 Provider 是一个运行时单元，拥有三样东西：模型目录（这家有哪些模型、各自什么参数）、认证方式（怎么证明"你有权调用"）、所用实现（走上面哪个协议模块）。最上层的 Models 注册多个 provider，按 `(provider, model id)` 路由每次请求。这个结构就像万能转换插头：你手上是各国插头（各家 API），墙上是一个统一插座（pi-ai 的统一格式），中间每种插座标准配一个转换头。换模型改一行配置，业务代码不动。

分层之外，这个库更值得看的是对协议差异的处理。"兼容 OpenAI 协议"只是大体兼容，细节千差万别：有的服务器不认识 `developer` 角色，有的不支持 `reasoning_effort` 参数，思考模式的参数格式有十来种写法（光 `thinkingFormat` 一项就列出 openai、deepseek、qwen、zai 等十余种）。pi-ai 把这些差异收敛成一个 `compat` 标志对象，对已知厂商按 baseUrl 自动检测，未知端点允许手工覆盖。这是"统一接口"要付的真实成本：它没有假装各家差异能被一个漂亮接口吸收，而是把真实差异显式建模成配置——抽象统一的那部分，把不统一的暴露出来。指令角色的默认值是这类差异的一个具体案例（commit id: b82477）：`openai-completions` 此前默认发 `developer` 角色，只有 `api.openai.com` 之外的一批供应商靠手写 `supportsDeveloperRole: false` 逐家排除——Groq 上的 Qwen 聊天模板直接拒绝 `developer`，而 models.dev 不记录某个模型接受哪种角色，目录自己判断不了。现在默认改为 `system`，只有 `api.openai.com` 保持 `developer`（`openai-completions.ts:1641-1648` 的 `detectCompat`），目录里那批冗余的排除行随之删除；已发布客户端仍把默认值当 `true`，所以目录的 `MINIMUM_PI_VERSION` 提到 1.5.3（`scripts/model-catalog-minimum-version.mjs:11`），老客户端不会读到删掉排除行的新目录后把 `developer` 发给拒绝它的宿主。同一类处理还有两处：空工具数组（commit id: 7a6bd5）——请求没有工具但历史里有工具调用时，openai-completions 此前固定发 `"tools": []`（为旧版 LiteLLM 前置 Anthropic 加的规避），新版 vLLM 会拒绝整个请求，现在默认省略该字段，仍需要的部署用 `compat.requiresToolsWithToolHistory` 开回来（`packages/ai/src/api/openai-completions.ts:852`）；Gemini 的版本识别（commit id: fe8a6f）——不再要求 ID 以 `gemini-` 开头，正则改为 `/gemini(?:-live)?-(\d+)/`（`packages/ai/src/api/google-shared.ts:176`），带前缀的 Gemini 3 及以上因此获得严格工具模式、工具调用 ID 与多模态函数响应，两种 Google API 另加 `compat.supportsStrictMode`（`google-shared.ts:467`），用于 ID 里完全没有版本号的模型。

本章余下的机制按主题分节：流式事件与错误判定、模型目录、认证与凭据、思考等级、约束采样、工具参数转换、请求头、回退与虚拟模型。

### 流式事件、错误判定与重试

**流式事件是一条统一的序列**：`start → text_delta / thinking_delta / toolcall_delta… → done`。工具调用的参数边到边解析（partial JSON，参数还没到齐就开始解析已到的部分），UI 可以在参数没到齐时就显示"正在写哪个文件"。解析由专门的增量解析器承担（commit id: f715a1，修 #9265）：`StreamingJsonParser` 与 `ToolCallArgumentsStream`（`packages/ai/src/utils/streaming-json.ts:109`、`:452`）把每个参数增量只读一次，成本与总长度成线性；解析状态（半截 JSON、参数草稿、流序号）不再附着在消息内容块上；九个协议实现、pi-messages 与 faux provider 全部走它。错误约定同样是确定的：流开始后不抛异常，失败（包括用户取消）一律以 `error` 事件和最终消息的 `stopReason` 传达，已生成的部分照常保留，还能接回上下文继续问。调用方因此不用在"流式读取"和"异常捕获"两套逻辑之间反复横跳。

哪些失败算"值得重试"，由 `RETRYABLE_PROVIDER_ERROR_PATTERN`（`packages/ai/src/utils/retry.ts:37`）一张模式表判定，它已覆盖连接中断、网关 SSE 错误、空响应与套接字错误码这几类瞬时失败：网关用 `{"type":"error","error":{"type":"api_error","message":"Connection closed."}}` 中途断流、或错误消息只带 Node 套接字错误码（`read ECONNRESET`、`write EPIPE`、`connect ETIMEDOUT …`，ETIMEDOUT 连空格都没有）——两者此前都不匹配重试模式、回合直接报错收场，表里为此补上了 `connection.?closed`（`:76`）与裸套接字错误码分支（`:86`）（commit id: 9b88b9、4699b5b2）；Cloudflare 525 与已有的 520、524 并列（`:52`）——Cloudflare 与源站之间的 TLS 握手失败通常是源站重启造成的短暂状态（commit id: fb62c0）；网关在 SSE 里发出、没有 HTTP 状态的 `event: error` 文案，要求出现 "temporarily" 的 `provider ... temporarily unavailable`、`ended the response before it was complete`、`connection to the provider was reset`、`reported a failure while generating the response`（`:55`、`:139`），裸的 "provider unavailable" 多为持续性的路由或区域错误，保持不重试（commit id: 25190b）；流已建立、没有状态码可用的失败，Anthropic 的 `"type":"api_error"`（`:57`）、OpenRouter 流以 `finish_reason: "error"` 结束（`:126`）、`returned an empty response`、`stopped before completing the response`、`repeat the request later`、`admission ceiling`（commit id: a00a50）。取消（`The operation was aborted`）、其他 Anthropic 错误类型与模型拒绝保持不重试；配额与计费类模式先于可重试模式检查（`:313`，定义在 `:7`）——重复请求只会持续产生费用。这张表的边界是文本匹配天然脆弱：供应商改一句措辞就失效，所以每条新模式都要带注释与 issue 号；反过来，过宽的模式会把持续性错误当成瞬时错误。重试退避里的一处监听器泄漏也已修复（commit id: 51ba3a）：`sleep`（`:213`）此前在信号上注册 `{once:true}` 的监听器，计时器正常结束时不会被移除，多次重试会在调用方持有的信号上留下多个闭包；现在改为命名处理函数，计时器结束时先移除再 resolve。

流式读取的成本同样定成线性（commit id: da7e26）：此前的读取器把没凑齐的行或事件存进一个不断增长的字符串，每来一块就重搜整段——用 `+=` 拼出来的字符串在 V8 里一搜索就先整体拷贝，一条 16 MiB 的 SSE 数据行按 64 KiB 分块到达时要重扫约 256 次，`consumeSseStream` 阻塞事件循环 9.8 秒。现在只搜新增文本、行或事件结束时才整读一次积压串：Anthropic 的规范解析器抽成公共的 `SseDecoder`（`packages/ai/src/utils/sse.ts:14`），Anthropic、OpenAI Codex、Mistral、pi-messages 四个自带 SSE 解析的实现统一走它，各自保留中止与错误处理（`packages/ai/src/api/anthropic-messages.ts:631`、`openai-codex-responses.ts:835`）；mcp 的 `consumeSseStream` 同法改写并改用累计字节数计限，16 MiB 从 9.8 秒降到 89 毫秒；durable 与 env 的行读取器从 1.35 秒降到 72 毫秒；chord 同步、RPC JSONL、TUI 括号粘贴的结束标记（只搜新增文本加末尾 5 个字符，防标记跨块断开）、p2 终端帧同批改用同一做法。增量解析器另有一处边界（commit id: 32c7f6）：事件名的匹配不再命中更长标识符的前缀。

错误响应也进 onResponse（commit id: 8a57d4）：SDK 适配器收到 4xx/5xx 时把错误抛出，但带状态的响应本身此前到不了调用方的 onResponse 回调——只剩一条 `"429 ..."` 文本；OpenAI Codex SSE、Mistral、pi-messages 与 Bedrock 本来就上报。现在每次带 HTTP 状态的失败尝试在重试判定之前上报状态与响应头（契约写在 `packages/ai/src/utils/provider-retry.ts:13`），中止与无状态的失败（连接错误）不上报，Google 的错误没有头、报空对象加状态码；重试后的成功尝试照常上报，Anthropic 线程与 strict 工具的回退会先报被拒的 400 再报 200。

请求体积超限的判定不靠猜（2026-10-20，（commit id: 73f8de））：判断"请求是否超出厂商允许的体积"，以前靠 token 数启发式，但各家实际上限不一致，估不准；现在收到 HTTP 413 一律判请求体积超限，触发上下文压缩后重试——与其猜，不如等厂商明确告知超限再处理。

长连接也有自己的一条限额（commit id: bb1a2b）：Codex 后端的 Responses WebSocket 到 60 分钟就被服务端关闭（`websocket_connection_limit_reached`）。最坏的情形是复用一条已 55 分钟的缓存连接：思考摘要流式输出几分钟、套接字悄悄过了期限，服务端发错误时 `previous_response_id` 的续接已被清掉，此前的重试分类器也不匹配这条消息——回合直接失败。现在这条错误进了共享重试分类器（`packages/ai/src/utils/retry.ts` 的 `websocket.?connection.?limit.?reached`），外层重试开全新套接字、重发完整上下文；durable 与压缩走同一分类器，同样恢复。新请求也不再无限复用缓存连接，降低撞线的概率。

### 模型目录

**目录是生成物**：`models.generated.ts` 由脚本从各家上游拉数据生成，人不能手改，要改就改生成脚本。目录里带价格、上下文窗口、能力标记。生成数据的"截至时间"只从 manifest 一个来源读（commit id: c2a95128e，ERNDL-1730，`packages/ai/src/providers/model-data-generated-at.ts`）——生成时刻记在包自身的 manifest 里，运行时不再从别的文件拼。生成脚本还会清掉一类死条目（commit id: 55477557b）：手写的修正、排除与回退条目若指向的模型已从该提供方的上游清单消失（或该提供方跳过已弃用模型时条目标了 deprecated），生成时一并丢弃——它们匹配不到任何模型；上游响应录制回放后生成结果逐字节一致，已发布客户端不受影响。

**目录里的模型分三类**，`type` 字段决定它能用在哪种操作上：聊天模型（`type` 可省略）走流式对话；`type: "image"` 生成图片；`type: "classifier"` 是分类模型，接收结构化的 JSON 状态（可以附带图片），回答一个或多个类型化的问题，走 TypeSafe 的 System One、Cloudflare Workers AI、OpenAI Decisions 这类分类接口，不走聊天 API（`packages/ai/README.md:305`、`:893`）。图片按各家的线上形式发——TypeSafe 用带 opt-in 头的资产、Clef 用 data URL、OpenRouter 用状态里的 `image_url` 部分，由 `SystemOneCompat` 的 `imageInput` 与 `sendImageOptInHeader` 两个标志选择（`packages/ai/src/providers/compat-schema.ts:535-543`，（commit id: 7f225f））。

目录的更新覆盖这些内容。GPT-6.2 的两个新模型（commit id: e56d35、cead615b）：`gpt-6.2-astra` 与 `gpt-6.2-sol` 进 OpenAI、Azure OpenAI Responses 与 OpenAI Codex 三个提供方，定价按官方（每百万 token：Astra 输入 $8、输出 $40、缓存读 $0.4、缓存写 $10；Sol 输入 $2、输出 $10、缓存读 $0.1、缓存写 $2.5；Astra 在 272k 以上有长上下文档位），工具搜索、额外工具与会话中改思考档都受支持；这一代继续拒绝 reasoning effort 的 `none` 与 `minimal`——`off` 档对它们不可用，映射表里直接置 null（`packages/ai/catalog/families/openai.ts:99` 的名单、`:109` 的映射）。models.dev 还没收录的新模型先手工进目录（commit id: 0d1793）：Claude Fable 5.2（每百万 token 输入 $8、输出 $40，1M 上下文、128K 输出）在 `packages/ai/catalog/providers/anthropic.ts:20-35` 手写定义并注明发布日期与官方文档链接，生成脚本拉不到它；服务端安全分类器在输出前拒绝的请求，按 Fable 5.1 的先例由 Claude Opus 5 在服务端代答并按 Opus 5 计价（`:13` 的回退表）；per-message effort 与会话中系统消息规则的匹配正则一并放宽到 5.1/5.2 两代。持续跟进的新模型还有 GPT-6.1 Terra（commit id: 363ad7）、进 qwen 按量计费名单的 qwen4-max-preview（commit id: 1e34c3）；llama.cpp 的决策分类器也能收图（commit id: 5799e2）——图片随结构化状态一起发给本地分类模型。决策模型的家谱随后添了两家（commit id: 1a6fcaeb0、f6b8d974f）：Baseten 的 System One 协议端点在 `/v1/systemone`（`packages/ai/src/providers/baseten.ts:10-15`），OpenCode 的 Zen 与 Go 决策模型各按自己的路由接入；OpenRouter 还补了独立的图片生成 API（`POST /images`，与聊天通道分开，commit id: c80b089fb、9a8156376）。Cloudflare Workers AI 的分类器添了自家的 Clef 2（commit id: b5e9aa67f）：`@cf/cloudflare/clef-2` 进分类器清单，单请求最多收 32 张图——System One 的图片检查此前对每个 Clef 模型固定卡在 4 张，5 张以上本地直接判失败、而服务本可接受，图片上限随之改为按模型读取。

目录与协议参数另有五处判定更新。Anthropic 自家模型的思考关闭档不再靠手写名单（commit id: 433c1f）：`off` 是否受支持此前写在 `claude55ThinkingLevels()` 这类按提供方手维护的函数里，而 models.dev 的 Anthropic 条目早已用"没有 thinking 开关"记录了不支持——目录生成改为查 models.dev 条目（`packages/ai/catalog/families/anthropic.ts:114` 的判定：条目没有 toggle 型选项即不支持关闭），Opus 5.5、Sonnet 5.5、Fable 5.x 的 `off` 置 null，GitHub Copilot 这类从 Anthropic 条目取值的宿主一并修正；按模型默认档位的截断顺带补齐。Gemini 4 Hydrogen 与 Neon 支持 `xhigh` 思考档（commit id: 001fff）：budget 型模型没有更高的 budget 档，`xhigh` 就用 high 档的 budget（`packages/ai/src/api/google-shared.ts:113`）。GitHub Copilot 补 gpt-6-luna-decisions 决策模型并按账号过滤分类器（commit id: 90ef46）：Copilot 的 `/models` 目录把账号可用的分类器列进 `availableClassifierModelIds`（Business 席位不含 luna-decisions），凭证刷新时保存这份清单、此后只列清单内的分类器（`packages/ai/src/providers/github-copilot.ts:53`）；旧凭证没有清单，继续列全部，下次刷新再缩小范围。OpenRouter 有两条：上游自己的结束原因 `native_finish_reason` 记进用量、失败时附在错误消息后（commit id: ddf586，`packages/ai/src/utils/openrouter-finish-reason.ts:1`）；分类器结果带上游的 responseId 与申报成本（commit id: bff71c，`packages/ai/src/api/system-one-shared.ts:232`）。

Codex 路线的上下文窗口改用 `/backend-api/codex/models` 的实际返回值：Sol 500K、Astra 272K（`packages/ai/catalog/providers/openai-codex.ts:17-18`，注释注明这是 2026 年 11 月核对的默认值）。Codex 路线的一处缓存盲区也已修复（commit id: edfe6b）：GPT-6.2 把顶层的 `instructions` 字段排在对话之后，系统提示词几乎吃不到提示词缓存——每个新回合都让它失效；现在系统提示词作为第一条 `developer` 输入条目发送（与 Codex CLI 同一形态），不再发 `instructions` 字段（issue #12273）。

llama.cpp 的目录刷新此前只认 `/login` 存下的凭据（commit id: b010ca7f0）：`refreshModels` 钩子不读 `LLAMA_BASE_URL` 环境变量，而配置检查、`/llama` 命令都读——只用环境变量的安装里，启动时刷新直接返回，重启后模型清单恒为空，只有手动跑一次 `/llama` 才在内存里补上且重启即丢。现在刷新从 `LLAMA_BASE_URL` 拉目录，不再要求存储凭据，两条配置路径的行为一致。

模型目录多了两个通用的可选字段（commit id: 93b64ba7、1de78bdf0）：`rank`（数值越小越优先）与 `label`（列表里的短注记，如 "preset"、"hf cache"）。起因是 llama.cpp 路由从预设、models 目录、Hugging Face 缓存三个来源列模型，同一个模型文件出现多条记录，模糊匹配曾选中投机解码的 draft 模型——那是配合主模型用的小模型，选错就是拿错了货。现在 `/model` 列表按 rank 排序并显示 label，pi-tui 的模糊匹配把 rank 换算成匹配分数惩罚（每级 5 分，`packages/tui/src/fuzzy.ts:120-127`），近分并列时低 rank 者胜；`--model` 的模糊兜底解析先过滤到最低 rank 再应用别名规则（`packages/coding-agent/src/core/model-resolver.ts:294-298`），llama 扩展新增的分类模块把每条路由记录归类成预设、目录、缓存等并映射为 rank 与 label（`packages/coding-agent/src/extensions/llama/model-kind.ts:9-15`）。未设置字段的提供方行为不变。

Google AI Ultra 订阅接入有了自己的路（commit id: e456b5e5d）：新 provider `google-ai-ultra` 走 Google 的 Interactions API（`packages/ai/src/api/google-interactions.ts:111` 的 `createPerUserQuota` 端点），无状态调用——每次请求带 `store: false` 并把整段会话作为类型化的步骤序列发出，响应是 SSE 步骤事件流。该订阅没有模型列表接口，模型固定写死在目录里（gemini-4-hydrogen/neon/carbon、gemini-3.5-flash-lite，`packages/ai/catalog/providers/google-ai-ultra.ts:43-69`），用量含在订阅内。登录是 Google 桌面应用的 OAuth：刷新令牌绑定本机生成的密钥对，每次取令牌附带签名证明（DPoP，RFC 9449，`packages/ai/src/auth/oauth/google-ai-ultra.ts:1-5`），模型调用只用普通 Bearer；pi 内置经 Google 审批的官方 OAuth client。单请求上限放宽到 100 MB、3600 张图。

### 认证与凭据

**认证解析有优先级**：显式传入的 key 最优先，其次是存储的凭证，最后才是环境变量。存储的凭证"拥有"它的厂商：刷新失败不会悄悄退回环境变量里的旧 key——凭证归属的边界到此为止，不共享。对外部输入的防线也在加严（commit id: 89c921）：不可信 URL、终端文本与流式数据各自收紧了处理。

**登录不用开会话**：`pi auth login` / `pi auth logout`（commit id: 9b9cb3）从 shell 直接登录或登出 provider，与 `pi mcp login` 同一形态。默认走 provider 的浏览器方式；provider 另有方式（如设备码）时提示带 `--no-browser` 重跑；`--api-key` 改存 API key，与 `--no-browser` 互斥（`packages/coding-agent/src/cli/auth-login.ts:100-107`）。登录后拉取 provider 的模型目录；对 Radius 平台会顺手把全局 mcp.json 里的 Radius MCP 服务器指到这次登录。

**被替换的模型运行时，退出的刷新仍然等完**（commit id: 7c02f8a91）。会话每次被替换（`/new`、`/resume`、`/fork`、导入、RPC `new_session`）都会经工厂造一个新的 `ModelRuntime`，旧的那个还在后台跑自己的活——典型是启动目录刷新捎带的 OAuth 令牌刷新。此前退出清理只等当前会话的运行时写完凭证：旧运行时刷新拿到的令牌还没落盘进程就退了，`auth.json` 里留下已用掉的 refresh token，下一次请求以 `invalid_grant` 失败。现在 `ModelRuntime.dispose()`（新增）中止运行时自有的中止信号——`refresh()` 与 `getAuth()` 把它和调用方的信号合并使用，这是 pi-ai 刷新 OAuth 令牌仅有的两条路径——并等进行中的凭证写完；`AgentSessionRuntime.apply()` 淘汰被替换的运行时，退出时连同它们一起等待。给所有会话共用一个运行时的 SDK 用法不受影响，只有真正被替换的运行时会被淘汰。登录流程也补了可选的 `catchRedirect`（commit id: a777bd5ff）：流程声明它的 provider 接受哪类回调地址（精确、loopback、任意），应用可以代为截获浏览器回跳；Radius 的凭证与缓存的目录同时记下自己的网关，令牌不会发去别的网关。

### 思考等级

思考等级定了七档统一刻度（`off` 到 `max`），`thinkingLevelMap` 负责翻译成各家的真实参数，不支持的档位标 `null`。档位能否发送由目录的 `supportsReasoningEffort` 决定（`packages/ai/src/providers/compat-schema.ts:206`）：GitHub Copilot 目录此前硬编码它的 Gemini 与 Kimi 模型一律不支持，思考档位从未发出；现改由 models.dev 提供，gemini-4-carbon（low/medium/high）与 kimi-k3（low/high/max）都能按档思考、reasoning token 也能读回（commit id: 86918f）。

temperature（采样温度，控制输出随机程度的请求参数）是否发送，由目录 compat 判定，强制范围收在 Anthropic Messages 一条接入路（commit id: 699e93dfe）：把判定推广到全部聊天 API 适配器与网关的一轮改动（三档取值、按家族规则覆盖四条接入路）整体回退，机制退回推广前的形态。现在只有 anthropic-messages 检查布尔 `compat.supportsTemperature`（默认 true）：家族目录按名单自动填 false——Opus 4.7/4.8/5、Sonnet 5、Haiku 5.5（`packages/ai/catalog/families/anthropic.ts:67` 的 TEMPERATURE_UNSUPPORTED 名单、`:108-109` 的填入）；发送 temperature 另有两个前提——未开 extended thinking，模型 compat 未标 `supportsMidConvoEffort`（以 effort-only system 消息调整推理档的模型）（`packages/ai/src/api/anthropic-messages.ts:1403-1411`）。其余接入路不拦 temperature，openai-codex-responses 有值就发（`packages/ai/src/api/openai-codex-responses.ts:609-610`）。Anthropic 侧名单的理由仍然成立：这些型号拒绝非默认 temperature，且它与 extended thinking 冲突，发出去只会白挨一次拒绝。

llama.cpp 的思考分档也接上了统一刻度（commit id: 266d816b6、6e65e748c）：此前 pi 把每个思考模板当开/关两档处理，`medium` 只发 `chat_template_kwargs: { enable_thinking: true }`——模板自己读 `reasoning_effort` 时就按它的默认档运行，Qwen3.8 的模板默认档是 `xhigh`，pi 指定 medium 实际一直在按 xhigh 推理。现在 provider 从服务器的 `/props` 读 `chat_template_caps.reasoning_effort_levels`（`packages/coding-agent/src/extensions/llama/provider.ts:188`）：模板能渲染哪几档，`thinkingLevelMap` 就精确映射哪几档、没有的档置 null；compat 换成 `thinkingFormat: "chat-template"` 加一份 kwargs 模板（`EFFORT_KWARGS`，`:174`）——`enable_thinking` 显式发送，档位因此在服务器或预设把 reasoning 配成 off 时也能打开思考，llama.cpp 的顶层 `reasoning_effort` 参数只能关不能开。只读 `enable_thinking` 的模板仍走开/关两档的 qwen 路径；旧服务器不报告 effort levels，同样走这条。配套修复了一处目录覆盖：刷新此前只对已加载的模型拉 `/props`，睡眠与未加载的模型被建成 `reasoning: false` 并盖掉目录里已存的好条目——切走再切回来，`/thinking` 没有档位可选；现在存储的目录条目保留思考字段（`storedThinking`，`packages/coding-agent/src/extensions/llama/provider.ts:210`），模型没加载时沿用上一次读到的形状。

### 约束采样（strict 工具）

**约束采样**（constrained sampling，让服务商在生成时就强制参数符合 schema）分两级：`strict: 'prefer'` 支持就用、不支持退回普通调用；`'require'` 不支持就报错。后者把"参数格式错误"从运行时问题变成了配置问题。

strict 的适用面按厂商的真实约束收紧（commit id: 406e71）：OpenAI strict 模式拒绝没有 type 的 schema 节点（如 `items: {}`、裸 `const`），带这类节点的工具按 `strict: "prefer"` 回退为非 strict、按 `require` 档就地报错，仅枚举节点保持 strict。strict 也不是越多越好（commit id: 2c2a77）：Mistral Large 4 带着严格 schema 的工具时，工具调用前会沉默数分钟；strict 关掉则几秒就回。Mistral 的 compat 标志因此加了 `supportsStrictMode`（默认 false），工具按非 strict 发送——与 Anthropic、Bedrock、OpenAI Responses 适配器同一形态。GitHub Copilot 两条线路也送 strict 工具（commit id: c815a3、e5c01ca6）：Copilot 上的 Claude 与 Responses 工具都按 strict 声明发送。

strict 的拒绝按会话计量（commit id: 45344b）：Anthropic 与 Bedrock 对超出 strict 工具上限的请求（观察到的限制是 20 个 strict 工具、全部 strict 工具合计 16 个可选或联合类型参数）以 400 拒绝，此前的会话每一轮都把 `strict: "prefer"` 的工具再按 strict 发一次、每轮白付一次被拒请求；现在同一 `sessionId` 被拒过一次，后续请求就把这些工具按非 strict 直接发送，直到 `cleanupSessionResources` 清理（`packages/ai/src/api/strict-tool-limits.ts:20-24` 的判定与注释、`:25` 的会话数上限 1 万、`anthropic-messages.ts:892` 流开始时先查、`:934` 被拒时记）——工具集合很少在回合间变化，再试 strict 只会重复被拒；而中途改回 strict 会改写工具定义，提示词缓存跟着作废。Anthropic 侧另有一处丢失也已补上（commit id: aa47ce）：非 strict 路径重建 `input_schema` 时只保留 type、properties、required 与 $defs，根部的 `additionalProperties: false` 被丢掉——Claude 从此不知道多余参数该被拒绝；现在按原值带上（`packages/ai/src/api/anthropic-messages.ts:1918`）。

### 工具参数的转换与校验

**工具参数到了本地先转换再校验，校验引擎是 pi-schema**：模型给出的参数常常"长得像"但类型不对——把 `"3.5"` 当数字发来、给可选属性传 `null`。pi-ai 对每个工具的 schema 只编译一次、按 schema 对象缓存，编译时打开 coercion（强制转换：先把这类值转成 schema 想要的类型，再做检查），悬空的 `$ref` 只拒绝那一处、不让整个工具失效（`packages/ai/src/utils/validation.ts:15`）。转换只拷贝有变动的路径、从不改写输入，规则按三段走：丢掉可选属性上的 `null`，再套移植自 TypeBox `Value.Convert` 的规则，最后按 `type` 做原始转换（`packages/schema/src/coerce.ts:1-3`）。`Tool.parameters` 因此接受任何 JSON Schema 对象——pi-schema 的构建器、TypeBox 写的 schema、MCP 服务器给的纯 JSON Schema 都行（`packages/ai/src/types.ts:768-771`），MCP 工具从此也享受同样的转换，此前只有 TypeBox 构建的 schema 才有。代价是 TypeBox 特有的 `Type.Refine`、Codec、注册格式与按正则匹配属性名不再作用于工具参数（`packages/coding-agent/docs/extensions.md:172` 起列了清单）。类型层另有一手：pi-schema 的 `Static` 读 TypeBox 1.x 附在 schema 对象上的 `'~kind'`、`'~optional'` 等记号反推静态类型，全程不 import TypeBox（`packages/schema/src/typebox-static.ts:1-2`），所以内置工具继续用 TypeBox 写 schema 也拿得到参数类型（`packages/coding-agent/src/core/tools/bash.ts:5`），常见 kind 之外的 Enum、Tuple、Intersect 推成 `unknown`。

### 请求头与客户端身份

**请求头合并有一条固定的顺序链**：provider 认证头 → 模型元数据头 → 调用方显式头 → `transformHeaders` 回调最后说了算。客户端身份（`ClientIdentity`）是这条链最底下的默认值，上面任何一层配置的头都能覆盖它：`userAgent` 三选一——`detailed`（默认，发 `pi/<版本> (<平台>; <运行时>; <架构>)`）、`short`（只发 `pi`）、自定义字符串；`attribution`（归属，告诉厂商是哪个应用在调用）按厂商映射成各家的头——OpenRouter 收 `HTTP-Referer`、`X-OpenRouter-Title`、`X-OpenRouter-Categories`，NVIDIA NIM 收 `X-BILLING-INVOKE-ORIGIN`，OpenCode 收 `x-opencode-client`。pi-ai 自身默认不发归属头；pi-agent-core 和 durable（`HarnessOptions.identity`）默认发 pi 自己的 `PI_ATTRIBUTION`（`packages/ai/src/utils/identity.ts:24`），传 `attribution: null` 关掉；GitHub Copilot、Anthropic OAuth 这类自带固定客户端身份的厂商不受影响（`packages/ai/README.md:445-454`）。调试还有个 `onPayload` 回调，能看到发给厂商的原始载荷。

Anthropic OAuth（Claude 订阅登录）通道还带着一层客户端模仿：工具按 Claude Code 2.x 的规范大小写发送——`read` 发成 `Read`、`bash` 发成 `Bash`，17 个内置工具名一张对照表（`packages/ai/src/api/anthropic-messages.ts:116` 的 claudeCodeTools），user-agent 发 `claude-cli/2.1.322`（`:111`）。模型看到这些名字，工具调用里也用它们；回读时按大小写不敏感映射回 pi 声明的名字（`:139-148` 的 toClaudeCodeName 与 fromClaudeCodeName）。模仿的代价落在按名单精确比较工具名的宿主身上：p4 的 subagent 工具 allowlist 写 `Read`、实际声明 `read`，对得上才算数——关不掉的改名让 p4 的 subagent 一个工具都拿不到。新增 `claudeCodeToolNames` 设置（默认 true、行为不变，`packages/ai/src/api/anthropic-messages.ts:775` 的判定），p4 创建自己的 Anthropic provider 时关掉它（commit id: 4377bdf8c）。

### 回退、虚拟模型与测试

模型回退不再无声（commit id: c8c456）：恢复或分叉的会话，其模型已下架或登录失效时，`createAgentSession()` 会回退到另一个模型并生成一条说明消息——此前只有交互启动显示它：`/resume` 与 `/fork` 重算了消息但无人读、pi 换了模型不打招呼；打印、JSON 与 RPC 模式根本没有传递。现在每种模式都报告这次回退。

虚拟模型（实验性）把"选哪个模型"也变成了扩展点：扩展用 `pi.registerVirtualModel()` 注册一个目录条目，它自己不连任何服务商，每个请求来时才挑一个物理模型和思考档位。"计划用强模型、实现用便宜模型""上下文变大就换大窗口"这类路由策略，由此是几十行扩展代码的事。上下文限制、压缩预留、图片尺寸都按实际路由到的物理模型计算——虚拟名字背后实际执行的是谁，账就算在谁头上。

测试不花真钱：faux provider 是一个内存里的假厂商，可以编排"先思考、再调工具、再回答"的脚本化响应，整条 agent 链路的测试不碰真实 API。

## 上下文管理

模型的上下文窗口有限，长会话却要一直继续——这一章讲 pi 怎么解决这个矛盾。手段有三层：装不下时压缩（保留摘要、丢弃细节）；每轮请求怎么构造（系统提示词与消息注入）；以及怎么让请求前缀保持稳定，好让厂商的提示词缓存持续命中。

### 压缩

模型的上下文窗口有上限（一次能"看"多少内容，按 token 计，token 是模型处理文字的基本单位），会话太长就装不下。压缩是标准解法：让模型把较早的消息总结成一段摘要，保留较新的原文。pi 有两层实现，先看产品层（`pi` 命令里的完整流程）：

```mermaid
flowchart TD
    TALK["会话继续，上下文变长"] --> CHK{"触发检查"}
    CHK -->|"已溢出（装不下了）"| OV["恢复并重试：<br/>先把失败消息与配对的工具结果成对省略<br/>（追加一条上下文编辑条目，历史不删）<br/>再压缩腾出空间"]
    CHK -->|"接近上限"| PRE["提前压缩：模型总结旧消息成摘要<br/>较新原文保留"]
    OV --> SUM["生成摘要，替换进上下文"]
    PRE --> SUM
    SUM --> KEEP["完整历史留在会话文件里<br/>摘要只是可丢弃的加速结构"]
    USER["用户手动 /compact<br/>可附一句自定义指令"] --> SUM
```

手动 `/compact` 可以附一句自定义指令指定摘要侧重点；拆分回合时给前半段单独生成的前缀摘要也用同一句指令（`packages/coding-agent/src/core/compaction/compaction.ts:1078-1080`）。自动模式默认开，两种触发——上下文溢出时（恢复并重试）和接近上限时（提前压缩）。溢出恢复有一条配对规则：失败的那条助手消息和回答它工具调用的工具结果要一起从模型上下文里省略。为什么必须成对？厂商要求对话里的工具调用和工具结果一一对应，只省略助手消息、留下没有配对的工具结果，厂商会拒绝之后的每一个请求（`packages/coding-agent/src/core/agent-session.ts:1239-1272`）。配对关系在投影出的上下文里查找，当前运行和恢复后的会话走同一段逻辑。省略一个条目时，历史里追加一条"上下文编辑"条目（`appendContextEdit(entryId, null)`），条目仍然完整。哪些服务端拒绝要按"上下文溢出"对待也持续在补（commit id: e2e8a4）：OpenCode 的 Go 路由对超过 48 MiB 的请求体以 HTTP 400 拒绝（错误消息是 `decoded body exceeds 50331648 bytes`），`packages/ai/src/utils/overflow.ts` 的溢出判定把这种形状识别出来——装不下的请求走既有的恢复路径（配对省略再压缩），被当成普通 400 就只会一次次重发同样装不下的请求。

`/tree` 回到历史节点时配套的摘要范围也修准了（commit id: 12a7ca）：对选中的用户消息执行 Summarize 时，需要摘要的条目此前收集到"所选消息"为止，而新的叶子落在它的父节点——被选中的消息刚离开上下文、却没有进任何摘要；现在收集范围跟随新的叶子位置。

运行时层（durable）的触发路径是四条——手动、后台、阻塞、溢出；多个压缩请求并发时用 stale 规则裁决，过期的摘要请求直接作废；`beforeCompact` 钩子让扩展在压缩前介入；阻塞压缩失败判运行失败，不悄悄吞掉。压缩配置可以按模型覆盖（`compaction.modelOverrides`）——大上下文模型和小模型各用各的阈值与范围；还能按会话给（commit id: 922c3f）：`configure({ compaction })` 把设置存进 pi.agent，字段按层解析——会话的模型覆盖、harness 的模型覆盖、会话自身字段、harness 全局策略，模型级压过通用级、会话压过 harness（`packages/durable/src/harness/compaction.ts:269-288`）。一个例外值得注意：会话自己的 `enabled: false` 也压过 harness 的模型覆盖——关压缩不依赖模型。

压缩有一条明确的立场：**摘要有损，历史无损**。摘要是可以丢弃的加速结构，完整历史永远在会话文件里，随时回看；切分支时被放弃的路径生成 `branch_summary` 条目留档。2026-10-18 起，压缩期间的等待本身也是持久过程——generation 重试轮询与压缩重试都走持久睡眠（见"持久化与恢复"），进程死了醒来接着等。

### 构造：系统提示词与消息注入

发给模型的每一轮请求都由三部分拼成：系统提示词（开头的固定指令，告诉模型"你是谁、能用什么工具"）、历史消息、本轮输入。pi 对其中最容易变的部分——系统提示词——有一套独特的存法。

**可重放的补丁序列。** 会话第一条 system 消息带完整提示词和工具清单，之后的变更——换了模型、加载了技能、增删了工具——都以 system 消息的形式追加，每条只记差异（`sections` 按名字替换小节，`toolsAdded`/`toolsRemoved` 记增删）。要得到任意时刻的有效提示词，按顺序重放即可，不需要单独存"当前状态"：

```mermaid
flowchart LR
    S0["第 1 条 system<br/>完整提示词 + 工具清单"] --> S1["+ system 补丁<br/>toolsAdded: mcp_search"]
    S1 --> S2["+ system 补丁<br/>section 替换：技能指引"]
    S2 --> CUR["有效状态 = 从头重放全部补丁<br/>（分支切换时重放本分支全部 system 消息）"]
```

状态即历史，可审计、可回溯，天然适合追加式存储。恢复会话或用 `/tree` 切到别的分支时，当前工具清单就是把这条分支上全部 system 消息（含压缩之前的，压缩快照本来就由它们推导）重放一遍得到的。分支从没增删过的扩展工具，视为分支记录工具清单之后才注册的，按新注册工具的规则激活（声明 `defaultActive: false` 的除外）；分支删过的工具保持停用；清单里有但还没注册的工具（比如 MCP 服务器还在连接）等它注册时再激活（`packages/coding-agent/src/core/agent-session.ts:1830-1860`）。

配套一条权威性规则：发给模型的请求上下文，以会话状态的投影（projection，从会话事件推导出的当前状态视图）为唯一来源。请求内容可能来自对话历史、系统提示词、工具结果、中途插话，各处自己拼就会出现"各说各话"，pi 让它只有一个出处。同时上下文编辑只允许追加——不能改写或删除已经发出去的内容，保证"发给模型的东西"和"会话记录"永远对得上。

投影之后组装成各厂商的消息序列，system 更新的注入位置有一条规则：会话中途的 system 更新要越过转换不出任何内容块的 assistant 消息再落位。若不越过——那条消息转换不出任何块时（空文本，或另一个模型的纯推理回复）——更新被挤到 user 消息前面，角色交替被破坏，Anthropic 直接以 400 拒绝请求（commit id: 3bc6ee）。

往消息流里插东西有三条路：应用自定义的消息类型经 `convertToLlm` 转换边界决定进不进模型上下文；扩展注入的消息以 `custom_message` 条目进上下文（扩展私有状态用 `custom` 条目，不进）；用户在 agent 处理任务时插话分两条队列——steering 消息当前工具批次执行完毕就注入（拍肩膀改方向），follow-up 消息等全部处理完才注入（排队需求）。文件层面，AGENTS.md 从全局、父目录、当前目录逐级拼接，系统提示词可以用 `.pi/SYSTEM.md` 整体替换、`APPEND_SYSTEM.md` 追加。系统提示词里还有一节自我介绍（commit id: 9a71cb569）：`<model>You are powered by the model <名字> (id: <id>, provider: <提供方>).</model>`，位于 `<cwd>` 节之前、自定义提示词时也加（`packages/coding-agent/src/core/system-prompt.ts:140-143` 的 renderModel）——这一节按下一次请求实际发往的模型填充，模型在会话中途切换后它知道自己是谁、行为与自我介绍不再分叉；`setModel`/`cycleModel` 只发这一节的补丁，缓存的提示词头保持不动。

### 缓存利用

提示词缓存（prompt cache）是厂商按请求前缀复用计算结果来降价提速的机制：两次请求的开头部分一模一样，第二次就不用重新计算这部分，又快又便宜。反过来，只要请求开头有一处不同（哪怕一个字段顺序），缓存就作废，这部分要重新计算、按正常价格计费。pi 的处理原则：**凡是会破坏请求前缀稳定性的因素，都固定下来**，落在五个动作上。

**会话 ID 保持稳定**，支持的厂商可以做缓存亲和（同一会话的路由到同一缓存），token 花费显著下降；`Usage` 把 cacheRead/cacheWrite 分开统计，页脚常驻显示缓存命中率。

**会话中途的工具变更按厂商能力走三条路**，目标都是顶层工具清单不动（`packages/ai/README.md`、`packages/ai/src/utils/transcript.ts`）。Anthropic 走 inline tools beta：新增工具按值定义在 `tool_addition` 块里，删除是 `tool_removal` 引用，顶层清单只放初始工具加一个固定的延迟占位。OpenAI Responses 上支持 `additional_tools` 的模型（像 Codex 那样）把每个工具都声明在 `additional_tools` 条目里：初始工具放在输入开头的一条里，之后的新增和重定义挂在各自的消息上，没有顶层工具清单；后面的条目可以替换前面条目里的同名定义，但不能替换顶层工具、也不能删工具——于是删除以一段文字公告，之后的更新重述哪些工具仍不可用，调用已删工具在执行时失败（commit id: caa696）。只支持 tool search 的 Responses 模型和支持中途加工具的 Kimi 模型，把新工具锚定在它们出现的那条消息上；一次删除或重声明把到那一刻的工具状态上移进顶层清单一次，后续加载仍锚定在原处，而不是第一次删除之后每次加载都重发当前清单。其余模型一律在顶层发当前清单。这是 codex `incremental_tools` 的客户端镜像：服务端把工具定义放进历史、只发增量，客户端就得知道怎么把增删表达成不打碎前缀的形式。

**Codex 路线上调整思考等级也保留前缀缓存**（PR 10930、（commit id: fcc337））：思考等级变化此前改请求里的 `reasoning.effort`，请求前缀随之作废；现在在支持 `supportsMidConvoEffort` 的模型上，把等级作为 `configuration_update` 输入项嵌进对话，请求里的 `effort` 固定为 `medium`（`packages/ai/src/api/openai-codex-responses.ts:65`、`:548`、`:635`），每条历史助手消息记录自己的 `providerThinkingLevel`，转换时在该消息前插入对应等级（`packages/ai/src/api/openai-responses-shared.ts:262`）；关闭思考发送 `effort: "none"`，切到关闭也保留缓存。这个输入项的位置（工具结果之后）来自实测而非文档，`openai-responses-shared.ts:137` 的注释记录了验证过程；代价是模型若忽略这些输入项，实际等级与用户设定不符。

**Anthropic 的 message threads beta**（服务端替你存着对话、请求只发增量）在会话 ID 已设置且缓存开启时启用：pi 仍构建完整请求、与上一次比对，只有更早部分没变才只发新增部分（`packages/ai/src/api/anthropic-messages.ts:896`，beta 标记 `:1403`）；默认只对 api.anthropic.com 的 anthropic 提供方开启——会把未知字段丢掉的网关弄丢对话，`compat.supportsMessageThreads` 可覆盖；服务端拒绝续传时换一个新线程重发全量，其他错误对整个会话关掉 threads；`StreamOptions.disableContinuation` 显式关闭，缓存 warmer 就用它（commit id: a758f3）。

**会话树本身缓存友好**：按 `id/parentId` 从当前叶子到根重放，同一路径的请求前缀天然一致。**自家内存也做缓存**：durable 的 `runtime.context()` 把每个会话最近读取的范围和派生视图驻留内存，后续读取只扫描新提交的条目，不为每次模型请求重读整份转录；闲会话按 `contextRetentionMs`（默认十分钟）释放。

**缓存冷却之前主动保活**，且已是默认行为（commit id: c9552c、7bcc15）：coding-agent 的 cache warmer（后台重放小请求，防止服务端前缀缓存过冷却）的数字与判定在 pi-ai 的公共模块 `packages/ai/src/cache-warming.ts`——刷新时机取 TTL 的 90% 再留 10 秒余量、TTL 按 `cacheRetention` 档位查模型的 `promptCache` 表、预期节省按"续用概率 × 未命中成本 − 保活成本"算、达到 $0.05 才值得预热（`evaluateCacheWarming`，`packages/ai/src/cache-warming.ts:83-107`），保活请求固定 maxTokens 1 且不做重试；coding-agent 只剩调度，行为逐行等价。`cacheWarming` 的默认值是 `idle`（由 `streaming` 改来，`packages/coding-agent/src/core/settings-defaults.ts:61`），空闲期间保活最长 30 分钟；保活请求仍然只在预期划算时才发出。

保活的运行时随后在一套 dedicated 机制上重整（commit id: afdb967e2 起，ERNDL-1852）。durable 先补了地基：`onRunEnd` 成为每个运行的结束钩子——结束那次提交（移走 `pi.live.run` 而不交接）记下一份 RunEnd（answered 带答案或终止原因，unanswered 带 runFailure 的原因，首末条目与结束世代），发布之后一个微任务、先于宿主观察者与任何等待，调用会话选中的各扩展的 onRunEnd——不等待、抛错上报、什么都不存：发布结束的进程调用它们，否则没人调用（spec 8.8）。实现随后修出三条（commit id: 1038a449d、3694e68db）：交付期间 registry 抛错只算一条 host_error 报告、一次调用都不发；钩子各自先全部解析完再调用任何一个；为 afterRun 任务扣住的运行把摘要保存在 `pi.live.run.afterRun.summary`，判定答案只在一处做、摘要优先。保活插件搬上这个钩子（commit id: ef66416f7、933a44998）：运行结束的判定从"跟着 pi.live 轮询看"改为在 onRunEnd 就地结算——结束后不再排新的刷新，刷新与结束不再隔着最多半小时的唤醒窗口。每个保活运行随后跟随自己会话的 pi.live 文档（commit id: 891f6c522）：subagent 的会话在它的运行结束时立即停保活——此前后台 worker 为一个没人应答的 subagent 白留半小时定时器；顶层会话转入 idle、以请求后半小时为限。边缘各补一条（commit id: de8a6b044、339cb8475、d8a06eec4）：刷新只在条目安全期限内发出、进行中的刷新到点中止、刷新失败即结束不重试（条目可能已过期，过期后再发就是全价付费的重放）；与压缩互斥——压缩进行时保活停用，`beforeCompact` 先结束保活运行再发摘要请求；排队接棒的运行同提交开始时结束前一个；钩子调用结束后不再持有 HookApi。

**回放的工具调用要带上服务商自己写的 `status`。** OpenAI 返回的 function 与 custom tool call 都带 `status: "completed"`，pi 回放时不带；走 Codex WebSocket 时 OpenAI 从自己存的那份响应继续生成，后续推理是在带状态的调用之后产生的。连接一过期（空闲五分钟或重启）pi 就整份重发历史，调用对不上，GPT-6.2 会把其后紧跟的推理当作 `prefix_mismatch` 丢掉（commit id: 69a699）。现在回放的 `function_call` 与 `custom_tool_call` 条目都带 `status`（`packages/ai/src/api/openai-responses-shared.ts`）；实测 Codex 不再丢推理，OpenAI、Azure 与 GitHub Copilot 接受该字段、提示词缓存命中也没有损失。这条修复说明一件事：缓存前缀的逐字节一致不只取决于自己写的字段，服务商回写进历史的字段也属于前缀的一部分。

**durable 的系统提示词与工具表改发最小补丁**（commit id: fb20656a、3f5b89d94）。durable harness 此前要求 system 消息里的提示词节与工具声明严格按扩展声明顺序出现——扩展加载顺序变化、节删除后又重新出现，都会触发整段重发，提示词缓存随之失效。现在每次请求前先规划一次（`packages/durable/src/harness/prompt.ts:70` 的 `planSystemEntry`）：把回放出的现有节与期望值对比，无论顺序如何都产出最小补丁，`pi.system` 条目只带变化的节；工具变化沿用既有的按声明增删改（`prompt.ts:88-89`）。压缩后的基线恢复原始顺序，乱序期间保持最小改动、顺序由基线归还。

## 持久化与恢复

现在展开主轴。pi 的 durable 里，会话（conversation）是可以 fork 的对话范围；条目（entry）是不可变的记录；任务（task）是附着在会话上的持久状态机，比如"这个子任务进行到哪一步了"；文档（document）是可变的 JSON 状态。

系统的第一规则：**Session 的每次提交，原子地写入不可变的条目、完整的任务记录和被跟踪的文档；只有已提交的状态对外可见**。规范性设计文档在 `docs/pico-v5.md`。这句话展开是一组硬性约束：提交要么全可见要么全不可见；外部副作用（发请求、执行命令）不放进提交事务；条目和 ID 一旦提交就不可变、不复用；共享的可变状态更新必须包在事务回调里（`view.change(ctx, (draft) => {...})`），多进程多视图之间不会看到"改了一半"的中间状态。

一次提交从发生到被各方看见，走的是同一条固定路径：

```mermaid
sequenceDiagram
    participant CODE as 任务代码
    participant SESS as Session
    participant STORE as Storage（SQLite/JSONL/…）
    participant OBS as 观察者（文档监视/任务图/遥测/宿主订阅）

    CODE->>SESS: 提交（写条目 + 更新任务 + 改文档，一个事务）
    SESS->>STORE: 批次写入
    STORE->>STORE: 持久化落定
    STORE->>STORE: 调 receive(index, seq)，逐批恰好一次
    STORE-->>OBS: 遥测、观察者派发、宿主 observeCommits（晚一个微任务）
    Note over OBS: 发布赶在提交触发的等待与中止之前<br/>被拒绝的提交在会话判死之前也先发布
    SESS-->>CODE: 提交完成，状态可见
```

其中最严格的一条：**提交后如果存储写入失败，这个 Session 直接判死**——不再发布任何内容，必须重新打开。多数系统遇到这种情况会选择重试或降级，pi 选择让会话显式失败，理由是"存了一半"的状态才是真正的灾难源：你不知道哪些数据可信。配套规则是存储错误一律判会话失败、Harness 不做重试；听者和上报回调的错误就地拦下、单独报告，不波及会话本身——底层存不下数据，上层就该立刻知道。发布路径也考虑到了观测自身的故障：抛错的遥测适配器记为 `host_error` 而不是让提交失败——观测通道自己坏了，不该连累业务提交（commit id: 8b0cae）。

### 会话的两种持久形态

产品层的会话是一棵存在 JSONL（JSON Lines，一行一条 JSON）里的树：每条记录有 `id` 和 `parentId`，条目类型分工明确——`message` 对话、`compaction` 压缩、`branch_summary` 分支摘要、`custom`/`custom_message` 扩展状态与注入消息、`label` 书签。重建上下文时从当前叶子往回走到根，取这条路径上的条目再应用最新压缩记录，旧版本自动迁移。`/tree` 命令打开会话树，从任何历史节点继续，等于 git 的"回到某个 commit 另开分支"，但全程在同一个文件里，历史不丢。分支、回溯、书签全部是纯数据操作——比"每次快照整个会话"和"只存线性日志"都干净。会话存到哪个目录也由明确的记录决定（commit id: 9063e9）：pi 此前不记"用户是否选了自定义会话目录"，只从路径猜——在 A 项目目录下保存的会话从 B 目录恢复时，存储文件夹还是 A 的默认名，pi 误判成自定义目录，`/new`、`/fork`、`/clone` 会把新会话存进旧项目的文件夹、`/resume` 的列表也只列旧文件夹；现在自定义目录作为会话管理器的一部分保存，判定不再依赖路径推断。

流式响应也能存：pi-ai 的消息帧编码器（`AssistantMessageFrameEncoder`）把一条流式响应压缩成可持久化的帧序列，配套一个纯函数 reducer 能从帧重建完整消息。流式过程中断后恢复，靠的就是它。流式内容写入存储的节奏也可以调（commit id: 6c2fd7）：提交可以标记为延迟持久（`{ persistence: { kind: "deferred", withinMs? } }`，`packages/durable/src/types.ts:1071`）。满足条件的提交（写的是已存在的会话文档、历史取最新、分支取初始）先在内存里生效、监视方立刻看得见，写入存储的动作推迟到下一次读写该文档、文档离开内存、会话关闭，或至多 `withinMs`——默认 `settings.progress.persistWithinMs`，1000 毫秒（`packages/durable/src/harness/agent.ts:37`）。

`subscribeCommits()` 的订阅方只在真正存储之后才见到这些提交，见到的就是存储的那一份；内存侧的观察者看到的仍是即时发布。这是一处拿崩溃窗口换吞吐的交易：32 路流的 SQLite 压测里，存储事务从每秒 562 次降到 99 次，磁盘写入从 14.3 MB/s 降到 4.9 MB/s，单核 CPU 占用从 29% 降到 22%；代价是崩溃最多丢约 1 秒已流出的内容。生成阶段的部分节流与工具输出节流都用了它。

### 存在哪：一排可替换的后端

durable 的后端有一排，都实现同一个 `Storage` 接口（`packages/durable/README.md:763-767`）：

| 后端 | 适合什么场景 |
|---|---|
| 内存 | 什么都不持久化，测试用 |
| SQLite | 默认的长期运行的选择：版本化迁移、基准测试，表可加前缀做命名空间化让多实例共用一个文件；WAL 模式（一种让读写并发更好的 SQLite 配置）配 `synchronous = NORMAL`，提交能承受进程崩溃，但断电或宿主机故障可能丢最新一处 |
| JSONL | 按行追加，适合小规模、可整目录拷贝的部署；整份历史同时留在内存里，长时间运行的 agent 该用 SQLite |
| IndexedDB | 浏览器专用，`IndexedDbStorage.open(name)` 把全部数据放进一个 IndexedDB 数据库，同一时刻只能有一个持有者，README 要求在它的整个生命周期内持有一把 Web Lock，而不是在多个标签页或 worker 里竞争打开，需要长期保留时调 `navigator.storage.persist()` |
| Cloudflare Durable Object | 提交就是它的存储事务，支持边缘部署 |
| StoreStorage（实验） | 构建在下一代 Chord（v2）store 之上（导出名 `@earendil-works/pi-durable/storage/store`，源码在 `packages/durable/src/storage/store/`，导出声明见 `packages/durable/package.json:87-89`），过的是同一套一致性测试套件（`npm run test:store`），是 Chord v2 与 durable 一致的产物，见"特色模块"的 chord 一节 |

JSONL 的回收机制有个关键设计：清理不再需要的任务文档、只留当前版本 base 时，不是想删就删，而是以**已提交的标记**授权——只有提交确认过的记录才能清理，清理前先刷主文件保证标记不丢；刷写失败就跳过回收，但绝不让已发布的提交失败。破坏性操作的授权始终落在事务边界上。回收的前提是"只有一个写者"，JSONL 也因此给了只读的打开方式（commit id: f5f4a7）：`JsonlStorage.open()` 与 `openNodeJsonlStorage()` 接受 `{ readOnly: true }`，给"另一个进程正在写、这边只想看"的观察者用。可写打开的恢复会截掉撕裂的行与未确认的 sidecar 尾巴、回收 sidecar——对一个正在追加的写者来说，这会把刚写进去的数据切掉；只读打开什么都不写、不建目录，这些记录只在内存里跳过，`commit()` 以 `JsonlStorageReadOnlyError` 拒绝（`packages/durable/src/storage/jsonl/storage.ts:91` 的选项、`:102` 的错误类型、`:334` 的拒绝点）。恢复中判为损坏、而 `main.jsonl` 尺寸又变了的情况改判为与写者竞争，重试几次；尺寸没变才是真损坏。

SQLite 驱动住在 chord 里（`@earendil-works/chord/sqlite`），目前只有驱动，没有复制（把一份数据库的变更连续送到另一处副本）。复制试过两条路，HEAD 都不含。一条是按 SQLite 页复制：独占操作 `NodeSqliteDatabase.exclusive()`、复制连接包装器、WAL 读取器、页校验和、段容器（commit id: 48c8f3、4759f09），（commit id: 89e309） 整体移除，说明里给的理由是会话同步要复制的是 pi-durable 的提交而不是 SQLite 页，这些部件没有使用者。另一条是按提交日志复制存储（4c25119，给各后端加导出接口、`sync/` 下放日志与复制存储），同日回退（cae9fd2）。主轴说进程随时会死，存储在别处有副本是顺着这条路往下走的方向；按 89e3095 的说明，方向已从页级改成提交级，但 HEAD 里还没有可用的实现。

所有后端必须过同一套**一致性测试套件**（随 `/testing` 导出）：外部实现执行一遍就知道行为对不对，不用自己重新发明检查清单，也不用逐条读文档猜语义。文档存储是版本化的——原子基础版本（base）加 delta 增量，可历史读取、可回收、可索引查询。`checkpointWhen` 谓词是文档定义的必填项（2026-10-19 起，（commit id: 5c1736））：每个文档必须显式声明"什么时候可以打快照"，没有隐式默认——压实策略错了的代价是性能或正确性，这种决策不该由默认值替作者做主。

接口契约本身也在收紧（commit id: 92ab53），形状已换成多批版本（commit id: e5c618）：`Storage.commit` 的签名是 `commit(batches, receive, context)`（`packages/durable/src/types.ts:1341-1347`）——一次调用可以带多个批次；在全部批次都持久之后、下一次提交开始之前，存储对每个持久了的批次按序同步调用一次 `receive(index, seq)` 作为持久化回执，类型注释写明"回执不是发布，Session 之后再发布"。调用成功时返回持久批次数与拒绝原因（如有）；连接丢失这类"结果未知"的情况以拒绝收尾，此前已发出的 `receive` 调用仍然算数（IndexedDB 实现在 `storage/indexeddb.ts:420`、`:441`）。内存视图的采用由存储落定精确驱动：内存里看得见的状态，一定是存储已经承认的状态。

多批签名是为了 group commit（成组提交）：此前每个提交的回调、结算、存储往返都串行持在变更锁上，一次工具调用要做 12 次存储往返时，吞吐被往返延迟固定（4 毫秒往返约 27 runs/s）。现在一个存储调用还没返回时，新到的提交攒成一批一起发出，每个提交仍有独立的序号、按到达行序发布；发布严格按行序走，任务运行到碰到"还有未发布写者"的键才让出（`packages/durable/src/session/writer.ts:97-120`、`:71-81`）。调度器的决策区跟着改了规矩：读到未发布写者的键，就等发布完重跑；只有"干净读"（没碰任何未发布键）的决策才落库生效（`packages/durable/src/harness/scheduler.ts:280-282`）——决策不能建立在别的进程还没看见的状态上。

作者报告在 128 会话、4 毫秒往返的压测里吞吐从约 5 升到约 440 runs/s（`packages/durable/docs/group-commit.md`，数字未独立复测）。成组提交在另外两层也有对应实现。chord store 的事务层把排在运行中提交步骤后面的提交并进下一步的后端事务：各提交保留自己的 step、序号、outbox 写入与收养，按队列顺序执行，元数据只写一次；组里有一个被拒绝就整组回滚、已准入的提交单独重跑（commit id: 8889e6，决定记录 S18）。SQLite 后端给了对应实现：一次成组提交先预读全部批次的检查状态，在内存里逐个对照前一批留下的状态（同样的前缀停止拒绝，不再用 savepoint），按表写出接受的批次——小行拼成一个 JSON 数组参数交给 `json_each` 展开、大文本行逐列绑定在 100 个参数以内；远程 SQLite 的一组提交从每批约八次往返降到几次，本地组也更快（commit id: fabf91，与 MemoryStorage 做随机差分测试佐证等价）。

### 崩溃后怎么恢复

提交模型保证了恢复的起点：只有已提交的状态可见，进程重启后重放日志就是完整事实。在此之上有三套机制，先看任务状态机怎么转：

```mermaid
stateDiagram-v2
    [*] --> pending: 任务创建
    pending --> running: 调度启动
    running --> waiting: 等外部事件
    running --> sleeping: 睡到 until（checkpoint 持久）
    running --> completing: 收尾
    waiting --> running: 事件到达
    sleeping --> running: 到点 / 宿主唤醒
    completing --> terminal: 完成
    running --> pending: 进程崩溃，重启翻回重跑
    running --> terminal: 崩溃计数达 restartLimit（默认 5），task_interrupted 可见结束
    terminal --> [*]
```

第一，任务状态机是显式的，六态：pending / running / waiting / sleeping / completing / terminal（packages/durable/src/types.ts:599-659）。进程崩溃时正在运行的任务，`Harness.open` 时翻回 pending 重跑。但这里有个陷阱：任务代码本身有 bug 时，会"重启→重跑→再崩"无限循环，而每次重跑都可能产生新的副作用。pi 的解法是崩溃循环有硬性上限（commit id: a30c2a）：给上次崩溃时正在运行的任务记 `restarts` 计数，达到 `settings.restartLimit`（默认 5，harness/agent.ts:57-61）就不再重跑。

触顶后的处置是**可见地结束**（commit id: b3a29f）：任务以明确的失败结果收场（工具调用返回错误结果、压缩报 compactionFailure、运行以 `runFailure` 的 `restart_limit` 结束、扩展类型的任务记为 faulted），并上报 `task_interrupted`（`types.ts:157-183`）；要再跑就重新提交，而不是停驻在一个需要人记得的 blocked 状态、等人显式调用 retryTask() 才恢复。宿主死亡时进行中的请求与轮询也计入同一套重试策略：进行中的那次算一次失败尝试，走同样的退避、保留已完成的部分，醒来后继续轮询同一个延迟句柄；重试用尽，运行以 `runFailure` 的 `interrupted` 收场——"进程死过"在任务记录里留下的是次数与原因，而不是一个查无对证的中断。

调度 pass 与通知之间的一处竞态也已消除（commit id: e50dc7）：预约或 finalize pass 在决策区等待期间清理自己的共享集合时，会把发布刚排进来的 waiter 与 holder 一起擦掉——最后一个被等待的任务恰在 pass 规划期间结束，等待它的任务就永远停在 waiting（或 completing 的空闲等待永远不醒）。现在每个 pass 在规划之前先把自己的候选与 finalize 检查从待处理集合里取走，规划期间新到的通知留给下一个 pass（`packages/durable/src/harness/scheduler.ts:373-378` 的集合注释、`:2010-2029` 的换集与合并）。

第二，**等待是持久状态**（commit id: f75b32）。sleeping 状态的结构是 `{ status: "sleeping", checkpoint, until }`（types.ts:622-631）：任务睡到 Harness 时钟到达 `until`，从 checkpoint 恢复；睡眠期间不持有任何调用句柄，deadline 存进 SQLite，进程重启后依然有效。这跟普通的 `sleep` 有本质区别——以前的 `runtime.sleep` 是进程内概念，进程一死睡眠就丢。"三小时后重试"在长时间运行的 agent 里是常见需求，值得一个专门的状态。

第三，**时间可以外包给宿主**（timers.ts，79 行）。进程都不在了，到点谁来叫醒？`HarnessOptions.setTimer` 让宿主接管全部定时，`onWake` 与 `Harness.wake()` 让宿主自己唤醒进程，`scheduler.resume()`（harness/scheduler.ts:423-427）把到期的 sleeping 任务变回可运行——宿主可以用 Cloudflare Durable Object 的 alarm 接管所有定时。默认实现 `nativeTimer` 包 setTimeout，超长延迟分步等待（单次上限约 24.8 天，setTimeout 本身的硬性上限）。timers.ts:10 有一个 Cloudflare Workers 特判：在 Workers 里，一个带着回调的定时器会让 Durable Object 无法休眠、持续计费，所以"只负责释放内存"的后台定时器在 Workers 里直接拒绝。`hostTimers()` 把宿主的定时器分两类：foreground 的（负责调节或恢复工作）宿主拒绝时退回 setTimeout 并上报一次；background 的（只释放内存）宿主拒绝就放弃——两类定时器的必要性不同，API 上就分开了。

第四，**等什么也可以声明，工具本身也能等**（commit id: 473515）。信号成为一等公民：`defineSignal` 声明一个带 schema 的信号类型（`packages/durable/src/signals.ts:70`），`harness.signal()` 或事务里的 `tx.signal()` 投递，任务运行时、钩子与工具都能 `readSignal()` 读（`signals.ts:227`）；睡眠可以只等信号（可带 `until` 上限），被唤醒的任务能读到唤醒原因，等待可以声明 "any" 策略——任一信号到达就醒。durable 自己也用它：嵌套工具调用的结算由内置的 `SubmissionSettled` 信号通知（`signals.ts:165`）。配套地，工具的 `execute()` 可以返回一个 park（`{ sleep }` 或 `{ wait }`）而不是结果（`packages/durable/src/harness/parks.ts:6` 的 `isPark`），调用进入 parked 阶段（`packages/durable/src/harness/tool.ts:102` 的检查点），被唤醒后重新解析工具、带着唤醒原因与上次停靠的值重跑 `execute()`（`tool.ts:211`）；`durationMs` 因此从第一次运行一直跨到最终结果。停车时存的东西随后定了规矩（commit id: 18527526f）：park 存的是 `subject()` 读到的那份参数副本——此前 `run()` 把 `execute()` 收到的参数对象原样交给 park，工具在停车前改动过它的话，停车之后到来的中止或唤醒会把这个改动误读成 subject；被丢弃的 subject 经 `reportToolError` 以 extension_error 上报、指名所属扩展，与非法 structuredOutput 同一通道。`subject()` 为什么读副本也说清了（commit id: 895b88b58）：首轮运行的 `execute` 拿到的是活的参数对象，检查点上的读取是只读的，两者必须分开。嵌套调用的摘要也补齐（commit id: f8ef0f3d8、72d8a500c、f3d65d240）：工具对一次嵌套调用的摘要保持完整、调用方列出调用处时按名引用；p4 侧脚本的写入按各工具的摘要进入回合结果与步骤命名——只有成功的写入作为结果，脚本的结果只构建一次。工具的路径查找随后统一（commit id: d5d8eb722 起，ERNDL-1783）：durable 的 write 按原样写路径，read 与 edit 先按原样找、再试 macOS 变体、再试空格归一化路径及其变体——含 U+3000（全角空格）、U+00A0、U+202F 的文件名（`会議　メモ.md`）能被精确找到与写入；file URL 的各形态往返一致，查找测试对大小写不敏感的文件系统（APFS）也成立。

park 的形状有硬校验（`parks.ts:27` 的 `parkError`）：`sleep` 与 `wait` 二选一、不得携带任何结果字段、包装工具返回的 park 必须是其基础工具本次运行返回过的（`parks.ts:45` 的 `wrapComposite` 用一个符号键把 base 的 park 记在运行 api 上，包装层展开 api 时自然携带），形状错的 park 在门槛处以 `invalid_park` 收场（`tool.ts:304`）。`beforeTool` 门也能睡眠——注册表变化或有未决询问时，停驻中的门会被重新评估；`afterTools` 与 `onYield` 钩子获得了启动持久任务的能力（原 `runEndTask` 更名 `hookTask`）。

当一条会话的活跃工作全部停驻时，它保留的上下文缓存照常按过期规则释放——停驻不阻止回收。

### 在哪运行：可替换的执行环境

工具执行所处的环境被抽象成 `ExecutionEnv` 接口：位置式读文件（不跟符号链接）、分页列目录、不经 shell 的 argv 数组执行、目录监视（网络文件系统自动退到轮询）、伪终端（pty，vim 这类全屏交互程序因此能用，Unix 专用）、整棵文件树列举。贯穿的关键词是**有界**：读工具一次遍历定位行段、shell 输出只保留尾部窗口并报告准确的跳过计数、进度提交节流可配置。read 工具读图片返回图片块加说明，限额取会话模型自己的设置；图片必须整体读，读的途中文件变了就整张重读——跟可以边长边读的文本文件不同，这条边界写进了接口语义。扩展经 `pi.exec` 执行命令也有同样的边界（`packages/coding-agent/src/core/exec.ts`）：输出上限 `maxBuffer` 默认取 256 MiB 与运行时字符串上限中较小的一个（`exec.ts:10`），非法的显式上限在启动命令之前就拒绝；输出超限时命令被终止，结果带 `truncated: true`、`killed: true` 与非零退出码（`exec.ts:37-39`），输出管道随之关闭，免得命令的后代进程让调用方一直等待，不完整的 UTF-8 尾字节丢弃；无视 SIGTERM 的子进程会升级到 SIGKILL。

退出码的语义补过一处（commit id: a83b75）：被信号终止的命令此前映射成退出码 0——Node 对信号终止的进程不给 exit code，`code ?? 0` 让超时、崩溃（SIGSEGV）乃至被 OOM killer 终止的命令都读作成功；现在按 128 加信号编号报告（SIGTERM 即 143），`killed` 只说明信号发出过、退出码才说明结局（`packages/coding-agent/src/core/exec.ts:37`）。输出保留也修了一个边角（commit id: 935f0a）：命令先打印一行短输出、再打印一条超长行时，滚动尾窗口按字节裁剪后只剩超长行的尾部，快照再把残缺的首行整行丢弃，工具返回空输出、页脚还显示 `lines 3-2 of 2` 这样的倒错区间（`grep -n` 打中压缩成一行的 bundle 时常遇到）；现在这种"尾行就是全部输出"的情况保留该行（`packages/coding-agent/src/core/tools/output-accumulator.ts:35`）。文件工具找路径的规则随后统一成一套（commit id: 74be1a014 起，ERNDL-1783）：read、edit、grep、find 全部先按模型写的原样找，找不到再试 macOS 变体与空格归一化变体——U+3000、U+00A0、U+202F 这类 Unicode 空格此后在查找与写入里按字面保留，不再被折叠成普通空格；查找按存在性判定、在文件变更队列的顺序里进行、可被中止，edit 的读写走同一条查找规则；`file://` 形态的 URL 在工具输入与结果之间往返一致。durable 一侧的工具随后采用同一套规则（见"崩溃后怎么恢复"一节），两份实现的形态数由各自的形态清单自推。

环境可以搬到别的机器：pi-env 包把执行环境放到 SSH 远端（`RemoteExecutionEnv`，结果语义与本地一致，靠一个 Rust 守护进程支撑，覆盖四大平台）。验证方式是 `packages/durable/test-workers/` 用 Cloudflare 官方运行时 workerd 运行真实的 Durable Object 唤醒测试（commit id: ea7c64）——测试环境和目标宿主一致，模拟环境全绿不代表真机能过。

守护进程还有第二种活法：`pi-env agent` 让一台机器不经 SSH、通过出站连接被所有者长期可达（commit id: 492bd42e5、4fcda29b6）。同一个守护二进制以用户服务运行（systemd-user/launchd/schtasks/termux 之一），所有者的 Pi 经 Radius 中继在这台机器上跑 pi-env 会话，行为与 SSH 方式完全一致（同一 stdin/stdout 帧协议），机器的本地 HTTP 服务可经端口转发访问。`pi-env install` 完成注册（经邀请码换取授权）、复制二进制到状态目录（经新文件，绝不覆盖正在运行的二进制）、装并启动服务；安装先停掉旧服务与同状态目录的旧 agent 再重新注册，避免旧授权盖过新授权，注册失败恢复旧服务（`packages/env/docs/agent.md`、`packages/env/daemon/src/main.rs:631-637`）。到中继网关的 TLS 用 rustls，优先提供混合后量子密钥交换 X25519MLKEM768、网关不支持时同一往返内回退到 X25519——前向目标是即使经典算法被攻破，录制下来的流量（refresh token、会话命令、文件）仍然安全（commit id: 8187fa63d）；明文 http 网关只接受回环地址。

远端守护进程自己被终止时，它启动的命令不能变成没人管的进程（commit id: b6d5c2）。此前 `Connection.close()` 结束标准输入后立刻发 SIGTERM，守护进程不处理这个信号、死在"输入结束就清理全部命令"的逻辑之前，运行中的命令被过继给 init（Linux 里收养失去父进程的进程的系统进程）；现在守护进程在启动任何线程之前阻塞 SIGTERM、SIGINT、SIGHUP，在自己的线程上等待它们（`packages/env/daemon/src/sys/unix.rs:286-302`），退出前终止它启动的每一个进程组——协议文档把"连接断开或守护进程停止即停止远程命令"写成了保证（`packages/env/docs/protocol.md:65-66`）；Windows 上由 job object 随守护进程一起终止命令。

辅助线程启动失败的情况也有明确的失败形状（commit id: 92c1da）：容器的 cgroup `TasksMax` 或 `RLIMIT_NPROC` 触顶时 `thread::spawn` 会 panic，exec 请求收不到回复、cancel 与 kill 无人接、子进程继续执行；现在改用返回 `io::Result` 的 `thread::Builder::spawn`，失败即停止、中断已启动的读取线程、终止进程组、回收子进程，以 `spawn_error` 回复（`packages/env/daemon/src/exec.rs:279`）。守护进程也支持长驻程序（commit id: 9c9ce8）：新的 process 操作用管道接管一个程序的 stdin、stdout、stderr，给"在标准输入输出上说协议"的程序用（典型如 MCP 服务器）——`processWrite` 与 `processCloseStdin` 按到达顺序写 stdin，输出按流给原始字节，取消或连接断开就终止进程组；`hello` 在 features 里报告该能力，客户端入口是 `openProcess()`（`packages/env/src/process.ts:81`）。

伪终端随后也能活得比连接久（commit id: c4f758c56 等 4 条）：pty 加 `keep` 选项后，程序运行在机器上的一个持有进程之下（独立会话、4 MiB 输出环形缓冲按绝对偏移记、每个终端一个私有套接字），连接断开、客户端重启、SSH 链路丢失都只是"脱离"——程序继续运行，之后按 scope 重新附着（`packages/env/src/terminal.ts:6-11` 的 `TerminalKeep`）。三个新操作配套：`ptyAttach`（从指定偏移续读，环形缓冲已丢弃的部分如实说明）、`ptyList`、`ptyClose`；`hello.features` 增加了 `keptPty` 标志（仅 Unix 守护进程支持），客户端入口是 `openTerminal` 的 keep、`attachTerminal`、`listTerminals`、`closeTerminal` 与 `RemoteTerminal.detach()`。保留终端自身的资源占用随后收紧（commit id: 60d7d03d7）：只需要重放历史输出时不再保留 PTY 与输入线程；就绪通知改在监听启动之后发出，脱离与套接字修复互相同步，最后一个 scope 目录被移除时恰有 bind 在进行则重试——关闭与释放的等待关系写进了文档。

Windows 上另有一处老问题已处理：子进程管道的读写此前是同步阻塞调用，后代进程握着管道不放时 exec 的读取线程就永远卡住；现在读写各自执行 overlapped 操作、每 100 毫秒检查一次停止标记。进程的启动、回收、argv 解析与目标查找在 exec、pty、process 三种操作之间共享，进程程序退出时它留下的运行物也会被终止（commit id: 032656）。`powershell` 工具的每次调用都要新起一个 `pwsh.exe`，实测约 330 毫秒，其中一部分是 PowerShell 7 的启动遥测；现在命令环境默认带上 `POWERSHELL_TELEMETRY_OPTOUT=1`（用户环境或 spawn 钩子已设置时不覆盖），30 次交错实测的中位数从 338 毫秒降到 315 毫秒，远程环境经 durable 的 `createPowerShellTool` 同样生效，`bash` 不受影响（commit id: e89292e28）。

会话规模上有两处边界处理。超大会话加载此前会抛 `RangeError: Maximum call stack size exceeded`（commit id: cb1205）：`buildContextEntries` 用展开运算把最后一次压缩之后的条目一次性压入数组，参数个数达到约 12 万时超出调用深度上限，此后该会话的上下文重建、用量查询、`--session` 打开全部失败；改为普通循环追加（`packages/coding-agent/src/core/session-manager.ts:512`），条目与顺序不变。Windows 关闭控制台窗口时不再留下没清理的子进程（commit id: 31b407）：三种模式（交互、print、RPC）在所有平台都监听 `SIGHUP`（Windows 上 libuv 在控制台窗口关闭时发出它，之后系统约 5 秒结束进程）；`killTrackedDetachedChildren()` 在 Windows 改为一次 `taskkill /F /T /PID a /PID b ...` 并同步等待（`packages/coding-agent/src/utils/shell.ts:211`，`spawnSync`，2 秒超时），因为原来异步逐进程调用会被紧接着的 `process.exit` 抢先，父进程一死 `taskkill /T` 就找不到 shell 的子进程；交互模式正常退出与 RPC 的 `shutdown()` 在 `dispose()` 之后再终止一次，因为 `dispose()` 只异步启动用户 `!` 命令或 RPC `bash` 命令的终止。

文档写明 Windows 上 `session_shutdown` 只有约 5 秒；`taskkill /T` 找不到父进程已经退出的进程（`bash -c "sleep 300; echo x"` 里的 `sleep`），这一缺口需要作业对象才能解决。

交互模式对"终端消失"的反应也换了做法（commit id: 402b21）：此前 stdin/stdout/stderr 上第一个 EIO、EPIPE、ENOTCONN、ENOTTY 错误就触发 `process.exit(129)`——正在进行的中止回合不保存、扩展收不到 `session_shutdown`（subagent 运行器成了没人管的进程）、写到一半的凭据不等待落库，也没有任何一句话解释 pi 为什么消失。现在终端丢失走一遍完整的优雅关停：保存状态、通知扩展、清理子进程之后再退出，退出码与原因一并交代。Unix 上终端消失通常以 SIGHUP 到达、本来就有关停路径，这条修复针对的是没有 SIGHUP 的情形（父进程已退出的后台任务、被吊销的终端）；Windows 上控制台宿主死亡时没有任何信号，每次 stdout 写入都以 EPIPE 失败、stdin 静默，程序只能在下一次写入时才发觉终端已死。同一层还修了 Windows 远程 shell 的命令传递（commit id: 4b9d05、73076d）：pi-env 守护进程此前以 `bash.exe -c <命令>` 的形态在 Windows 远程上运行命令，Git Bash 背后的 Cygwin 运行时把带引号的参数在 8,186 字符处截断、不带引号的按换行拆分——长命令只执行了一部分还以 0 退出；现在命令经环境变量交给 shell，绕开 argv 的长度与转义限制（`packages/coding-agent/src/utils/shell.ts`、`packages/durable/src/env/node.ts`）。

## 安全与审批

这一章回答的问题是：pi 对文件、进程、网络和凭证的访问做了哪些限制。答案是公开承认"不做"。README 原话：Pi 不包含内置权限系统来限制文件系统、进程、网络或凭证的访问，默认以启动它的那个用户和进程的权限运行。`docs/security.md` 把理由讲得很直白：进程内做一半的沙箱，容易被误解成安全边界，而它其实还依赖宿主 shell、文件系统、包管理器、凭证和扩展代码；真正的隔离只能来自操作系统层或虚拟化/容器边界。

约束之下，替代方案给得很全（`docs/containerization.md`），四种容器化模式：Gondolin 扩展（只把内置工具和 `!` 命令路由进本地 Linux 微虚拟机，pi 本体和模型凭证留在宿主机）、纯 Docker（最简单，但 API key 也进了容器）、OpenShell（策略控制的沙箱，文件/进程/网络/凭证/推理调用都可设策略）、Docker Sandboxes（凭证不进容器：容器里放占位符，出口代理替换成真值）。这跟很多产品"内置审批弹窗、命令名单"的做法形成对照：内置护栏开箱省心，但边界模糊；外置边界要求使用者有安全意识，但程序简单透明、隔离强度高。两条路线各有道理，pi 的做法是把选择、理由、替代方案全部写进文档——包括坦承"来自仓库文件的提示注入（藏在文档或代码注释里诱导模型做坏事的文本）是本地 agent 的预期风险，pi 无法可靠防止"。防不住的明说，方案给全，剩下交给使用者判断。

它做的唯一一道守卫是**项目信任**：启动时发现项目里有会自动执行的本地资源（`.pi/` 配置、扩展、技能），而你没有对这个目录做过决定，pi 会先问一句"信任这个项目吗"，决定存在 `~/.pi/agent/trust.json`。定位是输入加载守卫——防陌生仓库偷改配置，不是沙箱。已保存的决定优先于自动信任：项目里没有任何需要信任的资源时，保存的"不信任"决定此前会被跳过、`ctx.isProjectTrusted()` 照样返回 true，现在以保存的决定为准（commit id: 31ade0）。连接外部工具时的身份校验做得很细：OAuth（开放授权协议）凭证按服务器名加网址分开存（同一个网址的不同服务器可以登不同账号）、RFC 9207（一项规定授权响应必须带签发者标识的标准）的 `iss` 参数校验防授权响应冒名，连服务器元数据都没发现的情况下 `iss` 一律拒绝，不给冒名者留模糊地带。

启动阶段的等待也按程序状态协议上报（commit id: 27a40e、642a705e）：项目信任、首次安装、扩展弹窗这类启动对话框此前只出现在界面里，外部驱动看不见 pi 在等谁；现在交互模式启动前弹的对话框以 blocked 程序状态上报（OSC 7501，`packages/coding-agent/src/cli/startup-ui.ts:134`），RPC 客户端与终端集成能看到"正被哪个问题阻塞"。上报的 kind（permission 许可 / question 文字回答 / auth 凭据）不再按对话框类型猜——select 与 input 一律报 question、confirm 报 permission 曾把两处报错：项目信任询问是 select（五个选项）却报成 question，首次安装的使用数据同意同样报错；对话框选项加了 `blockedKind` 字段（`packages/coding-agent/src/core/extensions/types.ts:125`），项目信任显式报 permission（`packages/coding-agent/src/cli/project-trust.ts:47`）。

## 扩展机制

扩展机制是"核心极简"策略能成立的前提，这一章回答的问题是：把功能移出核心之后，扩展能不能补上空缺。扩展就是一个导出默认工厂函数的 TypeScript 文件（用 jiti 加载，免预编译），能做的事覆盖 agent 的各个接入口：

| 接入口 | 扩展能做什么 |
|---|---|
| 工具 | 注册工具，或整个替换内置工具；可声明 deferred（延迟加载）与 `structuredOutputSchema` |
| 模型 | 注册模型厂商和虚拟模型 |
| 交互 | 注册 `/命令`、快捷键、CLI 参数 |
| 生命周期 | 订阅全部事件，可以在 `tool_call` 事件里拦下危险命令，自己实现权限门 |
| 界面 | 提供完整自定义的 TUI 组件 |
| 存储 | 把状态写进会话文件并控制渲染 |

理论上没有"核心做得到而扩展做不到"的墙，这是策略成立的前提。官方例子从权限门、git 检查点、路径保护（禁止写 `.env`），到自定义压缩、MCP 集成、SSH 远程执行，还有等结果时玩 Doom 的。

### 安装与更新

分发走包清单：`package.json` 里加个 `pi` 字段声明扩展、技能、模板、主题的目录，`pi install npm:...` 或 `pi install git:...` 就能装。临时挂载的 `-e` 源不"装一次用到底"：不固定版本的 npm 源在每次加载时查一次新版本（离线除外），有新版就按 `name@latest` 或配置的规格重装，刷新失败保留缓存里的安装；固定到分支引用的 git 源同样刷新，只有已经检出的提交哈希才跳过（commit id: cd6a8f、bec60c54）。

git 源的更新不会被一个占用的文件卡死：Windows 上另一个 pi 会话占着扩展的原生模块时 `git clean` 会失败，此前更新直接中止、留下"代码已切新 commit、依赖还是旧的"的中间态；现在失败只发一条"文件可能被另一个 pi 会话占用"的警告，照常安装新 commit 的依赖，并保留 `.pi-update-incomplete` 标记让下次更新重试清理（`packages/coding-agent/src/core/package-manager.ts:2092-2118`，（commit id: e3da24））。`pi update --extensions` 的注册表缓存不同步也有处理：`npm view` 与 `npm install` 各读各的缓存文档，发布后短时间内前者报新版、后者装旧版，装完版本没变时给出警告（commit id: 0d23d5）。

非交互的 git 调用还堵住了 ssh 的绕行提示。`GIT_TERMINAL_PROMPT=0` 只拦得住 git 自己的账号密码提示：ssh URL（`git@github.com:...`，或 npm 的 ssh git 依赖）会让 git 去跑 ssh，ssh 自己打开 `/dev/tty` 问 `Enter passphrase for key ...`——stdin 被忽略、输出被接管，提示直接画在宿主终端上，安装或更新检查挂到超时才罢休（commit id: f083a529f、f6d014849）。TUI 启动时的后台包更新检查与 chord 的插件安装现在都会在用户未设 `GIT_SSH_COMMAND` 时设为 `ssh -o BatchMode=yes`——批量模式下 ssh 立刻以 `Permission denied (publickey)` 失败，安装以 git 的输出拒绝、更新检查报"无更新"；用户自己的 `GIT_SSH_COMMAND` 保留，那可能是它连到主机的方式。

`pi update` 打印实际变化：逐包列出版本从什么变成什么（npm 比安装前后的 package.json 版本，git 比提交哈希），没有变化就明说已是最新（commit id: 342514，PR 11707）；只有这次检查过的包才参与"已是最新"的结论，没查的不算（commit id: 806cdd，PR 11711）。

### 对话框、重载与兼容入口

技能（skills）遵循 Agent Skills 标准（agentskills.io），本质是按需加载的说明文档。`/reload` 不退出进程重载键位、扩展、技能、主题。扩展弹出的对话框（select/confirm/input/editor，以及内联的 `custom()` 组件）在编辑器槽位里按叠放次序管理：第二个对话框弹出时不顶掉第一个，关掉可见的那个就回到前一个，从 custom 组件内部再开对话框也能用；此前第二个会替换可见的那个，被替换的 promise 永远不会结束（`interactive-mode.ts`，（commit id: 388475））。

扩展代码里 `import` 的 `@earendil-works/pi-ai` 也不是裸包：加载器把它解析到一份"扩展视图"模块——兼容入口（核心入口的严格超集）之外，仍再导出 TypeBox 的 `Type`、`Static`、`TSchema` 与 `StringEnum`；pi-ai 主入口已不再导出 TypeBox，老扩展靠这份视图不用改一行（`packages/coding-agent/src/core/extensions/loader.ts:92-96`，（commit id: 6536f8））。

### MCP 集成

MCP（Model Context Protocol，连接外部工具的行业标准协议）的转变说明了这条原则怎么实现。初版连 MCP 都不带，理由是这类功能"正确做法不止一种"，与其替你选一种，不如留好挂载点。到 2026-10 前后，MCP 成为内置能力：全局 `mcp.json` 注册服务器，stdio（标准输入输出）或 streamable HTTP 连接，工具和资源直接进模型上下文。原则本身没变，成本判断变了："不做的成本"超过"做的成本"时再动手。subagent、计划模式、待办清单、后台 shell 到今天仍然不在默认清单里。MCP 的实现也从 coding-agent 拆进了独立的 `packages/mcp`，服务端应用可以直接复用。

OAuth 登录拆成两半：`startMcpSignIn` 发起、`completeMcpSignIn` 完成，中间隔着一次回调——回调路由、粘贴的跳转地址或本机回环监听都能接（`packages/mcp/src/oauth/sign-in.ts:76`，（commit id: bb266b））；`authorizeMcp` 增加 `refreshOnly`——刷新失败不再顺带注册客户端、也不顶掉进行中登录的 PKCE 校验值，刷新优先用存储的客户端（commit id: 797e12）。传输侧，`PipeTransport` 支持"程序由调用方自己启动"的 stdio 连接，与 `StdioTransport` 共享换行分帧与 stderr 尾巴（`packages/mcp/src/transports/lines.ts`），并接受 pi-env 的 RemoteProcess 作为对端——p2 因此能在远程执行环境上运行 stdio MCP 服务器（commit id: c158fa）。

卫生项：`maxMessageBytes` 也作用于 Streamable HTTP 的 JSON 响应（commit id: 4a8b60），超限的 SSE 响应流直接取消（commit id: f40984），服务器已退出时关闭 stdio 会清理子进程（commit id: 42849b）；工具命名、schema、输出上限与配置 helper 在各接入方之间共享（commit id: 76c040）。stdio 服务器的关闭次序随后固定（commit id: 06034b155 起）：关 stdin 之后 500 毫秒宽限发 SIGTERM，再过一个可配的时限（默认 2 秒，`packages/mcp/src/transports/stdio.ts:8-10`）升级 SIGKILL 并销毁输出管道——够不到的进程（另一个进程组；Windows 上已退出的服务器的子进程）会永远握着管道，close 就一直等它。Windows 上宿主没走 close 就退出时也补了进程树清理：POSIX 的 exit 钩子杀进程组，Windows 的 kill-on-close job 只杀直接子进程、孙进程会脱离——`cmd /c x.bat` 或 `.cmd` shim（npx 经 cross-spawn 走 cmd.exe）后面的服务器带着它启动的东西继续运行；现在 Windows 也按 pid 跟踪运行中的服务器，退出时对全部一次同步 `taskkill /F /T`。`mcp.json` 的格式契约也有了机器可读的形状（commit id: 9171697c0）：JSON schema 发布于 pi.dev/schemas/mcp.schema.json，编辑器据此给出补全与校验，与 models、settings、keybindings、theme 各文件的既有做法一致。恢复路径上有一条例外规则的边界也定准了（commit id: 3345c2）：会话恢复或 `/reload` 后，`tool_search` 之前加载的 MCP 工具先挂起、等服务器重连再重新声明；`setActiveToolsByName()`（`packages/coding-agent/src/core/agent-session.ts:1605`）只丢弃新集合真正关掉的工具，挂起工具保留等重连。这条规则本意是让计划模式这类整体替换生效，此前的实现只要新工具集关掉了任何工具就把全部挂起工具一并丢弃，误伤了"扩展注册一个加载器工具、又在 `session_start` 把它隐藏"的常见形态：恢复时加载器被当作新注册工具激活，隐藏动作随即触发全丢。

MCP 工具的声明面随后多了一道准入检查（commit id: 3775f0fa2）：`isMcpInputSchemaDeclarable()` 找出参数名会被提供方拒绝的 input schema——比如 MongoDB 工具的 `$vectorSearch`，美元开头的属性名各聊天 API 的工具定义收不下，此前一台 `direct` 暴露的服务器带着这样一个工具，整个会话的每次请求都会被拒绝；现在这类工具不再以直接工具声明，脚本从 codemode 里照样能调（走脚本内传参，不进请求的工具定义），`/mcp` 的问题面板写明原因。content block 的 schema 也定名 `McpContent`：api() 声明它时每次回答只付一次，供代码模式的类型提示引用。

### MCP 工具结果的两条通道

MCP 工具的结果按调用方分成两条通道（commit id: 51532e、1acc72ac）。背景是"没有输出 schema 的 MCP 工具其结果走无声明结构化输出的保底路径"，被截到 50 KB / 2000 行、保留头部、图片被丢弃，代码模式脚本因此拿不到完整结果。

通道的声明方式：`createMcpResultSchema`（`packages/mcp/src/result-schema.ts:26`）生成"整个 `CallToolResult`"作为输出 schema，含 `content` 数组（文本、图片、音频、资源链接、资源）、`structuredContent`（工具自身有 schema 时嵌入）与 `isError`；嵌入时 `relocateSchema`（`:62`）把 `#`、`#/...` 改写到 `#/properties/structuredContent` 之下，并区分哪些关键字的值是数据（`const`、`enum`、`default`、`examples`）、哪些是名字到 schema 的映射（`properties`、`$defs`）。声明这个 schema 之后，Durable 按 schema 校验并放行整个结果，代码模式不再被保底路径截断，错误结果也送完整内容。

模型路径用 `toMcpModelContent`（`packages/mcp/src/model-content.ts:21`）转换：文本块原样，内嵌文本资源解成文本，二进制资源保存到会话环境并给出路径与大小，资源链接渲染成带 URI、标题、类型、大小、说明与读取工具名的文本。超出体积的结果，截断后的完整文本写进会话执行环境的临时目录、返回文本末尾给出路径（`apps/p2/plugins/mcp/tools.ts:451` 的 `outputSaver`）——写文件选会话所在环境，因为 subagent 的执行环境可能在另一台机器上。两个函数从 coding-agent 移进 `pi-mcp` 由 pi 与 p2 共用（`packages/coding-agent/src/extensions/mcp/tools.ts:92`、`:143`）。代价是 MCP 工具的输出 schema 变宽、脚本侧不再有统一的体积上限，超大结果由脚本自己承担；模型路径多一次临时文件写入，环境缺失时给出"无法保存完整输出"的提示而非静默截断。

### session_start 与 pi.events

`session_start`（会话启动事件，扩展感知"新会话开始了"的入口）的触发语义覆盖一串边界（commit id: e03dca、beffcde9、6aab551a、c47ad043、18e99051）。`/reload` 之后只对真正重新绑定了扩展的宿主发事件——判定此前看的是宿主设没设界面上下文、命令动作、关停处理器或错误监听器，`bindExtensions({})`（空绑定）的宿主就此漏发；RPC 模式的 `new_session`、`switch_session`、`fork`、`clone` 此前把 `session_start` 与 `resources_discover` 各执行两遍、中间没有 `session_shutdown`，现在只发一次；`--mode json` 此前在扩展绑定之后才订阅事件，`session_start` 处理器里发出的事件（扩展在会话开始时写入的自定义条目）先于订阅发生、输出里看不到，现在先订阅再绑定；会话替换（`/new`、`/resume`、`/fork`、导入、RPC 换会话、扩展的 `ctx.newSession()` 等）时运行时工厂返回的诊断——设置错误、项目信任警告、扩展加载错误——此前只在启动时报告，替换时也报告了。

扩展收事件的另一条路 `pi.events`（底层事件流的直接订阅）的处理错误此前无声，现在与 `pi.on` 处理器一样按扩展错误报告。

### 工具检索：deferred 与 tool_search

工具多到不适合全量出现在模型面前时，有两条现成的路：延迟加载（工具注册标记 deferred，不主动提供，直到 modelTools 指名，支持增删）和检索（`tool_search` 扩展，BM25 按词频打分的关键词检索，模型先搜再取）。检索的排序是多字段 BM25 排序器，规则三级（commit id: cc44fa、e033f255）：查询恰好是某个工具的全名（或 `名字__` 前缀）时，该工具直接排第一；否则先比匹配到的查询词个数——不管词命中在名字还是描述上，匹配更多词的排前面；词数相同再比 BM25 分数。分值上工具名一个词的权重约是描述里一个词的三倍（按逆文档频率加权，`packages/coding-agent/src/extensions/tool-search/tool.ts:179`），命名空间字段权重减半且不参与按长度归一（`:245-247`）。

分词对非 ASCII 文本走 `Intl.Segmenter` 的词级切分，中文这类无空格语言因此能命中；纯 ASCII 仍走按空格切分的快路径（commit id: 79006f，PR 11037，`tool.ts:76-92`）。durable 侧的 `tool_search` 与 codemode 的 `searchTools()` 持有同一份排序器并保持同步（`packages/durable/src/search.ts:1-3`，（commit id: c7372a））；这份排序器随后从 durable 与 coding-agent 的两份拷贝收进 pi-codemode（commit id: 41579bb07），宿主的检索与 `api()` 查询读同一个目录（`packages/codemode/src/discovery.ts`），命名空间内的搜索也不再按命名空间自己的文本打分——那段文字每个候选共享，对排序毫无区分度。命名空间的"到货时间"也有安排（commit id: d3a56cf94）：工具提供方可以在工具到达之前把命名空间声明为 pending——首次连接中的 MCP 服务器就是这种状态，代码模式把它列为 connecting 而按空命名空间处理；脚本在工具注册之前就能以 `<命名空间>__<工具>`（大小写随意）发起调用，durable 的执行端（`packages/durable/src/harness/tool.ts:547-559`）发现目标命名空间还挂着 pending 标志（`packages/durable/src/harness/namespaces.ts:23` 的 `pendingNamespaces()`）就先停驻等待，至多 60 秒，然后运行工具或失败——错误消息说明命名空间是连接失败、仍在连接，还是里面没有这个工具（顺带列出该命名空间前 10 个工具名）。扩展侧的入口是 `pi.registerPendingNamespace(namespace, ready)`，MCP 扩展给连接中的服务器挂这个标志，取代了此前"从脚本源码猜脚本会用到哪些服务器"的做法。给程序用的接入形态也齐全：交互 TUI、`-p` 打印模式（可接管道）、`--mode json`（事件按 JSON 行输出）、`--mode rpc`（stdin/stdout 的 JSONL 帧，供非 Node 语言集成）、SDK（`createAgentSession` 把整个编码 agent 嵌进你自己的应用）。

## 并发与多任务

pi 的多任务构建在 durable 的任务系统上，这一章回答的问题是：多个任务、多个会话同时运行时，归属、等待与失败怎么界定。核心是结构化并发（structured concurrency：子任务的生死严格框在父任务的生命周期内）。任务显式归属成树——每个任务归属一个会话或另一个任务，父任务被中止时子任务先停；等待原语显式选 `failFast`（一个失败全体失败）或 `allSettled`（等全部结束），没有默认的模糊行为。任务本身是有阶段的持久状态机：`defineTask` 声明阶段表，每个阶段一次调用、一次决策提交，返回类型化的下一状态。

pi 没有单独的"agent team"抽象。多代理协作由既有机制表达：子任务是任务树上的节点，跨会话并行靠会话派生（fork，见"特色模块"的 chord 一节）与子任务归属；谁在等谁、谁卡住了，由任务图统一给出。这是这套设计的取舍——团队协作被还原成"有归属的子任务"这一个概念，少一层抽象，代价是没有为长程团队任务定制的高层协议。

### subagent：任务树里的子 agent

派生能力是**工具可以调工具**（2026-10-09 起）：`ToolExecutionApi.executeTool()` 让一个工具在执行中把另一个工具当作独立的 pi.tool 子任务运行起来。任务归调用者所有，按调用键挂接，重启后能安全地重新接上。

生命周期与结果都跟着任务走：子任务的结果存进调用者自己的嵌套结果文档，直到整个调用结算；工具可以声明 `structuredOutputSchema`，产出经校验的结构化输出；`pi.live.nestedTools` 面板能看到每次嵌套调用执行了什么、结果是什么。这个能力配合持久化，subagent 就不是产品功能，而是任务系统的自然形态。

### 调度器：三个细节

第一，状态按活的工作定界（2026-10-11）：以前每条见过的会话归属边都记到进程结束，现在只有下方还有活任务时才保留归属链——活父任务下 1 万个已结束的 subagent 循环，需要记的归属边从 10001 条降到 1 条。

第二，空闲检查与唤醒不随会话数变贵（commit id: 35dfa7）：此前每个改动了任务的提交之后，调度器要重查每一个保有上下文缓存的会话，`wake()` 则扫全部活任务找最早醒的；现在提交只重查上方有任务变化的会话链，空闲上下文的过期改走按首次空闲时刻排序的索引（`packages/durable/src/harness/scheduler.ts:318-321`），过期与"找下一个"都不必扫全表，`wake()` 直接从睡眠集合取最早的那个（`:522-527`）。作者报告 2048 个会话的压测吞吐从约 100 升到 805 runs/s（提交说明数字，未独立复测）。

第三，任务图（taskGraph）对外可见，访问方式是订阅：`watchTaskGraph()`（`packages/durable/src/harness/harness.ts:364`）推送任务图的变化流，节点带 blocked 属性，谁卡住了、为什么一眼可见。配合 `settings.afterFailedRun`（任务失败后，排在它后面的输入保留、继续还是撤回）与会话 fork（分支带自己的任务和文档独立演化），多任务的可观测和可处置都齐了。

### 只读副本

多进程还有一个单向场景：一个进程驱动会话，另一个只看。`HarnessOptions.readOnly`（commit id: be14d9）把 Harness 打开成只读查看器，典型用途是设备上的一份同步副本、只作展示。打开时正在运行的任务直接按已提交接纳——退回 pending 重跑是驱动那头的事；带写的提交在到达存储之前就被 `ReadOnlySession` 错误拒绝（`packages/durable/src/errors.ts:52`），resume 与一切会启动任务的调用同样拒绝（`packages/durable/src/harness/types.ts:666-670`、`scheduler.ts:230-233`）。

## 可观测性

2026-10-18 起遥测是 pi 的正式能力，从契约到存储是贯通的一条线。基础件（`packages/telemetry`）有三个选择：传播协议不透明（`TelemetryCarrier` 就是 `Record<string, string>`，不绑定 W3C traceparent 之类的具体格式）；span 链接是一等公民（span 是一次有起止的操作记录，链接把相关的 span 连起来）；声明式 schema 加编译期类型检查——`defineTelemetrySchema`（telemetry/src/index.ts:108）声明 span、事件、指标的属性类型、必选性、枚举值，属性用错名字或枚举值在编译期就报错。遥测字段打错名字通常要到线上看数据时才发现，编译期拦下来成本低得多。配套的适配器一致性测试套件：任何人写 OpenTelemetry/Sentry 适配器，执行同一套测试即验证。

durable 的遥测词汇有一条写在注释里的原则："IDs address durable records, never content"——遥测只带任务 ID、提交 ID 这类记录标识，绝不携带对话内容。两个 span 的边界划得很清楚：`pi.durable.submit`（提交的准入与落库）和 `pi.durable.phase`（一次任务阶段调用及其决策提交），后者描述明确写了"绝不是一次等待或重启"——等待与重启不是执行，不产生 span。pi-ai 侧的事件只有 `first_chunk` 和 `block`，绝不按 delta 记——一个长回复按 delta 记就是上万条事件。span 的定义粒度、事件的记录粒度，是遥测系统最容易失控的两个地方，pi 在 schema 里就固定了。

遥测和主轴在这里汇合：trace 上下文直接持久化，任务记录里存 `trace: TelemetryCarrier`（types.ts:648），进程重启后恢复的任务依然留在原来的 trace 里，崩溃不断链。存储侧有共享的 `TelemetryStore` 接口，实现落在 `@earendil-works/chord/telemetry-sqlite`（指标按序列每 10 秒聚合、1 秒批量刷写带保留策略、有界队列溢出丢弃并计数），`/render` 子路径配了 trace 渲染器，轨迹能直接画出来看。产品面上，`pi` 的页脚常驻 token 与缓存进出量、缓存命中率、花费、上下文占用，成本统计把助手回复、工具汇报的用量、摘要开销都算在内——agent 帮你花钱，账要让你看见。

成本数字还标了出处（commit id: 7c22a9）：`Usage.cost.totalFromProvider` 区分 total 是服务商标出的账单，还是按目录费率估算的——目录估算与没有这个字段都算"非服务商报的"，两处用量合并时只有两边都是服务商报的，合计才保持这个标记。chord 应用套件一侧也架起了自己的遥测（commit id: 6249ca）：p2 的 telemetry 插件直接建在 Chord store 上，收集服务器、会话 worker 与属主页面三处的事件，经 `telemetry-ingest` 子路径上报、入口做主体校验（commit id: 7ae9ff）；默认是关（commit id: 2993f2）——只有 `settings.json` 里 `telemetry` 为 true 才开，声明了遥测标记的页面在遥测关闭时立即拒绝加载（commit id: 071c1e）。

活着的判定在 p4 也各有刻度（ERNDL-1786）。服务端把事件循环被阻塞 5 秒以上的暂停写进日志（commit id: 8a7a090d7）——它自己的心跳不计这种暂停为失联，但连接另一端的 peer 过 30 秒静默就会断开链接，日志要回答的是"worker 或页面为什么丢了链接"。会话 worker 对服务端的静默宽限随后从 30 秒放宽到 5 分钟（commit id: 62a02cb07）：链接是同机 IPC，服务器进程消失经通道断连立刻可见，心跳超时真正命中的情形是"服务器活着但卡住了"（内存压力之下），30 秒就让 worker 白白停止；服务端对卡住 worker 的 30 秒断开保持不变。断链之后 worker 的结局也变了（commit id: a63f04b2f）：此前心跳断开的 worker 以崩溃收场（自己关闭后报 `exited (code 0)`），之后每次打开该会话都被拒绝、直到一次 apply；现在运行中 worker 失链算一次可恢复的停止——路由重新解析或下次打开时派生新 worker，一分钟内第二次失链才以具名原因失败，与 Chord 自身 worker 的处置一致。这条规则的边角随后各定了一层：自己关闭链路、以退出码 0 结束的运行中 worker 也判为失链（commit id: c0cd79a21）——它没崩溃，只是链接没了；"一分钟"的计时改在单调时钟上（commit id: c4bed0423，`apps/p4/src/stall-watch.ts`），挂钟被调整不再扰动判定；上一持有者离开后、一分钟窗口内的新持有者不再重复触发恢复（commit id: c0cd79a21 的姊妹修正，`packages/chord/src/node/workers/workers.ts`）——地址的恢复记录在恢复后再留一分钟才随持有者释放，对重启循环的约束因此对换手也成立；被失链打断的重载以失败收场（commit id: 3fa33e0db），文档同步写明 worker 的 5 分钟时限。重启的监督随之立了规矩（commit id: 427b11535，ERNDL-1893），起因是一次真实事故：新 main 没构建就搬上活检出重启，服务器在开监听之前就死掉，监督进程跟着收摊。现在启动先过 `ServerRuntime.startCheck`（锁文件与 `node_modules/.package-lock.json` 一致、base 加载的构建产物不旧于其源码、`bin.ts --version` 与 worker 在子进程里试加载一遍），控制插件的 restart 与 `p4 restart` 对未构建的检出版逐条列出问题与该跑的命令、服务器照常活着；监督侧，已经服务过一次的启动若在服务前死掉，按 1、2、4、8、16 秒再试至多五次后放弃，首次启动从未服务过的仍然立即结束——失败启动的清单经环境变量与日志供 `p4 status` 与代理的 restart 应答引用。

## 记忆系统

pi 没有内置记忆系统，而且是明确地没有。按它的原则，记什么、什么时候召回、怎么注入上下文，正确做法远没有收敛，一层都不做。它给到应用层的挂载点是 durable 的文档：版本化、可 fork、可查询的持久状态存储——存储骨架给到为止，策略完全留给扩展和应用。对照本笔记覆盖的其他项目：hermes 把经验自动沉淀成记忆和技能，openclaw 把记忆做成独占插件槽，两者都替使用者做了策略选择；pi 把选择留给你。三种立场没有高下，但如果你想自己设计记忆方案，pi 提供的存储地基最完整。

跨会话延续在 pi 里已有两个窄答案。一是技能（skill）：把成体系的方法写成 SKILL.md 文件、由使用方按需加载（见"扩展机制"），"上次这类事怎么办"存在文件里。二是会话历史本身：会话是一棵可重放的事件树（见"持久化与恢复"），"上次干到哪了"靠重放回答。记忆系统要解决的其余问题——自动提炼、语义检索、受众隔离——pi 一层都不做，全部留给应用设计。

## Agent Loop

agent-core 的核心是 agent 循环：模型回复 → 带工具调用就执行工具 → 结果塞回上下文 → 再问模型 → 重复，直到给出不带工具调用的最终回答。设计目标是循环做到最小、决策点全部外露。从一条输入进来到回合结束，完整走一遍是这样：

```mermaid
flowchart TD
    IN["宿主投递输入（steering / follow-up 队列）"] --> CV["AgentMessage 经 convertToLlm 过滤转换<br/>UI 专用消息可进会话记录、不进模型上下文"]
    CV --> LLM["调模型（带工具清单）"]
    LLM --> Q{"回复带工具调用？"}
    Q -->|"带"| PRE["beforeToolCall 钩子<br/>参数校验后、执行前，可拦下调用"]
    PRE --> EX["工具默认并行：逐个预检后并发执行<br/>terminate: true 须整批一致才生效"]
    EX --> POST["afterToolCall 钩子（可改写结果）"]
    POST --> W["toolResult 按模型给定的原始顺序写入会话"]
    W --> LLM
    Q -->|"不带（最终回答）"| STOP["shouldStopAfterTurn / FinishTurn<br/>宿主决定继续还是收尾"]
    STOP -->|"继续"| IN
    STOP -->|"收尾"| FIN["回合结束"]
```

几个关键设计，按数据经过的顺序说。内外两种消息类型，一道转换边界：agent 内部用 `AgentMessage`（可以是应用自定义类型），模型只认识标准三种，`convertToLlm` 负责过滤转换——UI 专用的消息可以进会话记录但不进模型上下文。工具执行默认并行：先逐个预检，再并发执行，事件按完成顺序发，但写进会话的 toolResult 按模型给定的原始顺序排列——漏了这个约定，上下文重放就对不上。决策点全部外露为钩子：`beforeToolCall`（参数校验后、执行前，可拦下调用）、`afterToolCall`（执行后可改写结果）、`shouldStopAfterTurn` 和 `FinishTurn`（回合结束后由宿主决定继续还是收尾）。

提前收尾有 terminate 约定：工具结果可带 `terminate: true` 表示"这批工具执行完毕不用再问模型了"，整批一致才生效，混批照常继续——防止误触发。中止也照顾循环的完整性（commit id: 4438c5）：工具批次执行途中收到中止时，循环不再提前停止——还没轮到的调用由准备阶段在工具查找与 `beforeToolCall` 之前直接返回 "Operation aborted"（`packages/agent/src/agent-loop.ts:620-629`），每个剩余调用都拿到 start 事件、end 事件与错误结果，钩子不会被问询注定不跑的调用；会话记录里工具调用与工具结果因此保持一一对应，恢复重放不会对不上。

API 分高低两层：`agentLoop()` 是纯函数式的低层循环，`Agent` 类是高层封装，消息处理作为屏障（等处理完才进工具预检），还管 steering/follow-up 队列。应用想加自定义消息类型不用改库——TypeScript 的 declaration merging 给 `AgentMessage` 联合类型补一个成员，运行时行为在 `convertToLlm` 同一处实现。

durable 的任务阶段（phase）调用在循环外又包一层：每次"调模型、执行工具、提交决策"是一个阶段，阶段结束时的决策（继续、等待、睡眠、完成、失败、中止）原子落库——循环就这样接进了持久化主轴。

```mermaid
flowchart LR
    P0["阶段开始"] --> P1["调模型"] --> P2["执行工具"] --> P3["提交决策（原子落库）"]
    P3 -->|"继续"| P1
    P3 -->|"等待 / 睡眠"| SLP["睡眠：checkpoint 持久<br/>宿主时钟或宿主唤醒到点恢复"]
    P3 -->|"完成 / 失败 / 中止"| FIN["任务终态"]
    P3 -->|"工具交接 handoff"| HO["重置条目先于排队项写入<br/>回合在新上下文继续"]
```

工具交接（handoff，一个工具控制声明"接下来换一份新上下文继续执行"）与终止的先后也定了规矩（commit id: 38ff99）：交接的重置条目先于所有排队项写入（`packages/durable/src/harness/generation.ts:730`），排队的写入与被选中的 steering 消息因此落进交接后的新上下文，而不是丢在旧的一份里；回合在新上下文继续运行。请求模型时的思考档位也进了持久记录（commit id: d5b3de）：任务检查点新增可选的 `thinkingLevel` 字段（旧版本的检查点没有它），durable 在发出请求时把这一档记到助手消息上——与 agent-core 循环的行为一致，恢复重跑时能看到"当时要的是哪一档"。

这个控制有了第一个模型侧的入口（commit id: ab1208ca0，ERNDL-1681）。p4 的 harness 提供一个只有模型能调的 `handoff` 工具（`callers: ["model"]`）：模型判断上下文快要被细节淹满时，交一段自带收尾的延续文本——目标、现状、已定决策、未决事项、相关文件——回合结束后同一对话从零上下文、以这段文本为第一条消息继续，转录原样保留；较早的条目在 Code Mode 里仍可搜索引用，转录里的交接位置以已提交的标记展示。工具在 durable 的强转之前先自查参数（null 这类标量不得变成整份新上下文），交接本身没有独立写入——控制由 durable 在回合结束时统一应用。

durable 给一次运行的"能进行多久、怎么续、什么时候拒"各定了一条规矩。回合上限存在会话上：`agent.maxTurns` 与模型设置一样由子会话与分叉继承（`packages/durable/docs/spec.md:556-599`），一次运行的工具轮次超过它就以 `runFailure` 结束，宿主从 `pi.live.runFailure` 得知原因——带坏工具的运行不会无限转下去。续跑有正式入口：`{ type: "continue" }` 提交（`packages/durable/src/types.ts:573`）让空闲会话不带用户消息、就着现有上下文继续运行，回合额度重新计满（`spec.md:381-388`）；它从不排队，运行中再提一个 continue 直接抛 `ConversationBusy`，答案已经给出后再提则无事可答、不发模型请求就结束（示例 `packages/durable/test/examples/33-turn-limit-and-continue.ts`）。失败重试的退避也带上了自己的起点（commit id: edd7b0707）：`generation.retry` 与压缩状态的 `retry` 在到期时刻 `at` 旁边记下安排时刻 `from`——中途加入的客户端连上时能看到这段退避已经过了多久，此前只有 `at` 一个数，新来的观者无从知道等待过半还是刚开始。`pi.live` 随此升到版本 4，旧版本存的退避取 `from = at`。

不想让一次输入意外启动运行的宿主，可以给输入标 `whenIdle: "reject"`：会话没有运行时以 `ConversationIdle` 拒绝且不写任何记录（`spec.md:2865`、`:2880`）。会话忙时输入的去向由 `whenBusy` 三档决定（commit id: 4cc55cd03）：`"steer"` 插进当前运行或被拒绝；`"followUp"` 排队，等当前运行结束后启动下一次运行——一个已回答、还在等 `afterRun` 任务的运行仍算忙，这种输入就排在它后面；`"reject"` 以 `ConversationBusy` 拒绝且不写记录（`packages/durable/docs/spec.md:3177`）。两类排队项各带一个放置粒度：会话设置 `steeringMode` 与 `followUpMode` 取 `QueueMode`（`"all"` 或 `"one-at-a-time"`，默认后者），决定一个边界每次只放第一条排队项还是全部放完（`packages/durable/src/harness/types.ts:290`、`packages/durable/docs/spec.md:544` 的默认值注释）。准入也可以放进宿主自己的事务：`Conversation.submit(tx, draft)` 在调用方的提交里完成准入并返回提交 ID（commit id: cc9c52），宿主的校验、业务写入与"这次输入已受理"要么一起持久、要么一起不持久；准入必须发生在该提交第一次写表之前、每个提交至多一次，违者在所有路径上抛 `ReadAfterWrite`，别的会话或包装过的事务一律拒绝。

中止时排队输入的去留也有显式选项（commit id: e67aa1）：提交时带 `onAbort: "keep"` 的输入在 `Conversation.abort()` 与中止级联后留在队列（`packages/durable/src/harness/types.ts:106` 的字段、`packages/durable/src/harness/inbox.ts:175` 的过滤），下一条输入放置它、由那次运行应答——与任务失败后 `afterFailedRun: "keep"` 保留队列走同一条规则；`Submission.abort()` 仍然撤回它。旧版本 Harness 读到这个可选字段会忽略并撤回，格式向前兼容。

中止的应答随后带上了它撤走了什么（commit id: 4c6a5711b）：`Conversation.abort()` 的答案列出被撤回的输入（判定在标记运行的那次提交里做出，调用方取回时不必与队列抢时序；`onAbort: "keep"` 的条目不在其中）；取回的复制只在真正需要它的那个调用点发生——此前的撤回路径条条复制、绝大多数被扔掉（commit id: 60391fb84）。p4 的停止按钮接住这份答案（commit id: a4aa1bfc7 起，64e0c45db、0de777136）：一个人按 Stop 撤回整条队列时，各人自己排的消息回到各人自己的输入框草稿（按排队顺序，与 Edit 的行为一致）；subagent 报告、别的 agent 的消息、插件的通知这类非人输入带 `onAbort: "keep"` 提交——没人能替它们重发，Stop 就让它们留在队列、下一条输入放置。草稿侧随后改为跟随状态（commit id: 0de777136）：composer 此前在队列变化时问一次 `returns`，两个时机都赶不上就再也问不到；现在 `returned` 是从 worker 的 Durable 文档跟随来的列表（每对话一条 follow），每条新到的撤回消息入草稿一次。

生成阶段的钩子表也补齐了（`spec.md:3294-3300`）：`afterTool` 对每个工具任务的结果走替换链（`spec.md:3371`），`afterTools` 与 `afterRun` 是全体观察者，`beforeCompact` 以第一个作出的决定为准。钩子清单里又添了一层（commit id: d280e1，PR 11619）：`beforeProviderRequest` 在 pi-ai 把请求翻译成某个厂商的格式之后、真正发出之前触发，钩子可以整体替换这一次的请求体（`packages/durable/src/harness/types.ts:975-984`，挂载点在 `generation.ts:295`、`:669`）。

它与 `beforeRequest` 分属两层——后者在消息层动对话内容，前者在请求体层动厂商自有格式，比如 Anthropic 的 `thinking.display` 这类 pi-ai 参数里没有的字段；请求体的形状随 `model.api` 变，钩子要先看 API 类型再动手。替换只对本次请求生效，同一次尝试内因网络错误重发时会拿新请求体再过一遍钩子链。模型调了清单之外的工具、或运行时解析不到实现时，这次调用以带 `tool_unavailable` 诊断的错误工具结果收场、运行继续，模型可以对错误作出反应（`spec.md:966-969`）。`afterRun` 能在运行答完之后以 `runEndTask` 申请持久任务（commit id: 7e15f9）：答案先提交、输入先结算，生成阶段才在 finish 阶段把这些任务作为子任务创建、在 drain 阶段等它们到终态——`pi.live.run` 因此在它们结束前保持忙碌，Stop 连它们一起中止，崩溃后照常恢复，排队的输入要等它们结束才投递。

钩子与任务读历史有了不随压缩变化的基准：`HookApi.entry()`/`entries()` 与 `TaskRuntime.entries()` 读会话的原始提交历史（`spec.md:2151-2152`、`:3316-3317`），压缩从不改动条目序列，以条目 ID 为界的区间在压缩前后、重跑时读到同样的内容（`spec.md:3414`）。

输出文件的写入失败不再击穿进程（commit id: 943a99）：pi 把没完整展示给模型的输出（截断的工具输出全文、二进制 MCP 资源、代码模式脚本展示的图片）写成系统临时目录里的文件（`packages/coding-agent/src/utils/output-files.ts:3`），流式写入的打开与写入失败（磁盘满、配额、临时目录不可写）此前是未捕获异常、直接结束进程；现在失败以流事件到达，第一个失败丢弃文件、`close()` 报告原因，输出管道照常收尾。`!` 命令未保存输出文件的回退路径也修正了（commit id: 820992），重建的输出跟随 ctrl+o 的展开视图（commit id: 0ab23c）。

## 特色模块

以下几个包各自固定解决一个问题，是 pi 的特色项，也是它作为一套可复用库最独特的部分。

### pi-tui：终端界面与差分渲染

pi-tui 是支撑 `pi` 全部交互的终端 UI 框架。核心抽象小到一句话：组件就是"给我宽度，还你若干行文本"——`render(width): string[]`，可选加键盘、鼠标、缓存失效三个方法。终端界面卡顿的根源是终端 I/O 慢，全屏重画会闪，所以它的特色是差分渲染：每次刷新只重画变化的行，所有更新包在"同步输出"控制序列（CSI 2026）里让终端把一帧当原子操作呈现。一帧从头到尾经过三棵结构、三种成本：

```mermaid
flowchart LR
    COMP["公开的组件树<br/>长存有状态"] -->|"每帧"| LAYOUT["内部布局树<br/>每帧重建：每个盒子的位置、裁剪区域<br/>纯几何计算，便宜"]
    LAYOUT --> RENDER["叶子组件渲染<br/>Markdown / 文本 / 图片<br/>按内容和宽度缓存结果，中等"]
    RENDER --> PAINT["落屏<br/>只写变化的行，最贵"]
```

三件事配在一起：布局便宜（每帧重算）、渲染昂贵（叶子缓存）、落屏最贵（只写变化行）。任何频繁刷新的界面都适用这套成本分层。流式输出是"渲染昂贵"这一层压力最大的场景：write 工具每来一段增量，已经稳定的前缀行会被重新做语法高亮；一条正在流式生成的助手消息，整条 Markdown 每帧全部重渲染。pi 的做法是让每一层各自记住上一次的结果（commit id: 0f21a3，修 #10971）。`CodeHighlighter` 由每个拥有者（write 行、codemode 渲染器）各持一个，核对代码文本、语言、全局主题、已注册语法数四项都没变就直接还上次的高亮——语法数这一项是因为延迟加载的语法到达后会改变嵌入代码块的高亮结果，而渲染器自己分不清"主题变了"和普通重画（`packages/coding-agent/src/modes/interactive/theme/theme.ts:961-975`、`packages/coding-agent/src/core/tools/renderers/write.ts:33`）。

`Markdown` 组件把上一次渲染的顶层块按源文本为键弱引用地存着：流式时只有最后一块在变，重渲染只处理那一块，resize 后也能复用（`packages/tui/src/components/markdown.ts:296-300`）；含引用链接定义的文本除外，同一段源文本会因定义位置渲染出不同结果。助手消息组件按（内容类型，序号）复用上一次的 `Markdown` 实例，流式时只 `setText` 不重建组件（`packages/coding-agent/src/modes/interactive/components/assistant-message.ts:123-130`）；`Text.setText()` 收到相同文本直接返回，折行结果保住（`packages/tui/src/components/text.ts:25-28`）。这些块缓存都持弱引用，只为流式、resize 这类突发的连续重渲染服务，事后可以被回收。

主题从终端自己的前景/背景/ANSI 调色板推导整套配色（OKLab 亮度、WCAG 2 对比度），启动不等待——界面先以灰度跑起来，颜色应答到了再上色。退出有一道保底：TUI 会给终端打开鼠标上报、焦点事件、括号粘贴、Kitty 键盘协议、备用屏幕这些模式，正常 `stop()` 会逐一关掉；进程没走 `stop()` 就退出（抛了未捕获异常、被 `process.exit` 直接结束）时，注册在进程退出上的回退会同步写出这几项的重置序列（`packages/tui/src/tui.ts`，（commit id: 9df819））——否则用户回到 shell 会发现鼠标滚轮在打乱码、粘贴的文本多了首尾标记字符。

全屏模式的滚动也算了账（commit id: b7bb7c）：每个滚轮事件（至多每秒 60 帧）此前从空缓存重建整份转录文档——帧成本与文档长度成正比；现在按视口增量计算，帧成本只与屏幕大小成正比。内容帧的节奏随后改成自适应（commit id: daedfce41）：改变内容的帧按"最近 5 帧渲染成本的中位数的 2 倍"取间隔，夹在 16 到 100 毫秒之间（`packages/tui/src/tui.ts:723-728` 的常量与注释、`:1304-1313` 的 `getRenderInterval()`）——中位数忽略单次慢帧（GC 暂停、窗口缩放），长转录的渲染最多占约半个核，100 毫秒的上限防止慢帧率落后于流式文本；滚动、选中这类视图变化不等这个间隔，仍按 16 毫秒的最小值立即渲染（`:730-731` 的 viewChangeRequested）。TUI 绘制期间还有两类输出被治理：包管理器运行 git 与 npm 时输出直接接到终端（`stdio: "inherit"`），`/reload` 之类的安装刷新会把命令输出画到界面上，现在改为捕获（commit id: b513b6）；两处残留的直接写终端（changelog 解析警告）改为静默返回（commit id: ac78a6）。挂起信号也接回了终端所有权（commit id: e4f50d、3107a58d）：外部 `kill -TSTP` 此前直接挂起 pi 但不恢复终端——回到 shell 后鼠标跟踪与 Kitty 键盘协议还开着，鼠标一动就是乱码；现在外部 SIGTSTP 走与 Ctrl+Z 相同的路径（新的 `TUI.setSuspendSignalHandler()`，TUI 停止时移除监听，之后拥有终端的子进程正常挂起），`fg` 恢复后重画。

停掉 TUI 之后的退出先把 stdout 写完再结束进程（commit id: 7c0588）——还没写完的输出不再丢。选择器的搜索交互修了两处（commit id: 37b74c、5bcf370a）：`/login` 与 `/logout` 的候选搜索选中最佳匹配；搜索过滤之后按方向键移动保持住选中项。Tab 菜单里补全绝对路径时按 Enter 不再误提交（commit id: 9a7cfb）。编辑器历史的去重语义是：已存在的提示被移到最前而不是重复插入（等价 zsh 的 `HIST_IGNORE_ALL_DUPS`）——提交过多次的同一条提示只保留一份，位置是最近一次（commit id: 06a203）。此前的 `addToHistory`（`packages/tui/src/components/editor.ts:433`）只跳过与最近一条相同的输入，树导航用 `populateHistory` 重放整条分支时每条提示都会重复入栈，并挤掉 100 条上限里的旧记录。撤销栈也给内存定了上界（commit id: 0bad8ee51）：编辑器与输入框的撤销历史最多保留 1000 步（`packages/tui/src/undo-stack.ts:2` 的 `UNDO_STACK_LIMIT`）——远超一次编辑会话会到达的量，作用是封顶内存占用。

渲染侧补了三处：语法高亮主题加了默认格式器（commit id: 562da7），未被任何语法作用域覆盖的标识符、运算符、标点此前不发出前景色、继承终端默认色，在"深色终端配浅色主题"这类组合下变成浅底浅字，现在普通文本用主题的 `text` 颜色（`packages/coding-agent/src/modes/interactive/theme/theme.ts:891`）；扩展在输入处理之外改写编辑器文本（`ctx.ui.pasteToEditor()`、`ctx.ui.setEditorText()`）后立即请求重绘（commit id: 8c1afa），不再要等下一次按键才可见（`interactive-mode.ts:2855`、`:2859`）；bash 工具在"一行短输出后跟一条超长行"时不再显示为空（commit id: 9e9609）：`truncateTail` 的字节边界条件改为只要尾部剩余字节为正就保留该行尾部，快照在裁剪结果全为空白时退回未裁剪的尾文本，提示文案改用 `startLine`、不再声称显示的是最后一行（`packages/coding-agent/src/core/tools/truncate.ts:206`）。

两处逐帧的小成本也照着长会话的性能画像清掉了（commit id: 8577533cf）。`visibleWidth` 的宽度缓存从 512 条扩到 4,096 条——ASCII 与制表符走快路径不进缓存，非 ASCII 行宽靠它记；长转录在重排（resize、Ctrl+O、换主题）时一次要测量数千条这样的行，512 条配"最旧先逐出"的淘汰意味着一轮测量还没轮回来、早先的条目已被逐出，整轮全部重测。缓存键是组件本来就持有的显示行，多留的内存至多几 MB。页脚的会话名查询此前每帧从后往前翻全部条目找最近一条 `session_info`，无名的会话一条都没有，每帧都翻到底（4,500 条的会话约占帧时间 0.5%–0.7%）；答案现在与条目数组及其长度一起缓存，条目只会追加、弹出或整体替换，后续调用只翻新增部分。

### chord：应用组合运行时

chord 解决的问题：一个功能（比如"显示 agent 正在做什么"）要同时活在多个环境（后台工作进程、终端 UI、远程网页），怎么把一个插件拆成几瓣、各瓣放进各自该在的进程、还能互相调用同步状态。现在的实现（chord2）是契约、对象、单元、根、插件、热重载，连接方式有内存、IPC（进程间通信）、WebSocket（双向长连接协议）三种链路。核心积木是复制状态：生产方在被跟踪的状态对象上改数据并发布，改动记成基于路径的操作批量发出，调用方收到完整不可变值或增量，更新包在事务回调里——和 durable 的提交是同一条纪律。供应链纪律：打包器"从不安装依赖、从不执行包的生命周期脚本"，外部依赖一律外置，加载时由宿主解析。

契约与消息的 schema 走 pi-schema（commit id: be039f）：每个契约只编译一次、数据缓存在 WeakMap 里（`packages/chord/src/contracts/contract.ts:138`），契约描述用 pi-schema 的构建器写成，帮助函数是构建器之上的短别名、保持契约指纹时的形状不变（`packages/chord/src/contracts/schema.ts:1-3`）。切换的硬约束是线上数据不能变：契约指纹（fingerprint，契约 JSON 的哈希）与已存数据逐字节一致，用旧 TypeBox 代码写出的 store 直接能读。两处行为随之改变（`packages/chord/CHANGELOG.md:42`）：补默认值与去掉未知字段此前只对 TypeBox 构建的 schema 生效，现在按形状对任何 JSON Schema 生效；`format` 不再参与校验、只作注解——`str({ format: "email" })` 接受 `"nope"`，要查格式在 handler 里自己查。

"被跟踪的状态"的监听一侧在 2026-10 下旬收敛成两个接口（commit id: a2fd25、5e106ab、42cb822）：`Watchable`（`packages/chord/src/watch.ts:37`）是"可以监听的值"的通用契约——当前值加一个 `watch(context)` 方法，返回的句柄先吐当前值、之后每个变更一帧；`NativeWatchable`（`watch.ts:48`）是进程内版，值可以是任意对象（错误和函数都行），变更按对象身份判断、不走差量操作。两套句柄的生命周期只有一份实现（`Watch` 与 `NativeWatch`，`watch.ts:263`、`:293`），结束原因枚举得清清楚楚：主动停止、监听方取消、源被废弃、源关闭、监听器抛错、源失败（`watch.ts:16-30` 附近）；durable 的监听改用这套共享实现，不再各写一份。

监听方处理不过来也有安排：`Watch` 的监听器还在忙上一次回调、或尚未启动时，后续帧排队进 `PendingOps`（`packages/chord/src/delta/pending.ts:51`）；积压超过 `MAX_PENDING_OPS`（10,000 条操作，`pending.ts:12`）后，队列里只留一条"用当前值整体替换"（`PendingTake` 的 `replace` 分支，`pending.ts:9`）。监听器空出来时只收到一次调用——最新值加折叠后的操作（溢出过的就是整体替换），此前"积满 100 帧并成一帧"的粗做法被它取代。进程内的 `NativeWatch` 不走这套排队，另收一个可选的 `replace()`；durable 侧的事件流保持顺序，文档、视图与任务图的监视做折叠（commit id: d8d999）。配套两条让"增量"更便宜：`appendText` 给字符串追加一条廉价的追加操作，durable 的部分提交从"重新赋值整条字符串"改为追加（commit id: da412b）；chord 的追加操作持有自己的文本切片，副本不再让整条持续变长的字符串留在内存里（commit id: f715a1）。

一份提交落库之后、各方看到之前，还有一条发布路径要定：谁先看到、谁后看到、观测自己坏了怎么办。这条路径的引入点在提交被存储承认的时刻，发布由 Session 在存储回执之后按行序执行，存储还可选地提供自己的作用域让发布的标记与批次一起写入（`packages/durable/src/types.ts:1349-1353`）；路径的形态早期由 `adopt` 回调承担（commit id: 8b0cae），接口换成多批 `receive` 后落位到回执之后（commit id: e5c618）。遥测事件、durable 自己的观察者（文档监视、会话视图、任务图、调度器、等待）与宿主 `subscribeCommits` 的派发（晚一个微任务）都在这一处发出，赶在提交触发的每个等待与中止之前——监听方因此不会碰上"注册晚了、错过了开头"的问题；被存储拒绝的提交在会话判死之前也先发布，抛错的遥测适配器记为 `host_error` 而不是让提交失败——观测通道自己坏了，不该连累业务提交。

变更的形状对应另一问：监听方怎么知道"源没了"？chord 的 watch 监听器收一个变更对象 `{ value, ops, retired }`（native 版只有 `{ value }`），源的废弃从"监听到此为止"变成变更里的一个标志——关心这件事的监听方照常收到最后一帧，不需要另设通知通道；durable 的文档监视跟随文档的地址，任务文档的监视在其废弃调用之后结束。watch 之下垫了一层同步观察者（`observeDoc` / `observeConversation` / `observeTaskGraph`），上面的监视都建在它们之上。

失败本身也是一次变更——这是 watch 词汇的最后一个统一（commit id: 5f312d）：监听器收到的调用带类型标签，正常变更 `{ kind: "value", value, ops, retired }`，失败 `{ kind: "failed", error }`；可恢复的失败不关监听，下一个值照常到达，只有不可恢复的失败才以对应类型的 `WatchEnd` 收尾，被中止的上下文以 `aborted` 结束。durable 一侧的观察者与报告随之共用同一套形状：观察者收 `advance(call, ctx)` 与 `end(end)`，报告带 `report.kind` 与 `report.error`，`subscribeCommits` 更名 `observeCommits`，`session_failed` 更名 `storage_failed`，压缩失败与压缩状态标明各自的触发者，文件监视以 `stop(ctx)` 结束——两套系统一套词汇，监听方不必为"值、失败、结束"各学一种回调形状。存储格式不变（pi.live 版本 2 带迁移）。监听的起点随后多了一条等待规则（commit id: e28c08745 起，ERNDL-1797）：`watch()` 对"还没有首个值"的源等待而拒绝——没有初始值的 JSON 源、或首个值到来之前就失败的源，监听跟随它直到有值，只有源结束或上下文中止才结束；失败后来又拿到最后值的源会唤醒等待中的监听，等待中的监视只在拿到最后值或移动到已结束的链时重查一次。`watchStore`、`useWatch` 与 `TuiScope.watch` 因此看到的是会自愈的成员——列表独自从头跟随的监听会一直重试；原生源保持拒绝、行为不变。

会话历史的读取也有了自己的窗口形状（commit id: f3255d）：`ConversationView.entries` 是感知分叉历史的窗口，带 `before` 指针；`conversation.watch(ctx, { from, min, max })` 与 `observeConversation` 收的就是这个窗口，`ConversationTranscript` 再把窗口合并进客户端的转录——带缺口标记，`loadEarlier` 向前加载、`fillGap` 补缺口、`resume` 续接。此前客户端要自己从提交流里拼会话历史，现在"取一段历史"与"监视一段历史"用同一套窗口参数表达。运行没能给出答案时，`pi.live.runFailure` 说明原因。旧的 `watchEvents` 事件通道整个移除，迁移指南写在变更日志里。

chord 的下一代（Chord v2）在同一个包里重造，如今已是包根的全部内容：入口 `packages/chord/src`、导出名 `@earendil-works/chord`；v1 已连同它的测试与文档从包里整体删除（commit id: ed4f48），还停在 v1 上的应用改为固定使用 npm 上的旧版本 `@earendil-works/chord@1.5.0`；它仍是实验品——每个切片都会改 API（commit id: 93029a）。它要解决的问题是**重载不重启**：插件的新代码在运行中的应用里接管，宿主（host，一个逻辑身份加一个世代号）继续活着，数据、打开的连接与进行中的工作尽量保住；重载是显式动作，保存文件不触发。设计规则收在 `packages/chord/docs/design.md`（决定的来龙去脉在同目录 decisions.md，切片计划在 slices.md）：每样东西恰好有一个属主对象，数据由属主持有、规则由属主的方法执行；工厂只声明、由 Chord 激活；操作系统级的资源只由拥有它的对象打开与关闭，别的插件要经属主的方法；一次调用出错的样子就是"断线"——不设请求号框架，引用由持有方自己重新拿。与 durable 的一致是明文规则：凡是 Chord 与 durable 解决同一个问题的地方（提交、行、加载、存储错误、监听），用同一套规则与机制。

已经建成的切片里，两块最能说明方向。一是 durable 的存储搬到了 v2 的 store 上（切片 6b，（commit id: 14b4c5））：`StoreStorage` 过 durable 的存储一致性套件，store 因此有了属主命名与认领、单一 ID 分配器、三档历史（none / latest / rewindable）与按时间点读取、归档修订与批量应用；持久化任务以"记录加状态"存进属主的 store，重启时作为 durable 任务接续，中止也持久化；`self.follow` 把 durable 的同步观察者当作 Chord 的数据源。二是注册表（切片 8，（commit id: 6eb99a））：`defineRegistry` 发一个共享令牌，每个宿主只有一个提供方（`host.serve(R, { compose, accepts })`），贡献可以来自插件的一瓣（facet）或宿主生命周期对象，按变更批次惰性组装，失败的条目出局、保留上一份好值，旧版本读者经 `accepts[old].value` 映射；`host.root` 给对象之外的代码一个调用作用域，在 settle、中止、关闭时封存。

表的所有者随后可以把表装进内存（commit id: faab782e0 起，ERNDL-1354）。此前读数据只能走 SQLite 查询，无法同步读内存；现在工厂里用 `self.cache(table, spec)` 声明缓存（spec 声明缓存哪些列、可选 `where` 过滤、`intern` 文本列、普通索引与有序索引，`packages/chord/src/store/cache.ts:86-99`），激活时在提交队列里一次性加载全表，之后由提交步维护：步内先记下提交会改的键，写完再把每行的最终值读回——让数据库决定存储值，避免第二套求值器（`packages/chord/src/store/cache-step.ts:1-8`）。变更在 `COMMIT` 之后按队列顺序被内存采纳，同一后端事务的多个提交经组内 overlay 保证步间读数一致，回滚组的 overlay 直接丢弃。每个缓存带行级监听，`self.subscribeCommit` 给所有者一个按提交为单位的喂入口——一次调用拿到该提交改动的全部缓存，跨表原子可见（`packages/chord/src/host/attempt.ts:780-791`、`cache-commit.ts:1-5`）。同一 attempt 的缓存共享一个 interner（键值与索引值各只存一份字符串）和一条提交馈送；`where` 让缓存只保留满足条件的行，离开条件的行随之离开缓存。一次有个插曲：曾做过"只被持有一次的 intern 值只存编号"的内存优化，实测几乎每个被 intern 的 id 都被多处共享，优化反而多付一条 UUID 字符串，被撤销（commit id: 69c17679a）——区间内唯一一次 revert。

切片 11 到 13 把 web、终端、主题与应用骨架补齐（commit id: 5bc414、9823079a、072e413b）。web 表面：启动时从应用入口构建 base bundle，按内容哈希命名、永久服务；插件脚本各自注册再合并成一份，`WebScripts`/`TuiScripts` 展示当前集合；`startPage` 自带连接循环；插件可原地重载，新 base bundle 出现时整页重载。React 绑定五个：HostProvider、useHold、useWatch、useRegistry、useRefState。终端表面：`startTerminal` 的启动器支持令牌文件或设备配对登录，应用的终端代码固定运行在一个沙箱子进程里——用管道、空环境、`--permission` 不授予任何东西、无 SQLite、内置白名单、进程冻结；复制、打开、附着都要确认。

主题成为注册表：每个属主一份 ThemeChoice，页面上是 CSS 变量、终端里按角色配色，插件构建可带 CSS modules。应用骨架走 `/app` 子路径（`packages/chord/package.json:79-82`）：`startApp` 与 `startWorker` 的固定布局、worker 种类、AppInfo/WorkerInfo；会话凭据三选（哈希令牌、滚动 cookie、bearer 令牌），属主走一次性链接、属主令牌文件或设备配对；文件按宿主分目录、有序分块上传；HTTP 默认拒绝，只有显式声明的公开路由与套接字对外。插件模型配套（`packages/chord/src/node/plugins/plugins.ts:146` 的 `createPlugins`）：插件导入的是应用的带版本 API——未列出的版本、其他种类的模块、混合版本与直接导入 Chord 本体都被拒绝；插件之间按根内相对路径或跨仓按包名（npm 或 git 固定版本）引用；必需根、单文件插件、从 git/npm 安装、带替身（stub）件的测试入口各有规矩，作者文档在 plugin-authoring.md。

v2 的功能面在切片 11-13 之后继续扩展。查询上，`self.query(table, q, limit)` 让对象查询自己的表：对象上线前执行一次，之后每个触及该表的提交在 commit 步里再执行、只发布增量结果，插件重载时以最新查询结果替换对象（commit id: 243993）。界面上，应用套件补了消息与语言（i18n）：`defineMessages(命名空间, 目录)` 返回类型化的 `t()`，第一个目录给其余目录定类型——缺键、未知键、参数不对都是类型错误；`Translations` 注册表按贡献者收目录，每个命名空间加语言一份，缺键沿语言链（`pt-BR` 落到 `pt` 这类）向下回退；`LocaleChoice` 在服务端给每个主体记一份语言选择，页面与终端都跟着实时切换（commit id: 3d11c3）。健壮性上：要等对端回应才知道失败的错误改为立刻上报，不让调用方空等（commit id: 5bd014）；worker 链路在设备睡眠或断连后自动恢复（commit id: 9f7d90），macOS 与 BSD 上残留的过期 worker 锁文件在启动时清掉（commit id: 7aed50）；`invalid`/`forbidden` 错误值有了导出，页面状态在插件重载后保留（commit id: 8f9446）。

仓库顶层多了 `apps/p2`：Pi Mobile on Chord v2，从 pi-private 仓库一次性导入（commit id: 05dc8d）。README 的警告写得很直白：这是原型、很快会删，数据格式与 API 随时变，不要依赖它（commit id: 250115）。p2 是 v2 的第一个真实用户，也反哺了基础件——pi-env 守护进程的管道进程操作就是它带出来的（见"持久化与恢复"一节）。

依赖模型已随切片 7a 建成（commit id: 339847，决定记录见 `packages/chord/docs/decisions.md`），它回答的问题是：A 引用了 B，B 的提供方没了或换了版本，A 现在算什么状态？答案是**未绑定**——引用的生命期可以长于它的提供方，提供方缺失、或版本不匹配时，引用处于未绑定（unbound）状态、等着名字出现（失败原因多了一种 `failed { waiting }`，本地与远端一律如此）。一次尝试在自己的依赖全部存活之前停泊：没有计时器、不退避，依赖的每次状态变化都唤醒它，`readyTimeout` 只对自己的步骤计时——"启动死锁"因此消失，请求只等宿主的发布，加载在宿主生命期对象的最初一批结果上就解析。getter 穿过等待、直到自己的 readyTimeout 到点；注册表的读者本身就是等待中的依赖，每个可用值都会唤醒它，参与组装的贡献离开时上一份好值随之丢弃。未绑定的 hold 计入保活、也会被撤销；重试把失败逐个转交给阻塞者（线路上带操作 ID 与已访问清单，每个操作只传一次）；"依赖截止时间"整个取消，远端尝试改为报告 `parked_long` 诊断。整个过程画出来是：

```mermaid
stateDiagram-v2
    s0: 停泊（等依赖存活）
    s1: 运行
    s2: 失败
    [*] --> s0: 尝试发起，依赖未全部存活
    s0 --> s0: 依赖状态变化唤醒，再检查<br/>无计时器、不退避
    s0 --> s1: 依赖全部存活（readyTimeout 只计自身步骤）
    s0 --> s2: failed { waiting }（本地与远端一致）
    s1 --> [*]
    s2 --> [*]
```

另一项决定换了词汇：placement 改为 hostAddress（commit id: 5ec241）——每个 `remote()` 类型都必须声明宿主地址（类型与声明两级报错），"在这里"由地址单独决定，没有地址的宿主拒绝服务远端类型，hold 在线路上始终携带地址。

排期中的切片 7b（重载搬进内核）与 7c（Node 侧插件组件）已建成（commit id: 4b535d、a14cdf90），"重载不重启"从内核规则到磁盘目录打通了。7b 的 `host.reload(facets, ctx, { failed })` 走固定的四段：先 staging（预演）——每个插件的新代码在"只记录不激活"的模式上各执行一遍，把要新建的对象、要改的规则记进各自的暂存表，不碰任何真实资源（`packages/chord/src/next/host/staging.ts`）；某个插件的新代码失败，保留它的旧代码、把依赖它的变更插件一并回退，重新预演直到收敛——这就是"全有或全无"的来由。预演通过后一次批量提交生效（`host.ts:611-634`），再逐个对象定去向：没在运行的重试创建、运行中但涉及操作系统资源或存储迁移的重启、其余原地换上新实例（`object.ts:717-722`），最后汇报结果。重载彼此串行；提交之后的取消不会回滚提交，错误里带 `committed` 标记说明哪些已生效（`host.ts:814-822`）。这次重写同时删掉了 member-source 与 keyed-members 两层旧间接层（约 489 行），引用直通对象实例成为唯一间接层。

7c 解决的是"插件从哪来"：Node 侧新增插件组件（`packages/chord/src/next-node/plugins/`）。插件随后整体改成了"仓库里的一个文件夹"（commit id: cdce7438e 起，ERNDL-1542，决定名 "A plugin is a folder of a repository"）：发现时列出每个根、只读 `package.json` 文件——根自己的 `package.json` 带 `chord.plugins` 清单的就是一个仓库，插件是清单列出的文件夹（路径、glob、`!` 排除各可）；不带清单的仓库本身是一个插件，facet 文件放在顶部或 `src/`；顶部名为 `@scope` 的文件夹按 `node_modules` 的方式收纳仓库。插件以它在仓库内的文件夹路径为名（如 `acme-suite/polls`），多个根都提供同名插件时先声明的根胜出；依赖取 facet 文件往上最近的 `package.json`，安装一次在该文件的 install top；插件之间永不重叠（根套在另一个根的插件里时保留先到者），发现全程不解析、不运行任何插件代码（`packages/chord/src/node/plugins/discover.ts:1-8`）。依赖的打包规则沿用 7c 原则：`dependencies` 打进 bundle，`peerDependencies` 视为宿主已有、不重复打进，`"chord": { "external": [...] }` 指定保持外置、加载时由宿主解析的包；p2 与 p4 的全部内置插件随后合并成一个仓库（`plugins/package.json` 的 `chord.plugins` 写 `["*"]`），名字带 `p4.<plugin>` 这样的仓库前缀（commit id: 91a775866）。`plugins.load` 逐个构建并求值，失败的单个插件进 `failed` 列表、不阻塞其余插件；`plugins.reload` 对内容未变的插件复用原对象（内核只做纯替换），构建失败的插件以旧代码传入并上报失败，让内核的收敛规则看得见（`plugins.ts:230-268`）。配套的文件监视只标记不执行：插件代码待重建、依赖待安装、插件集合有变、宿主基础代码待重启，四类标记各带代数，防止上一轮监视的清理误伤新一轮变更（`watcher.ts:17-22`）。

**插件的名字改由 `plugin()` 声明，内置插件从此住一个仓库。** 此前插件的 package.json 既是清单又是名字来源；现在 `plugin("<name>")` 是唯一的声明入口——每个声明出来的 kind、能力、错误 id 都从这个名字派生前缀，`/v1` 不再导出原始的 definer（commit id: 12c144b1e、e2b34a91e）。名字的形状有硬约束：`plugin()` 造的名字必须是 kebab case（小写字母数字、无下划线、无连跑短横线、两端无短横线），违规在声明处直接拒绝，视图 id 的校验模式跟着这份规则（commit id: f978c1a78）；更底层一处，受限名字符集定为 `[a-z0-9@/._-]`——`~` 从名字字符里移除，应用可以用它做名字分隔符（commit id: ca70713ed）。`plugin().kindName` 取同仓库兄弟 kind 的名字，things 层的拒绝码按声明前缀命名（commit id: 7206b5c2a）；测试、测试插件、bench 与 recipe 也一律经 `plugin()` 声明（commit id: f97a98d19）。仓库化改动的配套修复连成一串：构建沿模块解析实际选中的路径走链接，链接改指向时经无扩展名 import 读到链接文件的构建会重建（commit id: d0a9e394d）；安装的变更标记改为比较"实际安装的字节"——一个包的字节与它 install top 的 package.json 一起记，之后的编辑重新询问、显式安装清掉发现留下的标记，一个安装重建所有从该 top 打过这个包的 facet（commit id: 08f398c39、fee403629、378df9732）；发现的根读不了 package.json 时如实报告并整根放弃，一次读失败的调用视为"什么都没观察到"，不误判成清单缺失或损坏（commit id: 9b8331983）。facet 与它的插件目录此后绑在一起（commit id: 1f285c9fd，ERNDL-1548）：同一份脚本换个目录再出现时按新代码重新求值并发给 worker，旧目录的脚本继续在旧目录的代码上运行——此前只按脚本内容判定是否变化，两个插件带内容相同、目录不同的脚本会互相顶替；worker 上报的 `ready` 与重载应答相应带上每个插件加载时的目录（commit id: b50f78115），`/v1` 导出 `LoadedScript`，评审记录与变更日志写明这条规则。

切片 10 已建成（2026-10-31，（commit id: 8959ad），规格 `packages/chord/docs/slice-10.md` 状态行明记 built），给 v2 加上了 HTTP 与 workers 两个 Node 侧组件。HTTP 核心回答的问题是"应用的 HTTP 接口能不能不绑死在某家服务器框架上"：`createHttp` 产出的组件只暴露一个 Web 标准的 fetch handler——Web `Request` 进、Web `Response` 出（`packages/chord/src/node/http/http.ts:90-96`），组件从不向调用方抛异常，一切失败都变成对应的错误应答；任何运行时的服务器都能挂它（README 给的形态是 `hono.all("/*", (c) => http.fetch(c.req.raw))`）。

Chord 自带的 Node listener 是"简单路"：它是 `chord.http` 的宿主生命期原生对象，load 发布之后才开端口，重载永不关它。安全基线在任何插件代码运行之前生效——来源判定、对外来请求的 Fetch Metadata 检查、每个应答的默认安全头、每个响应一个新的 CSP script nonce；带转发头的请求只有经插件贡献的 relay 验证过才放行。origin 的来源也收紧了：它只在 parent 与 route 链路上被读，child 链路（标签页、TUI）上带 origin 的消息是协议错误、直接关闭链路（`packages/chord/src/remote/host-link.ts:163-165`）——这是安全审计修出来的洞：此前每条链路都接受 origin，一个标签页能凭空造出 origins，每个 origin 各有自己的调用窗口与记录（`packages/chord/docs/decisions.md:2011-2018`）。

workers 组件让插件代码运行进独立子进程，公开状态与私有诊断分两层：`workers.state` 里失败只带脱敏后的错误或固定消息（启动失败 `"worker failed to start"`、崩溃 `"worker exited (SIGSEGV)"`），state 里没有 stderr（`packages/chord/src/node/workers/workers.ts:44-50`、`:190-192`）；完整错误与 stderr 尾部只进服务端私有的 `worker_failed` 事件——此前的 `state.stderrTail` 会把子进程里的秘密泄漏给 guest（`decisions.md:2019-2024`）。

worker 不自动重启：崩溃或启动失败都停在 failed，等持有者调 `retry` 或下一轮 rollout 再启动。一条路由比裸 Node handler 约贵 20 微秒（预热后 12-13），拆账后约 5 微秒落在组件之外（Node 自身的事件循环调度）；拥有者评审后接受了这笔开销，换的是同一路由将来能搬到 hono、Express、Bun 与 Durable Objects（`decisions.md:2087-2091`）。worker 的代码基线也定了规则（commit id: 5ff8c0）：`createWorkers` 把 worker 入口用 esbuild 打包一次（Node 内置模块与已安装的包保持外置），每个 worker 从这份快照 fork——服务器运行期间对应用源码的修改，worker 只经重启才见到；打包器的输入清单被当作基线代码监视，应用据此决定开发时的重启时机。

打包再细化一步（commit id: 7ac1a9）：esbuild 打开 `splitting`，在每个可跟随的动态 `import()` 处切 chunk——入口与静态 chunk 每次 fork 都加载，被懒 import 的模块只在真正 import 时才加载；新增子入口 `@earendil-works/chord/workers/child` 导出 worker 侧入口，worker 进程从此不必加载 esbuild 本身。ai 包配套给出 `registerLazyOAuthFlows` 与 `registerLazyBedrockProvider`（commit id: da95cd）：把 OAuth 流程与 Bedrock 加载器用字面量动态 import 注册，打包器才能跟进去把它们切成懒 chunk——此前经变量说明符 import，打包器跟不进。

重载的语义有一条核心取舍：旧工作不随重载中断（commit id: a5d209，决定记录在 `packages/chord/docs/decisions.md`）。reload 重启变更插件的所有活对象（documents 与 tables 保留）；提交点正在运行的调用及其引发的整条 ctx 调用链（跨 host 的旧工作在信任链路上用 `call.old` 标记）留在旧 attempt 上继续执行，旧 attempt 排空后按 `reloadDrainTimeout`（默认 5 秒，`packages/chord/src/host/host.ts:594`）封存，然后才运行新工厂；新调用在 gate 等待，同 host 上使用这些对象的调用方在排空期看到的仍是旧对象。旧工作若等待"自己排空赖以结束的对象"就构成 reload cycle（重载环），立即以 `unavailable/reload_cycle` 失败并报出链路（`packages/chord/src/host/reload-cycle.ts:9-27`）；调用链的计数与判定在 `packages/chord/src/host/old-work.ts:24-56`，本 host 没有旧工作时这个检查零开销。

这条取舍之下的收尾规则随后补齐了一批（commit id: c506b0722 等 15 条，ERNDL-1721/1725/1726）。每个对象的重载命运（fate，重启还是重试）在它开始的那一刻按当时的状态决定——活着就重启、已结束就什么都不做、其余重试（`packages/chord/src/host/host.ts:526` 的 fate 注释）；此前预演时定的命运可能已被同一提交里更早的命运推翻，重启一个已结束的对象会抛错，把它之前已重启的对象全留在没有后继的状态直到进程重启——现在每个命运的开始都被容纳：抛错上报 `object_failed`、该对象移除并报已结束，一个命运的抛错不会停下另一个。重载提交之后绝不在半途整体失败：提交后的每个步骤（未声明的注册表报告、新宿主生命期对象的启动、被重载发布唤醒的请求）逐条容纳，单条抛错以 `reload_step_failed { step, name, error }` 上报（`host.ts:192`、`:2209-2211`），下一个条目照常运行；抛错前已创建的宿主生命期对象被移除，唤醒时抛错的请求以该错误结束。被豁免的调用（重新准入时获准留在旧 attempt 上的调用）在答案结算之前保持可达与可取消，与调用方的链路随答案一起释放；旧 attempt 的排空、关闭、引用与就绪在重启与重试的每一步各只有一个属主，属主表写在 `packages/chord/docs/design.md` §21，每次回调后命运都会核对对象是否还持有它操作的 attempt——中途的重新准入会改写归属。

重载体系补上了三个此前会打扰用户的边角（commit id: c32730）。其一是页面样式表与插件代码的配对：此前更新时新样式表先激活、插件代码后换，中间的错配会让页面闪一下旧样式。现在客户端的 `PageStyles`（`packages/chord/src/web/styles.ts:15`）把样式表更新拆成 prepare 与 settle 两步——prepare 在 reload 之前以非激活状态预载新样式表（链接带 `media="not all"`，`styles.ts:168`），最多等 10 秒（`styles.ts:127`）；settle 只在插件的新代码被采纳时才激活对应样式表，旧样式表等页面画完一帧才移除（`styles.ts:232-234`）。加载失败（网络错误或超时）以新的 `stylesheet_failed` 错误类型上报（`packages/chord/src/surfaces/client.ts:30-36`），下次更新自动重试。服务端配套两处：页面引导脚本挪到样式表之前，负责记录每个 CSS 的加载结果（`packages/chord/src/node/surfaces/web.ts:131-139`、`:142-148`）；插件 CSS 文件名改带内容哈希，只改样式不再牵动脚本的 digest（`packages/chord/src/node/surfaces/published.ts:148-150`）。

其二是 base bundle（插件宿主的公共代码包）的构建条件：此前按本进程的构建条件打包，服务器与客户端可能各自构建、加载到不同的包文件。现在 `buildBase` 接受 conditions 参数（`packages/chord/src/node/surfaces/bundle.ts:36-44`），默认从 `execArgv` 与 `NODE_OPTIONS` 里提取 `--conditions`/`-C` 标志（`bundle.ts:93-104`），两侧读到同一份产物。其三是"要不要重启"的判定从闩锁改成按内容比较：此前一旦检测到宿主基础代码变过就立起重启标记，改动又改回也仍然要求重启；现在每次构建 base 记录它读过的每个文件的 SHA-256（`packages/chord/src/node/plugins/base-inputs.ts:13-18`），重启标记为真当且仅当某个被记录的文件与磁盘字节不同、丢失，或 base 目录里新增了源文件（`packages/chord/src/node/plugins/watcher.ts:134`、`:322-333`）；服务器自身入口也在启动时做一次静态导入图扫描并注册进监视（`watcher.ts:267-278`）。文件监视随后重造为一个独立模块（commit id: dd88f1add 起，ERNDL-1781，`packages/chord/src/node/files/`）：它在若干棵树（目录及其下除 node_modules 与 .git 的全部内容）与若干单个目录上保持磁盘现状——每个条目的种类与时间戳、每条链接的目标、每个目录的名字、每份被需要文件的哈希；文件系统事件（任何种类、任何名字，甚至没有事件）只触发对相关目标的一次去抖重扫，扫描串行执行、stat 优先，文件戳没变就不读内容，五秒内读过的文件视为竞态再读一次。布局（目录名与链接目标）用写时复制：没变的部分保持同一个对象，两份布局按对象身份即可判断有没有变化。watch 的布点按平台：Windows 与 macOS 每棵树一个递归 watch（Windows 上插件文件夹因此保持可改名），其余平台每个目录一个；失败的 watch 只报告一次、清扫照常。插件的指纹与标记比对随后搬上这个模块（commit id: 9f793c039）——插件构建记录改读监视器维护的磁盘现状，8 描述符的读取限制器与统计、链接读取一起迁入，`plugins/` 下的旧实现删除。

页面的 base bundle 随后打开代码切分（commit id: 7aa7326ce、2f5ff45cc）：页面基础代码里的字面 `import()` 各自成一个按内容命名的 chunk（`/_chord/web/lazy/` 下），第一次调用时才加载，共享模块进页面预载的共享 chunk（React 全页只一份）；这些 chunk 的源文件记进 base 的输入清单，改了它们同样回答需要重启；计算出来的 `import(x)` 让构建直接失败。插件脚本与终端的 base 不受影响。

app kit 的属主（owner）也从硬编码的固定身份改成应用自选（commit id: de229e）。`startServer` 的 `principal` 选项现在是 `{ server, worker?, owner }`（`packages/chord/src/node/app/app.ts:138`）——owner 是应用从自己的 principal 类型里任选的一个值，必须是严格 JSON 且不得等于 server principal，启动时 `checkOwner` 拒绝违规配置（`app.ts:400-412`）。owner link、owner token 文件、设备配对、邀请全部改为对 `principal.owner` 签发会话；"两个 principal 是否相同"统一走 `samePrincipal`（`packages/chord/src/data/principal.ts:59-66`，canonical JSON 逐键比较，每个 principal 对象只计算一次）；owner token 文件对应的会话在 owner 变更后被撤销（`packages/chord/src/node/app/owner.ts:99-120`）。

此前的 `OWNER` 导出删除——属主是谁，从"kit 说了算"变成"应用说了算"。这一层属于 chord 应用套件的会话签发，与 coding-agent CLI 的 `pi auth`（模型提供方凭据）分属两个不同的层。

app kit 的服务器启动不让构建挡在端口前面（commit id: 284e63）。此前 `startServer` 要等 web 与 TUI 的 base bundle、每个 worker 类型的入口代码全部构建完才开始监听，一次冷启动先付几百毫秒的构建时间；现在完成插件加载与 owner token 准备、端口开始监听就返回，构建挪到之后并行进行（`packages/chord/src/node/app/app.ts:394-402`）。代价由一套等待机制偿还：新引入的 `SurfaceBuild` 保证每份构建只执行一次、所有等待者共享同一次结果（`packages/chord/src/node/surfaces/surface-build.ts:39-136`），页面路由、`/base` 哈希、TUI 启动与 worker 的 `#start` 都排在它后面，构建失败一律回 503、该类型的 worker start 从此失败；构建完成前脚本集合显示空集 `UNBUILT`（`surface-build.ts:36`）。

base 构建失败也不再拖垮服务器——`AppError` 新增 `base_build` 类别、带出错的构建名（`app.ts:116`），服务器照常运行。公开 API 随之时序改写：`createWorkers`、`webSurface`、`tuiSurface` 改为同步返回，`workers.inputs` 与 `surface.base`/`surface.inputs` 改为 `build()`/`built` 方法，数据目录多出 `cache/workers/<类型>/` 与 `cache/node/` 两层。

重启标记的扫描与构建的先后也有安排：`watchBaseCode` 等 `buildBases` 完成后才扫服务器自身代码，不和首批请求抢磁盘；`app.baseWatched` 落定之前，`plugins.state.base` 为 false 可能只是"还没比较到"。扫描本身补了一个按时间戳锁存的例外（`app.ts:498-513` 的 `editedSinceStart`）：被扫描文件的修改或元数据变更时间落在"服务器启动之后、当前时刻加 5 秒时钟偏差"区间内的，一律记成占位哈希 `EDITED_SINCE_START`（`app.ts:484`），此后 base 持续报需要重启——哪怕文件字节后来恢复了原样。理由是 Node 加载模块与扫描读取之间有时间窗，进程实际加载过的字节已无法确认；时间戳落在未来超过 5 秒的按时钟偏差忽略。这个例外只作用于服务器自身代码，base bundle 的 inputs 与应用声明的 base 选项文件仍纯按内容比较。worker base 的写入时机也定了：构建只留内存，首次 fork 需要文件时才写入 `cache/workers/<类型>/`（先清空、目录 0700、文件 0600，`packages/chord/src/node/workers/base.ts:252-262`），close 等所有子进程退出后才删（`packages/chord/src/node/workers/workers.ts:376-378`）；fork 出的环境注入 `NODE_COMPILE_CACHE=<dataDir>/cache/node`（`workers.ts:289`），路径跨启动不变，编译缓存因此能命中。

启动开销的实测数字（最小服务器 `startServer` 约 30 毫秒、首个 worker 请求约 320 毫秒、编译缓存热时服务器自身模块加载约 110 毫秒）记录在 `packages/chord/src/node/app/README.md` 的 Startup cost 一节。worker base 的源映射也省了下来（commit id: 602b8d）：Node 此前带 `--enable-source-maps` fork worker，把第一个错误的位置打印成文本时就要解析整份内联 map——p2 的会话 worker 这份 map 约 100 万个位置、占 50 MiB 堆且终身持有——而且 Chord 在求值时就解析每个 facet 的 map。现在 fork 不带该 flag（应用想要可以自己传），base 的 map 从内联改为链接文件（`packages/chord/src/node/workers/base.ts:81` 的 `sourcemap: "linked"`），facet 的 map 推迟到 `mapStack` 第一次把错误位置翻译回源码位置时才解析（`workers.ts:512-516` 的注释）——p2 手机上的会话 worker RSS 从 216 降到 140 MiB、堆从 97 降到 36 MiB。

测试服务器的构建有了进程内的缓存（commit id: 8a2b03277 起）：chord 的测试服务器每次启动都要构建页面 base bundle，多进程测试环境里每个进程重复一次；新增的 BuildMemo 按请求键（入口、平台、解析条件等）在进程生命周期内保留 base bundle，仅对 harness 声明目录内的入口生效（`packages/chord/src/node/surfaces/build-memo.ts:35`）。这是一份契约——进程运行期间 checkout 不变，测试只编辑副本：`changedInputs()` 对比保留记录的文件哈希（排除 node_modules），发现违约在进程退出时报告、由 harness 显式失败这些进程（`build-memo.ts:73`）；复用前不做任何验证——连续四轮评审里每轮验证都找到一种构建工具未记录的文件系统访问，设计改为只靠事后检查。生产路径不经过它，服务器每次启动只构建一次。单名互斥锁在 macOS 与 BSD 上换成了内核锁（commit id: 64dec65b9）：此前用 socket 文件，被信号杀掉的持有者留下死锁文件、需要清理逻辑；现在每名一个目录上的排他 flock——内核对象随持有者进程结束自动释放，目录里另放一个只负责唤醒等待者的 socket；迁移处理了旧地址的识别与接管、flock 与 listen 之间的竞态窗口——connect 不可达按暂停重试，绝不当成空闲抢锁（`packages/chord/src/node/workers/lock.ts:1-4`）。另有两处健壮性修正：深嵌套 JSON 的相等比较前 256 层仍走递归、更深转入待比较对列表循环，插件数据可嵌套 5000 层也不再溢出调用栈（`packages/chord/src/data/plain-json.ts:5-8`）；名字以 `..` 开头的文件与文件夹不再被"相对路径以 `..` 开头即视为逃逸"的检查误判，统一为一个 `inside()` 判定、五处共用（`packages/chord/src/node/plugins/discover.ts:631-634`）。

BuildMemo 的覆盖面随后从页面 base 扩到 worker base（commit id: 0359e8f7c）：`createWorkers({ memo })` 让同一进程里的多组 worker 复用一份为相同入口与条件构建出的 bundle——每组各写进自己的目录，chord 的 workers 测试按检出的每个文件传一份 memo。entry 的准入规则经三轮收紧（commit id: 85474425c、eef3268ef、1911c1c79）：memo 只记真实路径落在其目录之下、绝对且已归一的 entry——符号链接之后带 `..` 的路径对 esbuild 与内核指向不同的文件；相对路径、链接出去的入口与目录每次都现构建。准入同步做出，属主的构建尚未结算就关闭时立刻被看见，绕过构建的取值立即开建。

测试构建的成本随后有了自己的缓存（commit id: d39e5b3b4 起，FacetCache）。它把一次测试运行里各进程为插件构建的 facet（插件的脚本产物）存进运行自己的目录，同一个运行的每个测试服务器与测试进程取用别处已建的那份；只有传入它的调用方（测试 harness）用得上，生产路径每个 facet 都现构建。契约与 BuildMemo 相同——给出的目录（一个检出）在运行期间不变、测试只编辑副本——因此只保留与取用根、文件夹、仓库、链接仓库与 API 文件都落在这些目录里的插件，按绝对路径记；保留的判据是键匹配（facet 种类、构建选项、发现所见插件、Node 与 esbuild 版本）加一道绊线——构建读过的每个文件仍是当初那个无链接的普通文件、字节未变，契约排除掉的编辑宁可漏答也不答旧值（`packages/chord/src/node/plugins/facet-cache.ts:1-10` 的契约注释）。构建失败、经过链接或打包了包的构建绝不保留；缓存自身的文件系统失败读作未命中、写什么都不留（commit id: c46c21017）；已停止运行的作业什么也不写、绝不重建已删除的运行目录（commit id: 9c4e887f9）。测试运行器持有运行自己的缓存（commit id: d1099e01d）：`P4_FACET_CACHE` 指向一个运行专属目录、运行结束即删，调用方指名保留的除外；测试的副本与测试服务器经链接根找到的测试插件每次现构建（commit id: 13081ce3b）。实测写在决定记录里（commit id: a8a4da7ac）：p4 最重的 40 个非浏览器测试文件、8 并发、每轮全新缓存，CPU 时间从约 2,267 与 2,299 秒降到 1,485 与 1,490 秒（约省 34%–35%），13,203 次 facet 查找 82% 拿到保留的产物；第一版把保留的 facet 放到同深度的副本目录里，同一批文件省 38%——数字带着机器负载的粗糙，看量级。配套一处全局规则（commit id: 64c865649、930a0eb9d、fa3db3883、d13d31d24）：测试文件夹绝不进文件夹视图，导入方经清单比较它；开头跳过的目录若在扫描结束前被别的构建读到，该构建重做；跳过的测试文件夹只跳内容、在父清单里保住自己的名字。文件监视器随之补了启动形态（commit id: bf56d39fa）：树在启动时一次扫描完成——先布 watch 再列目录、按需重扫被问到的部分，插件的测试文件夹不布 watch。缓存随运行的退出也补齐（commit id: 06f5b2fbb）：测试运行器无论从哪条路退出都移除自己的 facet 缓存，起不来的作业带原因失败；读写失败的路径在指名的调用点注入 EACCES 验证（commit id: e5297b7ee）。

chord 还新增一个实验性的会话同步子包 `@earendil-works/chord/sync`（commit id: e5f3b4）：设备从 Chord store 的 outbox 读出会话提交上传到远端，另一台设备拉取后用 `applyBatch` 应用；两台设备续写同一会话时，后上传的一方 fork 出新会话——本地副本改名，分叉点之后的提交成为新历史。批量上传与应用各有字节上限（8 MB 与 4 MB，`packages/chord/src/sync/client.ts:36-38`），远端与同步状态都是接口，仓库自带目录版实现；存储层不动——outbox 本身已持久化每次提交。配套的调用语义也定了（commit id: d7a988，决定名 "a call's answer follows its state"）：provider 在发送或转发一个调用的结果之前，先把该 origin 的等待状态发出去——窗口满也发——对端页面因此先把"应答前本 host 已提交的变更"应用上，再收到应答；应答与等待状态合计不超过本侧已发出、尚未应答的请求窗口（`packages/chord/src/remote/provider.ts:256-266`）。

TUI 侧的 `TuiScope.optimistic` 让调用挂起期间的读值走乐观值（`packages/chord/src/tui/scope.ts:87-92`）。

同步契约堵了三个缺口。备份关闭再打开后此前会永久失败（commit id: f472ef）：备份关闭时 store 的 outbox 被丢掉，再打开时 outbox 从 store 头部开始、达不到远端已有的头部，上传每次都以 `OutboxUnavailableError` 失败并被无限重试。修法是把"outbox 达不到远端共享位置"统一当作需要上传完整归档槽的信号：`uploadSession` 的条件从"远端还没有任何槽"扩大为 `outbox.floor > synced`（`packages/chord/src/sync/client.ts:153`），此时上传 `export()` 的完整快照并标记 `archive`；恢复侧从链上最新的归档槽开始（`remote.ts:155-181`），落在归档槽之后的本地副本以 `HistoryUnavailableError` 拒绝并从空库重建。

选择完整复制而不是差量的理由写在提交说明里：store 不记录行级序号与删除标记，关闭期间哪些行改了、哪些删了无从得知，差量需要先下载备份做对比。远端同步体没关闭也修了（commit id: 434dc5）：`pullSession` 读到一个远端体后可能在使用前抛错，而 `FileSystemSyncRemote` 返回的是基于已打开文件的异步生成器，生成器从未启动时即使调用 `return()` 也不执行 `finally`，文件句柄留给垃圾回收——Node 22 上产生 `DEP0137` 警告，Node 26 上变成未捕获的 `ERR_INVALID_STATE` 并结束进程；现在所有读到的体都经 `readBody`（`client.ts:401`）在 `finally` 里对迭代器调用 `return()`，`FileSystemSyncRemote` 的体在读完、读失败或被 `return()` 时关闭文件。

接口契约因此明确：一个体可能持有文件或连接，直到读完或被 `return()`。同步协议版本也引入了（commit id: 122db8）：Chord 导出 `SYNC_PROTOCOL`（同步规则版本，与表示编码的 `LOG_VERSION` 分开），p2 的 Radius 适配器在每个请求上带 `pi-sync-protocol` 头（`apps/p2/plugins/backup/radius-remote.ts:20`、`:144`）。动机是会话交接：同一会话换到另一个服务端后同步规则可能变，而 Radius 只能从请求体看出编码版本、看不出写入方遵循哪套规则，旧服务端醒来后会按旧规则继续写；客户端把 409 `protocol_too_old` 当作终止错误（`:196`），上传停止并提示升级，不再无限重试。

存储模型回答了一个更根本的问题：会话数据归谁（commit id: 8a5da3）。答案是宿主——documents 与 table rows 可以声明属于一个 host kind（`packages/chord/src/contracts/host-kind.ts:19` 的 `HostKind`），`defineDocument` 按 host kind 键控，表可以有 `host(kind)` 列（`packages/chord/src/store/host-column.ts:16`），契约成员多了 `keyed(schema, kind)` 形态（`packages/chord/src/contracts/declare.ts:106`）。这组 API 的名字随后整体改过一轮（commit id: 38389034b、1dfb0e680）：`defineState` 改名 `defineDocument`、`self.state()` 改名 `self.document()`、`StateDefinition` 改名 `DocumentDefinition`——"state"这个词在契约成员、`ref.state` 等处另有含义，文档 API 停用；改名是纯 API 层动作、已存储的文档数据不变，且不设旧名别名，旧名调用直接失败（`packages/chord/src/documents/definition.ts:61-90`）。文档支持单例、按字符串键多份、按宿主地址多份（随宿主数据导入导出删除）三种形态；`persist: true` 时存入宿主存储且必须提供 `checkpointWhen`——每次提交对每个变更文档调用，决定存新基还是增量（`definition.ts:47-53`）。

store 的 schema 升到第 3 版、给 host 列建索引；单个地址的数据可以整体导出、导入（拒绝、替换、拷贝三种模式，旧版表经属主的历史迁移）与删除，删除与还活着的属主在同一批次里协调（`packages/chord/src/store/host-data.ts:65` 的导出、`packages/chord/src/host/host-data.ts:185` 的删除）；kit 的 exportData/importData/deleteData 带上服务端的部分，归档格式升到第 2 版（`packages/chord/src/node/app/archive.ts:20` 的 `ARCHIVE_FORMAT`）。

规格与例子在 `packages/chord/docs/host-keyed/spec.md`（示例 66 走全流程）。对应的决定是"会话数据放在服务器上"：p3 的设计文档先把它定下来（commit id: bd1707），chord 在实现里兑现——设备上运行的应用不再各自存一份会话，数据跟着宿主走。终端沙箱的临时目录也先解析再授权（commit id: 3b921e）：`mkdtemp` 建出的路径若祖先带符号链接，Node 解析入口后按真实路径读文件，原有的文件授权就不够宽——现在先用 `realpath` 把临时目录解析成真实路径再写授权（`packages/chord/src/node/tui/sandbox.ts:160-161`）。

查询与准入对应已建成的切片 14（commit id: 92e1db、8270d9af）。查询一侧，store 的契约给命名查询留了位置：对象用 `self.liveQuery` / `self.count` / `self.list` 读一份声明在契约里的查询——列表能继续加载更多而不重发已有行、行重排时保持无缺口；列集合（`defineColumns` 与 `exposes`）让别的插件的查询用 `exists` / `existsNode` 过滤、按一行连接，条件以校验过的数据传入。store 按查询用到的表索引每一次 live 读，提交时跳过影响不到的查询，`self.query` 也重建在同一机制上（`packages/chord/src/host/attempt.ts:588`、契约侧注释 `packages/chord/src/contracts/contract.ts:108`）。

准入一侧，远端类型可以声明 admission：同步工厂运行前先读调用方的数据、交给它一个契约声明了 schema 的类型化值，对象跟随决定变化——值没变不动、新值重绑、拒绝则封存并丢弃值；路由按主体与地址各做一次准入，被拒的调用方根本不会启动 worker，被拒绝斩断的调用以 forbidden/revoked 应答（`packages/chord/src/host/admission.ts:46`、`packages/chord/src/host/route-admission.ts`）。`deleteHostData(address, ctx, { plugin })` 只删一个插件在某个地址下的行——会话搬去另一个应用时用。

命名也理了一次（commit id: ff7414）：应用套件的登录会话改名 sign-ins——"session"这个词在 p2 与 p3 里已被 agent 会话占用，套件里的 session 实际是"一个浏览器或设备以某个用户身份的登录"（cookie 或令牌、过期时间、撤销），契约改名 `chord.app.sign-ins`、cookie 名改 `chord-sign-in`，一次登录与一个 agent 会话从词面上分开。

p2 把服务端还需要的会话数据搬进 store（commit id: cc96b4、2e74510d）：会话目录（标题、位置、模型与档位、置顶、归档、`/tree` 分支）此前住在 Chord 之外的独立 SQLite 文件里，会话的导出、导入、删除都带不上它，备份 store 也会丢掉会话清单；现在按 host 键控行的形式进服务端 store，subagent 清单与共享两张表也一并进 store——为整实例备份（outbox 同步到 Radius）做准备。p2 还新增了服务端 artifact（commit id: 6f1a96）：HTML 与 Markdown 工件按会话存进服务端文档，导出、导入、删除与克隆、分叉都随身携带，模型经 `artifact` 命名空间下的一组 code-mode 工具读写，HTML 页面运行在带沙箱的 iframe 里。Markdown 的渲染又补了图（commit id: e32c37）：任何 p2 的 Markdown 里出现的 mermaid 代码块画成 SVG（`src/web/Mermaid.tsx`，与 Markdown 共享渲染器），渲染库是单文件零依赖的 @mermaid-js/tiny 12.4.0、由服务器以 gzip 与永久缓存提供，只有含代码块的页面才加载它、基础包只增约 3.5 KB；安全配置取严格档——strict 安全级、不允许 HTML 标签、压制错误绘图。

p2 的会话组织从平铺列表换成了属主定义的项目（commit id: 5a14e6）：项目是属主手动划分的会话分组，每个项目带一个默认位置，存在服务端 store 的两张表里（项目按位置排序、会话成员关系各一张），旧的项目 JSON 文件与更早的成员关系数据一次性导入；成员关系是显式的——新建会话时选项目、"移动到项目…"动作、侧栏里的拖拽（触屏是长按后拖动）；项目可以改名、换位置、排序、连同会话一起归档（从归档里恢复）与删除；这份契约升到版本 3，版本 1 与 2 仍然服务。位置选择器合成一张面板：各台机器、每台机器上会话用过的五个最近文件夹、可按路径步进点选的文件夹浏览。侧栏状态也已接上（commit id: 653f33、e42343cb、402dc19b）：会话只要有任一对话在运行，侧栏行就显示工作状态；运行中的 subagent 显示在主对话输入框上方；没有会话的项目展开时只翻转折叠箭头。MCP 面板对 OAuth 已失败的服务器补了退出登录与重新登录的入口（commit id: 945cd7）。p2 还修掉了一笔随提交次数线性膨胀的开销（commit id: 60cd25ea4）：一个带 737 个 subagent 的会话，worker 上线后 CPU 忙了约 35 秒，账算在两处——MCP worker 的 workLocations 在每次提交后定位每个活跃 subagent，每个定位都调 subagents 插件的 ownLocation 扫整份注册表（每条对话线性、每次提交平方级，ownLocation 自耗时 10.6 秒）；现在注册表每次只读一遍、从快照建一次索引（不可变快照上的 WeakMap），没有自己位置的 subagent 跟随会话、零成本，只有主对话被定位。subagents worker 的首次报告此前读每个 subagent 的前 20 条记录（737 个 3.9 秒），现在先只读最新一条——通常就是它的消息，不命中才翻页。

p2 的提供方登录也不随连接掉线一起消失（commit id: fb248c）：移动端 Safari 会丢掉后台标签页的套接字，而属主正要到提供方的页面完成登录——此前每一次浏览器回调登录都在重定向地址能粘贴回来之前被取消。现在未完成的登录只有在属主连续五分钟没有任何页面持有它之后才结束，重连或刷新都会保住它；属主重新发起登录会替换自己那份未完成的登录，结束消息说明原因（取消、离开、过期、服务停止）。

**p2 的备份搬成了独立插件，并补上了账号隔离。** 备份从运行时目录搬进 `apps/p2/plugins/backup/`（commit id: 10149e）：上传器负责单个 store 的上传，同步层从 outbox 拉取，普通提交后 5 秒、紧急提交后约 200 毫秒触发刷写；已同步到第几个序号的书签按目标分目录存放，切换目标会从整库复制开始。结构上，打开目标（目录或具名插件目标，具名目标最多等 30 秒等它的插件对象激活）、上传通道、契约分开，契约的起始调用改成带种类的标签联合，新增"服务器侧备份未就绪"错误码（commit id: 6215bf）。同步层的写入者世代整个删除（commit id: a4c097）：p2 只把同步层用于备份、单个会话只有一个写入者，别的机器恢复出来的副本会分叉成新会话（理由写在 `packages/chord/docs/decisions.md`）。备份按账号隔离（commit id: 843353）：打开目标时返回当前凭据对应的账号，第一次上传时把账号写进书签目录，之后换账号登录只会得到"别的账号"状态，提交留在 outbox 等原账号回来。远端副本被删后可以重新全量上传（commit id: b81e9e）：同步层识别"远端为空"这一独立结果，上传器删掉本地书签后重试一次；其余的历史不匹配一律视为损坏，停止上传直到进程重启，避免无限重试。

关闭与换账号从此也有状态可报（commit id: d47601）：备份契约新增 `paused` 状态，两种情形此前静默——备份关闭但该 store 之前备份过（报 `paused`、原因 `off`，带已同步的序号，`apps/p2/plugins/backup/uploader.ts:40` 的 `pausedWhileOff`），这台机器换了别人的账号登录（报 `paused`、原因 `other_account`，该 store 的提交留在 outbox 等原账号回来，`uploader.ts:179`）；worker 把它作为状态上报（`apps/p2/plugins/backup/worker.ts:29`），界面与远端都能看出"为什么没在同步"。

备份能力随后在 p4 重实现（commit id: e82306653 起，ERNDL-1269、ERNDL-1485）。备份是 Pi 里唯一一个 `BackupKind` 的 thing（`backup.backup`，带 Manage tick 与可嵌入任意应用的设置部件），整体"要么全备要么不备"：每个会话一行、只存状态（`BackupState`），状态不变就不写——频繁变化的数据（上传进行中、最近提交、服务器 store 自身状态）留在服务器内存，因为服务器自己的 store 也被备份，每次写都会触发新一轮上传（`apps/p4/plugins/backup/contract.ts:1-11`）。暂停会话的待发提交保留 30 天后丢弃；没人打开的会话由 catch-up 补齐；删除会话连其备份一起删；支持把整个 Pi 恢复进空数据目录。文件夹目标经 MachineHosts 写入某台机器的宿主，一个备份文件夹只属于一个 Pi（`apps/p4/plugins/backup/store-uploads.ts:1-5`）。恢复随后有了两条正式入口（commit id: 949ea43c5 起 7 条）：Home 上给新 Pi 属主的恢复卡片（只在新 Pi 上显示）按三步走——备份在哪（本机文件夹，或 Pi 登录 Radius 后的属主 Radius 账户）、谁的备份、Restore；服务器把选中的 Pi 预备好并重启进它，卡片等页面的连接断开再回来、然后重载进恢复后的 Pi。Pi 在备份里按运行它的机器列出：Pi 的服务器 store 在目标的描述里记下自己的机器名（每次 run 一次、首次上传后写入），`backupsIn` 的应答带设备与名字。命令行入口 `p4 restore` 同步提供：`--from <文件夹>` 直接从本机文件夹恢复，`--radius` 从 Radius 账户（打印批准码），`--device <id>` 在装着多个 Pi 备份的文件夹里选哪一个；恢复有 10 分钟的时限上限（`bin.ts:98` 的 `RESTORE_MS`）。同一台机器的多份备份随后能被人认出来了（commit id: 493a59c7c 起，ERNDL-1748）：恢复卡片此前只以一段随机 id 片段区分（"laptop · 6a71abcd"），现在每份读作"laptop · last backed up today 14:02 · 23 sessions"、最新在前——Chord sync 的 SessionSummary 增加 headDevice（谁写了结束该会话历史的槽位）与 headAt（何时写的），目录远端存进 head.json，旧的 head 文件只给得出设备；p4 侧 `backupsAt` 按设备派生其最新 head 槽位的时间与那些以它为最后槽位的会话（恢复取的正是这些）。服务器 store 的副本不再被当作一个 Pi 提供。设备本身的区分也补了底（commit id: a8d77a457）：按设备 id 的随机尾段分辨。恢复过程本身随后改成了独占进行（commit id: 9a8b21f37，BackupKind 4）：从检查到重启，恢复期间 Pi 保持静止——期间创建的会话不会在重启进备份时丢失；Home 的恢复卡片显示进行到哪一步并带 Cancel，取消或失败的恢复让新 Pi 保持原样。

p3 的 Web 工作区（`apps/p3`，Pi Roam）已整体删除（commit id: 14a5a08fe，`203feefb9` 是最后一个含它的主干提交）：工作区、锁文件条目、`release:p3:local` 发布脚本与文档章节同时移除，代码与文档留在 git 历史。它此前建到能发布的形态（包名 `@earendil-works/p3`、一机多 Pi 的命令行与 supervisor、每会话一个 Node worker 的拓扑、内存治理与发布契约测试），这个形态作废。`apps/p3-mac` 与 `apps/p3-windows` 两个原生壳随后也搬走改名——macOS 壳迁到 `apps/p4-mac`（commit id: 6fbf28e5a）、Windows 壳迁到 `apps/p4-windows`（commit id: d9e6d5421），p3 在仓库里不再留任何目录；页面与宿主之间的 host bridge 协议（见本节下文的 p4 段落）的 macOS 与 Windows 实现跟着搬进新壳。

密钥文件的写入也定了规矩（commit id: 7b570f）：一律用 rename 落到最终名字，绝不用硬链接——Android 禁止硬链接。运行时要求已统一：Node 26.3.1 或更新版本处处生效（commit id: f94add）——五个 V8 标志合成一份常量清单，Node 24 分支与其测试删除；Android 的内核没有 `/proc/<pid>/task/<pid>/children`（内核未启用 CONFIG_PROC_CHILDREN），按它枚举 worker 子进程会报 ENOENT，`workersOf` 改为内核列表缺失时遍历全部进程按父进程找孩子。

p3 曾把基础重写成"只保留插件加载前必须存在的代码"（commit id: 65dda7、c9de86c4、597d7d64、753bc0bb）：内核很小、其余能力全部以插件形式加载，每个会话的 worker 进程只加载它需要的模块，一个会话的 worker 永远够不到另一个会话的 worker，发布契约与拓扑测试都写成测试。这套约束随工作区删除一并作废，但思路被 p4 的会话 worker 沿用（见上文 p4 应用插件群）。

**联合类型改用 `kind` 判别**（commit id: 23cba8、befc2d59、32c71a6d、5a7479a8）。靠 `"field" in value` 判断成员的对象改为带 `kind` 字段的判别联合，让 TypeScript 的穷举检查在新增成员时直接报错。`RolloutHost` 改成三态（`packages/chord/src/node/plugins/plugins.ts:76`）：`reloaded` 带重载报告、`stopped` 表示步骤执行期间干净停止、`failed` 带错误；worker 对重载的回复只有 `reloaded` 或 `reload_failed`。Chord 的 `PluginSource` 改为 `{kind:"git"}` 与 `{kind:"npm"}`（`packages/chord/src/node/plugins/install.ts:27`），`commitSeries` 的结果改为 `stored` 与 `refused`；已编译的查询表达式节点（`WhereNode`、`ExprNode`）保持无 tag，因为它们是被存储的格式，改结构会破坏 outbox 与归档的兼容性。Durable 的改动带破坏性：工具的挂起（park）改为 `{kind:"sleep"}` 与 `{kind:"wait"}` 的扁平结构，`Wrap` 改为 `tool` 与 `section`，`onYield` 与 `beforeCompact` 的钩子结果改为 tag，`Conversation.submit` 改名 `admit`（`packages/durable/src/harness/submissions.ts:80`），`CommitResult` 改为 `stored` 与 `refused`（`packages/durable/src/types.ts:1359`）。p2 内部约 40处判断（位置解析、目录解析、偏好补丁、设置分节、分享确认、费用面板、登录回调、存储项目查找、迁移来源、宿主错误原因、聊天条目 id）一并改掉，共 49 个文件；明确保留 `in` 的位置是线上协议 schema 与对未知值的检查（MCP 项目文件、Backup begin、终端宿主协议、views v2）。收益是成员判断不再依赖字段猜形状，新增成员时编译器能指出所有未处理分支；代价是 API 破坏性变更与大量调用点同步修改。

**后随成员（followed members）让跨链路的状态读取按需付费**（commit id: f9f63a 起，ERNDL-1242）。chord 的对象状态成员此前一经声明就随每次同步跨链路传输；新的 `listOf` 与 `whileFollowed` 让"后随状态"只在被读取方跟随期间运行并跨链路，没人跟随时不产生流量；没有后随成员的对象为它们做的内存分配降为零——每个 hold 与远程对象一个 follows 字段、reader 状态一个标签。读取失败按失败来源裁决：依赖的失败随依赖一起等待并痊愈，参数自身的失败则中断读取（`packages/chord/docs/design.md` 的 §5-§27 记录设计）。每个列表成员都是 `listOf`（commit id: ae00a3，D60），notes 的顺序读取自己的行。

ordered 源（ordered sources）是 ordered 成员的实现端（commit id: 0382abb26 起，ERNDL-1381、ERNDL-1399、ERNDL-1411）。`self.ordered(attach)` 声明：另一个运行时把成员的全部行按序保存，经同步观察者以"完整数组值加相对前值的 ops"告知变化（与 `self.follow` 同一套 watch 形状）；源只在有列表读它时附着，没人读时提供者不计算（`packages/chord/src/host/ordered-source.ts:1-13`）。区间内出现三种形态：源于所有者自己的值（每个窗口只投影它显示与比较的部分，所有者原地 splice 数组、每条调用即刻生效，commit id: 0382abb26）；源于可变输入（`self.ordered(over, attach)`，输入换新值就松开旧附着、列表窗口从头重开，commit id: 23eb8c551）；不带选项的 `self.list(name, source)` 返回整读列表——从首个值起读全部行、没有更多页（commit id: 62d574435，`packages/chord/src/host/attempt.ts:252-254`）。读取端 `ref.rows` 经引用绑定解析到当前服务实例的源，提供者重启后列表从保留的端点续读后继实例（`ordered-member.ts:1-5`）。

hold（远程持有）也学会声明自己要读哪些后随成员（commit id: 4c2d8283a、02f9182fa 起，ERNDL-1476/1477）。`host.hold`/`host.get` 接受 `follow` 选项（成员名清单或 `"all"`，`packages/chord/src/host/host.ts:298-307`），引用生命周期内跟随这些成员；引用绑定到版本与指纹匹配的活跃实例时，首个 `bound` 回答等成员就绪并把行一并携带，其余场景各成员按自己的启动节奏到来；`followMembers` 允许事后追加。链路协议版本升到 5：新增 `hold.rebind` 字段——中继重新向上游发送一个已经转发过首个 `bound` 的 hold 时携带该标记，上游按 push 绑定、不受窗口约束（`packages/chord/src/data/errors.ts:6-13` 的版本注释、`link/message.ts:120-121`）；流量控制上未确认消息的窗口为 2，hold 的首个 `bound` 与后随成员的 fresh start 越过窗口立即发送（`packages/chord/src/remote/provider.ts:81`）。页面侧配套一个共享引用（commit id: 72daec4ac）：每个"契约加参数"组合在整页只有一个引用、所有组件共用，不再被使用的引用滞留 30 秒再释放、上限 32 个——Back/Forward 与标签切换无需重新握手即可复现原内容（`apps/p4/src/api/v1/held.ts:35-37`）。

引用的结束（被撤销、提供方消失、宿主关闭）也有了明确的读取语义：结束后的引用不再报错清空，同步读保留它最后定下的状态——成员值、`granted`、已交给它的后随成员都在（commit id: fe90260c2 起，ERNDL-1536，`packages/chord/src/host/reference.ts:73` 的结束语义）。这样界面在提供方重启或重载的间隙显示的是旧值加加载状态，已显示的内容不会突然消失；监视（watch）随之结束、调用以拒绝收尾，读取与跟随从此是两条规则。配套一处收尾：以 not-granted 失败结束的引用不再额外持有 host（commit id: b9718f7b9）。

**worker 向 rollout 报告自己运行什么**（commit id: 0a2263 起，ERNDL-1296）。worker 经 `PluginRuntime.runs` 随 ready、reloaded、reload_failed 消息上报自己已加载的插件集合，workers 的 rollout 只发送 worker 尚未运行的集合，由 rollout 在自己的轮次、于 ready 或链路断开（readyOrEnded）之后判定；已发送集合及其 key 移除。配套修复连成一条线：rollout 从 start 消息判定启动中的 worker、不等 ready；恢复的 start 载入该 rollout 的集合、后续 rollout 在其 fork 之后发送；start 计时器经一个信号结束全部等待；ready 列出已加载内容（commit id: ec4f8c、d9ebb4 附近的评审轮次）。

**命名查询按状态解析路径**（commit id: d3e330，ERNDL-1290、D125）。命名查询的路径按声明、加载中、失败三种状态解析——提供方以 Chord 自己的 not_ready 失败时，重读会正确失败，不再把失败状态当成可重试的加载中；重启后的旧尝试保留为 Serving 记录，排空期间 `#live()` 不再每次调用都新建对象。

**插件共享条目机制整体移除**（commit id: 8b5da8 附近批次，ERNDL-1305、D149、D152）。`createPlugins` 与 `testPlugin` 的 shared、`<package>/<entry>` 到已加载插件的解析、探查逻辑、包读取器、示例 81 与基准的 shared 用例全部删除——共享条目没有真实使用者；1292 期间的通用构建修复保留，测试改用相对副本重写，插件发现对已消失的目录停止检查。

**授权词汇统一为 ticks，并用类型表达契约当前给了什么**（commit id: 66aed6、c93bf1、05d90f，ERNDL-1244）。对象与家族的授权清单改叫 ticks（此前叫 grants），默认授权相应改名 defaultTicks，引用上的 `granted` 保留；配套的 `withTicks(ref, ...)` 帮助函数按契约当前 ticks 缩小引用的类型范围——每个位置只保证所有可选 tick 都会给的成员，参数保持元组形状、运行时选择的 tick 用联合类型表达（`packages/chord/src/with-ticks.ts`）；根导出的 `CurrentTicks<C>` 类型回答"这份契约此刻的 ticks 各给了什么"，供按 ticks 缩小引用范围的帮助函数使用。位置数组的空展开不保证任何成员——`withTicks` 对此有明确的类型约束。

**typed ids：id 的种类进了类型系统**（commit id: c786e1a08 起，ERNDL-1537）。schema 帮助函数 `str<T>()`、`int<T>()`、`num<T>()` 接受一个品牌参数，列里存的是普通字符串或数字，类型上却是带标签的 `Brand<B, N>`——工作区的 id 与会话的 id 在编译期是两种类型，传错位置直接报错（`packages/chord/src/contracts/schema.ts:45` 的 `Brand` 定义、`:37` 的堆叠说明；品牌只存在于类型层，已存数据不变）。品牌的适应面故意做宽：任何字符串或数字子类型都接受，别的库自己声明的品牌（比如 Durable 的 `EntryId`）可以直接当作 `int<T>()` 的参数，字面量联合类型表示"作者承诺值取这些"（commit id: c8ae964c0）；品牌可以有默认值，`replacePrefix<T>` 保持品牌列的类型不丢（commit id: 233043352）。配套的类型化比较把键也管住：表的 key 保持每个 key 列自己的类型，比较从列的类型推断——键里两个列的值换位、塞进父品牌、塞进不带品牌的裸值都是类型错误（commit id: bef483b5c，`packages/chord/src/store/table.ts` 的键类型）。p4 全线跟着迁移（commit id: df8ec20f9 起批次）：base 与 things 层先动，随后 notes 的 `NoteId`、sign-in 的 `SignInId`、secrets 的 `ThingId`、sessions、providers、backup 的 `BackupId`/`DeviceId`/`UploadId` 等各插件表逐个换上品牌 id，Durable 的 id 也改经 Chord 的品牌 helper 声明（commit id: be2285d63）；`epochPlus`、`NO_TIME` 这些时间值同样进了 `/v1` 的共享层（commit id: 30771307c）。代价是迁移面大——几十个文件同步改类型签名；收益是"id 用错地方"从运行时的静默串号变成编译期错误。

**id 的取值随后统一成 UUIDv7**（commit id: a2e7d13e2 起，ERNDL-1745）。UUIDv7 的时间戳在前，id 按制造顺序排序，于是"按 id 排序"约等于"按创建时间排序"。为了兑现这一点，一个进程只留一个生成器：`/v1` 再导出 Chord 的 `uuidv7`，`/v1/server` 与 `/v1/worker` 用它替换 pi-ai 自己的那份——否则同一进程两条生成线交错，排序就不再对应时间。基础层与各插件此前用 `randomUUID` 生成的全部 id（things、workspaces、Pi、persons、groups、invites、notes、terminals、备份与提供方设备、备份目标与上传、登录尝试与提示词、Radius 服务器与登录、请求 id）全部换线；Chord 自己的 folder id 与遥测 scope 同步换线（commit id: d84a9b8f1），`uuidv7` 从包根导出给应用自用（commit id: ee47047a6），`/v1` 的每条入口各自领一个 uuidv7、跨入口核验不混用（commit id: f46ebc83d）。一个例外留在原地：页面组件自己的随机键继续 `randomUUID`——没有 store 或别的页面读它们，v7 的局部性到不了那里（commit id: 84c72ca61）。单调性也带来一条要绕的坑（commit id: 1624c6685）：追赶遍历每翻一页就有一条新会话落库，v7 保证它总排在已翻过的行之后，遍历于是永远追不上尾部、悬死；测试改为"整次遍历只造一条会话、且造在翻第一页之前"。

p4 的 things 层成为这些机制最大的验证场（commit id: baab48 起，ERNDL-1244/1245）。它的访问控制经历了两次重写。早期版本带手写的访问索引（对象事实表与 patch 规则），随后整个换成 World（commit id: 28a07c344、ec027a501、22c9715d5、9969fe3f6，ERNDL-1379）：things store 的全部表放进 Chord 缓存表（每张表带规则与列表要读的索引，`where archivedAt=0` 只存活行，`apps/p4/plugins/things/caches.ts:1-9`），访问规则在内存上计算并维护视图——写操作不再手工通知，缓存的变更馈送说明哪些行变了；World 用一条 `self.subscribeCommit` 监听商店全部提交，在提交发布内完成 memo 失效、视图询问与通知，写的检查在提交步内直接读缓存，没有写队列、没有判定循环（`apps/p4/plugins/things/world.ts:1-11`）。memo 只在有反复询问的地方保留，叶子（没人持有的会话）现算不保留，内存随容器与视图走。早期版本的 kinds 与 families 双层结构也收成了一层（commit id: 0756dfd9e、e9c339709，ERNDL-1346/1358）：多个 kind 共享的形状声明为接口数据（`defineInterface`，`apps/p4/plugins/things/interface.ts:204`），kind 用 `defineThing({ implements })` 恰好实现一个、合并进自己的契约；接口的 Chord 契约只为版本与指纹服务，下一版本 `evolveInterface` 记录的 ops 在 kind 升版时重放到 kind 自己的契约上——families 整个移除。归档语义随之定型（commit id: 09aa343c8、aeb8957cc）：归档一个工作区是一条提交，给子树每条活行盖一个全局唯一的 `archivedAt` 值，World 的缓存只存活行，归档提交即时把这些行逐出内存——子树在恢复前不属于任何人的工作区，只有父级的归档列表能从磁盘读到它；恢复经最近的活祖先工作区一条提交完成，带回的恰好是该归档拿走的内容（`apps/p4/plugins/things/archive.ts:1-13`）。things 的后台清扫同样并入 Chord 持久化作业（commit id: 25163a92d），钩子抛错在其运行内重试，连续五次崩溃被切断的运行等新代码再启动。单 schema 的指纹也开了导出（commit id: d9babc2a7、efee093b0）：`schemaFingerprint(schema, name)` 给应用为自己的存储形状计算指纹——同一形状重建得到同一指纹，规范形式版本保持 2 不升，避免迫使已存文档迁移（`packages/chord/src/contracts/fingerprint.ts:66`）。

`Things.make` 的键控创建随后定型（commit id: 8010c71d8 起 7 条）：带 key 的 make 把 id 从 key 派生（`thingIdFor`，以 Pi 工作区 id、kind 名与 key 做 UUIDv5，`apps/p4/src/things/keyed-make.ts:167` 的 derivedId）——同一个 key 删除后再建，得到同一个 id，外部引用不断链。键控 make 按 id 串行：一个 id 上还有未结算的 making、made 或 retire 运行就排队等（`#claims` 一张 id 到等待者的映射，`:72`；取消的等待者退出队伍，commit id: 00b3a9ad4），早前那个事物的退役因此绝不会清掉新事物的数据；id 上已有活着的同类事物直接应答它、已归档的拒绝。活与归档的判定按一次读完成，Radius 这类调用方只认领自己的 make 应答过的事物（commit id: d28c4978d）；make 请求把派生出来的 id 记为 thing，变更规则把键控 make 的首次读钉在该 id 上（commit id: 1c5587e89）；things 存储契约随此升到第 13 版（`apps/p4/src/things/contract.server.ts:315`）。只有 `Things.make` 收 key，普通 make 仍由服务端分配 id。数据形态是"每个 thing 一个值"的 kind 有了现成的声明方式（commit id: d90dcd370）：`<plugin>Plugin.thingValue` 不需要 store 对象、表、查询或写方法——属主是一个宿主生命期本地对象，每个 thing 一份持久化的键控文档；`Value.at(self, thing)` 在 kind 的工厂里钉住并读取这份值，`update` 在属主的一个事务里跑变更函数（函数经内部注册表交接，契约里不携带函数）；thingServer 的 `values` 负责服务它，kind 的 deleted 处理之后退役该 thing 的值。

p4 的访问控制随后整体换成了角色行模型（commit id: 704b07dd9 起）。things 层此前用"链接"表达参与关系，现在 viewer、participant、editor、admin 四个层级外加 none 构成一架梯子，每个位置、每个事物上按参与方（人、组、会话代理）各存一行角色；谁说了算由一个纯函数沿位置向上走到 Pi 层裁定（`apps/p4/plugins/things/role-at.ts:1-6`）：自己的最近行压过更远的组行，更近的组行只升不降，组上的 none 终止该组的授权，自身的 none 移除一切，admin 行穿透 none 与 Private。rule (c) 专管"从上面来的事物"：在下方位置打开时取本地角色与原位置角色之间不低于 participant 的那档，事物自身行上的 none 把人从所有侧面移出（`apps/p4/plugins/things/thing-rung.ts:1-9`）。会话与其代理成为一等公民：会话代理固定是会话的 editor，可配置但改不了 Defaults；私密会话一次提交建成。Share 与邀请链接重写：分享列表记录设置者与角色标签，邀请链接带用途与过期、可指向单个事物，吊销可连带移除链接引入的人。正确性由 World 差分测试保证——随机写序列之后，把每个参与方在每个位置的层级、每个列表答案与参考实现逐步对比，失败序列自动缩短到最短。组（group）的可达性随后补了一个缺口（commit id: df7982def、eb0c8e0b5 起，ERNDL-1723/1664）：组此前只能靠路径上自己的角色行定位，没有角色行的组（建时没带、最后一个角色被移除、位置被删）对所有人不可见，管理者也一样；现在组的页面在它的 home——管理它的 workspace（人的在 Pi、提供方或插件管理的在各自处）——打开，Locate 在 home 处把组答成它自己（管理者、成员与属主可见，他们不在的路径保持不响应）。管理者能从组页改名（World 里的标签按 key 补丁）、删除（连带移除成员关系、指名它的角色行与加入它的链接，成员仍是人；删除会结束组的每个 hold，让它成不了调用的对象）与邀请（邀请表单预选这个组与它在处的角色）。属主身份随后可以授予多人（commit id: b14668218 起 3 条，ERNDL-1787）：`AllPeople.setOwner` 在一条提交里给人 owner 旗标连同他在 Pi 层的 Admin 行、或一并收回；机器的属主保持唯一（`machineOwnerStays` 检查），All people 清单里标出谁是属主。All people 的人行、个人页与 Share 的人员面板上，属主对别人的行看到 Make owner 与 Remove as owner（commit id: f9fb1c2c9），每次都过一道确认；Share 与 Locate 按 Pi 层的 Admin 行显示属主——离得再近的 Admin 行给出的层级相同，从 Pi 层认属主（commit id: c75f17200）。

删除一条事物时"旁边的调用还在运行"怎么办，things 层用重跑清理加逐次计数来回答（commit id: ede4c2dd3 起，ERNDL-1251）。kind 对象的每个方法、每个 made 钩子都在计数之下运行（按 thing 与所在工作区，服务端进程一套计数、由 things 内部构建）；被移除事物的清理运行、被移除工作区的 deleted 与 workspaceGone 通告都经 untilQuiet 跑：只要该 id 下还有调用在旁边运行，就等一轮结束后再跑一遍，直到某一轮旁边再无调用。删除之前已提交的调用靠拒绝挡住后续写入，它迟到的写入也会被移除。计数本身压得很便宜：每个 id 一个数字（闲置 id 留着复用、半数超过 64 个就丢），调用结束即清零，没有每次调用的异步帧或条目——删除基准实测每次等待调用约 360 字节；被旧持有者的替换顶掉的方法按其对象名找到、从条目起计到结算为止（commit id: 38bff154f），准入同时拒绝引用一个已经消失的持有工作区（事物本身还活在别处）；Pi 工作区的引用永被准入（Pi 不会被移除，提供方的 asProvider 持有走这条路，commit id: dc7df3fa5）。停止后的任务不再启动新一轮，untilQuiet 每轮开跑前都检查中止。

p4 的应用插件群以这些基础搭起来。会话是一类工作区加一个 agent thing（commit id: 53dd3b608、465127ced、cbe5cf2fe、3b7037440，ERNDL-1250）：agent thing 的 store、围栏报告与启动通行构成核心，worker 侧按槽位应用 holding（种类部件与接口级部件，绑定按接口版本选择）；会话 worker 的终止是不可逆的一步、由 worker runtime 拥有——闭锁后插件重载都无效，部件的 watch 与 effect、wakeup、Durable 依次关闭然后进程停止，谁先看到会话结束谁就停 worker（`apps/p4/plugins/harness/runtime.ts:1-8`）；归档或删除的会话冻结工作，被停任务写回为 pending。会话按机器规则选起点（机器是实现了 `environments.machine` 接口的 thing，内置 This device 一台，commit id: d83eb932d、4fcda29b6，ERNDL-1261），列表侧配了已读标记：`defineMark` 支持只升不降的数字标记（写入低于存量即拒），ReadAt 标记给出每行的 failed/unread/working/idle 状态（commit id: af18c619b、16e50080a，`apps/p4/plugins/things/marks.ts:17-27`）；每条人或 agent 的输入带 sender 块、随备份一并上传（ERNDL-1485）。会话 harness 内置 code mode 扩展（commit id: 3e2a17a73，ERNDL-1252）：脚本由 pi-codemode 的 worker 沙箱执行——每条脚本一个独立 worker 线程加专属 QuickJS 虚拟机，计算型脚本永不阻塞会话 worker；每台虚拟机堆上限 64 MiB，该上限属于沙箱指纹的一部分，改动上限会让旧脚本的中断重启报"沙箱已变化"（`apps/p4/plugins/harness/codemode.ts:22`）。模型供应商同样成为 thing（commit id: d8408b9f3，ERNDL-1260）：每个 pi-ai 内置供应商一个 kind，凭据经密钥库存取，登录流按供应商记录尝试；pi-ai 的 provider 按需加载——首次登录、鉴权或读账户时才加载对应模块。内置的 Coding 工作区种类自带工具插件的 coding tools，fixed 属性让每个下级会话默认获得（commit id: 0c2b1a807，ERNDL-1275/1277/1278）；starter pass 在插件启动时检查记录，Pi 下没有任何 Coding（活或归档）就造一个并写记录——已删或已归档的不复生（`apps/p4/plugins/coding/starter.ts:1-8`）。工作区可以整体移动（commit id: 7d5e4deab 起，ERNDL-1343）：一条提交内重写子树的 path，只波及目标附近与新旧位置之上的视图；移动前有报告说明会丢失哪些 thing、目标处哪些近堆叠物被替换。机器的在线状态也成了服务端持有的一份连接（commit id: 5b1668bfb，ERNDL-1555）：每台机器一条 pi-env 连接保存在服务器上，机器失联发 `machineGone`，"这台设备"按需经 pi-env 接入，piEnvDaemons 列出在跑的守护进程——会话能不能落在这台机器上，从查询时的猜测变成一次读表。

设备的访问策略先立起了纯函数的一半（commit id: a89e471c0，ERNDL-1845）：各层的限制按种类合并，URL 与命令的匹配器、已安装快照的形状，连同"某一行、某次制造、属主的写入、一次连接尝试、一个锁定字段的写入"各自过不过的判定——全部是可独立测试的函数。

端口转发随后成为一个 thing kind（commit id: 8e2718531 起，ERNDL-1623）：Pi 里种好一份，服务端管理、按机器给读取者，Settings 里有属主的转发、公开与关闭面板；属主可以把一个端口公开（`public: true`，免登录访问）。代理拿到三个工具（`pi__ports__forwards__list`/`__open`/`__close`，经 code mode 暴露，`apps/p4/plugins/ports/agent-tools.ts:39-41`），各自作用于调用对话工作所在的机器；open 与 close 按端口幂等（每端口一条转发），被重启切断的调用重跑安全、复用第一次运行的答案（`api.memo` 按调用任务记住）；每条转发记下打开方式（代理工具带会话与对话，或人在 Settings），后续清理据此判断能关什么。转发 id 限小写字母数字 1 到 24 个字符（Radius 要把它放进 DNS 标签），名字至多 40 字符（pi-env 的限制）。

会话代理获得了一组以自己身份操作事物的原语（commit id: 46c8a919e 起）。`getThing(Kind, id)` 为单次调用打开一个事物：优先经会话走（会话内或下放到会话，按 rule (c) 不低于原位置层级），否则按代理自己的角色在原位置打开；引用随调用作用域释放，任何不可达原因统一为一条不暴露事物存在性的拒绝（`apps/p4/plugins/things/get-thing.ts:1-10`）。`makeAsAgents` 是所有代理创建工具的唯一路径：以代理身份持有目标位置 Workspace 提交创建，创建者成为所建事物的 admin（描述里固定带 MAKER_NOTE）。事物与工作区通过注册表声明自己的代理工具（`apps/p4/plugins/things/thing-tools.ts:1-5`），由 harness 按种类的代理名安装、code mode 下脚本可直接调用；things 插件还给每个会话注入浏览扩展——`things` 列出位置内与下放的事物、`workspaces` 列出有角色的位置、`where` 节说明会话所在与可造之物。会话自身的修改收成两个读写工具 `pi__sessions__session__read`/`__edit`（commit id: cc2c711d8 起）：可读写的字段是 Session defaults（模型、位置、共享、打开方式）加会话名与思考档位，每个字段走拥有它的方法、全部检查在第一次写之前完成；代理原有的 set_model 与独立的 move 工具合并进来，主代理的修改同时成为会话对新顶级会话的默认。代理还能用 open 工具把一个自己可见的事物展示给发起本轮的人（commit id: d5624a513）：worker 端只校验可达性，打开动作由页面完成——观看该会话的设备把事物开在转录旁，不写历史。

会话由此获得一套 subagent 机制（commit id: fc0d458cf 起 15 条，ERNDL-1631）。主对话是一个角色（main，由 setMain 指定），subagent 是会话里的其他 agent，各在自己的对话中、与主对话并排。一个 `subagent` 工具带六个动作（`apps/p4/plugins/subagents/tool.ts:88`）：`spawn`（新开一个，上下文可选 `fresh`——只带任务本身，默认；或 `fork`——从调用者本轮之前的对话开始，它知道讨论过什么、除非 location 另说仍在自己的文件夹工作）、`send`（送消息，到达接收方的下一步、也可以在回合中间；答案回到发送者；顺带恢复已归档的 subagent）、`answer`（立即取最新答案、从不等待，带 working/idle/failed/stopped 状态）、`configure`（改 model、location、tools，null 回到调用者的值）、`stop`（停它的工作，可顺带归档）、`list`。名字在未归档的 subagent 之间唯一，one-shot 答完释放名字；spawn、configure、stop 只有主代理能用，subagent 可以 send、answer、list。工具清单是 allowlist：harness 按它收窄 subagent 的工具（spawn 应答它实际拿到的清单），指定的模型 worker 没有时拒绝、恢复时同样拒绝。报告送到主对话——回答过的运行按答案条目记一次，失败或停止的输入全文记，主代理自己的停止、one-shot、被等待脚本取走的答案不记；每个 subagent 挂一个锚任务，每条消息一个 reporter，spawn 的报告写在造锚的同一提交里，重启后照样送达。脚本侧配套三种等待：`wait: true` 让调用以答案结算（配合 Promise.all 扇出、合并答案），`once: true` 等到答案后归档该 subagent，`schema`（JSON Schema）让它经 reply 工具回答、调用方拿到校验过的结果对象。页面配套 subagents 栏与列表、原位展开的转录与折叠的报告。

subagent 的界面随后收拢（commit id: d2d40697e、06c367632、ad7432138）：全部 subagent 收成一枚摘要 chip 加一份列表弹层，点开一个 subagent 在当前对话旁的标签页里打开，全部归档之后摘要条目保留。代理的工作区工具带上了各位置的事实（commit id: b3dcb3c5f）：RolePlaces 的每行带 madeAt、touchedAt 与 attention 三个事实，按键控补丁随行事实变化更新，没带它的视图从这些行得不到任何东西、页面保持原样；脚本因此能按年龄与空闲程度挑会话。agents 也学会归档与恢复工作区（commit id: 7c8fb98a7）。

会话历史有了独立索引（commit id: f4c68b51f 起 4 条，ERNDL-1634）：一个独立的 SQLite 库存已提交会话消息的全文索引，索引带自己的 generation（重建时换新的代标识）与书签游标（记到哪条提交）；已提交消息按确认批次入索引、一批失败不连累其余（commit id: ce3dc075a），在线转录随 Read tick 进索引（commit id: 2623f313e），代理在 Code Mode 里多出按当前会话权限搜会话历史的入口（commit id: 1e4c12da9）。

选模型的地方随后归一（commit id: 231784c50，ERNDL-1545）：凡是要选模型的位置共用同一个选择器——两个隐藏的触发器分别显示当前模型与思考档位（后者只在推理模型出现），模型清单可搜索、按供应商分组（正在用的排前、这台机器上次选过的次之、最近的再次），桌面端是弹层、手机上是全屏页，选完焦点回到输入框；输入框自带的旧选择器删除（`apps/p4/plugins/providers/model-picker.tsx`、`model-list.ts`）。服务端的界面状态也有了自己的表（commit id: 5307f74ce，ERNDL-1541）：Selections 由服务端代码持有，列表按 `{ screen, selection, workspace }` 三元组键控，备份的会话索引表被它的 Selection 取代；`touchedWithin` 这类"最近被触及"的行经 World 的计时器队列老化退出（`apps/p4/plugins/things/selection-list.ts`）。测试设施也进了 API：`/v1/testing` 提供 testHarness——插件声明一个 harness 部件，里面运行着一个接在假模型上的 agent，会话 worker 就在测试进程内、连到一个测试服务器，插件行为因此可以在进程内全链路验证（commit id: 780b4b0fa，ERNDL-1331，`apps/p4/src/api/v1/test-harness.ts`）。模型提供方这一块随后重做成 ModelProviderV2（commit id: dd33300a4 起 6 条）：每个提供方的模型是它自己的清单对象——目录失败以数据上报（`info.catalog` 带错误原文）、清单行的等待有界且绑定在对象上、失败后的取值整体告知、失败的提供方退出会话的模型清单、移除先于附着时清单为空；提供方所在位置被归档时不列模型，恢复或同 id 重建后回来；Chord 重试期间持有失败的提供方也不列模型（commit id: 50dea9153）；会话的模型清单把各提供方按名字合成一张清单，选择器、输入框、开始屏幕、默认值与 @ 模型对拒绝或失败如实呈现（commit id: ca9c392e0）。内置提供方的模型目录改为从 pi.dev 实时拉取并配 Refresh（commit id: 0dc315b30，ERNDL-1730，`apps/p4/plugins/providers/catalog-cache.ts`）——目录缓存、按提供方的目录模型与刷新动作进入 providers 插件。模型提供方的配置与密钥随后整体进了它自己的 store（commit id: a4c760ddf 起 3 条，ERNDL-1422）：configs 表存每份提供方配置，属主的密钥与头值按请求解析，签名（signedFor）、登录与路由切换、一次请求读哪些变量各有自己的判定；models.json 的形状取自 pi-ai 的部件、pi 为配置值定了语法，提供方配置只有一处检查、模型由它合成（commit id: 81790ea6c）；shell 环境的读取收进一个 `runProgram` 执行器（限额与信号随导出），一次读取失败告知跟随者、停止过的值压过缓存里的旧值（commit id: a6fb19de8）。

MCP 服务器进了 p4（commit id: 1006418a4 起）：用户在 Settings 添加服务器（存为事物 kind），连接对象被所有持有者共享、最后一个持有者离开才断开；连接遵循服务器能力协商——没有 tools 能力就不列工具，订阅服务器的 announcements 重列工具，报错或失联先 ping 确认、按指数退避（1 秒到 60 秒）重连，重连期间保留旧工具（`apps/p4/plugins/mcp/connection.ts:1-14`）。HTTP 服务器的 OAuth 登录走 p4 统一的凭据流程（本机回环回调、地址必须 HTTPS），轮换后的令牌写回密钥库。工具以 `mcp__<server>__<tool>` 命名（`packages/mcp/src/naming.ts:18`）：非法字符转下划线、超长加哈希、重名双方加哈希防串名，每个服务器一个命名空间进代理的 code mode（`apps/p4/plugins/mcp/worker.ts:60-71`）。底层 pi-mcp 包两处加固：stdio 服务器自行退出时传输层立即终止其进程组，防止包装脚本里的子进程残留；OAuth 回调服务器对无法解析的请求目标回 400——本机任意进程都能向它发请求（`packages/mcp/src/oauth/callback.ts:130-135`）。

pi 1.x 的 `mcp.json` 文件随后也有了 p4 形态——一个新的文件 kind（commit id: 69e0169be 起 10 条，ERNDL-1573）。agent 持 Read tick 时，mcp.json 的 stdio 服务器运行在 agent 工作的位置——会话每段对话所在机器与文件夹——工具进代码模式、与 MCP 服务器 thing 的工具并列。两个开关选文件：机器文件（会话所在机器的 `~/.pi/p4/mcp.json`，默认开）与项目文件（工作目录的 `.pi/mcp.json`，默认关——一个文件夹的文件会在会话一开始工作就启动程序，所以按位置逐个打开，项目上带 Override）（`apps/p4/plugins/mcp/files-kind.ts:9-17`）；改开关是 Edit tick，人要 Editor、agent 要 Admin——改它就是改启动什么程序。解析按"文件不可信"设定（能写机器文件的人写的、agent 也能改，`apps/p4/plugins/mcp/file-config.ts:1-8`）：只收 stdio 服务器、在位置上以机器自己的环境运行；逐项拒绝并给出理由——HTTP 服务器（请求在哪运行、登录到哪都是开放问题，去 Settings 添加）、凭证字段（auth、oauth、headers：文件不决定凭证去哪）、放置字段（runOn、shared）、`${NAME}` 变量展开（环境值指名它自己的变量除外，如 `"TOKEN": "${TOKEN}"`——程序继承机器的 TOKEN；Pi 不展开变量）；项目文件只能把机器文件的服务器开或关（只带 enabled 的条目）、绝不重定义；名字会撞出同样工具名的（`a-b` 与 `a_b`）第一个之后拒绝；文件上限 256 KiB。每个服务器首次尝试连上、失败或 1 秒未连上即算数（`apps/p4/plugins/mcp/file-servers.ts:79` 的 `CONNECT_WAIT_MS`）。mcp.json 设置页的一个部件随后把一个 worker 留在了 awake 状态（commit id: d2f33d1ce）：部件此前在会话 worker 上持有 McpFileStatus，开着就等于有人随时要读、worker 空闲超时永不触发；现在改为 worker 终生在服务器上持有 McpFileReport 并就地报告，页面只在该 worker 的持有出现在 `host.references` 里时显示最近一份（链接断开或空闲停止即移除），报告缺失让 worker 在插件重载之类的情况后重新报告——`SessionWorker` 与 `ServerRuntime.followWorker` 这两个只为它存在的跟随机制随之删除（commit id: 1cec863c2）。

mcp.json 随后收下 url 形态的服务器（commit id: 0da15ab90 起 4 条，ERNDL-1823）：文件里可以写 url 条目，MCP 客户端跑在会话 worker 里、每个请求（OAuth 的也算）都从会话所在机器的连接发出——This device 用普通 fetch，SSH 与 Radius 机器走 pi-env 的 connectionFetch（commit id: 83fac8734 给 pi-env 补了 http 请求通道与 connectionFetch）；OAuth 流程与刷新令牌留在 Pi 的服务器上，worker 每次请求取一枚访问令牌——登录带目标（commit id: 580e9718a），登录与 auth provider 接受调用方注入的 fetch（commit id: 05ef087bc）。服务器的键是别名加 url（回环地址再加机器），MCP 服务器 thing 带别名、同键时压过文件条目；文件登录归属当先生效的 MCP files thing、从 mcp.json 设置部件发起。

Radius 服务接进了 p4（commit id: 737f4e812 起）：单一设备码登录后，Radius 名下的机器（运行 pi-env 守护进程）自动同步进来；到 Radius 机器的每条通道都经服务器上的本地中继——连接写入一次性 ticket 与机器令牌各一行，中继校验 ticket 持有者仍可用该机器后打通双向转发，owner 的 Radius 凭据永不下发到 worker，吊销 ticket 立即断开其全部通道（`apps/p4/plugins/radius/relay.ts:1-8`）。Radius 同时作为模型提供方出现（订阅配额、无单价，可从设置关闭），备份目标也可选 Radius 账户。它名下的三类事物随后改按 key 保管（commit id: 6fd97258a，键控 make 的第一批用户）：模型提供方建在 models 键下、MCP 服务器建在 mcp 键下、机器建在其 Radius 服务器 id 下——开关关了再开、机器从清单消失又回来，id 不变，指向它的模型选择与位置引用继续可用。

Radius 的登录随后收归一条 OAuth 流（commit id: a121b4a5c）。此前的形态是设备码加 Radius 插件自己的 OAuth 客户端；现在 Pi 的 Radius 登录只是指向一个 `pi.providers.radius` 登录的指针，凭据不再是自己的一份——bearer 取自该登录的 authorize，每次新 bearer 都对照固定主体核验、仅限 OAuth、绑定自己的网关（`radiusGateway()`，基础层一条规则），代次（generations）保证过期的工作盖不掉更新的选择；Radius 插件自带的 OAuth 客户端、`pi.radius.model-provider` kind、它的同步与模型开关一并移除，老登录丢弃、属主重新登录一次。全局 Radius 此后自有其登录、并可选择提供模型（commit id: fd7752ffd）：与独立供应商共享 pi-ai 的登录与刷新代码而不共享凭据，模型开关开着期间链接的 Radius 供应商保持在稳定键之下，其 OAuth 尝试与独立登录互相隔离。页面发起的登录走 HTTP（来源取 Chord 的准入、绝不信页面输入），公共回调路由为 pi-ai 的 `catchRedirect` 接住浏览器回跳——仅回环流程限回环来源、state 必填、同时只允许一次进行中的尝试；共享登录表单自带"Doesn't work?"（粘贴地址）与"Use a code instead"，`methods` 限定表单能提供哪些方式、`browser` 标记从 provider 页面开始的方式。Home 把 Radius 的引导卡放在属主第一位（先登录、再远程访问、再把 Pi 链到 Radius）。一个浏览器够不着的场景单独处理（commit id: 5d566e941）：仅回环流程（Anthropic、未接截获器的 Radius、MCP 服务器的回环回调）把浏览器送往 `http://localhost:<port>/callback`，从手机或另一台电脑经 Pi 的公网地址访问时那个页面加载不出来；表单如今先问这个浏览器到不到得了流程等待的地址，到不了就从第一步起把"登录后把浏览器显示的无法加载页面的地址粘贴到这里"立为第二步，粘贴按地址、地址带查询、`code#state`、裸 code 四种形态识别，state 由流程核验。拒绝再次登录时，原因写在它自己的表单里（commit id: e430e8099）。中继通道的配对随后改用一次性 ticket（commit id: df0990f5d）：宿主链接请求通道票据（`?channel_tickets=1`），连接打开消息里带票据的通道用 `x-radius-channel-ticket` 打开中继套接字——Radius 按票据配对通道、不再重复授权所有者；不带票据的旧中继走原 bearer 路径，网关拒绝票据升级时用 bearer 再试一次；票据在日志里与 bearer 同样脱敏。

Radius 的模型清单随后改成按登录存组织清单（commit id: d7312ccd5 起 3 条，ERNDL-1730）：Radius 的模型来自它网关的组织清单、每次登录保存并配 Refresh，OpenRouter 与 Radius 的登录各自显示账号自己的模型清单（commit id: 3770d41ce），模型清单的检查调度与存储形状统一成一套、Radius 只留 p4 能用的模型（commit id: 74d7f1fbf）。开关的写入随后有了只落库的快路（commit id: 744c337ad，ERNDL-1844）：RadiusSync、ProviderSync 与 McpSync 上的 `writeSwitch` 写下开关、唤醒对应的 pass 但不等它——给 pi.json 的推送用，`setOn` 仍然等待；锁定的种类其梯级表不带锁扣下的 tick（`lockedTable` 与 `checkWithholds` 的声明策略，commit id: 0375fc8aa）；MCP 文件的开关一关，该位置的文件服务器在任何 await 之前立即撤走（commit id: cb66f3a7b）。

SSH 主机成为事物 kind（commit id: 0b35a3ca6 起）：首次连接扫描并展示主机密钥指纹，信任后记录、变更即报错（`packages/env/src/ssh.ts:243`）。托管密钥存密钥库、经服务器私有的 ssh-agent 使用，连接器按检测到的远端系统部署 pi-env 守护进程（`ssh.ts:476`）；密码登录由服务器为该主机维持一条前台 ControlMaster 连接——密码经 askpass 提供且永不下发，服务器与所有 worker 的后续连接都走 master socket；Windows OpenSSH 无 master，密码主机直接拒绝（`apps/p4/plugins/ssh/master.ts:1-8`）。ssh-agent 与 `ssh-add` 的协作修过一处进程级故障（commit id: 7f57a7ab5）：`ssh-add` 在读入它的输入之前就退出时，对已关闭 stdin 的写入以 EPIPE 失败且无人接住，错误沿未处理异常弄垮服务器进程——负载之下 `ssh-add -L`（不读输入）就能触发；现在按其退出码判定这一情形。

提示词的来源随后补了两路。prompt 插件的 instructions（commit id: fb9cfb972，ERNDL-1528）：人在设置里写的一段文本，以 `workspace_instructions` 提示词节进入各 agent 的系统提示词（就近的最后注入），读写各一次（读给人和 agent、编辑只给人）、不限长度与语言；Coding 与新项目自带空的起步 instructions（commit id: fc0572843）——此前 Coding 自带一段内置起步指令，项目自己的 Project rules 反而被这段内置文字顶住。AGENTS.md 文件走另一路（commit id: e063c3e80，ERNDL-1529）：Pi 上的一个固定 thing 管三个开关——服务器的全局文件、会话所在机器的全局文件、工作目录向上到 / 的沿途文件，就近覆盖，内容按 pi 的 `project_context` 节注入、每次请求经该请求的环境现读；全局文件暂放 `~/.pi/p4/AGENTS.md`。输入框的 @ 提及成为结构化数据（commit id: 97be36437，ERNDL-1496/1430）：composer 的 @ 补全由 p4.mentions 插件声明类型（人与 agent 是第一批），提及以数据形式存进输入、发送时才以 agent 身份展开一次——存的是"提到了谁"，而非展开后的文本。会话界面的挂载点随后统一（commit id: bcfaf0cc0，ERNDL-1556）：SessionParts 让插件在会话头部加条目、开一个带独立地址的侧边窗格，旧 CodingSessionParts 移除，Components 覆盖规则一并收拢。

AGENTS.md 的加载随后升级为受监视的按位置加载（commit id: 4be38e46b 起）：p4 worker 对会话工作的每个位置（机器加文件夹）维持独立加载——先建文件监视器再读文件，从 / 到工作目录每一层加服务器全局文件，变更后在下一次请求时重读、两次之间零读取；每个文件是独立的提示词节，编辑一个文件只重发它自己的节，节数固定为历史最多文件数（空位渲染一行占位文本），位置移动不引起节增删、提示词缓存保持温热（`apps/p4/plugins/prompt/project-context.ts:1-15`）。文件夹文件名按顺序取第一个能读的：`AGENTS.override.md`、`AGENTS.md`、`AGENTS.MD`、`CLAUDE.md`、`CLAUDE.MD`——有 AGENTS.md 时 CLAUDE.md 不进提示词（`project-context.ts:179`）。节的 key 就是文件路径——本机文件用路径本身，别的机器的文件用 `<机器名>:<路径>` 区分（`apps/p4/plugins/prompt/project-context.ts:119` 的 projectContextFiles）；会话的 Settings 里也列出 agent 实际拿到的文件清单（由服务端给出、每个位置各一份，commit id: 5eae1fa26、eefae9281），没有任何文件也不需要 instructions 的位置不发任何节。路径能做节 key，靠的是 durable 的一条形状规则（commit id: 72a81685f）：节 key 只是它的身份，只有 tagged 节的 key 会变成 `<key>` 标签、才必须匹配 `^[a-z][a-z0-9_-]*$`（`packages/durable/src/harness/registry.ts:94` 的 TAG_KEY）；untagged 节的 key 收任意非空字符串，空 key 仍拒绝、instructions 仍保留。一次 run 在其开始位置工作（commit id: f08204c80 起）：harness 在 run 的第一次环境调用时把会话位置钉住，直到 run 结束，位置中途变化不影响进行中的 run；代理与人都能改位置，修改明确标注从下一次 run 生效，移动会预热新文件夹的 AGENTS.md 加载并关闭旧文件夹的监视器（`apps/p4/plugins/harness/contract.worker.ts:152-158`）。@ 提及的覆盖面随后铺开（commit id: adaa8a0e1 起）：文件提及支持工作目录之外的路径（逐层补全、解析符号链接、排除 pi 数据目录，`apps/p4/plugins/files/complete.ts:1-9`），模型与思考档位可以 `@<模型名>`、`@thinking <级别>` 提及（解析成代理可直接使用的选择，`apps/p4/plugins/providers/model-mention.ts:1-5`）；展开在 worker 端并行执行——前 20 条提及各开独立调用作用域，输入预算按序分配，草稿里删除提及即丢弃其展开缓存。@ 补全随后按作用域变宽（commit id: 5a32becda）：会话存在之前（开始屏幕）与存在时行为一致，候选清单按位置渲染每种提及类型的来源——composer 自己的排前，草稿里每个提及 chip 把它类型声明的作用域位置加进来（workspace chip 加它的 workspace、folder chip 加它的文件夹），两处都命中的条目按 key 只显示一次；裸 `@` 直接列出全部模型与思考档位；workspace 提及为代理展开成那里生效的会话默认值与把会话工作移过去的编辑调用。会话侧栏新增 Files 面板与统一的文件选择器（commit id: 34835d3b9 起）：桌面端树形浏览、手机端面包屑，上传带进度与同名询问；全新的位置选择器（机器状态、home、最近文件夹、逐层补全）统一用于会话运行位置、项目位置与备份目标，新会话默认起点改为机器 home。输入框随后支持附件（commit id: 5feccedd7，ERNDL-1511）：粘贴、拖到对话上或点 Attach 选择，立即上传到对话工作所在机器的会话上传目录（`~/.pi/p4/uploads/<会话>/`），以"Upload > 名字"的 chip 带进度进入；落定后成为 `pi.files.file` 提及——发送时经文件提及的展开给模型图片块；超过 25 MB 不收并提示（`apps/p4/plugins/transcript/uploads.ts:58` 的 ATTACH_MAX），上传失败的 chip 变为失败态、提供 Retry 并扣住发送；Files 上传通道本身的上限是 2 GiB（`apps/p4/plugins/files/contract.ts:199`）。Files 面板随后也能播放声音与视频（commit id: 2d39829e4）：从一天有效的下载地址按 range 请求读，下载路由按文件名判媒体类型、其余一律 application/octet-stream 并带附件头，页面 CSP 加 `media-src 'self'`。@ 文件搜索随后改走 pi-env 守护进程的常驻索引（commit id: 3943d1e2b 起 6 条）：守护进程把文件夹走一遍、此后每个查询在守护进程侧排序（`openFileSearch`）——一次查询约 1 毫秒，此前每次落定的查询都要完整列一遍目录；这份索引每个 Files 对象保留一分钟、过期后在后台刷新，没有搜索能力的旧守护进程与包含 Pi 数据目录的文件夹仍用列目录回退。点开头的路径（点文件、点文件夹里的东西）在搜索与路径补全里排到最后，查询本身带点时才按原样参与排序。技能随后也进了 p4（commit id: 9b5521d69 起，ERNDL-1702）：服务器在会话工作的机器上找技能——用户级 `~/.pi/p4/skills` 与 `~/.agents/skills`，项目级工作目录的 `.pi/skills` 与向上到 git 根的 `.agents/skills`，名字冲突时项目压用户；按位置监视与共享，代理与人都要过机器规则准入。worker 持有清单并向 agent 提供 pi 的 `<available_skills>` 节，技能本体由 agent 用 read 工具按需加载；技能也可以 @ 提及（会话还不存在时开始屏幕上就行），发送的是 pi 的 skill 块。skills kind（`pi.prompt.skills`）与 AGENTS.md 文件同一套 override 语义，带 user、project 两个开关；Settings 列出每个位置的技能、被跳过的带原因，AGENTS.md 清单与它共用按位置的监听、路径帮助函数与页面位置。提示词模板走同一套发现（commit id: cd63ef16a，ERNDL-1717）：`~/.pi/p4/prompts` 或工作目录 `.pi/prompts` 下的 Markdown 文件按 pi 的规则成为模板；消息最开头敲 `/` 列出它们，发送时 mentions 插件的斜杠重写把全文替换成填好的模板——模板没用到的参数保留在模板之后的下一行，参数里的提及 chip 移回它们的位置；生效的 templates thing 与它的开关决定哪些可用，清单只为这一次发送持有。技能与模板共用 frontmatter 解析器、开关存储与表单、composer 的位置逻辑；服务器的清单保留两个来源的全部条目，持有者先按开关过滤、再按名字挑赢者（项目压用户），一个来源被关掉不再把另一个来源的同名条目藏起来（commit id: fdd526066），技能提及同样跟随开关——关就是关。shell 启动文件夹的监视在 Linux 上认错过一次自己的目标（commit id: d16b92e56，ERNDL-1770）：文件夹被删又在原路径立刻重建时，ext4 会把被删者的 inode 号发给新建的文件夹，按身份判断的监视逻辑把新文件夹当作同一个，继续守着已经死掉的监视对象、此后每个编辑都漏掉；现在把"以该文件夹自己的名字发生的改名"按目标消失处理——inotify 的 delete-self 与 move-self 本就以指向该文件夹的 rename 到达，仍指向它的属性变化照常检查。

密钥存储换成了加密的密钥库（commit id: 929833ec8、cd186d356 起，ERNDL-1282）。p4 内置 secrets 插件提供只在服务端的密文存储：AES-256-GCM 加密，每次写入用新 nonce，认证数据绑定该行的 token 哈希、行引用、thing、vault、密钥版本和 revision——密文与这些身份任一不符即解密失败；解密拒绝非规范 base64 并限制解码分配，明文字节在每个路径上用完清零（`apps/p4/plugins/secrets/secret-encryption.ts:1-15`）。密钥与密文分离：密钥由 vault 后端保管，内置的文件后端依赖 POSIX 文件权限保护、内存里不缓存密钥；密文表是 secrets 插件的私有表，只存 nonce、密文、tag 与密钥引用，单个明文值上限 64 KiB（`apps/p4/plugins/secrets/contract.server.ts:1-24`）。首个用户是 providers 插件——模型供应商凭据不再明文存储；thing 删除时走生命周期清理，写入失败可恢复，凭据不可读时不阻塞供应商恢复。登录的凭据替换随后改用全新 secret（commit id: 33a7ca115，ERNDL-1521）：每次供应商登录写入一个新密钥值，靠 `expectedRevision` 让过期的写入以 `p4.secrets.changed` 失败——同一 token 与 vault 之下换 nonce 与 revision，被拒绝或中途放弃的写入与显式重登一样走停用路径。vault 后端随后开放为可插拔（commit id: 10724db88 起）：密钥保管与密文数据层彻底分离，kind 实现 `VaultBackend` 接口——按需持久创建 256 位密钥、返回 SHA-256 指纹、绝不覆盖（`apps/p4/plugins/secrets/vault-backends.ts:22-27`）；既有密文经"准备、发布主 vault、重写密文"三段式整体迁移（`apps/p4/plugins/secrets/vault-migration.ts:1`），密钥表按存储演进规范升版本，旧库可打开。p4 启动时还能从环境变量与 pi 1.x 的既有凭据文件导入模型 provider 登录，且只在服务端进程所在机器读取——不跨机器搬运凭据；provider 的凭据存在但无法读取时，界面重新发起该 provider 的登录（commit id: 902cd683f 起）。导入的形态随后细化（commit id: 83522c560）：引导区一个"登录 provider"区域两张卡——Sign in 与导入既有登录，登录过任一 provider 后只剩导入卡；导入不再收 OAuth 订阅（订阅要单独登录）；shell 环境变量里的 API key 复制进密钥库并保持同步——这种登录记住来源变量（`source: { kind: "env", variable }`），变量值变化时替换密钥库里的副本；pi 1.x `auth.json` 的 API key 仍作为纯副本导入。托管的 MCP OAuth 回调也接受落在 Pi 自己的 HTTPS origin 上（commit id: 25378384d）。vault 的保管人添了 macOS 钥匙串（commit id: 5102297f7，ERNDL-1521）：属主的 Secrets 设置里在 macOS 可选 Keychain 保管密钥——键不可变且经验证、密码只经管道进出；文件 vault 的既有恢复路径保留，备份恢复遇到 Keychain 保管不可用也有处理。Secrets 设置页随后成形（commit id: 0dd0520fe）：密钥库的迁移控制放进设置。恢复时旧密钥的去向也定了（commit id: 8a6ac30d9，ERNDL-1812）：Settings 的 Recovery key（仅属主）随时能取 vault 的 32 字节密钥（分组 base64url，每次现读、不进状态与日志）；恢复后发现密钥缺失，交接记录改为等属主决定——粘贴密钥的先对照恢复出的 vault 指纹核验、再写入文件 vault 的路径（0600、旧 vault 保留，带走的登录进保留下来的那个 vault），声明没有的按原样收下新 Pi 的 vault；之后的记录在选定后立即应用，交接带一个可选的收尾钩子、新 Pi 的密钥文件不再使用时删除。

页面与显示它的宿主之间有了一份共用的桥协议（commit id: 033fa2827、3a3b72451、a1facea10、80b1c6187，ERNDL-1474）。host bridge 是双向消息协议：页面向宿主报告外观变化与离开，宿主向页面发带编号的值（变更不要求应答）与能力清单，页面首帧上屏后应答一次 ready（`apps/p4/plugins/host-bridge/bridge.ts:40` 的 `VERSION = 1`、`page-bridge.ts:1-14`）。能力三个：`pointer`（窗口拖拽只在页面标记 `--app-region: drag` 处生效）、`route`（页面用文本报告路由，宿主经 `/v1/web` 移动它）与 `signIn`（宿主能把人登录进去：没有登录的页面经桥报告 `signedOut`，宿主代为完成登录后页面恢复正常，commit id: de8fbb14b，`bridge.ts:104` 的能力类型）；值里可带 `linkBase`，页面上指向自身路由的链接据此生成 href，复制出去的链接与点击行为一致。每条消息携带版本，版本不符或未知消息静默忽略；文档隐藏即发 bye 并终止该次访问。macOS 的 WebKit handler、Windows 的 WebView2 通道与 Radius shell 的跨域 frame 用同一份规格。

无登录页面的判定从宿主的猜测改成了注册表（commit id: 038c51a75、51adca7ca，ERNDL-1474）：插件的服务端 facet 可以贡献 SignedOutScripts——普通脚本，由 base 以随机 nonce 塞进每个页面的 HTML，各自带一道"本页面没有登录"的检查；宿主桥自己的无登录脚本也走这条路，页面因此能声明自己处于无登录状态。服务器拒绝的登录不再原地渲染"已登出"：页面忘掉 token、整页重新加载，与主动登出同一条路——所有无登录页面都是"没带 token 启动的页面"（commit id: e9573d9e5）。`signedOut` 报告随后带上它应答的那次 `hello` 的编号（commit id: b98140b85）：宿主只在编号达到最近一次 hello 时才受理、且当作 ready 一样对待——迟到于前一个文档的 `signedOut` 从此有关闭的判定，两个桌面壳的窗口表同步接上（commit id: c72fcfeb4、66d228edb）；macOS 侧登录步骤失败只让该窗口的行重新开始，不波及其他行（commit id: 24d2f7ffb）。

插件的运行时治理收进了一个页面（commit id: 73e1fadac 起）：所有者获得统一的 Plugins 页——状态行、一键应用、每个插件一行（标题、图标、状态，failed 与 changed 优先），行内面板展示文件夹、各主机失败、facets、发现问题和上次应用；独立的 Super Admin 应用移除，能力并入 Plugins 页与设置。代理获得两个治理工具：`pi__control__plugins__apply`（与 Apply 按钮同一条应用路径）与 `pi__control__plugins__restart`（应答后服务端关闭、由 supervisor 重新启动，无 supervisor 时拒绝）；每个调用先检查该代理在服务器机器上持有工作——等同 shell 权限，收回角色即刻拒绝（`apps/p4/plugins/control/agent-plugins.ts:1-6`）。配套的服务端 API 让插件代码在外部世界变化时同步事物（remove/rename/nameOf/owner，commit id: d18014ed7 起）。p4 全部内置插件改名 `pi.<plugin>` 前缀，代理工具名相应变为 `pi__<plugin>__<kind>__<verb>`（`apps/p4/src/api/v1/agent-names.ts:12-14`），代理名与声明名互逆可读、harness 在边界转换、存储里不存代理名；`pi.` 前缀约定保留给 pi 核心（基础包、内置插件、durable），仅约定不强制检查（commit id: 8b70ad1eb 起）。

插件仓库自身的检查随后成套（commit id: 59cbd9187 起 7 条，ERNDL-1666/1667）：`p4 plugin` 拿到动词分发的入口，`p4 plugin check` 逐条报告一个插件仓库的发现——一条一行或 --json，有错误以退出码 1 结束，规则覆盖 manifest、制造者、package、exports、README、CHANGELOG 与 tsconfig；配套的脚手架与 examples/hello 示例插件、给作者的 writing-plugins.md 指南一并给出。插件的开关与来源随之有了自己的存储（commit id: c3a9c85a8、c98298a0d）：开关与来源存在基础层的本地、发现之前在 Chord 之下读取并沿用 Chord 目录的拒绝判定；来源按人书写的方式无损保存——请求、键、标签、符号链接名，语义版本进基础层，来源的 /v1 数据与 changelogSince（自某版本以来的变更）随之提供。

p4 的公开 API 面随后按同一套纪律重组（commit id: ecf0270f1 起 11 条，ERNDL-1704）：基础包的入口（`/v1`、`/v1/server`、`/v1/worker`、`/v1/web`，加测试专用 `/v1/testing` 两口）只导出基础包自己的名字——Chord 根、pi-schema、Durable 与 pi-ai 的根；things 层（store、World、服务端对象、运行时、页面注册表）从插件搬进基础包、由核心 facet `pi.things` 服务；每个内置插件对外可用的名字就是它的契约子路径——`package.json` 的 exports 声明四条模式（`./v1/server/*`、`./v1/worker/*`、`./v1/web/*`、`./v1/*`，各指向该插件的 contract.server.ts 等四个契约文件，`apps/p4/package.json:41-59`），插件之间也只许经 `@earendil-works/p4/v1*` 互相够到、不许跨文件夹用相对路径。边界由一份 AST 测试守住（`apps/p4/test/api-surface.test.ts`）：基础包的静态导入图里不得出现任何插件文件、每个宿主的文件夹不得被其他宿主的入口够到，测试文件的越界导入逐条记在例外清单里（`apps/p4/test/api-surface-tests.json`）、重命名时同步维护。

页面 API 随后迎来一轮整体重造（commit id: 13f84372f 起，ERNDL-1744）。页面组件拿数据的方式收敛成一个持有对象：`Hold`/`Held` 带读取集合（read）、数据（data）、按当前授权逐项的 can/plain 快照、`useAction` 的调用结果，页面槽位（page slots）按目标键存视图（`apps/p4/src/api/v1/web/held.ts`、`page-slot.ts`、`access.ts`）。持有对象自己带上读追踪：一个成员被读了却从未使用，按钩子调用在卸载与页面隐藏时报警告（`reportWarning`，commit id: cb2b8f8b7），测试助手遇到警告直接判失败——"读了不用"是过度读取的直接证据，警告的调用点带压缩产物里也认得出的名字与行列。页面持有物（pageHold）明确豁免在追踪之外：它本来就为后来的读者保留跟随集合（commit id: 98a5bd2c5）。所有内置插件随之迁到这套对象上，迁移同时清出一批按整对象订阅导致的重渲染：Radius 机器列表里一台变化只重画那一行、MCP 服务器与工具表同样按行拆分、模型选择器只重画变化的模型行（列表逐字段相等则保持引用，commit id: 15d4718a8、a5b75dde0、8e675ccff）。页面上各处注册部件的位置也统一成一条规则（commit id: 657e37b31 起，ERNDL-1744 与 ERNDL-1404）：注册名一律是 id、component、icon 三件，部件的读取函数与 component 并排声明；kind 不再声明自己的 view id 清单，页面的注册表就是唯一的清单。窗口级别的 chrome 也定了形：每窗一条标题栏，屏幕经 `TitleBarItem` 槽位（前导或后随）与 `TitleBarTitle` 填充，应用不放置条目时 chrome 补上自己的切换器、状态与账户（commit id: 267cac78c）。对象之外的代码要同步读注册表时用 `host.usableRegistry`：此刻能给出可用值（已发布、有提供方、首次合格组合之后、版本在服务、未开始关闭）就返回值，否则 undefined，语义与 `host.registry` 的解析共用同一个判定（commit id: 970404c7a、59905912b）。

链接与导航的规则也一并收敛。链接有了统一的形态：`/at/` 到达地址（arrival address）加 `useLinks()` 返回的带标签 `Destination`，`href`/`open` 都是它；`Links.replace` 表示原地替换当前历史条目的移动，被拒绝的到达在其地址处显示 Not available（commit id: 7795b456d、c1e3426af）。应用归属一条规则裁决（appOfLink，commit id: 5792b3e96，ERNDL-1736）：工作区自己声明了 "Opens with" 就用它，否则用绘制当前页面的应用；应用链接在渲染期间不读——`useAppLinks` 从持有行取数据、`useOpenAppLink` 在点击时才解析，同一目标的打开合并为一步。下一地址加载期间"仍然显示的内容"同样归一条规则（drawnPage/`useDrawnPage`，commit id: d68b853e2 起，ERNDL-1736）：chrome 的 frame、页面宿主的渲染、视图宿主的绑定都走它——保留的应用按 id 从活跃注册表重读、被拒绝的打开不绑定任何东西、回到原页面时什么都不变；仍绘制的页面转正后会补问自己欠下的地址修正（commit id: ef12ef5dd、7ada07124）。面板焦点补齐了"按下即聚焦"（commit id: 96e727577，ERNDL-1734）：在面板自己的头部或主体内按下，经原生捕获阶段的 pointerdown 调 `onFocus(pane, { by: "press" })`，宿主对按下做替换式入历史、对 tab 做推入——面板里一次随后打开东西的按下于是只有一步。这条规则随后学会了让路（commit id: f7852b449 起，ERNDL-1770）：打开动作（链接或标了 `PANE_OPENS` 的控件）单独成一步，按下不再先替换焦点——此前从文件树打开 `a.txt` 会先原地聚焦文件面板、把当前显示的 `app.ts` 从历史里挤掉，Back 就回不到原处；现在布局在 pointerdown 时从 DOM 判定，指向链接或带标记控件的按下不触发聚焦，只处理主键（中键开新标签、右键出菜单都不动焦点与历史，commit id: ef1aea8dd），全部内置打开控件要么是链接、要么带 `PANE_OPENS` 标记（commit id: 39d7b7900）。页面渲染的代码高亮补齐了语言感知（commit id: 6c676f71d 起）：一个 Shiki 服务两处——Markdown 代码块与工具步骤的代码（脚本输入按 JavaScript、参数按 JSON、读取输出按文件语言、写入内容按路径、编辑差异按文件两侧分别记号），只给屏幕上的行上色（64 行一组，用 IntersectionObserver 判断哪些行显示，词法状态逐组保留），1 MB TypeScript 整页上色要 233,000 个 span、480 MB DOM，按屏上色后约 2,000 节点；Files 文本查看器随后按文件名的扩展选语言（commit id: 256bda3d9），高亮只保留显示范围、语法重建后存活、加载完成即时上色（commit id: f50691590），超出 Shiki 单行上限的选中继续有效（commit id: 5d5ea25ae）。

会话的几件小事随后定形。新会话不再要求起名（commit id: 283545629 起）：worker 找到第一条输入后以其派生名字，人显式改名则占位结束。在线状态基于 Chord 的引用计数（commit id: f299275c1 起）：每个显示会话的页面持有一个 presence 对象，服务器端按引用聚合出人数与前几个名字，不落库、不计时。会话区改为 pane 网格布局（commit id: ad811bb7d 起）：转录与打开的视图进统一布局、按会话持久化，脚本在结果里打开多个事物也能全部开出，手机端退化为横向条带。输入框页脚随后常驻三项指标（commit id: b097416cc）：上下文占用（对模型窗口的比值，如 "9.3K/128K"）、最近一次请求的缓存命中率、会话花费（整美元），各点开一个弹层看明细；数字从已提交状态在页面侧推导（最新回答的用量、会话的 pi.usage 记录），每个提交渲染一次、绝不按 token 渲染。排队中的消息也能收回（commit id: 90a430547，ERNDL-981）：自己排队尚未处理的消息旁边给出 Edit 与 Cancel，改完或撤回都发生在它被那一次运行应答之前。转录步骤的呈现随后按工具类型定形（commit id: d7c15997b 起，ERNDL-1670-1673）：bash 的一步是一个终端块——命令只出现一次、输出显示最后 10 行（运行中实时刷新）、"Show all N lines" 原位展开、失败命令标色、溢出的输出以一行文件引用带过；每个完成的步骤在标题行末尾显示调用的实际时长（失败时写作 "exit 1 · 2.3s" 的形状），时长取自 durable 的运行结果；打开的步骤把调用读到的图片计为输出，不再显示"无输出"。页面钩子随后稳住了身份（commit id: e3cbc23cd，ERNDL-1732）：钩子此前应答渲染中现做的对象字面量与内联函数，按它们做比较的 memo 或 effect 每次渲染都执行，一个被反射进父状态的值以每秒约 57000 次渲染空转；现在应答按来源与变更缓存（列表的 ready 应答每份列表值一份、hold 的应答每份引用加状态与授权一份），内容没变时钩子保持同一个对象。web 页面带 manifest 与 service worker（commit id: 7f0944376 起），安装后可离线启动。

文档成为一类事物（commit id: bb2d1d9f2 起 7 条，ERNDL-1855-1859）：文档 kind 带自己的 store 与发送方式，代理拿到读写文档的工具与文档的 @ 提及、写入带基准版本（并发编辑以基准比对，commit id: 4aab82719），页面有视图、版本与编辑模式，读者读到的位置由视图绘制方按块保持（commit id: c79da8ccf）；文档随后改成 Markdown 文档（commit id: a159e3de4），系统提示词明确要求代理把做出的东西展示成文档（commit id: fb5d28268）。

有状态的 HTML 部件随后进会话（commit id: 7d0e4a7f0 起 3 条）：`pi.state` 给每个部件一份按键控的 Chord 文档、帧内乐观更新；`pi.presence` 报告谁开着这个部件与每帧的活跃值，并区分一帧在前台还是被别的窗格挡住——开着但在场外。

会话终端的绘制也算了成本账（commit id: f32b40194、6b41c5d0c）：一帧的读取改为一次调用把每个单元格的样式与文本送进 libghostty 的驻留内存视图——整帧每秒帧数约 7 倍、每帧分配从 29 MB 降到 1 MB；屏幕重画只重画单元格与当前显示不同的行——程序整屏重绘同样内容时不再产生任何 DOM 工作。

**两个桌面壳共用 p4 的登录与窗口表，应用自身捆绑运行时。** `signIn` 能力随后在两个原生壳接齐：macOS 与 Windows 的壳都让无登录页面经桥报告 `signedOut`、由宿主代走登录（commit id: dea9e7f50、3bdf6a9d8，ERNDL-1084/1085）。窗口状态本身不再是壳的私有内存——macOS 壳把每个窗口做成一张显式的共享表行，登录与恢复策略与 p4 共用，浏览器窗口在测量期间消失这类边角按表行状态收尾（commit id: 08573b13e、40ffeffc4）；Windows 壳的登录改成显式状态机、状态表与 macOS 共享，窗口恢复同为共享表、恢复失败不结束整个应用（commit id: 60bca5bf1、cdbf45f8f、e9b71f60c）；仓库自带一份 host bridge fixture，把"桌面窗口作为引用表"的行为连同恢复痕迹做成可测试的样例（commit id: fc3604f09，ERNDL-1185/1474）。macOS 应用把 Node 与 Pi 本身装进 payload：运行时拷贝随应用分发（`apps/p4-mac/PiKit/Sources/PiKit/Runtime.swift`），签名从最外层往内做（inside-out），冒烟测试启动打包出的应用、兑换属主链接并检查登录与 worker 的脚本图片（commit id: ab06ea704、6f458cde7，ERNDL-1376——bundle 只带 p4 发布、不带任何 pi-env daemon）；更新器切换运行时拷贝走 `withRuntimeLock`，锁内完成删除旧拷贝（`Runtime.swift:128-132`），使两份应用实例不会同时动同一份拷贝（commit id: cd90f2a69）。更新器的决策随后重写成一台无界面的状态机（commit id: 5a14edff3，B2b）：状态乘事件（启动失败、已下载、中止、提醒到期、已回答、请求重启更新）得到效果（提醒、询问、撤回、安装），表驱动测试不依赖时钟，安装排在一次转换的效果最后；更新器只在应用无需询问就会留下时、且在 Pi 之前启动，启动序列经注入的 Pi、move 与更新器来测试。

p4 在 Windows 上立起了第一条腿（commit id: 15ba979cf 起，ERNDL-1059）：命令通道改用命名管道——Node 在 Windows 上不绑定套接字文件，而管道名活在全机唯一的命名空间里，本机另一个用户可以先占住我们管道的名字，冒充服务器应答 `p4`（伪造 owner 链接，或给 `p4 stop` 报一个自己选的 pid）；管道于是按固定名建立（`\\.\pipe\p4-<socket 路径的哈希>`），名字本身充当锁——POSIX 上由套接字文件承担的"首个监听者持有、内核在关闭时释放"由管道语义接住，持有者身份经证实后命令才继续。Windows 应用能与同一台电脑上的 Pi 通信，应用以进行中的警告运行。配套两件随之补齐：内置密钥库在 Windows 上从"一概拒绝"变为可用（commit id: 40b07a125，ERNDL-1059）——密钥文件的规则按系统各一套，Windows 信任用户 profile 的访问列表，要求真实目录与真实的 37 字节密钥文件（两者都不得是链接或 junction，打开前后 dev/ino 一致），不做目录 fsync；供应阶段的 rename 失败在密钥目录随后存在时按竞争失败处理（Windows 报 EPERM 处对应 POSIX 的 EEXIST/ENOTEMPTY）；`not-on-windows` 错误移除，Windows 警告如实说明密钥未加密、仅受 profile 访问列表保护。Windows 应用也能指定显示哪个 Pi 了（commit id: 0e2afac2d，ERNDL-1769）：`-PiDataDirectory <路径>` 与 macOS 同名参数对齐，重复给出时最后一个生效、环境变量展开，不给则显示默认 Pi——此前路径写死在 `PiWindow.ChannelOf`，从另一份代码检出的 Pi（`p4 start --pi dev`）想看一眼就得顶替默认 Pi、连带迁移它的存量数据。存储路径的拼写随后也按机器来（commit id: aa1f94c8b、d361eb9cb，ERNDL-1769）：Windows 机器上的文件夹与文件按 Windows 拼写（反斜杠、盘符大小写），机器对所有存储路径做一次放置——一个放置函数、类型化的请求、放置后的应答，备份文件夹等存储不再把两种拼写混在一起；同一参数在打包的 Windows 应用里经应用执行别名 `pi-app` 也能传入（commit id: 1fe4d22cd），应用接受 p4 的 `--pi` 与 `--dir` 且在重启更新期间保持所选 Pi（commit id: fc4bc8330）。pi-env 守护进程在 Windows 上为每条 exec 命令建独立的 job object 并用它结束命令（commit id: 0799481f2，`packages/env/daemon/src/exec.rs`）——命令的整棵进程树随 job 一起终止，不再留残余子进程；WinGet 这类自己再派生子进程的安装器，其子进程也被收进同一个 job（commit id: aa250c6a1）。

有一批功能合入后又回退，HEAD 不含：无状态 MCP 协议（2026-07-28 形态）整体回退（commit id: d9ebb41 的同批 revert，`Revert "feat(mcp,coding-agent): support the stateless MCP protocol"`）；转录通知的默认显示也回到关闭（commit id: e24c9d）。

### codemode：模型写代码、代码调工具

codemode 是沙箱化的 JavaScript 执行环境，规则只有一条：脚本唯一的能力是调用注入进来的工具。为什么要这么一个东西？模型逐个调用工具时，每调用一次就要等一轮模型响应；把工具交给一段脚本连续调用，一次模型响应就能完成一批操作，又省时间又省钱。沙箱可以跑在 worker 线程、调用者线程，或经 RPC 跑在另一个 isolate（独立运行实例）——`/cloudflare` 入口把沙箱做成远程 Durable Object，脚本永不占用调用者线程；`/portable` 入口不带 Node 依赖，浏览器和边缘环境都能用。纯计算脚本受中断额度约束，排空 promise 队列时也轮询，"从不让出"的死循环同样能被打断。

durable 侧的 codemode 把代码模式接上了主轴——脚本也要服从"重启能接着跑"。它是这样做到的：脚本确定性运行，每个工具调用的结果交付前先写入日志（journal），重跑时从存好的数据重启脚本、按序交付日志结果、日志里没有的调用先扣住等重放结束：

```mermaid
sequenceDiagram
    participant SCRIPT as 脚本
    participant RUN as codemode 运行时
    participant J as 日志（journal，持久）
    participant T as 工具

    SCRIPT->>RUN: 调用工具 A
    RUN->>T: 执行 A
    T-->>RUN: 结果
    RUN->>J: 先写日志
    RUN-->>SCRIPT: 交付结果
    Note over J,SCRIPT: —— 进程崩溃 ——
    Note over RUN: 重跑：从存好的数据重启脚本
    J-->>RUN: 按序交付已记录的结果（不重新执行）
    Note over RUN: 日志里没有的调用先扣住<br/>等重放结束再执行
```

偏离（divergence）、模块版本或沙箱指纹变化、超过期限，都以存好的错误结束调用。coding-agent 侧运行脚本的 worker 线程有进程级上限，默认 2 个（`DEFAULT_MAX_CODEMODE_WORKERS`，`packages/coding-agent/src/extensions/codemode/execute.ts:58`），`PI_CODEMODE_MAX_WORKERS` 环境变量可以调高，每次调用时现读，一个进程里跑很多会话的 SDK 宿主可以运行时设置；worker 满了的脚本按到达顺序排队等空位，而不是立刻失败——等待计入脚本自己的 `timeout_ms`、尊重 abort、单独封顶 60 秒（`CODEMODE_WORKER_WAIT_MS`，（commit id: 885a56））。

脚本等待的对象本身停驻时，代码模式调用跟着停驻（commit id: f3317eaa9 起 14 条）：脚本在等一个"人还没批准的工具调用"时，虚拟机停下来、不给结果，调用进入 parked、等待嵌套调用的任务（任一唤醒即可）；唤醒时重放脚本、按 key 重新接上各个调用。停驻判定是同步的（`packages/durable/src/codemode/codemode.ts:659` 的 `checkPark()`）：第一条成立的判定生效，停虚拟机即结束运行，此后什么都不再启动、记录或交付；之后才唤醒或结束的嵌套调用只是让等待立即结束，下一次尝试按 key 读到。没有虚拟机运行的间隙里结束的调用先交付（按结束时刻、再按调用 ID 排序）。定时脚本有一条专门的期限任务（`packages/durable/src/codemode/deadline.ts:21` 的 `DEADLINE_KEY`）：停驻是睡眠或等待、只能选一，一个等人工批准的脚本会 wait 在那个调用的任务上，`timeout_ms` 就成了摆设——60 秒的期限实际能等一天；第一次停驻时在 `deadline` 键下建一个睡到脚本原始绝对期限的任务、并进等待集合，到点唤醒调用，调用在再次启动虚拟机之前就以超时结束；写结果的每个提交顺手用私有信号解除它，已结束的调用绝不空等计时器；期限任务只随起始数据建一次，再次停驻不延长超时。整套停在持久状态上，进程被 SIGKILL 也不丢——醒来后照常恢复。

**脚本怎么知道自己能调什么：api() 工具发现。** 模型写脚本前先要回答"有哪些工具、签名是什么"。这组信息此前内联在提示词里（`inlineBudget` 预算内塞工具声明），现在收敛到一个查询接口：`api(...)` 按任意拼写返回工具签名（`github`、`mcp__github__get_me`、`github.get_me` 都指向同一工具），按命名空间返回索引（大了就只给索引），也接受 `{ query, namespace }` 检索，产出紧凑的 TypeScript 签名。背后是一个共享目录（commit id: 41579bb07，`packages/codemode/src/discovery.ts`）：`discover()` 用同一份目录回答 `api()` 与既有的 `searchTools()`、`describeTool()`、`describeNamespace()`，BM25 检索 `searchCatalog()` 同时供宿主自己的 `tool_search` 使用；沙箱把点分成员 `tools.mcp.radius.x` 解析成扁平工具名，命名空间被当作函数调用、声明遮住全局时错误信息直接说明。宿主侧配套两笔：coding-agent 的 codemode 工具描述缩到原来的三分之一、每个会话一致，脚本可调的工具搬进 `codemode` 系统提示词节——工具名加每命名空间一行（含 deferred 工具的命名空间），已连接的 MCP 服务器连同摘要也列在这节里（commit id: 4d1a0f0fa）；durable 同型改写，`inlineBudget` 默认归零（commit id: fac8a1e85）——声明不再预付进提示词，首次使用前先 `api()` 查。提示词节开头还写明被提供工具在脚本里解析成的返回形状（`tools.bash()` 到 `{ output, exitCode, ... }`）——声明本身不说这个，模型此前只能靠跑一条脚本试出来（commit id: 3b308631d）。命名规则随之定型（commit id: 4b2431df3）：命名空间工具改名 `<名词>__<动词>`（`notes__list`、`telemetry__*`），脚本里 `tools.notes.list()` 读作 `tools.notes__list()`；`api()` 不再把 `_` 当命名空间分隔符，判定顺序为全名任意拼写、带命名空间前缀的名字、`__<名字>` 结尾的名字。subagent 也预装 API（commit id: 2f824e0f4）：派 subagent 时带上其任务需要的 API 清单，subagent 带着现成的 `api()` 答案启动，父会话已解析的扩展（减去派发者自己的）一并交接，不改宿主默认。工具注册随后支持自带命名空间（commit id: e69eb3ce0 起）：durable 的 `ToolRegistration` 新增可选 `namespace`，优先于扩展级命名空间——一个扩展可以把工具分组进多个命名空间，典型用途是每个 MCP 服务器一个；codemode 节、`api()` 查询与命名空间描述都遵循它，扩展声明的每个命名空间无论当前有没有工具都会列出，MCP 服务器连接或断开时节文本保持稳定（`packages/durable/src/harness/types.ts:431-434`）。p4 的 defineTool 随后给成功结果立了类型（commit id: c196e95f6 起，ERNDL-1742）：输出 schema（`structuredOutputSchema`）如今既约束校验也推导类型——成功结果必须携带由它推出的 value（`CodeModeReply`），错误结果与停驻可以不带；对象答案必须是 JSON 对象（空对象 schema 与全可选对象的 schema 拒收标量或数组，commit id: 5aec53b7e），错误先行成功在后的应答顺序要写明缺了 structuredOutput、字面量类型照原样保留；类型按成员逐个推导——品牌标量保持原样、数组按 JSON 数组、对象按 JSON 对象，泛型适配器示例用 `NoInfer` 把 T 留给 schema（commit id: 5bd37ebe3）。

### evals：文档也做评测

evals 是行为评测——用真实任务考察 agent 表现，不是玩具基准。方法上最有价值的是"文档提升评测"（docs lift eval）：把仓库搭成两份 Docker 镜像，一份带文档、一份删掉文档并从系统提示词移除文档路由段落，同一用例在两种镜像里各跑几遍，配对比较通过率差值就是文档对 agent 的贡献。实验纪律：容器里只给读写编辑和搜索工具、不给 shell；配对双方有一方缺失、重复或出错就不计入通过率；有被阻塞的配对时不公布总提升数字——宁可不给数，不给坏数。这套方法把"文档对 agent 有没有用"从主观感受变成可测量的指标。

同一套评测框架随后对着工具供给方式做起了对照实验（commit id: 7bfd08bd2、e7138f147）：同一批用例分别跑"代码模式加 `api()` 检索"与"工具检索 tool_search"两种形态，另有脚本直接提供工具的对照组，比通过率与成本；配套一个按需起真实模型的 code mode 实验室（commit id: 6392d6278）供 ad-hoc 运行。哪个形态让模型更省、更准，从此有数字可看。

### 已拆除的 server、protocol、client

这三个包曾组成一套实验性本地服务架构，2026-10-13 整体删除——durable 已用另一条路实现"会话活在后台、多端接入"，实验栈使命结束。它留下一条守则：当时的 client 刻意不自动重连、不重放请求，断线后由应用决定哪些操作安全可重做——网络故障时的"自动帮你重试"经常比失败本身更危险。

## 设计原则

- **凡"正确做法不止一种"的能力不进核心，以扩展挂载点代替**。每个"不做"都附理由和替代方案——无权限系统、不做沙箱、不做记忆，全是这个格式。这个策略的赌注是：挂载点足够好，官方不必亲自实现所有功能。对开源项目，明确说清楚不做什么，比堆功能更能建立信任。
- **文档的读者有两种：人和模型**。README 写着"可以读文档，也可以直接问 agent 让它解释自己"，extensions.md 第一行是"pi 能给自己写扩展，要什么直接开口"。把文档写成模型也能直接使用的形态，让 agent 当讲解员和装修工；evals 的 docs lift 实验进一步把文档质量变成被测量的对象。写文档、用文档、测文档，三件事在同一个项目里转起来了。
- **把真实会话当公共数据**。README 号召开发者分享真实工作场景的 agent 会话记录（发布到 Hugging Face 数据集），作者本人定期公开自己开发 pi 的全部会话：真实的任务、工具使用、失败与修复，比玩具基准更能推动改进。以"极简透明"为卖点的项目把自己的开发过程也公开，是言行一致。
- **把依赖变更当代码审查**（供应链加固）：直接依赖固定为精确版本，`min-release-age=2` 拒绝发布不满两天的版本（躲开"刚发布就被投毒"的高危窗口）；锁文件是权威，pre-commit 拦意外改动；CI 安装一律 `--ignore-scripts`（最常见的投毒入口）；发布前在仓库外隔离环境装一遍验证。单看每条都是小功夫，合起来是一堵墙。
- **规则先写给 agent 看**。根目录 `AGENTS.md` 同时约束人和 agent：代码风格（禁 `any`、禁动态 import）、测试纪律（不跑真实厂商 API）、git 纪律（多个 pi 会话可能同时在改这个仓库，禁止 `git add -A`、禁止强推，只提交自己改的文件）。这份文件的存在说明：项目的日常开发大量由编码 agent 完成，规则要先写给 agent 看。

## 可复用的做法

- 统一接口的诚实版本：抽象统一的那部分，把不统一的暴露为配置（compat 标志对象）。
- 状态即历史：系统提示词不存"当前状态"，存"每次变更"，重放即状态。可审计、可回溯、天然适合追加式存储。
- 会话树的 id/parentId 模型：分支、回溯、书签全部是纯数据操作，一个文件装下完整历史。
- 存储后端配一致性测试套件：把"实现应该有什么行为"写成可执行的测试，第三方实现执行一遍即验证——比一份容易被误读的文档强得多。
- 崩溃循环要有上限：崩溃恢复不是"一律重跑"，计数、可见地结束、重新提交，一套都不能少。
- 假 provider 测试法：整条链路的测试不碰真实 API，需要真实模型的评测单独隔离跑容器。
- 文档也做评测：配对实验量化文档贡献，让"文档写得好不好"从主观感受变成可测量指标。
- 运行时少一层工具：全仓库迁 TypeScript 7 后跑源码不经过 tsx，直接 `node --import` 挂解析钩子。构建链上能去掉的中间层就去掉，出问题时少一个"是工具的锅还是代码的锅"的排查环节。

## 修订记录

- 2026-09-21 初版：基于 commit c7cdb46 完整成文。吸收首日认识篇（架构三件套、无内置权限系统、供应链加固），扩充为 12 包全览与各子系统机制。
- 2026-09-22 基于 commit 1a584a7 补充：agent 会话上下文的权威投影与追加式编辑、可编程的回合结束决策点（FinishTurn）、chord 复制状态的事务化更新；模型目录新增 Grok 4.7 支持。
- 2026-09-23 基于 commit 9672462 补充：durable 新增 SQLite 存储后端（版本化迁移、一致性测试、基准）与版本化文档存储（原子基础版本、历史读取、回收、索引化查询）。
- 2026-09-24 基于 commit b455975 补充：durable 新增第二个存储后端 JSONL（含 sidecar 回收：任务文档清理与只留当前 base，以已提交标记授权、回收前先刷主文件），一致性测试套件导出供外部后端复用。
- 2026-09-25 基于 commit 5fd446c 补充：durable 会话层做实——原子 Session 事务、检查点、文档迁移、文档重放批量优化；chord 不可变 delta 跟踪器收敛为唯一实现并强制严格 JSON 校验。
- 2026-09-26 基于 commit d6af72e 补充：durable 新增会话文档 fork（后端按策略复制、所有权索引查询）与类型化 ID（branded type、显式所有权、任务成员关系不可变）；全仓库迁至 TypeScript 7 并以裸 node 跑源码（去 tsx 中间层）。
- 2026-09-27 基于 commit 2b0a123 补充：TUI 新增 system 默认主题——界面配色从终端报告的前景/背景/ANSI 调色板推导（OKLab 亮度、WCAG 2 对比度），启动不等待（灰度先跑、颜色到达再上色），ThemedText 组件保证文本颜色跟随主题重建。
- 2026-09-29 基于 commit cb7969d 补充：durable 补任务运行时（defineTask 阶段表、单一调度回调、commit 返回类型化下一状态）与 Harness 任务接口；coding-agent 新增实验性虚拟模型（扩展注册路由策略，按请求挑物理模型与思考档位）。
- 2026-09-30 基于 commit 1b34779 补充：durable 按设计文档分期实现 Package 16-18——第一次 coding-agent 工具回合（pi.tool/pi.post-tools 任务、四个内置工具）、pi.usage 用量记录与会话视图、会话中止与所有权级联（后台任务是级联边界）。
- 2026-10-01 基于 commit 17f3dcc 补充：durable 实现 Package 19-20——结构化并发（任务显式归属、waiting/completing 状态与 failFast/allSettled 等待、自底向上中止）与上下文压缩（手动/后台/阻塞/溢出四条触发路径、stale 规则裁决并发摘要、beforeCompact 钩子）；Node SQLite 存储改异步执行并按语句缓存编译结果。
- 2026-10-02 基于 commit 7fbbd5f 补充：durable 实现 Package 21-23——扩展注册表与每会话 pi.agent 文档（内置工具改扩展形态）、生命周期收尾纪律、taskGraph 任务图视图；实验性 durable TUI 编码 agent 与 client/server 移植；pi 发布 v1.0.0，agent-core 瘦身（实验性 harness 与 session-backends 包整体移除）；架构表补录 codemode/mcp 两包，修正 MCP 支持现状（mcp.json 内置、OAuth 凭证按服务器与网址分开存）。
- 2026-10-03 基于 commit a276dab 补充：pi-ai 切换 Anthropic inline tools beta（会话中途工具变更按值内联定义、顶层工具清单固定、同名重定义不再全量重发）；供应链策略调整——移除 npm shrinkwrap、传递依赖固定移交 pi.dev 安装器 lockfile、npm audit 脚本化；codemode 脚本输出加上限（16 Mi 字符/10 万项）防 print 循环耗尽宿主内存。
- 2026-10-05 基于 commit b2b5c42 补充：durable 执行环境有了正式接口——FileSystem（openBinaryReader 位置读/openDirReader 分页目录/FileSystem.watch 原生或轮询监视）与 Shell（argv 数组免 shell 执行、流信息上报）、全链有界（scanLines 一次遍历定位行段、shell 输出尾部窗口带跳过计数、进度节流可配置）、环境一致性测试套件导出并跑通三平台。
- 2026-10-06 基于 commit 1cedd32 补充：新包 pi-env 让执行环境搬去 SSH 远端（RemoteExecutionEnv 语义与本地一致、Rust 守护进程覆盖四平台、三平台一致性测试矩阵）；durable 的 runtime.context() 把最近读取范围与派生视图驻留内存（闲会话按 contextRetentionMs 释放）、支持按较早条目读取上下文、新增 Cloudflare Durable Object SQLite 适配器；连发 v1.0.3/v1.0.4/v1.1.0；架构表补录 env 包。
- 2026-10-11 基于 commit ea448f45 补充：durable 嵌套工具调用、存储错误判会话失败且 Harness 不重试、read 工具支持图片、调度器归属索引按活工作定界、codemode 沙箱可经远程 Durable Object…、coding-agent 发布配置 schema、MCP iss 校验收紧。
- 2026-10-14 基于 commit 3daa2028 补充：chord 包被 chord2 宿主运行时整体替换、实验性 server/protocol/client 三包、durable 新增代码模式、执行环境新增伪终端、pi 发布 v1.2.0、杂项——会话文档缓存按使用定界。
- 2026-10-17 基于 commit 8efd314fa3 补充：chord 线上协议推进到 3 、durable 支持命名空间化 SQLite 存储、按模型覆…、pi-ai 的 GPT-6 思考等级切换保留提示词缓存、ki…、OutputBuffer/Progress 挪到 @eare…、pi 发布 v1.3.0。
- 2026-10-20 基于 commit 73f8de80bc 补充：durable 升级为持久执行平台——睡眠成为持久状态、checkpointWhen 成为 durable 文档定义…、遥测体系已实现、pi-ai 收到 HTTP 413 一律判请求体积超限并触发…。
- 2026-10-21 基于 commit bdd9f0399d 补充：pi-ai 在 OpenAI Responses 上用 ad…、chord SQLite 新增 exclusive() 独占…、codemode worker 默认 2 个、PI_CODE…、扩展对话框在编辑器槽位成栈、TUI 进程未经 stop() 退出时同步重置终端模式。
- 2026-10-22 基于 commit 58c0b02ce5 补充：durable 新增浏览器后端 IndexedDbStora…、pi-ai 收编客户端身份、分类模型接受图片输入、溢出恢复把失败助手消息、恢复或 /tree 时分支没提过的扩展工具按新注册规则激活、/compact 自定义指令也作用于拆分回合的前缀摘要、pi 发布 v1.4.0。另记一处正文已据此改写的变动：上轮…。
- 2026-10-23 基于 commit 936e5f4 补充：只读 Harness、Storage.commit 契约加 adopt 回调、Anthropic 会话中途 system 更新越过转换不出…、成本合计区分服务商账单。
- 2026-10-24 基于 commit 136b87e 补充：chord 监听侧收敛为 Watchable（JSON 值、按差量帧）与 NativeWatchable（进程内任意值、按对象身份）两个接口，Watch/NativeWatch 共享一份生命周期实现，durable 改用共享实现；fork 会话经单个文件描述符写入；Anthropic 每消息推理档位固定发低档顶层 effort；Gemini 工具 schema 保留 literal、const 按枚举发送；faux 缓存写入不再计入输入 token。
- 2026-10-25 基于 commit 38ff9917 补充：Watch 补上监听方处理不过来的安排、流式工具参数解析换专门增量解析器、提交可标记延迟持久、工具交接的重置条目先于排队项写入、回合在新上下文继续、appendText 廉价追加通道、部分提交从重赋值改为追加…、Kimi K3.1 Pro 归入 Kimi K3 家族。
- 2026-10-26 基于 commit d5b3de22 补充：durable 把请求的思考档位记进任务检查点与助手消息（检查点新增可选 thinkingLevel 字段，与 agent-core 循环一致）。另记未入正文的小项：provider id 含斜杠时的 provider/id 引用解析修复（984cf664）；agent 目录为符号链接时 npm prefix 传真实路径（5f960a0e）；Windows 路径分隔符归一（0eea54f1）；pi-test.sh --no-env 清掉全部 provider 环境变量（911fbab3）。
- 2026-10-26 基于 commit d5b3de22 补充：Agent Loop 节新增端到端流程图与 durable 阶段决策图，持久化节新增任务六态状态图（内容取自正文已有机制，不引入新事实）。
- 2026-10-27 基于 commit 6c384aa3 补充：durable 的提交发布挪进 Storage.commit 的 adopt 内（遥测、观察者与宿主派发赶在等待与中止之前，被拒提交在判死前也发布，抛错的遥测记 host_error）；chord watch 监听器改收 { value, ops, retired } 变更对象（废弃是标志不是终点）、durable 文档监视跟随地址、watch 垫在同步观察者之上；模型目录加入 GPT-6.1 Terra；不可信 URL、终端文本与流式数据的处理收紧；工具搜索在查询恰好是工具名时把该工具排前（ae823bc0）。
- 2026-10-28 基于 commit 85c2ee3e 补充：崩溃循环触顶改为可见结束、宿主死亡时进行中请求计一次重试尝试、重试用尽以 runFai…、watch 词汇统一、会话历史窗口。
- 2026-10-29 基于 commit c466a359 补充：Chord v2 开工、切片 6b 的 StoreStorage 让 durable…、durable 运行规矩、pi-env 守护进程被终止时终止自己的命令、线程起不来以…、pi.exec 输出上限 256 MiB。
- 2026-10-30 基于 commit f09d01b8 补充：Chord v2 切片 7a 建成依赖模型、临时 -e 扩展源按需刷新、项目信任已保存的决定优先于自动信任。另记小项：图片缩放取 P…。
- 2026-10-31 基于 commit 918c6ffc 补充：Chord v2 切片 7b 重载进内核、Storage.commit 换多批签名并写入 group…、生成钩子新增 beforeProviderRequest、tool search 排序定形、chord 输出清洗先整段删 ANSI 序列再删单字符、codemode 的 tools.read() 支持 str…、env watch 的变更列表超帧上限。
- 2026-11-01 基于 commit 8ffea8a1 补充：新包 pi-schema、官方测试套件 2222/2223、pi-ai 、Chord v2 切片 10 建成 HTTP 、durable 调度器空闲检查、git 源更新 clean 失败不再中止、移除带漏洞的依赖链、chord 插件模型提案。
- 2026-11-02 基于 commit b556cfe5 补充：pi-schema 接管工具参数校验、校验器按 schema 对象编译一次并开 coercion…、扩展 import 的 pi-ai 解析到扩展视图模块保留…、Static 读 '~kind' 记号为 TypeBox s…、chord 切到 pi-schema、TUI 流式渲染缓存、包分工表、pi-schema 基准扩到 ata-validator/A…等。
- 2026-11-03 基于 commit 3c7a9ca0e7 补充：Chord v2 切片 11-13 、pi update 打印实际变化、Anthropic 非严格工具 schema 保留根 $de…、分支摘要、GitHub Copilot 目录加 microsoft-d…、OpenCode Zen 、目录服务无版本重定向、发布不含 Chord 示例依赖等。
- 2026-11-04 基于 commit 676af1d7 补充：Chord v1 整体删除、两处 v1 路径引用随删改指 contracts/contr…、chord v2 近期演进、Anthropic message threads beta、MCP 实现拆进独立 packages/mcp、pi-env 守护进程管道进程操作、find/ls 上限边界、已启动的 RPC/print 关机执行完毕、重复信号才强制退出等。
- 2026-11-05 基于 commit d57c2d21 补充：成组提交向下长进两层、SqliteStorage 按表成批写入——预读检查状态内存…、chord worker 基线代码规则、archiving 经 viewer 协议关闭过期 host…、owner 起始回合的限制经决定撤销、guest 回合恢复可…、工具声明调用者、<sender> 块进模型、对等消息记 p2.peer-me…、工件在工具调用点内联渲染等（90 条提交）。
- 2026-11-07 基于 commit e61f41f6 补充：chord reload 语义重写、chord sync 子包、durable 每会话压缩设置、pi auth login/logout、schema 包 TypeBox 能力补齐、openai-completions 默认省略空 tools…、edit 保留未触行行尾、分支补记活跃 thinking level等（73 条提交）。
- 2026-11-08 基于 commit c23b9ec1 补充：chord 重载三修复——页面样式表、chord app kit 的 owner 改为应用自选 p…、沙箱密钥、工具 UI 卡片改由插件自带 facet 提供（44 条提交）。
- 2026-11-09 基于 commit 7d073328 补充：chord app kit 服务器启动不再等构建、cache warming 策略下沉 pi-ai、artifact 预览 CSP frame-ancestor…、侧栏家目录统一缩写 ~、活动步骤移右侧面板、通用 SidePanel、Route.panel 、p2 cache-warming 插件（23 条提交）。
- 2026-11-10 基于 commit b2aabe02 补充：/文案约 14处不计入正文、实质主题如下）：chord 存储模型按宿主键控、worker base 源映射内存修复、durable JSONL 只读打开、durable 调度 pass 规划前取走候选、cacheWarming 默认 idle 、Claude Fable 5.2 手工进目录、strict 工具拒绝按会话结算等（61 条提交）。
- 2026-11-16 基于 commit 22fc026b 补充：durable 可挂起工作、chord 切片 14 命名查询、ai 侧 strict schema 无类型节点回退、Ant…、agent 循环批量中止补齐每个工具的结果、pi.exec…。
- 2026-11-17 基于 commit 5a2febe5 补充：session_start 事件语义五处、Codex WebSocket 60 分钟连接限制可重试、Mistral 工具默认非 strict、TUI 全屏滚动帧成本按视口计算（35 条提交）。
- 2026-11-18 基于 commit cead615b 补充：GPT-6.2 Astra 、GPT-6 系拒绝 effort none 、Codex 路线窗口改用 /backend-api/code…、p3 发布构建、p2 TUI 适配 pi-tui 的缓存只读渲染输出、p2-mac 远端 Pi 页面打开期间换新 view coo…、p2 顶层导航放行中继图片（8 条提交）。
- 2026-11-19 基于 commit 499a58a3 补充：会话 worker 内存治理两层、p3 密钥文件 rename 写入禁硬链接、p3 进程条目移到 src/bootstrap、p2-mac nightly 构建捆绑 p2 、p2 侧栏重建为按项目分组的状态/名字/详情条目、p2 侧栏工作点改逐帧绘制并按整像素步进、动作按钮去背景板（16 条提交）。
- 2026-11-20 基于 commit edfe6b2e 补充：Codex 路线系统提示词改走开头 developer 条目…、GitHub Copilot 两条线路送 strict 工具、qwen4-max-preview 进按量名单、SIGTSTP 按终端所有权处理、p2 项目作属主定义分组、p3 统一 Node 26.3.1+（22 条提交）。
- 2026-11-21 基于 commit 780bf31fca 补充：p3 基础重写四处、MCP 结果两条通道、供应商错误重试分类三批、指令角色默认值从 developer 改为 system 、Codex 思考等级作为 configuration_upd…、超大会话加载溢出、Chord 同步三处、编辑器历史去重等（57 条提交）。
- 2026-11-23 基于 commit 69a6993486 补充：Responses 回放的 function 、p2 未完成的提供方登录在连接掉线后保留、属主五分钟无页面持…（3 条提交）。
- 2026-11-24 基于 commit 7135638709 补充：分类器协议、p2 备份搬成插件、Wayland 剪贴板显式指定文本类型、超宽 Mermaid 图给出未渲染原因、p2 用 Cmd/Ctrl+Shift 切下一个会话（31 条提交）。
- 2026-11-25 基于 commit c11a73bf 补充：SSE 解码统一与线性读取、错误响应上报 onResponse、模型目录五笔（Claude thinking 查 models.dev、Gemini xhigh、Copilot 决策模型、OpenRouter 两笔）、启动对话框按程序状态上报、p2 备份 paused 契约、输出文件写失败不崩溃（23 条提交）。
- 2026-11-30 基于 commit ec4f8c0e 补充：chord 后随成员 listOf/whileFollowed、worker 上报运行集与 rollout 增量发送、命名查询按状态解析、插件共享条目移除、p3 listOf 全量与内存基准（957 条提交，revert 7 笔不计）。
- 2026-12-01 基于 commit 73076d88 补充：终端丢失优雅关停替代退出码 129、Windows bash 命令经环境变量传递避开 Cygwin 截断、会话目录显式记录、OpenCode Go 48 MiB 溢出判定沿用、/tree Summarize 范围跟随压缩状态、chord ticks 词汇统一与 CurrentTicks 类型、p4 things 层（families/ticks/access index/sign-in/people）、p2 mermaid 按需加载与 strict 沙箱（340 条提交，p4 插件开发评审轮次由概述段涵盖）。
- 2026-12-05 基于 commit cd7e67b6e 补充：chord 缓存表（cache 声明、提交步读回、interner、subscribeCommit）、文档 API 改名 defineDocument/self.document、ordered 源三形态、hold follow 声明与协议 v5（rebind、越窗回答）、页面级 useHeld 共享引用、World 缓存视图替换访问索引、kinds 实现接口（families 移除）、归档即不可读、schemaFingerprint 导出、p4 应用插件群（sessions worker 终止与冻结、providers 密钥化、Coding starter、工作区一条提交内移动）、加密密钥库（AES-256-GCM、密文表私有）、host bridge 协议 v1、pi-env agent 出站接入与后量子 TLS、备份重实现为 p4 插件、p3 Web 工作区整体删除、Baseten 与 OpenCode 决策模型、mcp.json JSON schema（1425 条提交，interner 内存优化 revert 一笔按现状计）。
- 2026-12-07 基于 commit 105d49e20 补充：插件改声明为仓库的一个文件夹（发现规则、plugin() 声明式命名与 kebab case、内置插件合一仓库）、typed ids 品牌类型（Brand 与 str/int/num 品牌参数、键类型化比较、p4 全线迁移）、引用结束保留最后状态、host bridge 增 signIn 能力、桌面壳迁 p4-mac/p4-windows 与窗口共享表、macOS 应用捆绑 Node 与 Pi 运行时、统一模型选择器、Selections 表与 touchedWithin 老化、/v1/testing testHarness（233 条提交）。
- 2026-12-08 基于 commit b010ca7f0 补充：codemode api() 工具发现（共享目录、提示词节接管工具清单、命名 `__` 规则、子代理预装 API）与两种工具供给形态的对照评测、MCP 可声明性检查与 McpContent、supportsTemperature 跨适配器门控、llama.cpp 目录刷新认环境变量、pi.live 重试退避记起点、facet 绑定插件目录、机器连接表、prompt instructions 与 AGENTS.md 文件、mentions 数据化、SessionParts、无登录页面脚本注册表与 signedOut 编号、登录凭据换新 secret（50 条提交）。
- 2026-12-10 基于 commit e0b45530b 补充：supportsTemperature 跨适配器强制整体回退（判定收回 Anthropic Messages 单路）、模型目录 rank/label 字段、Google AI Ultra 订阅 provider（Interactions API 与 DPoP 登录）、durable 提示词节最小补丁、工具自带 code-mode 命名空间、p4 权限模型整体重做（角色行、rule (c)、Share 与邀请链接）、代理事物身份原语（getThing/makeAsAgents/会话 read/edit/open）、p4 集成 MCP（共享连接、指数退避、mcp__ 命名）、Radius（登录、机器中继、provider、备份目标）、SSH 主机（托管密钥、host-key 信任、ControlMaster）、AGENTS.md 受监视按位置加载、run 位置钉住、@ 提及铺开（文件、模型、thinking）、Files 面板与统一选择器、vault 可插拔后端与整体迁移、插件治理页与 apply/restart 工具、pi. 前缀改名、会话按首条消息命名、presence、pane 网格、PWA、chord BuildMemo 与 macOS/BSD 内核锁、深嵌套 JSON 与 `..` 目录名修正、会话导出统计计入全部 usage 来源（710 条提交，revert 699e93dfe 按回退后形态改写）。
- 2026-12-13 基于 commit b2c788b23 补充：Anthropic OAuth 工具名映射（Claude Code 规范大小写与 claudeCodeToolNames 开关）、llama.cpp 思考分档走 chat_template_kwargs、whenBusy 三档（steer/followUp/reject）与 QueueMode、pending 命名空间（连接中的工具可等待）、TUI 自适应帧间隔与撤销栈上限、durable codemode 随脚本停驻与期限任务、MCP stdio 关闭次序与 Windows 进程树清理、p4 公开 API 契约子路径、重载命运与逐步容纳、键控 make（id 派生与按 id 串行）、thingValue、p4 subagent 工具（六动作、fork 上下文、wait/once/schema）、mcp.json 文件 kind、kept terminals、AGENTS.md 节按路径键控与 untagged key、系统提示命名模型、@ 搜索走守护进程索引、技能与提示词模板、Radius 事物按 key 保管、登录导入跟随环境变量、端口转发 kind、附件上传与文件面板媒体播放、组页 home 与管理者操作、composer 指标与排队消息收回、转录步骤呈现、p2 子代理定位开销、macOS 更新器状态机（513 条提交，无 revert）。
- 2026-12-14 基于 commit e430e8099 补充：p4 页面 API 重造（Hold/Held 持有对象与读追踪警告、pageHold 豁免、行级渲染收敛、页面注册统一三件、一窗一条标题栏、usableRegistry）、链接与导航规则（/at/ 到达地址与 useLinks/Destination、Links.replace、appOfLink 单一规则、useDrawnPage 单一规则、面板按下聚焦与 PANE_OPENS 让路）、Shiki 按语言高亮与按屏上色、id 统一 UUIDv7（单进程单生成器与追赶遍历的坑）、Radius 登录收归一条 OAuth 流（catchRedirect、粘贴地址第二步）、被替换模型运行时的 OAuth 刷新退出等待、删除事物的 untilQuiet 重跑清理与逐次计数、备份按最后备份时间与设备随机尾段区分、会话 worker 心跳放宽 5 分钟与失链可恢复重启、事件循环阻塞日志、p4 Windows 命名管道命令通道与密钥库与 -PiDataDirectory、mcp.json 状态改服务器报告（SessionWorker 移除）、defineTool 成功结果类型化、TUI 宽度缓存扩容与会话名缓存、ssh 提示绕行（BatchMode）、文件夹监视的 ext4 inode 复用、ssh-add EPIPE、kept terminal 资源释放、PowerShell 遥测关闭（346 条非 merge 提交，其中 4 条 revert 属 ERNDL-1743 存储检查系列撤回不计，另一条 revert 按重做后的终态计入）。
- 2026-12-15 基于 commit ec29a498c 补充：chord 文件监视模块（树与目录磁盘现状、stat 优先去抖重扫、写时复制布局、按平台布 watch）与插件指纹比对搬上新监视器、watch() 对无初始值源等待而拒绝（失败获得最后值唤醒等待者）、失链恢复边角四条（自关链退出 0 判失链、恢复记录留一分钟、单调时钟、被打断重载判失败）、durable park 存 subject 副本与丢弃上报 extension_error、嵌套调用摘要保留完整与 p4 脚本写入进回合结果、文件工具路径保留 Unicode 空格与按存在性查找（durable 与 coding-agent 两份实现）、ModelProviderV2（提供方模型独立清单、目录失败以数据上报、pi.dev 实时目录加 Refresh）、内置模型数据生成时间只从 manifest 读、Radius 通道一次性 ticket 配对、备份恢复独占进行（Home 卡片进度与取消）、属主可授予多人（setOwner 一条提交、Share 与 Locate 按 Pi 层 Admin 行）、Windows 存储路径按机器拼写与放置函数、p4-windows 接受 --pi/--dir 且重启更新保持所选、pi-env 每条 exec 命令独立 job object（593 条提交）。
- 2026-12-16 基于 commit f3c297ded 补充：durable onRunEnd 结束钩子（RunEnd 记录、发布后微任务先于宿主观察者、抛错上报不存）与保活插件搬上钩子（运行结束就地结算、跟随会话 pi.live、安全期限/压缩互斥/失败不重试）；模型 handoff 工具（模型自交延续文本、回合末统一应用、Code Mode 可搜旧条目）；中止应答列出撤回的输入与 p4 草稿跟随状态；模型目录死条目清理与 Clef 2 决策模型；chord BuildMemo 扩 worker base（entry 准入三轮收紧）、FacetCache 测试构建缓存（绊线、实测省 34%–35%）与文件监视启动一次扫描；p4 设备策略纯函数部分、agents 归档与活动事实（madeAt/touchedAt/attention）、subagent 摘要 chip 与标签页、会话搜索索引（独立 SQLite、generation 与游标、Code Mode 历史搜索）；模型提供方配置进 store（ERNDL-1422）；mcp.json 收 url 服务器（请求走机器连接、OAuth 留服务器）；Radius 按登录存组织清单与 writeSwitch 快路；macOS Keychain vault、Secrets 设置、恢复密钥带回（ERNDL-1812）；插件仓库检查 p4 plugin check 与来源存储（ERNDL-1666/1667）；文档 kind（基准版本写入、视图与版本、改 Markdown，ERNDL-1855-1859）；HTML 部件 pi.state 与 pi.presence；会话终端 libghostty 帧读取与变化行重绘；重启监督 startCheck 与有界重试（ERNDL-1893）（467 条提交，非 merge 464）。
