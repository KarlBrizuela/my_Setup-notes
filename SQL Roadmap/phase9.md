# Phase 9 – SQL Indexes and Query Optimization

## Lesson Roadmap

| Lesson | Topic |
|---|---|
| 01 | Understanding Database Indexes |
| 02 | CREATE INDEX |
| 03 | Single vs Composite Index |
| 04 | Unique Index |
| 05 | Clustered vs Non-Clustered Index |
| 06 | EXPLAIN |
| 07 | Query Execution Plans |
| 08 | Avoiding Full Table Scans |
| 09 | N+1 Query Problem |
| 10 | Query Optimization Techniques |

---

# 01 – Understanding Database Indexes

## What is a Database Index?

Ang **Database Index** ay isang data structure na ginagamit ng database para mas mabilis mahanap ang records sa isang table.

Instead na isa-isahin ng database ang lahat ng rows, puwede nitong gamitin ang index para mabilis na mahanap ang hinahanap na data.

### Simple Analogy

Imagine na may libro kang 1,000 pages.

Gusto mong hanapin ang topic na "Database".

**Without Index:**

Kailangan mong buksan at basahin ang bawat page hanggang makita mo ang topic.

**With Index:**

Titingin ka lang sa index sa likod ng libro para malaman kung anong page matatagpuan ang topic.

Ganoon din ang database index.

## Example Without Index

Imagine na may `employees` table:

| employee_id | name | department |
|---:|---|---|
| 1 | Juan | IT |
| 2 | Pedro | HR |
| 3 | Maria | IT |
| 4 | Ana | Finance |
| 5 | Carlo | HR |

Query:

```sql
SELECT *
FROM employees
WHERE name = 'Maria';
```

Kung walang suitable index ang `name`, maaaring i-check ng database ang maraming rows para mahanap si Maria.

Ito ang tinatawag na **Full Table Scan**.

## Example With Index

Kapag may index ang `name` column, puwedeng gamitin ng database ang index para mas mabilis mahanap ang record.

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Query:

```sql
SELECT *
FROM employees
WHERE name = 'Maria';
```

Mas may pagkakataon na gumamit ang database ng index sa paghahanap.

## Advantages of Indexes

- Mas mabilis ang searching gamit ang indexed columns.
- Puwedeng mapabilis ang sorting at filtering.
- Puwedeng mapabilis ang JOIN operations.
- Nakakatulong sa query performance.

## Disadvantages of Indexes

- Kumakain ng additional storage.
- May additional work kapag nag-INSERT ng data.
- May additional work kapag nag-UPDATE ng indexed columns.
- May additional work kapag nag-DELETE ng records.

## Remember

Ang index ay hindi automatic na nagpapabilis sa lahat ng queries.

Kailangan piliin ang tamang columns at index design.

---

# 02 – CREATE INDEX

## What is CREATE INDEX?

Ang `CREATE INDEX` ay SQL command na ginagamit para gumawa ng index sa isang table.

## Syntax

```sql
CREATE INDEX index_name
ON table_name(column_name);
```

### Example

Gumawa tayo ng index sa `name` column ng employees table.

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Explanation:

- `CREATE INDEX` – Gumagawa ng index.
- `idx_employee_name` – Pangalan ng index.
- `employees` – Table na lalagyan ng index.
- `name` – Column na gagamitin ng index.

## Using the Index

Hindi mo kailangang baguhin ang SELECT query para tawagin ang index.

```sql
SELECT *
FROM employees
WHERE name = 'Juan';
```

Ang database optimizer ang magdedesisyon kung gagamitin nito ang index.

## Creating an Index on Multiple Columns

```sql
CREATE INDEX idx_department_salary
ON employees(department, salary);
```

Ang index na ito ay gumagamit ng dalawang columns.

Tatalakayin natin nang mas detalyado ang composite indexes sa susunod na lesson.

## Dropping an Index

Kung hindi mo na kailangan ang index, puwede mo itong tanggalin.

MySQL syntax:

```sql
DROP INDEX idx_employee_name
ON employees;
```

## Checking Existing Indexes

Sa MySQL:

```sql
SHOW INDEX FROM employees;
```

## Remember

- `CREATE INDEX` = Gumawa ng index.
- `DROP INDEX` = Tanggalin ang index.
- `SHOW INDEX` = Tingnan ang existing indexes.

---

# 03 – Single vs Composite Index

## What is a Single Index?

Ang **Single Index** ay index na gumagamit lamang ng isang column.

### Example

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Ang index ay nasa `name` column lamang.

Query:

```sql
SELECT *
FROM employees
WHERE name = 'Maria';
```

## What is a Composite Index?

Ang **Composite Index** ay index na gumagamit ng dalawa o higit pang columns.

### Example

```sql
CREATE INDEX idx_department_salary
ON employees(department, salary);
```

Ang index ay gumagamit ng:

1. `department`
2. `salary`

Query:

```sql
SELECT *
FROM employees
WHERE department = 'IT'
AND salary = 30000;
```

Puwedeng gamitin ng database ang composite index para sa query na ito.

## Important: Leftmost Prefix Rule

Sa composite index na:

```sql
CREATE INDEX idx_department_salary
ON employees(department, salary);
```

Ang column order ay mahalaga.

Generally, puwedeng gamitin ang index para sa queries na nagsisimula sa:

- `department`
- `department` at `salary`

Examples:

```sql
-- Can use the leftmost column
SELECT *
FROM employees
WHERE department = 'IT';

-- Can use both columns
SELECT *
FROM employees
WHERE department = 'IT'
AND salary = 30000;
```

Pero ang query na ito ay hindi karaniwang makakagamit ng parehong index key parts:

```sql
SELECT *
FROM employees
WHERE salary = 30000;
```

Dahil `salary` lang ang hinahanap at hindi kasama ang leftmost column na `department`.

**Note:** May exceptions at database-specific optimizations, kaya gamitin ang `EXPLAIN` para malaman ang actual query plan.

## Comparison

| Single Index | Composite Index |
|---|---|
| Isang column | Dalawa o higit pang columns |
| Simple index structure | Combined index structure |
| Useful sa single-column searches | Useful sa queries involving multiple columns |
| Example: `name` | Example: `department, salary` |

## Remember

Sa composite index, mahalaga ang order ng columns.

Hindi ibig sabihin na dahil nasa index ang isang column ay automatic na magiging efficient ang lahat ng queries na gumagamit nito.

---

# 04 – Unique Index

## What is a Unique Index?

Ang **Unique Index** ay index na nag-e-enforce ng uniqueness sa isang column o combination of columns.

Ibig sabihin, hindi puwedeng magkaroon ng duplicate values sa indexed key.

### Simple Analogy

Imagine na bawat student ay may unique student number.

Hindi puwedeng dalawang students ang may parehong student number.

Ganoon ang purpose ng unique index.

## Syntax

```sql
CREATE UNIQUE INDEX idx_employee_email
ON employees(email);
```

Dito, hindi puwedeng magkaroon ng duplicate email values sa `employees` table.

## Example

```sql
INSERT INTO employees (name, email)
VALUES ('Juan', 'juan@example.com');
```

Successful ito kung wala pang existing record na gumagamit ng email na iyon.

Pero kapag sinubukan mong mag-insert ulit:

```sql
INSERT INTO employees (name, email)
VALUES ('Pedro', 'juan@example.com');
```

Magkakaroon ng duplicate-key error dahil unique ang email index.

## Unique Index vs Normal Index

| Unique Index | Normal Index |
|---|---|
| Enforces uniqueness | Does not enforce uniqueness |
| Prevents duplicate indexed keys | Allows duplicate indexed keys |
| Useful for unique values | Useful for searching and filtering |

## Important Note About NULL

Ang handling ng `NULL` sa unique indexes ay depende sa database system.

Sa MySQL, ang unique index ay maaaring maglaman ng multiple `NULL` values dahil ang `NULL` ay hindi itinuturing na equal sa ibang `NULL` values sa uniqueness comparison.

Kung required na may value ang column, puwede mo ring gamitin ang `NOT NULL`.

## Remember

Unique Index = Searching support + uniqueness enforcement.

---

# 05 – Clustered vs Non-Clustered Index

## What is a Clustered Index?

Ang **Clustered Index** ay index na tumutukoy sa paraan kung paano naka-organize ang table records sa storage.

Sa MySQL InnoDB, ang table data ay naka-organize ayon sa clustered index. Kadalasan, ang primary key ang clustered index.

### Example

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

Sa MySQL InnoDB, ang primary key ang karaniwang ginagamit bilang clustered index.

Ang table records ay naka-organize ayon sa primary key.

## What is a Non-Clustered Index?

Ang **Non-Clustered Index** ay separate index structure na nag-i-store ng indexed values at references papunta sa corresponding table records.

### Example

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Sa MySQL InnoDB, ang secondary index na ito ay naglalaman ng indexed name values at primary key values na ginagamit para mahanap ang full row.

## Comparison

| Clustered Index | Non-Clustered Index |
|---|---|
| Organizes the table's stored rows | Separate index structure |
| InnoDB uses clustered storage for the primary key | Secondary indexes are separate structures |
| Usually one clustered organization per table | Multiple secondary indexes are possible |
| InnoDB primary key is commonly clustered | Example: index on `name` |

## Important Database Differences

Hindi pare-pareho ang implementation ng clustered indexes sa lahat ng database systems.

- MySQL InnoDB – Primary key ang clustered index by default.
- SQL Server – May clustered at non-clustered index options.
- PostgreSQL – May index at `CLUSTER` command, pero hindi nito awtomatikong pinapanatili ang physical row order pagkatapos ng future updates.

## Remember

Huwag ipagpalagay na pare-pareho ang clustered index behavior sa MySQL, PostgreSQL, at SQL Server.

---

# 06 – EXPLAIN

## What is EXPLAIN?

Ang `EXPLAIN` ay SQL command na ginagamit para makita kung paano plano ng database na i-execute ang isang query.

Nakakatulong ito para malaman kung:

- Gumagamit ba ng index?
- Nagfu-full table scan ba?
- Anong table ang unang babasahin?
- Anong join strategy ang gagamitin?

### Example

```sql
EXPLAIN
SELECT *
FROM employees
WHERE name = 'Maria';
```

Ipinapakita nito ang execution plan na pinili ng optimizer.

## Important MySQL EXPLAIN Columns

| Column | Meaning |
|---|---|
| id | Query block identifier |
| select_type | Type of SELECT operation |
| table | Table na binabasa |
| type | Access method |
| possible_keys | Possible indexes na puwedeng gamitin |
| key | Index na pinili ng optimizer |
| rows | Estimated rows na kailangang basahin |
| Extra | Additional execution information |

## Understanding the type Column

Common MySQL access types:

| Type | General Meaning |
|---|---|
| system | Table has one row or is treated as a system table |
| const | At most one matching row |
| eq_ref | One matching row per combination of rows from preceding tables |
| ref | Non-unique index lookup |
| range | Index range scan |
| index | Full index scan |
| ALL | Full table scan |

Generally, mas efficient ang selective index lookups kaysa full table scans, pero hindi ibig sabihin na laging masama ang `ALL` o `index`.

Halimbawa, kung kailangan mong kunin ang halos lahat ng rows, maaaring mas efficient ang full table scan.

## EXPLAIN with JOIN

```sql
EXPLAIN
SELECT employees.name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

Puwede mong gamitin ang output para makita kung paano hinahanap at pinagsasama ng database ang records.

## Remember

Ang `EXPLAIN` ay ginagamit para suriin ang query plan bago ka magdesisyon kung paano ito i-optimize.

---

# 07 – Query Execution Plans

## What is a Query Execution Plan?

Ang **Query Execution Plan** ay ang planong ginagawa ng database optimizer kung paano nito isasagawa ang SQL query.

Hindi basta-basta binabasa ng database ang SQL query exactly in the order na isinulat mo.

Sinusuri muna nito ang possible execution strategies at pumipili ng plan batay sa estimated cost.

### Simple Analogy

Imagine na pupunta ka sa isang mall.

May iba't ibang routes papunta sa destination mo:

- Route A – Mas maikli.
- Route B – Mas maraming traffic.
- Route C – Mas maraming stops.

Pipili ka ng route na inaasahan mong pinakamabilis.

Ganoon din ang database optimizer.

## Example

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Puwedeng pumili ang database ng:

1. Full table scan.
2. Index lookup.
3. Index range scan, depende sa query at available indexes.

## How to Inspect the Plan

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department = 'IT';
```

Sa MySQL, available din ang:

```sql
EXPLAIN FORMAT=JSON
SELECT *
FROM employees
WHERE department = 'IT';
```

Para makita ang mas detailed na plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE department = 'IT';
```

**Important:** Sa MySQL, ang `EXPLAIN ANALYZE` ay talagang nag-e-execute ng query at nagbibigay ng actual execution information. Gamitin ito nang maingat sa queries na may side effects at sa production systems.

## Estimated vs Actual Execution

| EXPLAIN | EXPLAIN ANALYZE |
|---|---|
| Shows the planned execution | Executes the query and reports actual execution details |
| Provides estimates | Provides actual runtime information |
| Useful for inspecting optimizer decisions | Useful for comparing estimates with actual behavior |

## Remember

Ang query execution plan ang nagbibigay sa iyo ng idea kung paano tumatakbo ang SQL query sa loob ng database.

---

# 08 – Avoiding Full Table Scans

## What is a Full Table Scan?

Ang **Full Table Scan** ay nangyayari kapag binabasa ng database ang lahat o halos lahat ng rows ng isang table para ma-process ang query.

### Example

```sql
SELECT *
FROM employees
WHERE name = 'Maria';
```

Kung walang suitable index sa `name`, maaaring i-scan ng database ang buong table.

## How to Reduce Unnecessary Full Table Scans

### 1. Create an Index on Frequently Filtered Columns

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

Useful ito kung madalas kang naghahanap gamit ang `name` at selective ang values.

### 2. Avoid SELECT *

Instead na kunin ang lahat ng columns:

```sql
SELECT *
FROM employees;
```

Kunin lang ang kailangan:

```sql
SELECT employee_id, name
FROM employees;
```

Mas kaunti ang data na kailangang i-process at i-transfer.

### 3. Use Appropriate WHERE Conditions

```sql
SELECT *
FROM employees
WHERE department = 'IT';
```

Siguraduhing may suitable index kung kailangan at kapaki-pakinabang ito sa query workload.

### 4. Avoid Applying Functions to Indexed Columns When Possible

Example:

```sql
SELECT *
FROM employees
WHERE YEAR(hire_date) = 2025;
```

Maaaring mahirapan ang optimizer na gumamit ng ordinaryong index sa `hire_date`.

Alternative:

```sql
SELECT *
FROM employees
WHERE hire_date >= '2025-01-01'
AND hire_date < '2026-01-01';
```

Mas index-friendly ang range condition na ito sa ordinaryong B-tree index sa `hire_date`.

### 5. Check Your Query Using EXPLAIN

```sql
EXPLAIN
SELECT *
FROM employees
WHERE name = 'Maria';
```

Tingnan kung may suitable index na ginagamit.

## Important Reminder

Hindi lahat ng full table scans ay dapat iwasan.

Kung maliit ang table o kailangan mo ang karamihan ng rows, maaaring mas efficient ang full table scan kaysa gumamit ng index.

## Remember

Goal natin ay hindi basta alisin ang full table scans. Ang goal ay piliin ang pinaka-efficient na execution plan para sa query.

---

# 09 – N+1 Query Problem

## What is the N+1 Query Problem?

Ang **N+1 Query Problem** ay nangyayari kapag ang application ay nag-e-execute ng:

- 1 query para kunin ang main records.
- N additional queries para kunin ang related records ng bawat main record.

Result: Maraming unnecessary database queries.

### Simple Analogy

Imagine na may 100 students.

Gusto mong malaman ang section ng bawat student.

Instead na kumuha ng lahat ng student information at sections sa isang organized query, isa-isa mong tinatanong ang database para sa section ng bawat student.

Kung 100 students ang nakuha mo:

- 1 query para sa students.
- 100 queries para sa sections.
- Total: 101 queries.

Ito ang N+1 problem.

## Example in Laravel

Assume na may `User` model na may `posts()` relationship.

```php
$users = User::all();

foreach ($users as $user) {
    echo $user->posts;
}
```

Possible query behavior:

```sql
SELECT * FROM users;

SELECT * FROM posts WHERE user_id = 1;
SELECT * FROM posts WHERE user_id = 2;
SELECT * FROM posts WHERE user_id = 3;
```

At magpapatuloy ito para sa bawat user.

## Solution: Eager Loading

Sa Laravel, puwede mong gamitin ang `with()` para kunin ang related records nang mas efficiently.

```php
$users = User::with('posts')->get();

foreach ($users as $user) {
    echo $user->posts;
}
```

Sa ganitong approach, karaniwang dalawang queries ang kailangan:

```sql
SELECT * FROM users;

SELECT * FROM posts
WHERE user_id IN (1, 2, 3);
```

Hindi ito nangangahulugang laging eksaktong dalawang queries ang bawat eager-loading scenario, pero iniiwasan nito ang per-user query pattern sa example.

## Other Possible Solutions

- Eager Loading
- JOIN
- Batch Loading
- Caching, kapag appropriate

## Remember

N+1 Query Problem = Isang query para sa main data + maraming additional queries para sa related data.

Sa Laravel, isa sa common solutions ay **Eager Loading using `with()`**.

---

# 10 – Query Optimization Techniques

## What is Query Optimization?

Ang **Query Optimization** ay proseso ng pagpapabuti ng SQL queries para maging mas efficient ang execution.

Goal nito na mabawasan ang unnecessary database work, execution time, at resource consumption.

## 1. Use Indexes Properly

Gumawa ng indexes sa columns na madalas gamitin sa:

- WHERE
- JOIN
- ORDER BY
- GROUP BY

Example:

```sql
CREATE INDEX idx_employee_department
ON employees(department);
```

Pero huwag gumawa ng sobrang daming indexes dahil may storage at write-performance cost ang mga ito.

## 2. Avoid SELECT *

Instead na:

```sql
SELECT *
FROM employees;
```

Use:

```sql
SELECT employee_id, name, salary
FROM employees;
```

Kunin lamang ang columns na kailangan mo.

## 3. Use LIMIT When Appropriate

```sql
SELECT *
FROM employees
LIMIT 10;
```

Nakakatulong ito para limitahan ang result rows na ibinabalik.

For pagination, mas efficient ang keyset pagination sa maraming large-table scenarios kaysa sa napakalaking OFFSET.

## 4. Optimize JOINs

Example:

```sql
SELECT employees.name, departments.department_name
FROM employees
INNER JOIN departments
ON employees.department_id = departments.department_id;
```

Siguraduhing tama ang JOIN condition at may appropriate indexes sa relevant columns.

## 5. Avoid Unnecessary Subqueries

Minsan, puwedeng gumamit ng JOIN para sa isang query na mas madaling maintindihan at i-optimize.

Pero hindi ibig sabihin na lahat ng subqueries ay mabagal. Depende pa rin ito sa query plan at database optimizer.

## 6. Use Proper Data Types

Pumili ng appropriate data types para sa columns.

Example:

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

Huwag gumamit ng unnecessarily large data types kung hindi naman kailangan.

## 7. Avoid Functions on Indexed Columns When Possible

Instead na:

```sql
SELECT *
FROM employees
WHERE YEAR(hire_date) = 2025;
```

Use:

```sql
SELECT *
FROM employees
WHERE hire_date >= '2025-01-01'
AND hire_date < '2026-01-01';
```

## 8. Use EXPLAIN

```sql
EXPLAIN
SELECT *
FROM employees
WHERE department = 'IT';
```

Analyze kung paano pinapatakbo ng database ang query.

## 9. Avoid N+1 Queries

Sa Laravel:

```php
$users = User::with('posts')->get();
```

Gumamit ng eager loading kapag kailangan ang related data.

## 10. Measure Before and After

Huwag mag-assume na optimized na ang query dahil lang mas maikli ang SQL code.

I-compare ang:

- Execution time
- Rows examined
- Index usage
- Query execution plan
- Resource usage

## Query Optimization Checklist

- [ ] Gumagamit ba ako ng appropriate indexes?
- [ ] Kailangan ko ba talaga ang lahat ng columns?
- [ ] May unnecessary queries ba?
- [ ] Tama ba ang JOIN conditions?
- [ ] May functions ba sa indexed columns?
- [ ] Nasuri ko na ba gamit ang EXPLAIN?
- [ ] Nasukat ko ba ang performance before and after?

---

# Final Summary – Phase 9

| Lesson | Important Concept |
|---|---|
| 01 – Understanding Database Indexes | Data structure for faster data lookup |
| 02 – CREATE INDEX | Creates an index |
| 03 – Single vs Composite Index | One column vs multiple columns |
| 04 – Unique Index | Prevents duplicate indexed keys |
| 05 – Clustered vs Non-Clustered Index | Different ways of organizing index and table data |
| 06 – EXPLAIN | Inspects query execution plans |
| 07 – Query Execution Plans | Shows how the database plans to execute queries |
| 08 – Avoiding Full Table Scans | Reduces unnecessary scanning |
| 09 – N+1 Query Problem | Too many queries caused by repeated related-data lookups |
| 10 – Query Optimization Techniques | Improves query efficiency |

## Important SQL Commands to Remember

```sql
-- Create an index
CREATE INDEX idx_name
ON employees(name);

-- Create a composite index
CREATE INDEX idx_department_salary
ON employees(department, salary);

-- Create a unique index
CREATE UNIQUE INDEX idx_email
ON employees(email);

-- Check existing indexes (MySQL)
SHOW INDEX FROM employees;

-- Drop an index (MySQL)
DROP INDEX idx_name
ON employees;

-- Analyze query plan
EXPLAIN
SELECT *
FROM employees
WHERE name = 'Maria';

-- Analyze actual execution (MySQL)
EXPLAIN ANALYZE
SELECT *
FROM employees
WHERE name = 'Maria';
```

## Important Notes

1. Ang examples sa reviewer na ito ay primarily gumagamit ng MySQL syntax.
2. Hindi lahat ng database systems ay pare-pareho ang implementation ng indexes.
3. Hindi lahat ng queries ay nangangailangan ng index.
4. Ang indexes ay may performance cost kapag nag-i-INSERT, UPDATE, at DELETE.
5. Gamitin ang EXPLAIN at actual performance measurements bago mag-optimize.
6. Sa Laravel, mahalagang maintindihan ang N+1 problem at eager loading dahil madalas itong makaapekto sa application performance.

---

**End of Phase 9 – SQL Indexes and Query Optimization**