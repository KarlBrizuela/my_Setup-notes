# Bonus Phase — Advanced Backend Security

## Lesson 01 — Input Validation

### 1. What is Input Validation?

Ang **input validation** ay proseso ng pag-check kung valid at tama ang data na ipinapadala ng user bago ito gamitin ng application.

Halimbawa, may registration endpoint ka:

```http
POST /api/users
```

Request body:

```json
{
    "name": "Karl",
    "email": "karl@example.com",
    "age": 17
}
```

Dapat i-check ng backend kung:

- May pangalan ba?
- Valid ba ang email?
- Number ba ang age?
- Pasok ba sa allowed range ang age?

Huwag basta magtiwala sa frontend validation. Puwedeng direktang magpadala ng request ang isang user sa API mo.

### 2. Why is Input Validation Important?

Nakakatulong ito para maiwasan ang:

- Invalid database records
- Unexpected application errors
- Invalid data types
- Missing required fields
- Unexpected input values

### 3. Manual Validation

```javascript
app.post("/api/users", (req, res) => {
    const { name, email, age } = req.body;

    if (!name || !email || age === undefined) {
        return res.status(400).json({
            message: "All fields are required"
        });
    }

    if (typeof name !== "string") {
        return res.status(400).json({
            message: "Name must be a string"
        });
    }

    if (typeof age !== "number" || age < 1 || age > 120) {
        return res.status(400).json({
            message: "Invalid age"
        });
    }

    res.status(201).json({
        message: "User data is valid"
    });
});
```

### 4. Using express-validator

Install:

```bash
npm install express-validator
```

Example:

```javascript
const { body, validationResult } = require("express-validator");

app.post(
    "/api/users",

    [
        body("name")
            .trim()
            .notEmpty()
            .withMessage("Name is required"),

        body("email")
            .isEmail()
            .withMessage("Invalid email"),

        body("age")
            .isInt({ min: 1, max: 120 })
            .withMessage("Invalid age")
    ],

    (req, res) => {
        const errors = validationResult(req);

        if (!errors.isEmpty()) {
            return res.status(400).json({
                errors: errors.array()
            });
        }

        res.status(201).json({
            message: "User created"
        });
    }
);
```

**Remember:** Validation should happen on the backend, kahit may validation na ang frontend.

---

## Lesson 02 — Input Sanitization

### 1. What is Input Sanitization?

Ang **input sanitization** ay proseso ng pag-normalize o pagbabago ng input para maging safe at consistent ito ayon sa requirements ng application.

Example:

Input:

```text
"  Karl  "
```

After trimming:

```text
"Karl"
```

Example:

```javascript
const name = req.body.name.trim();
```

### 2. Validation vs Sanitization

| Validation | Sanitization |
|---|---|
| Chine-check kung valid ang input | Inaayos o ino-normalize ang input |
| Tinatanggap o tinatanggihan ang value | Maaaring baguhin ang value |
| Example: valid email | Example: trim whitespace |

### 3. Using express-validator

```javascript
body("name")
    .trim()
    .notEmpty()
```

Ang `.trim()` ay nag-aalis ng whitespace sa simula at dulo.

Para sa email:

```javascript
body("email")
    .trim()
    .isEmail()
    .normalizeEmail()
```

### 4. Important Sanitization Rules

- Huwag basta magtanggal ng characters nang walang malinaw na requirement.
- Huwag baguhin ang passwords gamit ang arbitrary sanitization.
- Gumamit ng context-appropriate output encoding kapag ipinapakita ang user content sa browser.
- Huwag ituring ang sanitization bilang kapalit ng parameterized SQL queries.

**Important:** Hindi lahat ng input ay dapat i-sanitize sa parehong paraan. Halimbawa, puwedeng valid ang special characters sa pangalan o password depende sa application requirements.

---

## Lesson 03 — SQL Injection Prevention Review

### 1. What is SQL Injection?

Ang **SQL Injection** ay vulnerability kung saan ang untrusted user input ay nagiging bahagi ng SQL command sa paraang maaaring magbago sa intended query.

Example ng unsafe code:

```javascript
const sql =
    `SELECT * FROM users WHERE email = '${email}'`;

const [users] = await db.query(sql);
```

Bakit unsafe?

Dahil direktang isinasama ang user input sa SQL string.

### 2. Use Prepared Statements

Sa `mysql2`, gumamit ng placeholders:

```javascript
const [users] = await db.execute(
    "SELECT * FROM users WHERE email = ?",
    [email]
);
```

Ang `?` ay placeholder para sa value.

Hiwalay na ipinapasa ang user input sa query execution.

### 3. Never Trust User Input

Kahit validated ang input, gumamit pa rin ng prepared statements.

Ang validation at prepared statements ay magkaibang security layers.

### 4. Dynamic SQL Identifiers

Hindi lahat ng SQL parts ay puwedeng palitan ng `?`.

Halimbawa, ang column name sa `ORDER BY` ay dapat manggaling sa allowlist.

```javascript
const allowedSortColumns = ["name", "email", "created_at"];

const sortBy = allowedSortColumns.includes(req.query.sort)
    ? req.query.sort
    : "name";

const [users] = await db.query(
    `SELECT * FROM users ORDER BY ${sortBy}`
);
```

Safe ang approach na ito dahil ang interpolated identifier ay pinili lamang mula sa trusted allowlist.

---

## Lesson 04 — Cross-Site Scripting (XSS)

### 1. What is XSS?

Ang **Cross-Site Scripting (XSS)** ay vulnerability kung saan naipapakita o nae-execute sa browser ang attacker-controlled content bilang active script.

Halimbawa, may application kang nagpapakita ng comments mula sa users.

Kung mali ang pag-render ng comments, maaaring ma-interpret ang content bilang HTML o JavaScript sa halip na plain text.

### 2. Types of XSS

**Stored XSS**

Ang malicious content ay nai-store sa database at ipinapakita sa ibang users.

**Reflected XSS**

Ang untrusted input ay ibinabalik sa response ng server at hindi ligtas na ipinapakita ng browser.

**DOM-based XSS**

Ang vulnerable client-side JavaScript ang naglalagay ng untrusted content sa page sa unsafe manner.

### 3. How to Prevent XSS

**Use output encoding**

Kung plain text ang content, dapat plain text din itong i-render ng frontend framework.

**Avoid unsafe HTML rendering**

Sa browser JavaScript, mag-ingat sa paggamit ng:

```javascript
element.innerHTML = userInput;
```

Mas ligtas para sa plain text:

```javascript
element.textContent = userInput;
```

**Use Content Security Policy (CSP)**

Puwedeng makatulong ang CSP na limitahan ang sources ng scripts at iba pang resources.

**Sanitize HTML when HTML is intentionally allowed**

Kung kailangan talaga ng rich text o HTML content, gumamit ng trusted HTML sanitizer at restrictive allowlist.

### 4. Important Reminder

Hindi sapat na tanggalin lang ang `<script>` tag. Maraming uri ng unsafe HTML at JavaScript contexts.

Ang tamang prevention ay nakadepende sa kung saan at paano ginagamit ang data.

---

## Lesson 05 — Cross-Site Request Forgery (CSRF)

### 1. What is CSRF?

Ang **Cross-Site Request Forgery (CSRF)** ay attack kung saan nalilinlang ang browser ng isang authenticated user para magpadala ng unwanted request sa isang website kung saan naka-login ang user.

Mas relevant ito sa applications na gumagamit ng automatically attached browser cookies para sa authentication.

### 2. Example Scenario

May user na naka-login sa isang website.

May ibang website na sumusubok mag-trigger ng request sa unang website gamit ang browser ng user.

Kung walang tamang CSRF protection, maaaring tanggapin ng server ang unwanted request.

### 3. CSRF Prevention

Common defenses:

- CSRF tokens
- SameSite cookie configuration
- Origin/Referer validation where appropriate
- Secure cookie settings
- Avoiding state-changing GET requests

### 4. Cookie Security

Example:

```javascript
res.cookie("session", sessionToken, {
    httpOnly: true,
    secure: true,
    sameSite: "lax"
});
```

Explanation:

- `httpOnly` — Hindi mababasa ng normal client-side JavaScript ang cookie.
- `secure` — Ipapadala lang ang cookie over HTTPS.
- `sameSite` — Tumutulong limitahan ang cross-site cookie sending.

Ang `SameSite` setting ay defense-in-depth at hindi laging kapalit ng CSRF token.

### 5. CSRF vs XSS

| XSS | CSRF |
|---|---|
| Attacker-controlled content executes in a page context | Browser is tricked into sending an unwanted request |
| Focuses on unsafe content execution | Focuses on unwanted authenticated actions |
| Output encoding and CSP help prevent it | CSRF tokens and cookie policies help prevent it |

---

## Lesson 06 — CORS Configuration

### 1. What is CORS?

Ang **Cross-Origin Resource Sharing (CORS)** ay browser security mechanism na kumokontrol kung aling origins ang puwedeng mag-access ng resources mula sa server.

Example:

Frontend:

```text
https://myfrontend.com
```

Backend:

```text
https://api.mybackend.com
```

Magkaiba ang origins nila kaya maaaring kailanganin ang CORS configuration.

### 2. Install CORS

```bash
npm install cors
```

### 3. Basic Configuration

```javascript
const cors = require("cors");

app.use(cors({
    origin: "https://myfrontend.com"
}));
```

Ibig sabihin, pinapayagan ang browser requests mula sa specified frontend origin.

### 4. Multiple Allowed Origins

```javascript
const allowedOrigins = [
    "https://myfrontend.com",
    "https://admin.myfrontend.com"
];

app.use(cors({
    origin: allowedOrigins
}));
```

Sa real application, puwede kang gumamit ng callback para i-check ang origin laban sa allowlist.

### 5. Credentials

Kung gumagamit ng cookies:

```javascript
app.use(cors({
    origin: "https://myfrontend.com",
    credentials: true
}));
```

Hindi puwedeng gumamit ng wildcard origin (`*`) kasama ng credentialed browser requests.

**Important:** Ang CORS ay hindi authentication o authorization. Hindi nito pinipigilan ang lahat ng direct HTTP requests mula sa ibang clients.

---

## Lesson 07 — Rate Limiting

### 1. What is Rate Limiting?

Ang **rate limiting** ay technique na naglilimita kung ilang requests ang puwedeng gawin ng client sa loob ng isang time period.

Nakakatulong ito laban sa:

- Request abuse
- Excessive traffic
- Automated login attempts
- Unnecessary server load

### 2. Install express-rate-limit

```bash
npm install express-rate-limit
```

### 3. Basic Rate Limiting

```javascript
const rateLimit = require("express-rate-limit");

const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100,
    message: {
        message: "Too many requests. Try again later."
    }
});

app.use("/api", apiLimiter);
```

Explanation:

- `windowMs` — 15-minute time window.
- `limit` — Maximum 100 requests per client within the configured window.
- `message` — Response kapag naabot ang limit.

### 4. Login Rate Limiting

Puwede kang gumawa ng stricter limiter para sa login endpoint.

```javascript
const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 5,
    message: {
        message: "Too many login attempts"
    }
});

app.use("/api/auth/login", loginLimiter);
```

Ang limits dito ay examples lamang. I-adjust ang mga ito base sa application at expected traffic.

### 5. Production Considerations

Ang default in-memory store ay hindi shared sa maraming server instances.

Kung multiple instances ang backend mo, gumamit ng shared rate-limit store para consistent ang limits.

I-configure rin nang tama ang trusted proxy settings para hindi madaling ma-bypass ang IP-based limits.

---

## Lesson 08 — Helmet.js

### 1. What is Helmet?

Ang **Helmet.js** ay Express middleware na nagse-set ng HTTP response headers para makatulong protektahan ang application laban sa ilang common web vulnerabilities.

### 2. Install Helmet

```bash
npm install helmet
```

### 3. Basic Usage

```javascript
const helmet = require("helmet");

app.use(helmet());
```

Simple lang ang implementation, pero maraming security headers ang kino-configure nito.

### 4. What Does Helmet Help With?

Depende sa configuration at headers:

- Content Security Policy
- MIME type sniffing protection
- Clickjacking-related protections
- Referrer policy
- Other browser security policies

### 5. Custom Helmet Configuration

Example:

```javascript
app.use(
    helmet({
        contentSecurityPolicy: {
            directives: {
                defaultSrc: ["'self'"],
                scriptSrc: ["'self'"],
                objectSrc: ["'none'"]
            }
        }
    })
);
```

Ang CSP configuration ay dapat i-test kasama ng actual frontend mo dahil maaaring ma-block ang legitimate scripts, styles, o resources kapag masyadong restrictive.

---

## Lesson 09 — Secure HTTP Headers

### 1. What are HTTP Security Headers?

Ang HTTP security headers ay response headers na nagbibigay ng security-related instructions sa browsers.

### 2. Common Security Headers

| Header | Purpose |
|---|---|
| Content-Security-Policy | Controls permitted resource sources |
| Strict-Transport-Security | Tells browsers to use HTTPS |
| X-Content-Type-Options | Helps prevent MIME sniffing |
| Referrer-Policy | Controls referrer information |
| X-Frame-Options | Controls framing behavior in supporting browsers |
| Permissions-Policy | Controls access to selected browser features |

### 3. Example Response Headers

```http
Content-Security-Policy: default-src 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
X-Frame-Options: DENY
```

### 4. Use Helmet

Sa halip na manually i-set ang bawat header, puwede mong gamitin ang Helmet.

```javascript
const helmet = require("helmet");

app.use(helmet());
```

I-review ang headers na kailangan ng application mo at huwag basta mag-copy ng configuration nang hindi sinusubukan ang behavior nito.

---

## Lesson 10 — Environment Variables and Secrets

### 1. What are Secrets?

Ang secrets ay confidential values na ginagamit ng application.

Examples:

- Database passwords
- JWT signing keys
- API keys
- Private service credentials

### 2. Never Hardcode Secrets

Bad:

```javascript
const JWT_SECRET = "my-secret-password";
```

Better:

```javascript
const JWT_SECRET = process.env.JWT_SECRET;
```

### 3. Using dotenv

```javascript
require("dotenv").config();

const JWT_SECRET = process.env.JWT_SECRET;

if (!JWT_SECRET) {
    throw new Error("JWT_SECRET is required");
}
```

### 4. Production Secret Management

Sa production:

- Gamitin ang environment-variable settings o secret manager ng hosting provider.
- Gumamit ng unique secrets per environment.
- Limitahan kung sino ang may access.
- Palitan o i-revoke ang exposed secrets.
- Huwag i-print ang secrets sa logs.
- Huwag i-commit ang `.env`.

### 5. Example `.gitignore`

```gitignore
node_modules/
.env
.env.*
!.env.example
```

Ang `.env.example` ay puwedeng maglaman ng variable names at placeholder values, pero hindi actual credentials.

Example:

```env
PORT=
DB_HOST=
DB_USER=
DB_PASSWORD=
DB_NAME=
JWT_SECRET=
```

---

## Lesson 11 — Error Handling and Information Disclosure

### 1. What is Information Disclosure?

Ang information disclosure ay nangyayari kapag naibibigay ng application ang information na hindi dapat makita ng client.

Examples:

- Database credentials
- JWT secrets
- Internal file paths
- Stack traces
- Database query details
- Private user information

### 2. Unsafe Error Response

```javascript
app.get("/api/test", (req, res) => {
    try {
        throw new Error("Database connection failed");
    } catch (error) {
        res.status(500).json({
            error: error.stack
        });
    }
});
```

Bakit unsafe?

Dahil maaaring ma-expose ang internal implementation details ng application.

### 3. Better Error Handling

```javascript
app.get("/api/test", (req, res, next) => {
    try {
        throw new Error("Database connection failed");
    } catch (error) {
        next(error);
    }
});
```

Centralized error handler:

```javascript
app.use((err, req, res, next) => {
    console.error(err);

    res.status(500).json({
        message: "Internal server error"
    });
});
```

### 4. Development vs Production Errors

Development:

Puwedeng gumamit ng detailed logs para sa debugging.

Production:

Magbigay ng generic error response sa client at panatilihin ang detailed diagnostic information sa protected server logs.

### 5. Never Expose These

```text
Database passwords
JWT secrets
Private API keys
Stack traces
Internal server paths
Sensitive personal data
```

---

## Lesson 12 — API Security Best Practices

Ito ang summary ng security principles na dapat mong sundin sa Node.js backend.

### 1. Validate All Inputs

I-check ang request body, query parameters, at route parameters.

### 2. Use Prepared Statements

Huwag direktang pagsamahin ang user input at SQL strings.

### 3. Secure Passwords

Gumamit ng bcrypt o ibang suitable password-hashing algorithm. Huwag mag-store ng plain-text passwords.

### 4. Protect Authentication

- Gumamit ng secure token/session handling.
- I-verify ang access tokens.
- Gumamit ng authorization middleware.
- Huwag ilagay ang sensitive information sa JWT payload.

### 5. Configure CORS Properly

Payagan lamang ang intended frontend origins kung iyon ang requirement ng application.

### 6. Add Rate Limiting

Maglagay ng reasonable limits, lalo na sa sensitive endpoints tulad ng login at password reset.

### 7. Use Helmet

I-configure ang HTTP security headers at CSP base sa application requirements.

### 8. Use HTTPS

Protektahan ang data habang ipinapadala ito sa network.

### 9. Protect Environment Variables

Huwag i-commit ang secrets at huwag i-expose ang mga ito sa logs o API responses.

### 10. Handle Errors Safely

Gumamit ng centralized error handling at generic production error messages.

### 11. Keep Dependencies Updated

```bash
npm outdated
npm audit
```

Review security advisories at test updates bago i-deploy.

### 12. Apply Least Privilege

Bigyan lamang ng permissions ang users at services na kailangan nila.

---

# Final Project — Secure Student Management API

## Project Requirements

Gumawa ng Express.js API na may:

- User registration and login
- Password hashing
- JWT authentication
- Role-based authorization
- Input validation
- Input sanitization where appropriate
- Prepared SQL statements
- CORS allowlist
- Rate limiting
- Helmet
- Centralized error handling
- Secure environment variables
- Automated security-related tests

## Suggested Folder Structure

```text
student-api/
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
│   └── errorMiddleware.js
│
├── routes/
│   ├── authRoutes.js
│   └── studentRoutes.js
│
├── validators/
│   ├── authValidator.js
│   └── studentValidator.js
│
├── tests/
│
├── app.js
├── server.js
├── .env
├── .env.example
├── .gitignore
└── package.json
```

## Example: Secure Express Application Setup

```javascript
require("dotenv").config();

const express = require("express");
const helmet = require("helmet");
const cors = require("cors");
const rateLimit = require("express-rate-limit");

const app = express();

const allowedOrigins = [
    "https://myfrontend.com"
];

app.use(helmet());

app.use(cors({
    origin: allowedOrigins
}));

app.use(express.json({
    limit: "10kb"
}));

const apiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100
});

app.use("/api", apiLimiter);

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "OK"
    });
});

// Add your API routes here.

// 404 handler
app.use((req, res) => {
    res.status(404).json({
        message: "Route not found"
    });
});

// Centralized error handler
app.use((err, req, res, next) => {
    console.error(err);

    res.status(500).json({
        message: "Internal server error"
    });
});

module.exports = app;
```

**Important:** Starter configuration lamang ito. Idagdag ang actual authentication, validation, authorization, database logic, at tests. Ang CORS allowlist ay kailangang palitan ayon sa tunay mong frontend domain. Kung cookie-based authentication ang gagamitin, kailangan ding pag-aralan at i-configure ang CSRF protection.

---

# Bonus Phase Exercises

### Beginner

1. Ano ang difference ng input validation at sanitization?
2. Ano ang SQL Injection?
3. Ano ang XSS?
4. Ano ang CSRF?
5. Ano ang purpose ng CORS?

### Intermediate

6. Gumawa ng registration endpoint na may validation.
7. Gumamit ng prepared statements sa MySQL queries.
8. I-configure ang Helmet sa Express.
9. Gumawa ng rate limiter para sa login endpoint.
10. Gumawa ng centralized error handler na hindi naglalabas ng stack trace sa client.

### Advanced

11. I-configure ang CSP para sa frontend at backend setup mo.
12. Magpatupad ng CSRF protection para sa cookie-based authentication.
13. Gumawa ng production-ready CORS allowlist.
14. Gumawa ng secure secrets-management workflow.
15. I-review at i-test ang security ng buong Student Management API.

---

# Final Security Checklist

- [ ] Lahat ng user inputs ay validated.
- [ ] Ang sanitization ay appropriate sa data context.
- [ ] Gumagamit ng prepared statements.
- [ ] May XSS prevention sa frontend rendering.
- [ ] May CSRF protection kung kailangan ng authentication design.
- [ ] Tama ang CORS configuration.
- [ ] May rate limiting.
- [ ] Naka-enable at na-configure ang Helmet.
- [ ] May appropriate HTTP security headers.
- [ ] Walang hardcoded secrets.
- [ ] Walang sensitive information sa error responses.
- [ ] Secure ang authentication at authorization.
- [ ] Updated at reviewed ang dependencies.
- [ ] HTTPS ang ginagamit sa production.

**Congratulations!** Natapos mo na rin ang Advanced Backend Security Bonus Phase. Ang susunod mong objective ay gamitin ang mga concepts na ito sa isang actual project at siguraduhing hindi lang functional ang backend mo, kundi secure rin.