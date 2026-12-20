# Checklist for /visual-check

Run it at each width, in each state.

## Layout

- No horizontal scroll on the page or inside a table that should fit.
- No button, tab, tag, or column header wrapping onto a second line.
- No text cut off without a tooltip or a way to read the rest.
- Nothing overlapping, and nothing touching that should have space between: a tag against its value, an icon against its label.
- A long name, a long number, and a long translation each still fit.
- A drawer or dialog taller than the window scrolls inside itself, with its buttons still reachable.
- An action that matters sits above a long list, not under it.

## Alignment

- Numbers right-aligned under their headings, at one width down the column.
- Elements that share an edge share it exactly: measure the render, not the stylesheet.
- One font size and weight for elements of the same kind in a row.

## Content

- No raw translation key, `undefined`, `null`, `NaN`, or `[object Object]`.
- Zero, one, and many read right: "No seats", "1 seat", "40 seats".
- Dates, money, and counts in one format across the screen.
- The words follow the project's voice (run `/ui-copy` when they do not).

## Behaviour

- No error in the browser console, and no failed request that the screen hides.
- No wrong claim flashed while data loads, and no jump when it lands.
- Each link lands on what its words promise, and never on an empty view.
- Each action offered can succeed for this user and this record.
- After a save, every place that shows the changed value shows the new one.
- Focus is visible, moves in reading order, and returns to its trigger when a dialog closes.

## Before reporting clean

- Scroll every screen to the bottom.
- Compare with the screen as it was before the change: nothing that worked there is lost.
