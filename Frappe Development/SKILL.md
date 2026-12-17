---
name: frappe-debugging
description: >- 
  How to run and change Frappe apps with Pilot: 
  migrate/test commands and the few non-obvious code rules. 
  Use before changing Frappe code or running Frappe commands.
---

# Frappe app development

Run Frappe commands through Pilot, always with an explicit `--site`. Run tests only on a
dedicated test site, never a working site; the project's own rules name that site.

## Run and verify

```sh
pilot frappe --site <test-site> migrate
pilot frappe --site <test-site> set-config allow_tests true
pilot frappe --site <test-site> run-tests --doctype "My DocType"
```

- Work in the bench the checkout already uses; leave other benches alone.
- If the bench/Redis isn't running, start it in the foreground: `pilot start` (bench with
  several apps) or `pilot dev start` (standalone checkout). `pilot stop` stops that bench only.
- Tests: subclass `IntegrationTestCase` from `frappe.tests` — it runs against the real database
  and rolls back after each test, so write tests without mocks. Report the exact command you ran.

## Code rules

- Give every `@frappe.whitelist` `methods=[...]` and a type hint on every parameter. GET requests
  do not commit, and hints are how Frappe validates arguments.
- `frappe.qb.get_query` defaults to `ignore_permissions=True`. Pass `False` in user-facing code.
- A `has_permission` hook must return `True` or `False`. Frappe treats `None` as a denial, so
  return `True` for users the hook does not restrict.

## Optional: Semgrep scan

Scan changed files with Frappe's rules (type hints, guest access, SQL injection, manual commits,
translations):

```sh
R=/tmp/frappe-semgrep-rules
git -C $R pull -q 2>/dev/null || git clone -q --depth 1 https://github.com/frappe/semgrep-rules.git $R
uvx semgrep scan --config $R/rules <files you changed>
```

Fix findings on the lines you changed; report older findings without fixing them. A clean scan
does not cover the `get_query` and `has_permission` rules above.
