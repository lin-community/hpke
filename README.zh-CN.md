# hpke

[English](README.md) | 简体中文

纯 Lin 实现的 [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) 混合公钥加密（HPKE）库，零外部依赖（直接基于 `std.crypto` 与 `std.rand`），纯算法元数据与 suite-id 辅助函数标注 `@NoGC`。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/hpke" = "0.1.1"
```

## 支持的算法

- **KEM**：`DHKEM(X25519, HKDF-SHA256)`（`0x0020`）
- **KDF**：`HKDF-SHA256`（`0x0001`）
- **AEAD**：
  - `AES-128-GCM`（`0x0001`）
  - `AES-256-GCM`（`0x0002`）
  - `ChaCha20Poly1305`（`0x0003`）
- **模式**：
  - `Base`（`0x00`）：`SetupBaseSender`、`SetupBaseReceiver`、`SealBase`、`OpenBase`
  - `PSK`（`0x01`）：`SetupPskSender`、`SetupPskReceiver`、`SealPsk`、`OpenPsk`
- **密钥导出**：`SenderContext.Export` 与 `ReceiverContext.Export`

## 用法

```lin
import hpke

fun Example() -> Unit ! hpke.HpkeError {
	let suite = hpke.CipherSuite.X25519HkdfSha256Aes128Gcm()
	let kpR = try hpke.GenerateKeyPair()

	// 单次加密 / 解密
	let sealed = try hpke.SealBase(suite, kpR.publicKey.AsSlice(), b"info", b"aad", b"hello hpke")
	let pt = try hpke.OpenBase(
		suite,
		sealed.enc.AsSlice(),
		kpR.privateKey.AsSlice(),
		b"info",
		b"aad",
		sealed.ciphertext.AsSlice()
	)

	// 多消息上下文
	let setup = try hpke.SetupBaseSender(suite, kpR.publicKey.AsSlice(), b"info")
	var sender = setup.context
	var receiver = try hpke.SetupBaseReceiver(suite, setup.enc.AsSlice(), kpR.privateKey.AsSlice(), b"info")

	let ct0 = try sender.Seal(b"aad-0", b"msg-0")
	let pt0 = try receiver.Open(b"aad-0", ct0.AsSlice())
	let ct1 = try sender.Seal(b"aad-1", b"msg-1")
	let pt1 = try receiver.Open(b"aad-1", ct1.AsSlice())
	_ = pt
	_ = pt0
	_ = pt1
	.Ok(.())
}
```

## 测试与基准

```bash
lin fmt --check
lin check --deny-warnings
lin test --no-cache
lin bench . --samples 5 --time 200ms
```

测试严格核验官方 RFC 9180 附录 A.1（`AES-128-GCM`，Base + PSK）与附录 A.2（`ChaCha20Poly1305`，Base + PSK）KAT 测试向量、`AES-256-GCM` 往返、密钥导出、AAD 篡改拒绝与序号溢出拒绝。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
