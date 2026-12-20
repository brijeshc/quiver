---
name: visual-check
description: Check a UI change in a real browser before calling it done - real data, every state, two widths - and fix whatever looks off. Use after building or changing any screen, before opening a PR, or when asked to verify, QA, or screenshot a UI.
argument-hint: "[pages, flow, or component to check]"
---

# Visual check

Target: **$ARGUMENTS** (default: every screen the current diff touches).

Passing tests say the code runs.
Only the rendered screen says it is right.

## 1. Set up without side effects

Run the build under review against realistic data.
Prefer a local server.
On a shared environment, intercept the writes or use throwaway records; never save over data other people rely on.
Write down what was real and what was stubbed.

## 2. Walk every state

For each screen: many rows, one row, none, loading, failed, and the view of someone with fewer permissions.
Open every dialog, menu, tooltip, and drawer the change touches.
Submit each form once valid and once invalid.

## 3. Look at two widths

A common laptop width (1366) and a narrow one (near 1100, or the smallest the product supports).
At each width, go through [checklist.md](checklist.md).

## 4. Fix and look again

Fix every defect seen, including ones outside the change that sit on the same screen.
Re-check each fix at both widths.
A crash caused by a stub the real server could never send is a stub to correct, not a finding; then confirm the real server cannot send it.

## 5. Clean up

Stop the servers you started.
Remove stubs, intercepts, and temporary builds.
Keep screenshots out of the repository.

## Report

The screens and states walked, the widths, what was stubbed, each defect found with its fix, and anything left with the reason.
Show before and after screenshots where the host can display them.
