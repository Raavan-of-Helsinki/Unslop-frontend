---
name: unslop-design
description: Make any visual output look deliberate instead of AI-generated. Use when designing, building, restyling or reviewing a website, landing page, web or desktop app, dashboard, HTML page, HTML report, email, PDF, slide deck or printed document, or when the user says a design looks generic, cluttered, templated or like AI slop. Covers layout, colour, type, copy, components, motion, forms and CSS traps.
---

# Unslop design

Good design here means: the reader finds the point quickly, nothing on the page is there without a job, and the details are exact.

## Order of authority
1. What the user asked for.
2. The existing brand, design system and platform conventions.
3. Accessibility: never traded for looks.
4. This skill. Its numbers are starting points, not laws.

A pattern listed as slop is fine when the brand or the content gives a real reason for it. Say the reason.

## Pick the guide
Read this file, then only the guides the work needs.

| Work | Read |
|---|---|
| Any new visual design, or a theme | `references/craft.md` |
| App, dashboard, admin tool, portal | `references/software.md` + `references/web-code.md` |
| Website, landing page, portfolio | `references/websites.md` + `references/web-code.md` |
| Single HTML page, HTML report, email | `references/html-pages.md` |
| PDF, printed report, invoice, slides | `references/pdf-documents.md` |
| A ready-made colour pair, theme or gradient | `references/color-themes.md` |

## Steps
1. **State the job** in one sentence: who reads this, what they need from it, what they do next.
2. **Look at real examples** of the same kind of screen or document. Note where they put totals, main actions and navigation. Take the structure, not the look.
3. **Choose a direction**: density (airy or dense), one typeface or a pair, neutrals, one accent, one corner radius scale, one way of showing depth. Write it down before building.
4. **Build with real content.** Test with the longest name, the largest number, an empty state and an error.
5. **Subtract.** Go through the rules below and remove. Then do it once more.
6. **Look at the result** as a picture, at each size it will be used. Do not judge it from the code.
7. **Report** what you cut, what you kept on purpose, and what you did not check.

## The rules

### Remove
1. **Extra text.** A line that repeats the heading, label or button goes.
2. **Coloured left borders** on cards, rows and quotes.
3. **Boxes inside boxes.** Group with space and alignment first, then a divider, then a border.
4. **Badges and dots on everything.** They mark exceptions. Normal is quiet text. A live dot goes only on what is live right now, from real data.
5. **Decoration without a job:** glowing blobs, coloured glows under buttons and cards, gradient fills on buttons, cards and text, frosted glass over a flat background, icons in tinted squares, sparkles, emoji used as icons. Use a flat fill and one icon set.
6. **Eyebrow labels:** the small capital label or pill above a heading. Keep one only where it adds information.
7. **Repeated details:** the same date, name or count shown twice on one view.
8. **Ornamental characters** in interface text: ¶ or § before a heading, em dashes, ellipses, quote marks around the name of a button. Use a comma, a full stop or a new line.

### Avoid as defaults
9. Purple-to-blue gradients, neon on black, or a cream page with a burnt-orange accent. These are the first palettes a model reaches for.
10. A centred hero, then 3 equal cards, then numbered steps, then a bento grid.
11. Everything centred. Left-align anything longer than two lines.
12. An untouched component library, or the first font that comes to mind.
13. One italic serif or coloured word in a plain headline.
14. Monospace for a technical mood. It is for code and IDs.
15. A solid border and a large soft shadow on the same element. Pick one. A faint ring inside a shadow stack, as in `references/craft.md`, counts as shadow.

### Do
16. **One main action per view.** The others are quieter.
17. **Buttons name the action:** "Send invite", "Export CSV", "Archive class". Not "Submit", "OK" or "Confirm".
18. **Plain words.** Name the thing. No "unlock", "empower", "seamless", "supercharge". A heading inside an app is the name of the thing: "Storage", not "Room to breathe".
19. **Three levels of text**, made with weight and tone before size. Two or three sizes in one card are enough.
20. **Space shows relationship:** tightest inside an item, wider between items, widest between sections.
21. **Aligned figures:** tabular numerals, right-aligned, the same decimals in a column.
22. **Readable contrast:** at least 4.5:1 for body text and 3:1 for large text and control edges (WCAG AA).
23. **Errors that help:** what failed, why, what to do next. Shown after the person leaves the field, not while they type.
24. **Empty states that start something:** one line and the first action.
25. **Undo over "Are you sure?"** for anything that can be brought back. Confirm only what cannot.
26. **Same job, same control.** If four settings are on or off, all four are switches. Look for an existing component before making a new one.

### Never invent
27. No made-up users, uptime, testimonials, client logos, ratings or figures. "10,000+ customers", "99.9% uptime" and "10x faster" are the usual shapes. Show the real product in their place, or use a marked placeholder and tell the user.
28. No form or button that pretends to work.

## What not to cut
Removing too much is also a failure. Keep, and shorten if needed:
- anything a first-time reader would get stuck or make a mistake without;
- units, currency, dates, sources and the basis of a figure;
- warnings, the consequences of a destructive action, legal and safety text;
- visible labels on form fields. A placeholder is not a label;
- status in words. Colour alone fails for colour-blind readers and in black and white print;
- characters that carry meaning: § in a legal reference, an ellipsis on shortened text, quote marks around a real quotation.

## Reviewing an existing design
List each finding as: where, what is wrong, why it matters to the reader, the smallest fix. Order by effect on the reader, not by ease. Separate faults (unreadable, broken, misleading) from taste. Do not redesign what was not asked for.

When asked to fix it, work in this order. Structure comes before colour, because colour hides uneven spacing without curing it.
1. **Spacing.** Measure every gap, then reduce them to three or four sizes. Cards in a row share their edges and height.
2. **Card layout.** Label first, then the number, then the change. A small icon sits in a corner and never pushes the number aside.
3. **Corners.** One radius scale for the whole view.
4. **Surface and colour.** Remove heavy shadows and solid black blocks, then add one accent.
5. **Icons.** One set, with the same gap between icon and label everywhere.
6. **Content.** Each chart answers a question the reader has. Drop decimals that carry nothing and filler greetings. Colour a change by whether it is good or bad, not by its direction: closed tickets are good news.

After step 6, check that every number, legend and label still agrees with the data.

## Final check
- [ ] The main point is clear within five seconds.
- [ ] One main action, and every button says what it does.
- [ ] Every line, border, icon and colour has a job.
- [ ] The same job uses the same control everywhere.
- [ ] Longest content, empty, loading and error states look right.
- [ ] Nothing moves while the page loads.
- [ ] Contrast, keyboard use and text size are fine.
- [ ] Nothing is invented.
- [ ] Without the logo, it would still not be mistaken for a template.
