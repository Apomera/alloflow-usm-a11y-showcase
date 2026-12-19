# Data Dictionary: USM Portfolio Verification Artifacts (v1.1.0)

This repository publishes machine-readable, tamper-evident verification records covering all **358** primary University of Southern Maine (USM) accessibility remediation packages (**6,669** total source pages). All data files use UTF-8 without BOM and contain zero em-dashes.

## Primary Files
- `usm-portfolio-2026-12/usm_portfolio_audit_ledger.csv`: Flat RFC-4180 CSV ledger (358 data rows, 32 columns).
- `usm-portfolio-2026-12/usm_portfolio_manifest.json`: Structured JSON manifest (`schemaVersion: "1.1.0"`) containing portfolio totals, per-showcase rollups, the 11-document `-Accessible` filename baseline audit (416 -> 0 failed checks, 308,954 passed), and all 358 document objects.
- `usm-portfolio-2026-12/USM_Portfolio_Executive_Summary.pdf`: Two-page tagged PDF/UA-2 executive summary for email attachment (veraPDF 1.30.2: compliant, 0 failed checks, 24,077 passed checks).
- `usm-portfolio-2026-12/verapdf_batch_certificate.json`: Single-run fresh veraPDF 1.30.2 ISO 14289-2 (PDF/UA-2) verification certificate covering all 358 rebuilt PDFs (358/358 compliant, 0 failed checks, 618,266 passed rules, 23,070,899 passed checks).
- `usm-portfolio-2026-12/all_documents_index.html`: Zero-JavaScript complete 358-document master directory with priority slices (`11 -Accessible`, `31 Structured Reference Editions`, `9 scanned/visual transcriptions`).
- `usm-portfolio-2026-12/integrity_verification_report.json`: Automated structural integrity report verifying `118/118` DOCX, `118/118` EPUB, `119/119` MP3 (`28h 46m`, `578.4 MiB`), `358/358` clean primary HTML files, and `716/716` SHA-256 digests.
- `usm-portfolio-2026-12/SHA256SUMS.txt`: Standard `sha256sum -c` manifest containing **716** SHA-256 digests (358 remediated PDF/UA-2 rebuilds + 358 primary accessible HTML files).
- `usm-portfolio-2026-12/executive_analytics.html`: Print-ready zero-JavaScript brief with pure-CSS bar charts, top 12 logged ISO 14289-2 (PDF/UA-2) failure clauses, 11/11 `-Accessible` audit table, and printable human assistive-technology sign-off checklist.

## CSV Column Definitions (`usm_portfolio_audit_ledger.csv`)

| Column | Type | Description |
|---|---|---|
| `showcase` | string | Showcase directory key (`usm-aiir-2026-12`, `usm-cutler-2026-12`, `usm-operations-2026-12`). |
| `id` | string | Document folder identifier under `<showcase>/remediated_documents/<id>/`. |
| `title` | string | Normalized document title. |
| `office` | string | Originating USM/UMS office, department, institute, or publication venue. |
| `pages` | integer | Source PDF page or slide count (0 gaps; verified from JSON metadata or original PDF). |
| `sourceUrl` | string | Public URL of the original source PDF or webpage (0 blanks). |
| `sourceFile` | string | Basename extracted from `sourceUrl`. |
| `filenameClaimsAccessible` | boolean | `true` if `sourceFile` contains `accessible` (case-insensitive). |
| `baselineFailedChecks` | integer | Failed ISO 14289-2 (PDF/UA-2) checks reported by local veraPDF 1.30.2 on the original PDF. |
| `baselineFailedRules` | integer | Count of distinct PDF/UA-2 rules failed on the original PDF. |
| `rebuildCompliant` | boolean | `true` if the unsigned AlloFlow PDF/UA-2 rebuild passed veraPDF 1.30.2 `--flavour ua2`. |
| `rebuildFailedChecks` | integer | Failed PDF/UA-2 checks on `02_TAGGED_PDF_UA2_HELD_FOR_REVIEW.pdf` (0 across all 358 docs). |
| `rebuildPassedChecks` | integer | Passed PDF/UA-2 checks on `02_TAGGED_PDF_UA2_HELD_FOR_REVIEW.pdf` (ground-truth synced; sum = 23,070,899). |
| `mathMlAfCount` | integer | Embedded ISO 14289-2 MathML `/Formula /AF` streams (sum = 1,242). |
| `htmlMathCount` | integer | Inline `<math>` elements in the primary accessible HTML (sum = 1,242). |
| `nemethBlocks` | integer | Nemeth Braille math expressions (`_% ... _:`) verified in the `.brf` file (sum = 1,259; includes 17 companion expressions). |
| `spotlightCount` | integer | Count of alternative-format files present (`.docx`, `.epub`, `.md`, `.brf`, full-doc `.mp3`). |
| `hasDocx` | boolean | `true` if `06_ACCESSIBLE_WORD_OMML.docx` is present and passes ZIP CRC + `word/document.xml` validation. |
| `hasEpub` | boolean | `true` if `07_ACCESSIBLE_EPUB3_MATHML.epub` is present and passes ZIP CRC + `mimetype` + `META-INF/container.xml` validation. |
| `hasMd` | boolean | `true` if `08_ACCESSIBLE_MARKDOWN.md` is present (UTF-8, 0 em-dashes). |
| `hasBrf` | boolean | `true` if a 7-bit ASCII, <= 40-column CRLF `.brf` Braille draft is present. |
| `hasAudio` | boolean | `true` if full-document `10_FULL_AUDIO_PIPER_TTS.mp3` (< 22 MiB) is present. |
| `audioDurationSec` | integer | Exact full-document MP3 duration in seconds via `ffprobe`. |
| `audioDuration` | string | Formatted duration (`MM:SS` or `H:MM:SS`). |
| `axeDesktopViolations` | integer | Desktop (1280px) `axe-core` WCAG 2.2 AA violation count (0 across all 350 docs). |
| `axeMobile320Violations` | integer | Mobile (320px) `axe-core` WCAG 2.2 AA violation count (0 across all 350 docs). |
| `overflow320Px` | integer | Horizontal overflow in pixels at 320px viewport width (0 across all 350 docs). |
| `stage1Fails` | integer | Failures from AlloFlow Stage 1 Comprehensive QA (0 across all 350 docs). |
| `stage2Fails` | integer | Failures from AlloFlow Stage 2 Chromium AXTree Speech Dry-Run (0 across all 350 docs). |
| `pdfSha256` | string | Lowercase hex SHA-256 digest of `02_TAGGED_PDF_UA2_HELD_FOR_REVIEW.pdf`. |
| `htmlSha256` | string | Lowercase hex SHA-256 digest of the primary accessible HTML file. |
| `disclosures` | string | Semicolon-delimited disclosure flags (see enum below). |

## Disclosure Enum Values
- `unsigned_held_for_human_review`: All PDF/UA-2 rebuilds are intentionally unsigned working drafts requiring human assistive-technology review before release.
- `structured_reference_edition`: Used for lengthy reports (> 50 source pages) or dense appendices where the accessible HTML provides a complete structured navigation/synthesis edition alongside the preserved original source PDF.
- `visual_or_scanned_transcription`: Indicates content derived from image-based scans or screenshot-heavy tutorials.
- `source_filename_claims_accessible_failed_ua2_baseline`: Source PDF filename contained `accessible` / `Accessible` yet failed baseline veraPDF PDF/UA-2 validation.

## Local Verification Commands

Verify checksums from the repository root (POSIX / Git Bash):
```bash
sha256sum -c usm-portfolio-2026-12/SHA256SUMS.txt
```

Verify a single remediated PDF with local veraPDF (ISO 14289-2 / PDF/UA-2):
```bash
verapdf --flavour ua2 --format json usm-aiir-2026-12/remediated_documents/mansouri_mir_monograph/02_TAGGED_PDF_UA2_HELD_FOR_REVIEW.pdf
```

## Audio Excerpts vs. Full-Document Narrations
- **111 full-document narrations** use the filename `10_FULL_AUDIO_PIPER_TTS.mp3` (local Piper TTS `en_US-amy-medium`, 22,050 Hz mono MP3).
- **4 executive audio summary excerpts** (`mansouri_amr_survey`, `mansouri_arqmath2_2021`, `mansouri_arqmath3_2022`, `mansouri_mir_monograph`) use the filename `10_AUDIO_SUMMARY_EXCERPT_PIPER_TTS.mp3` because full-length audio for those long monographs exceeds 22 MiB even at 32 kbps mono (Cloudflare Pages enforces a 25 MiB per-file limit).
- **1 portfolio executive audio briefing** lives at `usm-portfolio-2026-12/00_EXECUTIVE_AUDIO_BRIEF.mp3` (with verbatim WCAG 1.2.1 `<details>` transcript).
- **3 per-showcase audio briefings** live at `usm-aiir-2026-12/00_SHOWCASE_AUDIO_BRIEF.mp3`, `usm-cutler-2026-12/00_SHOWCASE_AUDIO_BRIEF.mp3`, and `usm-operations-2026-12/00_SHOWCASE_AUDIO_BRIEF.mp3` (each with verbatim WCAG 1.2.1 `<details>` transcript).
