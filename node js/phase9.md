# Phase 09 — Routing and Middleware

**Goal:** Matutunan kung paano i-organize ang backend application.

---

# Lesson 01 — What is Routing?

## 1. Ano ang Routing?

Ang **Routing** ay proseso kung saan tinutukoy ng Express kung anong code ang dapat patakbuhin depende sa HTTP method at URL na nire-request ng client.

Halimbawa:

| HTTP Method | URL | Purpose |
|---|---|---|
| GET | `/users` | Kunin lahat ng users |
| GET | `/users/1` | Kunin ang isang user |
| POST | `/users` | Gumawa ng user |
| PUT | `/users/1` | Palitan ang user |
| DELETE | `/users/1` | Burahin ang user |

Example:

```javascript
const express = require("express");

const app = express();

app.get("/users", (req, res) => {
    res.send("Getting all users");
});

app.get("/products", (req, res) => {
    res.send("Getting all products");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Kapag binisita mo ang:

`http://localhost:3000/users`

Ang response ay:

```text
Getting all users
```

Kapag binisita mo naman ang:

`http://localhost:3000/products`

Ang response ay:

```text
Getting all products
```

## 2. Paano gumagana ang Routing?

Ganito ang basic flow:

1. May request na manggagaling sa client.
2. Titingnan ng Express ang HTTP method at URL.
3. Hahanapin nito ang matching route.
4. Tatakbo ang callback function ng route.
5. Magpapadala ang server ng response.

**Tandaan:** Ang routing ang nagdidikta kung anong function ang tatakbo para sa isang particular na request.

---

# Lesson 02 — Express Router

## 1. Ano ang Express Router?

Ang `express.Router()` ay ginagamit para gumawa ng separate router na puwedeng maglaman ng sarili nitong routes.

Imbes na ilagay lahat ng routes sa `server.js`, puwede natin silang ihiwalay.

Example:

```javascript
const express = require("express");

const router = express.Router();

router.get("/", (req, res) => {
    res.send("All users");
});

router.get("/:id", (req, res) => {
    res.send("Single user");
});

module.exports = router;
```

Ito ay isang router na may dalawang routes.

## 2. Paano gamitin ang Router sa main application?

Gumawa ng `server.js`:

```javascript
const express = require("express");
const userRoutes = require("./routes/userRoutes");

const app = express();

app.use("/users", userRoutes);

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Ano ang ibig sabihin ng:

```javascript
app.use("/users", userRoutes);
```

Ibig sabihin, lahat ng routes sa `userRoutes` ay magsisimula sa `/users`.

Kaya:

| Router Route | Actual URL |
|---|---|
| `/` | `/users` |
| `/:id` | `/users/:id` |

**Important:** Hindi kailangang ulitin ang `/users` sa bawat route sa router file.

---

# Lesson 03 — Separating Routes into Files

## 1. Bakit kailangang paghiwa-hiwalayin ang Routes?

Imagine na may malaking backend application ka na may:

- Users
- Products
- Orders
- Categories

Kung lahat ng routes ay nasa iisang `server.js`, magiging mahaba at mahirap i-maintain ang code.

Mas magandang ihiwalay sila sa iba't ibang files.

## 2. Recommended Folder Structure

```text
my-backend/
│
├── routes/
│   ├── userRoutes.js
│   ├── productRoutes.js
│   └── orderRoutes.js
│
├── server.js
└── package.json
```

## 3. userRoutes.js

```javascript
const express = require("express");

const router = express.Router();

router.get("/", (req, res) => {
    res.send("All users");
});

router.post("/", (req, res) => {
    res.send("Create user");
});

router.get("/:id", (req, res) => {
    res.send("Get user by ID");
});

module.exports = router;
```

## 4. productRoutes.js

```javascript
const express = require("express");

const router = express.Router();

router.get("/", (req, res) => {
    res.send("All products");
});

router.post("/", (req, res) => {
    res.send("Create product");
});

module.exports = router;
```

## 5. server.js

```javascript
const express = require("express");

const userRoutes = require("./routes/userRoutes");
const productRoutes = require("./routes/productRoutes");

const app = express();

app.use("/users", userRoutes);
app.use("/products", productRoutes);

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## 6. Expected Routes

| Method | Endpoint |
|---|---|
| GET | `/users` |
| POST | `/users` |
| GET | `/users/:id` |
| GET | `/products` |
| POST | `/products` |

**Tandaan:** Ang `module.exports` ay ginagamit para ma-export ang router, habang ang `require()` ay ginagamit para i-import ito sa ibang file.

---

# Lesson 04 — What is Middleware?

## 1. Ano ang Middleware?

Ang **Middleware** ay function na tumatakbo sa pagitan ng pagdating ng request at pagpapadala ng response.

Puwede itong gamitin para:

- Mag-log ng requests.
- Mag-check ng authentication.
- Mag-validate ng request data.
- Mag-process ng request.
- Mag-handle ng errors.

Basic middleware structure:

```javascript
function myMiddleware(req, res, next) {
    console.log("Middleware executed");

    next();
}
```

Ano ang `req`, `res`, at `next`?

| Parameter | Meaning |
|---|---|
| `req` | Request object |
| `res` | Response object |
| `next` | Function para ipasa ang control sa susunod na middleware |

## 2. Ano ang next()?

Ang `next()` ay nagsasabi sa Express na ipagpatuloy ang request processing sa susunod na middleware o route handler.

Example:

```javascript
const express = require("express");

const app = express();

function logger(req, res, next) {
    console.log("Request received");

    next();
}

app.use(logger);

app.get("/", (req, res) => {
    res.send("Hello World");
});

app.listen(3000);
```

Kapag binisita mo ang `/`, makikita sa terminal:

```text
Request received
```

At sa browser:

```text
Hello World
```

**Important:** Kapag hindi ka tumawag ng `next()` at hindi ka rin nag-send ng response, maaaring manatiling nakabinbin ang request.

---

# Lesson 05 — Built-in Middleware

## 1. Ano ang Built-in Middleware?

Ito ay middleware na kasama na mismo sa Express.

Hindi mo na kailangang gumawa ng sarili mong function para sa mga basic na task na kaya nang gawin ng Express.

Tatlong halimbawa:

### A. express.json()

Ginagamit para basahin ang incoming JSON request body.

```javascript
app.use(express.json());
```

Example:

```javascript
app.post("/users", (req, res) => {
    console.log(req.body);

    res.json({
        message: "User received",
        data: req.body
    });
});
```

Kapag nag-send ang client ng JSON:

```json
{
    "name": "Juan",
    "age": 20
}
```

Mababasa mo ito gamit ang:

```javascript
req.body
```

### B. express.urlencoded()

Ginagamit para i-parse ang URL-encoded form data.

```javascript
app.use(express.urlencoded({ extended: true }));
```

Useful ito kapag ang client ay nagpapadala ng form data na encoded bilang URL parameters.

### C. express.static()

Ginagamit para mag-serve ng static files gaya ng images, CSS, at HTML.

Example:

```javascript
app.use(express.static("public"));
```

Folder structure:

```text
my-backend/
│
├── public/
│   ├── index.html
│   └── style.css
│
└── server.js
```

Kapag nasa `public` folder ang `index.html`, maaari itong ma-access sa:

`http://localhost:3000/index.html`

---

# Lesson 06 — Custom Middleware

## 1. Ano ang Custom Middleware?

Ito ay middleware na ikaw mismo ang gagawa depende sa kailangan ng application mo.

Example: Request Logger

```javascript
function logger(req, res, next) {
    console.log("Method:", req.method);
    console.log("URL:", req.url);

    next();
}
```

Gamitin sa application:

```javascript
const express = require("express");

const app = express();

function logger(req, res, next) {
    console.log("Method:", req.method);
    console.log("URL:", req.url);

    next();
}

app.use(logger);

app.get("/", (req, res) => {
    res.send("Home Page");
});

app.get("/about", (req, res) => {
    res.send("About Page");
});

app.listen(3000);
```

Kapag binisita ang `/about`, halimbawa, makikita sa terminal:

```text
Method: GET
URL: /about
```

## 2. Custom Middleware na may condition

Example:

```javascript
function checkAge(req, res, next) {
    const age = 20;

    if (age >= 18) {
        next();
    } else {
        res.status(403).send("Access denied");
    }
}

app.get("/restricted", checkAge, (req, res) => {
    res.send("Welcome!");
});
```

Ang `checkAge` ay tatakbo muna bago ang route handler.

Kung pumasa sa condition, tatawagin ang `next()`.

Kung hindi, magpapadala ito ng response na `403 Forbidden`.

---

# Lesson 07 — Third-party Middleware

## 1. Ano ang Third-party Middleware?

Ito ay middleware na ginawa ng ibang developers at puwedeng i-install gamit ang NPM.

Hindi mo kailangang gumawa ng lahat ng functionality from scratch.

Mga halimbawa:

| Middleware | Purpose |
|---|---|
| morgan | HTTP request logging |
| cors | Cross-Origin Resource Sharing |
| helmet | Security-related HTTP headers |

## 2. Example: Morgan

Install:

```bash
npm install morgan
```

Use:

```javascript
const express = require("express");
const morgan = require("morgan");

const app = express();

app.use(morgan("dev"));

app.get("/", (req, res) => {
    res.send("Hello World");
});

app.listen(3000);
```

Kapag may request, maglalabas ang Morgan ng log sa terminal.

## 3. Example: CORS

Install:

```bash
npm install cors
```

Use:

```javascript
const express = require("express");
const cors = require("cors");

const app = express();

app.use(cors());

app.get("/", (req, res) => {
    res.send("Hello World");
});

app.listen(3000);
```

Ang CORS ay may kinalaman sa kung paano pinapayagan o nililimitahan ng browser ang requests mula sa ibang origins.

**Security reminder:** Sa real projects, huwag basta payagan ang lahat ng origins kung hindi naman kailangan. I-configure ang allowed origins ayon sa application mo.

---

# Lesson 08 — Middleware Execution Order

## 1. Bakit importante ang Middleware Order?

Sa Express, mahalaga ang pagkakasunod-sunod ng middleware.

Karaniwang tumatakbo ang middleware ayon sa pagkakasunod ng pagkaka-register nito.

Example:

```javascript
const express = require("express");

const app = express();

app.use((req, res, next) => {
    console.log("Middleware 1");

    next();
});

app.use((req, res, next) => {
    console.log("Middleware 2");

    next();
});

app.get("/", (req, res) => {
    console.log("Route Handler");

    res.send("Hello World");
});

app.listen(3000);
```

Expected terminal output:

```text
Middleware 1
Middleware 2
Route Handler
```

## 2. Paano kung mali ang order?

Example:

```javascript
app.get("/", (req, res) => {
    res.send("Hello World");
});

app.use((req, res, next) => {
    console.log("This middleware may not run for /");

    next();
});
```

Bakit hindi tatakbo ang middleware para sa `/`?

Dahil nag-send na ng response ang route handler bago pa makarating ang request sa middleware.

**Rule:** Ilagay ang middleware bago ang routes na kailangan nitong i-process.

---

# Lesson 09 — Route-level Middleware

## 1. Ano ang Route-level Middleware?

Ito ay middleware na inilalagay lamang sa specific routes, sa halip na gamitin sa buong application.

Example:

```javascript
const express = require("express");

const app = express();

function checkAuth(req, res, next) {
    const isLoggedIn = true;

    if (isLoggedIn) {
        next();
    } else {
        res.status(401).send("Unauthorized");
    }
}

app.get("/", (req, res) => {
    res.send("Public Page");
});

app.get("/dashboard", checkAuth, (req, res) => {
    res.send("Welcome to Dashboard");
});

app.listen(3000);
```

Dito:

- `/` — walang authentication middleware.
- `/dashboard` — kailangang dumaan sa `checkAuth`.

## 2. Multiple Route-level Middleware

Puwede kang maglagay ng maraming middleware sa isang route.

```javascript
function firstMiddleware(req, res, next) {
    console.log("First middleware");

    next();
}

function secondMiddleware(req, res, next) {
    console.log("Second middleware");

    next();
}

app.get(
    "/profile",
    firstMiddleware,
    secondMiddleware,
    (req, res) => {
        res.send("User Profile");
    }
);
```

Expected output:

```text
First middleware
Second middleware
```

**Important:** Ang `isLoggedIn` sa example ay placeholder lamang. Sa actual application, kailangan ng tunay na authentication system.

---

# Lesson 10 — Error-handling Middleware

## 1. Ano ang Error-handling Middleware?

Ito ay special middleware na ginagamit para i-handle ang errors sa Express application.

Mayroon itong apat na parameters:

```javascript
function errorHandler(err, req, res, next) {
    // Handle error here
}
```

Notice na may apat na parameters:

| Parameter | Purpose |
|---|---|
| `err` | Error object |
| `req` | Request object |
| `res` | Response object |
| `next` | Function para ipasa ang error sa susunod na handler |

## 2. Basic Error-handling Middleware

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res, next) => {
    const error = new Error("Something went wrong");

    next(error);
});

app.use((err, req, res, next) => {
    console.error(err.message);

    res.status(500).json({
        message: "Internal Server Error"
    });
});

app.listen(3000);
```

Kapag binisita ang `/`, ipapasa ng `next(error)` ang error sa error-handling middleware.

Response:

```json
{
    "message": "Internal Server Error"
}
```

## 3. Centralized Error Handling

Bakit magandang gumamit ng centralized error handler?

Dahil hindi mo kailangang ulit-ulitin ang error response logic sa bawat route.

Example:

```javascript
app.get("/users", (req, res, next) => {
    next(new Error("Failed to fetch users"));
});

app.get("/products", (req, res, next) => {
    next(new Error("Failed to fetch products"));
});

// Error handler
app.use((err, req, res, next) => {
    console.error(err.stack);

    res.status(500).json({
        success: false,
        message: err.message
    });
});
```

Parehong error handler ang gagamitin ng dalawang routes.

## 4. 404 Not Found Handler

Kapag walang matching route, puwede kang gumawa ng 404 handler.

```javascript
app.use((req, res) => {
    res.status(404).json({
        message: "Route not found"
    });
});
```

## 5. Important Order

Karaniwang ganito ang arrangement:

```javascript
// 1. Built-in middleware
app.use(express.json());

// 2. Custom middleware
app.use(logger);

// 3. Routes
app.use("/users", userRoutes);
app.use("/products", productRoutes);

// 4. 404 handler
app.use((req, res) => {
    res.status(404).json({
        message: "Route not found"
    });
});

// 5. Error-handling middleware
app.use((err, req, res, next) => {
    console.error(err.stack);

    res.status(500).json({
        message: "Internal Server Error"
    });
});
```

**Tandaan:** Ilagay ang error-handling middleware pagkatapos ng routes at iba pang middleware para mahawakan nito ang errors na ipinasa gamit ang `next(err)`.

---

# Final Project — Organized Express Backend

## Project: Student Management API

### Goal

Gumawa ng backend application na may:

- Organized routes
- Express Router
- Custom middleware
- Built-in middleware
- 404 handler
- Centralized error handler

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

## 2. Install Dependencies

```bash
npm init -y
npm install express
```

## 3. middleware/logger.js

```javascript
function logger(req, res, next) {
    console.log(`${req.method} ${req.url}`);

    next();
}

module.exports = logger;
```

## 4. middleware/errorHandler.js

```javascript
function errorHandler(err, req, res, next) {
    console.error(err.stack);

    res.status(500).json({
        success: false,
        message: "Internal Server Error"
    });
}

module.exports = errorHandler;
```

## 5. routes/studentRoutes.js

```javascript
const express = require("express");

const router = express.Router();

let students = [
    { id: 1, name: "Juan", course: "BSIT" },
    { id: 2, name: "Pedro", course: "BSCS" }
];

// GET all students
router.get("/", (req, res) => {
    res.json(students);
});

// GET student by ID
router.get("/:id", (req, res) => {
    const student = students.find(
        s => s.id === Number(req.params.id)
    );

    if (!student) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    res.json(student);
});

// POST create student
router.post("/", (req, res) => {
    const { name, course } = req.body;

    if (!name || !course) {
        return res.status(400).json({
            message: "Name and course are required"
        });
    }

    const newStudent = {
        id: Date.now(),
        name,
        course
    };

    students.push(newStudent);

    res.status(201).json(newStudent);
});

// DELETE student
router.delete("/:id", (req, res) => {
    const studentId = Number(req.params.id);

    const studentExists = students.some(
        s => s.id === studentId
    );

    if (!studentExists) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    students = students.filter(
        s => s.id !== studentId
    );

    res.json({
        message: "Student deleted successfully"
    });
});

module.exports = router;
```

## 6. server.js

```javascript
const express = require("express");

const studentRoutes = require("./routes/studentRoutes");

const logger = require("./middleware/logger");
const errorHandler = require("./middleware/errorHandler");

const app = express();

// Built-in middleware
app.use(express.json());

// Custom middleware
app.use(logger);

// Routes
app.use("/students", studentRoutes);

// 404 handler
app.use((req, res) => {
    res.status(404).json({
        message: "Route not found"
    });
});

// Error handler
app.use(errorHandler);

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

## 7. Test Your API

| Method | Endpoint | Expected Result |
|---|---|---|
| GET | `/students` | All students |
| GET | `/students/1` | Student with ID 1 |
| POST | `/students` | Create student |
| DELETE | `/students/1` | Delete student |
| GET | `/unknown` | 404 Not Found |

For POST, send JSON:

```json
{
    "name": "Maria",
    "course": "BSIT"
}
```

**Note:** Temporary array storage lang ang project na ito. Mawawala ang data kapag ni-restart ang server. Database integration ang pag-aaralan natin sa susunod na phases.

---

# Phase 09 — Practice Exercises

Subukan mong sagutan ito nang hindi muna tinitingnan ang examples.

### Beginner Level

1. Gumawa ng `productRoutes.js`.
2. Gumawa ng GET route na `/products`.
3. I-connect ang product router sa `server.js`.
4. Gumawa ng custom middleware na nagpi-print ng HTTP method.

### Intermediate Level

5. Gumawa ng middleware na nagche-check kung may `req.query.role`.
6. Gumawa ng route-level middleware para sa `/admin`.
7. Gumamit ng `express.json()` para mabasa ang POST request body.
8. Gumawa ng 404 handler.

### Challenge

9. Gumawa ng `categoryRoutes.js`.
10. Ihiwalay ang logger at error handler sa kanilang sariling files.
11. Gumawa ng centralized error handler.
12. Siguraduhing maayos ang middleware execution order.

---

# Phase 09 — What You Should Understand

Pagkatapos ng phase na ito, dapat kaya mo nang ipaliwanag:

- Ano ang Routing?
- Para saan ang `express.Router()`?
- Bakit naghihiwalay ng routes sa files?
- Ano ang Middleware?
- Ano ang pagkakaiba ng built-in, custom, at third-party middleware?
- Paano gumagana ang `next()`?
- Bakit mahalaga ang middleware execution order?
- Ano ang Route-level Middleware?
- Paano gumagana ang Error-handling Middleware?
- Bakit kailangan ng 404 handler?

