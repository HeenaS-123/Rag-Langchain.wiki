Top 3 Salaries per Department

WITH RankedSalaries AS (
    SELECT e.*, 
           DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) rnk
    FROM emp e
) 
SELECT *
From RankedSalaries
WHERE rnk <= 3;
-----------------
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 3;

-----------------
Find Gaps in Sequence (Missing IDs)
SELECT t1.id + 1 AS missing_id
FROM emp t1
LEFT JOIN emp t2 ON t1.id + 1 = t2.id
WHERE t2.id IS NULL;

-------------
Pivot Data (Rows to Columns)
SELECT 
    dept_id,
    SUM(CASE WHEN gender = 'M' THEN 1 ELSE 0 END) AS male_count,
    SUM(CASE WHEN gender = 'F' THEN 1 ELSE 0 END) AS female_count
FROM emp
GROUP BY dept_id;
------------------
Get Latest Record per Group
SELECT *
FROM emp e
WHERE join_date = (
    SELECT MAX(join_date)
    FROM emp
    WHERE dept_id = e.dept_id
);
-------------------
Detect Duplicate Rows Based on Multiple Columns
SELECT col1, col2, COUNT(*)
FROM table1
GROUP BY col1, col2
HAVING COUNT(*) > 1;

----------------

Cumulative Percentage
SELECT 
    salary,
    SUM(salary) OVER (ORDER BY salary) / SUM(salary) OVER () * 100 AS cumulative_pct
FROM emp;


SELECT id, salary,
       SUM(salary) OVER (ORDER BY id) AS running_total
FROM emp;

-------------
Find First and Last Record per Group
SELECT *
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY join_date ASC) rn1,
           ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY join_date DESC) rn2
    FROM emp
) t
WHERE rn1 = 1 OR rn2 = 1;

---------------
Top 2 Products per Category (Very Common)
SELECT *
FROM (
    SELECT product_id, category, sales,
           DENSE_RANK() OVER (PARTITION BY category ORDER BY sales DESC) rnk
    FROM products
) t
WHERE rnk <= 2;

-----------------------

Find 3rd Highest Salary
SELECT DISTINCT salary
FROM emp e1
WHERE 2 = (
    SELECT COUNT(DISTINCT salary)
    FROM emp e2
    WHERE e2.salary > e1.salary
);
--------------------
Second Highest Salary (Simple)
SELECT MAX(salary)
FROM emp
WHERE salary < (SELECT MAX(salary) FROM emp);

------------------------
Find Customers Who Placed Orders on Consecutive Days
SELECT customer_id
FROM (
    SELECT customer_id, order_date,
           LAG(order_date) OVER (PARTITION BY customer_id ORDER BY order_date) prev_date
    FROM orders
) t
WHERE DATEDIFF(order_date, prev_date) = 1;
---------------------
Find Median Salary(Median salary = the salary that lies exactly in the middle of sorted salary values)
SELECT AVG(salary) AS median
FROM (
    SELECT salary,
           ROW_NUMBER() OVER (ORDER BY salary) rn,
           COUNT(*) OVER () cnt
    FROM emp
) t
WHERE rn IN ((cnt+1)/2, (cnt+2)/2);
---------------------
Find Cancellation Rate
SELECT 
    COUNT(CASE WHEN status = 'cancelled' THEN 1 END) * 100.0 / COUNT(*) AS cancel_rate
FROM orders;
-----------------------

Fetch Alternate Records
SELECT *
FROM emp
WHERE MOD(id, 2) = 0;
--------------------
Delete Duplicate Records
DELETE e1 FROM emp e1
JOIN emp e2
ON e1.email = e2.email
AND e1.id > e2.id;
___________

👉 RANK = “gaps” 1,1,3,4
👉 DENSE_RANK = “no gaps” 1,1,2,3

Running total of sales
SELECT
    sale_date,
    amount,
    SUM(amount) OVER (
        ORDER BY sale_date
    ) AS running_total
FROM sales;

Running total by customer
SELECT
    customer_id,
    sale_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY sale_date
    ) AS running_total
FROM sales;