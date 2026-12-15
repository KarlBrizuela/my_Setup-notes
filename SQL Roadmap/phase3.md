# SQL Learning Notes

# Phase 3 – SQL Aggregate Functions and Grouping


## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [COUNT()](#01-count) |
| 02 | [SUM()](#02-sum) |
| 03 | [AVG()](#03-avg) |
| 04 | [MIN() and MAX()](#04-min-and-max) |
| 05 | [GROUP BY](#05-group-by) |
| 06 | [HAVING](#06-having) |
| 07 | [String Functions](#07-string-functions) |
| 08 | [Date and Time Functions](#08-date-and-time-functions) |
| 09 | [Numeric Functions](#09-numeric-functions) |
| 10 | [Aggregate Functions Combined](#10-aggregate-functions-combined) |

---

## Sample Database for Phase 3

Gagamitin natin ang dalawang sample tables para sa examples.

### Students Table

| student_id | full_name | age | course | grade |
|---|---|---:|---|---:|
| 1 | Ana Cruz | 20 | BSCS | 95 |
| 2 | Mark Reyes | 21 | BSIT | 85 |
| 3 | Lea Santos | 19 | BSCS | 92 |
| 4 | John Dela Cruz | 22 | BSIT | 75 |
| 5 | Peter Garcia | 18 | BSBA | 88 |
| 6 | Maria Lopez | 20 | BSCS | 65 |

### Orders Table

| order_id | customer_name | amount | order_date |
|---|---|---:|---|
| 1 | Ana | 1500.00 | 2026-01-05 |
| 2 | Mark | 2500.00 | 2026-01-10 |
| 3 | Ana | 3000.00 | 2026-02-15 |
| 4 | John | 1200.00 | 2026-02-20 |
| 5 | Mark | 1800.00 | 2026-03-01 |
| 6 | Ana | 500.00 | 2026-03-10 |

---

## 01. COUNT()

Ang `COUNT()` ay isang aggregate function na ginagamit para bilangin ang number of rows o records sa isang table.

### COUNT(*)

Binibilang nito ang lahat ng rows.

```sql
SELECT COUNT(*)
FROM students;
```

Result:

| COUNT(*) |
|---:|
| 6 |

Meaning: Mayroong 6 records sa `students` table.

### COUNT(column_name)

```sql
SELECT COUNT(grade)
FROM students;
```

Meaning: Binibilang ang number of non-NULL values sa `grade` column.

**Important difference:**

| Syntax | Meaning |
|---|---|
| COUNT(*) | Binibilang lahat ng rows |
| COUNT(column) | Binibilang ang non-NULL values ng column |
| COUNT(DISTINCT column) | Binibilang ang unique non-NULL values |

### COUNT(DISTINCT)

```sql
SELECT COUNT(DISTINCT course)
FROM students;
```

Result:

| COUNT(DISTINCT course) |
|---:|
| 3 |

Meaning: Mayroong 3 unique courses:
- BSCS
- BSIT
- BSBA

### COUNT with WHERE

```sql
SELECT COUNT(*)
FROM students
WHERE course = 'BSCS';
```

Result:

| COUNT(*) |
|---:|
| 3 |

Meaning: Binibilang lang ang students na BSCS ang course.

**Analogy:** Parang attendance sheet. Gusto mong malaman kung ilang students ang present.

---

## 02. SUM()

Ang `SUM()` ay ginagamit para kunin ang total o sum ng numeric values sa isang column.

### Basic Syntax

```sql
SELECT SUM(amount)
FROM orders;
```

Result:

| SUM(amount) |
|---:|
| 10500.00 |

Meaning: Ang total amount ng lahat ng orders ay 10,500.

### SUM with WHERE

```sql
SELECT SUM(amount)
FROM orders
WHERE customer_name = 'Ana';
```

Result:

| SUM(amount) |
|---:|
| 5000.00 |

Meaning: Kunin ang total orders ni Ana.

### SUM with Multiple Conditions

```sql
SELECT SUM(amount)
FROM orders
WHERE amount >= 1500;
```

Meaning: Kunin ang total ng orders na 1,500 pataas.

**Remember:**
- `SUM()` = Addition.
- Numeric columns ang karaniwang ginagamit dito.
- `NULL` values are ignored.
- Kapag walang matching non-NULL values, maaaring `NULL` ang result.

**Analogy:** Parang pag-total ng lahat ng sales sa isang araw.

---

## 03. AVG()

Ang `AVG()` ay ginagamit para kunin ang average o mean ng numeric values.

### Basic Syntax

```sql
SELECT AVG(grade)
FROM students;
```

Result:

| AVG(grade) |
|---:|
| 83.3333... |

Meaning: Ang average grade ng lahat ng students ay approximately 83.33.

### AVG with WHERE

```sql
SELECT AVG(grade)
FROM students
WHERE course = 'BSCS';
```

Result:

| AVG(grade) |
|---:|
| 84 |

Meaning: Kunin ang average grade ng BSCS students.

Calculation:

```text
(95 + 92 + 65) / 3 = 84
```

### AVG with ROUND()

```sql
SELECT ROUND(AVG(grade), 2)
FROM students;
```

Meaning: Kunin ang average grade at i-round ito sa 2 decimal places.

Result:

| ROUND(AVG(grade), 2) |
|---:|
| 83.33 |

**Remember:**
- `AVG()` = Average.
- `NULL` values are ignored.
- Hindi kasama sa average calculation ang NULL values.

**Analogy:** Parang pag-compute ng general average ng grades mo.

---

## 04. MIN() and MAX()

Ang `MIN()` at `MAX()` ay ginagamit para hanapin ang pinakamababa at pinakamataas na value sa isang column.

### MIN()

Ang `MIN()` ay ginagamit para makuha ang lowest value.

```sql
SELECT MIN(grade)
FROM students;
```

Result:

| MIN(grade) |
|---:|
| 65 |

Meaning: Ang lowest grade ay 65.

### MAX()

Ang `MAX()` ay ginagamit para makuha ang highest value.

```sql
SELECT MAX(grade)
FROM students;
```

Result:

| MAX(grade) |
|---:|
| 95 |

Meaning: Ang highest grade ay 95.

### MIN and MAX Together

```sql
SELECT
    MIN(grade) AS lowest_grade,
    MAX(grade) AS highest_grade
FROM students;
```

Result:

| lowest_grade | highest_grade |
|---:|---:|
| 65 | 95 |

### MIN and MAX with Other Data Types

Puwede ring gamitin ang `MIN()` at `MAX()` sa text at date columns.

```sql
SELECT
    MIN(full_name) AS first_name_alphabetically,
    MAX(full_name) AS last_name_alphabetically
FROM students;
```

Meaning: Kunin ang alphabetically lowest at highest values.

**Remember:**

| Function | Meaning |
|---|---|
| MIN() | Lowest value |
| MAX() | Highest value |

**Analogy:** Parang paghahanap ng highest at lowest score sa exam.

---

## 05. GROUP BY

Ang `GROUP BY` ay ginagamit para pagsama-samahin ang rows na may parehong value sa isang column.

Madalas itong ginagamit kasama ng aggregate functions tulad ng:
- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()

### Basic Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

### Example: Count Students per Course

```sql
SELECT
    course,
    COUNT(*) AS total_students
FROM students
GROUP BY course;
```

Result:

| course | total_students |
|---|---:|
| BSCS | 3 |
| BSIT | 2 |
| BSBA | 1 |

Meaning:
- BSCS has 3 students.
- BSIT has 2 students.
- BSBA has 1 student.

### Example: Average Grade per Course

```sql
SELECT
    course,
    AVG(grade) AS average_grade
FROM students
GROUP BY course;
```

Result:

| course | average_grade |
|---|---:|
| BSCS | 84 |
| BSIT | 80 |
| BSBA | 88 |

### Example: Total Sales per Customer

```sql
SELECT
    customer_name,
    SUM(amount) AS total_spent
FROM orders
GROUP BY customer_name;
```

Result:

| customer_name | total_spent |
|---|---:|
| Ana | 5000 |
| Mark | 4300 |
| John | 1200 |

**Remember:**

- `GROUP BY` = Group similar values.
- Aggregate functions = Calculate values within each group.
- Usually, every selected non-aggregated column should be included in the `GROUP BY`.

**Analogy:** Parang paghihiwalay ng students ayon sa kanilang course, tapos bibilangin kung ilan sila sa bawat group.

---

## 06. HAVING

Ang `HAVING` ay ginagamit para mag-filter ng groups na ginawa ng `GROUP BY`.

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters grouped results |
| Applied before grouping | Applied after grouping |
| Usually filters regular columns | Often filters aggregate results |

### Basic Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

### Example: Courses with More Than 1 Student

```sql
SELECT
    course,
    COUNT(*) AS total_students
FROM students
GROUP BY course
HAVING COUNT(*) > 1;
```

Result:

| course | total_students |
|---|---:|
| BSCS | 3 |
| BSIT | 2 |

Meaning: Ipakita lang ang courses na may more than 1 student.

### Example: Customers with Total Spending Above 2000

```sql
SELECT
    customer_name,
    SUM(amount) AS total_spent
FROM orders
GROUP BY customer_name
HAVING SUM(amount) > 2000;
```

Result:

| customer_name | total_spent |
|---|---:|
| Ana | 5000 |
| Mark | 4300 |

### WHERE and HAVING Together

```sql
SELECT
    course,
    AVG(grade) AS average_grade
FROM students
WHERE age >= 18
GROUP BY course
HAVING AVG(grade) >= 80;
```

Meaning:

1. `WHERE age >= 18` – Filter muna ang individual student records.
2. `GROUP BY course` – I-group ang students according to course.
3. `AVG(grade)` – Kunin ang average grade per course.
4. `HAVING AVG(grade) >= 80` – Ipakita lang ang groups na may average na 80 pataas.

**Remember:**
- WHERE = Filter rows.
- HAVING = Filter groups.

---

## 07. String Functions

Ang **String Functions** ay ginagamit para mag-manipulate o mag-process ng text values sa SQL.

Examples:
- Convert text to uppercase.
- Convert text to lowercase.
- Combine strings.
- Remove unnecessary spaces.
- Get part of a string.

### UPPER()

Ginagamit para gawing uppercase ang text.

```sql
SELECT UPPER(full_name)
FROM students;
```

Example Result:

| UPPER(full_name) |
|---|
| ANA CRUZ |
| MARK REYES |
| LEA SANTOS |

### LOWER()

Ginagamit para gawing lowercase ang text.

```sql
SELECT LOWER(full_name)
FROM students;
```

Example:

```text
ana cruz
mark reyes
lea santos
```

### LENGTH()

Ginagamit para malaman ang length ng string.

```sql
SELECT
    full_name,
    LENGTH(full_name) AS name_length
FROM students;
```

Example:

| full_name | name_length |
|---|---:|
| Ana Cruz | 8 |
| Mark Reyes | 10 |
| Lea Santos | 10 |

Note: `LENGTH()` commonly counts bytes in MySQL and PostgreSQL. Para sa character count, may databases na gumagamit ng `CHAR_LENGTH()`.

### CONCAT()

Ginagamit para pagsamahin ang dalawang o higit pang strings.

```sql
SELECT CONCAT(full_name, ' - ', course) AS student_info
FROM students;
```

Example Result:

| student_info |
|---|
| Ana Cruz - BSCS |
| Mark Reyes - BSIT |
| Lea Santos - BSCS |

### TRIM()

Ginagamit para tanggalin ang unnecessary spaces sa simula at dulo ng text.

```sql
SELECT TRIM('   Hello World   ') AS clean_text;
```

Result:

```text
Hello World
```

### SUBSTRING()

Ginagamit para kumuha ng specific part ng string.

```sql
SELECT SUBSTRING(full_name, 1, 3)
FROM students;
```

Meaning: Kunin ang first 3 characters ng full name.

Example:

| full_name | SUBSTRING |
|---|---|
| Ana Cruz | Ana |
| Mark Reyes | Mar |
| Lea Santos | Lea |

### String Functions Cheat Sheet

| Function | Purpose |
|---|---|
| UPPER() | Convert to uppercase |
| LOWER() | Convert to lowercase |
| LENGTH() | Get string length |
| CONCAT() | Combine strings |
| TRIM() | Remove leading/trailing spaces |
| SUBSTRING() | Get part of a string |

**Note:** May kaunting syntax differences ang string functions depende sa database system.

---

## 08. Date and Time Functions

Ang **Date and Time Functions** ay ginagamit para mag-manage, kumuha, at mag-process ng dates at times.

Useful ito sa:
- Order dates.
- Registration dates.
- Employee attendance.
- Appointment schedules.
- Transaction timestamps.

### CURRENT_DATE

Ginagamit para kunin ang current date.

```sql
SELECT CURRENT_DATE;
```

Example Result:

```text
2026-12-15
```

### CURRENT_TIME

Ginagamit para kunin ang current time.

```sql
SELECT CURRENT_TIME;
```

Example Result:

```text
10:30:00
```

### NOW()

Ginagamit para kunin ang current date and time.

```sql
SELECT NOW();
```

Example Result:

```text
2026-12-15 10:30:00
```

Note: Ang exact output ay depende sa current date, time, timezone, at database settings.

### YEAR()

Kinukuha ang year mula sa date.

```sql
SELECT YEAR(order_date)
FROM orders;
```

Example:

```text
2026
```

### MONTH()

Kinukuha ang month number mula sa date.

```sql
SELECT MONTH(order_date)
FROM orders;
```

Example:

```text
1
2
3
```

### DAY()

Kinukuha ang day of the month.

```sql
SELECT DAY(order_date)
FROM orders;
```

Example:

```text
5
10
15
```

### DATEDIFF()

Ginagamit para malaman ang difference ng dalawang dates in days.

MySQL example:

```sql
SELECT DATEDIFF('2026-12-15', '2026-12-01') AS days_difference;
```

Result:

| days_difference |
|---:|
| 14 |

### Date Functions Cheat Sheet

| Function | Purpose |
|---|---|
| CURRENT_DATE | Current date |
| CURRENT_TIME | Current time |
| NOW() | Current date and time |
| YEAR() | Extract year |
| MONTH() | Extract month |
| DAY() | Extract day |
| DATEDIFF() | Difference between dates |

**Note:** Ang `YEAR()`, `MONTH()`, `DAY()`, at `DATEDIFF()` syntax sa examples ay MySQL-style. Iba ang equivalent syntax sa ibang database systems.

---

## 09. Numeric Functions

Ang **Numeric Functions** ay ginagamit para mag-compute o mag-manipulate ng numerical values.

### ROUND()

Ginagamit para i-round ang decimal value.

```sql
SELECT ROUND(83.4567, 2);
```

Result:

```text
83.46
```

Meaning: I-round sa 2 decimal places.

### CEIL() / CEILING()

Ginagamit para i-round up sa pinakamalapit na integer.

```sql
SELECT CEIL(10.25);
```

Result:

```text
11
```

### FLOOR()

Ginagamit para i-round down sa pinakamalapit na integer.

```sql
SELECT FLOOR(10.99);
```

Result:

```text
10
```

### ABS()

Ginagamit para makuha ang absolute value.

```sql
SELECT ABS(-50);
```

Result:

```text
50
```

Meaning: Ginagawang positive ang magnitude ng number.

### MOD()

Ginagamit para kunin ang remainder pagkatapos ng division.

```sql
SELECT MOD(10, 3);
```

Result:

```text
1
```

Calculation:

```text
10 ÷ 3 = 3 remainder 1
```

### Numeric Functions Cheat Sheet

| Function | Purpose |
|---|---|
| ROUND() | Round decimal values |
| CEIL() | Round up |
| FLOOR() | Round down |
| ABS() | Absolute value |
| MOD() | Get remainder |

**Analogy:** Parang calculator ang Numeric Functions na ginagamit directly inside your SQL queries.

---

## 10. Aggregate Functions Combined

Sa lesson na ito, pagsasamahin natin ang iba't ibang aggregate functions para gumawa ng mas useful na SQL queries.

### Example 1: Overall Student Statistics

```sql
SELECT
    COUNT(*) AS total_students,
    AVG(grade) AS average_grade,
    MIN(grade) AS lowest_grade,
    MAX(grade) AS highest_grade
FROM students;
```

Result:

| total_students | average_grade | lowest_grade | highest_grade |
|---:|---:|---:|---:|
| 6 | 83.33 | 65 | 95 |

Meaning:

- `COUNT()` = Total students.
- `AVG()` = Average grade.
- `MIN()` = Lowest grade.
- `MAX()` = Highest grade.

### Example 2: Student Statistics per Course

```sql
SELECT
    course,
    COUNT(*) AS total_students,
    AVG(grade) AS average_grade,
    MIN(grade) AS lowest_grade,
    MAX(grade) AS highest_grade
FROM students
GROUP BY course;
```

Meaning: Kunin ang total students, average, lowest, at highest grade per course.

### Example 3: Sales Report per Customer

```sql
SELECT
    customer_name,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_spent,
    AVG(amount) AS average_order,
    MIN(amount) AS smallest_order,
    MAX(amount) AS largest_order
FROM orders
GROUP BY customer_name;
```

Meaning:

Gumawa ng sales report per customer na may:
- Total number of orders.
- Total spending.
- Average order amount.
- Smallest order.
- Largest order.

### Example 4: Filtered Sales Report

```sql
SELECT
    customer_name,
    COUNT(*) AS total_orders,
    SUM(amount) AS total_spent
FROM orders
WHERE amount >= 1000
GROUP BY customer_name
HAVING SUM(amount) >= 2000
ORDER BY total_spent DESC;
```

Explanation:

1. `WHERE amount >= 1000` – Isama lang ang orders na 1,000 pataas.
2. `GROUP BY customer_name` – I-group ang orders per customer.
3. `COUNT(*)` – Bilangin ang qualifying orders.
4. `SUM(amount)` – Kunin ang total ng qualifying orders.
5. `HAVING SUM(amount) >= 2000` – Ipakita lang ang customers na may qualifying total na 2,000 pataas.
6. `ORDER BY total_spent DESC` – Highest total spending muna.

---

# Quick SQL Cheat Sheet

| Goal | SQL |
|---|---|
| Count rows | `COUNT(*)` |
| Count non-NULL values | `COUNT(column_name)` |
| Count unique values | `COUNT(DISTINCT column_name)` |
| Get total | `SUM(amount)` |
| Get average | `AVG(grade)` |
| Get lowest value | `MIN(grade)` |
| Get highest value | `MAX(grade)` |
| Group records | `GROUP BY course` |
| Filter groups | `HAVING COUNT(*) > 1` |
| Uppercase text | `UPPER(full_name)` |
| Lowercase text | `LOWER(full_name)` |
| Combine text | `CONCAT(first_name, last_name)` |
| Remove extra spaces | `TRIM(full_name)` |
| Get text length | `LENGTH(full_name)` |
| Get part of text | `SUBSTRING(full_name, 1, 3)` |
| Current date | `CURRENT_DATE` |
| Current time | `CURRENT_TIME` |
| Current date and time | `NOW()` |
| Round decimal | `ROUND(amount, 2)` |
| Round up | `CEIL(amount)` |
| Round down | `FLOOR(amount)` |
| Absolute value | `ABS(amount)` |
| Get remainder | `MOD(10, 3)` |

---

# Important SQL Clause Order

Kapag gumagamit ng multiple SQL clauses, tandaan ang common query structure:

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
WHERE condition
GROUP BY column_name
HAVING aggregate_condition
ORDER BY column_name DESC
LIMIT 5;
```

### Logical Processing Order

Sa simplified SQL query processing:

1. `FROM` – Piliin ang source table.
2. `WHERE` – I-filter ang individual rows.
3. `GROUP BY` – I-group ang matching rows.
4. `HAVING` – I-filter ang groups.
5. `SELECT` – Piliin ang output expressions.
6. `ORDER BY` – I-sort ang result.
7. `LIMIT` – Limitahan ang output rows.

**Important:** Ito ang logical processing order, hindi ang order kung paano mo isinusulat ang SQL query.

---

# Important Reminders

1. `COUNT(*)` counts all rows.
2. `COUNT(column)` ignores NULL values.
3. `SUM()` calculates the total.
4. `AVG()` calculates the average.
5. `MIN()` finds the lowest value.
6. `MAX()` finds the highest value.
7. `GROUP BY` groups similar records.
8. `HAVING` filters grouped results.
9. `WHERE` filters individual rows before grouping.
10. String functions manipulate text.
11. Date and time functions process dates and timestamps.
12. Numeric functions process numerical values.
13. Most aggregate functions ignore NULL values.
14. SQL function syntax may vary between MySQL, PostgreSQL, SQLite, and SQL Server.

---

