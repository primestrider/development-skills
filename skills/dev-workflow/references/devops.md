# DevOps

Defaults for containers, CI pipelines, environments, infrastructure, and operational setup. Follow the platform the project already uses; choosing a new platform, applying infrastructure, or deploying goes through "Stop and ask before" in `SKILL.md`. How releases roll out (blue-green, canary, flags) is in `deployment.md`.

## Containers

- Multi-stage builds: build in one stage, copy only the runtime artifacts into a minimal final image (slim, distroless, or alpine where compatible), with the base image pinned to a version or digest.
- Run as a non-root `USER`; make the filesystem read-only where the app allows.
- Order layers for caching: copy the lockfile and install dependencies before copying the source. Install from the lockfile (see A03 in `security-quality.md`).
- `.dockerignore` excludes `.git`, `node_modules`, build output, `.env*`, and local caches.
- No secrets in the image, `ENV`, or build `ARG`s; use build secrets (`RUN --mount=type=secret`) and inject runtime secrets from the environment.
- Use the exec form for `CMD`/`ENTRYPOINT` (`["node", "server.js"]`) so the process receives `SIGTERM` directly; one main process per container.
- Expose health checks the orchestrator can probe (see Runtime in `backend.md`).
- Scan images for known vulnerabilities in CI (Trivy, Grype, or the registry's scanner).

## Local development

- `docker compose` (or the project's equivalent) runs the same backing services as production (database, cache, queue) at the same major versions.
- One command sets the project up from a fresh clone; document it in the README.
- Seed data is scripted and fake; never a copy of production data.

## CI pipeline

- Order, failing fast: install (frozen lockfile, cached by lockfile hash) → format and lint → typecheck → unit tests → build → integration/e2e tests → security checks (dependency audit, secret scan, SAST, image scan) → publish the artifact tagged with the commit SHA.
- Run independent jobs in parallel; give every job a timeout.
- CI calls the same scripts developers run locally (`package.json` scripts, `Makefile` targets), so the logic lives in one place.
- Run on every pull request, and recommend making the checks required through branch protection (a repository setting the user controls).
- Quarantine and fix flaky tests; never hide them behind automatic retries.
- Check that migrations apply cleanly from an empty database (see Testing in `backend.md`).

## CI security

- Least-privilege tokens: in GitHub Actions set `permissions:` explicitly (default `contents: read`) and widen per job only as needed.
- Pin third-party actions to a full commit SHA.
- No secrets reach builds from forked pull requests; avoid `pull_request_target` with checkout of untrusted code.
- Authenticate to cloud providers with OIDC instead of long-lived access keys.
- Production deploys run from protected environments that require approval.
- Keep dependencies updated automatically (Dependabot, Renovate) with the normal CI checks on each update.

## Environments and configuration

- Keep dev, staging, and production as similar as possible: same artifact, same service versions, different config.
- Configuration comes from the environment and is validated at startup. `.env.example` lists every variable with its purpose and a placeholder value; real `.env` files stay out of git.
- Secrets live in a secret manager (cloud secret store, Vault, the platform's encrypted variables), are scoped per environment, and are rotatable without a code change. Never share credentials between environments.
- Staging uses anonymised or synthetic data.

## Infrastructure as code

- Infrastructure changes go through code (Terraform, OpenTofu, Pulumi, CloudFormation, or the platform's config files) and review, with the plan output attached to the review.
- State is remote and locked; nothing in production is changed by hand in a console.
- Tag resources with owner, environment, and cost centre; set budgets and alerts on spend.

## Operations setup

- Logs, metrics, and traces from every service reach the project's observability stack; the error tracker receives each release with its source maps or debug symbols, uploaded by CI.
- Every alert routes to someone who can act on it and links to a runbook or dashboard.
- External uptime checks cover the main user flows.
- Databases have automated backups and point-in-time recovery; restores are tested on a schedule, and the recovery point and time objectives are known.
