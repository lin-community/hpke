# hpke

[English](README.md) | 简体中文

纯 Lin 实现的 [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) 混合公钥加密（HPKE）库，零外部依赖（直接基于 `std.crypto`、`std.hash` 与 `std.rand`），全仓 `0 unsafe`，提供 `@NoGC` 流式 `LabeledExtract` / 零分配密钥调度与中间秘密缓冲区显式清零。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 安装

```toml
[dependencies]
"lin-community/hpke" = "0.1.5"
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
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --deny-warnings --target x86_64-linux .
lin check --deny-warnings --target x86_64-windows .
lin check --deny-warnings --target wasm32-wasi .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
lin bench --opt speed --time 150ms --samples 3 .
```

Apple Silicon（`aarch64-macos`，`Lin 0.22.0` GA，`lin bench --opt speed --time 150ms --samples 3 .`，`0 unsafe`）：

| 基准项 | 中位数 | 均值 | 吞吐量 | 分配 / 次 |
| --- | ---: | ---: | ---: | ---: |
| `BenchHpkeEncapDecap` | **`1.1 ms`** | `1.1 ms` | — | **`0 B / 0`** |
| `BenchHpkeSeal1KB_Aes128Gcm` | **`518.2 us`** | `518.1 us` | `1.9 MB/s` | `1.8 KB / 3` |
| `BenchHpkeOpen1KB_Aes128Gcm` | **`517.7 us`** | `517.1 us` | `1.9 MB/s` | **`0 B / 0`** |
| `BenchHpkeSeal1KB_ChaCha20` | **`514.3 us`** | `514.0 us` | `1.9 MB/s` | **`0 B / 0`** |
| `BenchHpkeLabeledKdf` | **`2.1 us`** | `2.1 us` | — | `80 B / 2` |
| `BenchHpkeContextSeal1KB_Aes128Gcm` | **`877.0 ns`** | `886.5 ns` | **`1.09 GB/s`** | `1.3 KB / 2` |

测试严格核验官方 RFC 9180 附录 A.1（`AES-128-GCM`，Base + PSK）与附录 A.2（`ChaCha20Poly1305`，Base + PSK）KAT 测试向量、低阶 X25519 公钥拒绝、Base/PSK 跨模式混淆拒绝、位翻转与截断模糊测试、防重放与乱序序号保护、导出器边界、清零后拒绝访问以及并发 `--race`/`--ubsan` 安全性。本纯 Lin 软件实现**未**经过 FIPS 140-3 认证。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
