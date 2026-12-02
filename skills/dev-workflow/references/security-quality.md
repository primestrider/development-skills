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

**SQL injection**

- Parameterised queries or ORM bindings for every value, in every query, including ones that "only take an ID".

  ```ts
  // Vulnerable: input becomes SQL
  db.query(`SELECT * FROM users WHERE email = '${email}'`);
  // Safe: input is a bound parameter
  db.query("SELECT * FROM users WHERE email = $1", [email]);
  ```

  ```python
  cur.execute("SELECT * FROM users WHERE email = %s", (email,))  # safe
  cur.execute(f"SELECT * FROM users WHERE email = '{email}'")    # vulnerable
  ```

- Identifiers cannot be parameterised (table and column names, `ORDER BY` field, sort direction). Map input to a fixed allowlist: `{"name": "u.name", "date": "u.created_at"}[sort]`, rejecting anything else.
- ORM escape hatches are raw SQL: `$queryRawUnsafe`/`$executeRawUnsafe` (Prisma), `sequelize.literal` and `query` with replacements built by hand, `.raw()`/`.extra()`/`RawSQL` (Django), `text()` with f-strings (SQLAlchemy), `whereRaw`/`DB::raw` (Laravel), `createNativeQuery` with concatenation (JPA). Use their parameterised forms (`$queryRaw` tagged template, `:name` binds).
- `LIKE` patterns: bind the value and escape `%` and `_` when the user's text should match literally.
- `IN (...)` lists: generate one placeholder per item, never join values into the string.
- Second-order injection: data read back from your own database is still untrusted when it goes into another query.
- Stored procedures that build dynamic SQL inside need the same parameterisation (`sp_executesql` with parameters, `EXECUTE ... USING`).
- The DB user the app connects with has only the privileges the app needs (no `DROP`, no superuser).

**NoSQL injection**

- Reject operator objects where a scalar is expected: a login body `{"password": {"$ne": null}}` must fail validation. Parse with a schema that demands strings.
- Never pass input to `$where`, `$function`, `$accumulator`, or `mapReduce`.
- Redis: no user input in `EVAL` scripts or key patterns for `KEYS`/`SCAN` without escaping.

**Other injection classes**

- OS command: avoid the shell; pass an argument array (`execFile`, `spawn` without `shell: true`, `subprocess.run([...])`, `exec.Command(name, args...)`). Put `--` before user-supplied arguments so they cannot become flags.
- Code: no input into `eval`, `new Function`, `setTimeout(string)`, `vm`, dynamic `require`/`import`, reflection that picks classes or methods by name.
- Template injection (SSTI): render user text as template *data*, never compile it as a template (Jinja2, Handlebars, EJS, Twig, Thymeleaf).
- Unsafe deserialisation: no `pickle`, `yaml.load` (use `yaml.safe_load`), Java/.NET native serialisation, or `unserialize` (PHP) on untrusted data.
- XSS: rely on the framework's escaping; raw HTML sinks (`dangerouslySetInnerHTML`, `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `v-html`, `{@html}`, `[innerHTML]`, `|safe`, `{!! !!}`) only with content sanitised by a maintained sanitiser (DOMPurify). Validate URL schemes in `href`/`src` (allow `http:`, `https:`, `mailto:`; block `javascript:` and `data:`). Rendering user Markdown needs a sanitising renderer.
- XML: disable external entities and DTDs (XXE) in XML parsers; use `defusedxml` in Python.
- LDAP and XPath: escape input with the library's escaping function or use parameterised APIs.
- Header and email injection (CRLF): strip `\r` and `\n` from input placed in HTTP headers, cookies, redirect URLs, and email headers.
- Log injection: encode newlines and control characters in input written to logs.
- Prototype pollution (JS): never deep-merge or assign untrusted keys onto objects without blocking `__proto__`, `constructor`, and `prototype`; prefer `Map` or `Object.create(null)` for user-keyed data.
- ReDoS: no user-supplied regular expressions; avoid nested quantifiers like `(a+)+` on untrusted input, or use a linear-time engine (RE2).
- CSV/spreadsheet formula injection: in exported cells, prefix values starting with `=`, `+`, `-`, `@`, tab, or carriage return with `'`.
- GraphQL: limit query depth, complexity, and batch size; disable introspection in production when the API is not public.
- File uploads and archives: generate stored file names yourself, check that extracted archive entries stay inside the target directory (zip slip), and serve uploads from a separate origin or with `Content-Disposition: attachment`.

**Checking a diff for injection**

Before hand-off, search the changed files for sinks and confirm each one receives only parameters, allowlisted values, or sanitised content:

| Area | Search for |
| --- | --- |
| SQL | template literals or f-strings/`format`/`+` next to `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `WHERE`, `ORDER BY`; `Raw`, `raw(`, `Unsafe`, `literal(`, `extra(`, `text(` |
| NoSQL | `$where`, `$function`, request bodies passed straight into `find`/`update` filters |
| Shell | `exec(`, `execSync`, `shell: true`, `os.system`, `subprocess` with `shell=True`, `Runtime.exec`, backticks in Ruby/Perl/PHP |
| Code | `eval(`, `new Function`, `vm.run`, `pickle.load`, `yaml.load(`, `unserialize(`, `ObjectInputStream` |
| HTML | `dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `{@html`, `\|safe`, `{!!`, `bypassSecurityTrust` |
| Paths | `path.join`/`os.path.join`/`readFile`/`open(` with request data |

Run the project's SAST tools (Semgrep, SonarQube, CodeQL, Bandit, `eslint-plugin-security`) when they are configured, and report findings on changed code.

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
3. New inputs validated; every injection sink in the diff checked against the A05 table and fed only parameters, allowlisted values, or sanitised content.
4. Errors fail closed and return nothing internal.
5. New dependencies verified to exist and audited.
6. Lint and type check clean on changed files.
7. No new duplication beyond the rule of three, and no deeply nested logic.
8. Tests cover the change, including the denied/invalid path, or you have said why not.
