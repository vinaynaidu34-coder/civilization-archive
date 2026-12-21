# Intelligent Civilization Archive — Recovery QA, 21 December 2026

**Disposition: NOT APPROVED FOR FINAL PUBLICATION. Batch 012 remains on hold.**

## Candidate 1.2
A 108-page QC working candidate was generated from the actual Library copy of Recovery Edition 1.1. Recovery Edition 1.0 and original v0.1 remain immutable.

- 155/155 numbered chapter headings; no missing or duplicate headings.
- 155/155 contents page references match actual chapter heading pages.
- 155/155 PDF bookmarks match actual physical chapter pages.
- 7/7 original v0.1 facsimile pages pixel-identical at 72 dpi.
- 34 URI annotations / 32 unique destinations.
- SHA-256: `e111b1507003ae8421a06ccfdf15011dbbbf782abc5fb1e7ef75fcbaa5984668`

## Bookmark correction
The December 19 candidate 1.1 bookmark destinations were one page early. The local December 20 candidate 1.1.1 destinations were one page late. The previous claim that 1.1.1 had fixed the bookmarks is withdrawn. Candidate 1.2 uses actual physical page numbers and passes 155/155.

## Provenance
- Chapters 1–6: original v0.1 facsimile.
- Chapters 7–50: reconstructed; batch report/topic evidence does not establish one-to-one original chapter text.
- Chapters 51–94: recovered conversation text; 44/44 normalized visible-text comparisons pass preliminarily (minimum sequence similarity 0.96; visible-token ratio 0.923–1.019). This is not semantic, technical, figure/table/equation or safety validation.
- Chapters 95–125: reconstructed; Batch 008/009 full source manuscripts not located.
- Chapters 126–155: recovered text attributed in Recovery Edition 1.0 to generated v0.10/v0.11; standalone upstream files not independently re-inspected.

## Operational completeness screen
A keyword-indicator screen of 149 chapter bodies found explicit indicators in: practical procedure 90/149; dependencies 48/149; failure modes 109/149; safety 70/149; uncertainty 48/149; per-chapter reference headings 7/149. This is triage, not proof of absence. Manual chapter-level review remains required.

## Technical sources
The 29 baseline URI destinations were audited on 13 December with no confirmed dead links. Candidate 1.1/1.2 adds three unique destinations: NIST TN 1297 and ASHRAE Handbook Chapter 47 were readable; the NFPA 70E official page resolved but returned no readable page text. Claim-level mapping remains incomplete.

## Remaining gates
Locate v0.10/v0.11 and Batch 008/009 source artifacts; maintain reconstructed labels for unsupported chapters; map technical claims to exact current primary/institutional passages; manually review safety, dependencies, failure modes, uncertainty, procedures and stop-work criteria; inspect figures/tables/equations; obtain specialist review where warranted. No independent specialist validation has occurred.

Candidate PDF is preserved in the ChatGPT Library under `/Intelligent Civilization Archive/Candidate Editions/`. It is not uploaded as a binary to GitHub.


## Technical-source mapping correction — 21 December 2026

The prior 19 December pilot page 104 incorrectly assigned NIST TN 1297 to Chapter 27, NFPA 70E to Chapter 131, and ASHRAE Chapter 47 to Chapter 147. These mappings are withdrawn. NIST TN 1297 supports Chapter 3 (Measurement, standards, and metrology). ASHRAE Chapter 47 is a limited supplementary source for heat-exchanger examples within Chapter 27 (Thermal physics), not Chapter 147 (Thermo-mechanical systems and heat engines). NFPA 70E is workplace electrical safe-work guidance; it does not substantiate protection-relaying design in Chapter 131 or grounding design in Chapter 137. The historical page is retained but visibly marked superseded in candidate 1.2.

Updated candidate SHA-256: `9228bfe1951563f29eeff65e0e0702f521a204a3abf1b8ab86a2703d30638d21`.
