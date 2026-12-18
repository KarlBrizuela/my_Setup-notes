# Phase 08 — Introduction to Express.js

## Goal

Matutunan kung paano mapapadali ng Express.js ang backend development gamit ang routing, request handling, response handling, at middleware basics.

---

# Lesson 01 — What is Express.js?

## 1.1 What is Express.js?

Ang **Express.js** ay isang web framework para sa Node.js na ginagamit sa paggawa ng web servers at APIs.

Pinapadali nito ang pag-handle ng HTTP requests at responses.

Sa pure Node.js, kailangan mong gumamit ng built-in `http` module at manu-manong mag-check ng request methods at URLs.

Sa Express.js, mas simple na ang process dahil mayroon itong built-in routing system at iba pang helpful features.

## 1.2 Why Use Express.js?

Ilan sa mga advantages nito:

- Mas madaling gumawa ng web server.
- Mas simple ang routing.
- Mas madaling mag-handle ng requests at responses.
- May middleware support.
- Mas organized ang backend code.
- Madaling i-integrate sa databases at iba pang packages.

## 1.3 Example: Without Express.js

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "GET" && req.url === "/") {
        res.statusCode = 200;
        res.end("Home Page");
    }

    else if (req.method === "GET" && req.url === "/about") {
        res.statusCode = 200;
        res.end("About Page");
    }

    else {
        res.statusCode = 404;
        res.end("Page Not Found");
    }
});

server.listen(3000);
```

## 1.4 Example: With Express.js

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Home Page");
});

app.get("/about", (req, res) => {
    res.send("About Page");
});

app.listen(3000);
```

Mapapansin mo na mas maikli at madaling basahin ang Express.js version.

**Remember:** Ang Express.js ay hindi replacement ng Node.js. Framework ito na tumatakbo sa ibabaw ng Node.js.

---

# Lesson 02 — Node.js vs Express.js

## 2.1 What is Node.js?

Ang Node.js ay JavaScript runtime environment na nagbibigay-daan para makapag-run ng JavaScript outside the browser.

Ginagamit ito para gumawa ng backend applications, command-line tools, servers, at iba pa.

## 2.2 What is Express.js?

Ang Express.js naman ay framework na gumagamit ng Node.js para mapadali ang paggawa ng web applications at APIs.

## 2.3 Comparison

| Node.js | Express.js |
|---|---|
| JavaScript runtime | Web framework |
| Built-in ang `http` module | Gumagamit ng Node.js HTTP functionality |
| Manual ang basic routing | May routing system |
| Manual ang maraming request-handling tasks | May convenient request-handling methods |
| Hindi kailangang i-install | Kailangang i-install gamit ang NPM |

## 2.4 Relationship Between Node.js and Express.js

```text
        YOUR APPLICATION
                |
                v
           EXPRESS.JS
                |
                v
             NODE.JS
                |
                v
           OPERATING SYSTEM
```

Example:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello from Express!");
});

app.listen(3000);
```

Dito:

- Node.js ang environment na nagpapatakbo ng application.
- Express.js ang framework na ginagamit natin para gumawa ng routes at mag-handle ng requests.

---

# Lesson 03 — Installing Express.js

## 3.1 What is NPM?

Ang NPM ay package manager na ginagamit para mag-install at mag-manage ng JavaScript packages.

Gagamitin natin ito para i-install ang Express.js.

## 3.2 Create a Project Folder

Gumawa ng folder:

```text
express-project/
```

Buksan ang folder sa terminal.

## 3.3 Initialize NPM

Patakbuhin:

```bash
npm init -y
```

Ang command na ito ay gagawa ng `package.json`.

Example:

```json
{
    "name": "express-project",
    "version": "1.0.0",
    "main": "index.js",
    "scripts": {
        "test": "echo \"Error: no test specified\" && exit 1"
    }
}
```

Ang `package.json` ay naglalaman ng project information, dependencies, at scripts.

## 3.4 Install Express.js

Patakbuhin:

```bash
npm install express
```

Pagkatapos nito, magkakaroon ka ng:

```text
express-project/
│
├── node_modules/
├── package-lock.json
└── package.json
```

### Explanation

- `node_modules/` — Dito naka-store ang installed packages.
- `package.json` — Project information at dependencies.
- `package-lock.json` — Records ng exact dependency versions at dependency tree.

## 3.5 Verify Express Installation

Patakbuhin:

```bash
npm list express
```

Kapag successful, makikita mo ang installed Express version.

---

# Lesson 04 — Creating Your First Express Server

## 4.1 Create server.js

Sa loob ng project folder, gumawa ng file na:

```text
server.js
```

Project structure:

```text
express-project/
│
├── node_modules/
├── package.json
├── package-lock.json
└── server.js
```

## 4.2 Import Express.js

```javascript
const express = require("express");
```

Ginagamit natin ang `require()` para i-import ang Express package.

## 4.3 Create an Express Application

```javascript
const app = express();
```

Ang `express()` ay gumagawa ng Express application.

Itong `app` ang gagamitin natin para mag-register ng routes, middleware, at iba pang server functionality.

## 4.4 Create Your First Route

```javascript
app.get("/", (req, res) => {
    res.send("Hello World!");
});
```

Explanation:

- `app.get()` — Gumagawa ng GET route.
- `/` — Path ng route.
- `req` — Request object.
- `res` — Response object.
- `res.send()` — Nagpapadala ng response sa client.

## 4.5 Start the Server

```javascript
app.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

## 4.6 Complete Code

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello World!");
});

app.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

## 4.7 Run the Server

Sa terminal:

```bash
node server.js
```

Output:

```text
Server running at http://localhost:3000
```

Buksan ang browser:

```text
http://localhost:3000
```

Expected response:

```text
Hello World!
```

---

# Lesson 05 — Understanding app.listen()

## 5.1 What is app.listen()?

Ang `app.listen()` ay ginagamit para simulan ang Express server at maghintay ng incoming HTTP requests sa isang port.

Syntax:

```javascript
app.listen(port, callback);
```

Parameters:

- `port` — Port number na gagamitin ng server.
- `callback` — Function na tatakbo kapag successful nang nag-start ang server.

## 5.2 Example

```javascript
const express = require("express");

const app = express();

app.listen(3000, () => {
    console.log("Server started!");
});
```

Dito, ang server ay nakikinig sa port `3000`.

## 5.3 Using a Different Port

```javascript
app.listen(5000, () => {
    console.log("Server running on port 5000");
});
```

Access:

```text
http://localhost:5000
```

## 5.4 Using a Port Variable

```javascript
const express = require("express");

const app = express();

const PORT = 3000;

app.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

**Remember:** Ang `app.listen()` ay convenience method ng Express na nagsisimula ng underlying HTTP server.

---

# Lesson 06 — Understanding app.get()

## 6.1 What is app.get()?

Ang `app.get()` ay ginagamit para gumawa ng route na tumatanggap ng HTTP GET requests.

Karaniwan itong ginagamit para kumuha o mag-display ng data.

Syntax:

```javascript
app.get(path, callback);
```

## 6.2 Basic Example

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Home Page");
});

app.listen(3000);
```

Kapag binuksan mo ang:

```text
http://localhost:3000/
```

Response:

```text
Home Page
```

## 6.3 Multiple GET Routes

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Home Page");
});

app.get("/about", (req, res) => {
    res.send("About Page");
});

app.get("/contact", (req, res) => {
    res.send("Contact Page");
});

app.listen(3000);
```

Try these:

```text
http://localhost:3000/
http://localhost:3000/about
http://localhost:3000/contact
```

## 6.4 Returning JSON Data

```javascript
app.get("/users", (req, res) => {
    const users = [
        {
            id: 1,
            name: "Alex"
        },
        {
            id: 2,
            name: "Jordan"
        }
    ];

    res.json(users);
});
```

Response:

```json
[
    {
        "id": 1,
        "name": "Alex"
    },
    {
        "id": 2,
        "name": "Jordan"
    }
]
```

Ang `res.json()` ay convenient method para magpadala ng JSON response.

---

# Lesson 07 — Understanding app.post()

## 7.1 What is app.post()?

Ang `app.post()` ay ginagamit para gumawa ng route na tumatanggap ng HTTP POST requests.

Karaniwang ginagamit ito para gumawa ng bagong resource o mag-submit ng data.

Syntax:

```javascript
app.post(path, callback);
```

## 7.2 Example

```javascript
app.post("/users", (req, res) => {
    res.send("POST request received!");
});
```

Pero paano kung gusto nating basahin ang data na ipinadala ng client?

Kailangan nating gamitin ang `express.json()` middleware. Pag-aaralan natin ito sa Lesson 15.

## 7.3 Complete POST Example

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {
    const user = req.body;

    console.log(user);

    res.status(201).json({
        message: "User created successfully!",
        user: user
    });
});

app.listen(3000, () => {
    console.log("Server running...");
});
```

Example request body:

```json
{
    "name": "Alex",
    "email": "alex@example.com"
}
```

Expected response:

```json
{
    "message": "User created successfully!",
    "user": {
        "name": "Alex",
        "email": "alex@example.com"
    }
}
```

---

# Lesson 08 — Understanding app.put()

## 8.1 What is app.put()?

Ang `app.put()` ay ginagamit para gumawa ng route na tumatanggap ng HTTP PUT requests.

Sa typical REST API, ginagamit ito para palitan o i-update ang buong resource.

Syntax:

```javascript
app.put(path, callback);
```

## 8.2 Example

```javascript
const express = require("express");

const app = express();

app.use(express.json());

let user = {
    id: 1,
    name: "Alex",
    email: "alex@example.com"
};

app.put("/users/1", (req, res) => {
    user = {
        id: 1,
        name: req.body.name,
        email: req.body.email
    };

    res.json({
        message: "User updated successfully!",
        user: user
    });
});

app.listen(3000);
```

Example request:

```http
PUT /users/1
Content-Type: application/json
```

Body:

```json
{
    "name": "Jordan",
    "email": "jordan@example.com"
}
```

Response:

```json
{
    "message": "User updated successfully!",
    "user": {
        "id": 1,
        "name": "Jordan",
        "email": "jordan@example.com"
    }
}
```

**Remember:** Sa PUT, karaniwang ipinapadala ang complete updated representation ng resource.

---

# Lesson 09 — Understanding app.patch()

## 9.1 What is app.patch()?

Ang `app.patch()` ay ginagamit para gumawa ng route na tumatanggap ng HTTP PATCH requests.

Ginagamit ito para mag-update ng isang bahagi o ilang fields ng resource.

Syntax:

```javascript
app.patch(path, callback);
```

## 9.2 Example

```javascript
const express = require("express");

const app = express();

app.use(express.json());

let user = {
    id: 1,
    name: "Alex",
    email: "alex@example.com"
};

app.patch("/users/1", (req, res) => {
    user = {
        ...user,
        ...req.body
    };

    res.json({
        message: "User partially updated!",
        user: user
    });
});

app.listen(3000);
```

Example request:

```http
PATCH /users/1
Content-Type: application/json
```

Body:

```json
{
    "name": "Jordan"
}
```

Response:

```json
{
    "message": "User partially updated!",
    "user": {
        "id": 1,
        "name": "Jordan",
        "email": "alex@example.com"
    }
}
```

### Explanation

```javascript
{
    ...user,
    ...req.body
}
```

Ang spread operator (`...`) ay ginagamit para kopyahin ang properties ng objects.

Kapag may parehong property sa dalawang objects, ang value ng huling object ang gagamitin.

Kaya ang `name` ay napalitan, pero nanatili ang `email`.

**Important:** Sa real application, dapat i-validate kung anong fields lang ang puwedeng i-update. Huwag basta payagan ang client na baguhin ang lahat ng properties.

---

# Lesson 10 — Understanding app.delete()

## 10.1 What is app.delete()?

Ang `app.delete()` ay ginagamit para gumawa ng route na tumatanggap ng HTTP DELETE requests.

Karaniwang ginagamit ito para mag-delete ng resource.

Syntax:

```javascript
app.delete(path, callback);
```

## 10.2 Example

```javascript
const express = require("express");

const app = express();

let users = [
    {
        id: 1,
        name: "Alex"
    },
    {
        id: 2,
        name: "Jordan"
    }
];

app.delete("/users/1", (req, res) => {
    users = users.filter((user) => user.id !== 1);

    res.json({
        message: "User deleted successfully!"
    });
});

app.listen(3000);
```

Dito:

```javascript
users.filter((user) => user.id !== 1);
```

Gumagawa ang `filter()` ng bagong array na hindi kasama ang user na may ID na `1`.

**Important:** Sa actual REST API, dapat tingnan muna kung existing ang resource bago magbalik ng successful deletion response.

---

# Lesson 11 — Request and Response Objects

## 11.1 What is req?

Ang `req` ay short for **Request Object**.

Naglalaman ito ng information tungkol sa incoming request ng client.

Examples:

```javascript
req.method
req.url
req.headers
req.body
req.params
req.query
```

## 11.2 What is res?

Ang `res` ay short for **Response Object**.

Ginagamit ito para mag-send ng response pabalik sa client.

Common methods:

| Method | Purpose |
|---|---|
| `res.send()` | Magpadala ng response |
| `res.json()` | Magpadala ng JSON response |
| `res.status()` | Mag-set ng HTTP status code |
| `res.sendStatus()` | Mag-set ng status at mag-send ng status text |
| `res.set()` | Mag-set ng response headers |
| `res.end()` | Tapusin ang response |

## 11.3 Example

```javascript
const express = require("express");

const app = express();

app.get("/profile", (req, res) => {
    res.status(200).json({
        name: "Alex",
        course: "Computer Science"
    });
});

app.listen(3000);
```

### Explanation

```javascript
res.status(200)
```

Nagse-set ng HTTP status code.

```javascript
.json({...})
```

Nagpapadala ng JSON response.

## 11.4 Important Difference

```javascript
res.send("Hello");
```

Nagpapadala ng response.

```javascript
res.json({
    message: "Hello"
});
```

Nagpapadala ng JSON response.

```javascript
res.status(404).send("Not Found");
```

Nagpapadala ng response na may status code na `404`.

**Important:** Kapag na-send na ang response, huwag nang subukang mag-send ulit para sa parehong request. Maaari itong magdulot ng `Cannot set headers after they are sent` error.

---

# Lesson 12 — Route Parameters

## 12.1 What are Route Parameters?

Ang route parameters ay dynamic values na bahagi ng URL path.

Halimbawa:

```text
/users/1
/users/2
/users/3
```

Sa halip na gumawa ng separate route para sa bawat user, puwede tayong gumamit ng route parameter.

## 12.2 Using Route Parameters

Example:

```javascript
const express = require("express");

const app = express();

app.get("/users/:id", (req, res) => {
    console.log(req.params);

    res.send(`User ID: ${req.params.id}`);
});

app.listen(3000);
```

Kapag binuksan mo ang:

```text
http://localhost:3000/users/5
```

Response:

```text
User ID: 5
```

## 12.3 Understanding req.params

```javascript
req.params
```

Naglalaman ito ng route parameters.

Example:

```javascript
app.get("/users/:id/posts/:postId", (req, res) => {
    res.json({
        userId: req.params.id,
        postId: req.params.postId
    });
});
```

Request:

```text
/users/10/posts/25
```

Response:

```json
{
    "userId": "10",
    "postId": "25"
}
```

**Remember:** Ang route parameter values ay strings by default. Kung kailangan mo ng number, gumamit ng `Number()` at mag-validate kung valid ito.

Example:

```javascript
const id = Number(req.params.id);
```

---

# Lesson 13 — Query Parameters

## 13.1 What are Query Parameters?

Ang query parameters ay additional values na inilalagay sa URL pagkatapos ng `?`.

Example:

```text
/products?category=computer
```

Dito:

- `category` — query parameter name.
- `computer` — query parameter value.

## 13.2 Using req.query

Sa Express.js, ginagamit ang:

```javascript
req.query
```

para basahin ang query parameters.

Example:

```javascript
const express = require("express");

const app = express();

app.get("/products", (req, res) => {
    const category = req.query.category;

    res.send(`Category: ${category}`);
});

app.listen(3000);
```

Request:

```text
http://localhost:3000/products?category=computer
```

Response:

```text
Category: computer
```

## 13.3 Multiple Query Parameters

Example URL:

```text
/products?category=computer&price=1000
```

Code:

```javascript
app.get("/products", (req, res) => {
    res.json({
        category: req.query.category,
        price: req.query.price
    });
});
```

Response:

```json
{
    "category": "computer",
    "price": "1000"
}
```

**Remember:** Ang query parameter values ay strings by default. Kailangan mong i-convert at i-validate ang values kung numeric ang inaasahan.

## 13.4 Route Parameters vs Query Parameters

| Route Parameters | Query Parameters |
|---|---|
| Part ng URL path | Nasa query string |
| Usually ginagamit para tukuyin ang resource | Madalas ginagamit para sa filtering, searching, sorting |
| `req.params` | `req.query` |
| `/users/10` | `/users?role=student` |

---

# Lesson 14 — Request Body

## 14.1 What is a Request Body?

Ang request body ay data na ipinapadala ng client sa server.

Karaniwan itong ginagamit sa POST, PUT, at PATCH requests.

Example JSON body:

```json
{
    "name": "Alex",
    "email": "alex@example.com"
}
```

## 14.2 Accessing req.body

Sa Express.js:

```javascript
req.body
```

ang ginagamit para ma-access ang parsed request body.

Pero kailangan muna nating gumamit ng middleware para ma-parse ang incoming JSON.

## 14.3 Example

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {
    const user = req.body;

    console.log(user);

    res.json({
        message: "User received!",
        data: user
    });
});

app.listen(3000);
```

### Explanation

```javascript
app.use(express.json());
```

Ito ang middleware na nagpa-parse ng incoming JSON request bodies.

Pagkatapos nito, magiging available ang parsed data sa:

```javascript
req.body
```

**Important:** Huwag ipagpalagay na valid o trustworthy ang `req.body`. Kailangan pa rin itong i-validate bago gamitin o i-save.

---

# Lesson 15 — express.json()

## 15.1 What is express.json()?

Ang `express.json()` ay built-in middleware ng Express.js.

Ginagamit ito para i-parse ang incoming requests na may JSON payload.

Kung wala ito, hindi awtomatikong magiging available ang parsed JSON sa `req.body`.

## 15.2 Syntax

```javascript
app.use(express.json());
```

Ang `app.use()` ay ginagamit para mag-register ng middleware sa Express application.

## 15.3 Example Without express.json()

```javascript
const express = require("express");

const app = express();

app.post("/users", (req, res) => {
    console.log(req.body);

    res.send("User received!");
});

app.listen(3000);
```

Sa example na ito, wala tayong JSON parsing middleware.

Kaya hindi natin dapat asahan na available ang parsed JSON request body.

## 15.4 Example With express.json()

```javascript
const express = require("express");

const app = express();

app.use(express.json());

app.post("/users", (req, res) => {
    console.log(req.body);

    res.json({
        message: "User received!",
        user: req.body
    });
});

app.listen(3000);
```

Example request:

```http
POST /users
Content-Type: application/json
```

Body:

```json
{
    "name": "Alex",
    "email": "alex@example.com"
}
```

Response:

```json
{
    "message": "User received!",
    "user": {
        "name": "Alex",
        "email": "alex@example.com"
    }
}
```

## 15.5 Why is Middleware Important?

Ang middleware ay function na tumatakbo sa request-response cycle.

Sa ngayon, ang importanteng maintindihan mo ay:

```javascript
app.use(express.json());
```

Bago makarating ang request sa route handler, pinoproseso muna ng middleware ang incoming JSON body.

Simplified flow:

```text
       CLIENT
          |
          v
    HTTP REQUEST
          |
          v
    EXPRESS SERVER
          |
          v
    express.json()
          |
          v
      ROUTE HANDLER
          |
          v
    HTTP RESPONSE
          |
          v
        CLIENT
```

Mas pag-aaralan pa natin ang middleware sa susunod na phase.

---

# Practice Exercises

Subukan mong gawin ang mga exercises nang hindi muna kinokopya ang examples sa taas.

## Exercise 01 — First Express Server

Requirements:

- Gumawa ng `server.js`.
- Import ang Express.js.
- Gumawa ng Express application.
- Gumamit ng port `3000`.
- Gumawa ng GET route na `/`.
- Magbalik ng `Welcome to Express.js!`.

Expected response:

```text
Welcome to Express.js!
```

## Exercise 02 — Multiple Routes

Gumawa ng routes:

- `/` — Home Page
- `/about` — About Page
- `/services` — Services Page
- `/contact` — Contact Page

Requirements:

- Gumamit ng `app.get()`.
- Magbalik ng meaningful response sa bawat route.

## Exercise 03 — JSON Response

Gumawa ng route:

```text
GET /api/student
```

Expected response:

```json
{
    "id": 1,
    "name": "Alex",
    "course": "Computer Science"
}
```

Requirements:

- Gumamit ng `res.json()`.
- Gumamit ng `res.status(200)`.

## Exercise 04 — POST Request

Gumawa ng route:

```text
POST /api/users
```

Requirements:

- Gumamit ng `express.json()`.
- Kunin ang data mula sa `req.body`.
- Magbalik ng status `201`.
- Ibalik ang submitted user data.

## Exercise 05 — Route Parameters

Gumawa ng route:

```text
GET /api/users/:id
```

Kapag nag-request sa:

```text
/api/users/10
```

Expected response:

```json
{
    "userId": "10"
}
```

## Exercise 06 — Query Parameters

Gumawa ng route:

```text
GET /api/products
```

Subukan ang URL:

```text
/api/products?category=computer&brand=lenovo
```

Expected response:

```json
{
    "category": "computer",
    "brand": "lenovo"
}
```

## Exercise 07 — PUT Request

Gumawa ng route:

```text
PUT /api/users/:id
```

Requirements:

- Kunin ang ID gamit ang `req.params`.
- Kunin ang updated data gamit ang `req.body`.
- Magbalik ng updated user information.

## Exercise 08 — PATCH Request

Gumawa ng route:

```text
PATCH /api/users/:id
```

Requirements:

- I-update lamang ang fields na ipinadala ng client.
- Panatilihin ang ibang existing fields.
- Gumamit ng spread operator.

## Exercise 09 — DELETE Request

Gumawa ng route:

```text
DELETE /api/users/:id
```

Requirements:

- Hanapin ang user gamit ang ID.
- I-delete ang user kung existing.
- Magbalik ng `404` kung hindi makita.
- Magbalik ng successful response kung deleted.

## Exercise 10 — Request Body Validation

Gumawa ng POST route:

```text
POST /api/students
```

Requirements:

- Tanggapin ang `name` at `course`.
- I-check kung parehong may laman.
- Magbalik ng `400 Bad Request` kapag invalid.
- Magbalik ng `201 Created` kapag valid.

---

# Final Project — Student Management REST API

## Project Goal

Gumawa ng basic REST API gamit ang Express.js.

Dapat kaya nitong:

1. Kunin ang lahat ng students.
2. Kunin ang isang student gamit ang ID.
3. Magdagdag ng bagong student.
4. Mag-update ng buong student record.
5. Mag-update ng isang field.
6. Mag-delete ng student.

Gagamit muna tayo ng array bilang temporary storage.

## Project Structure

```text
student-api/
│
├── node_modules/
├── package.json
├── package-lock.json
└── server.js
```

## Step 01 — Install Express.js

```bash
npm init -y
npm install express
```

## Step 02 — Create server.js

```javascript
const express = require("express");

const app = express();

const PORT = 3000;

// Middleware
app.use(express.json());

// Temporary Student Database
let students = [
    {
        id: 1,
        name: "Alex",
        course: "Computer Science"
    },
    {
        id: 2,
        name: "Jordan",
        course: "Information Technology"
    }
];

// GET ALL STUDENTS
app.get("/students", (req, res) => {
    res.status(200).json(students);
});

// GET ONE STUDENT
app.get("/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find((student) => {
        return student.id === id;
    });

    if (!student) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    res.status(200).json(student);
});

// CREATE STUDENT
app.post("/students", (req, res) => {
    const { name, course } = req.body;

    if (
        typeof name !== "string" ||
        !name.trim() ||
        typeof course !== "string" ||
        !course.trim()
    ) {
        return res.status(400).json({
            message: "Name and course are required"
        });
    }

    const newStudent = {
        id: students.length > 0
            ? Math.max(...students.map(student => student.id)) + 1
            : 1,
        name: name.trim(),
        course: course.trim()
    };

    students.push(newStudent);

    res.status(201).json({
        message: "Student created successfully",
        student: newStudent
    });
});

// UPDATE STUDENT
app.put("/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const { name, course } = req.body;

    const student = students.find((student) => {
        return student.id === id;
    });

    if (!student) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    if (
        typeof name !== "string" ||
        !name.trim() ||
        typeof course !== "string" ||
        !course.trim()
    ) {
        return res.status(400).json({
            message: "Name and course are required"
        });
    }

    student.name = name.trim();
    student.course = course.trim();

    res.status(200).json({
        message: "Student updated successfully",
        student: student
    });
});

// PARTIALLY UPDATE STUDENT
app.patch("/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const student = students.find((student) => {
        return student.id === id;
    });

    if (!student) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    const { name, course } = req.body;

    if (Object.keys(req.body).length === 0) {
        return res.status(400).json({
            message: "Provide at least one field to update"
        });
    }

    if (name !== undefined) {
        if (typeof name !== "string" || !name.trim()) {
            return res.status(400).json({
                message: "Invalid name"
            });
        }

        student.name = name.trim();
    }

    if (course !== undefined) {
        if (typeof course !== "string" || !course.trim()) {
            return res.status(400).json({
                message: "Invalid course"
            });
        }

        student.course = course.trim();
    }

    res.status(200).json({
        message: "Student partially updated",
        student: student
    });
});

// DELETE STUDENT
app.delete("/students/:id", (req, res) => {
    const id = Number(req.params.id);

    const studentIndex = students.findIndex((student) => {
        return student.id === id;
    });

    if (studentIndex === -1) {
        return res.status(404).json({
            message: "Student not found"
        });
    }

    const deletedStudent = students.splice(studentIndex, 1)[0];

    res.status(200).json({
        message: "Student deleted successfully",
        student: deletedStudent
    });
});

// UNKNOWN ROUTE
app.use((req, res) => {
    res.status(404).json({
        message: "Route not found"
    });
});

// START SERVER
app.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

## Step 03 — Run the Server

```bash
node server.js
```

Expected terminal output:

```text
Server running at http://localhost:3000
```

## Step 04 — Test the API

Gumamit ng Postman, Insomnia, o cURL para subukan ang endpoints.

### 1. GET All Students

```http
GET http://localhost:3000/students
```

### 2. GET One Student

```http
GET http://localhost:3000/students/1
```

### 3. POST — Create Student

```http
POST http://localhost:3000/students
Content-Type: application/json
```

Body:

```json
{
    "name": "Taylor",
    "course": "Software Engineering"
}
```

### 4. PUT — Update Student

```http
PUT http://localhost:3000/students/1
Content-Type: application/json
```

Body:

```json
{
    "name": "Alex",
    "course": "Backend Development"
}
```

### 5. PATCH — Partially Update Student

```http
PATCH http://localhost:3000/students/1
Content-Type: application/json
```

Body:

```json
{
    "course": "Web Development"
}
```

### 6. DELETE — Delete Student

```http
DELETE http://localhost:3000/students/1
```

**Important:** Temporary array storage pa lang ito. Kapag ni-restart mo ang server, babalik sa original records ang data. Sa future phases, pag-aaralan natin ang database integration.

---

