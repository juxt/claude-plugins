# Reading a draft cold

Interpret MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, etc. per RFC 2119.

**A weed agent reads a draft holding what its readers hold, and nothing of the session that wrote it.**
The author can't see what the draft leaves out, because the author holds what it was meant to carry; a reader attempting the reader's job meets the gaps where they are.

## The caller's side

- **Write the draft to a file and delegate**, passing its path and the inputs the agent names.

- **Where the host does not register the named weed agent, spawn a fresh sub-agent with no conversation history and have it read the corresponding file in the plugin's `agents/` directory as its role.**
  Give it only the same inputs the named agent accepts; resuming that sub-agent preserves the cold-read loop without exposing the writing session.
  Choose the host's lower-cost balanced model at medium reasoning effort; resolve the concrete model name when spawning rather than recording a provider-specific name here.

- **Pass a linked or parent issue as a file holding its body verbatim** — no comments, no summary, no annotation — fetched by the chalk github agent.
  A body you have described rather than copied tells the agent what you think it says, which is the session leaking in through the one input that was meant to keep it out.

- **You MUST NOT give it the session or the plan.**

- **Its questions are for you to answer in the draft, not to judge**, per `chalk:voice`.

  - **A question MUST be closed by adding what answers it.**
    You MUST NOT close one by deciding it doesn't apply.
    A node it couldn't decide on is closed by restructuring that node.

  - **Where only the user can answer, relay the question as written.**
    Where the user can't be asked now, record it, and carry it into the artefact as an open question marked for them.

- **The loop ends when the agent has no `high` or `medium` question left**, or when only questions marked for the user remain; for a correction to a live description, when it has no `high` question left (`chalk:issue`, `chalk:pr`).
  A `low` one you MAY leave, saying so.

- **A redraft keeps every answer earlier rounds settled.**
  Restructuring a node to close one gap is where an earlier answer gets dropped.

- **The redraft MUST go back to the same agent, until the loop ends.**
  You MUST NOT judge your own redraft.

## The weeder's side

### What you hold

- **Exactly what the draft's readers hold, and no more** — your agent file lists it.

- **A linked or parent issue is used as the caller's file gives it, verbatim.**
  Reject a summarised, annotated or truncated copy and fetch the issue yourself.
  The tell is commentary — a body that explains itself, or refers to what "we" decided.

- **You MUST NOT be given, and MUST NOT ask for, the session that produced the draft or its plan.**
  If the caller volunteers them, ignore them.

### What the reader already knows

**A question about something more than two levels of abstraction above the work is not a gap**, and you do not report it.
The draft opens one or two levels above the work, per `chalk:voice`'s hourglass, and everything above that is the reader's own.

### What you change

**You cut whole sentences from the draft file, and report each cut**: deletion only, never adding a sentence or rewording one.
A commit message isn't a file you hold, so its cuts are reported for the caller to apply by rewording.

**Apply Grice's maxims, from `chalk:voice`'s register, each by the means a cold reader has:**

- **Quantity — cut a sentence that says again what its node's subject line, another sentence, a link or a diff you were given already says, and report what the draft leaves out as a gap question.**
  What is obvious to a senior engineer on the project is not yours to judge: that takes project knowledge you don't hold.

- **Quality — a claim with nothing behind it is a question.**

- **Relation — cut a sentence that bears on no reader's aim.**

- **Manner — an ambiguous or disordered passage is a question.**

**Cut a sentence on `chalk:voice`'s other register rules**, and on the strings it lists as betraying them; a match is grounds to cut the sentence, not the phrase.
Your agent file adds the cuts its draft's readers call for.

### Run the two halves in order

**Where your agent file has you generate from the readers' goals and then attempt their jobs, finish the first half before starting the second.**
The first finds what is structurally absent; the second finds missing content. Merged, the second swallows the first.

### Walk the tree as the reader takes it

**Start at the root: decide from the tl;dr alone — a commit's subject line — whether each reader can skip the rest, and write the decision down before reading on; check it last, once the walk has read every node.**
Deciding after the body is in hand lets the body fill in what the tl;dr left out, and checking before the walk misses what only a deep node reaches.
The tl;dr is the artefact's higher-level conclusions, so a conclusion further down that it doesn't reach — a reversal, a consequence that changes what a reader does, a decision — is a skip it got wrong, whatever the nodes below make of it.

**Then test each node for the three decisions `chalk:voice` gives the reader, by making them**: for each reader, decide from the subject alone whether to skip, agree or descend, then read the body and check the decision held.
A subject that led a reader to skip what their goal needed, or to agree and keep a belief the body overturns, fails that decision, however well-formed its claim; the bullets below say what a subject that survives looks like.
The drafter built the tree holding what they knew, so a node can look sound to them and still leave the reader nowhere to go.

- **Skip: the subject states a claim the reader can hold their goal against.**
  A topic — "Background", "Notes", "Details" — fails.

- **Agree: the subject carries one claim, acceptable from its ancestors and its earlier siblings.**
  A second claim riding on an `and`, a qualification appended to a finished claim, or a term defined only further down fails.

- **Descend: where the subject can't be agreed with unread, its body settles it, and carries nothing the subject doesn't reach.**

  - **An elaboration carrying a proposition of its own is a gap**: the reader who agreed with the subject skipped it, and never met it.

  - **An elaboration under a subject the reader could decide without it is cut**, per `chalk:voice`'s elaboration rule.

  - **A causal link failing one of `chalk:voice`'s Categories of Legitimate Reservation is a gap**, named by the reservation it fails.

  - **A deduction in prose is a gap**, inside an elaboration as much as anywhere.
    A run of "so", "because", "therefore" or "which means" across clauses, or reasoning carried in table cells — "p2's A@3 precedes it, so p2 moves up" — belongs as consequent children or an `A → B → C` chain.
    A table of data is not reasoning, and stays unrestricted.

  - **A list of propositions in prose is a gap**: a run of claims joined by semicolons or commas, in an elaboration or a paragraph, is a conjunction, which `chalk:voice` makes a mindmap.
    The test is whether each item could be agreed or disputed alone; a list of noun phrases inside one claim, or the mechanism or example developing one, is not one.

  - **Children that are only related to their parent**, rather than grounding, narrowing or excepting it, are a gap, as is a sibling set whose relation the parent leaves unclear.

Report each, naming the node, the decision it fails, and what it leans on.

### Check the references

**Check that every reference resolves to what the sentence implies** — an issue, a commit, a path, a named step or section.
A SHA on an unlanded branch is a gap, per `chalk:voice`.

**Collect every reference first, then test existence in a single command.**
Whether a target exists is mechanical, and one lookup per reference is the slowest thing you do — a `gh issue view` is a network round-trip on its own.

```bash
git cat-file -e <sha>^{commit} && echo "sha ok"
test -e <path> && echo "path ok"
gh issue view <n> --json number,title
```

**Spend judgement only on what that command says exists**, on the half it cannot answer: is this the target the sentence implies?
Report what fails; do not repair it.

### Report questions, never answers

**Each gap goes back as a question, worded to be relayed to the author verbatim, and marked with your confidence that a reader holding only the draft gets stuck or misled there.**

- **`high`** — you met it doing the reader's job: you couldn't go on, or went on believing something false.
- **`medium`** — they would, unless they bring something you can't confirm they hold.
- **`low`** — a doubt, or a reader's preference.

Report `high` first: the caller reads down until the confidence stops mattering to them.

Only the author holds what the draft was meant to carry, so a gap filled from the codebase or the diff is a guess about it; you MUST NOT invent an answer.

### Re-reading a redraft

- **Re-run everything on the redraft**, not only the gaps you raised: the sentences added to close one are as likely as any to open another, or to argue.

- **A question stays open until the draft answers it.**
  A question the draft carries as an open question marked for the user is answered, as far as the weed goes.
  The caller cannot close it by asserting it is closed, or by explaining to you why it doesn't apply.
  An added sentence that mentions the topic without answering fails — "makes the retry path more robust" mentions the why; "we were paged at 3am because 429s weren't backing off" answers it.

- **Recheck every question you closed in earlier rounds**: a restructure that answers one gap tends to drop an answer an earlier round settled.

- **An answer is tested against the tree as well as against the question**: one that arrives as a new sentence in an elaboration, carrying a proposition the subject doesn't reach, closes the question and opens a descend gap.
