# NOTICE

`mobi_ebook` (`Blood-Libs/mobi-ebook`) is an independent, clean-room pure Blood implementation of
the Amazon Kindle `.mobi`, PalmDOC `.prc`, and PalmDB (`.pdb`) binary e-book container format
(Reader, Writer, PalmDOC LZ77 codec, HUFF/CDIC decoder, and EXTH metadata).

## Upstream Reference Studied

- **Project:** `vv9k/mobi-rs` (crates.io package `mobi` `0.8.0`)
  - **Repository:** <https://github.com/vv9k/mobi-rs>
  - **Commit SHA studied:** `bc332dc6d1982b30760b2bf9d164c64c552e30a0` (`2022-12-11`, crates.io `0.8.0`)
  - **Original Author:** Wojciech Kępka (`wojciech@wkepka.dev`)
  - **Original License:** MIT License (Copyright © 2019-2021 Wojciech Kepka)
- **Format Specification:** MobileRead Wiki — MOBI / PalmDOC / PalmDB (PDB) Format
  (<https://wiki.mobileread.com/wiki/MOBI>, <https://wiki.mobileread.com/wiki/PDB>)

## Specifications Implemented

- **PalmDB (PDB) Container:** 78-byte header, 8-byte record info table (`offset: u32 BE`,
  `attributes: u8`, `unique_id: u24 BE`), offset monotonicity & bounds validation, Topaz/KFX
  detection, and zero-allocation streaming record iteration (`PdbView`, `RecordIter`).
- **PalmDOC & MOBI Headers:** 16-byte PalmDOC header (`NoCompression=1`, `PalmDoc=2`,
  `HuffCdic=17480`, `Encryption`), `"MOBI"` header (v2 minimal through v6/v8 232B+), all 76
  MOBI primary languages and region sub-languages, zero-copy `full_name` slicing, and
  `extra_record_data_flags` trailing record data stripping (multibyte overlap + backward varints).
- **EXTH Extended Metadata:** `"EXTH"` header validation and zero-allocation streaming iterator
  (`ExthView`, `ExthRecordIter`) across 48 standard EXTH record types plus arbitrary `Other(u32)`.
- **Compression & Text Pipeline:** PalmDOC LZ77 decoder (all 4 token ranges, overlap-safe RLE,
  zero-alloc `palmdoc_decompress_into`) and hash-chain LZ77 encoder, HUFF/CDIC dictionary
  decompression with cycle/depth/output guards, WHATWG CP1252 and UTF-8 strict/lossy decoding,
  and embedded image extraction.
- **Canonical Writer:** `MobiWriter` producing valid `.mobi` and `.prc` files interoperable with
  Kindle readers, Calibre, and upstream `mobi 0.8.0`.

This repository contains no code copied verbatim from upstream Rust sources; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`). Small golden header/regression test vectors from `mobi-rs` (MIT) are referenced in
`mobi_tests.blood` solely for interoperability verification.
