# RFC: OpenGrid File Format (OGF‑X) v1.0

**Status of this Memo**
This document specifies the OpenGrid File Format (OGF‑X) v1.0. Distribution of this memo is unlimited. This memo uses the key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** as described in RFC 2119.

**Copyright & License**
© 2025 Coltec. Text licensed under CC‑BY‑4.0. Reference implementation licensed under Apache‑2.0/MIT dual license.

---

## Table of Contents

1. Abstract
2. Goals & Non‑Goals
3. Terminology and Conformance Levels
4. High‑Level Overview
5. File Layout and Packaging Modes
6. Byte Order, Numeric Encodings, and Varints
7. Header (superblock)
8. Table of Contents (TOC)
9. Chunk Types and Registries
10. Workbook & Sheet Metadata
11. Tile Model and Addressing
12. Tile Encodings (Dense and Sparse)
13. Pages, Codecs, and Compression
14. Strings and Dictionaries (Global/Local)
15. Data Types and Logical Semantics
16. Formulas and Result Caches
17. Per‑Page Statistics (including Privacy bit)
18. Named Ranges and Anchors
19. Delta Log v1 (Append‑Only)
20. Integrity, Checksums, and Content Hashes
21. Encryption Fields (Reserved) and Keyslots
22. Authority Envelope (Reserved)
23. Forward/Backward Compatibility and TLVs
24. HTTP Range and Random Access Guidance
25. Error Handling and Recovery
26. Security Considerations
27. Privacy Considerations
28. Conformance Test Corpus and Validation
29. Versioning and the OGEP Process
30. Appendices (A: Binary Layouts; B: Pseudocode; C: Constants)

---

## 1. Abstract

OGF‑X is a single‑file, seekable container for grid‑structured data (“workbooks” with one or more 2‑D “sheets”). It is designed for:

* **Fast range reads** (e.g., `B2:AC5000`) with minimal I/O via tile indexing.
* **Excellent compression** via per‑page codecs (Zstandard/LZ4) and adaptive dense/sparse encodings.
* **Incremental edits** through an optional append‑only delta log.
* **Robustness** via front and tail TOCs, per‑chunk checksums, and consistent error semantics.
* **Forward compatibility** with reserved feature bits, TLV extensions, and optional fields for encryption, content hashes, and authority envelopes.

This RFC defines the on‑disk byte format and normative behaviors for readers and writers.

---

## 2. Goals & Non‑Goals

### 2.1 Goals

* Random and ranged access suitable for local mmap and HTTP Range.
* High compression without sacrificing small‑range latency.
* Adaptive support for **dense** (columnar) and **sparse** (COO‑like) tiles.
* Minimal, well‑scoped editing via delta log.
* Strong forward‑compatibility story.

### 2.2 Non‑Goals

* Real‑time multi‑writer CRDT semantics.
* Encrypted transport or KMS management (only fields are reserved).
* UI/visual semantics beyond what is necessary for data fidelity.

---

## 3. Terminology and Conformance Levels

### 3.1 Terms

* **Workbook:** Top‑level logical dataset.
* **Sheet:** Rectangular grid addressed by (row, column).
* **Tile:** Fixed‑size rectangular partition of a sheet.
* **Page:** Independently compressed sub‑unit within a tile or metadata block.
* **Chunk:** A TOC‑addressable byte range in the file.
* **TLV:** Type‑Length‑Value extension record.
* **Trailer:** Fixed 24‑byte footer with Tail TOC pointer and CRC.
* **StreamId:** Writer‑assigned identifier for a Delta Log stream (per sheet).
* **TCH0:** Tile control block with cache flags (tile preamble).
* **TSD0:** Tile‑local string dictionary (tile preamble).
* **TFM0:** Tile formula map (tile preamble).
* **RKP0:** Row keys page (tile preamble).
* **DLB0:** Delta sub‑rectangle payload header.

### 3.2 Conformance Levels

* **R0 Reader:** MUST parse header and TOC; MUST read sheet metadata and tile index; MUST read dense and sparse tiles; MAY ignore delta log and optional fields.
* **R1 Reader:** R0 + MUST apply delta log v1; SHOULD expose named ranges; SHOULD respect privacy bit in statistics.
* **W1 Writer:** MUST produce compliant header/TOCs, tile indices, and tile data; SHOULD support both dense and sparse encodings.
* **E1 Editor:** W1 + MAY produce delta logs; SHOULD compact deltas into tiles.

---

## 4. High‑Level Overview

An OGF‑X file is a sequence of **chunks**. A small **Header** points to a **primary TOC** (near the beginning) and a duplicate **tail TOC** (near the end). Sheets are described in a **Sheet Directory** and per‑sheet **Tile Index**. Tile data lives in one or more **Tile Data Segments** with independent pages and per‑page compression. Optional chunks include global/shared string dictionaries, formula store, named ranges, delta log, and reserved authority/encryption metadata.

---

## 5. File Layout and Packaging Modes

### 5.1 Single‑File Packaging (This RFC)

```
[Header][Primary TOC][Chunks...][Tail TOC][Trailer]
```

* Readers MUST honor pointers in Header/TOCs and MUST NOT assume fixed positions.
* The Primary TOC SHOULD be near the start; the Tail TOC MUST be near EOF.

### 5.2 Object‑Pack Packaging (Informative)

An alternative packaging uses a small manifest and one object per chunk/page. This mode is out of scope for v1 on‑disk rules but is intentionally compatible via identical chunk payloads and IDs.

---

### 5.3 Trailer

The last 24 bytes of the file MUST be the Trailer:

```
offset size field
-24    4    "TRL0"
-20    8    TailTOCOffset (u64)
-12    8    TailTOCLength (u64)
-4     4    TrailerCRC32C (over prior 20 bytes)
```

Readers MUST first attempt to locate the Tail TOC using the Trailer. If the Trailer is missing or invalid, readers SHOULD fall back to `TailTOCOffset` in the Header. Writers MUST write the Trailer last in a two‑phase publish (see §25).

---

## 6. Byte Order, Numeric Encodings, and Varints

* All multi‑byte integers are **little‑endian** unless otherwise stated.
* **Unsigned varint** encoding is raw **LEB128**. Overflow is an error.
* **Signed varint** means ZigZag‑mapped integers encoded with LEB128 (zigzag‑LEB128). When this RFC refers to a signed varint, it uses this encoding.
* **Strings** in metadata are UTF‑8 without BOM.

---

## 7. Header (Superblock)

### 7.1 Layout (fixed 64 bytes)

```
offset size  field
0      4     Magic = "OGFX" (0x4F 0x47 0x46 0x58)
4      1     VersionMajor (1)
5      1     VersionMinor (0)
6      1     Endianness = 0x00 (little-endian)
7      1     HeaderSize = 64
8      8     FeatureMask (bitfield)
16     8     CompatMask  (bitfield)
24     8     PrimaryTOCOffset (u64)
32     8     PrimaryTOCLength (u64)
40     8     TailTOCOffset (u64)   // MAY be 0 if unknown at write time; Tail TOC provides redundant pointer
48     4     HeaderCRC32C over bytes [0..47]
52     4     Reserved (zero)
56     8     Reserved (zero)
```

### 7.2 Feature/Compat Masks (initial assignments)

Bit positions (0‑based):

* `0` **DELTA_LOG** (presence of Delta Log v1)
* `1` **ROW_KEYS_AVAILABLE**
* `2` **ENCRYPTED_CHUNKS_PRESENT** (encryption fields populated somewhere)
* `3` **AUTHORITY_ENVELOPE_PRESENT**
* `4` **STATS_PRIVACY_PRESENT**
* `5` **OBJECT_PACK_HINT**
* `6..63` Reserved (MUST be zero in v1)

FeatureMask advertises features used by the file (e.g., DELTA_LOG). CompatMask reserves bits for future wire‑level negotiation. For v1, writers MUST set CompatMask to zero. TLV skipping is unconditional and not controlled by CompatMask.

---

## 8. Table of Contents (TOC)

### 8.1 TOC Chunk

A TOC is an uncompressed, fixed‑layout chunk that enumerates file chunks.

**TOC Header**

```
"TOC0" (4 bytes)
u16  TocVersion = 1
u16  Reserved = 0
u32  EntryCount
u32  EntrySizeBytes (fixed; permits direct indexing)
u32  TocCRC32C  // CRC over bytes starting at "TOC0" through the last entry
```

**TOC Entry (EntrySizeBytes = 96 bytes in v1)**

```
offset size  field
0      2     ChunkKind (see §9)
2      2     ChunkFlags (bitfield; see below)
4      4     ChunkId (writer-assigned; per kind)
8      8     SheetId (or 0xFFFFFFFFFFFFFFFF if N/A)
16     8     Offset (u64)
24     8     Length (u64)
32     1     CodecId (0=none,1=LZ4,2=ZSTD,…)
33     1     EncAlgo (0=plaintext; others reserved)
34     2     KeyslotId (if EncAlgo!=0, else 0)
36     16    ContentHash128 (BLAKE3‑128 over TOC‑level decompressed payload; do not decompress per‑page bodies; all zero if absent)
52     4     CRC32C (chunk payload as stored on disk)
56     8     LogicalVersion (monotonic; for replacement)
64     8     Reserved
72     8     Reserved
80     8     Reserved
88     8     Reserved
```

**ChunkFlags** (bitfield):

* `bit0` = Primary (preferred when duplicates exist)
* `bit1` = IndexChunk (deprecated; MUST be 0 in v1)
* `bit2` = Critical (reader MUST error if unknown kind with Critical=1)
* `bit3..bit4` = Class (00=data, 01=index, 10=meta, 11=reserved)
* others reserved.

ChunkId MUST be unique per `(ChunkKind, ChunkId)` pair within a file. Writers SHOULD allocate monotonically increasing ChunkIds per ChunkKind. When multiple entries of the same `(ChunkKind, ChunkId)` exist, readers MUST select the entry with the highest `LogicalVersion`; if equal, prefer entries with `ChunkFlags.Primary=1`.

For `ChunkKind=0x0101` (TLDAT), `CodecId` MUST be `0` (no chunk‑level compression). Random access via `offset_in_TLDAT` depends on this property. For `ChunkKind=0x0100` (TLIDX), writers SHOULD set `CodecId=0`. Readers MUST accept either compressed or uncompressed TLIDX, but see §24 for performance guidance.

For TLDAT entries, `SheetId` binds the segment to a single sheet. A TLIDX MUST NOT reference a TLDAT whose `SheetId` differs from the referencing sheet’s `SHDIR.SheetId`.

Readers SHOULD fetch `Class=index` before `Class=data` and MAY delay `Class=meta` unless requested. Writers SHOULD set `Class` appropriately.

If a metadata chunk (e.g., TLIDX, WBKDIR, SHDIR) has an unknown `CodecId` in its TOC entry, readers MUST treat the chunk as unsupported and error with `UnsupportedCodec`.

For `WBKDIR`, `SHDIR`, `NRNG`, and `FMLA`, writers SHOULD set `CodecId=0` (uncompressed). Readers MUST accept `CodecId ∈ {0,1,2}` for these kinds.

A second TOC (Tail TOC) MUST be present near EOF and SHOULD duplicate entries. Readers MAY use either TOC but SHOULD validate both when available.

For each TOC entry, `Offset + Length` MUST NOT exceed the file length. Readers MUST error on violation. Writers SHOULD avoid overlapping data regions except where redundancy is intentional (e.g., duplicate chunk versions).

---

## 9. Chunk Types and Registries

**Registry: ChunkKind (u16)**

* `0x0001` Workbook Directory (WBKDIR)
* `0x0002` Sheet Directory (SHDIR)
* `0x0100` Tile Index (per sheet) (TLIDX)
* `0x0101` Tile Data Segment (TLDAT)
* `0x0200` Shared String Dictionary (global) (SSTG)
* `0x0201` Shared String Dictionary (per sheet) (SSTS)
* `0x0300` Formula Store (FMLA)
* `0x0400` Named Range Table (NRNG)
* `0x0500` Delta Log (DLG1)
* `0x0600` Authority Envelope (AUTH)  **(reserved)**
* `0x0601` Keyslot Table (KEYS)       **(reserved)**
* `0x0700` Custom/Extension (EXTN)    (TLV‑encoded; non‑critical by default)

Future assignments MUST be registered in the OGF‑X registry.

---

## 10. Workbook & Sheet Metadata

### 10.1 Workbook Directory (WBKDIR)

An uncompressed block describing workbook properties.

```
"WBK0"
u32  SheetCount
u32  Flags (bitfield; reserved=0)
u64  CreationUnixMillis
u64  ModifiedUnixMillis
TLVs...
[SheetRef] * SheetCount
```

**SheetRef**

```
u64 SheetId
u32 NameLen
u8  NameUtf8[NameLen]
u64 SheetMetaChunkId (ChunkId referring into SHDIR)
```

Uniqueness: `SheetId` values MUST be unique within a file. `NameUtf8` values SHOULD be unique (case‑sensitive); readers MAY warn on duplicates.
Writers SHOULD normalize `NameUtf8` to NFC prior to emission; readers MAY warn on duplicates that differ only by normalization form.

### 10.2 Sheet Directory (SHDIR)

Per‑sheet metadata and defaults.

```
"SHD0"
u64 SheetId
u32 DefaultRows
u32 DefaultCols
u16 TileRows (default 4096)
u16 TileCols (default 256)
u8  TileOrder (0=Morton/Z, 1=Hilbert)
u8  Reserved
u32 Flags (bitfield: bit0=row_keys_available)
u32 TLIDXCount
u64 TLIDXChunkId[TLIDXCount]
u32 TLDATCount
u64 TLDATChunkId[TLDATCount]
TLVs...
```

`TileRows`, `TileCols`, and `TileOrder` are immutable for the lifetime of a sheet within a file. Writers MUST NOT emit TLIDX or DLG1 content that assumes different values for these fields.

`DefaultRows` and `DefaultCols` are hints for initial sheet dimensions and do not bound valid cell addresses; tiles define the used range.

Each `TLDATChunkId` listed MUST refer to a TOC entry whose `SheetId` equals this `SHDIR.SheetId`. Readers MUST reject files where a TLIDX references a TLDAT with a mismatched `SheetId`.

---

## 11. Tile Model and Addressing

### 11.1 Tile Coordinates

For a sheet with tile shape `(TR, TC)`, the tile for cell `(r, c)` is:

```
tile_r = floor(r / TR)
tile_c = floor(c / TC)
tile_id = morton2D(tile_r, tile_c) // default Z-order mapping
```

Writers MUST compute `tile_id` using the declared TileOrder. Readers MUST follow the sheet’s TileOrder to map ranges to tile ids.

For `TileOrder=1` (Hilbert), the `tile_id` computation MUST follow the canonical mapping defined in Appendix B.

Logical row and column indices are 32‑bit unsigned. In v1, valid logical row and column indices are in `[0, 2^32−1]`. Readers MUST reject tiles or ranges that exceed this bound.

### 11.2 Tile Index (TLIDX)

A compressed or uncompressed block that maps `tile_id` to payload offsets inside TLDAT.

```
"IDX0"
u32  EntryCount
u8   LayoutKind (reserved in v1; MUST be 255)
u8   StatsPresent (reserved; MUST be 0)
u16  EntrySize // permits constant-stride decode
[TileEntry] * EntryCount
```

**TileEntry (fixed 56 bytes)**

```
u64 tile_id
u64 tldat_chunk_id   // ChunkId of target TLDAT segment
u64 offset_in_TLDAT
u32 length
u8  codec_id
u8  layout_kind
u8  non_empty // 0/1
u8  reserved
u32 row_start  // inclusive row base (tile_r * TR)
u32 col_start  // inclusive col base (tile_c * TC)
u32 row_extent // <= TR
u32 col_extent // <= TC
```

`StatsPresent` is reserved in v1 and MUST be `0`. Per‑page statistics are defined in §17.

`row_extent` and `col_extent` denote the minimal bounding rectangle of non‑blank cells within the tile, measured from `row_start`/`col_start`. Writers SHOULD compute these to allow readers to skip decoding all‑blank margins.

TileEntry is fixed‑size and contains no per‑entry TLVs.

`codec_id` in TileEntry MUST be `0` in v1. Compression is applied per page within the tile payload (see §13). The `layout_kind` field in each TileEntry (0=dense, 1=sparse) is authoritative; the TLIDX header `LayoutKind` is reserved and MUST be ignored by readers.

Tiles absent from TLIDX MUST be interpreted as entirely blank (all values null/empty, no formulas, no styles). Readers MUST NOT error when a requested range maps to missing tiles.

Bounds invariants: `row_extent ≤ TileRows`, `col_extent ≤ TileCols`; `row_start + row_extent ≤ 0x1_0000_0000` and `col_start + col_extent ≤ 0x1_0000_0000`.

`offset_in_TLDAT` points to the first byte of the tile payload.

If `non_empty=0`, `row_extent` and `col_extent` MUST be `0` and readers SHOULD skip reading the tile payload.

If `length=0`, the tile MUST have no payload at all (no data and no metadata blocks), and `non_empty` MUST be `0`. `non_empty=1` MUST indicate at least one non‑blank cached value in the tile. `non_empty=0` indicates there are no non‑blank cached values. If any tile payload (data or metadata) is present, `length` MUST be > 0 and MUST be ≥ the total size of those blocks.

---

## 12. Tile Encodings

### 12.0 Tile Preamble (common)

Immediately after the tile magic ("DNS0" for dense; "SPR0" for sparse), writers MAY include optional preamble blocks:

Tile Control (optional):

```
"TCH0"
u32 flags   // bit0=CACHE_STALE, bits1..31 reserved (must be zero in v1)
```

Tile String Dictionary Block:

```
"TSD0"
u32 entry_count
u32 bytes_len
u32 offsets[entry_count]     // little-endian; byte offsets into `blob`
u8  blob[bytes_len]          // concatenated UTF-8 strings, no terminators
```

Dictionary indices in string columns refer to `entry_count` using 1-based indexing; index `0` MUST denote the empty string. If "TSD0" is absent, all string indices MUST refer to global/per-sheet dictionaries (§14).

Tile Formula Map (optional):

```
"TFM0"
u32 entry_count
[ u16 col_index
  u16 run_len
  [row_delta varint]*run_len      // deltas per §12.2
  [formula_id varint]*run_len ]*
```

Entries MUST NOT overlap within a tile. If "TFM0" is present, readers MUST treat cells listed in "TFM0" as formula cells regardless of cached values.

Row Keys Page (optional):

```
"RKP0"
u32 rows_in_tile
u8  body[...]  // u64 little-endian per row; 0 = “no key”
```

`rows_in_tile` MUST equal the dense tile’s `rows_in_tile` value. The body contains `rows_in_tile` little‑endian `u64` row keys; `0` denotes “no key”. "RKP0" is the only normative representation of per‑tile row keys in v1.

### 12.1 Dense Tile (Columnar)

A dense tile encodes up to `TR × TC` cells, arranged **by columns** with Arrow‑compatible buffers.

**Dense Tile Structure**

```
"DNS0"
u16 cols_present                 // <= TC
u16 rows_in_tile                 // <= TR
[ColumnDesc]*cols_present
[ColumnPage]*N                   // one or more pages
```

Cardinality invariants: `rows_in_tile ≤ TileRows` and `cols_present ≤ TileCols`.

Bitmap conventions (normative): For validity and boolean bitmaps, bit `i` in byte `j` refers to row index `r = j*8 + i`, with LSB‑first ordering within each byte (bit 0 is the least‑significant bit). A `1` denotes present/true; `0` denotes null/false. These conventions apply to all encodings in §12.

**ColumnDesc (32 bytes)**

```
u16 col_index                    // column within tile [0..TC-1]
u16 encoding_kind                // 0=MonoType,1=SmallUnion
u32 value_types_bitmap           // bit i => TypeID present (0..31)
u32 reserved
u32 first_page_id
u32 last_page_id
u64 approx_distinct              // optional; 0 if unknown
u32 null_count
u32 reserved
```

`page_id` values MUST be monotonically increasing within a column. `first_page_id` and `last_page_id` denote the inclusive range of `page_id`s present for the column.

In v1, `value_types_bitmap` bits 16..31 MUST be zero.

For columns whose `value_types_bitmap` includes `TypeID=5 (String)`, writers MUST declare the string ID domain via Column TLV `0x0013 STR_ID_DOMAIN` (u8): `0=GLOBAL`, `1=SHEET`, `2=TILE`. The domain determines whether the string value stream encodes u64 IDs into SSTG (GLOBAL), u64 IDs into SSTS (SHEET), or u32 indices into the tile’s TSD0 (TILE). Index `0` denotes the empty string in all domains. Writers MUST NOT mix domains within a column or between pages of the same column. Readers MUST NOT assume a domain if `STR_ID_DOMAIN` is absent.

`null_count` MUST equal the sum of per‑page null counts for this column across all pages in the tile. If per‑page null counts are omitted, `null_count` MUST be `0`. Readers MAY treat non‑zero `null_count` with missing per‑page counts as advisory only.

**ColumnPage (per column, row-contiguous stripe)**
Each page is independently compressed and has its own header:

```
"PGC0"
u32 page_id
u32 row_base            // first row index within this tile [0..rows_in_tile)
u32 row_count           // number of logical rows covered by this page (>0)
u32 uncompressed_len
u32 compressed_len
u8  codec_id
u8  flags               // bit0=stats_present; other bits reserved (MUST be 0 in v1)
u16 reserved
[page_payload bytes...]
[page_stats?]
u32 page_crc32c         // CRC over page_payload as stored on disk
```

Readers MUST verify that decompressing the page payload yields exactly `uncompressed_len` bytes; a mismatch MUST raise `PageCRCMismatch` or an equivalent integrity error. Readers MUST compute `page_crc32c` over the compressed page payload as stored on disk and MUST reject mismatches.

Ordering inside a tile payload: Column pages MUST be grouped by column in ascending `col_index` order as declared by the preceding `ColumnDesc` records. For each column, pages MUST be listed in strictly increasing `row_base` and MUST form a non‑overlapping, contiguous partition of `[0 .. rows_in_tile)`. Gaps are not permitted; rows absent from a page’s validity bitmap are nulls, not “missing rows”. Readers MUST use `row_base/row_count` to select pages for a row range.

**Page Payload (encoding_kind=MonoType)**

Optional per‑page encoding preamble ("ENC0"). If present, "ENC0" precedes the validity bitmap and declares page‑local bases and deltas:

```
"ENC0"
u16 enc_flags   // bit0=INT_FOR_DELTA, bit1=DATELIKE_EPOCH_BASE, other bits=0 in v1
u16 reserved
[ int_for_base varint ]?          // present iff bit0=1
[ epoch_base_millis varint ]?     // present iff bit1=1 (applies to DateTime/Duration)
```

If `INT_FOR_DELTA` is set, integer values MUST be encoded as signed varint deltas from `int_for_base` in row order within the page. If `DATELIKE_EPOCH_BASE` is set, Date/DateTime/Duration values MUST be encoded as signed varint deltas from `epoch_base_millis`. If "ENC0" is absent, integers MUST be zigzag‑varints without a base and Date/DateTime/Duration MUST be absolute signed varints as defined in §15.

* **Validity bitmap**: ceil(rows/8) bytes.
* **Values**: encoded according to the column’s TypeID:

  * Integer: zigzag‑varint, or signed varint deltas from `int_for_base` when declared by "ENC0".
  * Float: IEEE‑754 64‑bit values only (no XOR‑delta in v1). (A future profile MAY add XOR‑delta with an explicit column TLV.)
  * Boolean: bit‑packed.
  * Decimal: 128‑bit two’s‑complement little‑endian; per‑column scale via TLV.
  * Date/DateTime: absolute millisecond values (signed varint), or signed varint deltas from `epoch_base_millis` when declared by "ENC0".
  * String: dictionary index stream (see §14).
  * Error: small enum.

**Page Payload (encoding_kind=SmallUnion)**

* **Validity bitmap**.
* **Per‑type bitmap** for each set bit in `value_types_bitmap`.
* **Per‑type value streams** as above.
  At most one type bitmap MUST have a `1` at any row position. If multiple type bitmaps set the same row index, readers MUST treat the page as corrupt.
  `TypeID=0 (Blank/Null)` MUST NOT appear in `value_types_bitmap` or union value streams. Nulls are represented exclusively by the validity bitmap.

Tile payload preamble: The tile payload at `offset_in_TLDAT` MUST begin with a magic matching `layout_kind` - "DNS0" for dense (§12.1) or "SPR0" for sparse (§12.2).

### 12.2 Sparse Tile (COO‑like)

Optimized for low occupancy (RECOMMENDED threshold: <25% non‑blank).

```
"SPR0"
u32 entry_count
[run]*K
```

Each run encodes entries for a single `col_index` in strictly increasing row order:

```
u16 col_index
u16 run_len
[row_delta varint]*run_len      // delta from previous row in this run; first is relative to 0
[value_tag varint]*run_len      // TypeID per entry (see §15)
[value_streams grouped by tag]  // encoded per §15/§14
```

The absolute row for the i‑th entry in a run is `row = row_start + sum(row_delta[0..i])`. For all i ≥ 1, `row_delta` MUST be > 0.

After the row/value headers for a run, writers MAY append an inline occupied bitset block:

```
"OBT0" u32 bitset_bytes  u8[bitset_bytes] bits  // LSB-first; 1=occupied row in this run
```

Readers MAY ignore "OBT0".

Tile‑level occupancy (optional):

```
"OBL0" u32 bitset_bytes  u8[bitset_bytes]
```

"OBL0" is a bitset for the entire tile’s `rows_in_tile` (LSB‑first; 1 indicates at least one non‑blank in that row). Readers MAY use "OBL0" to accelerate membership checks.

---

## 13. Pages, Codecs, and Compression

* **Allowed codecs**: `0=none`, `1=LZ4 (frame)`, `2=ZSTD (frame)`. Writers SHOULD prefer ZSTD level 1–5 for pages and MAY use trained dictionaries (see §14.3).
* **Target page size**: Writers SHOULD aim for ~64 KiB compressed pages. Readers MUST tolerate larger or smaller pages.
* Page headers are always plaintext in v1. (If encryption is introduced in a future profile, page headers remain plaintext to permit decode planning.)
* If `codec_id` is unknown, readers MUST treat the page (or chunk) as unsupported and error with `UnsupportedCodec`. R0 readers MAY skip the entire tile if all requested ranges fall outside this tile.
* Page‑level `codec_id` applies only to `"PGC0"` page payloads inside tile payloads. There is no additional compression layer around a tile payload; tile payloads MUST be uncompressed wrappers consisting of per‑page compressed bodies.
* If a metadata chunk (e.g., TLIDX, WBKDIR, SHDIR) has an unknown `CodecId` in its TOC entry, readers MUST treat the chunk as unsupported and error with `UnsupportedCodec`.

---

## 14. Strings and Dictionaries

### 14.1 Overview

To reduce repetition, OGF‑X supports a **Global Shared String Table (SSTG)** and optional **Per‑Sheet SST (SSTS)**. Tiles may also employ **tile‑local dictionaries** whose entries link to global IDs when available.

Resolution order for string IDs within a tile is: tile‑local "TSD0" → per‑sheet SSTS → global SSTG. TLV `0x0012 TILE_DICT_MAP` provides explicit mappings from tile‑local IDs to global IDs; when present, the mapping MUST take precedence over implicit per‑sheet/global lookups for mapped IDs.

String ID domains: For columns with `TypeID=5 (String)`, the string value stream domain MUST be declared via Column TLV `0x0013 STR_ID_DOMAIN` (u8): `0=GLOBAL` (u64 IDs into SSTG), `1=SHEET` (u64 IDs into SSTS), `2=TILE` (u32 indices into TSD0). Index `0` denotes the empty string in all domains. Writers MUST NOT mix domains within a column or its pages. `TILE_DICT_MAP` is an optimization and does not alter the declared domain.

### 14.2 IDs and Encodings

* Global string IDs are **u64 varints**; ID `0` is reserved for the empty string.
* Tile‑local dictionary indices are **u32 varints**; index `0` is the empty string and `1..entry_count` map into "TSD0".

TLV `0x0012 TILE_DICT_MAP`:
`"SDM0" u32 local_count  [u32 local_id, u64 global_id]*local_count`
Pairs map tile‑local dictionary indices to global IDs. Unmapped local IDs are considered tile‑scoped only.

### 14.3 Dictionary Training

Writers MAY record a ZSTD dictionary blob in SSTG/SSTS TLVs. Readers MAY ignore it.

---

### 14.4 SSTG (Global Shared String Dictionary)

```
"SST0"
u64 entry_count
u64 bytes_len
u64 offsets[entry_count]      // little-endian; byte offsets into blob
u8  blob[bytes_len]           // concatenated UTF-8, no terminators
TLVs...  // MAY include ZSTD dictionary
```

IDs are `1..entry_count`; ID `0` denotes the empty string.

Offsets MUST be strictly increasing, each `< bytes_len`. The virtual end offset MUST be `bytes_len`. All strings MUST be valid UTF‑8 and start on code‑point boundaries.

### 14.5 SSTS (Per-Sheet Shared String Dictionary)

```
"SSD0"
u64 sheet_id
u64 entry_count
u64 bytes_len
u64 offsets[entry_count]
u8  blob[bytes_len]
TLVs...
```

If both SSTS and SSTG contain a given logical string, writers MAY deduplicate via `TILE_DICT_MAP`; readers MUST follow the resolution order in §14.1.

Offsets MUST be strictly increasing, each `< bytes_len`. The virtual end offset MUST be `bytes_len`. All strings MUST be valid UTF‑8 and start on code‑point boundaries.

## 15. Data Types and Logical Semantics

**TypeID (bit index and enum)**

* `0` Blank/Null
* `1` Boolean
* `2` Int64 (zigzag‑varint encoded in pages)
* `3` Float64
* `4` Decimal - 128‑bit two’s‑complement little‑endian with per‑column scale via TLV
* `5` String - dictionary index stream (see §14)
* `6` Date (days since epoch)
* `7` DateTime (millis since epoch; timezone‑agnostic)
* `8` Duration (millis)
* `9` Error (enumerated)
* `10..15` Reserved
* Reserve `16..31` for extended numeric/temporal types; files MUST NOT use these values in v1.

Writers SHOULD avoid mixing types in a column when possible. When mixing is necessary, use **SmallUnion**.

Error enumeration (u8): `0=#NULL!`, `1=#DIV/0!`, `2=#VALUE!`, `3=#REF!`, `4=#NAME?`, `5=#NUM!`, `6=#N/A`, `7=#GETTING_DATA`. Values `8..255` are reserved.

Per‑page encoding preamble: A page MAY include an "ENC0" preamble (§12.1) that declares bases/deltas for Int64 and Date‑like types. If absent, default encodings apply (zigzag‑varint for Int64; absolute millis/days for Date/DateTime/Duration).

Decimal values MUST be encoded as 128‑bit signed integers with two’s complement little‑endian representation and a per‑column scale (int32) provided via ColumnDesc TLV `0x0010 DECIMAL_SCALE`. Writers MAY additionally set TLV `0x0011 DECIMAL_PRECISION` (int32). Readers MUST support at least scales in `[-38, 38]`.

DateTime values represent milliseconds since Unix epoch (1970‑01‑01T00:00:00Z), ignoring leap seconds. Valid range for v1 is `[0001‑01‑01, 9999‑12‑31]` when representable; readers MAY reject values outside `[−62135596800000, 253402300799999]` ms.

`TypeID=0 (Blank/Null)` MUST NOT appear in any `value_types_bitmap` or union value streams; nulls are represented by validity bitmaps.

Valid range for Date is days in `[0001‑01‑01, 9999‑12‑31]`; readers MAY reject values outside `[-719162, 2932896]`.

---

## 16. Formulas and Result Caches

OGF‑X separates **formula definitions** from **cached values**.

* **Formula Store (FMLA)** chunk: contains a deduplicated table of formula ASTs and their textual form. Cells reference `formula_id` (varint) with **relative addressing** in R1C1 (default). A tile MAY include a per-cell overlay map ("TFM0" in the tile preamble; see §12.0) that associates positions to `formula_id`s.
* **Cached Values**: Tiles MAY embed cached values per cell (as if values were literals). Readers MUST prefer cached values and MAY ignore FMLA. Writers SHOULD keep caches consistent; if not, set `TCH0.flags.bit0=1` in the tile payload.

### 16.1 Formula Store (FMLA) Layout

```
"FML0"
u64 formula_count
u8  addr_mode   // 0=R1C1 (required in v1)
[ u64 text_len  u8[text_len] utf8 ] * formula_count
```

Readers MAY ignore this chunk; writers MAY omit it if no formulas exist. If "TFM0" is present in any tile, "FML0" MUST be present and each `formula_id` MUST be in `[0 .. formula_count-1]`.

---

## 17. Per‑Page Statistics (including Privacy bit)

Pages MAY include a **stats block**:

```
"STS0"
u8  privacy_mode (0=full,1=coarse)
u8  kinds_bitmap (bit0=minmax, bit1=null_count, bit2=bloom, bit3=approx_distinct)
u16 reserved
[minmax?][nulls?][bloom?][approx?]
```

* **Coarse mode**: min/max values MUST be bucketed (implementation‑defined buckets); bloom filters MUST be omitted; approx distinct MAY be rounded/coarsened.
* If the file sets `STATS_PRIVACY_PRESENT`, readers SHOULD respect `privacy_mode` when exposing stats.

When `kinds_bitmap.bit2` (bloom) is set, the following structure MUST be present:

```
"BLM0" u16 k  u16 hash_id  u32 bitset_bytes  u8[bitset_bytes] bitset
```

`hash_id=0` denotes splitmix64; additional IDs are registry‑assigned.

When `kinds_bitmap.bit3` (approx_distinct) is set:

```
"ADX0" u16 sketch_id  u16 lg_k  u32 payload_bytes  u8[payload_bytes] payload
```

`sketch_id=1` denotes HLL++ (canonical serialization). Other IDs MUST be registered.

When `kinds_bitmap.bit0` (minmax) is set, the following structure MUST follow:

```
"MMX0" u8 type_id  u8 reserved[3]  [min bytes][max bytes]
```

`type_id` MUST be one of the column’s concrete TypeIDs (see §15). Encodings:
* Int64: varint‑zigzag (min), varint‑zigzag (max)
* Float64: IEEE‑754 little‑endian 8‑byte values
* Decimal128: 16‑byte two’s‑complement; scale is the column scale (TLV 0x0010)
* Date: signed varint days since epoch
* DateTime/Duration: signed varint millis since epoch
* String: UTF‑8 bytes for min and max; ordering is binary lexicographic over UTF‑8
  MMX0 string min/max MUST be UTF‑8; writers SHOULD cap serialized min/max length (e.g., ≤ 4 KiB) and MUST NOT truncate mid‑codepoint.
For columns encoded as SmallUnion, `minmax` MUST be omitted (`kinds_bitmap.bit0=0`).

For Float64, `min`/`max` MUST be computed ignoring NaN values. If all values are NaN, `minmax` MUST be omitted. `-0.0` and `+0.0` MUST be treated as equal; if zero is the extremum, writers SHOULD emit `+0.0`.

When `kinds_bitmap.bit1` (null_count) is set, the following structure MUST follow:

```
"NUL0" u32 null_count
```

---

## 18. Named Ranges and Anchors

Named ranges provide stable handles over rectangular areas.

**Named Range Table (NRNG)**

```
"NRG0"
u32 Count
[Entry]*Count
```

**Entry**

```
u32 NameLen
u8  NameUtf8[NameLen]
u64 SheetId
u32 r0, c0, r1, c1  // inclusive-exclusive bbox
u8  anchor_mode     // 0=absolute,1=row_keys; 2 is reserved in v1
u8  reserved[3]
TLVs...
```

* **Row Keys:** If `ROW_KEYS_AVAILABLE` is set, writers MAY maintain a hidden, stable 64‑bit ID per logical row and use it for anchor transforms. For v1, this is OPTIONAL and MAY be ignored by readers without row‑key support.

anchor_mode values: `0=absolute`, `1=row_keys`. The value `2` is reserved and MUST NOT be emitted by v1 writers; readers MUST treat `2` as an error.

Uniqueness: Named range `NameUtf8` values MUST be unique within a file. Writers SHOULD normalize `NameUtf8` to NFC prior to emission. Readers MAY warn on duplicates that differ only by Unicode normalization.

---

## 19. Delta Log v1 (Append‑Only)

When `DELTA_LOG` is set, one or more **DLG1** chunks may be present. A DLG1 chunk is a sequence of **records**:

```
"DLG1"
u64  SequenceBase     // base sequence number
u64  StreamId         // writer-assigned; unique per sheet (RECOMMENDED)
u32  RecordCount
[Record]*RecordCount
u32  CRC32C over payload
```

**Record (SetCells v1 only)**

```
u8   op = 0x01
u64  SheetId
u64  tile_id
u32  r0, c0, r1, c1  // sub-rectangle within tile bounds
u32  payload_len
u8   payload[payload_len]  // Delta Sub-Rect Payload (DLB0)
```

**Delta Sub‑Rect Payload ("DLB0")**
The `payload` MUST begin with:

```
"DLB0"
u16 cols       // = (c1 - c0)
u16 rows       // = (r1 - r0)
[SubCol]*cols
```

**SubCol**

```
u16 col_index_within_tile  // equals (c0 + ordinal)
u16 encoding_kind          // 0=MonoType, 1=SmallUnion (see §12.1)
u32 value_types_bitmap     // bit i => TypeID present (see §15)
```

After the SubCol array, column data MUST be laid out in column‑major order, each column encoded exactly as in §12.1 for the declared `encoding_kind`. Columns that are entirely blank MUST still include a validity bitmap (all zero). `TypeID=0` (Blank/Null) MUST NOT appear in `value_types_bitmap`.

**Idempotence & Ordering:** Records within a DLG1 chunk are ordered by `(SequenceBase + index)`. Writers MUST NOT reuse sequence numbers within the same DLG1 stream. If multiple DLG1 chunks exist for a sheet, their sequence ranges MUST NOT overlap. Readers MUST apply records in ascending sequence order and MUST discard duplicates.
 
**Interaction with formulas:** In v1, `SetCells` MUST NOT target any cell that has a formula definition in FMLA. Writers MUST materialize such edits by updating tiles and FMLA together in a full rewrite. If any cell in the `SetCells` rectangle overlaps a formula cell, readers MUST reject the entire record with `BoundsViolation` or an equivalent error; partial application is not permitted.
* **Compaction**: Writers SHOULD periodically materialize deltas into tiles and truncate delta streams.

Application semantics: If a `SetCells` targets a `tile_id` that has no TileEntry in TLIDX, readers MUST treat the tile as logically blank and apply the sub‑rectangle overlay without error. When overlays are present for a tile, the effective `row_extent`/`col_extent` for reads is the minimal bounding rectangle of (a) the base tile’s non‑blank cells and (b) all non‑blank cells introduced by applicable deltas. Readers MUST NOT rely on TLIDX `row_extent`/`col_extent` alone when a delta overlay exists. When materializing a cell, readers MUST apply all applicable `SetCells` overlays for the cell in ascending sequence order and use the last value written. If no overlay applies, the base tile value prevails.

---

## 20. Integrity, Checksums, and Content Hashes

CRC32C MUST cover the chunk payload as stored on disk (i.e., after TOC‑level compression and after encryption if present). ContentHash128 (BLAKE3‑128), when non‑zero, MUST cover the bytes after TOC‑level decompression of the chunk payload and MUST NOT recurse into any inner encodings (e.g., do not decompress per‑page payloads). For `TLDAT` (which is TOC‑level uncompressed per §8.1), `ContentHash128` covers the `TLDAT` bytes as stored. For v1, encryption is not permitted (see §21).

* **HeaderCRC32C** covers header bytes 0..47.

For chunks that encapsulate page‑scoped payloads (e.g., TLDAT), ContentHash128 MUST NOT be computed over decompressed page bodies; per‑page integrity is verified exclusively via "PGC0".page_crc32c. Chunk‑level CRC32C and ContentHash128 do not subsume page CRCs.

---

## 21. Encryption Fields (Reserved) and Keyslots

Encryption is **reserved** in v1. Writers MUST set `EncAlgo=0` and `KeyslotId=0`. Readers MUST return `UnsupportedFeature` if `EncAlgo!=0` and they do not implement encryption.

A future profile MAY define:

* `EncAlgo=1` → AES‑GCM(256) with per‑chunk nonces
* `KeyslotId` → index into KEYS chunk mapping to wrapped DEKs
* AAD MUST include `ChunkKind`, `ChunkId`, `SheetId`, and `Offset`.

---

## 22. Authority Envelope (Reserved)

When present (`AUTHORITY_ENVELOPE_PRESENT`), an AUTH chunk can carry `{ control_plane_id, policy_set_id, signature }` covering the Merkle root of all referenced chunks. v1 readers MAY ignore.

---

## 23. Forward/Backward Compatibility and TLVs

All major structures (Header, SHDIR, NRNG entries) MAY carry a **TLV list** at the end:

```
[ u16 t, u16 l, u8[l] v ]*  // unknown TLVs MUST be skipped
```

TLV type ranges:

* `0x0000..0x3FFF` Public registry
* `0x4000..0x7FFF` Vendor‑specific (non‑critical)
* `0x8000..0xBFFF` Experimental (MAY be removed)
* `0xC000..0xFFFF` Reserved

Pre‑assigned TLVs:
`0x0001 RESIDENCY` (UTF‑8 region tag), `0x0002 KEY_ID` (UTF‑8 KMS key ref), `0x0003 DATA_CLASS` (UTF‑8), `0x0004 AUTHOR` (UTF‑8), `0x0005 BUILD_ID` (UTF‑8), `0x0006 CACHE_STALE` (u8 bool), `0x0007 ROW_KEYS_SPEC` (u8 schema id), `0x0010 DECIMAL_SCALE` (int32), `0x0011 DECIMAL_PRECISION` (int32), `0x0012 TILE_DICT_MAP` (tile‑local→global string map), `0x0013 STR_ID_DOMAIN` (u8; string ID domain for string columns).

---

## 24. HTTP Range and Random Access Guidance (Informative)

To read a small rectangular range:

1. Fetch **Header** (64 bytes).
2. Fetch **Primary TOC** (length from header).
3. Fetch **SHDIR** and **TLIDX** for target sheet(s).
4. Map the range to a small set of **tile_ids** (Morton order).
5. Issue Range GETs for the relevant spans within **TLDAT**.
6. Decompress only the intersecting pages and columns.

Writers SHOULD align other chunk `Offset`s to ≥ 4 KiB and MAY pad with zeros. Readers MUST ignore inter‑chunk padding.

All `Offset` fields in TOC entries MUST be multiples of 8.

Random access relies on `TLDAT` being uncompressed at the TOC level; writers MUST adhere to §8.1.

For very large sheets, TLIDX chunk‑level compression can impair open‑time latency because readers must inflate the entire index. Writers SHOULD leave TLIDX uncompressed or shard it across multiple TLIDX chunks.

TLDAT chunk starts MUST be aligned to at least 8 bytes and SHOULD be aligned to ≥ 64 KiB to match common allocation granularity and improve Range I/O efficiency.

TLDAT `Offset` values MUST be multiples of 8 and SHOULD be aligned to at least 64 KiB.

Writers MAY shard the tile index across multiple TLIDX chunks; readers MUST union them by `tile_id` with last‑writer‑wins on duplicates (select highest `LogicalVersion`, else entries with `Primary=1`). Readers MUST tolerate arbitrary alignment when present.

Example (TLIDX sharding and selection):

```
TLIDX#1: covers tile_id [0..999], versions v1
TLIDX#2: covers tile_id [900..1200], updates tiles 920, 950 to v2, Primary=1

Union procedure:
  for each tile_id in union(keys(TLIDX#1), keys(TLIDX#2)):
    select entry with highest LogicalVersion;
    if tie, prefer Primary=1; else arbitrary among equals
```

---

## 25. Error Handling and Recovery

* Unknown **ChunkKind** with `Critical=0` → **skip**.
* Unknown TLVs → **skip**.
* TOC CRC failure → **error** (R0 readers MAY fall back to the other TOC).
* TOC entry `Offset+Length` exceeding file size → **error**.
* Tile/Page CRC failure → **error** for that tile/page; reader MAY continue for others.
* Bounds violations (e.g., `r1>TR`) → **error**.

On errors that relate to a specific chunk, page, or tile, readers SHOULD surface diagnostics including the `ChunkKind`, `ChunkId`, and byte `Offset` where the error was detected.

**Writer two‑phase publish (RECOMMENDED):**
(1) Write chunks and Primary TOC; (2) write Tail TOC; (3) write Trailer; (4) fsync; (5) optionally update Header `TailTOCOffset/TailTOCLength`. Readers that find mismatched TOCs MUST prefer the Tail TOC referenced by the Trailer.

Suggested error codes (non‑normative): `UnsupportedCodec`, `BadTrailerCRC`, `BadTOCCRC`, `EntrySizeMismatch`, `InvalidVarint`, `BoundsViolation`, `UnknownCriticalChunk`, `PageCRCMismatch`.

Numeric mapping (non‑normative): `1=UnsupportedCodec, 2=BadTrailerCRC, 3=BadTOCCRC, 4=EntrySizeMismatch, 5=InvalidVarint, 6=BoundsViolation, 7=UnknownCriticalChunk, 8=PageCRCMismatch`.

---

## 26. Security Considerations

* **Decompression bombs**: Readers MUST enforce max page sizes and decode timeouts.
* **Codec safety**: Only whitelisted codecs; do not allow arbitrary plugin code.
* **Partial writes**: Use Tail TOC to detect incomplete files.
* **Export safety**: When emitting text/CSV, escape leading `=`, `+`, `-`, `@`, tab.

Readers SHOULD enforce configurable maxima, including: compressed page size (default ≤ 16 MiB), uncompressed page size (default ≤ 64 MiB), maximum `EntryCount` per TOC (default ≤ 100 million), and maximum `SheetCount` (default ≤ 1 million). Exceeding a limit MUST raise an error.

Readers SHOULD also bound identifier sizes: `NameLen` (default ≤ 1 MiB) and individual UTF‑8 string length (default ≤ 64 MiB). Exceeding a limit MUST raise an error.

---

## 27. Privacy Considerations

Metadata (min/max, bloom) may leak presence of sensitive values. The **privacy bit** in §17 is provided so writers can coarsen or suppress stats. Implementations SHOULD apply access control to stats and consider k‑anonymity thresholds in small populations.

---

## 28. Conformance Test Corpus and Validation

The OpenGrid WG SHALL maintain a public corpus of golden files covering:

* Dense tiles; sparse tiles; mixed types; huge strings; dictionary overflow.
* Named ranges (absolute and row‑keys).
* Delta log on/off; stats privacy on/off.
* Corruption cases (bad CRC, truncated page).
  A conformance CLI MUST validate headers, TOCs, checksums, and structural invariants.

Include tiles with multiple pages per column exercising `row_base/row_count` ordering, partial range reads, and empty pages (all‑null validity bitmaps).

Include cases with multiple TLIDX chunks per sheet, overlapping and non‑overlapping `tile_id` coverage, and duplicate entries exercising (`LogicalVersion`, `Primary`) selection.

Include cases for all `STR_ID_DOMAIN` values (GLOBAL, SHEET, TILE), including tiles with and without `"TSD0"`, and with/without `TILE_DICT_MAP`.

The corpus MUST include negative cases: wrong magic, truncated header, bad Trailer CRC, bad TOC CRC, unknown critical chunk, page CRC mismatch, mismatched `EntrySizeBytes`, invalid varint, and out‑of‑bounds tile coordinates.

---

## 29. Versioning and the OGEP Process

* **Version fields** in Header are authoritative.
* **Major** changes break on‑disk compatibility; **Minor** add features with negotiation via FeatureMask.
* Changes to registries or TLVs SHALL be proposed via **OGEP** (OpenGrid Enhancement Proposal), a short design template and discussion/approval cadence.

---

## 30. Appendices (Selected)

### Appendix A - Constants (Recommended Defaults)

* Tile shape: `TR=4096`, `TC=256`
* Target page size: ~64 KiB compressed
* Dense threshold: 25–35% non‑blank
* Codecs: LZ4 (frame), ZSTD (level 1–5)
* TOC.TocVersion (v1): 1
* Stats registry IDs: `hash_id=0` → splitmix64; `sketch_id=1` → HLL++ (canonical)
* TLVs: `0x0010 DECIMAL_SCALE`, `0x0011 DECIMAL_PRECISION`, `0x0012 TILE_DICT_MAP`, `0x0013 STR_ID_DOMAIN`
* Block magics: "DNS0" (dense tile), "SPR0" (sparse tile), "PGC0" (page), "ENC0" (page encoding preamble), "STS0" (stats), "TSD0" (tile string dict), "TFM0" (tile formula map), "TCH0" (tile control), "DLB0" (delta sub-rect), "MMX0" (min/max stats), "NUL0" (null count), "OBT0" (run occupied bitset), "OBL0" (tile occupied bitset), "RKP0" (row keys page), "SST0" (global strings), "SSD0" (per-sheet strings)
* Error code numbers (non-normative): `1=UnsupportedCodec, 2=BadTrailerCRC, 3=BadTOCCRC, 4=EntrySizeMismatch, 5=InvalidVarint, 6=BoundsViolation, 7=UnknownCriticalChunk, 8=PageCRCMismatch`

### Appendix B - Morton (Z‑order) Pseudocode

```
fn morton2D(r: u32, c: u32) -> u64 { interleave_bits(r as u64, c as u64) }
```

Hilbert order (TileOrder=1): Compute the index over 32‑bit `tile_r` and `tile_c` using the standard Hilbert curve (Butz algorithm with quadrant rotations). Implementations MUST produce identical indices for identical `(tile_r, tile_c)` tuples.

Normalization: Inputs MUST be masked to 32 bits prior to transform. Use Butz (1971) with quadrant order [00,01,11,10] and rotations per the original algorithm. The mapping MUST be bijective over the occupied tile grid.

Hilbert test vectors (TileOrder=1, TR=TC=1):

```
(0,0)->0, (0,1)->1, (1,1)->2, (1,0)->3,
(0,2)->4, (0,3)->5, (1,3)->6, (1,2)->7,
(2,2)->8, (2,3)->9, (3,3)->10, (3,2)->11,
(2,1)->12, (2,0)->13, (3,0)->14, (3,1)->15
```

### Appendix C - Minimal Reader Flow (Pseudocode)

```
read header
read primary_toc
locate SHDIR + TLIDX for sheet
for requested range:
  compute tile_ids
  for each tile:
    seek into TLDAT using TLIDX entry
    decode page headers; decompress intersecting pages
    materialize cells for requested rows/cols
```
 
