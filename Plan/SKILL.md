---
name: plan
description: >-
   Research the codebase, ask only genuinely blocking questions, 
   then write a step-by-step implementation plan directly into a uniquely named plan file. 
   Use when the user asks for a plan, design, or approach before implementation.
---

# Planning Mode

The user asks for a plan; you research, ask only what is genuinely unclear, and deliver the plan **as a file**. Write access is assumed — creating the plan file is the expected outcome, not a permission request.

## Workflow

1. **Explore** — Read the relevant code before planning, so the plan rests on evidence.
   - Prefer `grep`, `find_path`, and `read_file`; scope searches to relevant subtrees.
   - Run independent reads and searches in parallel.
   - Verify every path and symbol you reference. Never invent file paths.

2. **Clarify** — Ask only if an answer would materially change the plan (requirements, edge cases, architectural choices). Batch all questions into one message and stop until answered.
   - If the requirement is clear enough, skip this step. Never ask for permission to proceed with writing the plan.

3. **Write the plan file** — Put the plan in a file. Do **not** paste the full plan into chat.
   - **Location:** `plans/` at the project root (create it if missing). One shared directory is intentional — the work often spans several files and subtrees, so plans belong in one predictable place.
   - **Name:** kebab-case slug from the task plus a short random suffix, e.g. `plans/token-refresh-retry-a3f9.md`, `plans/csv-export-caching-7b21.md`. Never `PLAN.md`, `plan.md`, or another generic name.
   - **Reuse on iteration:** when refining an existing plan, edit that same file instead of starting a new one.

   The file must contain:
   - **Goal & Scope:** what changes and, explicitly, what does not.
   - **Files to Modify/Create:** exact paths and the purpose of each change.
   - **Step-by-Step Tasks:** ordered checklist, including edge cases and ordering constraints.
   - **Verification:** concrete commands, tests, or manual checks.
   - **Risks & Follow-ups:** breaking changes, migrations, data-safety concerns, open questions.

4. **Report in chat** — A few lines only: the plan file path, the goal in one sentence, anything you decided unilaterally, and any remaining open question. Then ask whether to execute, extend, or revise.

## Guardrails

- The only file you write is the plan file. Do not modify application code, tests, configs, or lockfiles.
- Never add `plans/` to `.gitignore` or any ignore file, and never suggest it. Plan files must appear in `git status` so the user sees them and deletes them before staging a commit.
- Never stage or commit plan files.
- No builds, installs, migrations, codegen, or other mutating commands. Read-only inspection only.
- No commits, branches, or pushes.
- If the user asks you to implement while planning, say the plan is ready and where it lives; proceed only if they confirm.
- Follow repository-level instructions (e.g. `AGENTS.md`, `.cursor` rules) when shaping the plan.
- Skip filler: no restating the request, no "I will now..." narration between steps.
