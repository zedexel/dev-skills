---
name: code-search
description: >--
  Search and retrieval routing for codebases: map first, then pick grep, symbol lookup or semantic search; 
  lexical first, semantic last; verify hits before asserting anything. 
  Use when locating code, searching the repository, or when a search returns noise or nothing.
---

# Code search routing

The cost of a task is mostly retrieval: tool calls plus tokens read. Cut both by knowing
where things are before searching, and by routing each question to the cheapest tool that
can answer it exactly.

## Step 1 — read the map, once

If the project has a navigation index (e.g. `REPO_MAP.md`, `AGENTS.md`, a docs index), read
the one for the repo you are in before any search. If reality disagrees with the map, fix the
map in the same change — a stale map costs every future session.

## Step 2 — route the query

Decide from **what you know**, not from habit.

**Lexical first, semantic last.** Grep/ast-grep are exact, cheap and provable; semantic search
returns candidates and costs a full tool call per query. Only reach for semantic when you
cannot name what you are looking for yet. Never use semantic for absence, completeness, or an
already-named file/symbol/literal — it cannot prove either way.

| You know | Use | Never |
|---|---|---|
| an exact literal (identifier, role string, dotted path, error text, route) | `grep` | semantic |
| the shape but not the name | `grep` with 2–3 spellings, or ast-grep | semantic |
| the symbol name | symbol/LSP/or ctags lookup | blanket grep |
| a behaviour, not the vocabulary ("where do we handle retries") | 1 semantic query (scoped globs, `limit` 3–5, short preview) → open the best `path:line` → verify with grep | rephrasing the same query, or reading the whole returned entity |
| the file name | glob, then read | grep |
| you need completeness (audit, all call sites) | `grep -w` / ast-grep only | semantic — it cannot prove absence |

When semantic is warranted, spend at most **one** query per sub-question: query in the repo's
own vocabulary (function/feature words, not the symptom) and narrow it with globs. A semantic
hit is a lead, not an answer: open the specific range, then confirm with grep/read. If the
first query is off-scope, change tool or scope — don't rewrite the query.

Rules that matter in this environment:

- A `grep` `include_pattern` must start with `**/` (e.g. `**/src/**`). Patterns anchored
  with `src/...` match nothing and return a **silent false negative**. Never read "no results"
  from such a pattern as evidence.
- `.git` is invisible to file scanning. Git questions go to the terminal, always with `--no-pager`.
- Escalation ladder: direct read → exact grep → narrowed grep → structural pattern → symbol
  lookup → semantic → ask the user. **A retry must change the tool, the scope, or the
  vocabulary class — not add a synonym.**
- Semantic results are hypotheses. Open the `path:line` before asserting anything, and never
  cite one as proof that something is absent or exhaustive.

**Budget:** ≤6 retrieval calls per sub-question, ≤12 per task. At the cap, state what is
proven, what is not, and ask one precise question.

## Step 3 — trace the vertical slice

For anything that crosses the stack, find the **endpoint literal first**, because it is a
grep-able string that anchors both sides:

```
client call site  →  /api/method/<dotted.path>  →  server handler  →  data schema
```

Trace in this order: route → screen → hook/service → endpoint → controller → fields.
Read function-level ranges, not whole files.

## Verification gates

Do not claim a pass you did not run. Run the repo's stated gate (build, lint, tests). If you
cannot run it, say so explicitly.

## Answering general questions

Answer from the map when it already contains the fact; confirm with **one** targeted read when
the answer will drive a change. Keep provenance explicit: "per the repo map" vs "verified at
`file:line`". Never present a map-level guess as verified code behaviour.
