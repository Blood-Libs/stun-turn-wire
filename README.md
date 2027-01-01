# `stun_turn_wire` — Pure Blood Zero-Alloc STUN / TURN / ICE Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/stun-turn-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/stun-turn-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/stun-turn-wire@v0.1.0 --name stun_turn_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/stun-turn-wire/](https://blood-libs.github.io/stun-turn-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.250 ms | 0.300 ms | **Blood 1.20× faster** |
| WASM32 `Oz` gz | 7.5 KiB | 18.8 KiB | -60% |
| Native ELF / RSS | 149.8 KiB / 1600 KiB | 310.9 KiB / 2168 KiB | -52% ELF |
| LLVM Tests | 32/32 passed (1.35s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, clean-room, zero-allocation binary wire codec for **STUN (RFC 5389 / RFC 8489)**,
**TURN (RFC 5766 / RFC 8656 / RFC 6062)**, and **ICE (RFC 8445)** in pure **Blood `v0.0.26`**,
including built-in pure Blood cryptographic checksums and authentication primitives.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (stdlib only), zero I/O — works identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation parsers & verifiers:** `StunMessageView` (`@derive(Copy)`, 44 bytes),
  `AttrIter` (`@derive(Copy)`), `ChannelDataView` (`@derive(Copy)`), `decode_attr_view`,
  `parse_xor_address`, `verify_fingerprint`, `verify_integrity_sha1`, `verify_integrity_sha256`,
  and long-term MD5/SHA-256 key verification all execute with **0 heap allocations** (proved by
  `@budget(max_heap_allocs: 0)` tests).
- **Built-in pure Blood integrity & key derivation:** CRC-32 IEEE (256-entry `const` table,
  polynomial `0xEDB88320`) for `FINGERPRINT`, SHA-1 + HMAC-SHA1 for `MESSAGE-INTEGRITY`,
  SHA-256 + HMAC-SHA256 for `MESSAGE-INTEGRITY-SHA256` & `USERHASH`, and MD5 for RFC 5389
  long-term credential keys `MD5(user:realm:pass)` — constant-time digest comparison included.
- **33 official STUN / TURN / ICE attributes** + **TURN `ChannelData`** UDP/TCP framing +
  shared-socket packet demux (`is_stun`, `is_channel_data`, `demux_packet`).
- **RFC-verified:** Byte-for-byte verified against all official **RFC 5769 §2.1–2.4** STUN test
  vectors and **RFC 8489 Appendix B.1 / Errata 6268**.

## Installation

Add `stun_turn_wire` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "stun_turn_wire", git: "https://github.com/Blood-Libs/stun-turn-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse, Verify `FINGERPRINT` & `MESSAGE-INTEGRITY`, and Iterate Attributes (Zero-Alloc)

```blood
let view: stun_turn_wire.StunMessageView = stun_turn_wire.StunMessageView.parse_verified(packet)?
view.verify_integrity_sha1(packet, "VOkJxbRl1RmTxUk/WvJxBt")?

let tid: stun_turn_wire.TransactionId = view.transaction_id()
let it: stun_turn_wire.AttrIter = view.attrs()
loop {
    let .Some(raw) = it.next_valid(packet) else { break }
    let attr: stun_turn_wire.AttrView = stun_turn_wire.decode_attr_view(raw, packet, tid)?
    match attr {
        .XorMappedAddress(addr) => { /* IPv4 or IPv6 SocketAddr */ },
        .Priority(p) => { /* ICE priority u32 */ },
        .IceControlling(tb) => { /* ICE tie-breaker u64 */ },
        .Username(span) => { let name_bytes: [u8] = span.slice(packet) },
        _ => (),
    }
}
```

### Build & Sign a STUN / TURN / ICE Message

```blood
let tid: stun_turn_wire.TransactionId = stun_turn_wire.TransactionId.from_u32s(
    0xB7E7_A701u32, 0xBC34_D686u32, 0xFA87_DFAAu32,
)
let b: stun_turn_wire.StunMessageBuilder = stun_turn_wire.StunMessageBuilder.request(
    stun_turn_wire.METHOD_ALLOCATE,
    tid,
)
b.add_username("alice")?
b.add_realm("turn.example.org")?
b.add_nonce("nonce-001")?
b.add_requested_transport(stun_turn_wire.TRANSPORT_UDP)?
b.add_lifetime(600u32)?
b.add_message_integrity_long_term_md5("alice", "turn.example.org", "secret")?
b.add_fingerprint()?

let wire_bytes: [u8] = b.as_bytes()
```

### Demux Shared Socket & Parse TURN `ChannelData`

```blood
match stun_turn_wire.demux_packet(datagram) {
    .Stun => { let _ = stun_turn_wire.StunMessageView.parse_verified(datagram)? },
    .ChannelData => {
        let ch: stun_turn_wire.ChannelDataView = stun_turn_wire.ChannelDataView.parse(datagram)?
        let app_payload: [u8] = ch.payload(datagram)
    },
    .Other => { /* DTLS / RTP / RTCP */ },
}
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | `@derive(Copy, Eq, Show)` zero-allocation `StunError` taxonomy |
| `integrity.blood` | Pure Blood CRC-32 IEEE (256-entry `const` table), SHA-1, HMAC-SHA1, SHA-256, HMAC-SHA256, MD5, `USERHASH`, long-term key derivation, `ct_eq` |
| `header.blood` | 20-byte header codec, `MessageClass`/`MessageMethod`/`MessageType` (`C0`/`C1` bit decomposition), `TransactionId`, `StunMessageView`, `ChannelDataView`, packet demux |
| `attributes.blood` | Zero-alloc `AttrIter`, `RawAttrView`, `SocketAddr` (IPv4/IPv6 plain & XOR), `AttrView`, and decoders/encoders for 33 official STUN/TURN/ICE attributes |
| `builder.blood` | Single-pass reusable `StunMessageBuilder` with 4-byte auto-padding, RFC ordering checks, and automatic `MESSAGE-INTEGRITY` / `MESSAGE-INTEGRITY-SHA256` / `FINGERPRINT` signing |

## Coverage & Feature Parity vs `stun-types` + `turn-types` + IETF RFCs

| Feature | RFC | Status | Notes |
|---|---|---|---|
| 20-byte STUN header & magic cookie (`0x2112A442`) | RFC 5389 §6 | Full | Early `NotStun` vs `Truncated` prefix check + 4B alignment validation |
| `MessageType` `C0`/`C1` + 12-bit method encoding | RFC 5389 §6 | Full | Exhaustively tested across all 16,384 combinations (`4096 × 4`) |
| STUN/TURN methods (`Binding`, `Allocate`, `Refresh`, `Send`, `Data`, `CreatePermission`, `ChannelBind`, `Connect`, `ConnectionBind`, `ConnectionAttempt`) | RFC 5389 / 5766 / 6062 | Full | Supports any 12-bit method `0x000..=0xFFF` |
| TURN `ChannelData` (`0x4000..=0x7FFF`) UDP & TCP 4B pad | RFC 5766 §11.4–11.5 | Full | Zero-alloc `ChannelDataView` + `demux_packet` |
| `MAPPED-ADDRESS`, `ALTERNATE-SERVER` (IPv4 & IPv6) | RFC 5389 §15.1/15.11 | Full | Zero-alloc `SocketAddr` |
| `XOR-MAPPED-ADDRESS`, `XOR-PEER-ADDRESS`, `XOR-RELAYED-ADDRESS` | RFC 5389 / 5766 | Full | IPv4 (`^ COOKIE`), IPv6 (`^ COOKIE \|\| TID`), port (`^ 0x2112`) |
| `USERNAME`, `REALM`, `NONCE`, `SOFTWARE`, `ALTERNATE-DOMAIN` | RFC 5389 / 8489 | Full | In-place UTF-8 & RFC max-length validation, zero-alloc spans |
| `ERROR-CODE`, `UNKNOWN-ATTRIBUTES`, `ADDRESS-ERROR-CODE` | RFC 5389 / 8656 | Full | Class `3..=6`, number `0..=99`, zero-alloc `UnknownAttrsIter` |
| `MESSAGE-INTEGRITY` (HMAC-SHA1) & `MD5(user:realm:pass)` | RFC 5389 §15.4 | Full | Pure Blood, constant-time, auto header-length adjustment |
| `MESSAGE-INTEGRITY-SHA256`, `USERHASH`, `PASSWORD-ALGORITHM(S)` | RFC 8489 §14 | Full | Supports 16..=32B truncated SHA-256 HMAC & dual-integrity ordering |
| `FINGERPRINT` (`CRC32(msg) ^ 0x5354554E`) | RFC 5389 §15.5 | Full | Pure Blood CRC-32 IEEE (256-entry `const` table), zero-alloc |
| TURN attributes (`CHANNEL-NUMBER`, `LIFETIME`, `DATA`, `EVEN-PORT`, `REQUESTED-TRANSPORT`, `DONT-FRAGMENT`, `RESERVATION-TOKEN`, `REQUESTED-ADDRESS-FAMILY`, `ADDITIONAL-ADDRESS-FAMILY`, `CONNECTION-ID`) | RFC 5766 / 6156 / 6062 / 8656 | Full | All 10 TURN attributes typed & zero-alloc |
| ICE attributes (`PRIORITY`, `USE-CANDIDATE`, `ICE-CONTROLLED`, `ICE-CONTROLLING`) | RFC 8445 §7.1.2 | Full | All 4 ICE attributes typed & zero-alloc |
| SASLprep / PRECIS Unicode string normalization | RFC 4013 / 8265 | Out of scope | Callers pass normalized UTF-8 bytes into key derivation |
| UDP/TCP/TLS sockets, timers, ICE/TURN state machines | RFC 8445 / 8656 | Out of scope | Pure `caps: []` wire codec by design |

## Known Limitations

- Unicode SASLprep (RFC 4013) / OpaqueString PRECIS (RFC 8265) normalization of non-ASCII
  credentials is left to callers; `long_term_key_md5` and `long_term_key_sha256` hash the exact
  UTF-8 byte slices provided.
- Pure wire codec (`caps: []`): transport sockets, retransmission timers, and ICE connectivity
  check state machines are intentionally outside the scope of this package.
- Built-in pure Blood SHA-1 / SHA-256 / MD5 implementations are provided specifically for STUN/TURN
  wire interoperability and have not undergone a formal third-party cryptographic audit.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `stun-types` 2.0.6 using identical fixtures, identical FNV-1a 64-bit output checksums (`14970983630925601574`), ABBA interleaving, and `5×` liveness gates. Full harness and all 134 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 134-stun-turn-wire Benchmark Workload (STUN / TURN / ICE Wire Parse, FINGERPRINT CRC-32 & Typed Attribute Decode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.250 ms/call | 0.300 ms/call | **Blood 1.20× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1600 KiB | 2168 KiB | -26% |
| **Native ELF binary** (stripped release) | 149.8 KiB | 310.9 KiB | -52% |
| **Release build time** (cold) | 1.6s | 5.9s | 3.7× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.278 ms/call | 0.499 ms/call | **Blood 1.79× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 18.4 KiB / **7.5 KiB** | 48.9 KiB / 18.2 KiB | -59% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.4 KiB / **7.5 KiB** | 42.7 KiB / 18.8 KiB | -60% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=32 executed=32 passed=32 failed=0 skipped=0 refused=0` (1.35s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.20× faster natively** (`0.250 ms` vs `0.300 ms`) and **Blood is 1.79× faster in WASM32** (-60% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -26% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **MIT License** (see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md)).
Independent pure Blood implementation conforming to IETF RFCs 5389, 5766, 5769, 6062, 6156, 8445,
8489, and 8656, referencing `ystreet/stun-proto` (`stun-types` `2.0.6` / `turn-types` `0.8.0`).
