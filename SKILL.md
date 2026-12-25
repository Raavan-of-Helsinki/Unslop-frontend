---
name: unslop-frontend
description: Clean-up rules that make a screen plain, calm and finished - cut extra wording, coloured edges, badges and stacked pop-ups. Use when designing or building a NEW Audia area or screen, together with audia-design, and for the later clean-up pass once the owner starts it. Not a reason to change existing screens on its own.
---

# Unslop the front end

Source: the owner's video "How to unslop your UI, part 1" (@gkurttech, 25 Dec 2026, CONV-003391). When a rule here disagrees with `audia-design` or an owner decision, those win.

## When to use it (owner, 25 Dec 2026, CONV-003395)
- **Now:** only on a new area or screen.
- **Not now:** no search through existing screens and no separate clean-up work. The SME simplification comes first.
- **Later:** after the SME simplification, the other jobs and the bug fixes, one clean-up pass over the whole software, when the owner starts it.

## The ten rules
1. **No coloured left borders.** Rows and cards use space, a plain border or a thin divider. Thin neutral dividers between figures are fine.
2. **Delete extra text.** Remove a line that repeats the heading, the field label or the button.
3. **Never open a pop-up from a pop-up.** Put the second step inside the first, or on the page.
4. **Plain copy.** Name the thing: "Storage", not "Room to breathe". A button says what it does.
5. **Critique, then delete more.** When the screen looks finished, review it once and remove what nobody would miss: greetings, figures nobody acts on, filters on short lists, repeated details.
6. **Badges are for exceptions.** Colour marks what needs attention. Normal and finished items are quiet text.
7. **No layout shift.** Reserve the space for whatever loads later, so nothing moves under the pointer.
8. **Make the full row clickable** when the row opens one thing, with a hover state and keyboard access. Not for rows with input boxes or several actions.
9. **Study real apps.** Look at how good products solve the same screen, and put totals and main buttons where people expect them.
10. **One skeleton.** One loading layout in the shape of the finished page, not several different ones.

## Never delete in Audia
- The test objective, the basis of a figure, "Recomputed by Audia" line by line, reasons for judgements, and what is still needed from the auditor.
- The status in words: Complete, Closed by judgement, Outstanding. Colour alone is not enough.
- The several Run buttons (deliberate), and any warning, blocker or date the auditor relies on.
- Test for a line: would a first-time auditor make a mistake or get stuck without it? If yes, keep it and shorten it.

## Steps for a new screen
1. Design it with `audia-design`.
2. Go through the ten rules and list what was cut and why.
3. Do one more round of rule 5.
4. Compare before and after screenshots at 1366 px. Check that every figure, status and action is still there.
5. The reviewer checks the "Never delete" list.
