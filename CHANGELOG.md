# Changelog

All notable changes to `mobi_ebook` (`Blood-Libs/mobi-ebook`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **PalmDB (PDB) zero-allocation framing (`pdb.blood`):**
  - 78-byte PalmDB header and 8-byte record table parsing (`PdbView.parse`, `PdbView.parse_ebook`) with Topaz (`"TPZ"`) and KFX (`"\xEADRMION\xEE"`) detection, offset bounds/monotonicity validation, and compact 32-byte `@derive(Copy)` `RecordIter`.
- **PalmDOC, MOBI & EXTH metadata (`mobi.blood`, `exth.blood`):**
  - 16-byte `PalmDocHeader` (`NoCompression`, `PalmDoc`, `HuffCdic`, `Encryption`).
  - `MobiHeader` supporting minimal v2 (`>= 96B`) through full v6/v8 (`>= 232B`), all 76 official MOBI `Language` variants + ISO 639-1 codes + `sub_language_region` decoding, zero-copy `full_name`, DRM/EXTH flags, and `extra_record_data_flags`.
  - Zero-allocation `ExthView` and `ExthRecordIter` with 48 typed `ExthRecordType` variants, `find_first`, and `find_u32_be`.
- **Compression, trailing-data & text decoding (`compress.blood`, `reader.blood`):**
  - Exact `strip_trailing_data` for MOBI `extra_record_data_flags` (bits `1..15` backward variable-width integers + bit `0` multibyte UTF-8 overlap).
  - Pure-Blood PalmDOC LZ77 decoder (`palmdoc_decompress_into`, `palmdoc_decompress`) covering all 4 token classes with SIMD overlap-safe RLE via `std.bytes.SpareWriter.copy_within`, prefix isolation, and rollback on error, plus hash-chain LZ77 encoders (`palmdoc_compress`, `palmdoc_compress_compat`).
  - Full `HuffCdicDecoder` (`"HUFF"` `dict1`/`dict2` + `"CDIC"` phrase table) with memoized recursive expansion, cycle detection, `max_huff_depth`, and anti-zip-bomb `MobiLimits`.
  - Strict and lossy WHATWG Windows-1252 (`CP1252`) and UTF-8 decoders, plus embedded image inspection and extraction (`cover_record_index`, `thumb_record_index`, `image_count`, `image_record_bytes`, `extract_images`).
- **Canonical container writer (`writer.blood`):**
  - `MobiWriter` emitting valid `.mobi` (`"BOOK"`/`"MOBI"`, `NoCompression` or `PalmDoc` LZ77, UTF-8/CP1252, EXTH block, UTF-8 char-boundary-safe record splitting, embedded images, optional `FLIS`/`FCIS`/`EOF`) and plain PalmDOC `.prc` (`"TEXt"`/`"REAd"`).
- **Verification suite (`mobi_tests.blood`, `property_tests.blood`):**
  - 33 tests passing on the Blood BIR VM (`failed=0`, `refused=0`), including `@budget(max_heap_allocs: 0)` proofs for `PdbView`, `MobiView`, `ExthRecordIter`, `strip_trailing_data`, and `palmdoc_decompress_into`, upstream `mobi-rs` golden/fuzz regression tests, and `std.Tape` property/fuzz tests.
