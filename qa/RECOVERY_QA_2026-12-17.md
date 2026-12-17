# Intelligent Civilization Archive — Recovery QA Report
**Assessment date:** 17 December 2026  
**Baseline:** Consolidated Recovery Edition 1.0 (102 pages; immutable)  
**Disposition:** PROVISIONAL — NOT APPROVED FOR PUBLICATION. Batch 012 remains on hold.

## 1. Provenance correction based on the consolidated PDF

Direct reinspection of physical page 2 and physical page 102 shows that Recovery Edition 1.0 explicitly attributes Chapters 126–140 to text recovered from generated v0.10 PDF and Chapters 141–155 to text recovered from generated v0.11 PDF. The December 16 addendum downgraded this to recovery from consolidated-PDF text because standalone upstream files were not located. That conflated the edition's documented lineage with independent inspection of the upstream artifacts.

**Correct classification:** `RECOVERED_TEXT — UPSTREAM_ARTIFACT_ATTRIBUTION_RECORDED_IN_RECOVERY_EDITION; UPSTREAM_FILE_NOT_INDEPENDENTLY_REINSPECTED`.

This preserves the consolidated edition's stated attribution without claiming the standalone v0.10/v0.11 files were retrieved, inspected, or checksummed. Those files remain a recovery target.

## 2. Chapter sequence and body-length screen

Fresh extraction of physical pages 16–99 found all 149 body headings for Chapters 7–155 exactly once. No missing or duplicate heading numbers were detected.

After excluding the institutional reference register and end matter, extracted chapter-body lengths are:
- Chapters 126–139: 90–154 words each.
- Chapter 140: approximately 437 words.
- Chapters 141–155: 167–217 words each.

These are editorial triage flags, not proof of truncation. Many are concise summaries and are not suitable as standalone operational procedures without further expansion and source comparison. Compare directly with v0.10/v0.11, including equations, figures, tables, assumptions, and safety qualifications.

## 3. Structural and layout status

- Recovery Edition 1.0: 102 physical pages, letter size.
- Original v0.1: 7 pages; previously verified 7/7 pixel-identical at 72 dpi to consolidated physical pages 8–14.
- Body headings 7–155: 149 unique headings; no missing or duplicate numbers.
- Physical page 2 source inventory remains malformed/clipped.
- Contents on physical pages 3–7 do not provide complete page-number navigation.
- PDF bookmarks/outline are absent.
- Pagination restarts after the facsimile.
- The earlier 29-URI audit checked destination accessibility, not technical claim support.

## 4. Editable derivative master

The v0.7 derivative had a stale header identifying it as version 0.2. The corrected derivative is v0.8. It remains a text-extracted derivative of Recovery Edition 1.0, not the recovered original authoring master. PDF extraction can lose layout, figures, tables, equations, symbols, and reading order.

## 5. Technical and operational acceptance

Archive-wide claim-to-source mapping remains incomplete. High-consequence material still requires claim-level source edition and jurisdiction checks, plus procedure-level review of assumptions, operating envelope, dependencies, competencies, tools/utilities, acceptance criteria, failure modes, hazards, engineering controls, PPE, stop-work criteria, emergency response, inspection, maintenance, and records.

No independent specialist validation or field validation has occurred.

## 6. Next actions and release gate

1. Locate and checksum standalone v0.10/v0.11 PDFs, if they exist in original storage or another Library location.
2. Compare Chapters 126–155 directly with those files and restore missing content or qualifications.
3. Locate full Batch 008/009 reports; retain Chapters 95–125 as reconstructed until stronger evidence exists.
4. Complete semantic/section comparison of Chapters 51–94, including non-text elements.
5. Expand technical claim-to-source mapping across high-consequence domains.
6. Complete manual operational and safety acceptance.
7. Repair page 2, create page-numbered contents/bookmarks, and normalize pagination.
8. Generate a new immutable cumulative edition only after editorial and technical-source gates pass.

**No replacement cumulative PDF was generated.** Recovery Edition 1.0 and original v0.1 remain immutable. Batch 012 — Thermal Engineering, Heat Transfer and Industrial Process Systems — remains on hold. Independent specialist validation has not occurred.

## 7. Baseline checksums

- Recovery Edition 1.0: `d9f296376f4efcd2df7f9b8aacdaebea3f94158b239c83108ab7c7b692340675`
- Original v0.1: `e93bb2661b2cf4f129c572948acf2685983c6911717c9ba069d685cbca228857`
