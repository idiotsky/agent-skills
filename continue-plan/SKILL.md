---
name: continue-plan
description: Resume one implementation slice from an existing repository plan, or create a sliced plan for a specification when explicitly asked. Use when asked to continue a plan, start its next slice, finish an outstanding slice closeout, split a specification into a plan, or add or update a plan's translation.
---

# Continue a Plan

Deliver a specification in reviewable slices. The specification owns behavior; the plan owns slice scope, dependencies, status and decisions. User instructions take precedence, then project instructions, then this workflow. Resolve consequential conflicts with the user instead of silently choosing one.

Resolve `references/` links against this skill's directory, links inside a project document against that document's directory, and all other project paths against the repository root.

## Locate the specification or plan

Use an explicit path first. If it is missing, report it and stop. Otherwise search the locations the project specifies for that document, or `docs/` by default. If no match is found there, search the whole repository. Apply the requested name or filename fragment before deciding whether to search further. Skip ignored files. If several specifications match, ask which one to use.

## Choose the workflow

Pick one row. In one parallel batch, read its reference, any project instructions not already loaded, and the plan or specification if its path is known.

| Request | Read | Stop after |
|---|---|---|
| Plan a specification, only when explicitly asked | [Planning](references/planning.md) | Presenting the plan; if implementation was also requested, then follow Execution |
| Continue a plan, start a slice or finish closeout | [Execution](references/execution.md) | Outstanding closeout, then one slice; closeout alone if only that was requested |
| Add or update a plan's translation | [Translations](references/translations.md) | The translation; start no slice |

Do several slices only when the user asks, closing each before starting the next.

Commit or publish only with explicit user authorization. It covers the slices the user named, otherwise only the current one, and carries into a new session only through standing user or project instructions that permit committing without asking. A project or plan rule that slices are delivered as commits is a delivery requirement, not authorization.

Plans are written in English, which is always authoritative. Translations are optional; the references say when to read their rules.
