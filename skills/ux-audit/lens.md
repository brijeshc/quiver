# UX lens

## Checklist

### Fit to the job
- Name the job each screen does for its user, in one line, before judging it.
- A screen asks only for what this kind of record needs: a trial or demo record is not walked through the full setup of a paying one.
- Warnings and steps follow what the record is for; a warning that cannot apply to this record is noise that hides the one that can.
- New parts extend the screen people already know, in its frame and its words; a redesign nobody asked for costs relearning.
- A newcomer can decode every word and rule on the screen without a manual; rules are listed where the choice is made.

### System state
- Every operation over ~1s shows progress; over ~10s shows what is happening and allows cancel.
- Success is confirmed where the user is looking, not silently.
- Current location is visible: active nav state, page titles, breadcrumbs on deep hierarchies.

### The four states of every view
- Empty: first-run guidance with the next action, never a blank region.
- Loading: skeleton or spinner; no layout jump when content lands; nothing claimed that the data may contradict.
- Error: says what happened and what to do next, in plain words, near where it happened.
- Partial: mixed success (3 of 5 uploaded) reported as such, not as success or failure.

### Forms
- Visible labels (placeholders are not labels); inline validation on blur, not on every keystroke, and never only on submit.
- User input survives errors and navigation; nothing retyped because the app failed.
- Sensible defaults for the common case; tab order follows visual order.

### Copy
- Buttons say what happens: "Delete 3 items", not "OK" or "Confirm".
- One name per concept everywhere; no internal jargon or codes surfaced to users.
- Prose doing an element's work: rules as a paragraph instead of numbered rows, numbers in a sentence instead of tiles, a change described instead of shown as Now and After.
- Wording faults route to `/ui-copy`, which rewrites them.

### Truthful controls
- A link or button lands on what its words promise, and never on an empty view.
- No action is offered that can only fail: a blocked action says why and the way out before the form opens.
- A dialog names every other record its save will change, with a count.
- A count and the list beside it agree; every count, tile, and column header says what it counts, in its label or a tooltip.

### Actions & safety
- Destructive actions: undo where possible, confirmation with consequences where not; irreversible flagged as such.
- The most common task in each flow: count the clicks; flag anything that grew steps to accommodate rare cases.
- Two people editing the same thing: the later save says so, and neither loses work unseen.

### Cognitive load
- Decisions per screen: one primary action visually dominant; secondary actions quieter.
- Rare or advanced options disclosed progressively, not weighing down the default path.
- A control shows only when it applies; a shared control appears once; a switch opens on the option people use most.
- A new number goes where readers already look for its kind, not in a new card.

### At real widths
- Walk the flow at a common laptop width and a narrow one: no horizontal scroll, no wrapped buttons or headers, numbers aligned under their headings.
- Rendering faults route to `/visual-check`.

## Report addendum

For each finding, name the flow step, what the user sees, what they needed, and the smallest change that fixes the moment.
