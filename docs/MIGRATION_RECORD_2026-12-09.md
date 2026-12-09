# Migration Record — Initial Historical Intake

**Date:** 2026-12-09  
**Repository:** https://github.com/vinaynaidu34-coder/civilization-archive  
**Branch:** main  
**Purpose:** Preserve the current Intelligent Civilization Archive state before further chapter production.

## Source artifacts located

| Artifact | Library size | SHA-256 | Intake status |
|---|---:|---|---|
| Consolidated Recovery Edition 1.0 PDF | 381,804 bytes | `d9f296376f4efcd2df7f9b8aacdaebea3f94158b239c83108ab7c7b692340675` | Materialized into working environment; binary not yet committed |
| Original v0.1 PDF | 47,072 bytes | `e93bb2661b2cf4f129c572948acf2685983c6911717c9ba069d685cbca228857` | Materialized into working environment; binary not yet committed |
| ChatGPT export ZIP | 194,527,384 bytes | Not yet calculated | Materialized; 45 ZIP entries; source extraction in progress |

## Historical export inspection

The export contains 50 conversations. Two archive-related conversations were identified:

- `Archive civilization guide`
- `Civilization Archive Batch`

The latter contains substantial Batch 006 and Batch 007 report text. The former contains Batch 002–004 report material and archive operating decisions. The export also contains unrelated conversations and large unrelated media assets. The complete account export must not be indiscriminately committed to this public repository.

## Existing QA baseline (inherited, not re-run in this migration commit)

Prior archive QA reports documented:
- 155 indexed chapter positions.
- Original v0.1 facsimile corresponding to consolidated pages 8–14.
- Chapter ranges 7–50 reconstructed; 51–94 recovered from conversation reports; 95–125 reconstructed; 126–155 recovered from generated PDFs.
- Known defects: malformed source inventory layout; incomplete page-numbered contents and bookmarks; incomplete chapter-level source reconciliation; incomplete technical claim-to-source mapping; operational completeness/safety audit outstanding.
- Recovery Edition 1.0 remains provisional and must not be represented as fully validated.

## Migration limitation

The two PDFs have been copied to the active working environment and their SHA-256 hashes calculated. The available GitHub connector write methods currently accept UTF-8 text or Git blobs, but no direct local-file upload interface was available in this run. Therefore the binary PDFs have **not** been uploaded to GitHub. Their checksums are recorded so the exact source artifacts can be verified when transferred.

## Immediate next steps

1. Transfer both PDF binaries to the repository without modifying them.
2. Extract and migrate the two archive-related conversations into source-attributed Markdown files, excluding unrelated account data.
3. Reconcile all 155 chapter titles and bodies against the PDFs and conversation source text.
4. Populate chapter-level source locators, dates, and editorial history.
5. Build the editable derivative master; label it as a derivative, not a recovered historical master.
6. Repair contents, page numbering, bookmarks, inventory layout, and technical-source mapping.
7. Regenerate a new cumulative edition only after QA; retain Recovery Edition 1.0 unchanged.
8. Do not begin Batch 012 until the recovery publication gate passes.

## Integrity and provenance rules

- Preserve original v0.1 pages unchanged.
- Never label reconstructed content as recovered.
- Distinguish conversation recovery from generated-artifact recovery.
- Do not claim specialist validation unless performed.
- Keep previous editions immutable.
