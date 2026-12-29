# Intelligent Civilization Archive — Cumulative Assembly Attempt
**Assessment date:** 2026-12-29
**Disposition:** CUMULATIVE PDF NOT PRODUCED; SOURCE RECONCILIATION ADVANCED
**Baseline:** Recovery Edition 1.2.1 — PROVISIONAL QC WORKING CANDIDATE

## Executive result
The exact 1.2.1 preservation set was recovered from the Library file `ICA_LOCAL_PRESERVATION_2026-12-22.zip`. It contains the candidate PDF, editable derivative master v1.3, master index v0.2.4, recovery manifest v0.3.0, preservation manifest, QA register and QA report. The exact candidate was not silently replaced with Edition 1.2.

The exact candidate PDF was reopened and checked locally:
- File: `Intelligent_Civilization_Archive_Recovery_Edition_1.2.1_QC_Working_Candidate.pdf`
- Physical page count: 109
- Page size: US Letter (612 x 792 pt)
- PDF version: 1.7
- File size: 397,597 bytes
- Text extraction: successful; 283,893 bytes extracted
- SHA-256: `3d2e646f66c7dfa5f0d76f3c4ec4be4263fd74488cae25677f6e5eac1d226c36`

The SHA-256 exactly matches the preservation manifest and recovery manifest. This validates file integrity and basic readability, not technical correctness or publication approval.

## Important source metadata discrepancy
The preserved PDF filename, preservation manifest and recovery manifest identify the artifact as Recovery Edition 1.2.1. Its cover/title text still reads “Consolidated Recovery Edition 1.2 - QC Working Candidate.” The PDF's appended 22 December addendum identifies the new candidate as 1.2.1. This is a stale cover/title-page label and must be corrected only in a future versioned derivative; the preserved source must remain immutable.

The recovery manifest records 155 chapter headings, 155 unique headings, zero TOC page-reference mismatches, 155 bookmarks, zero bookmark-target mismatches, and 7/7 facsimile pages identical. It also records independent specialist validation=false and publication_status=NOT_APPROVED. These are reported source QA results, not a new independent semantic or engineering audit.

## New-authored batch master availability
Repository checks established the following:
- Batch 012: master available at `batches/012-thermal-engineering/MASTER.md`; Git blob SHA `9d7ed6e9071f51efac2dc535c4df5c5640ee6280`.
- Batch 013: master available at `batches/013-computing-infrastructure/MASTER.md`; Git blob SHA `58c83f53e2b3dbdf1ac4909e62dee4ca9680fe41`.
- Batch 014: directory `batches/014-communications-timing` exists and contains metadata, source register, QA report, validation record and SHA256SUMS, but no `MASTER.md` was present in the directory listing. Its master content is therefore unavailable in the repository at the verified path.
- Batch 015: master available at `batches/015-logistics-supply-chains/MASTER.md`; Git blob SHA `2b161014dfd309333f751c0336a5f42746ab4847`.
- Batch 016: master available at `batches/016-medicine-clinical-public-health/MASTER.md`; Git blob SHA `34e85d22202490a43b95c5ad6bdebf9c23ce7f35`.
- Batch 017: master available at `batches/017-electric-power-systems/MASTER.md`; Git blob SHA `93e2f5e595200794664506316a5e8578fe65446a`.
- Batch 018: master available at `batches/018-water-systems/MASTER.md`; Git blob SHA `3937b82a71c1ab257b7a1e907d6ef16ee92d8491`.

The masters are NEW_AUTHORED supplements after Chapter 155, not recovered historical chapters. Batch 014 remains a material gap. Batch 012–018 standalone PDFs were not present in the verified batch directories during this audit.

## Why cumulative PDF generation did not complete
The exact historical PDF and editable baseline files are available locally. The six available new-authored masters are in GitHub. However, this execution environment did not provide a supported transfer path to bring all six full GitHub master contents into the local PDF-generation runtime as files. The GitHub connector can fetch text and create Git blobs, but it does not provide local filesystem materialization of repository files. No cumulative PDF was fabricated from summaries, pointers or partial excerpts.

Accordingly:
- No cumulative PDF through Batch 018 was generated.
- No new standalone batch PDFs were generated.
- No page-count, text-extraction or SHA-256 validation is claimed for any new cumulative or batch PDF.
- No PDF binary was uploaded to GitHub in this run.
- The existing exact historical candidate PDF remains preserved and its integrity/readability checks are recorded above.

## Recovery QA disposition
Recovery Edition 1.2.1 remains **PROVISIONAL QC WORKING CANDIDATE — NOT PUBLICATION APPROVED**. The original QA register states that independent specialist validation has not occurred. The outstanding source gaps include original manuscripts for reconstructed chapters 7–50 and 95–125, standalone upstream v0.10/v0.11 artifacts for chapters 126–155, claim-level source mapping, and specialist review of technical procedures, equations, dependencies, safety and failure modes.

No historical edition or prior cumulative artifact was overwritten. New-authored batches remain separately classified.

## Open gaps and next priorities
1. Recover and restore Batch 014's full editable master from its original source artifact; verify its provenance and hash.
2. Establish a supported, reproducible route to transfer GitHub master files into the PDF build runtime (or build through a verified CI runner with downloadable artifacts).
3. Generate standalone PDFs for Batches 012–018 where source masters are available; Batch 014 follows only after its master is recovered.
4. Assemble a cumulative PDF from the exact 1.2.1 baseline plus full available new-authored masters 012–018, visibly flagging Batch 014 as unavailable until recovered.
5. Reopen each PDF, verify page count, extract and inspect text, calculate SHA-256, and fetch uploaded binaries back for checksum comparison.
6. Correct the stale cover title only in a new immutable derivative; never alter the preserved 1.2.1 artifact.
7. Continue the historical source, provenance, claim, safety, dependency, uncertainty, procedure, failure-mode and specialist-review audit.
8. Do not begin Batch 019 until this cumulative assembly attempt and its blockers are documented and the user-directed sequencing gate is satisfied.

**Final disposition:** cumulative PDF generation attempted but not completed. Exact historical baseline recovered and integrity/readability checked. Batch 014 source master unavailable at the verified repository path. Recovery Edition 1.2.1 remains provisional.
