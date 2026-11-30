---
name: github-release
description: Prepare, tag, check, and publish a GitHub Release by following the repository's own release process. Use when the user asks to cut, tag, or publish a release, bump a release version, or review a draft release.
---

# GitHub Release

Follow the repository's release process, check the result of each step, and get the user's approval before anything public happens.

## Ask first

Pushing a tag, publishing a release, and deleting either are public and hard to undo. Before each one, say exactly what will happen (tag, commit, release) and wait for an explicit yes. One yes covers one step.

## Steps

1. **Read the process.** Look for `RELEASING.md`, a release section in `CONTRIBUTING.md` or `README.md`, and workflows in `.github/workflows/` that run on tags. The repository's process takes precedence over this skill. If there is no release workflow, say so rather than building and uploading binaries yourself.

2. **Check the starting point.** Confirm that the latest CI run on the default branch passed and that no tag or release exists for the intended version:

   ```sh
   git fetch --tags origin
   gh run list --branch <default-branch> --limit 3
   gh release list --limit 5
   ```

3. **Propose a version.** List the changes since the last tag with `git log --oneline <last-tag>..origin/<default-branch>`, and suggest a version under the repository's scheme, naming the changes that justify it. The user decides.

4. **Bump the version** as the process describes, refreshing the lockfile without upgrading dependencies. Run the repository's checks and show the diff.

5. **Tag** the merged bump with an annotated tag in the repository's existing format. Confirm the commit contains the new version, then ask before pushing that one tag.

6. **Watch the workflow** with `gh run watch <run-id> --exit-status`. If it fails, diagnose it with `github-actions-investigation`.

7. **Check the draft.** Download its assets to a scratch directory. Confirm that every expected file is present, the checksums match, the license is included, and nothing ships that shouldn't, such as secrets, debug files, or content without redistribution rights. Run the build for the current platform if you can, and say what you couldn't check.

8. **Publish** with `gh release edit <tag> --draft=false`, only after the user approves the final notes.

## When something goes wrong

Before publishing, fix the problem on the default branch, delete the draft and tag with `gh release delete <tag> --cleanup-tag`, and tag the fixed commit, asking before each step. After publishing, never move or reuse the tag; release a new patch version instead.

## Report

Give the version, tag, commit, workflow run, what you checked, and the release URL and its state.
