Start with the existing `mysql_shorts` schema selected. Run steps 1–4 off camera in the recording session. Setup drops and recreates only this episode’s `invisible_index_orders` table and loads one million rows. Run steps 5–9 individually during the recording.

```sql
-- 1. Recreate the episode table. This drops only invisible_index_orders.
DROP TABLE IF EXISTS invisible_index_orders;

CREATE TABLE invisible_index_orders (
    order_id INT UNSIGNED NOT NULL PRIMARY KEY,
    customer_id INT UNSIGNED NOT NULL,
    order_total DECIMAL(8, 2) NOT NULL
) ENGINE = InnoDB;

-- 2. Generate one million orders with ten orders per customer.
INSERT INTO invisible_index_orders (order_id, customer_id, order_total)
WITH digits AS (
    SELECT 0 AS digit UNION ALL SELECT 1 UNION ALL SELECT 2
    UNION ALL SELECT 3 UNION ALL SELECT 4 UNION ALL SELECT 5
    UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8
    UNION ALL SELECT 9
),
order_numbers AS (
    SELECT d5.digit * 100000
         + d4.digit * 10000
         + d3.digit * 1000
         + d2.digit * 100
         + d1.digit * 10
         + d0.digit AS n
    FROM digits AS d5
    CROSS JOIN digits AS d4
    CROSS JOIN digits AS d3
    CROSS JOIN digits AS d2
    CROSS JOIN digits AS d1
    CROSS JOIN digits AS d0
)
SELECT n + 1,
       MOD(n, 100000) + 1,
       20.00 + FLOOR(n / 100000)
FROM order_numbers;

-- 3. Add the customer index and refresh optimizer statistics.
ALTER TABLE invisible_index_orders
    ADD INDEX idx_customer_id (customer_id);

ANALYZE TABLE invisible_index_orders;

-- 4. Use the default visibility behavior in this recording session.
SET SESSION optimizer_switch = 'use_invisible_indexes=off';

-- 5. Run the customer lookup with a visible index.
EXPLAIN ANALYZE FORMAT=TREE
SELECT order_id, order_total
FROM invisible_index_orders
WHERE customer_id = 4242;

-- 6. Make the customer index invisible.
ALTER TABLE invisible_index_orders
    ALTER INDEX idx_customer_id INVISIBLE;

-- 7. Run the same lookup with the index invisible.
EXPLAIN ANALYZE FORMAT=TREE
SELECT order_id, order_total
FROM invisible_index_orders
WHERE customer_id = 4242;

-- 8. Restore the visibility of the customer index.
ALTER TABLE invisible_index_orders
    ALTER INDEX idx_customer_id VISIBLE;

-- 9. Run the lookup again to verify the restored plan.
EXPLAIN ANALYZE FORMAT=TREE
SELECT order_id, order_total
FROM invisible_index_orders
WHERE customer_id = 4242;
```
