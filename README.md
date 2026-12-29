# hpke

English | [简体中文](README.zh-CN.md)

Pure-Lin implementation of [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) Hybrid Public Key Encryption (HPKE) with zero external dependencies (built directly on `std.crypto`, `std.hash`, and `std.rand`), featuring `0 unsafe`, `@NoGC` streaming `LabeledExtract` / key-schedule derivation, and volatile zeroization of intermediate secret buffers.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0-rc.1`

## Installation

```toml
[dependencies]
"lin-community/hpke" = "0.1.2"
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
lin test --no-cache .
lin test --no-cache --race .
lin bench --opt speed --samples 5 --time 300ms .
```

Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `--opt speed --samples 5 --time 300ms`) before (`0.1.1`) vs after (`0.1.2` streaming `@NoGC` `HmacSha256Key` / zero-alloc key schedule + unrolled `ComputeNonce`, `0 unsafe`):

| Benchmark | `0.1.1` Median (allocs) | `0.1.2` Median (allocs) | Improvement |
| --- | --- | --- | --- |
| `BenchHpkeSeal1KB_Aes128Gcm` | `495.2 us` (`2.6 KB / 31a`) | **`490.8 us`** (**`861 B / 1a`**) | **96.8% fewer allocs** (X25519-bound) |
| `BenchHpkeOpen1KB_Aes128Gcm` | `492.3 us` (`1.7 KB / 19a`) | **`488.0 us`** (**`861 B / 2a`**) | **89.5% fewer allocs** (X25519-bound) |
| `BenchHpkeSeal1KB_ChaCha20` | `496.1 us` (`2.5 KB / 30a`) | **`492.0 us`** (**`1.7 KB / 3a`**) | **90.0% fewer allocs** (X25519-bound) |
| `BenchHpkeLabeledKdf` | `2.2 us` (`288 B / 6a`) | **`2.0 us`** (**`81 B / 2a`**) | **1.10x faster, 3.6x less heap** |
| `BenchHpkeContextSeal1KB_Aes128Gcm` | `851.7 ns` (`1.12 GB/s`) | **`826.4 ns`** (**`1.15 GB/s`**) | **1.03x faster** |
| `BenchHpkeEncapDecap` | `960.3 us` (`0 B / 0a`) | **`959.4 us`** (**`0 B / 0a`**) | X25519-bound (`0 B / 0`) |

Tests verify byte-for-byte compliance against official RFC 9180 Appendix A.1 (`AES-128-GCM`, Base + PSK) and Appendix A.2 (`ChaCha20Poly1305`, Base + PSK) Known-Answer Test vectors, `AES-256-GCM` round-trips, streaming KDF parity against `std.crypto`, secret export, AAD tamper rejection, sequence number overflow rejection, and concurrent `--race` safety.

## License

Apache-2.0. See [LICENSE](LICENSE).
