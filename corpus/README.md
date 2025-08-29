# OpenGrid Conformance Corpus

This corpus will host **golden OGF-X files** and **manifests** used to validate readers/writers against the v1.0 RFC.

> Status: placeholders only. We're seeking contributions once RC1 is tagged.

## Structure

```
/corpus
  /v1
    /positive
      dense_basic.ogfx
      sparse_basic.ogfx
      multipage_dense.ogfx
      strings_sstg_global.ogfx
      strings_ssts_sheet.ogfx
      strings_tile_dict.ogfx
      delta_setcells_basic.ogfx
      tlidx_sharded_two.ogfx
      stats_privacy_full.ogfx
      stats_privacy_coarse.ogfx
      named_ranges_absolute.ogfx
      named_ranges_rowkeys.ogfx
      formulas_cache_consistent.ogfx
    /negative
      bad_magic.ogfx
      bad_trailer_crc.ogfx
      bad_toc_crc.ogfx
      unknown_critical_chunk.ogfx
      page_crc_mismatch.ogfx
      entry_size_mismatch.ogfx
      invalid_varint.ogfx
      tile_bounds_violation.ogfx
      unknown_codec.ogfx
    /manifests
      dense_basic.yaml
      sparse_basic.yaml
      ...
```

- **`.ogfx`** files are binary OGF-X v1 artifacts.
- **`.yaml`** manifests declare expected properties for automated checks.

## Manifest schema (draft)

```yaml
ogfx_version: "1.0"
title: "Dense basic"
file: "../positive/dense_basic.ogfx"
expect:
  sheets:
    - name: "Sheet1"
      tile_shape: { rows: 4096, cols: 256 }
      tiles: { count: 1 }
      ranges:
        - addr: "A1:C4"
          dense: true
          types: ["Int64","Float64","String"]
          non_null: 10
  tlv_presence:
    - path: "SHDIR"
      tlv: "RESIDENCY"
  stats:
    - column: 1
      kind: "minmax"
      type: "Int64"
```

> The precise schema will be finalized with the conformance CLI. Additions are backwards-compatible.

## Running validation (future)

A `ogf-conformance` CLI will:

1. Parse the file header & TOCs
2. Verify checksums/CRCs
3. Validate structural invariants (TLIDX ↔ TLDAT)
4. Decode tiles/ranges and compare to manifest expectations
5. Exercise negative vectors and ensure consistent error codes

## Contributing vectors

* Open an issue with a short description and attach the `.ogfx` file.
* For positive cases, include a draft manifest.
* For negative cases, specify the expected error (e.g., `BadTOCCRC`).