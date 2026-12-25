# PDFs, printed documents and slides

A page cannot scroll, react or explain itself later. Everything needed must be on it.

## Page
- Set the size first: A4 or Letter. Margins of 18 to 25mm, more on a bound edge.
- Body text 9.5 to 11pt, tables not below 8pt, notes not below 7.5pt. Line height about 1.35 to 1.5.
- One grid for the whole document. Same header, footer and page number position on every page.
- Header and footer carry only what helps a loose page: document name, date or version, "Page 3 of 12".
- A cover only for formal documents. Never a nearly empty page by accident.

## Page breaks
- No heading alone at the foot of a page. Keep it with at least two lines.
- No single line left at the top or bottom of a page (`orphans: 3; widows: 3`).
- Rows do not split. Table headers repeat on each page. A total stays with at least one row above it.
- A short table or figure stays whole. A signature block stays with some of its text.
- Contents page numbers are generated, then checked.

## Tables and figures
- Thin horizontal lines, no full grid, no heavy stripes. In accounts, a single line above a subtotal and a double line below a grand total.
- Figures right-aligned on the decimal with tabular numerals. Negatives in one style throughout.
- Currency and units in the header, not in each cell.
- Turn a page to landscape only when a table truly needs it.

## Colour and print
- White page, near-black text, one accent. Dark full-page backgrounds waste ink and print badly.
- It must still work in black and white. Add words or patterns, not only colour.
- Pictures about 200 to 300dpi at final size. Logos and charts as vectors.
- No shadows, glass or glow. They print as grey smudges.

## File
- Embed the fonts, and check Arabic and other scripts, joined letters and direction.
- Text stays selectable. Never a picture of text.
- Set title, author and language. Add bookmarks from about 10 pages, working links, and tags and alt text where accessibility is required.
- Many PDF tools do not support all modern CSS. Check `oklch()`, grid, `text-wrap` and page counters in the tool you use, and give fallbacks.
- **Turn the finished PDF into images and look at every page.** Correct code does not prove a correct page.

## Common documents
- **Invoice:** who, to whom, number, dates, amount due and how to pay within the top half. Tax details as the law requires.
- **Letter:** no decoration beyond the letterhead.
- **Report:** a one-page summary that can be read alone.
- **Form:** enough room to write, labels outside the boxes.

## Slides
- One point per slide, and the title states it as a sentence.
- Text 18pt or larger. If it needs a paragraph, it belongs in a document.
- Reveal in steps only when the order helps. No decorative transitions.
- Vary the layout with the content, not a row of three icons each time.
