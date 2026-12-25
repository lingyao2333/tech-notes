# Skills 共享复盘与踩坑：加载器、热重载与演化晋升

> 日期：2026-12-25 ｜ 标签：Agent、Skill、SkillLoader、热重载、演化、RSI、Data-RSI、复盘

## 问题

“Skill 共享”听起来像“把技能文件放到一个目录，所有 Agent 都能用”。落到工程上至少有四个问题：

- **Schema 是什么**：一个 skill 包含名称、版本、描述、提示词、工具绑定、输入 schema、权限、来源，哪些字段是必填？
- **怎么加载**：启动加载还是热重载？坏文件是拒绝整个目录还是部分替换？同名 skill/工具冲突怎么处理？
- **怎么共享**：Team 里的 `Skills []string`、`SkillLoader` 的 `Skill`、`evolve` 的 `SkillCandidate` 是不是同一套东西？
- **怎么演化**：从 trace 提炼候选、评分、接收、晋升，最后有没有真的写进 live skill 集合？谁审核？失败能否回滚？

本文复盘端侧 AI 基座 `core/skills`、`core/skills/evolve`、`core/skills/evolve/miner` 以及 `core/tools` 里 `create_skill` / `optimize_skill` 的实现。文中区分 **【项目事实】** 与 **【通用归纳】**；本次以代码阅读与测试文件核对为主，未重新跑全量测试。

系列总览见 [Agent 开发复盘与踩坑](Agent开发复盘与踩坑.md)；相关：[Agent Team 复盘与踩坑](AgentTeam复盘与踩坑.md)、[Tools 共享复盘与踩坑](Tools共享复盘与踩坑.md)、[RSI 复盘与踩坑](RSI复盘与踩坑.md)、[知识库与 Skill 投毒防护复盘](知识库与Skill投毒防护复盘.md)。

## 零、三套 Skill 模型并不相通

【项目事实】仓库里至少有三种“skill”形态：

| 形态 | 定义位置 | 字段 | 用途 |
| --- | --- | --- | --- |
| `skills.Skill` | `core/skills/loader.go` | `Name`、`Version`、`Description`、`Tools []ToolDefinition`、`Instructions`、`Metadata` | YAML/JSON 文件加载，给 Agent 提供指令与工具声明 |
| `evolve.SkillCandidate` | `core/skills/evolve/evolve.go` | `ID`、`Name`、`Description`、`Steps`、`Source`、`Confidence`、`Status`、`Score`、`Tags` | 从 trace 提炼的演化候选，经过 Validate/Promote |
| Team 的 `Skills []string` | `core/team/types.go` | 仅字符串列表 | 任务/Agent 的技能标签，用于 `GetBySkill` 匹配 |

三者之间没有转换器或统一注册表：

- `SkillLoader` 加载出的 skill 不会进入 Team 的 `GetBySkill`；
- Team 的 `Skills` 不会触发 `SkillLoader` 加载；
- `evolve` 的 `Promote` 默认 no-op，不会写入 `SkillLoader` 目录；
- 内置工具 `create_skill` / `optimize_skill` 写出的 YAML 字段是 `name/description/command`，与 `SkillLoader` 的 `instructions/tools` **不是同一个 schema**。

【通用归纳】

- 一个系统只能有一个 Skill 事实源：统一 schema、统一注册表、统一加载/校验/权限；
- 如果确实需要“任务标签”和“可执行 skill”两层，要显式命名（如 `SkillTag` vs `SkillSpec`）并提供解析器；
- 演化候选、加载器条目、任务标签之间的转换必须是显式、可测试的。

## 一、SkillLoader：热加载与覆盖

### 1. 加载流程

【项目事实】`NewSkillLoader(skillsPath, autoReload)`：

- `autoReload=true` 时用 `fsnotify` 监听 `skillsPath`（只监听根目录，不递归）；只关心 `.yaml/.yml/.json` 的 Write/Create/Remove/Rename；500ms 防抖后调用 `Reload()`；
- `LoadAll`：`os.ReadDir(skillsPath)`；目录不存在时返回空列表并清空内存；跳过子目录与非 YAML/JSON 文件；
- 每个文件 `loadSkillFile`：`yaml.Unmarshal` 到 `skillFile`，把 `Tools[].InputSchema` 用 `json.Marshal` 转成 `json.RawMessage`；
- 单个文件失败会 `errs = append(...)` 后继续加载其他文件；最后在锁内**整体替换** `skills` map 与 `tools` 切片，返回 `errors.Join(errs...)`；
- `LoadSkill(name)` / `GetSkill(name)` 找不到时返回 `nil, nil`（不是 `ErrNotFound`）；`ListSkills` 返回名字列表；`GetTools` 直接返回内部 `tools` 切片；`Reload` 调 `LoadAll` 并忽略结果列表；
- `Stop()` 关闭 `stopChan`；没有 `sync.Once`，重复调用会 panic；watcher goroutine 在 `stopChan` 关闭后退出并关闭 watcher。

### 2. 覆盖与冲突

【项目事实】

- 同名 skill：`newSkills[skill.Name] = skill`，**后加载的覆盖先加载的**，没有报错或版本比较；文件遍历顺序由 `os.ReadDir` 决定（按文件名排序），所以覆盖结果至少是可预测的“按文件名后者胜”，但语义不明确；
- 同名 tool：`newTools = append(newTools, skill.Tools...)`，不同 skill 下同名工具会重复出现，没有去重，也没有“哪个 skill 拥有该工具”的来源标记；
- 坏文件：`LoadAll` 会跳过坏文件，但**仍用剩余文件整体替换内存中的 skills/tools**；如果某个原本正常的 skill 文件临时写坏，热加载后它会从内存消失，而错误只通过返回值返回（watcher 路径只打日志）；
- 空字段：`Name` 为空、`Version` 为空、`Tools` 为空、`Instructions` 为空都不会被拒绝；`loadSkillFile` 不做 schema 校验；
- `GetTools` 返回内部切片，调用方若修改会影响 loader 内部状态；
- `LoadSkill` 返回 `nil, nil`，调用方若直接解引用会 panic，或误以为“没有技能”是正常情况。

### 3. 运行时创建/优化 skill

【项目事实】`core/tools/builtin.go` 的 `CreateSkill` / `OptimizeSkill`：

- 参数是 `{"content": "<yaml>"}`；`validateSkillYaml` 只解析 `name`、`description`、`command` 三个字段，要求非空；
- `saveSkill(name, content)` 写到 `filepath.Join(bt.workDir, "skills", name+".yaml")`，`os.MkdirAll` + `os.WriteFile`；
- **`name` 来自 YAML 内容，没有做路径字符清洗**：如果 `name` 含 `../` 或绝对路径片段，`filepath.Join` 可能把文件写到 `skills` 目录之外（取决于平台/输入）；
- `validateSkillYaml` 要求 `command` 字段，但 `SkillLoader` 读取的是 `instructions` 与 `tools`；`create_skill` 写出的文件不一定能被 `SkillLoader` 正确消费；
- `create_skill` / `optimize_skill` 由 `BuiltinTools.registerTools()` 注册进 AgentLoop；如果同时开了 SkillLoader 热加载且目录相同，运行时可写目录 + 自动加载 = 未经审核的 skill 自动进入 live 集合；
- `BuiltinToolsPlugin` 也把这两个工具挂到 AppContext；`FileToolPlugin` 不包含它们（受限环境可用）。

【通用归纳】

- SkillLoader 要做 schema 校验、必填字段校验、版本校验、工具 schema 校验；坏文件应进隔离区而不是部分替换；
- 同名 skill/tool 必须有确定策略（拒绝、按版本选择或显式覆盖），并记录来源/哈希；
- 热加载应是原子快照替换，失败时保留上一份可用快照；
- 运行时创建/优化 skill 必须：路径清洗（拒绝 `/`、`\`、`..`、绝对路径）、审批、签名/白名单、审核后才能进入 live；
- 写出的 YAML 必须与加载器同一 schema，并有 round-trip 测试（create → load → execute）。

## 二、Team 里的 Skills：只有标签，没有能力

【项目事实】

- `Agent.Skills []string`、`Task.Skills []string`、`SpawnConfig.Skills []string`、`SpawnProfile.Tools []string`；
- `BusinessAgentRegistry.GetBySkill(skill)`：遍历 `agent.Skills`，字符串相等即匹配；
- `OrchestratorGraph.NodeExecute`：对任务 `Skills` 逐个查 `GetBySkill`，取第一个匹配的 Agent；没有匹配就回退 `businessAgents[0]`；
- `FromV16Profile`：`Skills: p.Spec.Tools`，把工具名当技能名；`FromV16ProfileToDojoSpawn`：把 `p.Spec.Tools` 放进 `DojoSpawnProfile.Tools`，但 `SpawnProfile.Tools` 只被存进 handle，不绑定到 AgentLoop；
- `DynamicRoleAssigner`：按 `RequiredSkills` 与 `AgentProfile.Skills` 的字符串匹配打分（0.6 权重），不查 SkillLoader，也不查工具注册表；
- `TaskAgentRunner`：`SpawnTaskAgentFromV16Profile` 创建的 runner 只包装 handle + `chatFunc`，没有从 skill/tool 绑定构造 AgentLoop；`chatFunc` 为空时默认 echo。

【通用归纳】

- Team 的 `Skills` 只能作为“能力需求标签”，执行前必须解析成可执行的 skill/tool；找不到应报错，不能回退到第一个 Agent 裸跑；
- Skill 需要绑定工具、权限、资源与版本；只共享名字不叫共享能力；
- `spec.tools` 与 `spec.skills` 不要互相映射；如果旧配置只有 tools，应在加载时显式转换为“工具权限”而不是技能名；
- Team、SkillLoader、ToolRegistry 三者应通过一个 `CapabilityResolver` 连接：`task.skill → skill spec → tool bindings + permissions → agent loop`。

## 三、evolve：从 trace 到候选

【项目事实】`core/skills/evolve` 是一个独立的闭环学习引擎，设计目标是“观察成功/失败执行 → 提取可复用候选 → 校验 → 晋升”：

```text
trace → ObserveExecution → SkillCandidate
      → ValidateSkill(score 0..1) → Acceptor
      → Promoter → live skill
```

关键实现：

- `SkillCandidate`：`ID/Name/Description/Steps/Source/Confidence/Status/Score/Tags`；`Source` 有 `user_correction`、`auto_generated`、`error_recovery`、`promoted`；`Status` 有 `pending/accepted/rejected/promoted`；
- `Fingerprint()`：对 `Name + "\0" + Steps...` 做 SHA-256；**不包含 Description、工具绑定、版本、权限**；
- `Manager`：
  - `Observe` 调 `Evolver.ObserveExecution`；候选补 ID/时间/默认 pending；已存在 fingerprint 时 confidence +0.05（上限 1.0）、`Duplicates++`，不新增；
  - `Validate` 调 `Evolver.ValidateSkill`，**忽略返回的 `passed` bool**，只取 score；由 `Acceptor`（默认 `score >= 0.7`）决定 accepted/rejected；
  - `Promote` 要求候选状态为 `accepted`；调用 `PromoterFunc`；成功后状态改 `promoted`、写 `PromotedAt`、`history`、`Promoted++`；
  - `SetEvolver` 替换 evolver 并清空 candidates/history/stats/idCounter；
  - `Manager` 并发安全；`Candidates()` 返回按 `ObservedAt` 倒序的副本；`History` 返回副本；
- 默认 `defaultPromoter` 是 no-op，直接返回 nil；README 明确说“生产必须用 `WithPromoter` 注入落盘/loader/registry 逻辑”；
- 17 个单测覆盖：Observe 注册/去重/错误传播、Validate 接受/拒绝/未知 fingerprint、Promote 需 accepted/成功/自定义 promoter/错误、ValidateAll、自定义 acceptor、Candidate/Candidates 排序、History、Fingerprint 稳定、并发、trace tool 列表标注。

【项目事实】`auto_tune.go` 在 `Manager` 上暴露 C-ABI 风格的 AutoTune API：

- `GetAutoTuneSuggestions(ctx, jsonRequest)`：解析 `Domain/Limit/MinConfidence/AcceptedIDs`；limit 默认 10、上限 100；从 `Candidates()` 过滤 `AcceptedIDs`、confidence、domain，返回 `Suggestion`（不含 κ 字段，κ 在 MemoryEntry.Metadata["rsi_signature"]）；
- `AcceptSuggestion(ctx, jsonRequest)`：按 suggestion ID 找候选；已 promoted 则幂等返回 OK；pending 先 `Validate`；要求 accepted 后 `Promote`；错误用 JSON envelope（`ok:false, error_code, error_message`）返回，便于 C-ABI 解析；
- 统计：`TotalCandidates/AcceptedCount/RejectedCount/RequestCount`；`Stats` 在成功/错误 envelope 中保持形状一致。

【通用归纳】

- 演化引擎与加载器解耦是合理的（构建隔离、可替换 miner/promoter），但**默认 Promoter 绝不能静默成功**：要么强制要求配置，要么在 `Promote` 时返回 `ErrPromoterNotConfigured`；
- `promoted` 状态只能在真实副作用（写文件/注册表/热加载/审计）成功后设置；Promoter 必须幂等；
- 指纹应覆盖影响行为的字段（步骤、工具绑定、版本、权限、描述），否则“同名不同实现”会被误判重复；
- `ValidateSkill` 的 `passed` 与 `Acceptor` 的阈值是两层策略，必须在接口文档与指标里写清，避免调用方误以为 `passed` 生效；
- 自动生成的 skill 进入 live 前应有人工/策略审核、签名/来源标记；不能只靠一个 0.7 分阈值。

## 四、Data-RSI：8 阶段流水线与 L1 边界

【项目事实】`core/skills/evolve/miner` 实现了 L1 Data-RSI 算子链（MetaRSI-v1 式 12）：

```text
ℰ Execute → Extract → 𝒫 Propose → Direct → Δ → AdvGen → 𝒞_cand → Gate → 𝒟′
```

- `LLMMiner`：Operator 与 Anchor 用同一个 `LLMAdapter`（无外部教师）；Operator 看完整 trace 提议候选；Anchor 只看候选做独立重评（输入隔离）；`DeltaThreshold` 默认 0.30，`MaxCandidates` 默认 5；
- `ValidateSkill`：Operator 评分 + Anchor 评分；`passed = op>=0.5 && anchor>=0.5 && |Δ|<deltaThreshold`；`score = mean(op, anchor)`；
- `Pipeline.Run`：
  - Extract 只丢弃 `Tool == ""` 的 trace（失败步骤保留，作为负向信号）；
  - 对每个候选做 Operator/Anchor 评分；`Δ > threshold` 时标记 `IsAdversarial`（AdvGen 触发计数），但代码中**只是标记，并没有真正生成对抗变体**（字段 `IsAdversarial` 用于 κ_d 加分）；
  - 构建 4 维 κ：Knowledge=mean、Reasoning=1-|Δ|、Verification=Anchor、Distractor=Anchor（adversarial 时 +0.1）；全零签名直接短路（`SignatureEmpty++`）；
  - `Gate` 默认 `NoOpGuard`（生产应传 GT 风格 guard）；`Promoter` 默认 `NoOpPromoter`（只计数，不写 live skill）；
  - 写入 `MemoryEntry`：ID 为 `memory:rsi:<sha256(fingerprint)[:16]>`，Metadata 写 `rsi_signature/rsi_source/rsi_pipeline/rsi_delta`，`Source="rsi_pipeline_v1.1"`；先 `memory.ValidateNamespace` 校验，再 `p.store.Store(ctx, entry)`；
  - Promoter 失败只 `PromoterErrors++`，**不回滚已写入的 MemoryEntry**（注释说 entry 仍有数据价值）；
- 边界声明：L1 只写数据态 `𝒟`，不改权重、系统提示、内置工具、skills、MCP 挂载；`data_promoter.go` 负责严格晋升（复杂度预算、严格改进、4 项接收约束）；`NoOpGuard/NoOpPromoter` 只是测试/沙箱默认，生产要替换。

【项目事实】需要特别核对的两个断点：

1. **`Pipeline.Run` 直接调用 `p.store.Store(ctx, entry)`，没有走 `WritePipeline`**。如果生产 `MemoryStore` 本身不包作用域门禁、守卫、去重，RSI L1 的写入会绕过记忆写入链路；`buildMemoryEntry` 也没有显式设置 `TrustStatus` / `RiskScore` / 作用域字段。需要确认生产装配是否把 store 包成带管线的实现，否则“走既有 7 层反投毒链路”的说法不成立；
2. **`LLMMiner.ValidateSkill` 的 `passed` 与 `Manager` 默认 Acceptor 阈值不一致**：前者是 op/anchor>=0.5 且 Δ<0.3，后者是 `score >= 0.7`；`Manager` 忽略 `passed`，只看 score。调用方如果按 `passed` 理解“通过”，会与最终 accepted 结果不一致。

【通用归纳】

- 任何自动写入（RSI/演化/反思）都必须走统一写入管线：作用域、信任状态、去重、审计、可回滚；
- “只写数据态”的不变式要由测试强制（黑名单 import/写入面检查），不能只写在注释；
- 默认 NoOp Guard/Promoter 只能用于测试/沙箱；生产装配必须 fail-fast 或显式标注实验性；
- 评分/晋升阈值要统一或明确分层：miner 分数 → acceptor → data promoter 的严格门，每一层都要有指标；
- AdvGen 标记与真正对抗生成要区分；如果只标记，κ_d 的加分依据不充分。

## 五、测试覆盖与缺口

【项目事实】

| 包/文件 | 测试覆盖 | 缺口 |
| --- | --- | --- |
| `core/skills/loader.go` | 未见独立 `loader_test.go`（当前目录只有 loader.go） | 加载、热重载、坏文件、同名覆盖、schema 校验、Stop 幂等均无测试 |
| `core/skills/evolve` | 17 个测试（README 记录）：Observe/Validate/Promote/去重/并发/统计等 | 默认 Promoter no-op 的“假晋升”没有断言；与 SkillLoader 的集成无测试 |
| `core/skills/evolve/miner` | `data_pipeline_test.go`、`learning_signature_test.go`、`llm_miner_test.go`、`llm_miner_stats_test.go`、`cycle_l1_boundary_test.go` | 与真实 MemoryStore/WritePipeline 的集成、TrustStatus/作用域、生产 Guard/Promoter 接线测试不足 |
| `core/tools/builtin.go` | `builtin_test.go`、`builtin_meta_test.go` 等 | `create_skill`/`optimize_skill` 与 SkillLoader 的 schema round-trip、路径穿越测试未见 |
| `core/team` | 大量单测 + 集成测试 | Team `Skills` 与 SkillLoader 的连通性无测试 |

【通用归纳】

- 加载器是安全边界，必须有：schema 校验、坏文件隔离、同名冲突、热重载原子性、Stop 幂等、路径清洗测试；
- 演化链路必须有端到端测试：trace → candidate → validate → promote → loader/registry 可见 → 可回滚；
- 对“默认 no-op”的组件，测试应断言“未配置时明确失败”，而不是“调用成功”；
- 对“数据态写入”做集成测试，确认走的是生产写入管线，而不是裸 Store。

## 六、踩坑清单（速查）

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 三套 Skill 模型不互通 | `SkillLoader`、`evolve.SkillCandidate`、Team `Skills []string` 各自一套 | 统一 schema/注册表；显式转换器；能力解析 |
| 热加载部分替换 | 单文件失败仍用剩余文件整体替换内存 | 失败保留上一份快照；坏文件隔离；原子切换 |
| 同名 skill 静默覆盖 | map 赋值后加载覆盖先加载 | 冲突报错/版本选择/显式覆盖策略 |
| 同名 tool 重复 | `newTools = append(...)` 不去重 | 按名称去重并记录来源 skill |
| `LoadSkill` 返回 nil,nil | 找不到不是 error | 返回 `ErrNotFound`；调用方显式处理 |
| `GetTools` 暴露内部切片 | 调用方修改影响 loader | 返回副本 |
| `Stop` 重复调用 panic | `close(stopChan)` 无 Once | `sync.Once`；幂等 Stop |
| watcher 只监听根目录 | 子目录 skill 变更不触发 | 递归监听或文档写明 |
| 无 schema 校验 | 空 name/version/instructions 也加载 | 必填字段、版本、工具 schema 校验 |
| create_skill schema 不一致 | 写 `command`，loader 读 `instructions/tools` | 统一 schema；round-trip 测试 |
| create_skill 路径未清洗 | `name` 直接拼路径，可能穿越 | 拒绝 `/`、`\`、`..`、绝对路径；限制在 skills 目录 |
| 运行时创建自动生效 | 可写目录 + 热加载，未经审核 | 审批/签名/白名单；先隔离再审核 |
| Team skills 只是标签 | `GetBySkill` 字符串匹配；`FromV16Profile` 把 tools 映射成 Skills | 任务→skill→tool 解析；缺失报错；不要混用 tools/skills |
| Task 执行丢工具 | `NodeExecute` 新建仅带 LLMAdapter 的 loop | 传入共享 ToolRegistry/权限/审批/护栏 |
| Evolve 默认 Promoter no-op | 状态变 promoted，但未写磁盘/loader | 强制 Promoter；未配置报错；副作用成功后才改状态 |
| 指纹字段不全 | 只看 name+steps，忽略工具/版本/权限 | 扩展指纹字段；版本化 |
| `passed` 被忽略 | miner 返回 passed，Manager 只看 score | 文档/指标写清两层阈值；统一或显式分层 |
| RSI 直写 Store | `Pipeline.Run` 调 `store.Store`，绕过 WritePipeline | 走统一写入管线；校验作用域/信任/去重 |
| NoOpGuard/Promoter 默认 | 生产忘配就“全通过/假晋升” | 生产装配 fail-fast；默认仅测试/沙箱 |
| Promoter 失败不回滚 MemoryEntry | 只计数 `PromoterErrors` | 明确数据与 live skill 的边界；可补偿/重试 |
| AdvGen 只标记不生成 | `IsAdversarial=true` 但无对抗变体 | 实现真正 AdvGen 或去掉 κ_d 加分依据 |

## 七、修复顺序与验收建议

1. **统一 Skill 模型**：定义唯一 `SkillSpec`（name/version/description/instructions/tools/input_schema/permissions/source/hash），让 SkillLoader、Team、evolve、create_skill 都对齐；
2. **修加载器**：schema 校验、原子快照、坏文件隔离、同名冲突策略、Stop 幂等、GetTools 副本、`ErrNotFound`；
3. **修运行时创建**：路径清洗、审批、签名/白名单、写后校验、与 loader 目录/格式一致；
4. **修演化晋升**：强制 Promoter、幂等落盘、状态在副作用成功后更新、指纹覆盖行为字段、审核/签名；
5. **修 RSI 写入**：走 WritePipeline；确认 TrustStatus/作用域；生产替换 NoOpGuard/Promoter；
6. **打通 Team 能力解析**：Task skill → SkillSpec → Tool bindings → AgentLoop（共享 Registry + per-agent 权限）。

验收标准：

- 一个 skill 从 YAML 加载、被 Team 任务匹配、解析出工具并执行，全链路可追踪；
- 坏文件、同名冲突、路径穿越、重复 Stop、并发热加载都有测试且行为确定；
- `Promote` 返回成功时，live skill 集合/磁盘/注册表确实可见；失败时状态不变；
- RSI L1 写入的 MemoryEntry 能在生产写入管线中查到作用域、信任状态、去重与审计；
- 生产装配中不存在默认 NoOpGuard/NoOpPromoter 静默生效。

## 八、边界

- 本文基于 `core/skills`、`core/skills/evolve`、`core/skills/evolve/miner`、`core/tools/builtin.go` 与 `core/team` 的代码阅读，未重新运行测试；具体行为以实际执行为准。
- `SkillLoader` 当前目录未见独立测试文件；不排除仓库其他位置有覆盖，本文按可见文件记录。
- `data_pipeline` 的 Gate/Promoter 生产接线在 `core/agent/self_improve/data_promoter.go` 等位置，本文只核对了默认 NoOp 与 Pipeline 调用点；具体生产装配需以实际注入代码为准。
- `create_skill` 路径穿越为代码层风险判断（`filepath.Join` 未清洗 `name`），未做实际利用验证；建议补安全测试确认。
- `AdvGen` 在 `data_pipeline.go` 中只看到标记与计数，未看到对抗变体生成实现；若仓库其他文件有实现，以实际代码为准。
