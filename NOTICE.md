# NOTICE

`stun_turn_wire` (`Blood-Libs/stun-turn-wire`) is an independent, clean-room pure Blood
implementation of the STUN, TURN, and ICE binary wire protocols, including zero-allocation
message & attribute parsers, `ChannelData` framing, message building, and pure Blood
CRC-32 IEEE, SHA-1, HMAC-SHA1, SHA-256, HMAC-SHA256, and MD5 integrity/key primitives.

## Upstream References Studied

- **Project:** `stun-proto` / `stun-types` (GStreamer Rust STUN stack)
  - **Repository:** <https://github.com/ystreet/stun-proto>
  - **Commit SHA studied:** `c047cc2d5e0d7660d2a47cc86b0c8d2c75872052`
  - **Crates studied:** `stun-types` `2.0.6` and `turn-types` `0.8.0` (crates.io)
  - **Original Copyright:** Matthew Waters <matthew@centricular.com>
  - **Original License:** `MIT OR Apache-2.0`
- **Project:** `webrtc-rs/stun` (reference ecosystem studied for attribute coverage)
  - **Repository:** <https://github.com/webrtc-rs/webrtc>
  - **Original License:** `MIT OR Apache-2.0`

## IETF Specifications Implemented

- **RFC 5389** — Session Traversal Utilities for NAT (STUN)
- **RFC 5766** — Traversal Using Relays around NAT (TURN)
- **RFC 5769** — Test Vectors for STUN
- **RFC 6062** — TURN Extensions for TCP Allocations (`CONNECT`, `CONNECTION-BIND`, `CONNECTION-ATTEMPT`, `CONNECTION-ID`)
- **RFC 6156** — TURN Extension for IPv6 (`REQUESTED-ADDRESS-FAMILY`)
- **RFC 8445** — Interactive Connectivity Establishment (ICE)
- **RFC 8489** — Session Traversal Utilities for NAT (STUN) (`MESSAGE-INTEGRITY-SHA256`, `USERHASH`, `PASSWORD-ALGORITHM`, `PASSWORD-ALGORITHMS`, `ALTERNATE-DOMAIN`)
- **RFC 8656** — Traversal Using Relays around NAT (TURN) (`ADDITIONAL-ADDRESS-FAMILY`, `ADDRESS-ERROR-CODE`)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written to conform byte-for-byte with the IETF
RFCs and are licensed under the MIT License (see `LICENSE`).
