---
name: walk-code
description: Simplify proposed code changes before presenting the exact diff for approval. Explain existing code or review an existing diff on request.
---

# Walk through code

Follow the shared preview and approval rules. You may apply, revise and
verify the proposal in its isolated temporary worktree without further
approval.

For a request to explain existing code, focus on how it behaves. Suggest
simplifications to that code only when the user asks for them.

1. For existing code, identify the behavior the user wants to understand and its entry point.
   For a change, establish the requested comparison and story goal from available context.
   Identify acceptance criteria and exclusions, and distinguish a disposable PoC
   from a change intended to merge. Keep committed, staged, and unstaged changes
   distinct where relevant; ask about missing context only when it affects the advice.
2. Inspect the relevant code. Follow the shared instructions' `references/implementation-outlines.md`
   for the annotated hierarchy and execution trace. Include important failure behavior.
   When several calls interact, show a compact trace of the actual calls in execution order
   before expanding the details. Under the call that performs an inline calculation or
   decision, explain in plain language which values it uses and what the result changes.
   Trace helpers far enough to show hardware operations or state changes that affect the next step.
   When the same helper is called with different arguments, check whether those arguments change which operations it performs.
   For a change, inspect the diff and surrounding code, show where behavior differs,
   and explain what each changed component contributes.
3. **Simplify your candidate before presenting it.** Keep each addition only
   when you can explain what the task requires it to do. For a fallback,
   identify the supported caller and failure that reaches it. For an
   abstraction, name the decision or complexity it takes away from its
   callers. For each test, identify the distinct behavior a regression
   would break. Cut additions you cannot justify, then check that the
   simplified candidate still meets the requirements through the real callers.
   Present optional additions separately only when their benefit warrants
   the user's attention. Include them only with explicit approval.

   **Present the verified proposal in chat.** Start with a compact map of
   affected files and symbols. State what the checks demonstrated and what
   remains unverified. Give each logical group a heading, a short explanation
   of the change and the complexity it retains, and one fenced `diff` block.

   Show the complete, exact unified diff, including tests, documentation,
   configuration, additions, deletions and renames. Split lengthy walkthroughs
   into logical sections or numbered chat installments. Preserve patch headers,
   all hunks and surrounding context across installments. Export a report or
   patch only on request.

   Include at least five unchanged lines before and after each change where
   available (`git diff -U5`). Prefer the entire enclosing function when short.
   For longer functions, expand context as needed to show relevant conditions,
   loops, initialization and subsequent use of changed values. Use `git diff -W`
   or increase unified diff context as appropriate. For brevity, shorten the
   explanation. Reduce source context only on explicit request.

   Pause after each coherent change unless the user requests the whole
   walkthrough. "Continue" advances the walkthrough. Wait for explicit approval
   of the exact patch before changing the user's working tree.

   **For existing code, show the source you are explaining.** For each portion of the walk, name the file
   and function, then paste the smallest complete source block that demonstrates the
   behavior into a language-tagged fenced code block in the chat. Copy the lines
   verbatim from the revision being discussed. Preserve the full condition, its body,
   and any `else` branch that affects the outcome. Keep every line within the excerpt.
   Show a whole function when its behavior depends on the whole body.

   When the behavior depends on code in another location, show that code in a separate
   labeled block. For example, if one block computes a value and a later block tests
   it, show both as you reach them. Use file links alongside the excerpts so the reader
   can open the surrounding source.

   After each block, explain how the relevant inputs lead to the observed result.
   Pause for questions after one coherent behavior unless the user asks for the whole
   walk at once. If the user asks for brevity, shorten the explanation or cover fewer
   behaviors per turn. Keep each source block complete.

When asked to review an existing diff for simplifications:

4. For each useful cut, identify its location, what it enables, the specific removal
   or simpler alternative, dependencies, and consequences. Separate necessary fixes,
   optional simplifications, and independent follow-ups.
5. Keep behavior, tests, and supporting changes needed for the story. Defer unrelated
   cleanup and longstanding bugs, but explain when the story exposes or depends on
   fixing an existing bug. Name any consequences of PoC shortcuts for a mergeable PR;
   get agreement before changing accepted requirements.
6. Reduce unnecessary scope and complexity rather than chasing line count.
   Do not invent cuts; say when no useful cuts remain.

## Walkthrough examples

From `ExtractSample(...)` in SSR's `SizeSelection/Form1.h` at `537bf6154acf`.

**Current correction.** The shorthand `previousCurrent / measuredCurrent` leaves the reader to guess what changes.
The trace names the call that supplies the reading and shows how its caller uses it.

```text
ExtractSample(...)
  MeasureCurrentsAndLeaveOff(channelsToOperateOn, interrupted)  returns a reading for each lane
  If lane A's current falls from 1.0 to 0.8 mA, its 40 s of remaining band time becomes 50 s (40 × 1.0/0.8).
```

**Reference lane.** The shorthand “choose longest remaining band time” omits what is selected and why.
Showing the decision under `ExtractSample(...)` explains the duty requested for both lanes.

```text
ExtractSample(...)
  A needs 50 s of band exposure and B needs 45 s. A becomes the reference at 100% duty.
  B requests 90% duty (45/50) so both lanes can run for the same interval.
```

**Overtime restart.** The summary “both calls restart the group” hides an extra hardware measurement.
Showing the arguments explains why only the overtime call measures current inside this helper.

```text
Periodic update after measuring current
  ApplyICFExtractionPlan(..., interrupted->BeforePause, ...)  skip the extra measurement
Overtime restart after a global pause
  ApplyICFExtractionPlan(..., nullptr, 0)
    If current checking is enabled and the planned duration is positive:
      MeasureCassetteCurrent(slot, mask, false)  measure with the cassette already paused
      ValidateCassetteCurrents(...)              check the readings against the requested electrodes
      AlignmentPlanner::Calculate(...)           recompute duration using confirmed exposure after the pulse
```
