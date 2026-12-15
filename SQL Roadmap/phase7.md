# SQL Learning Notes

# Phase 7 – Database Design and Normalization



## Table of Contents

| Lesson | Topic |
|---|---|
| 01 | [Understanding Database Design](#01-understanding-database-design) |
| 02 | [Entity Relationship Diagram (ERD)](#02-entity-relationship-diagram-erd) |
| 03 | [One-to-One Relationships](#03-one-to-one-relationships) |
| 04 | [One-to-Many Relationships](#04-one-to-many-relationships) |
| 05 | [Many-to-Many Relationships](#05-many-to-many-relationships) |
| 06 | [Database Normalization](#06-database-normalization) |
| 07 | [First Normal Form (1NF)](#07-first-normal-form-1nf) |
| 08 | [Second Normal Form (2NF)](#08-second-normal-form-2nf) |
| 09 | [Third Normal Form (3NF)](#09-third-normal-form-3nf) |
| 10 | [Denormalization](#10-denormalization) |

---

# 01. Understanding Database Design

Ang **Database Design** ay proseso ng pagpaplano kung paano ise-save, i-organize, at i-connect ang data sa isang database.

Bago tayo gumawa ng tables gamit ang SQL, kailangan muna nating isipin kung anong information ang kailangan ng application at kung paano magkakaugnay ang mga ito.

### Example: School Management System

Imagine gumagawa ka ng School Management System.

Kailangan mong i-store ang information tungkol sa:

- Students
- Teachers
- Courses
- Subjects
- Enrollments
- Grades

Instead na ilagay lahat sa isang malaking table, mas magandang paghiwalayin ang data sa different tables.

### Poor Database Design

| student_id | student_name | course | teacher | subject |
|---|---|---|---|---|
| 1 | Ana Cruz | BSCS | Mr. John | Programming |
| 2 | Mark Reyes | BSIT | Ms. Lea | Networking |
| 3 | Peter Garcia | BSCS | Mr. John | Database |

Problems:

- Paulit-ulit ang information.
- Mahirap mag-update ng records.
- Puwedeng magkaroon ng inconsistent data.
- Mahirap i-maintain kapag lumaki ang application.

### Better Database Design

Students Table:

| student_id | student_name | course_id |
|---:|---|---:|
| 1 | Ana Cruz | 1 |
| 2 | Mark Reyes | 2 |
| 3 | Peter Garcia | 1 |

Courses Table:

| course_id | course_name |
|---:|---|
| 1 | BSCS |
| 2 | BSIT |

Subjects Table:

| subject_id | subject_name |
|---:|---|
| 1 | Programming |
| 2 | Networking |
| 3 | Database |

Mas organized na dahil magkakahiwalay ang information.

### Goals of Good Database Design

1. Avoid unnecessary duplicate data.
2. Maintain data consistency.
3. Establish proper relationships.
4. Make queries easier.
5. Improve database maintenance.
6. Protect data integrity.

**Analogy:** Parang pag-aayos ng gamit sa bahay. Hindi mo ilalagay lahat ng gamit sa iisang cabinet. May separate storage para mas madaling hanapin at ayusin.

**Remember:** Database Design = Planning how data will be stored and connected.

---

# 02. Entity Relationship Diagram (ERD)

Ang **ERD** ay isang visual diagram na ginagamit para ipakita ang entities, attributes, at relationships ng isang database.

Bago gumawa ng actual SQL tables, puwede ka munang gumawa ng ERD para makita ang structure ng database.

### What is an Entity?

Ang Entity ay isang object o bagay na gusto nating i-store sa database.

Examples:

- Student
- Teacher
- Product
- Customer
- Order

Usually, ang bawat entity ay magiging isang table sa database.

### What is an Attribute?

Ang Attribute ay property o information tungkol sa isang entity.

Example:

Student Entity:

- student_id
- full_name
- email
- age
- course_id

Usually, ang attributes ay nagiging columns sa database.

### What is a Relationship?

Ang Relationship ay connection between two or more entities.

Example:

- One student belongs to one course.
- One department has many employees.
- One customer can have many orders.

### Example ERD

```text
+------------------+
|     COURSES      |
+------------------+
| PK course_id     |
|    course_name  |
+------------------+
         |
         | 1
         |
         | Many
+------------------+
|     STUDENTS     |
+------------------+
| PK student_id    |
|    student_name  |
| FK course_id     |
+------------------+
```

Explanation:

- `PK` = Primary Key.
- `FK` = Foreign Key.
- One course can have many students.
- Each student belongs to one course.

### Common ERD Symbols

| Symbol | Meaning |
|---|---|
| Rectangle | Entity |
| Attribute | Property of an entity |
| PK | Primary Key |
| FK | Foreign Key |
| 1 | One |
| N or Many | Multiple records |

### Why Use ERD?

- Helps visualize database structure.
- Identifies relationships.
- Helps prevent duplicate data.
- Makes database planning easier.
- Helps developers understand the system.

**Remember:** ERD = Blueprint or visual plan of your database.

---

# 03. One-to-One Relationships

Ang **One-to-One (1:1)** relationship ay nangangahulugang isang record sa Table A ay connected sa isang record lang sa Table B, at vice versa.

### Real-Life Example

Isang person ay may isang passport record.

```text
+-------------+       +-------------+
|   PERSON    |       |   PASSPORT  |
+-------------+       +-------------+
| person_id   | 1---1 | passport_id |
| full_name   |       | person_id   |
+-------------+       +-------------+
```

### SQL Example

Create Persons Table:

```sql
CREATE TABLE persons (
    person_id INT PRIMARY KEY,
    full_name VARCHAR(100)
);
```

Create Passports Table:

```sql
CREATE TABLE passports (
    passport_id INT PRIMARY KEY,
    passport_number VARCHAR(50) UNIQUE,
    person_id INT UNIQUE,

    FOREIGN KEY (person_id)
    REFERENCES persons(person_id)
);
```

### Explanation

- `person_id` sa persons = Primary Key.
- `person_id` sa passports = Foreign Key.
- `UNIQUE` prevents one person from having multiple passport records in this table.

### Insert Example

```sql
INSERT INTO persons
VALUES (1, 'Ana Cruz');

INSERT INTO passports
VALUES (101, 'P123456', 1);
```

Meaning:

Si Ana Cruz ay may passport record na P123456.

**Remember:** One-to-One = One record is associated with one record only on the other side.

---

# 04. One-to-Many Relationships

Ang **One-to-Many (1:N)** relationship ay nangangahulugang isang record sa isang table ay puwedeng connected sa maraming records sa another table.

Ito ang isa sa pinaka-common na relationships sa database.

### Real-Life Example

Isang department ay puwedeng magkaroon ng maraming employees.

Pero ang isang employee ay kabilang sa isang department.

```text
+------------------+
|   DEPARTMENTS    |
+------------------+
| PK department_id |
|    department   |
+------------------+
         |
         | 1
         |
         | Many
+------------------+
|    EMPLOYEES     |
+------------------+
| PK employee_id   |
|    employee_name |
| FK department_id |
+------------------+
```

### SQL Example

Departments Table:

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);
```

Employees Table:

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department_id INT,

    FOREIGN KEY (department_id)
    REFERENCES departments(department_id)
);
```

### Insert Example

```sql
INSERT INTO departments
VALUES
(1, 'IT'),
(2, 'HR');
```

```sql
INSERT INTO employees
VALUES
(101, 'Ana', 1),
(102, 'Mark', 1),
(103, 'Lea', 2);
```

Result:

| employee_id | employee_name | department_id |
|---:|---|---:|
| 101 | Ana | 1 |
| 102 | Mark | 1 |
| 103 | Lea | 2 |

Meaning:

- IT department has Ana and Mark.
- HR department has Lea.

### Important

Sa One-to-Many relationship, ang Foreign Key ay normally nasa Many side.

**Remember:** One Department = Many Employees.

---

# 05. Many-to-Many Relationships

Ang **Many-to-Many (M:N)** relationship ay nangangahulugang maraming records sa Table A ay puwedeng connected sa maraming records sa Table B.

### Real-Life Example

Students and Subjects.

- Isang student can enroll in many subjects.
- Isang subject can have many students.

```text
+-------------+       +------------------+       +-------------+
|  STUDENTS   |       |   ENROLLMENTS    |       |  SUBJECTS   |
+-------------+       +------------------+       +-------------+
| PK student_id| 1---N | PK enrollment_id | N---1 | PK subject_id|
| full_name   |       | FK student_id    |       | subject_name|
+-------------+       | FK subject_id    |       +-------------+
                      +------------------+
```

### Why Need a Junction Table?

Hindi ideal na directly ilagay ang multiple student IDs sa isang subject row.

Instead, gagamit tayo ng **Junction Table** o **Bridge Table**.

### SQL Example

Students Table:

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    full_name VARCHAR(100)
);
```

Subjects Table:

```sql
CREATE TABLE subjects (
    subject_id INT PRIMARY KEY,
    subject_name VARCHAR(100)
);
```

Enrollments Table:

```sql
CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    subject_id INT,

    FOREIGN KEY (student_id)
    REFERENCES students(student_id),

    FOREIGN KEY (subject_id)
    REFERENCES subjects(subject_id),

    UNIQUE (student_id, subject_id)
);
```

### Insert Example

```sql
INSERT INTO students
VALUES
(1, 'Ana'),
(2, 'Mark');
```

```sql
INSERT INTO subjects
VALUES
(101, 'Programming'),
(102, 'Database');
```

```sql
INSERT INTO enrollments
VALUES
(1, 1, 101),
(2, 1, 102),
(3, 2, 101);
```

Result:

| enrollment_id | student_id | subject_id |
|---:|---:|---:|
| 1 | 1 | 101 |
| 2 | 1 | 102 |
| 3 | 2 | 101 |

Meaning:

- Ana takes Programming and Database.
- Mark takes Programming.

### Remember

Many-to-Many = Two tables connected through a Junction Table.

---

# 06. Database Normalization

Ang **Database Normalization** ay proseso ng pag-organize ng database tables para mabawasan ang unnecessary duplicate data at maiwasan ang data anomalies.

Main goal nito ang magkaroon ng organized at consistent na database.

### Why Normalize a Database?

Imagine mayroon kang table na ganito:

| student_id | student_name | course_name | instructor |
|---:|---|---|---|
| 1 | Ana | BSCS | Mr. John |
| 2 | Mark | BSCS | Mr. John |
| 3 | Lea | BSIT | Ms. Maria |

Problems:

- Paulit-ulit ang course name.
- Paulit-ulit ang instructor.
- Kapag nagbago ang instructor, maraming rows ang kailangang i-update.

### Three Common Problems

**1. Update Anomaly**

Kailangan mong i-update ang maraming records para sa iisang information.

**2. Insertion Anomaly**

Hindi ka makapag-add ng information nang hindi nag-a-add ng unrelated information.

**3. Deletion Anomaly**

Kapag nag-delete ka ng isang record, maaaring mawala rin ang ibang important information.

### Common Normal Forms

| Normal Form | Main Rule |
|---|---|
| 1NF | Atomic values, no repeating groups |
| 2NF | 1NF + no partial dependency |
| 3NF | 2NF + no transitive dependency |

**Remember:** Normalization = Organizing data to reduce redundancy and prevent anomalies.

---

# 07. First Normal Form (1NF)

Ang **First Normal Form (1NF)** ay nangangailangan na ang bawat column ay magkaroon ng atomic values.

Ang ibig sabihin ng atomic ay isang value lang sa bawat cell.

Dapat wala ring repeating groups o multiple values sa isang cell.

### Example: Not in 1NF

| student_id | student_name | subjects |
|---:|---|---|
| 1 | Ana | Programming, Database |
| 2 | Mark | Networking, Math |

Problem:

Maraming values ang nasa isang cell ng `subjects` column.

### Convert to 1NF

| student_id | student_name | subject |
|---:|---|---|
| 1 | Ana | Programming |
| 1 | Ana | Database |
| 2 | Mark | Networking |
| 2 | Mark | Math |

Ngayon, isang subject na lang ang bawat cell.

### Rules of 1NF

1. Each cell contains one value.
2. No repeating groups.
3. Each row should be identifiable.
4. Each column should contain values of a consistent type.

**Remember:** 1NF = One value per cell.

---

# 08. Second Normal Form (2NF)

Ang **Second Normal Form (2NF)** ay nangangailangan na:

1. Nasa 1NF na ang table.
2. Walang Partial Dependency.

### What is Partial Dependency?

Nangyayari ito kapag ang isang non-key column ay dependent lamang sa part ng composite primary key, instead na sa buong key.

### Example: Not in 2NF

Imagine mayroon tayong enrollment table na gumagamit ng composite primary key:

`student_id + subject_id`

| student_id | subject_id | student_name | subject_name | grade |
|---:|---:|---|---|---:|
| 1 | 101 | Ana | Programming | 95 |
| 1 | 102 | Ana | Database | 90 |
| 2 | 101 | Mark | Programming | 85 |

Problems:

- `student_name` depends only on `student_id`.
- `subject_name` depends only on `subject_id`.
- `grade` depends on both `student_id` and `subject_id`.

Hindi fully dependent ang lahat ng non-key columns sa buong composite key.

### Convert to 2NF

Students Table:

| student_id | student_name |
|---:|---|
| 1 | Ana |
| 2 | Mark |

Subjects Table:

| subject_id | subject_name |
|---:|---|
| 101 | Programming |
| 102 | Database |

Enrollments Table:

| student_id | subject_id | grade |
|---:|---:|---:|
| 1 | 101 | 95 |
| 1 | 102 | 90 |
| 2 | 101 | 85 |

Ngayon, mas maayos na ang dependencies.

### Rules of 2NF

1. Must already satisfy 1NF.
2. No partial dependency.
3. Every non-key attribute must depend on the whole candidate key.

**Important:** Kung single-column ang primary key, walang partial dependency on part of that key. Pero kailangan pa ring i-check ang other candidate keys at dependencies.

**Remember:** 2NF = No Partial Dependency.

---

# 09. Third Normal Form (3NF)

Ang **Third Normal Form (3NF)** ay nangangailangan na:

1. Nasa 2NF na ang table.
2. Walang Transitive Dependency ng non-key attributes sa key.

### What is Transitive Dependency?

Nangyayari ito kapag ang isang non-key column ay dependent sa another non-key column instead na directly sa primary key.

### Example: Not in 3NF

| student_id | student_name | course_id | course_name |
|---:|---|---:|---|
| 1 | Ana | 101 | BSCS |
| 2 | Mark | 102 | BSIT |
| 3 | Lea | 101 | BSCS |

Dependencies:

- `student_id` determines `student_name`.
- `student_id` determines `course_id`.
- `course_id` determines `course_name`.

Problem:

Ang `course_name` ay dependent sa `course_id`, hindi directly sa `student_id`.

### Convert to 3NF

Students Table:

| student_id | student_name | course_id |
|---:|---|---:|
| 1 | Ana | 101 |
| 2 | Mark | 102 |
| 3 | Lea | 101 |

Courses Table:

| course_id | course_name |
|---:|---|
| 101 | BSCS |
| 102 | BSIT |

Ngayon, nasa separate table na ang course information.

### Rules of 3NF

1. Must already satisfy 2NF.
2. No transitive dependency of non-key attributes on candidate keys.
3. Non-key attributes should depend on the key, the whole key, and nothing but the key.

**Remember:** 3NF = No Transitive Dependency.

---

# 10. Denormalization

Ang **Denormalization** ay proseso ng intentionally adding redundant data o combining tables para mapabilis ang certain read queries.

Opposite ito ng normalization in terms of its general goal.

Pero hindi ibig sabihin na masama ang denormalization. May mga situations na useful ito.

### Example: Normalized Tables

Orders Table:

| order_id | customer_id | total_amount |
|---:|---:|---:|
| 101 | 1 | 5000 |
| 102 | 2 | 3000 |

Customers Table:

| customer_id | customer_name |
|---:|---|
| 1 | Ana |
| 2 | Mark |

Kapag gusto mong makita ang order kasama ang customer name, kailangan mong mag-JOIN.

```sql
SELECT
    orders.order_id,
    customers.customer_name,
    orders.total_amount
FROM orders
JOIN customers
ON orders.customer_id = customers.customer_id;
```

### Denormalized Example

Puwede mong i-store ang customer name directly sa Orders table:

| order_id | customer_id | customer_name | total_amount |
|---:|---:|---|---:|
| 101 | 1 | Ana | 5000 |
| 102 | 2 | Mark | 3000 |

Mas simple na ang certain read queries dahil hindi na kailangan ng JOIN para makuha ang customer name.

### Advantages of Denormalization

- Can improve read performance in certain workloads.
- Can reduce expensive JOIN operations.
- Useful for reporting and analytics.
- Can simplify frequently used queries.

### Disadvantages of Denormalization

- Introduces duplicate data.
- Requires additional maintenance.
- Can cause inconsistent information.
- Updates may need to happen in multiple places.
- Uses additional storage.

### Normalization vs Denormalization

| Normalization | Denormalization |
|---|---|
| Reduces duplicate data | Intentionally introduces redundancy |
| Separates related information | May combine related information |
| Improves data consistency | Can improve read performance |
| Often requires JOINs | Can reduce JOIN requirements |
| Good for transactional systems | Useful in read-heavy workloads |

### When to Use Denormalization?

Consider it when:

1. Your application has slow read queries.
2. JOIN operations are expensive for a specific workload.
3. You have frequent reporting requirements.
4. You can maintain consistency of duplicated data.

**Important:** Huwag agad mag-denormalize. Start with a properly normalized database, measure performance, and denormalize only when there's a real reason.

**Remember:** Denormalization = Intentionally adding redundancy to improve certain database operations.

---

# Quick SQL and Database Design Cheat Sheet

| Topic | Meaning |
|---|---|
| Database Design | Planning database structure |
| Entity | Object or thing stored in a database |
| Attribute | Property of an entity |
| Relationship | Connection between entities |
| ERD | Visual database blueprint |
| One-to-One | One record to one record |
| One-to-Many | One record to many records |
| Many-to-Many | Many records to many records |
| Junction Table | Connects Many-to-Many relationships |
| Normalization | Organizing data to reduce redundancy |
| 1NF | One value per cell |
| 2NF | No partial dependency |
| 3NF | No transitive dependency |
| Denormalization | Intentional redundancy for performance |

---

# Important Reminders

1. Plan your database before creating tables.
2. Use ERD to visualize relationships.
3. Every entity normally becomes a table.
4. Attributes normally become columns.
5. Use Primary Keys to identify records.
6. Use Foreign Keys to connect related tables.
7. One-to-One uses a unique relationship.
8. One-to-Many places the Foreign Key on the Many side.
9. Many-to-Many requires a junction table in a relational database.
10. Normalization helps reduce redundancy and anomalies.
11. 1NF requires atomic values.
12. 2NF eliminates partial dependencies.
13. 3NF eliminates transitive dependencies.
14. Denormalization introduces intentional redundancy.
15. Choose database structure based on application requirements.

---

# Phase 7 Completed!
