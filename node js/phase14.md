# Phase 14 — Testing and Debugging

## Goal

Matutunan kung paano i-test, i-debug, at i-automate ang backend application bago ito i-deploy.

Sa phase na ito, matututunan mong:
- Mag-test ng individual functions.
- Mag-test ng API at database integration.
- Gumamit ng Node.js built-in Test Runner.
- Gumamit ng Jest.
- Gumamit ng Supertest.
- Mag-test ng API endpoints.
- Mag-debug ng Node.js application.
- Gumamit ng Postman.
- Gumawa ng automated API tests.

---

# Lesson 01 — What is Backend Testing?

Ang Backend Testing ay proseso ng pag-check kung tama ang behavior ng backend application.

Imagine na gumawa ka ng registration API.

Gusto mong malaman kung:
- Nakakapag-register ba ang user?
- Nare-reject ba ang duplicate email?
- Naha-hash ba ang password?
- Tama ba ang HTTP status code?
- Nagsa-save ba ang data sa database?
- Nagha-handle ba ng errors ang application?

Hindi mo dapat hintayin na actual users ang makakita ng bugs.

### Why is testing important?

1. **Find bugs early** — Mas madaling ayusin ang errors habang maliit pa ang project.
2. **Improve reliability** — Mas confident kang gumagana ang application.
3. **Prevent regressions** — Hindi basta nasisira ang existing features kapag may bagong code.
4. **Improve code quality** — Mas organized at predictable ang application.
5. **Prepare for deployment** — Mas kaunti ang unexpected errors sa production.

### Types of Backend Testing

| Type | Purpose |
|---|---|
| Unit Testing | Tests individual functions |
| Integration Testing | Tests multiple components working together |
| API Testing | Tests HTTP endpoints |
| End-to-End Testing | Tests complete user workflows |

### Example

May function ka na nag-a-add ng dalawang numbers.

```javascript
function add(a, b) {
    return a + b;
}
```

Expected result:

```text
add(5, 3) = 8
```

Kapag iba ang result, may bug ang function.

**Remember:** Testing means checking whether your code behaves as expected.

---

# Lesson 02 — Unit Testing

Ang Unit Testing ay testing ng pinakamaliit na testable part ng application, usually individual functions.

Example:
- Addition function
- Password validation function
- Email formatting function
- Price calculation function

### Step 1: Create a project

```text
testing-project/
│
├── math.js
├── math.test.js
└── package.json
```

### Step 2: Create math.js

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

function multiply(a, b) {
    return a * b;
}

module.exports = {
    add,
    subtract,
    multiply
};
```

### Step 3: Create a test

```javascript
const { add } = require("./math");

const result = add(5, 3);

if (result !== 8) {
    throw new Error("Addition test failed");
}

console.log("Addition test passed!");
```

Run:

```bash
node math.test.js
```

Expected output:

```text
Addition test passed!
```

### Step 4: Test multiple cases

```javascript
const { add } = require("./math");

function testAdd() {
    if (add(5, 3) !== 8) {
        throw new Error("Test 1 failed");
    }

    if (add(10, 5) !== 15) {
        throw new Error("Test 2 failed");
    }

    if (add(-2, 2) !== 0) {
        throw new Error("Test 3 failed");
    }

    console.log("All tests passed!");
}

testAdd();
```

### What are test cases?

Ang Test Case ay isang specific scenario na gusto mong i-test.

| Input | Expected Result |
|---|---:|
| `add(5, 3)` | 8 |
| `add(10, 5)` | 15 |
| `add(-2, 2)` | 0 |
| `add(0, 0)` | 0 |

### What is an assertion?

Ang Assertion ay comparison kung ang actual result ay kapareho ng expected result.

Example:

```javascript
if (actual !== expected) {
    throw new Error("Expected and actual values do not match");
}
```

Sa Jest at Node.js Test Runner, may built-in assertion methods tayo para hindi na mano-manong gumawa ng conditions.

---

# Lesson 03 — Integration Testing

Ang Integration Testing ay testing kung gumagana nang tama ang dalawa o higit pang components kapag pinagsama.

Example sa Student Management API:

```text
Client
  |
  v
Express Route
  |
  v
Controller
  |
  v
MySQL Database
  |
  v
API Response
```

Gusto nating malaman kung tama ang communication ng mga components.

### Unit Testing vs Integration Testing

| Unit Testing | Integration Testing |
|---|---|
| Tests one component | Tests multiple components |
| Usually isolated | Components work together |
| Faster | Usually slower |
| Example: password validation | Example: registration with database |

### Example

May function kang nagse-save ng student.

```javascript
async function createStudent(db, name, course) {
    const [result] = await db.execute(
        "INSERT INTO students (name, course) VALUES (?, ?)",
        [name, course]
    );

    return result.insertId;
}
```

Sa integration test, susubukan natin kung:
1. Nakatanggap ng data ang function.
2. Nakapag-execute ng SQL ang MySQL driver.
3. Na-save ang record sa test database.
4. Naibalik ang inserted ID.

### Why use a test database?

Huwag basta mag-run ng automated tests sa production database.

Gumamit ng separate test database para:
- Hindi mabago ang real user data.
- Puwedeng gumawa at mag-delete ng test records.
- Predictable ang test results.

Example database:

```sql
CREATE DATABASE student_db_test;
```

### Important concept: Test isolation

Dapat independent ang test cases hangga't maaari.

Example:
- Test 1 creates a student.
- Test 2 checks student retrieval.
- Test 3 deletes a student.

Maganda kung bawat test ay may sariling test data at cleanup process para hindi nakadepende sa order ang results.

---

# Lesson 04 — Node.js Test Runner

Ang Node.js Test Runner ay built-in testing tool ng Node.js.

Hindi mo na kailangang mag-install ng separate testing framework para makapagsimula.

Gumagamit ito ng:
- `node:test`
- `node:assert`

### Step 1: Create a project

```text
node-testing/
│
├── math.js
└── math.test.js
```

### Step 2: Create math.js

```javascript
function add(a, b) {
    return a + b;
}

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

module.exports = {
    add,
    divide
};
```

### Step 3: Create math.test.js

```javascript
const test = require("node:test");
const assert = require("node:assert");

const { add, divide } = require("./math");

test("should add two numbers", () => {
    const result = add(5, 3);

    assert.strictEqual(result, 8);
});

test("should divide two numbers", () => {
    const result = divide(10, 2);

    assert.strictEqual(result, 5);
});

test("should throw error when dividing by zero", () => {
    assert.throws(() => {
        divide(10, 0);
    }, {
        message: "Cannot divide by zero"
    });
});
```

### Step 4: Run the tests

```bash
node --test
```

Expected result:

```text
✔ should add two numbers
✔ should divide two numbers
✔ should throw error when dividing by zero

tests 3
pass 3
fail 0
```

Exact terminal formatting may vary depending on your Node.js version.

### Important Node.js Test Runner functions

| Function | Purpose |
|---|---|
| `test()` | Creates a test |
| `assert.strictEqual()` | Checks strict equality |
| `assert.deepStrictEqual()` | Checks deep equality |
| `assert.throws()` | Checks if a function throws |
| `assert.rejects()` | Checks rejected promises |

### Testing asynchronous functions

```javascript
test("should handle async function", async () => {
    const result = await Promise.resolve("Success");

    assert.strictEqual(result, "Success");
});
```

### Testing errors from async functions

```javascript
test("should reject invalid operation", async () => {
    await assert.rejects(
        Promise.reject(new Error("Failed")),
        {
            message: "Failed"
        }
    );
});
```

---

# Lesson 05 — Jest

Ang Jest ay popular JavaScript testing framework na may features tulad ng:
- Test runner
- Assertions
- Mock functions
- Setup and cleanup hooks
- Code coverage

### Step 1: Install Jest

```bash
npm install --save-dev jest
```

`--save-dev` means development dependency. Ginagamit ito habang nagde-develop at nagte-test, hindi directly sa production runtime.

### Step 2: Configure package.json

Add a test script:

```json
{
    "scripts": {
        "test": "jest"
    }
}
```

Kung may existing scripts ka na, idagdag lang ang `test` sa existing `scripts` object. Huwag palitan ang buong package.json.

### Step 3: Create math.js

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = {
    add,
    subtract
};
```

### Step 4: Create math.test.js

```javascript
const { add, subtract } = require("./math");

test("adds two numbers", () => {
    expect(add(5, 3)).toBe(8);
});

test("subtracts two numbers", () => {
    expect(subtract(10, 5)).toBe(5);
});
```

### Step 5: Run Jest

```bash
npm test
```

Expected result:

```text
PASS  ./math.test.js

Test Suites: 1 passed
Tests:       2 passed
```

### Understanding expect()

Ang `expect()` ay ginagamit para i-check ang actual result.

Example:

```javascript
expect(add(5, 3)).toBe(8);
```

Meaning:

- `add(5, 3)` — actual result.
- `toBe(8)` — expected result.

### Common Jest matchers

| Matcher | Purpose |
|---|---|
| `toBe()` | Strict equality |
| `toEqual()` | Deep equality |
| `toBeTruthy()` | Checks truthy value |
| `toBeFalsy()` | Checks falsy value |
| `toContain()` | Checks array or string contents |
| `toThrow()` | Checks thrown errors |
| `toHaveBeenCalled()` | Checks mock function calls |

### Testing objects

```javascript
test("checks student object", () => {
    const student = {
        id: 1,
        name: "Juan",
        course: "BSIT"
    };

    expect(student).toEqual({
        id: 1,
        name: "Juan",
        course: "BSIT"
    });
});
```

### Testing asynchronous code

```javascript
async function getUser() {
    return {
        id: 1,
        name: "Juan"
    };
}

test("gets user", async () => {
    const user = await getUser();

    expect(user.name).toBe("Juan");
});
```

### Test setup and cleanup

Jest provides lifecycle hooks:

```javascript
beforeAll(() => {
    // Runs once before all tests
});

beforeEach(() => {
    // Runs before every test
});

afterEach(() => {
    // Runs after every test
});

afterAll(() => {
    // Runs once after all tests
});
```

Useful ito kapag kailangan mong mag-connect sa test database bago ang tests at mag-clean up pagkatapos.

---

# Lesson 06 — Supertest

Ang Supertest ay library na ginagamit para mag-test ng HTTP servers at Express applications.

Instead na manually mag-send ng request gamit ang browser o Postman, puwede kang gumawa ng automated HTTP tests.

### Step 1: Install Supertest

```bash
npm install --save-dev supertest
```

### Step 2: Create app.js

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/api/hello", (req, res) => {
    res.json({
        message: "Hello from API"
    });
});

app.post("/api/students", (req, res) => {
    const { name, course } = req.body;

    if (!name || !course) {
        return res.status(400).json({
            message: "Name and course are required"
        });
    }

    res.status(201).json({
        message: "Student created",
        student: {
            name,
            course
        }
    });
});

module.exports = app;
```

Notice na `app.js` lang ang nag-e-export ng Express app. Hindi muna natin tinatawag ang `app.listen()` dito.

Bakit?

Para makapag-test ang Supertest nang hindi kailangang manually mag-start ng server.

### Step 3: Create server.js

```javascript
const app = require("./app");

const PORT = 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Step 4: Create app.test.js

```javascript
const request = require("supertest");

const app = require("./app");

test("GET /api/hello should return a message", async () => {
    const response = await request(app)
        .get("/api/hello");

    expect(response.statusCode).toBe(200);

    expect(response.body).toEqual({
        message: "Hello from API"
    });
});
```

### Step 5: Test POST request

```javascript
test("POST /api/students should create a student", async () => {
    const response = await request(app)
        .post("/api/students")
        .send({
            name: "Juan",
            course: "BSIT"
        });

    expect(response.statusCode).toBe(201);

    expect(response.body.student.name).toBe("Juan");
});
```

### Step 6: Test invalid request

```javascript
test("POST /api/students should reject missing fields", async () => {
    const response = await request(app)
        .post("/api/students")
        .send({
            name: "Juan"
        });

    expect(response.statusCode).toBe(400);

    expect(response.body.message).toBe(
        "Name and course are required"
    );
});
```

### Run tests

```bash
npm test
```

---

# Lesson 07 — Testing API Endpoints

Ang API Endpoint Testing ay pag-check kung tama ang behavior ng HTTP endpoints.

Kailangan nating i-test ang:
- HTTP method
- URL
- Request body
- Request headers
- Status code
- Response body

### Example Student API

| Method | Endpoint | Expected |
|---|---|---|
| GET | `/api/students` | 200 |
| GET | `/api/students/1` | 200 or 404 |
| POST | `/api/students` | 201 |
| PUT | `/api/students/1` | 200 |
| PATCH | `/api/students/1` | 200 |
| DELETE | `/api/students/1` | 200 or 204 |

### Example: Test GET endpoint

```javascript
test("GET /api/students should return students", async () => {
    const response = await request(app)
        .get("/api/students");

    expect(response.statusCode).toBe(200);

    expect(Array.isArray(response.body)).toBe(true);
});
```

### Example: Test missing student

```javascript
test("GET /api/students/999 should return 404", async () => {
    const response = await request(app)
        .get("/api/students/999");

    expect(response.statusCode).toBe(404);
});
```

### Example: Test authentication

Kung may protected endpoint ka:

```javascript
test("GET /api/profile should reject missing token", async () => {
    const response = await request(app)
        .get("/api/profile");

    expect(response.statusCode).toBe(401);
});
```

### Example: Test authorized request

```javascript
test("GET /api/profile should accept valid token", async () => {
    const token = "valid-test-token";

    const response = await request(app)
        .get("/api/profile")
        .set("Authorization", `Bearer ${token}`);

    expect(response.statusCode).toBe(200);
});
```

Note: Ang `"valid-test-token"` ay placeholder lamang. Sa actual test, gumawa ng signed token gamit ang test secret o mag-login sa test authentication flow. Huwag gumamit ng production secret.

### What should you test?

For every important endpoint, consider:

1. Successful request.
2. Missing required fields.
3. Invalid data types.
4. Nonexistent resource.
5. Missing authentication.
6. Invalid authentication.
7. Insufficient permissions.
8. Database failure.
9. Unexpected server error.

---

# Lesson 08 — Debugging Node.js

Ang Debugging ay proseso ng paghahanap at pag-aayos ng errors sa code.

Hindi lahat ng bug ay obvious. Minsan tumatakbo ang application pero mali ang output.

### Common types of errors

**1. Syntax Error**

May mali sa JavaScript syntax.

```javascript
console.log("Hello"
```

Missing closing parenthesis.

**2. Reference Error**

Gumamit ka ng variable na hindi defined.

```javascript
console.log(username);
```

**3. Type Error**

May operation na hindi valid para sa data type.

```javascript
const name = null;

console.log(name.toUpperCase());
```

**4. Runtime Error**

May error habang tumatakbo ang application.

```javascript
const student = undefined;

console.log(student.name);
```

### Method 1: Use console.log()

Pinakasimple na debugging technique.

```javascript
function calculateTotal(price, quantity) {
    console.log("Price:", price);
    console.log("Quantity:", quantity);

    const total = price * quantity;

    console.log("Total:", total);

    return total;
}

calculateTotal(100, 3);
```

Output:

```text
Price: 100
Quantity: 3
Total: 300
```

### Method 2: Use console.error()

```javascript
try {
    throw new Error("Database connection failed");
} catch (error) {
    console.error("ERROR:", error.message);
}
```

### Method 3: Use debugger

```javascript
function calculateTotal(price, quantity) {
    debugger;

    const total = price * quantity;

    return total;
}

calculateTotal(100, 3);
```

Run with:

```bash
node inspect app.js
```

Puwede kang mag-set ng breakpoints at tingnan ang values ng variables habang tumatakbo ang code.

### Method 4: Use VS Code Debugger

1. Open your Node.js project in VS Code.
2. Open the Run and Debug panel.
3. Choose a Node.js debugging configuration.
4. Set a breakpoint by clicking beside a line number.
5. Start debugging.
6. Inspect variables and step through the code.

### Debugging controls

| Control | Purpose |
|---|---|
| Continue | Continue execution |
| Step Over | Execute current line |
| Step Into | Enter a function |
| Step Out | Exit current function |
| Restart | Restart debugging |
| Stop | Stop debugging |

### Method 5: Read error stack traces

Example:

```text
TypeError: Cannot read properties of undefined
    at getStudent (studentController.js:15:20)
    at processRequest (router.js:10:5)
```

Important information:
- Error type: `TypeError`
- Error message: property access on undefined
- File: `studentController.js`
- Line: 15
- Column: 20

Unahin mong tingnan ang unang relevant line sa sarili mong code.

**Debugging tip:** Huwag basta mag-delete ng code kapag may error. Basahin muna ang error message, hanapin ang line number, at intindihin kung bakit nangyari.

---

# Lesson 09 — Postman

Ang Postman ay API development tool na ginagamit para mag-send ng HTTP requests at i-inspect ang responses.

Useful ito para sa manual API testing.

### Step 1: Open Postman

Create a new HTTP request.

### Step 2: Test GET request

Method:

```http
GET
```

URL:

```text
http://localhost:3000/api/students
```

Click Send.

### Step 3: Test POST request

Method:

```http
POST
```

URL:

```text
http://localhost:3000/api/students
```

Go to Body → raw → JSON.

```json
{
    "name": "Juan Dela Cruz",
    "course": "BSIT"
}
```

Click Send.

### Step 4: Test request headers

For protected endpoints, add:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Step 5: Understand the response

Postman displays:

- Status code
- Response body
- Response headers
- Response time
- Response size

Example:

<pre>
Status: 201 Created

{
    "message": "Student created",
    "student": {
        "name": "Juan Dela Cruz",
        "course": "BSIT"
    }
}
</pre>

### Common HTTP status codes

| Status | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

### Postman Collections

Ang Collection ay group ng related API requests.

Example:

```text
Student Management API
│
├── Authentication
│   ├── Register
│   ├── Login
│   └── Profile
│
└── Students
    ├── Get All Students
    ├── Get Student
    ├── Create Student
    ├── Update Student
    └── Delete Student
```

Mas organized ito kaysa gumawa ng individual requests na walang grouping.

---

# Lesson 10 — API Test Automation

Ang API Test Automation ay paggawa ng tests na automatic na nagse-send ng requests at nagche-check ng expected responses.

Instead na mano-manong i-test ang lahat ng endpoints pagkatapos ng bawat pagbabago, puwede mong i-run ang test suite.

### Manual Testing vs Automated Testing

| Manual Testing | Automated Testing |
|---|---|
| Human sends requests | Code sends requests |
| Good for exploration | Good for repeated checks |
| Repetitive | Repeatable |
| Manual result checking | Automatic assertions |

### Step 1: Create test scripts

Example:

```javascript
const request = require("supertest");
const app = require("./app");

describe("Student API", () => {

    test("GET students returns 200", async () => {
        const response = await request(app)
            .get("/api/students");

        expect(response.statusCode).toBe(200);
    });

    test("POST student returns 201", async () => {
        const response = await request(app)
            .post("/api/students")
            .send({
                name: "Juan",
                course: "BSIT"
            });

        expect(response.statusCode).toBe(201);
    });

});
```

### Step 2: Add test script

Sa `package.json`:

```json
{
    "scripts": {
        "start": "node server.js",
        "test": "jest"
    }
}
```

### Step 3: Run automated tests

```bash
npm test
```

### Step 4: Run tests in CI/CD

Sa professional development workflow, puwedeng automatic na mag-run ang tests kapag may bagong code na ipinush sa repository.

Example workflow:

```text
Developer writes code
        |
        v
Push code to Git
        |
        v
CI/CD pipeline starts
        |
        v
Install dependencies
        |
        v
Run automated tests
        |
        v
Tests pass?
     /     \
   Yes      No
   |         |
Deploy    Report failure
```

### Step 5: Code Coverage

Ang Code Coverage ay measurement kung gaano karaming parts ng code ang na-execute habang tumatakbo ang tests.

Sa Jest:

```bash
npm test -- --coverage
```

Example coverage report:

```text
File              % Stmts
student.js         90%
auth.js            85%
studentController  80%
```

Illustrative values lang ang report.

Important: Hindi ibig sabihin na 100% coverage ay walang bugs. Sinusukat nito kung na-execute ang code, hindi kung lahat ng behavior ay tama.

---

# Final Project — Automated Testing for Student Management API

Ngayon, gagawa tayo ng testing setup para sa Student Management API natin.

## Project Structure

```text
student-management-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── studentController.js
│
├── routes/
│   └── studentRoutes.js
│
├── tests/
│   └── student.test.js
│
├── app.js
├── server.js
├── package.json
└── .env
```

## Step 1: Install testing packages

```bash
npm install --save-dev jest supertest
```

## Step 2: Separate app.js and server.js

`app.js`

```javascript
const express = require("express");

const studentRoutes = require("./routes/studentRoutes");

const app = express();

app.use(express.json());

app.use("/api/students", studentRoutes);

module.exports = app;
```

`server.js`

```javascript
const app = require("./app");

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

Why separate them?

Para puwedeng i-import ng Supertest ang Express app without manually starting the server.

## Step 3: Create a simple controller

For this learning example, in-memory data muna ang gagamitin natin.

`studentController.js`

```javascript
let students = [
    {
        id: 1,
        name: "Juan",
        course: "BSIT"
    }
];

function getStudents(req, res) {
    res.json(students);
}

function createStudent(req, res) {
    const { name, course } = req.body;

    if (!name || !course) {
        return res.status(400).json({
            message: "Name and course are required"
        });
    }

    const newStudent = {
        id: students.length + 1,
        name,
        course
    };

    students.push(newStudent);

    res.status(201).json({
        message: "Student created",
        student: newStudent
    });
}

function resetStudents() {
    students = [
        {
            id: 1,
            name: "Juan",
            course: "BSIT"
        }
    ];
}

module.exports = {
    getStudents,
    createStudent,
    resetStudents
};
```

## Step 4: Create studentRoutes.js

```javascript
const express = require("express");

const router = express.Router();

const {
    getStudents,
    createStudent
} = require("../controllers/studentController");

router.get("/", getStudents);

router.post("/", createStudent);

module.exports = router;
```

## Step 5: Create student.test.js

```javascript
const request = require("supertest");

const app = require("../app");

const {
    resetStudents
} = require("../controllers/studentController");

beforeEach(() => {
    resetStudents();
});

describe("Student API Tests", () => {

    test("GET /api/students should return students", async () => {
        const response = await request(app)
            .get("/api/students");

        expect(response.statusCode).toBe(200);

        expect(response.body).toHaveLength(1);

        expect(response.body[0].name).toBe("Juan");
    });

    test("POST /api/students should create a student", async () => {
        const response = await request(app)
            .post("/api/students")
            .send({
                name: "Pedro",
                course: "BSCS"
            });

        expect(response.statusCode).toBe(201);

        expect(response.body.student.name).toBe("Pedro");
    });

    test("POST /api/students should reject invalid data", async () => {
        const response = await request(app)
            .post("/api/students")
            .send({
                name: "Pedro"
            });

        expect(response.statusCode).toBe(400);
    });

});

```

## Step 6: Configure package.json

Add:

```json
{
    "scripts": {
        "start": "node server.js",
        "test": "jest --runInBand",
        "test:coverage": "jest --coverage --runInBand"
    }
}
```

If you already have scripts, add these entries without removing your existing ones.

## Step 7: Run tests

```bash
npm test
```

Expected output:

```text
PASS tests/student.test.js

Test Suites: 1 passed
Tests:       3 passed
```

## Step 8: Check coverage

```bash
npm run test:coverage
```

Makikita mo kung aling parts ng application ang na-execute ng tests.

**Important limitation:** In-memory data ang final project example para madaling maunawaan ang testing. Sa actual MySQL integration tests, gumamit ng separate test database at cleanup/setup procedures. Huwag gamitin ang production database.

---

# Practice Exercises

## Exercise 1 — Unit Testing

Gumawa ng function:

```javascript
function calculateAverage(a, b, c) {
    return (a + b + c) / 3;
}
```

Test cases:

| Input | Expected Result |
|---|---:|
| `10, 20, 30` | 20 |
| `5, 5, 5` | 5 |
| `0, 0, 0` | 0 |

## Exercise 2 — Node.js Test Runner

Gumawa ng tests para sa:
- Addition
- Subtraction
- Multiplication
- Division
- Division by zero

## Exercise 3 — Jest

Gumawa ng Jest tests para sa registration validation function.

Test:
- Valid email
- Invalid email
- Empty name
- Short password

## Exercise 4 — Supertest

Gumawa ng tests para sa:
- GET students
- POST student
- Invalid POST request
- Missing route

## Exercise 5 — API Authentication Testing

I-test ang protected route:

| Scenario | Expected Status |
|---|---:|
| No token | 401 |
| Invalid token | 401 |
| Expired token | 401 |
| Valid student token | 200 |
| Student accessing admin route | 403 |
| Admin accessing admin route | 200 |

Gumamit ng test-only JWT secret at test credentials.

## Exercise 6 — Debugging

Gumawa ng function na may intentional bug. Gamitin ang:
- `console.log()`
- `console.error()`
- `debugger`
- VS Code Debugger

Hanapin at ayusin ang problem.

## Exercise 7 — API Automation

Gumawa ng automated test suite para sa buong Student Management API.

---

# Phase 14 Summary

| Lesson | Topic | What You Learned |
|---|---|---|
| 01 | Backend Testing | Purpose of testing |
| 02 | Unit Testing | Testing individual functions |
| 03 | Integration Testing | Testing connected components |
| 04 | Node.js Test Runner | Built-in testing tools |
| 05 | Jest | JavaScript testing framework |
| 06 | Supertest | HTTP testing for Express |
| 07 | Testing API Endpoints | Testing routes and responses |
| 08 | Debugging Node.js | Finding and fixing bugs |
| 09 | Postman | Manual API testing |
| 10 | API Test Automation | Running tests automatically |

## Next Phase — Phase 15: Deployment and Production

Suggested lessons:

1. What is Deployment?
2. Development vs Production
3. Production Environment Variables
4. Preparing Node.js for Production
5. Hosting Node.js Applications
6. Deploying Express.js API
7. Cloud Database Setup
8. Domain and DNS Basics
9. HTTPS and SSL Certificates
10. Process Management with PM2
11. Logging and Monitoring
12. Production Troubleshooting

