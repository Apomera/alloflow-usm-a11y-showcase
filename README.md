# University of Southern Maine (USM) Accessibility Remediation Portfolio

Standalone static Cloudflare Pages deployment of **350 independently verified 0-failure ISO 14289-2 (PDF/UA-2) and WCAG 2.2 AA HTML** working drafts (**6,276 total source pages**, **445,504 -> 0 failed veraPDF checks**, **17,798,703 passed checks**, **1,242 MathML `/Formula /AF` streams**) plus **558 spotlight multi-format exports across 113 flagship documents** (**100% [59/59] of AIIR Lab / CS / Math docs** and **100% [68/68] of all math-containing docs across the entire portfolio**; Word OMML `.docx`, EPUB 3 MathML `.epub`, Markdown `.md`, Nemeth/Grade-1 Braille `.brf` with **1,259 exact SRE 4.1.5 Nemeth blocks and 0 fallbacks**, and **111 `ffprobe`-verified mono MP3 tracks totaling 26h 15m**: 106 full-document narrations, 4 abstract/overview summary excerpts, and a 3:30 Executive Audio Briefing), built with AlloFlow (GNU AGPL v3):

- **USM Executive Portfolio Hub (350 docs, 6,276 source pages, 558 spotlight exports, 3:30 Executive Audio Briefing, 6 Back-to-Top links):** `/` (and `/usm-portfolio-2026-12/`)
- **Executive Verification Brief & ISO 14289-2 Defect-Clause Analytics (pure HTML/CSS bar charts, top 12 logged PDF/UA-2 clauses across 163,878 failures, 10/10 `-Accessible` audit, printable human sign-off checklist):** `/usm-portfolio-2026-12/executive_analytics.html`
- **Master STEM & Math Accessibility Catalog (all 68 formula-bearing docs ranked by equation count, 1,242 MathML `/AF`, 1,259 Nemeth blocks, direct HTML/PDF/DOCX/EPUB/BRF/MP3 links):** `/usm-portfolio-2026-12/stem_math_index.html`
- **USM AIIR Lab & CS/STEM Showcase (59 docs, 1,887 source pages, 3,821,489 passed checks, 291 spotlight exports, 59/59 playable audio [55 full-doc + 4 summary excerpts]):** `/usm-aiir-2026-12/`
- **USM Catherine Cutler Institute & MRHRC Showcase (80 docs, 2,015 source pages, 7,022,311 passed checks, 79 spotlight exports across 16 flagship docs [100% of Cutler math docs], 5h 15m Piper TTS audio across 15 players):** `/usm-cutler-2026-12/`
- **USM Public Operations, Academic Schools, Safety, Accreditation & Transfer Showcase (211 docs, 2,374 source pages, 6,954,903 passed checks, 188 spotlight exports across 38 flagship docs [100% of Operations math docs], 5h 48m Piper TTS audio across 36 players, incl. 10/10 `-Accessible` Baseline Audit):** `/usm-operations-2026-12/`
- **USM General Review Kit (4 docs + 118-field AcroForm, cross-linked & em-dash-free):** `/usm-2026-12/`

### Open-Science Documentation & Tamper-Evident Artifacts (v1.1.0, Zero Gaps)
- Data dictionary & verification guide: [DATA_DICTIONARY.md](./DATA_DICTIONARY.md)
- GitHub-native citation metadata: [CITATION.cff](./CITATION.cff)
- Audit ledger CSV (350 rows, 191.9 KiB, includes `pdfSha256` and `htmlSha256`): `/usm-portfolio-2026-12/usm_portfolio_audit_ledger.csv`
- Portfolio manifest JSON (350 docs, 637.3 KiB, normalized across all 34 historical schemas): `/usm-portfolio-2026-12/usm_portfolio_manifest.json`
- Standard `sha256sum -c` manifest (700 hashes, 108.3 KiB, **700/700 verified**): `/usm-portfolio-2026-12/SHA256SUMS.txt`
- Executive Audio Briefing (3:30, 1.20 MiB): `/usm-portfolio-2026-12/00_EXECUTIVE_AUDIO_BRIEF.mp3`

### Structural Integrity Checks Verified (Waves 16-17)
- `DOCX`: **113/113** valid ZIP CRC + `[Content_Types].xml` + well-formed `word/document.xml`
- `EPUB`: **113/113** valid ZIP CRC + `application/epub+zip` mimetype + well-formed `META-INF/container.xml`
- `MP3`: **111/111** `ffprobe`-verified mono 22,050 Hz streams (**26h 15m**, `526.6 MiB`, `0` corrupt/truncated, all `< 22 MiB`)
- `SHA256SUMS.txt`: **700/700** exact disk SHA-256 matches
- All 7 showcase pages (5 byte-identical pairs + analytics brief + Master STEM catalog): `0` desktop & `0` 320 px `axe-core` WCAG 2.2 AA violations, `0 px` horizontal overflow at 320 px, `0f/0w` Stage 1 & Stage 2 QA, `0` `<script>` tags, `0` em-dashes, `0` `"offline"` claims

All packages are unsigned working drafts held for human assistive-technology review.
