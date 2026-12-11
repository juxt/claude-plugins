# Chalk

**Human context is now the scarce resource.**
An agent produces more change than anyone can hold in their head, so what limits the work is what the human has to read, decide and remember.

Chalk manages that context: what a person takes in, when they take it in, and what they can safely let go of.

It keeps the session's journal, and writes issues, commits and PRs in a style that lets the reader focus on what's important to them at the time: drilling down into the details when they need them, and not getting bogged down in them when they don't.

## The intent stack

**Each artefact carries the part of the reasoning its own reader needs, which is what keeps them from duplicating each other**.

- **Journal** — the session's decisions, questions, constraints, and the ideas and forks it parked, written into `.chalk/journal.md` in the session's worktree as they happen.

- **Issue** (`/chalk:issue`) — the problem, the evidence, and *why now* where there is one, kept accurate as the facts change.

- **Pull request** (`/chalk:pr`) — the approach, key decisions and scope boundaries, taken across the whole branch.

- **Commit** (`/chalk:commit`) — why this change exists, and why it was done this way.

## In chat

**chalk writes to you as well: in chat the session is your chief-of-staff, and each reply is its brief to you.**

- **Bottom line up front**, and you ask for depth by reference.
- **A decision put to you comes as completed staff work**: the options weighed and a recommendation, so you can answer yes or no.
- **Each ask carries a typed ID** — `Q` a question, `F` a fork, `I` an idea — so you can answer one and leave the rest.
- **A turn that did work closes with a stand-up at the bottom** — done, next, blocked on you — since the terminal scrolls up and the last thing written is the first you read.
- **Bad news — anything that threatens the goal — comes as soon as it's known.**
  Anything else that arrives mid-discussion waits until that line of discussion closes.
- **`/chalk:sitrep` is the return brief**, for coming back after a break or a compaction: the session's goals, what landed under each, and everything waiting on you.

## The boundary

**chalk owns the record and the writing; it doesn't run the work.**
It plans nothing, picks nothing up, and never pushes or rewrites a branch.

chalk is the adapter side of ports and adapters (Cockburn's hexagonal architecture).
A process that needs something written or recorded names the need as a plain verb — write the commit message, raise a PR, record in the session's journal, write the work up on its issue — and chalk claims it through its skill and agent descriptions.
The user's own instructions bind the two.

## Installation

Claude Code — add the marketplace once:
```
/plugin marketplace add juxt/claude-plugins
```

Then install Chalk:
```
/plugin install chalk@juxt-plugins
```

Codex — add the marketplace once, then install Chalk:
```
codex plugin marketplace add juxt/claude-plugins
codex plugin add chalk@juxt-plugins
```

Requires the `gh` CLI to be installed and authenticated (`gh auth login`).

## Usage

- `/chalk:issue [title]` — file an issue, or update an existing issue's description

- `/chalk:commit <headline>` — commit what is staged, with a contextual message

- `/chalk:pr [title]` — create a PR with an intent-driven description

- `/chalk:sitrep [focus]` — report where the session has got to, and what's still open

- `/chalk:put-down [issue]` — write the work up on its issue: description corrected, metadata sorted, discovered cards raised and linked

- `/chalk:explicate <area> [focus or since-point]` — unfold an area of the code: how it works now, the decisions behind it and their consequences, then follow-ups as a depth-first walk

## Making the most of it

- **Bind it in your agent instructions** (`CLAUDE.md` or `AGENTS.md`), so the session reaches for it without being asked — for example:

  ```markdown
  - chalk writes everything that reaches GitHub, and the session's journal.
  - Use `chalk:chat` when writing to me.
  ```

- **Pair it with [A⭐](../a-star/)**, which runs the work and names what it needs written; chalk writes it.
- **Run `/chalk:sitrep` whenever you've lost the thread**, rather than scrolling back.
- **Read a weed's questions as your reader's**: the `weed-*` agents read each draft cold, as its reader will, and chalk answers them before the draft is final.

## Components

Each skill and agent says what it is for in its own description.
The writing skills (`voice`, `goal-tree`, `journal`, and the `weed-*` agents behind `issue`, `commit` and `pr`) are loaded by the others rather than run directly.
`code-comments` and `chat` are the exceptions: nothing else can know you're about to write a comment, or that a reply is about to reach you, so bind them yourself.

## Permissions

Chalk needs permission to run `gh` commands.
In Claude Code, add these to your project's `.claude/settings.json` under `allowedTools`:

```
Bash(gh issue view *)
Bash(gh issue comment *)
Bash(gh issue edit *)
Bash(gh issue create *)
Bash(gh pr create *)
Bash(gh pr edit *)
Bash(gh project *)
Bash(gh repo view *)
Bash(gh api *)
```

## Project-specific conventions

Chalk itself is generic — it doesn't know which project board your new issues should land on, which labels to apply, or who should review your PRs.
Capture those conventions in the project's agent instructions — `CLAUDE.md` in Claude Code or `AGENTS.md` in Codex — so they're in the main agent's context; the issue and pr skills will pass them through to the github agent when it creates issues and PRs.

Example project-instructions section:

```markdown
## GitHub conventions

- New issues go on the `Platform` project board.
- Apply the `needs-triage` label to new issues unless labels are already specified.
- Request review from `@alice` on every new PR.
- PRs target `develop`, not `main`.
```
