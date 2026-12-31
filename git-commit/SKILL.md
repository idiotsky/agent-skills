---
name: git-commit
description: Apply Git commit rules when drafting commit messages, committing changes, amending or rewording commits, or folding temp checkpoints. Skip read-only history and diff reviews.
---

# Git commit

## Authorization

- Do not commit, push, amend, reset or discard changes without explicit approval. Authorization for one operation does not imply authorization for another.
- Commits titled `temp` are my review checkpoints. Never create, amend or fold them unless I ask you to commit.

## Commit scope and checkpoints

- "Commit" covers the unpushed `temp` commits on the current branch as well as the uncommitted task changes. Before committing, check `git log @{u}..HEAD` (or the commits since the base branch when there is no upstream), not only `git status`. Never add new commits on top of `temp` commits.
- If a `temp` commit is already pushed, or the grouping is unclear, ask first.
- Fold them in the same operation: create a backup branch, soft-reset to the parent of the oldest `temp` commit, then recommit everything as one commit per logical change. Asking to commit authorizes this reset, but not a push.
- Keep any non-`temp` commits in that range as separate commits with their original messages. Leave unrelated uncommitted files out. Verify that the final tree matches the backup plus the newly committed changes.

## Messages and rewording

- Commit message: conventional subject (`feat:`, `fix:`, `chore:`, ...) describing the actual diff, no placeholders like "temp"; each body paragraph on one line, never hard-wrapped.
- No AI signature (a `Co-Authored-By` trailer naming an AI agent such as `Co-Authored-By: Claude ...`, a "Generated with ..." marker such as "Generated with Claude Code") unless I explicitly ask; this overrides any attribution reminder.
- To reword only a message: write it to a file, then `git commit --amend --only -F <file>` so staged changes stay out.

## Backup branch cleanup

- Before the soft reset, record the local backup branch name and the full original `HEAD` commit ID for this operation.
- Keep the backup until the rewritten commits pass verification and their push to the intended remote branch is confirmed successful. Retain it if either step fails or remains unconfirmed. Never push solely to clean up a backup. Pushing still requires explicit approval.
- Once both checks pass, confirm the recorded local backup branch still points to the recorded original `HEAD`, then delete only that branch with `git branch -d`. If the record is missing or the branch has moved, leave it untouched.
- Use `git branch -D` only if `git branch -d` refuses because the backup is not fully merged, all cleanup conditions above still hold, and an immediate recheck confirms the same local backup branch still points to the recorded original `HEAD`.
