# OpenGrid Registries

This document defines the public registries for **OGF-X v1.0** and the rules for requesting new assignments. All numeric values are **hexadecimal** unless otherwise noted.

> Scope: these registries reflect the v1.0 RFC. Changes/additions MUST go through the OGEP process (see `/process/OGEP-0001.md`).

---

## 1) ChunkKind Registry (`u16`)

| Value | Mnemonic | Name                         | Class* | Critical (default) | TOC Compression | SheetId Binding | Notes |
|------:|:---------|:-----------------------------|:------:|:-------------------|:----------------|:----------------|:------|
| 0x0001 | WBKDIR  | Workbook Directory           | meta   | no                 | SHOULD be 0     | N/A             | Uncompressed recommended |
| 0x0002 | SHDIR   | Sheet Directory              | meta   | no                 | SHOULD be 0     | N/A             | Per-sheet metadata |
| 0x0100 | TLIDX   | Tile Index (per sheet)       | index  | no                 | SHOULD be 0     | Sheet-scoped    | May be sharded |
| 0x0101 | TLDAT   | Tile Data Segment            | data   | no                 | MUST be 0       | Sheet-scoped    | Contains tile payloads |
| 0x0200 | SSTG    | Shared String Dict (global)  | data   | no                 | MAY be 0/1/2    | N/A             | Global strings |
| 0x0201 | SSTS    | Shared String Dict (per-sheet)| data  | no                 | MAY be 0/1/2    | Sheet-scoped    | Per-sheet strings |
| 0x0300 | FMLA    | Formula Store                | meta   | no                 | SHOULD be 0     | N/A             | Deduped formula text/AST |
| 0x0400 | NRNG    | Named Range Table            | meta   | no                 | SHOULD be 0     | N/A             | Named ranges & anchors |
| 0x0500 | DLG1    | Delta Log v1                 | data   | no                 | MAY be 0/1/2    | Sheet-scoped    | Append-only records |
| 0x0600 | AUTH    | Authority Envelope (reserved)| meta   | no                 | SHOULD be 0     | N/A             | Reserved in v1 |
| 0x0601 | KEYS    | Keyslot Table (reserved)     | meta   | no                 | SHOULD be 0     | N/A             | Reserved in v1 |
| 0x0700 | EXTN    | Extension / Custom           | meta   | no (by default)    | MAY be 0/1/2    | N/A             | TLV-encoded body |

* **Class** values map to TOC `ChunkFlags` class bits: `00=data, 01=index, 10=meta`.

**Allocation policy**
- `0x0000..0x06FF`: **Standards-track**. Assigned by the OpenGrid WG via OGEP.
- `0x0700..0x0FFF`: **Extensions**. Assigned by OGEP; intended for generic extension chunks (use EXTN with TLVs where possible).
- Values ≥ `0x1000`: **Reserved**.

---

## 2) TLV Type Registry (`u16`)

> TLVs attach to specific structures. Unknown TLVs MUST be skipped. Values are LE unless stated otherwise.

| Type | Name              | Applies To                         | Value Encoding                            | Notes |
|-----:|:------------------|:-----------------------------------|:------------------------------------------|:------|
| 0x0001 | RESIDENCY       | Header, SHDIR, NRNG, EXTN          | UTF-8 string                              | Region tag, e.g. `us-central1` |
| 0x0002 | KEY_ID          | Header, SHDIR, KEYS, EXTN          | UTF-8 string                              | KMS/BYOK key reference |
| 0x0003 | DATA_CLASS      | Header, SHDIR, NRNG, EXTN          | UTF-8 string                              | e.g. `PII.SENSITIVE` |
| 0x0004 | AUTHOR          | WBKDIR, SHDIR, EXTN                | UTF-8 string                              | Free-form |
| 0x0005 | BUILD_ID        | WBKDIR, SHDIR, EXTN                | UTF-8 string                              | CI build or commit ID |
| 0x0006 | CACHE_STALE     | Tile (TCH0)                        | `u8` (0/1)                                | Cached values stale flag |
| 0x0007 | ROW_KEYS_SPEC   | SHDIR, Tile (RKP0)                 | `u8`                                      | Row-key scheme identifier |
| 0x0010 | DECIMAL_SCALE   | Column (Dense/Sparse)              | `i32`                                     | Scale for Decimal128 |
| 0x0011 | DECIMAL_PRECISION | Column (Dense/Sparse)            | `i32`                                     | Advisory precision |
| 0x0012 | TILE_DICT_MAP   | Tile (Strings)                     | `"SDM0" u32 N [u32 local, u64 global]*N`  | Map tile-local dict to global IDs |

**Allocation policy**
- `0x0000..0x3FFF`: Public TLVs - assigned by OGEP.
- `0x4000..0x7FFF`: Vendor-specific (non-critical) - no central registration; **MUST NOT** be used to change normative decoding.
- `0x8000..0xBFFF`: Experimental - may be removed/renumbered; avoid in production files.
- `0xC000..0xFFFF`: Reserved.

---

## 3) TypeID Registry (cell value kinds)

These are **bit indices** and enum values used in `value_types_bitmap` and union streams.

| Bit | TypeID | Name       | Canonical Encoding (v1)                     |
|----:|:------:|:-----------|:--------------------------------------------|
| 0   | 0      | Blank/Null | Validity bitmap only (no payload)           |
| 1   | 1      | Boolean    | Bit-packed                                  |
| 2   | 2      | Int64      | Zigzag LEB128 (optionally with ENC0 base)   |
| 3   | 3      | Float64    | IEEE-754 64-bit                             |
| 4   | 4      | Decimal128 | 16-byte two’s-complement + `DECIMAL_SCALE`  |
| 5   | 5      | String     | Dictionary index stream (see RFC §14)       |
| 6   | 6      | Date       | Signed varint (days since epoch)            |
| 7   | 7      | DateTime   | Signed varint (millis since epoch)          |
| 8   | 8      | Duration   | Signed varint (millis)                      |
| 9   | 9      | Error      | `u8` enum (see RFC)                         |
| 10–15 | -    | Reserved   | -                                           |
| 16–31 | -    | Reserved   | **MUST NOT** appear in v1 files             |

**Allocation policy**
- TypeIDs are **fixed** in v1. Extensions MUST NOT repurpose these values. Proposed new types go through OGEP and will be assigned from the reserved range in a future version.

---

## 4) Contribution Rules

1. **Open an OGEP** (see `/process/OGEP-0001.md`) for any of:
   - New `ChunkKind`
   - Public TLV (`0x0000..0x3FFF`)
   - Extensions to TypeIDs, codecs, or stats sketches
2. Include:
   - Motivation and interoperability impact
   - Backward/forward compatibility story
   - Reference binary layout(s) with endianness and alignment
   - Conformance vectors (new files for `/corpus`)
3. **Do not** request vendor TLVs here. Use the vendor range and prefix TLV payloads with an identifying FourCC.
4. Assignments are granted when:
   - Two maintainers approve
   - A minimal reader can ignore it without breaking existing v1 semantics (unless guarded by FeatureMask and a minor version bump)
5. Registration updates will be reflected in this file and the **Appendix A/C** tables of the RFC at the next point release.

