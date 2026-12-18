# Phase 11 — MySQL Database Integration

**Goal:** Ikonekta ang Node.js backend sa MySQL database para makapag-store, retrieve, update, at delete ng permanent data.

---

# Lesson 01 — Database Connection Concepts

## 1. Ano ang Database?

Ang **Database** ay organized collection ng data na puwedeng i-store, i-retrieve, i-update, at i-delete.

Halimbawa, sa Student Management System, puwede kang magkaroon ng database na naglalaman ng:

- Student information
- Course information
- Subject information
- Enrollment records

Sa halip na ilagay ang data sa JavaScript array, ise-save natin ito sa MySQL.

## 2. Ano ang MySQL?

Ang **MySQL** ay isang Relational Database Management System (RDBMS).

Gumagamit ito ng SQL (Structured Query Language) para mag-manage ng data.

Example table:

**students**

| id | name | course |
|---:|---|---|
| 1 | Juan | BSIT |
| 2 | Maria | BSCS |
| 3 | Pedro | BSIT |

Ang bawat row ay isang record, at ang bawat column ay isang field.

## 3. Paano nagko-connect ang Node.js sa MySQL?

Hindi direktang nakikipag-usap ang Express route sa MySQL server.

Gagamit tayo ng MySQL driver package para magkaroon ng communication ang Node.js at MySQL.

Ang driver na gagamitin natin ay `mysql2`.

```text
Express Route
     |
     v
Database Connection
     |
     v
MySQL Driver (mysql2)
     |
     v
MySQL Server
     |
     v
Database
```

## 4. Database vs Table

| Term | Meaning |
|---|---|
| Database | Collection ng related tables |
| Table | Organized collection ng records |
| Row | Isang record |
| Column | Isang field |
| Primary Key | Unique identifier ng record |
| Foreign Key | Column na nagre-reference sa key ng ibang table |

**Tandaan:** Ang database ang storage ng data natin. Ang MySQL ang software na namamahala sa database.

---

# Lesson 02 — Installing MySQL Driver

## 1. Ano ang MySQL Driver?

Ang MySQL Driver ay package na nagbibigay sa Node.js ng kakayahang makipag-communicate sa MySQL database.

Gagamitin natin ang `mysql2`.

## 2. Create Your Project

Gumawa ng folder:

```bash
mkdir student-api
cd student-api
```

Initialize NPM:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

Install MySQL2:

```bash
npm install mysql2
```

Install dotenv:

```bash
npm install dotenv
```

Ang `dotenv` ay ginagamit para basahin ang environment variables mula sa `.env` file.

## 3. Check package.json

Dapat makita mo ang dependencies na katulad nito:

```json
{
    "dependencies": {
        "dotenv": "^17.0.0",
        "express": "^5.0.0",
        "mysql2": "^3.0.0"
    }
}
```

Ang version numbers sa example ay illustrative lamang. Ang actual versions ay depende sa oras ng installation.

## 4. Ano ang dotenv?

Ayaw nating direktang ilagay sa JavaScript files ang database credentials.

Example ng credentials na hindi dapat i-hardcode:

```javascript
const password = "mySecretPassword";
```

Sa halip, ilalagay natin ang credentials sa `.env` file:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_db
DB_PORT=3306
```

Palitan ang `your_mysql_password` ayon sa MySQL setup mo.

**Important:** Huwag i-upload ang `.env` file sa GitHub. Idagdag ito sa `.gitignore`.

Example `.gitignore`:

```gitignore
node_modules/
.env
```

---

# Lesson 03 — Connecting Node.js to MySQL

## 1. Create a MySQL Database

Buksan ang MySQL Workbench o MySQL command line.

Gumawa ng database:

```sql
CREATE DATABASE student_db;
```

Piliin ang database:

```sql
USE student_db;
```

Gumawa ng students table:

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    course VARCHAR(100) NOT NULL
);
```

Explanation:

| SQL | Purpose |
|---|---|
| `INT` | Integer data type |
| `AUTO_INCREMENT` | Automatic na pag-increment ng ID |
| `PRIMARY KEY` | Unique identifier |
| `VARCHAR(100)` | Text na may maximum na 100 characters |
| `NOT NULL` | Required ang value |

## 2. Create the Connection File

Folder structure:

```text
student-api/
│
├── config/
│   └── db.js
│
├── .env
├── .gitignore
├── server.js
└── package.json
```

### config/db.js

```javascript
const mysql = require("mysql2/promise");
require("dotenv").config();

const connection = mysql.createConnection({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    port: Number(process.env.DB_PORT) || 3306
});

module.exports = connection;
```

## 3. Test the Connection

### server.js

```javascript
const express = require("express");

const app = express();

const db = require("./config/db");

app.use(express.json());

async function startServer() {
    try {
        await db;

        console.log("MySQL Connected Successfully!");

        app.listen(3000, () => {
            console.log("Server running on port 3000");
        });

    } catch (error) {
        console.error("Database connection failed:", error.message);

        process.exit(1);
    }
}

startServer();
```

Run:

```bash
node server.js
```

Expected output:

```text
MySQL Connected Successfully!
Server running on port 3000
```

**Explanation:** Ang `mysql2/promise` ay nagbibigay ng Promise-based API, kaya puwede nating gamitin ang `async/await`.

Note: Ang `createConnection()` ay gumagawa ng isang database connection. Sa susunod na lessons, gagamit tayo ng connection pool na mas angkop sa maraming requests.

---

# Lesson 04 — Creating Database Connections

## 1. Ano ang Database Connection?

Ang Database Connection ay communication link sa pagitan ng Node.js application at MySQL server.

Kapag nag-send ang application mo ng SQL query, ginagamit nito ang connection para ipadala ang query sa database.

## 2. Using createConnection()

Example:

```javascript
const mysql = require("mysql2/promise");

async function connectDB() {
    const connection = await mysql.createConnection({
        host: "localhost",
        user: "root",
        password: "your_mysql_password",
        database: "student_db"
    });

    console.log("Connected!");

    return connection;
}
```

Ang `createConnection()` ay gumagawa ng isang connection.

Kapag tapos ka na, dapat itong isara:

```javascript
await connection.end();
```

## 3. Bakit kailangan ng Connection Management?

Imagine na maraming users ang gumagamit ng application mo.

Kung bawat request ay gumagawa ng bagong connection at hindi ito isinasara, puwedeng maubos ang available database connections.

Kaya kailangan nating alagaan ang lifecycle ng connections.

**Tandaan:** Para sa ordinaryong Express application na maraming requests, mas practical ang connection pooling.

---

# Lesson 05 — Connection Pooling

## 1. Ano ang Connection Pooling?

Ang **Connection Pooling** ay technique kung saan may collection ng reusable database connections.

Imbes na gumawa ng bagong connection sa bawat request, kukuha ang application ng available connection mula sa pool.

Kapag tapos na ang query, ibabalik ang connection para magamit ulit.

## 2. Connection vs Connection Pool

| createConnection | createPool |
|---|---|
| Isang connection | Maraming reusable connections |
| Manual connection lifecycle | Automatic connection management |
| Useful sa simple tasks | Useful sa web applications |
| Limited concurrency | Mas angkop sa concurrent requests |

## 3. Create a Connection Pool

Palitan ang laman ng `config/db.js`:

```javascript
const mysql = require("mysql2/promise");
require("dotenv").config();

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    port: Number(process.env.DB_PORT) || 3306,

    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

## 4. Explanation

| Property | Meaning |
|---|---|
| `host` | MySQL server address |
| `user` | MySQL username |
| `password` | MySQL password |
| `database` | Database name |
| `port` | MySQL port |
| `waitForConnections` | Maghihintay kapag walang available connection |
| `connectionLimit` | Maximum number of connections |
| `queueLimit` | Maximum number of queued requests; `0` means unlimited |

## 5. Test the Pool

```javascript
const db = require("./config/db");

async function testConnection() {
    try {
        const connection = await db.getConnection();

        console.log("MySQL Pool Connected!");

        connection.release();

    } catch (error) {
        console.error(error.message);
    }
}

testConnection();
```

Bakit may `release()`?

Dahil ibinabalik natin ang connection sa pool pagkatapos gamitin.

**Important:** Kapag gumagamit ka ng `db.query()` o `db.execute()` direkta sa pool, automatic na hinahawakan ng pool ang pagkuha at pagbabalik ng connection.

---

# Lesson 06 — Executing SQL Queries

## 1. Ano ang SQL Query?

Ang SQL Query ay instruction na ipinapadala sa database para gumawa ng operation.

Examples:

```sql
SELECT * FROM students;
```

```sql
INSERT INTO students (name, course)
VALUES ('Juan', 'BSIT');
```

```sql
UPDATE students
SET course = 'BSCS'
WHERE id = 1;
```

```sql
DELETE FROM students
WHERE id = 1;
```

## 2. Executing Queries in Node.js

Gamit ang `mysql2/promise`:

```javascript
const db = require("./config/db");

async function getStudents() {
    try {
        const [rows] = await db.execute(
            "SELECT * FROM students"
        );

        console.log(rows);

    } catch (error) {
        console.error(error.message);
    }
}

getStudents();
```

Bakit may `[rows]`?

Dahil ang `execute()` ay nagre-return ng array na may query result at metadata.

Sa SELECT query, ang `rows` ang naglalaman ng records.

Example result:

```javascript
[
    { id: 1, name: "Juan", course: "BSIT" },
    { id: 2, name: "Maria", course: "BSCS" }
]
```

## 3. execute() vs query()

Pareho silang puwedeng gamitin para magpatakbo ng SQL statements.

Pero para sa parameterized queries, magandang default ang `execute()` dahil gumagamit ito ng prepared statements.

Example:

```javascript
const [rows] = await db.execute(
    "SELECT * FROM students WHERE id = ?",
    [1]
);
```

Ang `?` ay placeholder para sa value na ipinapasa sa second argument.

---

# Lesson 07 — SELECT Operations

## 1. Ano ang SELECT?

Ang `SELECT` ay SQL command para kumuha ng data mula sa database.

Example:

```sql
SELECT * FROM students;
```

Ang `*` ay nangangahulugang kunin ang lahat ng columns.

## 2. Select Specific Columns

```sql
SELECT name, course
FROM students;
```

Mas magandang kunin lang ang columns na kailangan ng application.

## 3. SELECT with WHERE

```sql
SELECT *
FROM students
WHERE id = 1;
```

Ang `WHERE` ay ginagamit para mag-filter ng records.

## 4. SELECT in Node.js

```javascript
const db = require("./config/db");

async function getStudents() {
    try {
        const [rows] = await db.execute(
            "SELECT id, name, course FROM students"
        );

        console.log(rows);

    } catch (error) {
        console.error(error.message);
    }
}

getStudents();
```

## 5. SELECT with Parameters

```javascript
async function getStudentById(id) {
    try {
        const [rows] = await db.execute(
            "SELECT * FROM students WHERE id = ?",
            [id]
        );

        console.log(rows);

    } catch (error) {
        console.error(error.message);
    }
}

getStudentById(1);
```

**Tandaan:** Gumamit ng parameterized queries para ligtas na maipasa ang user-supplied values.

---

# Lesson 08 — INSERT Operations

## 1. Ano ang INSERT?

Ang `INSERT` ay SQL command para magdagdag ng bagong record sa table.

Example:

```sql
INSERT INTO students (name, course)
VALUES ('Pedro', 'BSIT');
```

Hindi natin kailangang ibigay ang `id` dahil automatic itong ginagawa ng `AUTO_INCREMENT`.

## 2. INSERT in Node.js

```javascript
async function createStudent(name, course) {
    try {
        const [result] = await db.execute(
            "INSERT INTO students (name, course) VALUES (?, ?)",
            [name, course]
        );

        console.log("Student created!");
        console.log("New ID:", result.insertId);

    } catch (error) {
        console.error(error.message);
    }
}

createStudent("Pedro", "BSIT");
```

## 3. Ano ang insertId?

Ang `insertId` ay ID ng bagong record na na-insert.

Example:

```javascript
{
    insertId: 3,
    affectedRows: 1
}
```

**Tandaan:** Ang `INSERT` ay karaniwang ginagamit sa CREATE operation ng CRUD.

---

# Lesson 09 — UPDATE Operations

## 1. Ano ang UPDATE?

Ang `UPDATE` ay SQL command para baguhin ang existing records.

Example:

```sql
UPDATE students
SET course = 'BSCS'
WHERE id = 1;
```

Ibig sabihin, babaguhin ang course ng student na may ID na 1.

## 2. UPDATE in Node.js

```javascript
async function updateStudent(id, name, course) {
    try {
        const [result] = await db.execute(
            "UPDATE students SET name = ?, course = ? WHERE id = ?",
            [name, course, id]
        );

        console.log("Affected rows:", result.affectedRows);

    } catch (error) {
        console.error(error.message);
    }
}

updateStudent(1, "Juan Dela Cruz", "BSCS");
```

## 3. Bakit importante ang WHERE?

Delikado ang ganitong query:

```sql
UPDATE students
SET course = 'BSCS';
```

Dahil lahat ng records ay maa-update.

Kaya mahalagang gumamit ng `WHERE` kapag isang specific record lang ang gusto mong baguhin.

**Tandaan:** Ang `affectedRows` ay bilang ng rows na naapektuhan ng query. Hindi ito laging katumbas ng bilang ng records na talagang nagbago ang values.

---

# Lesson 10 — DELETE Operations

## 1. Ano ang DELETE?

Ang `DELETE` ay SQL command para magtanggal ng records.

Example:

```sql
DELETE FROM students
WHERE id = 1;
```

## 2. DELETE in Node.js

```javascript
async function deleteStudent(id) {
    try {
        const [result] = await db.execute(
            "DELETE FROM students WHERE id = ?",
            [id]
        );

        console.log("Deleted rows:", result.affectedRows);

    } catch (error) {
        console.error(error.message);
    }
}

deleteStudent(1);
```

## 3. Important Warning

Huwag basta mag-execute ng:

```sql
DELETE FROM students;
```

Dahil tatanggalin nito ang lahat ng records sa table.

**Tandaan:** Laging siguraduhin ang target records bago mag-execute ng UPDATE o DELETE queries.

---

# Lesson 11 — Prepared Statements

## 1. Ano ang Prepared Statement?

Ang **Prepared Statement** ay SQL statement na gumagamit ng placeholders para sa values na ibibigay sa query.

Example:

```javascript
const [rows] = await db.execute(
    "SELECT * FROM students WHERE id = ?",
    [1]
);
```

Ang `?` ang placeholder.

Ang `[1]` ang value na ipapalit sa placeholder.

## 2. Bakit gumagamit ng Prepared Statements?

Dahil nakakatulong ito sa:

- Paghiwalay ng SQL structure at user input.
- Pag-iwas sa SQL injection sa values.
- Mas ligtas na pag-execute ng queries.

## 3. Example Without Prepared Statements

Huwag gawin ito:

```javascript
const sql = `SELECT * FROM students WHERE name = '${name}'`;
```

Bakit?

Dahil direktang isinasama ang user input sa SQL statement.

## 4. Correct Way

```javascript
const [rows] = await db.execute(
    "SELECT * FROM students WHERE name = ?",
    [name]
);
```

Ang driver ang bahala sa pag-handle ng parameter value.

## 5. Multiple Parameters

```javascript
const [rows] = await db.execute(
    "SELECT * FROM students WHERE course = ? AND name = ?",
    ["BSIT", "Juan"]
);
```

Important:

Ang placeholders ay para sa values, hindi para sa table names, column names, o SQL keywords.

Kung kailangan ng dynamic sorting field, gumamit ng allowlist:

```javascript
const allowedFields = ["name", "course"];

const sort = req.query.sort;

if (!allowedFields.includes(sort)) {
    return res.status(400).json({
        message: "Invalid sort field"
    });
}

const [rows] = await db.query(
    `SELECT * FROM students ORDER BY ${sort}`
);
```

Safe ang interpolation dito dahil pinili lamang ang value mula sa allowlist. Huwag direktang mag-interpolate ng untrusted input.

---

# Lesson 12 — SQL Injection Prevention

## 1. Ano ang SQL Injection?

Ang SQL Injection ay security vulnerability kung saan nagagamit ang untrusted user input para mabago ang intended SQL query.

Halimbawa, may login form ang application mo.

Kapag hindi ligtas ang SQL query construction, maaaring magkaroon ng pagkakataong maapektuhan ang intended database operation.

## 2. Unsafe Query

```javascript
const sql = `SELECT * FROM users WHERE username = '${username}'`;

const [rows] = await db.query(sql);
```

Bakit unsafe?

Dahil direktang isinama ang user input sa SQL statement.

## 3. Safe Query

```javascript
const [rows] = await db.execute(
    "SELECT * FROM users WHERE username = ?",
    [username]
);
```

Dito, hiwalay ang SQL structure sa user input.

## 4. Important Security Practices

1. Gumamit ng prepared statements o parameterized queries.
2. Huwag direktang i-concatenate ang user input sa SQL.
3. I-validate ang request body at query parameters.
4. Gumamit ng database account na may minimum required permissions.
5. Huwag ilagay ang database credentials sa public repository.
6. Huwag ibalik sa client ang raw database errors o sensitive information.

**Tandaan:** Ang prepared statements ay isa sa pinakamahalagang defenses laban sa SQL injection.

---

# Lesson 13 — Database Transactions

## 1. Ano ang Database Transaction?

Ang Transaction ay group of database operations na itinuturing na isang logical unit.

Halimbawa, may bank transfer system.

May dalawang operations:

1. Bawasan ang balance ng Account A.
2. Dagdagan ang balance ng Account B.

Dapat parehong magtagumpay ang operations. Kung pumalya ang isa, dapat maibalik ang database sa dating consistent state.

## 2. ACID Properties

Ang transactions ay karaniwang ipinapaliwanag gamit ang ACID.

| Property | Meaning |
|---|---|
| Atomicity | Lahat o wala |
| Consistency | Nananatiling valid ang database rules |
| Isolation | Hindi dapat magulo ang concurrent transactions |
| Durability | Kapag committed, permanent ang changes ayon sa database guarantees |

## 3. Common Transaction Commands

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Kapag may error:

```sql
ROLLBACK;
```

Ang `COMMIT` ay nagse-save ng transaction changes.

Ang `ROLLBACK` ay nagkakansela sa uncommitted changes.

## 4. Transaction in Node.js

Gamit ang connection pool:

```javascript
const db = require("./config/db");

async function transferMoney(fromId, toId, amount) {
    const connection = await db.getConnection();

    try {
        await connection.beginTransaction();

        await connection.execute(
            "UPDATE accounts SET balance = balance - ? WHERE id = ?",
            [amount, fromId]
        );

        await connection.execute(
            "UPDATE accounts SET balance = balance + ? WHERE id = ?",
            [amount, toId]
        );

        await connection.commit();

        console.log("Transaction successful!");

    } catch (error) {
        await connection.rollback();

        console.error("Transaction failed:", error.message);

    } finally {
        connection.release();
    }
}
```

## 5. Bakit kailangan ang finally?

Dahil gusto nating maibalik ang connection sa pool kahit magtagumpay o mag-fail ang transaction.

**Important:** Example lamang ito ng transaction flow. Sa actual financial application, kailangan ding mag-validate ng amount, account existence, sufficient balance, at iba pang business rules. Gumamit din ng database constraints at tamang locking strategy.

---

# Lesson 14 — Relational Database Integration

## 1. Ano ang Relational Database?

Ang Relational Database ay database na nag-o-organize ng data sa tables na puwedeng magkaroon ng relationships sa isa't isa.

Example:

May dalawang tables tayo:

**students**

| id | name |
|---:|---|
| 1 | Juan |
| 2 | Maria |

**courses**

| id | course_name |
|---:|---|
| 1 | BSIT |
| 2 | BSCS |

Puwede nating i-connect ang dalawang tables gamit ang foreign key.

## 2. Primary Key

Ang Primary Key ay column na uniquely identifies each record.

Example:

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Ang `id` ang Primary Key.

## 3. Foreign Key

Ang Foreign Key ay column na nagre-reference sa primary key o unique key ng ibang table.

Example:

```sql
CREATE TABLE courses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL
);
```

Gumawa ng students table na may course relationship:

```sql
CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    course_id INT,

    FOREIGN KEY (course_id)
    REFERENCES courses(id)
);
```

Ngayon, ang `course_id` ay nagre-reference sa `courses.id`.

## 4. One-to-Many Relationship

Halimbawa:

- Isang course ay puwedeng magkaroon ng maraming students.
- Bawat student ay may isang course.

```text
Course
  |
  | 1
  |
  |------ Many Students
```

Ito ang One-to-Many relationship.

## 5. JOIN Operations

Paano natin makukuha ang student kasama ang course name?

Gamit ang `JOIN`.

```sql
SELECT
    students.id,
    students.name,
    courses.course_name
FROM students
JOIN courses
ON students.course_id = courses.id;
```

Example result:

| id | name | course_name |
|---:|---|---|
| 1 | Juan | BSIT |
| 2 | Maria | BSCS |

## 6. JOIN in Node.js

```javascript
const [rows] = await db.execute(`
    SELECT
        students.id,
        students.name,
        courses.course_name
    FROM students
    JOIN courses
    ON students.course_id = courses.id
`);

console.log(rows);
```

## 7. Common Types of JOIN

| JOIN | Meaning |
|---|---|
| INNER JOIN | Records na may matching values sa dalawang tables |
| LEFT JOIN | Lahat ng records sa left table at matching records sa right table |
| RIGHT JOIN | Lahat ng records sa right table at matching records sa left table |

Example LEFT JOIN:

```sql
SELECT
    students.name,
    courses.course_name
FROM students
LEFT JOIN courses
ON students.course_id = courses.id;
```

Kahit walang matching course, maaari pa ring lumabas ang student record. Ang course fields nito ay magiging `NULL`.

**Tandaan:** Ang relationships ang tumutulong para hindi natin kailangang ulit-ulitin ang parehong information sa maraming records.

---

# Final Project — Student Management API with MySQL

## Project Goal

Gagawa tayo ng REST API na gumagamit ng actual MySQL database.

Features:

- Get all students
- Get student by ID
- Create student
- Update student
- Delete student
- Database connection pooling
- Prepared statements
- Error handling

## 1. Folder Structure

```text
student-api/
│
├── config/
│   └── db.js
│
├── routes/
│   └── studentRoutes.js
│
├── .env
├── .gitignore
├── server.js
└── package.json
```

## 2. Create Database and Table

Run in MySQL:

```sql
CREATE DATABASE student_db;

USE student_db;

CREATE TABLE students (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    course VARCHAR(100) NOT NULL
);
```

## 3. .env

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_db
DB_PORT=3306
PORT=3000
```

Palitan ang password ayon sa MySQL setup mo.

## 4. .gitignore

```gitignore
node_modules/
.env
```

## 5. config/db.js

```javascript
const mysql = require("mysql2/promise");
require("dotenv").config();

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,
    port: Number(process.env.DB_PORT) || 3306,

    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

module.exports = pool;
```

## 6. routes/studentRoutes.js

```javascript
const express = require("express");

const router = express.Router();

const db = require("../config/db");

// GET ALL STUDENTS
router.get("/", async (req, res, next) => {
    try {
        const [rows] = await db.execute(
            "SELECT id, name, course FROM students"
        );

        res.status(200).json({
            success: true,
            data: rows
        });

    } catch (error) {
        next(error);
    }
});

// GET STUDENT BY ID
router.get("/:id", async (req, res, next) => {
    try {
        const id = Number(req.params.id);

        if (!Number.isInteger(id) || id <= 0) {
            return res.status(400).json({
                success: false,
                message: "Invalid student ID"
            });
        }

        const [rows] = await db.execute(
            "SELECT id, name, course FROM students WHERE id = ?",
            [id]
        );

        if (rows.length === 0) {
            return res.status(404).json({
                success: false,
                message: "Student not found"
            });
        }

        res.status(200).json({
            success: true,
            data: rows[0]
        });

    } catch (error) {
        next(error);
    }
});

// CREATE STUDENT
router.post("/", async (req, res, next) => {
    try {
        const { name, course } = req.body;

        if (
            typeof name !== "string" ||
            !name.trim() ||
            typeof course !== "string" ||
            !course.trim()
        ) {
            return res.status(400).json({
                success: false,
                message: "Valid name and course are required"
            });
        }

        const [result] = await db.execute(
            "INSERT INTO students (name, course) VALUES (?, ?)",
            [name.trim(), course.trim()]
        );

        res.status(201).json({
            success: true,
            message: "Student created successfully",
            data: {
                id: result.insertId,
                name: name.trim(),
                course: course.trim()
            }
        });

    } catch (error) {
        next(error);
    }
});

// UPDATE STUDENT
router.put("/:id", async (req, res, next) => {
    try {
        const id = Number(req.params.id);
        const { name, course } = req.body;

        if (!Number.isInteger(id) || id <= 0) {
            return res.status(400).json({
                success: false,
                message: "Invalid student ID"
            });
        }

        if (
            typeof name !== "string" ||
            !name.trim() ||
            typeof course !== "string" ||
            !course.trim()
        ) {
            return res.status(400).json({
                success: false,
                message: "Valid name and course are required"
            });
        }

        const [result] = await db.execute(
            "UPDATE students SET name = ?, course = ? WHERE id = ?",
            [name.trim(), course.trim(), id]
        );

        if (result.affectedRows === 0) {
            return res.status(404).json({
                success: false,
                message: "Student not found"
            });
        }

        res.status(200).json({
            success: true,
            message: "Student updated successfully"
        });

    } catch (error) {
        next(error);
    }
});

// DELETE STUDENT
router.delete("/:id", async (req, res, next) => {
    try {
        const id = Number(req.params.id);

        if (!Number.isInteger(id) || id <= 0) {
            return res.status(400).json({
                success: false,
                message: "Invalid student ID"
            });
        }

        const [result] = await db.execute(
            "DELETE FROM students WHERE id = ?",
            [id]
        );

        if (result.affectedRows === 0) {
            return res.status(404).json({
                success: false,
                message: "Student not found"
            });
        }

        res.status(200).json({
            success: true,
            message: "Student deleted successfully"
        });

    } catch (error) {
        next(error);
    }
});

module.exports = router;
```

## 7. server.js

```javascript
const express = require("express");
require("dotenv").config();

const db = require("./config/db");
const studentRoutes = require("./routes/studentRoutes");

const app = express();

app.use(express.json());

// ROUTES
app.use("/api/v1/students", studentRoutes);

// 404 HANDLER
app.use((req, res) => {
    res.status(404).json({
        success: false,
        message: "Route not found"
    });
});

// ERROR HANDLER
app.use((err, req, res, next) => {
    console.error(err);

    res.status(500).json({
        success: false,
        message: "Internal Server Error"
    });
});

// START SERVER AFTER DATABASE CHECK
async function startServer() {
    try {
        await db.query("SELECT 1");

        console.log("MySQL Connected Successfully!");

        const PORT = process.env.PORT || 3000;

        app.listen(PORT, () => {
            console.log(`Server running on port ${PORT}`);
        });

    } catch (error) {
        console.error("Database connection failed:", error.message);

        process.exit(1);
    }
}

startServer();
```

## 8. Run the Project

```bash
node server.js
```

Expected output:

```text
MySQL Connected Successfully!
Server running on port 3000
```

## 9. Test Your API

Base URL:

```text
http://localhost:3000/api/v1/students
```

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/students` | Get all students |
| GET | `/api/v1/students/1` | Get student by ID |
| POST | `/api/v1/students` | Create student |
| PUT | `/api/v1/students/1` | Update student |
| DELETE | `/api/v1/students/1` | Delete student |

For POST, send this JSON:

```json
{
    "name": "Juan",
    "course": "BSIT"
}
```

For PUT, send:

```json
{
    "name": "Juan Dela Cruz",
    "course": "BSCS"
}
```

Pagkatapos ng POST request, subukan mong mag-GET para makita kung naka-save talaga ang record sa MySQL.

---

# Phase 11 — Practice Exercises

Subukan mong sagutan ang mga ito nang hindi muna kinokopya ang examples.

## Beginner Level

1. Ano ang Database?
2. Ano ang MySQL?
3. Ano ang MySQL Driver?
4. Ano ang pagkakaiba ng `createConnection()` at `createPool()`?
5. Gumawa ng database na `school_db`.
6. Gumawa ng table na `teachers`.
7. Mag-insert ng tatlong teacher records.

## Intermediate Level

8. Ikonekta ang Node.js sa MySQL.
9. Gumawa ng GET endpoint para sa teachers.
10. Gumawa ng POST endpoint para magdagdag ng teacher.
11. Gumawa ng PUT endpoint para mag-update ng teacher.
12. Gumawa ng DELETE endpoint para mag-delete ng teacher.
13. Gumamit ng prepared statements sa lahat ng database queries.

## Challenge Level

14. Gumawa ng `courses` table.
15. Gumawa ng Foreign Key relationship sa students at courses.
16. Gumamit ng JOIN para kunin ang student at course information.
17. Gumawa ng transaction na may dalawang database operations.
18. I-integrate ang MySQL sa iyong existing REST API.

---

# Phase 11 — What You Should Understand

Pagkatapos ng phase na ito, dapat kaya mo nang ipaliwanag:

- Ano ang Database?
- Ano ang MySQL?
- Paano kumokonekta ang Node.js sa MySQL?
- Ano ang MySQL Driver?
- Ano ang Connection Pooling?
- Paano mag-execute ng SQL queries gamit ang Node.js?
- Paano gumamit ng SELECT, INSERT, UPDATE, at DELETE?
- Ano ang Prepared Statements?
- Paano maiiwasan ang SQL Injection?
- Ano ang Database Transactions?
- Ano ang ACID properties?
- Ano ang Primary Key at Foreign Key?
- Ano ang Relational Database?
- Paano gumamit ng JOIN?
- Paano gumawa ng REST API na connected sa MySQL?

---

# Next Phase — Phase 12: Database Design and SQL Relationships

Sa susunod na phase, mas palalalimin natin ang database knowledge.

Possible topics:

- Database Normalization
- One-to-One Relationship
- One-to-Many Relationship
- Many-to-Many Relationship
- Junction Tables
- ERD (Entity Relationship Diagram)
- SQL JOINs in Depth
- Aggregate Functions
- GROUP BY and HAVING
- Indexes
- Database Constraints
- Database Design Best Practices

