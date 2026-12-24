# 端侧 AI 助手复盘：Android 原生、端侧推理与隐私边界的踩坑记录

> 日期：2026-12-24 ｜ 标签：Android、Kotlin、Jetpack Compose、端侧推理、llama.cpp、JNI、SQLCipher、Keystore、JNA、C-ABI、隐私

## 问题

这是一个面向个人的端侧 AI 助手：数据默认留在设备本地，支持工作 / 生活 / 私密多重人格，记忆本地加密，端侧模型本地推理，云端模型由用户自填端点与密钥直连（BYO），PRIVATE 人格强制只走本地。

产品目标很清晰，但“在手机上把端侧 AI 跑起来”比想象中难得多：

- **端侧推理链长**：CMake/NDK → JNI → llama.cpp/ggml → CPU backend → 模型加载 → 采样 → 多模态/ASR 槽位切换，任何一层错都表现为崩溃、乱码、复读或“看起来加载成功但没推理”；
- **跨仓库契约多**：Android 应用通过 JNA 调基座 SDK 的 C-ABI；SDK 的参数、JSON 字段、枚举命名一旦漂移，生产路径可能直接走到 mock 而不自知；
- **隐私是结构性承诺**：PRIVATE 密钥缺失、同步过滤漏掉、擦除少删一行，都会让“数据不出设备”变成口号；
- **真实闭环很远**：功能模块存在、单测全绿，不等于用户能从入口点到、能真的收到一条中文回复；文档、路由、DI、模拟器配置都可能制造“假闭环”；
- **测试基建本身有坑**：instrumented 卸载测试包、模拟器存储 5.8GB、AVD 临时 userdata、Hilt/KSP 增量假绿、`install -r` 静默失败。

本文按 Android 端项目（20 个 module：12 core + 7 feature + app，minSdk 33 / compileSdk 35 / JDK 17）的演进过程复盘，重点记录那些“看起来正常但实际坏了”的坑，以及最终形成的守卫。

## 系统轮廓与关键边界

```mermaid
flowchart TB
    UI["UI 层：Jetpack Compose<br/>Chat / Settings / Memory / Persona"] --> VM[ViewModel + Repository]
    VM --> ROUTER["推理路由<br/>本地 / 云端 BYO / 缓存；PRIVATE + 断网强制本地"]
    VM --> MEM["记忆：Room + SQLCipher<br/>字段加密 + 人格作用域"]
    VM --> PERS["人格：MASTER / WORK / LIFE / PRIVATE<br/>画像、迁移、独立密钥"]
    ROUTER --> BASE["端侧 AI 基座 SDK（JNA / C-ABI）"]
    ROUTER --> LOCAL["端侧推理模块<br/>llama.cpp + JNI + ggml CPU"]
    ROUTER --> CLOUD["云端直连 BYO<br/>用户 BaseURL / 模型名 / 密钥（Keystore）"]
    LOCAL --> MODEL["Qwen3.5-0.8B Q4_K_M（508MiB）<br/>+ 视觉投影器（198MiB）"]
    LOCAL --> ASR["语音 ASR 包（按需换入）"]
    PERS --> MEM
    MEM --> CRYPTO["整库 SQLCipher + 字段级 AES-GCM<br/>PRIVATE 独立 IKM"]
    UI --> PLUGIN["插件 SPI<br/>ed25519 manifest + 摘要完整性"]
    PLUGIN --> BASE
```

几条贯穿全项目的边界：

1. **基座 vs 应用**：通用能力（Agent Runtime、C-ABI、模型调度策略、RSI）在基座；业务规则、人格模型、记忆作用域、加密与产品交互在应用。边界靠文档与接口契约固定，不靠“随手加一个字段”。
2. **本地优先**：默认离线可用；云端是可选增强（用户显式启用，密钥只存本机 Keystore）。
3. **PRIVATE 是硬约束**：路由层与 provider 层双重拦截，PRIVATE 永远不出设备；同步 / 导出强制排除 PRIVATE 与污染记忆。
4. **三端原生**：Android 已落地；iOS 骨架约 16 个 Swift 文件 / 1862 行、无 xcodebuild 记录；HarmonyOS 仅 README；桌面端为空。这是文章末尾如实陈述的边界，不把骨架说成完成。

## 一、假闭环：模块都在，用户就是走不到

### 1. 设置页是 dead route

设置页的数据层与 UI 已全部落地，但主界面抽屉里的“设置”按钮误绑到登录回调，`composable("settings")` 路由没有任何入口。用户看到的不是某个功能失败，而是**根本进不到设置页**；这类问题单测发现不了，只有从登录后的真实点击路径走一遍才能发现。

修复是纯接线：抽屉按钮改为打开设置 → 导航图透传回调 → 注册 destination。修复后的验收必须包含模拟器真实点击截图，而不是只跑 ViewModel 单测。

### 2. 适配器存在但没被引用

推理路由长期还是 3 条硬编码规则；转接基座决策的 `InferenceRouterDualModelAdapter` 文件已经写好、单测也有，但 `InferenceRouter` 与 DI 从未引用它。结论：**“写了适配器 + 单测过”不等于生产路径用了它**。

修复时把 adapter / 决策客户端真正注入 `InferenceRouter`，同时解决同步/异步签名差异，并且保留 PRIVATE / 断网的本地硬约束（基座决策不能放宽这两条），异常时回落本地启发式。

### 3. 默认后端是 MOCK，JNA 是 dead code

跨仓联调早期最危险的一次盘点：应用端 `Factory` 默认后端是 `MOCK`，真实 JNA wrapper 因为签名漂移在生产路径根本不被调用；所谓“切真 JNA”只是写的代码，实际从未跑过 emulator。大量单测全绿，测的是 mock 路径。

### 4. 假成功与占位

- 无模型且无云端时，聊天会回落基座 `AgentRun` 的 echo 占位（回显输入）；后来在聊天页加三态横幅如实提示“当前为占位服务回答”，并把“根治”留给真实 provider 或引导模型导入。
- 设置页“清空数据”、输入栏 emoji 按钮等 `onClick` 是 TODO；外部插件验签公钥是 64 个 `0`（fail-closed，任何外部插件必验签失败）；联系人分析器三家 provider 全部 `available()=false`，只有手动填写可用。

**教训**：对一个功能，“存在”与“主链路可达”是两件事。验收必须从真实用户入口走到结果，并显式标注哪些是占位；单测覆盖 mock 只能证明 mock 对。

## 二、跨仓库 C-ABI 契约：类型系统救不了你

应用通过 JNA 声明 C-ABI 函数，基座是 Go 编译出来的共享库。联调盘点时一次查出多类 P0 级漂移：

| 漂移 | 基座实际 | 应用声明 / 期望 | 后果 |
| --- | --- | --- | --- |
| 参数个数与语义 | `(handle, inputJSON)` 两参 | `(handle, query, personaJson, cloudEnabled, isOffline, requiresMemory, requiresTools)` 八参 | 切真 JNA 立即 segfault |
| 响应 JSON 字段 | `should_delegate / strategy / confidence / reason / fallback_rule / … / mode` | `strategy / reason / privacyLevel / complexity` | 反序列化失败或字段恒 null，回退 |
| 枚举命名 | `local_first / local_only / cloud_first`（snake_case） | `LocalFirst / LocalOnly / CloudFirst`（PascalCase） | `when` 永远落 `else`，策略恒为 `HYBRID_AUTO` |
| 记忆返回字段 | `entry_id` | `entry_uuid` | 检索结果恒空 |
| 导出计数 | 70 → 78 → 81 → 83 演进 | 文档/README/绑定各自维护 | 计数漂移，契约面不可信 |

最终收敛到三条纪律：

1. **JSON 单参契约**：跨语言边界传 JSON 字符串，不把结构体拆成十几个位置参数；字段与枚举以基座契约为准（推荐改应用侧，少改基座）。
2. **单一事实源**：C-ABI 导出面以契约测试的黄金清单为准，应用构建链自动执行 `checkJnaContractAlign`（对齐检查，缺失告警）与 AAR SHA256 校验（不一致直接 fail）。
3. **双向验收**：不仅检查“头文件声明的符号存在”，也检查“Go 导出都有声明”；应用侧补 JNA 真调用 emulator 用例，不再用 mock 代替跨语言调用。

**教训**：跨语言没有编译期类型检查，只有运行时崩溃或静默失败；契约漂移不会自己变好，必须有自动对齐检查 + 真实调用测试。

## 三、隐私与加密：危险的不是攻击，是静默降级

### 1. 密钥缺失时“退回共享密钥”

PRIVATE 人格最初与普通记忆共用同一套加密密钥；更严重的是，`MemoryCrypto` 在 PRIVATE 独立密钥未就绪时**静默退化**到共享 v2 算法，`decryptIfNeeded` 缺密钥时返回密文原文。这不会报错，却把“私密保险箱”变成了普通抽屉。

修复原则：**安全路径 fail-closed**——缺独立密钥时显式抛错，不降级、不回显密文；PRIVATE 使用独立 32 字节 IKM（`v3.` 密文格式），私钥写入走文件加密存储并提供 3 次重试；同步 / 导出路径 `listForSync` 强制排除 PRIVATE 与 TAINTED，生产侧再加一层过滤。

### 2. 迁移与擦除只删了一半

- 迁移旧数据时把 PRIVATE 的 32B 全零公钥置为 `null`，但人格初始化要求 PRIVATE 公钥非空，导致**后续每次读取都抛异常**；修复为删除非法行，由人格创建流程重建真 keypair。
- “擦除人格”只清了记忆表，没删人格行与 PRIVATE 私钥文件；审计 key 用毫秒时间戳，同毫秒多次操作会互相覆盖。修复为同时删人格行 + 清理私钥（多绑定删除器）+ 审计 key 加随机/纳秒后缀。
- 记忆管理“清空当前人格”把人格画像也删了，与 UI 文案不符；修复为 `keepProfile=true`，DAO 排除 `profile.` 前缀。
- 编辑记忆时 `update` 把 `transaction_time` 改为当前时间，等于每次编辑都重置衰减与排序；修复为不改 `transaction_time`。
- 对话记忆 key 用毫秒时间戳，同毫秒会覆盖；去重窗口 50 与上限 200 不一致；修复为 key 加进程内唯一后缀、窗口对齐 200。
- LoRA / 用户模型可静默改绑到其他人格；超限裁剪只丢索引不删磁盘文件；修复为拒绝改绑 + 裁剪时删文件并清理映射。

### 3. 只有 release 包才暴露的崩溃

`AndroidKeystoreKeyWrapper.generateMasterKey()` 构造了 `KeyGenParameterSpec` 却从未调用 `keyGen.init(builder.build())`。debug / 模拟器走软件回退实现，一路正常；**release 包（非 debuggable，走 Keystore 分支）首次启动必崩**。这说明只在 debug 上回归不能证明发布包可用。

### 4. 用户视角的 PRIVATE 误判

开启云同步后切 PRIVATE 人格，确认弹窗写着“需先关闭云同步”，点确认后仍停在原人格——看起来像“PRIVATE 坏了”，实际是产品约束与交互表达不清。回归清单里专门写明：先关云同步再验 PRIVATE，并在文档里解释交互原因，避免后续同学误判。

**教训**：隐私与安全逻辑不能有“降级可跑”的默认值；错误要早暴露、大声报错。发布变体（release）必须单独跑一遍真实启动路径。

## 四、插件 SPI 与 JNI：跨边界每个假设都要验证

- **公钥全零占位**：插件 manifest 验签用 ed25519，pin 的公钥是 64 个 0，导致任何外部插件必失败（内置不受影响）。后来生成正式密钥对、公钥 pin 进应用、私钥放 gitignored 目录，并补了签名脚本（keygen / sign）。
- **模拟器缺 Ed25519 JCA provider**：相关仪器测试 4 个用 `Assume` 跳过，而不是失败；测试统计必须把“跳过”和“执行”分开，不能写成全绿。
- **完整性双防线**：Gradle 构建期校验插件 AAR 的 SHA256（不匹配直接 fail），运行时 `VerifyUtil` 做多路径防篡改；模拟器有临时 `skipEd25519Verify` 容错开关（生产不开）。
- **JNA 回调与调度**：HostAPI 10 个回调接入（日志 / 安全存储读写删 / 时间 / UUID / 指标 / 人格信息 / 调度），`host_net` 生产端只留了受控实现；异步调度用 try-catch 包回调，异常不能影响任务派发。
- **JNA 反射坑**：某测试用 `Native.getProcess()` 反射探针在 Android / JNA 5.14 上返回空 mapping，这是探针缺陷不是 `.so` 缺陷；改用标准 `NativeLibrary.getInstance().getFunction()` 后通过。
- **插件 ABI 缺失**：example plugin 只编了 arm64，x86_64 缺 ELF，导致 JVM 全量里唯一红；即使模拟器跑通也不代表全 ABI 覆盖。

**教训**：跨语言/跨进程边界上，“反射拿不到”“某 ABI 没编”“公钥是全零”“模拟器缺 provider”都会伪装成功能问题；把可验证的契约（SHA256、签名、符号存在性）放进构建门禁，剩余问题才是真正的逻辑 bug。

## 五、端侧 llama.cpp：从“能加载”到“能正确回答”

端侧推理的排障占了大量时间，坑可以分五层：

### 1. 构建与加载：`.so` 没编出来也算“跑通”

- KleidiAI 子模块通过 FetchContent 从外网拉源码，网络 SSL 失败导致 CMake 配置失败；关闭该开关后不再依赖外网。
- `ggml_backend_load_all()` 不包含 CPU backend，必须显式 `dlopen` 后调 `ggml_backend_init()` + `ggml_backend_register()`，否则 `ggml_backend_reg_count() == 0`，加载模型失败。
- 更隐蔽的一次：Gradle 一直失败，`.so` 从未真正编进 APK，但早先验证只走到 `dlopen` 阶段就误以为“端到端跑通”。必须看：APK 解包后 `.so` 存在 → `useLegacyPackaging=true` 解压到可加载目录 → 日志出现模型加载成功 → 真正生成 token。
- v0.5.0 升级尝试踩了四个坑（CMakeLists 覆盖、端侧推理 JNI 动态库只产 `.o` 未 link、打包未带入、模拟器 mmap 问题未走到验证），最后回滚保留 v0.4.0，避免半成品升级引入更大风险。

### 2. Native API 与内存：四个致命错误

| 症状 | 根因 | 修复 |
| --- | --- | --- |
| 一发送消息 SIGSEGV | `llama_batch_get_one()` 返回的 batch `logits` 是 `nullptr`，代码往 `logits[n-1]` 写入 | 不写该字段，依赖 `llama_decode` 默认只给最后一个 token 标 logits，或改用 `llama_batch_init` 手填 |
| CPU 内核 SIGILL | 硬编码 dlopen `libggml-cpu-alderlake.so`，其 VEX 编码在 AMD Zen4 上非法 | 用 `dladdr` 从自身 `.so` 推导 native 库目录，`ggml_backend_load_all_from_path()` 按 `ggml_backend_score()` 运行时评分自动选 variant |
| 第二轮起空回复 | tokenize 缓冲区按 512 分配，多轮记忆让 prompt 增长到 839 / 1380 token，`llama_tokenize` 返回负数（所需 token 数） | 返回负值时扩容到 `-nTokens` 重试 |
| 长 prompt SIGABRT | v0.4.0 对 `n_tokens > n_batch` 是 `GGML_ABORT` 而非返回错误 | prefill 按 `n_batch` 分块喂入；预算受 `n_ctx` 余量约束，超限保尾截断并恢复 BOS |
| 模型路径变空字符串 | JNI `ReleaseStringUTFChars` 提前释放，后续 `modelPath` 是悬空指针 | 释放移到函数末尾 |
| emulator mmap EAGAIN | v0.4.0 默认 `load_mode=AUTO` 且大文件 mmap 受限 | `load_mode=MMAP` + `lazy=AUTO`（默认不 populate，按需 page-in，峰值 <200MB）；或真机 `NONE + lazy=OFF` |

### 3. 乱码总根因：`memset` 毁了默认参数

修完崩溃后所有模型所有输出仍乱码：排查用排除法（mmap、CPU variant、线程数、模型 SHA256、host 官方二进制基线对照），最终定位到 `memset(&ctxParams, 0, sizeof(ctxParams))` 把 `llama_context_default_params()` 的默认值全清零——`yarn_ext_factor` 从 `-1` 变成 `0`，位置编码全坏；`n_ubatch=0`、`n_seq_max=0`、`type_k/v` 等也全错。修复为先用 `llama_context_default_params()` 再覆盖需要改的字段。

同层其它坑：

- `n_gpu_layers` 默认 -1（全 GPU），模拟器无 GPU 必须显式设 0；
- `llama_context` 的 context 被多模态 pass 写脏后，仅 `llama_memory_clear` 清不干净，后续文本生成 `llama_decode` 无限自转；修复为多模态进出口都重建 context（约 30–37ms）；
- `nativeUnload` 会 `llama_backend_free()` 并把 `g_inited=false`，而 `nativeLoadModel` 开头 `if (!g_inited) return -1`、`if (g_model) return -2`——换模型必须重新 init 且先卸载，否则静默失败。

### 4. 模型、模板与采样：文件名会骗人

- v0.4.0 太旧，加载不了 Qwen2.5 / Qwen1.5 / MiniCPM-2B-dpo 的新 GGUF 架构；先退回 TinyLlama-1.1B 打通链路，最终定版 **Qwen3.5-0.8B Q4_K_M（508MiB）+ 198MiB 视觉投影器**。
- **GGUF 文件名 ≠ chat template**：名字含 `llama` 被套了 Llama2 的 `[INST] <<SYS>>`，但 TinyLlama-Chat 官方是 Zephyr 格式（`<|system|>`/`<|user|>`/`<|assistant|>`），导致输出开头泄漏 `<<SYS>>` 并复读模板。模板要从 GGUF 元数据 `tokenizer.chat_template` 读取，不能按名字猜。
- 采样链没有反反复读：弱模型会“数数/复读”。加 `DRY`（DRY sampler，惩罚重复序列）+ `penalties` 双保险，放在 top-k/top-p 之前；并区分不同模板家族。
- `temperature` 入参曾被忽略（采样链在加载时固定 temp=0.7）；改为每次调用按入参重建采样链。
- 合规水印曾写进 system prompt，导致模型把“由 AI 生成”复述进正文，与 UI 徽标重复；水印改为只由 UI 渲染。
- 记忆注入从 `key = 输入 → 回复`（带 salience 数值）改成“用户:/助手:”对话体摘要，小模型更容易利用；温度也按场景调整。

### 5. 多模态与语音槽

- 主模型 Qwen3.5-0.8B 的 mmproj 只吃图片不吃音频，对语音输入会报 `This model does not support audio input`；语音必须切到 ASR 那对文件。
- ASR 包（804MB）比聊天模型（532MB）大，而 `resolveModelPath()` 兜底规则是“选中 > 默认名 > 最大的 .gguf”，首次装语音包后启动会加载错模型；修复为排除 ASR 包文件。
- 本地 Provider 漏标 `@Singleton`：native 层是文件级 static 全局共享，推理照常能跑，但 UI 侧实例的 `loadedState` 永远 false，横幅对着真实可用模型报“未检测到本地模型”。必须 `@Singleton`。
- 模拟器默认只有 1536M 内存配置，ASR 换入换出（峰值约 1GB 权重）必 OOM；需要显式 `-memory 6144` 启动。
- 模拟器 `/data` 只有 5.8GB，多套 fixture 装不下；统一 fixture 命名（`chat.gguf`、`chat-mmproj.gguf`、`qwen3-asr-06b-q8.gguf` 等），一套约 1.7GB 覆盖全部多模态测试。

### 6. UI 上那些“小”问题

- 聊天滚动目标 `messages.size - 1` 忽略了列表 index 0 是“今天”日期头，最新一问一答永远在屏幕外；改为滚到 `messages.size`。
- 缺模型横幅首版用非响应式 `isLoaded()` 判断，模型加载完成后横幅不消失；改用 `StateFlow<Boolean>` 响应式状态。
- 模型下载需要 `.part` 临时文件 + 原子重命名 + 大小校验 + GGUF magic 校验 + 失败清理，避免半截模型被当成可用模型。
- Launcher 图标用 `<bitmap>` wrapper 在 Pixel 启动器上渲染成白色圆盘 + 小方块；回归标准 adaptive-icon 双层（background 全出血 + foreground 70% 直径圆形），不用 `<monochrome>` 避开兼容坑。

**教训**：端侧推理的“成功”必须分段验证：编出 `.so` → APK 里有 `.so` → 加载模型 → 正确模板 → 生成可读 token → 多轮不崩；任何一段只看到日志就宣布“跑通”，都会在下一段翻车。

## 六、记忆与人格 4.1/4.2：从“能用”到“可管、可隔、可撤销”

原来的记忆模块很薄：检索只按固定 `salience` 取 top-5，没有相关性、没有衰减、没有去重；实测命中率约 64%，与随机 62.5% 无法区分；写入每轮原样落一条 `input → output`；GAP-7 的 `decay / trustStatus / riskScore / links / entities` 只存不用；无管理 UI；`system:` 命名空间空转。

4.1 / 4.2 收口后：

- **检索**：词重叠 + 有效显著度（含 decay）+ TAINTED/过期过滤 + riskScore 排序；生产与评测共用同一份 prompt 组装。
- **写入**：近 50 条去重 + 事实/偏好显著度提升 + 每人格 200 条裁剪；编辑不改 `transaction_time`。
- **管理**：记忆管理页（列表 / 搜索 / 编辑 / 删除 / 清空 + 画像编辑）；清空当前人格保留画像。
- **作用域**：MASTER 仅自身；WORK/LIFE 读自身 + MASTER 共享；PRIVATE 仅自身且独立密钥；`system:*` 全局；`persona_id` 口径统一为 `persona-<TYPE>`。
- **迁移**：copy / merge / migrate / erase 必须 `confirmed=true`，每次写系统审计；PRIVATE 不可作源、MASTER 不可迁移/擦除；key 改写保留类型前缀。
- **LoRA / 用户模型**：按人格绑定与激活，不跨人格串用；超限裁剪删磁盘文件。
- **同步**：`MemorySyncProducer` 受 `MEMORY_BACKUP` 同意门控，`listForSync` 强制排除 PRIVATE/TAINTED（生产 + producer 双层过滤）。

一个反复出现的类问题：**作用域与命名空间的口径分裂**。例如 `parsePersonaId` 把 `system:*` 映射成 `persona-MASTER`，导致系统记忆写进主人格；`getStats` 恒返回 0；`retrieveByQuery` 只查当前人格不查共享 MASTER。修复不是改一处判断，而是画出完整的作用域表并逐条补测试。

## 七、云端推理与云同步：路线可以变，状态权威不能乱

### 1. 推理路线两次反转

- 早期方案是“配套云透明代理 LLM”，应用不暴露任何云端配置；后来 owner 决定透明代理退役，推理全走端侧；
- 再后来改为 **BYO 直连**：用户自填厂商 / BaseURL / 模型名 / API Key，“先测试连接，再允许启用”，密钥经 Keystore AES-256-GCM 只存本机，流量设备直连厂商不经过中间云；
- PRIVATE 与断网永远强制本地，由路由槽位 + provider 两层防御保证；测试连接必须真实到达厂商（假上游验证 Bearer 与模型名），echo 占位要如实报错而不是假阳性。

路线变更时最容易残留的是**文档与路由**：README/AGENTS/路由说明仍写透明代理或旧模型；路由规则里 `!requiresMemory` 条件让云端开启后所有消息掉进 echo 编排（因为聊天恒传 `requiresMemory=true`），修复后云端开启才真正走本地 fast path。

### 2. 云端流式曾从未工作

基座 OpenAI 兼容 SSE 解析写了 `line[:7] == "data: "`——`"data: "` 只有 6 字节，比较永远为假，所有流式事件被静默丢弃，且没有测试覆盖；Anthropic 路径写法正确。修复为正确前缀并补 httptest SSE 契约测试。跨仓流式采用轮询式 `Start/Next/End` 契约（规避 Go→绑定回调编排），超时继续轮询、错误抛出后降级；e2e 用 `adb reverse` + 假上游验证增量渲染和落库徽标。

### 3. 云同步：宁可暂缓，不要假同步

2026-12-24 复核列出的云同步问题（owner 决定暂不增加）值得记录：

| 问题 | 后果 |
| --- | --- |
| pull 与服务端 DTO / AAD 不匹配 | 解密失败且不落库 |
| push `version=transactionTime` 重复推送 409，`SyncArbiter` 未映射 409 | 重复推送一直失败 |
| 云端配置（含 MEMORY_BACKUP 同意）不持久化 | 冷启动 producer 恒空 |
| WorkManager Data 10KB 上限 | 大批量 push/pull 易失败 |
| 未登录仍持续 retry；push 收件人未过滤 disabled 设备 | 无效请求与误推 |
| 无增量/墓碑、无 pull 落库消费方 | 只能算半个同步 |

**教训**：同步不是“有接口就行”，要明确 DTO/AAD、版本冲突语义、同意状态持久化、批量上限、登录态门控、增量/墓碑与拉取消费方；不满足就明确标“暂不启用”，不要留半套在后台空转。

## 八、测试与构建基建的坑（全部实锤）

### 1. 测试统计口径

- 不同文档口径不一：一处写 JVM 516（440 执行 + 76 跳过）、instrumented 109（105 执行 + 4 跳过）；另一处写 JVM 560 全绿、instrumented 110 全绿；最新本地修复记录则是全量 JVM 575 / 0 失败 + app instrumented 14/14。**必须把“执行/跳过”拆开，并注明日期与命令**，否则“全绿”会掩盖环境跳过。
- `:core:llama` / `:core:local` 依赖 GGUF / 语音 fixture；fixture 缺失时失败信息是“缺 fixture”，不是通过；看测试结果要同时看用例数与失败原因。

### 2. 模拟器与设备

- AVD 的 `disk.dataPartition.path = <temp>` 让 userdata 是临时镜像，重启数据全丢（表现为登录态、DataStore 模型选择全消失）；要改为持久化镜像。
- 模拟器 `/data` 5.8GB，全量 instrumented 一把跑会因装测试 APK 时空间不足失败，Gradle 报任务失败但结果 XML `tests=0`；判因看 XML 用例数，分批重跑或清旧 fixture。
- `connectedAndroidTest` 结束会卸载测试包，连带删除 `Android/data/<测试包>/` 下的 fixture；统一放 `/data/local/tmp`（不可列目录但可按完整路径打开）。
- 模拟器默认 1536M 内存配置不够 ASR 换入换出，必须显式 `-memory 6144`；模拟器冷启动账号/模型选择丢失还可能是 AVD 临时盘导致。
- `adb install -r` 在存储满时可能“成功”但没装；装完必须 `md5sum` 比对本地 APK 与设备路径。
- Git Bash 会把 `/data/...` 改写成 `D:/Program Files/Git/...`，统一 `export MSYS_NO_PATHCONV=1`；Windows adb 不认 `/e/...` 本地路径，用 `E:\...`；远端路径双斜杠 `//data/...` 会被当 UNC 报错。
- 模拟器通知/Google 首启引导抢前台；`adb input tap` 坐标必须从 `uiautomator dump` 的 a11y 树取真实 bounds，目测偏 93px 会全部落空。

### 3. 构建与测试假绿

- 改了 Hilt 绑定/DI 作用域后，`:app:compileDebugKotlin` 可能报 `UP-TO-DATE` 假绿——KSP 增量不因注解变更重跑，生成的 Dagger 组件滞后；必须 `--rerun` 后核对生成代码。
- 根目录 `assembleDebug` 会炸 `:core:plugin` 的 `bundleDebugAar`；日常只能 `:app:assembleDebug`。
- 用 Python 改文件会把 CRLF 转成 LF，制造整文件重写的噪声 diff；要按二进制读写并核对 `git show --numstat`。
- instrumentation 进程 heap 约 201MB，`writeBytes(ByteArray(200M))` 直接 OOM；用 `RandomAccessFile.setLength(N)` sparse file。
- `tearDown` 里判断 `lateinit` 必须用 `::runtime.isInitialized`，否则 setUp 失败后的二次异常会掩盖真实错误（曾连续误导三轮排查）。
- AAR 的 SHA256 pin 文件有两份，其中一份是陈旧散文件；构建校验必须指向唯一事实源。

### 4. 环境与 release

- 本机 `CGO_ENABLED=0`，基座 `sdkshared` 的 cgo 测试必须显式 `CGO_ENABLED=1`。
- 只信任自签 CA 的网络环境会拦截公网 HTTPS / 非 localhost 的 `http://` 下载；模型下载需走真实网络或本地代理。
- **release 混淆包长期零运行时验证**：大量用例只在 debug 包跑，release 的 Keystore 崩溃就是这样漏出去的；发版前必须装 release 包走真实冒烟。

## 九、发布与文档漂移

- 发布地址与版本号曾硬编码；修复为 Gradle 参数可覆盖（`-P` 属性），发版前由 owner 确认正式值并重新打包。
- release 签名与 R8 已配、v2 签名有效、混淆能跑通，但**上渠道前仍需复核 ProGuard 规则并做一次 release 真机冒烟**；备案 / 软著 / 等保等合规项未办理。
- 文档漂移是长期债：AGENTS.md 顶部仍写旧默认模型与旧测试数；README 仍写早已退役的透明代理；MVP_PATH 停在旧模型选型与旧测试基线；CHANGELOG 顺序与缺失条目并存；C-ABI 导出计数在 README/AGENTS/CONSTRAINTS 多处漂移。缓解方式：文档带日期与状态戳、计数由测试/脚本派生、发布清单逐项勾。

## 结果与边界

- **Android 端**：20 个 module（12 core + 7 feature + app），端侧推理定版 Qwen3.5-0.8B Q4_K_M（508MiB）+ 配套 198MiB 视觉投影器；真实链路 41 题平均 75.6 分、831ms/题（项目记录）；视觉、语音 ASR 槽位、云端 BYO、记忆 4.1/4.2、人格迁移、PRIVATE 独立密钥、插件验签、RSI 建议审阅屏均已落地。
- **验证基线（按日期口径）**：2026-10-13 记录 JVM 516（440 执行 + 76 跳过）、instrumented 109（105 执行 + 4 跳过）；2026-12-24 本地修复后全量 JVM 575 / 0 失败、app instrumented 14/14；`:app:assembleDebug` 通过。另有模拟器 UI 全链路截图验证（登录→聊天→图片/语音→记忆管理）。
- **未完成 / 未验证**：iOS 仅骨架（16 Swift 文件 / 1862 行，无 xcodebuild 记录）；HarmonyOS 仅 README；桌面端未启动；云同步按 owner 决定暂缓（6 项已知问题）；联系人分析保持手动填写；release 真机冒烟与 ProGuard 复核、合规手续未完成；`make e2e` 等跨平台真机验证仍需补；基座 RSI 建议数据源是否恒空待真机核实。

## 收获

端侧 AI 助手的复杂度不在 UI，也不在单个模型调用，而在**多层的“看起来成功”**：

- 模块存在 ≠ 主链路可达，单测绿 ≠ 用户能走通；必须从真实入口做端到端冒烟，并把 mock/占位显式标出；
- 跨语言 C-ABI 没有编译期保护，参数、字段、枚举、导出数都要靠契约测试和真实调用对齐；
- 隐私与安全路径必须 fail-closed，绝不静默降级；debug 通过不代表 release 可用；
- 端侧推理要分段验收：`.so` 真编出 → APK 真带上 → backend 真注册 → 模型真加载 → 模板真匹配 → 多轮真不崩；任何一段只看日志都可能“假通”；
- 测试基建本身要可信：区分跳过与通过、核对安装 md5、防 KSP 假绿、管好模拟器存储与临时盘；否则测试会反过来骗自己；
- 文档与发布清单要和代码同寿命：会变的事实（模型名、测试数、导出数、路由）必须由单一来源派生或带日期更新，否则迟早漂移。
