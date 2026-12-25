# Single HTML pages, HTML reports and emails

For code traps and motion on an interactive page, also read `web-code.md`.

## One file that works anywhere
- Put CSS in the file. Avoid outside scripts and fonts if it will be opened offline or sent on. Use a system font stack as fallback.
- Set `lang`, a title, the viewport tag and `color-scheme`.
- Use real elements: `header`, `main`, `section`, `table`, `button`, `a`. They bring keyboard and screen reader support.
- Escape any data placed in the page. Never insert untrusted text as HTML.

## Reports
- Open with the answer: conclusion, key figures, what is needed from the reader. Method and detail follow.
- Reading column about 65 to 75 characters. Tables and charts may be wider.
- A contents list from about 5 sections up, with working links.
- State period, currency, units, source and date once, where they are needed.
- A chart must show something the table does not. Its heading says the finding: "Rent rose 18%".
- Few boxes. Most reports need headings, space and thin table lines only.

## Print from the page
```css
@media print {
  @page { size: A4; margin: 18mm 16mm; }
  nav, .no-print { display: none; }
  body { background: #fff; color: #111; }
  h2, h3 { break-after: avoid; }
  figure, tr { break-inside: avoid; }
  thead { display: table-header-group; }
}
```
Open collapsed sections before printing, or their text is missing.

## Email
- Email programs support far less CSS. Use a single column of about 600px, simple tables for layout, inline styles, and no scripts or forms.
- The message must work with images off. Use real text and alt text.
- One main link, written as an action. Include a plain text version.
- Test in the actual programs, dark mode included.
