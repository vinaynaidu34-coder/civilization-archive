# Repository Reconciliation and Historical QA Checkpoint — 2026-12-27

## Scope
Read-only verification of selected files in the default branch of `vinaynaidu34-coder/civilization-archive`. This checkpoint does not replace the Recovery Edition 1.2.1 QA register or any prior edition.

## Verified repository observations
- `indexes/MASTER_INDEX.json` exists; it identifies itself as index version 0.2.4, generated 2026-12-22, with 155 historical chapter positions and baseline status `PROVISIONAL_NOT_PUBLICATION_APPROVED`.
- Batch 012 editable master and metadata exist.
- Batch 013 editable master and metadata exist.
- Batch 014 metadata and release record exist. A first fetch of its master path returned 404, but a subsequent repository fetch confirmed `batches/014-communications-timing/MASTER.md` exists. Treat the first 404 as a transient/inconsistent fetch, not proof of deletion.
- Batch 015 editable master, metadata, supplemental index and manifest addendum exist.
- Batch 016 editable master, source register, metadata, QA report, supplemental index, manifest addendum and text checkpoint were committed on 2026-12-27; the master was fetched back and verified (Git blob SHA: `34e85d22202490a43b95c5ad6bdebf9c23ce7f35`).
- Selected expected PDF paths for Batches 014–016 and a guessed root historical PDF path returned 404. This proves only that those exact paths were not found; it does not prove that no PDF exists elsewhere in the repository or in local preservation packages.

## Historical recovery status
Recovery Edition 1.2.1 remains a PROVISIONAL QC WORKING CANDIDATE. The 155-chapter structural index records 155 chapter positions, 155 TOC titles, 155 bookmarks, zero bookmark-target mismatches and 7/7 facsimile pages pixel-identical at 72 dpi. These are structural checks, not semantic, technical, safety or publication acceptance.
- Chapters 7–50 and 95–125: reconstructed; original one-to-one chapter sources not established.
- Chapters 51–94: preliminary normalized visible-text matches exist; semantic and technical validation remain open.
- Chapters 126–155: upstream v0.10/v0.11 attribution recorded, but standalone upstream PDFs were not independently re-inspected.
- Claim-level source mapping, practical procedure/dependency/safety/failure-mode/uncertainty audits and independent specialist validation remain incomplete.

## PDF and binary status
- Batch 016 standalone PDF: not generated in this run.
- New cumulative PDF: not generated in this run.
- PDF page-count, reopening, text extraction and SHA-256 checks: not performed for Batch 016.
- Batch 016 binary PDF upload: pending; no PDF bytes were available to transfer.
- Batch 014 release record describes a locally generated standalone PDF and its validation, but the expected PDF binary paths tested in this checkpoint were not found in the repository.
- No checksum, Git pointer, metadata record or text encoding is represented as an uploaded PDF.

## Required corrective actions
1. Inventory the repository tree and locate all actual PDF paths before making repository-wide absence claims.
2. Recover and verify local source/build packages for Batches 012–015.
3. Add a new cumulative index version as an additive artifact; do not modify index v0.2.4 in place.
4. Generate Batch 016 PDF and cumulative edition only when all source material included in that edition is available.
5. Reopen PDFs, verify page count, inspect rendered pages, extract text and calculate SHA-256.
6. Transfer actual PDF bytes using GitHub binary blob support and fetch back to verify stored content.
7. Continue historical source reconciliation in parallel.

## Provenance rule
Batches 012–016 are new-authored batches. Their presence in the archive does not establish recovered historical provenance for chapters 1–155.
