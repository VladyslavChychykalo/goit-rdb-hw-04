SELECT *
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id;

SELECT COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id;

SELECT COUNT(*) AS row_count
FROM order_details od
RIGHT JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
RIGHT JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
LEFT JOIN suppliers s ON p.supplier_id = s.id;

-- Maybe its a mistake but
-- LEFT and RIGHT JOIN don’t change the row count because every row in the “outer” table already has a matching row in the joined tables.
-- The database has full referential integrity (foreign keys), so there are no unmatched rows.

SELECT COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE e.employee_id > 3 AND e.employee_id <= 10;

SELECT 
	cat.name AS category_name,
    AVG(od.quantity) AS avarege_quntity,
    COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE e.employee_id > 3 AND e.employee_id <= 10
GROUP BY category_name;

SELECT 
	cat.name AS category_name,
    AVG(od.quantity) AS avarege_quntity,
    COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE e.employee_id > 3 AND e.employee_id <= 10
GROUP BY category_name
HAVING avarege_quntity > 21;

SELECT 
	cat.name AS category_name,
    AVG(od.quantity) AS avarege_quntity,
    COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE e.employee_id > 3 AND e.employee_id <= 10
GROUP BY category_name
HAVING avarege_quntity > 21
ORDER BY row_count DESC;

SELECT 
	cat.name AS category_name,
    AVG(od.quantity) AS avarege_quntity,
    COUNT(*) AS row_count
FROM order_details od
INNER JOIN orders o ON od.order_id = o.id
INNER JOIN customers c ON o.customer_id = c.id
INNER JOIN products p ON od.product_id = p.id
INNER JOIN categories cat ON p.category_id = cat.id
INNER JOIN employees e ON o.employee_id = e.employee_id
INNER JOIN shippers sh ON o.shipper_id = sh.id
INNER JOIN suppliers s ON p.supplier_id = s.id
WHERE e.employee_id > 3 AND e.employee_id <= 10
GROUP BY category_name
HAVING avarege_quntity > 21
ORDER BY row_count DESC
LIMIT 4 OFFSET 1;
