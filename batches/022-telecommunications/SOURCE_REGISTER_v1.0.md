# Batch 022 — Source Register
**Date:** 2027-01-02  
**Provenance:** NEW_AUTHORED. References support technical framing; they do not certify every implementation.

| ID | Source | Topic | URL | Limitations |
|---|---|---|---|---|
| S01 | Shannon, 1948 | Information theory, entropy and channel capacity | https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf | Foundational theoretical model; not a field-performance guarantee. |
| S02 | ITU-T Recommendations | Telecom, radio, network and data-centre standards | https://www.itu.int/rec/T-REC/en | Use the current applicable recommendation and national rules. |
| S03 | IETF RFC Editor | Internet protocols and standards | https://www.rfc-editor.org/ | Check current status, updates and obsoleting RFCs. |
| S04 | IETF RFC 4271 | BGP-4 | https://www.rfc-editor.org/rfc/rfc4271 | Base protocol specification; operational security guidance also needed. |
| S05 | IETF RFC 9293 | TCP | https://www.rfc-editor.org/rfc/rfc9293 | Protocol specification; does not prescribe all implementation behavior. |
| S06 | IETF RFC 9000 | QUIC | https://www.rfc-editor.org/rfc/rfc9000 | Protocol specification; implementation and deployment considerations vary. |
| S07 | IEEE 802.3 | Ethernet | https://standards.ieee.org/standard/802_3-2022.html | Full standard may require licensed access; check latest revision. |
| S08 | NIST CSF 2.0 | Cybersecurity governance and risk | https://www.nist.gov/cyberframework | Framework, not a complete control catalogue or compliance certification. |
| S09 | NIST FIPS 203 | ML-KEM | https://csrc.nist.gov/pubs/fips/203/final | Use current errata and implementation guidance. |
| S10 | NIST FIPS 204 | ML-DSA | https://csrc.nist.gov/pubs/fips/204/final | Use current errata and implementation guidance. |
| S11 | NIST FIPS 205 | SLH-DSA | https://csrc.nist.gov/pubs/fips/205/final | Use current errata and implementation guidance. |
| S12 | NISTIR 8547 | PQC transition planning, Oct. 27, 2026 | https://doi.org/10.6028/NIST.IR.8547 | Transition report; subsequent updates may supersede schedules. |
| S13 | NIST CSRC | Accelerated algorithm transition timelines, Dec. 30, 2026 | https://csrc.nist.gov/news/2026/accelerating-cryptographic-algorithm-transition | Current U.S. government update; verify current status before compliance use. |
| S14 | NIST | USG follow-up PQC statement, Dec. 30, 2026 | https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography | U.S. government position; not universal law for all systems. |
| S15 | ITU-T L.1313 work item | Energy-efficient data storage, consented Oct. 29, 2026 | https://www.itu.int/itu-t/workprog/wp_item.aspx?isn=22373 | Work-programme record; check publication status and final text. |
| S16 | ITU-T Y.Sup.114 | Cloud network infrastructure, agreed Oct. 19, 2026 | https://www.itu.int/itu-t/workprog/wp_item.aspx?isn=23640 | Work-programme record; consult the final supplement when published. |
| S17 | Uptime Institute | Data-centre resilience and operations | https://uptimeinstitute.com/ | Industry reference; specific standards and tier claims require detail. |
| S18 | CISA | Critical infrastructure cybersecurity | https://www.cisa.gov/cross-sector-cybersecurity-performance-goals | U.S. institutional guidance; adapt to jurisdiction and sector. |

## Claim mapping
- Entropy, capacity and communications model: S01–S02.
- Internet protocol, routing and transport: S03–S07.
- Cybersecurity and critical communications: S08, S18.
- PQC standards and migration: S09–S14.
- Cloud networking and data-centre energy: S02, S15–S17.

## Evidence gaps
No vendor-specific performance, availability, coverage, energy-efficiency or safety claims are made. Radio planning, fibre engineering, data-centre design, cryptographic migration and critical-communications deployment require current product data, jurisdictional requirements and qualified review. The source register is an institutional bibliography, not exhaustive line-by-line proof for every paragraph.