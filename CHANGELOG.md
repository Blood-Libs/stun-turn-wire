# Changelog

All notable changes to `stun_turn_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `StunError` covering framing, alignment, channel range, address family,
    UTF-8, attribute length/ordering, fingerprint mismatch, and HMAC integrity failures.
- **Pure Blood cryptographic & checksum primitives (`integrity.blood`):**
  - `crc32_ieee` (polynomial `0xEDB88320`, 256-entry `const` lookup table), `stun_fingerprint`, and
    zero-copy `stun_fingerprint_crc_at` with adjusted header length.
  - Streaming & single-shot `sha1`, `hmac_sha1`, `hmac_sha1_parts`, `sha256`, `hmac_sha256`,
    `hmac_sha256_parts`, `md5`, `long_term_key_md5`, `long_term_key_sha256`, `userhash_sha256`, and
    constant-time `ct_eq` — all `caps: []`, `0 unsafe`, zero heap allocations.
- **Message framing, header & TURN ChannelData (`header.blood`):**
  - 20-byte `MessageHeader` codec with exact RFC 5389 §6 `C0`/`C1` class and 12-bit method bit
    decomposition across all STUN/TURN methods (`Binding`, `Allocate`, `Refresh`, `Send`, `Data`,
    `CreatePermission`, `ChannelBind`, `Connect`, `ConnectionBind`, `ConnectionAttempt`).
  - Zero-allocation `@derive(Copy)` `StunMessageView` (44 bytes) with structural validation,
    trailing-attribute handling after `FINGERPRINT`/`MESSAGE-INTEGRITY`, and zero-alloc
    fingerprint + HMAC-SHA1/HMAC-SHA256 verification.
  - TURN `ChannelDataView` (`0x4000..=0x7FFF`) UDP & TCP 4-byte padded framing plus shared-socket
    demux helpers (`is_stun`, `is_channel_data`, `demux_packet`).
- **33 official STUN / TURN / ICE attributes (`attributes.blood`):**
  - Zero-allocation `@derive(Copy)` `AttrIter`, `RawAttrView`, `SocketAddr` (IPv4/IPv6 plain & XOR),
    `UnknownAttrsIter`, `PasswordAlgorithmsIter`, and unified `AttrView` covering STUN (RFC 5389 /
    8489), TURN (RFC 5766 / 6062 / 6156 / 8656), and ICE (RFC 8445).
- **Reusable message builder (`builder.blood`):**
  - Single-pass `StunMessageBuilder` with `.reset()` buffer reuse, automatic 4-byte zero padding,
    RFC attribute-ordering enforcement, and automatic `MESSAGE-INTEGRITY` /
    `MESSAGE-INTEGRITY-SHA256` / `FINGERPRINT` signing with exact `header.length` adjustment.
- **Verification suite (32 tests):**
  - Official RFC 5769 §2.1–2.4 and RFC 8489 Appendix B.1 / Errata 6268 test vectors, FIPS/RFC
    crypto KATs, exhaustive 16,384-case `MessageType` round-trip, all 33 attributes, UDP/TCP
    `ChannelData`, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` round-trip & zero-trap fuzz
    tests.
