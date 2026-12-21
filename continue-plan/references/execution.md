# Execute a slice

## Locate the plan

1. Use an explicit plan path first. Report a missing path rather than silently choosing another plan. If the path is a translation, use the English plan beside it and say so.
2. Otherwise match `*-plan.md` case-insensitively, at any depth, in the documentation locations named by project instructions, falling back to `Docs/` or `docs/`. Deduplicate paths that resolve to the same file and apply any supplied filename fragment. Files such as `*-plan.ja.md` are translations, not candidates.
3. Search the candidates for their `Status:` lines and slice tables instead of opening each file. Skip plans whose header declares `Status: done`, unless given by explicit path. Judge a plan without that line by its slice statuses and add the line when next editing it.
4. Accept existing layouts and missing optional fields, provided scope, dependencies and acceptance criteria are identifiable. If several plans are actionable, show each one's next slice or closeout and ask which to use. If none is, report which are complete, unusable or absent, then stop.

## Read what the slice needs

Read a plan of up to about 150 lines whole. In a longer one, read everything before the first slice's section, including the header, the slice table and any shared notes, then the next unfinished slice, and the scope, decisions and Carry-over of the slices it depends on directly. Search the rest for `Resume` and `Carry-over` entries with content; open other finished slices only when one of those, or the code, points to them.

If translation files (`<plan>.<language tag>.md`) sit beside the plan, read [Translations](translations.md) now and follow its sync rules.

## Resume one slice

1. **Reorient.** Check the branch, staged and unstaged diffs, relevant untracked files and the referenced specification. `git log --oneline --fixed-strings --grep "<slice tag>"` finds the plan's commits. Git shows what changed, not that acceptance criteria pass. An unborn repository or an uncommitted `in progress` slice is not itself a discrepancy. Finish earlier outstanding closeout first, including on `done` slices, except an unanswered translation question, which does not block; then select the first unfinished slice and verify its dependencies. Check recorded findings and Carry-over against the actual code. Ask when conflicting scope, unexplained state, unmet dependencies or an open decision prevent safe continuation.
2. **Define success.** Tell the user which slice you are starting and how you will verify it, in a line or two; add only assumptions or exclusions the plan lacks. Wait only for unresolved decisions or an explicit project confirmation gate. Take commands from this project's toolchain, scripts and configuration.
3. **Implement.** Set the slice, and the plan if still `pending`, to `in progress`. Follow the project's test-first requirements, one observable criterion at a time; use checks suited to the risk for documents, configuration and visual work. Record decisions as they are made; approved behavior or contract changes also belong in the specification. When requirements change, identify affected slices, resolve behavior, data and compatibility decisions, then synchronize the specification and plan. Reopen affected completed slices and preserve their historical results.
4. **Verify and review.** Run the slice's planned Checks and those required by the project and affected contracts. Follow the project's review requirements, giving reviewers the requirements, exact diff scope and actual results; if it has none, review the final diff yourself and record it as a self-review. Fix actionable findings and rerun affected checks. If a prerequisite is unavailable, continue independent work but leave the unmet acceptance unfinished; never substitute unit or simulated evidence for required browser, database or external verification.
5. **Close or hand off.** Update required user and contract documentation and the slice's records, apply the status rules below, then synchronize translations. When committing, stage only paths belonging to this slice, including the plan and its translations, preserve unrelated staged changes, and put the slice tag in the subject. Follow any completion report the project requires. Stop without starting the next slice.

Prefer sequential slices. Before considering parallel sessions, read [Parallel work](parallel-work.md).

## Status rules

Statuses are `pending`, `in progress` and `done`.

- **Slice `done`:** acceptance criteria, required checks and review pass, and delivery is complete.
- **Delivery** requires a commit unless the user, the project or the plan's `Delivery` line says otherwise. Keep verified work `in progress` while awaiting authorization. Once authorized, set `done`, clear Resume and synchronize translations in the same commit as the implementation. If the commit fails, restore `in progress` and record the outstanding closeout.
- **Plan `done`:** set only in the change that completes the last slice with no closeout outstanding, because discovery skips `done` plans. Return it to `in progress` when a slice is added or reopened.

## Slice records

Before stopping for any reason, make the records sufficient for a fresh session without this conversation. Accept equivalent existing fields.

- **Decisions:** decisions and reasons.
- **Verification:** actual commands, results and review outcome; unverified scope with reasons. Separate historical evidence from checks run now, and rerun affected checks after later changes.
- **Resume:** remaining work, blockers and their impact, and the next concrete action. Clear when closeout is complete.
- **Carry-over:** constraints or work for later slices.
