---
name: code-search
description: >-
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

## Stop conditions (anti-thrash)

Doom-thinking (endless "let me check one more thing" chains) is worse than a wrong first
answer. Treat these as hard brakes:

- **Name the hypothesis per call.** Every tool call must test a stated hypothesis or directly
  answer the user's question. If you cannot say what you expect the result to show, do not
  run it. Never call tools just to accumulate context.
- **Two strikes per hypothesis.** If two different lookups leave it unsupported or
  contradicted, discard it and change tool, scope, or vocabulary class. Do not search the
  same idea again in new words.
- **Stop when the question is answered.** One targeted read that resolves the ambiguity is
  the end condition, not a licence for a broader survey. Do not fix or investigate adjacent
  issues unless asked; mention them in one line instead.
- **Identical output twice → stop.** If two consecutive calls fail the same way or return
  the same result, stop and report the blocker with the exact error/command. More
  variations are not progress.
- **No speculative detours.** Skip "just in case" checks, re-reading files already in
  context, and re-running the same check for confidence. Act once the next step is clear
  and low-risk.
- **Never present an unbounded investigation.** If blocked or out of budget, say in one
  message what is proven, what is not, and hand over the next command or one precise
  question. Never repeat an earlier claim from a compacted summary — check the live tool
  list first.
- **Only one verification per claim.** Run the repo's gate, or a narrower command, and stop;
  repeating a passing command does not add confidence.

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
