# 04. Pre-Upload Checklist & Previewer Fixes

You have your PDF exported. Before you upload it to Amazon KDP—or if KDP Print Previewer just threw an error at you—use this checklist to verify everything in one pass.

---

## The 10-Point Pre-Upload Checklist

- [ ] **Exact PDF Page Size:** Open your PDF in Adobe Reader, Preview (Mac), or Chrome/Firefox and check Document Properties. Does it match your KDP trim size (e.g., `6.00 x 9.00 in` for No Bleed, or `6.125 x 9.25 in` for `6x9` Bleed)?
- [ ] **Total Page Count:** Is your total page count at least **24 pages** (KDP's minimum) and an **even number**? (If odd, KDP adds a blank page at the end.)
- [ ] **Mirror Margins Enabled:** Flip through two facing pages in "Two-Page View" in your PDF reader. Is the wider gutter margin in the *middle* on both left and right pages?
- [ ] **Gutter Meets Minimum:** Does your inside margin meet or exceed KDP's minimum for your page count (`0.375"` for ≤150 pp, `0.500"` for 151–300 pp, `0.625"` for 301–500 pp)?
- [ ] **Fonts Embedded:** In Adobe Reader (`File → Properties → Fonts`), does every font say **(Embedded)** or **(Embedded Subset)**?
- [ ] **No Front-Matter Page Numbers:** Are your Title Page and Copyright Page free of headers and page numbers?
- [ ] **Chapter 1 Starts on Page 1:** Does your main body text start on an odd-numbered (right-hand) page numbered `1`?
- [ ] **Images Are 300 DPI:** Are all interior photos, charts, and ornaments crisp at 300% zoom?
- [ ] **No Stray Blank Pages or Orphan Headings:** Did you scroll through the entire PDF in Two-Page View to confirm no chapter title sits alone at the bottom of a page?
- [ ] **No Bleed Traps:** If you chose **No Bleed**, do all images and decorative lines stay safely inside your margins?

---

## Common KDP Print Previewer Errors & Exact Fixes

| Error Message | What It Actually Means | How to Fix It |
| :--- | :--- | :--- |
| **"Insufficient gutter margin"** | Your inside margin is smaller than KDP's minimum for your page count. | Increase Inside margin in `Page Setup` (e.g., to `0.75"`) and re-export. |
| **"Text or elements outside the margin"** | A header, footer, page number, or image is closer than `0.25"` to the edge. | Increase Header/Footer distance from edge to `0.35"`–`0.4"` and shrink wide images. |
| **"Font not embedded"** | A font in your PDF wasn't embedded during export. | Re-export via Word (`Embed fonts`) or LibreOffice (`Export as PDF/A`). |
| **"Expected size X, found Y"** | Your PDF exported as `8.5" x 11"` instead of your trim size. | Set the custom page size in Word/LibreOffice *before* exporting, and use `Save As PDF` rather than `Print to PDF`. |

---

## You're Ready to Publish

Once KDP Print Previewer shows green checkmarks on every page, order a **printed proof copy** before clicking Publish if your schedule allows. Holding the physical book in your hands catches tiny spacing quirks no screen ever will.

Back to [01. Trim Sizes, Paper, and Bleed](01-trim-sizes-and-paper.md) | [README](../README.md)
