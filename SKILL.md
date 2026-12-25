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
4. **Badges and dots on everything.** They mark exceptions. Normal is quiet text.
5. **Decoration without a job:** glowing blobs, gradient text, frosted glass over a flat background, icons in tinted squares, sparkles, emoji used as icons.
6. **Small capital labels above every heading.** Keep one only where it adds information.
7. **Repeated details:** the same date, name or count shown twice on one view.

### Avoid as defaults
8. Purple-to-blue gradients, neon on black, and the opposite cliche of cream with orange.
9. A centred hero, then 3 equal cards, then numbered steps, then a bento grid.
10. Everything centred. Left-align anything longer than two lines.
11. An untouched component library, or the first font that comes to mind.
12. One italic serif or coloured word in a plain headline.
13. Monospace for a technical mood. It is for code and IDs.
14. A sharp border and a big soft shadow on the same element. Pick one.

### Do
15. **One main action per view**, named for what it does: "Export CSV", not "Submit".
16. **Plain words.** Name the thing. No "unlock", "empower", "seamless", "supercharge".
17. **Three levels of text**, made with size, weight and tone.
18. **Space shows relationship:** tightest inside an item, wider between items, widest between sections.
19. **Aligned figures:** tabular numerals, right-aligned, the same decimals in a column.
20. **Readable contrast:** at least 4.5:1 for body text and 3:1 for large text and control edges (WCAG AA).
21. **Errors that help:** what failed, why, what to do next.
22. **Empty states that start something:** one line and the first action.

### Never invent
23. No made-up users, uptime, testimonials, client logos, ratings or figures. Use a marked placeholder and tell the user.
24. No form or button that pretends to work.

## What not to cut
Removing too much is also a failure. Keep, and shorten if needed:
- anything a first-time reader would get stuck or make a mistake without;
- units, currency, dates, sources and the basis of a figure;
- warnings, the consequences of a destructive action, legal and safety text;
- visible labels on form fields. A placeholder is not a label;
- status in words. Colour alone fails for colour-blind readers and in black and white print.

## Reviewing an existing design
List each finding as: where, what is wrong, why it matters to the reader, the smallest fix. Order by effect on the reader, not by ease. Separate faults (unreadable, broken, misleading) from taste. Do not redesign what was not asked for.

## Final check
- [ ] The main point is clear within five seconds.
- [ ] One main action, and it is obvious.
- [ ] Every line, border, icon and colour has a job.
- [ ] Longest content, empty, loading and error states look right.
- [ ] Contrast, keyboard use and text size are fine.
- [ ] Nothing is invented.
- [ ] Without the logo, it would still not be mistaken for a template.
