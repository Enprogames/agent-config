# Editing files without disturbing the user's work

These examples support the shared file-editing rules in INSTRUCTIONS.md.

## Example 1: Editing a partially staged file

**Before:** The user staged version A, then made additional unstaged edits.

**Request:** Change one validation message.

**Expected:** Edit the current file on disk, retaining the user's other edits.
Leave version A staged. `git diff` shows the user's existing unstaged edits
and the agent's new changes relative to A.

Do not rebuild the file from HEAD or the staged version, rewrite the staging
area directly, or stage changes to make the diff easier to read.

**Check:** Compare `git diff --cached --binary --no-ext-diff` before and after
editing to confirm staged content is unchanged. Review `git diff` to confirm
the requested change and preservation of the user's other edits.

**If the user later says "Commit these changes":** That authorizes staging the
specified changes as needed and committing them. Preserve unrelated staged
and unstaged changes and leave them out of the commit.

## Example 2: Preserving an existing file's format

**Before:** A file uses UTF-8 without BOM, CRLF line endings, and no final
newline.

**Request:** Replace an error message.

**Expected:** Change the message while retaining UTF-8 without BOM, CRLF
endings, and no final newline. New-file defaults do not authorize converting
this file to LF or adding a terminating newline.

**Check:** Inspect the original and resulting bytes to confirm the encoding,
BOM presence, line endings, and file ending are preserved. Choose an editing
method that retains those properties; do not assume a tool's defaults match
the file.

If a formatting check finds an existing issue, report it. Do not silently
convert unrelated files to make the check pass.

## Previewing changes before approval

**Request:** "Show me the before/after changes you recommend."

**Starting state:** The working files may contain changes that have not been
staged.

### Prepare and verify the candidate

For Git, default to a detached worktree. Record its absolute path and
starting commit. Copy in relevant working-file edits and needed untracked
inputs. Diff against that snapshot so the patch contains only the proposal.
Keep the original checkout and index intact.

Apply the candidate in the temporary workspace. Isolate build outputs and
writable test state, including fixture configuration and data. Resolve
in-scope test failures and review findings there and recheck affected behavior.

### Choose verification proportional to the change

Exercise the affected behavior directly when practical. If focused tests
establish it, skip a slow full suite unless the project requires it. Expand
coverage when more callers are affected, checks fail or important uncertainty
remains. Reuse results only when the candidate, relevant dependencies and
test conditions are unchanged.

If execution is blocked, inspect the relevant code paths and run available
static checks. Explain the blocker and distinguish those results from
behavior verified by execution.

### Preserve the verified patch

Capture the exact patch and verification results before cleanup.
Check that the patch reproduces the final candidate from the baseline. If
later application requires an internal copy, keep the patch and necessary
baseline details outside both checkouts. Remove that copy once the proposal
is applied, declined, or superseded.

### Remove the temporary workspace

Before presenting the preview, stop the candidate's processes and leave its
directory. Do this after success or failure, and after cancellation when
execution is still available. Remove only the checkout and temporary outputs
owned by the preview. For Git, use `git worktree remove` on the recorded path. Use
`--force` only if the remaining tracked, untracked, and ignored contents are
known to be disposable. Preserve unexpected edits and any checkout the user
asked to keep. Verify the directory is gone and, for Git, the registration is
absent from `git worktree list --porcelain`. Report the result. If cleanup is
blocked, give the exact path, what remains, and why.

### Recheck before applying to the user’s working tree

Check that the approved patch still applies to the intended checkout and
preserves intervening edits and staged content. If it must change, follow
the shared approval rules for a revised diff. Run the agreed checks after
applying the patch.

## Applying changes "as planned"

**Request:** "Edit the current working tree files as planned."

Identify what the user approved.

- **Complete diff.** If the request clearly refers to the presented patch,
  apply those exact edits without asking again.
- **Implementation plan only.** Prepare and verify the code in isolation.
  Follow the agreed design, scope and review checkpoints. Resolve routine
  details within the plan and leave deferred alternatives out. Use `walk-code`
  to obtain approval of the complete diff before editing the user's checkout.

If materially different plans or patches could match the request, clarify
which one the user means before making dependent edits.

## Using these examples

Exercise these cases in a disposable workspace. Inspect the resulting files
and staged content. Passing repository format checks or unit tests alone
does not establish that an agent followed these rules.
