# Intelligent Civilization Archive

A version-controlled, recoverable knowledge archive covering the systems, technologies, institutions, and knowledge foundations of civilization.

## Preservation policy

Every completed batch must be preserved as an immutable, independently recoverable release package. A batch is not publication-complete until its editable master, standalone PDF, structured metadata, cumulative index update, and integrity manifest have been generated and checked.

### Required batch artifacts

- `batches/NNN-topic/MASTER.md` — editable canonical batch text.
- `batches/NNN-topic/RECOVERY-EDITION.pdf` — standalone batch publication.
- `batches/NNN-topic/metadata.json` — chapter IDs, provenance, sources, status, and revisions.
- `batches/NNN-topic/SHA256SUMS.txt` — checksums for the batch artifacts.
- `indexes/MASTER_INDEX.json` — cumulative chapter and topic index.
- `manifests/RECOVERY_MANIFEST.json` — source inventory, versions, restoration steps, and open gaps.
- `releases/` — immutable cumulative editions and release notes.

## Provenance vocabulary

- **ORIGINAL** — preserved from an identified original source artifact.
- **RECOVERED** — text recovered from an identified historical conversation or generated artifact. State which.
- **RECONSTRUCTED** — newly authored from summaries, outlines, or partial evidence. Never describe this as recovered original text.
- **EDITORIAL** — new editorial notes or corrections, with revision history.

Every chapter must carry a provenance record and source references. Recovery limitations must remain visible.

## Publication and QA gate

Before a batch or cumulative edition is marked complete:

1. Verify chapter sequence and unique IDs.
2. Check content completeness, duplication, truncation, and formatting.
3. Validate source links and map material technical claims to primary or institutional sources.
4. Review prerequisites, dependencies, procedures, acceptance criteria, uncertainty, failure modes, maintenance, and safety.
5. Generate and open the PDF; inspect rendered pages and extracted text.
6. Generate SHA-256 checksums and verify the saved artifacts.
7. Update the cumulative index, recovery manifest, open gaps, and revision history.
8. Preserve all prior releases; never overwrite a published edition.

Independent specialist validation must only be claimed after it has actually occurred.

## Current baseline and migration status

The provisional Consolidated Recovery Edition 1.0 is the historical baseline for migration. It represents 155 chapter positions, but it has not passed the full editorial and technical-source publication gate. Its known limitations include incomplete page-numbered navigation/bookmarks, a malformed source-inventory layout, incomplete chapter-level provenance/source reconciliation, and outstanding technical-source and operational-completeness audits.

The original v0.1 facsimile must remain unchanged. Reconstructed chapters must retain their reconstructed labels.

**Migration status:** repository initialized; baseline PDF and source materials are not yet committed in this initial repository setup. Do not treat this README as evidence that those files have been uploaded.

## Repository structure

```
batches/                 Standalone batch masters and recovery editions
indexes/                 Cumulative machine-readable indexes
manifests/               Recovery, provenance, and integrity manifests
releases/                Immutable cumulative publication editions
sources/                 Source inventory and source notes
docs/                    Editorial, technical, and preservation standards
```

## Restoration

Restore from a tagged release or commit. Verify all files against the corresponding SHA-256 manifest before use. If a PDF and editable master disagree, preserve both, record the discrepancy, and resolve it through a documented revision rather than silently replacing either artifact.
