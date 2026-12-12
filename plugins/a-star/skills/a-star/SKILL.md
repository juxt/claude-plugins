---
name: a-star
description: >
  The a-star process, and the user's entry point to it: agree the goal with them until they say go, pick the card up, then take each move — dart, drive, restack, a definition-of-done gate or park — by its guard, and hand over or park the work.
  Every other a-star skill loads this one first — it points at the spec that carries the chief-of-staff, planning, the moves and their guards, triage, the roles, where the Mikado graph's nodes come from, the structure/behaviour split, what a-star records, and what it needs the project to say — and indexes the prior art a-star follows.
  Use when the user says "/a-star <issue>", "pick this up", "pick up #N", "start on #N", "let's plan this", "park this", "put this down", or resumes a card from an earlier session.
user-invocable: true
argument-hint: "[issue]"
---

# a-star

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**a-star owns the whole process, from the first question to the last report: it agrees the goal with the user, picks the card up, takes each move — dart, drive, restack, a definition-of-done gate or park — and hands over or parks the work.**
The process is [`machine.allium`](../../spec/machine.allium), the state machine — a Kanban card over a Mikado graph — and [`conduct.md`](../../spec/conduct.md), how each of its rules is carried out.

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
| Kanban | Anderson | the card's columns, `blocked` as the blocker flag, the definition of done as the checklist into `in_review`, and explicit policies per column | conduct.md's The machine's practices, Columns, `PassGate` |
| Mikado Method | Ellnestam & Brolund | the route: nodes `open` or `done`, attempts on leaves that commit or revert, prerequisites drawn beneath, nodes erased, and the restart as its revert to the base | conduct.md's The machine's practices, `TakeDrive`, `Revert`, `Erase`, `Restart` |
| XP spike | Beck | the dart: an exploratory attempt on the whole goal, always reverted, its findings nodes; departs from Mikado, whose attempts are on leaves | `TakeDart`, `agents/dart.md` |
| Walking skeleton | Cockburn | the dart's first end-to-end path | `agents/dart.md` |
| "Separate your changes" | Linux kernel, `Documentation/process/submitting-patches.rst` | what a node is: one patch, one logical change with its docs, justifiable on its own merits, building at each; departs in merging a patch that isn't usable without the next | Slicing |
| Small CLs | Google's engineering practices | a change's tests in the same commit | Slicing |
| *Tidy First?* | Beck | structure and behaviour never share a commit: tidy, advance; a tidy's own merit; and placement, departing from Mikado's commit-on-top | Slicing, Placement, Node kinds |
| Rewriting history under review | git's `Documentation/SubmittingPatches` | anything changing an unlanded commit folded into it, the amend node; departs from git in rewriting until the branch lands, not until it reaches `next`, and from Mikado | Slicing, Node kinds |
| cherry-pick; rebase | git | the restart's replay of the done nodes it keeps, where Mikado redoes them; the restack onto a moved base | `Restart`, `Restack` |
| Elephant carpaccio; SPIDR | Cockburn, Kniberg; Cohn | how an advance is sliced | Slicing |
| "Obviously no bugs" | Hoare | the bar a commit meets in review | `agents/drive.md` |
| Simple, not easy | Hickey, *Simple Made Easy* | un-braided concerns, derived state | `agents/drive.md` |
| Essential vs accidental complexity | Moseley & Marks, *Out of the Tar Pit* | complexity earns its place in the commit | `agents/drive.md` |
| Make illegal states unrepresentable; YAGNI | Minsky; XP | types over checks; no unasked generality | `agents/drive.md` |
| Commit stage of the deployment pipeline | Humble & Farley, *Continuous Delivery* | how each commit passing the suite is verified | Slicing; `agents/drive.md`'s Verify |
| Chief-of-staff | the role in companies and governments | the main session towards the user: delegation by intent, completed staff work, no surprises, BLUF | General |
| Two-way and one-way doors | Bezos | which calls are the session's, and which the user's | General, Autopilot on |
| Pilot Monitoring; autopilot | aviation's Crew Resource Management | calling out deviations while the user watches; flying within intent while they don't | General, Autopilot on |
| Interruption at breakpoints; inbox | Iqbal & Bailey; Allen's GTD | arrivals wait for a thread's close | Autopilot off |
| Parking lot | facilitation | a tangent is taken or parked, the user choosing | Autopilot off |
| Ports and adapters | Cockburn's hexagonal architecture | needs named as plain verbs, bound by the project | conduct.md's header; README |
| Lifecycle hooks | git hooks | Kanban's explicit policies as hooks: a-star names the column, the project's instructions say what happens; departs in calling nothing | conduct.md's Columns; the defaults below |
| Ship/show/ask | Wilsenach, on Martin Fowler's blog | the project's, not a-star's: whether a change gets a PR | the `in_review` default |

## The columns' defaults

**Where the project's instructions say nothing of a column, or of `code_complete` (conduct.md's Columns), you follow its default here.**
A PR that a default or the project's instructions call for is raised through the need raise a PR.

- **`shaping`, `in_progress` and `code_complete`: nothing.**

- **`in_review`: the PR the goal's landing names.**
  At the go, recommend the first of these whose condition holds:
  1. no PR, where the commit carries it all, or an issue carries the knowledge and nothing in the implementation is counter-intuitive;
  2. a standalone PR, where there is no issue and something to share beyond the commit: one that carries the problem itself;
  3. a PR on the issue, where the implementation is worth sharing in its own right: one that resolves the issue, or is part of it, or the unmerged PR of a card this one supersedes, its description rewritten.

  Push the branch with `--force-with-lease`, then raise the PR.
  Where there is no PR, the handover first updates the issue's description, where the work changed what it should say.
  A blocking question on the PR holds the handover until it is settled; on autopilot it is left open on the PR, marked for the user.
  A PR that exists mirrors the branch: a draft below `in_review`, ready at it, its head and description following the branch, so a restack turns a ready PR back to draft and marking it ready again re-notifies its reviewers.

- **`landed`: branch cleanup.**
  Delete local branches and worktrees whose work has fully landed, and offer to delete remote ones; never the checkout the session runs in, nor the branch it has checked out.
