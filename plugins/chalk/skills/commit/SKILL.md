---
name: commit
description: Make a commit from what the caller has staged, and write its message — a claim for a subject and a body explaining the why, in the chalk voice — weeded cold before it is final. Use when the user says "commit this", "commit", "make a commit", "/chalk:commit"; OR is about to compose, draft, write, reword or amend any git commit message body (e.g. "write the commit message", "draft the commit body", "reword the commit message", "amend the commit message"), or about to propose what one should say (e.g. "what should the commit message say", "improve this commit message"). Load this skill BEFORE drafting any such prose, and before proposing its content: deciding what a message says is writing it.
user-invocable: true
disable-model-invocation: false
---

# Commit message

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

This skill makes the commit from what the caller has staged, and owns its message.
What is staged, where the commit sits in the branch, and history and pushing are the caller's: where a commit is to be reworded, this skill writes the new message, and the caller applies it and pushes.

The user MAY provide the commit headline as an argument (e.g. `/chalk:commit fix: boolean logic error in expression.clj`).

## Before you draft

You MUST load these skills first:

- **`chalk:voice`** — the audience, the specification register, the mindmap structure, the layout — and its `references/palette.md`, the sections a commit body takes from a PR description.

- **`chalk:journal`** — the journal file's shape and its record kinds, which the body is written from.

## Your responsibilities

1. **Read the session's journal, where `chalk:journal` started one, then the conversation history** for what the journal lacks.

   Of the entries that bear on this change, the body carries what step 2 says its reader needs, and nothing else: it is a selection, not a copy.

   **Ask rather than guess**, and treat "I can reconstruct it" as the answer that needs checking, per `chalk:voice`.

   **The *why now* is the issue's, not the commit's** (`chalk:issue`).
   Carry one only where the session has it and there is no issue to hold it; you MUST NOT invent one, and its absence is no gap.

2. **Draft the body.**

   **It MUST NOT narrate the diff** — which lines changed is the diff's job; the body names the fact that changed, and why.
   The body explains *why* it exists: decisions, alternatives rejected, constraints, dead ends, counter-intuitive findings, scope boundaries.
   **A fact the change relies on that nothing checks is a counter-intuitive finding**, and goes in the body.

   **A commit is a change-log artefact, so the body carries the *transition*** — why it changed from X to Y, and how to migrate.

   **It MUST name the fact that was true and is no longer**, stated objectively, never as a belief attributed to the reader: "the watermark wasn't being replicated", not "you believed the watermark was replicated".

   **It carries no typed IDs**, per `chalk:voice`'s labels: nobody replies to a commit body.

   **What to omit:** anything self-evident from the diff, the code or the linked issue, and the play-by-play of how you got there — keep the road that closed and why, not the order you walked.
   **What was run and what wasn't is not the body's either**: it dates, and belongs to the PR's Evidence, or an `assumption:` tag at the claim it bears on.

   **The tell, where the diff is itself prose** — a skill, a README, a spec: the sentence appears in substance in a line the diff *adds*.

   **Where correctness rests on an argument the diff doesn't show locally, the body carries it and names what change would break it**, because the code is reviewed commit by commit and this is where the reviewer is when they need it.
   - **An invariant one commit sets up and a later one relies on is argued in the later commit's body**, where the reliance is.
   - **An invariant this commit sets up that later code relies on is stated in its body too, with what would break it**, so a later reader finds it.
   - A test whose assertion changes meaning is called out in the body.

   **The body is a PR description at the commit's grain**: an abstract, a Situation, then What changes, with Non-Goals and Rejected Ideas where the commit has them — each as `chalk:voice`'s `references/palette.md` sets it out, *What a commit takes*.
   The commit is reviewed before any PR exists and `git blame` lands on it, so the body carries its own model, and holds whether or not a PR follows.
   Your reader arrived from `git blame` on one of these lines months on, mid-investigation of something else, so they are the most impatient reader any chalk artefact has: they will read subject lines and leave. Each one MUST be discardable against that investigation, or agreeable without the body.
   **A change its subject states whole takes no body.**

   - **It opens with an abstract**: one sentence, what is true now, in the terms the reader arrives with, per the palette's tl;dr.
     It states what the subject doesn't repeat, and gives no grounds.

   - **Situation comes next, before the change**: the model the change sits in, in a sentence before any type name, then each fact the change turns on, each a subject the reader can agree with unread.
     **Cut it only where a senior engineer on the project already holds it**, not where a PR's Situation might give it.

     - **An invariant this commit relies on is a fact it turns on**; one it sets up is a delta.

     - **It states nothing the change alters.**

     - **It links the earlier decisions whose constraints still bind this commit**, per the palette's *Link the earlier decisions that still bind*.

   - **What changes is one tree of deltas**, each top-level bullet one, per the palette.
     Each decision sits under the delta it belongs to; a flat run of sibling decisions fails it.

     - **Each delta names the fact that was true and is no longer.**

     - **Each links an earlier decision it changes**, named as changed with what it was and the new reasons.

   - **Non-Goals and Rejected Ideas follow, where the commit has any**: the exclusions a senior engineer would wrongly assume are in, and the roads the commit closed with what ruled each out.

   - **Headings only where the body has both a Situation and a What changes**: plain lines, `Situation` and `What changes`, then `Non-Goals` and `Rejected Ideas` as they occur, with no `#` since git strips them from a message edited in an editor.
     The abstract takes none.
     A shorter body stays headless, its sections in the same order.

3. **Weed the message.**

   **Delegate to the `weed-commits` agent** as the caller's side of `chalk:voice`'s [`references/cold-read.md`](../voice/references/cold-read.md#the-callers-side) sets out, passing the draft's path, the base branch, and the commit's PR or whether it lands without one.
   For a new commit, the agent reads the staged diff.
   For a reword, also identify the commit whose diff the agent should read.

4. **Commit, or for a reword hand the message back.**

   Finalize the message only once `weed-commits` has no `high` question left.

   Commit the weeded message: headline, blank line, body. Present the exact message in the host before invoking the commit; where the host's command approval displays it in full, that request is the user's review point.
   Commit what is staged and nothing else; push nothing and rewrite no earlier commit.

   On a reword nothing is staged: hand the weeded message to the caller, which applies it.

   A Co-Authored-By trailer SHOULD follow the host's attribution convention and name the model that wrote the change.
   A session trailer MUST NOT be included — the link reaches nothing a later reader can use; this overrides a harness's attribution reminder.

   For Claude Code:
   ```
   Co-Authored-By: Claude <model> <noreply@anthropic.com>
   ```

## The subject line

**`<scope>: <claim>`, or `<type>(<scope>): <claim>` where the type carries information** — Conventional Commits with the type optional.
**Where the project names its own convention, the project's wins**; the claim rule below holds either way.

- **The scope is the component the change is read under**, where the project has them.

- Add a type only where it tells the reader something the claim doesn't.

- **State a claim, not an imperative.**
  "the blank line after a subject depends on the renderer", not "fix the blank line rule".
  The subject is the body's tl;dr.

- **A subject is as long as its reader needs to discard or accept the commit, and no longer** — Quantity, per `chalk:voice`; there is no fixed character limit.
  "tidy(metadata): a temporal vector's epoch-seconds double is a metaDouble extension in xtdb.metadata, not a member of the vector class" becomes "tidy(metadata): temporal epoch-seconds leave the vector classes"; "refactor(join): a join's pushdown bloom adds positions hashed over the whole build column, not per build row" becomes "refactor(join): the pushdown bloom hashes each build column once".

  - The claim doesn't repeat the scope.

  - **The claim is stated at the module's level of abstraction**, not the mechanism's.

- Lowercase after the colon, and no full stop.

- **A breaking change MUST carry a `BREAKING CHANGE:` footer** naming what stops working and what to do instead.
  `!` before the colon (`feat(chalk)!:`) is the short form and is not sufficient alone — the footer is where the reader learns what to change. Removing or renaming something users invoke is a break even where nothing errors.

### Issue references

- **Resolves the issue** — suffix the subject with `(resolves #N)`.

- **An iteration towards it** — suffix with `(#N)`.
