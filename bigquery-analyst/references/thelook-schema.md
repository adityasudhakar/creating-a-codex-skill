# thelook Schema

This is a starter schema reference for the BigQuery public dataset:

- dataset: `bigquery-public-data.thelook_ecommerce`
- product: theLook eCommerce sample dataset

This document is meant to speed up analysis, not replace live schema inspection. If accuracy matters, verify with `INFORMATION_SCHEMA.COLUMNS` or the BigQuery table UI before relying on any field list.

## Core Tables

### `users`

Grain: one row per user.

Common fields:

- `id`
- `first_name`
- `last_name`
- `email`
- `age`
- `gender`
- `state`
- `street_address`
- `postal_code`
- `city`
- `country`
- `latitude`
- `longitude`
- `traffic_source`
- `created_at`

Common uses:

- signups
- customer geography
- acquisition source
- customer cohorting

### `orders`

Grain: one row per order.

Common fields:

- `order_id`
- `user_id`
- `status`
- `gender`
- `created_at`
- `returned_at`
- `shipped_at`
- `delivered_at`
- `num_of_item`

Common uses:

- order counts
- order lifecycle timing
- user-to-order relationship

Notes:

- Use `order_id` as the order key.
- Be careful joining `orders` to `order_items`; that changes the grain to item level.

### `order_items`

Grain: one row per purchased item in an order.

Common fields:

- `id`
- `order_id`
- `user_id`
- `product_id`
- `inventory_item_id`
- `status`
- `created_at`
- `shipped_at`
- `delivered_at`
- `returned_at`
- `sale_price`

Common uses:

- revenue
- units sold
- product performance
- returns

Notes:

- This is usually the right fact table for revenue.
- Summing `sale_price` here is safer than trying to infer item revenue from `orders`.

### `products`

Grain: one row per product.

Common fields:

- `id`
- `cost`
- `category`
- `name`
- `brand`
- `retail_price`
- `department`
- `sku`
- `distribution_center_id`

Common uses:

- product catalog analysis
- margin proxies
- category and brand cuts

### `inventory_items`

Grain: one row per inventory item.

Common fields:

- `id`
- `product_id`
- `created_at`
- `sold_at`
- `cost`
- `product_category`
- `product_name`
- `product_brand`
- `product_retail_price`
- `product_department`
- `product_sku`
- `product_distribution_center_id`

Common uses:

- inventory availability
- sell-through timing
- inventory-level operational analysis

Notes:

- This is operationally useful, but many business questions can be answered without it.

### `events`

Grain: one row per web/app event.

Common fields:

- `id`
- `user_id`
- `sequence_number`
- `session_id`
- `created_at`
- `ip_address`
- `city`
- `state`
- `postal_code`
- `browser`
- `traffic_source`
- `uri`
- `event_type`

Common uses:

- sessions
- funnel analysis
- traffic source analysis
- browser or geography cuts

Notes:

- Session logic typically depends on `session_id`.
- Funnel logic should be explicit about which `event_type` values define each stage.

### `distribution_centers`

Grain: one row per distribution center.

Common fields:

- `id`
- `name`
- `latitude`
- `longitude`

Common uses:

- fulfillment and logistics analysis
- distance or shipping optimization logic

## Common Join Paths

### User -> Orders

```sql
users.id = orders.user_id
```

### Orders -> Order Items

```sql
orders.order_id = order_items.order_id
```

### Users -> Order Items

```sql
users.id = order_items.user_id
```

### Order Items -> Products

```sql
order_items.product_id = products.id
```

### Products -> Distribution Centers

```sql
products.distribution_center_id = distribution_centers.id
```

### Inventory Items -> Products

```sql
inventory_items.product_id = products.id
```

## Grain Traps

### Trap: counting orders after joining to `order_items`

Bad pattern:

```sql
SELECT COUNT(*) FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
```

This counts items, not orders.

Safer pattern:

```sql
SELECT COUNT(DISTINCT o.order_id) ...
```

### Trap: mixing signup dates and purchase dates

- `users.created_at` is signup-like user creation time.
- `orders.created_at` and `order_items.created_at` are purchase-time facts.

Use the right timestamp for the question.

### Trap: relying on `orders.num_of_item` when item-level truth exists

If you need units sold, prefer `order_items` unless there is a reason to trust `orders.num_of_item` more.

## Verification Query

Use this before answering schema-sensitive questions:

```sql
SELECT
  table_name,
  column_name,
  data_type
FROM `bigquery-public-data.thelook_ecommerce.INFORMATION_SCHEMA.COLUMNS`
ORDER BY table_name, ordinal_position;
```
