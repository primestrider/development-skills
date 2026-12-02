# Code Standards

Stack-agnostic defaults. The project's existing conventions and lint config override everything here.

## Naming

- Names say what a thing is or does: `fetchUserOrders`, `isExpired`, `retryCount`. Avoid `data`, `info`, `temp`, `handle2`.
- Booleans read as questions: `isLoading`, `hasAccess`, `canEdit`.
- Functions are verbs, values are nouns.
- Use the casing the language and project use (camelCase, snake_case, PascalCase for types/components, UPPER_SNAKE for true constants).
- One term per concept. If the codebase says `customer`, do not introduce `client` for the same thing.

## Structure

- Keep related code together (feature/module folders) rather than splitting by file type across the tree, unless the project already does the latter.
- One main responsibility per file. Split a file when it has several unrelated reasons to change.
- Avoid circular imports. Shared code goes in a shared module, not imported sideways between features.
- No magic numbers or strings scattered around: name them as constants near where they are used, or in config.

## Functions and components

- Small and single-purpose. If you need "and" to describe it, consider splitting.
- Prefer early returns over deep nesting. More than ~3 levels of nesting is a signal to refactor.
- Keep parameter lists short; group related parameters into an object.
- Prefer pure functions for logic; keep side effects (I/O, state mutation) at the edges where they are easy to see and test.
- Do not duplicate logic. Extract on the second or third copy, not speculatively on the first.

## Typing

- In typed languages, type public boundaries precisely: function signatures, API responses, props.
- Avoid escape hatches (`any`, `as` casts, `# type: ignore`, `@ts-ignore`) unless there is no better option; then leave a one-line reason.
- Model "might be missing" explicitly (optional/nullable types) instead of assuming presence.
- Validate untrusted data at the boundary and derive types from the validated shape where the stack allows (e.g. schema libraries).

## Errors

- Handle errors where you can do something useful; otherwise let them propagate with context.
- Never swallow errors silently (`catch {}` with nothing inside). At minimum log or rethrow with context.
- User-facing errors are clear and do not leak internals (stack traces, SQL, file paths).
- Clean up resources (files, connections, subscriptions, timers) on both success and failure paths.

## Comments and docs

- Code shows *what*; comments explain *why* — intent, trade-offs, non-obvious constraints, links to issues.
- Do not delete or rewrite existing comments you were not asked to change.
- Update docs/README when you change behaviour, setup steps, or public APIs.

## Tests

- Test behaviour, not implementation details. A refactor that keeps behaviour should not break tests.
- One clear scenario per test, with a name that states the expectation.
- Cover the happy path, the main failure path, and edge cases that have bitten before (empty, null, boundaries).
- Keep tests deterministic: no reliance on real time, network, or test order. Mock at boundaries.
- Fixing a bug? Write a test that fails without the fix when the project has a test setup.

## Dependencies

- Prefer the standard library and existing dependencies before adding a new one.
- When adding one, choose maintained, widely used packages and match the project's package manager and lockfile.
