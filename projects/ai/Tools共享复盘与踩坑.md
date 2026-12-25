# Tools 共享复盘与踩坑：注册表、检索、执行治理与插件边界

> 日期：2026-12-25 ｜ 标签：Agent、Tool、ToolRegistry、Dispatcher、权限、护栏、Plugin、MCP、复盘

## 问题

Tools 是 Agent 的“手”。Demo 里只要 `RegisterTool` 能注册、模型能调用、handler 能返回字符串就结束了；真实系统里，“工具共享”要同时回答五个问题：

- **目录**：工具有哪些来源（adapter 自带、本地 handler、ToolRegistry、Plugin、MCP）？合并顺序和去重策略是什么？
- **检索**：工具多了以后按 query 检索 topK，核心工具怎么保证不被过滤？检索失败怎么办？
- **执行治理**：超时、重试、缓存、熔断、限流、自适应并发，哪些工具适用？幂等性谁声明？
- **权限与护栏**：allow/deny、角色/等级、审批、输入/输出护栏，是否所有入口共用一套？
- **供应链**：插件签名、完整性、沙箱、来源/版本，是已实现还是 stub？

本文复盘端侧 AI 基座 `core/registry`、`core/tools` 以及相关 `core/agent` 工具消费路径。文中区分 **【项目事实】** 与 **【通用归纳】**；本次以代码阅读与测试文件核对为主，未重新跑全量测试。

系列总览见 [Agent 开发复盘与踩坑](Agent开发复盘与踩坑.md)；相关：[Agent Loop 复盘与踩坑](AgentLoop复盘与踩坑.md)、[Skills 共享复盘与踩坑](Skills共享复盘与踩坑.md)、[知识库与 Skill 投毒防护复盘](知识库与Skill投毒防护复盘.md)。

## 零、六套工具相关入口

【项目事实】仓库里与工具相关、且各自维护状态的入口至少有：

| 组件 | 位置 | 职责 | 重复/覆盖语义 | 现状 |
| --- | --- | --- | --- | --- |
| `ToolRegistry` | `core/registry/tool_registry.go` | 工具注册/查询/执行、ServiceProvider | 同名 `Register` **报错** | 已实现；`List` 顺序不确定；`RegisterProvider` 非原子 |
| `Service Registry` | `core/registry/registry.go` | 服务发现（Name/Address/Version/Tags） | `Register` **覆盖** | 已实现；与工具注册表并行 |
| `Dispatcher` | `core/tools/dispatcher.go` | 执行治理：限流、熔断、重试、超时、缓存、指标 | `Register` **覆盖** | 已实现；与 ToolRegistry 重复语义相反 |
| `PluginRegistry` | `core/registry/plugin.go` | 插件生命周期：拓扑排序、Mount/Unmount、回滚 | 同名插件报错 | 已实现；卸载顺序按字典序反转 |
| `ToolBridge` | `core/tools/bridge.go` | 业务服务到工具桥接、权限/allow/deny | `RegisterTool` 覆盖 permission | 已实现；默认放行/默认读权限 |
| `PermissionManager` | `core/tools/permission.go` | 角色/等级/工具权限/审计 | `RegisterTool` 覆盖 | 两套判定口径不一致；审计有竞态 |
| MCP | `core/tools/mcp.go` | 外部工具发现/调用 | `ToolDiscovery.Add` 追加、byName 覆盖 | 客户端实现有严重缺陷 |
| Plugin 签名/Store/Sandbox | `core/registry/plugin_sign.go`、`plugin_store.go`、`plugin_sandbox.go` | 供应链准入 | — | 签名/沙箱多为 stub |

【通用归纳】

- 工具目录只能有一个事实源；其余组件应是“适配/治理层”，而不是各自维护 allow/deny 与注册表；
- 同名注册策略必须统一（拒绝或显式覆盖），并有测试固定；
- “支持工具共享”要明确共享的是目录、执行器还是权限视图——三者不是一回事。

## 一、ToolRegistry：基础但语义不完整

【项目事实】`ToolRegistry` 接口：

```go
Register(tool interfaces.ToolAdapter) error
Unregister(name string) error
Get(name string) (ToolAdapter, bool)
List() []ToolAdapter
Execute(ctx, name, params) (interface{}, error)
RegisterProvider(provider interfaces.ServiceProvider) error
GetProvider(name string) ...
ListProviders() ...
GetService(serviceName string) ...
```

实现细节：

- `Register`：检查 `tool.GetName()` 非空；**同名已存在直接返回 `tool already registered`**；否则写入 map；
- `Unregister`：不存在报错；`Get` / `Execute` 不存在返回错误；
- `List`：遍历 map 返回切片，**顺序不确定**；模型看到的工具顺序每次可能不同；
- `RegisterProvider`：遍历 `provider.ListServices()`，对每个服务检查 `r.providers[svc.Name]`，存在则返回错误；但**之前已经写入的服务不会回滚**——一个 provider 暴露多个服务时，第 N 个冲突会留下前 N-1 个半注册状态；
- `ListProviders`：按 `%T` 类型名去重，返回去重后的 provider 列表；不保证顺序；
- `GetService`：按服务名找到 provider 再 `GetService`；没有超时/权限/审计。

`Service Registry`（`registry.go`）是另一套：`Register` 直接覆盖同名服务，`Deregister` 无错误返回，`List`/`FindByTag` 无排序；`ServiceRegistryPlugin` 的 `Mount` 是 no-op（只做观测），不是真正把服务注册进 PluginRegistry。

【通用归纳】

- 注册表要明确：同名是错误还是更新；`List` 是否排序；批量注册是否原子；
- 工具元数据至少包含：名称、描述、参数 schema、幂等性、超时、权限、来源、版本；
- 共享给模型前应按稳定顺序排序（或按名称/相关性排序），避免 prompt 缓存抖动与不可复现。

## 二、ToolRetriever：动态检索的边界

【项目事实】`EmbeddedToolRetriever`：

- `ToolInfo{Name, Description, Schema, IsCore}`；
- `RegisterTool`：写入 `r.tools[name]`；如果有 embedder，计算 `name + ": " + description` 的 SHA-256，读缓存文件（`cachePath`），hash 一致则复用 embedding，否则调 `CreateEmbedding` 并写缓存；embedder 为 nil 时直接返回（不生成 embedding）；
- `Retrieve`：
  1. 先把所有 `IsCore` 工具加入结果；
  2. 如果 `embedder == nil` 或 `query == ""`：把所有非 core 工具也加入结果并返回；
  3. 对 query 做 embedding；**失败时只返回 core 工具，error 只打日志**；
  4. 遍历 `r.embeddings` 计算余弦相似度；跳过 core；按分数降序排序（手写冒泡）；
  5. 取分数 `> 0.4` 的前 topK 个；
- 没有 `Unregister`/删除索引接口；`RegisterTool` 同名覆盖；
- 如果某个工具在 embedder 为 nil 时注册，它没有 embedding；之后即使换了 embedder，`Retrieve` 遍历的是 `embeddings`，该工具永远不会被检索到（除非再次 `RegisterTool`）。

和 AgentLoop 的交互（见 [Agent Loop 复盘与踩坑](AgentLoop复盘与踩坑.md)）：`prepareTools` 在 retriever 成功时**提前返回**，导致本地 handler 与 registry 工具丢失，且 adapter 自带工具未经过 allow/deny 过滤。这是“检索层”与“目录层”边界没划清造成的。

【通用归纳】

- 检索只负责“可选工具排序”，不能替代目录合并；核心工具、本地工具、已授权工具不能被检索结果覆盖；
- 检索失败要显式降级（全量或仅核心）并打点；不要静默只给 core；
- 阈值/topK 应可配置，并按工具数量/模型上下文预算调整；
- 工具注册/更新/删除要同步索引；没有 embedding 的工具应有兜底（关键词/全量）。

## 三、Dispatcher：执行治理与重试语义

### 1. 能力与执行路径

【项目事实】`Dispatcher` 持有 `tools map[string]ToolHandler`、`meta map[string]ToolMeta`、`cache`、`retryPolicy`、`breaker`、`rateLimiter`、`metricsByTool`、`spanSink`。`Dispatch(ctx, name, args)`：

1. 查 handler/meta；不存在返回 `tool not registered`；
2. 限流：全局 `rateLimiter` 或 per-tool `m.RateLimit`；不允许返回 `ErrRateLimited`；
3. 自适应信号量（`m.AdaptiveSemaphore`）：`Acquire(ctx)`；`defer sem.Release(OutcomeSuccess, ...)`——**无论成功失败都报 Success**（代码注释也承认）；
4. 记录 span/metrics；
5. 非幂等或没有 meta：`if !hasMeta || !m.Idempotent` → 熔断检查 → `invokeWithRetry` → `breaker.Record` → metrics；
6. 幂等且 meta 存在：先查缓存（key = `name + "|" + KeyFn(args)`，默认 `DefaultArgsKey` 对 JSON 排序后 SHA-256）；命中直接返回；未命中走熔断 + `invokeWithRetry`，成功后写缓存；
7. 返回结果；错误时 span 记录 error/timeout。

### 2. 重试：只对“可重试错误”，但不区分幂等

【项目事实】`invokeWithRetry` 使用 `d.retryPolicy`（默认 `MaxAttempts=3`、`InitialBackoff=100ms`、`MaxBackoff=5s`、`Multiplier=2.0`、`Jitter=0.2`）或 `m.RetryPolicy`；每次尝试：

- 如果有 `m.Timeout`，用 `context.WithTimeout` 包住 handler；
- 调 handler；失败后 `retry.IsRetryable(err)` 判断是否可重试；
- `IsRetryable` 只对：`ErrRetryable`、`context.DeadlineExceeded`、`net.Error` 超时返回 true；`ErrCircuitOpen` 与 `context.Canceled` 返回 false；其他普通 error 返回 false；
- 可重试且未超次数则按指数退避 + jitter 重试。

因此准确表述是：**Dispatcher 默认会对“可重试错误”（显式 `ErrRetryable`、超时）重试所有工具，包括 `Idempotent=false` 的非幂等工具**。有副作用的工具如果返回超时（例如下游已执行但响应超时），重试可能造成重复副作用。

### 3. 缓存与自适应信号量

【项目事实】

- 缓存只在 `hasMeta && m.Idempotent` 时启用；默认 TTL 由 `m.DefaultTTL` 或 `d.defaultTTL`；`DefaultArgsKey` 对 JSON 做 key 排序后 SHA-256；
- `Dispatcher.NewDispatcher` 接受 `cache.Cache`；如果传 nil 且工具有 `Idempotent=true`，`d.cache.Get` 会 nil 接口调用 panic；`Invalidate` 也只检查 meta 存在，直接 `d.cache.Invalidate`，没有 nil 防护；
- `Register` 直接覆盖 `d.tools[name]` 与 `d.meta[name]`；和 `ToolRegistry.Register` 的“重复报错”语义相反；
- `AdaptiveSemaphore` 的 `Release` 固定 `OutcomeSuccess`，所以 `adaptive.Semaphore` 的成功率统计永远偏高，限流/降并发逻辑无法感知错误；
- `adaptive.Semaphore.Acquire` 的实现存在取消死锁风险：内部 goroutine 在 `cond.Wait()` 被唤醒后发现 `ctx.Err() != nil` 会直接 `return`，**不关闭 `done` channel**；外层 `select` 的 `<-ctx.Done()` 分支执行 `s.cond.Broadcast(); <-done; return ctx.Err()`，会永远阻塞在 `<-done`。测试若覆盖“等信号量时取消”应立即暴露。

【通用归纳】

- 幂等性是工具属性：非幂等工具默认不自动重试、不缓存；超时错误也要区分“未执行/已执行但响应超时”；
- 缓存 key 要包含影响结果的参数与版本；缓存要可失效、可观测命中率；
- 执行治理层不应偷偷改变工具语义；所有重试/缓存/降级行为要可配置、可关闭、可审计；
- 自适应并发要按真实 outcome 统计；`Acquire` 的取消路径必须有测试。

## 四、权限：多套口径与竞态

【项目事实】`PermissionManager`：

- 数据：`tools map[string]*ToolPermissionConfig`、`roles map[string]*Role`、`userRoles map[string][]string`、`auditLog []PermissionAudit`、`maxAuditLog=10000`；
- 默认角色：admin（`*`）、operator（`browser_*`、`file_read`、`file_write`、`shell`）、viewer、guest；默认工具权限：shell/file_write/file_delete/browser_* 等；
- `CheckPermission(ctx, userID, toolName, action)`：先查用户角色；只要任一角色的 `Permissions` 匹配（`*`/完全相等/通配符）就允许；否则查 `toolPerm`：不存在→false；`Level==None`→false；**否则直接返回 false（没有比较角色等级与工具等级）**；
- `CheckPermissionWithContext(ctx, permCtx, toolName)`：按 `maxUserLevel >= toolPerm.Level` 判定；这是另一套逻辑；
- `logAudit` 在 `CheckPermission` 持有 `RLock` 时被调用并 append `auditLog`，存在数据竞争（写审计但没拿写锁）；
- `matchWildcard` 直接访问 `pattern[len(pattern)-1]`，空 pattern 会 panic；
- `AssignRole` 直接 append，允许同一角色重复添加；`RevokeRole` 不去重；`RegisterTool` / `RegisterRole` 覆盖已有配置。

`ToolBridge`：

- 有独立的 `AllowedTools/DeniedTools` 与 `permissions map[string]ToolPermission`；`IsAllowed` 在未配置任何列表时**默认放行**；`GetPermission` 对未登记工具默认返回 `OperationLevelRead`；
- `Call` 按 `req.Tool` 的 `_` 拆成 `serviceName` + `method`，服务名是第一个 `_` 之前的部分；服务不存在返回错误；调用有 `Timeout`（默认 30s）；
- `HTTPService.SetHeader` 直接写 map 没有加锁，并发调用有数据竞争；`Call` 遍历 headers 也没有快照；
- `ToolBridge` 与 `PermissionManager` 是两套权限，互不校验。

`ToolGuardrails`（`core/tools/guardrails.go`）：

- `ShellExecBlockCommandGuard(extra []string)` 把 `extra` 拼进 `all` 后写 `_ = all`，**`extra` 实际被忽略**；
- `FileWritePathGuard` 用简单字符串查找 `"path":"` 提取路径，JSON 带空格/转义时提取失败并直接放行；
- `ToolGuardrails` 的注释说 Dispatcher 会调用 `CheckInput/CheckOutput`，但当前 Dispatcher 与 AgentLoop 均未调用；只在测试与注释里出现。

【通用归纳】

- 权限判断只能有一个决策点（PDP）；`ToolBridge`/`PermissionManager`/AgentLoop/Specs 不要各自实现 allow/deny；
- 未登记工具默认拒绝；默认放行/默认读权限是危险默认值；
- 审计写入必须线程安全；通配符匹配要做空串/非法 pattern 校验；
- 护栏必须接进统一执行包装层；`extra` 这类配置要测试“确实生效”。

## 五、BuiltinTools：文件、Shell 与运行时 Skill

【项目事实】

- `BuiltinTools` 注册：`file_read/file_write/file_edit/file_list/file_exists/shell_exec/get_time/search_files/create_skill/optimize_skill`；
- `resolvePath`：拒绝绝对路径、`..` 逃逸；对已存在部分用 `evalExistingPrefix` 解析真实路径，再与 `EvalSymlinks(workDir)` 做 `pathWithin` 校验（这是之前修过的 symlink 逃逸守卫）；
- `FileRead`：最大 4MB（`maxFileReadBytes`），超过截断并追加 `[TRUNCATED]`；`offset/limit` 按行切片；`FileWrite` 支持 `append`；`FileEdit` 要求 `old_str` 非空；
- `ShellExec`：默认 30s 超时；Windows 用 `powershell -Command`，其他用 `sh -c`；设置 `cmd.Dir` 为 workDir 或解析后的 cwd；`applyProcessGroup` 在 Unix 用 `Setpgid`，超时 `killProcessGroup` 杀整个进程组；输出截断（头 8000/尾 8000）；**ShellExec 本身没有内置危险命令黑名单**，依赖外部护栏/审批/DeniedTools；
- `create_skill` / `optimize_skill`：见 [Skills 共享复盘与踩坑](Skills共享复盘与踩坑.md)，schema 与 SkillLoader 不一致、name 未清洗、写 `workDir/skills`；
- `BuiltinToolsPlugin` 把全部工具挂到 AppContext；`FileToolPlugin` 只挂文件类 5 个工具，适合受限环境；插件 `Unmount` 没有批量反注册（注释说由 host 协调）。

【通用归纳】

- 文件工具必须有工作目录、大小上限、symlink 真实路径校验、编码/截断策略；
- Shell 工具默认关闭，危险命令守卫只是纵深防御，不能替代审批、容器/沙箱、最小权限；
- 运行时写 skill 的工具必须受审批与路径约束，写出的格式要与加载器一致；
- 文件/Shell 的输出要截断并标注，避免撑爆上下文。

## 六、Plugin 供应链：签名、Store 与 Sandbox 的真实状态

【项目事实】`core/registry` 的插件供应链实现与“看起来完整”的接口相比，实际完成度要低得多：

| 组件 | 状态 | 细节 |
| --- | --- | --- |
| `InTotoVerifier` | 最少校验 | 只检查 `Signature` 非空且长度 ≥16；公钥为空直接返回 nil（注释“允许空 pubKey 单 plugin 部署”）；公钥非空只做 PEM 解析 + `ParsePKIXPublicKey`；**不做任何密码学签名验证** |
| `CosignVerifier` | stub | `Verify` 直接返回 `ErrPluginSignatureInvalid` + “not yet integrated” |
| `FSStore` | 已实现 | 读 `plugin.json` 与 entrypoint；`filepath.Join(reference, m.Entrypoint)` 未校验 `..`，恶意 manifest 可让 `Load` 读取目录外文件到 `art.Bytes` |
| `OCIStore` | stub | `Load/List` 返回 “v43.0 stub” |
| `NativeSandbox` | stub | `Run` 只做 `validatePermissions(..., nil)` 后返回错误“实际 invoke 由 AgentRuntime 负责” |
| `WazeroSandbox` | stub | `Run` 返回 `ErrPluginSandboxViolation` + “v43.0 stub” |
| `VerifyPipeline` | 部分 | `store.Load` → `verifier.Verify`；`_ = p.sandbox`，**没有真正试运行 sandbox** |
| `PluginRegistry.MountAll` | 已实现 | 拓扑排序（被依赖者先 Mount）；任一 Mount 失败逆序 Unmount 已 Mount 的插件并清空 mounted |
| `PluginRegistry.UnmountAll` | 有缺陷 | 对 `mounted` 的名字做字典序反转，不是 Mount 顺序的逆序；依赖卸载顺序可能错误 |
| `AppContext` | 接口 | `RegisterTool/UnregisterTool/RegisterMemory/Config`；`BuiltinToolsPlugin` 用 `RegisterTool` 注册 10 个工具 |

【通用归纳】

- 供应链安全不能靠接口名：签名必须做真实密码学验证，公钥不能允许空；沙箱必须有真实隔离或明确拒绝；
- manifest 的 entrypoint/路径要做目录逃逸校验；外部 artifact 先验签再解析/加载；
- 插件卸载要按 Mount 拓扑逆序，而不是名称排序；
- 对外文档要按 shipped / stub / interface-only 标注，不能把 stub 写成“已支持”。

## 七、MCP：当前实现不可用

【项目事实】`core/tools/mcp.go`：

- `ToolDiscovery`：`Add` 直接 append `tools`，`byName[strings.ToLower(name)] = len(tools)-1`（同名后者覆盖索引，但旧条目仍在 `tools` 与 `byCategory` 中）；`Get` 按小写名查；`List` 返回副本；`Search` 对 name/description 做子串匹配；
- `MCPClient`：`endpoint + "/tools/list"` / `"/tools/call"`；`http.Client{Timeout: 30s}`；
- `ListTools(ctx)`：**使用 `c.client.Post` 而不是带 ctx 的请求**，ctx 被忽略；不检查 HTTP 状态码；直接 `json.Decode` body；
- `CallTool(ctx, name, args)`：
  ```go
  req := map[string]interface{}{"name": name, "arguments": args}
  _, err := json.Marshal(req)          // 结果被丢弃
  ...
  resp, err := c.client.Post(c.endpoint+"/tools/call", "application/json", nil) // body 为 nil
  ```
  **请求体从未发送**；同样忽略 ctx 与 HTTP 状态码；解析 `result["result"]` 返回；
- 没有 MCP 协议握手/能力协商/鉴权/分页/错误码映射；没有把 MCP 工具注册进统一 ToolRegistry 的实现（`ToolDiscovery` 只是内存列表）。

【通用归纳】

- MCP 客户端要用 `http.NewRequestWithContext`、发送序列化后的 body、检查状态码、解析 JSON-RPC error；
- 工具发现要处理分页/去重/命名空间/冲突；外部工具描述按不可信数据处理；
- MCP 工具必须进入统一 ToolRegistry 与执行护栏/审批，不能另开通道；
- 当前实现应标为未完成，不能出现在“支持 MCP”的能力清单里。

## 八、测试覆盖与缺口

【项目事实】

| 测试文件 | 覆盖 | 缺口 |
| --- | --- | --- |
| `core/registry/registry_test.go` / `tool_registry` 相关 | 注册/查询/执行/Provider 基本路径 | 重复注册、批量 Provider 回滚、List 顺序未固定 |
| `core/registry/plugin_test.go` / `plugin_v43_test.go` | Plugin 注册、Mount/Unmount、依赖/回滚 | `UnmountAll` 依赖逆序、签名/沙箱 stub 行为 |
| `core/tools/dispatcher_*_test.go` | 缓存、重试、熔断、超时、限流、指标、span | 非幂等+可重试错误、cache nil、adaptive 取消死锁 |
| `core/tools/guardrails_test.go` | 输入/输出 guard、secret、路径 guard | `extra` 被忽略、JSON 带空格、未接线 |
| `core/tools/permission` 相关（若有） | 角色/等级基本判定 | 两套口径一致性、RLock 审计竞态、空 pattern |
| `core/tools/path_escape_test.go` / `builtin_test.go` / `fuzz_*` | 路径逃逸、文件读写、Shell、fuzz | create_skill schema/路径穿越、shell 危险命令（无内置） |
| `core/tools/mcp` 相关 | 未见独立测试 | 请求体、ctx、状态码、发现去重 |
| `core/tools/adaptive/adaptive_test.go` | 信号量调整 | Acquire 取消死锁未覆盖 |

【通用归纳】

- 工具治理的测试要覆盖：幂等/非幂等、可重试/不可重试、缓存命中/失效、熔断半开、取消/超时、并发限流；
- 权限/护栏测试要覆盖默认拒绝、未知工具、空 pattern、审计并发；
- MCP/插件要有协议级契约测试（请求体、状态码、错误、签名/沙箱拒绝）；
- 所有 stub 要有测试断言“明确返回未支持”，而不是“调用成功”。

## 九、踩坑清单（速查）

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 多套注册表重复语义相反 | ToolRegistry 同名报错；Dispatcher/ServiceRegistry/ToolBridge 覆盖 | 统一策略；适配层不各自维护目录 |
| `ToolRegistry.List` 无序 | map 遍历顺序随机 | 按名称排序或稳定排序 |
| `RegisterProvider` 半注册 | 多服务冲突时前面已写入不回滚 | 先全量校验再提交；失败回滚 |
| 检索失败静默降级 | embedding 失败只返回 core | 显式降级 + 指标；可配置策略 |
| 检索遍历 embeddings | embedder 为空时注册的工具永不命中 | 以 tools 为索引；无 embedding 兜底 |
| 检索成功丢本地工具 | AgentLoop `prepareTools` 提前返回 | 合并目录→过滤→去重 |
| Dispatcher 覆盖注册 | `Register` 直接覆盖，与 ToolRegistry 相反 | 统一重复策略；显式 Replace API |
| 非幂等工具重试 | 可重试错误（超时/ErrRetryable）对所有工具重试 | 非幂等默认不重试；工具声明 Retryable |
| 自适应信号量永远 Success | `Release(OutcomeSuccess)` 固定 | 按实际错误传 Outcome |
| 自适应 Acquire 取消死锁 | ctx 取消时内部 goroutine 不 close(done)，外层 `<-done` 永久阻塞 | 用 channel/select 重写；补取消测试 |
| cache nil 风险 | Idempotent=true 且 cache nil 时 `d.cache.Get` panic；Invalidate 无 nil 检查 | 构造时要求 cache 或默认内存 LRU；nil 防护 |
| 权限管理器两套口径 | CheckPermission 不比较等级；CheckPermissionWithContext 比较 | 单一判定函数；测试矩阵 |
| 权限审计竞态 | `logAudit` 在 RLock 下 append | 独立锁/队列；-race 测试 |
| 空通配符 panic | `matchWildcard` 取 `pattern[len-1]` | 空串校验；测试 |
| ToolBridge 默认放行/读 | 无列表默认 allow；未登记工具默认 Read | 默认拒绝；未登记工具报错 |
| ToolBridge headers 竞态 | `SetHeader` 写 map 无锁 | 加锁/快照；-race 测试 |
| Guardrails extra 被忽略 | `all` 构造后 `_ = all`，只检查内置列表 | 使用 `all`；测试 extra 生效 |
| Guardrails 未接线 | Dispatcher/AgentLoop 未调用 CheckInput/Output | 统一执行包装层接线 |
| FileWritePathGuard 解析脆弱 | 简单查 `"path":"`，带空格/转义失效 | 用 JSON 解析；失败拒绝而非放行 |
| Shell 无内置黑名单 | ShellExec 直接执行；依赖外部护栏/审批 | 默认关闭；DeniedTools/审批/容器；护栏接线 |
| create_skill 路径/schema | name 未清洗；command vs instructions/tools | 路径清洗；统一 schema；审批/签名 |
| Plugin 签名是假验 | InToto 只查非空/长度，空公钥放行；Cosign stub | 真实验签；公钥必填；stub 显式拒绝 |
| FSStore entrypoint 穿越 | `filepath.Join(reference, entrypoint)` 未校验 `..` | 解析真实路径并限制在 plugin 目录内 |
| 沙箱是 stub | NativeSandbox/WazeroSandbox Run 都返回未实现；VerifyPipeline 不试运行 | 实现或标未支持；准入流程不得声称已沙箱 |
| 卸载顺序错 | `UnmountAll` 字典序反转，不是 Mount 逆序 | 记录 Mount 顺序，逆序卸载 |
| MCP 请求体丢失 | `json.Marshal(req)` 结果丢弃，POST body 为 nil | 用 bytes.NewReader + NewRequestWithContext |
| MCP 忽略 ctx/状态码 | `client.Post` 无 ctx；不检查 4xx/5xx | 带 ctx、检查状态码、解析错误 |
| MCP 发现重复 | `ToolDiscovery.Add` 追加不去重，byName 覆盖索引 | 去重/命名空间/版本；列表一致性 |

## 十、修复顺序与验收建议

1. **统一工具目录与注册语义**：确定 `ToolRegistry` 为唯一目录；Dispatcher/Plugin/Bridge/MCP 作为适配层；统一同名策略；`List` 稳定排序。
2. **修 Dispatcher 执行治理**：非幂等不重试/不缓存；自适应信号量按真实 outcome；修 Acquire 取消死锁；cache nil 防护；补 `-race` 测试。
3. **统一权限与护栏**：单一 PDP；默认拒绝；审计线程安全；`ToolGuardrails` 接进统一 ToolExecutor；修 extra/JSON 解析。
4. **修 MCP**：带 ctx、发送 body、检查状态码、解析 JSON-RPC 错误；发现去重；工具进入统一目录。
5. **修插件供应链**：真实签名验证、公钥必填、FSStore 路径校验、Mount 逆序卸载、沙箱实现或显式拒绝；文档标注 stub。
6. **修 BuiltinTools**：create_skill 路径清洗/schema 统一/审批；Shell 默认关闭与审批；文件工具 symlink 校验保持。

验收标准：

- 任意工具从“注册 → 检索 → 下发 → 审批 → 执行 → 缓存/重试 → 审计”全链路可追踪；
- 非幂等工具在超时/可重试错误下不会自动重复执行；
- 未登记工具默认拒绝；所有入口（AgentLoop/RunWithTools/Team/C-ABI/MCP/Plugin）共用同一权限与护栏；
- 取消等待信号量不会死锁；`-race` 下无数据竞争；
- MCP 调用能真实发送 `{name, arguments}` 并正确处理错误；
- 插件未签名/验签失败/沙箱未实现时，准入明确拒绝而不是放行。

## 十一、边界

- 本文基于 `core/registry`、`core/tools`、`core/agent/loop.go` 的代码阅读，未重新运行 `go test`/`-race`；具体行为以实际执行为准。
- 插件签名/沙箱的 stub 状态来自 `core/registry/plugin_sign.go`、`plugin_store.go`、`plugin_sandbox.go` 的直接实现；移动端/应用侧另有自己的 ed25519/SHA256 校验（见 [端侧 AI 助手复盘](端侧AI助手复盘.md)），两者不是同一套，不能互相替代。
- `PermissionManager` 的测试文件未在本次逐行核对；“两套口径/竞态/空 pattern”来自源码直接阅读。
- MCP 的实现只读了 `core/tools/mcp.go`；若其他包有另一套 MCP 适配器，以实际代码为准。
- `adaptive.Semaphore` 的取消死锁是代码路径推断，未实跑复现；建议补一个“等待信号量时 cancel”的测试确认。
