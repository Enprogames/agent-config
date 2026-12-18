# [Feature or refactor]

## Goal

- [User or caller] can [observable outcome].
- [If the change introduces an abstraction, name it and the decision it owns.]
- [Existing caller] uses [proposed operation]. [Existing service] performs [observable effect].
- [Named alternative the user excluded] is outside this plan.

Specification: [approval status and source]. Implementation outline: [approval status and source].

## Design decisions

| Status | Decision or question | Reason / approval source |
| --- | --- | --- |
| Agreed | [Component] caller contract: [overlapping calls, calling threads, cancellation, disposal]. | [Current caller that establishes each answer.] |
| Agreed | [Explicit behavior or constraint.] | [Why this choice was accepted. Who approved it, or which requirement establishes it?] |
| Proposed | [Recommended owner or behavior.] | [Why it helps; approval pending.] |
| Open | [Concrete question.] | [Which operation depends on the answer?] |

## Proposed implementation

- 🟡 **[modify]** **`project/path/file`**
  - 🟡 **[modify]** **`Class`** — [responsibility].
    - 🟡 **[modify]** **`caller(...)`** — calls `helper(value)` when [condition]. [Effect that matters.]
    - 🟢 **[new]** **`helper(value)`** (proposed name) — [decision it owns and what it returns].

## TODO and acceptance checks

- [ ] **[Implement a reviewable step.]** [Concrete starting condition] → [observable result].
- [ ] **Stage a lane.** With sufficient allowance, 90 seconds to the well and a 60-second hold → run 30 seconds, then switch off.

<!-- Replace the prompts and staging example with the feature's own facts.
     Drop unused rows and bullets. Mark agreed review checkpoints on their steps.
     Only the user edits the saved plan. Report verification results in chat. -->
