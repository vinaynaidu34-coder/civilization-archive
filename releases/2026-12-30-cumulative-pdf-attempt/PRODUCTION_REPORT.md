# ICA cumulative PDF production attempt — 2026-12-30

**Disposition:** BLOCKED. No cumulative release issued. Recovery Edition 1.2.1 remains PROVISIONAL QC WORKING CANDIDATE.

## Baseline reconciliation
Exact Library candidate: `Recovery_Edition_1.2.1_QC_Working_Candidate.pdf`, 397,597 bytes, 109 pages, 278,656 extracted text characters, zero empty-text pages. SHA-256: `3d2e646f66c7dfa5f0d76f3c4ec4be4263fd74488cae25677f6e5eac1d226c36`. This matches `candidate_sha256` and `candidate_pages=109` in `MASTER_INDEX_v0.2.4.json`.

Exact editable derivative master v1.3 and index v0.2.4 were also materialized. The master warns it is a text-extracted derivative of Recovery Edition 1.0, not a recovered original master; extraction may lose layout, tables, equations, symbols, and reading order. The 1.2.1 candidate remains provisional and is not replaced by Recovery Edition 1.2.

## Batch source audit
- Batch 012, Chapters 156–159: available, NEW_AUTHORED; blob `9d7ed6e9071f51efac2dc535c4df5c5640ee6280`.
- Batch 013, Chapters 160–163: available, NEW_AUTHORED; blob `58c83f53e2b3dbdf1ac4909e62dee4ca9680fe41`.
- Batch 014, Chapters 164–167: **missing**. Canonical path `batches/014-communications-timing/MASTER.md` returned 404. Three repository content searches returned no results. Not reconstructed.
- Batch 015, Chapters 168–171: available, NEW_AUTHORED; blob `2b161014dfd309333f751c0336a5f42746ab4847`.
- Batch 016, Chapters 172–175: available, NEW_AUTHORED; blob `34e85d22202490a43b95c5ad6bdebf9c23ce7f35`.
- Batch 017, Chapters 176–179: available, NEW_AUTHORED; blob `93e2f5e595200794664506316a5e8578fe65446a`.
- Batch 018, Chapters 180–183: available, NEW_AUTHORED; blob `3937b82a71c1ab257b7a1e907d6ef16ee92d8491`.

All six available batch masters are newly authored, not recovered historical text, and remain technical-review-pending working masters.

## Production and validation
The existing 1.2.1 baseline was re-opened and mechanically checked as above. This is not a newly generated cumulative PDF. A new cumulative PDF and standalone PDFs for 012, 013, 015–018 were not generated because a complete transfer of GitHub source-master bytes into the local PDF build workspace was not established during this run; local runtime network access to GitHub was unavailable. Batch 014 is additionally absent. No generated batch/cumulative PDF checksums or page counts are claimed.

A separate production-attempt report PDF was generated, reopened, and inspected:
- File: `CUMULATIVE_PDF_PRODUCTION_REPORT_2026-12-30.pdf`
- Pages: 2
- Extracted text: 6,180 characters
- Empty-text pages: 0
- SHA-256: `acd2dcdcfe7f2b60555b4f75d61671e777590d3469af82ee861be16c1f5ca504`
This report is not the cumulative archive PDF.

**Binary PDF upload to GitHub:** PENDING. No PDF binary upload or fetch-back verification succeeded. Actual PDFs must not be marked uploaded.

## Remaining steps
1. Recover the authoritative Batch 014 master with provenance.
2. Transfer all available batch masters deterministically into the local build workspace.
3. Render standalone batch PDFs and a new cumulative PDF using the exact 1.2.1 baseline plus available new-authored batches; visibly disclose missing Batch 014.
4. Reopen each PDF, verify page count, inspect extracted text, check chapter/provenance coverage and empty/truncated pages, and compute SHA-256.
5. Upload binaries only via a supported successful transfer; fetch back and compare hashes.
6. Complete technical, claim-source, editorial, accessibility, and specialist review before changing the 1.2.1 provisional status.

**Release decision:** No cumulative release; next batch cycle remains on hold.
