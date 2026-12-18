# Writing style

Apply this to anything written for other people to read: PR descriptions, tasks,
commit messages, documentation, and chat replies.

- Use plain words such as "is", "creates", and "removes". Avoid idioms and
  jargon such as "cut a release" or "lives in".
- Use the name the reader will see in the code, UI, or documentation. Use that
  name consistently. If two names refer to the same thing and both matter,
  explain the connection once.
- When a term could mean several things, say who does what, which value or
  event changes the outcome, or which decision needs approval. For example,
  replace "verify the boundary cases" with "check that the validator accepts
  names with 19 or 20 characters and rejects a name with 21."
- When a change is a short line of code, a setting, or a command, quote it
  instead of describing it.
- Leave out what gives the reader nothing: facts visible in the diff, things
  that did not change, and words such as "new" or "now" when the context
  already says so.
- Do not pad. A one-sentence paragraph or bullet is fine.
- Report verification, such as tests run and what remains unchecked, in chat
  after making changes. Keep it out of PR descriptions, tasks, commit messages,
  and documents unless the user or repository asks for it.

## Revising maintained documents

Write for a reader who has never seen an earlier version.

- State the current requirements, decisions, behavior, rationale and limitations directly.
- Rewrite affected passages in place. Remove obsolete explanations and references to abandoned approaches.
- Keep proposals and implementation plans prospective, even when implementation has already started or finished.
- Avoid editorial history such as “this document has been updated,” “following review,” “the revised approach,” and “previously proposed.”
- Keep implementation progress, revision summaries and completed verification results in the records intended for them.
- Preserve required metadata, decision rationale, compatibility information and explicitly requested comparisons or historical records.

Before finishing, read the document independently of the diff. Remove any sentence whose only purpose is to explain how the document changed.

| Avoid | Prefer |
| --- | --- |
| Following review, the implementation now reuses the legacy handler. | The implementation reuses the legacy handler. |
| Revision 5 moves error handling to ticket #3637. | Error handling is covered by ticket #3637. |
| The previous proposal introduced a directory-tracking variable, which has been removed. | Omit this sentence entirely. |
| This report has been updated to reflect the latest acceptance criteria. | Omit this sentence entirely. |
| Testing was subsequently expanded to include Analytics runs. | Test coverage includes Analytics runs. |

## Example

Before:

> **No console window on Windows.** Release builds use the Windows GUI
> subsystem, so launching `yarne.exe` no longer opens a console beside the
> emulator. Debug builds keep the console.

After:

> Added `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` to
> `main.rs` so Windows release builds do not open a console window.

The bold label is not the problem; it suits longer bullets. The fix is quoting
the actual line and dropping the sentence the reader did not need.
