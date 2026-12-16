---
name: workflow-authoring
description: Use when writing or revising agent-orchestration `.orc` (Workflow Lisp) or typed Python workflows and workflow prompts, especially when deciding whether to turn an ad hoc agent task into a workflow or keeping prompt, typed-contract, and runtime responsibilities distinct.
---

# Workflow Authoring

## Overview

Use this for repos built on `agent-orchestration` (Workflow Lisp `.orc`, target `2.40` on the evaluated runtime, or typed Python generating `.orc`). Authored YAML is retired and rejected by `run`.

Core rule: **prompts own local non-deterministic judgment; workflows own deterministic control, types, and state**.

Treat `docs/lisp_workflow_drafting_guide.md` as a live checklist, not background reading.

## Required Reading Order

Before drafting or changing a workflow:

1. `docs/index.md`
2. `docs/lisp_workflow_drafting_guide.md` (or `docs/python_workflow_drafting_guide.md` for typed Python generation) — especially *Default Style: One File*, *2A. Program Shapes*, and *27–28. Checklists*
3. `docs/orc_workflow_design_lessons.md` — before choosing review, revise, or selection patterns
4. `docs/lisp_library_reference.md` and `docs/capability_status_matrix.md` — to reuse admitted helpers (`std/ask`, `std/improve`, `std/host`) and verify what runs today
5. Relevant normative specs (`specs/cli.md`, `specs/dsl.md`, `specs/io.md`, `specs/providers.md`, `specs/dependencies.md`), plus `workflows/README.md` and one current target-`2.40` example

For downstream repos that consume `agent-orchestration` without local copies of items 2–5, read the canonical copies from `/home/ollie/Documents/agent-orchestration/` (if present). Still read the downstream repo's own `docs/index.md` and workflow/runbook docs first for project-local policy, state roots, and artifact contracts.

## Authoring Checklist

1. **Start with the simplest approach that can deliver the result.**
   A single call may suffice. Add a step for a specific benefit such as independent alternatives, evidence the author lacks, an executable check or durable host input. If the task is selection, return the winner. Synthesize only when combining specific strengths could improve it.

2. **Keep decisions explicit.**
   Providers supply judgments and evidence. Use typed results and workflow logic for validation, selection, routing and stopping.

3. **Default to one-file `.orc` style (target `2.40`).**
   Use inline `defprompt` declarations and literal `list`/`record` data; keep `--input` for values that vary across runs, and keep `providers.json` (and `commands.json` if needed) beside the source.
   Step out to prompt externs (`asset_file` / `input_file`) only when prompts are long, shared across workflows, generated at run time, or must be edited mid-run without changing program identity.

4. **Pick the right unit and reuse library helpers.**
   - `defworkflow`: durable public run/resume/publication boundary
   - `defproc`: internal effectful reuse
   - `defun`: pure computation and typed projection
   Reuse `std/ask` (roles), `std/improve` (review/revise), `std/host` (durable host input) or bounded `list/map-effect` when they fit the task. Parallel maps need separate, pre-created workspaces.

5. **Model authority as typed values, not text parsing or pointer plumbing.**
   Use `provider-result`, `command-result` (with declared command closures), and `defpath` contracts.
   Do not parse markdown reports for semantic fields, treat pointer files as artifact values, hide logic in shell/Python glue, or read variant-only fields outside proof-bearing `match` or discriminant branches.

6. **Respect `.orc` surface rules.**
   - Declare `(:target-dsl "2.40")` across all imported modules; never fall back to YAML.
   - Match `(defmodule ...)` to the file path under source root.
   - Bind computed values with `let*` before passing them as prompt fills.
   - In inline prompt strings, use single-line strings with only `\\`, `\"`, `\n`, `\t` escapes.

## Prompt Editing Checklist

- Give each role its own task, necessary inputs and success criteria. Name any file it must write and allow that write. Keep orchestration mechanics out of the prompt. Put project specifics in inputs or project prompts.
- For revision, share the audience and criteria across roles. Give the reviser actionable findings. Passing the full audit or past votes can turn optional observations into unintended requirements. Keep the original available to detect drift across rounds.
- When a gain on one criterion cannot justify a loss on another, collect separate judgments and enforce that rule in the workflow. Allow an unchanged result. Review any further edit before accepting it.
- For code merges, reserve rejection for blockers with concrete failure scenarios. Allow approval with notes. Share relevant attempts and let the author rebut findings.
- If different writers repeat the same defect, check what their shared prompt requests, what feedback they see and what the judges reward before adding another round.

### When resuming an existing run

- An inline `defprompt` edit changes the program. Inspect the rerun plan from `resume RUN_ID` and use the printed `resume RUN_ID --accept-changes=TOKEN` only if the plan is acceptable. The bare flag cannot accept program edits.
- Editing a manifest-bound prompt file preserves program identity. If a committed step used the old contents, restore the file to keep the result or invalidate that step and resume to rerun it and later steps.

## Verification

- Validate from the target repo root with `python -m orchestrator compile ...` and `python -m orchestrator run ... --dry-run` (or `python -m orchestrator py check ...` for typed Python). Remember `run --dry-run` checks extern targets while `compile` alone does not.
- Run the narrowest relevant `pytest` selector first (and `pytest --collect-only` if you added or renamed tests). Keep provider tests offline with stand-ins; in `agent-orchestration`, use the repo's sampled suite check when broader verification is needed.
- Inspect the rendered inputs and the selected outcome. Use stand-ins to test dataflow and decisions, avoiding assertions about exact prompt wording.

## Related Skills (Use When Applicable)

- `workflow-behavior-simulation` — before high-blast-radius changes to shared prompts, routing, or review criteria whose effects cannot be checked by compile/dry-run alone.
- `launching-workflows` / `managing-workflows` — when launching, resuming, or monitoring long-running workflow runs.
