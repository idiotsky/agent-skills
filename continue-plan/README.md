# continue-plan

Shared agent skill for delivering a specification in reviewable slices: it resumes one slice from a repository plan, or creates a sliced plan when explicitly asked. [SKILL.md](SKILL.md) chooses the workflow and directs agents to [planning](references/planning.md), [execution](references/execution.md) or [translations](references/translations.md). This README is for people; agents do not need it.

## Use

- Codex: `$continue-plan [plan path or filename fragment]`.
- Claude Code: `/continue-plan [plan path or filename fragment]`.
- Either agent also picks the skill up from requests such as "continue the multi-tab plan" or "plan docs/Export-Spec.md".

Each run finishes any outstanding closeout, then one slice. Ask for several slices to get more. The agent asks before committing; permission covers the slices you name, otherwise the current one. For standing permission, say so in your global or project instructions.

An explicit path takes priority. Otherwise, the agent looks for the specification or plan in the locations the project specifies, or in `docs/` by default. If nothing matches, it searches the whole repository. Plan discovery matches filenames ending in `-plan.md` and skips ignored files.

Project rules (plan location, commit requirements, quality gates) stay in each repository's `AGENTS.md`; this skill does not replace them.

## Plans

A plan is created only when you ask for one.

- The plan is saved beside its specification in the repository as `Export-Plan.md`. A plan covering only part of the specification names that part, such as `Export-Api-Plan.md`, so other parts can have their own plans.
- Each slice is small enough for one session and one review. It lists acceptance criteria and its planned `Checks`; `Verification` and `Resume` stay empty until the slice is worked on. A slice does not break what an earlier slice delivered, unless its scope says what stops working and which slice restores it.
- Gaps in the specification are recorded in each slice's Decisions. An `Open:` question blocks its slices until you answer it; an `Assumed:` choice does not. When presenting the plan, the agent lists each open question with every slice it blocks.

## Plan languages

Plans are written in English, which is always authoritative. To also get translations of every new plan, add one line to a repository's `AGENTS.md` or `CLAUDE.md`:

```markdown
continue-plan translations: zh-CN, ja
```

Put the line in your global instructions (`~/.codex/AGENTS.md`, `~/.claude/CLAUDE.md`) to make it your default everywhere. A repository's line overrides the global one, and `none` means English only. Without a line, only the English plan is created.

- Each translation is saved beside the plan as `<plan>.<tag>.md` and updated before each handoff or commit.
- The setting applies to new plans. For an existing plan, ask the agent to "add Simplified Chinese to this plan"; delete a translation file to stop maintaining it.
- Make changes of substance in the English plan. The agent asks before carrying over a change it finds only in a translation.

## Install

Codex reads the skill from `~/.agents/skills/continue-plan/`. Keep this folder there on every machine.

Claude Code only reads `~/.claude/skills`, so link the same folder there:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\continue-plan" -Target "$HOME\.agents\skills\continue-plan"
```

```sh
ln -s ~/.agents/skills/continue-plan ~/.claude/skills/continue-plan
```

Do not also keep a `continue-plan` skill in a repository's `.claude/skills` or `.agents/skills`; duplicate names make agents choose between two copies.

## Maintain

`~/.agents/skills` is a git repository; edit the skill here and commit the change. Keep the `description` in `SKILL.md` accurate, because both agents use it to decide when to load the skill.
