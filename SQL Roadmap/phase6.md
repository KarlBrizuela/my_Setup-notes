# SQL Learning Notes

# Phase 6 – SQL Subqueries and Advanced Queries


## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [Understanding Subqueries](#01-understanding-subqueries) |
| 02 | [Subqueries in WHERE](#02-subqueries-in-where) |
| 03 | [Subqueries in SELECT](#03-subqueries-in-select) |
| 04 | [Subqueries in FROM](#04-subqueries-in-from) |
| 05 | [EXISTS and NOT EXISTS](#05-exists-and-not-exists) |
| 06 | [ANY and ALL](#06-any-and-all) |
| 07 | [UNION and UNION ALL](#07-union-and-union-all) |
| 08 | [Common Table Expressions (CTE)](#08-common-table-expressions-cte) |
| 09 | [Recursive CTE](#09-recursive-cte) |
| 10 | [Window Functions](#10-window-functions) |
| 11 | [ROW_NUMBER()](#11-row_number) |
| 12 | [RANK() and DENSE_RANK()](#12-rank-and-dense_rank) |
| 13 | [PARTITION BY](#13-partition-by) |
| 14 | [LAG() and LEAD()](#14-lag-and-lead) |

---

# Sample Database for Phase 6

Gagamit tayo ng employee database para sa examples.

### Employees Table

| employee_id | employee_name | department | salary |
|---:|---|---|---:|
| 1 | Ana | IT | 50000 |
| 2 | Mark | HR | 35000 |
| 3 | Lea | IT | 60000 |
| 4 | John | Finance | 45000 |
| 5 | Peter | HR | 40000 |
| 6 | Maria | Finance | 55000 |
| 7 | Carlo | IT | 50000 |

### Orders Table

| order_id | customer_name | total_amount |
|---:|---|---:|
| 101 | Ana | 5000 |
| 102 | Mark | 3000 |
| 103 | Lea | 7000 |
| 104 | Ana | 2000 |
| 105 | John | 4000 |

---

## 01. Understanding Subqueries

Ang **Subquery** ay isang SQL query na nasa loob ng another SQL query.

Tinatawag din itong nested query.

Ginagamit ito kapag kailangan mo munang kumuha ng information bago mo magawa ang main query.

### Basic Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name = (
    SELECT column_name
    FROM another_table
    WHERE condition
);
```

### Example

Gusto nating malaman kung sinong employees ang may salary na mas mataas sa average salary.

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Explanation:

1. Inner query – Kinukuha ang average salary.
2. Outer query – Hinahanap ang employees na mas mataas ang salary kaysa average.

Result:

| employee_name | salary |
|---|---:|
| Ana | 50000 |
| Lea | 60000 |
| Maria | 55000 |

### Types of Subqueries

| Type | Meaning |
|---|---|
| Single-row Subquery | Returns one row |
| Multiple-row Subquery | Returns multiple rows |
| Scalar Subquery | Returns one value |
| Correlated Subquery | Depends on the outer query |

**Analogy:** Parang nagtatanong ka muna sa isang tao para makuha ang sagot, tapos gagamitin mo ang sagot na iyon para sagutin ang main question.

**Remember:** Subquery = Query inside another query.

---

## 02. Subqueries in WHERE

Ang subquery sa `WHERE` ay ginagamit para mag-filter ng records based sa result ng another query.

### Example 1: Employees with Above-Average Salary

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > (
    SELECT AVG(salary)
    FROM employees
);
```

Meaning:

Ipakita lang ang employees na mas mataas ang salary kaysa average salary.

### Example 2: Employees from IT Department

```sql
SELECT employee_name
FROM employees
WHERE department_id = (
    SELECT department_id
    FROM departments
    WHERE department_name = 'IT'
);
```

Meaning:

Hanapin ang employees na kabilang sa IT department.

### Example 3: Using IN

```sql
SELECT employee_name
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE location = 'Manila'
);
```

Meaning:

Hanapin ang employees na kabilang sa departments located in Manila.

**Remember:**

- `WHERE` filters records.
- Subquery provides the value or values used for filtering.
- Use `=` when the subquery returns a single value.
- Use `IN` when the subquery can return multiple values.

---

## 03. Subqueries in SELECT

Puwede ring gumamit ng subquery sa `SELECT` statement.

Usually, ginagamit ito para mag-display ng calculated value kasama ng bawat record.

### Example: Display Average Salary

```sql
SELECT
    employee_name,
    salary,
    (
        SELECT AVG(salary)
        FROM employees
    ) AS average_salary
FROM employees;
```

Result:

| employee_name | salary | average_salary |
|---|---:|---:|
| Ana | 50000 | 47142.86 |
| Mark | 35000 | 47142.86 |
| Lea | 60000 | 47142.86 |
| John | 45000 | 47142.86 |
| Peter | 40000 | 47142.86 |
| Maria | 55000 | 47142.86 |
| Carlo | 50000 | 47142.86 |

Explanation:

- `employee_name` – Name ng employee.
- `salary` – Salary ng employee.
- Subquery – Kinukuha ang average salary ng lahat.
- `average_salary` – Pangalan ng bagong output column.

### Important

Ang subquery sa SELECT list ay karaniwang scalar subquery, meaning one value lang ang dapat ibalik.

**Remember:** Subquery in SELECT = Display a calculated or related value as a column.

---

## 04. Subqueries in FROM

Puwede ring maglagay ng subquery sa `FROM` clause.

Ang result ng subquery ay ginagamit bilang temporary table.

Tinatawag din itong **Derived Table**.

### Example: Average Salary Per Department

```sql
SELECT
    department,
    average_salary
FROM (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department
) AS department_summary;
```

Result:

| department | average_salary |
|---|---:|
| IT | 53333.33 |
| HR | 37500 |
| Finance | 50000 |

Explanation:

1. Inner query – Kinukuha ang average salary per department.
2. Outer query – Kinukuha ang department at average salary mula sa temporary result.
3. `department_summary` – Alias ng derived table.

### Why Use Subqueries in FROM?

Useful ito kapag gusto mong:

- Gumawa muna ng summarized data.
- Mag-filter ng aggregated results.
- Gumamit ng query result bilang temporary table.
- Ihiwalay ang complicated calculations.

**Remember:** Subquery in FROM = Temporary result table.

---

## 05. EXISTS and NOT EXISTS

Ang `EXISTS` at `NOT EXISTS` ay ginagamit para malaman kung may matching records sa subquery.

### EXISTS

Ang `EXISTS` ay nagre-return ng TRUE kapag may kahit isang matching record ang subquery.

Example:

Gusto nating malaman kung sinong customers ang may orders.

```sql
SELECT customer_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

Meaning:

Ipakita ang customers na may at least one matching order.

### NOT EXISTS

Ang `NOT EXISTS` ay nagre-return ng TRUE kapag walang matching records ang subquery.

Example:

```sql
SELECT customer_name
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```

Meaning:

Ipakita ang customers na walang orders.

### EXISTS vs NOT EXISTS

| EXISTS | NOT EXISTS |
|---|---|
| Checks if matching records exist | Checks if matching records do not exist |
| TRUE if at least one row exists | TRUE if no rows exist |

### Why SELECT 1?

```sql
SELECT 1
```

Hindi mahalaga ang actual selected value sa EXISTS. Ang chine-check lang nito ay kung may row na ibinalik ang subquery.

**Remember:**

- EXISTS = May matching record.
- NOT EXISTS = Walang matching record.

---

## 06. ANY and ALL

Ang `ANY` at `ALL` ay ginagamit kasama ng comparison operators para mag-compare ng value sa results ng subquery.

### ANY

Ang `ANY` ay nangangahulugang sapat na may kahit isang value na pumasa sa comparison.

Example:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > ANY (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

Meaning:

Hanapin ang employees na ang salary ay mas mataas kaysa kahit isa sa HR salaries.

HR salaries:

- 35000
- 40000

Ang condition ay TRUE kapag mas mataas ang salary sa at least one of those values.

### ALL

Ang `ALL` ay nangangahulugang kailangang pumasa sa comparison ang lahat ng values.

Example:

```sql
SELECT employee_name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary
    FROM employees
    WHERE department = 'HR'
);
```

Meaning:

Hanapin ang employees na mas mataas ang salary kaysa sa lahat ng HR salaries.

### ANY vs ALL

| ANY | ALL |
|---|---|
| At least one value must satisfy the condition | Every value must satisfy the condition |
| One match is enough | All values must match |

### Quick Example

Assume these values:

```text
HR Salaries:
35000
40000
```

| Salary | Greater than ANY | Greater than ALL |
|---:|---|---|
| 36000 | TRUE | FALSE |
| 39000 | TRUE | FALSE |
| 45000 | TRUE | TRUE |
| 30000 | FALSE | FALSE |

**Remember:**

- ANY = At least one.
- ALL = Every value.

Note: Kapag empty ang subquery result, may special SQL truth behavior ang ANY at ALL. Mag-ingat din sa NULL values.

---

## 07. UNION and UNION ALL

Ang `UNION` at `UNION ALL` ay ginagamit para pagsamahin ang results ng dalawang or more SELECT statements.

### UNION

Ang `UNION` ay nag-aalis ng duplicate rows.

Example:

```sql
SELECT employee_name AS name
FROM employees
WHERE department = 'IT'

UNION

SELECT employee_name AS name
FROM employees
WHERE salary >= 50000;
```

Meaning:

Pagsamahin ang dalawang results at tanggalin ang duplicate rows.

### UNION ALL

Ang `UNION ALL` ay pinagsasama ang results pero pinapanatili ang duplicates.

```sql
SELECT employee_name AS name
FROM employees
WHERE department = 'IT'

UNION ALL

SELECT employee_name AS name
FROM employees
WHERE salary >= 50000;
```

Kung si Ana ay nasa parehong result, dalawang beses siyang lalabas.

### UNION vs UNION ALL

| UNION | UNION ALL |
|---|---|
| Removes duplicates | Keeps duplicates |
| Performs duplicate elimination | Does not eliminate duplicates |
| May require extra processing | Often faster when duplicates are acceptable |

### Important Rules

Para gumana ang UNION:

1. Dapat pareho ang number of columns.
2. Dapat compatible ang data types ng corresponding columns.
3. Same order dapat ang columns.
4. Ang column names ng final result ay normally based sa first SELECT.

Example:

```sql
SELECT full_name, age
FROM students

UNION

SELECT employee_name, age
FROM employees;
```

**Remember:**

- UNION = Combine and remove duplicates.
- UNION ALL = Combine and keep duplicates.

---

## 08. Common Table Expressions (CTE)

Ang **CTE** ay temporary named result set na puwede mong gamitin sa isang SQL statement.

Ginagamit ito para gawing mas readable at organized ang complicated queries.

CTE stands for Common Table Expression.

### Basic Syntax

```sql
WITH cte_name AS (
    SELECT column_name
    FROM table_name
)
SELECT *
FROM cte_name;
```

### Example: Employees with Above-Average Salary

```sql
WITH average_salary AS (
    SELECT AVG(salary) AS avg_salary
    FROM employees
)
SELECT
    employee_name,
    salary
FROM employees
WHERE salary > (
    SELECT avg_salary
    FROM average_salary
);
```

Explanation:

1. `WITH` – Nagde-declare ng CTE.
2. `average_salary` – Pangalan ng CTE.
3. Inner SELECT – Kinukuha ang average salary.
4. Main SELECT – Ginagamit ang result ng CTE.

### Multiple CTEs

Puwede ring gumawa ng multiple CTEs.

```sql
WITH department_summary AS (
    SELECT
        department,
        AVG(salary) AS average_salary
    FROM employees
    GROUP BY department
),
high_salary_departments AS (
    SELECT department
    FROM department_summary
    WHERE average_salary > 45000
)
SELECT *
FROM high_salary_departments;
```

### CTE vs Subquery

| CTE | Subquery |
|---|---|
| Uses WITH | Nested inside another query |
| Has a name | Usually no separate name |
| Can improve readability | Useful for smaller nested operations |
| Can be referenced multiple times in the same statement | Often repeated when needed |

**Remember:** CTE = Named temporary result set for a SQL statement.

---

## 09. Recursive CTE

Ang **Recursive CTE** ay isang CTE na paulit-ulit na gumagamit ng sarili nitong result para makagawa ng additional rows.

Useful ito para sa hierarchical data at repeated sequences.

Examples:

- Employee and manager hierarchy.
- Organization charts.
- Category and subcategory trees.
- Number sequences.

### Basic Structure

```sql
WITH RECURSIVE cte_name AS (

    -- Anchor Member
    SELECT initial_value

    UNION ALL

    -- Recursive Member
    SELECT next_value
    FROM cte_name
    WHERE condition

)
SELECT *
FROM cte_name;
```

### Example: Generate Numbers 1 to 5

```sql
WITH RECURSIVE numbers AS (

    SELECT 1 AS number

    UNION ALL

    SELECT number + 1
    FROM numbers
    WHERE number < 5

)
SELECT *
FROM numbers;
```

Result:

| number |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |

### Explanation

**Step 1: Anchor Member**

```sql
SELECT 1 AS number
```

Ito ang starting value.

**Step 2: Recursive Member**

```sql
SELECT number + 1
FROM numbers
WHERE number < 5
```

Dinadagdagan ng 1 ang previous value.

**Step 3: Stop Condition**

```sql
WHERE number < 5
```

Kapag umabot na sa 5, wala nang next row na gagawin.

### Two Important Parts

| Part | Purpose |
|---|---|
| Anchor Member | Starting result |
| Recursive Member | Generates next results |

**Remember:** Recursive CTE = CTE that refers to itself.

Important: Laging maglagay ng proper stopping condition para maiwasan ang infinite recursion. Exact syntax and recursion limits depend on your database system.

---

## 10. Window Functions

Ang **Window Functions** ay ginagamit para mag-compute ng values across related rows nang hindi pinagsasama o nire-reduce ang rows into one result.

Unlike `GROUP BY`, pinapanatili ng Window Functions ang individual rows.

### Basic Syntax

```sql
SELECT
    column_name,
    window_function() OVER (
        PARTITION BY column_name
        ORDER BY column_name
    )
FROM table_name;
```

### Example: Display Salary and Average Salary

```sql
SELECT
    employee_name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS department_average
FROM employees;
```

Result:

| employee_name | department | salary | department_average |
|---|---|---:|---:|
| Ana | IT | 50000 | 53333.33 |
| Mark | HR | 35000 | 37500 |
| Lea | IT | 60000 | 53333.33 |
| John | Finance | 45000 | 50000 |
| Peter | HR | 40000 | 37500 |
| Maria | Finance | 55000 | 50000 |
| Carlo | IT | 50000 | 53333.33 |

### GROUP BY vs Window Functions

**GROUP BY:**

```sql
SELECT
    department,
    AVG(salary) AS average_salary
FROM employees
GROUP BY department;
```

Result: Isang row lang bawat department.

**Window Function:**

```sql
SELECT
    employee_name,
    department,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS average_salary
FROM employees;
```

Result: Nananatili ang bawat employee row.

**Remember:**

- GROUP BY = Groups rows into summary results.
- Window Function = Calculates across rows while preserving individual rows.
- OVER() = Defines the window of rows used by the function.

---

## 11. ROW_NUMBER()

Ang `ROW_NUMBER()` ay isang Window Function na nagbibigay ng unique sequential number sa bawat row.

### Basic Syntax

```sql
ROW_NUMBER() OVER (
    ORDER BY column_name
)
```

### Example: Number Employees by Salary

```sql
SELECT
    employee_name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

Result:

| employee_name | salary | row_num |
|---|---:|---:|
| Lea | 60000 | 1 |
| Maria | 55000 | 2 |
| Ana | 50000 | 3 |
| Carlo | 50000 | 4 |
| John | 45000 | 5 |
| Peter | 40000 | 6 |
| Mark | 35000 | 7 |

Note: Kapag tied ang values, walang guaranteed order sa tied rows unless magdagdag ka ng secondary sort column.

### ROW_NUMBER with PARTITION BY

```sql
SELECT
    employee_name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC, employee_id
    ) AS row_num
FROM employees;
```

Meaning:

Bawat department ay magkakaroon ng sariling numbering.

### Common Use Cases

- Numbering records.
- Finding the first row per group.
- Removing duplicates using a ranking query.
- Pagination.

**Remember:** ROW_NUMBER = Unique sequential numbering per window.

---

## 12. RANK() and DENSE_RANK()

Ang `RANK()` at `DENSE_RANK()` ay ginagamit para magbigay ng ranking sa records.

Pareho silang nagha-handle ng tied values, pero magkaiba ang numbering after a tie.

### RANK()

Kapag may tie, pareho ang rank at may skipped number pagkatapos.

Example:

```sql
SELECT
    employee_name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Result:

| employee_name | salary | salary_rank |
|---|---:|---:|
| Lea | 60000 | 1 |
| Maria | 55000 | 2 |
| Ana | 50000 | 3 |
| Carlo | 50000 | 3 |
| John | 45000 | 5 |
| Peter | 40000 | 6 |
| Mark | 35000 | 7 |

Mapapansin mo na walang rank 4 dahil tied ang Ana at Carlo sa rank 3.

### DENSE_RANK()

Walang skipped number kahit may tie.

```sql
SELECT
    employee_name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Result:

| employee_name | salary | salary_rank |
|---|---:|---:|
| Lea | 60000 | 1 |
| Maria | 55000 | 2 |
| Ana | 50000 | 3 |
| Carlo | 50000 | 3 |
| John | 45000 | 4 |
| Peter | 40000 | 5 |
| Mark | 35000 | 6 |

### ROW_NUMBER vs RANK vs DENSE_RANK

| Function | Handles Ties | Skips Numbers |
|---|---|---|
| ROW_NUMBER() | Assigns unique numbers | No |
| RANK() | Same rank for ties | Yes |
| DENSE_RANK() | Same rank for ties | No |

**Remember:**

- ROW_NUMBER = Unique number.
- RANK = Ranking with skipped numbers.
- DENSE_RANK = Ranking without skipped numbers.

---

## 13. PARTITION BY

Ang `PARTITION BY` ay ginagamit sa Window Functions para hatiin ang records into groups or partitions.

Similar ito sa GROUP BY in terms of grouping, pero hindi nito nire-reduce ang individual rows.

### Example: Ranking Employees Per Department

```sql
SELECT
    employee_name,
    department,
    salary,
    RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS department_rank
FROM employees;
```

Result:

| employee_name | department | salary | department_rank |
|---|---|---:|---:|
| Lea | IT | 60000 | 1 |
| Ana | IT | 50000 | 2 |
| Carlo | IT | 50000 | 2 |
| Maria | Finance | 55000 | 1 |
| John | Finance | 45000 | 2 |
| Peter | HR | 40000 | 1 |
| Mark | HR | 35000 | 2 |

### Explanation

```sql
PARTITION BY department
```

Hinahati ang employees according to department.

```sql
ORDER BY salary DESC
```

Inaayos ang salary from highest to lowest within each department.

```sql
RANK()
```

Nagbibigay ng ranking sa bawat department.

### PARTITION BY vs GROUP BY

| PARTITION BY | GROUP BY |
|---|---|
| Used with Window Functions | Used for aggregation |
| Keeps individual rows | Groups rows into summary results |
| Calculates within each partition | Calculates per group |

**Remember:** PARTITION BY = Group records for window calculations without removing individual rows.

---

## 14. LAG() and LEAD()

Ang `LAG()` at `LEAD()` ay Window Functions na ginagamit para ma-access ang values from previous or next rows.

### LAG()

Ang `LAG()` ay ginagamit para makuha ang value mula sa previous row.

### Basic Syntax

```sql
LAG(column_name, offset, default_value)
OVER (
    ORDER BY column_name
)
```

### Example

```sql
SELECT
    employee_name,
    salary,
    LAG(salary) OVER (
        ORDER BY salary
    ) AS previous_salary
FROM employees;
```

Meaning:

Ipakita ang salary ng current employee at salary ng previous row.

### LEAD()

Ang `LEAD()` naman ay ginagamit para makuha ang value mula sa next row.

```sql
SELECT
    employee_name,
    salary,
    LEAD(salary) OVER (
        ORDER BY salary
    ) AS next_salary
FROM employees;
```

Meaning:

Ipakita ang salary ng current employee at salary ng next row.

### LAG vs LEAD

| LAG() | LEAD() |
|---|---|
| Gets previous row value | Gets next row value |
| Looks backward | Looks forward |
| Useful for previous-period comparisons | Useful for upcoming-period comparisons |

### Example with Sales Data

Imagine may monthly sales ka:

| month | sales |
|---|---:|
| January | 10000 |
| February | 15000 |
| March | 12000 |
| April | 18000 |

Query:

```sql
SELECT
    month,
    sales,
    LAG(sales) OVER (
        ORDER BY month_number
    ) AS previous_sales,
    LEAD(sales) OVER (
        ORDER BY month_number
    ) AS next_sales
FROM monthly_sales;
```

Result:

| month | sales | previous_sales | next_sales |
|---|---:|---:|---:|
| January | 10000 | NULL | 15000 |
| February | 15000 | 10000 | 12000 |
| March | 12000 | 15000 | 18000 |
| April | 18000 | 12000 | NULL |

**Remember:**

- LAG = Previous row.
- LEAD = Next row.
- Kapag walang previous o next row, NULL ang default result unless nagbigay ka ng default value.

---

# Quick SQL Cheat Sheet

| Goal | SQL |
|---|---|
| Query inside another query | Subquery |
| Filter using another query | Subquery in WHERE |
| Display calculated value | Subquery in SELECT |
| Use query as temporary table | Subquery in FROM |
| Check if records exist | EXISTS |
| Check if records do not exist | NOT EXISTS |
| Compare against at least one value | ANY |
| Compare against every value | ALL |
| Combine and remove duplicates | UNION |
| Combine and keep duplicates | UNION ALL |
| Create named temporary result | WITH / CTE |
| Create recursive query | WITH RECURSIVE |
| Calculate across rows | Window Functions |
| Assign unique row numbers | ROW_NUMBER() |
| Rank with skipped numbers | RANK() |
| Rank without skipped numbers | DENSE_RANK() |
| Divide window into groups | PARTITION BY |
| Get previous row value | LAG() |
| Get next row value | LEAD() |

---

# Important Reminders

1. A Subquery is a query inside another query.
2. Subqueries can be used in WHERE, SELECT, and FROM.
3. EXISTS checks whether matching records exist.
4. NOT EXISTS checks whether matching records do not exist.
5. ANY requires at least one comparison to be TRUE.
6. ALL requires every comparison to be TRUE.
7. UNION removes duplicates.
8. UNION ALL keeps duplicates.
9. CTE makes complex queries easier to read.
10. Recursive CTE can generate sequences and traverse hierarchical data.
11. Window Functions preserve individual rows.
12. ROW_NUMBER gives every row a unique sequence number.
13. RANK skips numbers after ties.
14. DENSE_RANK does not skip numbers after ties.
15. PARTITION BY divides rows into groups for window calculations.
16. LAG accesses previous row values.
17. LEAD accesses next row values.
18. Always use ORDER BY when row sequence matters.
19. Window Functions and CTE syntax may vary slightly depending on the database system.

---

# Phase 6 Completed!

