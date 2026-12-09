# Batch Preservation & Recovery Protocol

**Applies to:** every archive batch and every cumulative edition  
**Status:** mandatory operating standard  
**Effective:** 2026-12-09

## 1. Required outputs per batch

Each batch must produce:

1. Editable canonical Markdown master containing the complete chapter text.
2. Standalone PDF recovery edition with title, version/date, contents, chapters, references, provenance, open gaps, and revision history.
3. Structured JSON metadata with batch ID, chapter IDs, titles, provenance, source artifacts, source links, revision records, and QA state.
4. SHA-256 checksum manifest covering every saved artifact.
5. Cumulative index update and cumulative recovery manifest.
6. Release notes describing additions, corrections, limitations, and next priorities.

A batch is not fully complete until all required artifacts have been created and verified. If an artifact cannot be created or checked, mark the batch provisional and state the limitation.

## 2. Provenance rules

Allowed labels:

- ORIGINAL: copied/preserved from a positively identified original artifact.
- RECOVERED_CONVERSATION: recovered from a historical conversation or transcript.
- RECOVERED_GENERATED_ARTIFACT: recovered from a generated PDF or other generated output; not equivalent to original manuscript recovery.
- RECONSTRUCTED: newly authored from outlines, summaries, partial records, or contextual evidence.
- EDITORIAL: newly added editorial material.

Record provenance at chapter level, preferably section level where sources differ. Include source ID, source location, recovery method, confidence/limitations, and editorial changes. Never relabel reconstructed content as recovered original.

## 3. Versioning and immutability

- Never overwrite a released PDF or historical source.
- Use semantic versions for editions and retain every published release.
- Corrections create a new version and a revision entry.
- Git commits provide change history; release tags identify immutable publication points.
- Keep standalone batch packages so a batch can be restored without reconstructing it from a cumulative PDF.

## 4. Minimum chapter content standard

As applicable to the subject, chapters should include foundational theory, scope and assumptions, prerequisites, dependencies, tools/equipment, practical procedures, measurement and acceptance criteria, failure modes, maintenance/recovery, safety controls, uncertainty, institutional/primary references, and applied exercises.

Do not invent standards, citations, experimental results, or specialist approval. Identify jurisdiction, edition, date, and applicability limits for standards where relevant.

## 5. Editorial and technical QA

Before release:

- Validate unique chapter IDs, ordering, and index consistency.
- Detect missing, duplicate, malformed, or truncated headings and sections.
- Inspect tables, figures, equations, references, and page breaks.
- Validate URLs and map consequential technical claims to authoritative sources.
- Review safety, dependencies, failure modes, uncertainty, and practical procedures.
- Generate PDF and inspect rendered pages plus extracted text.
- Confirm contents/page references and PDF bookmarks where supported.
- Verify SHA-256 checksums after saving.
- Update cumulative index, manifest, open gaps, completed topics, and next priorities.

QA status vocabulary: NOT_STARTED, IN_PROGRESS, PASS, FAIL, NOT_APPLICABLE. A batch with any critical FAIL is not publication-approved.

## 6. Recovery package layout

```
batches/NNN-topic/
  MASTER.md
  RECOVERY-EDITION.pdf
  metadata.json
  SHA256SUMS.txt
  CHANGELOG.md
indexes/MASTER_INDEX.json
manifests/RECOVERY_MANIFEST.json
releases/...
sources/...
docs/...
```

## 7. Restoration procedure

1. Select the latest verified release tag or commit.
2. Retrieve the standalone batch packages and cumulative index.
3. Verify every artifact against SHA256SUMS.
4. Compare chapter IDs and provenance against the master index.
5. Preserve any mismatched or corrupted file as evidence; do not overwrite it.
6. Restore from the latest verified artifact and document the recovery event.
7. Re-run editorial and technical QA before republishing.

## 8. Specialist review

Editorial QA and source verification are not independent specialist validation. Only identify a chapter as specialist-validated when a qualified independent reviewer has actually reviewed it and the reviewer, scope, date, and outcome are documented.
