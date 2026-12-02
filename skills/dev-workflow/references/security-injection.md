# Injection

Detail for A05 in `security-quality.md`. The rule behind every injection: input stays data and never becomes code, query syntax, or markup.

## SQL injection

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

## NoSQL injection

- Reject operator objects where a scalar is expected: a login body `{"password": {"$ne": null}}` must fail validation. Parse with a schema that demands strings.
- Never pass input to `$where`, `$function`, `$accumulator`, or `mapReduce`.
- Redis: no user input in `EVAL` scripts or key patterns for `KEYS`/`SCAN` without escaping.

## Other injection classes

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

## Checking a diff for injection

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
