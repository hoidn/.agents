---
name: workflow-authoring
description: Use when writing or revising agent-orchestration `.orc` (Workflow Lisp) or typed Python workflows and workflow prompts, especially when deciding whether to turn an ad hoc agent task into a workflow or keeping prompt, typed-contract, and runtime responsibilities distinct.
---

# Workflow Authoring

## Overview

Use this for repos built on `agent-orchestration` (Workflow Lisp `.orc`, target `2.40` on the evaluated runtime, or typed Python generating `.orc`). Authored YAML is retired and rejected by `run`.

Core rule: **prompts own local non-deterministic judgment; workflows own deterministic control, types, and state**.

If you find yourself putting counters, loop mechanics, keep/discard rules, ledger updates, waits, markdown report parsing, or routing logic into a prompt, stop and move that behavior into the workflow.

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

1. **Justify each step before drafting.**
   Ask what a step adds that a single agent call cannot give itself (independent candidates, a different/stronger reviewer, a deterministic command/check, or durable host input). If the answer is "nothing", do not add the step.

2. **Split deterministic control from non-deterministic judgment.**
   Prompts choose, propose, review, revise, or edit.
   Workflows own typed contracts (`defpath`, `defenum`, `defrecord`, `defunion`), validation, loops, parallel maps, routing, and memoized effects.

3. **Default to one-file `.orc` style (target `2.40`).**
   Use inline `defprompt` declarations and literal `list`/`record` data; keep `--input` for values that vary across runs, and keep `providers.json` (and `commands.json` if needed) beside the source.
   Step out to prompt externs (`asset_file` / `input_file`) only when prompts are long, shared across workflows, generated at run time, or must be edited mid-run without changing program identity.

4. **Pick the right unit and reuse library helpers.**
   - `defworkflow`: durable public run/resume/publication boundary
   - `defproc`: internal effectful reuse
   - `defun`: pure computation and typed projection
   Prefer `std/ask` (roles), `std/improve` (review/revise), `std/host` (durable host input), and bounded `list/map-effect` (with `:parallel` and pre-created `:workspace` directories) over hand-rolled control flow.

5. **Model authority as typed values, not text parsing or pointer plumbing.**
   Use `provider-result`, `command-result` (with declared command closures), and `defpath` contracts.
   Do not parse markdown reports for semantic fields, treat pointer files as artifact values, hide logic in shell/Python glue, or read variant-only fields outside proof-bearing `match` or discriminant branches.

6. **Respect `.orc` surface rules.**
   - Declare `(:target-dsl "2.40")` across all imported modules; never fall back to YAML.
   - Match `(defmodule ...)` to the file path under source root.
   - Bind computed values with `let*` before passing them as prompt fills.
   - In inline prompt strings, use single-line strings with only `\\`, `\"`, `\n`, `\t` escapes.

7. **Keep prompts task-local with explicit path authority.**
   A prompt may specify required inputs, exact authoritative output paths (avoiding duplicate state or report locations), and local success criteria.
   A prompt must not talk about workflow loops, downstream gates, global orchestration ownership, or later phase transitions.

## Prompt Editing Checklist

When changing a workflow prompt:

- Name the actor: drafter, reviewer, reviser, implementer, or runtime.
- Do not assign work to an actor that cannot do it. Plans sequence work; reviews decide whether to accept or reject; workflows route and record state.
- Avoid workflow or DSL terms in provider prompts unless the provider step directly owns that concept. Use plain terms defined locally.
- Keep generic prompts project-agnostic; put project nouns only in project-specific prompts or inputs.
- Reuse existing artifact or template sections before inventing new structure.
- Prefer one sharp instruction over long negative lists.
- For review/revise loops:
  - State the decision and task-specific criteria. Ask for evidence. For a manuscript edit, ask whether the revision improves the chosen aspect while preserving scientific accuracy.
  - For code merges, reserve rejection for blockers with concrete failure scenarios. Allow approval with notes. Share relevant attempts and let the author rebut findings.
  - Keep independent judgments separate. Review any further revision before accepting it.
  - Never write "do not modify files" in a prompt that also asks for a report file.
- Check whether the edit changes behavior, review strictness, or only phrasing. Check its effect on resume.
  - An inline `defprompt` edit changes the program. Run `resume RUN_ID`, inspect which steps will rerun, and use the printed `resume RUN_ID --accept-changes=TOKEN` command if the plan is acceptable. The bare flag cannot accept program edits.
  - Editing a manifest-bound prompt file preserves program identity. If a committed step used the old contents, restore the file to keep the result or invalidate that step and resume to rerun it and later steps.

## Common Mistakes

- Prompt says "the workflow owns...", "continue the loop", or manages counters, gate decisions, ledger appends, or keep/discard resets.
- Writing YAML-shaped Lisp: manual state-file choreography, `jq`/shell gates, markdown report parsing, pointer files used as semantic values, or unproved variant field access.
- Adding multi-step chains or same-model review loops without a reason to expect improvement over a single call.
- Role confusion: telling a plan to escalate, a reviewer to implement, or reusing the author's task text as the review prompt.
- Undefined workflow jargon ("gate", "claim", "workflow") where a plain result, check, or step is clearer.
- Generic prompts containing project-specific nouns, or contracts drifting between prompt text, `.orc` types, and docs.
- Inventing a second plausible state/report path for the same task.
- Tests asserting literal prompt wording instead of behavior, contracts, or dataflow.

## Verification

- Validate from the target repo root with `python -m orchestrator compile ...` and `python -m orchestrator run ... --dry-run` (or `python -m orchestrator py check ...` for typed Python). Remember `run --dry-run` checks extern targets while `compile` alone does not.
- Run the narrowest relevant `pytest` selector first (and `pytest --collect-only` if you added or renamed tests). Keep provider tests offline with stand-ins; in `agent-orchestration`, use the repo's sampled suite check when broader verification is needed.
- Inspect the prompt and `.orc` diff together before claiming the split is clean.

## Related Skills (Use When Applicable)

- `workflow-behavior-simulation` — before high-blast-radius changes to shared prompts, routing, or review criteria whose effects cannot be checked by compile/dry-run alone.
- `launching-workflows` / `managing-workflows` — when launching, resuming, or monitoring long-running workflow runs.
