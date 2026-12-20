# Plan a specification

Read the specification. Ask about an open decision only when several behaviors are plausible, none is an obvious default, and a wrong guess would be costly to a public contract, stored data, compatibility or the slicing. If it stays unanswered, still write the plan: record it in the affected slice's Decisions as `Open:` with a proposed answer, and do not start that slice until it is resolved. Never present a proposal as approved. For other gaps, choose the simplest behavior consistent with the specification and record it in Decisions as `Assumed:`; these do not block.

Split by observable, independently verifiable outcomes. A technical prerequisite is a valid slice when it names the dependency it unblocks, its independent verification and its rollback. Avoid empty layers and placeholder infrastructure.

Put the plan next to its specification and follow existing plan naming; otherwise replace a `-Spec` suffix with `-Plan`, or append `-Plan`: `Export-Spec.md` becomes `Export-Plan.md`. Adjust relative links to the plan's directory. Beyond the template's one-line pointer, do not copy workflow steps into the plan.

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
- Decisions:
- Verification:
- Resume:
- Carry-over:
```

Take the plan's languages from the first of these that exists: the user's request, a `continue-plan translations:` line in project instructions, the same line in the user's global instructions. If there is none, or the value is `none`, create only the English plan without asking. Otherwise read [Translations](translations.md) and create them.

Present the plan for review, listing open decisions and assumptions.
