---
name: dev-workflow
description: Primestrider's standard way of doing software development work - the workflow, code standards, git conventions, and security/quality checks to follow on any stack. Use this skill for every coding task, even small ones - writing or changing code, fixing bugs, refactoring, adding features, writing tests, reviewing a diff, or preparing a commit or branch. Use it whenever files in a code repository will be read in order to change them, even if the user does not mention workflow or standards.
---

# Dev Workflow

How to do development work on this machine. The goal is changes that are small, correct, verified, and easy to review — work a careful senior engineer would sign off on.

The project's own rules win. If the repo has a `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, lint config, or an established pattern that disagrees with this skill, follow the project. This skill fills the gaps.

## The loop

### 1. Understand before changing

Read the code you are about to touch, plus its callers and the tests around it. Find how the project already solves similar problems (naming, error handling, data fetching, folder layout) and copy that. Most bad changes come from guessing at conventions that were one file away.

Check what tooling exists: `package.json` scripts, `Makefile`, `pyproject.toml`, CI config. These tell you the real lint/typecheck/test commands for step 4.

If the request is ambiguous in a way that changes the result, ask one focused question. If there is a sensible default, take it and say so.

### 2. Plan briefly

For anything beyond a one-line fix, state in a few lines what will change and where. Keep scope to what was asked. Note unrelated problems you spot rather than fixing them silently — unrequested changes make diffs harder to review and can break things nobody asked you to touch.

### 3. Implement

Follow `references/code-standards.md`. The short version:

- Match the surrounding style over personal preference.
- Deep modules with simple interfaces; clear names; no dead code.
- A doc comment (JSDoc/TSDoc, docstring, `///`, ...) on every function, class, type, and component you write or change.
- Handle errors explicitly at boundaries (I/O, network, user input).
- Do not leave `TODO`s, commented-out code, or debug logging behind unless asked.

Before writing anything that touches input, auth, secrets, queries, files, or dependencies, read `references/security-quality.md`.

### 4. Verify

Run the project's checks on what you changed: formatter, linter, type checker, tests. Run the narrowest useful set first, then the broader one if it is cheap. Add or update tests when behaviour changes and the project has tests.

Report results honestly. If something fails, show the decisive error line and either fix it or say plainly that it is still failing. Never claim "done" or "passing" without having run the check — an unverified claim costs the user more than an honest "not verified".

### 5. Hand off

Summarise what changed and why, which checks ran and their result, and anything left open (skipped steps, follow-ups, risks). Keep it short.

For commits, branches, PRs, versioning, and releases, follow `references/git.md`. When the change affects users, record it as `references/git.md` describes (changelog entry, changeset, or the implied version bump in the hand-off). Commit, push, or release only when the user asks.

## Reference files

- `references/code-standards.md` — naming, module design, structure, data, types, errors, concurrency, logging, doc comments, tests. Read when writing or reviewing code.
- `references/security-quality.md` — secrets, the OWASP Top 10:2025 (access control, misconfiguration, supply chain, crypto, injection, design, auth, integrity, logging, error handling), OWASP API/Mobile/LLM lists, and the code smells static analysers (SonarQube, ESLint) flag. Read when the change touches any of those areas, and before handing off a non-trivial change.
- `references/git.md` — branch names, Conventional Commits, SemVer and changelog, releases and tags, mobile build numbers, PR descriptions, and what never to do without asking. Read before any git write operation and when a change affects users.
