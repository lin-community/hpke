# hpke

English | [简体中文](README.zh-CN.md)

Pure-Lin implementation of [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) Hybrid Public Key Encryption (HPKE) with zero external dependencies (built directly on `std.crypto`, `std.hash`, and `std.rand`), featuring `0 unsafe`, `@NoGC` streaming `LabeledExtract` / key-schedule derivation, and volatile zeroization of intermediate secret buffers.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/hpke" = "0.1.5"
```

## Supported Algorithms

- **KEM**: `DHKEM(X25519, HKDF-SHA256)` (`0x0020`)
- **KDF**: `HKDF-SHA256` (`0x0001`)
- **AEAD**:
  - `AES-128-GCM` (`0x0001`)
  - `AES-256-GCM` (`0x0002`)
  - `ChaCha20Poly1305` (`0x0003`)
- **Modes**:
  - `Base` (`0x00`): `SetupBaseSender`, `SetupBaseReceiver`, `SealBase`, `OpenBase`
  - `PSK` (`0x01`): `SetupPskSender`, `SetupPskReceiver`, `SealPsk`, `OpenPsk`
- **Secret Export**: `SenderContext.Export` and `ReceiverContext.Export`

## Usage

```lin
import hpke

fun Example() -> Unit ! hpke.HpkeError {
	let suite = hpke.CipherSuite.X25519HkdfSha256Aes128Gcm()
	let kpR = try hpke.GenerateKeyPair()

	// Single-shot encryption / decryption
	let sealed = try hpke.SealBase(suite, kpR.publicKey.AsSlice(), b"info", b"aad", b"hello hpke")
	let pt = try hpke.OpenBase(
		suite,
		sealed.enc.AsSlice(),
		kpR.privateKey.AsSlice(),
		b"info",
		b"aad",
		sealed.ciphertext.AsSlice()
	)

	// Multi-message context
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

## Testing & Benchmarks

```zsh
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

Apple Silicon (`aarch64-macos`, `Lin 0.22.0` GA, `lin bench --opt speed --time 150ms --samples 3 .`, `0 unsafe`):

| Benchmark | Median | Mean | Throughput | Alloc / op |
| --- | ---: | ---: | ---: | ---: |
| `BenchHpkeEncapDecap` | **`1.1 ms`** | `1.1 ms` | — | **`0 B / 0`** |
| `BenchHpkeSeal1KB_Aes128Gcm` | **`518.2 us`** | `518.1 us` | `1.9 MB/s` | `1.8 KB / 3` |
| `BenchHpkeOpen1KB_Aes128Gcm` | **`517.7 us`** | `517.1 us` | `1.9 MB/s` | **`0 B / 0`** |
| `BenchHpkeSeal1KB_ChaCha20` | **`514.3 us`** | `514.0 us` | `1.9 MB/s` | **`0 B / 0`** |
| `BenchHpkeLabeledKdf` | **`2.1 us`** | `2.1 us` | — | `80 B / 2` |
| `BenchHpkeContextSeal1KB_Aes128Gcm` | **`877.0 ns`** | `886.5 ns` | **`1.09 GB/s`** | `1.3 KB / 2` |

Tests verify byte-for-byte compliance against official RFC 9180 Appendix A.1 (`AES-128-GCM`, Base + PSK) and Appendix A.2 (`ChaCha20Poly1305`, Base + PSK) Known-Answer Test vectors, low-order X25519 key rejection, cross-mode Base/PSK confusion rejection, bit-flip and truncation fuzzing, replay/out-of-order sequence protection, exporter bounds, zeroized-context denial, and concurrent `--race`/`--ubsan` safety. This pure-Lin software implementation has **not** undergone FIPS 140-3 certification.

## License

Apache-2.0. See [LICENSE](LICENSE).
