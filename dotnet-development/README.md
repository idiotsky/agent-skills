# dotnet-development

Shared .NET/C# development rules. `SKILL.md` is authoritative; repository instructions retain project-specific contracts, helpers, target frameworks and platform exceptions.

## Install

The source is `git@github.com:idiotsky/agent-skills.git`. Keep `dotnet-development/` under `~/.agents/skills/` on every development machine. Codex discovers it there; repository `AGENTS.md` files also require reading it before .NET work. If it is missing, install it from the shared repository before proceeding with .NET changes.

Claude Code users can link the same directory into `~/.claude/skills/`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\dotnet-development" -Target "$HOME\.agents\skills\dotnet-development"
```

```sh
ln -s ~/.agents/skills/dotnet-development ~/.claude/skills/dotnet-development
```

Maintain one installed copy. Changes remain local until explicitly committed and pushed; other machines must update their shared skill checkout to receive them.
