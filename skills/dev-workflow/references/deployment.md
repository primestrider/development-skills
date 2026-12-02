# Deployment, Feature Flags, and Experiments

How to ship changes safely: deployment strategies (rolling, blue-green, canary), feature flags, A/B testing, and rollback. Follow the platform and tooling the project already uses; choosing a new one, and any deploy to a shared or production environment, goes through "Stop and ask before" in `SKILL.md`.

## Principles

- **Deploy is not release.** Ship code dark behind a flag, then release by turning the flag on. Rolling back a feature becomes a flag flip, not a redeploy.
- **Every deploy is reversible in minutes**, with the rollback written down before the deploy starts.
- **Old and new versions run side by side** during every strategy below. Database schema, API contracts, event and message formats, cache entries, and stored sessions must work with both versions at once (expand/contract in `backend-database.md`).
- **Build once, promote everywhere.** One immutable artifact (image or bundle tagged with the commit SHA) moves from staging to production; environments differ only in config.

## Deployment strategies

| Strategy | How it works | Use when | Rollback |
| --- | --- | --- | --- |
| Rolling | replace instances a few at a time | default for stateless services | redeploy the previous artifact |
| Blue-green | run a full second environment, switch all traffic at once | you need instant, all-or-nothing switch and rollback | switch traffic back |
| Canary | send a small share of traffic to the new version, widen in steps | risky or high-traffic changes | route the canary share back to 0 % |
| Recreate | stop old, start new | only when versions cannot coexist and downtime is accepted | redeploy the previous artifact |

### Rolling

- Readiness probes gate each new instance; set `maxUnavailable` / `maxSurge` (or the platform's equivalent) so capacity never drops below what traffic needs.
- Graceful shutdown on the old instances (see Runtime in `backend.md`).

### Blue-green

1. Blue serves production. Deploy the new version to the idle green environment, identical in size and config.
2. Run smoke tests against green directly (internal URL or header-based routing).
3. Switch traffic at the load balancer or router. Avoid switching by DNS alone: cached TTLs keep sending users to blue.
4. Watch the post-deploy checks below. Keep blue running and warm for the rollback window.
5. After the window, blue becomes the idle environment for the next deploy.

Blue-green specifics:

- Both environments share the database, so every migration must be backward compatible; destructive schema changes wait for a later release.
- Sessions, uploads, and locks live in shared stores, so switching does not log users out.
- Background workers, consumers, and cron jobs run in only one environment at a time, or are idempotent and safe to run in both.
- Drain in-flight requests and long-lived connections (WebSockets) on the old side before shutting it down.

### Canary

- Step the traffic share, e.g. 1 % → 5 % → 25 % → 50 % → 100 %, holding each step long enough to see real traffic.
- Gate every step on the canary's metrics compared with the stable version: error rate, p95/p99 latency, saturation, and one or two business metrics (sign-ups, checkouts).
- Automate the analysis and rollback when the platform supports it (Argo Rollouts, Flagger, cloud-native canary releases).
- Pin a user to one version for the session (sticky routing) when the versions behave visibly differently.

### Frontend and static assets

- Fingerprint asset filenames (`app.3f9a1c.js`) and cache them for a long time; serve the HTML entry point with `no-cache`.
- Upload new assets before switching the HTML, and keep the previous version's assets available, so users mid-session do not hit missing chunks.
- Handle chunk-load failures by reloading once onto the new version.

## Before and after each deploy

Before:

- CI is green on the exact commit being deployed, and the artifact is the one CI built.
- Expand migrations have run before the code that needs them.
- The rollback steps and the triggers for using them are written down (e.g. error rate above 2× baseline for 5 minutes, p95 above target, failing smoke test).
- Risky deploys happen when people can watch them, not at the end of the day or before a weekend, unless rollback is automatic.

After:

- Smoke-test the critical paths right after traffic moves: login, the main read, the main write, payment if any.
- Watch dashboards and the error tracker against the pre-deploy baseline for a set window (e.g. 15–30 minutes).
- Roll back on the first trigger; investigate afterwards. Roll back code and flags, never data: database changes are fixed forward.
- Record what was deployed, when, and by whom (the release in the error tracker, a deploy log, or the CI run).

## Feature flags

- Put incomplete, risky, or gradually released features behind a flag that defaults to off.
- Use the project's flag system (LaunchDarkly, Unleash, GrowthBook, Flagsmith, ConfigCat, or an OpenFeature provider). If there is none, propose one before scattering environment-variable flags.
- Know the flag's kind, since each has a different lifetime:

  | Kind | Purpose | Lifetime |
  | --- | --- | --- |
  | Release | hide unfinished work, roll out gradually | days to weeks, then remove |
  | Experiment | A/B test variants | the length of the experiment, then remove |
  | Ops / kill switch | turn off an expensive or failing feature or dependency | long-lived, documented |
  | Permission / entitlement | plan or role-based access | long-lived, part of the product model |

- Evaluate flags that guard security, billing, or data access on the server. Client-side flags are visible and can be tampered with.
- Flag evaluation is fast (local SDK cache) and falls back to a safe default when the flag service is unreachable.
- Test both paths of every flag while it exists.
- Each release or experiment flag has an owner and a removal date. After it reaches 100 % or the experiment ends, delete the flag and the dead branch in a follow-up change; stale flags are tech debt and a source of bugs.
- Keep flag checks at one entry point per feature rather than scattered through the code.

## A/B testing and experiments

A canary asks "is this deploy safe?"; an A/B test asks "is this variant better?". Use the right one.

Before starting:

- Write the hypothesis, the one primary metric, and guardrail metrics that must not get worse (errors, latency, revenue, churn, unsubscribes).
- Set the minimum effect worth detecting and compute the sample size and duration from it. Run whole weekly cycles to cover weekday/weekend behaviour.

Assignment:

- Randomise on a stable unit, usually the user or account ID, not the session or request, so a person sees the same variant across sessions and devices.
- Assign deterministically (hash of experiment key + unit ID) on the server or in the flag SDK, so assignment is reproducible and consistent across services.
- Log an exposure event when the user actually sees the variant, not when they are assigned; analyse only exposed users.
- Keep experiments that touch the same surface mutually exclusive, or account for the interaction.

Running and analysing:

- Check for sample ratio mismatch (e.g. a planned 50/50 split arriving as 46/54) before trusting results; it means assignment or logging is broken.
- Do not stop early on a promising result unless the analysis uses a sequential method built for it; peeking inflates false positives.
- Report effect size with a confidence interval, not only a p-value; segment analysis is exploratory, not proof.
- Experiments respect user consent and privacy, and no variant may weaken security or accessibility.

Afterwards:

- Ship the winner to everyone, remove the losing code and the experiment flag, and record the result (hypothesis, outcome, decision) where the team keeps them.

## Mobile releases

- Use staged rollouts in the stores (Google Play staged rollout percentages, App Store phased release) and halt on rising crash or ANR rates.
- OTA updates (EAS Update or similar): publish to a channel, roll out by percentage when available, and roll back by republishing the previous update. Only JavaScript and asset changes ship OTA; native changes need a store build (see `runtimeVersion` in `versioning.md`).
- Keep a remote kill switch for risky features and a minimum supported app version, so a broken old build can be forced to update.
