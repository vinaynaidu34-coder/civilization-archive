# Repository and Preservation Audit — 2026-12-29

## Scope
Read-only fetch-back checks of selected batch masters after Batch 018 text checkpoint. No historical artifact was overwritten.

## Confirmed present on default branch
- Batch 012 master: batches/012-thermal-engineering/MASTER.md (19,671 characters; blob 9d7ed6e9071f51efac2dc535c4df5c5640ee6280)
- Batch 013 master: batches/013-computing-infrastructure/MASTER.md (19,589 characters; blob 58c83f53e2b3dbdf1ac4909e62dee4ca9680fe41)
- Batch 015 master: batches/015-logistics-supply-chains/MASTER.md (19,134 characters; blob 2b161014dfd309333f751c0336a5f42746ab4847)
- Batch 016 master: batches/016-medicine-clinical-public-health/MASTER.md (15,475 characters; blob 34e85d22202490a43b95c5ad6bdebf9c23ce7f35)
- Batch 017 master: batches/017-electric-power-systems/MASTER.md (22,037 characters; blob 93e2f5e595200794664506316a5e8578fe65446a)
- Batch 018 master: batches/018-water-systems/MASTER.md (29,365 characters; blob 3937b82a71c1ab257b7a1e907d6ef16ee92d8491)

## Not found on tested path
- Batch 014 master: batches/014-communications-timing/MASTER.md returned GitHub API 404 in this run. Earlier production record asserted a different path and/or local package. Treat this as an unresolved path/source discrepancy, not proof the master is lost.
- No PDF binary fetch-back was attempted because no verified repository PDF path or local PDF binary was available in this run.

## Required follow-up
1. Locate Batch 014's canonical editable master in Library/local preservation package; restore it additively under a clearly identified recovery path only after verifying provenance and avoiding duplicate overwrite.
2. Reconcile the 155-chapter historical index and Recovery Edition 1.2.1 PDF against the Library source artifacts.
3. Keep GitHub text records, local files, and binary PDF publication as separate states.
4. Do not treat Git blob SHAs as file SHA-256 checksums.
5. Generate standalone PDFs for batches 012–018; reopen, count pages, extract text and calculate SHA-256.
6. Build cumulative PDF from actual source artifacts; list any missing chapters/artifacts and preserve all earlier releases.
7. Historical Recovery Edition 1.2.1 remains PROVISIONAL QC WORKING CANDIDATE until every acceptance gate passes.
