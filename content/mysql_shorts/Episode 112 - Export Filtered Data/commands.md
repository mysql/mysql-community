Start in interactive MySQL Shell in SQL mode with the existing `mysql_shorts` schema selected. Run steps 1–2 before recording. Enter the demo steps one at a time. Step 5 switches the prompt to JavaScript. Step 7 uses `cat` on macOS or Linux.

Start MySQL Shell from a dedicated writable demo directory. Step 1 drops the episode table if it exists, and step 6 overwrites `shipped_orders.csv` in the Shell's current working directory if that file exists.

```sql
-- 1. Recreate the episode table. This drops only export_orders.
DROP TABLE IF EXISTS export_orders;

CREATE TABLE export_orders (
    order_id INT UNSIGNED NOT NULL PRIMARY KEY,
    status VARCHAR(12) NOT NULL,
    total DECIMAL(8, 2) NOT NULL
) ENGINE = InnoDB;

-- 2. Add five orders with three different statuses.
INSERT INTO export_orders (order_id, status, total)
VALUES
    (101, 'pending',   24.50),
    (102, 'shipped',   39.00),
    (103, 'cancelled', 15.00),
    (104, 'shipped',   62.75),
    (105, 'pending',   18.25);

-- 3. Show all five orders in SQL mode.
SELECT order_id, status, total FROM export_orders ORDER BY order_id;

-- 4. Preview the rows that should go into the CSV.
SELECT order_id, status, total FROM export_orders
WHERE status = 'shipped' ORDER BY order_id;

-- 5. Switch MySQL Shell to JavaScript mode.
\js

-- 6. Export the shipped orders to CSV.
util.exportTable("export_orders", "shipped_orders.csv", {where: "status = 'shipped'", dialect: "csv"});

-- 7. Display the CSV on macOS or Linux.
\system cat shipped_orders.csv
```
