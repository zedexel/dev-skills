---
name: frappe-debugging
description: >- 
   Debugging playbook for Frappe apps: diagnose missing/wrong values and API behaviour from data 
   first (query the database through bench Python, inspect the record and tabVersion history, 
   then run the endpoint query/helpers with the real ids). 
   Use when investigating a missing or incorrect value, an endpoint response, 
   a doctype/token/log row, or querying the local database.
---

# Frappe debugging

Data-first playbook for any Frappe app. Project-specific bench rules (core isolation,
which sites may be touched, test-site rules) live in the project's own docs (e.g. `AGENTS.md`).

## Data before code

Most "why is X missing / wrong / not showing" reports are data, or one filter in a query — not
a logic bug. Spend time and tokens in this order:

1. **Check your own tool list first.** A compacted summary, an earlier turn, or a note saying
   "no terminal" is not evidence. Look at the current tools and call the tool. A stale summary
   once claimed the terminal was unavailable; the terminal was there, and the first DB query
   answered in one call what many file reads had only guessed at.
2. **Query the concrete record before reading code.** Fetch the row the user is talking about
   (record, order, user, token), its filter columns and links, and the document in the
   failing request. Then run the endpoint's actual SQL and helper with those exact values,
   printing the intermediate result set and each Python filter's inputs. If you have read
   two files and still only have hypotheses, stop and query the database.
3. **Check the user's edit trail.** `tabVersion` shows exactly which fields changed and their
   old -> new values:
   `SELECT creation, owner, data FROM tabVersion WHERE ref_doctype=%s AND docname=%s ORDER BY creation DESC`.
   "I updated it" often means a different field than the one filtering the result (e.g. a
   link field still set while the filtering field stayed set), or the save did not persist.
   Compare the row's `modified` / `modified_by` with the claim instead of arguing.
4. **Frappe stores empty Link fields as `''`, not `NULL`.** A SQL filter `(col IS NULL OR col = %s)` silently drops rows whose Link was cleared in the Desk form (stored as empty string). Use `IFNULL(col, '') = '' OR col = %s`; reproduce the form-cleared case in tests with `frappe.db.set_value(..., '')` since a fresh doc insert stores NULL.
5. **Name the exact condition and its values before proposing a cause.** Quote the filter
   clause and the column values that fail it. A hypothesis not tested against the data is not
   a finding. Do not trust a field's meaning from its name until checked: standard and custom
   fields are easy to conflate.
6. **Re-query after the user says they fixed it.** Confirm the row changed; if it did not,
   report the observed values and the Version history instead of repeating the old answer.
7. **Stop conditions.** Once a query proves the cause, report it and stop — do not keep
   chasing adjacent hypotheses. If a query contradicts your explanation, state the corrected
   cause once and move on; do not re-investigate the old one. One hypothesis per query; if
   two queries leave it unsupported, discard it. At the point where the cause is proven,
   propose the fix — do not run a second round of confirmation queries.

## Reading the local MariaDB

Two failures are guaranteed if you improvise, so follow the recipe instead:

1. **The sandbox cannot open a local socket.** Any DB read needs the loopback network grant.
   Request `allow_all_hosts: true` (or `unsandboxed: true`) with a one-line reason ("read-only
   query of the local site MariaDB"); both work for TCP to 127.0.0.1. Sandboxed, pymysql fails
   with `(2003, "Can't connect to MySQL server on '127.0.0.1' ([Errno 1] Operation not
   permitted)")` — that is the sandbox, not a dead DB.
2. **Run it with the working directory set to `<bench>/sites`, never the bench root.**
   Frappe opens log files at the relative path `../logs/<name>.log`, so from the bench root
   that resolves outside the bench and `frappe.init` dies with
   `FileNotFoundError: .../logs/database.log` (the path in the error looks nonsensical —
   that is the tell). Set the terminal tool's workdir to `sites/`; do not `cd` inside the
   command.

```sh
# working directory: <bench>/sites
../env/bin/python - <<'PY'
import frappe

frappe.init(site="<site>", sites_path=".")  # relative "." is correct from sites/
frappe.connect()  # optional; frappe.db connects lazily

rows = frappe.db.sql(
    "select name, `user`, status, creation, expiration_time from `tabOAuth Bearer Token` where `user` like %s",
    ("%<value>%",),
    as_dict=True,
)
for r in rows:
    print(r)
PY
```

- `site=` is a folder name from `ls sites`. `sites_path` stays `"."`; an absolute
  `sites_path` does not save you if the working directory is wrong. No env var is needed.
- Parameterise values with `%s`; never format or concatenate them into the SQL.
- Import the app's own helpers instead of re-deriving joins — e.g. a helper that goes from a
  phone number to a User, which is the step that usually goes wrong first.
- Check the row's `modified`, `modified_by` and `tabVersion` history alongside its data.
- **Reads only.** `set_value`, `insert`, `delete`, and anything that commits change live
  data; ask the user first, and keep experiments on the test site. Reads on a dev site are fine.
- Interpret config values, don't guess: `frappe.conf.get("session_expiry")` returning `None`
  means "Frappe's default applies", not "no expiry". `get_expiry_in_seconds()` gives the
  number the code actually uses. Direct-client credentials, if you need them, are in
  `sites/<site>/site_config.json`.

## Evolving this skill

This file is living memory. Every session that teaches a generic, reusable debugging lesson
updates it before finishing:

- If the lesson is a rule, encode it in the relevant section (imperative, short) and delete
  any duplicate log entry.
- Project-specific cases belong in the project's debugging log, not here.
- Merge duplicates and delete obsolete entries. Do not grow this file with narrative: it is
  loaded in full on every task.
