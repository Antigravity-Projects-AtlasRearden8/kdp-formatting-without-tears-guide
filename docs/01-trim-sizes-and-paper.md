# 01. Trim Sizes, Paper, and Bleed

If you have never formatted a print book before, the first screen inside Amazon KDP's paperback setup can feel like a pop quiz you didn't study for. Trim size, paper color, bleed settings—every choice affects your page count, your printing cost, and whether your book looks like a real paperback from a bookstore or a stapled school report.

Let's break down each decision in plain English so you can pick your settings once and never second-guess them.

---

## What Is a Trim Size?

The **trim size** is the final width and height of your printed book after the printer slices off the rough edges of the paper stack. In the US, trim sizes are written as `Width x Height` in inches.

### The Four Most Common KDP Trim Sizes

| Trim Size | Best For | Typical Page Count | Feel in the Hand |
| :--- | :--- | :--- | :--- |
| **5" x 8"** | Novellas, poetry, compact fiction, short devotionals | 100 – 250 pages | Pocket-friendly, cozy, classic mass-market feel |
| **5.5" x 8.5"** | Literary fiction, memoirs, mid-length non-fiction | 150 – 350 pages | Balanced, slightly taller, easy to hold open |
| **6" x 9"** | Most trade paperbacks, novels, how-to books, business | 200 – 450 pages | The industry standard for indie & traditional trade |
| **8.5" x 11"** | Workbooks, manuals, textbooks, journals, coloring books | 60 – 200 pages | Full letter size; great for tables, screenshots, and fill-in lines |

### How to Choose Without Overthinking

- **Writing a novel or general non-fiction?** Pick **6" x 9"**. Readers expect it, cover templates are everywhere, and it keeps thick books from becoming bricks.
- **Writing a shorter book (under 40,000 words)?** Pick **5" x 8"** or **5.5" x 8.5"**. A 30,000-word book in 6" x 9" can look weirdly thin (under 110 pages), whereas 5" x 8" gives it a satisfying spine.
- **Writing a workbook, study guide, or tech manual with wide code blocks or tables?** Pick **8.5" x 11"** (or **7" x 10"** if you want something slightly sleeker).

> **Important:** Set your trim size in your word processor **before** you start fixing page breaks, headers, or image sizes. Changing trim size later reflows every single page in your book.

---

## Cream Paper vs. White Paper

Amazon KDP gives you two main interior paper options for black-and-white books:

1. **Cream Paper**
   - Slightly warmer, off-white tone.
   - **Slightly thicker** per page than white paper (`0.0025"` per page vs. `0.002252"` per page).
   - **Best for:** Fiction, memoirs, essays, poetry—anything meant for long, comfortable reading sessions. It reduces glare under lamps.

2. **White Paper**
   - Bright, crisp white.
   - **Best for:** Non-fiction, manuals, workbooks, books with charts, screenshots, or grayscale photos. Text and diagrams pop with higher contrast.

*(Note: KDP also offers Standard Color and Premium Color on white paper, which cost significantly more per page to print. Unless your book genuinely needs color interiors, stick to black-and-white.)*

---

## Bleed vs. No Bleed (The Trap That Catches Everyone)

In printing, **bleed** means ink that extends all the way to the physical edge of the trimmed page—with zero white border.

- **No Bleed:** Every page has a clean white margin around the text and images. Nothing touches the edge of the paper.
  - **Your PDF page size = your exact trim size** (e.g., `6.0" x 9.0"`).
- **Bleed:** At least one image, background color, or decorative element runs off the edge of the page.
  - **Your PDF page size must be larger** so the printer has extra ink to slice through:
    - Width = `Trim Width + 0.125"` (adds `0.125"` to the outside edge)
    - Height = `Trim Height + 0.25"` (adds `0.125"` to the top and `0.125"` to the bottom)
  - For a `6" x 9"` book with bleed, your PDF page size must be **`6.125" x 9.25"`**.

### Which Should You Choose?

If your book is mostly text—even if it has chapter-heading ornaments or centered diagrams that stay inside the margins—choose **No Bleed**. It is simpler, requires less math, and avoids KDP's most common trim-box rejection errors.

Only choose **Bleed** if you have full-page photos, edge-to-edge shaded boxes, or illustrations that must touch the paper edge.

---

## Next Step

Once you have picked your trim size and paper type, you need to set your margins and gutter so your words don't disappear into the spine.

Continue to [02. Margins and Gutter Math](02-margins-and-gutter-math.md).
