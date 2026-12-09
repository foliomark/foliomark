# Changelog

## 2026-12-09 — 7-Language Localization & Engine Hardening (Web Suite Live)
- **Full 7-Language Web Experience (`en`, `zh`, `zh-tw`, `ja`, `ko`, `es`, `de`)**:
  - Localized landing pages (`/zh/`, `/zh-tw/`, `/ja/`, `/ko/`, `/es/`, `/de/`) with 12 native proof screenshots and 12 WPS/Office-verified downloadable `.docx` / `.xlsx` sample files.
  - Localized topbar UI switcher, dynamic stats/quota pills, handoff links (`?lang=`), live TOC headings, and native starter samples across all 4 web tools (`/convert/`, `/tables/`, `/mindmap/`, `/clean/`).
- **Multilingual Export Engine Upgrades**:
  - **Word `.docx`**: Script-aware native East-Asia fonts & OOXML `<w:lang>` tags (`Yu Mincho`/`Yu Gothic` + `ja-JP`, `Batang`/`Malgun Gothic` + `ko-KR`, `PMingLiU`/`Microsoft JhengHei` + `zh-TW`), Korean Hangul visual table column width calibration, Kana/Hangul currency-vs-math guard, and CJK/European punctuation-adjacent italic cleanup.
  - **Excel `.xlsx` & CSV**: Native `₩` and `NT$` currency formatting, fullwidth `￥` normalization, German/Spanish postfix `€` (`14,99 €`, `1.250,50 €`, `-420,00 €`), European comma decimals/percentages, semicolon CSV support, and localized Totals row labels (`合计` / `合計` / `합계` / `Total` / `Summe`).
  - **AI Text Cleaner**: German paired low quotes (`„`/`‚`), Japanese double em-dash (`——`), and 7-language AI sign-off stripping.
  - **Mind Map Studio**: Latin-extended atomic word wrapping (`äöüßñáéíóú`), German closing quote spacing preservation, and script-aware native CJK font stacks.

## 2026-12-09 — Extension `v2.1.1` Submitted (Chrome Web Store & Microsoft Edge Add-ons)
- Submitted `v2.1.1` package to Chrome Web Store (pending review; `v2.1.0` currently live) and Microsoft Edge Add-ons (initial review).
- Synced multilingual engine fixes internally for upcoming `v2.1.2` once `v2.1.1` clears store review.

## 2026-12-05 — Extension `v2.1.0` Live on Chrome Web Store
- Full-screen Mind Map Studio (4 themes, Balanced/Right layouts, PNG, SVG, XMind `.mm`, OPML, Obsidian `.canvas`, interactive HTML).
- Native OOXML `<m:oMath>` equations and `\ce{...}` chemistry support in Word `.docx`, plus MathML Print PDF, Anki Flashcards CSV, Quiz, Audio `.m4a`, Data Tables, and Batch ZIP.
