# thelook Metric Definitions

These are starter metric definitions for theLook. They are not guaranteed to be the official definitions used in any Looker model or dashboard. Use them as defaults when the user has not supplied a metric layer.

## Core Rule

If a metric can reasonably mean more than one thing, name the alternatives and say which one you chose.

## Acquisition

### Signups

Definition:

- count of distinct users created in the period

Default SQL grain:

- `COUNT(DISTINCT users.id)`
- time dimension: `users.created_at`

### Users By Traffic Source

Definition:

- signups grouped by `users.traffic_source`

Notes:

- This is signup-source, not necessarily session-source or attributed revenue-source.

## Commerce

### Orders

Definition:

- count of distinct orders created in the period

Default SQL grain:

- `COUNT(DISTINCT orders.order_id)`
- time dimension: `orders.created_at`

### Units Sold

Definition:

- count of item rows sold in the period

Default SQL grain:

- `COUNT(*)` from `order_items`
- or `COUNT(DISTINCT order_items.id)` if you want the logic explicit

### Gross Revenue

Definition:

- sum of `order_items.sale_price`

Default SQL grain:

- `SUM(order_items.sale_price)`

Notes:

- This is item revenue before return adjustment.

### Net Revenue

Default convention:

- sum of `order_items.sale_price` for delivered, non-returned items

Example filter:

```sql
status = 'Complete'
AND returned_at IS NULL
```

Notes:

- If the user cares about accounting-grade revenue, ask for the exact finance definition.

### Average Order Value

Definition:

- revenue divided by distinct orders

Default convention:

- numerator: gross revenue unless the user asks for net
- denominator: `COUNT(DISTINCT order_id)`

Use:

```sql
SAFE_DIVIDE(SUM(sale_price), COUNT(DISTINCT order_id))
```

## Customer

### Purchasing Users

Definition:

- distinct users with at least one order in the period

Default SQL grain:

- `COUNT(DISTINCT orders.user_id)`

### Repeat Customers

Definition:

- users with more than one distinct order

Common implementation:

- aggregate orders by user
- keep users where `COUNT(DISTINCT order_id) > 1`

### New Vs Returning Customers

Default convention:

- `new`: first-ever order date falls in the analysis period
- `returning`: user ordered in the period and had an earlier order before the period

Notes:

- This is often confused with signup recency. Keep it order-based unless the user says otherwise.

## Funnel

### Sessions

Definition:

- count of distinct `events.session_id`

Default SQL grain:

- `COUNT(DISTINCT events.session_id)`

### Event Volume

Definition:

- count of `events.id`

### Purchase Conversion Rate

This is ambiguous. Common valid choices include:

- purchasing users / signed-up users
- orders / sessions
- purchasing sessions / total sessions

Default if forced:

- `COUNT(DISTINCT orders.user_id)` divided by `COUNT(DISTINCT users.id)` for the same period

Better practice:

- ask what the denominator should be

## Operations

### Return Rate

Definition:

- returned items divided by sold items

Default SQL grain:

```sql
SAFE_DIVIDE(
  COUNTIF(returned_at IS NOT NULL),
  COUNT(*)
)
```

from `order_items`

### Fulfillment Time

Definition:

- time from order/item creation to shipped or delivered timestamp

Notes:

- Be explicit whether the unit is hours or days.
- Be explicit whether you measure order-level or item-level fulfillment.
