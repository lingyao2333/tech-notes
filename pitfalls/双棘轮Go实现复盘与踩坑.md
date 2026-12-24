# Go 实现双棘轮：X3DH、消息状态机与十二个工程坑

> 日期：2026-12-24 ｜ 标签：Go、双棘轮、X3DH、端到端加密、状态机、协议实现

## 问题

双棘轮（Double Ratchet）要同时解决两件事：

1. **前向保密**：单次消息密钥泄露，不能反推历史消息；
2. **后向恢复**：攻击者拿到某一时刻的会话状态，只要双方继续完成一次新的 DH 交换，后续消息就重新安全。

协议本身只有几个原语：X3DH 负责异步建立初始共享密钥，DH 棘轮负责轮换根密钥，对称棘轮负责派生每条消息的密钥，再用 AEAD 加密并携带头部。但真正落到 Go 工程里，难点并不在“算出密钥”，而在**状态机一致性**：

- 消息会丢失、延迟、乱序、重复，接收方必须缓存被跳过的消息密钥；
- 每收到一条消息，状态可能推进多次（跳过旧链、DH 棘轮、推进当前链），任何一步失败都不能污染内存状态；
- 状态要落库，进程可能在“算完新密钥”和“写库”之间崩溃；
- 攻击者可以伪造超大 `N`/`PN`、重复旧头部、重放消息，把缓存和 CPU 打爆；
- X3DH 的预密钥是一次性资源，删除时机、签名校验、身份绑定任一处理错，安全性都会归零。

下面给出一个可直接对照阅读的 Go 最小核心实现，再逐条拆解踩坑。示例聚焦协议状态机与密码学拼装，**不包含网络传输、存储层、设备管理与身份信任模型**；上线前仍需按第 4 节做测试与对抗验证。

## 数据流转

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    Note over B: 发布 Bundle: IK_B, SPK_B, 签名, 一次性 OPK_B
    A->>A: 验签，生成 EK_A，计算 X3DH 共享密钥 SK
    A->>B: 初始消息: IK_A, EK_A, OPK 标识, header{DH,PN,N}, AEAD 密文
    B->>B: 用 SPK/OPK 私钥复算 SK，删除已用 OPK
    B->>B: 首次 DH 棘轮，解密并推进接收链
    B-->>A: 回复: header{新 DH_B,PN,N} + 密文
    A->>A: 跳过旧链到 PN，DH 棘轮，派生新发送链
```

## 核心实现

以下代码放在同一个 `ratchet` 包内，依赖：

```go
import (
	"bytes"
	"crypto/aes"
	"crypto/cipher"
	"crypto/ecdh"
	"crypto/hmac"
	"crypto/rand"
	"crypto/sha256"
	"encoding/binary"
	"errors"
	"fmt"
	"io"

	"golang.org/x/crypto/hkdf"
)
```

### 1. X3DH 初始握手

Bob 预先发布签名预密钥包：身份公钥 `IK_B`、签名预密钥 `SPK_B` 及其签名、一个一次性预密钥 `OPK_B`。Alice 验证 `SPK_B` 签名后生成临时密钥 `EK_A`，计算：

```text
DH1 = DH(IK_A, SPK_B)
DH2 = DH(EK_A, IK_B)
DH3 = DH(EK_A, SPK_B)
DH4 = DH(EK_A, OPK_B)   // 有 OPK 时才有
SK  = HKDF-SHA256(salt=32 字节 0, IKM=F || DH1 || DH2 || DH3 || DH4, info="x3dh-sk-v1")
```

`F` 是 X25519 规范要求的域分隔前缀（32 字节 `0xFF`），防止不同曲线的 DH 输出混用。

```go
type dhPair struct {
	priv *ecdh.PrivateKey
	pub  *ecdh.PublicKey
}

func x3dhSK(ikA, ekA *ecdh.PrivateKey, ikB, spkB, opkB *ecdh.PublicKey) ([]byte, error) {
	pairs := []dhPair{
		{ikA, spkB}, // DH1
		{ekA, ikB},  // DH2
		{ekA, spkB}, // DH3
	}
	if opkB != nil {
		pairs = append(pairs, dhPair{ekA, opkB}) // DH4
	}
	ikm := make([]byte, 0, 32+32*len(pairs))
	ikm = append(ikm, bytes.Repeat([]byte{0xFF}, 32)...)
	for _, p := range pairs {
		out, err := dh(p.priv, p.pub)
		if err != nil {
			return nil, err
		}
		ikm = append(ikm, out...)
	}
	r := hkdf.New(sha256.New, ikm, make([]byte, 32), []byte("x3dh-sk-v1"))
	sk := make([]byte, 32)
	if _, err := io.ReadFull(r, sk); err != nil {
		return nil, err
	}
	return sk, nil
}
```

Alice 用 `SK` 初始化双棘轮：`DHs` 为新生成的棘轮密钥，`DHr` 取 `SPK_B`；Bob 用 `SK` 初始化 `DHs = SPK_B` 私钥、`DHr = nil`，等收到 Alice 首条消息后再完成第一次 DH 棘轮。

### 2. 状态结构与 KDF

```go
type Header struct {
	DH [32]byte // 发送方当前棘轮公钥
	PN uint32   // 上一条发送链的消息数
	N  uint32   // 当前发送链中的序号
}

type skipKey struct {
	dh [32]byte
	n  uint32
}

type State struct {
	DHs     *ecdh.PrivateKey        // 本地棘轮私钥
	DHr     *ecdh.PublicKey         // 对端棘轮公钥
	RK      []byte                  // 根密钥 32B
	CKs     []byte                  // 发送链密钥 32B
	CKr     []byte                  // 接收链密钥 32B
	Ns      uint32                  // 已发送条数
	Nr      uint32                  // 已接收条数
	PN      uint32                  // 上一次发送链长度
	Skipped map[skipKey][]byte      // 跳过的消息密钥，需持久化并限量
}
```

由 X3DH 共享密钥初始化双方状态：

```go
func NewAlice(sk []byte, bobSPK *ecdh.PublicKey) (*State, error) {
	dhs, err := ecdh.X25519().GenerateKey(rand.Reader)
	if err != nil {
		return nil, err
	}
	out, err := dh(dhs, bobSPK)
	if err != nil {
		return nil, err
	}
	rk, cks, err := kdfRK(sk, out)
	if err != nil {
		return nil, err
	}
	return &State{
		DHs: dhs, DHr: bobSPK, RK: rk, CKs: cks,
		Skipped: map[skipKey][]byte{},
	}, nil
}

func NewBob(sk []byte, bobSPKPriv *ecdh.PrivateKey) *State {
	return &State{
		DHs: bobSPKPriv, RK: append([]byte(nil), sk...),
		Skipped: map[skipKey][]byte{},
	}
}
```

两个 KDF 必须做**域分隔**，且双方派生顺序一致：

```go
const maxSkip = 1000

func kdfRK(rk, dhOut []byte) (rkNext, ck []byte, err error) {
	if len(rk) != 32 {
		return nil, nil, errors.New("kdf_rk: bad root key length")
	}
	r := hkdf.New(sha256.New, dhOut, rk, []byte("dr-root-v1"))
	out := make([]byte, 64)
	if _, err := io.ReadFull(r, out); err != nil {
		return nil, nil, err
	}
	return out[:32], out[32:], nil
}

func kdfCK(ck []byte) (mk, next []byte, err error) {
	if len(ck) != 32 {
		return nil, nil, errors.New("kdf_ck: bad chain key length")
	}
	h1 := hmac.New(sha256.New, ck)
	h1.Write([]byte("dr-msg-key-v1"))
	mk = h1.Sum(nil)
	h2 := hmac.New(sha256.New, ck)
	h2.Write([]byte("dr-chain-key-v1"))
	next = h2.Sum(nil)
	return mk, next, nil
}
```

注意：`kdfRK` 里不要放“发送方/接收方”角色标签。发起方算出来当 `CKs`，接收方算出来当 `CKr`，两边的输入必须完全一致，否则 DH 棘轮后链路直接断开。

### 3. AEAD、头部认证与状态推进

头部必须进 AEAD 的附加认证数据（AD），同时把会话标识/双方身份公钥等上下文一并绑定，防止攻击者篡改 `DH`/`PN`/`N` 或跨会话搬移密文。

```go
func (h Header) encode() []byte {
	b := make([]byte, 4+32+4+4)
	binary.BigEndian.PutUint32(b[0:4], 1) // 协议版本
	copy(b[4:36], h.DH[:])
	binary.BigEndian.PutUint32(b[36:40], h.PN)
	binary.BigEndian.PutUint32(b[40:44], h.N)
	return b
}

func nonceFor(mk []byte) []byte {
	h := hmac.New(sha256.New, mk)
	h.Write([]byte("dr-nonce-v1"))
	return h.Sum(nil)[:12]
}

func seal(mk, hdr, plaintext, ad []byte) ([]byte, error) {
	block, err := aes.NewCipher(mk)
	if err != nil {
		return nil, err
	}
	aead, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}
	aad := append(append([]byte(nil), hdr...), ad...)
	return aead.Seal(nil, nonceFor(mk), plaintext, aad), nil
}

func open(mk, hdr, ciphertext, ad []byte) ([]byte, error) {
	block, err := aes.NewCipher(mk)
	if err != nil {
		return nil, err
	}
	aead, err := cipher.NewGCM(block)
	if err != nil {
		return nil, err
	}
	aad := append(append([]byte(nil), hdr...), ad...)
	pt, err := aead.Open(nil, nonceFor(mk), ciphertext, aad)
	if err != nil {
		return nil, errors.New("aead: decrypt failed")
	}
	return pt, nil
}
```

所有状态变更都先复制再提交，解密或认证失败时原状态不变：

```go
func (s *State) Clone() (*State, error) {
	n := *s
	if s.DHs != nil {
		k, err := ecdh.X25519().NewPrivateKey(s.DHs.Bytes())
		if err != nil {
			return nil, err
		}
		n.DHs = k
	}
	if s.DHr != nil {
		k, err := ecdh.X25519().NewPublicKey(s.DHr.Bytes())
		if err != nil {
			return nil, err
		}
		n.DHr = k
	}
	n.RK = append([]byte(nil), s.RK...)
	n.CKs = append([]byte(nil), s.CKs...)
	n.CKr = append([]byte(nil), s.CKr...)
	n.Skipped = make(map[skipKey][]byte, len(s.Skipped))
	for k, v := range s.Skipped {
		n.Skipped[k] = append([]byte(nil), v...)
	}
	return &n, nil
}

func (s *State) Encrypt(plaintext, ad []byte) (Header, []byte, error) {
	if s.DHs == nil || len(s.CKs) == 0 {
		return Header{}, nil, errors.New("ratchet: sending chain not initialized")
	}
	work, err := s.Clone()
	if err != nil {
		return Header{}, nil, err
	}
	h := Header{PN: work.PN, N: work.Ns}
	copy(h.DH[:], work.DHs.PublicKey().Bytes())
	mk, next, err := kdfCK(work.CKs)
	if err != nil {
		return Header{}, nil, err
	}
	ct, err := seal(mk, h.encode(), plaintext, ad)
	if err != nil {
		return Header{}, nil, err
	}
	work.CKs = next
	work.Ns++
	*s = *work
	return h, ct, nil
}

func (s *State) Decrypt(h Header, ciphertext, ad []byte) ([]byte, error) {
	work, err := s.Clone()
	if err != nil {
		return nil, err
	}
	pt, err := work.decrypt(h, ciphertext, ad)
	if err != nil {
		return nil, err
	}
	*s = *work
	return pt, nil
}

func (s *State) decrypt(h Header, ciphertext, ad []byte) ([]byte, error) {
	// 1) 先查跳过密钥缓存，命中后立即删除，防止重放
	key := skipKey{dh: h.DH, n: h.N}
	if mk, ok := s.Skipped[key]; ok {
		pt, err := open(mk, h.encode(), ciphertext, ad)
		if err != nil {
			return nil, errors.New("ratchet: skipped key decrypt failed")
		}
		delete(s.Skipped, key)
		return pt, nil
	}
	remote, err := ecdh.X25519().NewPublicKey(h.DH[:])
	if err != nil {
		return nil, errors.New("ratchet: invalid header dh")
	}
	// 2) 对端换了棘轮公钥：先补齐旧接收链，再做 DH 棘轮
	if s.DHr == nil || !hmac.Equal(s.DHr.Bytes(), h.DH[:]) {
		if err := s.skipKeysTo(h.PN); err != nil {
			return nil, err
		}
		if err := s.dhRatchet(remote); err != nil {
			return nil, err
		}
	}
	// 3) 当前链内跳过 h.N 之前的消息
	if h.N < s.Nr {
		return nil, errors.New("ratchet: replayed or too-old message")
	}
	if err := s.skipKeysTo(h.N); err != nil {
		return nil, err
	}
	if len(s.CKr) == 0 {
		return nil, errors.New("ratchet: receiving chain not initialized")
	}
	mk, next, err := kdfCK(s.CKr)
	if err != nil {
		return nil, err
	}
	pt, err := open(mk, h.encode(), ciphertext, ad)
	if err != nil {
		return nil, errors.New("ratchet: decrypt failed")
	}
	s.CKr = next
	s.Nr++
	return pt, nil
}

func (s *State) skipKeysTo(until uint32) error {
	if until < s.Nr {
		return fmt.Errorf("ratchet: skip target %d behind Nr %d", until, s.Nr)
	}
	if until == s.Nr {
		return nil
	}
	if s.DHr == nil || len(s.CKr) == 0 {
		return errors.New("ratchet: no receiving chain to skip")
	}
	if until-s.Nr > maxSkip {
		return errors.New("ratchet: skip window exceeded")
	}
	var d [32]byte
	copy(d[:], s.DHr.Bytes())
	for s.Nr < until {
		if len(s.Skipped) >= maxSkip {
			return errors.New("ratchet: skipped key limit exceeded")
		}
		mk, next, err := kdfCK(s.CKr)
		if err != nil {
			return err
		}
		s.Skipped[skipKey{dh: d, n: s.Nr}] = mk
		s.CKr = next
		s.Nr++
	}
	return nil
}

func (s *State) dhRatchet(remote *ecdh.PublicKey) error {
	s.PN = s.Ns
	s.Ns, s.Nr = 0, 0
	s.DHr = remote
	out, err := dh(s.DHs, remote)
	if err != nil {
		return err
	}
	rk1, ckr, err := kdfRK(s.RK, out)
	if err != nil {
		return err
	}
	s.RK, s.CKr = rk1, ckr
	next, err := ecdh.X25519().GenerateKey(rand.Reader)
	if err != nil {
		return err
	}
	s.DHs = next
	out2, err := dh(s.DHs, remote)
	if err != nil {
		return err
	}
	rk2, cks, err := kdfRK(s.RK, out2)
	if err != nil {
		return err
	}
	s.RK, s.CKs = rk2, cks
	return nil
}

func dh(priv *ecdh.PrivateKey, pub *ecdh.PublicKey) ([]byte, error) {
	secret, err := priv.ECDH(pub)
	if err != nil {
		return nil, fmt.Errorf("dh: %w", err)
	}
	for _, b := range secret {
		if b != 0 {
			return secret, nil
		}
	}
	return nil, errors.New("dh: all-zero shared secret")
}
```

## 示例：乱序、跳链与重放

假设 Alice 连续发 3 条消息 `m0/m1/m2`，只有 `m2` 先到，随后 `m0`、`m1` 乱序到达：

| 步骤 | 行为 | 状态变化 |
| --- | --- | --- |
| A 发 m0 | header `{A0, pn=0, n=0}` | `Ns: 0→1` |
| A 发 m1 | header `{A0, pn=0, n=1}` | `Ns: 1→2` |
| A 发 m2 | header `{A0, pn=0, n=2}` | `Ns: 2→3` |
| B 收 m2 | 首次收 A0，先 DH 棘轮；当前链跳到 `n=2` | 缓存 `(A0,0)`、`(A0,1)` 的密钥，`Nr=3`，解密 m2 |
| B 收 m0 | 命中缓存 `(A0,0)`，用后即删 | 解密成功 |
| 重放 m0 | 缓存已无该 key，且 `0 < Nr` | 拒绝：`replayed or too-old message` |
| B 回复 m3 | 首次回复 header `{B1, pn=0, n=0}` | B 的 `Ns: 0→1`；A 收到后做 DH 棘轮，A 下次发送 `pn=3` |

`PN` 的语义是“**上一条发送链**一共发了多少条”。`dhRatchet` 里必须先取旧 `Ns` 写入 `PN`，再把 `Ns` 清零；顺序反过来就会让对端少跳或多跳一条。

一个最小乱序测试：

```go
func TestOutOfOrder(t *testing.T) {
	sk := make([]byte, 32)
	if _, err := rand.Read(sk); err != nil {
		t.Fatal(err)
	}
	spk, err := ecdh.X25519().GenerateKey(rand.Reader)
	if err != nil {
		t.Fatal(err)
	}
	alice, err := NewAlice(sk, spk.PublicKey())
	if err != nil {
		t.Fatal(err)
	}
	bob := NewBob(sk, spk)

	var hdrs [3]Header
	var cts [3][]byte
	for i := 0; i < 3; i++ {
		h, c, err := alice.Encrypt([]byte(fmt.Sprintf("m%d", i)), []byte("session-1"))
		if err != nil {
			t.Fatal(err)
		}
		hdrs[i], cts[i] = h, c
	}
	if pt, err := bob.Decrypt(hdrs[2], cts[2], []byte("session-1")); err != nil || string(pt) != "m2" {
		t.Fatalf("m2: %v %q", err, pt)
	}
	if pt, err := bob.Decrypt(hdrs[0], cts[0], []byte("session-1")); err != nil || string(pt) != "m0" {
		t.Fatalf("m0: %v %q", err, pt)
	}
	if _, err := bob.Decrypt(hdrs[0], cts[0], []byte("session-1")); err == nil {
		t.Fatal("replay accepted")
	}
	if pt, err := bob.Decrypt(hdrs[1], cts[1], []byte("session-1")); err != nil || string(pt) != "m1" {
		t.Fatalf("m1: %v %q", err, pt)
	}
}
```

## 十二个工程坑

1. **KDF 域分隔缺失**：根密钥、发送链、接收链、消息密钥、nonce 共用一个 HKDF/HMAC 标签，或者把 `CK` 同时当 AEAD key 和 HMAC key，会破坏安全证明。每个用途使用独立常量前缀；`kdfRK` 的 info 不要带角色，保证双方派生一致。
2. **AEAD nonce 复用**：同一 `mk` 必须只加密一条消息；不要“失败后拿旧状态重试一条新明文”。如果发送失败要重试，只能重发同一份密文，或推进状态换新 `mk`。`AES-GCM` 的 96 位 nonce 复用会直接泄露明文关系。
3. **头部没进 AD**：只加密 body、不把 `DH/PN/N` 与会话上下文放进 AAD，攻击者可篡改头部触发错误跳链或跨会话替换密文。AAD 至少包含：版本、`Header`、双方身份公钥或会话 ID。
4. **解密失败却推进了状态**：在 `Decrypt` 里直接改 `s.CKr/s.Nr/s.Skipped`，认证失败后状态已前进，后续消息永久解不开。必须 `Clone()` 后操作、成功再提交；落库时用事务/CAS 保证“状态和明文提交”原子。
5. **`PN` 与棘轮顺序写反**：DH 棘轮前必须先按 `header.PN` 补齐旧接收链，再切到新接收链；`PN` 必须取旧 `Ns`。先切链再补旧链、或先清 `Ns` 再赋 `PN`，都会在“对方发完 N 条后第一次回复”时丢消息。
6. **跳过密钥无上限**：攻击者构造 `N=4_000_000_000` 或持续丢包，会让接收方派生并缓存海量密钥直至 OOM。要同时限制单次跳过量、全局 skipped 表数量、条目 TTL，超限直接拒绝并告警。
7. **重放与重复投递**：跳过密钥“用后即删”，已推进的消息序号再出现直接拒绝；多设备/多会话不要共用同一 `Skipped` 表或同一把会话密钥，防跨设备重放与状态串线。
8. **X3DH 预密钥生命周期**：`OPK` 必须一用一删；Bob 只有认证解密成功后才能删私钥，否则首条消息丢失会导致会话不可恢复。初始消息需带 OPK 标识并处理“标识不存在/已被用”的分支（重新拉 Bundle）；`SPK` 要定期轮换，旧 `SPK` 保留窗口要覆盖在途消息。
9. **只算共享密钥不验身份**：不验证 `SPK` 签名、不绑定双方 `IK`、不做身份变更提示，中间人可替换 Bundle。需校验签名、把 `IK` 绑定进 AAD，并提供身份密钥变更告警/指纹确认（TOFU 或 pinning）。
10. **持久化与崩溃窗口**：`ecdh.PrivateKey`、`map` 不能直接 JSON 序列化，需存原始字节与版本号；表结构升级要可迁移。加密成功但状态未落盘就崩溃、或状态落盘但密文没发出，要有明确恢复语义；不要把“重试新明文”建立在旧状态上。
11. **Go 并发与内存细节**：同一会话的 `Encrypt/Decrypt` 必须串行（按会话加锁或 actor）；`map` 不支持并发读写；不要保留指向调用方切片的引用，取出的密钥副本及时清理（Go GC 无法保证清零，敏感场景可用 `zero` 写零后丢弃）；比较签名/摘要用 `hmac.Equal` 或 `subtle.ConstantTimeCompare`，不要用 `==`；不要用 `math/rand`，必须 `crypto/rand`。
12. **头部与输入校验缺失**：协议版本、DH 公钥长度、密文长度、`N/PN` 上界、单条消息大小都要校验；`ecdh` 会拒绝部分非法点，但自己仍要检查全零共享密钥并确认错误路径不打印密钥材料。错误消息统一对外模糊化，细节只写内部脱敏日志，避免成为 oracle。

## 测试与验证

- **性质测试**：随机生成 100–1000 条消息，模拟随机丢弃、乱序、重复投递，断言最终收到的明文集合与顺序无关且重复必败；
- **双向棘轮**：交替发送多轮（A→B 若干条、B→A 若干条），验证每次换 DH 后双方 `RH/CKs/CKr` 一致、`PN` 正确；
- **边界测试**：`N=0`、恰好 `maxSkip`、超过 `maxSkip`、`PN` 大于已接收数、超大头部、坏版本、非法公钥、全零共享密钥；
- **崩溃与持久化**：在每次 Encrypt/Decrypt 后 dump 状态并重建，验证从任意快照恢复后仍可继续；模拟“状态未写回”的回滚场景；
- **并发测试**：同一会话并发加解密必须被锁串行化，运行 `go test -race`；不同会话并发互不阻塞；
- **互操作/向量测试**：若需对接其他实现，使用固定密钥对与确定性输入生成测试向量，跨实现逐字节对齐，不要只做“自己加密自己解密”。

## 结果与边界

- 这份实现把状态机拆成“跳过旧链 → DH 棘轮 → 跳过当前链 → AEAD 解密 → 原子提交”五步，乱序、重放、失败回滚都能在单测里稳定复现；
- 文中核心代码块拼装后在 Go 1.26.3 下编译通过；乱序/重放用例，以及 4 轮双向交替（每轮各 3 条）下发与 DH 棘轮测试均通过；
- 代码为协议核心参考实现，未包含网络、数据库、身份信任与多设备路由；没有做吞吐/延迟压测，性能取决于存储事务与锁粒度；
- 安全结论依赖正确的密钥管理、随机源与部署环境；任何一处密钥落盘明文、日志泄漏或预密钥复用，都会让协议优势失效。

## 收获

双棘轮真正难的不是公式，而是**把“密钥派生”和“状态推进”做成可回滚、可持久化、可验证的边界**：KDF 要域分隔，AEAD 要绑定头部，状态要先复制后提交，跳过密钥要限量并随用随删，X3DH 预密钥要一次性且先认证后删除。把这五条钉死，剩下的才是业务层的事。
