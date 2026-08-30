# The repo profile

A repo tells this skill what it may touch by placing `.readable-prose.md` at its root.

## When there is no profile

Treat every markdown and text file named in the target as fully editable prose, apply the frozen-content rules from SKILL.md section 3, and state in the report that the pass ran without a profile and without a taste reference.

Do not invent a profile. Offer to write one.

## Schema

Four sections, all required.

### Editable

The fields or file patterns the pass may rewrite. When prose lives inside source files, name the fields exactly, because a field allowlist turns the freeze rule from a judgment call into a mechanical one.

### Frozen

Everything the pass may not touch even when it contains prose. Code samples, diagram source, tables, quiz text, titles, and identifiers belong here.

### Golden files

Paths to accepted reference texts and their `.notes.md` companions. The `.notes.md` is the more valuable half: it holds the author's reasons, and reasons generalise to files the pass has never seen.

### Verify

The command that proves the file still builds, and any repo-specific hazard the pass must respect.

## Hazards to declare

- **Prose inside string literals.** Apostrophes, backticks, and template-literal syntax will break the build. The verify command is not optional here.
- **Translations.** If a translated copy of the prose exists, rewriting the source silently orphans it. Declare where translations live; the pass marks them stale in the report rather than editing or deleting them.
- **The render path.** A human slot is written as an HTML comment, so it is only invisible in fields that reach the browser as HTML. Declare which fields those are. A slot in a field rendered as plain text shows up on the page as literal text.
- **File size.** Reading a whole file is required. Declare which files are too large to be notes so the pass does not attempt them.
