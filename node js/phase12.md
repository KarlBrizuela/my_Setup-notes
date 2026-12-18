# Phase 12 — Authentication and Authorization

## Goal

Matutunan kung paano gumawa ng secure login system gamit ang Node.js, Express.js, MySQL, bcrypt, at JSON Web Tokens (JWT).

Sa phase na ito, gagawa tayo ng authentication system para sa Student Management API.

---

# Lesson 01 — Authentication vs Authorization

Magkaiba ang Authentication at Authorization.

### Authentication

Ang Authentication ay proseso ng pag-verify kung sino ang user.

Example:
- Nag-login ka gamit ang email at password.
- Chine-check ng server kung tama ang credentials.
- Kapag valid, kinikilala ka ng system bilang authenticated user.

**Question:** Who are you?

### Authorization

Ang Authorization naman ay proseso ng pag-check kung ano ang puwedeng gawin ng authenticated user.

Example:
- Admin: puwedeng mag-delete ng student.
- Teacher: puwedeng mag-view at mag-update ng student.
- Student: puwedeng mag-view ng sariling information.

**Question:** What are you allowed to do?

### Example

Imagine na may school system:

1. Nag-login ka gamit ang account mo. Authentication iyon.
2. Sinubukan mong mag-delete ng student record.
3. Chine-check ng system kung admin ka. Authorization iyon.

**Remember:**

- Authentication = Identity
- Authorization = Permissions

---

# Lesson 02 — User Registration

Ang User Registration ay proseso kung saan gumagawa ang isang tao ng account.

Usually, kailangan natin ng:
- Name
- Email
- Password

### Step 1: Create a users table

Sa MySQL:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'teacher', 'student')
        NOT NULL DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Explanation:

| Column | Purpose |
|---|---|
| id | Unique user ID |
| name | User's name |
| email | Login email |
| password | Hashed password |
| role | User permission level |
| created_at | Account creation date |

Important: Hindi natin ise-save ang original password. Hash muna natin bago ilagay sa database.

### Step 2: Create a registration route

```javascript
const express = require("express");
const router = express.Router();

router.post("/register", async (req, res) => {
    try {
        const { name, email, password } = req.body;

        if (!name || !email || !password) {
            return res.status(400).json({
                message: "All fields are required"
            });
        }

        // Password hashing will be added here.

        res.status(201).json({
            message: "Registration route is working"
        });

    } catch (error) {
        res.status(500).json({
            message: "Server error"
        });
    }
});

module.exports = router;
```

Sa ngayon, route structure muna ang ginagawa natin. Sa susunod na lessons, ikokonekta natin ang bcrypt at database.

---

# Lesson 03 — User Login

Ang User Login ay proseso kung saan sinusubukan ng user na pumasok sa existing account niya.

Typical login flow:

1. User submits email and password.
2. Server searches for the email.
3. Server checks the submitted password.
4. Kapag valid, mag-i-issue ang server ng authentication token.
5. User can now access protected routes.

### Example login request

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
    "email": "student@example.com",
    "password": "myPassword123"
}
```

### Example response

```json
{
    "message": "Login successful",
    "accessToken": "example-token"
}
```

Ang `example-token` ay placeholder lang. Sa JWT lesson, gagawa tayo ng actual token.

**Important:** Huwag magbalik ng password o password hash sa response.

---

# Lesson 04 — Password Hashing

Ang Password Hashing ay proseso ng pag-convert ng password sa isang one-way hash.

Example:

Original password:

```text
myPassword123
```

Hashed password:

```text
$2b$12$exampleHashedPassword...
```

Illustration lang ang hash sa taas.

### Hashing vs Encryption

| Hashing | Encryption |
|---|---|
| One-way process | Reversible with the correct key |
| Designed for password storage | Used when data needs to be recovered |
| Password cannot simply be decoded from the hash | Encrypted data can be decrypted |

Bakit kailangan ang hashing?

Imagine na may unauthorized person na nakakuha ng database. Kung plain-text ang passwords, mababasa niya ang passwords ng users.

Kapag hashed, hindi niya basta makikita ang original passwords.

**Rule:** Never store plain-text passwords.

---

# Lesson 05 — bcrypt

Ang `bcrypt` ay library na ginagamit para sa secure password hashing at password comparison.

### Step 1: Install bcrypt

```bash
npm install bcrypt
```

### Step 2: Import bcrypt

```javascript
const bcrypt = require("bcrypt");
```

### Step 3: Hash a password

```javascript
const password = "myPassword123";

const hashedPassword = await bcrypt.hash(password, 12);

console.log(hashedPassword);
```

Explanation:

- `bcrypt.hash()` — nagha-hash ng password.
- `password` — original password.
- `12` — cost factor, na nakaaapekto sa computational work.

### Step 4: Compare a password

Hindi natin dine-decrypt ang hash. Ginagamit natin ang `bcrypt.compare()`.

```javascript
const isMatch = await bcrypt.compare(
    "myPassword123",
    hashedPassword
);

console.log(isMatch);
```

Expected output:

```text
true
```

Kapag mali ang password:

```javascript
const isMatch = await bcrypt.compare(
    "wrongPassword",
    hashedPassword
);

console.log(isMatch);
```

Expected output:

```text
false
```

### Step 5: Use bcrypt in registration

```javascript
const bcrypt = require("bcrypt");

const password = req.body.password;

const hashedPassword = await bcrypt.hash(password, 12);

await db.execute(
    "INSERT INTO users (name, email, password) VALUES (?, ?, ?)",
    [name, email, hashedPassword]
);
```

### Step 6: Use bcrypt in login

```javascript
const [users] = await db.execute(
    "SELECT * FROM users WHERE email = ?",
    [email]
);

if (users.length === 0) {
    return res.status(401).json({
        message: "Invalid email or password"
    });
}

const user = users[0];

const isMatch = await bcrypt.compare(
    password,
    user.password
);

if (!isMatch) {
    return res.status(401).json({
        message: "Invalid email or password"
    });
}
```

Note: Gumamit tayo ng generic error message para hindi madaling malaman kung existing ang email o mali lang ang password.

---

# Lesson 06 — JSON Web Tokens (JWT)

Ang JWT ay isang token format na ginagamit para magdala ng claims o impormasyon tungkol sa authentication.

Kapag successful ang login, puwedeng mag-issue ang server ng JWT.

### Install jsonwebtoken

```bash
npm install jsonwebtoken
```

### Import JWT

```javascript
const jwt = require("jsonwebtoken");
```

### Create a JWT

```javascript
const token = jwt.sign(
    {
        id: user.id,
        role: user.role
    },
    process.env.JWT_SECRET,
    {
        expiresIn: "15m"
    }
);
```

Explanation:

- `id` — user ID.
- `role` — user role.
- `process.env.JWT_SECRET` — secret key na ginagamit para pumirma ng token.
- `expiresIn` — expiration time.

### Verify a JWT

```javascript
const decoded = jwt.verify(
    token,
    process.env.JWT_SECRET
);

console.log(decoded);
```

Ang `jwt.verify()` ay nagche-check kung valid ang signature at expiration ng token.

### Important JWT concepts

Ang JWT ay karaniwang may tatlong parts:

```text
HEADER.PAYLOAD.SIGNATURE
```

1. Header — token type at signing algorithm.
2. Payload — claims o information.
3. Signature — ginagamit para ma-verify na hindi nabago ang token.

**Important:** Ang JWT payload ay usually encoded, hindi encrypted. Huwag maglagay ng password, password hash, o sensitive personal information sa payload.

---

# Lesson 07 — Access Tokens

Ang Access Token ay credential na ginagamit para ma-access ang protected API routes.

Example:

```http
GET /api/students
Authorization: Bearer your-access-token
```

Ang `Bearer` ay authentication scheme na nagpapahiwatig na may kasamang token ang request.

### Access Token Flow

1. User logs in.
2. Server validates credentials.
3. Server creates an access token.
4. Client sends the token with future requests.
5. Server verifies the token.
6. Server allows or rejects the request.

### Example response

```json
{
    "message": "Login successful",
    "accessToken": "your-access-token"
}
```

### Why short expiration?

Mas magandang relatively short-lived ang access token, halimbawa 15 minutes, para limitado ang panahon na magagamit ito kapag na-expose.

Para hindi kailangang mag-login ulit agad ang user, puwede tayong gumamit ng refresh token.

---

# Lesson 08 — Refresh Tokens

Ang Refresh Token ay credential na ginagamit para humingi ng bagong access token kapag expired na ang current access token.

### Difference

| Access Token | Refresh Token |
|---|---|
| Used to access protected routes | Used to request a new access token |
| Shorter lifetime | Longer lifetime |
| Sent with API requests | Sent only to the refresh endpoint |
| More frequently replaced | Must be carefully protected and revocable |

### Refresh Token Flow

1. User logs in.
2. Server issues an access token and refresh token.
3. Access token expires.
4. Client sends the refresh token to the refresh endpoint.
5. Server validates the refresh token.
6. Server issues a new access token.

### Example

```http
POST /api/auth/refresh
```

Example response:

```json
{
    "accessToken": "new-access-token"
}
```

### Important security practices

- Store refresh tokens securely.
- Use refresh-token rotation.
- Revoke old refresh tokens when they are rotated.
- Support revocation when a user logs out.
- Never accept an expired or invalid refresh token.
- For browser apps, consider `HttpOnly`, `Secure`, and appropriate `SameSite` cookie settings.

For a production system, use a server-side refresh-token record so sessions can be revoked.

---

# Lesson 09 — Authentication Middleware

Ang Authentication Middleware ay middleware na nagche-check kung authenticated ang user bago siya payagang mag-access ng protected route.

### Step 1: Create authMiddleware.js

```javascript
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
        return res.status(401).json({
            message: "Access token required"
        });
    }

    const token = authHeader.split(" ")[1];

    try {
        const decoded = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        req.user = decoded;

        next();

    } catch (error) {
        return res.status(401).json({
            message: "Invalid or expired token"
        });
    }
}

module.exports = authenticateToken;
```

### Explanation

`req.headers.authorization`

Kinukuha nito ang Authorization header.

`jwt.verify()`

Tinitingnan kung valid ang token.

`req.user = decoded`

Ini-store ang verified token claims sa request object para magamit ng susunod na middleware o route.

`next()`

Pinapasa ang request sa next middleware o route handler.

### Step 2: Protect a route

```javascript
const authenticateToken = require("./middleware/authMiddleware");

app.get(
    "/api/profile",
    authenticateToken,
    (req, res) => {
        res.json({
            message: "Welcome to your profile",
            user: req.user
        });
    }
);
```

Kapag walang valid token, hindi makaka-access ang user sa route.

---

# Lesson 10 — Role-Based Access Control (RBAC)

Ang RBAC ay authorization system kung saan nakadepende ang permissions sa role ng user.

Example roles:

| Role | Permissions |
|---|---|
| Admin | Manage users and students |
| Teacher | View and update student records |
| Student | View permitted student information |

### Step 1: Create role middleware

Create `roleMiddleware.js`:

```javascript
function authorizeRoles(...allowedRoles) {
    return (req, res, next) => {
        if (!req.user) {
            return res.status(401).json({
                message: "Authentication required"
            });
        }

        if (!allowedRoles.includes(req.user.role)) {
            return res.status(403).json({
                message: "You do not have permission"
            });
        }

        next();
    };
}

module.exports = authorizeRoles;
```

### Step 2: Use role middleware

```javascript
const authenticateToken = require("./middleware/authMiddleware");
const authorizeRoles = require("./middleware/roleMiddleware");

app.delete(
    "/api/students/:id",
    authenticateToken,
    authorizeRoles("admin"),
    (req, res) => {
        res.json({
            message: "Student deleted successfully"
        });
    }
);
```

### Understand the flow

```text
Request
   |
   v
Authentication Middleware
   |
   v
Is token valid?
   |
   v
Role Middleware
   |
   v
Is user an admin?
   |
   v
Route Handler
```

### 401 vs 403

| Status | Meaning |
|---|---|
| 401 Unauthorized | Missing or invalid authentication |
| 403 Forbidden | Authenticated, but not allowed to perform the action |

Note: Ang role sa token ay dapat manggaling sa trusted server-side data. Kapag nagbago ang role ng user, isipin kung paano maa-update o ma-i-invalidate ang existing tokens.

---

# Lesson 11 — Logout

Ang Logout ay proseso ng pagtatapos ng authenticated session.

Sa stateless JWT system, hindi automatic na nawawala ang isang access token kapag nag-logout ang user.

Kaya kailangan natin ng token/session management.

### Simple logout flow

1. User requests logout.
2. Server revokes the refresh token or session.
3. Client deletes its stored authentication credentials.
4. Client can no longer refresh the session.

### Example logout route

```javascript
app.post("/api/auth/logout", async (req, res) => {
    try {
        // Revoke the user's refresh token in the database.
        // Clear the refresh-token cookie if one is used.

        res.json({
            message: "Logged out successfully"
        });

    } catch (error) {
        res.status(500).json({
            message: "Logout failed"
        });
    }
});
```

Placeholder pa ang revocation logic. Kailangan natin ng refresh-token storage para magkaroon ng server-side logout.

### Important

Kung hindi pa expired ang isang access token, maaari pa rin itong maging valid kahit nag-logout ang user.

Possible solutions:
- Short-lived access tokens.
- Refresh-token revocation.
- Server-side session management.
- Token denylist kung kailangan ng immediate access-token revocation.

---

# Lesson 12 — Password Reset

Ang Password Reset ay proseso kung saan maaaring mag-set ng bagong password ang user kapag nakalimutan niya ang current password.

### Password Reset Flow

1. User submits their registered email.
2. Server responds with a generic message.
3. Server generates a cryptographically secure, single-use reset token.
4. Server stores only a hash of the reset token with an expiration time.
5. Server sends the reset link through a verified email-delivery service.
6. User submits the token and new password.
7. Server verifies the token and expiration.
8. Server hashes the new password.
9. Server updates the password and invalidates the reset token.

### Example database table

```sql
CREATE TABLE password_resets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    token_hash VARCHAR(255) NOT NULL,
    expires_at DATETIME NOT NULL,
    used_at DATETIME NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### Generate a secure reset token

Node.js has a built-in `crypto` module:

```javascript
const crypto = require("crypto");

const resetToken = crypto
    .randomBytes(32)
    .toString("hex");
```

Create a hash before storing it:

```javascript
const tokenHash = crypto
    .createHash("sha256")
    .update(resetToken)
    .digest("hex");
```

The original token is sent to the user through a trusted email service. The database stores the hash.

### Reset token requirements

- Single-use only.
- Has a short expiration.
- Stored as a hash.
- Invalidated after successful use.
- Does not reveal whether an email address is registered.
- Rate-limited to prevent abuse.

### Example password update

After validating the reset token:

```javascript
const hashedPassword = await bcrypt.hash(newPassword, 12);

await db.execute(
    "UPDATE users SET password = ? WHERE id = ?",
    [hashedPassword, userId]
);
```

After the password changes, invalidate outstanding reset tokens and consider revoking existing refresh-token sessions.

---

# Final Project — Student Management API with Authentication

Now pagsasamahin natin ang lessons sa isang project.

## Project Features

- User registration
- User login
- Password hashing using bcrypt
- JWT access tokens
- Refresh-token management
- Authentication middleware
- Role-based access control
- Protected student routes
- Logout
- Password reset

## Suggested Folder Structure

```text
student-management-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   └── authController.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── roleMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   └── studentRoutes.js
│
├── services/
│   └── tokenService.js
│
├── .env
├── .gitignore
├── package.json
└── server.js
```

## Step 1: Install packages

```bash
npm install express mysql2 bcrypt jsonwebtoken dotenv
```

## Step 2: Configure environment variables

Create `.env`:

```env
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_db

JWT_SECRET=use_a_long_random_secret_here
```

Use a strong, randomly generated secret in your local environment. Never commit `.env` to Git.

Create `.gitignore`:

```text
node_modules/
.env
```

## Step 3: Create authController.js

```javascript
const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
const db = require("../config/db");

async function register(req, res) {
    try {
        const { name, email, password } = req.body;

        if (!name || !email || !password) {
            return res.status(400).json({
                message: "All fields are required"
            });
        }

        if (password.length < 12) {
            return res.status(400).json({
                message: "Password must be at least 12 characters"
            });
        }

        const [existingUsers] = await db.execute(
            "SELECT id FROM users WHERE email = ?",
            [email]
        );

        if (existingUsers.length > 0) {
            return res.status(409).json({
                message: "Unable to register with those details"
            });
        }

        const hashedPassword = await bcrypt.hash(password, 12);

        await db.execute(
            `INSERT INTO users (name, email, password, role)
             VALUES (?, ?, ?, 'student')`,
            [name, email, hashedPassword]
        );

        res.status(201).json({
            message: "Account created successfully"
        });

    } catch (error) {
        if (error.code === "ER_DUP_ENTRY") {
            return res.status(409).json({
                message: "Unable to register with those details"
            });
        }

        console.error(error);

        res.status(500).json({
            message: "Internal server error"
        });
    }
}

async function login(req, res) {
    try {
        const { email, password } = req.body;

        if (!email || !password) {
            return res.status(400).json({
                message: "Email and password are required"
            });
        }

        const [users] = await db.execute(
            "SELECT id, name, email, password, role FROM users WHERE email = ?",
            [email]
        );

        if (users.length === 0) {
            return res.status(401).json({
                message: "Invalid email or password"
            });
        }

        const user = users[0];

        const isMatch = await bcrypt.compare(
            password,
            user.password
        );

        if (!isMatch) {
            return res.status(401).json({
                message: "Invalid email or password"
            });
        }

        const accessToken = jwt.sign(
            {
                id: user.id,
                role: user.role
            },
            process.env.JWT_SECRET,
            {
                expiresIn: "15m"
            }
        );

        res.json({
            message: "Login successful",
            accessToken,
            user: {
                id: user.id,
                name: user.name,
                email: user.email,
                role: user.role
            }
        });

    } catch (error) {
        console.error(error);

        res.status(500).json({
            message: "Internal server error"
        });
    }
}

module.exports = {
    register,
    login
};
```

For a real production login system, add login rate limiting, carefully designed refresh-token handling, and additional validation.

## Step 4: Create authRoutes.js

```javascript
const express = require("express");

const router = express.Router();

const {
    register,
    login
} = require("../controllers/authController");

router.post("/register", register);
router.post("/login", login);

module.exports = router;
```

## Step 5: Create authMiddleware.js

```javascript
const jwt = require("jsonwebtoken");

function authenticateToken(req, res, next) {
    const authHeader = req.headers.authorization;

    if (!authHeader || !authHeader.startsWith("Bearer ")) {
        return res.status(401).json({
            message: "Access token required"
        });
    }

    const token = authHeader.split(" ")[1];

    try {
        const decoded = jwt.verify(
            token,
            process.env.JWT_SECRET
        );

        req.user = decoded;

        next();

    } catch (error) {
        return res.status(401).json({
            message: "Invalid or expired token"
        });
    }
}

module.exports = authenticateToken;
```

## Step 6: Create roleMiddleware.js

```javascript
function authorizeRoles(...allowedRoles) {
    return (req, res, next) => {
        if (!req.user) {
            return res.status(401).json({
                message: "Authentication required"
            });
        }

        if (!allowedRoles.includes(req.user.role)) {
            return res.status(403).json({
                message: "Forbidden"
            });
        }

        next();
    };
}

module.exports = authorizeRoles;
```

## Step 7: Protect student routes

Create `studentRoutes.js`:

```javascript
const express = require("express");
const router = express.Router();

const authenticateToken = require("../middleware/authMiddleware");
const authorizeRoles = require("../middleware/roleMiddleware");

router.get(
    "/",
    authenticateToken,
    async (req, res) => {
        res.json({
            message: "You can access the student records",
            user: req.user
        });
    }
);

router.delete(
    "/:id",
    authenticateToken,
    authorizeRoles("admin"),
    async (req, res) => {
        res.json({
            message: "Only admins can delete student records"
        });
    }
);

module.exports = router;
```

## Step 8: Create server.js

```javascript
require("dotenv").config();

const express = require("express");

const authRoutes = require("./routes/authRoutes");
const studentRoutes = require("./routes/studentRoutes");

const app = express();

app.use(express.json());

app.use("/api/auth", authRoutes);
app.use("/api/students", studentRoutes);

app.use((err, req, res, next) => {
    console.error(err);

    res.status(500).json({
        message: "Internal server error"
    });
});

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

Make sure your `config/db.js` exports the MySQL promise pool from Phase 11.

## Step 9: Test the API

Use Postman or another API client.

### Register

```http
POST http://localhost:3000/api/auth/register
```

Body:

```json
{
    "name": "Juan Dela Cruz",
    "email": "juan@example.com",
    "password": "a-long-example-password"
}
```

### Login

```http
POST http://localhost:3000/api/auth/login
```

Body:

```json
{
    "email": "juan@example.com",
    "password": "a-long-example-password"
}
```

Copy the returned access token.

### Access protected route

```http
GET http://localhost:3000/api/students
```

Header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

### Test admin-only route

```http
DELETE http://localhost:3000/api/students/1
```

A normal student account should receive `403 Forbidden`.

For testing the admin role, create an admin account through a trusted administrative process. Huwag hayaang pumili ang public registration request ng sarili nitong `admin` role.

---

# Security Checklist

Before considering an authentication system ready for real users, check these:

- [ ] Passwords are hashed with bcrypt or another suitable password-hashing algorithm.
- [ ] Passwords and hashes are never returned in API responses.
- [ ] SQL queries use prepared statements.
- [ ] JWT secrets are stored outside source code.
- [ ] JWT payloads do not contain sensitive information.
- [ ] Access tokens expire.
- [ ] Refresh tokens are securely stored, rotated, and revocable.
- [ ] Protected routes verify tokens.
- [ ] Admin-only routes check roles.
- [ ] Registration and login have rate limits.
- [ ] Password reset tokens are single-use and expire.
- [ ] Logout revokes the relevant session or refresh token.
- [ ] Production requests use HTTPS.
- [ ] Input validation and error handling are implemented.

**Important:** Ang Final Project code ay learning foundation, hindi pa complete production authentication system. Hindi pa nito ini-implement ang refresh-token storage and rotation, password-reset email delivery, logout revocation, at rate limiting. Idadagdag natin ang mga iyon bilang separate features bago gamitin sa real users.

---

# Practice Exercises

### Exercise 1 — Registration

Create a registration route that:
- Accepts name, email, and password.
- Checks required fields.
- Checks if email already exists.
- Hashes the password.
- Saves the user to MySQL.

### Exercise 2 — Login

Create a login route that:
- Searches for the email.
- Compares the password using bcrypt.
- Returns an access token.
- Uses the same generic error message for invalid credentials.

### Exercise 3 — Authentication Middleware

Create a protected `/api/profile` route.

Expected behavior:
- No token = 401
- Invalid token = 401
- Valid token = 200

### Exercise 4 — Role-Based Access Control

Create these permissions:

| Role | View Students | Delete Students |
|---|---|---|
| Admin | Yes | Yes |
| Teacher | Yes | No |
| Student | Yes, permitted records only | No |

### Exercise 5 — Password Reset

Design a password reset flow that:
- Generates a secure random token.
- Stores only the token hash.
- Uses an expiration time.
- Allows the token to be used only once.

---

# Phase 12 Summary

| Lesson | Topic | What You Learned |
|---|---|---|
| 01 | Authentication vs Authorization | Identity vs permissions |
| 02 | User Registration | Creating accounts |
| 03 | User Login | Verifying credentials |
| 04 | Password Hashing | Secure password storage |
| 05 | bcrypt | Hashing and comparing passwords |
| 06 | JWT | Creating and verifying tokens |
| 07 | Access Tokens | Accessing protected routes |
| 08 | Refresh Tokens | Renewing access |
| 09 | Authentication Middleware | Protecting routes |
| 10 | RBAC | Managing user permissions |
| 11 | Logout | Ending authenticated sessions |
| 12 | Password Reset | Recovering accounts securely |

## Next Phase — Phase 13: Security and Best Practices

Suggested lessons:

1. Input Validation
2. Input Sanitization
3. SQL Injection Prevention Review
4. Cross-Site Scripting (XSS)
5. Cross-Site Request Forgery (CSRF)
6. CORS Configuration
7. Rate Limiting
8. Helmet.js
9. Secure HTTP Headers
10. Environment Variables and Secrets
11. Error Handling and Information Disclosure
12. API Security Best Practices

