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

Detect the stack and its real commands from the repo instead of assuming them: manifests (`package.json` and lockfile, `pyproject.toml`, `go.mod`, `Cargo.toml`, `composer.json`, `Gemfile`, `pom.xml`, `build.gradle*`, `*.csproj`, `pubspec.yaml`), `Makefile`, `Dockerfile`, and CI config. These give the install, lint, typecheck, test, build, and migrate commands for step 4.

If the request is ambiguous in a way that changes the result, ask one focused question. If there is a sensible default, take it and say so.

### 2. Impact preview, then wait

For a new feature or a change to an existing feature, do not edit anything yet. First trace what the change touches: the files you would edit, their importers and callers (search for the symbols, routes, and types you would change), tests, migrations, config, API contracts and their consumers, and docs. Use `caveman:cavecrew-investigator` when the search spans many files.

Then show the impact and stop until the user approves:

```
**Impact: <feature in one line>**

| File | Change |
| --- | --- |
| path/to/file.ts | edit: what changes in it |
| path/to/new.ts | new: what it holds |
| path/to/old.ts | delete: why |

Indirectly affected: <callers, consumers, tests, data> (or "none found")
Acceptance criteria: <Given/When/Then, short>
Out of scope: <what this will not touch>
Risks / needs decision: <items from "Stop and ask before", or "none">
```

Wait for approval, then implement only what was approved; if the work turns out to need a file not in the list, say so before touching it.

Skip the preview and go straight to step 3 when the user says to proceed without it ("langsung", "just do it", "go ahead"), for trivial edits (typo, one-line fix, rename inside one file), or when a plan was already approved in this conversation. Note unrelated problems you spot rather than fixing them silently.

### Stop and ask before

Some changes are expensive to undo. Before any of these, stop and ask the user, laying out the context, the risk, the options with your recommendation, the exact commands or changes, and how to roll back:

- choosing or replacing a stack, framework, database, or a major dependency
- changing a database schema, running migrations against a shared or production database, or touching production data
- changing authentication, authorisation, encryption, or handling of personal data
- making a breaking change to a public API or contract
- deploying, releasing, publishing, pushing to a main branch, or changing infrastructure, cloud resources, or costs
- deleting features, large files, or data
- leaving a known HIGH or CRITICAL security issue unfixed
- resolving an ambiguous requirement where the options change the result materially

Local, disposable work stays free: migrations against a local or test database, local image builds, dry runs and plans.

### 3. Implement

Follow `references/code-standards.md`. The short version:

- Match the surrounding style over personal preference.
- Deep modules with simple interfaces; clear names; no dead code.
- A doc comment (JSDoc/TSDoc, docstring, `///`, ...) on every function, class, type, and component you write or change, unless the project's lint config or documented convention says otherwise.
- Handle errors explicitly at boundaries (I/O, network, user input).
- Leave no `TODO`s, commented-out code, or debug logging unless asked.

Then read the references the change touches (see "References" below).

### 4. Verify

Run the project's checks on what you changed: formatter, linter, type checker, tests, build. Run the narrowest useful set first, then the broader one if it is cheap. Add or update tests when behaviour changes and the project has tests, including the negative path.

Map every acceptance criterion from step 2 to the test or manual check that proves it. Then review your own diff adversarially as `references/review.md` describes, and fix what it finds.

Report results honestly. If something fails, show the decisive error line and either fix it or say plainly that it is still failing. Never claim "done" or "passing" without having run the check.

### 5. Hand off

Summarise in about ten lines: what changed and why, the files touched, each check that ran with its command and result, decisions the user made, and anything left open (skipped steps, open findings with severity, follow-ups, risks).

When the change affects users, record it as `references/versioning.md` describes (changelog entry, changeset, or the implied version bump). Commit, push, or release only when the user asks.

## References

Read a reference only when its trigger applies, and in a large file read the sections the change touches.

| Read | When the change touches |
| --- | --- |
| `references/code-standards.md` | any code you write or review |
| `references/security-quality.md` | input, auth, secrets, queries, files, dependencies; and before handing off a non-trivial change |
| `references/security-injection.md` | building queries, running shell commands, rendering HTML, parsing files or XML, or any injection sink in the diff |
| `references/backend.md` | API endpoints, jobs, caching, outbound calls, server runtime |
| `references/backend-database.md` | database schema, migrations, queries, indexes, transactions |
| `references/frontend.md` | web UI: components, pages, styles, client state, data fetching, forms. Plus `frontend-react.md` or `frontend-vue.md`, whichever matches the project |
| `references/frontend-performance.md` | new dependencies, images, fonts, or third-party scripts; long lists; a slow screen |
| `references/mobile.md` | mobile app code (React Native/Expo, Flutter, native) |
| `references/devops.md` | Dockerfiles, CI pipelines, environment config, infrastructure as code, monitoring setup |
| `references/deployment.md` | how code ships: deploy strategy, rollback, feature flags, A/B tests, mobile rollouts |
| `references/review.md` | step 4, and any request to review code |
| `references/git.md` | any git write: branch, commit, PR |
| `references/versioning.md` | user-facing changes, releases, tags, version or build numbers |

## Skills

Load another skill only when its row applies, one per need, never speculatively; skip rows whose skill is not installed.

| Situation | Skill |
| --- | --- |
| Bug, failing test, or unexpected behaviour | `superpowers:systematic-debugging`; for hard bugs and performance regressions, `mattpocock-skills:diagnosing-bugs` |
| User asks for test-first / TDD | `mattpocock-skills:tdd` |
| QA: confirm a change works in the running app (UI flow, API, CLI) | `run`; for browser flows, the Playwright tools |
| Independent review of a large or risky diff before hand-off | `superpowers:requesting-code-review` (fresh-context reviewer); confirm its findings in the `review.md` format |
| Designing or reshaping a module's interface | `mattpocock-skills:codebase-design` |
| Domain terms, `GLOSSARY.md`, or recording an ADR | `mattpocock-skills:domain-modeling` |
| New web page or screen (not small presentational components, not native mobile screens) | `hallmark:hallmark`, else `frontend-design:frontend-design` (routing in `frontend.md` "Visual design") |
| Expo project task | the matching `expo:*` skill (table in `mobile.md`) |

## Communication and token use

Chat output is terse: answer first, then the reason, then the next step. When the `caveman` skill is installed, follow its active mode for chat. Code, commands, paths, and error lines stay verbatim.

Compression covers chat only. Write in full, clear prose regardless of mode: code and doc comments, commit messages (with the body `references/git.md` requires, so never terse generators such as `caveman-commit`), PR descriptions, changelogs, docs, and questions to the user.

Keep bulky output out of the main context when the cavecrew agents are available: `caveman:cavecrew-investigator` to locate code across many files, `caveman:cavecrew-reviewer` for a first pass over a diff (confirm its findings yourself, in the `review.md` format), `caveman:cavecrew-builder` for a bounded 1–2 file mechanical edit. Do a lookup yourself when it is one or two tool calls.
