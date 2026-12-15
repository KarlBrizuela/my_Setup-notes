# SQL Learning Notes

# Phase 5 – SQL Data Manipulation and Constraints



## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [UPDATE](#01-update) |
| 02 | [DELETE](#02-delete) |
| 03 | [ALTER TABLE](#03-alter-table) |
| 04 | [DROP TABLE and TRUNCATE](#04-drop-table-and-truncate) |
| 05 | [Constraints](#05-constraints) |
| 06 | [UNIQUE Constraint](#06-unique-constraint) |
| 07 | [NOT NULL Constraint](#07-not-null-constraint) |
| 08 | [DEFAULT Constraint](#08-default-constraint) |
| 09 | [CHECK Constraint](#09-check-constraint) |
| 10 | [ON DELETE and ON UPDATE](#10-on-delete-and-on-update) |

---

# Sample Database for Phase 5

Gagamit tayo ng `students` table para sa examples.

### Students Table

| student_id | full_name | age | course | grade |
|---:|---|---:|---|---:|
| 1 | Ana Cruz | 20 | BSCS | 95 |
| 2 | Mark Reyes | 21 | BSIT | 85 |
| 3 | Lea Santos | 19 | BSCS | 92 |
| 4 | John Dela Cruz | 22 | BSIT | 75 |
| 5 | Peter Garcia | 18 | BSBA | 88 |

---

## 01. UPDATE

Ang `UPDATE` ay ginagamit para baguhin o i-modify ang existing records sa isang table.

Halimbawa, gusto mong baguhin ang age, name, o course ng isang student.

### Basic Syntax

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

### Example: Update Student Age

```sql
UPDATE students
SET age = 21
WHERE student_id = 1;
```

Meaning:

- `UPDATE students` – Table na babaguhin.
- `SET age = 21` – Baguhin ang age into 21.
- `WHERE student_id = 1` – Student na may ID 1 lang ang babaguhin.

### Update Multiple Columns

```sql
UPDATE students
SET age = 22,
    course = 'BSIT'
WHERE student_id = 1;
```

Meaning: Sabay na baguhin ang age at course ng student na may ID 1.

### Update Multiple Records

```sql
UPDATE students
SET grade = 90
WHERE course = 'BSCS';
```

Meaning: Gawing 90 ang grade ng lahat ng BSCS students.

### Important: UPDATE Without WHERE

```sql
UPDATE students
SET grade = 90;
```

Warning: Lahat ng records sa students table ay magkakaroon ng grade na 90.

**Remember:**

- `UPDATE` = Modify existing data.
- `SET` = New value.
- `WHERE` = Piliin kung aling records ang babaguhin.

**Analogy:** Parang pag-edit ng student information sa school records.

---

## 02. DELETE

Ang `DELETE` ay ginagamit para magtanggal ng existing records mula sa isang table.

### Basic Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

### Example: Delete One Student

```sql
DELETE FROM students
WHERE student_id = 1;
```

Meaning: Burahin ang student na may ID 1.

### Delete Multiple Records

```sql
DELETE FROM students
WHERE course = 'BSCS';
```

Meaning: Burahin lahat ng students na BSCS ang course.

### DELETE Without WHERE

```sql
DELETE FROM students;
```

Warning: Tatanggalin nito ang lahat ng rows sa table, pero mananatili ang table structure.

### UPDATE vs DELETE

| UPDATE | DELETE |
|---|---|
| Changes existing data | Removes existing records |
| Uses SET | Does not use SET |
| Can modify selected rows | Can delete selected rows |

**Remember:** Laging i-check ang `WHERE` condition bago mag-execute ng DELETE.

**Analogy:** UPDATE = I-edit ang record. DELETE = Burahin ang record.

---

## 03. ALTER TABLE

Ang `ALTER TABLE` ay ginagamit para baguhin ang structure ng existing table.

Puwede kang:
- Mag-add ng column.
- Mag-modify ng column.
- Mag-rename ng column.
- Mag-delete ng column.

### Add Column

```sql
ALTER TABLE students
ADD email VARCHAR(100);
```

Meaning: Magdagdag ng bagong `email` column sa students table.

### Add Multiple Columns

```sql
ALTER TABLE students
ADD phone VARCHAR(20),
ADD address VARCHAR(150);
```

Syntax for adding multiple columns can vary by database.

### Modify Column

MySQL example:

```sql
ALTER TABLE students
MODIFY full_name VARCHAR(150);
```

Meaning: Baguhin ang maximum length ng `full_name` from 100 to 150 characters.

### Rename Column

MySQL example:

```sql
ALTER TABLE students
RENAME COLUMN full_name TO student_name;
```

Meaning: Palitan ang pangalan ng `full_name` into `student_name`.

### Drop Column

```sql
ALTER TABLE students
DROP COLUMN email;
```

Meaning: Tanggalin ang `email` column.

### Rename Table

```sql
ALTER TABLE students
RENAME TO school_students;
```

Meaning: Palitan ang table name na `students` into `school_students`.

**Remember:**

- `ALTER TABLE` = Change table structure.
- `ADD` = Add column.
- `MODIFY` = Change column definition (MySQL).
- `RENAME COLUMN` = Change column name.
- `DROP COLUMN` = Remove column.

Note: Exact ALTER TABLE syntax differs among MySQL, PostgreSQL, SQLite, and SQL Server.

---

## 04. DROP TABLE and TRUNCATE

Parehong ginagamit ang `DROP TABLE` at `TRUNCATE` para tanggalin ang data, pero magkaiba ang kanilang effects.

### DROP TABLE

Ginagamit para tanggalin ang buong table kasama ang structure at data nito.

```sql
DROP TABLE students;
```

Meaning:

- Mawawala ang students table.
- Mawawala ang lahat ng records.
- Mawawala rin ang table structure.

### TRUNCATE TABLE

Ginagamit para tanggalin ang lahat ng records sa isang table habang pinapanatili ang table structure.

```sql
TRUNCATE TABLE students;
```

Meaning:

- Mawawala lahat ng student records.
- Mananatili ang columns.
- Mananatili ang table structure.

### DELETE vs TRUNCATE vs DROP

| Command | Deletes Rows | Removes Structure |
|---|---|---|
| DELETE | Yes, selected or all | No |
| TRUNCATE | All rows | No |
| DROP | All rows | Yes |

### Example

```sql
-- Delete selected records
DELETE FROM students
WHERE student_id = 1;

-- Remove all records
TRUNCATE TABLE students;

-- Remove the entire table
DROP TABLE students;
```

**Important Reminders:**

- `DELETE` can use WHERE.
- `TRUNCATE` normally removes all rows and does not use WHERE.
- `DROP` removes the entire table.
- Transaction and rollback behavior depends on the database system.
- Foreign Key relationships can restrict TRUNCATE or DROP.

**Analogy:**

- DELETE = Burahin ang selected entries sa notebook.
- TRUNCATE = Burahin lahat ng entries pero panatilihin ang notebook.
- DROP = Itapon pati ang buong notebook.

---

## 05. Constraints

Ang **Constraints** ay rules na inilalagay sa database para masigurong valid at consistent ang data.

Halimbawa:

- Hindi dapat duplicate ang email.
- Hindi dapat walang pangalan ang student.
- Dapat may default status ang bagong record.
- Hindi dapat negative ang age.

### Common SQL Constraints

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Unique identifier |
| FOREIGN KEY | Connects related tables |
| UNIQUE | Prevent duplicate values |
| NOT NULL | Prevent NULL values |
| DEFAULT | Set automatic default value |
| CHECK | Validate a condition |

### Example: Multiple Constraints

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    age INT CHECK (age >= 18),
    status VARCHAR(20) DEFAULT 'Active'
);
```

Explanation:

- `PRIMARY KEY` – Unique student ID.
- `NOT NULL` – Required ang full name.
- `UNIQUE` – Hindi dapat duplicate ang email.
- `CHECK` – Dapat at least 18 ang age.
- `DEFAULT` – Automatic na Active ang status kapag hindi ito binigyan ng value.

**Remember:** Constraints are rules that protect the quality of your database data.

---

## 06. UNIQUE Constraint

Ang `UNIQUE` constraint ay ginagamit para maiwasan ang duplicate values sa isang column o combination of columns.

### Example

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    email VARCHAR(100) UNIQUE
);
```

Meaning: Hindi puwedeng magkaroon ng dalawang records na may parehong email value.

### Example Insert

```sql
INSERT INTO students
(student_id, full_name, email)
VALUES
(1, 'Ana Cruz', 'ana@gmail.com');
```

Valid ito.

Pero kung susubukan mong mag-insert ng parehong email:

```sql
INSERT INTO students
(student_id, full_name, email)
VALUES
(2, 'Mark Reyes', 'ana@gmail.com');
```

Magkakaroon ng UNIQUE constraint violation.

### UNIQUE vs PRIMARY KEY

| PRIMARY KEY | UNIQUE |
|---|---|
| Identifies each row | Prevents duplicate values |
| Cannot be NULL | NULL behavior depends on database |
| Only one PK constraint per table | Multiple UNIQUE constraints allowed |

**Remember:** UNIQUE = No duplicate values.

---

## 07. NOT NULL Constraint

Ang `NOT NULL` constraint ay ginagamit para siguraduhing may value ang isang column.

Hindi puwedeng NULL ang value nito.

### Example

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    age INT
);
```

Meaning:

Required ang `full_name`.

### Valid Insert

```sql
INSERT INTO students
(student_id, full_name, age)
VALUES
(1, 'Ana Cruz', 20);
```

### Invalid Insert

```sql
INSERT INTO students
(student_id, full_name, age)
VALUES
(2, NULL, 21);
```

Magkakaroon ng NOT NULL constraint violation.

### NOT NULL vs Empty String

Important difference:

```sql
NULL
```

Means walang value o unknown value.

```sql
''
```

Means empty string.

Ang NOT NULL ay hindi automatic na nagbabawal sa empty string.

**Remember:** NOT NULL = Required ang value, pero hindi nito automatic na vine-validate kung meaningful ang text.

---

## 08. DEFAULT Constraint

Ang `DEFAULT` constraint ay ginagamit para mag-set ng automatic value kapag hindi nag-provide ng value ang user sa isang column.

### Example

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    status VARCHAR(20) DEFAULT 'Active'
);
```

Meaning: Kapag hindi nagbigay ng status, automatic na `Active` ang ilalagay.

### Insert Without Status

```sql
INSERT INTO students
(student_id, full_name)
VALUES
(1, 'Ana Cruz');
```

Result:

| student_id | full_name | status |
|---:|---|---|
| 1 | Ana Cruz | Active |

### Insert With Custom Status

```sql
INSERT INTO students
(student_id, full_name, status)
VALUES
(2, 'Mark Reyes', 'Inactive');
```

Result:

| student_id | full_name | status |
|---:|---|---|
| 2 | Mark Reyes | Inactive |

### Important: DEFAULT vs NULL

Kapag explicitly nag-insert ka ng NULL:

```sql
INSERT INTO students
(student_id, full_name, status)
VALUES
(3, 'Lea Santos', NULL);
```

Hindi automatic na gagamitin ang DEFAULT value. Ang magiging result ay NULL kung pinapayagan ng column.

**Remember:** DEFAULT = Automatic value kapag omitted ang column sa INSERT o ginamit ang DEFAULT keyword.

---

## 09. CHECK Constraint

Ang `CHECK` constraint ay ginagamit para mag-validate ng condition bago payagan ang pag-insert o pag-update ng data.

### Example: Age Validation

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    age INT CHECK (age >= 18)
);
```

Meaning: Dapat 18 pataas ang age.

### Valid Insert

```sql
INSERT INTO students
(student_id, full_name, age)
VALUES
(1, 'Ana Cruz', 20);
```

Valid dahil 20 ang age.

### Invalid Insert

```sql
INSERT INTO students
(student_id, full_name, age)
VALUES
(2, 'Mark Reyes', 15);
```

Magkakaroon ng CHECK constraint violation.

### CHECK with Grade

```sql
CREATE TABLE grades (
    grade_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    grade INT CHECK (grade BETWEEN 0 AND 100)
);
```

Meaning: Ang grade ay dapat between 0 and 100.

### CHECK with Multiple Conditions

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    age INT,
    salary DECIMAL(10,2),

    CHECK (age >= 18),
    CHECK (salary > 0)
);
```

**Remember:** CHECK = Validate values based on a condition.

Note: Enforcement and supported CHECK features may vary depending on the database version.

---

## 10. ON DELETE and ON UPDATE

Ang `ON DELETE` at `ON UPDATE` ay ginagamit kasama ng FOREIGN KEY para kontrolin kung ano ang mangyayari sa related records kapag binago o dinelete ang referenced record.

### Sample Tables

Departments:

| department_id | department_name |
|---:|---|
| 1 | Computer Science |
| 2 | Information Technology |

Students:

| student_id | full_name | department_id |
|---:|---|---:|
| 1 | Ana Cruz | 1 |
| 2 | Mark Reyes | 2 |

Ang `department_id` sa students table ay Foreign Key na tumutukoy sa departments table.

### ON DELETE CASCADE

Kapag dinelete ang parent record, automatic na made-delete rin ang related child records.

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,

    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
    ON DELETE CASCADE
);
```

Example:

```sql
DELETE FROM departments
WHERE department_id = 1;
```

Effect:

- Made-delete ang Computer Science department.
- Made-delete rin ang students na naka-reference sa department 1.

**Warning:** Gamitin lamang ang CASCADE kapag talagang gusto mong ma-delete ang dependent records.

### ON DELETE SET NULL

Kapag dinelete ang parent record, magiging NULL ang Foreign Key ng related child records.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,

    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
    ON DELETE SET NULL
);
```

Important: Dapat nullable ang `department_id` column.

### ON DELETE RESTRICT

Pinipigilan ang pag-delete ng parent record kapag may related child records.

```sql
FOREIGN KEY (department_id)
REFERENCES departments(department_id)
ON DELETE RESTRICT
```

Meaning: Hindi puwedeng burahin ang department hangga't may students na naka-reference dito.

### ON UPDATE CASCADE

Kapag binago ang referenced Primary Key value, automatic na maa-update ang matching Foreign Key values.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100),
    department_id INT,

    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
    ON UPDATE CASCADE
);
```

Example:

Kung ang department ID ay binago from 1 to 10, automatic ding magiging 10 ang corresponding `department_id` sa related students.

### Common Referential Actions

| Action | Meaning |
|---|---|
| CASCADE | Apply the change to related records |
| SET NULL | Set related Foreign Key values to NULL |
| RESTRICT | Prevent the operation if related records exist |
| NO ACTION | Do not allow a referential integrity violation |

Note: Exact behavior and support of referential actions can vary between database systems.

**Remember:**

- ON DELETE = What happens when the parent record is deleted.
- ON UPDATE = What happens when the referenced key is updated.
- CASCADE = Automatically apply the change.
- SET NULL = Remove the reference.
- RESTRICT = Prevent the operation.

---

# Quick SQL Cheat Sheet

| Goal | SQL Command |
|---|---|
| Update records | `UPDATE students SET age = 21 WHERE student_id = 1;` |
| Delete selected records | `DELETE FROM students WHERE student_id = 1;` |
| Add column | `ALTER TABLE students ADD email VARCHAR(100);` |
| Remove column | `ALTER TABLE students DROP COLUMN email;` |
| Rename column | `ALTER TABLE students RENAME COLUMN full_name TO student_name;` |
| Delete all records | `TRUNCATE TABLE students;` |
| Delete entire table | `DROP TABLE students;` |
| Prevent duplicates | `UNIQUE` |
| Require a value | `NOT NULL` |
| Set automatic value | `DEFAULT` |
| Validate a condition | `CHECK` |
| Delete dependent records | `ON DELETE CASCADE` |
| Update related keys | `ON UPDATE CASCADE` |

---

# Important Reminders

1. Always use WHERE when updating or deleting specific records.
2. UPDATE changes existing records.
3. DELETE removes selected records.
4. ALTER TABLE changes table structure.
5. DROP TABLE removes the entire table.
6. TRUNCATE removes all records but keeps the table structure.
7. Constraints protect data integrity.
8. UNIQUE prevents duplicate values.
9. NOT NULL requires a value.
10. DEFAULT provides an automatic value when omitted.
11. CHECK validates a condition.
12. Foreign Keys maintain relationships between tables.
13. ON DELETE and ON UPDATE control what happens to related records.
14. Always test destructive commands using sample data first.
15. SQL syntax and behavior may differ between MySQL, PostgreSQL, SQLite, and SQL Server.

---

# Phase 5 Completed!

