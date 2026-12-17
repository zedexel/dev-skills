---
name: frappe-project-learnings
description: >- 
  Project-specific rules for this Frappe bench, learned the hard way. 
  Load together with frappe-app-dev and let this one win on conflicts: 
  core apps (frappe, erpnext) are read-only, customer code lives only in the customer app, 
  tests run only on test.localhost, and a clean tree must be proven with git. 
  Use before editing, reverting, reviewing, or investigating any change in apps/frappe, 
  apps/erpnext, or a customer app; load frappe-debugging when inspecting any doctype, token, 
  or log row in the local database.
---

# Frappe project learnings

A delta on top of `frappe-app-dev`, not a replacement. Load both. This file records
rules that were learned by breaking them.

## Precedence

- `frappe-app-dev` owns the generic how-to: Pilot, test-site mechanics, semgrep, running tests.
- **This skill wins** on: core-app isolation, which sites may be touched, the concrete sites and
  commands for this bench, and how to prove a tree is clean.
- `frappe-debugging` owns the debugging playbook and the local-MariaDB query recipe. Load it for any missing/wrong value or data investigation.
- The app's own `agents.md` / `CLAUDE.md` wins over both of us for that app. If they disagree, say so instead of silently picking one.

## Rule 1: core apps are read-only

`apps/frappe` and `apps/erpnext` must never be modified. Not to debug, not temporarily,
not to "make it work", not to add a log line, not to fix an upstream bug we happen to hit.

This covers more than editing files. **Importing a core module and reassigning its
attributes from the customer app's `hooks.py` is the same violation.** Monkey-patching
looks like it lives in our app, but it changes core behaviour, breaks silently on
upgrade, and makes the next person believe core was edited.

If the only way you can see to deliver the feature is a core change, then either:

1. Re-implement it with a supported extension point (below), or
2. Stop and tell the user the feature needs a different design.

Do not pick 3: "edit core and hope nobody notices."

### Extension points that replace a core edit

| Wanted change | Use |
| --- | --- |
| Add fields to a core doctype | Custom Field, exported as a filtered fixture |
| Change a core field's label, default, hidden, mandatory, options | Property Setter, filtered fixture |
| Add validation or a side effect on save/submit/cancel | `doc_events` in `hooks.py` |
| Change how a core controller behaves | `override_doctype_class`, inherit the original and call `super()` |
| Replace a whitelisted core method | `override_whitelisted_methods` |
| Change form behaviour in the Desk | `doctype_js` in `hooks.py`, not a core `.js` file |
| Print format, report, workspace, workflow, notification | fixtures |
| Client-side behaviour a hook can't reach | our own Client Script, or our own page |
| Background work | `scheduler_events` |
| New API surface | our own `@frappe.whitelist` methods in the app |
| One-off data migration | a patch in `patches.txt`, plus `after_migrate` in hooks |

When overriding a controller, only override the method you actually need. A blanket
replacement of a core controller is a copy of core code with extra steps.

## Rule 2: prove the tree is clean, don't infer it

Never conclude "nothing changed" from reading or searching code. A core edit is usually
plain, generic code — it contains no app name, no `sbc`, no `custom_` prefix. Text search
proves nothing. Only git does.

Run this before and after a work session:

```sh
git -C apps/frappe --no-pager status --short --untracked-files=all --branch
git -C apps/erpnext --no-pager status --short --untracked-files=all --branch
git -C apps/frappe --no-pager log --oneline @{u}..HEAD
git -C apps/erpnext --no-pager log --oneline @{u}..HEAD
```

Clean output is a single line such as `## version-15...upstream/version-15`, with no file
entries and no `[ahead N]`. Anything else is a finding.

`--untracked-files=all` matters: a new helper file dropped into a core folder is invisible
to a plain `git status --short`. So does `@{u}..HEAD`: uncommitted diffs are not the only
way core changes.

## Rule 3: false alarm protocol

When core looks modified, in this order:

1. Get the file list first: `git -C apps/erpnext --no-pager diff --stat`.
2. Map every hunk to the customer-app feature that motivated it. Name the feature out loud.
3. Re-implement that feature with an extension point. Test it on `test.localhost`.
4. Only then revert core: `git restore <files>` for uncommitted, `git reset --hard <upstream>` for local commits.
5. Show the exact file list to the user **before** reverting. Never revert core on your own guess.
6. After reverting, re-run the customer app's tests. Our code may have been depending on the changed behaviour.

Never present an unbounded investigation as a result. If the check needs a shell and you
don't have one, say that in the first message, not after twenty greps.

## Rule 4: know which apps are core

Core, read-only: `frappe`, `erpnext`.

Customer and third-party apps, ours to change: `sbc`, and whatever else the bench was
asked to install (`greenwheels`, `infobhan`, `thanal_erp`, `print_designer`,
`frappe_s3_attachment`, `frappe_msg91_integration`).

Third-party apps are still not ours: changing one is a change to someone else's upstream.
Treat them like core unless the user says otherwise. Report a needed change there instead
of making it.

Bench here: `/Users/slimshady/Documents/Engineering/zedexel/frappe-bench`. The app we work
on is `sbc`, on Frappe and ERPNext `version-15`. Work in this bench only; leave other benches alone.

## Rule 5: sites and tests

- Tests run on `test.localhost` only. Never on `sbc.localhost`, and never flip `allow_tests` on there, not even briefly.
- `run-tests` without `--app` runs ERPNext's `before_tests`, which **deletes every `Item Price` and commits**. That is why the working site must stay out of the runner.
- Ask before `reinstall`, `drop-site`, `restore`, or any `--force`. Never touch the production site.
- Commands for this bench:

```sh
pilot frappe --site test.localhost migrate
pilot frappe --site test.localhost set-config allow_tests true
pilot frappe --site test.localhost run-tests --doctype "My DocType"
```

- If the bench/Redis isn't running, start it in the foreground: `pilot start` (this bench has
  several apps). `pilot stop` stops it.
- Generic mechanics (`pilot`, test-site setup, `IntegrationTestCase`) are in `frappe-app-dev`.

## Rule 6: agent tooling gotchas in this environment

- `grep` for the app's name in core is not a leak detector. See Rule 2.
- A restricted toolset (no terminal, no write tool) cannot complete a revert or a rule change. Confirm from the current tool list first — never repeat a claim from a compacted summary. If the tool is truly absent, say so immediately and hand over the commands.
- Reading the local MariaDB, inspecting rows, and diagnosing missing/wrong values: load the generic
  `frappe-debugging` skill and check `references/debugging-log.md` in this skill for past SBC cases.
  Reads on `sbc.localhost` are fine; keep experiments/writes on `test.localhost`.

## Known debt in this bench

`apps/sbc/sbc/hooks.py` imports two modules that monkey-patch core:
`sbc.sbc_erp.stock_entry_batch_override` (patches `erpnext.stock.serial_batch_bundle.SerialBatchCreation`)
and `sbc.sbc_erp.purchase_receipt_unbundle` (patches `erpnext.accounts.doctype.pricing_rule.utils`
and `erpnext.stock.get_item_details`).

That violates Rule 1 in effect if not in letter. It is also the most likely reason someone
would think core had been edited. Refactor to supported hooks when those features are next
touched — and do not add a third one in the meantime.
