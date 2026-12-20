---
name: data-fix
description: Prepare a one-time data correction as a reviewable script with a dry run, a backup, a rollback, and a verify query, rehearsed on a scratch copy - never an ad-hoc UPDATE. Use when production or shared data is wrong and must be corrected by hand, or a backfill must run once.
argument-hint: "[what is wrong, and where]"
disable-model-invocation: true
---

# Data fix

Defect: **$ARGUMENTS**.

**Iron rule: you write and rehearse the script; a person runs it on shared data.**
Run it there yourself only when told to, in so many words, for this script and this environment.

## 1. Prove the defect, read-only

Query the environment that will be fixed, not a copy that may have drifted.
Record the count of wrong rows and a sample of their ids.
Ids and totals only: no names, emails, or free text in anything you save.

## 2. Close the cause

A data fix for a bug still live has to be run again.
Fix the code first, or state why the wrong rows cannot appear again.

## 3. Write the script

Follow [script-shape.md](script-shape.md).
One transaction.
It selects rows with the predicate that proved the defect.
Dry run by default: it prints what would change and changes nothing.
It stops when the row count differs from the count you recorded.
It copies the old values to a backup before changing them.
It touches only rows still wrong, so a second run changes nothing.

## 4. Write its companions

A rollback that restores from the backup.
A verify query that returns no rows when the fix holds.

## 5. Rehearse on a scratch copy

Dry run, real run, verify, rollback, verify again.
Show the output of each.

## Deliverable

The script, the rollback, the verify query, and a run sheet: the order to run them, the expected counts, and when the backup may be dropped.
Keep them where the project keeps one-time scripts, and out of the application's migrations.
