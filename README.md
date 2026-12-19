# University of Southern Maine (USM) Accessibility Remediation Portfolio

Standalone static Cloudflare Pages deployment of **358 independently verified 0-failure ISO 14289-2 (PDF/UA-2) and WCAG 2.2 AA HTML** working drafts (**6,669 total source pages**, **556,524 -> 0 failed veraPDF checks**, **23,071,445 passed checks**, **618,266 passed rules**, **1,242 MathML `/Formula /AF` streams**) plus **583 spotlight multi-format exports across 118 flagship documents** (**100% [59/59] of AIIR Lab / CS / Math docs** and **100% [68/68] of all math-containing docs across the entire portfolio**; Word OMML `.docx`, EPUB 3 MathML `.epub`, Markdown `.md`, Nemeth/Grade-1 Braille `.brf` with **1,259 exact SRE 4.1.5 Nemeth blocks and 0 fallbacks**, and **119 `ffprobe`-verified mono MP3 tracks**: 111 full-document narrations, 4 abstract/overview summary excerpts, and 4 narrated executive/showcase audio briefings with verbatim WCAG 1.2.1 transcripts), built with AlloFlow (GNU AGPL v3):

- **USM Executive Portfolio Hub (358 docs, 6,669 source pages, 583 spotlight exports, 2:13 Executive Audio Briefing + verbatim transcript):** `/` (and `/usm-portfolio-2026-12/`)
- **Attachable 2-Page Executive Summary PDF (PDF/UA-2 verified, 124 KiB):** `/usm-portfolio-2026-12/USM_Portfolio_Executive_Summary.pdf`
- **Executive Verification Brief & ISO 14289-2 Defect-Clause Analytics (pure HTML/CSS bar charts, top 12 logged PDF/UA-2 clauses, 11/11 `-Accessible` audit, Executive Audio Briefing + transcript, printable human sign-off checklist):** `/usm-portfolio-2026-12/executive_analytics.html`
- **Master STEM & Math Accessibility Catalog (all 68 formula-bearing docs ranked by equation count, 1,242 MathML `/AF`, 1,259 Nemeth blocks, direct HTML/PDF/DOCX/EPUB/BRF/MP3 links):** `/usm-portfolio-2026-12/stem_math_index.html`
- **Complete 358-Document Master Directory (zero-JS scannable index of all 358 docs with priority slices for 11 `-Accessible` failures, 31 Structured Reference Editions, and 9 scanned/visual transcriptions):** `/usm-portfolio-2026-12/all_documents_index.html`
- **USM AIIR Lab & CS/STEM Showcase (59 docs, 1,887 source pages, 3,822,682 passed checks, 291 spotlight exports, 59/59 playable audio [55 full-doc + 4 summary excerpts] + 1:45 showcase briefing):** `/usm-aiir-2026-12/`
- **USM Catherine Cutler Institute & MRHRC Showcase (88 docs, 2,408 source pages, 12,293,844 passed checks, incl. all 3 CAH Financial Indicators State Medians years 2021-2023, 104 spotlight exports across 21 flagship docs [100% of Cutler math docs], 7h 42m Piper TTS audio across 20 players + 1:37 showcase briefing):** `/usm-cutler-2026-12/`
- **USM Public Operations, Academic Schools, Safety, Accreditation & Transfer Showcase (211 docs, 2,374 source pages, 6,954,919 passed checks, 188 spotlight exports across 38 flagship docs [100% of Operations math docs], 5h 48m Piper TTS audio across 36 players, incl. 11/11 `-Accessible` Baseline Audit [416 -> 0] + 1:39 showcase briefing):** `/usm-operations-2026-12/`
- **USM General Review Kit (4 docs + 118-field AcroForm, cross-linked & em-dash-free):** `/usm-2026-12/`

### Open-Science Documentation & Tamper-Evident Artifacts (v1.1.0, Zero Drift)
- Data dictionary & verification guide: [DATA_DICTIONARY.md](./DATA_DICTIONARY.md)
- GitHub-native citation metadata: [CITATION.cff](./CITATION.cff)
- Single-run veraPDF 1.30.2 batch certificate (358/358 compliant, 0 failed, **23,071,445 passed**, **618,266 rules passed**): `/usm-portfolio-2026-12/verapdf_batch_certificate.json`
- Audit ledger CSV (358 rows, 196.7 KiB, includes `pdfSha256` and `htmlSha256`): `/usm-portfolio-2026-12/usm_portfolio_audit_ledger.csv`
- Portfolio manifest JSON (358 docs, 652.0 KiB, normalized across all 34 historical schemas): `/usm-portfolio-2026-12/usm_portfolio_manifest.json`
- Structural integrity verification report (`118/118` DOCX, `118/118` EPUB, `119/119` MP3 `28h 46m` / `578.4 MiB`, `358/358` clean HTML, `716/716` SHA-256): `/usm-portfolio-2026-12/integrity_verification_report.json`
- Standard `sha256sum -c` manifest (716 hashes, 110.8 KiB, **716/716 verified**): `/usm-portfolio-2026-12/SHA256SUMS.txt`
- Narrated Executive Audio Briefing (2:13, 0.76 MiB, with verbatim WCAG 1.2.1 transcript): `/usm-portfolio-2026-12/00_EXECUTIVE_AUDIO_BRIEF.mp3`

### Structural Integrity Checks Verified (Waves 16-22)
- **veraPDF 1.30.2 PDF/UA-2 (fresh batch certificate, Waves 18 & 20):** **358/358** compliant, **0** failed checks, **0** failed rules, **23,071,445** passed checks, **618,266** passed rules (0 count drift across all 358 docs)
- `-Accessible` filename baseline audit: **11/11** failed baseline ISO 14289-2 (**416 -> 0** failed checks, **308,954** passed after clean rebuild, incl. `usm_ops_53`)
- `HTML`: **358/358** clean primary accessible HTMLs (`0` BOM, `0` em-dash, `0` `<script>`)
- `DOCX`: **118/118** valid ZIP CRC + `[Content_Types].xml` + well-formed `word/document.xml`
- `EPUB`: **118/118** valid ZIP CRC + `application/epub+zip` mimetype + well-formed `META-INF/container.xml`
- `MP3`: **119/119** `ffprobe`-verified mono 22,050 Hz streams (111 full-doc + 4 excerpts + 4 narrated executive/showcase briefings; **28h 46m**, **578.4 MiB**, all `< 22 MiB`)
- `SHA256SUMS.txt`: **716/716** exact disk SHA-256 matches
- All 9 showcase views: `0` desktop & `0` 320 px `axe-core` WCAG 2.2 AA violations, `0 px` horizontal overflow at 320 px, `0` `<script>` tags, `0` em-dashes, local-first engine disclosures throughout

All packages are unsigned working drafts held for human assistive-technology review.
