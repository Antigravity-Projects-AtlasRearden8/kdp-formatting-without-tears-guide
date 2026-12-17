# KDP Formatting Without Tears

A plain-English, step-by-step beginner manual for indie authors formatting paperbacks for Amazon KDP—covering trim sizes, margins, gutter math, taming Microsoft Word (and LibreOffice/Google Docs), clean PDF export, and a pre-upload checklist.

Published by **Asdale Dynamics, LLC**.

## What's Inside

### Markdown Manual (`docs/`)
- [01. Trim Sizes, Paper, and Bleed](docs/01-trim-sizes-and-paper.md) — Picking the right book size, cream vs. white paper, and when bleed actually matters.
- [02. Margins and Gutter Math](docs/02-margins-and-gutter-math.md) — KDP's exact minimum margins by page count, mirror margins, and spine-width calculations.
- [03. Taming Word and Clean PDF Export](docs/03-taming-word-and-pdf-export.md) — Styles, section breaks, headers/footers, page numbering, font embedding, and exporting a print-ready PDF.
- [04. Pre-Upload Checklist & Previewer Fixes](docs/04-pre-upload-checklist.md) — A final sanity check before uploading to KDP Print Previewer, plus fixes for the most common rejection errors.
- [05. Front Matter & Back Matter Without Guesswork](docs/05-front-and-back-matter.md) — Standard page order, recto/verso placement, and a copy-paste copyright page template.

### Static HTML Site (`site/`)
- [site/index.html](site/index.html) — Offline-ready, distraction-free web reader for the entire manual.

## Usage

Read the Markdown guides directly in your editor, or open the static HTML site locally in any browser:

```bash
# Option 1: Open the static site directly in your browser (Linux)
xdg-open site/index.html

# Option 2: Serve the static site locally on port 8000
python3 -m http.server 8000 --directory site
```

Then visit `http://localhost:8000` in your browser.

To check total word count across the manual:

```bash
wc -w docs/*.md
```

## License

MIT License — Copyright (c) 2026 Asdale Dynamics, LLC. See [LICENSE](LICENSE).
