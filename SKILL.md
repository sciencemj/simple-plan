---
name: simple-plan
description: Use when planning a single-goal experiment, research prototype, utility, or small project whose design is becoming over-documented, over-architected, or fragmented across too many files.
---

# Simple Plan

## Purpose

Create one compact artifact that lets a human trace:

`goal -> main flow -> file:function -> verification`

The main flow determines structure; current needs determine boundaries. This is
the sole planning workflow for qualifying work, replacing separate spec and
implementation-plan documents.

## Eligibility

```mermaid
flowchart TD
    A{"Multiple runtimes, distributed state, tenancy/billing, or migration?"}
    B{"One goal and one primary runtime/path?"}
    C["Use simple-plan"]
    D["Split the goal or use full design"]
    A -->|Yes| D
    A -->|No| B
    B -->|Yes| C
    B -->|No| D
```

Use for one experiment, data pipeline, automation, CLI, or small application.
Independently deployable UI/API/worker runtimes, distributed state,
multi-tenancy, billing, compatibility migrations, or several main flows route
out. For out-of-scope work, return only why it does not fit and the smallest
independent goal to plan next; wait for the user's choice.

## Method

1. Apply the eligibility gate and inspect useful existing conventions.
2. State one goal and observable completion conditions.
3. Draw the input-to-output flow in Mermaid.
4. Map each stage to `file:function` and one check.
5. Show the smallest initial tree and request one approval.

Return the plan in chat. Persist it only when requested, as root `PLAN.md`. Never
add a second spec, dated design document, or another implementation plan.

## Plan Contract

Use exactly these sections:

1. `Goal` — what succeeds and why, in 1-2 sentences.
2. `Done when` — 3-5 observable results.
3. `Main flow` — Mermaid with 3-7 meaningful nodes.
4. `Implementation` — 3-7 rows: `Step | Behavior | Location | Check`.
5. `Project structure` — initial source-controlled files only; state the current
   reason for each extra source file.
6. `Verification` — setup, fast behavior tests, and one smoke run, each with its
   expected result.

Use one sentence per table cell. Put invalid-input, failed-expensive-work, or
missing-output behavior in the affected row. If the plan cannot fit this contract
honestly, split the goal or route out.

## Structure Contract

The primary orchestration module reads in main-flow order. Each substantial
current domain gets at most one focused file, with its related classes and helpers
kept together.

| Current evidence | Structure |
|---|---|
| Thin coordination or one small domain | Keep it in the primary module |
| Substantial data, model, or external-I/O logic | One focused file for that domain |
| Same behavior and test setup | One behavior-focused test file |
| Independent runtime or external boundary | One focused source file |
| Second concrete implementation | Introduce the smallest shared interface |

Reproducibility, validation, checkpointing, and smoke runs are behaviors, not
architectural layers.

## Example: ResNet Segmentation

For one dataset and one model using Hydra and Lightning:

```text
segmentation-experiment/
|-- PLAN.md
|-- pyproject.toml
|-- data.py               # Pair validation, Dataset, transforms, DataModule
|-- model.py              # ResNet segmentation network
|-- train.py              # Hydra entrypoint, LightningModule, main flow
|-- conf/
|   `-- config.yaml       # The current experiment configuration
`-- tests/
    `-- test_pipeline.py  # Data, model, and CPU smoke behavior
```

`image/mask pairs -> validate -> split -> train -> validate -> checkpoint + metrics`

These are three substantial current domains. Add subpackages, config groups, or
shared interfaces only when a second concrete variant needs them.

## Common Pressures

| Pressure | Shape the plan around |
|---|---|
| "Production quality" | Validation, seed, checkpoint, and smoke behavior in current files |
| "Future datasets/models" | Current concrete domains; extract after the second implementation |
| "Modular best practices" | One file per substantial domain, not per class or helper |
| One journey across many systems | Eligibility boundaries, then the smallest independent goal |

## Red Flags

- `utils`, registries, factories, or base classes without a current consumer;
- neighboring flow stages scattered across tiny files;
- tests mirroring helpers instead of grouping behavior;
- generated outputs or exhaustive edge cases dominating the plan.

When these appear, rewrite through the plan contract rather than explaining the
extra complexity.
