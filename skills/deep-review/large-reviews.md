# Large reviews for /deep-review

Read this when the target spans more than one repo or PR, or passes roughly 1,500 changed lines.
One reader loses the thread on a change that size, so slice it.

## Slice by behaviour, not by file count

- Each slice is one area a person could explain: "course settings", "client screens", "the old admin endpoints".
- One slice owns the seams: the contract between the repos or services (every field one side sends and the other reads), deploy order, and old client against new server.
- Two to four slices is typical.
  More slices than that means the change should have been several.

## Independent reviewers

When subagents are available, give each slice to its own reviewer, started together.

- Give each the code to read, the hunt list, and its slice.
  Never give a reviewer your suspicions or conclusions: a reviewer handed a hypothesis returns it confirmed.
- Tell each what the other slices cover, so nobody re-reviews a neighbour's files and nobody assumes the seam is someone else's.
- Reviewers are read-only.
  If they may run tests against one shared database or port, name the single reviewer who may.
- Ask each for findings in the report format, plus what it checked and found clean.

No subagents available: review the slices one after another, and write the seam slice last, when both sides are fresh.

## When the findings come back

- **Verify every finding yourself against the code before it enters the report.**
  A reviewer's finding arrives in the same confident voice whether it is right or wrong.
- A finding two reviewers reached independently goes to the top of its severity.
- Drop duplicates, keep the clearer scenario.
- "Checked, nothing found" lines become the report's coverage section.
- A reviewer's question that you can answer from the code is answered, not passed on.

## Do not slice

A change under the threshold, a single file, or a review the author needs in minutes: one careful pass beats the overhead.
