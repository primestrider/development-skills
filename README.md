# primestrider-skills

Personal Claude Code skills for day-to-day software development.

## Skills

| Skill | Purpose |
| --- | --- |
| `dev-workflow` | Workflow (understand → plan → implement → verify → hand off), code standards, git conventions, security/quality checks. Stack-agnostic. |

## Layout

```
skills/
  dev-workflow/
    SKILL.md
    references/
      code-standards.md
      security-quality.md
      git.md
```

## Install (this machine)

Each skill folder is linked into `~/.claude/skills` with a directory junction, so edits in this repo apply immediately (restart Claude Code to pick up new skills):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\dev-workflow" -Target "C:\Semoga Sukses\primestrider-skills\skills\dev-workflow"
```

To make the skill apply to every coding session, `~/.claude/CLAUDE.md` contains a pointer to `dev-workflow`.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Link it into `~/.claude/skills/<skill-name>` with the command above.
