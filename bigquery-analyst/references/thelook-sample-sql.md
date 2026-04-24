# thelook Sample SQL

Use these as starter patterns. They are intentionally simple and readable.

## Weekly Signups

```sql
SELECT
  DATE_TRUNC(DATE(created_at), WEEK(MONDAY)) AS signup_week,
  COUNT(DISTINCT id) AS signups
FROM `bigquery-public-data.thelook_ecommerce.users`
GROUP BY 1
ORDER BY 1;
```

## Orders And Gross Revenue By Month

```sql
SELECT
  DATE_TRUNC(DATE(created_at), MONTH) AS order_month,
  COUNT(DISTINCT order_id) AS orders,
  SUM(sale_price) AS gross_revenue
FROM `bigquery-public-data.thelook_ecommerce.order_items`
GROUP BY 1
ORDER BY 1;
```

## Revenue By Product Category

```sql
SELECT
  p.category,
  SUM(oi.sale_price) AS gross_revenue,
  COUNT(DISTINCT oi.order_id) AS orders,
  COUNT(*) AS units_sold
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS oi
JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
  ON oi.product_id = p.id
GROUP BY 1
ORDER BY gross_revenue DESC;
```

## Top Products Last 30 Days

```sql
SELECT
  p.name AS product_name,
  p.category,
  COUNT(*) AS units_sold,
  SUM(oi.sale_price) AS revenue
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS oi
JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
  ON oi.product_id = p.id
WHERE oi.created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY 1, 2
ORDER BY revenue DESC
LIMIT 25;
```

## New Vs Returning Customers By Month

```sql
WITH user_first_order AS (
  SELECT
    user_id,
    MIN(DATE(created_at)) AS first_order_date
  FROM `bigquery-public-data.thelook_ecommerce.orders`
  GROUP BY 1
),
orders_by_month AS (
  SELECT
    user_id,
    DATE_TRUNC(DATE(created_at), MONTH) AS order_month
  FROM `bigquery-public-data.thelook_ecommerce.orders`
)
SELECT
  obm.order_month,
  COUNT(DISTINCT IF(DATE_TRUNC(ufo.first_order_date, MONTH) = obm.order_month, obm.user_id, NULL)) AS new_customers,
  COUNT(DISTINCT IF(DATE_TRUNC(ufo.first_order_date, MONTH) < obm.order_month, obm.user_id, NULL)) AS returning_customers
FROM orders_by_month AS obm
JOIN user_first_order AS ufo
  ON obm.user_id = ufo.user_id
GROUP BY 1
ORDER BY 1;
```

## Sessions By Traffic Source

```sql
SELECT
  traffic_source,
  COUNT(DISTINCT session_id) AS sessions,
  COUNT(*) AS events
FROM `bigquery-public-data.thelook_ecommerce.events`
GROUP BY 1
ORDER BY sessions DESC;
```

## Purchase Conversion Rate By Month

This version uses purchasing users divided by signups in the same month. That is only one valid definition.

```sql
WITH signups AS (
  SELECT
    DATE_TRUNC(DATE(created_at), MONTH) AS month,
    COUNT(DISTINCT id) AS signups
  FROM `bigquery-public-data.thelook_ecommerce.users`
  GROUP BY 1
),
buyers AS (
  SELECT
    DATE_TRUNC(DATE(created_at), MONTH) AS month,
    COUNT(DISTINCT user_id) AS purchasing_users
  FROM `bigquery-public-data.thelook_ecommerce.orders`
  GROUP BY 1
)
SELECT
  s.month,
  s.signups,
  COALESCE(b.purchasing_users, 0) AS purchasing_users,
  SAFE_DIVIDE(COALESCE(b.purchasing_users, 0), s.signups) AS signup_to_purchase_rate
FROM signups AS s
LEFT JOIN buyers AS b
  USING (month)
ORDER BY 1;
```

## Return Rate By Category

```sql
SELECT
  p.category,
  COUNT(*) AS items_sold,
  COUNTIF(oi.returned_at IS NOT NULL) AS returned_items,
  SAFE_DIVIDE(COUNTIF(oi.returned_at IS NOT NULL), COUNT(*)) AS return_rate
FROM `bigquery-public-data.thelook_ecommerce.order_items` AS oi
JOIN `bigquery-public-data.thelook_ecommerce.products` AS p
  ON oi.product_id = p.id
GROUP BY 1
ORDER BY return_rate DESC;
```
