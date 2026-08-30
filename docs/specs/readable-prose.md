# Spec: readable-prose

## Goal (one sentence)

A quiver skill that runs as a voice-only rewrite pass over a finished draft, killing the sentence-level tics that make LLM prose tiring to read, held to a standard set by golden files that encode Brijesh's taste rather than a proxy for it.

## Users and trigger

- Brijesh, on `brijesh-engineering-notes` first, then on any prose in any repo.
- Public quiver users, as a general prose repair skill.
- Trigger: LLM prose is structurally correct and still exhausting to read.
`CONTENT-GUIDE.md` is 1256 lines and its structure rules are working.
`src/data/aiRag.ts` opens on a Pune insurance failure, pauses to make the reader think, and states where its analogy breaks.
The failure is one level below structure, in the sentences.

## The diagnosis this skill is built on

Three symptoms the reader feels:

1. The definition arrives before the need for it.
2. Sentences do not hand off to each other, so the reader re-orients on every one.
3. Nobody is speaking, so reading is decoding rather than listening.

Four tics in the text that cause them:

1. **Triads and in-sentence lists.**
"explain complex financial products, draft clear summaries, and respond patiently to..."
"your internal CRM, your proprietary research documents, your customer records, or your compliance handbook"
The most recognisable AI tic there is.
2. **No short sentences.**
Nearly every sentence in `aiRag.ts` runs 25 to 45 words with the same shape: main clause, aside, trailing subordinate clause.
Uniform rhythm is what makes reading tiring, because there is no rest.
The target is variance, not a maximum.
3. **Em dash asides.**
Forbidden outright by the global `CLAUDE.md`, and used in nearly every paragraph of the notes.
Beyond the rule, the em-dash aside is how a model avoids committing to a sentence boundary.
Removing it forces the decision: either this is a new sentence, or it is cut.
4. **Analogies explained back.**
"The advocate is the language model. The bench's question is the user query."
A mapping table written as prose, restating what the story already showed.
Same family as the wrap-up sentence: "The result is an AI assistant that can answer... accurately and with traceability."

What is explicitly **not** a problem: bold, headers, bullets, and the overall section structure.
Those stay exactly as they are.

## The test

Found by asking the author to mark the lines he found clearest in the accepted rewrite, after the cuts had already been ruled on.

**One actor, one action, readable in a single pass with nothing held open.** This outranks every tic above.

His keep list settled a question the tic catalogue had got wrong. It included the longest sentence in the file, 45 words, and excluded a 12-word one. Length was never the variable. What separated them was a named subject with an active verb, and nothing left for the reader to resolve backwards. "The model answers from what it was handed" passes. "Waiting does not fix this one" does not.

Four of the nine lines he picked carried no content at all. They were signposts sitting at the joints of the argument: "That gap has a name." "So what would you actually do about this?" "This is the part that made it dangerous rather than just useless."

**That produced the skill's first generative rule.** Every other rule deletes; this one writes. Put a short plain orienting sentence before a definition arrives, before a reversal, before a solution, and wherever the argument turns.

Consequence for tic 2: sentence-length variance is demoted from a goal to a symptom. Shorten only the sentences that make the reader work, and the variance appears on its own.

## The compression trap

Found by red-lining round 1 of `golden/rag-overview.md`.
Brijesh flagged three sentences as hard to follow, and all three were sentences the pass had *shortened*.

Tic 2 above demands short sentences.
Shortening creates pressure to preserve the meaning by folding it into idiom, litotes, or a joke.
What comes out is short and still tiring, because now the reader has to unpack a figure of speech to recover the literal claim.
The pass had traded one kind of unreadability for another.

| Compressed | What the reader had to unpack | Plain |
|---|---|---|
| "stayed patient in a way humans stop being by four in the afternoon" | A joke about human fatigue | Cut it |
| "gave her a number, with nothing hedged anywhere in it" | Litotes, a negative standing in for a positive | "gave her a number and it sounded certain" |
| "waiting does not fix this one" | "Waiting" silently meant "waiting for a newer model to be trained" | "The knowledge cutoff at least moves: train a newer model, and last Tuesday's regulation comes in with it. Private data never comes in." |

**The rule.** A sentence may be short because there is less to say. It may not be short because meaning was folded into wordplay.
If the reader has to reconstruct a literal claim from a figure of speech, the sentence has failed, however short it is.

**This outranks tic 2.** When plainness and rhythm conflict, plainness wins, and the sentence stays long.
This is the one rule in the skill that exists to restrain another rule, and it is the rule most likely to be forgotten, because compressed prose reads as confident to the model writing it.

## The reference

The voice target is Brijesh's own 2018 blog post on telomeres and the second law of thermodynamics.
"There are trillions of cells in our body. Different cells have different functions. Each cell has a life cycle."
Short declaratives that chain, a question posed directly to the reader, a concrete image before any abstraction, and no wrap-up.
The blog post is the north star for voice but is not itself a golden file, because it is popular-science biology with no code, no formulas, and no precision requirements.

## In scope

- A `readable-prose` skill in the quiver, general enough to run on prose in any repo.
- A per-repo profile, so `brijesh-engineering-notes` can declare its editable fields, its frozen fields, and its golden files.
- The golden file set for `brijesh-engineering-notes`, produced by red-lining.

## Out of scope (explicit)

- Any change to structure, section order, headers, bold, or bullets.
- Regeneration of content. The pass rewrites what exists, it does not research or extend.
- A script gate on prose metrics. Rejected in favour of golden files.
Metrics like em-dash count and sentence-length variance are diagnostic output, never a build gate.
- Hindi translation upkeep beyond marking translations stale.

## Behavior

### Unit of work

**One note per invocation.** Chosen over per-section because symptom 2, hand-off, occurs across section boundaries as well as within them, and a per-section pass cannot see it.

Cost of that choice: a note file is 60KB to 135KB.
`src/data/aiRag.ts` is 86KB across 11 sections, roughly 22k tokens.
This is affordable one note at a time and is not a bulk sweep.
169 files in `src/data/` export `SystemArchSection` or `DataStructureSection`.
`revisionCards.ts` is 3MB and is not a note.

### Happy path

1. Read the whole note file.
2. Read the golden files and, more importantly, their `.notes` companions.
3. Rewrite the editable fields only, in place, preserving TypeScript syntax.
4. Emit a change log: every tic removed, every fact touched, every place the pass declined to act.
5. Run `tsc -b` before declaring done. Non-negotiable, because the pass edits TypeScript string literals.
6. Leave at most one human slot.

### The field allowlist

The freeze rule turns out to be mechanical rather than a judgment call, because `src/types/content.ts` already separates prose from load-bearing content.

**Editable.** All of these reach the browser through `dangerouslySetInnerHTML`, see `src/components/ContentPage.tsx:946,952,1007,1016,1026,1042,1049`.

| Field | Type |
|---|---|
| `content[]` | `SystemArchSection` |
| `analogy.body` | `SystemArchSection` |
| `history` | `SystemArchSection` |
| `realWorld[]` | `SystemArchSection` |
| `keyPoints[]` | `SystemArchSection` |
| `misconceptions[].misconception`, `.reality` | `SystemArchSection` |
| `furtherReading[].description` | `SystemArchSection` |
| `description` | `PageIntro` |

**Frozen.** `id`, `title`, `subtitle`, `codeExample`, `codeExamples`, `mermaidChart`, `complexityTable`, `images`, `diagramType`, and every field of `QuizQuestion`.

Inside editable prose, these stay untouched regardless: numbers, units, dates, formulas, complexity classes, a term's first definition, and any "the analogy breaks here because..." passage.

Note the distinction that decides case after case.
"The advocate is the language model" is a mapping table and gets cut.
"The analogy breaks because vector search matches mathematically, not semantically" is real content and stays.
Verma states where an analogy fails.
He does not translate it line by line.

### Invention rule

The pass may invent scenarios, examples and analogies freely, and may not contradict the draft's technical claims.

Invented **figures** are allowed only inside an invented scenario.
They may never attach to a real named system, product, company, or measurement.
"A list of ten million items" is fine.
A latency number for a named database is not.

### The speaker

Allowed: "we", "us", "you", and direct questions to the reader.
Forbidden: invented memories, invented opinions, invented professional experience.
The pass writes as a guide half a step ahead of the reader, never as an autobiographer.

Where a genuine personal aside would earn its place, the pass leaves a slot instead of writing one:

```
<!-- HUMAN: one line here about watching this happen in your own work -->
```

This works, and the mechanism is worth recording.
`src/utils/md.ts` rewrites only backticks and `**bold**`, and escapes `<` only inside backticks.
Everything else passes through untouched into `dangerouslySetInnerHTML`, so the browser parses the comment as a comment and renders nothing.
Constraint: slots may only be placed in the editable fields listed above, because those are the ones on that render path.

At most one slot per note.
A script lists all open slots across the repo.
Unfilled slots never fail the build.

### Edge cases

| Situation | Expected behavior |
|---|---|
| Section has `translations.hi.content` populated | Rewrite the English and mark the Hindi stale in the change log. 7 files declare `translations`, 3 have Hindi populated, so this is bounded. Never silently leave a translation pointing at replaced text |
| Cutting a triad would lose real examples | Keep one example and make it carry weight, or split across sentences. Never delete the examples to satisfy the tic rule |
| A frozen number sits inside a sentence being rewritten | Rewrite around it. The number, its unit, and what it is a number of all survive intact |
| The draft's structure is wrong, not just its voice | Report it, do not fix it. Structure is `CONTENT-GUIDE.md`'s job and this pass stays in its lane |
| An analogy appears in section 1 that section 2 develops in full | Cut the section 1 version. This is the case that justifies per-note over per-section |
| `tsc -b` fails after the rewrite | Revert and retry. Never leave the repo un-buildable |
| No golden files exist yet for a repo | Run on the general rules and say plainly that the pass is running without a taste reference |

## Constraints

- No em dash anywhere in output. Zero, not "few".
- Plainness outranks rhythm. A sentence stays long rather than becoming a short one the reader has to decode.
- Structure, headers, bold and bullets survive the pass unchanged.
- The pass edits TypeScript string literals, so apostrophes, backticks and template-literal syntax need care, and `tsc -b` is the gate.
- Golden files come from red-lining a draft, never from composition against a blank page.
- Each golden file has two artifacts: `golden/<id>.md` for the text and `golden/<id>.notes.md` for Brijesh's reasons.
The reasons are the more valuable half, because "cut this, it is summarising what I just read" generalises to notes the pass has never seen.
- Golden files are written sentence-per-line, which makes the rhythm visible as line lengths and turns red-lining into a line diff.

## Consequential decisions

| # | Decision | Made against |
|---|---|---|
| 1 | Rewrite pass on finished drafts, not a generation-time guide | A second guide asking nicely repeats the existing failure |
| 2 | Golden-file regression, not a script gate | Rejected the money-overflow Decision 36 pattern despite it being the only mechanism with evidence in these repos, because metrics are a proxy for taste and golden files are the thing itself |
| 3 | Free invention of examples | Flagged at decision time: invented material lands in notes Brijesh studies from. Bounded afterwards by the figures rule |
| 4 | Per-note, not per-section | Costs 22k tokens a note. Buys cross-section hand-off |
| 5 | Guide voice plus a human slot | Flagged at decision time: 169 notes with unfilled slots is a backlog that may never get filled. Mitigated by capping at one and never gating the build |

## Done when

- [ ] `golden/rag-overview.md` and its `.notes.md` exist and Brijesh has accepted the text as his voice.
- [ ] At least one more golden file exists from a non-AI topic, to prove the voice transfers.
- [ ] The `readable-prose` skill exists in the quiver and passes the `docs/WRITING-SKILLS.md` no-op test.
- [ ] The pass has run on a note it has never seen and Brijesh accepted the output without red-lining it.
- [ ] `CONTENT-GUIDE.md` section 2.1 is trimmed to structure only, with voice delegated to the skill.
- [ ] `npm run build` passes on the rewritten notes.
