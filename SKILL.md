---
name: simple-plan
description: Use when planning or simplifying a single-goal experiment, prototype, utility, CLI, or small local application that is becoming over-documented, over-architected, or fragmented.
---

# Simple Plan

## Purpose

Maintain one compact artifact from approval through final verification:

`goal -> main flow -> file:function -> verification`

This is the sole planning workflow for qualifying work. Do not add a design
spec, dated implementation plan, or parallel planning artifact. After approval,
implementation workflows may run, but they must follow this plan.

## Eligibility

```mermaid
flowchart TD
    A{"One primary artifact lifecycle?"}
    B{"Independent deployment/state, ownership/compatibility, coordination, tenancy/billing, or migration?"}
    C["Use simple-plan"]
    D["Split the goal or use full design"]
    A -->|No| D
    A -->|Yes| B
    B -->|No| C
    B -->|Yes| D
```

Judge the lifecycle, not the command count. Local CLI, notebook, or UI
entrypoints remain one plan when they share config, artifact, state, and
execution lifecycle. Route out for independent deployment or persistent state,
separate ownership or compatibility, distributed coordination, tenancy,
billing, or migration.

When routing out, return only the reason and smallest independent goal to plan
next; wait for the user's choice.

## Ambiguity Gate

Before drafting, find any term whose meanings require materially different cost
or structure. If one exists, ask exactly one narrow question and wait. Never
choose the likely default. This gate overrides deadlines, prior architecture,
and requests to avoid broad questions. For example, distinguish held-out
loss/perplexity from a benchmark that executes untrusted code.

## Simplification Gate

For an existing project, inspect the tree, entrypoints, imports, config sources,
and dependencies. Record these decisions inside `Project structure`:

| Decision | Meaning |
|---|---|
| Keep | Behavior and files required by a current Main flow node |
| Delete | Stages, files, dependencies, and concepts with no current consumer |
| Add | Minimum new files required by the target flow |
| Budget | Goal-specific limits for entrypoints, source files, config roots, and orchestration stages |

Every kept file maps to one current Main flow node. Budget numbers are local to
the plan, never global defaults.

## Plan Contract

Use exactly these seven top-level sections:

1. `Goal` — success and purpose in 1-2 sentences.
2. `Tech stack` — 3-7 rows: `Concern | Choice | Constraint`. Include only direct
   technologies affecting flow, structure, runtime, or verification. State a
   version only for compatibility; the lockfile is the dependency source of
   truth. Exclude transitives, alternatives, future tools, and infrastructure
   with no consumer. Technology never justifies a file or abstraction.
3. `Done when` — 3-6 observable results. Preserve explicit constraints. For
   simplification, include at least one absence condition.
4. `Main flow` — Mermaid with 3-7 meaningful input-to-artifact nodes.
5. `Implementation` — 3-7 rows: `Step | Behavior | Location | Check`, ordered by
   Main flow and mapping each stage to `file:function`.
6. `Project structure` — target source-controlled tree, then the
   Keep/Delete/Add/Budget table for simplification. Justify every extra source
   file by a current flow node.
7. `Verification` — Behavior, Structure, and Runtime boundary checks with
   commands and expected results. Structure is mandatory for simplification.

Put invalid-input, failed-expensive-work, or missing-output behavior in its
Implementation row. If the plan cannot fit honestly, split or route out. Ask
for one approval. Persist only when requested, as root `PLAN.md`.

## Structure and Implementation Guard

The primary orchestration reads in Main flow order. Keep thin coordination and
small domains in the primary file; give a substantial current domain at most
one focused file. Keep related helpers together. Add a shared interface only
after a second concrete implementation exists. Keep one behavior-focused test
file when behavior and setup are shared.

After approval:

- follow Main flow and Implementation order;
- add no unplanned source file or orchestration stage;
- revise affected rows and obtain approval before exceeding Budget;
- create no single-consumer abstraction, factory, registry, or `utils` module;
- keep validation, checkpointing, reproducibility, and smoke checks as behavior
  in current files, not architectural layers.

## Plan Delta

Update only affected rows in the same plan for a config-format change, stronger
verification, or a same-lifecycle leaf consumer or local entrypoint that uses
the existing artifact without changing existing flow stages, order, or
boundaries. Record any Budget change and obtain approval. Never create another
spec or plan. Replan fully only when the primary artifact, persistent state,
deployment lifecycle, existing flow stages or order, or ownership/compatibility
boundary changes.

## Verification and Conformance

- **Behavior:** run fast unit or integration tests.
- **Structure:** compare `rg --files` with the target tree; search for forbidden
  concepts, stale dependencies, extra config roots, and unexpected artifacts.
- **Runtime boundary:** smoke-test every CLI/config boundary. Run expensive
  GPU/network work separately or label it unverified.

Before completion, compare the final tree with `Project structure`. Do not
complete while an absence condition is unchecked, a Delete item remains
referenced, an unplanned file or stage exists, an abstraction has one concrete
consumer, documented commands disagree with entrypoints, or smoke tests create
an unexpected config/output artifact.

## Example: One Adapter Lifecycle

`pinned dataset -> train.py -> saved adapter -> evaluate.py -> demo.py`

These local entrypoints remain one plan when they share one config and saved
adapter lifecycle. Keep data loading, training, and held-out evaluation; Delete
dormant pipeline, preflight, audit, sandbox, benchmark, report, and remote
orchestration; Add the demo; Budget three entrypoints, one config root, and zero
orchestration layers.

## Red Flags

| Pressure or shortcut | Required response |
|---|---|
| Preserve proven layers in `legacy/`, wrappers, or a parallel path | Keep current consumers; put dormant layers in Delete |
| Approve now; do not ask broad questions | Ask the one structure-changing question, then wait |
| Production quality needs more layers | Add behavior and checks inside planned files |
| Tests pass, so cleanup can wait | Check the target tree, Delete items, absences, and artifacts before completion |
| Audit requires a new spec after a small change | Record a Plan Delta in the same artifact |
