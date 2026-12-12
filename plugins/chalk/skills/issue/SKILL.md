---
name: issue
description: File an issue, update an existing issue's description, comment on an issue, or put a dependency onto another card (the blocked-by edge, and the note on the card it blocks), with a body that captures the problem and why it matters, in the chalk voice. Use when the user says "open an issue", "file an issue", "comment on the issue", "put this dependency on the other card", "file a bug", "raise an issue", "create an issue", "file a ticket", "write up a feature request", "/chalk:issue"; OR is about to compose, draft, write or update any GitHub issue title, issue body or issue description (e.g. "write up an issue for this", "update the issue description", "put the analysis on the ticket"), or about to propose what one should say (e.g. "what should the issue say", "make this issue clearer"). Load this skill BEFORE drafting any such prose, and before proposing its sections or content: deciding what an issue says is writing it.
user-invocable: true
disable-model-invocation: false
---

# Issue

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

This skill owns the issue description — drafting it, filing the issue, and correcting the description afterwards.
**Which sections the body gets comes from `chalk:voice`'s `references/palette.md`**; this skill covers what an issue is for, and how it gets filed.

**An issue is a living document**, per the palette.

## Your readers

`chalk:voice` says who they are; here they are doing one of three things, and **none of them is deciding whether the work is worth doing**.

- **Reader 1 has decided to pick this up**, and needs to understand the problem in enough detail to solve it.

- **Reader 2 is checking whether this issue is what they're hitting right now** — usually a bug.
  They are **matching, not reading**: an error string, a version or a triggering condition either matches theirs or it doesn't.

- **Reader 3 arrives after it closed**, to find out why.
  A description that only parses alongside the comments has failed them, and so has an Open Issue nobody deleted.

## Which path

**A bug issue is an investigation log; a feature issue is a design brief; an idea card is a note for a later conversation.**

- **Fork on what the issue converges on, not on the label.**

- **A task, chore or refactor is the feature path with sections empty**, and an epic is a feature large enough to have children.

- **An incident takes the bug path.**

- **A spike takes the feature path.**

## Before you draft

Load, via the Skill tool:

- **`chalk:voice`** — the register, the audience, the mindmap shape, the layout.

- **`chalk:voice`'s `references/palette.md`** — the sections on your path.

- **`chalk:goal-tree`** — wherever a section's children *accomplish* their parent rather than argue for it.

**Write each section as a mindmap**, per `chalk:voice`.

**The body MUST open with a tl;dr**, per `chalk:voice`'s `references/palette.md` — the summary sentence, then the mindmap, with no heading over it.

## Establish the why

**An issue MUST NOT be filed without a clear and concise *why*.**
There is no diff here to recover it from in six months, so a missing one is blocking, wherever it surfaces — `weed-issue` included.
Where the motivation isn't recoverable, ask — "I can reconstruct it" is the answer that needs checking, per `chalk:voice`.

- **The issue is the one place a *why now* lives.**
  Commits and PRs link the issue rather than carrying their own, so whatever prompts the work belongs here.
  Either of these alone is one, and you cite whichever you can evidence rather than both:
  1. impact (stated objectively)
  2. unblocking downstream dependencies

  - **An issue with no *why now* is opportunistic, and that is a valid state.**
    It blocks nothing and the body says nothing about it: you MUST NOT write that it is opportunistic, nor invent a *why now* to fill the line.

  - **A session that finds its work waits on another card writes that onto the other card**, through this skill: the named downstream in its context, and the blocked-by edge in the tracker.

## Check it doesn't already exist

You SHOULD ask the github agent to search open and recently-closed issues before filing.
Where a close match exists, you SHOULD propose updating that description or commenting on it instead, and let the user choose.

**Where the work plainly exceeds one landing, it has children** — see *One piece, or it has children*, and file them in the same session.

## Draft the title

The user MAY pass one as an argument (`/chalk:issue flaky expression_test under load`); use it if they did.
Otherwise state the behaviour you want to be true — "the replica log should elect its own leader", "a restarted node should not reset the leader term".

**Success: a reader recognises the issue from the title alone**, without opening it.

- **A title MUST say whether it states the desired behaviour or the current defect**, and **on the bug path that needs deliberate care.**
  **`should` and `should not` settle it in one word** — "a restarted node should not reset the leader term" is a symptom stated as the behaviour someone wants.

- **Lowercase `should`, never `SHOULD`.**

- **Name the behaviour, not the mechanism that delivers it.**

## Writing a bug

An investigation log: it converges on a fact, and until it gets there its central claim is a guess.
**tl;dr → Symptoms → Current state → Root cause / Analysis → Non-Goals → Rejected Ideas → Open Issues**

Each section's content is in the palette, and not every bug needs every section — but where a section appears, this is its position.

- **Gather the concrete material before drafting** — the error text, failing test names, log excerpts with timestamps, the types and files involved, links to CI runs.

- **Current state comes before Root cause**, so the mechanism is read against the behaviour it breaks.

## Writing a feature

A design brief: it converges on a choice, and its job is to **constrain** that choice rather than to make it.
**tl;dr → Motivation → Properties of a good solution → Prior art → Potential approach → Non-Goals → Rejected Ideas → Open Issues**

Each section's content is in the palette, and not every feature needs every section — but where a section appears, this is its position.

- **The solution-shaped sections MUST NOT appear unless the session genuinely worked the implementation.**
  Properties of a good solution, Prior art, Potential approach, Rejected Ideas.
  The test is whether you traced the code, weighed approaches, or the user talked a design through — not whether you can think of a fix.

  - **Where a fix is obvious but unconsidered, one line under the problem is enough** ("probably wants X").

- **Motivation carries a Current state subsection only where today's behaviour bears on the problem** — see the palette.

- **Potential approach MUST be a goal tree** (`chalk:goal-tree`), not a task list.

- **On a parent issue, Potential approach is compulsory.**

## Writing an idea card

Shape Up's raw idea (Basecamp): an idea filed for a later conversation to shape into a bug or feature card.
We depart in one place: Shape Up keeps raw ideas off any shared backlog, and an idea card is filed on the tracker, where that conversation and the shaped card will live.
**tl;dr → Open Issues**

- **The tl;dr holds the why, and the context the idea came from.**

- **No solution-shaped sections.**

- **The title opens `idea:`**, the card's only marker.

- **The one-piece rule is waived while the card is an idea.**

- **Shaping it is a description update through the bug or feature path, on request**, which drops the `idea:` prefix.

## Any issue

### One piece, or it has children

**Every issue MUST be small enough to land as a single commit or PR, or MUST have sub-issues or PRs carrying its parts.**

- **Wire the relationships in the same session the issue is created** — parent/sub-issue where work nests, blocked-by where order matters.
  A sub-issue inherits its parent's motivation, so its own description stays on its slice.
  The github agent has the GraphQL recipes (`addSubIssue`, `addBlockedBy`).

- **Wanting a progress checklist means the granularity is wrong.**
  The github agent refuses to post a body carrying a `## Progress` section or a status line.

### Open Issues

**What the session left unanswered goes in Open Issues**, one entry each — what each carries, and when it is deleted, is the palette's.

### Correcting the description

The description is the source of truth, so it MUST be corrected as the facts change — a new failure mode, revised scope, a root cause that turned out to be something else.

- **Correct an open issue at the earliest convenience, without asking.**

- **Current state is the exception: it stays as the *before*** once the work lands — see the palette.

- **Update facts; preserve framing.**

- **Read the current body first.**

- **Transitions MUST NOT appear in the description.**
  "We originally thought X" MAY belong in a comment, which is timestamped and append-only.

- Where a PR is coming or open, `chalk:pr`'s *Correct the issue* corrects it before the PR description is drafted.

### Weed the draft

**Delegate to the `weed-issue` agent** as the caller's side of `chalk:voice`'s `references/cold-read.md` sets out, passing the body's path, plus the parent issue if there is one.

- **Passing the parent is what lets it treat the inherited motivation as the reader's**, and cut a restatement of it.

- **Tell it when the body is an idea card.**

- Where the user can't be asked now, a question only they can answer goes into Open Issues, marked for them.

### Filing it

**No body is filed before it is weeded** — a new card the session raises, from put-down or the plan, included — until `weed-issue` has no `high` question left.

**All GitHub interaction MUST go through the chalk github agent**; the main context MUST NOT call `gh issue` directly.
Where the host does not register the named agent, spawn a fresh sub-agent and have it read [`../../agents/github.md`](../../agents/github.md) as its role before passing the same inputs.
Choose the host's fastest suitable model at low reasoning effort; resolve the concrete model name when spawning rather than recording a provider-specific name here.

- **Pass the fully-drafted body, ready to post verbatim.**

- **Pass any project-specific conventions in your context verbatim** — project boards, default labels, milestones, assignees — and let the agent apply them alongside its own defaults.

- Report the issue number back to the user.
