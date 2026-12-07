```sql
-- 1. Create the products table with JSON tags.
CREATE TABLE json_overlaps_products (
    product_id INT UNSIGNED NOT NULL PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    tags JSON NOT NULL
) ENGINE = InnoDB;

-- 2. Add five products with different tags.
INSERT INTO json_overlaps_products
    (product_id, product_name, tags)
VALUES
    (1, 'Hoodie',   JSON_ARRAY('sale', 'clothing')),
    (2, 'Mug',      JSON_ARRAY('clearance', 'kitchen')),
    (3, 'Backpack', JSON_ARRAY('sale', 'clearance')),
    (4, 'Cap',      JSON_ARRAY('clothing', 'new')),
    (5, 'Notebook', JSON_ARRAY());

-- 3. Explore the product tags.
SELECT product_name, tags
FROM json_overlaps_products
ORDER BY product_id;

-- 4. Find products with either requested tag.
SELECT product_name, tags
FROM json_overlaps_products
WHERE JSON_OVERLAPS(
    tags,
    JSON_ARRAY('sale', 'clearance')
)
ORDER BY product_id;

-- 5. JSON numbers and strings are different types.
SELECT
    JSON_OVERLAPS(
        JSON_ARRAY(6), JSON_ARRAY('6')
    ) AS number_vs_string,
    JSON_OVERLAPS(
        JSON_ARRAY(6), JSON_ARRAY(6)
    ) AS matching_numbers,
    JSON_OVERLAPS(
        JSON_ARRAY('6'), JSON_ARRAY('6')
    ) AS matching_strings;
```
