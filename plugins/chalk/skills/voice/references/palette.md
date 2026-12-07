# The issue and PR section palette

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**These sections are a checklist against forgetting, not a taxonomy to file into.**
Where two entries below overlap, put the material in one of them and don't split it.

## The three modes

- **issue, no PR expected** — nothing about the implementation is interesting enough to warrant one.

- **issue + PR** — the issue carries the problem, the prior art, the constraints and the direction.
  The PR opens `Resolves #N` and carries the theory as built: the model the change sits in, the mechanism, the decisions inside it.
  **It MUST NOT restate the problem**: assume the reader has read the issue.
  Its Situation MAY restate the model the issue's Potential approach sketched: the issue holds a direction, the PR the model as it landed.

- **standalone PR** — it carries the problem too, so the problem sections are inserted between Situation and What changes: **Symptoms → Root cause** for a bug fix, **Problem** for a feature.
  **Those only.** Properties of a good solution, Prior art and Potential approach are design-space or forward-looking material, and a PR is retrospective — evaluation criteria written after the choice read as justification for it.
  Current state is dropped too: Situation holds what still holds, and What changes what no longer does.

**The issue is a living document; the PR freezes at merge.**

**In `issue + PR`, the issue is the artefact that goes stale**, and `chalk:pr`'s *Correct the issue* corrects it before the PR description is drafted.

## State the confidence, not just the content

**The reader needs to know whether they can act on a line or must re-check it**, and that is a different fact from the line itself.

- **A speculative claim on an issue MUST be marked** — `assumption:` or `idea:` - per `chalk:voice`.

- **An Alternative approaches entry MUST say which road it was**: reasoned against, or tried and abandoned.

- **What wasn't run or measured is tagged `assumption:` at the claim it bears on**, on a PR as on an issue, and so is a motivation not yet confirmed, such as a root cause never reproduced.

## Link the earlier decisions that still bind

**A PR, an issue and a commit's body link each earlier decision whose constraint still binds this work, and each one this work changes.**
On a PR a binding one goes in Situation and a changed one in What changes, at the delta it was the before of; on an issue both go in the tl;dr mindmap's context branch.
The prior art is Nygard's ADRs, where a decision links the one it supersedes with the new reasons; we depart in linking the record where it already lives — a PR, an issue, a commit, an ADR — rather than keeping a decision log of our own.

- **A constraint is named at its link**: "writes stay single-threaded (#4120, for the log's ordering)" lets the reader follow it back to where it was set, and re-check whether its premise still holds.

- **A decision this work changes MUST be named as changed, with what it was and the new reasons.**

- **A commit's body links a decision the commit changes even where its PR already does, and a constraint that binds that commit alone**; one that binds the whole change stays in the PR's Situation.

- **An earlier decision with no live constraint on this work stays out**, however much of the model it shaped — history the reader doesn't need is the before restated.

## The sections

- **tl;dr** — **compulsory on every path.**
  It fills the two slots `chalk:voice` gives a tl;dr: the opening summary sentence, then the mindmap.
  **They are the artefact's higher-level conclusions**: a reader who reads only the tl;dr can skip the rest, so no conclusion further down — a reversal, a consequence that changes what they do, a decision — is missing from it.

  - **The abstract is that sentence, and it works like a bloom filter.**
    **False negatives are the failure that matters**: someone with this exact problem MUST NOT be able to rule it out from the abstract, where a false positive costs them one more section.
    So it names the problem in the terms the reader arrives with — "queries not performing" — not the mechanism they don't yet know about.

  - **The mindmap carries context and motivation as one tree, not two labelled groups.**
    **Context SHOULD come first in the tree.**

    - **What the work unblocks is context, as much as where it sits is.**
      Forwards: the work that cannot proceed until this lands.

    - **A named downstream is the strongest form of *why now*, because it is checkable.**

    - **It MUST be objective, not persuasive**, per `chalk:voice`'s deletion test.
      **"Unblocks future work" fails that test by surviving deletion entirely** — name the work, or cut the claim.

    - **Where the unblocking is a graph edge, wire the edge.**

    - **On an issue, the earlier decisions that still bind the work, and any it changes, are context too**, linked per *Link the earlier decisions that still bind*.

  - **On a PR resolving an issue the abstract names the thing that changes, and what changes in it**; the context half is the issue link and the why-now only, since the model is Situation's.
    Where the change adds a capability, name the capability — "you can now query across blocks without a full scan" — never its significance.

- **Situation** — **PR only, right after the tl;dr on every path; cut only where a senior engineer on the project already holds it.**
  **What the reader must hold for What changes to read as the answer: it situates them** — Minto's *Situation*, the statements a reader accepts before the change is put to them; Google design docs' "Context and scope" is the same section.
  It never restates the problem, which on the issue + PR path stays the issue's.

  - **It is a short succession of what still holds**: the subsystem's model in a sentence before any type name, then each fact the change turns on — who calls it, its shape, an analogue the reader already knows, the constraints that still bind — each a subject the reader can agree with unread.

  - **It states nothing the change alters.**
    What was true and is no longer is What changes', at its delta; a Situation subject that tells that history hides the reversal from a reader who skips by subject line.

  - **It links the earlier decisions whose constraints still bind the change**, per *Link the earlier decisions that still bind*.

- **Problem**
  **What someone can't do today, and what it costs them.**
  Stated as the deficiency, not the implementation: "you can't filter by timestamp without reading every block", never "`BlockScanner` has no predicate pushdown".

  - **Where implementation detail is what makes the gap legible it is evidence for the problem, not the problem** — one sentence, then back out.

- **Current state** — **only where today's behaviour holds details the reader needs to see the problem or bound its solution.**
  A `###` under Problem on a feature; its own section on a bug.
  Where the before is obvious to a senior engineer on the project, or the work is greenfield, it is cut.

  **How the system behaves today, as states and the events that change them** — what each reader needs, which events change which state, which changes happen together, what is retained and for how long.

  - **It describes behaviour, not code.**

  - **It states what is, never what is missing.**

  - **Each coupling is marked `essential` or `accidental`** — essential where the problem imposes it and any solution must keep it, accidental where only the current system does and the change may remove it.
    On a bug, the essential ones are the invariants a fix must preserve.

  - **It stays as the *before* as the work lands** — the one exception to correcting the issue as facts change.

  - **Potential approach's future state uses the same vocabulary**, and the difference between the two is the goal tree's leaves.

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

- **Prior art** — **contested changes only, and never on a bug**; where there is a correct answer, or nobody would push back on the direction, there is no constraint left to discover.
  Who has done this before, why, and **what constraints they had that we also do or don't**.

  This is constraint discovery, not endorsement.
  **What writers drop is the *don't*** — an entry listing only the constraints we share has done half the work.

- **Potential approach**
  One **goal tree** (`chalk:goal-tree`) of what has to be true when this is done — not which files to touch.
  **Future state** and **Implementation** both land here; neither is a section of its own.
  **Constraints and assumptions annotate the node they bound** (`C<n>`, `A<n>`, per `chalk:goal-tree`), card-wide ones on the root; there is no separate Invariants section.

  A child MAY be a link to the issue that owns that part, and under `chalk:issue`'s one-piece-or-children rule the tree doubles as the sub-issue skeleton — which is why it is compulsory on a parent issue.
  **It dies on the PR side**: a PR is retrospective, and what landed is What changes.

- **What changes** — **compulsory.**
  Written to PEP's **"How to Teach This"** test: how would you explain this to someone who already knows the old system?

  **It is one tree of deltas, and each top-level bullet is one**: what was true and why, what is true now and why, and what follows from it.
  It opens with the change in a sentence; where Situation is cut, with the model first.
  Where the change introduces an algorithm or a process, it carries a worked example aimed at the path that isn't obvious.

  - **Each delta MUST name the fact that was true and is no longer**, per `chalk:voice`.
    **Where the old fact is just the negation of the new one, the new one names it**: "group-by now spills" says what was true before, and a second sentence saying so is surplus.

  - **A delta that reverses an earlier decision links it**, named as changed with the new reasons, per *Link the earlier decisions that still bind*.

  - **What follows sits under the delta it follows from** — Nygard's ADR *Consequences*, kept with its cause so the reader can tell which change brought it.
    One that follows from the change as a whole is a top-level bullet of its own.
    - **Gotchas**, as Chesterton's fence: **we do it like X because Y**; "be careful of Z" with no reason is an unlabelled fence.
    - **Measurements** recorded nowhere else — "p99 340ms → 40ms on the 10M-row fixture" — once, here, or in a section named for what it shows, such as "Performance", where it is the change's point; the tl;dr may quote its headline.

  - **For an equivalence change: "Behaviour is unchanged."**
    Three words.
    Usage / migration is then omitted, and this section is an implementation-model delta — `chalk:pr`'s reader 1 holds a model of the code, not only of the behaviour.

  - **An invariant that one commit sets up and a later one relies on is argued in the later commit's body** (`chalk:commit`), not here.

- **Usage / migration** — **where the change is user-visible, or needs a step that isn't in the diff.**
  A worked example or a before/after, concrete — SQL with realistic output, a CLI invocation, a config snippet.

  **Manual adoption steps MUST be here.**
  If a reader can't act on the change without a step that isn't in the diff — a migration to run, a config value or env var, a flag to enable, something to regenerate, a deploy-order constraint — the step goes here.
  **Rollout and compatibility land here too**: where the change is only safe under conditions the diff can't express, say which versions interoperate and what the safe sequence is.

  **Where there is a forward step there is nearly always a reverse one**, and the reader who finds out otherwise finds out mid-rollback.
  Whether the migration can be undone, whether the old version can still read what the new one wrote, and what someone does who has deployed this and wants out.
  **Where the diff doesn't settle it, ask rather than guess.**

- **Evidence** — **what was run to show the change is correct, where a claim rests on it and the reviewer can't see it from CI.**
  **Its heading names what it shows** — "Crash recovery", "Rolling deploy" — never "Evidence".

  - **What was run, on what, and what it shows**, with the command, so the reader can rerun it.

  - **What wasn't run is tagged `assumption:` at the claim it bears on**, per *State the confidence*.

  - **A test-plan checklist belongs nowhere in the description**, since CI renders it.

- **Out of scope**
  **Only the counter-intuitive exclusions**: what would a reasonable reader think is in scope here, and isn't?

  - **The test is `chalk:voice`'s Quantity maxim run in the other direction**: cut what a reasonable senior engineer already knows, and *keep* what they would reasonably get wrong.

  - **Give each entry its reason**, and the issue or PR that picks it up where one exists.

  - **Name the rule you split on** (`chalk:voice`).

  - **Something we chose not to do here is out of scope; something that couldn't start until this landed is context**, per the tl;dr.

  - **Rust's "Future possibilities" lands here**: an adjacent thing we deliberately didn't do is out of scope.

- **Alternative approaches**
  The decision record.
  **One entry per road** — the design sketched, and what ruled it out.

  **Alternatives considered, Decision rationale and Dead ends all land here.**
  **Name what ruled a road out; do not argue that the chosen one is good.**
  Implementation-strategy choices — refactor-in-place versus parallel implementation, big-bang versus incremental — aren't alternatives at this level; they are Potential approach.
  **Name the rule you split on.**

- **Open questions**
  What is still unanswered, and **what would settle each** — a decision owed, a hypothesis nobody verified, a measurement not taken.
  Tagged `Q<n>` (`chalk:voice`) so it can be answered by reference, and **an entry MUST be deleted once it is answered**, with the answer moved to wherever it now belongs.
  **Distinct from Out of scope**, which records a decision that something is excluded; this records the absence of one.

  - **On an issue** — a to-do with a route to an answer.

  - **On a PR** — what this change did not settle.
    A PR freezes at merge, so it has no mechanism for resolving one: **by merge, anything actionable MUST have become an issue the PR links**, and what stays is provenance.
    - **A question that blocks merging is marked so**, and is settled on the PR before it merges, not filed.
      The session that owns the PR settles it; merging stays the user's.
    - **Where the PR is "Part of" an issue that stays open, an actionable question moves onto that issue**, rather than a new one.
      The PR's own questions continue the issue's numbering, so an ID the issue published and has since deleted is never reused.

## Interleavings for sequencing bugs

Where the bug *is* an ordering — a race, a leadership transition, a distributed-log divergence — the trace goes inside Root cause.
**Its form is the interleaving**, per `chalk:voice`'s [references/interleaving.md](interleaving.md).

- **It MUST be distilled from a real trace** — a captured log, a debugger session — down to the rows that carry the causality.

- **Everything that does not carry the causality MUST be dropped.**

- **It MUST end at the failure**, or, where the bug is latent, at the state that makes the failure reachable.
