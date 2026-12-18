# Phase 13 — Backend Security and Error Handling

## Goal

Matutunan kung paano protektahan at ayusin ang backend application gamit ang security best practices, input validation, centralized error handling, at dependency security.

---

# Lesson 01 — Environment Variables

Ang Environment Variables ay mga values na naka-store sa environment ng application sa halip na direktang ilagay sa source code.

Ginagamit ito para sa sensitive information at configuration tulad ng:

- Database username
- Database password
- JWT secret
- API keys
- Server port
- Application environment

### Example: Without Environment Variables

```javascript
const dbConfig = {
    host: "localhost",
    user: "root",
    password: "mypassword123",
    database: "student_db"
};
```

Problem:

Kapag ipinush mo ang code sa GitHub, maaaring makita ng ibang tao ang credentials mo.

### Example: With Environment Variables

```javascript
const dbConfig = {
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME
};
```

Explanation:

`process.env` ay built-in object sa Node.js na nagbibigay access sa environment variables.

### Example `.env` file

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_db

JWT_SECRET=your_long_random_secret
```

Important:

- Huwag i-upload ang `.env` sa public repository.
- Huwag ilagay ang actual credentials sa source code.
- Gumamit ng strong, randomly generated secrets.
- Ihiwalay ang development at production configuration.

---

# Lesson 02 — dotenv

Ang `dotenv` ay package na naglo-load ng environment variables mula sa `.env` file papunta sa `process.env`.

### Step 1: Install dotenv

```bash
npm install dotenv
```

### Step 2: Create `.env`

```env
PORT=3000
APP_NAME=Student Management API
```

### Step 3: Load dotenv

Sa pinakaunang bahagi ng `server.js`:

```javascript
require("dotenv").config();

const express = require("express");

const app = express();

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`${process.env.APP_NAME} running on port ${PORT}`);
});
```

Expected output:

```text
Student Management API running on port 3000
```

### Important: Load dotenv early

Dapat ma-load muna ang `.env` bago gamitin ang `process.env` values.

### Step 4: Create `.gitignore`

```text
node_modules/
.env
```

Bakit?

Ang `.gitignore` ay nagsasabi sa Git kung aling files ang hindi dapat isama sa version control.

### Step 5: Validate required environment variables

Hindi magandang magpatuloy ang application kapag wala ang required configuration.

```javascript
require("dotenv").config();

const requiredEnv = [
    "DB_HOST",
    "DB_USER",
    "DB_PASSWORD",
    "DB_NAME",
    "JWT_SECRET"
];

for (const key of requiredEnv) {
    if (!process.env[key]) {
        throw new Error(`Missing environment variable: ${key}`);
    }
}
```

Sa ganitong paraan, maagang malalaman kung may kulang na configuration.

---

# Lesson 03 — CORS

Ang CORS ay nangangahulugang Cross-Origin Resource Sharing.

Isa itong browser security mechanism na kumokontrol kung aling origins ang puwedeng mag-access ng resources mula sa isang server.

### Ano ang Origin?

Ang Origin ay combination ng:

- Protocol
- Domain
- Port

Example:

```text
http://localhost:3000
http://localhost:5173
```

Magkaibang origins ang mga ito dahil magkaiba ang port.

### Example Scenario

May frontend application ka:

```text
http://localhost:5173
```

At backend API:

```text
http://localhost:3000
```

Kapag nag-request ang frontend papunta sa backend, maaaring i-block ng browser ang response kung hindi pinapayagan ng backend ang origin.

### Step 1: Install cors

```bash
npm install cors
```

### Step 2: Import cors

```javascript
const cors = require("cors");
```

### Step 3: Enable CORS

```javascript
app.use(cors());
```

Pinapayagan nito ang cross-origin requests nang malawak. Useful ito sa local experimentation, pero hindi magandang default para sa production.

### Step 4: Configure allowed origins

```javascript
const corsOptions = {
    origin: "http://localhost:5173",
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"]
};

app.use(cors(corsOptions));
```

Ngayon, ang configured frontend origin lang ang papayagang magbasa ng responses sa browser.

### Step 5: Multiple allowed origins

```javascript
const allowedOrigins = [
    "http://localhost:5173",
    "https://myfrontend.example.com"
];

app.use(cors({
    origin: allowedOrigins
}));
```

### Important CORS concepts

- CORS is enforced by browsers.
- CORS is not authentication.
- CORS does not prevent direct requests from tools such as Postman or server-side clients.
- Huwag basta gumamit ng wildcard origin kapag gumagamit ng credentialed browser requests.
- Kung gumagamit ng cookies, kailangan ng tamang `credentials` configuration at explicit allowed origins.

---

# Lesson 04 — Helmet

Ang Helmet ay Express middleware na nagse-set ng iba't ibang HTTP security headers.

Nakakatulong ito para mabawasan ang ilang common web security risks.

### Step 1: Install Helmet

```bash
npm install helmet
```

### Step 2: Import Helmet

```javascript
const helmet = require("helmet");
```

### Step 3: Use Helmet

```javascript
app.use(helmet());
```

Simple lang, pero may iba't ibang security headers itong kino-configure.

### Examples of security headers

| Header | Purpose |
|---|---|
| Content-Security-Policy | Controls allowed content sources |
| X-Content-Type-Options | Helps prevent MIME type sniffing |
| Referrer-Policy | Controls referrer information |
| Strict-Transport-Security | Instructs browsers to use HTTPS |
| X-Frame-Options | Helps control framing |

### Example

```javascript
app.use(helmet({
    contentSecurityPolicy: {
        directives: {
            defaultSrc: ["'self'"]
        }
    }
}));
```

Note: Ang Content Security Policy ay kailangang i-adjust depende sa frontend resources na ginagamit ng application. Huwag basta kopyahin ang restrictive policy kung may external scripts, styles, o images ang frontend.

---

# Lesson 05 — Rate Limiting

Ang Rate Limiting ay technique na naglilimita sa dami ng requests na puwedeng gawin ng isang client sa loob ng isang period.

Example:

```text
Maximum 100 requests per 15 minutes
```

Kapag lumampas ang client sa limit, maaaring makatanggap siya ng:

```http
429 Too Many Requests
```

### Bakit kailangan?

Nakakatulong ito para:
- Mabawasan ang automated request abuse.
- Protektahan ang login endpoints.
- Limitahan ang excessive API requests.
- Bawasan ang ilang denial-of-service risks.

Hindi nito kayang pigilan lahat ng DDoS attacks. Kailangan pa rin ng infrastructure-level protection para sa production systems.

### Step 1: Install express-rate-limit

```bash
npm install express-rate-limit
```

### Step 2: Import

```javascript
const rateLimit = require("express-rate-limit");
```

### Step 3: Create a rate limiter

```javascript
const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100,
    standardHeaders: "draft-8",
    legacyHeaders: false,
    message: {
        message: "Too many requests. Please try again later."
    }
});
```

Explanation:

- `windowMs` — duration ng time window.
- `limit` — maximum requests sa time window.
- `standardHeaders` — sends standardized rate-limit headers.
- `legacyHeaders` — controls older rate-limit headers.
- `message` — response kapag lumampas sa limit.

### Step 4: Apply rate limiter

```javascript
app.use("/api", apiLimiter);
```

Lahat ng requests sa `/api` ay dadaan sa rate limiter.

### Step 5: Use a stricter limiter for login

```javascript
const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 5,
    message: {
        message: "Too many login attempts. Please try again later."
    }
});

app.use("/api/auth/login", loginLimiter);
```

Production note:

Kung maraming server instances ang application mo, gumamit ng shared rate-limit store tulad ng Redis. Ang default in-memory store ay hindi shared across multiple instances.

---

# Lesson 06 — Input Validation

Ang Input Validation ay proseso ng pag-check kung valid ang data na ipinapadala ng client bago ito gamitin ng application.

Example:

May registration endpoint ka na tumatanggap ng:

```json
{
    "name": "Juan",
    "email": "juan@example.com",
    "password": "example-password"
}
```

Kailangan nating i-check kung:

- May laman ang name.
- Valid ang email format.
- Pasok sa password policy ang password.
- Tama ang data types.
- Pasok ang values sa allowed length.

### Step 1: Install express-validator

```bash
npm install express-validator
```

### Step 2: Import validators

```javascript
const {
    body,
    validationResult
} = require("express-validator");
```

### Step 3: Create validation rules

```javascript
const registerValidation = [
    body("name")
        .trim()
        .notEmpty()
        .withMessage("Name is required")
        .isLength({ max: 100 })
        .withMessage("Name is too long"),

    body("email")
        .trim()
        .isEmail()
        .withMessage("Invalid email"),

    body("password")
        .isString()
        .isLength({ min: 12, max: 128 })
        .withMessage("Password must be between 12 and 128 characters")
];
```

### Step 4: Check validation results

```javascript
function validateRequest(req, res, next) {
    const errors = validationResult(req);

    if (!errors.isEmpty()) {
        return res.status(400).json({
            message: "Validation failed",
            errors: errors.array()
        });
    }

    next();
}
```

### Step 5: Apply validation to a route

```javascript
app.post(
    "/api/auth/register",
    registerValidation,
    validateRequest,
    register
);
```

### Example invalid request

```json
{
    "name": "",
    "email": "invalid-email",
    "password": "short"
}
```

Example response:

```json
{
    "message": "Validation failed",
    "errors": [
        {
            "msg": "Name is required"
        },
        {
            "msg": "Invalid email"
        },
        {
            "msg": "Password must be between 12 and 128 characters"
        }
    ]
}
```

The exact error objects may contain additional fields depending on the validator version.

### Important

Validation should happen on the server, kahit may validation na rin sa frontend.

Frontend validation is for user experience. Backend validation is necessary for security and correctness.

---

# Lesson 07 — Sanitization

Ang Sanitization ay proseso ng pag-normalize o pag-transform ng input para maging safe at consistent ito para sa intended use.

Examples:

- Removing unnecessary whitespace.
- Normalizing email casing.
- Escaping text when rendering HTML.
- Restricting allowed input formats.

### Validation vs Sanitization

| Validation | Sanitization |
|---|---|
| Checks if input is acceptable | Transforms input |
| Rejects invalid data | Normalizes or cleans data |
| Example: valid email format | Example: trim email whitespace |

### Example: Trim whitespace

```javascript
const name = req.body.name.trim();
```

Input:

```text
"   Juan Dela Cruz   "
```

Output:

```text
"Juan Dela Cruz"
```

### Example: Normalize email

```javascript
const email = req.body.email
    .trim()
    .toLowerCase();
```

Input:

```text
" JUAN@EXAMPLE.COM "
```

Output:

```text
"juan@example.com"
```

### Using express-validator sanitizers

```javascript
body("email")
    .trim()
    .normalizeEmail()
    .isEmail()
    .withMessage("Invalid email");
```

### Important security reminders

- Sanitization is not a replacement for validation.
- Sanitization is not a replacement for prepared SQL statements.
- Do not blindly remove characters from every input.
- Do not assume that sanitized text is automatically safe HTML.
- Escape or safely encode output according to its context.

For example, use safe text rendering instead of directly inserting untrusted input into HTML.

---

# Lesson 08 — Centralized Error Handling

Ang Centralized Error Handling ay approach kung saan pinagsasama-sama ang error handling sa isang middleware.

Instead na maglagay ng maraming error response logic sa bawat route, puwede tayong gumawa ng isang central error handler.

### Without centralized error handling

```javascript
app.get("/students", async (req, res) => {
    try {
        // Database operation
    } catch (error) {
        res.status(500).json({
            message: "Something went wrong"
        });
    }
});
```

Kapag marami kang routes, puwedeng maging repetitive ang code.

### Step 1: Create errorHandler.js

```javascript
function errorHandler(err, req, res, next) {
    console.error(err);

    const statusCode = err.statusCode || 500;

    res.status(statusCode).json({
        message: err.statusCode
            ? err.message
            : "Internal server error"
    });
}

module.exports = errorHandler;
```

### Step 2: Create a custom error

```javascript
const error = new Error("Student not found");

error.statusCode = 404;

next(error);
```

### Step 3: Use centralized error handling

```javascript
const errorHandler = require("./middleware/errorHandler");

app.use(errorHandler);
```

Important: Dapat nasa pinakahuling bahagi ng middleware setup ang error handler, pagkatapos ng routes at 404 handler.

### Step 4: Handle unknown routes

```javascript
app.use((req, res, next) => {
    const error = new Error("Route not found");

    error.statusCode = 404;

    next(error);
});
```

### Recommended order

```text
1. express.json()
2. Other middleware
3. API routes
4. 404 middleware
5. Centralized error handler
```

### Express 5 note

Sa Express 5, automatically ipinapasa sa error handler ang rejected promises mula sa async route handlers.

Sa Express 4, gumamit ng `try/catch` at `next(error)`, o async wrapper para sa async routes.

---

# Lesson 09 — Secure Password Storage

Napag-aralan na natin ang password hashing sa Phase 12. Dito, palalalimin natin ang security practices.

### Rule 1: Never store plain-text passwords

Bad example:

```javascript
const password = req.body.password;

await db.execute(
    "INSERT INTO users (password) VALUES (?)",
    [password]
);
```

Hindi ito secure dahil original password ang nase-save.

### Rule 2: Use a password hashing algorithm

Example using bcrypt:

```javascript
const bcrypt = require("bcrypt");

const hashedPassword = await bcrypt.hash(
    password,
    12
);
```

Then save the hash:

```javascript
await db.execute(
    "INSERT INTO users (name, email, password) VALUES (?, ?, ?)",
    [name, email, hashedPassword]
);
```

### Rule 3: Compare passwords safely

```javascript
const isMatch = await bcrypt.compare(
    submittedPassword,
    user.password
);
```

Huwag i-compare ang password gamit ang ordinary string equality laban sa hash.

### Rule 4: Never return password hashes

Bad response:

```javascript
res.json({
    id: user.id,
    email: user.email,
    password: user.password
});
```

Better response:

```javascript
res.json({
    id: user.id,
    email: user.email,
    name: user.name
});
```

### Rule 5: Use HTTPS

Kapag nagpapadala ang client ng login credentials, kailangan ng HTTPS sa production para ma-encrypt ang communication between client and server.

### Additional reminders

- Gumamit ng modern password hashing configuration.
- Consider Argon2id for new systems where supported.
- Apply reasonable password length limits.
- Avoid logging passwords.
- Rate-limit login attempts.
- Revoke active sessions when appropriate after password changes.

---

# Lesson 10 — Secure API Development

Ang Secure API Development ay paggawa ng API na isinasaalang-alang ang confidentiality, integrity, availability, at proper access control.

Ito ang mga important practices:

## 1. Use HTTPS

HTTPS helps protect data habang ipinapadala between client and server.

## 2. Validate all inputs

Huwag pagkatiwalaan ang client-provided data.

```javascript
if (!email || !password) {
    return res.status(400).json({
        message: "Required fields are missing"
    });
}
```

## 3. Use prepared SQL statements

Bad:

```javascript
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

Better:

```javascript
const [users] = await db.execute(
    "SELECT * FROM users WHERE email = ?",
    [email]
);
```

## 4. Protect sensitive routes

```javascript
app.get(
    "/api/admin",
    authenticateToken,
    authorizeRoles("admin"),
    (req, res) => {
        res.json({
            message: "Welcome, admin"
        });
    }
);
```

## 5. Use rate limiting

```javascript
app.use("/api", apiLimiter);
```

## 6. Configure CORS properly

```javascript
app.use(cors({
    origin: "https://myfrontend.example.com"
}));
```

## 7. Use Helmet

```javascript
app.use(helmet());
```

## 8. Avoid exposing internal errors

Bad:

```javascript
res.status(500).json({
    error: error.stack
});
```

Better:

```javascript
res.status(500).json({
    message: "Internal server error"
});
```

I-log ang technical details sa server, pero huwag ibigay ang sensitive implementation details sa client.

## 9. Follow the principle of least privilege

Bigyan lamang ng permissions ang users at database accounts na kailangan nila.

Example:

- Student: view permitted records.
- Teacher: manage permitted class records.
- Admin: manage system resources.

Hindi dapat automatic na admin ang bagong registered user.

## 10. Protect sensitive data

Huwag magbalik ng:
- Password hashes
- JWT secrets
- Database credentials
- Private API keys
- Internal stack traces

---

# Lesson 11 — Dependency Security

Ang Dependency Security ay pagprotekta sa application laban sa vulnerable o malicious packages.

Sa Node.js, gumagamit tayo ng npm packages tulad ng:

- express
- mysql2
- bcrypt
- jsonwebtoken
- dotenv
- cors

Ang mga packages na ito ay dependencies ng application.

### Step 1: Check installed dependencies

```bash
npm list
```

Makikita mo ang installed packages at dependency tree.

### Step 2: Check for vulnerabilities

```bash
npm audit
```

Nagbibigay ito ng report tungkol sa known vulnerabilities sa dependencies.

### Step 3: Review suggested fixes

```bash
npm audit fix
```

Sinusubukan nitong i-update ang dependencies sa compatible versions para maayos ang vulnerabilities.

Important: Basahin muna ang audit report. Huwag agad gumamit ng force upgrades dahil maaaring magkaroon ng breaking changes.

### Step 4: Check outdated packages

```bash
npm outdated
```

Makikita rito ang packages na may newer versions.

### Step 5: Update a package

```bash
npm update
```

O mag-install ng specific version pagkatapos suriin ang compatibility:

```bash
npm install express
```

### Step 6: Understand package-lock.json

Ang `package-lock.json` ay nagtatala ng exact dependency tree at versions na na-resolve ng npm.

Dapat itong isama sa Git para mas consistent ang installations ng team.

### Step 7: Use npm ci

Sa clean installation environment, gamitin:

```bash
npm ci
```

Mas predictable ito para sa CI/CD dahil sumusunod ito sa lockfile at nagfa-fail kapag hindi tugma ang package manifest at lockfile.

### Dependency security best practices

- Install packages from trusted sources.
- Review packages bago gamitin.
- Avoid unnecessary dependencies.
- Regularly check vulnerabilities.
- Keep packages updated.
- Commit `package-lock.json`.
- Be careful with packages na matagal nang walang maintenance.
- Review breaking changes before upgrades.

---

# Final Project — Secure Student Management API

Ngayon, pagsasamahin natin ang security lessons sa isang project.

## Project Features

- Environment variables
- dotenv configuration
- CORS configuration
- Helmet security headers
- Rate limiting
- Input validation
- Input sanitization
- Centralized error handling
- Secure password hashing
- JWT authentication
- Role-based access control
- Prepared SQL statements

## Suggested Folder Structure

```text
student-management-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   └── studentController.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── roleMiddleware.js
│   ├── errorHandler.js
│   └── notFound.js
│
├── routes/
│   ├── authRoutes.js
│   └── studentRoutes.js
│
├── validators/
│   └── authValidator.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Step 1: Install dependencies

```bash
npm install express mysql2 bcrypt jsonwebtoken dotenv cors helmet express-rate-limit express-validator
```

## Step 2: Configure `.env`

```env
PORT=3000

NODE_ENV=development

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_db

JWT_SECRET=your_long_random_secret

FRONTEND_URL=http://localhost:5173
```

Palitan ang database credentials at secret ayon sa local setup mo.

## Step 3: Create `.gitignore`

```text
node_modules/
.env
```

## Step 4: Create `server.js`

```javascript
require("dotenv").config();

const express = require("express");
const cors = require("cors");
const helmet = require("helmet");
const rateLimit = require("express-rate-limit");

const authRoutes = require("./routes/authRoutes");
const studentRoutes = require("./routes/studentRoutes");

const errorHandler = require("./middleware/errorHandler");
const notFound = require("./middleware/notFound");

const app = express();

if (!process.env.JWT_SECRET) {
    throw new Error("JWT_SECRET is required");
}

if (!process.env.FRONTEND_URL) {
    throw new Error("FRONTEND_URL is required");
}

// Security headers
app.use(helmet());

// CORS configuration
app.use(cors({
    origin: process.env.FRONTEND_URL,
    methods: ["GET", "POST", "PUT", "PATCH", "DELETE"],
    allowedHeaders: ["Content-Type", "Authorization"]
}));

// Parse JSON requests
app.use(express.json({
    limit: "10kb"
}));

// General API rate limiter
const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100,
    standardHeaders: "draft-8",
    legacyHeaders: false
});

app.use("/api", apiLimiter);

// Routes
app.use("/api/auth", authRoutes);
app.use("/api/students", studentRoutes);

// 404 handler
app.use(notFound);

// Centralized error handler
app.use(errorHandler);

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

## Step 5: Create `notFound.js`

```javascript
function notFound(req, res, next) {
    const error = new Error("Route not found");

    error.statusCode = 404;

    next(error);
}

module.exports = notFound;
```

## Step 6: Create `errorHandler.js`

```javascript
function errorHandler(err, req, res, next) {
    console.error(err);

    const statusCode = err.statusCode || 500;

    res.status(statusCode).json({
        message: statusCode >= 500
            ? "Internal server error"
            : err.message
    });
}

module.exports = errorHandler;
```

## Step 7: Create `authValidator.js`

```javascript
const {
    body,
    validationResult
} = require("express-validator");

const registerValidation = [
    body("name")
        .trim()
        .notEmpty()
        .withMessage("Name is required")
        .isLength({ max: 100 }),

    body("email")
        .trim()
        .normalizeEmail()
        .isEmail()
        .withMessage("Invalid email"),

    body("password")
        .isString()
        .isLength({ min: 12, max: 128 })
        .withMessage("Password must be between 12 and 128 characters")
];

function validateRequest(req, res, next) {
    const errors = validationResult(req);

    if (!errors.isEmpty()) {
        return res.status(400).json({
            message: "Validation failed",
            errors: errors.array()
        });
    }

    next();
}

module.exports = {
    registerValidation,
    validateRequest
};
```

## Step 8: Create `authRoutes.js`

```javascript
const express = require("express");
const router = express.Router();

const {
    register,
    login
} = require("../controllers/authController");

const loginLimiter = require("express-rate-limit");

const {
    registerValidation,
    validateRequest
} = require("../validators/authValidator");

const limiter = loginLimiter({
    windowMs: 15 * 60 * 1000,
    limit: 5,
    message: {
        message: "Too many login attempts"
    }
});

router.post(
    "/register",
    registerValidation,
    validateRequest,
    register
);

router.post(
    "/login",
    limiter,
    login
);

module.exports = router;
```

## Step 9: Apply security to student routes

```javascript
const express = require("express");
const router = express.Router();

const authenticateToken = require("../middleware/authMiddleware");
const authorizeRoles = require("../middleware/roleMiddleware");

router.get(
    "/",
    authenticateToken,
    (req, res) => {
        res.json({
            message: "Student records",
            user: req.user
        });
    }
);

router.delete(
    "/:id",
    authenticateToken,
    authorizeRoles("admin"),
    (req, res) => {
        res.json({
            message: "Admin-only operation"
        });
    }
);

module.exports = router;
```

Make sure na ginagamit pa rin ng `authController.js` ang bcrypt, JWT, at prepared SQL statements mula sa Phase 12.

## Step 10: Test your API

Start the server:

```bash
node server.js
```

Expected output:

```text
Server running on port 3000
```

Test these endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| GET | `/api/students` | Protected route |
| DELETE | `/api/students/:id` | Admin-only route |
| GET | `/unknown` | Test 404 handler |

Test scenarios:

1. Send invalid registration data. Expect `400`.
2. Send valid registration data. Expect `201`.
3. Login with incorrect credentials. Expect `401`.
4. Access protected route without token. Expect `401`.
5. Access admin route as a student. Expect `403`.
6. Request an unknown route. Expect `404`.
7. Exceed the rate limit. Expect `429`.

---

# Security Checklist

Before considering the API ready for production:

- [ ] Sensitive configuration is stored in environment variables.
- [ ] `.env` is excluded from Git.
- [ ] CORS only allows intended origins.
- [ ] Helmet is enabled and configured.
- [ ] Rate limiting is applied to sensitive endpoints.
- [ ] Request body size is limited.
- [ ] Inputs are validated on the backend.
- [ ] Inputs are normalized where appropriate.
- [ ] SQL uses prepared statements.
- [ ] Passwords are hashed.
- [ ] JWT secrets are protected.
- [ ] Protected routes verify authentication.
- [ ] Roles and permissions are checked.
- [ ] Errors do not expose sensitive details.
- [ ] Dependencies are regularly audited.
- [ ] Production uses HTTPS.
- [ ] Logs do not contain passwords, tokens, or secrets.

---

# Practice Exercises

### Exercise 1 — Environment Variables

Move your database configuration from `db.js` into `.env`.

### Exercise 2 — CORS

Configure your backend to accept requests from your frontend development server only.

### Exercise 3 — Helmet

Install Helmet and verify that your API sends security headers.

### Exercise 4 — Rate Limiting

Create a stricter rate limiter for your login route.

### Exercise 5 — Input Validation

Create validation rules for adding a student:
- Name is required.
- Email must be valid.
- Course is required.

### Exercise 6 — Centralized Error Handling

Create a custom `404` error and pass it to the central error handler.

### Exercise 7 — Dependency Security

Run:

```bash
npm audit
npm outdated
```

Read and understand the results before updating anything.

---

# Phase 13 Summary

| Lesson | Topic | What You Learned |
|---|---|---|
| 01 | Environment Variables | Separating configuration from code |
| 02 | dotenv | Loading environment variables |
| 03 | CORS | Controlling browser cross-origin access |
| 04 | Helmet | Setting security headers |
| 05 | Rate Limiting | Limiting excessive requests |
| 06 | Input Validation | Checking user input |
| 07 | Sanitization | Normalizing and transforming input |
| 08 | Centralized Error Handling | Managing errors in one place |
| 09 | Secure Password Storage | Protecting passwords |
| 10 | Secure API Development | Applying backend security practices |
| 11 | Dependency Security | Managing vulnerable packages |

## Next Phase — Phase 14: Database Design and Advanced SQL

Suggested lessons:

1. Database Design Fundamentals
2. Database Normalization
3. One-to-One Relationships
4. One-to-Many Relationships
5. Many-to-Many Relationships
6. Primary Keys and Foreign Keys
7. SQL JOINs
8. Aggregate Functions
9. GROUP BY and HAVING
10. Database Indexes
11. Database Constraints
12. Database Transactions and Optimization

