# OpenGrid File Format (OGF-X)

_A seekable, tile-indexed, compressed container for spreadsheets/workbooks._

[![Status: RC](https://img.shields.io/badge/status-RC1-blue)](#status)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-lightgrey)](/LICENSE)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.TBD-informational)](#cite-this-rfc)

---

## What is OGF-X?

**OGF-X** is a single-file, **HTTP Range–friendly** container for grid-structured data with:

- **Fast ranged reads** (`B2:AC5000`) via a per-sheet **tile index**
- **Adaptive tiles**: **dense columnar** and **sparse COO-like** encodings
- **Per-page compression** (Zstandard/LZ4), page CRCs, and dual TOCs (front + tail)
- An **append-only delta log** for incremental edits
- A **forward-compat** story (feature bits + TLV extensions), with reserved fields for content hashes, keyslots, and authority envelopes

The RFC defines the **on-disk byte format** and **normative reader/writer behaviors**.

---

## Status

- **Current spec**: `v1.0-RC1` (Release Candidate)  
- **Scope**: Specification and registries only (no reference code in this repo)  
- **Stability**: Identifiers (ChunkKind, TLV, TypeID) frozen for v1.0; further changes via the OGEP process

> We welcome **R0 Reader** implementations across languages during RC. See **Call for Implementers** below.

---

## Contents

- 📄 **RFC (Markdown)**: [`/rfc/ogf-x-v1.0-rc1.md`](./rfc/ogf-x-v1.0-rc1.md)  
- 📄 **RFC (PDF)**: [`/pdf/ogf-x-v1.0-rc1.pdf`](./pdf/ogf-x-v1.0-rc1.pdf) *(optional)*  
- 🗂 **Registries**: [`/registry/REGISTRY.md`](./registry/REGISTRY.md) - ChunkKinds, TLVs, TypeIDs, rules  
- 🧪 **Conformance Corpus**: [`/corpus/README.md`](./corpus/README.md) - structure & placeholders  
- 📝 **Enhancement Proposals**: [`/process/OGEP-0001.md`](./process/OGEP-0001.md) - process & template  
- 📜 **License (text)**: [`/LICENSE`](./LICENSE) - CC-BY-4.0 for docs/spec  
- 🧾 **Patent Non-Assert**: [`/PATENTS`](./PATENTS) - spec-essential claims pledge  
- 🔖 **Citation metadata**: [`/CITATION.cff`](./CITATION.cff)

---

## Spec at a Glance

```

[Header][Primary TOC][Chunks...][Tail TOC][Trailer]

Chunks (TOC-addressable):
WBKDIR (workbook), SHDIR (sheet), TLIDX (tile index), TLDAT (tile payloads),
SST{G,S} (shared strings), FMLA (formulas), NRNG (named ranges), DLG1 (delta log),
EXTN (extensions), AUTH/KEYS (reserved)

```

- **Tiles** are fixed-shape regions; dense tiles store Arrow-like column pages; sparse tiles store (col, rowΔ, value) runs.
- **Pages** are independently compressed and checksummed (**CRC32C**).
- **Delta Log v1** contains `SetCells` records with canonical sub-rect payloads.

---

## Conformance Levels (from the RFC)

- **R0 Reader**: parse Header/TOCs, read SHDIR/TLIDX, decode **dense & sparse tiles**; may ignore Delta Log & optional chunks
- **R1 Reader**: R0 + apply **Delta Log v1**, expose named ranges, respect stats privacy bit
- **W1 Writer**: produce compliant header/TOCs/indices/tiles; support both encodings (recommended)
- **E1 Editor**: W1 + emit/apply deltas; compact into tiles

---

## Call for Implementers

We’re seeking minimal **R0 Reader** implementations in **Python, Rust, Go, Java, JavaScript**, etc.

**R0 acceptance checklist:**

- [ ] Parse **Header** and both **TOCs**; verify CRCs and bounds  
- [ ] Read **WBKDIR/SHDIR/TLIDX/TLDAT** and map ranges → tile ids  
- [ ] Decode **Dense** tiles: validity bitmaps, ColumnPages, signed varints, Decimal128+scale  
- [ ] Decode **Sparse** tiles: column-clustered runs, rowΔ, per-type streams  
- [ ] Respect bitmap bit order (LSB-first), page CRCs, and integer signedness rules  
- [ ] Return values for a given rectangular range without loading unrelated pages

Open an issue (or Discussion) with your repo link; we’ll track implementers and coordinate **corpus vectors**.

---

## Registries

Public registries live in [`/registry/REGISTRY.md`](./registry/REGISTRY.md):

- **ChunkKind** (`u16`) - WBKDIR, SHDIR, TLIDX, TLDAT, …  
- **TLV Types** (`u16`) - RESIDENCY, KEY_ID, DECIMAL_SCALE, TILE_DICT_MAP, …  
- **TypeIDs** (bit indices) - Null, Bool, Int64, Float64, Decimal128, String, Date, DateTime, Duration, Error

> New public IDs go through the **OGEP** process. Vendor TLVs exist in a separate range; see the rules in the registry doc.

---

## OGEP: Evolving the Spec

Use [`/process/OGEP-0001.md`](./process/OGEP-0001.md) to propose:

- New **ChunkKinds**
- New **public TLVs**
- Minor clarifications / stats sketch formats
- v1-compatible extensions guarded by **FeatureMask** bits

Each OGEP includes motivation, exact byte layouts, compatibility analysis, and at least one proposed **corpus vector**.

---

## Conformance Corpus

Structure and placeholders are in [`/corpus/README.md`](./corpus/README.md).  
The corpus will include **positive** and **negative** golden files (dense/sparse, strings domains, TLIDX sharding, DLG1 overlays, stats privacy modes, and failure cases like bad CRCs/varints).

A future `ogf-conformance` CLI will validate files against manifests.

---

## Versioning & Compatibility

- **Major**: on-disk breaking changes (new magic/layout).  
- **Minor**: additive features negotiated via **FeatureMask**; R0 readers can skip.  
- **Patch**: clarifications and registry updates that don’t change bytes.

The **RC → 1.0** transition will only fix P0 interop ambiguities (no layout changes).

---

## Security & Privacy Notes

- Readers must enforce resource ceilings (page sizes, entry counts) and decode timeouts.  
- Only whitelisted codecs (LZ4/Zstd).  
- Stats may leak presence; a privacy bit enables coarse stats.  
- See RFC sections **Security Considerations** and **Privacy Considerations**.

---

## How to Contribute

1. Read the RFC and **Registries**.  
2. For spec/registry changes, open an **OGEP** PR.  
3. For questions or interop findings, use **Issues** or **Discussions**.  
4. For conformance vectors, submit `.ogfx` files + manifest stubs.

We operate under a lightweight **maintainers review**: two approvals for OGEP acceptance.

---

## License & Patents

- **Text & docs**: [CC-BY-4.0](/LICENSE)  
- **Patent pledge**: [Spec-essential non-assert](/PATENTS)

> The pledge covers **Essential Claims** necessarily infringed by normative portions of the RFC. See `/PATENTS` for terms and termination conditions.

---

## Cite this RFC

See [`/CITATION.cff`](./CITATION.cff) or use:

```

Colson, F.; OpenGrid Working Group (2025).
OpenGrid File Format (OGF-X) v1.0 - RFC (Release Candidate).
DOI: 10.5281/zenodo.TBD

```

---

## Acknowledgments

Thanks to early reviewers and implementers testing R0/R1 readers and contributing corpus vectors.

---

## FAQ

**Q: Is there a reference implementation?**  
A: Not in this repo. We encourage independent R0 readers to validate the spec during RC.

**Q: Can I shard indices or data?**  
A: Yes. TLIDX can be sharded; each TileEntry names its TLDAT segment. See RFC §8/§11/§24.

**Q: How do I store strings?**  
A: Use global (SSTG), per-sheet (SSTS), or tile-local (`TSD0`), and declare the domain via the column TLV. Details in RFC §14.

**Q: How do I propose a new extension?**  
A: File an **OGEP** with a concrete binary layout and a conformance vector.

