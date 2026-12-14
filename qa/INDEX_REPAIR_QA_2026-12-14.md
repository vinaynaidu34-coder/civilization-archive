# ICA — Index Repair and Chapter-Sequence Audit

**Date:** 2026-12-14  
**Baseline:** Consolidated Recovery Edition 1.0 (102 physical pages)  
**Disposition:** Index corrected; publication approval remains withheld.

## Findings

The GitHub `indexes/MASTER_INDEX.json` was populated with `title: null` for all 155 chapter positions despite the PDF containing a complete chapter-title index on physical pages 3–7. This was a real metadata defect. The index has now been rebuilt from those five pages.

- 155/155 chapter titles extracted.
- 155/155 chapter numbers unique and sequential from 1 through 155.
- Body heading scan for Chapters 7–155: 149 occurrences; missing: none; duplicates: none.
- Original Chapters 1–6 remain represented by the preserved v0.1 facsimile, not separate re-authored body chapters.

## Correct provenance treatment

- 1–6: original facsimile.
- 7–50: reconstructed. Historical batch reports support topic/scope, but one-to-one original chapter manuscripts are not established.
- 51–94: recovered conversation text with preliminary normalized visible-text matching. This is not semantic, technical, or safety validation.
- 95–125: reconstructed from chapter maps; full original batch manuscripts not located.
- 126–155: text recovered from generated v0.10/v0.11 PDFs; not original editable manuscripts.

## Confirmed editorial defects still open

1. Physical page 2 source inventory has clipped/colliding cells.
2. PDF has no bookmarks/document outline.
3. Contents has no page-number navigation.
4. Printed pagination restarts after the original facsimile.
5. Technical claims have not been mapped systematically to supporting passages in authoritative sources.
6. Operational and safety completeness has not been assessed systematically for all chapters.
7. Full reports/source PDFs for Batches 008–011 are not present in the currently available Library source set; only chapter maps are available for 008–009.

## Limitation and release decision

This run repairs the cumulative machine-readable index and verifies chapter-title numbering. It does not repair the PDF itself, establish source completeness, validate engineering claims, or authorize Batch 012. No new cumulative PDF was generated because the publication gates remain open. Recovery Edition 1.0 and v0.1 remain immutable.
