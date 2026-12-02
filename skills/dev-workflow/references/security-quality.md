# Security and Quality

What to check so changes do not introduce vulnerabilities or the issues static analysers (SonarQube, ESLint, Semgrep, etc.) flag. These are cheap to get right while writing and expensive to fix later.

The rules are grouped by the [OWASP Top 10:2025](https://owasp.org/Top10/2025/). For deeper or audit-level requirements, use [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) and the [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/).

## Secrets

- Read credentials, tokens, API keys, passwords, and private URLs from environment variables or a secret store; keep them out of code, tests, and docs.
- Keep `.env`, credential files, private keys, and local settings files out of git: check `.gitignore` covers them and provide a `.env.example` with placeholder values.
- Keep secrets out of logs, error messages, and terminal output. If you see a secret in a file, tell the user it is there without repeating it.
- Learn which variables exist from `.env.example` or the config schema; leave real `.env` files unread.
- Before hand-off, check the diff for committed secrets: key and token patterns (`git diff --cached -U0 | grep -nE "(api[_-]?key|secret|token|password)\s*[:=]"`), private key headers, and `.env` files staged by accident.
- Client-side code (browser, mobile bundle) is public. Anything shipped there is not secret, whatever the variable is called.

## OWASP Top 10:2025

### A01 Broken Access Control

- Check authorisation on the server for every protected action and every object: verify the caller may act on *this* record, not just that they are logged in (IDOR / BOLA). Hiding a button is not access control.
- Deny by default; grant by explicit role or ownership checks in one shared place (middleware, policy, guard).
- Accept only the fields a caller may set (allowlisted DTO/schema); never bind a request body straight onto a model (mass assignment).
- CORS: allowlist exact origins; never reflect the request origin together with credentials.
- State-changing requests authenticated by cookies need CSRF protection (`SameSite` cookies plus a CSRF token, or the framework's built-in guard).
- SSRF: fetch user-supplied URLs only after checking them against an allowlist of schemes and hosts, and block internal and metadata addresses (`127.0.0.0/8`, `10.0.0.0/8`, `169.254.169.254`, ...).
- Redirect only to allowlisted destinations or relative paths (open redirect).
- Paths: normalise any path built from input and check it stays inside the intended directory (path traversal).

### A02 Security Misconfiguration

- Production runs with debug off, generic error pages, and no default accounts, sample apps, or open admin panels.
- Send security headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, and `frame-ancestors` (or `X-Frame-Options`).
- Least privilege for service accounts, DB users, cloud IAM roles, and containers (non-root user).
- Keep cloud storage buckets, databases, and internal services private unless they are meant to be public.
- Set configuration per environment from env or config files; keep secure settings the default.

### A03 Software Supply Chain Failures

- Reach for the standard library and existing dependencies first.
- Before adding a package, confirm the exact name exists in the official registry. AI-suggested names can be hallucinated or typosquatted, and attackers register them ("slopsquatting").
- Choose packages that are actively maintained, widely used, and licence-compatible with the project.
- Use the project's package manager; keep the lockfile committed and in sync, and install from it in CI (`npm ci`, `pip install --require-hashes`, `--frozen-lockfile`).
- Pin CI actions to a full commit SHA and container base images to a digest or exact version, never a moving tag like `latest`, `main`, or `v4` (see `devops.md`).
- Run the ecosystem's audit when dependencies change and the tool is available (`npm audit` / `pnpm audit`, `pip-audit`, `composer audit`, `govulncheck`, `cargo audit`, `bundle audit`, `osv-scanner`), and mention findings on packages you touched. If no tool is installed, say so rather than installing one unasked.

### A04 Cryptographic Failures

- TLS for all traffic; keep certificate verification on.
- Passwords: a slow password hash (Argon2id, bcrypt, scrypt). Never plain text, MD5, SHA-1, or unsalted SHA-256.
- Encryption: vetted libraries and modern authenticated modes (AES-GCM, ChaCha20-Poly1305); never ECB, custom crypto, or hardcoded keys and IVs.
- Security-relevant randomness (tokens, IDs, OTPs, salts) comes from a crypto RNG (`crypto.randomUUID`, `crypto.getRandomValues`, `secrets`, `crypto/rand`), never `Math.random` or `random`.
- Encrypt sensitive data at rest when the platform allows; store and return only the personal data the feature needs.

### A05 Injection

- Treat all external input as untrusted: request bodies, query params, headers, cookies, files, env, third-party API responses.
- Validate shape and bounds at the boundary with a schema, and reject bad input rather than "fixing" it.
The rule behind every injection: input stays data and never becomes code, query syntax, or markup. Keep it in a parameter, argument array, or escaped context.

Per-class rules (SQL, NoSQL, shell, templates, deserialisation, XSS, XXE, CRLF, prototype pollution, ReDoS, CSV, GraphQL, uploads) and the sink search table are in `security-injection.md`: read it when the change builds queries, runs commands, renders HTML, parses files, or the diff contains any sink.

### A06 Insecure Design

- For features touching money, auth, or personal data, sketch a threat model before coding: the assets, who might attack them, the trust boundaries and entry points the feature adds, and what stops each abuse case.
- Rate-limit and add anti-automation to sensitive flows: login, signup, password reset, OTP, checkout, invites.
- Enforce business rules on the server (prices, quantities, limits, state transitions); treat every value from the client as a suggestion.
- Bound resource use: request body size, file upload size and type (checked by content, not extension), pagination limits, query depth, timeouts.

### A07 Authentication Failures

- Prefer the framework's or a proven provider's auth over a hand-rolled one.
- Sessions: regenerate the session ID on login, expire idle and absolute sessions, invalidate on logout and password change.
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict`, short expiry.
- JWT: verify signature and algorithm (reject `none`, pin the expected algorithm), check `exp`, `iss`, `aud`; keep access tokens short-lived and rotate refresh tokens.
- Login and reset return the same message whether or not the account exists; throttle failed attempts.
- Support MFA where the product handles sensitive data; check password length and breached-password lists rather than composition rules.

### A08 Software or Data Integrity Failures

- Verify the integrity of what you load and run: Subresource Integrity (`integrity=`) for third-party scripts, signature checks on updates and downloaded artefacts.
- Verify webhook signatures (HMAC with a constant-time compare) and reject stale timestamps.
- Never deserialise untrusted data into objects with behaviour; parse it as plain data with a schema.
- Protect CI/CD: least-privilege tokens, reviewed workflow changes, no secrets exposed to builds from forks.

### A09 Logging and Alerting Failures

- Log security events: logins and failures, access denials, permission and role changes, password and MFA changes, admin actions, input validation failures at scale.
- Each entry carries who, what, when, and from where, in structured form, without secrets, tokens, or personal data.
- Make failures visible: errors reach the error tracker or alerting, not only a local console.

### A10 Mishandling of Exceptional Conditions

- Fail closed: when an auth, permission, payment, or validation check errors, deny the action rather than continuing.
- Catch errors at a boundary that returns a safe, generic response; keep stack traces, SQL, and internal paths out of responses.
- Roll back partial work on failure (transactions, compensating actions) so an error never leaves data half-written.
- Handle timeouts, empty results, nulls, and unexpected types explicitly instead of letting them fall through to a default that grants access.

## Other OWASP lists by project type

Check the matching list when the change falls in its area:

- **REST/GraphQL APIs** — [OWASP API Security Top 10](https://owasp.org/API-Security/): object-level and function-level authorisation on every endpoint, response fields limited to what the caller may see (no over-fetching full models), rate limits and pagination caps, an inventory of deprecated endpoints and versions, and validation of data received from third-party APIs as strictly as user input.
- **Mobile apps** — [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/): tokens in the platform secure store (Keychain, Android Keystore, `expo-secure-store`), never in `AsyncStorage` or plain preferences; no API secrets in the bundle; HTTPS only, with certificate pinning for high-risk apps; validate deep links and intent data as untrusted input; request only the permissions the feature needs.
- **LLM features** — [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/): treat model output as untrusted input (escape before rendering, validate before executing or querying); assume prompt injection from any user or retrieved content; give tools and agents the least privilege and require confirmation for destructive actions; keep secrets and other users' data out of prompts; cap tokens, requests, and cost per user.

## Code smells static analysers flag

Avoid introducing these, and fix them in the lines you change; note others rather than fixing them unasked. Thresholds for splitting and extracting follow `code-standards.md` (split by reason to change, extract on the third copy):

- High cognitive complexity: deep nesting and many branches. Use early returns, and split by responsibility.
- Duplicated logic beyond the rule of three.
- Unused variables, imports, parameters, and dead code.
- Empty `catch` blocks or ignored promise rejections (floating promises).
- `==` instead of `===` in JS/TS; implicit type coercion.
- Mutating function parameters or shared state unexpectedly.
- Hardcoded IPs, URLs, or credentials.
- Missing `key` in rendered lists, or array index as key when the list can reorder (React).
- Nested ternaries that hurt readability.
- Overly broad `eslint-disable` / suppressions without a reason.

## Before hand-off

For any non-trivial change, run through quickly:

1. No secrets added; nothing sensitive logged.
2. Every new endpoint or action checks authorisation for the specific object.
3. New inputs validated; every injection sink in the diff checked against the table in `security-injection.md` and fed only parameters, allowlisted values, or sanitised content.
4. Errors fail closed and return nothing internal.
5. New dependencies verified to exist and audited.
6. Lint and type check clean on changed files.
7. No new duplication beyond the rule of three, and no deeply nested logic.
8. Tests cover the change, including the denied/invalid path, or you have said why not.
