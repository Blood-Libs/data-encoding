# Changelog

All notable changes to `data_encoding` (`Blood-Libs/data-encoding`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Specification Engine (`types.blood`):** `DecodeKind` (`Length`, `Symbol`,
  `Trailing`, `Padding`), `DecodeError`, `DecodePartial`, `BitOrder` (`MostSignificantFirst`,
  `LeastSignificantFirst`), `Character` (`Symbol`, `Padding`, `Ignored`, `Invalid`),
  8-variant `SpecificationError`, `Translate`, `Wrap`, `Specification` (with full
  validation and canonical built-in promotion), compact 16-byte `Encoding`, and streaming
  `Encoder`.
- **All 18 Built-in Encodings (`builtins.blood`):** `HEXLOWER`, `HEXLOWER_PERMISSIVE`,
  `HEXUPPER`, `HEXUPPER_PERMISSIVE`, `BASE32`, `BASE32_NOPAD`, `BASE32_NOPAD_NOCASE`,
  `BASE32_NOPAD_VISUAL`, `BASE32HEX`, `BASE32HEX_NOPAD`, `BASE32_DNSSEC`,
  `BASE32_DNSCURVE`, `BASE64`, `BASE64_NOPAD`, `BASE64_MIME`, `BASE64_MIME_PERMISSIVE`,
  `BASE64URL`, and `BASE64URL_NOPAD`.
- **Zero-Allocation SIMD & SWAR Hot Paths (`simd.blood`):**
  - `u8x32`/`u8x16` nibble-LUT Hex encoder and branchless ALU Hex decoder (strict lowercase,
    strict uppercase, and permissive).
  - `u8x32`/`u8x16` Base32 / Base32hex / DNSSEC encoder & decoder (strict and case-insensitive)
    plus unrolled 5B↔8B LUTs for `BASE32_DNSCURVE` (LSB) and `BASE32_NOPAD_VISUAL`.
  - Muła-Lemire `u8x32`/`u8x16` Base64 & Base64URL encoder & decoder plus direct 76-char
    CRLF SIMD encoder & prefix decoder for `BASE64_MIME` / `BASE64_MIME_PERMISSIVE`.
- **General Bit-Width 1..=6 Codec & Public API (`codec.blood`):** Full `encode`,
  `encode_mut`, `encode_append`, `encode_append_bytes`, `encode_len`, `encode_align`,
  `decode`, `decode_mut`, `decode_len`, `decode_align`, `bit_width`, `interpret_byte`,
  `is_canonical`, `specification`, and streaming `Encoder`.
- **Verification Suite (`encoding_tests.blood`, `budget_property_tests.blood`):** 23 VM test
  suites covering RFC 4648 vectors, all 18 built-ins, upstream error discrepancy cases,
  all 8 `SpecificationError` variants, streaming chunk sweeps, 0..=130 & 4,100-byte SIMD
  parity sweeps, 1,500+ error injection offsets, 4 `@budget(max_heap_allocs: 0)` proofs,
  3 `std.Tape` property tests, and 1 zero-trap fuzz suite.
