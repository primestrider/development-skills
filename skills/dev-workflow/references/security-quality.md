# Security and Quality

What to check so changes do not introduce vulnerabilities or the issues static analysers (SonarQube for IDE, ESLint, etc.) flag. These are cheap to get right while writing and expensive to fix later.

## Secrets

- Never hardcode credentials, tokens, API keys, passwords, or private URLs in code, tests, or docs. Read them from environment variables or a secret store.
- Do not commit `.env`, credential files, private keys, or local settings files. Check `.gitignore` covers them; provide a `.env.example` with placeholder values instead.
- Do not print secrets in logs, error messages, or terminal output. If you see a secret in a file, do not repeat it back; tell the user it is there.
- Client-side code (browser, mobile bundle) is public. Anything shipped there is not secret, whatever the variable is called.

## Input and output

- Treat all external input as untrusted: request bodies, query params, headers, files, env, third-party API responses.
- Validate shape and bounds at the boundary (schema validation), and reject rather than "fix" bad input.
- Injection: use parameterised queries / ORM bindings, never string-concatenated SQL. Do not pass user input to shell commands, `eval`, `new Function`, or dynamic `require`/`import`.
- XSS: rely on the framework's escaping; avoid raw HTML sinks (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`) unless the content is sanitised.
- Paths: never build filesystem paths from user input without normalising and checking they stay inside the intended directory.
- Redirects and URLs: validate against an allowlist before redirecting or fetching user-supplied URLs (open redirect, SSRF).

## Auth and data

- Check authorisation on the server for every protected action; hiding a button is not access control.
- Store passwords only with a proper password hash (bcrypt/argon2), never plain or with fast hashes.
- Use secure defaults for cookies and tokens (HttpOnly, Secure, SameSite; short expiry).
- Do not log personal data or tokens.

## Dependencies

- Add dependencies deliberately; prefer maintained packages with wide use.
- Keep the lockfile committed and in sync.
- When an audit tool (`npm audit`, `pip-audit`, etc.) reports issues on packages you touched, mention them.

## Code smells static analysers flag

Avoid introducing these; fix them in code you are already changing:

- High cognitive complexity: long functions with deep nesting and many branches. Split and use early returns.
- Duplicated blocks of logic. Extract a shared function.
- Unused variables, imports, parameters, and dead code.
- Empty `catch` blocks or ignored promise rejections (floating promises).
- `==` instead of `===` in JS/TS; implicit type coercion.
- Mutating function parameters or shared state unexpectedly.
- Hardcoded IPs, URLs, or credentials.
- Weak randomness (`Math.random`) for anything security-related; use a crypto RNG.
- Weak crypto (MD5/SHA1 for security, ECB mode, disabled TLS verification).
- Missing `key` in rendered lists, or array index as key when the list can reorder (React).
- Nested ternaries that hurt readability.
- Overly broad `eslint-disable` / suppressions without a reason.

## Before hand-off

For any non-trivial change, run through quickly:

1. No secrets added; nothing sensitive logged.
2. New inputs validated; no injection sinks fed by user data.
3. Lint and type check clean on changed files.
4. No new duplication or deeply nested logic.
5. Tests cover the change, or you have said why not.
