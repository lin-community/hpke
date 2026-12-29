# hpke

English | [简体中文](README.zh-CN.md)

Pure-Lin implementation of [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180) Hybrid Public Key Encryption (HPKE) with zero external dependencies (built directly on `std.crypto` and `std.rand`), with `@NoGC` pure AEAD/KDF/KEM metadata and suite-id helpers.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Installation

```toml
[dependencies]
"lin-community/hpke" = "0.1.1"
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
lin fmt --check
lin check --deny-warnings
lin test --no-cache
lin bench . --samples 5 --time 200ms
```

Tests verify byte-for-byte compliance against official RFC 9180 Appendix A.1 (`AES-128-GCM`, Base + PSK) and Appendix A.2 (`ChaCha20Poly1305`, Base + PSK) Known-Answer Test vectors, `AES-256-GCM` round-trips, secret export, AAD tamper rejection, and sequence number overflow rejection.

## License

Apache-2.0. See [LICENSE](LICENSE).
