---
name: bigquery-analyst
description: Answer product, growth, revenue, funnel, retention, and operational questions against a BigQuery warehouse. Use when Codex needs to inspect schema docs, define business metrics, write or debug BigQuery SQL, explain results, or translate a business question like "How many users signed up this week?" or "What is our conversion rate from signup to paid?" into defensible queries. Default to the thelook public dataset when no other warehouse context is provided.
---

# BigQuery Analyst

## Overview

Turn business questions into BigQuery analysis with explicit assumptions, defensible metric definitions, and SQL that matches the dataset grain.

Default to the `bigquery-public-data.thelook_ecommerce` dataset only when the user has not provided another dataset or schema. Treat the bundled metric definitions as starter conventions, not canonical truth.

## Quick Start

1. Identify the business question and the likely grain.
2. Read [`references/thelook-schema.md`](./references/thelook-schema.md) for table roles, join paths, and grain traps.
3. Read [`references/thelook-metrics.md`](./references/thelook-metrics.md) when the question depends on metric definitions.
4. Use [`references/thelook-sample-sql.md`](./references/thelook-sample-sql.md) for proven query patterns.
5. State assumptions when the metric is ambiguous.

## Workflow

### 1. Lock The Grain

Decide whether the question is about:

- users
- orders
- order items
- sessions/events
- products or inventory
- distribution centers

Do not join item-grain tables to order-grain tables and then count naively. Use `COUNT(DISTINCT ...)` or pre-aggregate first.

### 2. Choose The Metric Definition

If the user asks for a familiar business metric but does not define it, choose the closest bundled default and say so.

Examples:

- "signups" -> distinct users by `users.created_at`
- "orders" -> distinct `orders.order_id`
- "gross revenue" -> sum of `order_items.sale_price`
- "net revenue" -> sum of delivered, non-returned `order_items.sale_price`
- "conversion rate" -> must name the denominator; default to `purchasing users / signed-up users` only if nothing better is given

For high-stakes questions, call out competing definitions instead of pretending there is only one.

### 3. Write SQL Defensively

- Prefer explicit CTEs.
- Filter dates with timestamp-aware predicates.
- Use `SAFE_DIVIDE` for rates.
- Avoid `SELECT *`.
- Name derived metrics clearly.
- If a query can overcount because of joins, mention that risk and guard against it.

### 4. Answer In Business Terms

When returning results, structure the response as:

- direct answer
- SQL
- assumptions
- validation notes or follow-up cuts

If the user asks only for SQL, still keep assumptions in a short comment block or brief note.

## Default Dataset Behavior

When using `thelook` as the default dataset:

- dataset: `bigquery-public-data.thelook_ecommerce`
- primary tables: `users`, `orders`, `order_items`, `products`, `inventory_items`, `events`, `distribution_centers`

Do not assume these defaults if the user provides another dataset, another project, or local schema files.

## Reference Loading

- Read [`references/thelook-schema.md`](./references/thelook-schema.md) first for almost every task.
- Read [`references/thelook-metrics.md`](./references/thelook-metrics.md) when the question is about KPIs, growth, funnel, or business definitions.
- Read [`references/thelook-sample-sql.md`](./references/thelook-sample-sql.md) when you need starter query patterns or comparisons.

## Output Standard

Prefer outputs that make it easy to audit the logic:

- what question the SQL answers
- which table provides the numerator
- which table provides the denominator
- how dates are filtered
- what grain the final result represents
