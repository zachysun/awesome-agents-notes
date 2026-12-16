# Supermemory

| 源仓库 | [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) |
|---|---|
| 协议 | MIT |
| 主语言 | TypeScript |
| 笔记基准 | commit `dfb82fa`（2026-12-15） |

Supermemory 自我定位是"State-of-the-art memory and context engine for AI"（`README.md:10`），GitHub star 约 3.1 万，在记忆类项目里排前四。它卖两件事：记忆（从用户数据里形成可复用的用户画像和事实）和上下文（把相关内容压缩后注入模型上下文），README 里给出的指标是 "95% Recall@15 with a 99.4% context reduction"（`README.md:32-33`）。

读这份笔记前必须知道一个事实：**记忆引擎本体不在这个仓库里**。官方自托管文档写明："The SDKs and other components in the public repository are open source; the downloadable self-hosted server binary is built from a separate, non-public codebase"（`apps/docs/self-hosting/overview.mdx:20`）。仓库里开源的是三样东西：MCP（Model Context Protocol，模型接外部工具的标准协议）服务端全套源码（`apps/mcp`）、面向各 AI 框架的接入胶水（`packages/tools`）、引擎数据模型的类型镜像（`packages/validation`），外加一套非常细致的官方文档（`apps/docs`）。这决定了这篇笔记的读法：它一半讲代码，一半讲"从接口契约和数据模型反推引擎的设计判断"，每个论断会注明证据来自代码还是文档。

这份笔记按问题组织，不按 supermemory 的开发时间线：每个问题讲清 supermemory 现在是怎么解的、为什么这么解、代价是什么。项目演进过程放在文末修订记录里。笔记起于 commit `a619e27`（2026-10-29），跟进到 commit `dfb82fa`（2026-12-15）。

## 它要解决什么问题

记忆类产品要同时满足两种相互冲突的期待：写入立刻可查（用户刚说的话马上能被引用）和记忆质量高（从大量历史里提炼出的画像稳定、不碎片化）。前者要求写入快，后者要求加工慢——好画像需要把相关内容放在一起看，逐条孤立处理只会产出碎片。supermemory 的答案是把一次写入拆成两个阶段：第一阶段保证"可搜"（切块、嵌入、建索引，分钟级），第二阶段叫 dreaming（异步的记忆形成，把相关内容分批聚合后提炼），用户先得到能检索的内容，稍后得到成形的记忆。

第二个问题是接入。记忆能力要进模型应用，路径很多（MCP、框架中间件、SDK），每条路径都要解决同样几个问题：检索结果怎么注入提示词、注入多少、谁负责把对话回写。supermemory 在 `packages/tools` 里把这套接入逻辑做成了可复用的中间件，下文"检索与注入"一节展开——这是开源代码里信息密度最高的部分。

## 仓库怎么分工

Bun + Turbo 管理的 monorepo（`package.json:16` 用 Bun，不用 npm/pnpm）：

- `apps/mcp`——MCP 服务端（托管在 mcp.supermemory.ai），记忆操作的完整工具清单：搜记忆、查画像、加记忆、遗忘、列文档等。
- `packages/tools`——`@supermemory/tools`：AI SDK、OpenAI、Mastra、VoltAgent、Claude（memory tool 桥接）五个框架入口，核心是 `withSupermemory` 中间件。
- `packages/validation`——引擎内部数据模型的 Zod schema（TypeScript 的校验库定义）镜像。注意这是内部模型不是公共 API：里面有 v5 文档已弃用的字段名，读它时要当成"引擎存了什么"的参考，不当成"API 长什么样"的规范。
- `apps/docs`——文档站（Mintlify），本笔记的重要证据来源，标注"文档证据"处均出自这里。
- 其余：`apps/web`（跳转控制台的壳）、`packages/memory-graph`（图谱可视化组件，0.3.0 起带服务端取图助手）、`packages/` 下五个 Python 包的源码——`openai-sdk-python`、`pipecat-sdk-python`、`livekit-sdk-python`、`cartesia-sdk-python`、`agent-framework-python`，各是独立的 PyPI 包，作用与 TypeScript 侧的 `packages/tools` 相同：把记忆注入与回写包进框架中间件。

## 主轴：先可搜、后成忆——写入分两阶段

一次 `add` 请求进来，引擎按状态机推进（状态定义在代码里，`packages/validation/schemas.ts:26-36`）：`queued → extracting → chunking → embedding → indexing → done`（或 `failed`），每一步的起止和错误都有记录（`ProcessingStepSchema`，`schemas.ts:38-47`）。到 `done` 为止是第一阶段：内容完成切块和索引，用 `searchMode: "chunks"` 已经能查到原文（文档证据，`apps/docs/concepts/how-it-works.mdx:93-101`）。

第二阶段 dreaming 在文档 done 之后异步进行（文档证据，`how-it-works.mdx:115-126`）：引擎把相关内容分批聚合成"连贯单元"，喂给记忆模型提炼事实、更新用户画像、建图谱关系。两种模式：`dynamic`（默认，跨文档聚合，质量高但慢——新建的 namespace 可能几分钟内查不到任何记忆）和 `instant`（单文档立即提取，快但每文档多计一次操作费，`apps/docs/ingestion/add-memories.mdx:285-292`）。状态机对应多一个 `dreamingStatus` 字段（`apps/mcp/src/server/client/index.ts:53`）。

这个"两阶段"判断的工程含义值得展开：记忆形成需要跨文档视野，这是它无法做进同步请求里的根本原因（单文档的孤立提取产出的就是碎片）。代价是写入方要管理两个状态、轮询两次；supermemory 把这个复杂度显式暴露给调用方，没有假装一次 add 全部完成。

写入还有一条产品级分叉：`taskType: "memory"`（默认，走完整记忆处理管道）和 `"superrag"`（只切块嵌入建索引，跳过记忆形成，价格 5 倍便宜）（文档证据，`apps/docs/concepts/super-rag.mdx:32-74`）。同一个引擎卖两种业务，按任务类型计费——"记忆"和"检索增强"在这里被明确当成两种产品。

## 数据模型

以下字段出自 `packages/validation/schemas.ts`（引擎内部模型的镜像，证据等级：代码但非 API 规范）：

- **Document**（`:61-101`）：原始内容、摘要、状态、处理元数据。有两个值得注意的细节：`contentHash`（内容哈希，支撑增量写入的变更检测）；`summaryEmbedding` 和 `summaryEmbeddingNew` **两份向量字段并存**（`:92-95`）——换嵌入模型时新旧两代向量共存，平滑迁移、避免停机重嵌。
- **Chunk**（`:106-124`）：文本块，向量字段同样新旧两代（`:115-120`），另有 `matryokshaEmbedding`（Matryoshka 嵌入，一种可截断的嵌套向量表示——同一向量取前一半维度也能用，检索时可按算力选精度）。
- **MemoryEntry**（`:242-279`）：一条记忆。除了内容和嵌入，有三个结构性设计：版本链（`version`/`parentMemoryId`/`rootMemoryId`/`isLatest`，`:250-253`）——记忆被修正时生成新版本挂到链上，检索默认只取 `isLatest`，历史可审计；关系字段（`memoryRelations`，取值 `updates`/`extends`/`derives`，`:239-256`）——记忆之间靠"更新/扩展/派生"语义的边相连；遗忘字段（`isForgotten`/`forgetAfter`/`forgetReason`，`:262-266`）——软删除是数据模型的一部分。
- **Space**（`:218-237`）：隔离单元，通过 `containerTag` 与旧概念兼容。

## 检索与注入

检索 API：`POST /ns/{namespace}/search`（文档证据，`apps/docs/recall/search.mdx:57-61`）。关键参数：`searchMode` 默认 `hybrid`（记忆和原文块一起搜，可选只搜其一）；`threshold` 默认 0.3；`rerank` 支持 `order`（重排序，约加 100ms）和 `aggregate`（文档证据，`search.mdx:103-122,176-193`）；`rewriteQuery` 自动多路改写查询再合并；`filter` 是可嵌套到 5 层的元数据表达式（`:150-171`）；`include.forgotten` 可以把已遗忘的记忆显式召回（`:203`）。返回项带 `memory` 或 `chunk` 字段区分命中来源，图谱关系（parents/children/siblings）通过 `include.related` 带出。

图谱的完整视图另有专门的读取通道：MCP 的 fetch-graph-data 工具从 `/ns/{namespace}/graph` 拉取整个 namespace 的节点和边——节点分 document、memory 两类，`source` 边从文档指向由它派生的记忆，其余边是记忆关系；工具内部把节点边折叠回"文档带嵌套记忆"的形状再返回（`apps/mcp/src/server/client/index.ts:222`）。这条路由是 v5 尚未写进 SDK 的隐藏接口（注释原话 "The namespace graph feed is a hidden v5 route, so it isn't in the SDK"，`index.ts:451`），分页用 cursor，不用页码（`index.ts:453,461`）。memory 节点上原样带着版本链与遗忘字段（version/parentMemoryId/rootMemoryId/isForgotten 等），数据模型一节描述的 schema 在图接口上得到印证。

这条图谱读取通道现在有了面向自建前端的开箱封装（PR 1919）：memory-graph 组件包 0.3.0 附带 `fetchMemoryGraph`，在你的服务端执行，跟随 cursor 至多 20 页拉完整个 namespace 的图（`MAX_PAGES`，`packages/memory-graph/src/server.ts:23,35-73`），API key 只留在服务端；`graphPageToDocuments`（`packages/memory-graph/src/graph-page.ts:9-61`）做与 MCP 工具同样的折叠。组件新增 `endpoint` prop，直接向你提供的路由 POST 取数，返回文档数组或原始图页都能渲染（`packages/memory-graph/src/components/memory-graph.tsx:93-113`）。

MCP 的 search_memory 工具与检索 API 同语义：一次查询同时返回命中的记忆与命中的文档段落（PR 1953）。两类命中出自同一个搜索响应，按返回项带 `memory` 还是 `chunk` 字段分拣（`apps/mcp/src/server/client/index.ts:360-380`）；记忆条目封顶 10 条、段落封顶 5 条、单段截到 2000 字符、相似度阈值 0.6（常量 `client/index.ts:27-30`）。文本回复里段落始终列出，结构化的 `passages` 字段只在调用方传 `includeStructuredPassages` 时附带（`apps/mcp/src/server/tools/search-memory.ts:26-30`，拼装在 `:87`）。工具描述给宿主定了一条使用规则：只有记忆条目带可遗忘的记忆 ID，段落没有——要按段落里的内容遗忘事实，得先在同空间用 list_memories 找到对应记忆再调 forget_memory（`search-memory.ts:40-44`）。

开源代码里最有学习价值的是 `packages/tools` 的 `withSupermemory` 中间件——"带记忆的对话"完整流程，六步：

```mermaid
flowchart TD
    A["请求进来<br/>取最后一条用户消息作查询"] --> B["并行两路：<br/>profile（常驻画像）+ search（记忆检索）"]
    B --> C["三源合并去重<br/>Static &gt; Dynamic &gt; Search 优先级"]
    C --> D["渲染成 markdown 注入 system prompt<br/>外面包 &lt;supermemory readonly&gt; 标签<br/>已注入的旧块整体替换，防堆积"]
    D --> E["模型正常对话"]
    E --> F["响应后：整轮对话格式化<br/>用同一个 id 回写成文档<br/>（同 id = 同文档，dreaming 固定 instant）"]
```

几个细节的用意：画像（profile）和检索在第一轮并行取，因为画像不依赖查询——"用户叫我什么名字"这种与查询语义无关的事实必须常驻上下文，不能指望检索命中（文档证据，`apps/docs/concepts/user-profiles.mdx:47-67`）；画像分 static（长期稳定）/dynamic（近期状态）两层，另有按主题的 buckets 第三轴（`:75-113`），两个维度独立演进；注入的内容放进固定标签并整体替换旧块，多轮对话不会重复堆叠记忆块（`packages/tools/src/shared/memory-context.ts:1-41`）；回写固定用 `dreaming: "instant"` 且重试次数显式设为 0（注释原话："Retrying a committed mutation can turn its success into a misleading not-found result"，`apps/mcp/src/server/client/index.ts:316-330`）——对话回写失败不重试，宁可丢一轮对话也不冒重复写入的风险。检索在关键路径上也不重试（`packages/tools/src/shared/memory-client.ts:39-43`），带超时中止。

中间件有三种模式：`profile`（只注入画像，最省）、`query`（画像加按查询检索）、`full`（文档证据，`packages/tools/src/vercel/middleware.ts:207-214`）；另有独立的记忆持久化开关 `addMemory`，默认 `always`（每个结束的轮次后台回写），设 `never` 就只读不写（`vercel/middleware.ts:215-220`、`openai/middleware.ts:125-130`）。

三个包装器（OpenAI、Mastra、VoltAgent）共用同一套轮次记忆（`packages/tools/src/shared/turn-memory.ts`），目标是保住模型服务商的提示词缓存：同一轮对话的多次请求——工具调用后的续接、历史被裁剪后重发——必须拿到字节完全相同的记忆块，否则前缀一变缓存就失效。做法有三处：

- **按轮冻结检索结果**。每个会话一个 `TurnMemory`，内部用 LRU 缓存最多 500 轮；轮次键是该条用户消息归一化后的文本，加前一条助手回复的指纹（`turnKey` 在 `:39`，`turnKeys` 在 `:54-70`）——重复提问算新一轮，历史裁剪也不会让保留下来的消息换键。同一轮第二次请求直接复用第一次的 Promise，不再检索（`TurnMemory.recall`，`:205-236`）。
- **画像每会话只取一次**。第一轮取回的画像被冻结下来在后续所有请求里原样重发（`frozen` 字段，`:190`、`:228`）；此后新增的内容由每轮检索承担，检索会跳过画像已经说过的部分（`buildTurnRecall`，`:114-184` 注释原话 "The profile is fetched once per conversation and never refreshed; search carries anything newer and skips what the profile already says"）。工具调用轮、只带工具结果的请求也会拿到画像，system prompt 不在两种请求之间反复切换（`openai/middleware.ts:473-497`）。
- **只替换自己加的块**。注入时先剥掉上一版 SDK 写的 `<supermemory>` 块，再把新块追加回去；调用方自己写的文本一个字节都不动，序列化结果稳定可缓存（`withTurnMemory`，`turn-memory.ts:77-96`）。

会话边界靠首条用户消息识别：首条消息变了，包装器认为在服务另一个会话，清空轮次缓存与冻结画像（`openai/middleware.ts:466-471`）。检索有 3 秒上限，超时或出错返回空记忆、从不向外抛错——宁可这一轮没记忆，也不让检索卡住对话（`turn-memory.ts:18,205-236`）。

Python 侧的两个 SDK 沿用同一套语义，各自的框架约束带来不同细节。

`supermemory-openai-sdk`（`packages/openai-sdk-python`）的中间件把每轮检索结果固定在该轮用户消息上、画像固定在 system 提示里，后续请求原样重发（`src/supermemory_openai/middleware.py:129-194` 的 `_TurnBlock` 与 `_ConversationMemory`，会话内最多保留 500 轮）。历史被从头部裁剪时，包装器按位置把保留下来的轮次映射回已存的块，键不随裁剪漂移（`_ConversationMemory.resolve`，`:148-175`）；并发重复请求先到的那份块不被覆盖（`pin`，`:182-192`）。同步客户端的召回跑在一个临时守护线程的独立事件循环里，调用方是否处在事件循环内都一样。回写完全不占模型调用的时间：异步客户端用 asyncio 任务、同步客户端用守护线程，5 秒超时零重试，解释器退出时再给未完成的同步回写最多 5 秒（`middleware.py:39-41`，文档 `packages/openai-sdk-python/README.md:143-186`）。流式回复在最后一个 chunk 保存，但只跟主选择：chunk 流可能交错备选、或把 index 0 排在别的 choice 后面，捕获按 `index == 0` 找主选择，整段流里没有 index 0 就不保存，避免把空回复存成一轮对话（`_StreamedReply.observe` 与 `end`，`middleware.py:369-387`，PR 1976）；走 `with_streaming_response` 时包装器看不到正文，这类轮次在请求发出时就保存、不含回复（同文档 `:185`）。

`supermemory-pipecat-sdk`（`packages/pipecat-sdk-python`）面向语音管道：画像取一次后放进第一条 system 消息（没有就新建一条打头的），每轮检索结果追加到对应的用户消息，历史消息保留最初收到的块（`src/supermemory_pipecat/service.py:186-195`）。`inject_mode` 默认 `auto`，行为等同 `user`，也就是缓存安全的形态；设 `system` 则每轮重写 system 消息里的检索块，提示缓存随之失效（`service.py:218-232`）。检索结果的时间戳渲染成绝对日期 `[2026-03-04]`，不用"三天前"这类相对表述——文本不随时间变化，缓存前缀才稳（`utils.py:35-44,155-163`）。召回同样 3 秒上限、零重试，失败就让这一轮没有记忆；清理时最多等 `storage_drain_timeout`（默认 3 秒）把未写完的对话送出去（`service.py:318,334,470-474`）。有一个语音场景的硬限制要留意：Gemini Live 与 OpenAI Realtime 这类语音到语音模型只读它们最初收到的上下文（Pipecat 0.0.98 至 1.7.0），除重连外后续 context 帧只转发新的工具结果，任何 `inject_mode` 下改动的 system 消息或新的用户消息都到不了模型；默认形态下只有画像能通过开场的 system instruction 送达，每轮检索结果到不了（文档 `packages/pipecat-sdk-python/README.md:115-127`）。

## 更新与遗忘

- **更新**：同一个 `id` 重复 add，引擎只处理新增内容（增量）；发全文则由系统 diff（文档证据，`apps/docs/ingestion/add-memories.mdx:74-113`）。`documents.update()` 是全量替换、触发完整重处理，仅改元数据不触发（`:110-118`）。
- **文档删除的级联**：只允许删 `done` 或 `failed` 状态的文档；"Memories derived from a deleted document are forgotten"（`apps/docs/ingestion/document-operations.mdx:315`）——删原始内容，派生的记忆自动进入遗忘态。级联的具体实现在闭源侧，仓库里只有这条行为契约。
- **记忆遗忘是软删除**：`DELETE /memories` 把记忆标记为 forgotten，从检索中排除但保留，`include.forgotten` 可召回（`apps/docs/recall/memory-operations.mdx:49-94`）。语义化批量遗忘 `forgetMatching` 强制先 `dryRun: true` 预览、每批上限 100 条（`:98-104`）——"按描述删记忆"这种高危操作，把预览做成了必经步骤。
- 自动遗忘有三个触发口（文档证据，`apps/docs/concepts/graph-memory.mdx:136-141`）：到期（`forgetAfter`）、被新版本压制（版本链 `isLatest` 机制）、噪声过滤。

## 隔离与多租户

隔离主键是 namespace（v3/v4 时代叫 containerTag）：它在 API 里是 URL 路径的一段（`/ns/{namespace}/...`），一次请求只碰一个 namespace（文档证据，`apps/docs/concepts/container-tags.mdx:98-109`）。隔离强度值得注意：**每个 namespace 一个独立向量索引**，"no shared index to filter through, which is why isolation is strict rather than best-effort"（`:64`）——隔离靠物理分开的独立索引达成，过滤永不跨界（`apps/docs/concepts/multi-tenancy.mdx:14-22`）。namespace 支持冒号分层（`org:acme:user:john`，`:74-94`），权限密钥可以限定不能跨 namespace（`how-it-works.mdx:164`）。MCP 侧的会话状态存在 Durable Object（Cloudflare 的有状态对象存储）里，按"组织 + 用户"键控（`apps/mcp/src/server/space-state.ts:1-27`）。Python 侧两个 SDK 的隔离参数也统一成了 namespace：Pipecat 与 Agent Framework SDK 接受 `namespace` 参数，Pipecat 的旧名 `container_tag` 保留为弃用别名、首次使用发出 DeprecationWarning（PR 1959，`packages/pipecat-sdk-python/src/supermemory_pipecat/service.py:274,303`；Agent Framework 从连接配置读 namespace，`packages/agent-framework-python/src/supermemory_agent_framework/middleware.py:256`）。

## 持久化与恢复

服务端队列的失败重试实现不可见（闭源），开源侧能确认的是状态契约：处理状态和 dreaming 状态分开跟踪、每步都记录下来。读路径的稳健性在开源代码里：检索超时即中止、写路径显式零重试（理由见上文）、只有普通文档读取用默认重试（`packages/tools/src/tools-shared.ts:26-29`）。

## 扩展机制

- **MCP**：`apps/mcp` 全套源码，工具覆盖增删查遗忘，按 namespace 隔离；工具按危险程度分四组标注——只读、破坏性、追加、设置（`apps/mcp/src/server/tools/annotations.ts:2-29`）。保存类操作（add_memory、save_memory、prepare-file-upload）标为非破坏的追加组，宿主端不会再把普通保存当危险操作要求确认（PR 1949）；forget_memory 保持破坏性标注（`annotations.ts:9-14`）。账户额度用尽后的重复调用在本地就地拒绝（PR 1966）：某次操作收到 402 计费拒绝后，同一令牌同一操作 60 秒内的再调用直接在服务端抛 402、不再请求 API——拒绝按"令牌+操作"键缓存（缓存上限 1000 条，满了整体清空后重记），新增、遗忘、检索、画像四类操作的入口都设有这道门，拒绝文案明确告诉模型"重试无济于事，停下向用户说明，充值后一分钟内恢复"（`apps/mcp/src/server/client/index.ts:33-37,576-589,592-605`，四个入口 `:300,322,347,392`）；限流 429 的报错文本会带上 `Retry-After` 头给出的等待秒数（`retryAfterSeconds`，`:144-151`，429 分支 `:174-177`）。列表类工具还补上了翻页与长文档分段读取两块短板（PR 1974）：list_spaces 支持分页，`page`/`limit` 参数默认与上限都是每页 50，第一页必须显式传 `page: 1` 才拿得到结构化的 `pagination` 字段（currentPage/totalPages），`currentPage` 追上 `totalPages` 才算翻完（工具 schema 与描述 `apps/mcp/src/server/tools/list-namespaces.ts:14,22,26,29,38`，传了分页参数才附带 pagination `:45`，客户端按页取数的 `listNamespacePage` 在 `apps/mcp/src/server/client/index.ts:428-444`）；get_document 把长文档切成小份返回——每个结构化结果连同元数据控制在 24,000 字节 JSON 以内（约为 Claude Code 与 Codex 内联展示上限的一半，`apps/mcp/src/server/tools/types.ts:39` 与 `capResult` `:49-52`），首次调用传 `offset: 0`、之后原样复制返回的 `nextOffset` 游标续读直到其为 null，offset 按 UTF-16 码元计数、切片不拆开任何码点、文档里的非法孤代理按发送出去的 U+FFFD 计价，标题截 500 字节、摘要 4000 字节、space 描述 116 字节（按转义后的 JSON 计），工具描述明确要求调用方不要自行估算 offset、一律原样复制返回值（`apps/mcp/src/server/tools/get-document.ts:41-47,58`，offset 边界处理与 `toWellFormed` `:96-99,103,107`，游标返回 `apps/mcp/src/server/format.ts:184-186,215-221`，字节计价注释 `:21-22`）。两处都是活读取、没有快照语义：翻页或分段期间空间与文档变了，后一页可能跳过或重复条目、分段可能混着文档的两个版本（文档证据，`apps/docs/supermemory-mcp/mcp.mdx:72,74,76`）；没传分页参数的老调用拿不到新增字段，内置工具清单没刷新的旧客户端会在 schema 校验上报错。
- **框架中间件**：`packages/tools` 五个入口，接入即得完整的记忆对话流程。
- **Claude 记忆桥**：`claude-memory.ts` 把 Claude 原生 memory tool 的文件操作映射成 Supermemory 文档——路径强制 `/memories/` 前缀、文件名用 `cm_` 前缀可逆编码成文档 id（`packages/tools/src/claude-memory.ts:63-98`）。一个"把别人家的记忆接口翻译到自己引擎上"的干净范例。
- **Connectors**：Google Drive、Gmail、Notion、GitHub 等 7 种数据源接入，OAuth（开放授权协议）凭证存 Connection 模型（文档证据，`apps/docs/connectors/overview.mdx:7-12`）。
- **SMFS**（实验性）：把记忆容器挂载成文件系统，`grep` 默认变成语义检索（文档证据，`apps/docs/smfs/overview.mdx:5-27`）。

OAuth 令牌进入 MCP 服务端还要过一道授权状态检查：验完签名后，服务端向 API 的 `/session` 端点确认这个令牌的授权（grant，一次 OAuth 授权赋予的访问资格）仍有效；401 响应带拒绝码才判定为拒绝——代码目前两个，`grant_revoked`（授权被撤销）与 `not_org_member`（用户已离开令牌所属组织，PR 1979 把它也纳入拒绝、让客户端重新走登录）——API 自身查询失败也返回裸 401，没有代码就不拒，不能据此拒绝（`apps/mcp/src/server/auth/index.ts:196-198`，拒绝码集合 `:157`，PR 1955）。检查结果按令牌的 SHA-256 摘要缓存，令牌本身不落缓存：有效确认 60 秒内复用、缓存上限 1000 条（`auth/index.ts:151,156`，`rememberGrant` 在 `:215`）；拒绝判定对该令牌永久生效（`settleGrantCheck`，`:225-250`）。有效确认超过 5 分钟未复核即作废，检查暂时得不到答案时抛 `TransientAuthError` 拒绝本次请求（`isGrantActive` 在 `:269-313`，无答案抛出在 `:285`）——检查链路的取舍是"不放行未知状态的令牌"，代价是授权服务抖动时会拒绝本可通过的请求。同一令牌的并发请求共享一次检查、靠轮询缓存等结果，直接等待对方的 Promise 会让 Worker 卡住（`:268` 注释原话）。

## 可观测性与评估

开源侧有两个可看的点。一是请求级计量模型：`ApiRequestSchema`（`packages/validation/schemas.ts:181-216`）记录每次请求的耗时、token 数，以及两个有意思的字段——`tokensSaved` 和 `costSavedUSD`（`:196-200`）：上下文压缩替用户省了多少钱被当成一等指标记录。"记忆系统的价值"在这里被换算成了可对账的数字。二是 MCP 的遥测设计：PostHog 上报用无身份的 personless 哈希 id，与 API 侧共用同一套哈希，让 MCP 事件和 API 事件归到同一个 id（`apps/mcp/src/server/analytics.ts:47-55`）；能发出的内容被一个发送前钩子限定住——事件只留 `$mcp_tool_call`（工具调用）与 `$mcp_unknown_tool`（调用不存在的工具）两类，其余全部丢弃，属性按固定清单重建，出错时错误原文不出 Worker：API 错误文本可能回显用户输入，出站的只有按 HTTP 状态映射（400/422 归 invalid_input、401 归 unauthorized、429 归 rate_limited、5xx 归 server_error）或本地消息模式归并出的固定错误码加状态号，额度耗尽单独归为计费状态、不计入错误率（`metadataOnlyMcpEvent`，`analytics.ts:105-133`，状态映射 `:24-31`、消息模式 `:32-42`，工具结果经 `_meta` 把状态号带给 Worker，`apps/mcp/src/server/tools/types.ts:57,66-72`）（PR 1917）；自托管可设 `SUPERMEMORY_DISABLE_TELEMETRY=1` 关闭（文档证据，`self-hosting/overview.mdx:44`）。评测方面仓库带 LongMemEval/LoCoMo/ConvoMem 三个长对话记忆基准的说明文档（`apps/docs/memorybench/`），README 的分数声明出自这里。

## Agent Loop

没有。MCP 服务端是"每个 HTTP 请求新建一个服务实例、无协议会话"的无状态工具清单（`apps/mcp/README.md:8-10`）；`packages/tools` 只提供工具定义和中间件，全仓库没有自主循环或规划逻辑。所有"自动化"的感觉（dreaming 提取、图谱关系、自动遗忘）都在闭源服务端的处理管道里。

## 设计原则

- **异步形成记忆是对"质量"的诚实定价**。宁肯让调用方管理两个状态，也不在单文档同步路径里产碎片记忆；instant 模式存在但单独计费——质量默认值给高，速度明码标价。
- **隔离走物理分索引**。共享索引加过滤是主流做法，supermemory 选了每 namespace 一个索引：多花资源，换"过滤永不跨界"的确定性。合规敏感场景值得参考。
- **危险操作强制预览**。forgetMatching 必须先 dryRun；对话回写和关键路径检索零重试防重复。两处都是把"错了很麻烦"的操作默认挡在第一道。
- **开源接入层、闭源引擎**。引擎能力通过 MCP、中间件、文档三个面完整暴露，代码不开——这是商业记忆引擎的常见形态，仓库里那套接入层代码（注入、去重、回写、缓存）不依赖闭源部分，模式可以直接搬走自用。

## 可复用的做法

- **两阶段写入**（先索引后提炼）：任何"快速可用 + 高质量滞后"的需求都可以套：先交付便宜的那半（可检索），昂贵的加工异步补，状态分开暴露给调用方。
- **画像与检索并行、画像不依赖查询**（`packages/tools/src/shared/memory-client.ts:28,45-59`）：注入上下文时区分"与查询无关但必须常驻的事实"（画像）和"按查询捞取的内容"（检索），两条路并行取。只靠检索会丢掉语义不相关但重要的记忆。
- **注入块整体替换**（`shared/memory-context.ts:1-41`）：多轮对话反复注入记忆时，放进固定标签、每轮整体替换，是防止上下文重复堆积的最简单手段。
- **提交类操作零重试**（`client/index.ts:316-330`）：重试只该用于幂等操作；会改变状态的调用失败就失败，重试可能把"成功"变成"看起来失败实际成功两次"。
- **新旧两代向量并存**（`schemas.ts:92-95,115-120`）：换嵌入模型不停机的平滑迁移方案：双写、灰度切换、旧的等压缩期过后清理。
- **省下的钱当指标**（`schemas.ts:196-200`）：做上下文压缩或缓存的产品，把"替用户省了多少 token/费用"记成一等指标，价值汇报和容量规划都有据可依。

## 修订记录

- 2026-10-30 初版：基于 commit `a619e27` 完整成文。覆盖两阶段写入（索引先行、dreaming 异步成忆）、记忆版本链与关系边、withSupermemory 注入流程、namespace 物理隔离与遗忘契约；明确标注引擎本体闭源、各论断的证据来源（代码或文档）。
- 2026-11-03 基于 commit `16ed414` 补充：MCP 的图谱读取切到 v5 namespace graph feed——fetch-graph-data 从 `/ns/{namespace}/graph` 读 document/memory 节点与 source/关系边（隐藏路由、cursor 分页，PR 1871），补入"检索与注入"节；同步修正两处因代码移动偏移的引用行号。
- 2026-11-22 基于 commit `aad4a06`（`@supermemory/tools` 3.2.0）补充：三个包装器共用轮次记忆（`shared/turn-memory.ts`）以保住模型服务商的提示词缓存——按"用户消息文本 + 前一条助手回复指纹"冻结每轮检索结果、画像每会话只取一次后原样重发、注入只替换 SDK 自己写的块，首条用户消息变化即视为新会话清空缓存，检索 3 秒上限超时返回空记忆（PR 1906）。补入"检索与注入"节，并把 `addMemory` 持久化开关与三种模式的引用行号一并核对更新。
- 2026-11-23 基于 commit `fa2af93` 补充：同一套轮次记忆语义移植到 Python 侧两个 SDK——`supermemory-openai-sdk` 的历史裁剪按键回映射、并发重复请求不覆盖首块、同步客户端召回跑独立线程事件循环、回写零重试且不占模型调用时间（PR 1913）；`supermemory-pipecat-sdk` 的 `inject_mode` 默认走缓存安全的 `user` 形态、检索结果渲染绝对日期、清理等待上限 `storage_drain_timeout`，并记下语音到语音模型只读开场上下文的硬限制（PR 1915）。补入"检索与注入"节；"仓库怎么分工"节补列五个 Python 包的实际位置。
- 2026-11-25 基于 commit `4fdfbe4` 补充：memory-graph 组件包 0.3.0 附带服务端取图助手 `fetchMemoryGraph`——跟随 cursor 至多 20 页拉完整个 namespace 的图、API key 不出服务端，配套 `graphPageToDocuments` 折叠与组件 `endpoint` prop（PR 1919），补入"检索与注入"节。
- 2026-12-06 基于 commit `6f73c2d`（窗口含 PR 1953/1949/1955/1959）补充：MCP 的 search_memory 工具改为混合返回记忆与文档段落（记忆封顶 10 条、段落封顶 5 条、单段 2000 字符，段落不带可遗忘的记忆 ID，PR 1953），补入"检索与注入"节；工具标注按危险程度分四组、保存类操作改为非破坏的追加组（PR 1949）与 OAuth 令牌的授权撤销检查（`/session` 端点确认 grant 未被撤销、摘要缓存 60 秒、检查无答案即拒绝，PR 1955），补入"扩展机制"节；Pipecat 与 Agent Framework 两个 Python SDK 隔离参数统一为 namespace、`container_tag` 改为弃用别名（PR 1959），补入"隔离与多租户"节。
- 2026-12-07 基于 commit `df8f44b`（窗口含 PR 1917）补充：MCP 遥测限定为元数据出站——发送前钩子只放行工具调用两类事件、属性按固定清单重建、错误原文不出 Worker，只发按 HTTP 状态或消息模式归并出的固定错误码加状态号（PR 1917），相应改写"可观测性与评估"节的遥测描述。
- 2026-12-09 基于 commit `71bbf57`（窗口含 PR 1966/1960）补充：账户额度用尽后的重复调用在 MCP 服务端本地就地拒绝——402 后同一令牌同一操作 60 秒内不再请求 API、拒绝文案指示模型停下说明（PR 1966），补入"扩展机制"节 MCP 条目；429 报错文本带上 `Retry-After` 等待秒数（同 PR），同节补入。同窗口的授权检查连接修复（PR 1960）不改已记录的行为，OAuth 段引用行号按新代码重核。
- 2026-12-12 基于 commit `f70c9e5`（窗口含 PR 1979/1976/1972）补充：OAuth 授权状态检查的拒绝码在 `grant_revoked` 之外新增 `not_org_member`——用户离开令牌所属组织同样判定为拒绝、要求客户端重新登录（PR 1979），补入"扩展机制"节 OAuth 段；openai-sdk-python 的流式捕获改为只跟 index 0 的主选择、无主选择的流不保存空回复（PR 1976），补入"检索与注入"节 Python SDK 段；@supermemory/tools 兼容 openai SDK 5/6/7（PR 1972，依赖声明级，未展开）。同窗口的平台文档（组织级连接器凭据、namespace 指南等）无代码对应，未写入。
- 2026-12-16 基于 commit `dfb82fa` 补充：MCP 列表类工具补齐翻页与长文档分段读取（PR 1974）——list_spaces 每页默认与上限 50、`pagination` 字段标注翻页进度，get_document 按每份 24,000 字节 JSON 切段、以 `nextOffset` 游标续读（offset 按 UTF-16 码元计数、不拆码点、孤代理转 U+FFFD、字段截断按转义 JSON 计），活读取无快照语义，补入"扩展机制"节 MCP 条目；窗口其余提交为文档、livekit 中间件与 CI，均不写入。因 client/index.ts 多处插入，全篇 client 引用行号按新代码重核。
