---
name: walk-code
description: Walk through existing code or a software change interactively. For changes, propose justified simplifications. Use only on explicit request or agreement.
---

# Walk through code

Use only when explicitly requested or agreed. Explain and recommend; apply changes
only when the user requests them.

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
3. Walk through coherent portions, pausing for questions before continuing unless
   the user requests the complete walkthrough at once.

For change walks only, assess scope and complexity.

4. For each useful cut, identify its location, what it enables, the specific removal
   or simpler alternative, dependencies, and consequences. Separate necessary fixes,
   optional simplifications, and independent follow-ups.
5. Keep behavior, tests, and supporting changes needed for the story. Defer unrelated
   cleanup and longstanding bugs, but explain when the story exposes or depends on
   fixing an existing bug. Name any consequences of PoC shortcuts for a mergeable PR;
   get agreement before changing accepted requirements.
6. Reduce unnecessary scope and complexity rather than chasing line count.
   Do not invent cuts; say when no useful cuts remain.
