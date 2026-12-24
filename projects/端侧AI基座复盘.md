# 端侧 AI 基座复盘：大仓复核、C-ABI 契约与流式取消

> 日期：2026-12-24 ｜ 标签：Go、C-ABI、SDK、内存所有权、流式接口、大仓治理、工程门禁

## 问题

这是一个跨平台的端侧 AI Agent 基座：Go 内核编译为共享库，通过 C-ABI 导出给 Android、iOS、桌面与服务端的多语言绑定；内核负责 Agent 任务执行、记忆、模型路由、本地 + 云端双模型协作、工具调用与安全防护。

到 2026-12-15 的规模是：约 1661 个 Go 文件、642 个测试文件、约 6496 个 Test 函数，根模块 167 个包，文档标注 13 层安全防御与可复现构建。

这个项目的测试并非只有单测，而是一套全测体系：根模块全量测试（含 C-ABI 黄金契约）、安全模块独立测试、`tests/integration` 集成测试、`make e2e` 真实加载共享库的端到端测试、多语言绑定冒烟与 C 头文件编译、热点包 `-race`、周级 fuzz 与 ISA 重生成演练都在 CI 与维护任务里。即便如此，全仓复核仍发现三类“看起来正常”的问题：

1. **全测的覆盖边界**：本地 `CGO_ENABLED=0` 时 `go test ./...` 不会编译 C-ABI 层；44/45 个错命名测试文件从未被收集；工具调用返回 `ok:true` 但只是参数回显；安全组件存在却未接入主链路。
2. **契约漂移**：81 个 C 导出里 36 个没有公共声明；动态错误文本进入永久常量缓存；多实例下 Hybrid 接口固定路由到“最后注册”的实例。
3. **生命周期缺陷**：流式接口不可取消，提前停止轮询会泄漏 goroutine 与厂商连接；修好取消后，发现取消又被计入了熔断失败统计。

本文复盘 2026-12-15 至 12-19 这一轮复核与修复过程，重点不是“列缺陷”，而是说明：在已经具备全测体系的大仓里，**哪些盲区不会被现有全测自动覆盖，又该用什么守卫测试堵住**。

## 系统轮廓与复核方法

```mermaid
flowchart TB
    Host["宿主：Android / iOS / 桌面 / 服务端"] --> ABI["C-ABI 导出层<br/>83 个导出、uint64 不透明 handle"]
    ABI --> K["Go 内核"]
    K --> AG["core/agent 任务执行<br/>工具调用、审批、自改进"]
    K --> MEM["core/memory 记忆"]
    K --> LLM["core/llm 模型调用 / 路由<br/>（拆包进行中）"]
    K --> DM["core/dual_model 本地 + 云端协作"]
    K --> ORC["core/orchestrator 编排 / 分布式"]
    K --> TOOL["core/tools 内置工具"]
    DM --> ADP["adapters/llm<br/>OpenAI 兼容 / DeepSeek / Ollama / Anthropic"]
    K --> SEC["security/ 13 层防御<br/>LLM Guard、自毁、反调试、自研 VM 等"]
    SEC -. 守卫与审计 .-> K
```

复核基线是 `main` 上的两次提交（2026-12-14 / 12-15）。方法刻意保持只读：先做全仓度量（`go test`、`go vet`、`gofmt -l`、文件行数、`git grep` 检索），再对整改计划逐项抽查，最后只做定向测试验证，不靠“文档说已实现”。

复核当天的基线数据：

| 项 | 实测 |
| --- | --- |
| 根模块 `go test ./...` | 退出码 0；131 个包 ok，34 个包无测试文件，0 个 FAIL |
| `security` 模块 | 14 个包全部 ok |
| Go 规模 | 1661 个文件；642 个测试文件；约 6496 个 Test 函数 |
| C-ABI | 81 个非测试导出；头文件去注释后只匹配 45 个符号，36 个无公共声明 |
| 遗留代码 | 71 个带 DEPRECATED 标记的 Go 文件，约 11662 行 |
| `core/llm` 顶层 | 446 个 Go 文件，其中 338 个非测试文件 |

一个必须提前说明的环境差异：**本机默认 `CGO_ENABLED=0`，直接跑 `go test ./...` 不会真正编译 `sdkshared`；CI 在 Ubuntu 上启用 CGO**。本地与 CI 的覆盖范围并不相同。

## 测试体系：全测，不是只跑单测

复核前先厘清测试边界，否则容易把“全测”误读成“只跑了单测”，也容易把“某一个命令全绿”误读成“全测全绿”。

| 层 | 覆盖内容 | 入口 / 本次复核证据 |
| --- | --- | --- |
| 根模块全量测试 + C-ABI 契约 | 根模块所有包；`sdkshared` 的 C-ABI 黄金契约测试 | CI：`go test -timeout 480s ./...`（ubuntu 默认 `CGO_ENABLED=1`）；复核日 131 个包 ok、34 个包无测试文件、0 FAIL |
| 安全模块独立测试 | `security/` 独立 Go module 全部包 | 先生成 ISA：`go run build/gen_isa.go`，再 `go test -timeout 300s ./...`；14 个包全部 ok |
| 集成测试 | Agent loop 端到端、工具调用、最大迭代、工具审批、观察者；记忆写入/批量/衰减/演进/持久化；团队通信/任务/并发；跨包工具写入/超时/错误恢复 | `tests/integration/` 4 个文件、26 个 Test 函数 |
| 端到端 dlopen | 通过 `bindings/go` 调用真实共享库：静态方法、实例生命周期、Memory CRUD、Quota/Tenant/Audit | `make e2e`：构建 c-shared 库后加载 `dist/` 下的 `.so/.dll/.dylib` |
| 竞态检测 | 热点包 `core/agent`、`core/llm`、`core/memory`、`sdkshared` 与安全模块 | CI `go test -race -count=1 ...` |
| 绑定与 ABI | C 公共头 `-Wall -Wextra -Werror` 编译检查；C harness 普通 + ASAN/LSAN（泄漏即红）；valgrind 记录；Go 绑定真链接 + stub 双模式；Python 冒烟；TypeScript `tsc` + koffi 冒烟；C# 冒烟；Android arm64 `.so` 符号检查 | `bindings.yml`、`mobile-android.yml` |
| 周期维护 | 周级 fuzz 持续测试（每目标 120s，崩溃语料归档）；周级 ISA 重生成演练 + 新 ISA 下 `sdkshared` 契约验证；bench 基线与 benchstat | `maintenance.yml`、`bench/` |
| 跨平台构建 | Linux/macOS/Windows × x64/ARM64 + darwin/ios/arm64 + android/arm64 编译矩阵 | `Makefile` / `Makefile.mobile` |

端到端测试明确不测真实 LLM 推理、网络错误与性能——这三类分别由单元/集成测试与 `bench/` 覆盖。也就是说，全测边界是清楚的：**单测、集成、端到端、契约、竞态、绑定冒烟、fuzz、跨平台构建都有对应层**。下面要复盘的不是“缺单测”，而是这些层仍然漏掉的盲区。

## 一、全测体系下的四个盲区：测试通过不等于功能成立

### 1. 本地默认命令没有触发全测里的关键层

- `make test` 在本地只跑 `security` 与 `sdkshared` 两个目标，不是根模块全量。
- 本机 `CGO_ENABLED=0`，裸跑 `go test ./...` 不会编译 `sdkshared`，`go test ./sdkshared/` 也会被跳过；必须显式 `CGO_ENABLED=1 go test -race -count=1 ./sdkshared/`。
- 也就是说：全测体系是存在的，但**本地 `make test` 与 CGO=0 下的 `go test ./...` 都不能代表全测**。CI 在 Ubuntu 默认 CGO=1，且把 race、绑定、e2e、fuzz 拆成独立作业；复核记录里要写清跑的是哪一层、哪个环境。

修法：补全测试入口、在 README 的提交前检查里写明 CGO 要求、关键并发/所有权/工具执行路径都要有定向测试。

### 2. 44/45 个测试文件从未被收集

即便全测覆盖了全部已收集用例，未被 `go test` 收集的测试文件仍然一行都不会执行。`core/llm` 下有 45 个命名形如 `v2_test*.go` 的文件——少了个 `_test.go` 后缀，于是被编进生产包，但永远不会被 `go test` 收集。它们合计 14,056 行、1,080 个测试函数；执行：

```bash
go test ./core/llm/ -run '^TestCircuitBreaker_New$'
# 输出：no tests to run
```

后续做 P0 基线时又修正了统计口径：按“顶层直接子文件”计，是 44 个文件、13,895 行、1,068 个测试函数——原通配符 `v2_test*.go` 把会正常执行的 `v2_test.go` 也算了进去。owner 决定暂缓处理，但数字必须改正，不能让清单继续带着错误规模。

**教训**：测试目录存在、测试函数存在，不代表它进入了全测；全测的覆盖声明应该以“实际收集到的用例数”为依据。

### 3. 工具调用“假成功”

`AgentRunWithTools` 的复核结果很典型：

- `dispatchLocalTool` 只返回参数回显、`ok:true` 和时间戳；
- 最终回答固定包含 `mock-result-ok`；
- `AgentRun` 返回的是 `Echo[...]`；
- 示例入口的 store 用 `InMemoryStore`，retriever 用 mock embedder。

也就是说，宿主看到的是“任务执行成功”，但没有任何工具真的执行。

修法：由宿主通过请求里的执行器注入（`RunRequest.ExecuteTool`）真实执行；没有配置执行器时明确返回 `executor_not_configured`，不再返回假成功。内置只读文件工具默认关闭；写文件与 `shell_exec` 各需独立开关。

**教训**：演示用的 mock 一旦与生产入口共用返回结构，必须靠“缺依赖即失败”把它挡住；“返回 ok”不是验收标准。

### 4. 安全组件存在，但没有接入主链路

复核发现的安全链路断点：

- `security/defense.go` 的 `WithAll()` 主要是在设标志；`Start()` 只启用反调试/反 Frida 两类检测；`CheckBeforeOp()` 也只检查这两类与自毁状态。
- `Defense.OnSuspicion` 只增加自身分数，没有调用自毁引擎的 `OnSuspicion`。
- L13 LLM Guard 的 `ScanInput` / `ScanOutput` 没有生产调用方。

修法是接通：嫌疑分数联动自毁引擎；LLM Guard 接入 `AgentRun`、`AgentRunWithTools`、`HybridComplete` 入口，默认 `observe` 只发事件，需要拦截时设 `enforce`；工具审批复用 AgentLoop 现有机制。

**教训**：安全能力的验收不是“模块里有这个文件”，而是“主链路上有调用、有事件、有测试”。13 层是设计清单，不自动等于 13 层都在运行路径上。

## 二、C-ABI 契约的三种漂移

### 1. 导出面与公共头文件只做了单向校验

复核时 C-ABI 有 81 个非测试 `//export`，但公共头文件去注释后只匹配 45 个符号——**36 个导出没有公共声明**，外部 C/C++ 调用方无法仅凭仓库头文件完成声明与链接。

原来的契约测试只检查“头文件声明的符号必须存在于 Go”，没有反向检查“Go 导出必须有头文件声明”。修法：

1. 补全类型头与回调头，每个导出有且只有一个正规声明来源；
2. 在契约测试里增加反向覆盖 `TestGoExportsCoveredByPublicHeaders`：扫描 Go 导出集合，逐个断言头文件有声明；
3. 增加 C 编译器冒烟：对两个公共头跑

```bash
gcc -std=c11 -Wall -Wextra -Werror -fsyntax-only bindings/c/*.h
```

结构体字段不完整、重复 typedef、调用约定不一致都会在这里失败。

一个实现细节：正则匹配头文件前**必须先移除块注释**，否则注释里的示例声明会被当成真实声明放行。

### 2. C 字符串所有权：动态错误文本进入永久缓存

`cstring` 辅助函数用永久 `sync.Map` 做常量缓存；但多个调用点把 `fmt.Sprintf` 生成的动态错误文本也传了进去。后果是：

- 每一种不同的错误文本都会永久留在缓存里，内存随错误种类增长；
- 返回值是不是“该释放”的语义变得含糊；
- 首轮整改后仍有 15 处漏网。

修法：

- 动态错误文本改为按次分配，是否释放由导出的 `CStringIsOwned` 判定，需要释放时调用 `FreeCString`；
- 新增静态守卫 `TestCstrConstReceivesOnlyLiterals`：常量缓存只接受字面量，内部函数不能“返回字符串再交给常量缓存”；
- 这是一项行为破坏性变更，写入发版说明与升级说明。

**教训**：把“只能传字面量”这种契约写成测试，比写在注释里可靠；缓存键来自外部输入时，先问清楚命中率与生命周期。

### 3. handle 路由与“最后注册者获胜”的隐式全局

句柄模型是 `uint64` 不透明句柄：高 32 位 instance_id，低 32 位 generation。记忆、Agent 等导出都按 handle 路由，但 Hybrid 两个入口没有跟上：

- `HybridComplete` 与 `HybridCompleteStreamStart` 的签名不含 handle，内部固定取 `getHybridDispatcherForSDKdefault()`；
- default 的定义是“最后注册的实例”。

触发条件：同一进程创建两个以上 SDK 实例，且各自配置了不同 remote 槽（不同厂商或不同密钥），然后通过先创建的实例发起请求。影响：请求实际用了最后注册实例的配置与凭据；最后注册的实例被 `Close` 后，请求报“dispatcher 未配置”。

修复选择保留旧符号、新增带 handle 的入口，而不是改旧签名：

- 新增 `HybridCompleteForHandle` 与 `HybridCompleteStreamStartForHandle`；
- handle 失效（0 / 未注册 / 已 `Close`）分别返回约定的常量错误；
- 旧入口保留，签名与所有权语义不变，标注为仅适合单实例；
- 导出面 81 → 83。

新增导出要同步的引用点远不止代码：

| 同步点 | 说明 |
| --- | --- |
| C 类型头与回调头 | 公共声明与已知限制注释 |
| Kotlin 绑定 | 对应声明 |
| 契约测试黄金清单 | `goldenCSurface` 按文件登记导出，新增符号必须登记 |
| 导出清单文件 | bundle 的导出列表 |
| 文档计数 | README 5 处、约束文档 3 处、AGENTS 1 处、索引 7 处、CHANGELOG 1 处、发版说明 1 处 |
| 构建产物 | Android 构建脚本每次从绑定目录复制一份 Kotlin 声明；被 `.gitignore` 忽略的那份不用手改 |

还有一个跨仓库事实：下游 Android 宿主仍在使用不带 handle 的旧入口，旧签名保留所以不改也能工作，但用不到多实例路由——C-ABI 的消费者不在本仓测试覆盖内，迁移属于跨仓库事项。

**教训**：像“最后注册的实例”这种默认值一旦进入公共 ABI，就会变成多语言调用方共同继承的隐式全局；文档中的导出计数也不该手改，应由契约测试的黄金清单派生。

## 三、流式取消：一个 200 行文件里的泄漏链

### 1. KI-001 根因

流式接口的实现只有约 200 行，泄漏链由五处叠加：

| 位置 | 问题 |
| --- | --- |
| 上游请求 | 绑定在 `context.Background()`，事后无法通知厂商停止生成 |
| 搬运 goroutine | 只在上游 channel 关闭时退出，没有 `select`、没有退出信号，也从不关闭输出 channel；输出超过 64 个分片时会永久阻塞在写入处 |
| `Next` 的 `!ok` 分支 | 由于 channel 永不关闭，实际不可达；流结束只能靠状态位 |
| 完成 / 出错路径 | 只从注册表删除条目，不取消上游 |
| `StreamEnd` / 30 秒等待 | `StreamEnd` 只删注册表条目；`time.After(30s)` 每次等待新建定时器 |

```mermaid
sequenceDiagram
    participant H as 宿主
    participant S as SDK 流状态
    participant U as 厂商适配器
    H->>S: StreamStart
    S->>U: StreamComplete(context.Background(), req)
    U-->>S: 分片流
    S-->>H: StreamNext 返回分片
    H->>S: StreamEnd（停止轮询）
    Note over S,U: 只删除注册表条目；搬运 goroutine 阻塞在写入，上游继续生成与计费
```

触发条件只要满足任一：调用 `StreamEnd` 后不再 `StreamNext`；某次 `StreamNext` 返回 `timeout:true` 后宿主放弃；流中途出错后宿主不再轮询。影响是每次泄漏至少 1 个 goroutine、64 槽 channel、一份随输出增长的文本，以及 adapter 侧流 goroutine 和 HTTP 连接。

### 2. 修法

- 每个流创建 `context.WithCancel`，状态里保存 cancel、所属 handle 与 `sync.Once` 的幂等收尾；
- 搬运 goroutine 改为 `select` 写入并监听 `ctx.Done()`，退出时关闭输出 channel；
- `StreamNext` 的 30 秒等待改用 `time.NewTimer` 并在返回前 `Stop`；
- 完成、出错、`StreamEnd`、实例注销、`Close` 全部走同一套收尾：移注册表 + cancel；
- 行为变化写进头文件注释：**流被取消时，正在等待的 `StreamNext` 立即返回 `done=true` 并带已累积文本**（此前要等 30 秒超时）；被取消与正常结束在返回值上不区分。

```mermaid
sequenceDiagram
    participant H as 宿主
    participant S as SDK 流状态
    participant U as 厂商适配器
    H->>S: StreamEnd / Close / 错误路径
    S->>S: finishStream: 移除注册表 + cancel + 关 channel
    S->>U: HTTP 请求 context 被取消
    U-->>S: 上游流退出
    S-->>H: 等待中的 Next 立即返回 done=true 与已累积文本
```

验收不止看“能取消”，而是四类用例：

1. 并发 16 条流、各自收到首个分片后 `StreamEnd`：goroutine 数回到基线，注册表为空；
2. 流中途出错：注册表与 goroutine 均回收；
3. 取消传播到上游 HTTP 请求的 context（假上游观察 `Request.Context().Done()`）；
4. 注销某实例只取消它名下的流，其他实例不受影响。

四家 adapter（OpenAI 兼容、DeepSeek、Ollama、Anthropic）都用假上游各验证了一次取消传播；`CGO_ENABLED=1 go test -race -count=1 ./sdkshared/` 通过。

### 3. 修完取消，才看见 KI-003：取消被算作熔断失败

取消真正到达 adapter 之后，新问题立刻暴露：remote 槽为 OpenAI 兼容或 DeepSeek 时，流式请求经 `doRequestWithRetry` 发出；请求因**调用方取消**而失败时，熔断器把它当作一次普通失败计数。

- 熔断设置：窗口 2 分钟；请求数 ≥10 且失败率 ≥50% 时打开；打开 30 秒后转半开，放行 3 个试探请求；没有设置 `IsSuccessful`。
- 触发：同一实例 2 分钟内发出 10 个及以上请求，其中一半以上被取消（用户中途停止生成、实例 `Close` 等）。
- 影响：熔断打开的 30 秒内，该实例经这个 adapter 的流式与非流式请求都直接失败，报 `circuit breaker is open`。
- 日志还会误导排障：`doRequestWithRetry` 先打 `Retrying OpenAI request`，之后才在 `select` 里检查 `ctx.Done()`——取消后日志照打，实际没有重试。
- Ollama 与 Anthropic 的 `Stream` 直接发请求、不经熔断器，不受影响。

修复方向已写明但当时未实施：失败后先判断 `ctx.Err()`，调用方取消就直接返回，不重试、不打重试日志；熔断统计用 `gobreaker` v1.0.0 已支持的 `IsSuccessful` 把 `context.Canceled` 与 `context.DeadlineExceeded` 计为成功。**注意**：KI-003 的熔断打开条件只由代码阅读确认，并用假上游观察到了取消后的重试日志，**未做运行时测量**，因此它仍标为未修复。

**教训**：修好一层传播，往往会在下一层暴露语义错误；“取消”是控制流，不是失败，不能与上游故障共用一个计数器。

## 四、大仓治理与发布：规范债怎样变成发布风险

### 1. 规模债的实测清单

| 项 | 实测 |
| --- | --- |
| `gofmt -l .` 未格式化 | 71 个文件（`core/memory` 27、`core/llm` 7、`core/cognitive` 7、`core/agent` 5、`core/tools` 4，其余 12）；CI 无格式门禁 |
| 超过 500 行的非测试文件 | 57 个，最大 `core/agent/loop.go` 1663 行 |
| 丢弃返回值 `_ = f()` | 137 处（仅 `core/agent/loop.go` 一个文件 27 处） |
| `panic(` | 71 处 |
| 版本后缀文件名 | 100 个 `*_v2.go` 式文件、14,869 行 |
| 错命名测试文件 | 45 个（基线修正为 44 个），从未执行 |
| DEPRECATED 文件 | 71 个，11,662 行（基线修正 11,449 行） |
| 不可达包 | 167 个包中 59 个从任何入口都不可达；发布库只链接 52 个 |
| 超限的小包 | `core` 下 75 个直接子包中约 45 个只有 1 个非测试文件 |

### 2. `core/llm` 拆包：先量基线，再定范围

拆包方案起初写得很有把握：顶层 338 个非测试文件、61,380 行、3,284 个导出函数或方法、753 个导出类型；71 个 DEPRECATED 文件 11,662 行；45 个错命名测试文件 14,056 行、1,080 个测试函数。计划 P1 要“退场无引用的 DEPRECATED 文件至少 30 个”。

P0 基线（用 `golang.org/x/tools/go/packages` 与 `go doc -all` 生成快照与三张引用清单）跑完后，多个数字被纠正：

| 口径 | 方案估算 | P0 基线 |
| --- | --- | --- |
| 顶层非测试文件 | 338 个 / 61,380 行（含子包） | 310 个 / 55,517 行 |
| 导出函数或方法 | 3,284 | 3,041（导出类型 738） |
| 错命名测试文件 | 45 个 / 14,056 行 / 1,080 函数 | 44 个 / 13,895 行 / 1,068 函数 |
| DEPRECATED 文件 | 71 个 / 11,662 行 | 71 个 / 11,449 行 |
| 包外生产代码直接导入 | 44 个文件（`sdkshared` 直接依赖顶层包） | 25 个文件；`sdkshared` 只导入子包 `core/llm/types` |
| “无引用 ∧ DEPRECATED” | 预计可退场一批 | **0 个**，P1 范围必须重定 |

这是整轮复核里最值钱的一页：**计划建立在粗口径上，基线一跑，原来的 P1 前提直接不成立**。如果先按估算删文件，会删到有测试引用的代码。数字差异的根因也很朴素：文件与行数含子包、通配符 `v2_test*.go` 把正规测试 `v2_test.go` 算进去了。原文保留作对照，更正写在方案里。

### 3. 许可证与发布产物

- 复核发现两套许可证规则并存且互相矛盾（按目录分区与按 import 规则冲突）；全仓最终统一为一种许可证，更新了 1667 个 Go 文件与 25 个非 Go 文件的文件头、包元数据、文档与运行时元数据；旧文本归档。
- 许可证检查器原先只看首行，`--apply` 只会前插，导致 116 个文件残留陈旧的重复许可证声明。修法是让检查器能检出重复、原位改写并清理。
- 发布产物原先没有随附许可证：四个语言绑定的包目录各放一份与根 `LICENSE` 逐字节相同的副本并加一致性检查；Android AAR 的方案踩了 AGP 的坑——放在模块资源里的 `META-INF/LICENSE` 在 AGP 8.2.2 的 `syncReleaseLibJars` 阶段被丢弃，最后改在 AAR 构建脚本里用 JDK 的 `jar` 直接注入，且注入必须在计算 SHA256 之前。
- NuGet 只接受 OSI 或 FSF 认可的许可证表达式，`<License>` 元素被改为 `PackageLicenseFile`；但本机没有 .NET SDK，`dotnet pack` 未实跑。
- 版本号假的“最新”：行为破坏性变更已经发生，`VERSION` 却仍是 45.33.0，与已发布的 tag 同名。发版前升到 46.0.0，同步分段常量与四个语言绑定的包元数据；**tag 与 AAR 尚未创建/重建**，下游仍钉着旧版。

### 4. 文档与构建里的“漂移点”

| 漂移 | 表现 |
| --- | --- |
| 安全层数 | Makefile 与发布脚本写“12 层全部生效”，README 写 13 层 |
| 可复现构建 | README 声称可复现，但 `Makefile` 每次构建用 `crypto/rand` 重新生成 ISA，同一提交两次构建产物不同 |
| 导出数量 | 81（后 83）散落在 README、约束文档、AGENTS、索引、CHANGELOG、发版说明等 18 处；修正为“83 是全仓导出数，单文件只有 17 个” |
| 构建入口 | Windows 下 `Makefile` 输出 `.exe`，`make.ps1` 输出 `.dll`；`make e2e` 只找 `.so/.dll/.dylib` 且只编译 Unix 源文件——大概率在 Windows 跑不通（未实跑） |
| 本地共享库过期 | Go 绑定目录里有一份被 `.gitignore` 忽略的旧 DLL，缺新导出符号，真机模式测试报 `undefined reference`；桩模式能过，容易误判 |
| 过期数字 | README 写 C-ABI 层 140 个测试（实际 231 个）；包布局文档停在 2026-08；发布说明停在旧主版本 |
| 仓库卫生 | CHANGELOG 6800 多行，旧 Unreleased 段留在第 5000 行附近，版本标题顺序错乱；18 个本地分支全部已合入；763 个 tag（732 个为 `vN.N.N`） |
| 被禁用的工作流 | `.github/workflows/_disabled/` 留了 10 个旧 workflow，曾因此误提交过一份 `ci.yml` 拷贝 |

### 5. 工程流程上的两条实操教训

1. **提交前自动断言写错 5 次**：许可证行永远匹配不上、`grep` 对以 `+` 开头的匹配串有不同解释、把已暂存误当未暂存、版本号断言漏掉分段常量、期望文件数数错。每次都是先停下查明再继续，没有为了让断言通过而放宽内容；拆提交时按“一类改动一个提交”，计划目录不进入暂存区。
2. **文档回写滞后就会自相矛盾**：修完 KI-001/002 后，发版说明、索引摘要、CHANGELOG 里仍写着“均未修复”；文档里“81 个导出”也要同步成 83。文档回写不是收尾附赠，而是验收的一部分。

## 结果与边界

测试前提再强调一次：全测体系（根模块全量 + 安全模块 + 集成 + e2e dlopen + race + 绑定冒烟 + fuzz + 跨平台构建）本身没有被否定；本次复核补的是现有全测之外的盲区——未被收集的测试文件、演示路径的假成功、未接线的安全模块，以及本地默认环境与 CI 的覆盖差。

### 已修复并有验证

- C-ABI 导出面 81 → 83；公共头文件对全部导出双向覆盖；`gcc -std=c11 -Wall -Wextra -Werror -fsyntax-only` 通过。
- 动态 C 字符串改为按次分配，常量缓存只接受字面量，静态守卫测试通过。
- 工具调用不再伪造成功；无执行器返回 `executor_not_configured`；LLM Guard 接入主链路（默认 observe）；嫌疑分数联动自毁；只读文件工具默认关闭。
- KI-001：`StreamEnd`、完成/出错、实例注销与 `Close` 都能取消上游；4 个新用例通过，四家 adapter 取消传播用假上游验证通过；`CGO_ENABLED=1 go test -race -count=1 ./sdkshared/` 通过。
- KI-002：新增两个带 handle 的 Hybrid 入口，双实例测试、无效 handle 三类错误、旧入口行为固定测试通过；导出面黄金清单、C 头、Kotlin 绑定、bundle 清单与 18 处文档计数同步。
- 许可证统一与头清理：`STRICT=1 bash scripts/license_check.sh` 扫描 1669 项，缺失/不匹配/重复均为 0；四个包目录随附副本与根文件逐字节一致；npm、cargo、Python 打包产物含 LICENSE；AAR 注入经临时目录验证。
- 版本升至 46.0.0，版本守卫测试通过；定向测试（`sdkshared`、`core/memory`、`core/tools`、`scripts/release`）与 `-race` 通过；`go vet`、`go build` 退出码 0。

### 未完成或未实测（如实列出）

- **KI-003 未修复**：取消流式请求会计入 OpenAI 兼容 adapter 的熔断统计；熔断打开条件未做运行时测量。
- 44 个错命名测试文件（约 1.4 万行、1000+ 测试函数）暂缓处理，仍编在生产包里。
- 回调队列容量 256、满时丢弃最旧事件，安全事件 `security.llm_guard.violation` 也走这条队列——丢弃计数未对宿主暴露，是否需要不丢通道未定。
- `core/llm` 拆包只完成 P0 基线；P1 范围因“无引用 ∧ DEPRECATED = 0”需重定；格式基线、lint、超限文件拆分、错误处理治理仍在待办。
- 本机没有 .NET SDK，`dotnet pack` 未实跑；完整 AAR 构建（含 Go 交叉编译）未实跑，只单独验证了许可证注入一步；Android CI 目前构建并校验 arm64 `.so` 符号，Gradle AAR 步骤在 workflow 中是注释状态，未在 CI 实跑。
- v46.0.0 的 tag 与发布产物尚未生成，下游仍钉旧版 AAR。
- `make e2e` 在 Windows 上是否能跑通仅按脚本逻辑推断，未实跑；Go 绑定真机模式因旧 DLL 仍不可用。
- 复核修复后的改动当时留在工作区/未合并分支上，尚未推送。

## 踩坑清单（速查）

| 现象 | 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 本地命令显示通过，但全测里的 C-ABI 层没被编译 | 本机默认 `CGO_ENABLED=0`；`make test` 只跑两个目标，不代表全测 | 用 CI 口径或显式 `CGO_ENABLED=1 go test -race` + e2e；补全测试入口 |
| 1000+ 个测试函数从未运行 | 文件名少了 `_test.go` 后缀 | 重命名并实跑；暂缓时登记数字与原因 |
| 工具调用返回成功但无实际动作 | demo 实现与生产入口共用返回结构 | 缺执行器明确失败；真实 executor 注入 |
| 安全模块存在但不生效 | 组件未接入主链路、开关只设标志 | 主链路调用 + 事件 + 联动测试 |
| 外部 C 调用方链接不上 | 36 个导出无公共头声明 | 反向契约测试 + C 编译器冒烟 |
| 内存持续增长 | 动态错误文本进永久常量缓存 | 按次分配 + 静态守卫“只接受字面量” |
| 多实例请求走错凭据 | 无 handle 入口取“最后注册实例” | 新增加 handle 入口；旧入口标明单实例；黄金清单同步 |
| 停止流式生成后 goroutine 泄漏 | 上游绑定 `Background`、搬运无 select、结束只删表 | 每流 ctx、统一收尾、channel 关闭、Timer 复用 |
| 频繁取消后 30 秒全失败 | 取消被熔断器计为失败 | 取消前先判断 `ctx.Err()`；`IsSuccessful` 排除取消（未实施） |
| 头部许可证重复/发布包缺许可证 | 检查器只看首行；AGP 丢模块资源 | 检查器检出重复；构建脚本注入并做字节一致性检查 |

## 收获

大仓里最危险的不是报错，而是“看起来都对”：

- **测试绿灯是覆盖率的函数**，不是功能正确的证明——先把关键层真的编进去、真的跑到。
- **契约要双向测**——既有“声明必须实现”，也要“实现必须有声明”；计数与清单从守卫测试派生，不靠人同步 18 处文档。
- **生命周期要有明确所有权**——每个流一个取消入口、每条路径统一收尾；取消不是失败，不能与上游故障共用熔断计数。
- **先量基线再定计划**——粗口径估算能让整个 P1 的前提不成立；数字、口径、例外都要写进文档。
- **未实测就是未实测**——把“已验证、有测试”和“读代码推断、待实跑”分开写，交付才可信。
