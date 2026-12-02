# Code Standards

Language-agnostic defaults for clean, maintainable code. The project's conventions, linter, and formatter override everything here. Each rule is phrased as a principle, so apply it through the idiom of the language in front of you.

## Naming

- Name by intent: `fetchUserOrders`, `isExpired`, `retryCount`. If no honest name comes, the design is murky: fix the design, not the name.
- Booleans read as questions (`isLoading`, `hasAccess`, `canEdit`). Functions are verbs, values are nouns.
- Use the language's casing idiom (camelCase, snake_case, PascalCase for types, UPPER_SNAKE for true constants).
- Name length scales with scope: `i` in a three-line loop, `pendingInvoiceIds` across a module.
- One term per domain concept (ubiquitous language). If the repo has a `GLOSSARY.md`, use its terms.

## Design: deep modules

A module is anything with an interface: a function, class, file, or package.

- Build **deep modules**: a small, simple interface hiding substantial behaviour. The interface is everything a caller must know (signature, invariants, error modes, ordering, performance), so keep all of it small.
- Pull complexity down: the module handles the hard cases and picks sensible defaults, so callers stay simple.
- Split by reason to change (cohesion), not by line count. One coherent 60-line function beats five tiny ones that must be read together.
- Deletion test: if deleting a module just moves its body unchanged into its callers, it was a pass-through. Inline it.
- Add an abstraction (interface, seam) when two implementations exist; a test fake counts as one. With one implementation, use the concrete thing.
- Prefer composition over inheritance.
- Inject dependencies with side effects (I/O clients, clock, randomness) instead of constructing them inside logic.

## Structure

- Organise by feature or domain; co-locate code that changes together.
- **Functional core, imperative shell**: pure decision logic in the middle, I/O and side effects at the edges.
- Dependencies point inward: domain logic imports no framework, DB, or HTTP code. Keep the import graph acyclic.
- Give magic values a named constant near their use, or put them in config.
- Read config and environment once at startup, validate it, and fail fast when it is wrong.

## Control flow

- Guard clauses and early returns; keep nesting at three levels or fewer.
- Prefer plain, readable code over clever code: one idea per line, `if`/`else` over nested ternaries.
- Handle every variant exhaustively, with the compiler checking it where possible (`never` checks, `match`, sealed classes, a `default` that throws).
- Keep parameter lists short; values that always travel together become one type.

## Data and state

- Immutable by default (`const`, `final`, `readonly`, `val`, frozen records). Mutate only local state you own; treat arguments as read-only.
- Give each piece of state a single owner; keep shared mutable state to a minimum.
- Derive, don't store: compute values from the source of truth instead of keeping copies that drift.
- Give domain concepts their own types (`Email`, `UserId`, `Money`) where mixing them up would be a bug.
- Money: integer minor units or a decimal type. Time: store UTC instants, keep the timezone explicit, convert to local only for display.

## Types and boundaries

- **Parse, don't validate**: at every boundary (HTTP, CLI, files, env, DB rows, third-party APIs) parse untrusted data with a schema into a typed value. Inside the boundary, trust the type.
- **Make illegal states unrepresentable**: tagged/discriminated unions and enums over combinations of booleans and optional fields.
- Model absence explicitly (optional, nullable, `Maybe`) and handle it where the value is used.
- Use the strictest type-checking the project allows (TS `strict`, mypy/pyright strict, Kotlin null safety, compiler warnings as errors). In dynamic languages, type-hint public functions.
- Escape hatches (`any`, unchecked casts, `# type: ignore`, `unsafe`, suppression annotations) need a one-line reason. Reach first for an unknown/top type plus narrowing.

## Errors

- Programmer errors (broken invariants, impossible states): fail fast with an assertion or throw.
- Expected failures (not found, invalid input, network down) are part of the interface: model them with the language's idiom (typed errors, `Result`/`Either`, error return values).
- Handle an error where you can act on it; otherwise propagate it with context and the original cause chained (`raise ... from e`, `new Error(msg, { cause })`, `fmt.Errorf("...: %w", err)`).
- Every `catch` handles, translates, or rethrows with context. Log an error once, at the layer that handles it.
- User-facing messages are clear and actionable, and keep internals (stack traces, SQL, file paths) out.
- Release resources on every path: `finally`, `with`, `using`, `defer`, RAII.

## Async and concurrency

- Await every async call, or detach it deliberately with its own error handling.
- Give every network and I/O call a timeout. Long operations accept cancellation (`AbortSignal`, `context.Context`, `CancellationToken`, structured concurrency).
- Retry only idempotent operations, with exponential backoff, jitter, and a cap.
- Run independent work concurrently; bound the concurrency of large fan-outs.
- Prefer immutable data and message passing for shared state; otherwise lock with the narrowest scope. Check-then-act on shared resources (DB rows, files) needs an atomic operation, a transaction, or a unique constraint.

## Logging and observability

- Structured logs (key-value or JSON) with a level and a correlation/request id.
- Log what operators need: decisions, failures, calls to external systems, with enough context to debug.
- Use the project's tracing and metrics setup (e.g. OpenTelemetry) when one exists.
- Report unexpected errors to the project's error tracker (Sentry or similar) when its SDK is installed, with release and environment set.
- Secrets and personal data stay out of logs (see `security-quality.md`).

## Simplicity

- Build what was asked (YAGNI): no speculative parameters, hooks, flags, or config.
- Duplication: extract on the third copy (rule of three). Duplication is cheaper than the wrong abstraction.
- Delete dead code and commented-out code; version control keeps the history.
- Style belongs to the formatter and linter. Leave lines you are not changing as they are.
- Check library APIs against the installed version's docs or source, not memory.

## Comments and docs

- Code shows *what*; comments explain *why*: intent, trade-offs, non-obvious constraints, links to issues.
- Keep existing comments you were not asked to change.
- Update the README and docs when behaviour, setup steps, or public APIs change. Record hard-to-reverse decisions as ADRs when the project keeps them.

### Doc comments

Every function, method, class, interface, type, enum, React/Vue component, hook, and exported constant you write or change gets a doc comment in the language's standard format:

| Language | Format |
| --- | --- |
| JavaScript / TypeScript | JSDoc / TSDoc `/** ... */` |
| Python | docstring (PEP 257; Google style unless the project uses another) |
| Go | `// Name ...` comment starting with the identifier |
| Rust | `///` (items), `//!` (modules) |
| Java / Kotlin | Javadoc / KDoc `/** ... */` |
| C# | XML doc comments `///` |
| PHP | PHPDoc `/** ... */` |
| Dart | `///` |
| Swift | `///` (Markdown) |

Content:

- First line: one sentence saying what it does or represents, in the imperative or third person per the language's convention.
- Then, when they apply: each parameter's meaning and constraints, the return value, errors or exceptions thrown, side effects (I/O, mutation, network), and non-obvious edge cases.
- Add a short usage example (`@example`, `Examples:`) for public APIs whose usage is not obvious from the signature.
- Mark deprecations with the standard tag (`@deprecated` and what to use instead).
- Describe meaning, not type: in typed code (TypeScript, Go, Rust, typed Python) the signature carries the types, so write `@param userId - ID of the account to suspend`, not `@param {string} userId`. In plain JavaScript, include JSDoc types (`@param {string} userId`) so editors and `checkJs` can use them.
- Small private helpers get the one-line summary only.
- When code changes, update its doc comment in the same edit so the two never disagree.

Example (TypeScript):

```ts
/**
 * Suspend a user account and revoke its active sessions.
 *
 * @param userId - ID of the account to suspend.
 * @param reason - Shown to the user and stored in the audit log.
 * @returns The suspended account.
 * @throws {NotFoundError} When no account has this ID.
 */
export async function suspendUser(userId: UserId, reason: string): Promise<User> {
```

## Tests

- Test behaviour through the public interface. A refactor that keeps behaviour keeps the tests green.
- Prefer tests that run real code paths; replace only system boundaries (network, clock, randomness, third-party services), and prefer fakes over mocks.
- One scenario per test, named after the expected behaviour, laid out as arrange–act–assert.
- Expected values come from an independent source (a literal, the spec, a worked example), never recomputed the way the code computes them.
- Cover the happy path, the main failure path, and edges: empty, null, boundaries, duplicates, Unicode, time zones.
- Keep tests deterministic: injected clock and seed, no real network, independent of order.
- Fixing a bug: write the test that fails without the fix first.
- Property-based tests for pure logic with a wide input space (parsers, serialisers, calculations). Snapshot tests only for small, stable, reviewed output.

## Dependencies

Follow `security-quality.md` before adding or upgrading any dependency.

## Sources

The principles above come from: John Ousterhout, *A Philosophy of Software Design* (deep modules); Martin Fowler, *Refactoring* (code smells, rule of three); Gary Bernhardt, "Functional Core, Imperative Shell"; Alexis King, "Parse, don't validate"; Yaron Minsky, "make illegal states unrepresentable"; Eric Evans, *Domain-Driven Design* (ubiquitous language); Sandi Metz, "The Wrong Abstraction"; Kent Beck and Kent C. Dodds (testing behaviour, mostly integration tests); Michael Feathers (seams).
