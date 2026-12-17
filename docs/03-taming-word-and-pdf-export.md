# 03. Taming Word and Clean PDF Export

Most formatting nightmares happen because authors fight their word processor instead of using its built-in structure. Hitting `Enter` ten times to start a new chapter, pressing `Tab` to indent paragraphs, or typing spaces to center a title will all break when you export to PDF.

Here is the clean, repeatable workflow that works in **Microsoft Word**, **LibreOffice Writer**, and **Google Docs**.

---

## 1. Use Styles, Never Manual Formatting

Instead of highlighting each paragraph and changing the font, use **Paragraph Styles**:

- **Normal / Body Text:**
  - Font: A classic serif for fiction (`Garamond`, `Georgia`, `Palatino`, or `Caslon`) or clean sans-serif/serif for non-fiction (`10.5 pt` to `11.5 pt`).
  - Line spacing: `1.15` to `1.25` (or `14 pt`–`15 pt` exact).
  - First-line indent: `0.25"` to `0.3"` (set in the Style's Paragraph settings—never use `Tab`!).
  - Alignment: **Justified** for novels; **Left-aligned** or **Justified** for non-fiction.
- **Heading 1 (Chapter Titles):**
  - Set `Page break before` in the Heading 1 style (or insert a **Section Break (Next Page)** before each chapter).
  - Never press `Enter` repeatedly to push a chapter down the page. Instead, set `Space Before` on Heading 1 (e.g., `72 pt`).

---

## 2. Section Breaks & Page Numbering

In a real book, your **front matter** (Title Page, Copyright Page, Dedication, Table of Contents) does **not** have page numbers—or uses Roman numerals (`i, ii, iii`). Page `1` starts on **Chapter 1**.

### How to Set This Up Cleanly
1. Put your cursor at the very end of your front matter (right before Chapter 1).
2. Insert a **Section Break (Next Page)**:
   - **Word:** `Layout` → `Breaks` → `Section Breaks: Next Page`.
   - **LibreOffice:** `Insert` → `More Breaks` → `Manual Break` → `Page break` with a new Page Style.
3. Double-click the header or footer in **Chapter 1** and turn **OFF** `Link to Previous` (Word) so your Chapter 1 headers/footers don't leak backward onto your Title Page.
4. Insert your Page Number in the Chapter 1 footer (or header), then choose **Format Page Numbers → Start at 1**.
5. Turn on **Different First Page** for each chapter section if you want Chapter 1's opening page to have no running header.

---

## 3. Embed Your Fonts (Non-Negotiable for KDP)

If you use a font on your computer that KDP's print servers don't have—and you don't **embed** it in the PDF—KDP will substitute a generic font, ruining your layout, or reject the file outright.

- **Microsoft Word (Windows):**
  1. `File` → `Options` → `Save`.
  2. Check **Embed fonts in the file**.
  3. **Uncheck** "Embed only the characters used in the document" (embed the full font so PDF/X export doesn't complain).
- **Microsoft Word (Mac):**
  - Word for Mac's built-in "Save as PDF" sometimes skips font embedding for certain third-party fonts. If KDP flags unembedded fonts, open your `.docx` in **LibreOffice Writer** (free) and export to PDF from there.
- **LibreOffice Writer (Windows/Mac/Linux):**
  1. `File` → `Export As` → `Export as PDF…`
  2. Check **Archive (PDF/A, ISO 19005)** or **Embed standard fonts**—LibreOffice embeds all used fonts automatically in PDF/A mode.

---

## 4. Export a Print-Ready PDF (Not "Print to PDF")

- **Never** use "Microsoft Print to PDF" if you can avoid it—it often downsamples images and resets custom trim sizes to `8.5" x 11"`.
- **Use:** `File` → `Save As` → `PDF (*.pdf)` (select **Standard (publishing online and printing)**, not "Minimum size").
- **Images:** Make sure every interior image is at least **300 DPI** at its printed size. Low-res web images (`72 DPI`) will look blurry in print and trigger KDP warnings.

---

## Next Step

Before you upload your PDF to Amazon KDP, run through the final pre-upload checklist to catch every common mistake in under five minutes.

Continue to [04. Pre-Upload Checklist & Previewer Fixes](04-pre-upload-checklist.md).
