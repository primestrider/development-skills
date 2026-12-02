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

[Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`. A scheme the project already uses (CalVer, a release tool's config) wins.

The bump follows from the commit type:

| Change | Bump |
| --- | --- |
| `BREAKING CHANGE` footer or `!` | MAJOR |
| `feat` | MINOR |
| `fix`, `perf` | PATCH |
| `refactor`, `docs`, `test`, `style`, `build`, `ci`, `chore` | none |

- Breaking means a consumer must change something: a removed or renamed public API, a changed signature or response shape, new required config, a non-backward-compatible migration, dropped runtime or platform support.
- Before `1.0.0`: breaking changes bump MINOR, features and fixes bump PATCH.
- Pre-releases carry a suffix: `1.5.0-beta.1`, `2.0.0-rc.1`.

### Applications vs packages

The manifest version (`version` in `package.json` and its equivalents) exists for publishing to a registry. How much versioning a project needs depends on what it is:

- **Published library or package**: SemVer in the manifest is mandatory. Everything in this section applies.
- **Application deployed continuously** (web frontend or backend shipped from `main` on every merge): the git commit SHA identifies a build. Expose it at runtime (a `/health` or `/version` endpoint, the app footer or about screen, the error tracker's release) and leave the manifest version alone. Mark Node apps `"private": true`. Release steps below do not apply.
- **Application with scheduled releases** (QA or UAT before production, release notes for users, clients or support referring to versions, rollbacks to a named version): tag releases `vx.y.z` and keep `CHANGELOG.md`. Updating the manifest version is optional; do it when the app displays its version.
- **Backend API contract**: version the contract separately from the package. Introduce a new API version (`/v2`, a version header) only for breaking changes to clients, and keep the old one until its clients have moved.

Follow whichever model the project already shows (existing tags, changelog, manifest history). Mobile apps always carry versions; see Mobile apps below.

### With every change

Record the change; leave version numbers in manifests as they are.

- `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com) format): add a line under `## [Unreleased]` in the right group (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`). Write it for the people using the software, not as a commit log.
- Changesets (`.changeset/` exists): add a changeset with the right bump instead of editing the changelog.
- release-please or semantic-release: the commit message is the record, so its type and `!` must be exact.
- None of these: state the bump the change implies in the hand-off.

### Cutting a release

Only when the user asks for a release:

1. Find the last tag (`git describe --tags --abbrev=0`) and review `git log <tag>..HEAD`. The bump is the highest one any change since then requires.
2. Set the new version in every manifest that carries a maintained version (`package.json`, `pyproject.toml`, `Cargo.toml`, `build.gradle`, `app.json`, ...), using the ecosystem's command where one exists (`npm version <bump> --no-git-tag-version`, `poetry version <bump>`, `cargo set-version`). All manifests show the same version.
3. In `CHANGELOG.md`, rename `[Unreleased]` to `## [x.y.z] - YYYY-MM-DD`, open a fresh empty `[Unreleased]`, and update the compare links.
4. Commit as `chore(release): x.y.z`.
5. Create an annotated tag: `git tag -a vx.y.z -m "vx.y.z"`. Push the tag only when asked.

A published tag is permanent: to correct a release, ship a new PATCH rather than moving or reusing the tag.

### Mobile apps

Mobile apps carry two numbers, and stores enforce both:

- **Version name** (`version` in `app.json`, `versionName` on Android, `CFBundleShortVersionString` on iOS): user-visible, follows SemVer as above.
- **Build number** (`versionCode` on Android, `CFBundleVersion` / `buildNumber` on iOS): an integer that increases on every build uploaded to a store, TestFlight, or internal track, including rebuilds of the same version. Stores reject a reused or lower number.
- Expo with EAS: when `eas.json` sets `"appVersionSource": "remote"` with `autoIncrement`, EAS owns the build number; leave it out of `app.json` edits.
- Expo OTA updates (EAS Update): `runtimeVersion` must change whenever the native layer changes (a native module added or upgraded, an SDK upgrade, permissions or plugins in `app.json`). JavaScript-only changes keep it. A wrong `runtimeVersion` sends an update to binaries that cannot run it and crashes the app. Follow the project's `runtimeVersion` policy (`appVersion`, `fingerprint`, ...) and call out in the hand-off when a change needs a new store build rather than an OTA update.

## Pull requests

- Title in Conventional Commit form.
- Description: what changed, why, how it was tested, and any risks or follow-ups. Screenshots for UI changes.
- Keep PRs small and focused; split large work into reviewable steps.
- Make sure lint, type check, and tests pass before asking for review.
