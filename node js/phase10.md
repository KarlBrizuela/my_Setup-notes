# Phase 10 — REST API Development

**Goal:** Makagawa ng structured APIs na puwedeng gamitin ng React, mobile applications, o ibang frontend.

---

# Lesson 01 — What is an API?

## 1. Ano ang API?

Ang **API (Application Programming Interface)** ay paraan para makapag-communicate ang dalawang software applications.

Halimbawa, may ginagawa kang Student Management System.

May dalawang parts ang application mo:

- **Frontend:** React application na nakikita at ginagamit ng user.
- **Backend:** Node.js + Express application na nagpo-process ng requests at kumukuha o nagbabago ng data.

Paano sila nag-uusap?

Sa pamamagitan ng API.

## 2. Example ng API Communication

Imagine na may Student List page ka sa React.

Ganito ang flow:

1. Bubuksan ng user ang Student List page.
2. Magse-send ang React ng GET request sa backend.
3. Tatanggapin ng Express ang request.
4. Kukunin ng backend ang students mula sa database.
5. Ipapadala ng backend ang data bilang JSON.
6. Ipapakita ng React ang students.

Example request:

```http
GET /api/students
```

Example response:

```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "Juan",
            "course": "BSIT"
        },
        {
            "id": 2,
            "name": "Maria",
            "course": "BSCS"
        }
    ]
}
```

## 3. Bakit kailangan ang API?

Dahil puwedeng gamitin ng iba't ibang applications ang iisang backend.

Halimbawa:

- React Web Application
- Android Application
- iOS Application
- Admin Dashboard

Lahat sila ay puwedeng kumonekta sa parehong backend API.

**Tandaan:** Ang API ang communication bridge ng iba't ibang software applications.

---

# Lesson 02 — What is REST API?

## 1. Ano ang REST?

Ang **REST (Representational State Transfer)** ay isang architectural style para sa pag-design ng networked applications.

Kapag sinabing REST API, karaniwang tumutukoy ito sa API na sumusunod sa REST architectural principles.

Ang REST API ay madalas gumagamit ng:

- HTTP protocol
- HTTP methods
- Resource-based URLs
- JSON responses
- HTTP status codes

## 2. Example ng REST API

Imagine na may Student Management API ka.

```text
GET     /api/students
GET     /api/students/1
POST    /api/students
PUT     /api/students/1
PATCH   /api/students/1
DELETE  /api/students/1
```

Mapapansin mo na pare-pareho ang resource name na `/students`.

Ang HTTP method ang nagsasabi kung anong operation ang gagawin.

## 3. REST API vs Ordinary API

Hindi lahat ng API ay REST API.

Ang API ay general concept para sa communication between software applications.

Ang REST naman ay isang partikular na architectural style na puwedeng sundin sa pag-design ng API.

---

# Lesson 03 — REST Architectural Principles

May anim na pangunahing REST architectural constraints.

## 1. Client-Server

Dapat magkahiwalay ang responsibilities ng client at server.

Example:

- React — user interface
- Express — backend logic
- Database — data storage

Hindi kailangang malaman ng React kung paano naka-store ang data sa database.

Kailangan lang nitong makipag-communicate sa API.

## 2. Stateless

Ang bawat request ay dapat may sapat na information para ma-process ito ng server.

Hindi dapat umasa ang server sa temporary request context mula sa naunang request.

Example:

```http
GET /api/profile
Authorization: Bearer YOUR_TOKEN
```

Kung kailangan ng authentication, dapat maipadala ang required authentication information sa request.

**Important:** Ang stateless ay hindi nangangahulugang bawal gumamit ng database, sessions, o persistent storage. Ang ibig sabihin nito ay hindi umaasa ang server sa client session state para maintindihan ang bawat request.

## 3. Cacheable

May responses na puwedeng i-cache para hindi paulit-ulit na kunin ang parehong data.

Example:

```http
Cache-Control: public, max-age=60
```

Ibig sabihin, maaaring i-cache ng eligible caches ang response nang hanggang 60 seconds.

## 4. Uniform Interface

Dapat consistent ang paraan ng communication sa API.

Example:

```text
GET /api/students
GET /api/students/1
POST /api/students
```

Mas madaling maintindihan ang API kapag consistent ang endpoint naming at response structure.

## 5. Layered System

Puwedeng dumaan ang request sa iba't ibang layers bago makarating sa actual application.

Example:

```text
Client
  |
  v
API Gateway
  |
  v
Express Server
  |
  v
Database
```

Hindi kailangang direktang malaman ng client ang buong internal architecture ng backend.

## 6. Code on Demand (Optional)

Puwedeng magpadala ang server ng executable code sa client, halimbawa JavaScript.

Optional ito at hindi requirement para maging RESTful ang isang API.

**Tandaan:** Hindi lahat ng API na gumagamit ng JSON at HTTP ay automatically RESTful. Kailangan ding isaalang-alang ang REST architectural constraints.

---

# Lesson 04 — REST API vs RESTful API

## 1. Ano ang REST API?

Ang REST API ay API na dinisenyo gamit ang REST architectural style.

## 2. Ano ang RESTful API?

Ang RESTful API ay API na sumusunod sa REST principles.

Sa practical development, madalas ginagamit ang terms na REST API at RESTful API nang halos pareho ang ibig sabihin.

Pero technically, may pagkakaiba sa kung gaano kalapit ang implementation sa REST constraints.

## 3. Example

Less REST-oriented naming:

```text
GET /getAllStudents
POST /createStudent
POST /deleteStudent/1
```

Mas REST-oriented naming:

```text
GET    /students
POST   /students
DELETE /students/1
```

Bakit mas maganda ang second example?

Dahil:

- Resource ang pangalan ng endpoint.
- HTTP method ang nagsasabi ng operation.
- Consistent ang naming convention.

---

# Lesson 05 — HTTP Methods in REST

Ang HTTP methods ang nagsasabi kung anong action ang gustong gawin ng client sa isang resource.

| Method | Purpose | Example |
|---|---|---|
| GET | Read data | `/students` |
| POST | Create resource | `/students` |
| PUT | Replace resource | `/students/1` |
| PATCH | Partially update resource | `/students/1` |
| DELETE | Delete resource | `/students/1` |

## 1. GET — Read Data

```javascript
app.get("/api/students", (req, res) => {
    res.json({
        message: "Getting all students"
    });
});
```

## 2. POST — Create Data

```javascript
app.post("/api/students", (req, res) => {
    res.status(201).json({
        message: "Student created"
    });
});
```

## 3. PUT — Replace Data

```javascript
app.put("/api/students/:id", (req, res) => {
    res.json({
        message: "Student replaced",
        id: req.params.id
    });
});
```

Ang PUT ay karaniwang ginagamit para palitan ang buong representation ng resource.

## 4. PATCH — Partially Update Data

```javascript
app.patch("/api/students/:id", (req, res) => {
    res.json({
        message: "Student partially updated",
        id: req.params.id
    });
});
```

Ang PATCH ay ginagamit kapag ilang fields lang ang gustong baguhin.

## 5. DELETE — Delete Data

```javascript
app.delete("/api/students/:id", (req, res) => {
    res.json({
        message: "Student deleted",
        id: req.params.id
    });
});
```

**Important concepts:**

- GET is safe: hindi dapat magbago ng resource state ang intended operation.
- GET, PUT, at DELETE are idempotent kapag properly implemented.
- POST is generally not idempotent.
- PATCH is not guaranteed to be idempotent; depende ito sa implementation.

Ang idempotent ay nangangahulugang pareho ang intended result kahit ulitin ang parehong request.

---

# Lesson 06 — HTTP Status Codes

## 1. Ano ang HTTP Status Code?

Ang HTTP status code ay number na nagsasabi kung ano ang nangyari sa request.

Example:

```javascript
res.status(200).json({
    message: "Success"
});
```

Ang `200` ay nangangahulugang successful ang request.

## 2. Common HTTP Status Codes

### 2xx — Success

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |

### 3xx — Redirection

| Status | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |

### 4xx — Client Error

| Status | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |

### 5xx — Server Error

| Status | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 3. Practical Example

```javascript
app.get("/api/students/:id", (req, res) => {
    const student = null;

    if (!student) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

    res.status(200).json({
        success: true,
        data: student
    });
});
```

Bakit `404`?

Dahil walang student na nakita para sa requested ID.

**Tandaan:** Piliin ang status code ayon sa actual result ng operation. Huwag laging `200` ang gamitin.

---

# Lesson 07 — JSON Responses

## 1. Ano ang JSON?

Ang **JSON (JavaScript Object Notation)** ay lightweight data format na ginagamit para magpalitan ng data ang applications.

Example:

```json
{
    "id": 1,
    "name": "Juan",
    "course": "BSIT"
}
```

## 2. Bakit JSON ang common response format?

Dahil:

- Madaling basahin.
- Madaling i-parse.
- Supported ng maraming programming languages.
- Convenient gamitin sa React, mobile apps, at backend applications.

## 3. Consistent JSON Response Structure

Magandang magkaroon ng consistent response format.

Successful response:

```json
{
    "success": true,
    "message": "Students retrieved successfully",
    "data": [
        {
            "id": 1,
            "name": "Juan",
            "course": "BSIT"
        }
    ]
}
```

Error response:

```json
{
    "success": false,
    "message": "Student not found"
}
```

## 4. Express Example

```javascript
app.get("/api/students", (req, res) => {
    const students = [
        { id: 1, name: "Juan", course: "BSIT" },
        { id: 2, name: "Maria", course: "BSCS" }
    ];

    res.status(200).json({
        success: true,
        message: "Students retrieved successfully",
        data: students
    });
});
```

**Tandaan:** Gamitin ang `res.json()` para mag-send ng JSON response sa Express.

---

# Lesson 08 — API Endpoint Naming

## 1. Ano ang Endpoint?

Ang endpoint ay specific URL na ginagamit para ma-access ang isang resource o functionality ng API.

Example:

```text
GET /api/students
```

Ang `/api/students` ang endpoint path.

## 2. Naming Best Practices

### A. Gumamit ng nouns

Mas recommended:

```text
/students
/products
/orders
```

Iwasan ang:

```text
/getStudents
/createProduct
/deleteOrder
```

Dahil ang HTTP method na ang nagsasabi ng operation.

### B. Gumamit ng plural resource names

Recommended:

```text
/students
/products
/categories
```

Hindi ito absolute requirement, pero common convention ito.

### C. Gumamit ng lowercase

Recommended:

```text
/api/students
/api/products
```

Iwasan ang inconsistent capitalization:

```text
/api/Students
/api/PRODUCTS
```

### D. Gumamit ng nested resources kung may relationship

Example:

```text
GET /api/students/1/subjects
```

Ibig sabihin, kukunin ang subjects na associated sa student na may ID na 1.

Huwag masyadong palalimin ang nesting kung hindi naman kailangan.

### E. Gumamit ng query parameters para sa optional filters

Example:

```text
GET /api/students?course=BSIT
```

**Tandaan:** Ang endpoint ay dapat madaling maintindihan kahit hindi pa nakikita ng developer ang implementation mo.

---

# Lesson 09 — CRUD Operations

## 1. Ano ang CRUD?

Ang CRUD ay abbreviation ng apat na basic data operations:

| CRUD | Meaning | HTTP Method |
|---|---|---|
| Create | Gumawa ng data | POST |
| Read | Kumuha ng data | GET |
| Update | Mag-update ng data | PUT / PATCH |
| Delete | Mag-delete ng data | DELETE |

## 2. Complete CRUD Example

Gagawa tayo ng simple Student API gamit ang temporary array.

### server.js

```javascript
const express = require("express");

const app = express();

app.use(express.json());

let students = [
    { id: 1, name: "Juan", course: "BSIT" },
    { id: 2, name: "Maria", course: "BSCS" }
];

// READ ALL
app.get("/api/students", (req, res) => {
    res.status(200).json({
        success: true,
        data: students
    });
});

// READ ONE
app.get("/api/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find(s => s.id === id);

    if (!student) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

    res.status(200).json({
        success: true,
        data: student
    });
});

// CREATE
app.post("/api/students", (req, res) => {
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

    const newStudent = {
        id: Date.now(),
        name: name.trim(),
        course: course.trim()
    };

    students.push(newStudent);

    res.status(201).json({
        success: true,
        message: "Student created",
        data: newStudent
    });
});

// UPDATE
app.put("/api/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find(s => s.id === id);

    if (!student) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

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

    student.name = name.trim();
    student.course = course.trim();

    res.status(200).json({
        success: true,
        message: "Student updated",
        data: student
    });
});

// DELETE
app.delete("/api/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const studentExists = students.some(s => s.id === id);

    if (!studentExists) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

    students = students.filter(s => s.id !== id);

    res.status(200).json({
        success: true,
        message: "Student deleted"
    });
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## 3. Test Your CRUD API

| Method | Endpoint | Operation |
|---|---|---|
| GET | `/api/students` | Read all |
| GET | `/api/students/1` | Read one |
| POST | `/api/students` | Create |
| PUT | `/api/students/1` | Update |
| DELETE | `/api/students/1` | Delete |

For POST and PUT, send JSON:

```json
{
    "name": "Pedro",
    "course": "BSIT"
}
```

**Important:** Temporary array storage lang ito. Mawawala ang changes kapag nag-restart ang server. Database ang gagamitin natin sa later phases.

---

# Lesson 10 — API Versioning

## 1. Ano ang API Versioning?

Ang API Versioning ay paraan para magkaroon ng iba't ibang versions ang API habang nagbabago ang application.

Bakit kailangan?

Imagine na may React application na gumagamit ng existing API.

Pagkatapos ng ilang buwan, binago mo ang response structure. Posibleng masira ang existing frontend kapag bigla mong binago ang API.

Dito pumapasok ang versioning.

## 2. URL Versioning

Common approach:

```text
/api/v1/students
/api/v2/students
```

Example:

```javascript
app.get("/api/v1/students", (req, res) => {
    res.json({
        version: "v1",
        students: []
    });
});

app.get("/api/v2/students", (req, res) => {
    res.json({
        version: "v2",
        success: true,
        data: []
    });
});
```

## 3. Bakit useful ang Versioning?

- Hindi agad masisira ang existing clients.
- Puwedeng mag-introduce ng bagong response structure.
- Puwedeng mag-maintain ng old API version habang nagmi-migrate ang clients.

**Tandaan:** Hindi kailangang gumawa ng bagong version sa bawat maliit na pagbabago. Karaniwang kailangan ito kapag may breaking changes.

---

# Lesson 11 — Pagination

## 1. Ano ang Pagination?

Ang Pagination ay technique para hatiin ang malaking dataset sa mas maliliit na groups o pages.

Imagine na may 10,000 students sa database.

Hindi magandang ipadala lahat ng 10,000 records sa isang request kung hindi naman kailangan.

Mas efficient kung paisa-isang page ang kukunin.

## 2. Query Parameters for Pagination

Example:

```text
GET /api/students?page=1&limit=10
```

Meaning:

- `page=1` — unang page.
- `limit=10` — 10 records kada page.

## 3. Pagination Formula

```javascript
const offset = (page - 1) * limit;
```

Example:

| Page | Limit | Offset |
|---|---:|---:|
| 1 | 10 | 0 |
| 2 | 10 | 10 |
| 3 | 10 | 20 |
| 4 | 10 | 30 |

## 4. Express Pagination Example

```javascript
app.get("/api/students", (req, res) => {
    const page = Math.max(1, Number(req.query.page) || 1);

    const limit = Math.min(
        100,
        Math.max(1, Number(req.query.limit) || 10)
    );

    const offset = (page - 1) * limit;

    const total = students.length;

    const paginatedStudents = students.slice(
        offset,
        offset + limit
    );

    res.json({
        success: true,
        data: paginatedStudents,
        pagination: {
            currentPage: page,
            limit: limit,
            totalItems: total,
            totalPages: Math.ceil(total / limit)
        }
    });
});
```

Example request:

```text
GET /api/students?page=2&limit=5
```

Example response structure:

```json
{
    "success": true,
    "data": [],
    "pagination": {
        "currentPage": 2,
        "limit": 5,
        "totalItems": 50,
        "totalPages": 10
    }
}
```

**Note:** Array-based example ito. Sa database, mas magandang pagination sa database query mismo gawin para hindi kailangang kunin lahat ng records bago mag-slice.

---

# Lesson 12 — Filtering and Searching

## 1. Ano ang Filtering?

Ang Filtering ay pagpili ng records base sa specific condition.

Example:

```text
GET /api/students?course=BSIT
```

Ibig sabihin, gusto lang natin makita ang students na may course na BSIT.

## 2. Filtering Example

```javascript
app.get("/api/students", (req, res) => {
    const { course } = req.query;

    let result = students;

    if (course) {
        result = result.filter(student =>
            student.course.toLowerCase() === course.toLowerCase()
        );
    }

    res.json({
        success: true,
        data: result
    });
});
```

## 3. Ano naman ang Searching?

Ang Searching ay paghahanap ng records gamit ang keyword.

Example:

```text
GET /api/students?search=juan
```

## 4. Searching Example

```javascript
app.get("/api/students", (req, res) => {
    const { search } = req.query;

    let result = students;

    if (search) {
        result = result.filter(student =>
            student.name.toLowerCase().includes(search.toLowerCase())
        );
    }

    res.json({
        success: true,
        data: result
    });
});
```

## 5. Combined Filtering and Searching

Puwede rin silang pagsamahin:

```javascript
app.get("/api/students", (req, res) => {
    const { course, search } = req.query;

    let result = students;

    if (course) {
        result = result.filter(student =>
            student.course.toLowerCase() === course.toLowerCase()
        );
    }

    if (search) {
        result = result.filter(student =>
            student.name.toLowerCase().includes(search.toLowerCase())
        );
    }

    res.json({
        success: true,
        data: result
    });
});
```

Example:

```text
GET /api/students?course=BSIT&search=juan
```

**Important:** Sa real application, kailangang i-validate ang query parameters at gumamit ng safe database queries.

---

# Lesson 13 — Sorting

## 1. Ano ang Sorting?

Ang Sorting ay pag-aayos ng records ayon sa isang particular field.

Example:

```text
GET /api/students?sort=name
```

Puwede ring descending:

```text
GET /api/students?sort=name&order=desc
```

## 2. Sorting Example

```javascript
app.get("/api/students", (req, res) => {
    const { sort = "name", order = "asc" } = req.query;

    const allowedFields = ["name", "course"];

    if (!allowedFields.includes(sort)) {
        return res.status(400).json({
            success: false,
            message: "Invalid sort field"
        });
    }

    if (!["asc", "desc"].includes(order)) {
        return res.status(400).json({
            success: false,
            message: "Invalid sort order"
        });
    }

    const result = [...students].sort((a, b) => {
        const comparison = a[sort].localeCompare(b[sort]);

        return order === "asc" ? comparison : -comparison;
    });

    res.json({
        success: true,
        data: result
    });
});
```

## 3. Important Detail

Bakit may `[...]` sa:

```javascript
[...students].sort(...)
```

Dahil ang `.sort()` ay nagbabago ng original array.

Sa pamamagitan ng spread operator, gumagawa tayo ng shallow copy bago mag-sort.

**Tandaan:** I-validate ang sorting field. Huwag basta gamitin ang anumang value na galing sa query parameter bilang database field.

---

# Lesson 14 — API Documentation

## 1. Ano ang API Documentation?

Ang API Documentation ay dokumento na nagpapaliwanag kung paano gamitin ang API.

Dapat malaman ng ibang developers:

- Anong endpoints ang available?
- Anong HTTP methods ang gagamitin?
- Anong parameters ang kailangan?
- Anong request body ang ipapadala?
- Anong response ang matatanggap?
- Anong status codes ang posibleng ibalik?

## 2. Example API Documentation

### Endpoint: Get All Students

```text
GET /api/v1/students
```

Description:

Kunin ang lahat ng students.

Success Response — 200:

```json
{
    "success": true,
    "data": [
        {
            "id": 1,
            "name": "Juan",
            "course": "BSIT"
        }
    ]
}
```

### Endpoint: Create Student

```text
POST /api/v1/students
```

Request Body:

```json
{
    "name": "Maria",
    "course": "BSCS"
}
```

Success Response — 201:

```json
{
    "success": true,
    "message": "Student created successfully",
    "data": {
        "id": 3,
        "name": "Maria",
        "course": "BSCS"
    }
}
```

### Endpoint: Get Student by ID

```text
GET /api/v1/students/1
```

Possible responses:

- `200` — Student found.
- `404` — Student not found.

## 3. OpenAPI and Swagger

Dalawang useful tools sa API documentation:

**OpenAPI**

Isang standard specification para ilarawan ang HTTP APIs sa machine-readable format.

**Swagger UI**

Isang tool na nagpapakita ng interactive API documentation mula sa OpenAPI specification.

Sa future projects, puwede kang gumawa ng OpenAPI file at gamitin ito para makabuo ng interactive documentation.

---

# Final Project — Student Management REST API

## Project Goal

Gumawa ng structured REST API na may:

- RESTful endpoint naming
- CRUD operations
- JSON responses
- HTTP status codes
- API versioning
- Pagination
- Filtering
- Searching
- Sorting
- API documentation

## 1. Folder Structure

```text
student-api/
│
├── routes/
│   └── studentRoutes.js
│
├── middleware/
│   ├── logger.js
│   └── errorHandler.js
│
├── server.js
└── package.json
```

## 2. server.js

```javascript
const express = require("express");

const studentRoutes = require("./routes/studentRoutes");

const app = express();

app.use(express.json());

app.use("/api/v1/students", studentRoutes);

app.use((req, res) => {
    res.status(404).json({
        success: false,
        message: "Route not found"
    });
});

app.use((err, req, res, next) => {
    console.error(err.stack);

    res.status(500).json({
        success: false,
        message: "Internal Server Error"
    });
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## 3. routes/studentRoutes.js

```javascript
const express = require("express");

const router = express.Router();

let students = [
    { id: 1, name: "Juan", course: "BSIT" },
    { id: 2, name: "Maria", course: "BSCS" },
    { id: 3, name: "Pedro", course: "BSIT" },
    { id: 4, name: "Ana", course: "BSBA" },
    { id: 5, name: "Mark", course: "BSCS" }
];

// GET ALL: Pagination, filtering, searching, sorting
router.get("/", (req, res) => {
    let result = [...students];

    const { course, search, sort = "name", order = "asc" } = req.query;

    const page = Math.max(1, Number(req.query.page) || 1);

    const limit = Math.min(
        100,
        Math.max(1, Number(req.query.limit) || 10)
    );

    const allowedFields = ["name", "course"];

    if (!allowedFields.includes(sort)) {
        return res.status(400).json({
            success: false,
            message: "Invalid sort field"
        });
    }

    if (!["asc", "desc"].includes(order)) {
        return res.status(400).json({
            success: false,
            message: "Invalid sort order"
        });
    }

    // FILTERING
    if (course) {
        result = result.filter(student =>
            student.course.toLowerCase() === course.toLowerCase()
        );
    }

    // SEARCHING
    if (search) {
        result = result.filter(student =>
            student.name.toLowerCase().includes(search.toLowerCase())
        );
    }

    // SORTING
    result.sort((a, b) => {
        const comparison = a[sort].localeCompare(b[sort]);

        return order === "asc" ? comparison : -comparison;
    });

    // PAGINATION
    const totalItems = result.length;
    const totalPages = Math.ceil(totalItems / limit);
    const offset = (page - 1) * limit;

    const paginatedData = result.slice(
        offset,
        offset + limit
    );

    res.status(200).json({
        success: true,
        data: paginatedData,
        pagination: {
            currentPage: page,
            limit,
            totalItems,
            totalPages
        }
    });
});

// GET ONE
router.get("/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find(s => s.id === id);

    if (!student) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

    res.status(200).json({
        success: true,
        data: student
    });
});

// CREATE
router.post("/", (req, res) => {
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

    const newStudent = {
        id: Date.now(),
        name: name.trim(),
        course: course.trim()
    };

    students.push(newStudent);

    res.status(201).json({
        success: true,
        message: "Student created successfully",
        data: newStudent
    });
});

// UPDATE
router.put("/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find(s => s.id === id);

    if (!student) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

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

    student.name = name.trim();
    student.course = course.trim();

    res.status(200).json({
        success: true,
        message: "Student updated successfully",
        data: student
    });
});

// DELETE
router.delete("/:id", (req, res) => {
    const id = Number(req.params.id);

    const exists = students.some(s => s.id === id);

    if (!exists) {
        return res.status(404).json({
            success: false,
            message: "Student not found"
        });
    }

    students = students.filter(s => s.id !== id);

    res.status(200).json({
        success: true,
        message: "Student deleted successfully"
    });
});

module.exports = router;
```

## 4. Test Your API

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

### Test Pagination

```text
GET /api/v1/students?page=1&limit=2
```

### Test Filtering

```text
GET /api/v1/students?course=BSIT
```

### Test Searching

```text
GET /api/v1/students?search=juan
```

### Test Sorting

```text
GET /api/v1/students?sort=name&order=desc
```

### Combine Everything

```text
GET /api/v1/students?course=BSIT&search=juan&sort=name&order=asc&page=1&limit=5
```

**Note:** In-memory array pa rin ang storage natin. Sa actual application, database queries ang gagamitin para sa pagination, filtering, searching, at sorting. Dapat ding i-validate ang page at limit values nang mas mahigpit bago gamitin sa production.

---

# Phase 10 — Practice Exercises

Subukan mong gawin ang mga sumusunod nang hindi muna kinokopya ang final project.

## Beginner Level

1. Ipaliwanag kung ano ang API.
2. Ipaliwanag ang pagkakaiba ng API at REST API.
3. Gumawa ng GET endpoint para sa products.
4. Gumawa ng POST endpoint para gumawa ng bagong product.
5. Gumamit ng tamang HTTP status codes.

## Intermediate Level

6. Gumawa ng API version na `/api/v1/products`.
7. Gumawa ng pagination gamit ang `page` at `limit`.
8. Gumawa ng filtering gamit ang `category`.
9. Gumawa ng searching gamit ang `search`.
10. Gumawa ng sorting gamit ang `sort` at `order`.

## Challenge

11. Gumawa ng Product Management REST API.
12. I-implement ang complete CRUD operations.
13. Gumamit ng consistent JSON response structure.
14. Gumawa ng API documentation para sa lahat ng endpoints.
15. Siguraduhing maayos ang validation at HTTP status codes.

---

# Phase 10 — What You Should Understand

Pagkatapos ng phase na ito, dapat kaya mo nang ipaliwanag:

- Ano ang API?
- Ano ang REST API?
- Ano ang REST architectural principles?
- Ano ang pagkakaiba ng REST API at RESTful API?
- Paano gamitin ang HTTP methods?
- Ano ang HTTP status codes?
- Bakit JSON ang common API response format?
- Paano mag-design ng RESTful endpoints?
- Ano ang CRUD?
- Bakit kailangan ang API versioning?
- Ano ang Pagination?
- Ano ang Filtering at Searching?
- Ano ang Sorting?
- Ano ang API Documentation?
- Paano gumawa ng structured REST API gamit ang Express?

---

# Next Phase — Phase 11: Database Fundamentals

Sa next phase, lilipat tayo mula sa temporary arrays papunta sa actual database.

Mga topics na puwedeng pag-aralan:

- What is a Database?
- SQL vs NoSQL
- Relational Databases
- Tables, Rows, and Columns
- Primary Keys
- Foreign Keys
- Relationships
- Database Schema
- Introduction to MySQL or PostgreSQL
- Connecting Node.js to a Database

