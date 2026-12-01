# let-claude-cook 🧑‍🍳

> *Jimmy Cooks, but it's your agent.* Skills that let Claude cook. Don't interrupt it.

A [Claude Code](https://code.claude.com) plugin marketplace.

## Install

```bash
claude plugin marketplace add sabinshamsul/let-claude-cook
claude plugin install bruh@let-claude-cook
claude plugin install vibe-check@let-claude-cook
claude plugin install receipts@let-claude-cook
claude plugin install lore@let-claude-cook
claude plugin install are-we-cooked@let-claude-cook
claude plugin install mise-en-place@let-claude-cook
claude plugin install let-it-cook@let-claude-cook
claude plugin install the-pass@let-claude-cook
```

Or from inside a Claude Code session:

```
/plugin marketplace add sabinshamsul/let-claude-cook
/plugin install bruh@let-claude-cook
/plugin install vibe-check@let-claude-cook
/plugin install receipts@let-claude-cook
/plugin install lore@let-claude-cook
/plugin install are-we-cooked@let-claude-cook
/plugin install mise-en-place@let-claude-cook
/plugin install let-it-cook@let-claude-cook
/plugin install the-pass@let-claude-cook
```

## Plugins

| Plugin | Type | You type | Its agents | What it does |
|---|---|---|---|---|
| `bruh` | Skill | `/bruh:bruh` | none | Explains the latest output in plain English |
| `vibe-check` | Skill | `/vibe-check:vibe-check KEY` | none | Classifies a Jira ticket and suggests the next step, reusing the ticket already in your session |
| `are-we-cooked` | Skill | `/are-we-cooked:are-we-cooked` | none (borrows built-in helpers for big changes) | Finds what a change could break and proves it is safe |
| `receipts` | Skill + agents | `/receipts:receipts why ...?` | `investigator`, `synthesizer` | Explains why code is the way it is, with cited evidence |
| `lore` | Skill + agents | `/lore:lore how ...?` | `explorer`, `explainer` | Walks you through how a part of the code works |
| `the-pass` | Skill + agents | `/the-pass:the-pass 42` | `inspector` | Independent PR review: fixes findings, verifies, posts a verdict |
| `let-it-cook` | Skill + agents | `/let-it-cook:let-it-cook KEY` | `jira-clerk` (plus `the-pass:inspector`) | Takes a Jira ticket all the way to a reviewed, watched PR |
| `mise-en-place` | Hook | nothing, runs at session start | none | Builds a code graph so Claude reads fewer files |

**Skill:** a command you type; it runs in your session. **Agent:** a helper a skill starts by
itself, with a fresh memory and usually a cheaper model. **Hook:** runs on its own when
something happens.

### `bruh`: explain it like I'm five, but get it right

Your agent just dumped a wall of ticket comments, PR reviews, query results or
stack traces on you. Type `/bruh:bruh` and it turns the latest output into a
short plain-English summary:

- **The short version**: one or two sentences: good news, bad news, or still cooking
- **In plain English**: ELI5, with one everyday analogy where it actually helps
- **Tables**: whenever there's more than one of something: people, steps, dates, before/after
- **Words you'll see**: the correct technical terms, kept and explained (so you can still say them in meetings)
- **What's next**: who needs to do what, and what's blocked
- **Watch out**: what's checked vs. what someone merely claimed, and anything that looks done but isn't

It only explains. It never posts, edits or commits anything, and it only runs
when you type it.

```
/bruh:bruh                    summarise the latest output
/bruh:bruh comment 22736      summarise something specific
```

> **Why `/bruh:bruh`?** Claude Code prefixes every plugin skill with its
> plugin's name, so two plugins can each ship a `bruh` without clashing. Want
> plain `/bruh`? Copy `plugins/bruh/skills/bruh/SKILL.md` to
> `~/.claude/skills/bruh/SKILL.md` instead of installing the plugin.

### `vibe-check`: what kind of problem is this ticket?

Give it a Jira ticket key and it works out what kind of problem it is. **It reuses the
ticket already in your session** (for example after `/bruh` or an earlier read), so it
doesn't pay to read Jira twice. It only fetches what is missing, or everything if you say
`refresh`. It then tells you:

- **Ticket**: one-line summary and status
- **What's been tried**: pulled from the comments
- **Type**: query only, data bug, API/code bug, or unclear (and why)
- **Related in repo**: code, scripts or PRs that already mention it
- **Next step**: a SQL file to check the data plus the command to run it, or the likely `file:line` to fix

It's read-only: it never edits, commits, runs SQL or posts to Jira unless you ask.
It needs the Atlassian (Jira) connector, and it takes the command for running SQL
from your repo's `CLAUDE.md` or README, so document it there.

```
/vibe-check:vibe-check PROJ-150            reuse the ticket if it is already in this session
/vibe-check:vibe-check                      the ticket you were just looking at
/vibe-check:vibe-check PROJ-150 refresh     read it from Jira again
```

### `receipts`: why is the code like this?

Ask why something exists (a threshold, a workaround, a weird branch) and it sends one
investigator per evidence source you have connected, all at once: git and PRs, your
ticket tracker, docs, team chat, monitoring, error tracking, analytics. A synthesizer
then writes one answer where every claim is tagged **Direct**, **Supported**,
**Inferred** or **Speculative**, with citations, plus what nobody could find.

```
/receipts:receipts why do we retry 3 times in fetchPrices?
```

### `lore`: how does this work?

A walkthrough of a subsystem for someone new to it: overview, key concepts, the flow
step by step, where things live, gotchas. Big questions get 2 to 4 explorers tracing
different slices in parallel, then one explainer merges them.

```
/lore:lore how does the nightly price refetch work?
```

### `are-we-cooked`: what could this break?

Before you ship, it looks for breakage outside the diff (data formats, timing,
config, code three hops away), finds the one fact the change is safe because of, and
**proves it by running real code** instead of just claiming it.

```
/are-we-cooked:are-we-cooked            the uncommitted diff
/are-we-cooked:are-we-cooked PR 42
```

### `let-it-cook`: ticket to PR in one command

```
/let-it-cook:let-it-cook DATA-160
```

1. A cheap Jira helper (`jira-clerk`, Sonnet) reads the ticket and every comment and classifies it
2. Finds the code (graphify first, then the built-in Haiku `Explore` helper)
3. Smallest fix plus a failing-then-passing test, and runs the tests
4. **Stops and shows you a summary. Nothing is committed until you reply "ship it"**
5. Commits, pushes a branch and opens the PR
6. Runs **the pass** on it (below): independent review, fixes pushed, verdict posted on the PR,
   then watches the PR for CI failures and review comments
7. `jira-clerk` drafts the ticket comment (@jacky and PR link, plain-English summary, a Next steps checklist, then technical details).
   **Nothing is posted until you reply "post it"**

**Jira, step by step** (every comment is drafted first and posted only after "post it"):

| When | Status | Comment |
|---|---|---|
| Work starts | moves to *In Progress* | short "picked this up" comment |
| PR open and reviewed | | full fix comment: @jacky and PR link, plain summary, Next steps checklist, technical details |
| PR merged | moves to *Testing* | "merged, here's what to test" |
| Closing | to *Done* only if **someone else** reported the ticket and you reply "close it" | closing comment |

Tickets **you** reported are never closed by it: someone else tests and closes those.
**Request tickets** (access, role changes, admin tasks) skip the code steps: it gives you
a checklist, and when you say it's done it drafts the closing comment.

Data bugs follow the "Running SQL" rules in your own CLAUDE.md, so the company-specific
database steps live with you, not in this repo. It never merges, never pushes to the
default branch, and never runs writes against a database.

### `the-pass`: every plate checked before it goes out

```
/the-pass:the-pass 42          a PR number or link
/the-pass:the-pass             the open PR for the current branch
```

An independent `inspector` agent (Sonnet) reviews the PR knowing only what is in the PR:
title, description, linked ticket, diff and the code around it, not how it was written.
Every valid finding gets fixed, tested and pushed to the PR's own branch; a second round
checks the fixes; then it **proves the change works in the sandbox** (runs the affected
job or command read-only, or walks through the web UI in a real browser with a screenshot)
using Claude Code's built-in `run` skill; then one verdict comment goes on the PR (**Approved**, **Approved after
fixes** or **Needs attention**) with a table of findings and what happened to each.
Running it is your go-ahead to push those fixes to that PR branch. It never pushes to
the default branch, never force-pushes, never merges or approves. `let-it-cook` runs it
automatically after opening a PR. Run on its own, it also spots the ticket key in the PR
title or branch (e.g. `fix(data155)`) and drafts the Jira comment, posted only after "post it".

### `mise-en-place`: prep the kitchen before cooking

A session-start hook, nothing to type. Every time a session starts in a git repo it:

- builds or refreshes a [graphify](https://pypi.org/project/graphifyy/) code graph in the
  background (code is parsed on your machine, so **no AI tokens**)
- hides `graphify-out/` from git on that machine only (`.git/info/exclude`, never
  `.gitignore`), so it never shows up as a change
- tells Claude to answer code questions with `graphify query` / `explain` / `path` first
  and only open the files the graph points to

Needs graphify installed (`uv tool install graphifyy`). Without it, or outside a git repo,
it quietly does nothing. It builds the graph for the folder the session opens in, not
for every attached repo.

> `receipts`, `lore` and `are-we-cooked` start several sub agents, so they use more
> tokens than a normal question. All three are read-only on your code.
>
> Models, to save tokens: `bruh`, `vibe-check`, `receipts` and `lore` run on **Sonnet**,
> `lore`'s explorers on **Haiku**, and `are-we-cooked` on your session model (it is the
> one job where a missed bug costs more than tokens), with Sonnet helpers.
>
> They are adapted from `why`, `how` and `blast-radius` in
> [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (MIT).
> Each plugin carries the original licence as `LICENSE-pstack`.

## Try a plugin without installing

```bash
git clone https://github.com/sabinshamsul/let-claude-cook
claude --plugin-dir ./let-claude-cook/plugins/bruh
```

## License

MIT
