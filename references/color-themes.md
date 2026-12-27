# Colour themes

Ready-made colours. `craft.md` still applies: neutrals carry the page and a theme colour is the accent.

## Cinema themes (default)
Ten four-colour sets inspired by 35mm film. Use one when the project has no colours of its own: Tokyo Midnight for dashboards and market data, Parisian Dawn for editorial and general pages.

| # | Theme | Highlight | Primary | Secondary | Base | Text on primary | Text on secondary |
|---|---|---|---|---|---|---|---|
| 01 | Parisian Dawn | `#F8F2EC` | `#D6A4A8` | `#5E758E` | `#171C24` | base | white |
| 02 | Nordic Winter | `#EFF4F6` | `#9CB8C6` | `#335B5E` | `#0D171C` | base | highlight |
| 03 | Tokyo Midnight | `#F4E6D2` | `#E59654` | `#1F6E6A` | `#0A1114` | base | highlight |
| 04 | California Haze | `#FCE3C4` | `#E08266` | `#6A587B` | `#181722` | base | highlight |
| 05 | Hong Kong 1962 | `#F7DFC2` | `#B23532` | `#265952` | `#120A0A` | highlight | highlight |
| 06 | Arrakis Gold | `#FAF0DC` | `#E2AF6F` | `#9E5B34` | `#1A130F` | base | highlight |
| 07 | Ocean Solitude | `#EAF3F5` | `#78B0BE` | `#244A73` | `#07111F` | base | highlight |
| 08 | Silver Gelatin | `#F4F3EE` | `#BAB8B1` | `#545558` | `#0D0E10` | base | highlight |
| 09 | Roman Afternoon | `#FAF1E1` | `#D97B54` | `#5E6B47` | `#1C1612` | base | highlight |
| 10 | Seoul Afterglow | `#F2EDF6` | `#D47B9E` | `#3A589C` | `#0C1020` | base | highlight |

```css
/* Tokyo Midnight */
:root {
  --color-highlight: #F4E6D2;
  --color-accent-primary: #E59654;
  --color-accent-secondary: #1F6E6A;
  --color-base: #0A1114;
}
body { background: var(--color-base); color: var(--color-highlight); }
.card {
  background: color-mix(in srgb, var(--color-highlight) 6%, var(--color-base));
  border: 1px solid color-mix(in srgb, var(--color-highlight) 15%, var(--color-base));
}
```
- Base is the page and highlight is the text, at least 14:1 in every set. Swap the two for a light page.
- Cards are a 4 to 10% wash of highlight over base, with borders at 12 to 18%. Those borders are too faint for inputs, which need 3:1.
- On base, primary works as text in every set except Hong Kong 1962 (3.2:1, large text only). Secondary does not: use it for fills.
- On highlight, only Hong Kong 1962 has a primary that works as text. Secondary works there in every set except Parisian Dawn (4.3:1, large text only).
- Blend highlight, primary, secondary and base only on a cover or hero. Buttons, cards and headings stay flat.
- Hong Kong 1962 is red and green. Keep it away from gains and losses, or errors and success.
- Arrakis Gold and Roman Afternoon on a light page come close to the cream and burnt-orange look that `SKILL.md` warns about. Prefer them on base.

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

## Single themes
Same four roles as the cinema themes.

| Theme | Highlight | Primary | Secondary | Base | Text on primary | Text on secondary |
|---|---|---|---|---|---|---|
| Cobalt Eclipse | `#EEF2FF` | `#818CF8` | `#4338CA` | `#070918` | base | highlight |

- Cobalt Eclipse, also called Deep Space Cobalt, comes from a reel by @guanmo_ai. Primary is its ambient light and secondary its layering colour.
- On base, primary works as text and secondary does not. On highlight it is the other way round.
- It is an indigo-on-black set, which `SKILL.md` lists as a look to avoid by default. Use it when the subject suits it, such as space, flight or night, and keep the fills flat.

## Gradient sets
Ten five-colour sets from gradientarchive.com, listed light to dark. Made for one large gradient: a cover, hero, poster or video background.

| # | Set | 1 | 2 | 3 | 4 | 5 | 1 on 5 |
|---|---|---|---|---|---|---|---|
| 01 | Blue Dream | `#B8DDFB` dark | `#678FF2` dark | `#1A57DF` white | `#8C5B8F` white | `#0F1F4B` white | 11.2:1 |
| 02 | Polar Glass | `#A8F69B` dark | `#82B367` dark | `#A33EA2` white | `#0B6047` white | `#172F4C` white | 10.5:1 |
| 03 | Neon Layers | `#EB863D` dark | `#B42986` white | `#7E29B6` white | `#4B1AD3` white | `#140357` white | 6.8:1 |
| 04 | Riptide | `#D8F5F3` dark | `#3EA3E1` dark | `#2475C4` white | `#1A5CAC` white | `#080D14` white | 17.0:1 |
| 05 | Molten Edge | `#EBAE39` dark | `#C32C53` white | `#9D2A69` white | `#2E1E91` white | `#05020D` white | 10.4:1 |
| 06 | Fever Silk | `#F9B4C2` dark | `#E2618B` dark | `#BB6461` dark | `#AC2161` white | `#6A2E27` white | 6.1:1 |
| 07 | Rose Flare | `#F7F2F2` dark | `#F6A2C2` dark | `#CD6FC7` dark | `#7846D2` white | `#382DA8` white | 9.0:1 |
| 08 | Blue Crossing | `#D7ECF4` dark | `#4577D2` dark | `#1A42AC` white | `#133495` white | `#0A0B0F` white | 16.1:1 |
| 09 | Venom | `#E7F8DD` dark | `#5BEE79` dark | `#1BAB56` dark | `#0D6236` white | `#010806` white | 18.2:1 |
| 10 | Hot Silk | `#F6AF56` dark | `#D8473F` dark | `#A61446` white | `#7C0639` white | `#120023` white | 10.7:1 |

The word after each code is the text colour that passes 4.5:1 on it: white, or dark as `#0A0B0F`.

```css
/* Riptide */
.cover { background: linear-gradient(160deg, #080D14, #1A5CAC, #2475C4, #3EA3E1, #D8F5F3); }
```
- One gradient per page or video scene. Buttons, cards, charts and headings use a single flat colour from the set.
- Put text over the darkest or lightest end, never across the middle, where no one text colour passes everywhere.
- For an interface, take colour 5 as the background, 1 as the text and one of 2 to 4 as the accent.
- Neon Layers, Rose Flare, Blue Dream and Venom are close to the purple, blue and neon looks that `SKILL.md` warns about. Use them when the subject calls for it.
- Venom reads as gain or success. Molten Edge and Hot Silk read as loss or error. Keep them away from status colours and market data.
- Blue Crossing has a sixth colour that was cut off in the source image.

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
| 07 | Obsidian / Amber | `#0D0E12` | `#F6C85F` | 12.3:1 | white | near-black |
| 08 | Graphite / Coral | `#0F1822` | `#FF7A5C` | 7.0:1 | white | near-black |
| 09 | Orbit / Ice | `#0B1B2B` | `#CDEFFF` | 14.4:1 | white | near-black |
| 10 | Pine / Lime | `#0E2F24` | `#B6FF00` | 11.9:1 | white | near-black |
| 11 | Violet / Lilac | `#3B1F6B` | `#D9C8FF` | 8.6:1 | white | near-black |
| 12 | Teal / Aqua | `#0A3D3D` | `#3FF2C5` | 8.4:1 | white | near-black |

Pairs 07–12 are dark-ground duos: use A as the canvas and B as the single accent. "Don't just be part of the market, stand out!"

"A on B" is the WCAG contrast when one colour of the pair is text or an icon on the other. Body text needs 4.5:1 and large text 3:1. The last two columns give the text colour that passes 4.5:1 on each fill, with near-black as `#111111`.
