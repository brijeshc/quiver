# Installing Quiver

Four ways to install, depending on how you want to use it. If unsure, use **Method 1 (npm)**.

| Method | Skill names | Scope | Updates | Best for |
|---|---|---|---|---|
| 1. npm CLI | `/ask-me` | All your projects (or one, with `--project`) | re-run `npx @brijeshc2049/quiver install` | Most people - one cross-platform command |
| 2. Plugin marketplace | `/quiver:ask-me` | Wherever enabled | `/plugin marketplace update` | Native, versioned, zero file copying |
| 3. Personal copy | `/ask-me` | All your projects | `git pull` + re-copy | Editing skills locally |
| 4. Project copy | `/ask-me` | One project (and teammates via git) | committed with the repo | Teams standardizing a repo |

> **Prerequisite:** Claude Code installed and authenticated ([official quickstart](https://code.claude.com/docs/en/quickstart)).
> Skills work in the CLI, the desktop app, and the IDE extensions.

---

## Method 1 - npm CLI (recommended)

One cross-platform command, no `git clone`, no OS-specific copy syntax.
Requires Node.js 16.7+.

```bash
npx @brijeshc2049/quiver install            # all skills -> ~/.claude/skills  (GLOBAL, the default)
npx @brijeshc2049/quiver install --project  # all skills -> ./.claude/skills  (this repo only, commit it)
```

**Global vs. project - what actually happens:**

| You run… | Skills land in | Visible in |
|---|---|---|
| `npx @brijeshc2049/quiver install` | `~/.claude/skills` (`%USERPROFILE%\.claude\skills` on Windows) | **every** project |
| `npx @brijeshc2049/quiver install --project` | `./.claude/skills` under the current directory | that one repo (and teammates, if committed) |

Global is the default - you do **not** pass a flag to install globally. If skills only show up in a single project, you ran it with `--project`; re-run without that flag.

**`npm install` ≠ `quiver install`.**
Running `npm install @brijeshc2049/quiver` only downloads the package into a local `node_modules/`, and Claude Code does **not** read skills from `node_modules`.
The step that actually places skills is the **`quiver install` command**, which copies the skill folders into your Claude Code skills directory.
Running it through `npx` (as above) does both - fetch and place - and leaves no global npm install behind.

**Only want some skills?** Name them; required cores are pulled in automatically, so you never end up with a wrapper missing its core:

```bash
npx @brijeshc2049/quiver install ask-me design-mood deep-review
# -> also installs: interviewing (for ask-me), design-dna (for design-mood)
```

Useful flags:

| Flag | Effect |
|---|---|
| `--project`, `-p` | Install into `./.claude/skills` instead of `~/.claude/skills` |
| `--dir <path>` | Install into an explicit directory |
| `--dry-run`, `-n` | Show what would be copied, change nothing |
| `list` | `npx @brijeshc2049/quiver list` - print all skills (cores marked `*`) |

### Update

Re-run the same command; existing skill folders are replaced with the current version.

```bash
npx @brijeshc2049/quiver@latest install
```

> Maintainer note: new versions are published to npm automatically by GitHub Actions on a version bump - see [docs/RELEASING.md](RELEASING.md).

### Uninstall

Delete the skill folders from `~/.claude/skills/` (each Quiver skill is one folder). There is nothing else to remove - `npx` leaves no global install behind.

---

## Method 2 - Plugin install (marketplace)

Installs Quiver as a versioned plugin - **native to Claude Code, with no file copying at all**.
Skills are namespaced (`/quiver:ask-me`), which prevents any name collisions and gives you clean updates.

Inside Claude Code:

```text
/plugin marketplace add brijeshc/quiver
/plugin install quiver@quiver
```

Then restart or run `/reload-plugins`.
Invoke skills as `/quiver:ask-me`, `/quiver:design-mood calm`, etc.

### Update

```text
/plugin marketplace update quiver
```

### Uninstall

```text
/plugin uninstall quiver
```

### Try it without installing

From a local clone, load the plugin for one session:

```bash
claude --plugin-dir ./quiver
```

---

## Method 3 - Personal copy (edit skills locally)

Copies skill folders into your personal skills directory.
Available in every project, short names, fully editable.

**macOS / Linux / Git Bash on Windows:**

```bash
git clone https://github.com/brijeshc/quiver.git
mkdir -p ~/.claude/skills
cp -r quiver/skills/* ~/.claude/skills/
```

**Windows PowerShell:**

```powershell
git clone https://github.com/brijeshc/quiver.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse quiver/skills/* "$env:USERPROFILE\.claude\skills\"
```

**Only want some skills?** Copy just those folders, but keep wrappers with their core:

| If you copy… | Also copy |
|---|---|
| `ask-me` or `design-discussion` | `interviewing` |
| `security-audit`, `design-audit`, `ux-audit`, or `a11y-audit` | `auditing` |
| `ui-copy` or `research` | `plain-words` |
| any `design-*` style skill | `design-dna` (its rules are the foundation) |
| everything else | nothing - standalone |

```bash
cp -r quiver/skills/ask-me quiver/skills/interviewing quiver/skills/design-dna ~/.claude/skills/
```

### Verify

1. Restart Claude Code **if `~/.claude/skills/` did not exist before** (a brand-new top-level skills directory is only watched from startup; changes inside an existing one are picked up live).
2. Type `/` - Quiver skills appear in the menu (`/ask-me`, `/deep-review`, …).
3. Or just ask: `What skills are available?`

### Update

```bash
cd quiver && git pull && cp -r skills/* ~/.claude/skills/
```

**Updating from Quiver 1.x:** two skills were renamed in 2.0 (`harden` -> `security-audit`, `a11y` -> `a11y-audit`).
Delete the old folders after copying:

```bash
rm -rf ~/.claude/skills/harden ~/.claude/skills/a11y
```

### Uninstall

Delete the skill folders from `~/.claude/skills/` (each Quiver skill is one folder, named exactly as in this repo's `skills/`).

---

## Method 4 - Project copy (share with your team)

Same as Method 3, but into the project's `.claude/skills/` directory, committed to version control.
(Or just use `npx @brijeshc2049/quiver install --project` from Method 1, which does the copy for you.)
Everyone who clones the repo gets the skills.

```bash
mkdir -p .claude/skills
cp -r path/to/quiver/skills/* .claude/skills/
git add .claude/skills && git commit -m "add quiver skills"
```

Notes:

- If a personal skill and a project skill share a name, the **personal one wins**. Keep one copy per name to avoid confusion.
- Project skills run after teammates accept the workspace **trust dialog** - normal for anything checked into a repo. (`/ship` declares `allowed-tools` for read-only git commands plus `git add`/`git branch`; that pre-approval activates only once the workspace is trusted.)
- A common pattern: project install for the team's shared baseline (`deep-review`, `readable`, `ship`, the audit family), personal install for individual preferences (design suite).

---

## Troubleshooting

**Skills don't appear in the `/` menu.**
- Copy-based installs (Methods 1, 3, 4): confirm the layout is `skills-dir/<skill-name>/SKILL.md` - e.g. `~/.claude/skills/ask-me/SKILL.md`. A nested `~/.claude/skills/skills/ask-me/` (double `skills`) is the most common manual-copy mistake.
- If the top-level skills directory was created fresh, restart Claude Code once.
- Plugin (Method 2): run `/reload-plugins`, and remember the namespace - type `/quiver:` to see them.

**A wrapper complains its core is missing.**
`ask-me`/`design-discussion` invoke `interviewing`; the `*-audit` skills invoke `auditing`; `ui-copy` invokes `plain-words`.
Copy the core folder too (see the pairing table above).

**Claude never auto-invokes a skill that should fire.**
- Run `/doctor` - with many skills installed, the description listing budget can overflow and drop descriptions; `/doctor` shows whether that's happening.
- Phrase requests closer to the skill's description, or invoke explicitly with `/skill-name`.
- `ask-me`, `design-discussion`, `ship`, `handoff`, `to-issues`, `to-prd`, and `data-fix` are manual-only **by design** (`disable-model-invocation: true`) - Claude will never fire them on its own.

**A skill fires too often.**
Add `disable-model-invocation: true` to its frontmatter, or disable it without editing files via `skillOverrides` in settings (the `/skills` menu can write this for you: highlight the skill, press Space to cycle, Enter to save).

**Permission prompts during `/ship`.**
Expected for anything not in its `allowed-tools` list (e.g. `git commit`, `git push`) - commits and pushes should stay deliberate.
Approve per-use, or extend `allowed-tools` in `skills/ship/SKILL.md` if you accept the tradeoff.

**Edits to a SKILL.md don't take effect.**
Live reload covers SKILL.md text in existing skill directories.
For plugins, run `/reload-plugins`.
A skill already invoked in the current session keeps its loaded content for that session - re-invoke it or start a new session to pick up edits.

Still stuck? The official references: [Skills](https://code.claude.com/docs/en/skills) · [Plugins](https://code.claude.com/docs/en/plugins) · [Settings](https://code.claude.com/docs/en/settings).
