---
name: review-code
description: Review a software change for concrete bugs, unmet requirements, and unnecessary complexity. Use when the user requests a code review or shared instructions require an independent review.
---

# Review code

Read the requested diff and the surrounding code needed to understand it. Establish the intended behavior from the task, project instructions, and implementation plan when available.

For delegated reviews, supply the task and acceptance criteria, approved decisions, repository path, exact baseline and scoped diff, and relevant verification results. Start a fresh reviewer without the author's conversation history. The reviewer must read the applicable shared and project instructions and coding guides. It must not edit or delegate another review.

Prioritize concrete correctness problems, regressions, necessary security and data-integrity issues, and unmet requirements. Explain how each issue occurs and point to the relevant code. Verify an assumption when practical before treating it as a finding.

Before reporting a race, reentrancy, cancellation, or lifetime defect, show the sequence of real callers, threads, or events that produces it. If only a hypothetical caller could produce it, report it as a contract question. Recommend documenting the precondition, not adding code to tolerate it.

Check added guards, early returns, fallbacks, and wrappers for changed contracts. Verify test expectations against the requirement, not merely the new implementation.

When callers can cancel, do not infer that an action had no effect because its caller was cancelled. Preserve confirmed state unless another event invalidates it. Evaluate whether the caller should receive success, failure, or cancellation separately against the agreed contract.

Report unresolved contract or policy choices for the user's decision. A reproduced scenario or new test alone does not establish the required behavior.

Also identify complexity that makes the change materially harder to understand: unnecessary indirection, unclear names, speculative abstractions, redundant branches, or unrelated changes. This includes speculative robustness: handling for overlapping calls, cancellation, retries, or lifetimes that no current caller produces. Weigh each mechanism's state, branches, and tests against the scenarios it actually handles. Explain the specific simpler alternative and its tradeoff. Do not impose a different architecture merely because you prefer it.

Review the change as a maintainer unfamiliar with this chat. Check whether its purpose, owning component, important state transitions, and failure paths are clear. Keep behavior changes distinguishable from behavior-preserving refactoring, and include enough caller context to show new interfaces in use.

Keep optional improvements separate from defects. Describe the future requirement or observed problem that would justify an optional improvement. Do not create implementation work from hypothetical edge cases or treat every review suggestion as mandatory.

Return findings with a location, relevant requirement or concrete comprehension problem, impact, and smallest justified correction. The author must verify findings and proposed fixes against the code, requirements, and approved decisions, make only authorized fixes, and obtain a focused recheck of affected code after fixes. Reuse a completed review when its code, requirements, and relevant evidence are unchanged.

Report no findings when the evidence supports that result. State any important review limitation. When reviewing a change you wrote in the same session, state that as a limitation and follow the shared independent-review rule for substantial changes. A review request alone does not authorize rewriting the code.
