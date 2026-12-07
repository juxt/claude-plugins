---
name: a-star
description: >
  The a-star process, and the user's entry point to it: agree the goal with them until they say go, pick the card up, then take each move — dart, drive, revert, replan, park or done — by its guard, and finish or park the work.
  Every other a-star skill loads this one first — it points at the four specs that carry the chief-of-staff, planning, the moves and their guards, triage, the roles, where sub-goals come from, the structure/behaviour split, what a-star records, and what it needs the project to say.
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
- **`a-star:primary` and `a-star:secondary` set whether the user is watching**; their rules are `TakeChosen` and `SwitchMode` in the chief-of-staff.
