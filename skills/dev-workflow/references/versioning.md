# Versioning and Releases

How versions, changelogs, releases, and mobile build numbers are handled. The project's existing scheme and release tooling win. Commit format is in `git.md`.

[Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`. A scheme the project already uses (CalVer, a release tool's config) wins.

The bump follows from the commit type:

| Change | Bump |
| --- | --- |
| `BREAKING CHANGE` footer or `!` | MAJOR |
| `feat` | MINOR |
| `fix`, `perf` | PATCH |
| `revert` | the bump of the change it reverts |
| `refactor`, `docs`, `test`, `style`, `build`, `ci`, `chore` | none |

- Breaking means a consumer must change something: a removed or renamed public API, a changed signature or response shape, new required config, a non-backward-compatible migration, dropped runtime or platform support.
- Before `1.0.0`: breaking changes bump MINOR, features and fixes bump PATCH.
- Pre-releases carry a suffix: `1.5.0-beta.1`, `2.0.0-rc.1`.

## Applications vs packages

The manifest version (`version` in `package.json` and its equivalents) exists for publishing to a registry. How much versioning a project needs depends on what it is:

- **Published library or package**: SemVer in the manifest is mandatory. Everything in this section applies.
- **Application deployed continuously** (web frontend or backend shipped from `main` on every merge): the git commit SHA identifies a build. Expose it at runtime (a `/health` or `/version` endpoint, the app footer or about screen, the error tracker's release) and leave the manifest version alone. Mark Node apps `"private": true`. Release steps and bump statements below do not apply; add a changelog entry only if the project keeps a `CHANGELOG.md`.
- **Application with scheduled releases** (QA or UAT before production, release notes for users, clients or support referring to versions, rollbacks to a named version): tag releases `vx.y.z` and keep `CHANGELOG.md`. Updating the manifest version is optional; do it when the app displays its version.
- **Backend API contract**: version the contract separately from the package. Introduce a new API version (`/v2`, a version header) only for breaking changes to clients, and keep the old one until its clients have moved.

Follow whichever model the project already shows (existing tags, changelog, manifest history). Mobile apps always carry versions; see Mobile apps below.

## With every change

Record the change; leave version numbers in manifests as they are.

- `CHANGELOG.md` ([Keep a Changelog](https://keepachangelog.com) format): add a line under `## [Unreleased]` in the right group (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`). Write it for the people using the software, not as a commit log.
- Changesets (`.changeset/` exists): add a changeset with the right bump instead of editing the changelog.
- release-please or semantic-release: the commit message is the record, so its type and `!` must be exact.
- None of these: state the bump the change implies in the hand-off.

## Cutting a release

Only when the user asks for a release:

1. Find the last tag (`git describe --tags --abbrev=0`) and review `git log <tag>..HEAD`. The bump is the highest one any change since then requires.
2. Set the new version in every manifest that carries a maintained version (`package.json`, `pyproject.toml`, `Cargo.toml`, `build.gradle`, `app.json`, ...), using the ecosystem's command where one exists (`npm version <bump> --no-git-tag-version`, `poetry version <bump>`, `cargo set-version`). All manifests show the same version.
3. In `CHANGELOG.md`, rename `[Unreleased]` to `## [x.y.z] - YYYY-MM-DD`, open a fresh empty `[Unreleased]`, and update the compare links.
4. Commit as `chore(release): x.y.z`, with the version's changelog section as the body.
5. Create an annotated tag: `git tag -a vx.y.z -m "vx.y.z"`. Push the tag only when asked.

A published tag is permanent: to correct a release, ship a new PATCH rather than moving or reusing the tag.

## Mobile apps

Mobile apps carry two numbers, and stores enforce both:

- **Version name** (`version` in `app.json`, `versionName` on Android, `CFBundleShortVersionString` on iOS): user-visible, follows SemVer as above.
- **Build number** (`versionCode` on Android, `CFBundleVersion` / `buildNumber` on iOS): increases on every build uploaded to a store, TestFlight, or internal track, including rebuilds of the same version. Android's `versionCode` must always increase across all versions; iOS requires each build number to be unique and higher than the last within the same version string. Keeping both monotonically increasing satisfies both.
- Expo with EAS: when `eas.json` sets `"appVersionSource": "remote"` with `autoIncrement`, EAS owns the build number; leave it out of `app.json` edits.
- Expo OTA updates (EAS Update): `runtimeVersion` must change whenever the native layer changes (a native module added or upgraded, an SDK upgrade, permissions or plugins in `app.json`). JavaScript-only changes keep it. A wrong `runtimeVersion` sends an update to binaries that cannot run it and crashes the app. Follow the project's `runtimeVersion` policy (`appVersion`, `fingerprint`, ...) and call out in the hand-off when a change needs a new store build rather than an OTA update.
