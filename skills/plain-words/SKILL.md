---
name: plain-words
description: Write or rewrite reader-facing text in plain, direct words - reports, summaries, proposals, emails, release notes, PR descriptions - one idea per sentence, a named actor, every number saying what it counts. Core behind ui-copy; use directly when text is wordy, vague, reads as machine-written, or needs a second read to follow.
argument-hint: "[file, text, or what to write]"
---

# Plain words

Target: **$ARGUMENTS**.
A wrapper that started this session supplies a lens file.
Read it before writing.

## 1. Name the reader

Write one line first: who reads this, what they already know, and what they do or decide after reading.
Text that changes nothing the reader does or decides is cut, not polished.

## 2. Pin the facts

List every claim, number, name, and effect the text will state, each with its source: the code, the data, the document.
Never describe an effect from memory.
Check what the product or the data really does.
A claim with no source is cut, or becomes a question for the author.

## 3. Write

Read [rules.md](rules.md) in full, then hold every sentence to it.
For a report, a deck, or any page built on data, also read [reports.md](reports.md).

## 4. Read it as the reader

Read the result in its final form (the rendered page, the screen, the sent message), never the source file.
Rewrite every sentence you read twice.
When a second agent is available, give it only the final form and the reader line, and rewrite each sentence it stumbles on.
A readability score is not evidence.
A reader who does not stumble is.

## 5. Check the facts survived

Compare the result with the list from step 2: every number, name, date, and condition unchanged.
A plainer sentence that says something false is a regression.
Restore the fact, then simplify again.

## Report

The reader line, the text, each fact changed or cut with the reason, and the open questions for the author.
