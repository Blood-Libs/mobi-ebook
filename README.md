# `mobi_ebook`

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/mobi-ebook@v0.1.0 --name mobi_ebook` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

Pure-Blood (`v0.0.26`) Amazon Kindle **`.mobi`**, PalmDOC **`.prc`**, and **PalmDB (PDB)** binary
e-book container codec (Reader, Writer, PalmDOC LZ77, HUFF/CDIC, and EXTH metadata) over `[u8]`.

- **Zero capabilities (`caps: []`)** — zero I/O, zero `unsafe`, zero `extern service`, zero external dependencies.
- **Portable everywhere** — runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Zero-allocation hot path** — proven by `@budget(max_heap_allocs: 0)` for `PdbView` + `RecordIter`, `MobiView` metadata parsing, `ExthView` + `ExthRecordIter`, `strip_trailing_data`, and `palmdoc_decompress_into` / `decompress_text_record_into` over a reusable scratch buffer.
- **Interoperable `.mobi` Writer** — `MobiWriter` produces canonical `.mobi` and `.prc` containers readable by Kindle software, Calibre, and upstream `mobi 0.8.0`.

## Feature & Parity Matrix vs `mobi 0.8.0`

| Feature | `mobi_ebook` (Blood `v0.1.0`) | `mobi` (Rust `0.8.0`) | Notes |
|---|---|---|---|
| PalmDB (78B header + record table) | Full zero-alloc `PdbView` + `RecordIter` | Owned `Vec` + `Header` | Also accepts classic `"TEXt"`/`"REAd"` |
| Topaz (`TPZ`) & KFX (`\xEADRMION\xEE`) detection | Yes | Yes | Explicit `TopazFormat` / `KfxFormat` errors |
| PalmDOC header (16B) | Full (`NoCompression`, `PalmDoc`, `HuffCdic`) | Full | Also supports plain `.prc` without `"MOBI"` |
| MOBI header (`"MOBI"`) + 76 languages & locales | Full (v2 `>=96B` through v6/v8 `>=232B`) | Fixed `>=232B` | Includes `iso_code()` + `sub_language_region()` |
| EXTH extended metadata (`"EXTH"`) | Zero-alloc `ExthView` + `ExthRecordIter` (48 types) | Owned `IndexMap` | Preserves wire order with 0 heap allocs |
| Trailing record data (`extra_record_data_flags`) | Full (multibyte overlap + backward varints) | Not stripped | Exact MobileRead / Calibre semantics |
| PalmDOC LZ77 decompression | Full (all 4 ranges + overlap RLE + `SpareWriter`) | Partial (no overlap RLE) | `@budget(max_heap_allocs: 0)` proven |
| PalmDOC LZ77 compression | Hash-chain encoder (`palmdoc_compress` + `compat`) | Not implemented | UTF-8 boundary-safe splitting in `MobiWriter` |
| HUFF/CDIC decompression (`17480`) | Full + cycle/depth/output guards + short-buffer safe | Basic (debug prints) | Safe `u64` bit window (`0..N` bytes) |
| CP1252 & UTF-8 text decoding | Strict + lossy WHATWG CP1252 & UTF-8 | Strict + lossy (`encoding`) | Zero external dependencies |
| Embedded images & cover/thumb resolution | `image_count`, zero-copy `image_record_bytes`, `extract_images` | `image_records()` | Resolves `CoverOffset`/`ThumbOffset` |
| Canonical `.mobi` / `.prc` Writer | Full `MobiWriter` (headers, EXTH, LZ77, images, `FLIS`/`FCIS`/`EOF`) | Internal `#[allow(dead_code)]` stub | Verified round-trip + `mobi 0.8.0` compatible |

## Quick Start

```blood
namespace example

pub fn create_and_read() -> str fails { mobi_ebook.MobiError } {
    let w: mobi_ebook.MobiWriter = mobi_ebook.MobiWriter.new("Pure Blood E-Book")
    w.set_author("Leonardo Alonso")
    w.set_publisher("Blood-Libs")
    w.set_isbn("978-0-00-000216-0")
    w.set_compression(.PalmDoc)
    w.append_text("<html><body><h1>Chapter 1</h1><p>Hello from MOBI!</p></body></html>")

    let mobi_bytes: Vec<u8> = w.finish()?
    let view: mobi_ebook.MobiView = mobi_ebook.MobiView.parse(mobi_bytes.view_of())?
    view.extract_text()?
}

/// Zero-allocation streaming scan over metadata, EXTH, and PalmDOC LZ77 records.
@budget(max_heap_allocs: 0)
pub fn scan_zero_alloc(data: [u8], mut scratch: Vec<u8>) -> u64 fails { mobi_ebook.MobiError } {
    let view: mobi_ebook.MobiView = mobi_ebook.MobiView.parse(data)?
    let total: u64 = view.title_bytes().len()
    let eit: mobi_ebook.ExthRecordIter = view.exth_records()
    loop {
        let .Some(rec) = eit.next() else { break }
        total += rec.data.len()
    }
    let i: u32 = 0u32
    while i < view.text_record_count() {
        scratch.clear()
        total += view.decompress_text_record_into(i, mut scratch, 8192u64)?
        i += 1u32
    }
    total
}
```

## Public API Overview

- **PalmDB (`pdb.blood`):** `PdbHeader`, `RecordInfo`, `RecordSlice`, `PdbView` (`parse`, `parse_ebook`, `name`, `name_raw`, `record_count`, `record_info`, `record_bytes`, `records`, `records_range`), `RecordIter`.
- **Headers & Enums (`mobi.blood`, `exth.blood`):** `Compression`, `Encryption`, `MobiType`, `TextEncoding`, `Language`, `sub_language_region`, `PalmDocHeader`, `MobiHeader`, `ExthRecordType`, `ExthRecord`, `ExthView`, `ExthRecordIter`.
- **Compression & Decoding (`compress.blood`):** `strip_trailing_data`, `palmdoc_decompress_into`, `palmdoc_decompress`, `palmdoc_compress_into`, `palmdoc_compress`, `palmdoc_compress_compat_into`, `palmdoc_compress_compat`, `HuffCdicDecoder`, `decode_cp1252_into`, `decode_cp1252_lossy_into`, `decode_utf8_lossy_into`, `decode_text_bytes`, `decode_text_bytes_lossy`.
- **Reader (`reader.blood`):** `MobiView` (`parse`, `parse_with_limits`, `pdb_name`, `full_name`, `exth`, `exth_records`, `exth_first`, `exth_u32_be`, `title_bytes`, `author_bytes`, `publisher_bytes`, `description_bytes`, `isbn_bytes`, `publish_date_bytes`, `contributor_bytes`, `rights_bytes`, `asin_bytes`, `exth_language_bytes`, `text_record_start`, `text_record_count`, `text_records`, `raw_text_record`, `decompress_text_record_into`, `huff_decoder`, `extract_raw_text_into`, `extract_raw_text`, `extract_text`, `extract_text_lossy`, `cover_record_index`, `thumb_record_index`, `image_count`, `image_record_bytes`, `extract_images`), `is_image_record`.
- **Writer (`writer.blood`):** `MobiWriter` (`new`, `set_pdb_name`, `set_compression`, `set_encoding`, `set_mobi_type`, `set_language`, `set_record_size`, `set_timestamps`, `set_unique_id`, `set_write_trailing_records`, `set_palmdoc_only`, `add_exth`, `add_exth_str`, `add_exth_u32`, `set_author`, `set_publisher`, `set_description`, `set_isbn`, `set_subject`, `set_publish_date`, `set_rights`, `set_language_tag`, `set_updated_title`, `append_text`, `append_text_bytes`, `add_image`, `finish`).

## Known Limitations

- DRM-encrypted MOBI payloads (`Encryption.OldMobipocket` / `Encryption.Mobipocket`) are detected and rejected with `MobiError.EncryptedContent` (no DRM key decryption).
- `MobiWriter` writes `NoCompression` and `PalmDoc` LZ77 streams; HUFF/CDIC is decode-only.
- KF8/AZW3 secondary `FDST`/`INDX` skeleton tables beyond the primary MOBI container are not parsed in v0.1.0.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
