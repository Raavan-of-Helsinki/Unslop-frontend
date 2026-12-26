# Software: apps, dashboards, portals

People use these screens every day. Speed and clarity beat impressions.

## Structure
- The screen answers three questions in order: where am I, what needs me, what do I do next.
- No welcome banner, no wall of figures nobody acts on. A figure earns its place if someone decides something from it.
- Tables for comparing, lists for picking, cards only when items differ in shape.
- One filled main action per view. Second actions are outlined or plain. Rare ones go in a menu.
- Each button says what it does: "Send invite", "Create term", "Archive class". Not "Submit", "OK" or "Confirm".
- Screen and section headings name the thing: "Files", "Storage", "Backups". Not "Your files, finally free" or "Room to breathe".
- Put totals next to the action they affect.

## Same job, same control
- If four settings are on or off, all four are switches. Not a switch, a tick box, a dropdown and an On/Off pair.
- Before building a control, look for one the product already has. A second version needs a reason.

## Rows and tables
- A live dot or "Live" label goes only on the item that is live now, driven by real data. Not on every row, and no pulsing dot as decoration.
- When a row opens one thing, the whole row is clickable, with hover, keyboard focus and a chevron. Use a real link so it opens in a new tab.
- Rows with fields or several actions are not clickable as a whole.
- Text left, figures right, headers aligned with their column. Keep headers visible on long tables.
- Long values wrap or shorten with the full value available. They never run into the next cell.

## Dialogs
- Never open a dialog from a dialog. Put the second step inside the first, or give it a page.
- Use dialogs for short, focused tasks. Long forms get a page or side panel.
- Use a tested base for dialogs, menus and selects (native elements, Radix, Base UI, React Aria). Focus stays inside, Esc closes, and focus returns to the button that opened it.
- Unsaved work: ask before closing. Do this inside the same dialog, not in a second one.

## Forms
- Labels above fields, always visible. Help text only where people go wrong.
- Allow paste everywhere, including codes and email.
- Take any reasonable format and clean it up: spaces and dashes in a phone number, commas in an amount. If a value could be read two ways, such as 03/04/2026, show how it was understood.
- Check a field when the person leaves it, not while they type. Once an error shows, clear it as soon as the value is right.
- Do not leave Save disabled without a reason. Let people press it, then show what is missing and focus the first error.
- While saving, keep the button's label and width and add a small indicator.
- Clicking a label ticks its box, with no dead gap between them.
- Button and message agree: "Save changes", then "Changes saved".
- Keep what the person typed after an error.

## Waiting
- Answer every press within about 100ms, even if only with a pressed state.
- Under about 200ms show no spinner. Once shown, keep it about 300ms so it does not flash.
- One loading layout in the shape of the finished screen, with space reserved so nothing moves.
- **Show the result before the server confirms only for small, reversible actions** (star, tick, reorder), and undo it with a message if it fails. Never for payments, approvals or submissions. Deletions follow Undo or confirm.

## Undo or confirm
- **Can be brought back** (a file, a row, an archived item): do it at once and offer Undo in the message. No "Are you sure?".
- Keep the item recoverable after the message goes, in a bin or history. Undo works by keyboard, and the message does not vanish while it has focus or the pointer is on it.
- **Cannot be brought back** (payment, filing, sending, permanent deletion): confirm first, naming the item and the consequence.

## Drag and drop
- An item dropped near a valid place snaps into it. Show the target before release.
- Give the same result without dragging, such as Move up and Move to.

## Memory and keyboard
- Tabs, filters, search, sort and page number live in the address, so Back, refresh and shared links work. Never put personal or secret data there.
- Keep the scroll position when returning to a list.
- Every action works by keyboard with a visible focus ring. A command menu is worth it only in large tools.

## Messages
- **Error:** what happened, whether work was saved, what to do. No "Oops".
- **Empty:** what will appear here, and the button that creates the first one.
- **Delete:** name the item and say if it can be undone. The button says "Delete invoice", not "OK".
- Use the person's words, not the system's: "Notifications", not "Webhook config".

## Hit areas
Aim for 44px or more on touch screens. With a mouse a control can look smaller, but keep at least 24px, using invisible padding.
