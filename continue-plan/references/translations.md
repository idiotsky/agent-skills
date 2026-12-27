# Plan translations

Translations are reading copies. Never select work, status or acceptance criteria from them.

## Languages

A language list is comma-separated, such as `zh-CN, ja`. Accept names or BCP 47 tags and use the conventional tag: Simplified Chinese is `zh-CN`, Japanese is `ja`. Ignore English. Ask only when an unstated variant changes the written result, such as `pt-BR` or `pt-PT`.

The `continue-plan translations:` setting applies only when a plan is created. After that, the files beside the plan are the record of its languages: maintain each one, add one when the user asks, and treat a deleted one as removed. Delete one only when the user asks.

## Write

Name it `<plan>.<tag>.md` beside the English plan, such as `Export-Plan.zh-CN.md`. Below the title, add a note in the target language that links the English plan and states that it is authoritative.

Translate everything else, including header values such as the `Delivery` text, headings, table column names and per-slice labels. Keep in English: the header field names `Spec`, `Status`, `Slice tag` and `Delivery`; status values; slice tags; identifiers; paths; commands; and Given/When/Then.

When only adding a language, read the English plan, leave it and other translations unchanged, and do not wait for a slice to deliver the file.

## Synchronize

**On resume,** check each translation before starting a slice:

1. If `git log -1 --format=%h -- <file>` gives the same commit for it and the English plan, and neither has uncommitted changes, it is in sync. Do not read it.
2. Otherwise find the newest commit that `git log --format=%h -- <file>` lists for both files, and inspect only what changed in either since then, including uncommitted changes. Compare them in full only if they share no commit.
3. Note stale passages and fix them in the update below, not separately.

**After the final English edit,** and before stopping or committing, update every translation once. Read and edit only the affected passages, matching them by slice number. Translations may lag while a slice is being worked on.

**If a translation contains a change of meaning that English lacks,** leave that passage alone, report it and ask whether to apply it to the English plan. Continue from the English plan when it agrees with the specification; otherwise wait for the answer. Record an unanswered question in the Resume of the slice it concerns and keep the plan `in progress`. It does not stop that slice from being `done` or later slices from starting; repeat the question in each report until it is answered. Keep wording improvements without asking.
