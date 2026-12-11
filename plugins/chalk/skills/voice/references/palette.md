# The issue, PR and commit section palette

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**These sections are a checklist against forgetting, not a taxonomy to file into.**
Where two entries below overlap, put the material in one of them and don't split it.

## The three modes

- **issue, no PR expected** — nothing about the implementation is interesting enough to warrant one.

- **issue + PR** — the issue carries the problem, the prior art, the constraints and the direction.
  The PR opens `Resolves #N` and carries the theory as built: the model the change sits in, the mechanism, the decisions inside it.
  **It MUST NOT restate the problem**: assume the reader has read the issue.
  Its Situation MAY restate the model the issue's Potential approach sketched: the issue holds a direction, the PR the model as it landed.

- **standalone PR** — it carries the problem too, so the problem sections are inserted between Situation and What changes: **Symptoms → Root cause** for a bug fix, **Motivation** for a feature.
  **Those only.** Properties of a good solution, Prior art and Potential approach are design-space or forward-looking material, and a PR is retrospective — evaluation criteria written after the choice read as justification for it.
  Current state is dropped too: Situation holds what still holds, and What changes what no longer does.

**The issue is a living document; the PR freezes at merge.**

**In `issue + PR`, the issue is the artefact that goes stale**, and `chalk:pr`'s *Correct the issue* corrects it before the PR description is drafted.

## State the confidence, not just the content

**The reader needs to know whether they can act on a line or must re-check it**, and that is a different fact from the line itself.

- **A speculative claim on an issue MUST be marked** — `assumption:` or `idea:` - per `chalk:voice`.

- **What wasn't run or measured is tagged `assumption:` at the claim it bears on**, on a PR as on an issue, and so is a motivation not yet confirmed, such as a root cause never reproduced.

## Open at the level the reader arrives at

**An artefact opens one or two levels of abstraction above the work — what is being done, and why, in the context it sits in — and everything above that is the reader's own.**
It is where Minto's introduction starts: the Situation the reader already holds, before the governing thought.

## Link the earlier decisions that still bind

**A PR, an issue and a commit's body link each earlier decision whose constraint still binds this work, and each one this work changes.**
On a PR or a commit a binding one goes in Situation and a changed one in What changes, at the delta it was the before of; on an issue both go in the tl;dr mindmap's context branch.
The prior art is Nygard's ADRs, where a decision links the one it supersedes with the new reasons; we depart in linking the record where it already lives — a PR, an issue, a commit, an ADR — rather than keeping a decision log of our own.

- **A constraint is named at its link**: "writes stay single-threaded (#4120, for the log's ordering)" lets the reader follow it back to where it was set, and re-check whether its premise still holds.

- **A decision this work changes MUST be named as changed, with what it was and the new reasons.**

- **A commit's body links a decision the commit changes, and each constraint that still binds it, even where its PR already does**: the commit is reviewed, and blamed, without the PR.

- **A SHA is quotable only once it has landed on the target branch**; an unlanded commit is cited by a shortened form of its subject line instead.
  A rebase or a reword rewrites every SHA after it, and the artefact outlives the branch.

- **An earlier decision with no live constraint on this work stays out**, however much of the model it shaped — history the reader doesn't need is the before restated.

## What a commit takes

**A commit body is a PR description at the commit's grain, so its reviewer and its `git blame` reader can skip by subject line** (`chalk:commit`).

- **It takes**: the tl;dr's abstract sentence, Situation, What changes, Non-Goals and Rejected Ideas.
  The abstract stands alone: the mindmap behind it is What changes, so a commit has no second tree summarising the first.

- **It leaves**: Evidence, which dates; Open Issues, since a commit freezes; and Backwards Compatibility, which the `BREAKING CHANGE:` footer holds.
  A bug fix takes no Symptoms or Root cause, and a feature no Motivation: Situation and the delta's fact that was true carry them.

## The sections

**The sections follow PEP 12, the PEP template, and what follows is only where we depart from it.**
tl;dr is PEP's Abstract; Potential approach on an issue and What changes on a PR are its Specification, the decisions inside them its Rationale; Motivation, Backwards Compatibility, Rejected Ideas and Open Issues keep PEP's names.
Non-Goals is the Kubernetes KEP template's, which PEP lacks.

- **tl;dr** — **compulsory on every path; a commit takes only its summary sentence, and a commit whose subject states the change whole takes no body, so not that either.**
  It opens the body with no heading over it: a summary sentence, then a mindmap at takeaway grain — one top-level bullet per takeaway, children backing it up — then the first real section.
  **It summarises the artefact for its reader, not the session for its author**, and MUST be readable by someone who did not see the session, the branch or the prior state.

  - **The summary sentence is an abstract, and MUST be one sentence**: what is true now, in the terms the reader arrives with.
    **It MUST NOT argue the change**: the grounds are the body's, and a summary that starts giving them is the body arriving early.
  **A reader who reads only the tl;dr can skip the rest**, so no conclusion further down — a reversal, a consequence that changes what they do, a decision — is missing from it.

  - **The abstract works like a bloom filter: false negatives are the failure that matters.**
    Someone with this exact problem MUST NOT be able to rule it out from the abstract, so it names the problem in the terms the reader arrives with — "queries not performing" — not the mechanism they don't yet know about.

  - **The mindmap carries context and motivation as one tree, context first.**

    - **What the work unblocks is context: name the work, since "unblocks future work" survives `chalk:voice`'s deletion test.**
      A named downstream is the strongest form of *why now*, because it is checkable; where it is a graph edge, wire the edge.

    - **On an issue, the earlier decisions that still bind the work, and any it changes, are context too**, linked per *Link the earlier decisions that still bind*.

  - **On a PR resolving an issue the abstract names the thing that changes, and what changes in it**; the context half is the issue link and the why-now only, since the model is Situation's.
    Where the change adds a capability, name the capability — "you can now query across blocks without a full scan" — never its significance.

- **Situation** — **PR and commit, right after the tl;dr or abstract; cut only where a senior engineer on the project already holds it.**
  Minto's *Situation*, which PEP lacks: the statements a reader accepts before the change is put to them, so What changes reads as the answer.

  - **It is a short succession of what still holds**: the subsystem's model in a sentence before any type name, then each fact the change turns on, each a subject the reader can agree with unread.

  - **It states nothing the change alters**: a Situation subject telling that history hides the reversal from a reader who skips by subject line.

  - **It links the earlier decisions whose constraints still bind the change.**

- **Motivation**
  **Stated as the deficiency, not the implementation**: "you can't filter by timestamp without reading every block", never "`BlockScanner` has no predicate pushdown".

- **Current state** — **only where today's behaviour holds details the reader needs to see the problem or bound its solution.**
  Minto's *Situation* on an issue, which PEP lacks: a `###` under Motivation on a feature, its own section on a bug.

  **How the system behaves today, as states and the events that change them** — what each reader needs, which events change which state, which changes happen together, what is retained and for how long.

  - **It describes behaviour, not code, and states what is, never what is missing.**

  - **Each coupling is marked `essential` or `accidental`** — essential where the problem imposes it and any solution must keep it, accidental where only the current system does and the change may remove it.
    On a bug, the essential ones are the invariants a fix must preserve.

  - **It stays as the *before* as the work lands** — the one exception to correcting the issue as facts change.
    Potential approach's future state uses the same vocabulary, and the difference between the two is the goal tree's leaves.

- **Symptoms**
  Observable behaviour, error messages, affected conditions ("multi-writer only", "under chaos monkey testing"), and the repro.

  - **It MUST carry the literal strings** — the exact error text, the stack trace, the version, the condition that triggers it.
    `chalk:issue`'s reader 2 is matching their failure against this section rather than reading it, so this is the one section written for search.

  - **Neither of `chalk:voice`'s defaults applies here.**

- **Root cause / Analysis**
  The mechanism, grounded in evidence, and **marked speculative until confirmed**.

  - **Its evidence is annotated next to the claim it supports, not gathered under a heading of its own.**

  - **Raw material MUST be annotated wherever it appears** — a dump with no statement of what the reader is looking at is noise.

  - Where the bug *is* an ordering, see *Interleavings for sequencing bugs* below.

- **Properties of a good solution** — **contested changes only, and never on a bug**: a bug has a correct answer, not a design space.
  The criteria any answer will be judged against.

- **Prior art** — **contested changes only, and never on a bug.**
  Who has done this before, why, and **what constraints they had that we also do or don't**.
  **What writers drop is the *don't*** — an entry listing only the constraints we share has done half the work.

- **Potential approach**
  One **goal tree** (`chalk:goal-tree`) of what has to be true when this is done — not which files to touch.
  **Constraints and assumptions annotate the node they bound** (`C<n>`, `A<n>`), card-wide ones on the root.

  A child MAY be a link to the issue that owns that part, so the tree doubles as the sub-issue skeleton — which is why it is compulsory on a parent issue.
  **It dies on the PR side**: what landed is What changes.

- **What changes** — **compulsory.**
  Written to PEP's **"How to Teach This"** test: how would you explain this to someone who already knows the old system?

  **It is one tree of deltas, and each top-level bullet is one**: what was true and why, what is true now and why, and what follows from it.
  It opens with the change in a sentence, preceded by the model where Situation is cut.
  Where the change introduces an algorithm or a process, it carries a worked example aimed at the path that isn't obvious; where it is user-visible, a concrete before/after — SQL with realistic output, a CLI invocation, a config snippet.

  - **Each delta MUST name the fact that was true and is no longer**, stated objectively, never as a belief attributed to the reader: "the watermark wasn't being replicated", not "you believed the watermark was replicated".
    **Where the old fact is just the negation of the new one, the new one names it**: "group-by now spills" says what was true before.

  - **A delta that reverses an earlier decision links it**, named as changed with the new reasons.

  - **What follows sits under the delta it follows from**, including any change for whoever is on call, per a KEP's Production Readiness Review; one that follows from the whole change is a top-level bullet.
    A gotcha is Chesterton's fence: **we do it like X because Y**; "be careful of Z" with no reason is an unlabelled fence.

  - **For an equivalence change: "Behaviour is unchanged."**
    This section is then an implementation-model delta — `chalk:pr`'s reader 1 holds a model of the code, not only of the behaviour.

  - **An invariant that one commit sets up and a later one relies on is argued in the later commit's body** (`chalk:commit`), not here.

- **Backwards Compatibility** — **only where the change breaks something.**
  **Every step a reader needs that isn't in the diff MUST be here** — a migration to run, a config value, a flag, something to regenerate, a deploy order — and which versions interoperate.
  **Where there is a forward step there is nearly always a reverse one**: whether it can be undone, and what someone who has deployed this and wants out does.
  **Where the diff doesn't settle it, ask rather than guess.**

- **Evidence** — **what was run to show the change is correct, where a claim rests on it and the reviewer can't see it from CI.**
  **Its heading is "Evidence", and its opening sentence says what it shows**, at the section's altitude, as a claim the runs below it bear out.

  - **What was run, on what, and what it shows**, with the command, so the reader can rerun it — "p99 340ms → 40ms on the 10M-row fixture".
    It MAY name the base a run was on, such as one from before a rebase: the exception to `chalk:voice`'s rule that the branch's history is session context.

  - **A test-plan checklist belongs nowhere in the description**, since CI renders it.

- **Non-Goals**
  **Only the counter-intuitive exclusions**: `chalk:voice`'s Quantity maxim run the other way — keep what a reasonable senior engineer would wrongly assume is in.

  - **Give each entry its reason**, and the issue or PR that picks it up where one exists.

  - **Something we chose not to do here is a Non-Goal; something that couldn't start until this landed is context**, per the tl;dr.
    Rust's "Future possibilities" lands here.

- **Rejected Ideas**
  **One entry per road** — the design sketched, and what ruled it out; dead ends land here too.
  **Name what ruled a road out; do not argue that the chosen one is good.**
  Implementation-strategy choices — refactor-in-place versus parallel, big-bang versus incremental — are Potential approach.

- **Open Issues**
  **What would settle each** — a decision owed, a hypothesis nobody verified, a measurement not taken.
  Tagged `Q<n>` (`chalk:voice`) so it can be answered by reference, and **an entry MUST be deleted once it is answered**, with the answer moved to wherever it now belongs.
  **Distinct from Non-Goals**, which records a decision that something is excluded; this records the absence of one.

  - **On a PR** — a PR freezes at merge, so **by merge, anything actionable MUST have become an issue the PR links**, and what stays is provenance.
    - **A question that blocks merging is marked so**, and is settled on the PR before it merges, not filed.
      The session that owns the PR settles it; merging stays the user's.
    - **Where the PR is "Part of" an issue that stays open, an actionable question moves onto that issue**, rather than a new one.

## Interleavings for sequencing bugs

Where the bug *is* an ordering — a race, a leadership transition, a distributed-log divergence — the trace goes inside Root cause.
**Its form is the interleaving**, per `chalk:voice`'s [references/interleaving.md](interleaving.md).

- **It MUST be distilled from a real trace** — a captured log, a debugger session — down to the rows that carry the causality.

- **It MUST end at the failure**, or, where the bug is latent, at the state that makes the failure reachable.
