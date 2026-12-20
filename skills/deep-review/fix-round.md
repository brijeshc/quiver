# The fix round for /deep-review

Read this when asked to fix what a review found, yours or someone else's.

## 1. Confirm each finding first

Reproduce it, or read the code until the failing sequence is certain.
A finding you cannot confirm goes back as a question with what you checked.
Never fix on a reviewer's word alone.

## 2. Sort

- **Blockers and should-fix**: fix all of them in this round.
- **Questions that are yours**: technical, cheap to reverse. Decide, fix, and list the decision.
- **Questions that are the author's**: what the product does, who may do it, what data means. Leave the code, and hand each over with what exists today and a recommendation.
- **Already there before the change**: fix when it sits on the path of the change; otherwise list it.

## 3. Fix at the cause

- Start each fix with a test that fails without it.
- Fix where the problem starts.
  A stale-write bug is closed at the server, which checks the value the person saw; a smaller client payload alone only narrows it.
- Keep the fix as small as the cause allows: no opportunistic rewrites in a fix round.

## 4. Sweep for siblings

For every confirmed bug, search for the same shape elsewhere in the change: the other dialog, the other endpoint, the other count.
Reviewers sample; the sweep is yours.

## 5. Run what the fixes touch

The suites of every area changed, the type check and linters, and any query-count or performance tests: a fix that adds one query can fail a budget test far from the code.
Tell a failure your fix caused from one that only happens on your machine by reading the trace, not by assuming.

## 6. Land it as one round

- One push per repo for the whole round, in dependency order.
- Never rewrite history that others have seen.
- Add a "Review round" section to each PR description: what was found, what was fixed, what was left and why.
- Watch CI to green before reporting.

## Report

Each finding with its outcome: fixed (and the test that guards it), left to the author (and the recommendation), or not a bug (and why).
Then the checks run, with their results.
