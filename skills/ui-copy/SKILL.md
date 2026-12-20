---
name: ui-copy
description: Write or rewrite the words in an interface - labels, buttons, helper text, empty states, errors, dialogs, toasts, tooltips - so each says one plain thing and nothing extra. Use when building or reviewing any screen, or when UI text is wordy, vague, robotic, or users misread a control.
argument-hint: "[screen, component, flow, or strings file]"
---

# UI copy

Run a `/plain-words` session on the interface text of **$ARGUMENTS** (default: every string the current diff adds or changes) with the UI lens.
Read [lens.md](lens.md) before writing.

The reader is the person using the screen, in the middle of a task.
Read each string where it renders, with zero, one, and many items.
Before describing what a control does, read the code behind it.
Text that misstates the product is a defect.
Prefer an element to a sentence.
Cut the text when a label, a number, a tag, or the layout already says it.
Include the messages the server sends to the screen.
Change strings where the project keeps them, and update the tests and help pages that quote them.
Flow problems route to `/ux-audit`, and rendering checks to `/visual-check`.
