# Simple Plan

`simple-plan` is an agent skill for planning single-goal experiments, research
prototypes, utilities, and small projects without turning them into large
architectures.

It keeps one traceable planning path:

```text
goal -> main flow -> file:function -> verification
```

The skill produces one compact plan with a goal, observable completion
conditions, a Mermaid flow diagram, implementation locations, the smallest
useful project tree, and verification steps. Multiple local entrypoints can
remain in one plan when they share one config, artifact, state, and execution
lifecycle. Independent deployment or persistent state, separate ownership or
compatibility, distributed coordination, billing, tenancy, and migrations route
to a fuller design process.

## Example shape

For a Hydra and Lightning ResNet segmentation experiment, the initial source
structure stays centered on three substantial domains:

```text
segmentation-experiment/
|-- PLAN.md
|-- pyproject.toml
|-- data.py
|-- model.py
|-- train.py
|-- conf/
|   `-- config.yaml
`-- tests/
    `-- test_pipeline.py
```

```text
image/mask pairs -> validate -> split -> train -> validate -> checkpoint + metrics
```

## Install for Codex

Install it as a personal skill:

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/sciencemj/simple-plan.git ~/.agents/skills/simple-plan
```

Codex detects skill changes automatically. Restart Codex if the skill does not
appear, then invoke it explicitly with:

```text
$simple-plan Plan a small Hydra and Lightning segmentation experiment.
```

Update the installed skill with:

```sh
git -C ~/.agents/skills/simple-plan pull --ff-only
```

Edits made inside `~/.agents/skills/simple-plan` are normally detected without
reinstalling. Edits made in another clone or pushed to GitHub are not copied
automatically; run the update command above.

## Install for Claude Code

Install it as a personal skill:

```sh
mkdir -p ~/.claude/skills
git clone https://github.com/sciencemj/simple-plan.git ~/.claude/skills/simple-plan
```

Claude Code normally detects changes inside its skills directories. If the
top-level skills directory was created during the current session, restart
Claude Code, then invoke the skill with:

```text
/simple-plan Plan a small Hydra and Lightning segmentation experiment.
```

Update the installed skill with:

```sh
git -C ~/.claude/skills/simple-plan pull --ff-only
```

The same rule applies here: `SKILL.md` edits in the installed directory are
detected live, while changes from another clone require `git pull`. A symlinked
installation reflects `SKILL.md` edits to its target immediately.

## Usage

Ask for one goal and include current constraints. For example:

```text
Use simple-plan to plan a ResNet segmentation experiment with Hydra and
Lightning. Keep the source structure to data.py, model.py, and train.py unless
a current requirement proves another source boundary is necessary. Plan the
project structure only; do not implement it.
```

The skill may also activate automatically when a request matches the scope in
`SKILL.md`.

## Documentation

- [OpenAI: Build skills](https://developers.openai.com/codex/skills)
- [Anthropic: Extend Claude with skills](https://code.claude.com/docs/en/slash-commands)
