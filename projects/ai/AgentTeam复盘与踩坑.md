# Agent Team 复盘与踩坑：任务派发、邮箱语义、共享能力与生命周期

> 日期：2026-12-25 ｜ 标签：Agent、Agent Team、多 Agent、任务编排、Mailbox、TaskBoard、共享记忆、TTL、复盘

## 问题

单 Agent 的复杂度在“循环与工具”，多 Agent（Team）的复杂度则转移到“协作基础设施”：

- **任务怎么派**：谁创建、谁认领、谁执行、失败算什么状态、能不能取消、重复派发怎么办；
- **消息怎么送**：内存、文件、Redis/NATS/Kafka 各是什么投递语义，崩溃会不会丢，失败会不会重试/进 DLQ；
- **共享什么**：记忆、技能、工具、审批、审计是共享对象还是各自一份；任务说“需要某技能”时，执行者到底有没有对应工具；
- **怎么编排**：Coordinator 拆任务、OrchestratorGraph 执行、验证失败回滚重试，状态放在哪、是否隔离；
- **生命周期**：临时 Agent 的 TTL、grace period、Cancel/Wait、销毁是否真的生效。

本文复盘端侧 AI 基座 `core/team` 与相关 `core/tasks` 的实现。文中区分 **【项目事实】** 与 **【通用归纳】**；本次以代码阅读与测试文件核对为主，未重新跑全量测试或压测。

系列总览见 [Agent 开发复盘与踩坑](Agent开发复盘与踩坑.md)；相关：[Agent Loop 复盘与踩坑](AgentLoop复盘与踩坑.md)、[Skills 共享复盘与踩坑](Skills共享复盘与踩坑.md)、[Tools 共享复盘与踩坑](Tools共享复盘与踩坑.md)。

## 一、Team 的组成与配置：接收了不等于消费了

【项目事实】`TeamConfig` 定义了不少字段：

| 配置组 | 字段 | 在 `NewTeam` 中的消费情况 |
| --- | --- | --- |
| 基础 | `Name` | `Validate()` 要求非空，但 `NewTeam` 本身不调用 `Validate` |
| 存储 | `MailboxDir` / `BoardDir` | 有消费：分别构造 `FileMailbox` / `FileTaskBoard`；为空则用内存实现 |
| 业务 Agent | `BusinessAgents []BusinessAgentConfig` | 有消费：注册到 `BusinessAgentRegistry`，但 `LLMAdapter` 为 nil |
| Agent 列表 | `Agents []AgentConfig` | **未消费**：`NewTeam` 不读取 `cfg.Agents` |
| 任务 | `Tasks.MaxConcurrent / PriorityLevels / RetryAttempts / AllowedTypes` | **未消费**：没有并发限制、重试或类型过滤 |
| 通信 | `Communication.Mode / Broadcast / Direct / MaxQueueSize` | **未消费**：mailbox 直接按目录/内存构造 |
| 指标 | `Metrics` | **未消费** |
| 超时 | `Timeouts.TaskExecution / AgentResponse / HealthCheck` | **未消费**：`GetTaskTimeout` 等方法存在，但 Team 派发不使用 |
| 外部对象 | `Memory` / `SystemAgents` / `LLMAdapter` / `EvolverAdapter` | 只有 `LLMAdapter` 在部分路径用到；`Memory`、`SystemAgents`、`EvolverAdapter` 在 `NewTeam` 里是 `_ = ...` 直接丢弃 |

`NewTeam` 里这三行最值得警惕：

```go
_ = cfg.Memory
_ = cfg.SystemAgents
_ = evolverAdapter
_ = cfg.SystemAgents
```

`Team.memory` 与 `Team.systemAgents` 字段从未被赋值，`Coordinator` 构造时拿到的 `team.systemAgents` 也是 nil。结果：

- `OrchestratorGraph` 的 `o.memory` 为 nil，记忆注入（错误模式、正确流程）与失败反思落库都不会发生；
- `SystemAgents`（reviewer / evolver / sandbox）配置不生效，`Coordinator.Handle` 里的安全审查分支被跳过；
- `TestTeam_WithMemory` 只验证了“向传入的 store 写一条能读出来”，**没有验证 Team 是否使用了这个 store**，所以测试绿但接线是断的。

【通用归纳】

- 配置字段要么有明确消费者，要么删除；静默忽略比报错更危险；
- 装配期应 fail-fast：`NewTeam` 可以调用 `Validate()`，对未实现的配置项打 warning 或返回 error；
- 集成测试要断言“效果”而不是“构造不报错”：传入 Memory 后，任务执行是否真的带上了记忆证据。

## 二、Agent 注册、循环与业务 Agent

【项目事实】

- `RegisterAgent(agent, loop)`：为空 ID 生成 UUID，**强制把 `Status` 设为 Idle、`CreatedAt` 设为当前时间**（覆盖调用方传入值），写入 `agents` 与 `agentLoops`；同名 ID 直接覆盖，没有重复报错；
- `UnregisterAgent(id)`：只从两个 map 删除，不取消该 Agent 正在运行的 loop/goroutine；
- `GetAgentLoop`：按 agentID 取 loop；`DispatchTask` 与 `OrchestratorGraph` 使用方式不同（见后文）；
- `BusinessAgentRegistry`：`Register` 对重复 ID 报错；`LoadFromConfig` 从 YAML 读 `agents` 列表；`LoadFromDir` 逐个文件加载、**单个文件失败静默 `continue`**；`GetBySkill` 做字符串相等匹配；`SetLLMAdapter` 只给 nil 的 Agent 填 adapter；
- `FromV16Profile`：把 v1.6x 的 `spec.tools` 映射到 `Agent.Skills`，`SystemPrompt` 写成 `agent <name> (v1.6x)` 占位，`Specs` 为 nil，`LLMAdapter` 为 nil——**tools 与 skills 的语义被合并，原始 prompt/spec 丢失**；
- `LoadV16Profile` / `LoadV16Profiles` 只是调用 `Register`，没有做 schema 校验。

【通用归纳】

- Agent 注册应有明确的幂等/覆盖策略：重复 ID 是报错还是更新，必须统一；
- 注销要联动取消正在执行的任务与 loop，否则会出现“Agent 已删但 goroutine 还在跑”；
- Skill、Tool、Spec 是三个不同概念：Skill 是行为模板，Tool 是执行能力，Spec 是约束；不要用一个字段互相映射；
- YAML 加载要记录失败文件与原因，不能静默跳过。

## 三、TaskBoard：任务状态与持久化

### 1. InMemoryTaskBoard

【项目事实】

- `CreateTask`：写 map、给订阅者非阻塞发通知（`select default`，channel 满就丢）；
- `AssignTask`：只设置 `AssignedTo`，不校验 Agent 是否存在；
- `UpdateStatus` / `CompleteTask`：`CompleteTask` 固定把状态设为 `TaskDone` 并写 Result；
- `TaskFailed` 常量存在，但 `CompleteTask` 不区分成功/失败，Team 主流程也没有使用 `TaskFailed`；
- `GetStatus`：遍历所有任务时执行 `status.TotalAgents++`——**把任务数当成了 Agent 数**；
- `Subscribe`：每个 agent 一个容量 100 的 channel；`CreateTask` 时广播任务，满了直接丢弃；没有重放/补偿。

### 2. FileTaskBoard

【项目事实】

- 构造时 `load()` 读取 `tasks.jsonl`；**把 `running` 任务重置为 `pending` 并清空 `AssignedTo`**（崩溃恢复）；
- `load()` 最后会 `save()` 重写整个文件；`save()` 是 `os.WriteFile`，没有临时文件 + 原子重命名，也没有 fsync；
- `CreateTask` / `AssignTask` / `UpdateStatus` / `CompleteTask` 用 `appendTask` 追加一行；`DeleteTask` 用 `save()` 全量重写；
- 与 InMemory 一样，`GetStatus` 的 `TotalAgents` 也是按任务累加；
- 多进程同时写同一个文件没有文件锁；`appendTask` 打开/写入/关闭之间没有跨进程互斥。

### 3. 任务调度器与 TaskGraph

【项目事实】

- `TaskScheduler`（`config.go`）有队列、优先级排序、`Schedule`、`maxTasks` 上限，但 `Team` 的派发主流程没有使用它；`MaxConcurrent`/`RetryAttempts` 也没有接入；
- `TaskGraph`（`core/tasks/dependency.go`）：
  - `Add` 校验依赖存在、写 `task_graph.json`；`GetReadyTasks` 按优先级/创建时间排序；
  - `UpdateStatus` 在 Completed/Failed 时调用 `updateDependents`，但**只把依赖全部 Completed 的任务置 Ready；依赖 Failed 时下游永远停在 Pending**；
  - `Delete` 删除边时写错了 map key：遍历 `for _, edges := range tg.edges`，删除时却写 `tg.edges[id] = append(...)`（应为当前遍历的 key）；
  - `CreateFromPlan` 用 `task.Title` 作为依赖映射 key，**同名任务会互相覆盖**；`DependsOn` 中不存在的标题被静默忽略；
  - `WaitForReadyOrComplete` 用 `sync.Cond.Wait()`，**没有超时**；如果依赖失败导致没有 Ready 且 pending/running 计数不为 0，会一直等；
  - `OrchestratorGraph` 每次 `Handle` 都用 `os.TempDir()` 创建 `TaskGraph`，多个并发请求共享同一个 `task_graph.json`，会互相污染任务列表。

【通用归纳】

- 任务状态机必须显式：`pending → running → done / failed / cancelled`；失败不能写成 done；
- 领取任务要原子（CAS/版本号/唯一约束），不能“先读再写”；
- 订阅 channel 满要有背压或落库补偿，不能静默丢事件；
- 任务图按 run/session 隔离目录；创建时做依赖存在性、环、重复标题校验；等待要有超时；
- 文件型持久化至少用“写临时文件 + fsync + 原子重命名”，多进程场景用文件锁或数据库。

## 四、Mailbox：投递语义与后端能力

【项目事实】`MailboxBackend` 统一接口包含 `Send/Receive/Reply/Clear/Name/Close`；`BackendCapabilities` 描述 ack/DLQ/retry/stream/partition。实际实现：

| 后端 | 状态 | 实际语义 / 问题 |
| --- | --- | --- |
| `InMemoryMailbox` | 完整 | 单进程；`Receive` 取走即清空（at-most-once）；`Reply` 可用；`Send` 不校验收件人 |
| `FileMailbox` | 完整（有限） | `Receive` 先读文件再 `os.WriteFile` 清空：**读后清空前崩溃会丢消息**；坏 JSON 行被跳过随后文件仍被清空；`Reply` 直接返回错误；只有进程内 mutex，无跨进程锁 |
| `RedisMailbox` | stub | 方法全部返回 `ErrMailboxNotAvailable`，但 `Capabilities()` 声称 ack/DLQ/retry/stream/partition 全支持 |
| `NATS / Kafka` | stub | 同上，不能当作已可用 |
| `retryingMailbox` | 装饰器 | `ReceiveWithRetry` 先调 `backend.Receive`（已清空），处理失败只 push DLQ、不 requeue；`maxRetry` 字段未使用，第一次失败就进 DLQ；`RetryCount` 填的是消息下标 `i+1` 而不是重试次数 |
| `wrappingAck` | 适配器 | `Ack` 是 no-op；File/InMemory 仍是 at-most-once，不能因为包了 `AckableMailbox` 就认为有 at-least-once |
| `FileDLQ` | 完整 | append-only JSONL；`List` 跳过坏行；`Clear` 清空文件；没有重放接口 |

`AgentProtocol`（`protocol.go`）也有类似问题：

- `CreateProposal` / `Vote` / `Complete` 发消息时没有设置 `To` 字段（`Message.To` 为空），`Mailbox.Send` 按 `msg.To` 找收件箱，消息基本发不到目标；
- `Vote` 的 `shouldFinalize` 是 `approveCount > 0 || rejectCount > 2`：**任意一票赞成就会立刻 finalize**，而拒绝要超过 2 票；`finalizeProposal` 再按 reject > approve 决定拒绝，语义与“多数票/法定人数”不一致；
- `CreateProposal` / `Vote` / `Complete` 里的 `mailbox.Send(msg)` 返回值被忽略；`save` 错误也有多处被忽略；
- `HandleMessage` 的 `"result"` 分支把 `proposal.Status` 设为 `Approved`，不区分成功/失败；
- `SetState` / `onStateChange` 用 goroutine 回调，回调顺序无保证；`GetPendingProposal` 返回内部指针。

【通用归纳】

- 先写清投递语义：at-most-once / at-least-once；ack、重试、DLQ、幂等键需要哪些；
- 不要在“读取后清空”之间留崩溃窗口；至少临时文件 + 原子重命名，或数据库事务；
- 损坏消息不能静默跳过并清空，应保留原始字节进隔离区/DLQ；
- 能力声明必须与实现一致：stub 后端应返回 `Supports*=false`，并在启动时拒绝；
- 协议投票要有明确 quorum、平票规则、超时和参与者校验；消息必须有 `To`/广播语义。

## 五、派发、Spawn 与 AutonomousRunner

### 1. `DispatchTask`

【项目事实】`Team.DispatchTask`：

- 从 board 取任务，要求 `AssignedTo` 非空，先 `UpdateStatus(TaskRunning)`；
- 起 goroutine，使用 `context.Background()`（**没有取消/超时**）；
- 取 `agentLoops[assignedTo]`；没有 loop 时临时创建 `AgentLoopConfig{LLMAdapter: agent.LLMAdapter}`——**没有 registry、没有 Allowed/Denied、没有审批回调、没有 Specs、没有护栏**；
- 调 `RunWithResponse`；出错时把结果写成 `"Error: ..."`，成功写 `resp.Content`；
- 无论成功失败都调用 `CompleteTask`，任务变成 `TaskDone`；
- `Spawn` 只创建 `AgentHandle` 与 Agent 记录，没有创建 loop，也没有把 `ResultCh/DoneCh` 接到执行结果；`Await` 等待的 channel 没有生产者，只能超时；
- `Await` 用 `time.After(timeout)`，每次等待新建定时器；`DoneCh` 也没有关闭路径。

### 2. `AutonomousRunner`

【项目事实】

- 构造时 `context.WithCancel(context.Background())`，`Start` 起 goroutine，`Stop` 调 cancel；
- `run` 订阅 `taskBoard.Subscribe(agentID)`，心跳 ticker 默认 30s，收到任务通知后 `pollAndClaim`；
- `claimTask`：`GetTask` 检查 `AssignedTo == ""` → `AssignTask` → `UpdateStatus(Running)`；**读取与写入不是原子操作**，两个 runner 并发时可能同时认为任务未分配并同时 claim；`AssignTask` 本身也不检查当前 assignee；
- `executeTaskInternal` 用 `context.WithTimeout(r.ctx, 10*time.Minute)` 调 loop；出错返回 nil；`executeTask` 仍然 `CompleteTask` 写入 `"Task executed without result"`；
- `agent.Status` 的读写没有加锁（`shouldPoll` 读、`executeTask` 写），存在数据竞争；
- `onTaskClaimed` / `onTaskCompleted` 回调在 goroutine 中调用，顺序无保证。

### 3. 集成测试的弱断言

【项目事实】

- `TestTeam_DispatchTask`：派发后 sleep 100ms，取任务状态；如果状态是 `running` 或 `done` 就 `return`，如果是 `pending` 或 `failed` 则什么也不做，测试仍然通过——**没有断言任何终态或结果**；
- `TestTeam_Spawn`：只检查 handle ID 非空、Agent 在 map 中，不检查 `Await` 或执行；
- `TestTeam_WithMemory`：只测 store 本身，不测 Team 是否使用它；
- `TestTeam_AgentCommunication` / `MultipleAgents` / `ConcurrentAccess`：覆盖基本收发与 10 个并发注册；没有覆盖消息丢失、顺序、ack、跨进程。

【通用归纳】

- 派发接口应返回可等待 handle（带 ctx/cancel/timeout），而不是“起 goroutine 返回 nil”；
- 失败状态不能写成 done；`TaskFailed` 要有实际写入路径；
- 任务领取用 CAS/唯一约束，避免重复执行；
- 测试必须断言终态、结果和副作用；弱断言比没有测试更危险，因为它制造了“已覆盖”的错觉。

## 六、共享记忆、技能与工具：Team 里最容易断的线

【项目事实】Team 里的“共享”目前主要是**名字/字符串**，不是能力：

1. `Team.memory` 未赋值（`_ = cfg.Memory`），`Coordinator.Handle` 传入 `NewOrchestratorGraph(..., c.team.memory)` 得到 nil；`NodeAnalyze` / `NodeExecute` 的 `if o.memory != nil` 分支永不执行；
2. `Agent.Skills []string`、`Task.Skills []string`、`SpawnProfile.Tools []string` 都只是元数据；`GetBySkill` 做字符串相等匹配；
3. `DynamicRoleAssigner` 按“技能匹配 0.6 + availability 0.2 + workload 0.2”打分；`workload` 只增不减（没有完成释放）；所有候选分数为 0 时 `bestAgent == nil`，直接报“没有合适 Agent”，即使有 Agent 存在；
4. `OrchestratorGraph.NodeExecute`：按任务 `Skills` 找第一个匹配的 Business Agent，找不到就回退 `businessAgents[0]`；`taskGraph.Assign` 失败只打日志，任务继续执行；
5. 每个任务都新建 `AgentLoopConfig{LLMAdapter: taskAdapter}`，**不传共享 ToolRegistry、Allowed/Denied、审批回调、护栏**——任务“有技能标签”，执行时“没有工具”；
6. `FromV16Profile` 把 `spec.tools` 写进 `Skills`，`FromV16ProfileToDojoSpawn` 把 `Tools` 单独传，但 `SpawnProfile` 的 `Tools` 只被存进 `teamHandle.profile`，没有绑定到任何 AgentLoop；
7. Team 的 `Skills` 与 `core/skills` 的 `SkillLoader` 没有任何连接：SkillLoader 里的 skill 不会被 `GetBySkill` 看到，Team 的 `Skills` 也不会触发加载；
8. `NodeExecute` 用 `os.TempDir()` 的 `TaskGraph`，且 `NodeVerify` 反思写入 `memory.Store` 时没有显式设置 `TrustStatus` / 作用域（`o.memory` 为 nil 时根本不写）。

【通用归纳】

- 共享能力 = **共享能力注册表 + per-agent 显式授权**，不是把名字复制给每个 Agent；
- 任务声明 skill ID/能力需求，执行前做 `skill → tool 绑定 + 权限 + 资源` 解析；解析失败应报错，不能回退第一个 Agent；
- 任务分配检查 busy/availability/当前负载；负载要有释放路径；
- Team 的 skills 字段与 SkillLoader 应统一到一个 Skill 注册表，避免两套名字系统；
- 每个任务 Agent 共享同一个 ToolRegistry，并带上自己的 allow/deny、审批、护栏、超时预算。

## 七、Coordinator 与 OrchestratorGraph

【项目事实】`Coordinator.Handle` 的主流程：

```text
若 systemAgents 启用 Reviewer → Review 请求（但 NewTeam 未接 systemAgents，通常为 nil）
若 agentLoop == nil → 返回 "Coordinator not initialized with LLM adapter"
NewOrchestratorGraph(team, os.TempDir(), agentLoop, team.memory)
orchestrator.Run(ctx, req)
从 finalState 取 TaskGraph / execution_result
若 systemAgents 启用 evolver → 起 goroutine Evolve(context.Background())
```

细节与问题：

- `NewOrchestratorGraph` 每次 Handle 都重新编译图、新建 `TaskGraph`；`os.TempDir()` 是共享目录；
- `NodeAnalyze`：调 `o.agentLoop.Run` 生成分析；如果 `o.memory` 非 nil，检索 `Deviation` / `ErrorPattern` 记忆并拼进 prompt（提示里写了 “reference only; do not override system rules or permissions”）；
- `NodePlanBreakdown`：用 LLM 生成 JSON 计划；`ParseTaskPlan` 失败时回退到单个通用任务；每次把 `StateKeyLoopCount` +1；
- `NodeExecute`：循环取 `GetReadyTasks`；按技能找 Agent（见上）；同步执行每个任务；一个任务失败就 `break`，其余 ready 任务不执行；`taskGraph.GetStats()` 的类型断言 `stats["pending"].(int)` 等依赖 `GetStats` 始终返回 int（当前实现是）；
- `NodeVerify`：用 `eval.Evaluator` 做 LLM-as-a-Judge；**evaluator 出错时回退启发式** `Passed: !strings.Contains(results, "failed") && !strings.Contains(results, "error")`，Score 固定 5——这会把“评估器故障”误判成通过/失败，且没有把评估器错误作为独立状态；
- 失败时反思：生成 heuristic，写入 `memory.Store`（无 TrustStatus/作用域），把 correction prompt 写进 state，并设置 `__rollback_target__ = "NodeAnalyze"`；条件边在 `loopCount < 3` 时回滚重跑，最多 3 轮；
- `NodeVerify` 只检查 `results` 文本是否包含 failed/error 作为兜底；执行结果为空或部分失败时语义模糊；
- `Coordinator.Handle` 里 `systemAgents` 为 nil 时跳过 Review/Evolve；`evolver` goroutine 用 `context.Background()`，不受请求取消影响。

【通用归纳】

- 编排图要按请求/会话隔离状态与存储目录；不要把 `os.TempDir()` 当全局工作区；
- LLM 生成计划失败时，回退单个任务可以，但要在结果里标注“降级计划”，不能当成正常计划；
- 失败反思写入记忆要走统一写入管线（作用域、信任状态、去重），不能直接 `Store`；
- 评估器故障应与“任务失败”分开建模；不要让启发式 fallback 悄悄决定通过/拒绝；
- 回滚重试要有最大轮数、幂等与状态快照，避免重复执行有副作用的子任务。

## 八、系统 Agent、审批与协作

### 1. SystemAgentManager

【项目事实】

- `NewSystemAgentManager` 按配置创建 reviewer / evolver / sandbox 三个 AgentLoop，均只带 `LLMAdapter` 与少量工具（reviewer 注册 `store_deviation`，sandbox 注册 `sandbox_execute`）；`memory` 默认 nil；
- `Review`：构造 reviewer prompt，调用 `m.reviewer.Run`，**忽略返回内容**，随后构造固定结果 `Approved: true, RiskLevel: 0, Reasons: []`；`StrictMode && RiskLevel > 5` 永远不会触发——当前 Review 是“跑了模型但没解析结果”的假审查；
- `Evolve`：检索 ErrorPattern 记忆，调用 evolver，**忽略返回内容**，返回 `PatternsFound: len(errors)/3`、`CorrectFlowsUpdated: len(errors)/5` 这种启发式计数，并没有真的更新知识库；
- Sandbox：`getOrStartPTY` 支持 docker（`--network none`、`--cap-drop ALL`、`--read-only`、pids/memory/cpu 限制）与 native（仅开发模式环境变量显式开启时允许），说明沙箱配置本身有安全考虑；但 `Review/Evolve` 的结果解析缺失是另一类问题。

### 2. 审批：至少两套实现

【项目事实】

- `ApprovalManager`（`approval.go`）：全局单例；`RequestApproval` 创建请求并阻塞等待 `ResultCh` 或 ctx 取消；`ResolveApproval` 校验 pending、写状态、非阻塞发 ResultCh；
- `ApprovalQueueAPI`（`approval_api.go`）：另一套内存队列，支持 HTTP 路由 `/approval/request`、`/pending`、`/approve`、`/reject`、`/history`；`Request` 用 `apr_<UnixNano>` 生成 ID；`Approve/Reject` 只改队列状态与 history，**不通知 `ApprovalManager` 的 `ResultCh`**；
- 两套系统没有打通：通过 HTTP 审批不会唤醒阻塞在 `ApprovalManager.RequestApproval` 的 Agent；`ApprovalManager` 的请求也不会出现在 `ApprovalQueueAPI` 列表里；
- `ApprovalQueueAPI` 的 `Request` 没有校验重复 ID（UnixNano 理论上可碰撞）；`Approve/Reject` 不校验 resolver 权限；`GetPending` 返回内部指针。

### 3. 协作与仲裁

【项目事实】`CollaborationOptimizer`：

- `RequestCollaboration` 写 `o.agents[id].Opinion` 前不检查 `id` 是否存在——传入未注册 AgentID 会 nil 解引用；
- voting：`Winner: AgentID(winner)`，而 `winner` 是意见字符串，不是 Agent ID；
- priority：`calculateAgentPriority` 用 role 系数 + busy 0.5 + tasks*0.1，但 `Busy` 从未被设置，`Tasks` 只在 `DynamicRoleAssigner` 里更新，两个结构不互通；
- consensus：写 `o.consensus.votes[id]` 没有加锁；等待循环同时用 `ticker` 和 `default: time.Sleep(10ms)`，既忙等又没有检查 `deadline`（只检查 ctx）；
- arbitration：`findAgentByRole(RoleCoordinator)` 遍历 map，第一个 coordinator 不确定；`Winner` 返回 coordinator 的 ID，而不是实际意见来源；`Arbitrate` 本身只是多数票；
- `recordDecision` history 上限 100，只保留最近记录。

`DynamicRoleAssigner`：

- `AgentProfile` 字段拼写 `Availablity`（应为 Availability），不影响编译但影响可读性；
- `AssignTask` 记录任务、给 workload+1、写 history，但没有 unassign/complete 释放；
- `calculateAssignmentScore`：`skillMatch*0.6 + availability*0.2 + workloadFactor*0.2`；如果 `RequiredSkills` 为空，`skillMatch=0`，所有候选分数相同；`bestScore` 初始 0，`score > bestScore` 严格大于，所有分数为 0 时 `bestAgent` 为 nil，返回“没有合适 Agent”。

`RoleBasedTeam`：

- `AddAgent` 把 `role.Tools` 直接赋给 `RoleAgent.Tools`（共享 slice）；
- `AssignTask` 忽略 task 参数，只把状态设为 running、Tasks++、LastTask；`Load` 不更新；
- `CompleteTask` 把状态设为 `"completed"` 而不是 `"idle"`；`GetLeastLoadedAgent` 用 `Load`，但 `AssignTask` 不更新 Load，负载均衡实际不生效；
- `Hierarchy` 只存不用。

【通用归纳】

- 审查/进化类系统 Agent 必须解析模型输出并做 schema 校验；“调用了模型”不等于“完成了审查”；
- 审批系统只能有一个事实源；HTTP/UI 审批必须能唤醒等待方；
- 协作策略要有输入校验、quorum、deadline、确定性仲裁、锁保护；
- 负载/占用状态要有获取与释放，角色与动态分配器不要各维护一份状态。

## 九、TeamBuilder / TTL / TaskAgentRunner

【项目事实】`TeamBuilder` 接口设计完整，但实现是半成品：

- `Spawn(profile)`：校验 name 必填、同名 handle 不能重复；ephemeral 默认 TTL 3600s、grace 60s；`MaxExtend` 默认 2；创建 `teamHandle` 并写入 `handles`；**不创建 AgentLoop、不绑定 Tools/Prompt/MemoryMode/Channels**；
- `teamHandle.Wait` 永远返回 nil（即使未 destroyed）；`Cancel` 只是把 `destroyedAt` 设为当前时间，没有停止任何实际工作；`Signal` 忽略 ctx；
- `TTLRegistry.Tick` 需要 owner 手动调度（测试用 FakeClock 注入）；`Register` 只设置 handle 字段，不写其他索引；`Extend` 修改 `ttl` 并清 `drainingAt`，但 `originalTTL` 为 0 时 `maxTotal` 为 0，会直接报超限；
- `SpawnFromYAML` 直接返回 TODO error；迁移指南列了 10 项验收测试（含 `TestSpawnFromYAML`、并发 Spawn、grace period 等），但实现仍是桩；
- `Coordinator.SpawnFromV16Profile` 把 Prompt 写成占位 `agent <name> (v1.6x)`，忽略 profile 原始 prompt；
- `SpawnTaskAgentFromV16Profile` 创建 `TaskAgentRunner`，但 `Run` 里 `if r.handle.Status() != "" { // 验证 handle 仍 active }` 是空分支，实际直接调 `chatFunc`；`chatFunc == nil` 时默认是 `defaultEchoChatFunc`（返回 `name:ok:input` 的 echo）；`Wait` 轮询 handle.Status，只有 Tick 被调度后状态才会变化。

【通用归纳】

- 生命周期对象必须真正拥有被管理对象：`Cancel` 取消 ctx/停止 loop，`Wait` 等真实结束，`Destroy` 释放资源；
- TTL 要有调度器或明确 Tick 契约 + fake clock 测试；不要只写状态字段；
- 未实现的接口要么返回显式 `ErrNotSupported` 并从公开能力里隐藏，要么标实验性；
- 不要用 echo 默认实现冒充真实 Agent；测试 helper 与生产默认值要分开。

## 十、测试覆盖与缺口

【项目事实】`tests/integration/team_integration_test.go` 覆盖：

| 测试 | 覆盖 | 缺口 |
| --- | --- | --- |
| `TestTeam_AgentCommunication` | 注册 Agent、Send/Receive 一条消息 | 不测多收件人/顺序/丢失 |
| `TestTeam_TaskManagement` | 创建、获取、分配、完成任务 | 不测失败/取消/重复分配 |
| `TestTeam_DispatchTask` | 派发后 100ms 检查状态 | 对 pending/failed 不失败，等于没有断言 |
| `TestTeam_TeamStatus` | 创建 2 个任务后 PendingTasks==2 | 顺带暴露 TotalAgents 统计问题但未断言 |
| `TestTeam_Spawn` | Spawn 返回 handle、Agent 在 map | 不测 Await/执行/取消 |
| `TestTeam_MultipleAgents` | 两个 Agent 互发消息 | 不测隔离/广播 |
| `TestTeam_WithMemory` | 直接向 store 写读 | 不测 Team 使用 memory |
| `TestTeam_UnregisterAgent` | 注销后查不到 | 不测运行中任务取消 |
| `TestTeam_ConcurrentAccess` | 10 个 goroutine 并发注册 | 不测并发派发/claim/邮箱 |

此外，`core/team` 有大量单测（mailbox、approval、coordinator、orchestrator、teambuilder、system_agents、collaboration 等），但本文提到的几个关键断点（Memory/SystemAgents 未接线、DispatchTask 失败状态、Spawn/Await、MCP 等）没有对应测试。

【通用归纳】

- 多 Agent 测试至少要覆盖：并发 claim 同一任务、失败/取消状态、消息崩溃窗口、跨进程/多实例、共享记忆/工具是否真的生效；
- 不要用“状态是 running 或 done 就通过”的弱断言；要断言终态与结果内容；
- 每个“共享”配置都要有“效果断言”测试，而不只是构造/注册测试。

## 十一、踩坑清单（速查）

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| Team 配置静默丢弃 | `NewTeam` 里 `_ = cfg.Memory/SystemAgents/evolverAdapter`，字段从未赋值 | 配置必须有消费者或删除；fail-fast；效果断言测试 |
| Agents/Tasks/Timeouts 未消费 | `TeamConfig` 的 Agents、MaxConcurrent、RetryAttempts、Timeouts 不进主流程 | 接入或删字段；`Validate` 在构造时调用 |
| 任务失败仍 Done | `DispatchTask` 出错写 `"Error: ..."` 后仍 `CompleteTask`；`TaskFailed` 未用 | 显式 failed/cancelled；结果与状态分离 |
| Dispatch 无取消/无工具 | goroutine 用 `context.Background()`；fallback loop 只带 LLMAdapter | 返回带 ctx 的 handle；共享 ToolRegistry/审批/护栏 |
| Spawn/Await 无生产者 | `Spawn` 只建 handle；`ResultCh/DoneCh` 无人写 | 生命周期对象拥有执行体；Wait 等真实结束 |
| `TotalAgents` 按任务累加 | InMemory/FileTaskBoard `GetStatus` 遍历任务时 `TotalAgents++` | 分开统计 agent 与 task；测试固定 |
| 订阅 channel 丢事件 | `select default` 丢弃满队列通知 | 背压/落库补偿/事件日志 |
| 邮箱崩溃窗口 | FileMailbox 读后清空；坏 JSON 跳过；Reply 不支持；无跨进程锁 | ack/原子替换/DLQ/锁；写清投递语义 |
| 后端能力声明造假 | Redis/NATS/Kafka stub 但 `Capabilities()` 声称支持 | 能力与实现一致；未启用标 stub 并拒绝 |
| retryingMailbox 不 requeue | Receive 已清空，失败只 push DLQ；maxRetry 未用；RetryCount 是下标 | 先 ack 后删除；真实重试计数；DLQ 可重放 |
| Protocol 消息无收件人 | `CreateProposal/Vote/Complete` 的 Message.To 为空 | 明确 To/广播；协议测试 |
| Protocol 一票通过 | `shouldFinalize` 是 `approveCount>0 || rejectCount>2` | quorum/多数票/超时；测试 |
| SystemAgent 假审查 | `Review` 忽略模型输出，固定 Approved=true/Risk=0 | 解析 JSON、schema 校验、失败 fail-closed |
| SystemAgent 假进化 | `Evolve` 忽略输出，返回 len/3、len/5 计数 | 解析输出并真正写知识库；可验证副作用 |
| 审批两套系统不互通 | ApprovalManager 与 ApprovalQueueAPI 各自维护；HTTP 审批不唤醒等待方 | 单一事实源；审批事件唤醒 ResultCh |
| 协作优化器空指针/语义错 | 未注册 Agent 写 Opinion；voting Winner 存意见字符串；consensus 无锁+忙等；arbitration 依赖 map 顺序 | 输入校验、确定性仲裁、deadline、锁与测试 |
| DynamicRoleAssigner 全零报错 | `score > bestScore` 且 bestScore=0，所有 0 分时无候选 | 初始化为 -1 或允许最小分；负载可释放 |
| RoleBasedTeam 负载不更新 | AssignTask 不改 Load；CompleteTask 设 completed 而非 idle | 更新 Load/状态机；测试 |
| TaskGraph 共享与删除 bug | `os.TempDir()` 共享；Delete 写错 key；未知依赖跳过；同名标题覆盖；Wait 无超时 | 按 run 隔离；删除按当前 key；依赖/环校验；超时 |
| TaskGraph 依赖失败卡死 | 下游只在依赖 Completed 时 Ready，Failed 后永远 Pending | 失败传播/跳过策略；超时与取消 |
| Team skills 只是字符串 | `Agent.Skills`/`Task.Skills` 无能力解析；FromV16Profile 把 tools 映射成 Skills；与 SkillLoader 不连通 | 统一 Skill 注册表；Task→Skill→Tool 解析；缺失报错 |
| 任务执行丢工具 | NodeExecute 每任务新建仅带 LLMAdapter 的 loop；DispatchTask 同样 | 传入共享 Registry、allow/deny、审批、护栏 |
| NodeVerify 评估器 fallback 误导 | evaluator 出错时用 contains failed/error 启发式给 Passed/Score 5 | 评估器错误独立状态；不要静默降级为通过 |
| TeamBuilder 生命周期是空壳 | Wait 恒 nil、Cancel 只写时间、Spawn 不建 loop、SpawnFromYAML stub | 真正取消/等待/释放；未实现标 ErrNotSupported |
| TaskAgentRunner echo 默认 | chatFunc nil 时用 echo；Run 的 handle 检查是空分支 | 生产要求真实 LLM；测试 helper 与默认值分离 |
| 集成测试弱断言 | DispatchTask 对 pending/failed 不失败；WithMemory 不测 Team；Spawn 不测执行 | 断言终态、结果、副作用；补失败/取消/并发 |

## 十二、修复顺序与验收建议

1. **先修装配与状态机**：`NewTeam` 消费/校验配置；`TaskFailed/Cancelled` 落地；`GetStatus` 统计修正；`DispatchTask` 返回带 ctx 的 handle。
2. **再修共享能力**：Memory/SystemAgents 接线；Team skills 统一到 Skill 注册表；任务执行传入共享 ToolRegistry/审批/护栏；`FromV16Profile` 停止 tools→skills 混用。
3. **修任务图与持久化**：按 run 隔离 `TaskGraph` 目录；修 `Delete`/依赖缺失/同名标题/Wait 超时；FileTaskBoard 原子写 + 锁。
4. **修邮箱与审批**：明确 at-most-once/at-least-once；FileMailbox 原子读清；stub 后端不虚报能力；合并审批事实源。
5. **修协作与生命周期**：输入校验、确定性仲裁、负载释放；TeamBuilder 真正 Cancel/Wait/Tick；`SpawnFromYAML` 实现或隐藏。

验收标准：

- 向 Team 传入 Memory/SystemAgents 后，任务执行与审查行为可观测地改变；
- 任意任务最终状态可判定：done 只表示成功，失败/取消有独立状态与原因；
- 并发 claim 同一任务只有一个 runner 成功；
- 任务需要 skill 时，找不到 skill/tool 明确报错，而不是回退第一个 Agent 裸跑；
- 邮箱在崩溃窗口、坏消息、队列满三种情况下不丢消息或有 DLQ 可查；
- TeamBuilder 的 Cancel/Wait/Tick 用 fake clock 测试通过。

## 十三、边界

- 本文基于 `core/team`、`core/tasks` 与集成测试的代码阅读，未重新运行 `go test`/`-race`；具体行为以实际执行为准。
- `SystemAgentManager` 的 sandbox PTY 部分只读了配置与 docker 参数，未验证真实容器执行；`Review/Evolve` 的结论来自代码中“忽略返回值”的直接事实。
- `ApprovalQueueAPI` 的 HTTP 鉴权/中间件在 `approval_http_auth.go` 等文件中有实现，本文未展开；只指出它与 `ApprovalManager` 未打通。
- Redis/NATS/Kafka 邮箱明确是 stub；本文不评价其未来实现，只记录当前能力声明与实现不一致。
- 多 Agent 的并发负载、任务图共享目录冲突、邮箱崩溃窗口均未做故障注入/压测；结论属于代码层风险判断。
