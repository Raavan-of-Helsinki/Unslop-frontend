# Craft: colour, type, space, depth

For any medium. Decide these once, then reuse them.

## Tokens: three layers
| Layer | Holds | Example |
|---|---|---|
| Reference | raw values, never used directly in components | `--blue-500`, `--space-4` |
| Semantic | the role, changes with the theme | `--bg-surface`, `--text-secondary`, `--border-subtle`, `--accent` |
| Component | a narrow exception for one control | `--button-primary-bg` |

A small one-off page needs only the semantic layer.

## Colour
- **Neutrals first, then one accent.** Use the accent in a few places per view: main action, current item, focus.
- **Fills are flat.** No gradient on a button, card or heading, and no coloured glow under one. Shadows are neutral.
- **Tint the neutrals** slightly toward the brand hue (OKLCH chroma about 0.005 to 0.015) in place of pure grey. Avoid pure black surfaces.
- **Build scales in OKLCH**, so equal lightness looks equally light. Give a hex fallback where the output tool may not read `oklch()`.
- **Text on a coloured surface** takes that surface's hue, darker or lighter, not mid-grey.
- **Status colours** are kept for status and always come with a word or icon.
- **Contrast:** WCAG AA is the requirement. APCA is a useful second opinion, mainly in dark mode, but does not replace it. Hover and focus states never have less contrast than the resting state.
- **Charts:** one highlighted series with quiet others beats a rainbow. Label lines directly when there are few.

## Type
- One family is enough, two at most. Choose for the content: long reading, dense tables or display.
- Use a fixed scale of about 5 to 7 sizes for the whole product, and 2 or 3 of them in any one card or panel. Merge sizes that are nearly the same, such as 14 and 15.
- Build hierarchy with weight and tone before adding a size.
- **Three tones:** primary, secondary, meta. Check that the lightest still passes 4.5:1. Fading text to 45% often fails.
- **Line height:** headings 1.1 to 1.25, body 1.5 to 1.6, dense tables 1.3 to 1.4.
- **Line length:** 55 to 75 characters for reading text.
- **Tracking:** headings above about 28px slightly tighter (-0.02em). Small capitals slightly wider (+0.04 to +0.08em). Body text unchanged. Not for Arabic or other joined scripts.
- **Figures:** `font-variant-numeric: tabular-nums` in tables, prices and timers.
- **Characters:** where a mark is needed, use the real one: curly quotes for a quotation, a proper multiplication sign, a non-breaking space between number and unit.
- **No marks for style:** no ¶ or § before a heading, no em dashes or ellipses in labels and help text, no quote marks around the name of a button. Write: Press Return next to your order.
- **Digits** for counts in an interface: "3 files".
- **Long numbers in groups:** card and account numbers in fours, phone and tax numbers the way their country writes them, thousands separators in amounts. Make the gaps with CSS so a copied number has no spaces.
- No chains of facts joined by middle dots. Two at most, or use columns.
- Heading levels go in order. Style them with CSS, never by skipping a level.

## Space
- Use steps of 4: 4, 8, 12, 16, 24, 32, 48, 64.
- Example for a form: label to field 6 to 8, field to field 16, section to section 32 to 48.
- If a group is unclear, add space before adding a line or box.
- Trust the eye over the maths: move a play triangle 1 to 2px right in its circle, and take 2 to 4px off the icon side of a button.

## Corners
- One radius scale for the whole product.
- Nested corners: **outer radius = inner radius + padding**. An 8px button in a card with 8px padding needs a 16px card. If the padding is larger than the outer radius, use a small inner radius.

## Depth
Pick one cue per surface:
- **Border:** flat, dense, good for tools and print.
- **Surface steps:** 3 or 4 slightly different backgrounds. In dark mode, higher means lighter.
- **Shadow:** for things that float, such as menus and dialogs. A tight one plus a soft one looks real. A faint ring in the same stack is part of the shadow, not a second cue.

```css
.floating {
  background: #fff;
  box-shadow:
    0 0 0 1px rgb(0 0 0 / .06),
    0 1px 2px rgb(0 0 0 / .05),
    0 8px 24px -4px rgb(0 0 0 / .08);
}
@media (forced-colors: active), print {
  .floating { border: 1px solid; box-shadow: none; }
}
```
A shadow used as an edge is lost in high-contrast mode and often in print, so keep the fallback.

## Icons and pictures
- One icon set, one stroke width, never emoji. Thin strokes with regular text, heavier with semibold.
- An icon sits directly on the surface. No tinted box behind it.
- An icon without a label needs an accessible name, and must be widely known.
- Prefer real screenshots, photos or diagrams of the actual thing over stock art and 3D shapes.

## Choose one dialect
| Style | Character | Suits |
|---|---|---|
| Platform native | the system's own controls and depth | phone and desktop apps |
| Tonal | coloured surface steps, rounded, expressive | consumer products |
| Precise and dense | hairlines, tight type, keyboard use | professional tools |
| Editorial | strong type, wide margins, few boxes | reports, articles, portfolios |

Commit to one. Mixing them is what makes a page look assembled.
