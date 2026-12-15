

# Phase 1 – SQL Fundamentals


## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [What is SQL and Database?](#01-what-is-sql-and-database) |
| 02 | [Understanding Tables, Rows, and Columns](#02-understanding-tables-rows-and-columns) |
| 03 | [SQL Data Types](#03-sql-data-types) |
| 04 | [CREATE DATABASE and CREATE TABLE](#04-create-database-and-create-table) |
| 05 | [INSERT INTO – Adding Data](#05-insert-into--adding-data) |
| 06 | [SELECT – Retrieving Data](#06-select--retrieving-data) |
| 07 | [WHERE – Filtering Data](#07-where--filtering-data) |
| 08 | [ORDER BY – Sorting Data](#08-order-by--sorting-data) |
| 09 | [LIMIT – Limiting Results](#09-limit--limiting-results) |
| 10 | [DISTINCT – Removing Duplicates](#10-distinct--removing-duplicates) |

---

## 01. What is SQL and Database?

### What is a Database?

Ang **Database** ay organized collection ng data na ginagamit para mag-store, mag-manage, at mag-retrieve ng information.

Example:
- Student Records
- Employee Information
- Customer Information
- Product Inventory

**Analogy:** Isipin mo ang database na parang filing cabinet kung saan naka-organize ang lahat ng information.

### What is SQL?

Ang **SQL (Structured Query Language)** ay programming language na ginagamit para makipag-communicate sa relational databases.

Ginagamit ito para:
- Create databases and tables.
- Insert new records.
- Retrieve information.
- Filter and sort data.
- Update and delete records.

Example:

```sql
SELECT * FROM students;
```

Meaning: Kunin lahat ng records mula sa `students` table.

---

## 02. Understanding Tables, Rows, and Columns

Ang database ay naglalaman ng tables na ginagamit para i-organize ang information.

### Important Terms

| Term | Meaning |
|---|---|
| Table | Collection ng related data |
| Row | Isang complete record |
| Column | Category o field ng information |
| Cell | Isang individual value |

### Example: Students Table

| student_id | full_name | age | course |
|---|---|---|---|
| 1 | Ana Cruz | 20 | BSCS |
| 2 | Mark Reyes | 21 | BSIT |
| 3 | Lea Santos | 19 | BSCS |

Explanation:

- `students` = Table name
- `student_id` = Column
- `full_name` = Column
- Each student entry = Row
- `Ana Cruz` = Cell value

**Remember:**
- Table = Buong table
- Row = Isang record
- Column = Category ng information

---

## 03. SQL Data Types

Ang **Data Types** ang nagdidikta kung anong klaseng value ang puwedeng ilagay sa isang column.

### Common SQL Data Types

| Data Type | Description | Example |
|---|---|---|
| INT | Whole numbers | 100 |
| BIGINT | Large whole numbers | 999999999 |
| DECIMAL | Exact decimal values | 99.50 |
| FLOAT | Approximate decimal values | 3.14 |
| VARCHAR(n) | Variable-length text | 'Juan' |
| CHAR(n) | Fixed-length text | 'M' |
| TEXT | Long text | Description |
| DATE | Date | '2026-12-15' |
| TIME | Time | '10:30:00' |
| DATETIME | Date and time | '2026-12-15 10:30:00' |
| BOOLEAN | True or False | TRUE |

### Understanding VARCHAR(100)

```sql
full_name VARCHAR(100)
```

Meaning:

Ang `full_name` ay text column na may maximum na 100 characters.

Hindi ibig sabihin na kailangan eksaktong 100 letters.

Example:

```text
Juan
Juan Dela Cruz
Christopher Michael
```

Lahat ng ito ay puwedeng ilagay basta pasok sa character limit.

### Understanding DECIMAL(10,2)

```sql
price DECIMAL(10,2)
```

- 10 = Maximum total digits.
- 2 = Digits after decimal point.

Example:

```text
100.50
9999.99
12345678.99
```

**Tip:** Mas recommended ang DECIMAL para sa money values dahil exact ang decimal representation nito.

---

## 04. CREATE DATABASE and CREATE TABLE

### CREATE DATABASE

Ginagamit ito para gumawa ng bagong database.

```sql
CREATE DATABASE school_db;
```

Meaning: Gumawa ng database na ang pangalan ay `school_db`.

### USE DATABASE

Sa MySQL, ginagamit ang `USE` para piliin ang database na gagamitin.

```sql
USE school_db;
```

### CREATE TABLE

Ginagamit ito para gumawa ng bagong table.

```sql
CREATE TABLE students (
    student_id INT,
    full_name VARCHAR(100),
    age INT,
    course VARCHAR(50)
);
```

Explanation:

- `students` = Table name
- `student_id` = Integer
- `full_name` = Text
- `age` = Integer
- `course` = Text

### PRIMARY KEY

Ang `PRIMARY KEY` ay ginagamit para uniquely identify ang bawat record sa table.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    age INT,
    course VARCHAR(50)
);
```

**Remember:** Hindi dapat duplicate o NULL ang Primary Key.

---

## 05. INSERT INTO – Adding Data

Ginagamit ang `INSERT INTO` para magdagdag ng bagong record sa table.

### Insert One Record

```sql
INSERT INTO students (student_id, full_name, age, course)
VALUES (1, 'Ana Cruz', 20, 'BSCS');
```

Explanation:

- `INSERT INTO` = Magdagdag ng record.
- `students` = Table na paglalagyan.
- Column names = Mga column na lalagyan ng values.
- `VALUES` = Actual data na ilalagay.

### Insert Multiple Records

```sql
INSERT INTO students (student_id, full_name, age, course)
VALUES
    (2, 'Mark Reyes', 21, 'BSIT'),
    (3, 'Lea Santos', 19, 'BSCS'),
    (4, 'John Dela Cruz', 22, 'BSIT');
```

**Remember:** Dapat magtugma ang order ng columns at values.

---

## 06. SELECT – Retrieving Data

Ginagamit ang `SELECT` para kumuha at mag-display ng data mula sa database.

### Select All Columns

```sql
SELECT * FROM students;
```

Meaning: Kunin lahat ng columns at records.

Ang `*` ay nangangahulugang lahat ng columns.

### Select Specific Columns

```sql
SELECT full_name, course
FROM students;
```

Meaning: I-display lang ang `full_name` at `course`.

### Select One Column

```sql
SELECT full_name
FROM students;
```

Meaning: I-display lang ang pangalan ng students.

**Tip:** Piliin lang ang columns na kailangan mo para mas efficient ang query.

---

## 07. WHERE – Filtering Data

Ginagamit ang `WHERE` para mag-filter ng records based sa isang condition.

### Example: Find BSCS Students

```sql
SELECT *
FROM students
WHERE course = 'BSCS';
```

Meaning: I-display lang ang students na BSCS ang course.

### Example: Find Students Older Than 20

```sql
SELECT *
FROM students
WHERE age > 20;
```

Meaning: I-display lang ang students na mas matanda sa 20.

### Comparison Operators

| Operator | Meaning |
|---|---|
| = | Equal |
| <> | Not Equal |
| != | Not Equal |
| > | Greater Than |
| < | Less Than |
| >= | Greater Than or Equal |
| <= | Less Than or Equal |

**Remember:** Ang `WHERE` ay ginagamit para pumili ng specific rows.

---

## 08. ORDER BY – Sorting Data

Ginagamit ang `ORDER BY` para ayusin ang order ng query results.

### ASC – Ascending

```sql
SELECT *
FROM students
ORDER BY age ASC;
```

Meaning: Smallest to largest.

Example:

```text
18
19
20
21
22
```

### DESC – Descending

```sql
SELECT *
FROM students
ORDER BY age DESC;
```

Meaning: Largest to smallest.

Example:

```text
22
21
20
19
18
```

### Multiple Columns

```sql
SELECT *
FROM students
ORDER BY course ASC, age DESC;
```

Meaning:

1. I-sort muna ang course alphabetically.
2. Kapag pareho ang course, mas mataas na age ang mauuna.

**Remember:**
- ASC = Ascending
- DESC = Descending

---

## 09. LIMIT – Limiting Results

Ginagamit ang `LIMIT` para limitahan kung ilang rows ang ibabalik ng query.

### Example

```sql
SELECT *
FROM students
LIMIT 3;
```

Meaning: Maximum na 3 records ang ibabalik.

### LIMIT with ORDER BY

```sql
SELECT *
FROM students
ORDER BY age DESC
LIMIT 2;
```

Meaning:

1. I-sort ang students mula pinakamatanda.
2. Kunin ang unang 2 records.

**Remember:** Ang LIMIT ay hindi nagde-delete ng records. Nililimitahan lang nito ang query result.

Note: Supported ito sa MySQL, PostgreSQL, at SQLite. May ibang database systems na gumagamit ng ibang syntax.

---

## 10. DISTINCT – Removing Duplicates

Ginagamit ang `DISTINCT` para alisin ang duplicate values sa query result.

### Example Data

| student_id | full_name | course |
|---|---|---|
| 1 | Ana Cruz | BSCS |
| 2 | Mark Reyes | BSIT |
| 3 | Lea Santos | BSCS |
| 4 | John Dela Cruz | BSIT |

### Without DISTINCT

```sql
SELECT course
FROM students;
```

Possible result:

```text
BSCS
BSIT
BSCS
BSIT
```

### With DISTINCT

```sql
SELECT DISTINCT course
FROM students;
```

Result:

```text
BSCS
BSIT
```

### DISTINCT with Multiple Columns

```sql
SELECT DISTINCT course, age
FROM students;
```

Meaning: Ibalik ang unique combinations ng `course` at `age`.

**Remember:** Hindi nito binubura ang duplicate records sa original table. Query result lang ang naaapektuhan.

---

# Quick SQL Cheat Sheet

| Goal | SQL Command |
|---|---|
| Create Database | `CREATE DATABASE school_db;` |
| Use Database | `USE school_db;` |
| Create Table | `CREATE TABLE students (...);` |
| Insert Data | `INSERT INTO students VALUES (...);` |
| Retrieve All | `SELECT * FROM students;` |
| Select Specific | `SELECT full_name FROM students;` |
| Filter Data | `WHERE age > 20` |
| Sort Ascending | `ORDER BY age ASC` |
| Sort Descending | `ORDER BY age DESC` |
| Limit Results | `LIMIT 5` |
| Remove Duplicates | `SELECT DISTINCT course` |

---

# Combining SQL Commands

Puwedeng pagsamahin ang mga natutunan mong SQL commands sa isang query.

```sql
SELECT DISTINCT course
FROM students
WHERE age >= 18
ORDER BY course ASC
LIMIT 5;
```

Explanation:

1. `SELECT DISTINCT course` – Kunin ang unique courses.
2. `FROM students` – Mula sa students table.
3. `WHERE age >= 18` – Students na 18 pataas.
4. `ORDER BY course ASC` – Alphabetical order.
5. `LIMIT 5` – Maximum na 5 results.

---

# Important Reminders

1. SQL keywords are commonly written in uppercase.
2. Text values use single quotation marks.
3. Numbers usually do not need quotation marks.
4. Use semicolon `;` to end SQL statements.
5. Always double-check your table and column names.
6. Practice using sample databases first.

### Common SQL Query Structure

```sql
SELECT column_name
FROM table_name
WHERE condition
ORDER BY column_name ASC
LIMIT 5;
```

---

