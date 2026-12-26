# Web code: traps, motion, states

## CSS traps
| Trap | Use |
|---|---|
| `1fr` grid column stretched by long content | `minmax(0, 1fr)` |
| Flex child will not shrink or shorten its text | `min-width: 0` on the child |
| `100vh` hides the bottom button on phones | `100dvh`, with `100vh` before it as fallback |
| `100vw` causes a sideways scrollbar | `width: 100%` |
| `overflow-x: hidden` on a wrapper breaks sticky items | `overflow-x: clip`, and fix what overflows |
| A sticky header covers the linked heading | `scroll-padding-top` on `html` |
| The page behind a dialog scrolls | `overscroll-behavior: contain`, and lock the page |
| Images move the page as they load | `width` and `height`, or `aspect-ratio` |
| Large photos pop in | a tiny blurred copy or main colour as the background until the file loads |
| Long words or file names overflow | `overflow-wrap: anywhere` |
| White scrollbars and inputs in dark mode | `color-scheme: light dark` |
| A scrollbar appearing pushes the content sideways | `scrollbar-gutter: stable` |
| A thick default scrollbar inside a card or panel | a thin, quiet one, see Scrollbars |

```css
h1, h2, h3 { text-wrap: balance; }
p { text-wrap: pretty; }
.num { font-variant-numeric: tabular-nums; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

## Scrollbars
For a list, panel or code block that scrolls inside the page:

```css
.scroll-area {
  --thumb: color-mix(in srgb, currentColor 45%, transparent);
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--thumb) transparent;
  scrollbar-gutter: stable;
}
@supports not (scrollbar-color: auto) {
  .scroll-area::-webkit-scrollbar { width: 8px; height: 8px; }
  .scroll-area::-webkit-scrollbar-thumb { background: var(--thumb); border-radius: 4px; }
}
```
- The thumb must stay visible, about 3:1 against what is behind it. Never hide the scrollbar on content that scrolls.
- Leave the page's own scrollbar to the system unless the design needs it.
- One scrolling area per view where possible. A scrolling box inside a scrolling page is hard to use on a phone.
- Keep the fallback: Safari reads `scrollbar-color` only from version 26.2.

## More below
A list cut off exactly between two rows looks finished. Fade its lower edge while there is more, and remove the fade at the end so the last row is clear:

```css
@property --fade { syntax: "<length>"; inherits: false; initial-value: 0px; }
@keyframes fade-end { 0%, 90% { --fade: 48px; } 100% { --fade: 0px; } }
.fade-end {
  overflow-y: auto;
  mask: linear-gradient(#000 calc(100% - var(--fade)), transparent);
  animation: fade-end linear;
  animation-timeline: scroll(self);
}
```
A list that fits shows no fade. Browsers without scroll timelines show the plain list, so the scrollbar stays the main sign.

## Motion
Motion explains cause and place. If it explains nothing, leave it out.

| Moment | Time |
|---|---|
| Hover, press, focus | 100 to 150ms |
| Menu, dialog or popover opens | 180 to 250ms, ease-out |
| It closes | 120 to 160ms, faster than opening |

- Animate `transform` and `opacity`. Not width, height, top or left, and never `transition: all`.
- Menus grow from the button that opened them, from about 0.96 to 1, not from 0. Dialogs grow from the centre.
- A light press effect (about 0.98) suits buttons. Hover lift is only for things that can be clicked.
- Things people can drag or reverse should be interruptible. Springs help there. No bounce in work tools.
- Steps show direction: forward brings the next one in from the right, back from the left. Swap the sides in right-to-left languages. With reduced motion, change without sliding.
- Always respect reduced motion:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: .01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: .01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## Every control has all its states
Rest, hover, focus, pressed, disabled, loading, error, selected. Every data view has empty, loading, partial, error and very full.

## Check in a real browser
- Narrow phone, laptop and wide screen. Zoom to 200%.
- Keyboard only, start to finish.
- Light and dark, if both exist.
- Long names, large figures, slow network, failed request.
- Console free of errors.

## Tools
- Use the project's own libraries first. Do not add one for a single effect.
- An automatic design checker can catch repeats such as nested cards, weak contrast and small targets. Check who publishes a tool and fix its version before running it, and treat its results as hints.
- Further reading: Web Content Accessibility Guidelines, Apple Human Interface Guidelines, Material Design 3, Vercel Web Interface Guidelines.
