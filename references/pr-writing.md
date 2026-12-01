# Writing PR titles and summaries

Follow the repository's PR instructions and template. Apply this style to its
summary or equivalent section, preserving required title conventions, sections,
and checklists. Without additional description requirements, use the summary
alone as the PR description. Follow the [writing style](writing-style.md) as well.

## Before writing

- Inspect the actual change set, such as `git diff --stat <base>...HEAD` and focused
  diffs, and check `git status --short` for unstaged or untracked work. If the base
  branch is unclear, infer it (often `origin/main`) and state the assumption.
- Check the user's framing against the diff. Point out missing major changes or
  misleading wording.
- Create or update a live PR description only with the user's approval of the text.
  Use a non-interactive command such as `gh pr edit --body-file <file>`. If the CLI is
  missing, authentication fails, or no PR exists for the branch, return the proposed
  text and explain the blocker.

## Titles

Name the main change and affected behavior or component, using a concrete action
such as Fix, Keep, Add, or Remove. Replace vague claims with the specific change.

| Vague | Concrete |
| --- | --- |
| Improve logging | Restore global logging after command-line setup |
| Harden save handling | Keep unsaved edits when saving fails |
| Refactor command code | Share packet encoding between timed commands |

## Summaries

- Open with the problem and how the change solves it. Use the workflow terms
  reviewers know. Name the component responsible or the source of a value
  when that detail explains the behavior.
- Group related changes in bullets. If a general statement leaves the reader
  guessing when it applies, give one concrete example from the workflow.
- Mention test, documentation, and configuration changes when they matter to the
  reviewer. Do not report test runs or other verification results.
- Describe the final change as the diff shows it. Keep simple PRs short.

## Example 1: Feature fix

**Title:** Keep unsaved edits when saving fails

When saving fails, the editor currently clears the user's unsaved changes.
This change preserves those edits and displays an error so the user can retry.

- **Preserve failed saves.** The editor now clears its unsaved state only after
  a successful save. A failed request leaves the entered text available for
  another attempt.
- **Explain the failure.** The editor displays the existing save error message
  when a request fails. The Save button remains available for a manual retry.
- **Cover save and retry behavior.** Tests check that failed saves retain the
  draft and successful saves clear the unsaved state. They also cover successfully
  saving the retained draft on a later attempt.

## Example 2: Short PR

**Title:** Add tag-triggered release builds and download instructions

Yarne has no downloadable builds yet. This adds a workflow that builds Windows,
Linux, and macOS archives when a version tag is pushed and attaches them to a
draft GitHub Release for a maintainer to review and publish.

- Pushing a `v*` tag builds `yarne` for 64-bit Windows, 64-bit Linux, and Apple
  Silicon macOS. Each archive contains the binary, `LICENSE`, and `README.md`.
- The version is in `[workspace.package]` in the root `Cargo.toml`, and both
  crates inherit it.
- Added `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` to
  `main.rs` so Windows release builds do not open a console window.
- The README explains where to download Yarne and how to get past the
  unsigned-binary warnings. `RELEASING.md` describes the steps for creating a
  release.
