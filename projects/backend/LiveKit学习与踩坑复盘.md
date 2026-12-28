# LiveKit 开源代码学习与踩坑复盘：SFU、分布式路由、媒体协商与 Agents

> 日期：2026-12-26 ｜ 标签：LiveKit、WebRTC、SFU、Pion、实时音视频、分布式、Agents、开源学习、复盘

## 说明

本文是基于 LiveKit 官方文档、公开仓库结构与配置样例整理的学习/踩坑笔记，**不是对某个线上生产部署的故障复盘**；文中不虚构事故数量、QPS 或压测数字。LiveKit 版本迭代较快，端口、配置项、SDK 协议与能力边界以实际使用的版本与官方文档为准。

相关文章：[即时通讯系统复盘与踩坑](即时通讯系统复盘与踩坑.md)、[API 网关复盘](API网关复盘.md)、[单体改造微服务复盘](单体改造微服务复盘.md)。

## 一、LiveKit 是什么：定位与边界

LiveKit 是一个开源的实时音视频与 AI Agents 基础设施，核心是 **WebRTC Selective Forwarding Unit（SFU）**：

- 服务端用 Go 编写，基于 Pion（Go 的 WebRTC 实现）；
- 支持单节点（无外部依赖）和分布式多节点（需要 Redis）；
- 提供多端 SDK（JS/React、Swift、Android、Flutter、React Native、Rust、Go、Python 等）；
- 配套 Agents 框架、Egress（录制/推流）、Ingress（外部流接入）、SIP 等能力；
- 既支持自托管，也提供 LiveKit Cloud。

先明确几个边界，避免用错：

| 对比 | P2P | MCU | LiveKit SFU |
| --- | --- | --- | --- |
| 媒体路径 | 客户端直连 | 服务器解码、混合/合成、重编码 | 服务器转发，不解码不重编码 |
| 上行带宽 | 每人给每个 peer 发一份 | 每人发一份 | 每人发一份 |
| 下行带宽 | 每人收 N 份 | 每人收 1 份合成流 | 每人收 N 个独立 track（按带宽选层） |
| 灵活性 | 高但规模小 | 低（布局/混音被服务器绑定） | 高（每个 track 独立控制） |
| 扩展 | 2–3 人 | 单机瓶颈明显 | 多节点；自托管单房间仍落单节点 |

LiveKit 不负责：

- 不替代 IM 的消息存储/离线消息/多端已读同步（那是聊天系统的事；LiveKit 的 data channel 是房间内实时数据）；
- 不做服务端混音/画面合成（需要 Egress/录制或客户端渲染）；
- 不自动替你管理 E2EE 密钥（密钥由应用生成、分发、轮换）；
- 自托管单房间必须落在一个节点上（Cloud 的全局 mesh 可以把一个房间分布到多节点，自托管需要自己评估单房间容量）。

## 二、核心模型：Room / Participant / Track

| 概念 | 含义 | 关键点 |
| --- | --- | --- |
| Room | 虚拟空间 | 有唯一 name；可配置 max participants、empty timeout、codecs 等 |
| Participant | 用户、Agent、SIP 呼叫者或服务 | 有 identity；可发布/订阅多个 track；有权限与 metadata |
| Track | 音视频/数据流 | 有 TrackPublication（元数据）与 Track（实际媒体）；可发布多个 |
| TrackPublication | 已注册到服务器的 track 元数据 | 即使未订阅，客户端也能看到 publication |
| Subscription | 订阅关系 | autoSubscribe 默认开启；客户端可 UpdateSubscription/UpdateTrackSettings |

理解这几个对象的关系，是读 LiveKit 源码和排障的起点：**Room 管理 Participant，Participant 管理 Publication/Track，SFU 负责把 publisher 的 track 转发给 subscriber**。

## 三、信令与连接流程

### 1. 协议基础

- 客户端通过 WebSocket 连接 `/rtc`，消息使用 **Protocol Buffers** 编码；
- 客户端通常与 SFU 建立 **两条 PeerConnection**：一条用于 publish，一条用于 subscribe；
- 默认 subscriber PC 在连接时就会建立；publisher PC 在客户端准备发布时才建立；
- 客户端发送 `SignalRequest`，服务端回复 `SignalResponse`，通信是异步的；
- 文档中当前客户端协议版本为 17（以实际版本为准）；连接参数包含 `access_token`、`reconnect`、`auto_subscribe`、`sdk`、`protocol`、`version`。

两条 PeerConnection 的好处是简化协商、避免 glare：**发送 track 的一侧发起 offer**。

### 2. 加入房间

1. 客户端连接 WebSocket `/rtc`（带 JWT access token 与参数）；
2. 服务端返回 `JoinResponse`：房间信息、当前 participant、其他 participant 信息；
3. 服务端建立 subscriber PC，向客户端发 offer；`auto_subscribe` 开启时 offer 包含房间已有 tracks；offer 还包含两条 data channel；
4. 双方通过 trickle 交换 ICE candidates；
5. 客户端 answer，ICE 连通；
6. 服务端通知其他 participant 有新成员加入。

### 3. 发布与订阅

发布：

1. 客户端发 `AddTrackRequest`（track 元数据）；
2. 服务端回 `TrackPublishedResponse`；
3. 客户端在 PeerConnection 加 transceiver 和媒体 track；
4. 客户端发 offer，服务端 answer 并开始收流；
5. 服务端把其他 participant 订阅到该 track。

订阅/控制：

- 服务端把 track 元数据下发给房间内所有 participant；按权限与订阅关系把 track 加到 subscriber PC；
- 客户端可用 `UpdateSubscription` 订阅/取消订阅；
- `UpdateTrackSettings` 可暂停某 track 或请求不同质量层（大房间/离屏优化）；
- `MuteTrackRequest`：WebRTC 原生 disable 仍会发空包，LiveKit 需要显式 mute 事件来通知并抑制空包；
- 服务端事件：`ParticipantUpdate`、`LeaveRequest`、`SpeakersChanged` 等；**客户端必须幂等处理**，可能收到重复的 ParticipantUpdate；`SpeakersChanged` 是增量，客户端自己合并。

### 4. 信令 vs 媒体 vs Webhook

容易混淆的三个阶段：

- **信令连接**：WebSocket 建立，交换元数据/控制消息；
- **媒体连接**：PeerConnection ICE 连通，能收发媒体；
- **Webhook `participant_joined`**：只在 participant 状态变为 `active`（媒体连接建立）后触发；
- SDK 的 `ParticipantConnected` 只表示信令连接建立，不代表媒体已通；媒体失败时可能出现 `participant_connection_aborted`。

排障时先分清“信令通了但媒体没通”还是“媒体通了但业务状态不对”。

## 四、媒体转发：SFU 内部链路

### 1. 转发模型

- Publisher 只发一份编码后的媒体给 SFU；SFU 不解码、不重编码，按订阅关系把 RTP 包转发给每个 subscriber；
- SFU 为每个 subscriber 估算下行带宽，选择合适质量层（simulcast/SVC）；
- 客户端 SDK 支持 adaptive stream 时，还会根据视频元素尺寸/可见性请求合适分辨率，并暂停不可见视频；
- 自托管下，一个房间的所有 participant 都在同一个 SFU 节点上；跨节点只通过 Redis 路由/消息，不走媒体中继（Cloud 的 mesh 是另一套）。

### 2. 质量层与带宽优化

| 能力 | 作用 | 注意 |
| --- | --- | --- |
| Simulcast | 同一视频发布多个码率/分辨率层 | SDK 默认开启；可按 publish settings 关闭 |
| SVC（VP9/AV1） | 单个码流内多空间/时间层；L3T3_KEY | 支持 VP9/AV1；切层无需等关键帧 |
| Dynacast | 无订阅者使用的层自动暂停发布 | 节省发布端带宽/CPU；SVC 只能暂停整条流，不能单独暂停层 |
| Adaptive Stream | SDK 按 UI 元素尺寸/可见性请求层、暂停不可见视频 | 依赖客户端 SDK；不是服务端单独能力 |
| Audio RED | 冗余编码提升弱网音频质量 | 增加带宽；音频卡顿比带宽更影响体验，官方通常建议开启 |
| Congestion Control | SFU 发送侧拥塞控制、必要时暂停部分 track | 配置 `rtc.congestion_control`；`allow_pause` 可控制是否允许暂停 |

### 3. 编解码

- 支持 H.264、VP8、VP9（含 SVC）、AV1（含 SVC）；
- 可在 room 配置 `enabled_codecs` 统一客户端发布 codec，避免跨端兼容问题；
- 浏览器/设备/硬件编码支持不同，H.264 兼容性好但码率效率不如 VP9/AV1；VP9/AV1 SVC 在弱网/多端场景有优势但依赖客户端支持；
- 选 codec 前先确认目标端（浏览器、iOS、Android、Flutter、RN）的支持矩阵与硬件编码能力。

### 4. 学习源码时的数据路径

在 `pkg/sfu` 里重点关注：

- `streamallocator`：订阅侧带宽估计与流分配；
- `videolayerselector` / `temporallayerselector`：按订阅者带宽/设置选层；
- `buffer`：RTP 缓冲、重传/抖动处理相关；
- `rtpstats`：RTP 统计与质量指标；
- `rtpextension/dependencydescriptor`：AV1/VP9 SVC 的依赖描述符；
- `rtpextension/playoutdelay`：播放延迟扩展；
- `audio`：音频相关处理（RED 等）。

建议读源码时沿着“**publisher track → receiver → buffer → downtrack → stream allocator → layer selector → sender**”这条链路看，而不是从大文件逐个函数硬啃。

## 五、数据通道：先选对 API

LiveKit 的房间内数据能力不是只有“data channel”，官方按场景分了几种 API：

| 场景 | 推荐 API | 语义 |
| --- | --- | --- |
| 文本/聊天/LLM 输出 | Text streams | 保证送达、消息式、自动分块、按 topic 路由 |
| 文件/二进制 | Byte streams | 保证送达、消息式、支持进度 |
| 调用另一个 participant 的方法 | RPC | 保证送达、请求-响应 |
| 连续传感器/遥测/游戏状态 | Data tracks | 有损、连续，优先实时，过期帧丢弃 |
| 共享状态 | State synchronization | 保证送达、复制 participant attributes / room metadata |
| 精细控制单包 | Data packets | 高级 API，可选可靠/有损 |

常见踩坑：

- 用 data packet 发大文件/长文本 → 分片、重传、背压都要自己做；应使用 byte/text streams；
- 把 RPC 当高频流式通道 → 请求-响应模型不适合连续数据；
- 把 data track 当可靠消息 → 它是有损的，网络差时会丢帧；
- 开启 E2EE 时只配置了媒体加密，忘记 data channel 加密；新版 SDK 用 `RoomOptions.encryption`，`e2ee` 字段已弃用；
- 忽略 `rtc.data_channel_max_buffered_amount`（0 为不限）与 data track 目标延迟配置，导致缓冲膨胀/延迟上升。

## 六、分布式与部署

### 1. 单节点 vs 多节点

- 单节点：无外部依赖，适合本地开发、小规模部署；`livekit-server --dev` 使用 `devkey/secret`，默认只绑 `127.0.0.1:7880`，跨机访问需 `--bind 0.0.0.0`；
- 多节点：配置 Redis 后自动进入分布式模式；Redis 保存房间数据并作为消息总线；每个节点定期上报 stats，供路由决策；
- 新房间创建时，接收请求的节点从集群选一个可用节点托管房间；
- 客户端连接任意节点建立 WebSocket 后，该节点作为信令桥，把消息代理到房间所在节点；
- **自托管下，一个房间仍必须落在一个节点上**；房间 participant 数受单节点容量限制；
- Redis 只做协调/消息，不是媒体服务器；不要以为多节点会自动把同一房间的媒体分片。

### 2. 节点选择与多地域

- 多地域可以用 geo/latency DNS 把用户带到最近区域，再由 region-aware node selector 选节点；
- 配置示例（官方文档）：

```yaml
node_selector:
  kind: regionaware
  sysload_limit: 0.5
  regions:
    - name: us-west-2
      lat: 37.64046607830567
      lon: -120.88026233189062
    - name: us-east
      lat: 40.68914362140307
      lon: -74.04445748616385
```

- 选择条件：节点利用率低于 `sysload_limit`、在离信令节点最近的区域、满足条件的节点中随机选；
- 坑：只配了 regionaware 但没有 geo/latency DNS，用户仍可能连到远端信令节点；`regions` 坐标/名称配错导致选到错误区域。

### 3. 优雅下线（Draining）

- 进程收到 `SIGTERM`/`SIGINT`/`SIGQUIT` 时，如果还有 participant 连接，会进入 draining：
  - 已有房间继续运行；
  - 允许新 participant 加入已有房间；
  - 拒绝新房间；
  - 等所有 participant 断开后退出。
- 滚动发布/缩容要留足余量，避免大量房间同时进入 draining；K8s 的 `terminationGracePeriodSeconds` 要覆盖房间自然结束时间，必要时主动迁移/通知。
- 不要把“收到 SIGTERM 立即退出”的容器配置套在 LiveKit 上。

### 4. 端口、NAT 与 TURN

推荐生产配置（官方文档）：

```yaml
port: 7880
log_level: info
rtc:
  tcp_port: 7881
  port_range_start: 50000
  port_range_end: 60000
  use_external_ip: true
redis:
  address: my-redis-server.name:6379
keys:
  your_api_key: <your_api_secret>
prometheus_port: 6789
turn:
  enabled: true
  domain: <turn.myhost.com>
  tls_port: 5349
```

端口与网络：

| 端口 | 用途 | 注意 |
| --- | --- | --- |
| 7880/TCP | HTTP API + WebSocket 信令 | 生产放 TLS 负载均衡/反代后面，对外 `wss://` |
| 7881/TCP | ICE over TCP（UDP 不通时回退） | 不能被 LB/TLS 终止，需在节点暴露 |
| 50000–60000/UDP | ICE/RTP 媒体 | 防火墙需放行入站；或使用 `rtc.udp_port` 复用端口 |
| 5349/TCP | TURN/TLS | 证书域名必须匹配 `turn.domain`；不用 LB 时通常要 443 |
| 443/UDP | TURN/UDP | 部分防火墙放行 UDP 443，可作为补充 |
| 6789/TCP | Prometheus metrics | 不对外暴露，给监控采集 |
| 7070/TCP | debug pprof/rooms | 默认不启用；启用时不要暴露公网 |

- `use_external_ip: true` 让云主机通过 STUN 发现公网 IP；某些 NAT 不允许 self-ping 时可考虑 `skip_external_ip_validation`；STUN 发现不对时用 `node_ip` 显式指定（此时 `use_external_ip` 优先，需按配置说明关闭）；
- 多网卡机器可用 `rtc.interfaces`/`rtc.ips` 过滤网卡/IP；
- 嵌入式 TURN 的鉴权与 LiveKit 信令集成，只有已建立信令连接的客户端才能用 TURN；TURN 需要单独域名与证书；
- Docker 部署官方建议 host networking 以获得更好性能；资源瓶颈主要是 CPU 与带宽，官方建议 10Gbps 网络与 compute-optimized 实例。

### 5. 配置里容易忽略的项

- `room` 默认值：`empty_timeout`（默认 300s）、`departure_timeout`（默认 20s）、`max_participants`（0 不限）、`auto_create`（默认 true）、`enabled_codecs`、`enable_remote_unmute`、`playout_delay`；
- `token_revocation`：移除 participant/更新权限后撤销旧 token；`ttl` 要覆盖发放 token 的有效期；
- `signal_relay`：节点间信令代理的重试/缓冲；`stream_buffer_size` 满时会丢弃，容量要按峰值评估；
- `logging`：`pion_level`、`json`、`sample`；生产建议 JSON + 采样；
- `prometheus`：可配 `room_exclude_regex` 排除压测/健康检查房间，避免指标被测试流量污染。

## 七、Agents：worker / job / dispatch

LiveKit Agents 是另一层：Agent 作为 participant 加入房间，订阅/发布音视频与数据。

- Worker（`python main.py start` 或 Node 等价命令）启动后向 LiveKit server 注册；
- Server 在有新房间/任务时通知某个已注册 worker；worker 决定是否接受；
- 接受后，worker 为每个 job 起一个子进程，实例化 agent 并作为 participant 加入房间；
- 一个 worker 可同时管理多个 agent 实例；job 被拒绝或超时未接受，server 会转给其他可用 worker；
- 显式 dispatch（通过 API/Token/SIP 指定）是官方推荐，便于控制何时/如何加入以及传 job metadata；
- **dispatch name**（`agent_name`/`agentName`）是路由标识，和 participant 的 **display name** 不同；
- SIP 入站呼叫可触发 agent dispatch；dispatch 前可检查 caller 是否仍在房间；
- 生产部署：worker 池按负载扩缩容，Docker 化，注意每个 job 子进程的内存/CPU 与冷启动。

常见坑：

- 以为 worker 注册就会自动进所有房间：自动 dispatch 与显式 dispatch 行为不同，需按产品选择；
- 把 dispatch name 当显示名，结果前端看到的是标识而不是友好名称；
- job 内做重初始化（模型加载、网络建连）导致首包延迟高；可在 worker 预热/复用；
- worker 没及时 accept 导致 job 转派/超时；要监控 job 接受耗时与失败率；
- 忽略 SIP caller 已离线的检查，agent 对着空房间说话；
- agent 与客户端同时发布/订阅时权限/E2EE 配置不一致（agent 也要拿 key/权限）。

## 八、E2EE 与安全

### 1. E2EE 覆盖范围

- **媒体 E2EE**：SDK 在发送端对媒体帧加密，再走 SRTP；SFU 只看到不透明字节，无法解码；
- **数据通道 E2EE**：用 `RoomOptions.encryption` 配置后，文本/字节流等数据消息端到端加密；
- **不覆盖**：信令消息与 API 调用不是 E2EE（只靠 TLS 传输加密，服务端仍可读）；房间/参与者元数据等控制面信息也不是 E2EE；
- `e2ee` 字段已弃用，改用 `encryption`；如果只配了旧字段/没配 `encryption`，数据消息可能没有加密。

### 2. 密钥责任

- LiveKit 不生成、不存储、不传输 E2EE 密钥；
- 应用负责生成、存储、分发、轮换密钥；
- 共享密钥模式：服务端建房时生成，随 token 安全下发给参与者；
- 每 participant 独立密钥/房间内轮换需要自定义 key provider；新成员加入要拿到所有需要的 key，否则解不开；
- 密钥管理失败（漏发、旧 key、轮换不同步）表现为“部分人听不到/看不到”，但信令和连接看起来正常。

### 3. 其他安全点

- API key/secret 只在服务端；不要打进前端包或移动端；
- access token 最小 grants（roomJoin、canPublish、canSubscribe、canPublishData、roomAdmin 等）；
- `token_revocation` 与 token 有效期配合；移除参与者/改权限后旧 token 不应长期有效；
- Webhook 校验 JWT 与 payload hash；不要把 webhook endpoint 暴露成无鉴权公网接口；
- TURN 鉴权与信令集成；TURN 证书/域名正确；
- debug/pprof 端口、Prometheus 指标端口不要暴露公网；
- Redis 需要密码/TLS/网络隔离；Redis 被攻破会影响路由与消息总线；
- 自托管没有 Cloud 的托管配额/滥用防护，需要自己做限流、房间上限、token 发放策略与审计。

## 九、Webhooks 与可观测性

### 1. Webhook

- 自托管在配置中开启：

```yaml
webhook:
  api_key: <api_key>
  urls:
    - https://your-host.com/handler
```

- HTTP POST，`Content-Type: application/webhook+json`，body 是 JSON `WebhookEvent`；
- `Authorization` 头是签名 JWT，包含 payload 的 sha256；用官方 server SDK 的 `WebhookReceiver` 校验；
- 校验必须使用**原始 POST body**（如 Express 用 `express.raw`），不能用已解析的 JSON 重新序列化；
- 投递不保证：会重试多次，但最终可能丢弃；队列内按顺序投递；处理端要按 event id 幂等、快速返回、异步处理；
- 事件包括：`room_started`、`room_finished`、`participant_joined`、`participant_left`、`participant_connection_aborted`、`track_published`、`track_unpublished`、`egress_started/updated/ended`、`ingress_started/ended`；
- `participant_joined` 是媒体连接 active 后触发；`track_*` 事件里 room/participant 只带 SID/name/identity 等精简字段，需要完整信息要再查 API 或结合其他事件；
- 不要把 webhook 当强一致事件源：业务状态要能通过 RoomService API 对账。

### 2. 指标与日志

- `prometheus_port` 暴露指标（如房间/参与者/连接等）；生产接入 Prometheus + 告警；
- `debug_handler_port` 暴露 pprof/goroutine/rooms，仅内网/临时排障使用；
- 日志建议 JSON + sampling；`pion_level` 调高会增加日志量；
- 客户端侧关注：连接状态、ICE 重连、订阅失败、音视频轨统计（RTT、丢包、码率、分辨率）；
- 服务端侧关注：节点 CPU/带宽/文件描述符、房间数、participant 数、draining 状态、Redis 延迟、TURN 使用率、webhook 失败/重试、agent job 接受耗时/失败率。

## 十、源码阅读地图

仓库顶层常见目录（以实际版本为准）：`cmd/server`、`pkg/`、`config-sample.yaml`、部署示例等。`pkg/` 下主要包：

| 包 | 作用 | 建议阅读顺序 |
| --- | --- | --- |
| `pkg/config` | 配置结构、默认值、校验 | 先看，配合 `config-sample.yaml` 理解每个开关 |
| `pkg/service` | HTTP/WebSocket 服务入口、RoomService、信令处理 | 从 `/rtc` 与 RoomService API 入口入手 |
| `pkg/routing` | 房间路由、节点选择、Redis 协调 | 结合分布式部署文档看；含 `selector/regionaware` |
| `pkg/rtc` | Room、Participant、Track、订阅关系、信令状态机 | 核心业务模型；先看 Room/Participant 生命周期 |
| `pkg/sfu` | 媒体转发、带宽估计、层选择、RTP 处理 | 沿数据路径读：buffer/streamallocator/videolayerselector/rtpstats |
| `pkg/agent` | Agent dispatch/worker 相关 | 结合 Agents 文档看 job 分发 |
| `pkg/telemetry` | 指标/遥测 | 对照 Prometheus 指标 |
| `pkg/limits` | 限制/配额相关 | 自托管限流/房间限制参考 |
| `pkg/clientconfiguration` | 下发给客户端的配置 | 排查客户端行为差异时看 |
| `pkg/utils` / `pkg/metric` | 工具与指标 | 按需 |

学习建议：

1. 先跑通 `livekit-server --dev` + 官方示例，理解 Room/Participant/Track 与双 PeerConnection；
2. 读信令流程（`JoinResponse`、offer/answer、trickle、AddTrackRequest、ParticipantUpdate）；
3. 读 `pkg/rtc` 的 Room/Participant 生命周期，理解 track 发布/订阅/取消订阅；
4. 读 `pkg/sfu` 的转发链路与 stream allocator/layer selector；
5. 读 `pkg/routing` 与配置，理解 Redis 路由、node selector、draining；
6. 最后看 Agents、Egress/Ingress/SIP 等外围；外围服务/仓库迭代快，以文档与版本为准。

## 十一、踩坑清单（速查）

### 1. 部署与网络

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 只暴露 7880 | 信令能连、WebRTC 媒体不通/一直 connecting | 放行 50000–60000/UDP、7881/TCP；或配 `udp_port` 复用端口 |
| Docker 不用 host network | 媒体端口/NAT 异常、性能差 | 生产按官方建议 host networking；K8s 用 hostNetwork 或 STUNner 等方案 |
| 公网 IP 发现错误 | 客户端拿到内网 candidate，连不上 | `use_external_ip` + STUN；必要时 `node_ip`；检查 NAT/self-ping |
| 自签名证书 | SDK `wss://` 连接失败/证书错误 | 使用受信任 CA 证书；TURN 证书域名匹配 |
| TURN 域名/证书不匹配 | TURN/TLS 建连失败 | 单独 TURN 域名与证书；不用 LB 时 `tls_port: 443` |
| 反代不支持 WebSocket | 信令 401/502/升级失败 | LB 开启 WebSocket upgrade；保持长连接超时合理 |
| 多节点 Redis 未共享 | 客户端连不同节点进不到同一房间 | 所有节点指向同一 Redis（含密码/TLS/集群配置） |
| 把 Redis 当媒体服务器 | 以为多节点会自动分片同一房间媒体 | 自托管单房间仍落单节点；按房间容量规划节点 |
| 滚动发布直接 kill | 房间中断、用户掉线 | 依赖 draining；给足 terminationGracePeriod；监控 draining |
| regionaware 未配 DNS/坐标 | 用户连到远端/选错节点 | geo/latency DNS + 正确的 regions/lat/lon + `sysload_limit` |

### 2. 信令、Token 与事件

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| API key/secret 不一致 | token 校验失败/403 | 服务端 `keys` 与签发 token 的 key/secret 匹配 |
| secret 打进前端 | 任意人可伪造 token | secret 只放服务端；客户端只拿短期 access token |
| grants 过大/过小 | 越权或无法发布/订阅 | 最小权限：roomJoin/canPublish/canSubscribe/canPublishData 等按需 |
| token 过期/撤销未处理 | 被移除用户仍能操作/或正常用户被踢 | 配 `token_revocation`；客户端处理 token 刷新/重连 |
| 混淆信令连接与媒体连接 | SDK 显示 connected 但无媒体/业务误判 | 区分 `ParticipantConnected` 与 active/`participant_joined`；处理 connection aborted |
| 事件未幂等 | 重复 ParticipantUpdate 导致 UI/状态重复 | 客户端事件按 identity/sid 幂等合并；SpeakersChanged 做增量 |
| autoSubscribe 预期不符 | 不想自动订阅却全订阅/或反过来 | 明确连接参数 `auto_subscribe`；按需 UpdateSubscription |

### 3. 媒体与订阅

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 以为 SFU 会混音/合成 | 想要单路合成流却拿到多 track | SFU 只转发；合成/录制用 Egress 或客户端处理 |
| codec 不兼容 | 某些端无法解码/黑屏 | 用 `enabled_codecs` 统一；确认目标端支持矩阵 |
| simulcast/dynacast/adaptive 预期不符 | 带宽没降/层没切/离屏仍耗流 | 确认 SDK 是否开启 adaptiveStream/dynacast；SVC 下 dynacast 只能暂停整条流 |
| 弱网音频差 | 丢包导致卡顿 | 开启 Audio RED（接受带宽代价）；关注拥塞控制配置 |
| 订阅层不切换 | 带宽变化后仍高码率/低码率 | 检查客户端 UpdateTrackSettings、adaptive stream、服务端 layer selector |
| 大房间下行爆炸 | 每人订阅所有视频，带宽/CPU 高 | 限制订阅数/分页渲染/离屏暂停/按需订阅；关注 max participants |

### 4. 数据通道与 E2EE

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| 用 data packet 传大文件/长文本 | 分片/重传/背压自己实现、易丢 | 用 byte/text streams；RPC 用 RPC；连续遥测用 data tracks |
| data track 当可靠通道 | 网络差时丢帧 | 明确 lossy 语义；可靠数据用 streams/RPC |
| 只加密媒体 | 数据消息明文可被服务端读 | 用 `RoomOptions.encryption` 覆盖 data channel |
| 用已弃用 `e2ee` 字段 | 新 SDK 行为不一致/未来移除 | 迁移到 `encryption` |
| 以为信令也 E2EE | 控制面/metadata 被服务端可见 | 明确 E2EE 只覆盖媒体帧与数据消息；信令/API 仅 TLS |
| E2EE key 分发失败 | 部分端黑屏/无声但连接正常 | 应用侧统一 key 生成/分发/轮换；新成员拿到所有 key；监控解密失败 |
| 以为服务端管密钥 | 无法轮换/多租户隔离 | LiveKit 不存密钥；应用自己负责 KMS/key provider |

### 5. Webhook、Agents 与运维

| 坑 | 现象 / 根因 | 修法 / 守卫 |
| --- | --- | --- |
| Webhook 签名校验失败 | 用了已解析 JSON 重新序列化 | 用 raw body 校验；按 SDK 示例接入 |
| Webhook 重复/丢失 | 业务重复处理或漏事件 | 按 event id 幂等；重试/对账；不要当强一致事实源 |
| Content-Type 不匹配 | 框架拒收/解析失败 | 接收 `application/webhook+json` 原始体 |
| Agent 没被 dispatch | worker 注册了但房间没 agent | 明确自动/显式 dispatch；检查 dispatch name、job metadata、超时 |
| dispatch name 当显示名 | 前端显示标识而非名称 | 区分 dispatch name 与 participant display name |
| worker 冷启动/资源不足 | 首包延迟高、job 超时转派 | 预热模型/连接；按 job 资源扩 worker；监控接受耗时 |
| SIP 呼叫已挂断仍处理 | agent 对空房间说话 | dispatch 前检查 caller 是否仍在房间 |
| 指标/pprof 暴露公网 | 敏感信息泄漏/被攻击 | 6789/7070 仅内网；debug 端口按需开启 |
| 日志量过大 | 磁盘/性能问题 | 生产 JSON + sampling；`pion_level` 不长期 debug |

## 十二、排障路径（症状 → 先查什么）

| 症状 | 优先检查 |
| --- | --- |
| 信令连不上 | DNS/TLS 证书、反代 WebSocket、7880、token 是否有效/过期、API key/secret |
| 信令 connected 但一直 connecting/无媒体 | 50000–60000/UDP、7881/TCP、`use_external_ip`/NAT、防火墙、TURN 配置 |
| 部分网络能连、公司网不能 | TURN/TLS 是否启用、TURN 域名/证书、443 端口 |
| 单通/无声/黑屏 | 发布是否成功、订阅关系、codec 兼容、mute 状态、E2EE key、权限 grants |
| 画面卡顿/模糊 | 带宽估计、simulcast/SVC 层、adaptive stream、丢包/RTT、拥塞控制、Audio RED |
| 多人房间掉线/重连 | 节点 CPU/带宽/文件描述符、房间是否被 draining、LB 空闲超时、客户端网络 |
| 多节点进不到同一房间 | Redis 是否共享/可达、房间路由 key、节点时钟、node selector |
| 滚动发布用户掉线 | 是否依赖 SIGTERM draining、grace period、是否直接 kill |
| Webhook 收不到/验签失败 | URL 可达、`api_key`、raw body、`application/webhook+json`、重试日志 |
| Agent 不进房间 | worker 是否注册、dispatch 方式/name、job 超时/被拒、权限、caller 是否在房间 |
| E2EE 部分端失败 | `encryption` 配置、key 分发、轮换、新成员是否拿到 key、data channel 是否启用 |
| 录制/推流异常 | Egress 服务配置/权限/存储、webhook egress 事件、房间是否 active |

## 十三、自托管上线检查清单

### 网络与部署

- [ ] 域名 + 受信任 TLS 证书；7880 在 LB/反代后支持 WebSocket
- [ ] 50000–60000/UDP、7881/TCP 按需开放；或配置 `udp_port`
- [ ] `use_external_ip`/`node_ip` 正确；多网卡有过滤；Docker/K8s 网络满足要求
- [ ] 需要 TURN 时配置独立域名/证书；5349/443 与防火墙验证
- [ ] 多节点共享 Redis（密码/TLS/网络隔离）；容量与高可用评估
- [ ] 资源按 CPU/带宽规划；10Gbps 网络/计算优化实例参考；监控节点水位
- [ ] 滚动发布依赖 draining，grace period 足够；有容量余量
- [ ] 多地域：geo/latency DNS + regionaware selector 配置正确

### 安全与配置

- [ ] API key/secret 仅服务端；token 最小 grants；有效期与 `token_revocation` 匹配
- [ ] E2EE：`encryption` 配置、key 生成/分发/轮换、新成员 key 获取、data channel 覆盖
- [ ] Webhook：raw body + JWT/hash 校验、event id 幂等、重试/对账
- [ ] 6789/7070 不暴露公网；日志 JSON/采样；Redis 访问控制
- [ ] room 默认值（empty_timeout/departure_timeout/max_participants/codecs）按业务配置

### 功能与运维

- [ ] 端到端验证：多端加入、发布/订阅、mute、屏幕共享、弱网、离屏 adaptive stream
- [ ] codec 在目标端（Web/iOS/Android/Flutter/RN）验证；simulcast/SVC/dynacast 行为符合预期
- [ ] 数据能力按场景选型：text/byte streams、RPC、data tracks、state sync
- [ ] Agents：worker 注册/扩缩容、显式/自动 dispatch、dispatch name、job 超时、冷启动
- [ ] 指标/告警：房间/参与者、节点资源、Redis、TURN、webhook、agent job
- [ ] 故障演练：杀节点/滚动发布、UDP 不通走 TURN、Redis 抖动、Webhook 超时、弱网

## 十四、结果与边界

- 本文基于官方文档与公开仓库结构整理，**未在本地部署/压测/逐行阅读全部源码**；具体实现细节以对应版本源码为准。
- 文档中“协议版本 17”“端口默认值”“配置字段”等会随版本变化；升级前看对应版本 release notes 与 `config-sample.yaml`。
- Egress/Ingress/SIP 属于配套服务/仓库，本文只做边界说明，不展开其内部实现。
- LiveKit Cloud 的全局 mesh、配额/限流、托管特性与自托管不同；本文以自托管视角为主。
- 文中列出的“坑”是常见工程失败模式，不代表每个部署都会遇到；优先级取决于业务场景（会议/直播/客服/语音 Agent）。

## 十五、收获

- **LiveKit 的核心是“控制面 + SFU 数据面”**：WebSocket/protobuf 管信令与状态，Pion PeerConnection 管媒体转发；两条 PeerConnection 分离 publish/subscribe，减少协商冲突。
- **SFU 不混流，只转发**：simulcast/SVC/adaptive stream/dynacast 解决的是“每个订阅者拿合适质量层”，不是“服务器合成一路”。
- **分布式靠 Redis 路由，不靠 Redis 转发媒体**：房间落单节点，信令节点做桥；扩容/缩容要理解 draining。
- **部署的第一坑通常在网络**：7880 通了不等于媒体通，UDP 端口、公网 IP、TURN/TLS、host network 是高频问题。
- **E2EE 是应用责任**：LiveKit 只提供帧/数据加密能力，密钥生成、分发、轮换要自己设计；信令/API 不在 E2EE 范围内。
- **Agents 是 worker + job 模型**：worker 注册、server 派单、job 子进程加入房间；显式 dispatch、dispatch name、job 超时与冷启动是排障重点。
- **读源码先读数据路径**：配置 → 信令入口 → Room/Participant → SFU 转发/带宽/选层 → 路由/部署；外围服务按需再展开。

## 参考资料

- LiveKit SFU 架构：<https://docs.livekit.io/reference/internals/livekit-sfu.md>
- LiveKit 概念：<https://docs.livekit.io/concepts/livekit-sfu/>
- 客户端协议：<https://docs.livekit.io/reference/internals/client-protocol.md>
- 分布式多地域：<https://docs.livekit.io/transport/self-hosting/distributed.md>
- 部署指南：<https://docs.livekit.io/transport/self-hosting/deployment.md>
- 本地运行：<https://docs.livekit.io/transport/self-hosting/local.md>
- 媒体高级能力（simulcast/dynacast/codec/RED）：<https://docs.livekit.io/transport/media/advanced/>
- 订阅与 adaptive stream：<https://docs.livekit.io/transport/media/subscribe.md>
- 数据通道总览：<https://docs.livekit.io/transport/data/>
- E2EE：<https://docs.livekit.io/transport/encryption.md>
- Webhooks：<https://docs.livekit.io/intro/basics/rooms-participants-tracks/webhooks-events.md>
- Agents dispatch：<https://docs.livekit.io/agents/server/agent-dispatch/>
- 配置样例：<https://github.com/livekit/livekit/blob/master/config-sample.yaml>
- 服务端仓库：<https://github.com/livekit/livekit>
