# primestrider-skills

Personal Claude Code skills for day-to-day software development, packaged as a Claude Code plugin marketplace.

## Skills

| Skill | Invoke as | Purpose |
| --- | --- | --- |
| `dev-workflow` | `primestrider:dev-workflow` | Workflow (understand → plan → implement → verify → hand off), code standards, git conventions, security/quality checks. Stack-agnostic. |

## Layout

```
.claude-plugin/
  marketplace.json   # marketplace "primestrider-skills"
  plugin.json        # plugin "primestrider"
skills/
  dev-workflow/
    SKILL.md
    references/
      code-standards.md
      security-quality.md
      git.md
```

## Install (this machine)

Inside Claude Code:

```
/plugin marketplace add "C:\Semoga Sukses\primestrider-skills"
/plugin install primestrider@primestrider-skills
```

Restart Claude Code after installing.

To make the skill apply to every coding session, `~/.claude/CLAUDE.md` contains a pointer to `primestrider:dev-workflow`.

## Updating

Edit files here, bump `version` in `.claude-plugin/plugin.json`, then in Claude Code:

```
/plugin marketplace update primestrider-skills
```

## Adding a skill

Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter. It is picked up automatically as `primestrider:<skill-name>`.
