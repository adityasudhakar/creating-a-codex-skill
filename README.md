# Creating A Codex Skill

This repo shows a simple end-to-end example of creating a reusable Codex skill with the built-in skill builder.

The example skill is `bigquery-analyst`, a Codex skill for answering business questions against BigQuery with:

- schema context
- metric definitions
- sample SQL
- a repeatable workflow for turning business questions into defensible queries

## Why This Is A Skill

The point is not just "run SQL."

The skill combines:

- pulling schema and reference context
- choosing a metric definition
- generating SQL
- avoiding grain and join mistakes
- explaining the answer in business terms

That workflow plus judgment layer is what makes it a skill instead of just a raw tool.

## What The Repo Contains

- [`bigquery-analyst/SKILL.md`](./bigquery-analyst/SKILL.md): the main skill instructions
- [`bigquery-analyst/agents/openai.yaml`](./bigquery-analyst/agents/openai.yaml): UI-facing metadata such as display name and default prompt
- [`bigquery-analyst/references/thelook-schema.md`](./bigquery-analyst/references/thelook-schema.md): starter schema reference for the public thelook dataset
- [`bigquery-analyst/references/thelook-metrics.md`](./bigquery-analyst/references/thelook-metrics.md): default metric conventions
- [`bigquery-analyst/references/thelook-sample-sql.md`](./bigquery-analyst/references/thelook-sample-sql.md): starter query patterns

## How It Was Built

The flow was:

1. Use Codex's built-in `skill-creator`.
2. Initialize a new skill scaffold.
3. Fill in `SKILL.md` with the workflow and trigger description.
4. Add reference docs for schema, metrics, and sample SQL.
5. Validate the skill structure.
6. Invoke the skill with `$bigquery-analyst`.

## The Important Files

### `SKILL.md`

This is the actual skill logic.

It tells Codex:

- when to use the skill
- how to reason about the task
- which references to load
- how to structure outputs

### `agents/openai.yaml`

This is metadata for the product or UI layer.

It can hold things like:

- display name
- short description
- default prompt

The skill fundamentally depends on `SKILL.md`. `openai.yaml` is supporting metadata.

### `references/*.md`

These are progressive-disclosure docs that keep the main skill lean while still giving Codex the context it needs when the task requires it.

## Example Invocation

```text
$bigquery-analyst who's the biggest customer by revenue
```

## Dataset Used In This Example

This example skill defaults to:

`bigquery-public-data.thelook_ecommerce`

The thelook docs here are starter references and default conventions, not a claim that every metric definition is official or canonical.
