---
name: plan-and-implement
description: Run the user's design-and-implementation workflow only when they explicitly request plan-and-implement or agree to use it. Agree on a feature's specification, decisions, and implementation outline, then implement approved steps with review checkpoints.
---

# Plan and implement

Help the user create code they understand and can maintain. Significant behavior and structure must follow agreed decisions; completing the task quickly does not justify making those decisions silently.

## Explicit activation only

Use this workflow only when the user explicitly requests it or agrees to a recommendation to use it. You may recommend it, but wait for agreement before starting the workflow. Ordinary implementation requests and preferences for understandable code are not invocation.

Creating, editing, or reviewing this skill does not invoke it. Treat its contents as material being authored or reviewed in those tasks; do not apply its process to the authoring task unless the user separately requests that.

Once explicitly chosen for a feature, continue the workflow through its approved steps and review checkpoints without requiring the user to invoke it again on every message. Stop using it when the user ends or replaces that workflow.

## One combined document

Only the user creates or edits the saved implementation plan, including its decisions and checkboxes. Draft the initial plan in chat using [the plan template](assets/IMPLEMENTATION_PLAN.md). For an update, read the current plan and give the user only the affected wording and where it belongs, even when asked to save or update the file.

Use four default sections: Goal, Design decisions, Proposed implementation, and TODO and acceptance checks. On revision, retain the reader-approved format and unaffected decisions.

For a brief plan, cut repetition first. Keep details that change who owns a decision, what a caller does, or how success or failure is checked. Use a concrete example when two plausible readings would lead to different behavior. Follow any length limit the user gives.

Every instruction document, including this skill and the combined plan, must be at most 300 lines, counting blank lines, headings, and frontmatter. Condense wording and duplication without silently discarding accepted requirements or decisions. If essential content cannot fit, pause and propose a simpler document or narrower scope. Do not split the combined plan to bypass the limit.

## 1. Confirm the goal and investigate

Write the goal as short scope bullets. Lead with the observable outcome for the user or caller. Name each important new abstraction, the decision it owns, and the existing callers that will use it. Name an existing component whose job matters. Give an explicitly excluded abstraction its own scope bullet. When revising a plan, carry accepted goal bullets forward verbatim unless the user changes their wording or scope. Edit only the affected bullets.

Inspect the relevant existing code and project instructions before proposing a design. Explain the current behavior, conventions, dependencies, and ownership that matter. Distinguish observed facts from assumptions and unresolved questions. Investigation is read-only unless an experiment is separately authorized.

## 2. Agree on behavior and design decisions

Apply the shared advice-and-decisions agreement while comparing approaches. Establish the required normal and failure behavior, supported environments, and relevant compatibility, timing, retry, recovery, or cancellation rules. Explain meaningful alternatives; do not invent policies for hypothetical circumstances.

For a stateful or asynchronous component, add a decision row for its caller contract: whether calls can overlap, which threads call it, whether callers cancel, and when it is disposed. Trace each answer to a current caller. Support a case that no current caller produces only through an Agreed row that states the extra complexity.

Keep each consequential choice, its rationale or accepted tradeoff, its status, and its approval source together in one decision row. Use **Agreed** for an explicit user choice or approved requirement, **Proposed** for a recommendation, **Open** for an unresolved choice, and **Superseded** for a replaced agreement. Refer to the row from a dependent step when needed. Implement only approved work.

## 3. Agree on the implementation outline

Read the implementation-outline guide referenced by the shared instructions. Use its Parnas, Ousterhout, and current-use questions when assigning responsibilities. Name the file, owner, actual calls, and behavior-changing arguments. Mark proposed names. Put a concrete detail beside its owner when omitting it could lead to a different implementation.

For each behavior the change introduces or must preserve, write a one-line acceptance check: concrete starting condition → expected result. Put each check beside its related TODO and state it once.

Start a separate checkbox for each independently testable behavior. A step covering several cases may instead have one indented bullet per check. Before returning a revision, split any checkbox paragraph that combines several cases and verify that each tree entry still has its status cue. For a blocked step, point to the open decision row.

Agree on small implementation steps and review checkpoints. Obtain approval of the outline before coding. Existing explicit approval covers the decisions and steps it actually describes; a broad request to finish a feature does not approve unspecified design choices.

## 4. Implement the approved step

Read the current approved decisions and outline. Implement the current step within its listed files, functions, behavior, and responsibilities. New helper functions and classes need outline entries unless the user explicitly delegated their introduction.

Routine local details, such as loop syntax and temporary variables, may be resolved within approved responsibilities. They must not introduce new behavior, ownership, dependencies, public interfaces, or structural changes.

At an agreed checkpoint, explain how the diff follows the plan, report verification actually performed, and wait for the agreed review before continuing. Do not request repeated approval for routine actions within an already approved step.

## When the design or outline needs revision

Apply the shared agreement's reconsideration and pause boundaries. Continue unaffected approved work; do not apply the proposed revision until the user chooses it. Diagnose failing tests before assuming the design must change; fix within the approved scope when possible.

Explain the discovery with evidence, affected decision and impact (including whether work is blocked), recommended revision and tradeoffs, and exact approval needed. Present each point once, using the clearest format. Add a walkthrough only when needed to explain execution.

Flag the gap when you discover it and propose exact wording in chat. Investigation and drafting do not authorize implementation of the revision, and silence is not approval.

After the user selects a revision, give the user the agreed decision row and any affected outline text in chat. Identify any superseded row. Explicit approval in chat settles that choice even before the user updates the file.

## Verify and report progress

Use checks appropriate to the approved change. Preserve necessary safeguards. Inspect the diff for confusing control flow, unnecessary layers, speculative behavior, and changes outside the outline. Speculative behavior includes handling overlapping calls, cancellation, or lifetimes outside the agreed caller contract.

Walk through the implemented behavior using the agreed examples. Ensure the user can trace the change to its decisions and understand who owns each responsibility. Passing tests alone does not establish that the design is understandable.

Report completed TODOs, actual verification, and limitations in chat with wording the user can add beside the step. Add a revision or deferred item only when one exists. Give a deferred item the observed problem or future requirement that would justify it.
