# Agent Loop 复盘与踩坑：循环边界、工具目录、并发执行与审批链

> 日期：2026-12-25 ｜ 标签：Agent、Agent Loop、工具调用、循环检测、超时、审批、护栏、并发、复盘

## 问题

Agent Loop 是 Agent 系统的执行内核：一次任务要经历“组 prompt → 选工具 → 调模型 → 执行工具 → 回填结果 → 再决策”，直到给出最终回答或触达边界。Demo 里只要模型能返回一次 `tool_calls`、工具能执行，就算“跑通”；真实使用时会暴露另一类问题：

- 配置字段很多，但真正生效的只有一部分；超时、最大深度、上下文长度各自有“看起来存在”的假象；
- 工具来源至少四种（adapter 自带、本地 handler、ToolRegistry、MCP/插件），合并顺序一错，模型要么看不到工具，要么绕过白名单；
- 同一轮多个工具调用并发执行，有副作用的工具没有串行/幂等保证；
- 审批、护栏、循环检测、Observer、Hooks 分散在多处，`Run` 与 `RunWithResponse` 两条路径行为不一致；
- 外围能力（Middleware、Checkpointer、Reflection、Graph/MCTS）都在仓库里，但未必接进主循环。

本文按 `core/agent` 的实现逐层拆解，明确区分 **【项目事实】**（源码/测试可直接核对）与 **【通用归纳】**。本次只做代码阅读与测试文件核对，未重新运行全量测试或压测。

系列总览见 [Agent 开发复盘与踩坑](Agent开发复盘与踩坑.md)；相关：[LLM 接入与 Agent 工具调用实践](../../ai/LLM接入与Agent工具调用实践.md)、[端侧 AI 基座复盘](端侧AI基座复盘.md)。

## 一、配置面：字段多，消费者少

【项目事实】`AgentLoopConfig` 暴露了以下字段：

| 字段 | 设计意图 | 代码中的实际消费 |
| --- | --- | --- |
| `MaxIterations` | 最大循环次数，默认 50 | `runInternal` / `runWithResponseInternal` 的 `for iteration < maxIterations` |
| `MaxDepth` | 最大深度，默认 3 | 只在 MCTS 的 `MaxDepthReached` 边界里使用；ReAct 主循环没有深度概念 |
| `Timeout` | 单次运行超时，默认 5 分钟 | 存进 `a.timeout` 后**在本文件内没有消费方**；实际生效的是 `RunTimeout` + `TimeoutEnabled` |
| `RunTimeout` / `TimeoutEnabled` | 显式开启的运行超时 | `applyRunTimeout` 仅在 `TimeoutEnabled && RunTimeout > 0` 时创建 `context.WithTimeout` |
| `MaxLength` / `TruncateAfter` | 上下文长度/截断策略 | `MaxLength` 被当作 `ContextCompactorConfig.MaxTokens` 传入（注释写明“simplified usage of maxlength as tokens”）；`TruncateAfter` 未见消费 |
| `AllowedTools` / `DeniedTools` | 工具白名单/黑名单 | `isToolAllowed` 在 `prepareTools` 与 `executeTools` 中使用 |
| `RequiresApproval` | 需要人工审批的工具 | `isToolRequiresApproval` + `approvalCallback` |
| `Registry` / `ToolRetriever` | 共享工具目录 / 动态检索 | `prepareTools` 与 `executeTools` |
| `Specs` | 规则/权限评估 | `getSpecAction` + `EvaluateRules` |
| `LoopDetector` | 重复调用检测 | 记录/触发/Reset（有覆盖缺口，见下） |
| `Plugins` / `PluginRegistry` | 插件挂载 | 构造时注册到 `PluginRegistry`；Run 开始/结束的 Mount/Unmount 注释与实现需核对（当前构造路径只注册，未在 `Run` 中看到 Mount/Unmount 调用） |
| `Observer` / `SpanSink` / `EventQuery` | 观测 | `Observer` 两条 Run 路径不一致；`SpanSink` 覆盖 run/iteration/timeout/loop；`EventQuery` 透传但主循环未见写入点 |
| `MemoryStack` / `AgenticRetriever` | 记忆与证据注入 | `injectMemoryStack` / `injectAgenticEvidence`，都拼到 system message |
| `Redactor` | 输入脱敏 | `Run` / `RunWithResponse` 入口对 messages 做 `RedactMessages`，只记录数量/类型到 span |

几个直接后果：

1. **超时有两套配置**：只设 `Timeout` 不会触发任何超时；必须设 `RunTimeout` 且 `TimeoutEnabled=true`。新接入方按字段名直觉配置 `Timeout`，会得到“永不超时”的 loop。
2. **`MaxLength` 语义漂移**：字段名像字符长度，实际当 token 预算传给压缩器；`ContextCompactor` 的判断依据与模型真实 tokenizer 不一定一致。
3. **`MaxDepth` 在 ReAct 中不生效**：ReAct 没有子 Agent 递归，`MaxDepthReached` 只会在 MCTS 分支出现。
4. **`runIDForEvents` 只在 `NewAgentLoop` 生成一次**：注释写“每个 Run 调用生成一个”，实际同一 loop 的所有 Run 共用同一个 runID；并发 Run 的事件无法按 run 区分。

【通用归纳】

- 配置字段必须有明确消费者；否则删除或改名，避免“看起来设置了”的假象；
- 超时只保留一个事实源（或明确 `Timeout` 与 `RunTimeout` 的优先级并在构造时归一化）；
- 长度/ token 预算要标明单位；字符数与 token 数不能混用；
- runID 应按 Run 生成并透传到 LLM/工具/审计事件。

## 二、两条 Run 路径的漂移

【项目事实】`AgentLoop` 有两条入口：`Run` 返回 `*llm.LLMResponse`，`RunWithResponse` 返回 `*AgentResponse`。两者都做 timeout、loopDetector.Reset、beforeRun、runSpan、redactor、memory 注入、agentic evidence 注入、afterRun；但内部实现是两份近似复制的代码（`runInternal` 与 `runWithResponseInternal`），行为已经出现差异：

| 行为 | `Run` | `RunWithResponse` |
| --- | --- | --- |
| 超时返回 | 返回 error（`agent timeout after ...`） | 返回 `response`，`Status="timeout"`、`StopReason="timeout"`，**error 为 nil** |
| LLM 请求 hooks | 触发 `llm.request_start` / `llm.request_end` | **未触发** |
| Observer `OnContent` / `OnError` / `OnFinish` | 未调用（只有 `OnStart` 与工具回调） | 调用 `OnContent` / `OnError` / `OnFinish` |
| 最大迭代 | 返回 error | 返回 `response` + error，`Boundary.MaxIterationsReached=true` |
| 循环检测 | 返回 error | 返回 `response`，`Status="loop_detected"`，error 为 nil |
| token 用量 | 写入 run span（`cumulative_*`） | 写入 run span + `AgentResponse.PromptTokens/CompletionTokens/TotalTokens` |
| `Boundary.Truncated` | 未设置 | 未设置 |
| `Boundary.MaxDepthReached` | 未设置 | 未设置（除 MCTS 分支） |

这带来两个实际风险：

- **调用方只判 `err != nil` 会把超时/循环检测当成功**：`RunWithResponse` 的 timeout/loop_detected 都是“nil error + status 字段”，如果宿主只看 error，就会继续消费一个不完整的结果；
- **观测口径不一致**：同一个 loop，`Run` 看不到 Observer 的完成回调，`RunWithResponse` 看不到 LLM 请求 hooks；按其中一个路径做的监控/审计，换另一个路径就缺数据。

【通用归纳】

- 两条返回形态可以保留，但内部执行应抽成同一个 core，避免复制后漂移；
- 超时、循环检测、最大迭代应统一成结构化 `status/stop_reason`，并明确“是否算 error”；
- hooks/observer 的事件矩阵要有测试固定：每个入口触发哪些事件、payload 是否一致。

## 三、循环与边界：迭代、重复、时间

### 1. 最大迭代

【项目事实】`runInternal` / `runWithResponseInternal` 都是 `for iteration < a.maxIterations`：

- 每次迭代开始触发 `agent.iteration_start`，调用 Observer `OnStart`；
- 压缩器按 `ShouldCompress` 判断是否压缩 messages；
- 调 LLM；若 `StopReason != tool_use` 或没有 `ToolCalls`，直接返回最终响应；
- 否则执行工具、检查循环检测、追加 tool 消息，进入下一轮；
- 超过上限时，`Run` 返回 `max iterations exceeded`，`RunWithResponse` 返回带 `Error` 的 response + error，并触发 `boundary.hit`（`boundary_type=max_iterations`）。

测试覆盖：`TestAgentLoop_MaxIterations` 用固定返回 tool_calls 的 mock 验证 `callCount == MaxIterations`、`MaxIterationsReached=true`、`Iterations=3`。

### 2. LoopDetector：canonical args 与覆盖缺口

【项目事实】`LoopDetector` 的设计是对的：

- 默认 `window=5`、`threshold=3`；
- `CanonicalLoopKey(tool, args)` 对 JSON 参数做 key 排序后再 SHA-256，避免“参数 key 顺序不同”绕过检测；非法 JSON 退化为原文哈希；
- `Record` 在窗口内统计同一个 key 的出现次数，达到阈值后 `triggered=true` 并返回 `Detection`；
- `Reset` nil-safe；测试覆盖“重复调用提前终止”“发出 `agent.loop_detected` span”“无 detector 时不触发”。

但主循环的接线有两个缺口：

1. **只记录成功执行的 handler**：`recordToolCall` 只在 `toolHandlers` 路径执行成功后的末尾调用；走 `registry` 的路径有多个提前 `return`，不会记录；失败的工具调用也不记录（例如每次都报错的工具重复调用不会被判循环）；
2. **共享 detector 的并发问题**：`LoopDetector` 是 `AgentLoop` 的字段，`Run` 开始时会 `Reset()`；同一个 loop 被并发调用时，后启动的 Run 会清空前一个 Run 的检测状态；`loopDetected` 也是实例字段，并发 Run 会互相覆盖。测试里 `TestAgentLoop_TerminatesOnLoopDetection` 是单 Run，覆盖不到这个场景。

【通用归纳】

- 循环检测应记录“每一次工具调用尝试”（成功、失败、审批拒绝都算），否则“反复调用失败工具”是最常见的死循环之一；
- detector 应按 Run 实例化（或按 runID 分桶），不要放在可复用的 AgentLoop 字段上；
- 对并发工具调用，记录顺序应按调用发起顺序或带稳定序号，而不是 goroutine 完成顺序。

### 3. 超时

【项目事实】超时语义有三层：

- `Timeout` 字段：未消费；
- `RunTimeout` + `TimeoutEnabled`：`applyRunTimeout` 用 `context.WithTimeout` 包住整个 Run；
- LLM 调用和工具 handler 都接收该 ctx；但 `executeTools` 自身没有额外 per-tool timeout，handler 是否尊重 ctx 取决于实现；`Dispatcher` 的 `ToolMeta.Timeout` 只在走 Dispatcher 时生效。

测试覆盖：`loop_timeout_test.go` 覆盖“Run 超时返回 error”“RunWithResponse 返回 status=timeout”“发出 agent.timeout span”“TimeoutEnabled=false 不生效”“尊重父 ctx 取消”。这些测试全部使用 `RunTimeout`，没有覆盖 `Timeout` 字段（因为它确实不生效）。

【通用归纳】

- 超时预算要分“整轮 Run 超时”和“单工具超时”，两者都要传到下游 ctx；
- 父 ctx 取消、Run 超时、工具超时应可区分（至少 `status/stop_reason` 或 error 类型不同）；
- 如果模型/工具不尊重 ctx，超时只能停掉等待，停不掉后台 goroutine；需要工具层配合。

## 四、工具目录与选择

### 1. `prepareTools` 的合并顺序

【项目事实】`prepareTools` 的逻辑可以简化为：

```go
tools := a.llmAdapter.GetAvailableTools()
if a.toolRetriever != nil && len(currentMessages) > 0 {
    retrieved, err := a.toolRetriever.Retrieve(ctx, lastMsg, 10)
    if err == nil {
        for _, t := range retrieved {
            if a.isToolAllowed(t.Name) {
                tools = append(tools, t)
            }
        }
        return tools // 提前返回
    }
}
// 回退：追加 toolHandlers + registry（都按 isToolAllowed 过滤）
```

由此产生四个问题：

1. **动态检索成功时，本地 handler 与 registry 工具全部丢失**：只返回 adapter 工具 + 检索结果；
2. **adapter 自带工具没有经过 `isToolAllowed` 过滤**：`GetAvailableTools()` 的结果直接进入 `tools`，可能绕过 AllowedTools/DeniedTools；
3. **没有按名称去重**：adapter 工具与检索结果同名时会重复下发给模型；
4. **回退 schema 失真**：`toolHandlers` 的 schema 固定是 `{"args": string}`，与真实参数结构不一致；模型可能传错参数，触发解析错误或空参数执行。

另外 `ListTools()` 只列 `toolHandlers`，不列 registry 工具；`GetStats()` 的 `registered_tools` 也只统计 handler 数量，和实际可用工具口径不一致。

### 2. `ToolRetriever` 的边界

【项目事实】`EmbeddedToolRetriever`：

- `ToolInfo{Name, Description, Schema, IsCore}`；`IsCore` 的工具始终注入，不参与检索过滤；
- embedder 为空或 query 为空时返回全部工具；embedding 失败时只返回核心工具并静默成功（error 只打日志）；
- 相似度阈值硬编码 `0.4`，topK 由调用方传 10；
- `RegisterTool` 同名覆盖；没有 `Unregister`/更新接口；缓存 key 是 `name + description` 的 SHA-256，描述变更会重新 embedding；
- `Retrieve` 遍历 `embeddings` 而不是 `tools`，所以 embedder 为空时注册的工具没有 embedding，之后即使有 embedder 也不会被检索到。

【通用归纳】

- 工具目录合并顺序应固定为：**adapter 工具 ∪ 本地 handler ∪ ToolRegistry ∪ MCP/插件工具 → allow/deny 过滤 → 按名称去重（定义优先级）**；
- 动态检索只负责给“可选工具”排序，不能丢掉核心/本地工具，也不能绕过白名单；
- 检索失败、空结果、embedding 失败要有指标与明确降级策略（全量或仅核心工具）；
- 工具 schema 必须准确；泛化的 `{"args": string}` 只适合临时兼容。

## 五、工具执行与审批链

### 1. 执行顺序

【项目事实】`executeTools` 对每个 `ToolCall` 启动一个 goroutine，顺序如下：

```text
isToolAllowed
  → specs.EvaluateRules（按工具名映射 action，附带 path/extension 属性）
  → RequiresApproval（缺回调 / 回调报错 / 拒绝都返回 IsError 结果）
  → 查 toolHandlers
      ├─ 存在：handler(ctx, args)
      └─ 不存在：查 registry.Get(name) → tool.Execute(ctx, params)
  → 组装 ToolResult
  → observer.OnToolResult / hooks tool.call_end 或 tool.error
  → （仅 handler 成功路径）recordToolCall → LoopDetector
```

关键事实：

- 任何一步拒绝/报错都返回 `ToolResult{IsError: true}`，不会让整个 loop 直接失败（工具错误会被回填给模型，让模型改策略）；
- `processToolCalls` 会给 `IsError` 的 tool 消息加一段 `*Notice: ... do not repeat the exact same command*`；
- `ToolsUsed` 在 `processToolCalls` 里按“调用了且 allowed”提前统计，**不代表执行成功**；被审批拒绝/执行失败的工具也会出现在 `ToolsUsed`；
- 走 registry 的路径不会调用 `recordToolCall`，LoopDetector 看不到；
- 同一轮多个 tool call 是并发的，副作用顺序不确定；`results` 按原索引回填，回填顺序是稳定的，但执行顺序不是。

### 2. 审批与护栏的三套入口

【项目事实】

| 入口 | 已实现的能力 | 缺口 |
| --- | --- | --- |
| `AgentLoop.executeTools` | allow/deny、specs 规则、RequiresApproval + 回调 | 没有调用 `tools.ToolGuardrails`，也没有调用 `agent.GuardrailChain` / `PromptInjectionDetector` |
| `RunWithTools`（`run_with_tools.go`） | RequireApproval + 回调、ExecuteTool、BeforeToolExecute、AfterToolExecute、结构化错误码 | 是另一条独立链路，不复用 AgentLoop 的审批/tripwire 状态机；`backend == nil` 会走 mock 单步 |
| `Dispatcher`（`core/tools`） | 限流、自适应信号量、熔断、重试、超时、缓存、指标 | 与 AgentLoop 的 allow/deny、审批、护栏不是同一层；非幂等工具在可重试错误下也会重试 |

`core/tools/guardrails.go` 的 `ToolGuardrails` 注释写着“Dispatcher 调用工具前后插入 guardrail 检查”，但当前代码里 `ToolGuardrails` 只在测试与注释中出现，**没有进入 Dispatcher 或 AgentLoop 的主调用路径**；`core/agent/guardrails.go` 的 `InputGuardrail/OutputGuardrail/GuardrailChain/PromptInjectionDetector` 在主循环中也未见调用。这是典型的“组件存在、单测通过、主链路没接”。

【通用归纳】

- 所有入口（AgentLoop、RunWithTools、Team task、C-ABI、MCP/插件）应共用同一个 `ToolExecutor` 包装层：允许 → 审批 → 输入护栏 → 执行 → 输出护栏；
- 工具错误、审批拒绝、策略拒绝、护栏拦截要有可区分的错误码；
- 有副作用的工具默认串行或要求幂等键；并发只用于明确无副作用的只读工具；
- 护栏组件是否接线，要用“生产路径调用 + 事件 + 测试”三件证据验收。

## 六、RunWithTools：另一条独立链路

【项目事实】`RunWithTools` 是 `AgentRunWithTools` 的真实实现，和 `AgentLoop` 并行存在：

- `RunRequest` 包含 `Prompt`、`Tools []ToolSpec`、`MaxSteps`、`Model`、`ExecuteTool`、`RequireApproval`、`ApprovalCallback`、`BeforeToolExecute`、`AfterToolExecute`；
- `validateRequest` 把 `MaxSteps` 默认设为 3、上限 20（注释记录了“值传递改不到调用方”的坑，所以改成指针）；
- `backend == nil` 时走 `runMockSingleStep`，用关键词启发式选工具；这是兼容旧调用方的 mock 路径；
- 有 backend 时进入多步循环：每步调 `b.Chat`，解析 `<TOOL name="..." args="...">` / `<FINAL>...</FINAL>`；无结构输出时走 `fallbackSelectToolLLMOutput`（先按 tool name 子串匹配，再按 prompt 关键词，最后回退第一个工具）；
- `executeToolCall` 的顺序是：`RequireApproval` 检查（无回调→`approval_required`，回调报错→`approval_failed`，拒绝→`approval_denied`）→ `ExecuteTool` 为空→`executor_not_configured` → `BeforeToolExecute`→`input_guardrail_blocked` → 执行→`execution_failed` → `AfterToolExecute`→`output_guardrail_blocked`；成功返回 `{ok:true, tool, output}`；
- `composeAnswer` 只用最后一个 trace 的结果；`TotalTokens` 用 `len(prompt)/4 + len(content)/4` 粗估；`parseToolArgs` 解析失败时返回 `{"raw": raw}`。

这条链路的测试覆盖比 AgentLoop 更细：`run_with_tools_test.go` 覆盖无执行器不报成功、执行器收到工具名与参数、审批拒绝不调用执行器、输入/输出护栏拦截、backend 错误显式返回、nil backend mock、substring 匹配、LLM 回复不匹配回退第一个等。

但仍有几个需要注意的点：

- `fallbackSelectToolLLMOutput` 的子串匹配可能误选：`file` 会匹配到 `file_read` 或 `file_write`，取决于工具列表顺序；
- `parseLLMDecision` 的 args 解析用简单引号查找，参数 JSON 内含引号/转义时可能截断；
- `RunWithTools` 与 `AgentLoop` 的审批/护栏/循环检测是两套实现，行为可能漂移；
- `backend == nil` 的 mock 路径仍然存在，生产调用方如果漏配 backend，会得到“看似执行了工具”的结果（虽然 `executeToolCall` 会检查执行器，但工具选择是关键词 mock）。

【通用归纳】

- 兼容 mock 路径必须显式可观测（返回字段/日志/指标标注 `mock`），不能与生产路径共用成功结构；
- 工具选择不要用子串/关键词作为最终裁决，至少要有精确匹配 + 白名单校验；
- 多步工具循环要有最大步数、超时、取消、每步错误处理与幂等；
- 两条 Agent 入口最终应收敛到同一套工具执行语义。

## 七、外围能力：和主链路的距离

【项目事实】

| 能力 | 代码位置 | 是否接进 AgentLoop 主循环 |
| --- | --- | --- |
| Hooks（26 事件） | `core/agent/hooks.go` | 部分接入：主循环触发 before/after run、iteration start/end、llm request start/end/error、tool call start/end/error、boundary hit、run completed；**未触发** `llm.stream_chunk`、`tool.validation`、`tool.retry`、decision 四件套、reflection 两件套、memory 读写、`error.occurred`、`abort.requested`、`response.generated` |
| Observer | `AgentLoopConfig.Observer` | `OnStart`/`OnToolCall`/`OnToolResult` 在两条路径都有；`OnContent`/`OnError`/`OnFinish` 只在 `RunWithResponse` |
| MiddlewareChain | `core/agent/middleware.go` | 主循环未接入；仅 `creator_mode.go` 与测试使用 |
| Checkpointer | `core/agent/checkpoint.go` | AgentLoop 未调用；有 FileCheckpointStorage / JSONEncoder，但不会自动按迭代保存 |
| ReflectionEngine | `core/agent/reflection.go` | 未接主循环；`Reflect` 调 `GenerateStructured` 做自评 |
| GuardrailChain / PromptInjectionDetector | `core/agent/guardrails.go` | 主循环未调用 |
| Graph / MCTS | `graph.go` / `mcts.go` | 有独立入口 `RunWithGraph` / `RunWithMCTS`，不是 ReAct 主路径 |

Hooks 还有两个实现细节：

- `ModeParallel` 在 `Fire` 里和 `ModeAsync` 一样是起 goroutine 后立即返回，**并没有等所有 handler 完成**，与注释“同步 + parallel 派发多个 handler（全部 goroutine 等结果）”不符；
- 主循环里 `_ = d.Fire...` 忽略返回 error；`ModeSync` handler 的错误不会中断 loop，只记入 stats/errSink；`ModeAsync` 的 goroutine 使用调用方 ctx，Run 结束后可能仍在执行；
- `InstallSDKBridge` 用全局 `emitter`，多个 dispatcher 安装时后安装者覆盖全局 emitter；`UninstallSDKBridge` 会清空全局 emitter，即使其他 dispatcher 还在桥接。

`RunWithGraph` 还有一个确定的 panic 点：节点只写 `state["result"]` / `prompt_tokens` / `completion_tokens`，`Graph.Run` 也不会写 `"iterations"`，但 `RunWithGraph` 返回时执行 `int(finalState["iterations"].(int))`——成功路径会因缺少 key 触发类型断言 panic。`RunWithMCTS` 无最佳 action 时返回 `"No optimal action found"` 且 error 为 nil，语义上也应区分“无结果”和“成功”。

【通用归纳】

- “有事件枚举”不等于“事件都被触发”；应维护事件矩阵并测试每个入口的触发集合；
- 外围能力（middleware/checkpoint/reflection/guardrail）要么接线并验证，要么明确标为未接线/实验性；
- async/parallel hook 要明确是否等待结果、是否受 Run ctx 生命周期约束；错误不能静默丢弃；
- 非主路径（Graph/MCTS）至少要有成功路径测试，不能只靠编译通过。

## 八、测试覆盖与缺口

【项目事实】`core/agent` 下与主循环相关的测试文件包括：

| 测试文件 | 覆盖内容 |
| --- | --- |
| `loop_test.go` | 工具权限（denied 不执行、ToolsUsed 只记 allowed）、最大迭代、缺审批回调、审批拒绝/通过 |
| `loop_loop_detect_test.go` | 循环检测提前终止、`agent.loop_detected` span、无 detector 时走最大迭代 |
| `loop_timeout_test.go` | Run 超时返回 error、RunWithResponse 返回 timeout 状态、timeout span、禁用超时不生效、尊重父 ctx |
| `loop_token_test.go` | token 用量写入 run span 与 AgentResponse |
| `loop_agentic_test.go` | agentic evidence 注入 system message；无 retriever 不额外调用 |
| `run_with_tools_test.go` | 无执行器/审批/输入输出护栏/backend 错误/ nil backend mock/子串匹配等 |
| `hooks_test.go` / `hooks_wiring_test.go` | 26 个 Fire helper、事件分发、部分 wiring |
| `loop_span_test.go` / `loop_usage_test.go` / `loop_fuzz_test.go` | span、usage、fuzz |

明显的测试缺口：

- 没有 `prepareTools` 的矩阵测试：adapter 工具、handler、registry、retriever 四者合并、去重、allow/deny 过滤、retriever 失败降级；
- 没有“registry 工具重复调用触发 LoopDetector”的测试；
- 没有同轮多工具并发副作用/顺序/超时的测试；
- 没有 `Timeout` 字段与 `RunTimeout` 关系的测试（因为前者不生效，测试也没覆盖）；
- 没有 `Run` 与 `RunWithResponse` 的行为一致性测试（hooks/observer/超时返回）；
- 没有 `RunWithGraph` 成功路径测试（否则会立刻发现 `iterations` panic）；
- 没有并发 Run 共用同一个 AgentLoop / LoopDetector 的 `-race` 测试。

【通用归纳】

- 对“配置字段 → 行为”做表驱动测试，至少覆盖默认值、显式值、禁用、非法值；
- 对“工具目录合并”做矩阵测试，断言最终下发给模型的工具集合（名称、schema、顺序）；
- 对“并发/取消/超时”做 `-race` 与 goroutine 泄漏断言；
- 对两条入口做 parity 测试：相同输入下状态、工具调用、hooks、observer 事件一致。

## 九、踩坑清单（速查）

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| `Timeout` 配置不生效 | 只存字段，实际用 `RunTimeout` + `TimeoutEnabled` | 单一时钟配置；构造时归一化；测试覆盖 |
| `RunWithResponse` 超时 nil error | 只设 `status/stop_reason`，不返回 error | 统一结构化结果；调用方检查 status；或明确文档 |
| `Run` / `RunWithResponse` hooks 不一致 | 后者未触发 llm request hooks；Observer 完成回调只在后者 | 抽公共执行 core；parity 测试 |
| runID 固定不变 | 构造时生成一次，所有 Run 共用 | 按 Run 生成并透传 |
| `MaxLength` 当 token 用 | 字段名像字符长度，实际传 `MaxTokens` | 改名为 `MaxTokens` 或做真实 token 计数 |
| `MaxDepth` ReAct 不生效 | 只在 MCTS 边界用 | 文档标明或实现递归深度 |
| LoopDetector 对 registry 工具失明 | registry 路径提前 return，不调用 recordToolCall | 所有工具入口统一记录 |
| LoopDetector 只记成功 | 失败/审批拒绝不记录 | 记录每次尝试；失败重复也要检测 |
| 共享 LoopDetector 并发 Reset | 同一 loop 并发 Run 互相清空 | 每次 Run 独立实例/按 runID 分桶 |
| 检索成功丢本地工具 | `prepareTools` 检索成功提前返回 | 合并全部来源→过滤→去重 |
| adapter 工具绕过白名单 | `GetAvailableTools` 结果未过滤 | 所有来源统一过 `isToolAllowed` |
| 工具重复下发 | adapter 与检索结果同名未去重 | 按名称去重并定义优先级 |
| handler schema 泛化 | 固定 `{"args": string}` | 为每个工具生成真实 schema |
| `ListTools` 口径不一致 | 只列 handler，不含 registry | 统一列出最终可用工具 |
| 工具并发副作用 | `executeTools` 每个 call 一个 goroutine | 有副作用工具串行/幂等键/审批 |
| 无 per-tool timeout | AgentLoop 只靠 ctx；Dispatcher 超时只在走 Dispatcher 时生效 | 统一工具包装层加超时 |
| `ToolsUsed` 包含失败工具 | 按 allowed 调用提前统计 | 区分 attempted/succeeded |
| 护栏未接线 | `ToolGuardrails`/`GuardrailChain` 主循环未调用 | 统一 ToolExecutor 包装层接线并测试 |
| 审批两套状态机 | AgentLoop 与 RunWithTools 各自实现 | 复用同一审批/tripwire |
| RunWithTools mock 路径 | `backend==nil` 走关键词 mock | 显式标注 mock；生产禁用 |
| 子串选工具误选 | `file` 匹配 `file_read`/`file_write` | 精确匹配 + 白名单 |
| Hooks 事件只触发子集 | 26 事件中多个未在 loop 触发 | 事件矩阵 + 测试 |
| `ModeParallel` 实际异步 | 未等待 handler 完成 | 实现 WaitGroup 或改名 |
| Middleware/Checkpoint/Reflection 未接主循环 | 组件存在但 loop 不调用 | 接线或标为实验性 |
| `RunWithGraph` 成功路径 panic | `finalState["iterations"].(int)` 缺少 key | 补 key 或安全断言；加成功路径测试 |

## 十、修复顺序与验收建议

1. **先统一配置语义**：`Timeout`/`RunTimeout` 归一化；`MaxLength` 改名或改单位；`runID` 按 Run 生成。
2. **再修工具目录**：抽 `buildToolCatalog`，合并四类来源、统一过滤、去重、生成真实 schema；补矩阵测试。
3. **统一工具执行包装层**：allow/deny → 审批 → 输入护栏 → 执行（含超时）→ 输出护栏 → 审计；AgentLoop 与 RunWithTools 共用；补并发/取消/幂等测试。
4. **补 LoopDetector 覆盖**：所有工具入口记录尝试，按 Run 独立；补 registry/失败/并发测试。
5. **收敛两条 Run 路径**：抽公共 `executeLoop`，保证 hooks/observer/timeout/status 一致；补 parity 测试。
6. **外围能力逐个标注**：Hooks 事件矩阵、Middleware/Checkpointer/Reflection 接线状态写入文档；`RunWithGraph` 补测试并修 panic。

验收标准：

- 任意一个工具调用都能回答：谁过滤了它、谁审批了它、执行了多久、结果是什么、是否计入 LoopDetector；
- `Run` 与 `RunWithResponse` 对同一输入产生一致的 stop 原因、hooks 事件、Observer 回调；
- `prepareTools` 的矩阵测试覆盖 adapter/local/registry/retriever 四类来源；
- 并发 Run 在 `-race` 下无数据竞争，取消后无 goroutine 泄漏。

## 十一、边界

- 本文基于源码与测试文件阅读，未重新运行 `go test`/`-race`/fuzz；具体通过率以实际执行为准。
- 文中“未消费/未调用”指在 `core/agent` 当前主循环代码中未发现调用点；不排除仓库其他包通过包装/反射接入，需要时以 `grep` 复核。
- `RunWithGraph` 的 panic 判断来自 `graph.go` 与 `loop.go` 的代码路径对照，未实跑复现；建议补一个最小成功路径测试确认。
- Graph/MCTS、Middleware、Checkpointer、Reflection 属于非主路径能力，本文只标注接线状态，不评价其独立实现质量。
