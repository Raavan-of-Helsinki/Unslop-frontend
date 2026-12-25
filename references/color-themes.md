# Colour themes

Ready-made colours. `craft.md` still applies: neutrals carry the page and a theme colour is the accent.

## Cinema (default)
Tokyo Midnight for dashboards/stocks, Parisian Dawn for editorial. Full 10-theme set in the cinema-color-themes skill.

## Opal themes
Ten four-colour sets: a light paper, two bright accents and a dark ink. Taken from the "Opal Cinema, Veil" reel by UI Moments.

| # | Theme | Paper | Accent A | Accent B | Ink | Text on A | Text on B |
|---|---|---|---|---|---|---|---|
| 01 | Opal Dispersion | `#F5F2EC` | `#6B3EFF` | `#22E6FF` | `#141724` | white | ink |
| 02 | Pearl Meniscus | `#F2F5FA` | `#34F2D8` | `#2C68FF` | `#101824` | ink | white |
| 03 | Prism Alabaster | `#F8F2EC` | `#FF5C48` | `#E442AA` | `#181422` | ink | ink |
| 04 | Cyan Caustic | `#EEF6F8` | `#00CCFF` | `#4C56FF` | `#0D1720` | ink | white |
| 05 | Amber Silica | `#FAF4EA` | `#FF7A32` | `#FFE45C` | `#1A1318` | ink | ink |
| 06 | Violet Quartz | `#F4F0FA` | `#8040FF` | `#F444BA` | `#141024` | white | ink |
| 07 | Rose Refraction | `#F8F0F4` | `#FF428A` | `#56E6FF` | `#1A111B` | ink | ink |
| 08 | Lunar Opal | `#F1F4FA` | `#4E6EFF` | `#54F2FF` | `#101522` | ink, large text only | ink |
| 09 | Solar Prism | `#FAF5EC` | `#FFCC3E` | `#FF5244` | `#1A1216` | ink | ink |
| 10 | Obsidian Pearl | `#F3F3F7` | `#34DAFF` | `#8A48FF` | `#11131D` | ink | white |

- Ink on paper, or paper on ink, is about 16:1 in every set. Use that for all reading text, in light or dark mode.
- Choose one accent for the interface. Keep the other for a chart series, a cover or one highlight.
- Accents are fills, not body text. On paper only `#6B3EFF`, `#4C56FF` and `#8040FF` pass 4.5:1.
- The reel blends these colours into gradients. In an interface use them flat. Keep a blend for one cover or hero, with a reason.
- 01, 04, 06 and 10 sit close to the purple, blue and neon look that `SKILL.md` warns about. Use them when the brand or subject calls for it.
- Red, orange and yellow accents (03, 05, 09) can be mistaken for error or warning. Do not use them as the accent beside status colours.

## Duo palettes
Two-colour pairs. Use one as the accent and the other for a single contrasting moment, such as a cover, a chart highlight or one section.

| # | Pair | A | B | A on B | Text on A | Text on B |
|---|---|---|---|---|---|---|
| 01 | Lemon / Cobalt | `#EEC643` | `#22579A` | 4.4:1, large text only | near-black | white |
| 02 | Fig / Aquamarine | `#5E3545` | `#3FC2C4` | 4.7:1 | white | near-black |
| 03 | Dragon Fruit / Hydrangea | `#B8125A` | `#7088C0` | 1.8:1, never as text | white | near-black |
| 04 | Emerald / Blush | `#145443` | `#E6BDB5` | 5.2:1 | white | near-black |
| 05 | Cherry / Cotton Candy | `#7A0C18` | `#EBB3BB` | 6.2:1 | white | near-black |
| 06 | Terracotta / Sage | `#E2702B` | `#93AE7C` | 1.3:1, never as text | near-black | near-black |

"A on B" is the WCAG contrast when one colour of the pair is text or an icon on the other. Body text needs 4.5:1 and large text 3:1. The last two columns give the text colour that passes 4.5:1 on each fill, with near-black as `#111111`.
