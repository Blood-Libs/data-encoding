# NOTICE

`data_encoding` (`Blood-Libs/data-encoding`) is an independent, clean-room pure Blood
implementation of RFC 4648 and customizable little-endian ASCII base-conversion codecs
with 100% semantic parity against `data-encoding 2.12.0` and zero-allocation SIMD
(`u8x32`/`u8x16`) hot paths.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `data-encoding` `2.12.0`
  - **Repository:** <https://github.com/ia0/data-encoding>
  - **Crates.io `data-encoding 2.12.0` VCS SHA-1 (`.cargo_vcs_info.json`):** `3dbc50e85c25cb4782552c6e84d0079a8a2b0c12`
  - **Original License:** `MIT`
  - **Original Authors & Copyright:** Copyright (c) 2015 Julien Cretin; Copyright (c) 2017 Google Inc.
- **Standards & Specifications:**
  - **RFC 4648** — *The Base16, Base32, and Base64 Data Encodings* (standard alphabets, Base32hex, Base64url, canonical padding, zero trailing-bit checks).
  - **RFC 5155** — *DNS Security (DNSSEC) Hashed Authenticated Denial of Existence* (Base32 extended hex lowercase alphabet).
  - **RFC 2045** — *Multipurpose Internet Mail Extensions (MIME) Part One* (76-character CRLF line-wrapped Base64).
  - **DNSCurve** — *DNSCurve Base32* (least-significant-bit-first 5-bit alphabet).

## Semantics Implemented

- **All 18 Predefined Encodings (`builtins.blood`):** `HEXLOWER`, `HEXLOWER_PERMISSIVE`,
  `HEXUPPER`, `HEXUPPER_PERMISSIVE`, `BASE32`, `BASE32_NOPAD`, `BASE32_NOPAD_NOCASE`,
  `BASE32_NOPAD_VISUAL`, `BASE32HEX`, `BASE32HEX_NOPAD`, `BASE32_DNSSEC`,
  `BASE32_DNSCURVE`, `BASE64`, `BASE64_NOPAD`, `BASE64_MIME`, `BASE64_MIME_PERMISSIVE`,
  `BASE64URL`, and `BASE64URL_NOPAD`.
- **Custom `Specification` Builder (`types.blood`, `codec.blood`):** Full bit-width
  `1..=6` (bases 2, 4, 8, 16, 32, 64), `BitOrder` (`MostSignificantFirst` /
  `LeastSignificantFirst`), `check_trailing_bits`, `padding`, `ignore`, `wrap`
  (`width` + `separator`), `translate` (`from` -> `to`), and exact 8-variant
  `SpecificationError` validation.
- **Exact Error & Partial-Progress Parity (`codec.blood`):** `DecodeKind` (`Length`,
  `Symbol`, `Trailing`, `Padding`), `DecodeError { position, kind }`,
  `DecodePartial { read, written, error }`, concatenated padded stream decoding,
  `is_canonical`, `interpret_byte`, `specification`, and streaming `Encoder`.
- **Zero-Allocation SIMD Fast Paths (`simd.blood`):** Muła-Lemire `u8x32`/`u8x16` Base64
  & Base64URL, direct 76-char CRLF SIMD Base64 MIME, `u8x32`/`u8x16` nibble-LUT Hex
  (strict lower/upper & permissive), `u8x32`/`u8x16` Base32 / Base32Hex / DNSSEC, and
  unrolled 5B↔8B LUTs for DNSCurve & Visual Base32 — all proven under
  `@budget(max_heap_allocs: 0)` for `encode_mut` and `decode_mut`.

This repository contains no source code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
