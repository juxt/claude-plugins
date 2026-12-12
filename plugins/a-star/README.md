# A⭐ (a-star)

Agentic coding harness for complex domains: a cheap agent finds the route to the goal end-to-end, then each change lands small and simple enough for a human to review and put down.

If you're not familiar with the A\* path-finding algorithm, imagine driving a car through a high-walled maze, trying to find the shortest path to the exit.
(If you are familiar with it, please allow me some artistic license in the following description!)

You can fire a dart at the exit, over the walls, and know how far away it is.
Once you've fired the dart, though, you have to obey the walls when you drive.
So you drive a little, fire another dart, and repeat.
Hopefully you're closer! If not, you adapt your path — you might even backtrack — but you make another small decision, then measure again.

![A car partway through a walled maze: its track so far, a dead end it backed out of, and darts fired over the walls to the exit — faint ones from where it was, a bold one from where it is now](maze.svg)

**A⭐ is that process applied to agentic coding.**

1. **Dart** to an end-to-end as quickly as possible.
   A cheap sub-agent reaches the goal ignoring the project's usual rules, the way the dart ignores the walls; its code never lands.
   A dart is a throwaway Reference Implementation, in PEP's sense, that informs the spec before the drives build it.
2. **Drive**: use what the dart found to commit atomic, comprehensible, correct, compliant changes.
   A drive obeys the walls — the project's coding standards, tests and review — and each change it commits is a real step along the route.
3. **Go to 1** from wherever the work has got to.
   The distance a dart still has to cover — its diff against the base — shrinks as the work converges, and the card is done when nothing is left between the base and the goal.

A **card** is the unit of work: an issue in the project's tracker, or whatever the project calls one.
Changes are split per Kent Beck's *Tidy First?* — a **tidy** changes structure, an **advance** changes behaviour, and the two never share a commit.
A **drive** makes either one, in commits that are each one patch, in the Linux kernel's sense — one logical change carrying its own tests and docs — so a reviewer reading the branch commit by commit can agree with each before moving to the next.

## Why

A⭐ aims to solve the following problems, and optimises for sustainability — what the human has to hold in their head, and how many decisions they make per hour — not throughput.

- **The human's context is now the scarce resource.**
  It is the constraint, in the sense of Goldratt's Theory of Constraints, and A⭐ is built around it: everything else is subordinated to what the human can review and decide.
  Writing the code was never the hard part; most of an engineer's work is now the thinking — the analysis, the judgement — and working alongside AI makes that thinking more taxing, not less, especially in naturally complex domains.

  - **Agentic coding has made reviewing exhausting.**
    An agent hands you in minutes a change that would have taken a person days.

    On a project where the domain itself is complex, you can't just wave it through: before you can have confidence that it's correct and maintainable, you have to build the mental model in your head — every concern it touches, and how each one meets the rest of the system.

    You can't do much about the essential complexity — that's the domain's, and it's why you're needed.
    A⭐ goes after the incidental complexity piled on top of it: concerns braided together, structure and behaviour in one diff, workarounds an agent left behind — so each change is small and simple enough to confirm, then put down.

  - **Each increment is optimised for simplicity: "obviously no bugs", rather than "no obvious bugs".**
    [Hoare's distinction](https://en.wikiquote.org/wiki/C._A._R._Hoare) — a design so simple there are obviously no deficiencies, against one so complicated there are no obvious deficiencies.
    Confirming the first is a check the human finishes; the second they carry on holding, since they can't know when they've looked hard enough.

    - **Simple, not easy** — Rich Hickey's distinction, from [*Simple Made Easy*](https://www.infoq.com/presentations/Simple-Made-Easy/).
      Simple is un-braided: one concern per piece, so a reviewer can confirm each on its own.
      Easy is near to hand, and the near-to-hand change usually braids a new concern into an existing one, leaving the reviewer to hold both at once.

    - **Tidy First makes each increment independently reasonable.**
      A human can understand a smaller part of the change in isolation, then page it out of their working memory to focus on the next.
      A tidy is reviewed by asking only *could this change anything?*; an advance, made on a structure already tidied for it, is small enough to hold whole.

- **The route should come from evidence, not from reading.**
  Many agent harnesses plan the whole change from the code as it reads, then execute the plan; decades of agile practice say the route is found by building — XP's spike, the Mikado Method's naive attempt — in small steps, with feedback from each.

- **Darting is now cheap.**
  A dart agent on a cheaper model reaches an end-to-end in minutes, for a fraction of what the main session costs, so throwing a dart away and throwing another is affordable in a way it never was when a person wrote it.

## What A⭐ does, and what it doesn't

**A⭐ owns the whole process, and `/a-star <card>` is the way in.**
It is stated as a state machine in [`spec/machine.allium`](spec/machine.allium) — the card as a Kanban card (Anderson) moving through `shaping`, `in_progress`, `in_review` and `landed`, over a Mikado graph of nodes and the attempts on them — and how each rule is carried out in [`spec/conduct.md`](spec/conduct.md).

- **It does:**
  - agree the goal with you — what the card is for, and how you'll know it's done, reasoned as a KAOS goal model (van Lamsweerde) — until you say go;
  - pick the card up: update the tracker, create or check out the branch;
  - dart to the goal with a cheap sub-agent, and turn what the dart found into the graph's nodes;
  - drive each node to a commit through a drive sub-agent, as one tidy, advance or amend — a drive that turns up a prerequisite reverts, Mikado-style, and is tried again after it;
  - triage what darts and drives turn up, and take each move — dart, drive, restack, a definition-of-done gate or park — without asking you, the route being its own — a change to the goal comes back to you;
  - hand the work over once it passes your definition of done, and leave the landing to you;
  - park the work so a later session resumes from the issue;
  - adjust all of this to whether you're watching: `/a-star:autopilot on` or `off`.

- **Towards you, it is your chief-of-staff**: it runs the agents and guards your attention, so it goes only on the decisions that are yours.
  It decides the two-way doors within your goal and records them, and brings you the one-way doors as completed staff work — the options weighed and a recommendation.
  While you watch, it is your Pilot Monitoring: it calls out a deviation, speaks up where it disagrees, and asks whether to take a tangent or park it.
  Whenever you arrive, something is ready for you: work reviewed and handed over, the decisions it took, and its asks drafted.

- **It doesn't, and leaves to your project's conventions:**
  - coding standards, and the definition of done;
  - ship/show/ask, and code review;
  - how a commit message, PR description or issue is written, and what the tracker wants.

- **Your project's instructions say what happens as the card enters each column**, as lifecycle hooks do: entering one makes your instructions for it the ones the session follows, else A⭐'s default for it, in the [`a-star` skill](skills/a-star/SKILL.md).
  - `code_complete`, `in_progress` with every node done and no attempt running: by default, nothing happens.
  - `in_review`: the branch has passed the review-unit pass, the code review and your definition of done, and is handed over to you. By default, a PR or none, by where the knowledge lives.
  - `landed`: you have landed it, which ends the session. By default, branch cleanup.

  Landing is always yours, autopilot included: A⭐ never moves your base branch.
  How the card lands is part of the goal you agree at the go, so changing it is a goal change.
  A PR your instructions or the default raise goes through whatever claims "raise a PR", `chalk:pr` with chalk installed.
- **What to verify is your project's convention**; where it says nothing, each commit runs Continuous Delivery's commit stage — its own tests and those of the code it touched.
  Below `in_review`, A⭐ puts the branch on the remote only to park and, where you verify with CI, for CI; once it is there, every rewrite is force-pushed with lease, and a PR that exists follows the branch.
  Your definition of done, your full test suite where you name none, gates what reaches you for review, each commit and the handover, not a drive's own verification.
- **Where each commit goes is A⭐'s rule, not your project's.**
  A tidy your base branch is simpler with on its own goes at the bottom of the feature branch, marked separably landable; the handover names it, and you land those bottom-up when it suits you.

## Usage

- `/a-star [issue]` — plan the work with you, then pick it up and carry it through; also "pick up #N", "start on #N", "let's plan this"
- `/a-star:autopilot on|off` — say whether you're watching ("I'm going AFK", "I'm back"); autopilot starts off, unless the session runs headless or scheduled
  On autopilot the session flies within your goal: it decides what it can, records every decision for review, and parks what it can't; the go and the landing stay yours
- `/a-star:dart` — reach the goal end-to-end, and break the card into nodes
- `/a-star:drive <node>` — commit one node to the project's standards: a tidy, an advance, or an amend of an earlier commit, reverting for a prerequisite if need be

**You own the goal; A⭐ owns the route.**
The goal is a story card in Ron Jeffries' three Cs — the card, the conversation that agrees it, the confirmation of how you'll know it's done — and only you change it.
The route is a Mikado graph (Ellnestam & Brolund): the prerequisites darts find beneath the goal, redrawn as the work teaches, never signed off.

- **Your touchpoints are the go, each commit as a review unit, a change to the goal, the handover, the landing, and questions only you can answer.**
- **The plan is `.astar/plan.md`**: the agreed goal and the graph as it stands, with what's in hand marked on it.
- **The journal is wherever the binding for "record in the session's journal" keeps it**: what happened, and why.

## Making the most of it

- **Agree the goal properly before you say go.**
  The session decides within your intent, so the more of it the card and the planning conversation carry — what done looks like, what's out of scope — the more it can decide without you.
- **Write your design criteria down where the session reads them**: your project's or your own agent instructions.
- **Turn autopilot on when you step away** (`/a-star:autopilot on`, or "I'm going AFK"), and come back to something ready: a reviewed branch, the decisions it took for you to check, and its asks drafted with a recommendation.
  `/chalk:sitrep` gives you the bigger picture when you return.
- **Answer by ID.**
  Each ask carries one, so you can answer `Q3` and leave the rest; an ask you leave unanswered isn't repeated, and the session raises fewer new ones until it settles.
- **Review commit by commit, or the branch whole**: each commit is a review unit, and its message carries the argument its correctness rests on.

## Setup

Claude Code:
```
/plugin install a-star@juxt-plugins
```

Codex:
```
codex plugin marketplace add juxt/claude-plugins
codex plugin add a-star@juxt-plugins
```

## What A⭐ needs from its surroundings

**A⭐ follows ports and adapters (Cockburn's hexagonal architecture): the specs name each need as a plain verb, and your project binds each verb to whatever provides it.**
The needs: read the issue and its neighbourhood, search existing cards, update the tracker, file an issue, update the issue's description, comment on the issue, put a dependency onto another card, record in the session's journal, write the commit message (rewording included), weed the comments, raise a PR, write the work up on its issue, report where the session has got to, and write the goal as a goal tree.

Chalk claims all of these. With both installed, bind them in your agent instructions (`CLAUDE.md` or `AGENTS.md`):

```markdown
- Work goes through a-star, from planning to the handover.
- chalk writes everything that reaches GitHub, and the session's journal.
- Each need a-star names as a plain verb goes to the chalk skill or agent that claims it.
```
