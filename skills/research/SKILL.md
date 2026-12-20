---
name: research
description: Research a question across code, data, documents, and the web into one sourced findings document - every claim traced to its source, the load-bearing ones verified, each labelled found, inferred, or unknown. Use when asked to investigate, look into, compare options, or gather facts before a decision or a build.
argument-hint: "[the question]"
---

# Research

Question: **$ARGUMENTS**.

## 1. Pin the question

Restate it in one sentence, with the decision it feeds and what answer would change that decision.
If the decision is unclear, ask once, then proceed on the most likely reading and say which.

## 2. Plan the sources, primary first

The code, the data, the official document, the person who owns the thing.
Then second-hand accounts: write-ups, summaries, search results.
Note what each source can and cannot show.

## 3. Gather, read-only

No tickets, messages, commits, or changes to shared systems while gathering.
For every fact, record its source as you find it: file and line, the query and its result, or the URL and the date read.

## 4. Verify what the answer stands on

Check each load-bearing claim against the primary source or a second independent one.
Re-run the query behind every number you will quote.
Try once to disprove the leading answer.
A claim met only second-hand is labelled so, never promoted to a finding.

## 5. Write one document

One markdown file beside the work it feeds (default `docs/research/<topic>.md`), following [findings-template.md](findings-template.md).
Hold its prose to `/plain-words`.
Private data stays out: ids and totals, never names or quoted personal text.

## Report

The file's path, the answer in three sentences, how sure, and the questions only the owner can answer.
