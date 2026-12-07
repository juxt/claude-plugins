---
name: a-star
description: >
  The a-star process, and the user's entry point to it: agree the goal with them until they say go, pick the card up, then take each move — dart, drive, revert, replan, park or done — by its guard, and finish or park the work.
  Every other a-star skill loads this one first — it points at the four specs that carry the chief-of-staff, planning, the moves and their guards, triage, the roles, where sub-goals come from, the structure/behaviour split, what a-star records, and what it needs the project to say — and indexes the prior art a-star follows.
  Use when the user says "/a-star <issue>", "pick this up", "pick up #N", "start on #N", "let's plan this", "park this", "put this down", or resumes a card from an earlier session.
user-invocable: true
argument-hint: "[issue]"
---

# a-star

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**a-star owns the whole process, from the first question to the last report: it agrees the goal with the user, picks the card up, takes each move — dart, drive, revert, replan, park or done — and finishes or parks the work.**
The process is four specs: [`common`](../../spec/common.allium), [`chief-of-staff`](../../spec/chief-of-staff.allium), [`dart`](../../spec/dart.allium) and [`drive`](../../spec/drive.allium).

- **You, the main session, are the chief-of-staff, and read all four.**
- **`a-star:dart` and `a-star:drive` brief the dart and drive agents.**
- **`a-star:autopilot` turns autopilot on or off**; its rules are `TakeChosen` and `SetAutopilot` in the chief-of-staff.

## Prior art

**a-star is Goldratt's Theory of Constraints applied to agentic coding: the user's attention is the constraint, and his Five Focusing Steps and drum-buffer-rope shape the rest.**

- **Identify**: the user's review and decisions are what limit the work, not writing code, which agents now do in minutes.
- **Exploit**: their attention goes only on what is theirs. The session decides the two-way doors, brings the one-way doors as completed staff work, and runs the definition of done before anything reaches them (`CheckDone`).
- **Subordinate**: everything else runs at the constraint's pace. Darts are cheap and thrown away, and each commit is cut to what a reviewer can confirm and put down.
- **Elevate**: each review is made cheaper. Tidy First?, "obviously no bugs" and simple-not-easy all aim at a commit that is quick to confirm.
- **Buffer**, from drum-buffer-rope: something is ready whenever the user arrives, and the rope, how much waits on them, is theirs.

**Under that frame, a-star follows these practices, which the specs cite where each applies; this is the index to look them up.**
Where a spec departs from one, it says so at the citation, and the row notes it.

| practice | source | what it gives a-star | where |
|---|---|---|---|
| Theory of Constraints; drum-buffer-rope | Goldratt | the frame above: the user's attention is the constraint | `CheckDone`, conduct; README's Why |
| Story card's three Cs | Jeffries | the goal: the card, the conversation that agrees it, the confirmation | planning |
| KAOS goal model | van Lamsweerde, *Requirements Engineering* (2009) | how the goal is reasoned and refined | planning; `chalk:goal-tree` |
| Mikado Method | Ellnestam & Brolund | the route: a graph of prerequisites under the goal, found by naive attempts and reverts | dart, drive, `RevertForPrerequisite` |
| XP spike | Beck | the dart: a throwaway attempt to learn the route | `dart` |
| Walking skeleton | Cockburn | the dart's first end-to-end path | `dart` |
| *Tidy First?* | Beck | structure and behaviour never share a commit: tidy, advance | `common`, `drive` |
| Elephant carpaccio; SPIDR | Cockburn, Kniberg; Cohn | how an advance is sliced | `common` |
| "Obviously no bugs" | Hoare | the bar a commit meets in review | `drive` |
| Simple, not easy | Hickey, *Simple Made Easy* | un-braided concerns, derived state | `drive` |
| Essential vs accidental complexity | Moseley & Marks, *Out of the Tar Pit* | complexity earns its place in the commit | `drive` |
| Make illegal states unrepresentable; YAGNI | Minsky; XP | types over checks; no unasked generality | `drive` |
| Commit stage of the deployment pipeline | Humble & Farley, *Continuous Delivery* | what a frame verifies | `drive`'s `Verify` |
| Chief-of-staff | the role in companies and governments | the main session towards the user: delegation by intent, completed staff work, no surprises, BLUF | `chief-of-staff` |
| Two-way and one-way doors | Bezos | which calls are the session's, and which the user's | conduct, autopilot |
| Pilot Monitoring; autopilot | aviation's Crew Resource Management | calling out deviations while the user watches; flying within intent while they don't | conduct |
| Interruption at breakpoints; inbox | Iqbal & Bailey; Allen's GTD | arrivals wait for a thread's close | `TakeChosen` |
| Parking lot | facilitation | a tangent is taken or parked, the user choosing | `TakeChosen` |
| Ports and adapters | Cockburn's hexagonal architecture | needs named as plain verbs, bound by the project | conduct; README |
| Ship/show/ask | Wilsenach, on Martin Fowler's blog | the project's, not a-star's: whether a change gets a PR | `BeginPlanning` |
