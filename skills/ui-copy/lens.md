# UI lens for /ui-copy

Every example here is invented.

## Voice

- Speak to "you", subject then verb then object.
- The screen, the dialog, and the feature are never the subject.
  Write "Choose a team", not "New project asks which team".
- The same voice everywhere, including errors the server sends.
- No exclamation marks, no apology theatre, no jokes on an error.

## Elements before sentences

Reach for the element first.
Write a sentence only for what no element can say.

| The text is doing this | Use this instead |
|---|---|
| Listing rules or steps | Numbered rows |
| Describing which option is on | The options as chips or radios, the chosen one marked |
| Stating several numbers | Tiles, each with its label |
| Explaining a change | A Now and After panel |
| Defining a term | A tooltip on the term |
| Comparing choices | A small table |
| Saying a field is optional or locked | The field's own state and tag |

## Labels

- A label names what the field holds.
  Write "Expiry date", not "When it happened".
  Write "Seats to add", not "Number".
- A label that needs helper text to be understood is the wrong label.
- Sentence case. No trailing colon or period.
- A placeholder is an example, never the label.

## Buttons and links

- Verb plus object, saying what happens: "Add 3 seats", "Delete project".
  Never "OK", "Submit", "Confirm", "Yes".
- The button, the dialog title, and the success message use the same words for the same action.
- A link promises where it lands.
  "See open projects" must list open projects only.
  If it lists all of them, it reads "See its projects".
- Never offer an action that can only fail.
  Hide it, or disable it with the reason shown.

## Helper text

- Keep a line under a field only when it changes what the person types or chooses.
- Cut a line that restates the label, states the obvious, or says who may edit.
- One short example beats a paragraph when the idea is abstract.

## Dialogs

- The title names the action and its object: "Remove Dana from Atlas?".
- The body says what changes, with counts.
- Name every side effect on other records before the person saves: "2 open invoices move to the new owner".
- For a change of value, show Now and After.
- No text that repeats the title.

## Blocked actions

- Say why, and the way out, before the person fills in a form: "Atlas has 2 open projects. Close or cancel them before you archive the workspace."
- Offer the route to the way out as the button.
- Never let the server refuse what the screen could have explained.

## Errors

- What happened, then what to do, in the words of the screen around it.
- Next to the field or action that caused it.
- No codes, no stack text, no blame.
- A conflict says whose change won and what the person now sees: "Someone changed these prices after you opened them. You now see their values. Check and save again."

## Empty and waiting states

- Empty: what belongs here and the one next action.
- Nothing needed: say so and why, so it does not read as missing.
- Loading: never show a claim that may turn out false once the data arrives.

## Numbers, counts, and tags

- A count says what it counts: "3 open projects", not "3".
- Write the zero, one, and many forms: "No seats are left", "1 seat is left", "40 seats are left".
- A column header, tile, or tag whose meaning is not in its words gets a tooltip.
- A status is one word or two, sentence case, and the same word for the same state on every screen.

## Terms

- One name per thing, the name the users already say.
- Never rename a label people know unless asked to.
- The product's words, never the code's: no field names, ids, enum values, or internal team jargon.
- Explain a word a newcomer cannot decode where it is chosen, not in a manual.
- Use a generic example.
  Write "Public holiday", not one country's festival, and never a real customer's name.

## Punctuation

- No colon or semicolon joining two clauses.
  Write two sentences.
- No em dash.
- Full sentences end with a period.
  Labels, buttons, tags, and headings do not.

## Before and after

| Before | After |
|---|---|
| "Shown in the history to everyone who opens the workspace." (under a Reason field) | Cut. The field is "Reason". |
| "Its projects are made in the old system, so nothing here is used for them." | "This workspace runs in the old system. You manage its projects there." |
| "Bought · free 0 · 0" | Two tiles: "Bought 0", "Free 0" |
| "Only 1 seats are left." | "Only 1 seat is left." |
| "Invalid input." | "Enter a whole number, 1 or more." |
| "Are you sure?" / "OK" | "Delete 3 drafts?" / "Delete drafts" |

## Sweep

After rewriting, search the codebase for the old term and the old sentence shape.
The same fault repeats on sibling screens.
