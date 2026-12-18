# Compact implementation outlines

Begin the implementation section with an annotated tree. A plan may first
state its goal and agreed, proposed, or open decisions.

Use this format in chat and in implementation plans. It does not require
creating a planning document or activating the plan-and-implement skill.

## Structure

Arrange entries by containment:

- Project-relative file path (group by project when several are involved)
  - Class, when applicable
    - Function or method

Place module-level functions directly beneath their file. Include relevant
state beside the component that owns it.

In proposed or mixed outlines, label changed entries [new], [modify], or
[remove], and unchanged dependencies [context]. When every entry describes
existing code, label the explanation "Existing implementation explanation
— [area]" and omit per-item status labels and emojis. Keep the annotated
hierarchy and behavioral details.
Use actual names for existing code and clearly identify proposed new names.

In a formal implementation outline, include all planned changes, including
tests, documentation, and build wiring. In an explanation of existing code,
include only the parts relevant to the question.

## Styling

Render the hierarchy as nested Markdown lists outside fenced code blocks.
Use bold inline-code names for files, classes, and functions. Keep explanations
in normal text, with bold annotation labels such as Calls, Success, and Failure.

In a proposed or mixed outline, mark each file, class, and function entry,
including children: 🟢 **[new]**, 🟡 **[modify]**, 🔴 **[remove]**, or ⚪ **[context]**.
Keep the text label beside the color.
Use standard Markdown rather than renderer-specific HTML/CSS or ANSI colors.

## Annotations

Give each entry a short, concrete purpose or description of its change.
Add relevant details beside the entry:

- Inputs and results.
- Which functions call it and which functions it calls.
- State ownership and changes, including object lifetime when relevant.
- Important ordering, side effects, and failure behavior.

Explain shared responsibilities once, beside their owner. Use short phrases
and omit empty or irrelevant fields. Keep meaningful names consistent
throughout the explanation.

Use three questions when proposing an abstraction:

- **Parnas:** Which changeable design decision should this component own?
  Which callers would otherwise repeat it?
- **Ousterhout:** What must callers supply, know, or do to use it correctly?
  Which calculations, state changes, or side effects that current callers face
  can the component handle internally?
- **Current use:** Which callers use it today, from which threads, and with
  what cancellation and lifetime? Which supported behavior does no current
  caller need?

Write the answers into the goal or tree where they explain a choice. Give
each symbol one short phrase. Expand only when leaving out a detail would
let a reviewer infer the wrong owner, call, result, or failure behavior.
For a new abstraction, put the operation a caller will use under its class.
At the caller, show that call with the arguments that change its behavior.
Mark an unsettled method name as proposed. Use the project's actual call syntax.

| Too vague | Concrete | Why |
| --- | --- | --- |
| Coordinate saving. | A new `DraftSaver` decides when the editor may clear its draft. | Identifies the new owner and its decision. |
| The editor processes the result. | `DocumentEditor.save()` calls `draftSaver.confirmSaved(revision)` after the server accepts the write. | Names the proposed call and the condition that permits it. |

Prefer concrete descriptions such as "preserves the draft and displays
SaveError" over broad phrases such as "handles failures."

## Examples

### Proposed change

Illustrative example:

- **`src/DocumentEditor.ts`** · 🟡 **[modify]**

  - **`DocumentEditor`** · 🟡 **[modify]** — owns `draft` and `saveStatus` for this editor's lifetime.

    - **`save()`** · 🟢 **[new]** — submit a snapshot of the current draft.

      - **Calls:** `await saveDocument(snapshot)`.
      - **Success:** `saveStatus = saved`.
      - **Failure:** keep draft; `saveStatus = error`; display `SaveError`.

- **`src/DocumentApi.ts`** · ⚪ **[context]**

  - **`saveDocument(snapshot) → saved revision`** — sends one request; rejects with `SaveError`; no automatic retries.

### Existing implementation explanation — document saving

Illustrative example.

- **`src/DocumentEditor.ts`** — editor state and save action.

  - **`DocumentEditor`** — owns `draft` and `saveStatus` for the editor's lifetime.

    - **`save()`** — captures the current draft and awaits `saveDocument(snapshot)`.

      - **Success:** sets `saveStatus = saved`.
      - **Failure:** preserves the draft, sets `saveStatus = error`, and displays `SaveError`.

- **`src/DocumentApi.ts`** — persistence request.

  - **`saveDocument(snapshot) → saved revision`** — sends one request; rejects with `SaveError`; does not retry automatically.

## Execution details

The tree shows containment, not execution order.

Make waiting, deferred work, callbacks, and consequential state changes
explicit whenever they affect understanding. A label such as "process"
or "make room" does not explain those effects.

In a plan, put observable normal and relevant failure outcomes beside their
TODOs. Add a short execution trace after the tree only when the entries and
checks leave an important interaction unclear. In other explanations, use a
walkthrough, diagram, or worked example when the annotations need one.

For a walkthrough, name the scenario and include the revision when it matters.
Start at the entry point and follow calls in execution order. Use an indented
`text` block when it makes the path easier to read. Put important effects
beside each step, explain why a relevant step is skipped, and end with what
the caller or user observes. Label proposed paths explicitly.

Example from SSR's C++/CLI `SizeSelection/Form1.h` at `537bf6154acf`. One
active cassette has exposure left, analysis succeeds, and current checking is on.

```text
Form1::TaskImageActivePlates(true)
  ImageScheduledCassette(i, analyze)
    beforePause = GetState(timedSlot)  save the operation that imaging will interrupt
    PauseAsync(timedSlot, ...)         wait for this cassette to stop
    RequestDeckRefresh()               ask the UI thread to refresh the deck display
    CaptureAndAnalyzeCassette(...)
      CaptureCassetteImages(...)       capture blue, then red
      AnalyzeCassetteImages(...)       pass both images to BandsTracker::AnalyzePlate(...)
    if imagingCompleted && !userWantsToPause
      RestartInterruptedCassette(cassetteIndex, beforePause)
        resume still-running channels at their prior duty for the exposure left
      RequestDeckRefresh()             ask the UI thread to refresh the deck display again
  PauseSystem() → UnPauseSystem()      after imaging all active cassettes, recalculate their operations
    PrepareAlignmentRequests(...)      CheckCassetteCurrents(...) measures current when enabled
    ApplyElectrophoresisRequests(...)  start the recalculated operations
```

The cassette can resume its interrupted operation before the current check.
Both display refreshes are queued, so imaging does not wait for a repaint.

Start with the hierarchy, then expand the difficult parts. Do not repeat
the same information in several formats.
