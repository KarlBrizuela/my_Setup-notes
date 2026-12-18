# Phase 07 — HTTP Module and Web Server

## Goal

Matutunan kung paano gumawa ng basic web server gamit ang built-in HTTP module ng Node.js without Express.js.

---

# Lesson 01 — What is HTTP?

## 1.1 What is HTTP?

Ang **HTTP (Hypertext Transfer Protocol)** ay communication protocol na ginagamit para magpalitan ng data ang client at server.

Halimbawa:

Kapag nag-open ka ng website sa browser, may communication na nangyayari:

1. Nagpapadala ang browser ng request.
2. Tinatanggap ng server ang request.
3. Pinoproseso ng server ang request.
4. Nagpapadala ang server ng response.
5. Ipinapakita ng browser ang result.

Ito ang basic communication flow ng HTTP.

## 1.2 How HTTP Works

```text
        CLIENT
        (Browser)
            |
            |
       HTTP Request
            |
            v
        SERVER
       (Node.js)
            |
            |
      Process Request
            |
            v
       HTTP Response
            |
            v
        CLIENT
        (Browser)
```

## 1.3 HTTP Request Example

Kapag binuksan mo ang:

```text
http://localhost:3000
```

Maaaring magpadala ang browser ng HTTP request na ganito:

```http
GET / HTTP/1.1
Host: localhost:3000
```

### Explanation

- `GET` — HTTP method.
- `/` — requested path o route.
- `HTTP/1.1` — HTTP version.
- `Host` — destination host.

## 1.4 HTTP Response Example

Maaaring magbalik ang server ng:

```http
HTTP/1.1 200 OK
Content-Type: text/plain

Hello from Node.js Server!
```

### Explanation

- `HTTP/1.1` — HTTP version.
- `200 OK` — status code.
- `Content-Type` — type ng response body.
- `Hello from Node.js Server!` — response body.

## 1.5 What is HTTPS?

Ang **HTTPS (Hypertext Transfer Protocol Secure)** ay secured version ng HTTP na gumagamit ng TLS encryption para protektahan ang communication.

Comparison:

| HTTP | HTTPS |
|---|---|
| Walang TLS encryption | Gumagamit ng TLS |
| Data is not protected by TLS | Encrypted ang communication |
| Usually port 80 | Usually port 443 |

**Remember:** Sa actual websites, HTTPS ang dapat gamitin para protektahan ang data na ipinapadala sa network.

---

# Lesson 02 — Understanding Client and Server

## 2.1 What is a Client?

Ang **client** ay application o device na nagpapadala ng request sa server.

Examples:

- Web browser
- Mobile application
- Desktop application
- Frontend application
- API testing tools

Halimbawa, kapag nag-login ka sa isang website, ang browser ang client na nagpapadala ng login request sa backend.

## 2.2 What is a Server?

Ang **server** ay application o computer na tumatanggap at nagpo-process ng requests mula sa clients.

Sa Node.js, puwede tayong gumawa ng server na:

- Tumanggap ng HTTP requests.
- Mag-process ng data.
- Magbasa ng files.
- Makipag-communicate sa database.
- Magbalik ng HTTP responses.

## 2.3 Client vs Server

| Client | Server |
|---|---|
| Nagpapadala ng requests | Tumatanggap ng requests |
| Humihingi ng data | Nagpo-process ng requests |
| Nagpapakita ng response | Nagpapadala ng response |
| Example: Browser | Example: Node.js application |

## 2.4 Real-World Example — Login System

```text
       USER
        |
        v
   Login Form
        |
        v
      CLIENT
        |
        | POST /login
        | username + password
        v
      SERVER
        |
        v
   Validate Credentials
        |
        v
     DATABASE
        |
        v
   Server Response
        |
        v
      CLIENT
        |
        v
   Display Result
```

**Important:** Hindi dapat basta magtiwala ang server sa data na ipinapadala ng client. Kailangang i-validate at i-verify ito sa backend.

---

# Lesson 03 — HTTP Methods

## 3.1 What are HTTP Methods?

Ang HTTP methods ay nagsasabi kung anong action ang gustong gawin ng client sa server.

Common HTTP methods:

| Method | Purpose |
|---|---|
| GET | Kumuha ng data |
| POST | Mag-submit o gumawa ng resource |
| PUT | Palitan ang buong resource |
| PATCH | I-update ang bahagi ng resource |
| DELETE | Mag-delete ng resource |

## 3.2 GET Method

Ginagamit ang `GET` para kumuha ng data mula sa server.

Example:

```http
GET /students HTTP/1.1
```

Meaning:

Gusto ng client na kunin ang list ng students.

## 3.3 POST Method

Ginagamit ang `POST` para mag-submit ng data o gumawa ng bagong resource.

Example:

```http
POST /students HTTP/1.1
Content-Type: application/json

{
    "name": "Alex",
    "course": "Computer Science"
}
```

Meaning:

Gusto ng client na magdagdag ng bagong student.

## 3.4 PUT Method

Ginagamit ang `PUT` para gumawa o mag-replace ng resource sa isang target URI.

Example:

```http
PUT /students/1 HTTP/1.1
Content-Type: application/json

{
    "name": "Alex",
    "course": "Information Technology"
}
```

Sa typical REST API, nire-replace nito ang buong representation ng resource.

## 3.5 PATCH Method

Ginagamit ang `PATCH` para mag-apply ng partial update sa resource.

Example:

```http
PATCH /students/1 HTTP/1.1
Content-Type: application/json

{
    "course": "Information Technology"
}
```

Sa example, course lang ang gustong baguhin.

## 3.6 DELETE Method

Ginagamit ang `DELETE` para mag-request ng deletion ng resource.

Example:

```http
DELETE /students/1 HTTP/1.1
```

Meaning:

Gusto ng client na i-delete ang student na may ID na `1`.

## 3.7 CRUD and HTTP Methods

Ang CRUD ay short for:

- Create
- Read
- Update
- Delete

Common mapping:

| CRUD | HTTP Method |
|---|---|
| Create | POST |
| Read | GET |
| Update | PUT / PATCH |
| Delete | DELETE |

---

# Lesson 04 — HTTP Status Codes

## 4.1 What are HTTP Status Codes?

Ang **HTTP Status Code** ay numeric code na nagpapakita kung ano ang nangyari sa request ng client.

Halimbawa:

Kapag successful ang request, puwedeng magbalik ang server ng `200 OK`.

Kapag hindi mahanap ang requested resource, puwedeng magbalik ng `404 Not Found`.

## 4.2 Categories of Status Codes

| Category | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

## 4.3 Common Status Codes

### 2xx — Success

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |

### 3xx — Redirection

| Code | Meaning |
|---|---|
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |

### 4xx — Client Error

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 422 | Unprocessable Content |

### 5xx — Server Error

| Code | Meaning |
|---|---|
| 500 | Internal Server Error |
| 501 | Not Implemented |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

## 4.4 Using Status Codes in Node.js

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.end("Request successful!");
});

server.listen(3000);
```

Puwede ring gamitin ang:

```javascript
res.writeHead(200, {
    "Content-Type": "text/plain"
});
```

Dito, sine-set natin ang status code at response headers.

**Important:** Pumili ng status code na tugma sa actual result ng request.

---

# Lesson 05 — Request and Response

## 5.1 What is a Request?

Ang **request** ay message na ipinapadala ng client sa server.

May important parts ito:

1. HTTP Method
2. URL / Path
3. Headers
4. Optional Body

Example:

```http
POST /students HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{
    "name": "Alex"
}
```

## 5.2 What is a Response?

Ang **response** ay message na ibinabalik ng server sa client.

May important parts ito:

1. Status Code
2. Headers
3. Optional Body

Example:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
    "message": "Student created successfully!"
}
```

## 5.3 Understanding req and res

Sa Node.js HTTP module, karaniwang ganito ang callback:

```javascript
(req, res) => {
    // Handle request
}
```

- `req` — incoming request mula sa client.
- `res` — response na ipapadala ng server sa client.

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    console.log("Request received!");

    res.end("Hello Client!");
});

server.listen(3000);
```

Kapag may nag-access sa server, tatakbo ang callback.

## 5.4 Important Request Properties

| Property | Purpose |
|---|---|
| `req.method` | HTTP method |
| `req.url` | Requested URL path |
| `req.headers` | Request headers |
| `req.socket.remoteAddress` | Remote client address |

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    console.log("Method:", req.method);
    console.log("URL:", req.url);
    console.log("Headers:", req.headers);

    res.end("Request received!");
});

server.listen(3000);
```

## 5.5 Important Response Methods

| Method / Property | Purpose |
|---|---|
| `res.statusCode` | Mag-set ng status code |
| `res.setHeader()` | Mag-set ng response header |
| `res.writeHead()` | Mag-set ng status at headers |
| `res.write()` | Mag-send ng response data |
| `res.end()` | Tapusin ang response |

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.statusCode = 200;

    res.setHeader("Content-Type", "text/plain");

    res.write("Hello ");
    res.write("from Node.js!");

    res.end();
});

server.listen(3000);
```

Response body:

```text
Hello from Node.js!
```

**Important:** Dapat matapos ang response gamit ang `res.end()`. Kung hindi, maaaring patuloy na maghintay ang client sa response.

---

# Lesson 06 — Node.js HTTP Module

## 6.1 What is the HTTP Module?

Ang `http` ay built-in module ng Node.js na ginagamit para gumawa ng HTTP servers at mag-handle ng HTTP communication.

Hindi mo kailangang mag-install ng package gamit ang NPM.

Import:

```javascript
const http = require("node:http");
```

Kung ES Modules ang gamit mo:

```javascript
import http from "node:http";
```

## 6.2 Important HTTP Methods

| Method | Purpose |
|---|---|
| `http.createServer()` | Gumawa ng HTTP server |
| `server.listen()` | Simulan ang server at makinig sa port |
| `server.close()` | Isara ang server |
| `http.request()` | Gumawa ng HTTP request |
| `http.get()` | Gumawa ng GET request |

Sa phase na ito, magfo-focus tayo sa `createServer()` at `listen()`.

## 6.3 Basic HTTP Module Example

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.end("Hello from HTTP Module!");
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

Kapag pinatakbo mo ito, makikita sa terminal:

```text
Server running at http://localhost:3000
```

Buksan ang browser:

```text
http://localhost:3000
```

Makikita mo:

```text
Hello from HTTP Module!
```

---

# Lesson 07 — Creating a Web Server

## 7.1 What is a Web Server?

Ang web server ay software na tumatanggap at sumasagot sa HTTP requests.

Gagamitin natin ang Node.js para gumawa ng basic web server.

## 7.2 Create a Project

Gumawa ng folder:

```text
node-http-server/
```

Sa loob nito, gumawa ng:

```text
node-http-server/
│
└── server.js
```

## 7.3 Create server.js

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.statusCode = 200;

    res.setHeader("Content-Type", "text/plain");

    res.end("Welcome to my Node.js Server!");
});

server.listen(3000, () => {
    console.log("Server is running on port 3000");
});
```

## 7.4 Run the Server

Sa terminal:

```bash
node server.js
```

Output:

```text
Server is running on port 3000
```

Buksan ang browser:

```text
http://localhost:3000
```

Response:

```text
Welcome to my Node.js Server!
```

## 7.5 Understanding localhost and Port

Ang `localhost` ay hostname na tumutukoy sa local computer mo.

Ang `3000` naman ay port number na ginagamit ng server.

```javascript
server.listen(3000);
```

Ibig sabihin, nakikinig ang server sa port `3000`.

**Note:** Kung ginagamit na ng ibang application ang port, maaaring magkaroon ng `EADDRINUSE` error.

---

# Lesson 08 — Handling GET Requests

## 8.1 What is a GET Request?

Ang GET request ay ginagamit para kumuha ng data mula sa server.

Example:

```http
GET / HTTP/1.1
```

## 8.2 Handling GET Using req.method

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "GET") {
        res.statusCode = 200;

        res.setHeader("Content-Type", "text/plain");

        res.end("GET request received!");
    }
});

server.listen(3000, () => {
    console.log("Server running...");
});
```

Kapag nag-access ka sa:

```text
http://localhost:3000
```

Response:

```text
GET request received!
```

## 8.3 Handling Different GET Routes

Sa actual application, hindi lang isang URL ang hinahandle natin.

Example:

- `/` — Home
- `/about` — About
- `/users` — Users

Code:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "GET" && req.url === "/") {
        res.end("Home Page");
    }

    else if (req.method === "GET" && req.url === "/about") {
        res.end("About Page");
    }

    else if (req.method === "GET" && req.url === "/users") {
        res.end("Users Page");
    }

    else {
        res.statusCode = 404;
        res.end("Page Not Found");
    }
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

Try these URLs:

```text
http://localhost:3000/
http://localhost:3000/about
http://localhost:3000/users
```

## 8.4 Why Check Both Method and URL?

Dahil magkaibang request ang:

```http
GET /users
```

at:

```http
POST /users
```

Pareho ang path, pero magkaiba ang purpose.

Kaya magandang i-check ang method at URL.

---

# Lesson 09 — Handling POST Requests

## 9.1 What is a POST Request?

Ang POST request ay ginagamit para mag-submit ng data sa server.

Halimbawa, kapag nag-register ang user, maaaring magpadala ang client ng:

```json
{
    "name": "Alex",
    "email": "alex@example.com"
}
```

## 9.2 Understanding Request Body

Ang request body ay data na ipinapadala ng client sa server.

Sa Node.js HTTP module, ang incoming request body ay dumarating bilang stream.

Kaya kailangan nating kolektahin ang chunks ng data bago natin ito ma-parse.

## 9.3 Handling POST Request

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "POST" && req.url === "/users") {
        let body = "";

        req.on("data", (chunk) => {
            body += chunk;
        });

        req.on("end", () => {
            console.log("Received Data:", body);

            res.statusCode = 201;
            res.setHeader("Content-Type", "text/plain");

            res.end("User received successfully!");
        });

        req.on("error", (error) => {
            console.error("Request error:", error);

            if (!res.headersSent) {
                res.statusCode = 400;
                res.end("Request error");
            }
        });
    }

    else {
        res.statusCode = 404;
        res.end("Route not found");
    }
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### Explanation

**Step 1 — Create an Empty String**

```javascript
let body = "";
```

Dito natin pagsasamahin ang incoming request data.

**Step 2 — Listen for Data**

```javascript
req.on("data", (chunk) => {
    body += chunk;
});
```

Dumarating ang request body bilang chunks.

Idinadagdag natin ang bawat chunk sa `body`.

**Step 3 — Listen for End**

```javascript
req.on("end", () => {
```

Kapag wala nang incoming data, tatakbo ang callback.

Dito natin puwedeng i-process ang complete request body.

**Step 4 — Send a Response**

```javascript
res.end("User received successfully!");
```

Ibinabalik natin ang response sa client.

## 9.4 Testing POST Requests

Puwede kang gumamit ng API testing tool o command line.

Example gamit ang cURL:

```bash
curl -X POST http://localhost:3000/users \
-H "Content-Type: text/plain" \
-d "Hello from client"
```

Makikita sa server terminal:

```text
Received Data: Hello from client
```

Response:

```text
User received successfully!
```

**Important:** Ang example sa lesson na ito ay basic demonstration lang. Sa production, kailangang maglagay ng request body size limit, validation, at proper error handling.

---

# Lesson 10 — Working with Request Headers

## 10.1 What are HTTP Headers?

Ang HTTP headers ay additional information na kasama sa request o response.

Examples:

- Content-Type
- Authorization
- Accept
- User-Agent
- Content-Length

## 10.2 Common Request Headers

| Header | Purpose |
|---|---|
| Content-Type | Format ng request body |
| Accept | Format na gustong matanggap ng client |
| Authorization | Authentication credentials |
| User-Agent | Information tungkol sa client application |
| Content-Length | Size ng request body in bytes |

## 10.3 Reading Request Headers

Sa Node.js, ginagamit ang:

```javascript
req.headers
```

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    console.log("Content-Type:", req.headers["content-type"]);
    console.log("User-Agent:", req.headers["user-agent"]);

    res.end("Headers received!");
});

server.listen(3000, () => {
    console.log("Server running...");
});
```

Puwede ring gamitin ang:

```javascript
req.headers["authorization"]
```

para basahin ang Authorization header.

**Security note:** Huwag i-print o i-log ang passwords, access tokens, at iba pang sensitive credentials.

## 10.4 Setting Response Headers

Gamitin ang `res.setHeader()`.

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.statusCode = 200;

    res.setHeader("Content-Type", "text/plain");
    res.setHeader("X-App-Name", "Node HTTP Server");

    res.end("Response headers added!");
});

server.listen(3000);
```

Ang `X-App-Name` ay custom header na ginawa natin.

---

# Lesson 11 — Handling JSON Data

## 11.1 What is JSON?

Ang JSON ay short for JavaScript Object Notation.

Ginagamit ito para mag-store at mag-exchange ng structured data.

Example:

```json
{
    "name": "Alex",
    "age": 17,
    "course": "Computer Science"
}
```

Sa backend development, common na JSON ang format na ipinapadala ng frontend sa server at ibinabalik ng server sa frontend.

## 11.2 Sending JSON Response

Kapag magpapadala tayo ng JSON response, gamitin ang:

```javascript
res.setHeader("Content-Type", "application/json");
```

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    const user = {
        name: "Alex",
        age: 17,
        course: "Computer Science"
    };

    res.statusCode = 200;

    res.setHeader("Content-Type", "application/json");

    res.end(JSON.stringify(user));
});

server.listen(3000, () => {
    console.log("Server running...");
});
```

Response:

```json
{
    "name": "Alex",
    "age": 17,
    "course": "Computer Science"
}
```

### Explanation

```javascript
JSON.stringify(user)
```

Kinokonvert nito ang JavaScript object into JSON string.

Kailangan ito dahil string o Buffer ang ipinapadala natin sa `res.end()`.

## 11.3 Reading JSON from POST Request

Kapag JSON ang ipinapadala ng client, kailangan nating i-parse ang request body.

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.method === "POST" && req.url === "/users") {
        let body = "";

        req.on("data", (chunk) => {
            body += chunk;
        });

        req.on("end", () => {
            try {
                const user = JSON.parse(body);

                console.log("Name:", user.name);
                console.log("Email:", user.email);

                res.statusCode = 201;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    message: "User created successfully!",
                    user: user
                }));

            } catch (error) {
                res.statusCode = 400;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    error: "Invalid JSON"
                }));
            }
        });

        req.on("error", (error) => {
            console.error("Request error:", error);

            if (!res.headersSent) {
                res.statusCode = 400;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    error: "Unable to read request"
                }));
            }
        });
    }

    else {
        res.statusCode = 404;
        res.setHeader("Content-Type", "application/json");

        res.end(JSON.stringify({
            error: "Route not found"
        }));
    }
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

## 11.4 Testing JSON POST Request

Gamit ang cURL:

```bash
curl -X POST http://localhost:3000/users \
-H "Content-Type: application/json" \
-d "{\"name\":\"Alex\",\"email\":\"alex@example.com\"}"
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

### Important Concepts

```javascript
JSON.parse(body);
```

Converts JSON string into a JavaScript value.

```javascript
JSON.stringify(user);
```

Converts a JavaScript value into a JSON string.

Remember:

| Method | Purpose |
|---|---|
| `JSON.parse()` | JSON string → JavaScript value |
| `JSON.stringify()` | JavaScript value → JSON string |

---

# Practice Exercises

Subukan mong sagutan ang exercises bago pumunta sa final project.

## Exercise 01 — Basic HTTP Server

Requirements:

- Gumawa ng `server.js`.
- Import ang `node:http`.
- Gumawa ng server.
- Gumamit ng port `3000`.
- Magbalik ng `Hello World!`.

Expected response:

```text
Hello World!
```

## Exercise 02 — Multiple GET Routes

Gumawa ng routes:

- `/` — Home Page
- `/about` — About Page
- `/contact` — Contact Page

Requirements:

- Gumamit ng `req.method`.
- Gumamit ng `req.url`.
- Magbalik ng `404` kapag unknown ang route.

## Exercise 03 — HTTP Status Codes

Gumawa ng routes:

- `/success` — Status `200`
- `/created` — Status `201`
- `/not-found` — Status `404`

Requirements:

- I-set ang `res.statusCode`.
- Magbalik ng meaningful response.

## Exercise 04 — JSON Response

Gumawa ng GET route:

```text
/api/student
```

Requirements:

- Magbalik ng student object.
- Gumamit ng `JSON.stringify()`.
- Gumamit ng `Content-Type: application/json`.

Expected JSON:

```json
{
    "id": 1,
    "name": "Alex",
    "course": "Computer Science"
}
```

## Exercise 05 — POST Request

Gumawa ng POST route:

```text
/api/students
```

Requirements:

- Basahin ang incoming request body.
- I-parse ang JSON.
- I-display ang student name at course.
- Magbalik ng status `201`.

## Exercise 06 — Request Headers

Requirements:

- Basahin ang `Content-Type`.
- Basahin ang `User-Agent`.
- Magbalik ng response na may custom header na `X-App-Name`.

## Exercise 07 — Invalid JSON

Requirements:

- Gumawa ng POST route.
- Subukang mag-send ng invalid JSON.
- Gumamit ng `try...catch`.
- Magbalik ng status `400`.

---

# Final Project — Student REST API (Without Express.js)

## Project Goal

Gumawa ng basic Student API gamit ang built-in Node.js HTTP module.

Sa project na ito, gagawa tayo ng API na kayang:

1. Kunin ang lahat ng students.
2. Kunin ang isang student gamit ang ID.
3. Magdagdag ng student.
4. Mag-update ng student.
5. Mag-delete ng student.

Gagamit muna tayo ng in-memory array. Ibig sabihin, mawawala ang records kapag na-restart ang server.

## Project Structure

```text
student-api/
│
└── server.js
```

## Step 01 — Create server.js

```javascript
const http = require("node:http");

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

const server = http.createServer((req, res) => {
    const url = new URL(req.url, `http://${req.headers.host}`);

    const pathname = url.pathname;

    // GET ALL STUDENTS
    if (req.method === "GET" && pathname === "/students") {
        res.statusCode = 200;
        res.setHeader("Content-Type", "application/json");

        res.end(JSON.stringify(students));
    }

    // GET ONE STUDENT
    else if (req.method === "GET" && pathname.startsWith("/students/")) {
        const id = Number(pathname.split("/")[2]);

        const student = students.find((student) => {
            return student.id === id;
        });

        res.setHeader("Content-Type", "application/json");

        if (!student) {
            res.statusCode = 404;

            res.end(JSON.stringify({
                message: "Student not found"
            }));

            return;
        }

        res.statusCode = 200;

        res.end(JSON.stringify(student));
    }

    // CREATE STUDENT
    else if (req.method === "POST" && pathname === "/students") {
        let body = "";

        req.on("data", (chunk) => {
            body += chunk;
        });

        req.on("end", () => {
            try {
                const data = JSON.parse(body);

                if (
                    typeof data.name !== "string" ||
                    !data.name.trim() ||
                    typeof data.course !== "string" ||
                    !data.course.trim()
                ) {
                    res.statusCode = 400;
                    res.setHeader("Content-Type", "application/json");

                    res.end(JSON.stringify({
                        message: "Name and course are required"
                    }));

                    return;
                }

                const newStudent = {
                    id: students.length > 0
                        ? Math.max(...students.map(student => student.id)) + 1
                        : 1,
                    name: data.name.trim(),
                    course: data.course.trim()
                };

                students.push(newStudent);

                res.statusCode = 201;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    message: "Student created successfully",
                    student: newStudent
                }));

            } catch (error) {
                res.statusCode = 400;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    message: "Invalid JSON"
                }));
            }
        });
    }

    // UPDATE STUDENT
    else if (req.method === "PUT" && pathname.startsWith("/students/")) {
        const id = Number(pathname.split("/")[2]);

        let body = "";

        req.on("data", (chunk) => {
            body += chunk;
        });

        req.on("end", () => {
            try {
                const data = JSON.parse(body);

                const student = students.find((student) => {
                    return student.id === id;
                });

                res.setHeader("Content-Type", "application/json");

                if (!student) {
                    res.statusCode = 404;

                    res.end(JSON.stringify({
                        message: "Student not found"
                    }));

                    return;
                }

                if (
                    typeof data.name !== "string" ||
                    !data.name.trim() ||
                    typeof data.course !== "string" ||
                    !data.course.trim()
                ) {
                    res.statusCode = 400;

                    res.end(JSON.stringify({
                        message: "Name and course are required"
                    }));

                    return;
                }

                student.name = data.name.trim();
                student.course = data.course.trim();

                res.statusCode = 200;

                res.end(JSON.stringify({
                    message: "Student updated successfully",
                    student: student
                }));

            } catch (error) {
                res.statusCode = 400;
                res.setHeader("Content-Type", "application/json");

                res.end(JSON.stringify({
                    message: "Invalid JSON"
                }));
            }
        });
    }

    // DELETE STUDENT
    else if (req.method === "DELETE" && pathname.startsWith("/students/")) {
        const id = Number(pathname.split("/")[2]);

        const studentIndex = students.findIndex((student) => {
            return student.id === id;
        });

        res.setHeader("Content-Type", "application/json");

        if (studentIndex === -1) {
            res.statusCode = 404;

            res.end(JSON.stringify({
                message: "Student not found"
            }));

            return;
        }

        const deletedStudent = students.splice(studentIndex, 1)[0];

        res.statusCode = 200;

        res.end(JSON.stringify({
            message: "Student deleted successfully",
            student: deletedStudent
        }));
    }

    // UNKNOWN ROUTE
    else {
        res.statusCode = 404;
        res.setHeader("Content-Type", "application/json");

        res.end(JSON.stringify({
            message: "Route not found"
        }));
    }
});

server.listen(3000, () => {
    console.log("Student API running at http://localhost:3000");
});
```

**Note:** Simplified learning project ito. Sa production, kailangan pa ng request body size limits, stricter validation, handling ng malformed URLs at IDs, at centralized error handling.

## Step 02 — Run the Server

Sa terminal:

```bash
node server.js
```

Output:

```text
Student API running at http://localhost:3000
```

## Step 03 — Test the API

Puwede kang gumamit ng cURL o API testing tool.

### 1. GET All Students

Request:

```http
GET http://localhost:3000/students
```

Response:

```json
[
    {
        "id": 1,
        "name": "Alex",
        "course": "Computer Science"
    },
    {
        "id": 2,
        "name": "Jordan",
        "course": "Information Technology"
    }
]
```

### 2. GET One Student

Request:

```http
GET http://localhost:3000/students/1
```

Response:

```json
{
    "id": 1,
    "name": "Alex",
    "course": "Computer Science"
}
```

### 3. POST — Create Student

Request:

```http
POST http://localhost:3000/students
```

Body:

```json
{
    "name": "Taylor",
    "course": "Software Engineering"
}
```

Response:

```json
{
    "message": "Student created successfully",
    "student": {
        "id": 3,
        "name": "Taylor",
        "course": "Software Engineering"
    }
}
```

### 4. PUT — Update Student

Request:

```http
PUT http://localhost:3000/students/1
```

Body:

```json
{
    "name": "Alex",
    "course": "Backend Development"
}
```

Response:

```json
{
    "message": "Student updated successfully",
    "student": {
        "id": 1,
        "name": "Alex",
        "course": "Backend Development"
    }
}
```

### 5. DELETE — Delete Student

Request:

```http
DELETE http://localhost:3000/students/1
```

Response:

```json
{
    "message": "Student deleted successfully",
    "student": {
        "id": 1,
        "name": "Alex",
        "course": "Backend Development"
    }
}
```

---

# Project Challenges

Kapag gumagana na ang basic API, subukan mong idagdag ang mga features na ito:

1. **Search Student** — Maghanap ng student gamit ang name.
2. **PATCH Method** — Mag-update ng isang field lang, tulad ng course.
3. **Duplicate Validation** — Pigilan ang duplicate student records.
4. **Query Parameters** — Gumawa ng search tulad ng `/students?course=Computer%20Science`.
5. **Persistent Storage** — I-save ang student records sa JSON file gamit ang `fs/promises`.
6. **Centralized Error Handling** — Gumawa ng reusable function para sa JSON error responses.

---

# Phase 07 — Summary Checklist

Pagkatapos ng phase na ito, dapat kaya mo nang:

- [ ] Ipaliwanag kung ano ang HTTP.
- [ ] I-differentiate ang client at server.
- [ ] Maintindihan ang HTTP methods.
- [ ] Maintindihan ang HTTP status codes.
- [ ] I-explain ang request at response.
- [ ] Mag-import ng Node.js HTTP module.
- [ ] Gumawa ng basic web server.
- [ ] Mag-handle ng GET requests.
- [ ] Mag-handle ng POST requests.
- [ ] Magbasa ng request headers.
- [ ] Mag-send ng response headers.
- [ ] Magbasa ng JSON request body.
- [ ] Magbalik ng JSON response.
- [ ] Gumawa ng basic API without Express.js.

---

# Important Concepts to Remember

| Concept | Purpose |
|---|---|
| HTTP | Communication protocol between client and server |
| Client | Nagpapadala ng requests |
| Server | Tumatanggap at nagpo-process ng requests |
| GET | Kumuha ng data |
| POST | Mag-submit o gumawa ng resource |
| PUT | Mag-replace ng resource |
| PATCH | Mag-partial update |
| DELETE | Mag-delete ng resource |
| Status Code | Result ng HTTP request |
| Request | Message mula sa client |
| Response | Message mula sa server |
| Headers | Additional information sa request o response |
| Request Body | Data na ipinapadala ng client |
| `http.createServer()` | Gumagawa ng HTTP server |
| `req` | Incoming request |
| `res` | Outgoing response |

**Congratulations! Natapos mo na ang Phase 07 — HTTP Module and Web Server.**

# Next Recommended Phase



