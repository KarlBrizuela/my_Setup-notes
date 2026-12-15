# SQL Learning Notes

# Phase 4 – SQL Joins and Relationships



## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [Understanding Relationships](#01-understanding-relationships) |
| 02 | [Primary Key](#02-primary-key) |
| 03 | [Foreign Key](#03-foreign-key) |
| 04 | [INNER JOIN](#04-inner-join) |
| 05 | [LEFT JOIN](#05-left-join) |
| 06 | [RIGHT JOIN](#06-right-join) |
| 07 | [CROSS JOIN](#07-cross-join) |
| 08 | [SELF JOIN](#08-self-join) |
| 09 | [Joining Multiple Tables](#09-joining-multiple-tables) |
| 10 | [JOIN vs Subquery](#10-join-vs-subquery) |

---

# Sample Database for Phase 4

Bago tayo mag-aral ng JOIN, kailangan muna nating magkaroon ng multiple tables.

Gagamit tayo ng school database.

### 1. Departments Table

| department_id | department_name |
|---:|---|
| 1 | Computer Science |
| 2 | Information Technology |
| 3 | Business Administration |

### 2. Students Table

| student_id | full_name | department_id |
|---:|---|---:|
| 1 | Ana Cruz | 1 |
| 2 | Mark Reyes | 2 |
| 3 | Lea Santos | 1 |
| 4 | John Dela Cruz | 2 |
| 5 | Peter Garcia | 3 |
| 6 | Maria Lopez | NULL |

### 3. Courses Table

| course_id | course_name |
|---:|---|
| 101 | Database Management |
| 102 | Web Development |
| 103 | Programming |

### 4. Enrollments Table

| enrollment_id | student_id | course_id |
|---:|---:|---:|
| 1 | 1 | 101 |
| 2 | 1 | 102 |
| 3 | 2 | 101 |
| 4 | 3 | 103 |
| 5 | 4 | 102 |

Gagamitin natin ang mga tables na ito sa mga susunod na lessons.

---

## 01. Understanding Relationships

Ang **Relationships** sa SQL ay connections between two or more tables.

Ginagamit ito para mai-connect ang related information without storing everything in one huge table.

### Bakit kailangan ng Relationships?

Imagine kung lahat ng information ay nasa iisang table.

| student_id | full_name | department_name |
|---:|---|---|
| 1 | Ana Cruz | Computer Science |
| 2 | Mark Reyes | Information Technology |
| 3 | Lea Santos | Computer Science |

Mapapansin mo na paulit-ulit ang department names.

Mas organized kung magkahiwalay ang students at departments tables.

### Types of Relationships

#### A. One-to-One (1:1)

Isang record sa Table A ay connected sa isang record sa Table B.

Example:

- One student has one student profile.
- One student profile belongs to one student.

```text
Students
   |
   | 1 : 1
   |
Student Profiles
```

#### B. One-to-Many (1:M)

Isang record sa Table A ay puwedeng connected sa maraming records sa Table B.

Example:

- One department has many students.
- Each student belongs to one department.

```text
Departments
     |
     | 1 : Many
     |
  Students
```

#### C. Many-to-Many (M:N)

Maraming records sa Table A ay puwedeng connected sa maraming records sa Table B.

Example:

- One student can enroll in many courses.
- One course can have many students.

```text
Students
    |
    | Many-to-Many
    |
  Courses
```

Usually, gumagamit tayo ng **junction table** o **bridge table** para i-connect ang dalawang tables.

Example:

```text
Students
    |
    |
Enrollments
    |
    |
Courses
```

Ang `enrollments` ang nag-uugnay sa students at courses.

**Remember:**

| Relationship | Meaning |
|---|---|
| One-to-One | One record to one record |
| One-to-Many | One record to many records |
| Many-to-Many | Many records to many records |

**Analogy:** Parang school organization. Isang department ang may maraming students, at ang bawat student ay puwedeng mag-enroll sa maraming subjects.

---

## 02. Primary Key

Ang **PRIMARY KEY** ay column o combination of columns na ginagamit para uniquely identify ang bawat record sa isang table.

### Example

Students Table:

| student_id | full_name |
|---:|---|
| 1 | Ana Cruz |
| 2 | Mark Reyes |
| 3 | Lea Santos |

Sa example, ang `student_id` ang Primary Key.

Bakit?

- Unique ang bawat student ID.
- Hindi puwedeng magkaroon ng duplicate IDs.
- Hindi puwedeng NULL ang Primary Key.

### Creating a Primary Key

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    age INT
);
```

Meaning:

Ang `student_id` ang magiging unique identifier ng bawat student.

### Composite Primary Key

Puwede ring gumamit ng dalawang columns bilang isang Primary Key.

Example:

```sql
CREATE TABLE enrollments (
    student_id INT,
    course_id INT,
    enrollment_date DATE,

    PRIMARY KEY (student_id, course_id)
);
```

Meaning:

Ang combination ng `student_id` at `course_id` ang unique identifier.

Hindi puwedeng magkaroon ng parehong student na may parehong course combination nang dalawang beses.

**Remember:**

- Primary Key = Unique identifier.
- Cannot contain NULL values.
- Cannot contain duplicate values.
- One table has one Primary Key constraint, pero maaari itong binubuo ng multiple columns.

---

## 03. Foreign Key

Ang **FOREIGN KEY** ay column na ginagamit para mag-connect ng isang table sa Primary Key ng another table.

### Example

Departments Table:

| department_id | department_name |
|---:|---|
| 1 | Computer Science |
| 2 | Information Technology |
| 3 | Business Administration |

Students Table:

| student_id | full_name | department_id |
|---:|---|---:|
| 1 | Ana Cruz | 1 |
| 2 | Mark Reyes | 2 |
| 3 | Lea Santos | 1 |

Mapapansin mo na ang `department_id` ay parehong ginagamit sa dalawang tables.

- Sa `departments`, ito ang Primary Key.
- Sa `students`, ito ang Foreign Key.

### Creating a Foreign Key

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);
```

Then create students table:

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,

    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
);
```

Meaning:

Ang `department_id` sa students table ay kailangang tumukoy sa existing department ID sa departments table, maliban kung pinapayagan ang NULL.

### Primary Key vs Foreign Key

| Primary Key | Foreign Key |
|---|---|
| Uniquely identifies a record | Connects related tables |
| Cannot be NULL | Can be NULL, if allowed |
| Cannot have duplicates | Duplicates are allowed |
| One PK constraint per table | Multiple FK constraints are possible |

### Important: Referential Integrity

Ang Foreign Key ay tumutulong para mapanatili ang consistency ng related data.

Halimbawa, hindi ka basta makakapag-insert ng student na may `department_id = 99` kung walang department na may ID 99.

**Analogy:**

- Primary Key = Student ID card.
- Foreign Key = Reference na nagsasabi kung saang department kabilang ang student.

---

## 04. INNER JOIN

Ang **INNER JOIN** ay ginagamit para pagsamahin ang records mula sa dalawang tables kapag may matching values sa specified columns.

Ang result ay naglalaman lang ng matching records.

### Basic Syntax

```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### Example: Students and Departments

```sql
SELECT
    students.full_name,
    departments.department_name
FROM students
INNER JOIN departments
ON students.department_id = departments.department_id;
```

Result:

| full_name | department_name |
|---|---|
| Ana Cruz | Computer Science |
| Mark Reyes | Information Technology |
| Lea Santos | Computer Science |
| John Dela Cruz | Information Technology |
| Peter Garcia | Business Administration |

Bakit walang Maria Lopez?

Dahil `NULL` ang kanyang `department_id`, kaya walang matching department.

### Using Table Aliases

Puwede nating paikliin ang table names gamit ang aliases.

```sql
SELECT
    s.full_name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
ON s.department_id = d.department_id;
```

Meaning:

- `s` = students
- `d` = departments

Mas madaling basahin ang query kapag maraming tables.

### INNER JOIN Visualization

```text
Students          Departments
   A                    A
   B                    B
   C                    C

INNER JOIN = Matching records only
```

**Remember:** INNER JOIN returns only rows that satisfy the join condition.

**Analogy:** Parang paghahanap ng students na may registered department. Kapag walang matching department, hindi isasama sa result.

---

## 05. LEFT JOIN

Ang **LEFT JOIN** ay ginagamit para makuha ang lahat ng records mula sa left table at ang matching records mula sa right table.

Kapag walang matching record sa right table, `NULL` ang values nito.

### Basic Syntax

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```

### Example: All Students and Their Departments

```sql
SELECT
    s.full_name,
    d.department_name
FROM students AS s
LEFT JOIN departments AS d
ON s.department_id = d.department_id;
```

Result:

| full_name | department_name |
|---|---|
| Ana Cruz | Computer Science |
| Mark Reyes | Information Technology |
| Lea Santos | Computer Science |
| John Dela Cruz | Information Technology |
| Peter Garcia | Business Administration |
| Maria Lopez | NULL |

Bakit kasama si Maria Lopez?

Dahil lahat ng records mula sa left table (`students`) ay kasama kahit walang matching department.

### LEFT JOIN Visualization

```text
LEFT TABLE             RIGHT TABLE
  ALL ROWS               MATCHING ROWS
     |                         |
     |                         |
     +------ LEFT JOIN --------+
```

**Remember:**

- All rows from the left table are returned.
- Matching rows from the right table are included.
- Unmatched right-side values become NULL.

**Analogy:** Parang attendance list. Ipapakita mo lahat ng students kahit may ilan na walang assigned department.

---

## 06. RIGHT JOIN

Ang **RIGHT JOIN** ay ginagamit para makuha ang lahat ng records mula sa right table at ang matching records mula sa left table.

Kapag walang matching record sa left table, `NULL` ang values nito.

### Basic Syntax

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```

### Example: All Departments and Their Students

```sql
SELECT
    s.full_name,
    d.department_name
FROM students AS s
RIGHT JOIN departments AS d
ON s.department_id = d.department_id;
```

Result:

| full_name | department_name |
|---|---|
| Ana Cruz | Computer Science |
| Lea Santos | Computer Science |
| Mark Reyes | Information Technology |
| John Dela Cruz | Information Technology |
| Peter Garcia | Business Administration |

Sa example na ito, lahat ng departments ay kasama.

Kung may department na walang students, lalabas pa rin ito with `NULL` sa `full_name`.

### RIGHT JOIN Visualization

```text
LEFT TABLE             RIGHT TABLE
 MATCHING ROWS             ALL ROWS
     |                         |
     |                         |
     +------ RIGHT JOIN -------+
```

**Remember:**

- All rows from the right table are returned.
- Matching rows from the left table are included.
- Unmatched left-side values become NULL.

**Tip:** Puwede mong palitan ang RIGHT JOIN ng LEFT JOIN by switching the order of the tables.

---

## 07. CROSS JOIN

Ang **CROSS JOIN** ay ginagamit para gumawa ng lahat ng possible combinations ng rows mula sa dalawang tables.

Tinatawag din itong Cartesian Product.

### Basic Syntax

```sql
SELECT *
FROM table1
CROSS JOIN table2;
```

### Example

Colors Table:

| color |
|---|
| Red |
| Blue |

Sizes Table:

| size |
|---|
| Small |
| Medium |
| Large |

Query:

```sql
SELECT
    colors.color,
    sizes.size
FROM colors
CROSS JOIN sizes;
```

Result:

| color | size |
|---|---|
| Red | Small |
| Red | Medium |
| Red | Large |
| Blue | Small |
| Blue | Medium |
| Blue | Large |

Result: 6 combinations.

### How to Calculate CROSS JOIN Results

Formula:

```text
Rows in Table A × Rows in Table B
```

Example:

```text
2 colors × 3 sizes = 6 rows
```

**Remember:**

- No matching condition using `ON` is required for a basic CROSS JOIN.
- Every row from the first table is combined with every row from the second table.
- Be careful when using large tables because the result can become very large.

**Analogy:** Parang pagpili ng shirt color at shirt size. Lahat ng colors ay pagsasamahin sa lahat ng available sizes.

---

## 08. SELF JOIN

Ang **SELF JOIN** ay ginagamit para i-join ang isang table sa sarili nito.

Useful ito kapag may relationship ang records within the same table.

### Example: Employees Table

| employee_id | employee_name | manager_id |
|---:|---|---:|
| 1 | John | NULL |
| 2 | Ana | 1 |
| 3 | Mark | 1 |
| 4 | Lea | 2 |

Mapapansin mo na ang `manager_id` ay tumutukoy sa `employee_id` ng manager.

### SELF JOIN Query

```sql
SELECT
    e.employee_name AS employee,
    m.employee_name AS manager
FROM employees AS e
LEFT JOIN employees AS m
ON e.manager_id = m.employee_id;
```

Result:

| employee | manager |
|---|---|
| John | NULL |
| Ana | John |
| Mark | John |
| Lea | Ana |

Explanation:

- `e` = Employee table alias.
- `m` = Manager table alias.
- Parehong employees table ang ginagamit.
- Magkaiba lang ang aliases para ma-distinguish ang roles.

### SELF JOIN Visualization

```text
       EMPLOYEES TABLE
              |
        +-----+-----+
        |           |
     Employee     Manager
        |           |
        +-----+-----+
              |
           SELF JOIN
```

**Remember:** SELF JOIN = Joining a table to itself.

**Analogy:** Parang company directory kung saan hinahanap mo kung sino ang manager ng bawat employee.

---

## 09. Joining Multiple Tables

Puwede kang mag-join ng more than two tables sa isang SQL query.

Useful ito kapag kailangan mong kunin ang information mula sa iba't ibang related tables.

### Example Database

Mayroon tayong:

1. Students
2. Enrollments
3. Courses

Ang `enrollments` ang nag-uugnay sa students at courses.

### Joining Three Tables

```sql
SELECT
    s.full_name,
    c.course_name
FROM students AS s
INNER JOIN enrollments AS e
ON s.student_id = e.student_id
INNER JOIN courses AS c
ON e.course_id = c.course_id;
```

Result:

| full_name | course_name |
|---|---|
| Ana Cruz | Database Management |
| Ana Cruz | Web Development |
| Mark Reyes | Database Management |
| Lea Santos | Programming |
| John Dela Cruz | Web Development |

Explanation:

1. `students` – Kunin ang student information.
2. `enrollments` – I-connect ang students sa enrolled courses.
3. `courses` – Kunin ang actual course names.

### Joining Four Tables

Puwede ka pang magdagdag ng ibang related tables.

Example:

```sql
SELECT
    s.full_name,
    d.department_name,
    c.course_name
FROM students AS s
INNER JOIN departments AS d
ON s.department_id = d.department_id
INNER JOIN enrollments AS e
ON s.student_id = e.student_id
INNER JOIN courses AS c
ON e.course_id = c.course_id;
```

Meaning:

Ipakita ang:
- Student name.
- Department name.
- Course name.

Lahat ng ito ay galing sa four different tables.

**Remember:**

- Puwedeng mag-join ng maraming tables.
- Bawat relationship ay kailangang may tamang join condition.
- Gumamit ng table aliases para mas readable ang query.
- Siguraduhing tama ang Primary Key at Foreign Key relationships.

---

## 10. JOIN vs Subquery

Parehong ginagamit ang `JOIN` at `SUBQUERY` para kumuha ng related information sa database.

Pero magkaiba ang approach nila.

### What is JOIN?

Ang `JOIN` ay ginagamit para pagsamahin ang records mula sa multiple tables.

Example:

```sql
SELECT
    s.full_name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
ON s.department_id = d.department_id;
```

Meaning: Ipakita ang student names kasama ang kanilang department names.

### What is a Subquery?

Ang **Subquery** ay query na nasa loob ng isa pang SQL query.

Tinatawag din itong nested query.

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

### Example: Find Students in Computer Science

```sql
SELECT full_name
FROM students
WHERE department_id = (
    SELECT department_id
    FROM departments
    WHERE department_name = 'Computer Science'
);
```

Explanation:

1. Inner query – Hanapin ang department ID ng Computer Science.
2. Outer query – Hanapin ang students na may matching department ID.

Result:

| full_name |
|---|
| Ana Cruz |
| Lea Santos |

### JOIN vs Subquery Comparison

| JOIN | SUBQUERY |
|---|---|
| Combines data from tables | Uses a query inside another query |
| Useful for displaying related columns | Useful for filtering or calculating based on another query |
| Uses JOIN and ON | Uses nested SELECT statements |
| Can return columns from multiple tables | Depends on how the outer query uses its result |

### When to Use JOIN?

Gamitin ang JOIN kapag gusto mong ipakita ang related columns from multiple tables.

Example:

```sql
SELECT
    s.full_name,
    d.department_name
FROM students AS s
INNER JOIN departments AS d
ON s.department_id = d.department_id;
```

### When to Use Subquery?

Gamitin ang Subquery kapag kailangan mo ng result mula sa isang query para mag-filter o mag-compute sa another query.

Example:

```sql
SELECT full_name
FROM students
WHERE grade > (
    SELECT AVG(grade)
    FROM students
);
```

Meaning: Hanapin ang students na may grade na mas mataas sa overall average grade.

**Remember:**

- JOIN = Combine related data.
- Subquery = Use one query inside another query.

Hindi ibig sabihin na laging mas mabilis ang JOIN o Subquery. Performance depends sa database, query structure, indexes, at data.

---

# Quick SQL Cheat Sheet

| Goal | SQL |
|---|---|
| Connect matching records | `INNER JOIN` |
| Get all left table records | `LEFT JOIN` |
| Get all right table records | `RIGHT JOIN` |
| Get all combinations | `CROSS JOIN` |
| Join table to itself | `SELF JOIN` |
| Connect multiple tables | Multiple `JOIN` statements |
| Identify unique records | `PRIMARY KEY` |
| Reference another table | `FOREIGN KEY` |
| Nested query | `SUBQUERY` |

### Common JOIN Syntax

```sql
-- INNER JOIN
SELECT *
FROM students AS s
INNER JOIN departments AS d
ON s.department_id = d.department_id;

-- LEFT JOIN
SELECT *
FROM students AS s
LEFT JOIN departments AS d
ON s.department_id = d.department_id;

-- RIGHT JOIN
SELECT *
FROM students AS s
RIGHT JOIN departments AS d
ON s.department_id = d.department_id;

-- CROSS JOIN
SELECT *
FROM students
CROSS JOIN departments;
```

---

# JOIN Comparison

| JOIN Type | What It Returns |
|---|---|
| INNER JOIN | Matching records only |
| LEFT JOIN | All left records + matching right records |
| RIGHT JOIN | All right records + matching left records |
| CROSS JOIN | Every possible combination |
| SELF JOIN | Records joined within the same table |

---

# Important Reminders

1. Primary Key uniquely identifies each record.
2. Foreign Key connects related tables.
3. Relationships help organize database information.
4. INNER JOIN returns matching records only.
5. LEFT JOIN preserves all rows from the left table.
6. RIGHT JOIN preserves all rows from the right table.
7. CROSS JOIN creates every possible combination.
8. SELF JOIN connects a table to itself.
9. Multiple JOINs allow you to retrieve data from multiple tables.
10. Subqueries are queries inside another query.
11. Use table aliases to make complex queries easier to read.
12. Always verify that your JOIN conditions use the correct related columns.
13. A missing or incorrect JOIN condition can produce unexpected results or too many rows.
14. `NULL` values do not match using ordinary equality (`=`).

---



