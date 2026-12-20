---
name: feedback-round
description: Work through a batch of feedback to done - review notes, annotated screenshots, QA comments, a stakeholder's list - every note read, grouped by cause, decided, fixed, checked in the real thing, and answered one by one. Use when someone hands over several pieces of feedback on a screen, a document, or a feature.
argument-hint: "[folder, file, or list of feedback]"
---

# Feedback round

Feedback: **$ARGUMENTS**.

## 1. Read all of it before fixing any

Open every note and screenshot.
Write a ledger: one row per note, in the giver's own words, numbered as they numbered it.
A note that is a question gets an answer, not a change.

## 2. Find the cause behind the notes

Group the rows that share a cause.
Three notes about odd wording on one screen are one problem with how the screen speaks, not three string edits.
For each group, name the job the thing does for its user, then place the complaint: the words, the element, the flow, or the model underneath.
Fix at the deepest level the notes support.

## 3. Split their decisions from yours

What the product does, who may do it, and what data means are the giver's decisions.
Ask those in one batch: what exists today, the options, your recommendation first.
Wording, layout, and anything cheap to reverse you decide, and list as a choice they can change.
Keep working on everything the answers do not block.

## 4. Fix, then sweep

Fix every row.
Then look for the same fault where the notes did not point: the sibling screens, the shared component, the repeated phrase.
A defect found on the way is fixed and listed, never left.

## 5. Check it as the giver will see it

Check each row in the real thing: the running app or the rendered document, never the source.
Screens go through `/visual-check`; their words through `/ui-copy`.

## Report

The ledger, completed, following [ledger.md](ledger.md): each note, what the giver sees now, and where.
Then the choices made for them, the questions still open, and anything not done with the reason.
Never mark a note done that was not checked in its final form.
