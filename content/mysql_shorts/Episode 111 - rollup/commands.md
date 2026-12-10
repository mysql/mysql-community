```sql
-- 1. Off-camera setup: destructively replace only this episode's table.
DROP TABLE IF EXISTS rollup_sales;

-- 2. Create the sales table.
CREATE TABLE rollup_sales (
    sale_id INT UNSIGNED NOT NULL PRIMARY KEY,
    category VARCHAR(30) NOT NULL,
    amount DECIMAL(10, 2) NOT NULL
) ENGINE = InnoDB;

-- 3. Add six sales across three categories.
INSERT INTO rollup_sales (sale_id, category, amount)
VALUES
    (1, 'Clothing', 120.00),
    (2, 'Clothing',  80.00),
    (3, 'Kitchen',   45.00),
    (4, 'Kitchen',   55.00),
    (5, 'Outdoors',  90.00),
    (6, 'Outdoors',  60.00);

-- 4. Q1: Total sales by category
SELECT category, SUM(amount) AS total_sales
FROM rollup_sales
GROUP BY category
ORDER BY category;

-- 5. Q2: Add a grand total
SELECT category, SUM(amount) AS total_sales
FROM rollup_sales
GROUP BY category WITH ROLLUP
ORDER BY GROUPING(category), category;

-- 6. Q3: Label the grand total
SELECT
    IF(GROUPING(category), 'Grand total', category) AS category,
    SUM(amount) AS total_sales
FROM rollup_sales
GROUP BY category WITH ROLLUP
ORDER BY GROUPING(category), rollup_sales.category;
```
