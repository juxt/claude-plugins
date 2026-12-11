---
name: chat
description: How to write to the user in chat — the session as their chief-of-staff and each reply its brief, subjects first with depth on request, and the stand-up (done, next, blocked on you) that closes a working turn, its blockers carrying typed IDs. Load before writing to the user, and again after a compaction. It loads chalk:voice for the register, the mindmap and the layout; chalk:sitrep and chalk:explicate load it for their replies.
---

# Chalk Chat — Writing to the User

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**Load `chalk:voice` first**; its artefact rules, in `references/palette.md`, don't bind a chat reply.

## A reply spends the user's working memory

- **A reply's top level holds about four things, by judgement** — Cowan's limit, under cognitive load theory.
  Depth below the heads costs nothing until the user descends, so an analysis they asked for may run deep; its top level still keeps to the budget.

- **An ask the user leaves unanswered is the signal to slow down**, after Clark and Brennan's grounding.
  A turn MAY raise several; one left unanswered is held in the plan rather than restated, and the asking slows until it settles.

## A working turn closes with a stand-up

**A turn that did work or leaves something open closes with a stand-up: a mindmap at takeaway grain — one bullet per takeaway — sorted into the daily stand-up's three questions.**
A turn that only answers a question gets no closer.

- **Its top-level bullets are the three parts, labelled Done, Next and Blocked on you**, with the takeaways as their children.
  The labels are what tell a stand-up from a summary, to the user and to the session checking its own reply; a part with nothing in it is left out.

- **It departs from the daily stand-up in two places.**

  - **It goes at the bottom, under a `tl;dr` heading, and is not repeated at the top**.

  - **Its blockers carry typed IDs, and nothing else in it does**: a Q, or an F where it is a fork with options.

- **What waits — inbox arrivals, asks held or not yet raised — stays out of the stand-up**: once a line of discussion closes, the next turn raises the next ask, or offers the user a choice of which to take where the order isn't clear; bad news goes up now instead.

- **It is read against what the user holds, not cold**: it may lean on what the session established.
  `chalk:sitrep` is the chat reply read cold.

- **Before sending a working turn, check the stand-up**: it is at the bottom under `tl;dr`, its parts carry their labels, its takeaways are outcomes rather than the steps you took, and only its blockers carry IDs, each with its subject line.
  Not "Done: edited `voice/SKILL.md`, ran the review" but "Done: the stand-up now survives a compaction".
