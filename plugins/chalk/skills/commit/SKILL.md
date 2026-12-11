---
name: commit
description: Make a commit from what the caller has staged, and write its message — a claim for a subject and a body explaining the why, in the chalk voice — weeded cold before it is final. Use when the user says "commit this", "commit", "make a commit", "/chalk:commit"; OR is about to compose, draft, write, reword or amend any git commit message body (e.g. "write the commit message", "draft the commit body", "reword the commit message", "amend the commit message"). Load this skill BEFORE drafting any such prose — it carries the voice guidance the commit body needs.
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

- **`chalk:voice`** — the audience, the specification register, the mindmap structure, the layout.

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

   **Check every `→` in the body reads as "therefore"** — a sequence, a "stacked on" or two independent premises are not one.

   **The body runs: this commit's own context, if any, then what changed, naming the fact that was true and no longer is, then the decisions, each a bullet of a mindmap, per `chalk:voice`**.
   - **Its context is only what this commit relies on that the PR's Situation doesn't give**, such as an invariant this commit sets up; often there is none, and the body opens with the change.
   - **It links an earlier decision this commit changes, and one whose constraint binds this commit alone**, per `chalk:voice`'s `references/palette.md`, *Link the earlier decisions that still bind*.
   - **A commit that lands without a PR carries what a PR's Situation would** — the model, and the earlier decisions it links per `chalk:voice`'s `references/palette.md`, *Link the earlier decisions that still bind* — since it is the only artefact.
   Your reader arrived from `git blame` on one of these lines months on, mid-investigation of something else, so they are the most impatient reader any chalk artefact has: they will read subject lines and leave. Each one MUST be discardable against that investigation, or agreeable without the body.

   - **No headings.**

   - **Rarely a tl;dr.**
     The subject line is the body's tl;dr, so most bodies would only repeat it. A body long enough that its argument needs summarising MAY open with one, per `chalk:voice`'s `references/palette.md`, ahead of the opening paragraph.

3. **Weed the message.**

   **Delegate to the `weed-commits` agent** over the drafted message, in a file, beside the diff it describes — the staged diff, or for a reword the commit's — passing the base branch, the commit's PR or whether it lands without one, and nothing of the session's reasoning.
   Apply its findings to the draft, and send it back until it has no `high` question left.

4. **Commit, or for a reword hand the message back.**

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
