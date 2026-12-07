---
name: sitrep
description: >
  Report where the current session has got to as a stand-up at the altitude of its goals — done, next (what waits: work in hand, agents in flight, the inbox, held asks, ideas) and blocked on you, with typed IDs on what is up for reply.
  Use when the user says "/sitrep", "where are we", "where were we", "recap the session", "what's still open", "I need the bigger picture", or is picking a session back up after a break, a compaction or a handover.
user-invocable: true
argument-hint: "[optional focus, e.g. a subsystem, or \"just the open questions\"]"
---

# Chalk Sitrep — Where the Session Has Got To

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

A sitrep zooms out one level from the thread in hand, rather than re-entering at the same one: the user runs it when the turn's context isn't enough and they need the bigger picture.
It opens at the goals the session serves, with the thread in hand placed under one of them.
It is `chalk:voice`'s stand-up — done, next, blocked on you — at that altitude, with each part grouped by goal.
It is the state the session has reached, and what still needs a decision.

`$ARGUMENTS`, if given, narrows the scope; report only on that and say in one line what you left out.

## Before you write

- **Load `chalk:voice`** — the register, every parent a claim its children back up, and the typed-ID scheme the open items run on.

- **Its register applies; its palette doesn't.**

## Ground the report before writing it

**Ground the report in the repo, per `chalk:journal`'s What has landed.**

- **Check the working tree** — `git status`, `git diff --stat`, and `git log` back to where the session started.

- **Load `chalk:journal`, and read the session's journal and the plan it names, where it started one.**

- **Check what the session runs on against what has landed** — an installed plugin older than the one on the branch, a branch behind its remote — and say where they differ.

- **Re-read the artefacts the session claims to have produced** where cheap — the file, the issue, the PR body.

- **Say so if the context was compacted.**
  One line, at the top: the earlier part of the session is a summary, so coverage before that point is partial.

## Done

**One bullet per change that actually landed, children carrying the specifics.**
The reader is reorienting, so they take subject lines and stop: each MUST be agreeable without its children, which for Done means it says what is now true rather than what was worked on.
No IDs here — Done is not up for reply.

- **Landed means verified**, not attempted: the file is written, the test passed, the commit exists.

- **Tag anything claimed but unchecked with `unverified:`** rather than promoting or dropping it.

- **Something discussed but not built is not Done** — it is an idea, and belongs in Next.

## Next

**Everything that waits, which the stand-up leaves out of a working turn, so the sitrep is where the user pulls it.**

- **An obvious next move comes first**; where there isn't one, don't invent it.

- **What is in hand, and the agents in flight** — drives, weeds, darts, and other sessions the work waits on.

- **The journal's inbox.**

- **`I<n>` ideas**: raised, not adopted, each saying what would settle it.
  Parked ideas — the pile — come last, as subject lines only.

## Blocked on you

**Every open question and fork, asks held because the user left them unanswered included**: the user asked to zoom out, so the list is full, where a working turn's slows.
Each item carries a typed ID, so the user can answer `Q2` and leave the rest alone.

**Every ID in a sitrep carries its subject line, a range included, one subject per ID**: its IDs are the oldest the user meets, per `chalk:voice`'s citation rule.

- **`Q<n>` — question**: needs the user's answer, and the work is blocked or guessing without it.

- **`F<n>` — fork**: a decision the work is standing at, not yet made — the journal's `D<n>` is one made. Say what the options are and which way you lean, per the voting scale.

Per item, children say **why it is still open and what would settle it**, and which work in flight it blocks.

- **A closed item drops out silently.**

**The sitrep is the stand-up, so it carries no separate tl;dr.**
Blocked on you sits last, per `chalk:voice`'s placement for chat, and readable cold still binds: someone who did not see the session gets where the work stands and what it waits on.

## When the work has an issue or an open PR

**Those are grounding sources, and they are where anything durable belongs.**

- **Read them before writing.**

- **Nothing in a sitrep should be material that isn't already in one of them, or on its way there.**
  Where it turns out to be the only place something is written down, that's the finding — say so.

- **Offer to write a blocker or an idea up where it would outlive the session.**
  An unresolved `Q` goes to the **Open Issues** section of whichever artefact owns it — the issue for the problem or the direction, the PR for the change that landed — via `chalk:issue` or `chalk:pr`. Offer, don't do it unasked: a sitrep is a read.

## Cut hard

**A sitrep the user skims is worse than three bullets they read**: summarise at the altitude of the work, not the tool calls, and drop dead ends unless the reason they failed constrains what comes next; don't recap the user's own instructions back to them.
