# hpke

[English](README.md) | 简体中文

纯 Lin 实现的 [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) 混合公钥加密（HPKE）库，零外部依赖（直接基于 `std.crypto`、`std.hash` 与 `std.rand`），全仓 `0 unsafe`，提供 `@NoGC` 流式 `LabeledExtract` / 零分配密钥调度与中间秘密缓冲区显式清零。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0-rc.1`

## 安装

```toml
[dependencies]
"lin-community/hpke" = "0.1.2"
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
lin test --no-cache .
lin test --no-cache --race .
lin bench --opt speed --samples 5 --time 300ms .
```

Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`，`--opt speed --samples 5 --time 300ms`）`0.1.1` 与 `0.1.2`（流式 `@NoGC` `HmacSha256Key` / 零分配密钥调度 + 展开 `ComputeNonce`，`0 unsafe`）前后对比：

| 基准项 | `0.1.1` 中位数（分配） | `0.1.2` 中位数（分配） | 提升 |
| --- | --- | --- | --- |
| `BenchHpkeSeal1KB_Aes128Gcm` | `495.2 us`（`2.6 KB / 31a`） | **`490.8 us`**（**`861 B / 1a`**） | **分配减少 96.8%**（X25519 主导） |
| `BenchHpkeOpen1KB_Aes128Gcm` | `492.3 us`（`1.7 KB / 19a`） | **`488.0 us`**（**`861 B / 2a`**） | **分配减少 89.5%**（X25519 主导） |
| `BenchHpkeSeal1KB_ChaCha20` | `496.1 us`（`2.5 KB / 30a`） | **`492.0 us`**（**`1.7 KB / 3a`**） | **分配减少 90.0%**（X25519 主导） |
| `BenchHpkeLabeledKdf` | `2.2 us`（`288 B / 6a`） | **`2.0 us`**（**`81 B / 2a`**） | **1.10x 提速，堆分配减少 3.6x** |
| `BenchHpkeContextSeal1KB_Aes128Gcm` | `851.7 ns`（`1.12 GB/s`） | **`826.4 ns`**（**`1.15 GB/s`**） | **1.03x 提速** |
| `BenchHpkeEncapDecap` | `960.3 us`（`0 B / 0a`） | **`959.4 us`**（**`0 B / 0a`**） | X25519 主导（`0 B / 0`） |

测试严格核验官方 RFC 9180 附录 A.1（`AES-128-GCM`，Base + PSK）与附录 A.2（`ChaCha20Poly1305`，Base + PSK）KAT 测试向量、`AES-256-GCM` 往返、流式 KDF 与 `std.crypto` 参考一致性、密钥导出、AAD 篡改拒绝、序号溢出拒绝以及并发 `--race` 安全性。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
