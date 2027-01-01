# `data_encoding` — Pure Blood SIMD RFC 4648 & Custom-Radix Data Encoding Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/data-encoding/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/data-encoding/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/data-encoding@v0.1.0 --name data_encoding`
> **Docs & Benchmarks:** [blood-libs.github.io/data-encoding/](https://blood-libs.github.io/data-encoding/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.494 ms | 0.615 ms | **Blood 1.24× faster** |
| WASM32 `Oz` gz | 18.4 KiB | 19.3 KiB | -5% |
| Native ELF / RSS | 205.5 KiB / 1860 KiB | 380.7 KiB / 2448 KiB | -46% ELF |
| LLVM Tests | 23/23 passed (1.30s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **RFC 4648** (Hex, Base32, Base32hex, Base64, Base64url, MIME)
and **custom-radix (bases 2, 4, 8, 16, 32, 64)** binary-to-text codec library in pure
**Blood `v0.0.26`** with 100% semantic parity against
[`ia0/data-encoding`](https://github.com/ia0/data-encoding) (`data-encoding 2.12.0`, `MIT`)
and specialized **SIMD (`u8x32`/`u8x16`)** fast paths.

## Capabilities & Scope

- **All 18 Built-in `const` Encodings (`builtins.blood`):**
  - Hexadecimal: `HEXLOWER`, `HEXLOWER_PERMISSIVE`, `HEXUPPER`, `HEXUPPER_PERMISSIVE`
  - Base32: `BASE32`, `BASE32_NOPAD`, `BASE32_NOPAD_NOCASE`, `BASE32_NOPAD_VISUAL`,
    `BASE32HEX`, `BASE32HEX_NOPAD`, `BASE32_DNSSEC`, `BASE32_DNSCURVE`
  - Base64: `BASE64`, `BASE64_NOPAD`, `BASE64URL`, `BASE64URL_NOPAD`,
    `BASE64_MIME`, `BASE64_MIME_PERMISSIVE`
  - Built-in constants are compact 16-byte zero-allocation handles backed by compile-time
    lookup tables in `.rodata`.
- **Full `Specification` Builder (`types.blood`, `codec.blood`):**
  - Arbitrary ASCII alphabets of bit-width `1..=6` (bases 2, 4, 8, 16, 32, 64).
  - `BitOrder.MostSignificantFirst` and `BitOrder.LeastSignificantFirst`.
  - Canonical `check_trailing_bits`, optional `padding`, `ignore` characters,
    `wrap` (`Wrap { width, separator }`), and `translate` (`Translate { from, to }`).
  - Exact 8-variant `SpecificationError` validation (`BadSize`, `NotAscii`, `Duplicate`,
    `ExtraPadding`, `WrapLength`, `WrapWidth`, `FromTo`, `Undefined`) and lossless
    `Encoding.specification()` roundtrip.
- **Complete `Encoding` & Streaming `Encoder` API (`codec.blood`):**
  - `encode`, `encode_mut`, `encode_append`, `encode_append_bytes`, `encode_len`, `encode_align`
  - `decode`, `decode_mut`, `decode_len`, `decode_align`
  - `bit_width`, `interpret_byte` (`Character`), `is_canonical`, `specification`, `new_encoder`
  - Exact `DecodeError { position, kind }` (`Length`, `Symbol`, `Trailing`, `Padding`) and
    `DecodePartial { read, written, error }` parity, including concatenated padded streams.
- **Blazing-Fast Zero-Allocation SIMD Hot Paths (`simd.blood`):**
  - **Base64 / Base64URL:** Muła-Lemire `u8x32` / `u8x16` vectorized encoder & decoder
    with hoisted 4 KiB bulk loops.
  - **Base64 MIME (`76`-char `\r\n`):** Direct `2 × u8x32` SIMD line encoder & decoder
    with exact upstream `DecodePartial` boundary preservation.
  - **Hexadecimal:** `u8x32` / `u8x16` nibble-LUT encoder and branchless ALU decoder
    (strict lowercase, strict uppercase, and case-insensitive permissive).
  - **Base32 / Base32hex / DNSSEC:** `u8x32` / `u8x16` 20B↔32B vectorized encoder &
    decoder; unrolled 5B↔8B LUTs for `BASE32_DNSCURVE` (LSB-first) and `BASE32_NOPAD_VISUAL`.
  - Every `encode_mut` and `decode_mut` hot path (built-ins + custom `Specification`s,
    including error paths) is proven under `@budget(max_heap_allocs: 0)`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Verified & fuzz-hardened:** 23 VM test suites across `encoding_tests.blood` (all RFC 4648
  vectors, all 18 built-in `Specification` roundtrips, upstream discrepancy table, all 8
  `SpecificationError` variants, streaming `Encoder`, 0..=130 + 4,100-byte SIMD sweeps,
  1,500+ byte-by-byte error injection checks) and `budget_property_tests.blood`
  (4 `@budget(max_heap_allocs: 0)` proofs, 3 `std.Tape` property suites verifying
  SIMD == general engine on valid and mutated inputs, and 1 zero-trap fuzz suite).

## Installation

Add `data_encoding` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "data_encoding", git: "https://github.com/Blood-Libs/data-encoding", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Built-in Encodings

```blood
assert data_encoding.BASE64.encode("Hello world") == "SGVsbG8gd29ybGQ="
assert data_encoding.HEXLOWER.encode([0xDEu8, 0xADu8, 0xBEu8, 0xEFu8]) == "deadbeef"
assert data_encoding.BASE32.encode("foobar") == "MZXW6YTBOI======"
assert data_encoding.BASE32_DNSCURVE.encode([0x64u8, 0x88u8]) == "4321"

let decoded: Vec<u8> = data_encoding.BASE64.decode("SGVsbA==byB3b3JsZA==")?
assert std.bytes.eq(decoded.view_of(), "Hello world")
```

### Zero-Allocation In-Place API (`@budget(max_heap_allocs: 0)`)

```blood
let input: str = "JBSWY3DPEB3W64TMMQ======"
let max_len: u64 = data_encoding.BASE32.decode_len(input.len())?
let out: [u8; 32] = [0u8; 32]
let n: u64 = data_encoding.BASE32.decode_mut(input, mut out[0u64..max_len])?
assert std.bytes.eq(out[0u64..n], "Hello world")
```

### Custom `Specification`

```blood
let spec: data_encoding.Specification = data_encoding.Specification.new()
spec.symbols = "01234567"
spec.padding = .Some(61u8) // '='
let octal: data_encoding.Encoding = spec.encoding()?
assert octal.encode("B") == "204====="
assert std.bytes.eq(octal.decode("204=====322720==")?.view_of(), "Bit")
```

## Parity & Coverage vs Upstream `data-encoding 2.12.0`

| Capability | Upstream `data-encoding 2.12.0` | `data_encoding` `v0.1.0` |
|---|---|---|
| All 18 built-in encodings (`HEX*`, `BASE32*`, `BASE64*`) | Yes (18 constants) | **Yes** (all 18 `pub const`) |
| `Specification` (bit-widths 1..=6, MSB/LSB, ctb, pad, ignore, wrap, translate) | Yes | **Yes** (100% parity) |
| All 8 `SpecificationError` variants & validation order | Yes | **Yes** |
| `encode`, `encode_mut`, `encode_append`, `encode_len`, `encode_align` | Yes | **Yes** (plus `encode_append_bytes`) |
| `decode`, `decode_mut`, `decode_len`, `decode_align` | Yes | **Yes** |
| Exact `DecodeError` (`Length`/`Symbol`/`Trailing`/`Padding`) & `DecodePartial` | Yes | **Yes** |
| Concatenated padded stream decoding (`AA==AA==`) | Yes | **Yes** |
| `bit_width`, `interpret_byte` (`Character`), `is_canonical`, `specification` | Yes | **Yes** |
| Streaming `Encoder` (`append`, `finalize`) | Yes | **Yes** (plus `*_bytes` variants) |
| SIMD (`u8x32`/`u8x16`) Hex / Base32 / Base64 / Base64URL / MIME fast paths | Scalar | **Yes** (`0` heap allocs, proven) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`no_std` + `alloc`) | **Yes** (`caps: []`, `0` external deps) |

## Known Limitations

- **Formatting-trait wrappers (`encode_display`, `encode_write`):** Rust's `core::fmt::Write`
  and `Display` wrappers are omitted in favor of `encode`, `encode_mut`, `encode_append`,
  `encode_append_bytes`, and streaming `Encoder`.
- **Compile-time proc-macro (`data-encoding-macro`):** Custom encodings are built at runtime
  via `Specification.encoding()`; all 18 standard encodings are compile-time `pub const`
  with zero runtime cost.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `data-encoding` 2.12.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`9384933508099721433`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 304-data-encoding Benchmark Workload (RFC 4648 Multi-Codec Encode/Decode + Error Parity)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.494 ms/call | 0.615 ms/call | **Blood 1.24× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 2448 KiB | -24% |
| **Native ELF binary** (stripped release) | 205.5 KiB | 380.7 KiB | -46% |
| **Release build time** (cold) | 1.9s | 3.5s | 1.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.572 ms/call | 0.791 ms/call | **Blood 1.38× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 71.9 KiB / **21.5 KiB** | 110.5 KiB / 23.6 KiB | -9% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 49.7 KiB / **18.4 KiB** | 73.3 KiB / 19.3 KiB | -5% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=23 executed=23 passed=23 failed=0 skipped=0 refused=0` (1.30s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.24× faster natively** (`0.494 ms` vs `0.615 ms`) and **Blood is 1.38× faster in WASM32** (-5% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -24% Peak RSS.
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

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and RFC references are documented in [`NOTICE.md`](NOTICE.md).
