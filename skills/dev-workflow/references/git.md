# Git Conventions

The project's own conventions (CONTRIBUTING.md, commitlint config, existing history) win over these.

## Ask first

Git writes affect shared history, so do them only when the user asks:

- Commit or push only on request. Approval for one commit does not cover the next push.
- Never force-push, rebase shared branches, `reset --hard`, delete branches, or rewrite history without explicit confirmation.
- Never skip hooks (`--no-verify`) or signing unless the user asks. If a hook fails, fix the cause.
- Never commit secrets, `.env` files, credentials, or large generated artefacts. Check `git status` and the staged diff before committing.

## Branches

- Do not commit directly to `main`/`master`. Create a branch first.
- Format: `<type>/<short-kebab-description>`, e.g. `feat/user-profile-page`, `fix/login-redirect-loop`, `refactor/api-client`, `chore/bump-deps`.
- Include an issue key when one exists: `feat/PROJ-123-user-profile-page`.

## Commits — Conventional Commits

Every commit has a subject line **and** a body. A reader of `git log` should understand what changed, why, and what it affects without opening the diff.

```
<type>(<scope>): <imperative summary, lower case, no period>

<Why: the problem, motivation, or requirement behind the change.
One short paragraph.>

<What changed, as a bullet list, one line per meaningful change:>
- <file/module or behaviour>: <what changed in it>
- ...

<Impact and notes, when they apply: behaviour users will see,
migrations or config to run, risks, follow-ups, how it was verified.>

<Footer: BREAKING CHANGE: ..., Refs: #123, Closes: #45>
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore`, `revert`.

Subject:

- ≤ 72 characters, imperative mood ("add", not "added"), lower case after the colon, no trailing period.
- Specific: name the behaviour and where. `fix(orders): return empty list when customer has no orders`, not `fix: bug` or `update code`.
- Scope is the module, feature, or package touched (`auth`, `orders`, `api`, `mobile`).

Body:

- Required on every commit, separated from the subject by a blank line, wrapped at ~72 characters.
- **Why** first: the bug and its symptom, the requirement, or the reason for the refactor. This is the part the diff cannot tell.
- **What** as bullets: every meaningful change in the commit, named concretely (functions, endpoints, components, config keys, migrations). Skip trivia such as import order.
- **Impact** when it applies: user-visible behaviour, data or schema changes, new env vars, performance effects, how it was tested.
- Write facts about this commit only; reflect the actual staged diff (check `git diff --staged` before writing).

Commit hygiene:

- One logical change per commit. Keep unrelated changes in separate commits.
- Mark breaking changes with `!` after the type/scope and a `BREAKING CHANGE:` footer that says what consumers must do.
- Reference issues in the footer (`Refs: #123`, `Closes: #45`) when one exists.

Examples:

```
fix(orders): return empty list when customer has no orders

GET /customers/:id/orders returned 500 for customers without orders
because the repository returned null and the serializer called .map
on it. The mobile app showed a generic error screen for every new
customer.

- OrderRepository.findByCustomer: return [] instead of null
- OrdersController: remove the now-unneeded null check
- add a regression test for a customer with zero orders

Verified with the orders integration tests and manually against
staging data.

Closes: #412
```

```
feat(auth): add refresh-token rotation

Refresh tokens were long-lived and reusable, so a leaked token gave
an attacker access until it expired 30 days later.

- issue a new refresh token on every /auth/refresh call and revoke
  the old one
- detect reuse of a revoked token and revoke the whole token family
- add refresh_tokens.family_id column and migration
- shorten access-token lifetime from 60 to 15 minutes

Requires running the migration before deploy. Clients already handle
token replacement, so no app update is needed.

Refs: #388
```

```
refactor(posts)!: move queries into services/queries.ts

Data-fetching hooks were spread across components, which duplicated
cache keys and made invalidation inconsistent.

- move usePosts, usePost, and useCreatePost into services/queries.ts
- share query keys through a single postKeys factory
- update all components to import from the new module

BREAKING CHANGE: usePosts is now imported from services/queries;
update imports from components/posts/hooks.
```

## Versioning

Version bumps, changelog entries, releases, tags, and mobile build numbers follow `versioning.md`.

## Pull requests

- Title in Conventional Commit form.
- Description: what changed, why, how it was tested, and any risks or follow-ups. Screenshots for UI changes.
- Keep PRs small and focused; split large work into reviewable steps.
- Make sure lint, type check, and tests pass before asking for review.
