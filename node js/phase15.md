# Phase 15 — Deployment and Production

## Lesson 01 — Development vs Production

### 1. Ano ang Development Environment?

Ang **development environment** ay environment kung saan ginagawa, sinusubukan, at inaayos mo ang application mo.

Karaniwang ginagamit habang nag-aaral o nagde-develop ng backend.

Example:

```bash
npm run dev
```

Usually, local computer mo ang ginagamit.

Example URL:

```text
http://localhost:3000
```

### 2. Ano ang Production Environment?

Ang **production environment** ay ang actual environment kung saan tumatakbo ang application na ginagamit ng real users.

Example:

```text
https://api.mywebsite.com
```

Dito na maa-access ng ibang users ang backend mo through the internet.

### 3. Development vs Production

| Development | Production |
|---|---|
| Para sa development | Para sa actual users |
| Usually localhost | Hosted online |
| Detailed error messages | Safe error messages |
| Test database | Production database |
| Frequent code changes | Controlled updates |
| Debugging enabled | Debugging restricted |

### 4. Example

Development:

```javascript
app.listen(3000, () => {
    console.log("Development server running");
});
```

Production:

```javascript
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

Bakit gumagamit tayo ng `process.env.PORT`?

Dahil maraming hosting platforms ang nagbibigay ng sariling port number sa application mo.

**Important:** Huwag i-hardcode ang production port. Sundin ang port na ibinibigay ng hosting provider.

---

## Lesson 02 — Production Environment Variables

### 1. Ano ang Environment Variables?

Ang environment variables ay values na ginagamit ng application pero hindi direktang inilalagay sa source code.

Ginagamit ito para sa:

- Database credentials
- JWT secret
- API keys
- Application port
- Application environment

Example `.env`:

```env
NODE_ENV=development
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=student_db

JWT_SECRET=your_secret_key
```

### 2. Development vs Production `.env`

Development:

```env
NODE_ENV=development
DB_HOST=localhost
```

Production:

```env
NODE_ENV=production
DB_HOST=your-production-database-host
```

Magkaiba ang configuration dahil magkaiba ang environment.

### 3. Using dotenv

Install:

```bash
npm install dotenv
```

Sa entry point ng application:

```javascript
require("dotenv").config();

console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

### 4. Production Environment Variables

Sa hosting platform, karaniwang may Environment Variables section.

Doon mo ilalagay ang:

```text
NODE_ENV=production
DB_HOST=your-database-host
DB_USER=your-database-user
DB_PASSWORD=your-database-password
DB_NAME=student_db
JWT_SECRET=your-long-random-secret
```

Hindi mo kailangang mag-upload ng `.env` file sa public repository.

### 5. Protect Your `.env`

Sa `.gitignore`:

```gitignore
node_modules/
.env
```

**Important:** Huwag i-upload ang database password, JWT secret, o API keys sa GitHub.

Kapag na-commit mo na ang secret sa public repository, hindi sapat na burahin lang ito sa latest commit. Palitan o i-revoke ang exposed secret.

---

## Lesson 03 — Node.js Deployment

### 1. Ano ang Deployment?

Ang **deployment** ay proseso ng paglalagay ng application mo sa isang server o hosting platform para ma-access ito online.

Local application:

```text
localhost:3000
```

Deployed application:

```text
https://my-backend.example.com
```

### 2. Basic Deployment Workflow

Ganito ang common process:

1. Gumawa ng Node.js application.
2. I-test ang application locally.
3. I-upload ang code sa Git repository.
4. Ikonekta ang repository sa hosting platform.
5. I-configure ang environment variables.
6. I-install ang dependencies.
7. I-build kung kailangan.
8. I-start ang application.
9. I-test ang deployed API.

### 3. Prepare Your Project

Example folder structure:

```text
student-api/
│
├── config/
│   └── db.js
│
├── controllers/
│
├── routes/
│
├── middleware/
│
├── app.js
├── server.js
├── package.json
├── package-lock.json
└── .gitignore
```

### 4. Check Your package.json

Example:

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "jest"
  }
}
```

Ang `start` script ang karaniwang ginagamit ng hosting platform para patakbuhin ang application.

### 5. Make Your Server Deployment-ready

`server.js`:

```javascript
require("dotenv").config();

const app = require("./app");

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

`app.js`:

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.get("/", (req, res) => {
    res.json({
        message: "Student API is running!"
    });
});

module.exports = app;
```

Bakit natin hinihiwalay ang `app.js` at `server.js`?

- `app.js` — Application configuration at routes.
- `server.js` — Responsible sa pag-start ng server.

Mas madali itong i-test gamit ang Supertest dahil puwede mong i-import ang Express app nang hindi kailangang manually mag-start ng server.

---

## Lesson 04 — Hosting Platforms

### 1. Ano ang Hosting Platform?

Ang hosting platform ay service na nagbibigay ng server o computing environment para patakbuhin ang application mo.

Sa halip na computer mo ang laging magpatakbo ng backend, hosting provider ang magpapatakbo nito.

### 2. Common Hosting Options

| Platform | Description |
|---|---|
| Render | Platform para sa pag-deploy ng web services |
| Railway | Platform para sa applications at databases |
| Fly.io | Platform para magpatakbo ng applications sa cloud |
| AWS | Cloud services para sa iba't ibang workloads |
| Google Cloud | Cloud infrastructure at application hosting |
| Azure | Microsoft's cloud platform |

Ang availability, pricing, at deployment requirements ay nagbabago depende sa provider at plan.

### 3. Important Hosting Concepts

**Web Service**

Ito ang service na nagpapatakbo ng backend API mo.

**Build Command**

Command na ginagamit para ihanda ang application.

Example:

```bash
npm install
```

**Start Command**

Command na nagpapatakbo ng application.

Example:

```bash
npm start
```

**Environment Variables**

Configuration na kailangan ng application habang tumatakbo.

**Logs**

Records ng mga nangyayari sa application.

### 4. Hosting Platform Workflow

Typical workflow:

```text
Your Computer
     |
     v
GitHub Repository
     |
     v
Hosting Platform
     |
     v
Install Dependencies
     |
     v
Start Node.js Server
     |
     v
Online API
```

---

## Lesson 05 — Deploying Backend APIs

### 1. Before Deployment

Bago mag-deploy, siguraduhing:

- Gumagana ang API locally.
- Walang compilation o syntax errors.
- May tamang `start` script.
- Naka-commit ang `package-lock.json`.
- Nasa `.gitignore` ang `.env`.
- Configurable ang port.
- Gumagana ang tests.
- Tama ang production environment variables.

### 2. Create a Git Repository

Initialize Git:

```bash
git init
```

Add files:

```bash
git add .
```

Commit:

```bash
git commit -m "Prepare backend for deployment"
```

Pagkatapos, i-push ang project sa GitHub repository mo gamit ang repository instructions.

### 3. Connect Your Repository to Hosting

Typical steps:

1. Gumawa ng account sa hosting platform.
2. Piliin ang option para gumawa ng Web Service.
3. Ikonekta ang GitHub account.
4. Piliin ang backend repository.
5. Set the build command.
6. Set the start command.
7. Add environment variables.
8. Start deployment.

### 4. Test Your Deployed API

Halimbawa, binigyan ka ng hosting provider ng URL:

```text
https://student-api.example.com
```

Test:

```http
GET https://student-api.example.com/
```

Expected response:

```json
{
    "message": "Student API is running!"
}
```

Test din ang actual CRUD endpoints mo:

```http
GET /api/students
GET /api/students/1
POST /api/students
PUT /api/students/1
DELETE /api/students/1
```

Huwag lang i-test ang homepage. Siguraduhin ding gumagana ang database, authentication, validation, at error handling.

---

## Lesson 06 — Connecting Production Database

### 1. Ano ang Production Database?

Ang production database ay database na ginagamit ng deployed application at naglalaman ng actual application data.

Hindi dapat basta gamitin ang local development database bilang production database.

Example:

Development:

```text
localhost
student_db_dev
```

Production:

```text
production-database-host
student_db_prod
```

### 2. Database Connection Using Environment Variables

`config/db.js`:

```javascript
const mysql = require("mysql2/promise");

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,

    waitForConnections: true,
    connectionLimit: 10
});

module.exports = pool;
```

Ginagamit natin ang environment variables para hindi naka-hardcode ang database credentials.

### 3. Test the Database Connection

```javascript
const db = require("./config/db");

async function testDatabase() {
    try {
        await db.query("SELECT 1");

        console.log("Database connected successfully!");
    } catch (error) {
        console.error("Database connection failed:", error.message);
        process.exit(1);
    }
}

testDatabase();
```

### 4. Important Production Database Practices

**Use a separate database**

Huwag gamitin ang development database para sa real production data.

**Use strong credentials**

Gumamit ng strong database password.

**Restrict database access**

Payagan lang ang kinakailangang services o trusted network connections.

**Backup your database**

Magkaroon ng backup strategy para hindi basta mawala ang important data.

**Use SSL/TLS when supported**

I-configure ang encrypted database connections kapag sinusuportahan at hinihingi ng provider.

**Use least privilege**

Huwag gumamit ng database account na may unnecessary administrative permissions.

**Important:** Huwag kailanman maglagay ng production database credentials sa public GitHub repository.

---

## Lesson 07 — Logging and Monitoring

### 1. What is Logging?

Ang logging ay proseso ng pag-record ng important events na nangyayari sa application.

Example:

```javascript
console.log("Server started");
console.error("Database connection failed");
```

### 2. Common Log Levels

| Level | Purpose |
|---|---|
| info | Normal application events |
| warn | Possible problems |
| error | Errors and failures |
| debug | Detailed debugging information |

### 3. Using Morgan

Install:

```bash
npm install morgan
```

Use it in Express:

```javascript
const express = require("express");
const morgan = require("morgan");

const app = express();

app.use(morgan("combined"));
```

Makikita mo ang HTTP requests sa logs.

Example:

```text
GET /api/students 200
POST /api/students 201
GET /api/students/999 404
```

### 4. What is Monitoring?

Ang monitoring ay pag-observe sa health at performance ng application.

Mahalagang bantayan ang:

- Application availability
- Response time
- CPU usage
- Memory usage
- Database connectivity
- Error frequency

### 5. Health Check Endpoint

Puwede kang gumawa ng health endpoint:

```javascript
app.get("/health", (req, res) => {
    res.status(200).json({
        status: "OK",
        message: "API is running"
    });
});
```

Test:

```http
GET /health
```

Expected:

```json
{
    "status": "OK",
    "message": "API is running"
}
```

Note: Basic application health check lang ito. Kung kailangan mong malaman kung healthy rin ang database, dapat hiwalay mo ring i-check ang database connection.

### 6. Logging Best Practices

- Huwag i-log ang passwords.
- Huwag i-log ang JWT secrets.
- Huwag i-log ang sensitive personal information.
- Mag-record ng useful error information.
- Gumamit ng log levels.
- Gumamit ng centralized logging kung kailangan.

---

## Lesson 08 — Reverse Proxy Basics

### 1. What is a Reverse Proxy?

Ang reverse proxy ay server na tumatanggap ng requests mula sa clients at ipinapasa ang mga ito sa backend application.

Example:

```text
Client
   |
   v
Reverse Proxy
   |
   v
Node.js Backend
   |
   v
Database
```

Sa halip na direktang makipag-communicate ang client sa Node.js server, dumadaan muna ang request sa reverse proxy.

### 2. Why Use a Reverse Proxy?

Common purposes:

- HTTPS termination
- Request forwarding
- Load balancing
- Caching
- Security controls
- Handling multiple applications

### 3. Example Using Nginx

Ang Nginx ay isang popular na web server na puwedeng gamitin bilang reverse proxy.

Simplified configuration:

```nginx
server {
    listen 80;

    server_name api.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Explanation:

- `listen 80` — Tumatanggap ng HTTP requests.
- `server_name` — Domain name na hinahandle.
- `location /` — Rules para sa incoming paths.
- `proxy_pass` — Ipinapasa ang request sa Node.js application.
- `proxy_set_header` — Nagpapasa ng additional request information.

### 4. Express Trust Proxy

Kapag nasa likod ng trusted reverse proxy ang Express application, maaaring kailanganin ang `trust proxy` configuration.

Example:

```javascript
app.set("trust proxy", 1);
```

Ang `1` ay example lamang para sa isang trusted proxy hop. Dapat tama ang configuration base sa actual network setup mo.

Huwag basta i-enable ang trust proxy nang hindi nauunawaan ang infrastructure dahil maaaring maapektuhan ang IP-based security at rate limiting.

**Note:** Maraming managed hosting platforms ang may reverse proxy na sa infrastructure nila. Hindi mo kailangang mag-install ng Nginx sa lahat ng deployment.

---

## Lesson 09 — CI/CD Fundamentals

### 1. What is CI/CD?

Ang CI/CD ay set of practices na tumutulong mag-automate ng testing at deployment ng application.

**CI — Continuous Integration**

Kapag may bagong code changes, awtomatikong puwedeng patakbuhin ang tests at checks.

**CD — Continuous Delivery / Continuous Deployment**

Tumutulong itong ihanda o awtomatikong i-deploy ang application pagkatapos ng successful checks.

### 2. Traditional Deployment

```text
Write Code
    |
    v
Test Manually
    |
    v
Upload Code
    |
    v
Deploy Manually
```

### 3. CI/CD Workflow

```text
Developer Pushes Code
         |
         v
   GitHub Repository
         |
         v
    Run Automated Tests
         |
         v
     Tests Passed?
       /     \
     No       Yes
     |         |
     v         v
   Stop      Deploy
               |
               v
          Online API
```

### 4. GitHub Actions

Ang GitHub Actions ay tool na puwedeng gamitin para magpatakbo ng automated workflows.

Create this file:

```text
.github/workflows/nodejs.yml
```

Example:

```yaml
name: Node.js CI

on:
  push:
    branches: [main]

  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test
```

Explanation:

- `on` — Events na magti-trigger ng workflow.
- `jobs` — Tasks na kailangang gawin.
- `runs-on` — Environment na gagamitin.
- `checkout` — Kinukuha ang repository code.
- `setup-node` — Nagsesetup ng Node.js.
- `npm ci` — Nag-i-install gamit ang lockfile.
- `npm test` — Nagpapatakbo ng automated tests.

Tandaan: Example workflow ito. Dapat tugma ang Node.js version sa version na ginagamit at sinusuportahan ng project mo.

### 5. Why CI/CD Matters

- Mas mabilis ang testing.
- Nabawasan ang manual work.
- Mas madaling makita ang errors bago deployment.
- Consistent ang deployment process.
- Mas madaling mag-maintain ng application.

Hindi ibig sabihin na kapag successful ang CI, siguradong walang bugs ang application. Kailangan pa rin ng monitoring at testing sa deployed environment.

---

## Lesson 10 — Production Best Practices

Ito ang mga importanteng practices na dapat mong sundin kapag real users na ang gumagamit ng backend mo.

### 1. Use Environment Variables

Huwag i-hardcode ang:

- Database passwords
- JWT secrets
- API keys
- Production configuration

### 2. Never Expose Sensitive Information

Bad:

```javascript
res.status(500).json({
    error: error.stack
});
```

Better:

```javascript
console.error(error);

res.status(500).json({
    message: "Internal server error"
});
```

Ang detailed error ay nasa server logs, hindi sa public response.

### 3. Use HTTPS

HTTPS helps protect information habang ipinapadala ito between client at server.

### 4. Validate User Input

Huwag basta magtiwala sa data na ipinapadala ng client.

```javascript
if (!req.body.name) {
    return res.status(400).json({
        message: "Name is required"
    });
}
```

Para sa actual application, gumamit ng proper validation library at validation schemas.

### 5. Use Prepared Statements

Bad:

```javascript
const sql = `SELECT * FROM users WHERE email = '${email}'`;
```

Better:

```javascript
const [users] = await db.execute(
    "SELECT * FROM users WHERE email = ?",
    [email]
);
```

### 6. Secure Authentication

- Hash passwords using bcrypt or another suitable password-hashing algorithm.
- Use short-lived access tokens.
- Securely manage refresh tokens.
- Validate authorization on protected endpoints.
- Never store plain-text passwords.

### 7. Keep Dependencies Updated

Check outdated packages:

```bash
npm outdated
```

Check vulnerabilities:

```bash
npm audit
```

Review updates before applying them. Huwag basta mag-update ng production dependencies nang walang testing.

### 8. Add Logging and Monitoring

Dapat alam mo kung:

- Gumagana ba ang server?
- May errors ba?
- Mabagal ba ang API?
- May database connection problems ba?

### 9. Use Database Backups

Magkaroon ng regular backup strategy at siguraduhing nasusubukan ang restoration process.

### 10. Test Before Deployment

Bago mag-deploy:

```bash
npm test
```

Pagkatapos mag-deploy, i-test din ang actual production API.

---

# Final Project — Deploy a Student Management REST API

## Project Goal

Gumawa ng Student Management API na:

- Gumagamit ng Express.js.
- Gumagamit ng MySQL.
- May CRUD operations.
- May authentication.
- May validation at error handling.
- May production environment variables.
- May logging at health check.
- May automated tests.
- Naka-deploy online.

## Suggested Folder Structure

```text
student-api/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── studentController.js
│   └── authController.js
│
├── routes/
│   ├── studentRoutes.js
│   └── authRoutes.js
│
├── middleware/
│   ├── authMiddleware.js
│   └── errorMiddleware.js
│
├── tests/
│
├── .github/
│   └── workflows/
│       └── nodejs.yml
│
├── app.js
├── server.js
├── package.json
├── package-lock.json
└── .gitignore
```

## Step 1 — Prepare the Express App

`app.js`:

```javascript
const express = require("express");
const morgan = require("morgan");

const app = express();

app.use(express.json());
app.use(morgan("combined"));

app.get("/", (req, res) => {
    res.json({
        message: "Student Management API"
    });
});

app.get("/health", (req, res) => {
    res.status(200).json({
        status: "OK"
    });
});

module.exports = app;
```

## Step 2 — Create the Server

`server.js`:

```javascript
require("dotenv").config();

const app = require("./app");

const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

## Step 3 — Configure Environment Variables

Example local `.env`:

```env
NODE_ENV=development
PORT=3000

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=student_db

JWT_SECRET=your_local_secret
```

Sa hosting platform, ilagay ang production values sa environment variable settings nito.

Huwag i-commit ang `.env`.

## Step 4 — Prepare package.json

Example scripts:

```json
{
    "scripts": {
        "start": "node server.js",
        "dev": "nodemon server.js",
        "test": "jest"
    }
}
```

## Step 5 — Test Locally

Run:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

Expected response:

```json
{
    "message": "Student Management API"
}
```

Test health endpoint:

```text
http://localhost:3000/health
```

Expected:

```json
{
    "status": "OK"
}
```

## Step 6 — Deploy

General process:

1. Push your project to GitHub.
2. Connect your repository to a hosting platform.
3. Set the build command.
4. Set the start command to `npm start`.
5. Configure production environment variables.
6. Connect your production database.
7. Deploy the application.
8. Check the deployment logs.

## Step 7 — Test Online

Example:

```http
GET https://your-deployed-api.example.com/
```

Expected:

```json
{
    "message": "Student Management API"
}
```

Test:

```http
GET https://your-deployed-api.example.com/health
```

Expected:

```json
{
    "status": "OK"
}
```

Palitan ang example domain ng actual URL na ibinigay ng hosting platform.

## Step 8 — Final Production Checklist

- [ ] Gumagana ang deployed API.
- [ ] Tama ang production environment variables.
- [ ] Hindi naka-upload ang `.env`.
- [ ] Gumagana ang production database connection.
- [ ] Gumagana ang CRUD endpoints.
- [ ] Gumagana ang authentication at authorization.
- [ ] May input validation.
- [ ] May centralized error handling.
- [ ] Hindi exposed ang sensitive information.
- [ ] Gumagana ang HTTPS.
- [ ] May logging at monitoring.
- [ ] May database backup plan.
- [ ] Successful ang automated tests.
- [ ] Nasubukan ang actual deployed endpoints.

---

# Phase 15 Exercises

### Beginner

1. Ipaliwanag ang difference ng development at production.
2. Ano ang environment variables?
3. Bakit hindi dapat i-upload ang `.env` sa GitHub?
4. Ano ang deployment?
5. Ano ang purpose ng `process.env.PORT`?

### Intermediate

6. Mag-deploy ng simple Express API.
7. Gumawa ng `/health` endpoint.
8. Ikonekta ang deployed backend sa production database.
9. Gumamit ng Morgan para sa request logging.
10. Mag-set up ng GitHub Actions workflow para sa automated tests.

### Advanced

11. Mag-configure ng reverse proxy.
12. Gumawa ng CI/CD workflow.
13. Mag-set up ng production database backups.
14. Magdagdag ng monitoring at error logging.
15. I-deploy ang complete Student Management API.

---

# Congratulations!

Natapos mo na ang Node.js Backend Development Roadmap mula fundamentals hanggang deployment.

Sa buong roadmap, natutunan mo ang:

1. Node.js Fundamentals
2. NPM and Package Management
3. Node.js Modules
4. File System
5. Events and Event Loop
6. Asynchronous Programming
7. HTTP Module and Web Server
8. Express.js
9. Routing and Middleware
10. REST API Development
11. MySQL Database Integration
12. Authentication and Authorization
13. Backend Security and Error Handling
14. Testing and Debugging
15. Deployment and Production

**Final Goal:** Hindi lang basta makagawa ng API na gumagana sa `localhost`, kundi maintindihan kung paano ito ihahanda, ite-test, ise-secure, at ide-deploy para magamit online.