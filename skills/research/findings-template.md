# Findings template for /research

One file.
One sentence per line in prose.
Every number carries its source.

```markdown
# <The question, as asked>

Researched on <date>.
Feeds: <the decision this informs>.

## Answer

<Three sentences at most: the answer, how sure, and the one thing that would change it.>

## Findings

Each finding is one claim, its label, and its source.

| # | Finding | Label | Source |
|---|---|---|---|
| 1 | <claim> | Found | <file:line, query name, or URL with date read> |
| 2 | <claim> | Inferred | <what it was inferred from, and the step taken> |
| 3 | <claim> | Unknown | <where it was looked for and not found> |

- **Found**: seen in a primary source, or in two independent ones.
- **Inferred**: follows from found facts; the step is stated.
- **Unknown**: looked for and not found; never filled with a guess.

## Detail

<One short section per finding that needs it: the evidence, the query, the quote.>

## Options, when the question is a choice

| Option | What it gives | What it costs | What it rules out |
|---|---|---|---|

Recommendation: <one option, and the finding numbers it rests on>.

## Checked and found empty

<What was searched and turned up nothing, so the next reader does not repeat it.>

## Questions for the owner

Numbered, each able to stand alone.

1. <Question.>
   Today: <what the code or data shows>.
   Default if unanswered: <what will be assumed>.
   Blocks: <what cannot proceed without it, or "nothing">.

## Sources

<Every source used, with the date read for anything that can change.>
```

## Rules for filling it in

- The answer section is written last and read first.
- A number in the answer appears in a finding with its source.
- A finding never cites this document, a summary of it, or a model's memory as its source.
- When two sources disagree, both are shown, with which one is closer to the origin.
