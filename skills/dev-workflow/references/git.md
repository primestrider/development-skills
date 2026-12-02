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

```
<type>(<optional scope>): <imperative summary, lower case, no period>

<optional body: what changed and why, wrapped at ~72 chars>

<optional footer: BREAKING CHANGE: ..., Refs: #123>
```

Types: `feat`, `fix`, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore`, `revert`.

- Summary ≤ 72 characters, imperative mood ("add", not "added").
- One logical change per commit. Keep unrelated changes in separate commits.
- The body explains *why* when it is not obvious from the diff.
- Mark breaking changes with `!` after the type/scope and a `BREAKING CHANGE:` footer.

Examples:

```
feat(auth): add refresh-token rotation
fix(api): handle empty response from orders endpoint
refactor(example)!: move queries into services/queries.ts

BREAKING CHANGE: usePosts is now imported from services/queries.
```

## Pull requests

- Title in Conventional Commit form.
- Description: what changed, why, how it was tested, and any risks or follow-ups. Screenshots for UI changes.
- Keep PRs small and focused; split large work into reviewable steps.
- Make sure lint, type check, and tests pass before asking for review.
