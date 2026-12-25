# Agent 开发复盘与踩坑：Loop、Team、Skills 共享与 Tools 共享

> 日期：2026-12-25 ｜ 标签：Agent、Agent Loop、Agent Team、Skill、Tool、共享、并发、工具调用、复盘

## 问题

Agent 开发最容易在 demo 阶段“看起来能跑”：单 Agent 能调工具、能回答，多 Agent 能互相发消息，Skill 能从 YAML 加载，Tool 能注册进注册表。但一进入真实使用，问题几乎都集中在四个共享边界：

- **Agent Loop**：工具选不对、重复调用、超时/取消语义不一致、审批绕过、mock 假成功、同一轮多个工具并发产生副作用；
- **Agent Team**：任务派发、消息邮箱、共享记忆、技能匹配、系统 Agent、TTL 生命周期，任何一项“声明了但没接线”都会静默退化；
- **Skills 共享**：YAML 热加载覆盖、schema 不统一、演化候选“标记晋升”但没有真正落盘、Team 的 skills 字段与 SkillLoader 是两套系统；
- **Tools 共享**：ToolRegistry、Dispatcher、PluginRegistry、ToolBridge、PermissionManager、MCP 多套入口，注册语义、权限口径、重试与缓存行为各不一致。

本文复盘端侧 AI 基座在 2026-12 的 Agent 实现与代码审计发现。文中明确区分 **【项目事实】**（源码/测试文件可直接核对）与 **【通用归纳】**（工程实践建议）；本次以代码阅读和现有测试文件核对为主，未重新跑全量测试或压测，涉及运行时性能的结论会明确标出。

相关文章：[LLM 接入与 Agent 工具调用实践](../../ai/LLM接入与Agent工具调用实践.md)、[端侧 AI 基座复盘](端侧AI基座复盘.md)、[知识库与 Skill 投毒防护复盘](知识库与Skill投毒防护复盘.md)、[RSI 复盘与踩坑](RSI复盘与踩坑.md)。

## 系列导航

本文是 Agent 开发复盘的总览，保留跨模块速查表与上线清单；代码级细节拆到四篇专题：

- [Agent Loop 复盘与踩坑：循环边界、工具目录、并发执行与审批链](AgentLoop复盘与踩坑.md)
- [Agent Team 复盘与踩坑：任务派发、邮箱语义、共享能力与生命周期](AgentTeam复盘与踩坑.md)
- [Skills 共享复盘与踩坑：加载器、热重载与演化晋升](Skills共享复盘与踩坑.md)
- [Tools 共享复盘与踩坑：注册表、检索、执行治理与插件边界](Tools共享复盘与踩坑.md)

## 零、四层关系与共享边界

```mermaid
flowchart TB
    subgraph LOOP["Agent Loop"]
        L["ReAct 循环<br/>迭代 / 工具选择 / 审批 / 超时"]
    end
    subgraph TEAM["Agent Team"]
        T["Team<br/>TaskBoard / Mailbox / Coordinator"]
        A1["Agent 1 + Loop"]
        A2["Agent 2 + Loop"]
    end
    subgraph SHARED["共享能力"]
        S["SkillLoader / Evolve"]
        R["ToolRegistry / Dispatcher"]
        P["PluginRegistry / MCP"]
        M["MemoryStore"]
    end
    T --> A1
    T --> A2
    A1 --> L
    A2 --> L
    L --> R
    L --> M
    T --> S
    T --> M
    P --> R
```

一句话概括：**Agent Loop 是执行单元，Agent Team 是调度与协作单元，Skills 是行为模板，Tools 是能力执行面**。四者可以共享对象，但不能共享“模糊的语义”——每层都要回答：谁拥有状态、谁负责过滤、失败时是报错还是降级、如何审计。

## 一、Agent Loop：循环边界、工具选择与执行语义

### 1. 循环边界三件套：迭代、重复、时间

【项目事实】`AgentLoop` 同时存在三种边界机制，但配置与行为并不完全一致：

| 机制 | 实现 | 实际行为 / 坑 |
| --- | --- | --- |
| 最大迭代 | `MaxIterations`，默认 50 | 超过后 `Run` 返回 `max iterations exceeded`；`RunWithResponse` 同时返回响应与 error |
| 循环检测 | `LoopDetector`，默认 window=5、threshold=3 | 对 `tool + canonical args` 做 SHA-256；相同调用在窗口内达到阈值就报 `loop detected` |
| 超时 | `Timeout` 字段 + `RunTimeout`/`TimeoutEnabled` | `AgentLoopConfig.Timeout` 被存进 `a.timeout` 后**没有消费方**；真正生效的是 `RunTimeout` + `TimeoutEnabled` |

更隐蔽的是超时返回语义不一致：`Run` 在超时后返回 error；`RunWithResponse` 在超时后返回 `response.Status = "timeout"`、`StopReason = "timeout"`，但 **error 为 nil**。调用方如果只判断 `err != nil`，会把超时当成成功。

循环检测还有两个覆盖缺口：

- `recordToolCall` 只在 `toolHandlers` 成功执行路径调用；走 `registry` 的工具有多处提前 `return`，**不会记录到 LoopDetector**，等于对注册表工具失明；
- 同一轮多个工具调用由 `executeTools` 并发执行，`Record` 的顺序是完成顺序而非调用顺序；`LoopDetector` 在每次 `Run` 开始时 `Reset`，同一个 `AgentLoop` 实例被并发 `Run` 时会互相清空检测状态。

【通用归纳】

- 迭代上限、重复动作检测、墙钟超时是三个独立维度，缺一不可；不要让模型自己“决定停止”；
- 超时配置只能有一个事实源，避免出现 `Timeout` 与 `RunTimeout` 两套字段；
- 超时必须同时传递到 LLM 调用和工具执行，且返回值要显式携带 `status/stop_reason`，调用方不能只看 error；
- 循环检测应按“每次 Run 独立实例”创建，并覆盖所有工具入口（handler、registry、MCP、插件）。

### 2. 工具选择：动态检索成功，反而把本地工具丢了

【项目事实】`prepareTools` 的合并逻辑存在明显的优先级缺陷：

```text
tools := llmAdapter.GetAvailableTools()
if ToolRetriever != nil:
    retrieved := ToolRetriever.Retrieve(query, topK=10)
    if err == nil:
        append retrieved (仅按 Allowed/Denied 过滤)
        return tools        // 提前返回：toolHandlers、registry 工具全部不加入
else / 失败:
    追加 toolHandlers + registry（按 Allowed/Denied 过滤）
```

这带来四个问题：

1. **动态检索成功时，本地 handler 与 registry 工具被整体丢弃**；如果模型需要这些工具，就会“看得见检索结果、调不到本地能力”；
2. `llmAdapter.GetAvailableTools()` 返回的工具**没有经过 Allowed/Denied 过滤**，可能绕过工具白名单；
3. 检索结果直接 append 到 adapter 工具后面，**没有按名称去重**，同名工具可能重复下发；
4. `toolHandlers` 回退路径的 schema 是通用 `{"args": string}`，与真实参数结构不一致，模型容易传错参数。

`ToolRetriever` 自身也有边界：核心工具（`IsCore`）始终注入；embedder 为空或 query 为空时返回全部工具；**embedding 失败时只返回核心工具且不报错**；相似度阈值硬编码 0.4；`RegisterTool` 同名覆盖，没有反注册；`Retrieve` 遍历 `embeddings` 而不是 `tools`，没有 embedding 的工具永远不会被检索到。

【通用归纳】

- 工具目录的合并顺序应是：**adapter 工具 ∪ 本地 handler ∪ registry ∪ MCP/插件工具 → 按 Allowed/Denied 过滤 → 按名称去重（显式定义优先级）**；
- 动态检索只负责“在可选工具里排序”，不能替代注册表，更不能丢掉核心工具/本地工具；
- 检索失败要有明确策略（降级为全量或仅核心工具），并打点记录“检索命中/降级/空结果”；
- 工具 schema 必须准确；参数结构模糊时，模型会反复试错，迭代次数和延迟都会上升。

### 3. 执行：并发、审批、幂等与错误码

【项目事实】`executeTools` 对同一条 assistant 消息里的多个 `ToolCalls` **每个调用起一个 goroutine 并发执行**，`wg.Wait()` 后按原顺序收集结果。并发本身没有问题，但：

- 同一轮里如果有写文件、发消息、扣款等**有副作用的工具**，执行顺序不确定，也没有幂等键；
- `AgentLoop` 自身没有给单个工具调用加超时（`Dispatcher` 的 `ToolMeta.Timeout` 只在走 Dispatcher 时生效）；
- 走 `registry` 的路径不调用 `recordToolCall`，循环检测看不到；走 `toolHandlers` 的路径才记录；
- 工具失败时会把错误包装成 `*Notice: ... do not repeat the exact same command*` 回给模型，这是好的方向，但前提是错误语义真实。

审批与护栏方面，项目里至少存在三套入口：

| 入口 | 顺序 / 能力 | 备注 |
| --- | --- | --- |
| `AgentLoop.executeTools` | Allowed/Denied → specs policy → `RequiresApproval` → handler/registry | 缺审批回调、审批拒绝、策略拒绝都会返回错误结果 |
| `RunWithTools` | `RequireApproval` → `ExecuteTool` → `BeforeToolExecute` → 执行 → `AfterToolExecute` | 结构化错误码：`executor_not_configured` / `approval_required` / `approval_denied` / `approval_failed` / `input_guardrail_blocked` / `execution_failed` / `output_guardrail_blocked` |
| `Dispatcher` | 限流 → 自适应信号量 → 熔断 → 重试/超时 → handler | 面向工具执行层，和 AgentLoop 的审批/护栏不是同一层 |

`RunWithTools` 还有两个兼容路径需要看清：

- `backend == nil` 时会走 `runMockSingleStep`（关键词启发式选工具），这是为旧调用方保留的 mock 路径，**不能当作真实推理结果**；
- 模型输出匹配不到工具时，`fallbackSelectToolLLMOutput` 会做子串匹配并最终回退到第一个工具；`selectToolViaLLM` 也会在无匹配时回退第一个工具并返回 error。子串匹配可能把 `file` 选成 `file_read` 而不是 `file_write`，需要精确匹配/白名单校验。

【项目事实】Dispatcher 层还有两个容易忽略的点：

- 默认重试策略 3 次，`invokeWithRetry` 对**所有工具**都会重试；`retry.IsRetryable` 只对 `ErrRetryable`、`context.DeadlineExceeded` 和 `net.Error` 超时放行，但 `Idempotent=false` 的非幂等工具一旦返回这类错误同样会被重试，有副作用的工具可能重复执行；
- `AdaptiveSemaphore` 的 `Release` 目前固定传 `OutcomeSuccess`，错误不会被自适应信号量感知（代码注释也承认这一点）。

【通用归纳】

- 有副作用的工具默认串行或显式声明可并行；必须有幂等键/去重；
- 非幂等工具默认不自动重试，或至少要求工具自己声明 `Retryable`；
- 单工具超时、整体超时、最大迭代、取消信号要分别建模；
- 工具执行结果必须区分“真实执行/模拟执行/未配置执行器”，审计 trace 要记录真实错误与耗时；
- 错误码要能归因：没配执行器、审批拒绝、策略拒绝、执行失败不是同一类错误。

### 4. 权限与护栏：多套机制容易口径分裂

【项目事实】工具权限相关实现分散在至少五处：

- `AgentLoop` 的 `AllowedTools` / `DeniedTools` / `RequiresApproval` / `Specs` 规则；
- `RunWithTools` 的 `RequireApproval` 与输入/输出回调；
- `Dispatcher` 的限流、熔断、自适应信号量；
- `PermissionManager` 的角色/等级/工具权限/审计；
- `ToolBridge` 的 `AllowedTools` / `DeniedTools` / `ToolPermission`。

其中 `PermissionManager` 有两套判定：

- `CheckPermission` 先按角色通配符匹配，匹配不到就落到工具配置并最终返回 false，**没有比较角色等级与工具等级**；
- `CheckPermissionWithContext` 才按 `maxUserLevel >= toolPerm.Level` 判定；
- `logAudit` 在持有 `RLock` 时 append 审计日志，存在数据竞争；
- `matchWildcard` 直接访问 `pattern[len(pattern)-1]`，空 pattern 会 panic；
- `ToolBridge.GetPermission` 对未登记工具默认返回 `LevelRead`，且 `IsAllowed` 在未配置列表时默认放行。

【通用归纳】

- 权限判断只能有一个决策点（PDP），其他层只传上下文，不各自实现一套 allow/deny；
- 未登记工具默认拒绝，而不是默认读权限/默认放行；
- 审计写入必须线程安全，审计记录要包含主体、工具、参数摘要、决策与理由；
- 所有入口（AgentLoop、RunWithTools、Team task、C-ABI、MCP/插件）共用同一套审批与护栏顺序。

## 二、Agent Team：任务、消息、共享状态与编排

### 1. 组装阶段：配置被静默丢弃

【项目事实】`NewTeam` 中有三处明显的“接收了但没消费”：

```go
_ = cfg.Memory
_ = cfg.SystemAgents
_ = evolverAdapter
_ = cfg.SystemAgents
```

`Team.memory` 与 `Team.systemAgents` 从未被赋值；`Coordinator` 构造时拿到的 `team.systemAgents` 也是 nil。结果是：

- 传入的 `MemoryStore` 不会进入 Team，`OrchestratorGraph` 里的 `o.memory` 为 nil，记忆注入/错误模式回流都不生效；
- `SystemAgents`（reviewer / evolver / sandbox）配置不会生效，`Coordinator.Handle` 里的安全审查与进化分支实际被跳过；
- 现有 `TestTeam_WithMemory` 只是直接向 `memStore` 写一条再读出来，**没有验证 Team 是否使用了这个 store**，所以测试绿但接线是断的。

【通用归纳】

- 配置字段要么有明确消费者，要么删掉；接受配置但静默忽略比直接报错更危险；
- 集成测试要断言“效果”而不是“构造不报错”：例如向 Team 传入 Memory 后，任务执行是否真的带上了记忆证据；
- 装配阶段的 nil/忽略分支应打 warning 或直接 fail-fast。

### 2. 任务派发：状态机、错误处理与取消

【项目事实】`DispatchTask` 的实现有几个典型问题：

- 设置 `TaskRunning` 后起 goroutine，goroutine 内用 `context.Background()`，**没有取消与超时**；
- 如果该 Agent 没有注册 `AgentLoop`，会临时创建一个只带 `LLMAdapter` 的 loop，**没有 registry、没有工具、没有审批回调**；
- AgentLoop 出错时把结果写成 `"Error: ..."`，随后仍调用 `CompleteTask`，任务状态变成 `TaskDone`；`TaskFailed` 常量定义了但没有被使用；
- `Spawn` 只创建 `AgentHandle` 与 Agent 记录，没有创建 loop、没有把 `ResultCh`/`DoneCh` 接到执行结果；`Await` 等待的两个 channel 没有任何生产者；
- `InMemoryTaskBoard.GetStatus` 在遍历任务时执行 `status.TotalAgents++`，**把任务数当成了 Agent 数**；
- `TaskBoard.Subscribe` 的 channel 满时 `select default` 直接丢弃事件，任务创建/状态更新可能丢失。

测试层面也有假绿：

- `TestTeam_DispatchTask` 在任务状态为 `running` 或 `done` 时直接 `return`，如果是 `pending` 或 `failed` 则什么也不做，测试仍然通过；
- `TestTeam_Spawn` 只检查 Agent 是否出现在 map 里，没有验证 Spawn 后的执行与 `Await` 结果。

【通用归纳】

- 任务状态机必须显式区分 `pending/running/done/failed/cancelled`；失败不能伪装成 done；
- 派发接口应返回可等待的 handle（带 ctx/cancel/timeout），而不是“起了 goroutine 就返回 nil”；
- 任务领取要幂等（claim + version/CAS），避免重复执行；订阅 channel 满要有背压或落库补偿；
- 测试必须断言终态与结果，不要用“状态是 running 或 done 就通过”的弱断言。

### 3. 邮箱与任务板：投递语义要先说清

【项目事实】`Mailbox` 有 file / in-memory / redis / nats / kafka 多种后端，但当前完成度差异很大：

- `FileMailbox.Receive` 先读整个文件，再 `os.WriteFile` 清空；**读后清空前崩溃会丢消息**；JSON 解析失败的行被 `continue` 跳过，随后文件仍被清空；`Reply` 直接返回错误；没有跨进程文件锁；
- `InMemoryMailbox` 的 `Reply` 可用，但只在单进程内有效；`Send` 不校验收件人是否存在；
- `RedisMailbox` 等后端的方法全部返回 `ErrMailboxNotAvailable`，但 `Capabilities()` 却声明 ack/DLQ/retry/stream/partition 全部支持——**能力声明与实际实现不一致**；
- `FileTaskBoard` 的 `load` 会把 `running` 任务重置为 `pending`（崩溃恢复），但 `save/appendTask` 没有 fsync，且多个进程同时写同一文件没有锁；
- `OrchestratorGraph` 每次 `Handle` 都用 `os.TempDir()` 创建 `TaskGraph`，多个并发请求会共享同一个 `task_graph.json`；
- `TaskGraph.Delete` 删除边时写错了 map key（用 `tg.edges[id]` 而不是当前遍历的 key）；`CreateFromPlan` 对不存在的依赖直接跳过；同名任务在 `idMap` 中会互相覆盖；`WaitForReadyOrComplete` 没有超时。

【通用归纳】

- 先定义投递语义：at-most-once 还是 at-least-once；需要 ack、重试、DLQ、幂等键中的哪些；
- 不要在“读取后清空”之间留崩溃窗口；至少用临时文件 + 原子重命名，或数据库事务；
- 损坏消息不能静默跳过并清空，应进 DLQ/隔离区并保留原始字节；
- 多进程/多实例共享的文件型队列需要锁或改用真正的消息中间件；
- 任务图按 run/session 隔离存储，依赖缺失要报错，等待要有超时，删除/更新要按图结构正确维护边。

### 4. 共享记忆、技能与工具：Team 里最容易“声明了但没接”

【项目事实】这是 Team 模块最集中的一类坑：

- `Agent.Skills`、`Task.Skills`、`SpawnProfile.Tools` 都只是 `[]string` 元数据；
- `BusinessAgentRegistry.GetBySkill` 只做字符串相等匹配；`DynamicRoleAssigner` 按“技能匹配 0.6 + 可用性 0.2 + 负载 0.2”评分，但所有候选分数为 0 时会返回“没有合适 Agent”，即使有 Agent 存在；
- `OrchestratorGraph.NodeExecute` 对每个任务按技能找 Agent，找不到就**回退到第一个业务 Agent**；`taskGraph.Assign` 失败只打日志，任务继续执行；
- `FromV16Profile` 把 `spec.tools` 映射进 `Skills`，系统提示写成占位字符串 `agent <name> (v1.6x)`，丢掉了原始 prompt/spec——**tools 与 skills 的语义被混在一起**；
- 最关键的一条：`NodeExecute` 每个任务都新建 `AgentLoopConfig{LLMAdapter: taskAdapter}`，**没有传共享的 ToolRegistry、AllowedTools/DeniedTools、审批回调、护栏**；`DispatchTask` 的 fallback loop 同样只带 LLMAdapter。于是任务“有技能标签”，但执行时“没有工具”；
- Team 的 `Skills` 字段与 `core/skills` 的 `SkillLoader` 没有任何连接：SkillLoader 里的 skill 不会被 Team 的 `GetBySkill` 看到，Team 的 `Skills` 也不会触发 SkillLoader 加载。

【通用归纳】

- “共享技能/工具”不是把名字复制给每个 Agent，而是**共享同一个能力注册表 + 每个 Agent 的显式授权**；
- 任务声明的是 skill ID/能力需求，执行前必须做能力解析：`skill → 绑定的 tool + 权限 + 资源`，解析失败应报错，而不是回退到第一个 Agent；
- 任务分配要检查 Agent 的 busy/availability/当前负载，不能只看技能字符串；
- Skill、Tool、Spec 是不同概念：Skill 是行为模板，Tool 是执行能力，Spec 是约束/规则；不要用一个字段互相映射。

### 5. 协作与仲裁：投票、共识、优先级

【项目事实】`CollaborationOptimizer` 实现了 voting / priority / consensus / arbitration 四种策略，但代码里有几处语义问题：

- `RequestCollaboration` 直接写 `o.agents[id].Opinion`，如果传入未注册的 AgentID 会 nil 解引用；
- voting 的 `Winner` 字段被赋成 `AgentID(winner)`，而 `winner` 是意见字符串，不是 Agent ID；
- consensus 循环里写 `o.consensus.votes[id]` 没有加锁；等待循环里同时用 ticker 和 `default: time.Sleep(10ms)`，既忙等又没有检查 `deadline`；
- arbitration 用 `findAgentByRole(RoleCoordinator)` 遍历 map，**第一个 coordinator 不确定**；最终 `Winner` 仍返回 coordinator 的 ID，而不是实际意见来源；
- `DynamicRoleAssigner.AssignTask` 不提供 unassign/完成释放，workload 只增不减；所有分数为 0 时直接报错。

【通用归纳】

- 协作策略要有明确的输入校验、参与者集合、法定人数（quorum）、超时与平票规则；
- 共识不能靠忙等，应该有 deadline + 条件变量/channel；投票结果要记录“意见 → 参与者 → 权重”的可追溯来源；
- 仲裁者选择必须确定性（固定顺序/显式指定），不能依赖 map 遍历顺序；
- 负载/占用状态要有释放路径，否则多轮任务后调度会越来越偏。

### 6. TeamBuilder / TTL：生命周期对象要真的拥有生命周期

【项目事实】`TeamBuilder` 的接口设计比较完整（`Spawn` / `SpawnFromYAML` / `TTLRegistry`、`TeamHandle` 的 `Status/Signal/Cancel/Wait/Expired/Drainable/Destroyed`），但实现仍是半成品：

- `Spawn` 只创建 handle 与 TTL 记录，不创建真实 AgentLoop，也不绑定 `SpawnProfile.Tools` / `Prompt` / `MemoryMode`；
- `teamHandle.Wait` 永远返回 nil，即使 handle 还没 destroyed；`Cancel` 只是把 `destroyedAt` 设为当前时间，没有停止任何实际工作；
- `TTLRegistry.Tick` 需要由 owner 手动调度，没有内置 ticker；`SpawnFromYAML` 直接返回 TODO 错误；
- 迁移指南列了 10 项验收测试（包括 `TestSpawnFromYAML`、并发 Spawn、grace period 等），但当前实现中 `SpawnFromYAML` 仍是桩，说明“接口先落地、行为未收口”。

【通用归纳】

- 生命周期对象必须真正拥有被管理对象：`Cancel` 要取消 ctx/停止 loop，`Wait` 要等待真实结束，`Destroy` 要释放资源；
- TTL 需要调度器（或明确的 `Tick` 契约 + 测试用 fake clock），不能只写状态字段；
- 未实现的接口要么返回显式 `ErrNotSupported` 并从公开能力里隐藏，要么标注为实验性；
- 设计文档里的验收项要转成测试；测试缺失的“已完成”不可信。

## 三、Skills 共享：加载、演化与准入

### 1. SkillLoader：热加载与覆盖

【项目事实】`SkillLoader` 的模型是“目录里的 YAML/JSON 文件 → `Skill{Name, Version, Description, Tools, Instructions, Metadata}`”：

- 启动时可选 `autoReload`，用 fsnotify 监听目录，500ms 防抖后 `Reload`；
- `LoadAll` 跳过子目录和非 YAML/JSON 文件；单个文件解析失败会收集错误继续加载其他文件，最后用新结果**整体替换** `skills` map 与 `tools` 切片；
- 同名 skill 在 map 赋值时**后加载覆盖先加载**，没有冲突报错；
- 多个 skill 的 tools 直接 append 到同一个切片，**同名工具不去重**；
- `LoadSkill` 找不到时返回 `nil, nil`；`GetTools` 返回内部切片（调用方修改会影响内部状态）；`Stop` 关闭 `stopChan`，重复调用会 panic；watcher 只监听根目录，不递归子目录；加载时没有校验 version/schema/权限；
- 内置工具 `create_skill` / `optimize_skill` 会把 YAML 写到 `workDir/skills`，校验只要求 `name/description/command` 三个字段；而 `SkillLoader` 读取的是 `instructions/tools` 结构——**两套 schema 不一致**。另外 `saveSkill` 直接用 YAML 里的 `name` 拼文件名，没有做路径字符清洗，存在路径穿越风险。

【通用归纳】

- Skill 目录需要一个统一 schema 与加载器：必填字段、版本、工具 schema、权限声明、来源/哈希；
- 热加载要做原子替换 + 校验：坏文件进隔离区，不要因为部分解析成功就替换整个注册表；
- 同名 skill/tool 必须有确定策略（拒绝、版本选择或显式覆盖），不能依赖文件遍历顺序；
- 运行时创建/优化 skill 的工具必须受审批与路径校验，并且写出的格式必须能被加载器消费；
- 自动热加载 + 运行时可写目录 = 供应链风险；至少需要签名/审核/白名单之一。

### 2. Evolve：从 trace 到 live skill 的最后一公里

【项目事实】`core/skills/evolve` 是一个独立的闭环学习引擎：

```text
trace → ObserveExecution → SkillCandidate
      → ValidateSkill(score 0..1) → Acceptor
      → Promoter → live skill
```

设计上有几个不错的点：`Manager` 并发安全；候选按 `name + steps` 的 SHA-256 指纹去重，重复观察会把 confidence +0.05（上限 1.0）；`ValidateSkill` 返回的 `passed` 被明确忽略，由 `Acceptor` 决定是否接收；`Promote` 要求候选先 `accepted`；17 个单测覆盖去重、拒绝、晋升、并发、统计等。

但落地时有两个关键坑：

1. **默认 Promoter 是 no-op**：`defaultPromoter` 直接返回 nil，`Promote` 会把候选状态改成 `promoted`、写入 history，但**不会写磁盘、不会更新 SkillLoader、不会进入任何注册表**。如果宿主没有 `WithPromoter` 注入真实落盘逻辑，就会出现“面板显示已晋升，实际技能不存在”；
2. **闭环与加载器解耦**：包本身刻意不依赖 `core/skills` 的 YAML loader，这是为了构建隔离，但也意味着必须由宿主把 `PromoterFunc` 接到 loader/registry；目前没有内置的“写到 SkillLoader 目录并触发重载”的实现，且 `Fingerprint` 只看 `name+steps`，不包含工具 schema/版本/描述，候选更新可能被当成重复。

【通用归纳】

- 晋升必须有真实副作用：写注册表/落盘/热加载/审计，且 Promoter 要幂等（重复晋升同一候选不产生重复 skill）；
- “promoted”状态只能在副作用成功后设置；默认 no-op promoter 应显式报错或要求配置；
- 指纹应覆盖影响行为的字段（步骤、工具绑定、版本、权限），否则“同名不同实现”会被误判重复；
- 自动生成的 skill 进入 live 前应经过人工/策略审核与签名，不能只靠一个 0.7 分阈值。

## 四、Tools 共享：注册、检索、执行与治理

### 1. 多套工具注册表：语义不统一

【项目事实】项目里与“工具”相关的入口至少有：

| 组件 | 职责 | 重复/覆盖语义 | 备注 |
| --- | --- | --- | --- |
| `ToolRegistry` | 工具注册/查询/执行、ServiceProvider | 同名 `Register` **报错** | `List` 遍历 map，顺序不确定；`RegisterProvider` 逐个注册服务，遇到冲突时前面已注册的服务不会回滚 |
| `Dispatcher` | 执行治理：限流、熔断、重试、超时、缓存、指标 | `Register` **直接覆盖** | 和 `ToolRegistry` 的重复语义相反 |
| `PluginRegistry` | 插件生命周期：拓扑排序、Mount/Unmount、失败回滚 | 同名插件报错 | `UnmountAll` 按名称字典序反转，不是 Mount 顺序的逆序；依赖卸载顺序可能不对 |
| `ToolBridge` | 业务服务到工具的桥接 | `RegisterTool` 覆盖 permission | 未登记工具默认 `LevelRead`；`IsAllowed` 无列表时默认放行 |
| `PermissionManager` | 角色/等级/审计 | `RegisterTool` 覆盖 | 两套判定口径不一致；审计在 RLock 下写入 |
| MCP | 外部工具发现/调用 | `ToolDiscovery.Add` 追加、`byName` 覆盖 | `MCPClient.CallTool` 把 `json.Marshal(req)` 的结果丢弃，POST body 为 nil；`ListTools/CallTool` 都没用 ctx，也没检查 HTTP 状态码 |

此外，`ToolRegistry` 的 `RegisterProvider` 不是原子的：一个 provider 暴露多个服务，如果第 N 个服务冲突，前 N-1 个已经写入 map，留下半注册状态。

【通用归纳】

- 工具目录只能有一个事实源；Dispatcher/Bridge/Plugin/MCP 应作为“适配/治理层”，而不是各自维护一套注册表与 allow/deny；
- 同名注册的策略要统一（拒绝或显式覆盖），并在测试里固定；
- 批量注册要原子：先校验全部，再提交；失败回滚；
- 每个工具至少要有：名称、描述、参数 schema、幂等性、超时、权限级别、来源/版本、审计开关。

### 2. 工具检索与共享：共享注册表，不是全量广播

【项目事实】`EmbeddedToolRetriever` 的设计意图是“核心工具始终注入 + 按 query 检索 topK 非核心工具”，但实现细节会影响共享效果：

- 阈值硬编码 0.4、topK 10；embedding 失败只返回核心工具且静默；
- `RegisterTool` 同名覆盖，没有删除/更新索引的接口；
- `AgentLoop.prepareTools` 在检索成功时直接返回，导致本地/registry 工具丢失（见第一节）；
- `ToolRegistry.List` 顺序不确定，模型看到的工具顺序不稳定；`AgentLoop.ListTools` 只列 `toolHandlers`，不列 registry 工具，统计口径不一致。

【通用归纳】

- 共享工具的正确姿势：**共享 ToolRegistry 实例，但每个 Agent 有独立的 Allowed/Denied/权限视图**；
- 检索只决定“可选工具的排序与截断”，核心工具和已授权工具不能被检索结果覆盖；
- 工具描述和 schema 是模型选工具的唯一依据，描述模糊/重名/顺序不稳定都会提高误选率；
- 检索失败、空结果、被过滤都要有指标，不能静默降级。

### 3. 执行治理：重试、缓存、超时、熔断

【项目事实】`Dispatcher` 提供了一套相对完整的执行治理：

- `ToolMeta` 支持 `Idempotent`、`KeyFn`、`DefaultTTL`、`Timeout`、`RetryPolicy`、`RateLimit`、`AdaptiveSemaphore`；
- 幂等工具可走缓存（key = tool + canonical args hash）；非幂等工具跳过缓存；
- 支持熔断器、指标（calls/errors/timeouts/cache hits/latency buckets）、span；
- 但重试对所有工具生效，非幂等工具也会被重试；`AdaptiveSemaphore` 释放固定为成功；`Register` 覆盖已有工具；`Invalidate` 在 cache 为空或工具未注册时缺少保护（代码里只检查 meta 存在，直接调用 `d.cache.Invalidate`）。

【通用归纳】

- 幂等性是工具的属性，不是调用方的猜测：非幂等工具默认不重试、不缓存；
- 缓存 key 要包含影响结果的参数与版本；参数规范化（JSON key 排序）是正确方向；
- 超时、重试、熔断、限流要分层配置，并暴露指标；
- 执行治理层不应偷偷改变工具语义（例如重试非幂等工具），所有行为变化要可观测、可关闭。

### 4. 插件与 MCP：共享能力也要共享约束

【项目事实】`BuiltinToolsPlugin` 把 `file_read/file_write/file_edit/file_list/file_exists/shell_exec/get_time/search_files/create_skill/optimize_skill` 注册到 AppContext；`FileToolPlugin` 只暴露文件子集，适合受限环境。`PluginRegistry` 支持依赖拓扑排序、Mount 失败回滚、Unmount 逆序（但按字典序反转而非 Mount 顺序）。MCP 侧有 `MCPClient` 与 `ToolDiscovery`，但 `CallTool` 目前连请求体都没有发出去，属于未完成实现。

【通用归纳】

- 插件/MCP 工具进入统一工具目录与执行护栏，不允许某条协议通道绕过审批/审计；
- 插件需要能力声明、签名/完整性校验、来源标记与版本兼容；
- 外部 MCP 工具的描述与 schema 按不可信数据处理，不能直接当系统指令；
- “支持插件/MCP”要区分 shipped / interface-only / stubbed；当前 MCP 调用应标为未完成，不能写进能力清单。

## 五、踩坑清单（速查）

| 坑 | 现象 / 根因 | 修法 / 守卫 | 口径 |
| --- | --- | --- | --- |
| `Timeout` 配置不生效 | `AgentLoopConfig.Timeout` 只存进字段，没有消费方；实际生效的是 `RunTimeout` + `TimeoutEnabled` | 只保留一个超时事实源；配置校验与测试覆盖 | 【项目】 |
| 超时返回语义不一致 | `Run` 返回 error；`RunWithResponse` 返回 `status=timeout` 但 error=nil | 统一返回结构化结果；调用方检查 `status/stop_reason` | 【项目】 |
| LoopDetector 对 registry 工具失明 | `recordToolCall` 只在 handler 成功路径调用；registry 路径提前 return | 所有工具入口统一记录；按 Run 创建独立 detector | 【项目】 |
| LoopDetector 并发互相 Reset | 同一 AgentLoop 并发 Run 时共享 detector，Run 开始即 Reset | 每次 Run 独立实例；或按 runID 分桶 | 【项目】 |
| 动态工具检索丢本地工具 | `prepareTools` 检索成功即提前返回，handler/registry 工具未加入；adapter 工具未过滤；同名重复 | 合并全部来源 → 过滤 → 去重 → 再交给模型 | 【项目】 |
| 工具并发副作用 | `executeTools` 每个 tool call 一个 goroutine；无幂等键/顺序保证 | 有副作用工具串行/幂等键/审批；显式声明可并行 | 【项目】 |
| 非幂等工具被重试 | Dispatcher 默认 3 次重试；`ErrRetryable`/超时错误对所有工具重试，包括 `Idempotent=false` | 非幂等默认不重试；工具声明 Retryable；超时单独处理 | 【项目】 |
| 自适应信号量看不到错误 | `Release` 固定传 `OutcomeSuccess` | 按实际结果传 Outcome；错误指标联动 | 【项目】 |
| 权限管理器口径分裂 / 竞态 | `CheckPermission` 与 `CheckPermissionWithContext` 规则不同；`logAudit` 在 RLock 下 append；空 pattern panic | 单一决策点；审计加锁；输入校验 | 【项目】 |
| Team 配置静默丢弃 | `NewTeam` 里 `_ = cfg.Memory`、`_ = cfg.SystemAgents`，字段从未赋值 | 配置必须有消费者或删除；集成测试断言效果 | 【项目】 |
| 任务失败仍标记 Done | `DispatchTask` 出错写 `"Error: ..."` 后调用 `CompleteTask`；`TaskFailed` 未使用 | 显式 failed/cancelled；结果与状态分离 | 【项目】 |
| 派发无取消/无工具 | goroutine 用 `context.Background()`；fallback loop 只带 LLMAdapter | 返回带 ctx 的 handle；共享 ToolRegistry/审批/护栏 | 【项目】 |
| Spawn/Await 没有生产者 | `Spawn` 只建 handle，不建 loop；`ResultCh/DoneCh` 无人写入 | 生命周期对象拥有执行体；Wait 等真实结束 | 【项目】 |
| `TotalAgents` 按任务累加 | `InMemoryTaskBoard.GetStatus` 遍历任务时 `TotalAgents++` | 分开统计 agent 与 task；单测固定 | 【项目】 |
| 邮箱崩溃窗口与静默丢消息 | FileMailbox 读后清空；坏 JSON 跳过；Reply 不支持；无跨进程锁 | ack/原子替换/DLQ/锁；投递语义写入文档 | 【项目】 |
| 后端能力声明造假 | RedisMailbox 方法全返回不可用，但 `Capabilities()` 声称全支持 | 能力声明与实现一致；未启用标 stub | 【项目】 |
| Team 的 skills 只是字符串 | `Agent.Skills` / `Task.Skills` 无能力解析；`FromV16Profile` 把 tools 映射成 Skills；与 SkillLoader 不连通 | 统一 Skill 注册表；Task→Skill→Tool 解析；缺失报错 | 【项目】 |
| 任务执行丢工具 | `NodeExecute` 每任务新建仅带 LLMAdapter 的 AgentLoop；`DispatchTask` 同样 | 传入共享 Registry、allow/deny、审批、护栏 | 【项目】 |
| 协作优化器空指针/语义错 | 未注册 Agent 写 Opinion；voting Winner 存意见字符串；consensus 无锁写 + 忙等；arbitration 依赖 map 顺序 | 输入校验、确定性仲裁、deadline、锁与测试 | 【项目】 |
| TaskGraph 共享与删除 bug | Coordinator 用 `os.TempDir()`；`Delete` 写错 map key；未知依赖静默跳过；同名标题覆盖 | 按 run 隔离目录；删除按当前 key；未知依赖报错 | 【项目】 |
| SkillLoader 部分替换/覆盖 | 单文件失败仍替换全量；同名后加载覆盖；tools 不去重；`Stop` 重复关闭 panic | 原子加载 + 校验 + 隔离；冲突策略；幂等 Stop | 【项目】 |
| Skill 两套 schema | `create_skill/optimize_skill` 用 name/description/command；SkillLoader 用 instructions/tools；name 未清洗拼路径 | 统一 schema；路径校验；运行时创建走审批 | 【项目】 |
| Evolve 晋升是空操作 | `defaultPromoter` no-op，状态变 promoted 但未写 loader/磁盘 | Promoter 必须落盘且幂等；未配置则报错 | 【项目】 |
| MCP 调用没发请求体 | `CallTool` 丢弃 `json.Marshal(req)`，POST body 为 nil；忽略 ctx/状态码 | 用 `NewRequestWithContext` 发送 body；校验状态码 | 【项目】 |
| 插件卸载顺序错误 | `UnmountAll` 按名称字典序反转，不是 Mount 拓扑序逆序 | 记录 Mount 顺序并按逆序卸载 | 【项目】 |
| 测试假绿 | `TestTeam_DispatchTask` 对 pending/failed 不做断言；`TestTeam_WithMemory` 未验证 Team 使用 memory；`TestTeam_Spawn` 只查注册 | 断言终态、结果、副作用；覆盖失败/取消路径 | 【项目】 |
| 多入口护栏分叉 | AgentLoop / RunWithTools / Dispatcher / Team 各自一套权限与审批 | 单一执行包装层，所有入口共用 | 【通用】 |
| 共享 = 全量广播 | 把所有工具/技能塞给每个 Agent，或只共享名字不共享注册表 | 共享注册表 + per-agent allowlist + 能力解析 | 【通用】 |
| 依赖未知静默跳过 | 任务图依赖找不到就忽略，导致任务提前 ready | 依赖缺失报错；图校验（环、未知节点）在创建时做 | 【通用】 |
| Run 两条路径行为漂移 | `RunWithResponse` 超时/循环检测返回 nil error；LLM 请求 hooks 缺失；Observer 完成回调只在后者 | 抽公共执行 core；补 parity 测试 | 【项目】 |
| Hooks 事件只触发子集 | 声明 26 个事件，主循环只触发其中一部分；`ModeParallel` 实际是异步不等待；错误被 `_ =` 忽略 | 事件矩阵 + 测试；实现真正 parallel 或改名 | 【项目】 |
| 外围能力未接主循环 | MiddlewareChain、Checkpointer、ReflectionEngine、GuardrailChain 存在但 AgentLoop 不调用 | 接线并测试，或明确标为实验性/未接线 | 【项目】 |
| `RunWithGraph` 成功路径 panic | `finalState["iterations"].(int)` 缺少 key | 补 key 或安全断言；加成功路径测试 | 【项目】 |
| 系统 Agent 假审查/假进化 | `Review` 忽略模型输出，固定 Approved=true；`Evolve` 忽略输出，返回 len/3、len/5 计数 | 解析输出、schema 校验、失败 fail-closed；真实写知识库 | 【项目】 |
| 审批两套系统不互通 | ApprovalManager 与 ApprovalQueueAPI 各自维护；HTTP 审批不唤醒等待中的 Agent | 单一审批事实源；审批事件唤醒 ResultCh | 【项目】 |
| 协议一票通过/无收件人 | `shouldFinalize` 为 `approveCount>0 || rejectCount>2`；消息 To 为空 | quorum/多数票/超时；明确 To/广播 | 【项目】 |
| 自适应信号量取消死锁 | Acquire 等待时 ctx 取消，内部 goroutine 不 close(done)，外层永久阻塞 | 重写为 channel/select；补取消测试 | 【项目】 |
| 护栏 extra 被忽略且未接线 | `ShellExecBlockCommandGuard` 的 extra 拼进 `all` 后 `_ = all`；ToolGuardrails 不在主路径 | 使用 all；统一执行包装层接线；测试 extra | 【项目】 |
| 插件签名/沙箱是 stub | InToto 只查非空/长度、空公钥放行；Cosign/OCI/NativeSandbox/Wazero 未实现；FSStore entrypoint 可 `..` | 真实验签；公钥必填；路径校验；stub 显式拒绝 | 【项目】 |
| RSI L1 直写 Store | `Pipeline.Run` 调 `store.Store` 而非 WritePipeline；NoOpGuard/NoOpPromoter 默认 | 走统一写入管线；生产替换 NoOp；确认信任/作用域 | 【项目】 |
| TeamConfig 其他字段未消费 | Agents/Tasks/Communication/Metrics/Timeouts 不进主流程；`Validate` 未调用 | 接入或删除；构造时校验；效果测试 | 【项目】 |
| TaskAgentRunner 默认 echo | `chatFunc==nil` 走 `defaultEchoChatFunc`；Run 的 handle 检查是空分支 | 生产强制真实 LLM；测试 helper 与默认值分离 | 【项目】 |

## 六、上线检查清单

### Agent Loop

- [ ] 迭代上限、循环检测、墙钟超时三个边界都有，且只有一个超时事实源
- [ ] 超时/取消同时传到 LLM 与工具调用；返回结构化 status/stop_reason，调用方不会误判成功
- [ ] 工具目录合并所有来源（adapter/local/registry/MCP/plugin）后再过滤、去重，核心工具不被检索覆盖
- [ ] 动态工具检索失败有明确降级策略与指标；schema 与真实参数一致
- [ ] 同轮多工具调用：有副作用工具串行或幂等；单工具超时；错误码可归因
- [ ] LoopDetector 覆盖 handler、registry、MCP、插件所有入口；每次 Run 独立
- [ ] 所有入口共用同一套 allow/deny → 审批 → 输入护栏 → 执行 → 输出护栏
- [ ] 审计 trace 区分真实执行/模拟执行/未配置执行器，记录真实结果与耗时

### Agent Team

- [ ] `Team` 的 Memory、SystemAgents、LLMAdapter、ToolRegistry 配置都有消费者，并有“效果断言”测试
- [ ] 任务状态机包含 pending/running/done/failed/cancelled；失败不伪装成 done
- [ ] `DispatchTask`/`Spawn` 返回可等待 handle，支持 ctx 取消与超时；`Await` 有真实生产者
- [ ] 任务领取幂等；订阅 channel 满时有背压/落库补偿；`GetStatus` 统计口径正确
- [ ] 邮箱明确投递语义（ack/重试/DLQ/幂等）；文件队列无崩溃丢消息窗口；未启用后端不虚报能力
- [ ] TaskGraph 按 run 隔离；依赖缺失/环/重复标题报错；删除/更新正确维护边；等待有超时
- [ ] Team 的 skills 与 SkillLoader 统一；任务按“技能→工具+权限”解析，找不到就报错
- [ ] 每个任务 Agent 共享同一个 ToolRegistry，并带上自己的 allow/deny、审批与护栏
- [ ] 协作策略校验参与者、quorum、deadline、平票；仲裁确定性；负载可释放
- [ ] TeamBuilder 的 Cancel/Wait/Tick 真实生效；`SpawnFromYAML` 未实现时显式标不支持

### Skills

- [ ] Skill 只有一个 schema 与一个注册表；加载时校验必填字段、版本、工具 schema、权限
- [ ] 热加载原子替换；坏文件进隔离区；同名 skill/tool 冲突策略固定
- [ ] 运行时创建/优化 skill 走审批、路径校验、签名/白名单，写出的格式可被加载器消费
- [ ] Evolve 的 Promoter 真实落盘/更新注册表且幂等；未配置 Promoter 时不得标记 promoted
- [ ] 候选指纹覆盖步骤、工具绑定、版本；晋升前有人工/策略审核与审计

### Tools

- [ ] 工具目录单一事实源；Registry/Dispatcher/Plugin/Bridge/MCP 不各自维护 allow/deny
- [ ] 同名注册策略统一；批量注册原子；`List` 顺序稳定或显式排序
- [ ] 工具元数据齐全：名称、描述、参数 schema、幂等、超时、权限、来源、版本
- [ ] 非幂等工具默认不重试、不缓存；缓存 key 规范化；超时/熔断/限流可观测
- [ ] 插件/MCP 工具走统一执行器与护栏；插件验签/完整性/能力声明；MCP 未实现标 stub
- [ ] 权限判断单一决策点；未登记工具默认拒绝；审计线程安全

## 七、结果与边界

### 项目事实（本次代码阅读可核对）

- **Agent Loop**：`AgentLoop` 支持 ReAct/Graph/MCTS 三种模式；配置包含 `MaxIterations`（默认 50）、`MaxDepth`（3）、`Timeout`（5m）、`RunTimeout`、`TimeoutEnabled`、`LoopDetector`、`ToolRetriever`、`Specs`、`MemoryStack`、`Observer`、`SpanSink` 等；集成测试覆盖端到端、带工具、最大迭代、工具审批、观察者；单测覆盖超时、token 用量、循环检测、fuzz。
- **Agent Team**：`Team` 包含 Agent 注册、`TaskBoard`、`Mailbox`、`Coordinator`、`OrchestratorGraph`、`SystemAgentManager`、`ApprovalManager`、`CollaborationOptimizer`、`TeamBuilder`；集成测试覆盖通信、任务管理、派发、Spawn、多 Agent、并发注册、记忆；`tests/integration` 共 4 个文件、26 个 Test 函数（现有文档记录）。
- **Skills**：`SkillLoader` 支持 YAML/JSON 加载、fsnotify 热重载、工具列表汇总；`core/skills/evolve` 有 17 个单测，覆盖观察、去重、校验、晋升、并发、统计等；内置工具提供 `create_skill` / `optimize_skill`。
- **Tools**：`ToolRegistry`、`Dispatcher`（限流/熔断/重试/缓存/指标）、`PluginRegistry`（拓扑排序/Mount 回滚）、`ToolBridge`、`PermissionManager`、`MCPClient`、`ToolDiscovery` 均已有实现与部分测试。

### 未完成 / 未实测（如实列出）

- 本次没有重新运行全量测试、`-race` 或压测；上述“项目事实”来自源码与测试文件核对，具体运行结果以 CI/本地实测为准。
- Team 的 `Memory` 与 `SystemAgents` 配置未接线；`Spawn`/`Await`、`SpawnFromYAML`、`TeamHandle.Wait/Cancel` 仍未完成；`redis/nats/kafka` 邮箱后端是 stub。
- `DispatchTask` 的 goroutine 使用 `context.Background()`，没有取消/超时；任务失败状态处理未收口。
- `MCPClient.CallTool` 目前没有发送请求体，`ListTools` 忽略 ctx 与 HTTP 状态码；MCP 不能算已可用。
- `Evolve` 默认 Promoter 是 no-op，且没有内置的 SkillLoader 写入适配器；自动晋升链路未闭环。
- `PermissionManager` 的竞态与两套判定口径未修复；`Dispatcher` 的非幂等重试、自适应信号量结果上报未修复。
- 多 Agent 的并发负载、任务图共享目录冲突、邮箱崩溃窗口均未做故障注入/压测；结论属于代码层风险判断。

### 结论

Agent 开发的复杂度不在“能不能调通一次工具”，而在四个共享边界的**语义一致性**：

- Loop 负责边界与执行：**迭代、重复、超时、审批、幂等、错误码**必须可归因；
- Team 负责调度与协作：**配置接线、任务状态机、投递语义、能力解析**必须显式；
- Skills 负责行为模板：**单一 schema、原子加载、真实晋升、审核签名**必须闭环；
- Tools 负责能力执行：**单一目录、per-agent 授权、幂等治理、统一护栏**必须共享。

判断一个 Agent 能力是否真的可用，不看“有接口/有单测/有 UI”，而看：**主链路是否真实调用、失败是否显式、状态是否一致、测试是否断言了效果**。

## 八、收获

- **Loop 的敌人是隐式默认值**：`Timeout` 不生效、`RunWithResponse` 超时返回 nil error、检索成功反而丢工具——这些都不会报错，只会让行为慢慢偏。
- **Team 的敌人是“配置了但没接”**：`_ = cfg.Memory`、`_ = cfg.SystemAgents`、只存不用的 `Skills`、只建 handle 不建 loop，比直接报错更难发现。
- **Skills 的敌人是“状态先于副作用”**：Promoter 是 no-op 却把状态改成 promoted；热加载遇到坏文件仍整体替换；两套 schema 各写各的。
- **Tools 的敌人是“多套真理”**：多个注册表、多个权限器、多种重复策略；共享工具的正确方式是共享目录 + 显式授权，而不是全量广播。
- **测试要断言效果**：`DispatchTask` 对 pending/failed 不失败、`WithMemory` 不验证 Team 使用 memory、`Spawn` 只查注册——这些测试比没有测试更危险，因为它们制造了“已完成”的错觉。
