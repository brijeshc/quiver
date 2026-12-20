---
name: readable-prose
description: Rewrite finished prose so it reads like a person wrote it, killing triads, uniform sentence rhythm, em-dash asides, and analogies explained back. Voice only, never structure or facts. Use when generated text is structurally fine but tiring to read, or when notes, docs, or articles read as machine-written.
argument-hint: "[file to rewrite]"
---

# Readable prose

Target: **$ARGUMENTS**.

Voice only. Structure, headers, bold, bullets, section order, and every factual claim survive untouched.
Text that is unclear or wordy, not just machine-voiced, goes to `/plain-words`; the words on a screen go to `/ui-copy`.

## 1. Load the standard

Read `.readable-prose.md` at the repo root if it exists. It names the editable fields, frozen fields, and golden files. [profile.md](profile.md) has its schema and what to do when it is absent.

Read every golden file and its `.notes.md` companion before writing a word.
A `.notes.md` outranks [tics.md](tics.md) wherever they disagree.

## 2. Read the whole file

One file per run, never one section.
An analogy opened in one section and developed in another is only visible whole; cut the duplicate.

## 3. Rewrite in place

Every sentence must pass the clarity test at the top of [tics.md](tics.md): one actor, one action, readable in one pass with nothing held open. Never shorten a sentence that already passes. Then hunt the tics there, and put a plain signpost at each joint in the argument.

Frozen inside editable prose regardless of profile: numbers, units, dates, formulas, complexity classes, a term's first definition, and any passage stating where an analogy breaks.

Invented scenarios are allowed. An invented figure is allowed only inside an invented scenario, never attached to a real named system, product, company, or measurement.

Speaker: "we", "us", "you", and direct questions. Never an invented memory, opinion, or experience. Where a personal aside would earn its place, leave one slot per file and write nothing into it:

```
<!-- HUMAN: what would help here -->
```

## 4. Verify

Zero em dashes.
If the prose is in source files, run the repo's type check or build; revert on failure.

## Report

Every tic removed with its before and after. Every fact touched. Every triad whose examples were lost. Any translation left stale. The slot placed. The verify command and its result.
