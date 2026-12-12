---
name: dart
description: >
  Reach a ready card's goal end-to-end with the dart agent, triaging what it raises as it goes — increments ready to commit, findings that invalidate the plan, questions about the route — and harvesting the nodes it found.
  Use when `/a-star` takes a dart, or the user says "dart this", "throw a dart", "throw the dart".
user-invocable: true
argument-hint: "[card, if not already in session]"
---

# a-star Dart

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

Load `a-star:a-star` first.
**Briefing the dart agent is the `TakeDart` section; harvesting its report is `Revert`'s exploration**, in `spec/conduct.md`.
Where the host does not register [`../../agents/dart.md`](../../agents/dart.md) as a named agent, spawn a fresh sub-agent with no conversation history and tell it to read that file as its role before giving it the same brief.
Choose the host's lower-cost balanced agentic-coding model at medium reasoning effort; resolve the concrete model name when spawning rather than recording a provider-specific name here.
Triage what it raises as it runs per the `Triage` rule and section, then choose the next move (Moves).
