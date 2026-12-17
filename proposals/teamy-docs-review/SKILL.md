---
name: teamy-docs-review
description: Draft and verify small, sourced Teamy Docs changes on a local review branch when the Teamy Docs owner supplies a reference or asks for a quick update. Do not publish or install.
---

# Teamy Docs review

Use the requested time budget for a small change where the destination and primary source are already clear. Two minutes is a trial target, not a promise; if sources, permission, or verification cannot fit, report the blocker or split out an independently verifiable change. Prefer adding to an existing chapter. A new page needs a reader question and at least one concrete connection, example, or test.

- Keep review scope narrow and the current checkout/index untouched. Use an unpushed branch with a named base. Ask before creating a worktree or development workspace; never clean, stash, reset or switch a dirty checkout to fake a review.
- Preserve canonical public links, distinguish source from discovery, and follow the repository's X capture rules. Do not include raw exports, private conversations, clipboard content or account-specific evidence.
- Build and check local links. For UI, inspect the rendered result and drive the real entry point. Record skipped checks explicitly.
- Hand back base, proposed revision, scope, checks, and a usable diff. A two-file VS Code comparison is read-only with respect to the checkout. A real editable Source Control review requires a separate approved review workspace, with the proposal applied as uncommitted changes over the displayed base. Never push until reviewed.
