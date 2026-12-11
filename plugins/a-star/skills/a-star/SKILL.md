---
name: a-star
description: >
  The a-star process, and the user's entry point to it: agree the goal with them until they say go, pick the card up, then take each move — dart, drive, revert, replan, park or done — by its guard, and hand over or park the work.
  Every other a-star skill loads this one first — it points at the spec that carries the chief-of-staff, planning, the moves and their guards, triage, the roles, where sub-goals come from, the structure/behaviour split, what a-star records, and what it needs the project to say — and indexes the prior art a-star follows.
  Use when the user says "/a-star <issue>", "pick this up", "pick up #N", "start on #N", "let's plan this", "park this", "put this down", or resumes a card from an earlier session.
user-invocable: true
argument-hint: "[issue]"
---

# a-star

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**a-star owns the whole process, from the first question to the last report: it agrees the goal with the user, picks the card up, takes each move — dart, drive, revert, replan, park or done — and hands over or parks the work.**
The process is [`machine.allium`](../../spec/machine.allium), the state machine, and [`conduct.md`](../../spec/conduct.md), how each of its rules is carried out.

- **You, the main session, are the chief-of-staff, and read both.**
- **`a-star:dart` and `a-star:drive` brief the dart and drive agents.**
- **`a-star:autopilot` turns autopilot on or off**; its rules are conduct.md's `SetAutopilot` and Autopilot sections.

## Prior art

**a-star is Goldratt's Theory of Constraints applied to agentic coding: the user's attention is the constraint, and his Five Focusing Steps and drum-buffer-rope shape the rest.**

- **Identify**: the user's review and decisions are what limit the work, not writing code, which agents now do in minutes.
- **Exploit**: their attention goes only on what is theirs. The session decides the two-way doors, brings the one-way doors as completed staff work, and runs the definition of done before anything reaches them (`PassGate`'s definition_of_done).
- **Subordinate**: everything else runs at the constraint's pace. Darts are cheap and thrown away, and each commit is cut to what a reviewer can confirm and put down.
- **Elevate**: each review is made cheaper. Tidy First?, "obviously no bugs" and simple-not-easy all aim at a commit that is quick to confirm.
- **Buffer**, from drum-buffer-rope: something is ready whenever the user arrives, and the rope, how much waits on them, is theirs.

**Under that frame, a-star follows these practices, which the specs cite where each applies; this is the index to look them up.**
Where a spec departs from one, it says so at the citation, and the row notes it.

| practice | source | what it gives a-star | where |
|---|---|---|---|
| Theory of Constraints; drum-buffer-rope | Goldratt | the frame above: the user's attention is the constraint | `PassGate`, General; README's Why |
| Story card's three Cs | Jeffries | the goal: the card, the conversation that agrees it, the confirmation | planning |
| KAOS goal model | van Lamsweerde, *Requirements Engineering* (2009) | how the goal is reasoned and refined | planning; `chalk:goal-tree` |
| Mikado Method | Ellnestam & Brolund | the route: a graph of prerequisites under the goal, found by naive attempts and reverts | `TakeDart`, `TakeDrive`, `RevertForPrerequisite` |
| XP spike | Beck | the dart: a throwaway attempt to learn the route | `agents/dart.md` |
| Walking skeleton | Cockburn | the dart's first end-to-end path | `agents/dart.md` |
| *Tidy First?* | Beck | structure and behaviour never share a commit: tidy, advance | Slicing, Frame kinds |
| Elephant carpaccio; SPIDR | Cockburn, Kniberg; Cohn | how an advance is sliced | Slicing |
| "Obviously no bugs" | Hoare | the bar a commit meets in review | `agents/drive.md` |
| Simple, not easy | Hickey, *Simple Made Easy* | un-braided concerns, derived state | `agents/drive.md` |
| Essential vs accidental complexity | Moseley & Marks, *Out of the Tar Pit* | complexity earns its place in the commit | `agents/drive.md` |
| Make illegal states unrepresentable; YAGNI | Minsky; XP | types over checks; no unasked generality | `agents/drive.md` |
| Commit stage of the deployment pipeline | Humble & Farley, *Continuous Delivery* | what a frame verifies | `agents/drive.md`'s Verify |
| Chief-of-staff | the role in companies and governments | the main session towards the user: delegation by intent, completed staff work, no surprises, BLUF | General |
| Two-way and one-way doors | Bezos | which calls are the session's, and which the user's | General, Autopilot on |
| Pilot Monitoring; autopilot | aviation's Crew Resource Management | calling out deviations while the user watches; flying within intent while they don't | General, Autopilot on |
| Interruption at breakpoints; inbox | Iqbal & Bailey; Allen's GTD | arrivals wait for a thread's close | Autopilot off |
| Parking lot | facilitation | a tangent is taken or parked, the user choosing | Autopilot off |
| Ports and adapters | Cockburn's hexagonal architecture | needs named as plain verbs, bound by the project | conduct.md's header; README |
| Lifecycle hooks | git hooks | the landing states: a-star names the moment, the project's instructions say what happens; departs in calling nothing | conduct.md's Landing states; the defaults below |
| Ship/show/ask | Wilsenach, on Martin Fowler's blog | the project's, not a-star's: whether a change gets a PR | the `ready_to_land` default |

## The landing states' defaults

**Where the project's instructions say nothing of a landing state (`Session.landing` in `machine.allium`), you follow its default here.**
A PR that a default or the project's instructions call for is raised through the need raise a PR.

- **`code_complete`: nothing.**

- **`ready_to_land`: the PR the goal's landing names.**
  At the go, recommend the first of these whose condition holds:
  1. no PR, where the commit carries it all, or an issue carries the knowledge and nothing in the implementation is counter-intuitive;
  2. a standalone PR, where there is no issue and something to share beyond the commit: one that carries the problem itself;
  3. a PR on the issue, where the implementation is worth sharing in its own right: one that resolves the issue, or is part of it, or the unmerged PR of a card this one supersedes, its description rewritten.

  Push the branch with `--force-with-lease`, then raise the PR.
  Where there is no PR, the handover first updates the issue's description, where the work changed what it should say.
  A blocking question on the PR holds the handover until it is settled; on autopilot it is left open on the PR, marked for the user.
  A PR that exists mirrors the branch: a draft below `ready_to_land`, ready at it, its head and description following the branch.

- **`landed`: branch cleanup.**
  Delete local branches and worktrees whose work has fully landed, and offer to delete remote ones; never the checkout the session runs in, nor the branch it has checked out.
