# The issue and PR section palette

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**These sections are a checklist against forgetting, not a taxonomy to file into.**
Nothing reads the headings but a person, so a section's *existence* buys the reader somewhere to look and its *boundary* buys almost nothing.
The headings are the artefact's top-level skip structure, per `chalk:voice`: a reader with a goal discards whole sections on the heading alone, which is the largest single saving the artefact offers them.
Where two entries below overlap, put the material in one of them and don't split it.

## The three modes

- **issue, no PR expected** — nothing about the implementation is interesting enough to warrant one.

- **issue + PR** — the issue carries the problem, the prior art, the constraints and the direction.
  The PR opens `Resolves #N` and carries the theory as built: the model the change sits in, the mechanism, the decisions inside it.
  **It MUST NOT restate the problem**: assume the reader has read the issue.
  Its Situation MAY restate the model the issue's Potential approach sketched: the issue holds a direction, the PR the model as it landed.

- **standalone PR** — it carries the problem too, so the problem sections are inserted between Situation and What changes: **Symptoms → Root cause** for a bug fix, **Problem** for a feature.
  Situation comes first so that the gap is stated against a model the reader already holds.
  **Those only.** Properties of a good solution, Prior art and Potential approach are design-space or forward-looking material, and a PR is retrospective — evaluation criteria written after the choice read as justification for it.
  Current state is dropped too: Situation holds what still holds, and What changes what no longer does.

**The issue is a living document; the PR freezes at merge.**
That is why an issue MAY hold marked speculation — it has a mechanism for resolving it — and a PR mostly may not.

**In `issue + PR`, the issue is the artefact that goes stale**, and `chalk:pr`'s *Correct the issue* corrects it before the PR description is drafted.

## State the confidence, not just the content

**The reader needs to know whether they can act on a line or must re-check it**, and that is a different fact from the line itself.
It surfaces in four places, and MUST be carried in each.

- **A speculative claim on an issue MUST be marked** — `assumption:` or `idea:` - per `chalk:voice`.
  On the bug path that is the default rather than the exception.

- **An Alternative approaches entry MUST say which road it was**: reasoned against, or tried and abandoned.
  "Tried it and the driver deadlocked" closes a road harder than "considered, and write amplification ruled it out".

- **What wasn't run or measured is tagged `assumption:` at the claim it bears on**, on a PR as on an issue, and so is a motivation not yet confirmed, such as a root cause never reproduced.
  "Not measured" next to the claim tells the reviewer what to weigh; the same fact in a list of its own leaves them to match it up.

- **A rejection whose premise could expire MUST be dated.**
  "Rejected on 2026-05-23 because the driver had no batch API" tells the next reader what to re-check; an undated one asks them to take it on trust forever.

## Link the earlier decisions that still bind

**A PR, an issue and a commit's body link each earlier decision whose constraint still binds this work, and each one this work changes.**
On a PR a binding one goes in Situation and a changed one in What changes, at the delta it was the before of; on an issue both go in the tl;dr mindmap's context branch.
The prior art is Nygard's ADRs, where a decision links the one it supersedes with the new reasons; we depart in linking the record where it already lives — a PR, an issue, a commit, an ADR — rather than keeping a decision log of our own.

- **A constraint is named at its link**: "writes stay single-threaded (#4120, for the log's ordering)" lets the reader follow it back to where it was set, and re-check whether its premise still holds.

- **A decision this work changes MUST be named as changed, with what it was and the new reasons.**
  Unmarked, the next reader re-litigates it, or reverts to it from its own record.
  It is the dated rejection's other half: that one tells the reader what to re-check before reopening a road, this one says the road was reopened and what had changed.

- **A commit's body links a decision the commit changes even where its PR already does, and a constraint that binds that commit alone**; one that binds the whole change stays in the PR's Situation.
  The reader arriving from `git blame` holds only the commit, and the decision it reverses is most likely an earlier commit they read next.

- **An earlier decision with no live constraint on this work stays out**, however much of the model it shaped — history the reader doesn't need is the before restated.

## The sections

- **tl;dr** — **compulsory on every path.**
  It fills the two slots `chalk:voice` gives a tl;dr: the opening summary sentence, then the mindmap.
  **They are the artefact's higher-level conclusions**: a reader who reads only the tl;dr can skip the rest, so no conclusion further down — a reversal, a consequence that changes what they do, a decision — is missing from it.

  - **It is the one section with no heading**, per `chalk:voice` — its name here is its place in the ordering, not text that appears on the page.
    The body opens with the summary sentence and the mindmap, and the first `##` in the artefact is the section after it.

  - **The abstract is that sentence, and it works like a bloom filter.**
    A reader scanning a list gets a definite *no* from it, or a *maybe*, without opening anything else.
    **False negatives are the failure that matters**: someone with this exact problem MUST NOT be able to rule it out from the abstract, where a false positive costs them one more section.
    So it names the problem in the terms the reader arrives with — "queries not performing" — not the mechanism they don't yet know about.

  - **The mindmap carries context and motivation as one tree, not two labelled groups.**
    **Context SHOULD come first in the tree**, because that is the order a reader processes them in.

    - **What the work unblocks is context, as much as where it sits is.**
      Backwards: the user-facing effect, the initiative it belongs to, the deployment it showed up under.
      Forwards: the work that cannot proceed until this lands.

    - **A named downstream is the strongest form of *why now*, because it is checkable.**
      "The replica log work can't start until this lands" can be confirmed or refuted; "this is important" can't.

    - **It MUST be objective, not persuasive**, per `chalk:voice`'s deletion test.
      **"Unblocks future work" fails that test by surviving deletion entirely** — name the work, or cut the claim.

    - **Where the unblocking is a graph edge, wire the edge.**
      GitHub renders blocked-by with nobody maintaining it, so name the downstream in a clause rather than re-listing what the graph already shows.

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

  - **A problem stated in code dates the moment work starts**, because it describes the implementation the fix replaces — and it doesn't survive a change of approach, where the deficiency does.

  - **It also presupposes one.** Naming the types that need changing is Potential approach arriving early, in the section least equipped to mark itself speculative.

  - **Where implementation detail is what makes the gap legible it is evidence for the problem, not the problem** — one sentence, then back out.
    The code-level account belongs in What changes on the PR side, which is retrospective and so can't date.

  - **What writers drop is the gap itself.**
    A description of today's behaviour with no statement of what it can't do leaves the reader to infer the problem from the absence of a feature.
    Today's behaviour goes in Current state on an issue, or in Situation on a PR; the gap stays here.

- **Current state** — **only where today's behaviour holds details the reader needs to see the problem or bound its solution.**
  A `###` under Problem on a feature; its own section on a bug.
  Where the before is obvious to a senior engineer on the project, or the work is greenfield, it is cut.

  **How the system behaves today, as states and the events that change them** — what each reader needs, which events change which state, which changes happen together, what is retained and for how long.
  Describing it is where the constraints surface: each coupling it shows either bounds the solution or is one the change may remove.

  - **It describes behaviour, not code**, for the reason Problem does: code dates the moment work starts, and behaviour survives a change of approach.

  - **It states what is, never what is missing.**
    An absence presupposes the future state; the gap belongs in Problem, the target in Potential approach.

  - **Each coupling is marked `essential` or `accidental`** — essential where the problem imposes it and any solution must keep it, accidental where only the current system does and the change may remove it.
    On a bug, the essential ones are the invariants a fix must preserve.

  - **It stays as the *before* as the work lands** — the one exception to correcting the issue as facts change.
    On a closed issue it is what the change changed; corrected to the after, it would describe a problem nobody had.
    A fact about the before that turns out wrong is still corrected.

  - **Potential approach's future state uses the same vocabulary**, and the difference between the two is the goal tree's leaves.

- **Symptoms**
  Observable behaviour, error messages, affected conditions ("multi-writer only", "under chaos monkey testing"), and the repro.

  - **It MUST carry the literal strings** — the exact error text, the stack trace, the version, the condition that triggers it.
    `chalk:issue`'s reader 2 is matching their failure against this section rather than reading it, so this is the one section written for search.

  - **Neither of `chalk:voice`'s defaults applies here.**
    `chalk:voice`'s cut-what's-obvious rule does not license paraphrasing an error message, and the mindmap default does not license turning a trace into prose.

- **Root cause / Analysis**
  The mechanism, grounded in evidence, and **marked speculative until confirmed**.

  - **Its evidence is annotated next to the claim it supports, not gathered under a heading of its own.**
    Log excerpts, block-file contents, offset tables and message-type distributions sit next to the claim they support.

  - **Raw material MUST be annotated wherever it appears** — a dump with no statement of what the reader is looking at is noise.

  - **Where the bug *is* an ordering, see *Interleavings for sequencing bugs* below.**

- **Properties of a good solution** — **contested changes only, and never on a bug**: a bug has a correct answer, not a design space.
  The criteria any answer will be judged against.
  Unnecessary where the change is uncontroversial.
  It is an **input**: written before the choice, it constrains it, and it is what stops Potential approach being argued in a vacuum.

- **Prior art** — **contested changes only, and never on a bug**; where there is a correct answer, or nobody would push back on the direction, there is no constraint left to discover.
  Who has done this before, why, and **what constraints they had that we also do or don't**.

  This is constraint discovery, not endorsement.
  "Here's what Swift does" as a reason to do the same thing is the framing that fails `chalk:voice`'s no-persuasion rule; "Swift can do this because it has no stable ABI, and we do" is the same sentence carrying a fact.
  **What writers drop is the *don't*** — an entry listing only the constraints we share has done half the work.

- **Potential approach**
  One **goal tree** (`chalk:goal-tree`) of what has to be true when this is done — not which files to touch.
  **Future state** and **Implementation** both land here; neither is a section of its own.
  **Constraints and assumptions annotate the node they bound** (`C<n>`, `A<n>`, per `chalk:goal-tree`), card-wide ones on the root; there is no separate Invariants section.
  Where the issue has a Current state, the future state is written in its vocabulary — the same states and events — so the reader sees the difference rather than reconstructing it.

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
    - **Risks and constraints**: what we now need to be careful of, and what the work now imposes.
    - **Breaking changes**: users with problem A will need to B.
    - **Operational**: what is different for whoever is on call — a new failure mode, a metric that now means something else.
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
  Where it's an end-user feature the full guide is in the docs, so keep this short; the reader is a senior engineer on the project.

  **Where there is a forward step there is nearly always a reverse one**, and the reader who finds out otherwise finds out mid-rollback.
  Whether the migration can be undone, whether the old version can still read what the new one wrote, and what someone does who has deployed this and wants out.
  **Where the diff doesn't settle it, ask rather than guess** — a missing rollback note sends someone to find out, and a wrong one doesn't.

- **Evidence** — **what was run to show the change is correct, where a claim rests on it and the reviewer can't see it from CI.**
  **Its heading names what it shows** — "Crash recovery", "Rolling deploy" — never "Evidence".

  - **What was run, on what, and what it shows**, with the command, so the reader can rerun it.

  - **Which properties the tests do and don't exercise, where a claim leans on them.**

  - **What wasn't run is tagged `assumption:` at the claim it bears on**, per *State the confidence*.

  - **A test-plan checklist belongs nowhere in the description**, since CI renders it.

- **Out of scope**
  **Only the counter-intuitive exclusions**: what would a reasonable reader think is in scope here, and isn't?
  A list of corrected expectations, not an inventory of everything adjacent.

  - **A wrong expectation is the one that gets acted on** — someone builds on a behaviour that isn't there, or re-opens a decision that was never made.

  - **The test is `chalk:voice`'s cut-what's-obvious rule (*The reader's context*) run in the other direction**: cut what a reasonable senior engineer already knows, and *keep* what they would reasonably get wrong.
    An exclusion nobody would have expected here isn't out of scope, it is just absent.

  - **Give each entry its reason**, and the issue or PR that picks it up where one exists.

  - **Name the rule you split on** (`chalk:voice`) — this is a section where the reader's next question is "is that all of them?", and a missing sibling otherwise looks exactly like no sibling.

  - **Something we chose not to do here is out of scope; something that couldn't start until this landed is context**, per the tl;dr.

  - **Rust's "Future possibilities" lands here**: an adjacent thing we deliberately didn't do is out of scope.

- **Alternative approaches**
  The decision record.
  **One entry per road** — the design sketched, and what ruled it out.

  **Alternatives considered, Decision rationale and Dead ends all land here**, because one entry per road covers both the reasoned-against and the tried-and-abandoned, and *State the confidence* above requires the entry to say which.
  **Name what ruled a road out; do not argue that the chosen one is good.**
  Implementation-strategy choices — refactor-in-place versus parallel implementation, big-bang versus incremental — aren't alternatives at this level; they are Potential approach.
  **Name the rule you split on**, for the same reason as Out of scope.

- **Open questions**
  What is still unanswered, and **what would settle each** — a decision owed, a hypothesis nobody verified, a measurement not taken.
  Tagged `Q<n>` (`chalk:voice`) so it can be answered by reference, and **an entry MUST be deleted once it is answered**, with the answer moved to wherever it now belongs.
  **Distinct from Out of scope**, which records a decision that something is excluded; this records the absence of one.

  - **On an issue** — a to-do with a route to an answer.
    A closed issue still carrying live questions reads as unfinished work, and `chalk:issue`'s reader 3 can't tell that it isn't.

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
  A sequence reconstructed from reasoning asserts an ordering nobody observed.

- **Everything that does not carry the causality MUST be dropped.**
  A raw dump holds all the data and none of the causality, which is the opposite failure to prose and reads as noise.

- **It MUST end at the failure**, or, where the bug is latent, at the state that makes the failure reachable.
