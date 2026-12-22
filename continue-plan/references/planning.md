# Plan a specification

Do not open the README, or the execution rules unless implementation was also requested; open the translation rules only if the languages paragraph below calls for them.

Read the specification. Before slicing, inspect the code it affects: existing behavior, constraints, test setup and any existing plan for it. Base slices and Checks on what you find. If a plan already covers the same scope, ask whether to update it instead of creating another.

Ask about an open decision only when several behaviors are plausible, none is an obvious default, and a wrong guess would be costly to a public contract, stored data, compatibility or the slicing. If it stays unanswered, still write the plan: record it in the affected slice's Decisions as `Open:` with a proposed answer, and do not start that slice until it is resolved. Never present a proposal as approved. For other gaps, choose the simplest behavior consistent with the specification and record it in Decisions as `Assumed:`; these do not block.

Split by observable, independently verifiable outcomes. A technical prerequisite is a valid slice when it names the dependency it unblocks, its independent verification and its rollback. Avoid empty layers and placeholder infrastructure. Size each slice so that one session can implement it and one review can cover it; split a slice that bundles separately verifiable features. A slice must not break behavior an earlier slice delivered; if that is unavoidable, state in its scope what stops working and which slice restores it.

Put the plan next to its specification. If the specification is outside the repository, first copy it into the project's documentation location, falling back to `docs/`, and tell the user that the copy is now the one to maintain.

Follow existing plan naming; otherwise replace a `-Spec` suffix with `-Plan`, or append `-Plan`: `Export-Spec.md` becomes `Export-Plan.md`. When the plan covers only part of the specification, add that part to the name, such as `Export-Api-Plan.md`, so that other parts can have their own plans. Adjust relative links to the plan's directory. Beyond the template's one-line pointer, do not copy workflow steps into the plan.

For `Delivery`, state the project's completion and commit requirements; if it has none, use one commit per slice. Use one short slice tag for the whole plan; commit subjects carry it. Do not record a commit's own hash in its contents.

```markdown
# <Title> — Implementation Plan

Spec: [<Title>](<spec-file>.md)
Status: pending
Slice tag: `<tag>`
Delivery: <completion and commit requirements>

Use the shared continue-plan skill to resume one slice or outstanding closeout.

## Slices

| # | Scope | Status | Depends on |
|---|-------|--------|------------|
| 1 | <Observable outcome> | pending | None |

### Slice 1 — <Title>

- Scope / exclusions:
- Spec refs:
- Acceptance criteria: Given ..., when ..., then ...
- Checks: <planned verification>
- Decisions:
- Verification:
- Resume:
- Carry-over:
```

Leave Verification and Resume empty; they record actual results and handoffs during execution.

Take the plan's languages from the first of these that exists: the user's request, a `continue-plan translations:` line in project instructions, the same line in the user's global instructions. If there is none, or the value is `none`, create only the English plan without asking. Otherwise read [Translations](translations.md) and create them.

Present the plan for review. List each open decision with every slice it blocks, directly or through dependencies, and each assumption that affects access, stored data, other slices or how the work is carried out. Record all of them in the plan, not only in the reply.
