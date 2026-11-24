```sql
-- 1. Remove the demo table before recreating it.
-- Destructive reset: removes only this episode's table.
DROP TABLE IF EXISTS watch_orders;

-- 2. Create the orders table with an auto-incrementing ID and an order total.
CREATE TABLE watch_orders (
    order_id INT UNSIGNED NOT NULL AUTO_INCREMENT,
    order_total DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id)
) ENGINE = InnoDB;

-- 4. Add five sample orders with different totals.
INSERT INTO watch_orders (order_total) VALUES
    (19.95),
    (29.95),
    (9.95),
    (49.95),
    (14.95);
```

**5. Insert a new order every two seconds.**

In one terminal tab, connect to MySQL Shell, switch to SQL mode, and select
the `mysql_shorts` schema. Use `\watch query` to repeatedly insert an order
with a random total. Press Ctrl+C to stop watching.

```shell
\sql
USE mysql_shorts;
\watch query --interval=4 INSERT INTO watch_orders (order_total) VALUES (ROUND(20 + RAND() * 80, 2))
```

**6. Watch the order count and sales total update every two seconds.**

In another terminal tab, connect to MySQL Shell, switch to SQL mode, and select
the same schema. Use `\watch query` to repeatedly display the order count and
sum of order totals as new orders arrive. Press Ctrl+C to stop watching.

```shell
\sql
USE mysql_shorts;
\watch query --interval=2 SELECT COUNT(*) AS orders, SUM(order_total) AS sales FROM watch_orders
```