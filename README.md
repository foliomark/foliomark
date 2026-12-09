<p align="center">
  <img src="assets/og-cover.png" alt="FolioMark — Local-First AI Document Suite" width="760" />
</p>

<h1 align="center">FolioMark</h1>

<p align="center">
  <strong>100% Local-First AI-to-Word (.docx), AI-to-Excel (.xlsx), Mind Map Studio &amp; AI Text Cleaner</strong><br/>
  Zero document uploads · No account required · Native editable Office Math (OMML) &amp; live Excel formulas
</p>

<p align="center">
  <a href="https://getfoliomark.com/"><img src="https://img.shields.io/badge/Live_Web_Suite-getfoliomark.com-0D9488?style=for-the-badge" alt="Live Web Suite" /></a>
  <a href="https://chromewebstore.google.com/detail/foliomark/pnceclifmdhmhjlgcmjbdmndedncdcdl"><img src="https://img.shields.io/badge/Chrome_Web_Store-Install_Free-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store" /></a>
  <img src="https://img.shields.io/badge/Privacy-0_Bytes_Uploaded-16A34A?style=for-the-badge" alt="0 Bytes Uploaded" />
  <img src="https://img.shields.io/badge/Languages-7_Locales-6D28D9?style=for-the-badge" alt="7 Languages" />
</p>

<p align="center">
  <a href="https://getfoliomark.com/">English</a> ·
  <a href="https://getfoliomark.com/zh/">简体中文</a> ·
  <a href="https://getfoliomark.com/zh-tw/">繁體中文</a> ·
  <a href="https://getfoliomark.com/ja/">日本語</a> ·
  <a href="https://getfoliomark.com/ko/">한국어</a> ·
  <a href="https://getfoliomark.com/es/">Español</a> ·
  <a href="https://getfoliomark.com/de/">Deutsch</a>
</p>

---

## Why FolioMark?

Copying research notes, equations, or financial tables from **ChatGPT, DeepSeek R1, Claude, Gemini, or Google NotebookLM** into Microsoft Word or Excel usually breaks:

- LaTeX formulas (`$...$`, `\[...\]`, `\ce{...}`) paste as raw code or duplicated text instead of **editable Word equations**.
- `<think>` reasoning blocks, citation chips (`[1][2]`), and hidden Unicode watermarks (`U+200B`, `U+202F`) pollute pasted documents.
- AI Markdown tables lose numeric types, drop leading zeros (`00142` → `142`), break European comma decimals (`1.250,50 €`), and lack real `=SUM()` / `=AVERAGE()` formulas.
- Cloud converters require uploading confidential theses, legal memos, or client spreadsheets to third-party servers.

**FolioMark compiles everything 100% locally inside your browser tab**—zero files or document text ever leave your device.

---

## 4 Local Web Apps + Browser Extension

| Tool | Direct Link | What It Does Locally | Free Tier |
| :--- | :--- | :--- | :--- |
| **AI → Word (`.docx`) & Math PDF** | [getfoliomark.com/convert/](https://getfoliomark.com/convert/) | Converts ChatGPT / DeepSeek / Claude / NotebookLM Markdown & HTML into native OOXML `.docx` with editable `<m:oMath>` equations, `\ce{...}` chemistry, tables, TOC, and clean MathML PDF. | 3 exports / day |
| **AI Tables → Excel (`.xlsx`) & CSV** | [getfoliomark.com/tables/](https://getfoliomark.com/tables/) | Extracts Markdown/HTML/CSV/TSV tables into styled `.xlsx` workbooks with typed currency (`$` `¥` `₩` `NT$` `€`), protected leading zeros & 18-digit IDs, inline editing, BOM CSV, and live `=SUM()` / `=AVERAGE()` rows. | 3 `.xlsx` / day + unlimited Copy/CSV |
| **AI Outline → Mind Map Studio** | [getfoliomark.com/mindmap/](https://getfoliomark.com/mindmap/) | Turns Markdown outlines into widescreen 4K mind maps with 4 studio themes, Balanced & Right layouts, instant pan/zoom, and PNG, SVG, XMind `.mm`, OPML, Obsidian `.canvas`, and interactive HTML export. | 3 PNG/SVG / day |
| **AI Text Cleaner & Unicode X-Ray** | [getfoliomark.com/clean/](https://getfoliomark.com/clean/) | Reveals and strips invisible Unicode (`U+200B`, `U+202F`, NBSP), `<think>` blocks, citations, raw `**asterisks**`, em-dashes, and AI sign-offs with live Word Diff & zero-gray-background Rich Copy. | **Unlimited Free** |
| **Chrome / Edge Extension** | [Chrome Web Store](https://chromewebstore.google.com/detail/foliomark/pnceclifmdhmhjlgcmjbdmndedncdcdl) | 1-click export inside Google NotebookLM & Gemini Notebook: Markdown, native Word `.docx`, MathML PDF, Mind Map Studio, Anki Flashcards CSV, Quiz, Audio `.m4a`, Data Tables, and Batch ZIP. | Unlimited Copy MD & Ivory Mind Maps + 2 daily exports + Pro format trials |

---

## Real Output Proof (Native Word OMML & Excel Formulas)

### 1. Native Editable Word Equations & Chemistry (`.docx`)
<p align="center">
  <img src="assets/proof-en-math-chem.webp" alt="Native Word OMML math and mhchem chemistry output" width="760" />
</p>

### 2. Multi-Sheet Excel Workbooks with Typed Currencies, Protected Leading Zeros & Live `=SUM()`
<p align="center">
  <img src="assets/proof-en-excel.webp" alt="Multi-sheet Excel workbook with live SUM formulas and leading-zero protection" width="760" />
</p>

### 3. Script-Aware Multilingual Output (Native CJK & European Fonts/Locales)
Automatically applies native Word typography & OOXML `<w:lang>` tags (`Yu Mincho` / `Yu Gothic` for Japanese, `Batang` / `Malgun Gothic` for Korean, `PMingLiU` / `Microsoft JhengHei` for Traditional Chinese, `SimSun` for Simplified Chinese, plus German/Spanish European comma-decimal & postfix `€` Excel parsing):

| Localized Word (Japanese) | Localized Excel (German Postfix `€` & Comma Decimals) |
| :---: | :---: |
| <img src="assets/proof-ja-docx.webp" alt="Japanese native Word output" width="380" /> | <img src="assets/proof-de-xlsx.webp" alt="German native Excel output" width="380" /> |

---

## Verify Real Output Files Yourself

Download these locally generated `.docx` and `.xlsx` files directly from this repository and open them in Microsoft Word, Excel, WPS Office, or LibreOffice:

| Language / Scenario | Word `.docx` Sample | Excel `.xlsx` Sample |
| :--- | :--- | :--- |
| **English — STEM Math & Chemistry** | [`foliomark-sample-stem-math.docx`](samples/foliomark-sample-stem-math.docx) | [`foliomark-sample-multisheet.xlsx`](samples/foliomark-sample-multisheet.xlsx) |
| **English — 10-Column Wide Table** | [`foliomark-sample-10col-table.docx`](samples/foliomark-sample-10col-table.docx) | — |
| **简体中文 (Simplified Chinese)** | [`foliomark-sample-zh.docx`](samples/foliomark-sample-zh.docx) | [`foliomark-sample-zh.xlsx`](samples/foliomark-sample-zh.xlsx) |
| **繁體中文 (Traditional Chinese)** | [`foliomark-sample-zh-tw.docx`](samples/foliomark-sample-zh-tw.docx) | [`foliomark-sample-zh-tw.xlsx`](samples/foliomark-sample-zh-tw.xlsx) |
| **日本語 (Japanese)** | [`foliomark-sample-ja.docx`](samples/foliomark-sample-ja.docx) | [`foliomark-sample-ja.xlsx`](samples/foliomark-sample-ja.xlsx) |
| **한국어 (Korean)** | [`foliomark-sample-ko.docx`](samples/foliomark-sample-ko.docx) | [`foliomark-sample-ko.xlsx`](samples/foliomark-sample-ko.xlsx) |
| **Español (Spanish)** | [`foliomark-sample-es.docx`](samples/foliomark-sample-es.docx) | [`foliomark-sample-es.xlsx`](samples/foliomark-sample-es.xlsx) |
| **Deutsch (German)** | [`foliomark-sample-de.docx`](samples/foliomark-sample-de.docx) | [`foliomark-sample-de.xlsx`](samples/foliomark-sample-de.xlsx) |

---

## Privacy & Zero-Upload Architecture

- **100% Client-Side Conversion:** All Markdown parsing, LaTeX-to-OMML compilation, `.docx` / `.xlsx` ZIP packaging (`fflate`), SVG/PNG mind map rendering, and Unicode cleaning execute strictly in your browser.
- **Zero Document Network Requests:** Open DevTools → Network while exporting; you will see **0 bytes of document content** leave your machine.
- **Optional Pro Key Verification Only:** Network calls happen only if you explicitly activate an optional Pro license key. See [`PRIVACY.md`](PRIVACY.md) and [getfoliomark.com/privacy](https://getfoliomark.com/privacy).

---

## Transparent Pricing (Zero Subscriptions)

| Plan | Price | What's Included |
| :--- | :--- | :--- |
| **Free Forever** | **$0** | Unlimited AI Text Cleaner (`/clean/`), 3 daily exports each in Word Converter (`/convert/`), Table Studio (`/tables/`), and Mind Map Studio (`/mindmap/`), plus Chrome Extension unlimited Copy Markdown, unlimited Ivory Balanced Mind Maps, 2 daily file exports, and Pro format trials. |
| **Pro Lifetime** | **$14.99 one-time** *(launch offer; reg. $24.99)* | 1 license key unlocks **unlimited exports** across the **Browser Extension + all Pro Web Apps** (multi-sheet `.xlsx`, 4K Mind Map Studio Pro themes/SVG/HTML/Canvas, Batch ZIP, Anki CSV) on **up to 3 devices**. Zero subscriptions, 14-day refund policy. |

---

## Bug Reports, Edge Cases & Feature Requests

Found a LaTeX macro, chemistry expression, complex table, or non-English formatting edge case that doesn't convert cleanly?

- **[Report a Conversion Bug](../../issues/new?template=bug_report.yml)** — paste the minimal Markdown/LaTeX snippet and we will add a regression test.
- **[Request a Feature or Export Format](../../issues/new?template=feature_request.yml)**
- **Support:** `support@getfoliomark.com`

---

> *Note: This public repository hosts FolioMark's documentation, verified sample exports, public changelog, and community issue tracker. The commercial extension and web studio source code are maintained privately.*
