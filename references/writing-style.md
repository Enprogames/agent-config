# Writing style

Apply this to anything written for other people to read: PR descriptions, tasks,
commit messages, documentation, and chat replies.

- Use plain words such as "is", "creates", and "removes". Avoid idioms and
  jargon such as "cut a release" or "lives in".
- Use the name the reader will see in the code, UI, or documentation. Use that
  name consistently. If two names refer to the same thing and both matter,
  explain the connection once.
- Avoid "boundary" and "boundaries" in your own prose. Use them only when
  quoting source text, giving an exact name the reader needs (such as `ErrorBoundary`),
  or discussing the term itself at the user's request.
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
