---
name: autopilot
description: >
  Turn this session's autopilot on or off.
  On, the user isn't watching: the session flies within their intent, decides the two-way doors and records them, and halts at the edge — a one-way door, a show-stopper, a move from the goal — rather than waiting on an answer.
  Off, the user is watching and steers as it goes.
  Autopilot starts off, unless the session runs headless or scheduled.
  Use when the user says "/a-star:autopilot on" or "off", "autopilot on", "I'm going AFK", "carry on without me", "I'm back", or hands a ready card to a session they won't watch.
user-invocable: true
argument-hint: "on | off"
---

# a-star Autopilot

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

Load `a-star:a-star` first.
Turning it on or off is the `SetAutopilot` rule; what each setting means is the `TakeChosen` rule's guidance, and for the user's decisions the `TriageForUser` rule's; on autopilot, the `Go`, `ParkDraft` and `Finish` rules' guidance too, in `spec/chief-of-staff.allium`.
