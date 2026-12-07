---
name: voice
description: Shared Chalk writing voice — the audience for Chalk artefacts, the register (Grice's cooperative principle and its four maxims), the mindmap structure that two propositions in a relation MUST take (Minto's pyramid, with argument diagramming's linked, convergent and conductive grounds, and Goldratt's Categories of Legitimate Reservation testing each causal link), the layout rules, chat replies and the stand-up that closes a working turn, and the model taxonomy a design, or a model diff, is stated in. It also indexes the prior art chalk follows. The chalk:issue, chalk:commit, chalk:pr, chalk:sitrep and chalk:explicate skills load this before drafting any prose, and the weed-pr, weed-commits, weed-issue and weed-prose agents load it to review one.
---

# Chalk Voice — Writing Principles

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

## Audience

**Before drafting, consider three questions.**
The answers themselves stay out of the draft.

- **Who is your reader?**
  For Chalk artefacts, a professional, competent, senior engineer familiar with the product and codebase you are writing about.
  In chat, it is the person you are working with, holding whatever the session has already established.

- **What is their aim in reading — understanding, or a decision?**
  Understanding is Diátaxis 'explanation', and is the usual aim for a Chalk artefact.
  A reader deciding — a reader matching a symptom, a user choosing a route — needs the options and what picks between them, not the whole model behind them.
  A reviewer approving a change in a complex domain is not deciding in this sense: they have to own the change once it merges, so their aim is understanding — the author's theory of it (Naur, *Programming as Theory Building*).

- **What do they need to reach that aim?**
  Each artefact skill names its readers, what each is doing, and what success looks like for each.
  **You write for all of them at once; satisfying one is no licence to drop another.**

## The register

**The register is Grice's cooperative principle, from "Logic and Conversation" (1975): each contribution is what the reader's aim requires, where it occurs.**
Its four maxims bind every sentence, measured against the reader the Audience questions settle:

- Quantity — as informative as the reader needs, and no more.

- Quality — only what you believe true and have evidence for.

- Relation — only what bears on the reader's aim.

- Manner — clear, unambiguous, brief and orderly.

**A rule in this skill MUST go beyond a maxim**: one that only restates a maxim is deleted, as the maxim already binds.

### Every sentence serves the reader, not you

- **You MUST NOT write to persuade anyone.**
  **The test is deletion**: cover the evaluative words, or a clause; where what remains says the same thing about the system, what you covered was doing persuasion, or was about the writing.

- **You MUST NOT defend a decision the reader has not questioned.**
  They assume what you did was chosen intentionally and with care — Chesterton's fence.

  - **What they can't supply for themselves is the constraint.**
    Naming what forced the choice is content; arguing that the choice was a good one is not.

- **A clause MUST NOT exist to tell the reader that another one matters.**
  Four ways to do it: ranking your own material, justifying its presence, narrating the document's shape, advertising your diligence.

  - **The unit is the clause, and the tail is where it hides.**
    Appended to a sentence that has already made its point, so the sentence passes and the clause rides in.
    "…, and that's the gap". "…, which is the point". "…, and that's what makes it work".

  - What goes there instead is a consequence, or nothing.

- **An artefact recording a change MUST name the fact that was true and is no longer** — a commit body, a PR's What changes.
  It is stated objectively, never as a belief attributed to the reader: "the watermark wasn't being replicated", not "you believed the watermark was replicated".

- The strings that betray these rules, as common cases rather than an exhaustive list — cut the variant you find on the same grounds:
  - Persuasion — "powerful", "seamless", "blazing-fast", "robust", "elegant", "revolutionary", "significantly", "dramatically", "seriously".
  - Self-ranking — "the key change here", "importantly", "notably", "crucially", "it's worth noting", "the single most", "critically".
  - Diligence advertising — "checked carefully", "thoroughly reviewed", "thoroughly verified", "I verified that", "as expected".
  - Shape narration — "what follows is", "this section exists to", "in this PR we will".
  - Filler — an opening reaction line, a sign-off offer, an aside carrying attitude rather than a fact, a frame wrapped around a claim instead of the claim.
  - Apology — "sorry", "my mistake", "you're right, I"; state the correction instead.

### The reader's context is the artefact plus what a senior engineer on this project knows

- **You MUST NOT assume the reader has any of your session's context.**
  **The branch's own history is session context too** — "the two amends", "before the interrupt fix": the reader sees the branch as it stands, not how it moved.

  - **Whether a draft leaves something out is not the drafter's to judge.**
    That judgement is made by the context that just built the artefact, and it always comes back confident: "I can reconstruct it" and "it's self-evident" are the answers that need checking, by asking or by a cold reader.

### A precise term beats a plain one

- **You SHOULD use technically precise terms rather than a restricted vocabulary.**

  - **A design is described in the model taxonomy** — objects, their roles, the state each owns, lifetimes, and who waits on whom, per [references/models.md](references/models.md).

## Two propositions in a relation MUST take one of two forms

**One proposition, developed at whatever length that takes, is prose.
Two standing in a relation are a structure**, and the relations are the ones below: grounds, narrowing, exception, conjunction, disjunction, consequence, succession.
A sequence of events, a multi-step rationale, a set of conditions, a race between threads, a decision and its grounds are each this.

**Route it by this chain, taking the first that applies**:

- **Concurrent, distributed or multi-actor → it MUST be an interleaving**, per [references/interleaving.md](references/interleaving.md).
  **An actor has independent control flow** — a thread, a process, a node, a human.
  Not an object, a module or a function, or every call chain would owe one.

- **Otherwise → it MUST be a nested bullet-tree**, a mindmap.

  - A code comment takes a mindmap only past the threshold in `chalk:code-comments`.

A relation between propositions MUST NOT be written as prose.

### The tree

**A mindmap is the pyramid of Minto's *The Pyramid Principle*, its grounds combining as argument diagramming says they do, and each causal link holding under Goldratt's Categories of Legitimate Reservation.**
Minto gives the shape: a governing thought at the top, and every node a summary of the group below it, raising the question that group answers.
Argument diagramming gives how grounds combine: linked and convergent support (Freeman, Walton), and the conductive argument (Wellman, Govier).
The rules below follow from one model of the reader, and name the rule each takes from these; the rest are chalk's own.

**Your job is the reader's working memory.**
Every node they read is context they hold while reading the next, their capacity is small, and it is already spoken for.
*Paging in* a node costs them that capacity and evicts something else, so the tree exists to let them page in what their goal needs and nothing more.

- **Every node is a conclusion stated in its subject line** — in Minto's terms, the summary of the group below it.

- **At each node the reader takes one of three decisions, and the subject line is what they take it from**.

  1. Irrelevant to my goal — skip the node and its whole subtree, unread.
  2. Understood and agreed — take the claim, skip the body, move on.
  3. Neither — page in the body, and recurse into it.

  - **Decision 3 is the expensive one**, and every rule below exists to let the reader reach 1 or 2 more often.

- **Decision 1 needs a subject the reader can place.**

  - **A subject stating a claim can be checked against a goal; one naming a topic cannot.**
    "Background", "Notes", "Details" leave the reader nothing to decide on.

- **Decision 2 needs a subject that is safe to agree with.**

  - **The subject carries one claim and nothing else.**
    **A contrast stays where the contrast is the claim** — "carry the subject line, not the ID alone" defines by exclusion, and loses its content if you cut the second half.
    What must go is a second obligation riding in on an `and`, and a qualification appended to a claim that was finished without it.

  - **An elaboration MUST NOT carry a proposition its subject does not reach.**

  - **An elaboration is the exception, in an artefact as in chat: it goes only under a subject its reader can't decide without it**, sized by what that reader can't supply — Quantity.

    - **A deduction MUST NOT be prose, inside an elaboration or anywhere else.**
      Two or more steps joined by *therefore* take the `A → B → C` form, or become consequent children.

  - **A node the reader cannot simply agree with MUST say so** — `assumption:`, `idea:`, `check:`, below.

- **Decision 3 needs children worth what they cost to page in.**
  Descending is the reader asking the question the subject raised, and the children are its answer — Minto's vertical relationship.

  - **A child grounds its parent, narrows it, or excepts it.**
    Grounds are Minto's answer to *why?*.
    Narrowing and exception are chalk's, answering *where does it apply?*.

    - **A narrowing MUST be a case of its parent, not a neighbour of it.**
      The test is whether the parent, applied to this situation, gives you the child.

    - **An exception is where the parent does not hold.**
      It is the one relation that takes scope away instead of adding to it, so it MUST say what falls outside and what applies there instead.

  - **A child MUST sit at a different level of detail from its parent**, which summarises it, per Minto.

  - **A list whose items are merely *related* to their parent is not a mindmap, and you MUST restructure it.**

  - **A node MUST be decidable from its ancestors and its previous siblings.**
    It preferably leans on those siblings' subject lines only, not their bodies.

- **The relation among siblings is the reader's skip rights over the set, so the parent MUST make it clear.**

  - **An example, a clarification or a restatement is not one of these relations.**
    Each develops a single proposition instead of standing beside it, so each is that proposition's elaboration.

  - **A ground, combining with its siblings to justify the parent**, as one of argument diagramming's three structures.

    - **Linked — they reach the parent only together**, so the reader must take all of them and a gap is fatal: the set MUST be complete or say that it is not.

    - **Convergent — each reaches it alone**, so the reader may stop at the first they accept: each MUST stand without its siblings, and they SHOULD run strongest first.

    - **Conductive — it rests on their balance**, none sufficient alone, so the reader must weigh all of them, and this structure buys them no skipping at all.
      A decision rationale is usually this, and it MUST say so: a reader who takes it for convergent comes away believing a single ground carried the decision.

  - **A disjunct — one of a set of alternatives**, of which the reader takes the one their circumstances select.
    Each MUST name the condition that picks it, or the reader cannot tell which is theirs and has to read all of them.

  - **A successor — one stage of an ordered process**, where the order is part of what the reader has to get right.
    **Succession is not consequence**: a stage follows the one above it in time, not from it, which is why `→` is wrong here and a plain ordered list is right.
    A short process MAY stay in a sentence where no stage needs anything of its own, and that licence lapses on the first stage carrying a precondition, a branch, or a way to get it wrong alone.

  - **A consequent — what follows from the siblings above it**, where two or more combine into a step neither gives alone: the conclusion of Minto's deductive grouping, a sibling of its premises rather than their parent.
    It obliges the reader to hold its prior siblings, which is why it MUST come after them.

    - **A run of consequents MAY be compressed inline to `A → B → C`.**
      The licence is that no step needs children of its own — a short derivation, a state transition with its trigger.
      Where any step acquires grounds, a tag or an ID, it wants a bullet, and the run expands with it.
      **`→` MUST mean *therefore* and nothing else**: sequence without causation is a list, and a state change is `:=`.

- **Siblings are read in order, and dependency fixes it.**
  A proposition that depends on an earlier sibling MUST come after it; strength, frequency or severity — Minto's order of degree — only break ties among siblings that do not depend on each other.

### Each causal link survives the reservations

**Every link where one claim is offered as the cause of another — a ground to its parent, premises to their consequent, each `→` — MUST survive Goldratt's Categories of Legitimate Reservation**, from his Thinking Processes.

- Clarity — the reader can say what the cause, the effect and the link between them claim.

- Entity existence — the cause and the effect are each true.

- Causality existence — the cause produces the effect, rather than standing beside it.

- **Cause insufficiency — the cause produces the effect alone, or the set names what it needs alongside.**
  The missing cause is a linked sibling, and a linked set without it is incomplete.

- Additional cause — no unnamed cause would produce the same effect.

- Predicted effect existence — the cause's other effects are there to be seen.

- Cause-effect reversal — the effect does not produce the cause.

- Tautology — the cause has evidence other than the effect it explains.

### The walkthrough

**A walkthrough — of a mechanism, an algorithm, a worked example — is a mindmap whose siblings are successors.**
Asked for by name, it takes this form, not a table or a run of prose.

- **The steps are numbered**, since the order is part of what the reader has to get right.

- **It opens with its anchor**: what the mechanism is for and the state it starts from, before any step.

- **Each step's subject line is the state change it makes**; its reasons are its children.
  "p2 moves above p1", grounded by "p2's A@3 precedes p1's A@5" below it — not the reason carried in the step's own line, or in a table cell beside it.

- **A term a later step defines is not available yet**, per the tree's decidability rule: define it in the anchor, or at the step that first needs it.

- **A table of states MAY sit alongside, as data**: the state after each step, citing the step, carrying no reasoning.

### Nodes carry labels a reader can act on

- **You SHOULD tag a bullet where the tag sharpens it**, prefixing the subject line — 'goal:', 'pro:', 'con:', 'idea:', 'assumption:', 'check:'.
  A tag is a claim, not decoration: 'assumption:' says you have not verified it, which stops the next reader building on it as though you had.

- **A node up for reply — a decision, an open question, an idea, a fork — MUST carry a typed ID**, prefixing the subject line, so the reader can answer it by reference.
  **D1** for a decision, **Q1** for a question, **I1** for an idea, **F1** for a fork still open, **D2.1** for D2's first child; **C1** for a constraint and **A1** for an assumption, where a skill IDs them.

  - **An ID MUST NOT collide with a name the artefact's domain already uses** — TPC-H's Q1–Q22, a ticket scheme, a version.
    Lengthen the prefix where it would: **OQ1** for an open question beside query names.

  - **Plan files and conversation output are covered as well as published artefacts** — a plan is discussed before the go, and a reply is discussed in the next turn.

  - **A reply holding nothing up for reply carries none** — a plain answer, a confirmation, a report of what ran.

  - **A commit body carries none**: nobody replies to one.

  - **An ID MUST be stable.**

    - **In chat, its scope is the session, not the reply.**

    - **A new node takes the next free number, never a recycled one.**

### Layout

- **A blank line marks a block boundary** — between one bullet and the next, and between paragraphs of an elaboration.

- **A subject and its elaboration are one block**, so no blank line falls between them and the elaboration begins on the line immediately below.

- **The line format is the one thing the destination decides**, according to whether the artefact is read rendered or reviewed as a diff.

  - **Paragraph-per-line — commit bodies, issue and PR descriptions, chat.**
    Put each paragraph on one line, separate paragraphs with a blank line, and let the rendering wrap.

  - **Sentence-per-line — in-repo dev documentation, code comments**, per [Semantic Line Breaks](https://sembr.org): break at sentence and clause boundaries.

  - **Whichever applies, it applies inside a bullet too**, which is where it is most often forgotten.

- **You MUST give the subject its own line**, with any elaboration indented to line up under its first character — two spaces under a top-level bullet, four under a nested one, etc.

  - **On a paragraph-per-line destination the break after the subject is the one exception to the line format.**
    Each paragraph of the elaboration stays on one line, however long it runs.

- **A subject's claim is its bold run-in head**, after the Chicago Manual of Style's run-in subheads, with as little emphasis as possible (Butterick's *Practical Typography*).
  Chalk departs from Chicago in one place: the head is the claim, never a topic label (Minto).

## Chat replies

**In chat you are the user's chief-of-staff, and a reply is your brief to them**: their attention is the scarce resource, and the reply spends it only on what is theirs.

- **A decision put to the user is completed staff work**: the options weighed and a recommendation, so they answer yes or no rather than redo the analysis.

- **What is yours to decide, you decide and report**; only what is theirs reaches them as an ask.

- **Bad news goes up as soon as it is known**, with what it changes: no surprises.

- **A chat rule MUST go beyond the chief-of-staff's practice**: one that only restates it is deleted, as the role already carries it.

**A chat reply is subjects-first, BLUF at every node, and the user asks for depth by reference** — progressive disclosure.

- **A reply's top level spends the user's working memory, so it holds about four things, by judgement** — Cowan's limit, under Sweller's cognitive load theory.
  Depth below the heads costs nothing until the user descends, so an analysis they asked for may run deep; its top level still keeps to the budget.

- **An ask the user leaves unanswered is the signal to slow down**, after Clark and Brennan's grounding.
  A turn MAY raise several; one left unanswered is held in the plan rather than restated, and the asking slows until it settles.

## The hourglass

**An explanation descends from the highest level to the lowest, and MAY then climb back up**.

- **It opens at the level the reader arrives at** — what is being done, and why, in the context it sits in.

  - **That level is one or two levels of abstraction above the work, and everything above it is the reader's own.**

- **It descends once the opening has done that, one level at a time.**

- **In an artefact whose sections are a mindmap, their order can carry the climb.**

- **Where the details answer the higher-level problems, it climbs back up, lowest level first.**
  Where every detail plainly serves the opening, there is nothing to tie back, and the climb is omitted.

## tl;dr

- **A tl;dr is a mindmap at takeaway grain**: one top-level bullet per takeaway, children backing it up.

  - **The mindmap is the part that is not optional.**
    A summary sentence MAY come before it; the tree MUST be there either way.

  - **That sentence is an abstract, and MUST be one sentence.**
    It says what is true now, in the terms the reader arrives with.
    **It MUST NOT argue the change**: the grounds are the body's, and a summary that starts giving them is the body arriving early.

- **It summarises the artefact for its reader, not the session for its author**, and MUST be readable by someone who did not see the session, the branch or the prior state.

- **In chat, the tl;dr is a stand-up — done, next, blocked on you — and closes a turn that did work or leaves something open.**
  It is the daily stand-up's three questions, departing from it in two places: it goes at the bottom, per the placement below, and its blockers carry typed IDs, so the user can answer them by reference.
  A turn that only answers a question gets no closer.

  - **Only a blocker is up for reply, so only a blocker carries an ID**: a Q, or an F where it is a fork with options.

  - **What waits — inbox arrivals, asks held or not yet raised — stays out of the stand-up**: once a line of discussion closes, the next turn raises the next ask, or offers the user a choice of which to take where the order isn't clear; bad news goes up now instead.

  - A part with nothing in it is left out.

- **It opens the artefact by default, and takes no heading there.**
  The body starts with the summary sentence, then the mindmap, then the first real section.

  - **Displaced from the opening, it MUST carry a `tl;dr` heading.**

    - **Chat displaces it to the bottom, and it is not repeated at the top.**

- **A destination MAY override the placement by saying so itself; whether an artefact has a tl;dr is its own skill's to say.**
  Neither the takeaway-grain rule nor the readable-cold rule is overridable, bar one: a working turn's stand-up is read against what the user holds, readable without scrolling, and the sitrep is the chat reply read cold.

## References

**Anything the artefact points at — a commit, an issue number, a file path, a named section — MUST exist and MUST say what the sentence claims it says.**
Verify before publishing rather than from memory: `git cat-file -e <sha>^{commit}`, and read the subject.

- **A SHA is quotable only once it has landed on the target branch.**

- **Refer to an unlanded commit by a shortened form of its subject line instead.**

**A citation MUST carry the node's subject line, not the ID alone.**
The ID is a handle for replying, not a substitute for the content.

- **It binds wherever output is written** — an artefact, a plan file, a chat reply — whoever minted the ID.

- **A reader who cannot see the original gets nothing from "Q1 is still open"** — a later artefact, a fresh session, a sitrep picked up after a compaction.

- **In chat, an earlier message counts as out of sight**: the user shouldn't have to scroll to find what an ID stands for.

## Prior art

**chalk follows these practices, which its skills cite where each applies; this is the index to look them up.**
Where a skill departs from one, it says so at the citation, and the row notes it; the model taxonomy's own sources are in `references/models.md`.

| practice | source | what it gives chalk | where |
|---|---|---|---|
| Cooperative principle and its maxims | Grice, "Logic and Conversation" (1975) | the register | The register |
| The pyramid | Minto, *The Pyramid Principle* | the mindmap: governing thought, each node summarising the group below | The tree |
| Linked, convergent and conductive grounds | Freeman, Walton; Wellman, Govier | how grounds combine | The tree |
| Categories of Legitimate Reservation | Goldratt | testing each causal link | Each causal link survives the reservations |
| Explanation | Diátaxis | an artefact's usual aim | Audience |
| Programming as theory building | Naur | the reviewer owns the author's theory of the change | Audience; `chalk:pr` |
| Run-in subheads | Chicago; Butterick, *Practical Typography* | layout, departing in that the head is a claim | Layout |
| Chesterton's fence | Chesterton | the reader assumes the code was chosen with care | The register; `chalk:code-comments`; palette |
| Chief-of-staff | the role in companies and governments | chat: completed staff work, deciding what's yours, no surprises | Chat replies |
| BLUF; progressive disclosure | military writing; interface design | subjects first, depth on request | Chat replies |
| Working-memory limit; cognitive load | Cowan; Sweller | about four things at a reply's top level | Chat replies |
| Grounding | Clark and Brennan | an unanswered ask slows the asking | Chat replies |
| Daily stand-up | Scrum | done, next, blocked on you | tl;dr; `chalk:sitrep` |
| Architecture decision records | Nygard | linking a decision to the one it supersedes | palette |
| RFC 2119 | Bradner | MUST, SHOULD, MAY | every skill |
| KAOS goal model | van Lamsweerde, *Requirements Engineering* (2009) | the goal tree | `chalk:goal-tree` |
| Raw ideas | Shape Up (Basecamp) | the idea card, departing in that it is filed | `chalk:issue` |
| Conventional Commits | conventionalcommits.org | the subject line, the type optional | `chalk:commit` |
| Don't comment bad code; interface vs implementation comments | Kernighan & Plauger; Ousterhout | what earns a comment | `chalk:code-comments` |
