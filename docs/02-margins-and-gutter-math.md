# 02. Margins and Gutter Math

The single most common reason KDP Print Previewer rejects a first-time author's PDF is **insufficient inside (gutter) margin**. Authors often leave Microsoft Word's default `1"` margins—or shrink them to `0.5"` to save pages—without realizing that the binding eats up part of the inner page.

Let's make the math painless.

---

## What Is the Gutter?

Every open book has four margins on each page:
- **Top** (header area)
- **Bottom** (footer area)
- **Outside** (the edge your thumb holds)
- **Inside / Gutter** (the center crease where pages are glued into the spine)

Because thicker books bend deeper into the glue, **KDP's minimum inside margin increases as your page count grows**.

---

## KDP Minimum Inside (Gutter) Margins

Here are Amazon KDP's official minimum inside margins for **No Bleed** books:

| Page Count | Minimum Inside (Gutter) Margin | Recommended Comfortable Gutter |
| :--- | :--- | :--- |
| **24 – 150 pages** | `0.375"` | `0.625"` – `0.75"` |
| **151 – 300 pages** | `0.500"` | `0.75"` – `0.85"` |
| **301 – 500 pages** | `0.625"` | `0.85"` – `0.95"` |
| **501 – 700 pages** | `0.750"` | `1.00"` |
| **701 – 828 pages** | `0.875"` | `1.125"` |

### Minimum Outside, Top, and Bottom Margins

- **No Bleed:** At least **`0.25"`** on Top, Bottom, and Outside.
- **With Bleed:** At least **`0.375"`** on Top, Bottom, and Outside (measured from the *trimmed* edge, meaning `0.50"` from the oversized PDF edge).

> **Pro Tip:** Never use KDP's bare minimum! A `0.25"` outside margin looks cramped and makes readers' thumbs cover the text. A **`0.625"` to `0.75"`** outside, top, and bottom margin looks clean, breathable, and professional.

---

## Mirror Margins: Why You Must Turn Them On

In a real book, **odd-numbered pages** (1, 3, 5…) are on the **right** side of the open book, so their gutter is on the **left** edge of the page. **Even-numbered pages** (2, 4, 6…) are on the **left** side of the open book, so their gutter is on the **right** edge of the page.

If you don't turn on **Mirror Margins** in Word or LibreOffice, your left-hand pages will have the wide gutter on the *outside* edge and the narrow margin in the *spine*—which looks broken and fails KDP's previewer.

- **In Microsoft Word:** `Layout` → `Margins` → `Custom Margins` → `Multiple pages: Mirror margins`.
- **In LibreOffice Writer:** `Format` → `Page Style` → `Page` tab → `Page layout: Mirrored`.

Once Mirror Margins are on, "Left" and "Right" become **Inside** and **Outside**.

---

## Spine Width Math (For Your Cover)

When you design your paperback cover, you need to know how wide the spine will be so your title sits dead-center. KDP calculates spine width using your exact page count and paper thickness:

- **White paper:** `Page Count × 0.002252"`
- **Cream paper:** `Page Count × 0.0025"`

### Quick Example
Suppose your `6" x 9"` novel is **280 pages** on **cream paper**:
- `280 × 0.0025" = 0.70"` spine width.
- Your inside (gutter) margin minimum for 280 pages is `0.500"`, and a comfortable choice is **`0.75"`** inside with **`0.625"`** outside, top, and bottom.

*(Note: KDP only prints spine text if your book has at least **79 pages**. Under 79 pages, leave the spine blank.)*

---

## Next Step

Now that your page size and margins are locked in, let's tame your word processor so headers, page numbers, and fonts export cleanly.

Continue to [03. Taming Word and Clean PDF Export](03-taming-word-and-pdf-export.md).
