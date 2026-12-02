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
      security-injection.md
      backend.md
      backend-database.md
      frontend.md
      frontend-performance.md
      frontend-react.md
      frontend-vue.md
      mobile.md
      devops.md
      deployment.md
      review.md
      git.md
      versioning.md
```

## Install

Link each skill folder into `~/.claude/skills`, so edits in this repo apply immediately (restart Claude Code to pick up new skills). Replace `<path-to-repo>` with where you cloned this repository.

Windows (PowerShell, directory junction):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\dev-workflow" -Target "<path-to-repo>\skills\dev-workflow"
```

macOS / Linux (symlink):

```bash
ln -s "<path-to-repo>/skills/dev-workflow" ~/.claude/skills/dev-workflow
```

To make the skill apply to every coding session, `~/.claude/CLAUDE.md` contains a pointer to `dev-workflow`.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Link it into `~/.claude/skills/<skill-name>` with the command above.
