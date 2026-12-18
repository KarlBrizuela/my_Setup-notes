# NODE.JS ROADMAP
# PHASE 03 — NODE.JS MODULES



**Goal:** Matutunan kung paano hatiin ang code sa iba't ibang files, gumawa ng reusable modules, at gumamit ng CommonJS at ES Modules sa Node.js.

---

# TABLE OF CONTENTS

1. Lesson 01 — What are Modules?
2. Lesson 02 — Built-in Modules
3. Lesson 03 — CommonJS Modules
4. Lesson 04 — require()
5. Lesson 05 — module.exports
6. Lesson 06 — ES Modules
7. Lesson 07 — import and export
8. Lesson 08 — CommonJS vs ES Modules
9. Lesson 09 — Creating Custom Modules
10. Phase 03 — Final Review
11. Phase 03 — Practical Project

---

# LESSON 01 — WHAT ARE MODULES?

## 1.1 What is a Module?

Ang **Module** ay isang reusable piece of code na puwede nating gamitin sa iba't ibang parts ng application natin.

Sa Node.js, puwede tayong gumawa ng separate JavaScript files at gamitin ang code nila sa ibang JavaScript files.

Imagine na gumagawa ka ng application.

May functionality ka para sa:

- User management.
- Authentication.
- Database connection.
- Product management.
- Payment processing.
- Utility functions.

Kung lahat ng code ay nasa iisang file, magiging mahirap itong i-maintain kapag lumaki ang application.

Dito pumapasok ang Modules.

Instead na ilagay lahat sa isang file, puwede nating paghiwa-hiwalayin ang code.

## 1.2 Why Do We Need Modules?

Imagine na ganito ang application mo:

```text
my-project/
│
└── app.js
```

At lahat ng functionality ay nasa `app.js`.

```javascript
// User functionality

function getUser() {
    console.log("Getting user...");
}

// Product functionality

function getProducts() {
    console.log("Getting products...");
}

// Authentication functionality

function login() {
    console.log("User logged in");
}

// Payment functionality

function processPayment() {
    console.log("Processing payment...");
}
```

Habang lumalaki ang application, mas maraming functions ang idaragdag mo.

Eventually, magiging mahirap nang hanapin at ayusin ang code.

Mas magandang approach:

```text
my-project/
│
├── app.js
│
├── users/
│   └── user.js
│
├── products/
│   └── product.js
│
├── auth/
│   └── auth.js
│
└── payments/
    └── payment.js
```

Ngayon, separated na ang responsibilities ng bawat file.

## 1.3 What is Code Reusability?

Ang code reusability ay concept kung saan puwede mong gamitin ulit ang existing code instead na gumawa ng duplicate code.

Example:

May function ka para mag-add ng dalawang numbers.

```javascript
function add(a, b) {
    return a + b;
}
```

Instead na i-copy-paste ito sa bawat file, puwede mo itong ilagay sa isang module at gamitin sa ibang files.

Benefits:

1. Less duplicate code.
2. Easier maintenance.
3. Better organization.
4. Easier debugging.
5. Easier collaboration.

## 1.4 Types of Modules in Node.js

May tatlong common categories ng modules na kailangan mong malaman.

### A. Built-in Modules

Ito ang modules na provided mismo ng Node.js.

Examples:

- `fs`
- `path`
- `os`
- `http`
- `events`

Hindi mo na kailangang i-install gamit ang NPM.

### B. Third-party Modules

Ito ang packages na ginawa ng external developers at puwede mong i-install gamit ang NPM.

Examples:

- Express
- Mongoose
- dotenv
- cors

### C. Custom Modules

Ito naman ang modules na ikaw mismo ang gagawa.

Example:

```text
project/
│
├── app.js
│
└── calculator.js
```

Ang `calculator.js` ay custom module na ginawa mo.

## 1.5 Simple Example of Modules

Create two files:

```text
module-practice/
│
├── app.js
└── message.js
```

Inside `message.js`:

```javascript
function sayHello() {
    console.log("Hello from message.js");
}
```

Sa ngayon, hindi pa natin ma-a-access ang function na ito sa `app.js` dahil hindi pa natin ito ine-export.

Pag-aaralan natin ang exporting at importing sa next lessons.

## LESSON 01 SUMMARY

- A module is a reusable piece of code.
- Modules help organize large applications.
- Modules reduce code duplication.
- Node.js supports built-in, third-party, and custom modules.
- JavaScript files can be separated based on their responsibilities.

### LESSON 01 EXERCISE

Answer the following:

1. What is a module?
2. Why do we need modules?
3. What is code reusability?
4. What are the three common categories of modules?
5. Give three examples of built-in modules.
6. Give three examples of third-party modules.
7. What is a custom module?

---

# LESSON 02 — BUILT-IN MODULES

## 2.1 What are Built-in Modules?

Ang **Built-in Modules** ay modules na kasama na sa Node.js.

Meaning, hindi mo na kailangang mag-install ng external package para magamit ang mga ito.

Examples:

| Module | Purpose |
|---|---|
| fs | File System operations |
| path | File and directory paths |
| os | Operating System information |
| http | Creating HTTP servers and handling HTTP |
| events | Working with events |
| url | Working with URLs |
| crypto | Cryptographic functionality |

Official documentation:

https://nodejs.org/api/

## 2.2 How to Use Built-in Modules

Sa CommonJS, ginagamit natin ang `require()` para mag-load ng built-in modules.

Example:

```javascript
const os = require("node:os");

console.log(os.platform());
```

Output depends on your operating system.

Explanation:

- `const` — declares a variable.
- `os` — variable na maglalaman ng imported module.
- `require()` — naglo-load ng module.
- `"node:os"` — Node.js built-in OS module.
- `os.platform()` — returns the operating system platform.

Note:

Ang `node:` prefix ay recommended explicit way para i-reference ang built-in modules.

## 2.3 The fs Module

Ang `fs` ay nangangahulugang File System.

Ginagamit ito para mag-manage ng files.

Examples:

- Create files.
- Read files.
- Update files.
- Delete files.
- Rename files.

### Example 1 — Creating a File

Create:

```text
app.js
```

Code:

```javascript
const fs = require("node:fs");

fs.writeFileSync("sample.txt", "Hello Node.js!");

console.log("File created successfully!");
```

Run:

```bash
node app.js
```

Output:

```text
File created successfully!
```

May bagong file na rin na:

```text
sample.txt
```

Content:

```text
Hello Node.js!
```

Explanation:

- `writeFileSync()` — writes data to a file.
- `sample.txt` — filename.
- `"Hello Node.js!"` — content na ise-save.
- `Sync` — synchronous version ng operation.

Important:

Kapag existing na ang file, papalitan ng `writeFileSync()` ang existing content nito.

### Example 2 — Reading a File

```javascript
const fs = require("node:fs");

const data = fs.readFileSync("sample.txt", "utf8");

console.log(data);
```

Output:

```text
Hello Node.js!
```

Explanation:

- `readFileSync()` — reads a file synchronously.
- `"sample.txt"` — file na babasahin.
- `"utf8"` — encoding para mabasa ang content bilang text.
- `data` — variable na naglalaman ng file content.

### Example 3 — Updating a File

```javascript
const fs = require("node:fs");

fs.appendFileSync("sample.txt", "\nWelcome to Node.js!");

console.log("File updated!");
```

Output:

```text
File updated!
```

Updated file content:

```text
Hello Node.js!
Welcome to Node.js!
```

Ang `appendFileSync()` ay nagdadagdag ng content sa existing file.

### Example 4 — Deleting a File

```javascript
const fs = require("node:fs");

fs.unlinkSync("sample.txt");

console.log("File deleted!");
```

Output:

```text
File deleted!
```

Important:

Careful sa paggamit ng delete operations. Siguraduhing tama ang file na dine-delete mo.

## 2.4 The path Module

Ang `path` module ay ginagamit para mag-work with file and directory paths.

Example:

```javascript
const path = require("node:path");

const filePath = path.join("users", "profile", "user.txt");

console.log(filePath);
```

Output sa Windows:

```text
users\profile\user.txt
```

Sa ibang operating systems, maaaring `/` ang path separator.

Bakit ginagamit ang `path.join()`?

Dahil iba-iba ang path separators depende sa operating system.

Instead na manually gumawa ng paths, si Node.js na ang bahala sa tamang format.

### Other Useful path Methods

#### path.basename()

Kinukuha ang filename.

```javascript
const path = require("node:path");

console.log(path.basename("users/profile/user.txt"));
```

Output:

```text
user.txt
```

#### path.dirname()

Kinukuha ang directory portion.

```javascript
console.log(path.dirname("users/profile/user.txt"));
```

Output:

```text
users/profile
```

#### path.extname()

Kinukuha ang file extension.

```javascript
console.log(path.extname("user.txt"));
```

Output:

```text
.txt
```

#### path.resolve()

Gumagawa ng absolute path.

```javascript
const path = require("node:path");

console.log(path.resolve("app.js"));
```

Output:

```text
C:\...\your-project\app.js
```

Actual output depends on your project location.

## 2.5 The os Module

Ang `os` module ay nagbibigay ng information tungkol sa operating system.

Example:

```javascript
const os = require("node:os");

console.log(os.platform());
console.log(os.arch());
console.log(os.hostname());
console.log(os.totalmem());
```

Possible output:

```text
win32
x64
DESKTOP-PC
16777216000
```

Sample output lamang ito.

Useful methods:

| Method | Purpose |
|---|---|
| `os.platform()` | Operating system platform |
| `os.arch()` | CPU architecture |
| `os.hostname()` | Computer hostname |
| `os.totalmem()` | Total system memory |
| `os.freemem()` | Available free memory |
| `os.cpus()` | CPU information |
| `os.homedir()` | User home directory |

## 2.6 The http Module

Ang `http` module ay built-in module na ginagamit para gumawa ng HTTP servers.

Example:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Hello from Node.js HTTP Server!");
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Run:

```bash
node app.js
```

Open browser:

```text
http://localhost:3000
```

Response:

```text
Hello from Node.js HTTP Server!
```

Explanation:

- `createServer()` — creates an HTTP server.
- `req` — incoming request.
- `res` — outgoing response.
- `writeHead()` — sets HTTP response status and headers.
- `end()` — finishes the response.
- `listen()` — starts listening for requests.

## 2.7 The events Module

Ang `events` module ay ginagamit para gumawa at mag-handle ng events.

Example:

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("userLogin", () => {
    console.log("A user has logged in!");
});

eventEmitter.emit("userLogin");
```

Output:

```text
A user has logged in!
```

Explanation:

- `EventEmitter` — class for creating event emitters.
- `new EventEmitter()` — creates an instance.
- `.on()` — registers an event listener.
- `.emit()` — triggers an event.

## LESSON 02 SUMMARY

- Built-in modules are included with Node.js.
- You do not need NPM to install them.
- `fs` handles file operations.
- `path` handles file paths.
- `os` provides operating system information.
- `http` creates HTTP servers.
- `events` handles event-driven programming.

### LESSON 02 EXERCISE

Create a project named:

```text
built-in-modules/
│
└── app.js
```

Requirements:

1. Import the `os` module.
2. Display the operating system platform.
3. Display CPU architecture.
4. Import the `path` module.
5. Display the current filename.
6. Display the file extension.
7. Import the `fs` module.
8. Create a text file.
9. Read the text file.
10. Display its content.

---

# LESSON 03 — COMMONJS MODULES

## 3.1 What is CommonJS?

Ang **CommonJS** ay module system na matagal nang ginagamit sa Node.js.

Ito ang traditional module system ng Node.js.

Sa CommonJS, dalawang importanteng concepts ang kailangan mong malaman:

1. `require()`
2. `module.exports`

Ang `require()` ay ginagamit para mag-load ng module.

Ang `module.exports` naman ay ginagamit para i-export ang functionality ng isang module.

## 3.2 Why Do We Need CommonJS?

Imagine na mayroon kang dalawang files:

```text
my-project/
│
├── app.js
└── calculator.js
```

Sa `calculator.js`, may function ka:

```javascript
function add(a, b) {
    return a + b;
}
```

Gusto mong gamitin ang function sa `app.js`.

Paano?

Kailangan mong i-export ang function sa `calculator.js` at i-require ito sa `app.js`.

## 3.3 First CommonJS Example

Inside `calculator.js`:

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

Inside `app.js`:

```javascript
const add = require("./calculator");

console.log(add(10, 5));
```

Run:

```bash
node app.js
```

Output:

```text
15
```

Congratulations!

Nakagawa ka na ng sarili mong CommonJS module.

## 3.4 Understanding the File Path

Notice this:

```javascript
require("./calculator");
```

Bakit may `./`?

Ang `./` ay nangangahulugang current directory.

Meaning, hinahanap ni Node.js ang `calculator.js` sa same folder ng current file.

Other path examples:

| Path | Meaning |
|---|---|
| `./calculator` | Current directory |
| `../calculator` | Parent directory |
| `./utils/helper` | utils folder inside current directory |

Important:

Ang relative path ay based sa location ng file na gumagawa ng `require()`.

## 3.5 CommonJS Module Scope

Sa CommonJS, bawat module ay may sariling module scope.

Meaning, hindi automatic na globally accessible ang variables at functions sa isang file.

Example:

`calculator.js`

```javascript
const secretNumber = 100;

function add(a, b) {
    return a + b;
}
```

`app.js`

```javascript
console.log(secretNumber);
```

Magkakaroon ito ng error dahil hindi exported ang `secretNumber`.

Hindi automatic na nakikita ng `app.js` ang variables sa `calculator.js`.

Kailangan mong i-export ang gusto mong gamitin.

## LESSON 03 SUMMARY

- CommonJS is a traditional Node.js module system.
- It uses `require()` to load modules.
- It uses `module.exports` to export functionality.
- Every CommonJS file has its own module scope.
- Relative paths identify custom modules.

### LESSON 03 EXERCISE

1. What is CommonJS?
2. What is the purpose of require()?
3. What is the purpose of module.exports?
4. Why do we use `./` when importing a local file?
5. Why can't we automatically access variables from another file?

---

# LESSON 04 — require()

## 4.1 What is require()?

Ang `require()` ay CommonJS function na ginagamit para mag-load ng modules.

Puwede itong mag-load ng:

- Built-in modules.
- Third-party packages.
- Custom modules.

## 4.2 Requiring a Built-in Module

Example:

```javascript
const fs = require("node:fs");

console.log(fs);
```

Dito, nilo-load natin ang built-in File System module.

Hindi na kailangang mag-install gamit ang NPM.

## 4.3 Requiring a Third-party Package

Example:

```javascript
const express = require("express");
```

Gagana ito kapag available ang Express package sa project's module resolution path.

Usually, kailangan mo munang i-install:

```bash
npm install express
```

## 4.4 Requiring a Custom Module

Example folder structure:

```text
project/
│
├── app.js
└── message.js
```

Inside `message.js`:

```javascript
module.exports = "Hello from message.js";
```

Inside `app.js`:

```javascript
const message = require("./message");

console.log(message);
```

Output:

```text
Hello from message.js
```

## 4.5 require() with Objects

Puwede ring object ang i-export natin.

`user.js`

```javascript
const user = {
    name: "Karl",
    age: 18,
    course: "Programming"
};

module.exports = user;
```

`app.js`

```javascript
const user = require("./user");

console.log(user.name);
console.log(user.age);
console.log(user.course);
```

Output:

```text
Karl
18
Programming
```

## 4.6 require() with Functions

`greetings.js`

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

module.exports = greet;
```

`app.js`

```javascript
const greet = require("./greetings");

console.log(greet("Karl"));
```

Output:

```text
Hello, Karl!
```

## 4.7 Important: require() Caches Modules

Ang CommonJS `require()` ay nagca-cache ng successfully loaded modules.

Meaning, kapag na-load na ang isang module, karaniwang nire-reuse ni Node.js ang cached exports kapag nire-require ulit ang parehong resolved module.

Example:

`counter.js`

```javascript
console.log("Counter module loaded");

module.exports = {
    count: 0
};
```

`app.js`

```javascript
const counter1 = require("./counter");
const counter2 = require("./counter");

console.log(counter1 === counter2);
```

Output:

```text
Counter module loaded
true
```

Bakit isang beses lang lumabas ang message?

Dahil na-load at na-cache na ang module after the first require.

Bakit `true`?

Dahil parehong cached exported object ang nire-reuse.

## LESSON 04 SUMMARY

- `require()` loads CommonJS modules.
- It can load built-in, third-party, and custom modules.
- Relative paths are used for custom modules.
- You can require strings, objects, functions, and other exported values.
- CommonJS modules are cached after loading.

### LESSON 04 EXERCISE

Create:

```text
require-practice/
│
├── app.js
├── user.js
└── greeting.js
```

Requirements:

1. Export a user object from `user.js`.
2. Export a greeting function from `greeting.js`.
3. Import both in `app.js`.
4. Display the user's name.
5. Display the greeting message.

---

# LESSON 05 — module.exports

## 5.1 What is module.exports?

Ang `module.exports` ay ginagamit para i-export ang values, functions, objects, at classes mula sa isang CommonJS module.

Para magamit sila ng ibang files, kailangan silang i-export.

## 5.2 Exporting a Single Function

`calculator.js`

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

`app.js`

```javascript
const add = require("./calculator");

console.log(add(10, 20));
```

Output:

```text
30
```

## 5.3 Exporting Multiple Functions

Paano kung gusto mong i-export ang maraming functions?

Example:

`calculator.js`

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

function divide(a, b) {
    return a / b;
}

module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

`app.js`

```javascript
const calculator = require("./calculator");

console.log(calculator.add(10, 5));
console.log(calculator.subtract(10, 5));
console.log(calculator.multiply(10, 5));
console.log(calculator.divide(10, 5));
```

Output:

```text
15
5
50
2
```

Explanation:

```javascript
module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

Nag-e-export tayo ng object na may apat na properties.

Ang shorthand syntax na:

```javascript
{
    add,
    subtract
}
```

ay equivalent sa:

```javascript
{
    add: add,
    subtract: subtract
}
```

## 5.4 Destructuring with require()

Instead na ganito:

```javascript
const calculator = require("./calculator");

console.log(calculator.add(10, 5));
```

Puwede ring ganito:

```javascript
const {
    add,
    subtract
} = require("./calculator");

console.log(add(10, 5));
console.log(subtract(10, 5));
```

Output:

```text
15
5
```

Dito, ginagamit natin ang object destructuring para makuha directly ang exported properties.

Pag-aaralan natin nang mas malalim ang destructuring sa JavaScript fundamentals.

## 5.5 module.exports vs exports

May isa pang syntax na makikita mo:

```javascript
exports.add = add;
```

Ano ang difference nito sa `module.exports`?

Initially, ang `exports` ay reference sa `module.exports`.

Kaya valid ito:

```javascript
function add(a, b) {
    return a + b;
}

exports.add = add;
```

At puwede itong gamitin:

```javascript
const calculator = require("./calculator");

console.log(calculator.add(10, 5));
```

Pero may importanteng difference.

### Correct

```javascript
module.exports = add;
```

### Also Correct

```javascript
exports.add = add;
```

### Incorrect for replacing the entire exported value

```javascript
exports = add;
```

Bakit?

Dahil ang pag-reassign sa `exports` variable ay hindi nagbabago sa `module.exports`.

Kaya hindi ma-e-export ang function gamit ang syntax na iyon.

**Beginner recommendation:** Gamitin muna ang `module.exports` para mas malinaw ang behavior.

## 5.6 Exporting an Object

`user.js`

```javascript
const user = {
    name: "Karl",
    age: 18
};

module.exports = user;
```

`app.js`

```javascript
const user = require("./user");

console.log(user);
```

Output:

```text
{ name: 'Karl', age: 18 }
```

## 5.7 Exporting a Class

Puwede ka ring mag-export ng class.

`Person.js`

```javascript
class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    introduce() {
        console.log(`Hi, I am ${this.name}`);
    }
}

module.exports = Person;
```

`app.js`

```javascript
const Person = require("./Person");

const person1 = new Person("Karl", 18);

person1.introduce();
```

Output:

```text
Hi, I am Karl
```

## LESSON 05 SUMMARY

- `module.exports` exports functionality.
- You can export functions.
- You can export objects.
- You can export multiple functions through an object.
- You can export classes.
- `exports` is initially a reference to `module.exports`.
- Reassigning `exports` alone does not replace `module.exports`.

### LESSON 05 EXERCISE

Create a calculator module.

Requirements:

1. Create `calculator.js`.
2. Create `add()`.
3. Create `subtract()`.
4. Create `multiply()`.
5. Create `divide()`.
6. Export all four functions.
7. Import them into `app.js`.
8. Display the results.

Bonus:

Create a `Person` class and export it using `module.exports`.

---

# LESSON 06 — ES MODULES

## 6.1 What are ES Modules?

Ang **ES Modules (ESM)** ay standard JavaScript module system.

Ito ang modern module system na ginagamit sa modern JavaScript applications.

Instead na gumamit ng:

```javascript
const calculator = require("./calculator");
```

Gumagamit tayo ng:

```javascript
import calculator from "./calculator.js";
```

At instead na:

```javascript
module.exports = calculator;
```

Gumagamit tayo ng:

```javascript
export default calculator;
```

## 6.2 Why Do We Need ES Modules?

CommonJS was widely used in traditional Node.js development.

Pero may standardized module system ang JavaScript na tinatawag na ECMAScript Modules.

Advantages of ESM:

1. Standard JavaScript module syntax.
2. Works in modern browsers.
3. Supports static imports and exports.
4. Supports named exports.
5. Better compatibility with modern JavaScript tooling.

## 6.3 How to Enable ES Modules in Node.js

May iba't ibang ways para gumamit ng ESM.

For beginners, gamitin natin ang `"type": "module"` sa package.json.

Create project:

```text
esm-practice/
│
├── package.json
├── app.js
└── calculator.js
```

Initialize:

```bash
npm init -y
```

Open package.json.

Add:

```json
{
    "name": "esm-practice",
    "version": "1.0.0",
    "type": "module"
}
```

Ang importanteng property dito ay:

```json
"type": "module"
```

Sinasabi nito sa Node.js na i-interpret ang ordinary `.js` files sa package scope na ito as ES modules.

## 6.4 CommonJS vs ESM Syntax

CommonJS:

```javascript
const fs = require("node:fs");

module.exports = fs;
```

ES Modules:

```javascript
import fs from "node:fs";

export default fs;
```

Magkaibang module systems ang mga ito.

Huwag basta paghaluin ang CommonJS at ESM syntax sa iisang module.

## 6.5 Creating an ESM Module

`calculator.js`

```javascript
function add(a, b) {
    return a + b;
}

export default add;
```

`app.js`

```javascript
import add from "./calculator.js";

console.log(add(10, 5));
```

Output:

```text
15
```

Notice:

Sa ESM, ginagamit natin ang `import` at `export`.

Also, explicit ang `.js` extension sa relative import.

Important:

Sa Node.js ESM, normally kailangan mong ilagay ang file extension sa relative imports.

## 6.6 Another Way to Enable ESM

Puwede ring gamitin ang `.mjs` extension.

Example:

```text
app.mjs
calculator.mjs
```

Kapag `.mjs` ang extension, ituturing ito ng Node.js as an ES module.

Common file extensions:

| Extension | Module System |
|---|---|
| `.js` | Depends on package configuration |
| `.cjs` | CommonJS |
| `.mjs` | ES Modules |

## LESSON 06 SUMMARY

- ES Modules is the standardized JavaScript module system.
- ESM uses `import` and `export`.
- Use `"type": "module"` to make `.js` files ESM within a package scope.
- `.mjs` files are treated as ES modules.
- `.cjs` files are treated as CommonJS modules.
- Relative ESM imports normally require explicit file extensions.

### LESSON 06 EXERCISE

1. What are ES Modules?
2. Why were ES Modules introduced?
3. What does `"type": "module"` do?
4. What is the purpose of `.mjs`?
5. What is the purpose of `.cjs`?
6. What is the difference between CommonJS and ESM syntax?

---

# LESSON 07 — import AND export

## 7.1 Understanding export

Ang `export` ay ginagamit para gawing available ang functions, variables, classes, at other values sa ibang modules.

May dalawang importanteng types ng exports:

1. Named exports.
2. Default exports.

## 7.2 Named Exports

Ang named export ay ginagamit kapag gusto mong mag-export ng multiple values gamit ang kanilang specific names.

Example:

`calculator.js`

```javascript
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

export function multiply(a, b) {
    return a * b;
}

export function divide(a, b) {
    return a / b;
}
```

`app.js`

```javascript
import {
    add,
    subtract,
    multiply,
    divide
} from "./calculator.js";

console.log(add(10, 5));
console.log(subtract(10, 5));
console.log(multiply(10, 5));
console.log(divide(10, 5));
```

Output:

```text
15
5
50
2
```

Notice:

Dapat tugma ang imported names sa exported names.

## 7.3 Renaming Named Imports

Puwede mong palitan ang pangalan ng imported value gamit ang `as`.

Example:

```javascript
import {
    add as addition
} from "./calculator.js";

console.log(addition(10, 5));
```

Output:

```text
15
```

Useful ito kapag may naming conflicts.

## 7.4 Importing All Named Exports

Puwede mo ring i-import lahat ng named exports bilang isang namespace object.

Example:

```javascript
import * as calculator from "./calculator.js";

console.log(calculator.add(10, 5));
console.log(calculator.subtract(10, 5));
```

Ang `* as calculator` ay nangangahulugang lahat ng named exports ay ilalagay sa isang object na pinangalanang `calculator`.

## 7.5 Default Export

Ang default export ay ginagamit para mag-export ng isang primary value mula sa module.

Example:

`greeting.js`

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

export default greet;
```

`app.js`

```javascript
import greet from "./greeting.js";

console.log(greet("Karl"));
```

Output:

```text
Hello, Karl!
```

Notice:

Hindi kailangang pareho ang pangalan ng default import at exported function.

For example:

```javascript
import sayHello from "./greeting.js";
```

Valid din ito.

## 7.6 Named Export vs Default Export

| Named Export | Default Export |
|---|---|
| Uses specific export names | Exports one default value |
| Uses `{}` when importing | Does not require `{}` |
| Can export multiple values | Only one default export per module |
| Imported name normally matches exported name | Importer can choose the local name |

Example named export:

```javascript
export const name = "Karl";
```

Import:

```javascript
import { name } from "./user.js";
```

Example default export:

```javascript
const name = "Karl";

export default name;
```

Import:

```javascript
import name from "./user.js";
```

## 7.7 Exporting Classes

`Person.js`

```javascript
export default class Person {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    introduce() {
        console.log(`Hi, I am ${this.name}`);
    }
}
```

`app.js`

```javascript
import Person from "./Person.js";

const person = new Person("Karl", 18);

person.introduce();
```

Output:

```text
Hi, I am Karl
```

## 7.8 Exporting Variables

`config.js`

```javascript
export const appName = "My Node Application";

export const version = "1.0.0";
```

`app.js`

```javascript
import {
    appName,
    version
} from "./config.js";

console.log(appName);
console.log(version);
```

Output:

```text
My Node Application
1.0.0
```

## 7.9 Important: Static Imports

Sa ESM, ang normal `import` statements ay static.

Meaning, kilala na ang imported modules habang nire-resolve at ini-initialize ang module graph.

Example:

```javascript
import { add } from "./calculator.js";
```

Mayroon ding dynamic import gamit ang `import()`.

Example:

```javascript
async function loadCalculator() {
    const calculator = await import("./calculator.js");

    console.log(calculator.add(10, 5));
}

loadCalculator();
```

Ang dynamic import ay useful kapag gusto mong mag-load ng module only when needed.

Note:

Ang `import()` ay asynchronous at nagre-return ng Promise.

## LESSON 07 SUMMARY

- `export` makes values available to other modules.
- Named exports use specific names.
- Default exports provide a module's primary exported value.
- Use `{}` when importing named exports.
- Default imports do not require `{}`.
- `as` renames imported values.
- Dynamic `import()` loads modules asynchronously.

### LESSON 07 EXERCISE

Create:

```text
esm-exercise/
│
├── package.json
├── app.js
├── calculator.js
├── user.js
└── config.js
```

Requirements:

1. Enable ESM in package.json.
2. Create four calculator functions.
3. Export them using named exports.
4. Import them into app.js.
5. Create a user object.
6. Export it using default export.
7. Create application configuration variables.
8. Import and display all information.

---

# LESSON 08 — COMMONJS VS ES MODULES

## 8.1 What is the Difference?

Both CommonJS and ES Modules allow us to divide our code into separate files.

However, magkaiba ang kanilang syntax at module loading behavior.

CommonJS:

```javascript
const calculator = require("./calculator");

module.exports = calculator;
```

ES Modules:

```javascript
import calculator from "./calculator.js";

export default calculator;
```

## 8.2 Syntax Comparison

| Feature | CommonJS | ES Modules |
|---|---|---|
| Import | `require()` | `import` |
| Export | `module.exports` | `export` |
| Default-style export | `module.exports = value` | `export default value` |
| Named exports | Usually exported object properties | `export` declarations |
| Loading | CommonJS loading system | ESM module loading system |
| File extensions | CommonJS resolution rules | Explicit extensions for relative Node.js imports |
| Dynamic loading | `require()` or `import()` | `import()` |

## 8.3 File Extension Comparison

Node.js supports these common module extensions:

### CommonJS

```text
app.cjs
```

### ES Modules

```text
app.mjs
```

### JavaScript Files

```text
app.js
```

The interpretation of `.js` depends on the nearest applicable package configuration and Node.js module rules.

## 8.4 CommonJS Example

Project structure:

```text
commonjs-project/
│
├── app.js
└── calculator.js
```

`calculator.js`

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

`app.js`

```javascript
const add = require("./calculator");

console.log(add(10, 5));
```

Run:

```bash
node app.js
```

## 8.5 ES Modules Example

Project structure:

```text
esm-project/
│
├── package.json
├── app.js
└── calculator.js
```

`package.json`

```json
{
    "type": "module"
}
```

`calculator.js`

```javascript
export function add(a, b) {
    return a + b;
}
```

`app.js`

```javascript
import { add } from "./calculator.js";

console.log(add(10, 5));
```

Run:

```bash
node app.js
```

## 8.6 Which One Should You Use?

For new Node.js projects, ESM is generally a good default because it follows the standardized JavaScript module system.

However, CommonJS remains widely used in existing projects and some tools or packages.

Important considerations:

- Follow the module system already used by your project.
- Check package documentation.
- Be aware of package compatibility.
- Avoid casually mixing module systems.

## 8.7 Can CommonJS and ESM Work Together?

Yes, but there are interoperability rules.

For example, ESM can import many CommonJS modules.

```javascript
import calculator from "./calculator.cjs";
```

When importing CommonJS through ESM, the default import commonly represents `module.exports`.

However, named imports from CommonJS may depend on static analysis and interoperability behavior.

For beginners, mas magandang separate muna ang examples natin.

Once comfortable ka na sa both systems, saka natin pag-aralan ang interoperability.

## LESSON 08 SUMMARY

- CommonJS uses `require()` and `module.exports`.
- ESM uses `import` and `export`.
- CommonJS is widely used in traditional Node.js projects.
- ESM is the standardized JavaScript module system.
- Node.js supports `.cjs`, `.mjs`, and `.js`.
- Follow the module system used by your project.

### LESSON 08 EXERCISE

1. What is the difference between CommonJS and ESM?
2. Which module system uses require()?
3. Which module system uses import?
4. What is the purpose of .cjs?
5. What is the purpose of .mjs?
6. How do you enable ESM for .js files?
7. Can CommonJS and ESM interoperate?

---

# LESSON 09 — CREATING CUSTOM MODULES

## 9.1 What is a Custom Module?

Ang Custom Module ay module na ikaw mismo ang gumagawa.

Instead na gumamit lang ng built-in or third-party modules, puwede kang gumawa ng sarili mong reusable functionality.

Examples:

- Calculator module.
- User module.
- Authentication module.
- Validation module.
- Database module.
- Logger module.

Ito ang isa sa pinakamahalagang concepts sa Node.js development.

## 9.2 Creating Your First Custom Module

Create a folder:

```text
custom-module/
│
├── app.js
└── greeting.js
```

Inside `greeting.js`:

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

module.exports = greet;
```

Inside `app.js`:

```javascript
const greet = require("./greeting");

console.log(greet("Karl"));
```

Output:

```text
Hello, Karl!
```

Congratulations! Nakagawa ka ng custom CommonJS module.

## 9.3 Creating a Calculator Module

Create:

```text
custom-module/
│
├── app.js
└── calculator.js
```

Inside `calculator.js`:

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

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

Inside `app.js`:

```javascript
const calculator = require("./calculator");

console.log("Addition:", calculator.add(10, 5));
console.log("Subtraction:", calculator.subtract(10, 5));
console.log("Multiplication:", calculator.multiply(10, 5));
console.log("Division:", calculator.divide(10, 5));
```

Output:

```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2
```

Notice:

Hiniwalay natin ang calculator logic sa `calculator.js`.

Ang `app.js` naman ang responsible sa paggamit ng calculator functionality.

This is separation of concerns.

## 9.4 What is Separation of Concerns?

Ang Separation of Concerns ay programming principle kung saan hinahati natin ang application into separate parts based on their responsibilities.

Example:

```text
my-project/
│
├── app.js
│
├── controllers/
│   └── userController.js
│
├── services/
│   └── userService.js
│
└── utils/
    └── helper.js
```

Possible responsibilities:

| File/Folder | Responsibility |
|---|---|
| app.js | Application entry point |
| controllers | Handles request and response logic |
| services | Contains business logic |
| utils | Reusable helper functions |

Hindi pa natin kailangang gumawa ng ganitong architecture sa ngayon.

Ang importanteng maintindihan ay may purpose ang bawat file.

## 9.5 Creating a Custom Module with ESM

Now, let's use ES Modules.

Create:

```text
custom-esm/
│
├── package.json
├── app.js
└── calculator.js
```

`package.json`

```json
{
    "name": "custom-esm",
    "version": "1.0.0",
    "type": "module"
}
```

`calculator.js`

```javascript
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

export function multiply(a, b) {
    return a * b;
}

export function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}
```

`app.js`

```javascript
import {
    add,
    subtract,
    multiply,
    divide
} from "./calculator.js";

console.log("Addition:", add(10, 5));
console.log("Subtraction:", subtract(10, 5));
console.log("Multiplication:", multiply(10, 5));
console.log("Division:", divide(10, 5));
```

Output:

```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2
```

## 9.6 Organizing Multiple Custom Modules

Imagine na lumalaki na ang application mo.

Instead na lahat ay nasa app.js, puwede mo itong i-organize:

```text
my-node-app/
│
├── package.json
│
├── app.js
│
├── modules/
│   │
│   ├── user.js
│   ├── product.js
│   └── calculator.js
│
└── utils/
    │
    ├── logger.js
    └── validator.js
```

Example responsibilities:

### user.js

Handles user-related functions.

### product.js

Handles product-related functions.

### calculator.js

Handles mathematical operations.

### logger.js

Handles reusable logging functionality.

### validator.js

Handles reusable validation functions.

This organization makes your project easier to understand and maintain.

## 9.7 Important Best Practices

When creating custom modules:

1. Give each file a clear responsibility.
2. Use descriptive filenames.
3. Export only what other modules need.
4. Avoid unnecessary duplicate code.
5. Keep related functions together.
6. Avoid putting the entire application inside one file.
7. Follow one consistent module system whenever possible.

## LESSON 09 SUMMARY

- Custom modules are modules created by developers.
- They help organize application logic.
- Use exports to share functionality.
- Use imports to access functionality.
- Separation of concerns makes applications easier to maintain.
- You can create custom modules using CommonJS or ESM.

### LESSON 09 EXERCISE

Create this project:

```text
custom-module-exercise/
│
├── package.json
├── app.js
│
├── modules/
│   ├── calculator.js
│   └── greeting.js
│
└── utils/
    └── logger.js
```

Requirements:

### calculator.js

Create:

- add()
- subtract()
- multiply()
- divide()

Export all functions.

### greeting.js

Create:

- greet()
- farewell()

Export both functions.

### logger.js

Create:

- success()
- error()
- info()

Each function should display a different message.

### app.js

Import all custom modules.

Call every function.

Expected output format:

```text
===== CALCULATOR =====

Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2

===== GREETING =====

Hello, Karl!
Goodbye, Karl!

===== LOGGER =====

[SUCCESS] Operation completed!
[ERROR] Something went wrong!
[INFO] Application started!
```

You can choose either CommonJS or ESM, but be consistent throughout the project.

---

# PHASE 03 — FINAL REVIEW

## 1. Knowledge Checklist

Before moving to Phase 04, make sure naiintindihan mo ang following concepts.

### Modules Fundamentals

- [ ] What are Modules?
- [ ] Why do we need Modules?
- [ ] Code Reusability.
- [ ] Separation of Concerns.
- [ ] Built-in Modules.
- [ ] Third-party Modules.
- [ ] Custom Modules.

### Built-in Modules

- [ ] fs
- [ ] path
- [ ] os
- [ ] http
- [ ] events
- [ ] url
- [ ] crypto

### CommonJS

- [ ] What is CommonJS?
- [ ] require()
- [ ] module.exports
- [ ] exports
- [ ] Exporting functions.
- [ ] Exporting objects.
- [ ] Exporting classes.
- [ ] Importing custom modules.

### ES Modules

- [ ] What are ES Modules?
- [ ] type: module.
- [ ] import.
- [ ] export.
- [ ] Named exports.
- [ ] Default exports.
- [ ] Dynamic imports.
- [ ] .mjs and .cjs.

### Module Comparison

- [ ] CommonJS vs ESM.
- [ ] Understanding module scope.
- [ ] Module caching.
- [ ] File path resolution.
- [ ] Creating custom modules.

---

# PHASE 03 — FINAL PRACTICAL PROJECT

# PROJECT: MODULAR STUDENT MANAGEMENT SYSTEM

**Goal:** Gumawa ng simple Node.js application na gumagamit ng multiple custom modules.

Dito natin ia-apply ang concepts na pinag-aralan natin.

## 1. Project Structure

Create:

```text
student-management/
│
├── package.json
│
├── app.js
│
├── modules/
│   │
│   ├── student.js
│   └── calculator.js
│
└── utils/
    │
    └── logger.js
```

Initialize:

```bash
npm init -y
```

For this project, use CommonJS muna para ma-practice mo ang require() at module.exports.

Make sure walang `"type": "module"` sa package.json.

## 2. Create student.js

Location:

```text
modules/student.js
```

Code:

```javascript
const students = [];

function addStudent(name, age, course) {
    const student = {
        id: students.length + 1,
        name,
        age,
        course
    };

    students.push(student);

    return student;
}

function getStudents() {
    return students;
}

function findStudent(id) {
    return students.find(student => student.id === id);
}

function deleteStudent(id) {
    const index = students.findIndex(student => student.id === id);

    if (index === -1) {
        return false;
    }

    students.splice(index, 1);

    return true;
}

module.exports = {
    addStudent,
    getStudents,
    findStudent,
    deleteStudent
};
```

## 3. Create calculator.js

Location:

```text
modules/calculator.js
```

Code:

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

function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }

    return a / b;
}

module.exports = {
    add,
    subtract,
    multiply,
    divide
};
```

## 4. Create logger.js

Location:

```text
utils/logger.js
```

Code:

```javascript
function success(message) {
    console.log(`[SUCCESS] ${message}`);
}

function error(message) {
    console.log(`[ERROR] ${message}`);
}

function info(message) {
    console.log(`[INFO] ${message}`);
}

module.exports = {
    success,
    error,
    info
};
```

## 5. Create app.js

Location:

```text
app.js
```

Code:

```javascript
const student = require("./modules/student");

const calculator = require("./modules/calculator");

const logger = require("./utils/logger");

console.log("===== STUDENT MANAGEMENT SYSTEM =====");

logger.info("Application started");

const student1 = student.addStudent(
    "Karl",
    18,
    "Node.js Development"
);

const student2 = student.addStudent(
    "Alex",
    20,
    "Computer Science"
);

logger.success("Students added successfully");

console.log("\n===== STUDENT LIST =====");

console.log(student.getStudents());

console.log("\n===== FIND STUDENT =====");

console.log(student.findStudent(1));

console.log("\n===== CALCULATOR =====");

console.log("Addition:", calculator.add(10, 5));

console.log("Subtraction:", calculator.subtract(10, 5));

console.log("Multiplication:", calculator.multiply(10, 5));

console.log("Division:", calculator.divide(10, 5));

console.log("\n===== DELETE STUDENT =====");

const deleted = student.deleteStudent(2);

if (deleted) {
    logger.success("Student deleted successfully");
} else {
    logger.error("Student not found");
}

console.log("\n===== UPDATED STUDENT LIST =====");

console.log(student.getStudents());

logger.info("Application finished");
```

## 6. Run the Project

Inside your terminal:

```bash
node app.js
```

Expected output:

```text
===== STUDENT MANAGEMENT SYSTEM =====

[INFO] Application started

[SUCCESS] Students added successfully

===== STUDENT LIST =====

[Student objects will appear here]

===== FIND STUDENT =====

[Student object will appear here]

===== CALCULATOR =====

Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2

===== DELETE STUDENT =====

[SUCCESS] Student deleted successfully

===== UPDATED STUDENT LIST =====

[Remaining student object will appear here]

[INFO] Application finished
```

Note: Simplified expected output ang nasa taas. Actual output will display the complete JavaScript objects.

## 7. Final Project Requirements

- [ ] Create the project structure.
- [ ] Create package.json.
- [ ] Create student.js.
- [ ] Create calculator.js.
- [ ] Create logger.js.
- [ ] Create app.js.
- [ ] Export functions using module.exports.
- [ ] Import modules using require().
- [ ] Add multiple students.
- [ ] Display all students.
- [ ] Find a student by ID.
- [ ] Delete a student.
- [ ] Perform calculator operations.
- [ ] Display logs using logger module.

## 8. Bonus Challenge

Try adding these functionalities:

1. Create an `updateStudent()` function.
2. Add validation for student age.
3. Prevent duplicate student IDs.
4. Add a function to count all students.
5. Create a separate `validation.js` module.
6. Refactor the project using ES Modules instead of CommonJS.

---

# PHASE 03 — COMPLETION

Congratulations!

Natapos mo na ang Phase 03 — Node.js Modules.

At this point, dapat kaya mo nang:

1. Understand what modules are.
2. Use Node.js built-in modules.
3. Understand CommonJS.
4. Use require().
5. Export functionality using module.exports.
6. Understand ES Modules.
7. Use import and export.
8. Differentiate CommonJS and ESM.
9. Create your own custom modules.
10. Organize a Node.js application into multiple files.

**IMPORTANT REMINDER:**

Huwag mong kabisaduhin lang ang `require()`, `module.exports`, `import`, at `export`.

Ang mas importante ay maintindihan mo ang concept:

**One file can provide functionality, and another file can reuse that functionality through modules.**

---



