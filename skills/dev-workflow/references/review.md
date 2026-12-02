# Review

How to review a diff, your own before hand-off or someone else's on request. The goal is real defects with concrete failure scenarios, not style opinions.

## Scope

- Review the changed code: `git diff <base>...HEAD` for a branch, `git diff` / `git diff --staged` for work in progress.
- Read enough around each hunk (callers, types, tests) to judge it; a hunk alone hides most bugs.
- Judge against the request or spec (did it do what was asked, and only that), the project's conventions, `code-standards.md`, and `security-quality.md`.
- Leave formatting and anything the linter enforces to the tools.

## Bug hunt

Attack the change as if trying to make it fail. For every changed function, endpoint, and component, trace the data and ask:

- **Input**: empty, null/undefined, missing fields, very large, negative, zero, duplicates, Unicode and emoji, unexpected order or type?
- **Boundaries**: off-by-one, first/last page, exactly at a limit, empty collection?
- **Concurrency**: two requests at once, a retry, a double submit, a timeout halfway through a transaction?
- **Dependencies**: DB, network, or third-party API errors: caught, reported, and leaving no half-written state?
- **Assumptions**: unvalidated type or format, timezone and DST, locale, rounding of money and percentages?
- **Resources**: connections, file handles, listeners, timers, subscriptions released on every path? Unbounded growth?
- **State**: stale cache, stale UI after an error, navigation while loading, optimistic update not rolled back?
- **Security**: run the `security-quality.md` hand-off checklist, and the sink table in `security-injection.md` when the diff has sinks.

Prove each suspicion: write the concrete scenario, and where cheap, a failing test or reproduction command. Drop suspicions you cannot turn into a scenario.

## Findings format

```
### [SEVERITY] Short title
- Location: path/to/file.ext:line
- Failure scenario: concrete input/state → wrong result, crash, or exploit
- Evidence: reproduction command, failing test, or output
- Fix: suggested change
```

Severity:

| Level | Meaning |
| --- | --- |
| CRITICAL | exploitable security hole, data loss or corruption, outage of a core flow |
| HIGH | wrong result or crash in a common path; security weakness with a realistic attack |
| MEDIUM | bug in an edge case, missing validation or error handling with limited impact |
| LOW | minor bug or maintainability problem with a concrete cost |

Rules:

- Report only findings with a failure scenario. Order them by severity, highest first.
- No findings: say so, and list what was checked.
- Reviewing your own change: fix CRITICAL and HIGH before hand-off, fix MEDIUM when cheap, and list anything left open with its severity in the hand-off.
- Reviewing someone else's change: report findings; change their code only when asked.
