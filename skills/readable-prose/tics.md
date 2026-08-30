# The tic catalogue

Every before/after here is real, taken from `brijesh-engineering-notes` and its accepted golden file.

## The test, before any tic

**One actor, one action, readable in a single pass with nothing held open.**

This came from the author marking the lines he found clearest in an accepted rewrite. It outranks everything below it.

Three properties separated the lines he kept:

1. **A named subject with an active verb.** "The model answers from what it was handed." "The team had deployed it without connecting it to the company's own policy documents." "RAG fetches the passages the question needs, and puts them into the context window."
The lines he rejected had no actor, or an abstraction standing in for one. "Waiting does not fix this one." "With nothing hedged anywhere in it."
2. **Nothing to resolve backwards.** The reader finishes the sentence once and moves. No clause left open, no figure of speech to unpack, no antecedent to hunt for.
3. **Signposts at the joints.** See below.

**Length is not the variable.** The longest sentence in the file, 45 words, was on his keep list:

> "Instead of asking the model to answer from parametric memory (the knowledge sitting in its weights), RAG fetches the passages the question needs from an outside store, usually a vector database of your own documents, and puts them into the context window before the model is asked anything."

It survives because it is a straight line: instead of X, do A, then B, then C. A 12-word sentence he cut was harder to read than this one. Never shorten a sentence that already passes the test.

## Signposts: the one thing to add

Every other rule here deletes. This one writes.

At each joint in the argument, put a short plain sentence that carries no content and only tells the reader where they are:

> "That gap has a name."
> "So what would you actually do about this?"
> "This is the part that made it dangerous rather than just useless."
> "So what failed here? Not the model."
> "Which is also where HyDE fails."

Four of the nine lines the author picked out as clearest were signposts. They are not filler. They are the highest-value sentences in a technical explanation, because they let the reader stop holding the structure in their head.

Place one before a definition arrives, before a reversal, before a solution, and wherever the argument turns.

## What the reader feels

Three symptoms. They are what the author will report; the tics below are what actually causes them.

1. The definition arrives before the need for it.
2. Sentences do not hand off, so the reader re-orients on every one.
3. Nobody is speaking, so reading is decoding rather than listening.

## Tic 1: triads and in-sentence lists

Three-item lists stuffed inside a sentence. The most recognisable machine tic there is.

> "The model was powerful: it could explain complex financial products, draft clear summaries, and respond patiently to even the most convoluted customer questions."

Human writing names one thing and moves.

**When the triad holds real examples**, do not delete them to satisfy the rule. Keep one and make it carry weight, or split them across sentences.

> Before: "your internal CRM, your proprietary research documents, your customer records, or your compliance handbook"
> After: "Your compliance handbook was never on the public internet. Neither were the policy wordings your underwriters revised in March."

Record every example lost in the report. The author needs to rule on that trade, because it recurs constantly.

## Tic 2: no short sentences

**This is a symptom, not the disease.** Read the test above first, because sentence length is a proxy for it and a bad one.

Not "sentences are too long". The failure is that they are all the *same* length, typically 25 to 45 words with the same shape: main clause, aside, trailing subordinate clause. Uniform rhythm is tiring because there is no rest, and it is a reliable sign that no sentence was written to be read in one pass.

Never shorten a sentence that already passes the test. Shorten the ones that make the reader work, and the variance appears on its own. In the accepted golden file the range came out at 3 to 45 words without anyone targeting a range.

Short sentences must be load-bearing:

> "Then they launched it."
> "The number was wrong."
> "Her policy said four."
> "Not the model."
> "It had never seen them."

## Tic 3: em dash asides

Banned outright in this repo, and worth killing on merit. The em-dash aside is how a model avoids committing to a sentence boundary.

Removing it forces the decision: either this is a new sentence, or it is cut. Both outcomes are improvements.

Zero remaining, not few.

## Tic 4: analogies explained back

A mapping table written as prose, restating what the story already showed.

> "The advocate is the language model. The bench's question is the user query. The filing system is the vector database."

Cut it. The story already did this work.

**Do not confuse this with stating where an analogy fails.** That is real content and it stays:

> "The analogy breaks because vector search matches mathematically, not semantically."

Same family, same treatment: the wrap-up sentence that summarises what the reader just read and sells at the same time.

> "The result is an AI assistant that can answer questions about your specific documents, your specific policies, and information published yesterday, accurately and with traceability."

## The compression trap

**This rule restrains tic 2, and it is the rule most often forgotten.**

Shortening a sentence creates pressure to preserve the meaning by folding it into idiom, litotes, or a joke. What comes out is short and still tiring, because the reader now has to unpack a figure of speech to recover the literal claim.

All three sentences the author flagged in round 1 were sentences this pass had shortened:

| Compressed | What the reader had to unpack | Plain |
|---|---|---|
| "stayed patient in a way humans stop being by four in the afternoon" | a joke about human fatigue | cut it |
| "gave her a number, with nothing hedged anywhere in it" | litotes, a negative standing in for a positive | "gave her a number and it sounded certain" |
| "waiting does not fix this one" | "waiting" silently meant "waiting for a newer model to be trained" | "The knowledge cutoff at least moves: train a newer model, and last Tuesday's regulation comes in with it. Private data never comes in." |
| "because producing fluent answers is the whole of what it does" | an abstract restatement of the mechanism | "A language model always produces something. It has no way to produce nothing." |

A sentence may be short because there is less to say. It may not be short because meaning was folded into wordplay.

**When plainness and rhythm conflict, plainness wins and the sentence stays long.**

Compressed prose reads as confident to the model writing it. That is why this needs to be checked deliberately rather than trusted to judgment.

## Hand-off

Symptom 2's fix. Each sentence picks up the object of the last one, so the reader is carried rather than re-oriented.

The reference is the author's own writing:

> "There are trillions of cells in our body. Different cells have different functions. Each cell has a life cycle."

and

> "The model gave her a number and it sounded certain. The number was wrong."
> "That gap has a name. Call it the knowledge wall."
> "The wall has two sides, and they fail for different reasons."

## Need before name

Symptom 1's fix, and usually already handled if the draft has a structure guide. Check it anyway.

The concept arrives after the reader wants it. Build the pain first, then name the thing that relieves it.

Where the draft already does this, leave it alone. This skill does not restructure.
