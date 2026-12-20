---
name: deep-review
description: Review a diff, branch, PR, or file for real bugs - logic, concurrency, lost updates, edge cases, error handling, security, broken contracts - reported with severity and evidence, never style nitpicks. Use when asked to review code, check a PR, or judge changes before merge.
argument-hint: "[diff | branch | PR number | file paths]"
---

# Deep review

Target: **$ARGUMENTS** (default: the current uncommitted diff; if clean, the current branch vs the default branch).

## Ground rules

- Review the behavior, not the style: formatting, naming taste, and "I would have done it differently" are out of scope unless they hide a bug (readability has `/readable`).
- Every finding needs evidence: quote the line, state the input or sequence that triggers the problem, and what goes wrong. If you cannot construct the failing case, downgrade to a question.
- Read the surrounding code, not just the diff: callers, shared state, every other way in to the same data, invariants established elsewhere.
- Verify before reporting: read any failing CI first; run existing tests; check any claim checkable in 30 seconds.
- Say of each finding whether the change introduced it or it was already there.

## Size it

More than one repo or PR, or past roughly 1,500 changed lines: read [large-reviews.md](large-reviews.md) and slice the review before hunting.

## Hunt

Work through [hunt-list.md](hunt-list.md) in its priority order.

## Report

Group by severity; each finding gets file:line, a one-line summary, the triggering scenario, and a fix direction.

- 🔴 **Blocker** - breaks production or corrupts data; fix before merge.
- 🟠 **Should fix** - real bug on a plausible path, or a trap for the next editor.
- 🟡 **Question** - suspicious but possibly intentional.

End with a verdict (approve / approve with fixes / request changes) and one sentence on the change's health.
Found nothing? List what was checked; an empty review must prove it looked.

## Fixing

Asked to fix what the review found? Follow [fix-round.md](fix-round.md).
