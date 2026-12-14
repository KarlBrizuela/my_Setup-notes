# Phase 13 – JSON, Modules & Errors

Ang **JSON, Modules, and Error Handling** ay mahahalagang concepts sa paggawa ng organized at maintainable JavaScript applications.

Sa phase na ito, matututunan natin kung paano mag-convert ng data gamit ang JSON, maghiwalay ng JavaScript code sa multiple files gamit ang Modules, mag-import at export ng functions o variables, at humawak ng errors gamit ang `try...catch` at `throw new Error()`.

## Table of Contents

1. [Lesson 91 – Introduction to JSON](#lesson-91--introduction-to-json)
2. [Lesson 92 – JSON.parse()](#lesson-92--jsonparse)
3. [Lesson 93 – JSON.stringify()](#lesson-93--jsonstringify)
4. [Lesson 94 – JavaScript Modules](#lesson-94--javascript-modules)
5. [Lesson 95 – Import and Export](#lesson-95--import-and-export)
6. [Lesson 96 – Error Handling (try/catch)](#lesson-96--error-handling-trycatch)
7. [Lesson 97 – Throwing Custom Errors](#lesson-97--throwing-custom-errors)

---

## Lesson 91 – Introduction to JSON

### Purpose

Ang **JSON (JavaScript Object Notation)** ay isang lightweight data format na ginagamit para mag-store at mag-exchange ng data sa pagitan ng applications.

Common itong ginagamit kapag:
- Nagpapadala ng data ang frontend papunta sa backend.
- Nagre-return ng data ang API.
- Nagse-save ng structured data.
- Nagpapalitan ng information ang iba't ibang programming languages.

### Sample JSON

```json
{
  "name": "Karl",
  "age": 21,
  "course": "BSIT",
  "isStudent": true,
  "skills": ["HTML", "CSS", "JavaScript"]
}
```

### How It Works

Ang JSON ay gumagamit ng key-value pairs para i-organize ang information.

| JSON Value | Description |
|---|---|
| `"Karl"` | String |
| `21` | Number |
| `true` | Boolean |
| `false` | Boolean |
| `null` | Null value |
| `["HTML", "CSS"]` | Array |
| `{"name": "Karl"}` | Object |

### JSON vs JavaScript Object

Magkahawig ang JSON at JavaScript objects, pero hindi sila pareho.

**JavaScript Object:**

```javascript
const user = {
  name: "Karl",
  age: 21,
  isStudent: true
};
```

**JSON:**

```json
{
  "name": "Karl",
  "age": 21,
  "isStudent": true
}
```

### Important Differences

| JavaScript Object | JSON |
|---|---|
| Ginagamit sa JavaScript code | Data exchange format |
| Puwedeng gumamit ng single o double quotes sa strings | Double quotes ang required sa strings at keys |
| Puwedeng maglaman ng functions | Hindi supported ang functions |
| Puwedeng magkaroon ng `undefined` | Walang `undefined` data type |
| Hindi kailangang i-serialize para magamit sa JavaScript | Kailangan i-parse para maging JavaScript object |

**Important:** Ang JSON ay hindi programming language. Data format lang ito na ginagamit para mag-represent at magpalitan ng information.

---

## Lesson 92 – JSON.parse()

### Purpose

Ang `JSON.parse()` ay ginagamit para i-convert ang JSON string into a JavaScript object o value.

Useful ito kapag:
- May natanggap kang JSON response mula sa API.
- May JSON string kang kinuha sa Local Storage.
- Gusto mong ma-access at magamit ang data bilang JavaScript object.

### Syntax

```javascript
JSON.parse(jsonString);
```

### Sample Code

```javascript
const jsonData = '{"name":"Karl","age":21,"course":"BSIT"}';

const user = JSON.parse(jsonData);

console.log(user.name);
console.log(user.age);
console.log(user.course);
```

### Output

```text
Karl
21
BSIT
```

### How It Works

1. Gumawa tayo ng JSON string.
2. Ginamit ang `JSON.parse()` para i-convert ito.
3. Na-store ang converted value sa `user`.
4. Maaari na nating i-access ang properties gamit ang dot notation.

### Parsing JSON Array

```javascript
const jsonData = '["HTML", "CSS", "JavaScript"]';

const skills = JSON.parse(jsonData);

console.log(skills[0]);
console.log(skills[1]);
console.log(skills[2]);
```

### Handling Invalid JSON

Kapag invalid ang JSON string, magtatapon ng `SyntaxError` ang `JSON.parse()`.

```javascript
const jsonData = '{"name": "Karl",}';

try {
  const user = JSON.parse(jsonData);

  console.log(user);
} catch (error) {
  console.log("Invalid JSON:", error.message);
}
```

**Important:** Gumamit ng `try...catch` kapag ang JSON string ay galing sa external source o user input dahil hindi mo laging kontrolado kung valid ang data.

---

## Lesson 93 – JSON.stringify()

### Purpose

Ang `JSON.stringify()` ay ginagamit para i-convert ang JavaScript value into a JSON string.

Kabaligtaran ito ng `JSON.parse()`.

Useful ito kapag:
- Nagse-save ng object sa Local Storage.
- Nagpapadala ng data sa backend API.
- Kailangang gawing JSON string ang JavaScript object.

### Syntax

```javascript
JSON.stringify(value);
```

### Sample Code

```javascript
const user = {
  name: "Karl",
  age: 21,
  course: "BSIT"
};

const jsonData = JSON.stringify(user);

console.log(jsonData);
```

### Output

```json
{"name":"Karl","age":21,"course":"BSIT"}
```

### How It Works

1. Gumawa tayo ng JavaScript object.
2. Ginamit ang `JSON.stringify()`.
3. Na-convert ang object into a JSON string.
4. Maaari na itong i-save o ipadala sa ibang system.

### Stringify with Formatting

May optional parameters ang `JSON.stringify()`.

```javascript
const user = {
  name: "Karl",
  age: 21,
  course: "BSIT"
};

const jsonData = JSON.stringify(user, null, 2);

console.log(jsonData);
```

### Output

```json
{
  "name": "Karl",
  "age": 21,
  "course": "BSIT"
}
```

Ang `2` ay indentation spaces para mas madaling basahin ang JSON output.

### JSON.parse() vs JSON.stringify()

| Method | Purpose | Conversion |
|---|---|---|
| `JSON.parse()` | Converts JSON into JavaScript value | JSON string → JavaScript value |
| `JSON.stringify()` | Converts JavaScript value into JSON | JavaScript value → JSON string |

### Example – Saving an Object to Local Storage

```javascript
const user = {
  name: "Karl",
  age: 21
};

// Convert object into JSON string
localStorage.setItem("user", JSON.stringify(user));

// Retrieve and convert back into object
const savedUser = JSON.parse(localStorage.getItem("user"));

console.log(savedUser.name);
```

**Important:** Hindi lahat ng JavaScript values ay mare-represent nang eksakto sa JSON. Halimbawa, ang functions at `undefined` ay hindi kasama sa JSON data format. May special serialization behavior din ang ibang values tulad ng `Date`.

---

## Lesson 94 – JavaScript Modules

### Purpose

Ang **JavaScript Modules** ay paraan para hatiin ang code sa multiple files para mas organized, reusable, at madaling i-maintain ang application.

Instead na ilagay lahat ng functions at variables sa isang JavaScript file, puwede natin silang paghiwa-hiwalayin base sa kanilang responsibilities.

### Example Folder Structure

```text
my-project/
│
├── index.html
│
└── js/
    ├── main.js
    ├── user.js
    └── calculator.js
```

### Sample Code

**user.js**

```javascript
export const username = "Karl";

export function sayHello() {
  console.log("Hello, " + username);
}
```

**calculator.js**

```javascript
export function add(a, b) {
  return a + b;
}
```

**main.js**

```javascript
import { username, sayHello } from "./user.js";
import { add } from "./calculator.js";

console.log(username);

sayHello();

console.log(add(10, 20));
```

**index.html**

```html
<!DOCTYPE html>
<html>
<head>
  <title>JavaScript Modules</title>
</head>
<body>

  <script type="module" src="./js/main.js"></script>

</body>
</html>
```

### How It Works

1. Ang `user.js` ay naglalaman ng user-related code.
2. Ang `calculator.js` ay naglalaman ng calculator functions.
3. Ang `main.js` ang pangunahing file na gumagamit sa exported code.
4. Ang `index.html` ay naglo-load ng `main.js` gamit ang `type="module"`.

### Why Use Modules?

- Mas organized ang project structure.
- Reusable ang functions at variables.
- Mas madaling mag-maintain ng malaking application.
- Nababawasan ang dependency sa global variables.
- Mas madaling ihiwalay ang responsibilities ng bawat file.

**Important:** Ang JavaScript modules ay karaniwang ginagamit sa modern browsers at development environments. Kapag gumagamit ng browser modules, mas mainam na patakbuhin ang project gamit ang local development server kaysa direktang buksan ang HTML file gamit ang `file://`.

---

## Lesson 95 – Import and Export

### Purpose

Ang `export` at `import` ay ginagamit para mag-share at gumamit ng code sa pagitan ng JavaScript modules.

- `export` – ginagamit para ilabas o gawing available ang functions, variables, at classes mula sa isang module.
- `import` – ginagamit para kunin at gamitin ang exported code mula sa ibang module.

May dalawang common types ng exports:

1. Named Export
2. Default Export

### 1. Named Export

Puwedeng mag-export ng multiple values mula sa isang file.

**math.js**

```javascript
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}
```

**main.js**

```javascript
import { PI, add, subtract } from "./math.js";

console.log(PI);
console.log(add(10, 5));
console.log(subtract(10, 5));
```

### How It Works

- Ginagamit ang `export` para gawing available ang code.
- Ginagamit ang curly braces `{}` para kunin ang named exports.
- Karaniwang pareho ang pangalan sa export at import.

### 2. Default Export

Ang default export ay ginagamit para mag-export ng isang main value mula sa isang module.

**user.js**

```javascript
export default function sayHello() {
  console.log("Hello, Karl!");
}
```

**main.js**

```javascript
import sayHello from "./user.js";

sayHello();
```

Hindi kailangan ng curly braces kapag default export ang ini-import.

### 3. Renaming an Import

Puwede ring palitan ang pangalan ng imported value gamit ang `as`.

```javascript
import { add as calculateSum } from "./math.js";

console.log(calculateSum(10, 20));
```

### Named Export vs Default Export

| Feature | Named Export | Default Export |
|---|---|---|
| Number per module | Multiple | One default export |
| Import syntax | Uses `{}` | No `{}` |
| Import name | Normally matches exported name | Can choose a different name |
| Example | `import { add }` | `import sayHello` |

### 4. Import Everything

Puwede ring kunin ang lahat ng named exports gamit ang `* as`.

```javascript
import * as math from "./math.js";

console.log(math.add(10, 20));
console.log(math.subtract(20, 10));
```

**Important:** Ang import at export ay ginagamit sa JavaScript modules. Siguraduhing tama ang file path at filename para maiwasan ang module loading errors.

---

## Lesson 96 – Error Handling (try/catch)

### Purpose

Ang **Error Handling** ay proseso ng pag-detect at pag-handle ng errors para hindi basta-basta huminto ang application kapag may unexpected problem.

Ginagamit ang `try...catch` para subukang patakbuhin ang code at saluhin ang error kung may mangyari.

### Syntax

```javascript
try {
  // Code that may produce an error
} catch (error) {
  // Handle the error
}
```

### Sample Code

```javascript
try {
  const result = JSON.parse("{invalid json}");

  console.log(result);
} catch (error) {
  console.log("Something went wrong!");
  console.log(error.message);
}
```

### How It Works

1. Ilalagay ang potentially error-producing code sa `try` block.
2. Kapag walang error, magpapatuloy ang normal execution.
3. Kapag may error, lilipat ang execution sa `catch` block.
4. Ang `error` parameter ay naglalaman ng information tungkol sa error.

### Example – Handling Division by Zero

```javascript
function divide(a, b) {
  try {
    if (b === 0) {
      throw new Error("Cannot divide by zero.");
    }

    return a / b;
  } catch (error) {
    console.log("Error:", error.message);

    return null;
  }
}

console.log(divide(10, 2));
console.log(divide(10, 0));
```

### Output

```text
5
Error: Cannot divide by zero.
null
```

### Using finally

May optional `finally` block na tumatakbo pagkatapos ng `try` at `catch`, kahit nagkaroon man o walang error.

```javascript
try {
  console.log("Processing data...");
} catch (error) {
  console.log(error.message);
} finally {
  console.log("Process finished.");
}
```

### Common Error Types

| Error | Description |
|---|---|
| `SyntaxError` | Invalid syntax |
| `ReferenceError` | Accessing an undeclared variable |
| `TypeError` | Invalid operation involving a value's type |
| `RangeError` | Value outside an allowed range |
| `URIError` | Invalid URI handling |

**Important:** Hindi dapat gamitin ang `try...catch` para itago ang lahat ng errors. Mas magandang i-handle lamang ang errors na inaasahan mong maaaring mangyari at magbigay ng meaningful feedback.

---

## Lesson 97 – Throwing Custom Errors

### Purpose

Ang `throw` keyword ay ginagamit para manual na mag-generate ng error kapag may condition na hindi dapat mangyari.

Ang `throw new Error()` ay nagbibigay-daan para gumawa ng custom error message na mas malinaw at specific sa problem.

Useful ito sa:
- Input validation
- Password validation
- Checking required values
- Business rules
- API data validation

### Sample Code

```javascript
function registerUser(username, password) {
  if (username.trim() === "") {
    throw new Error("Username is required.");
  }

  if (password.length < 8) {
    throw new Error("Password must be at least 8 characters.");
  }

  return "Registration successful!";
}

try {
  console.log(registerUser("Karl", "12345678"));
} catch (error) {
  console.log(error.message);
}
```

### How It Works

1. Tinatawag ang `registerUser()`.
2. Chine-check kung empty ang username.
3. Chine-check kung sapat ang haba ng password.
4. Kapag hindi pumasa ang isang condition, gagamit ng `throw new Error()`.
5. Ihihinto ng `throw` ang normal execution ng function at ipapasa ang error sa pinakamalapit na matching `catch`.
6. Ipapakita ng `catch` ang error message.

### Example – Custom Error Class

Puwede ring gumawa ng sariling error class gamit ang `class` at `extends Error`.

```javascript
class ValidationError extends Error {
  constructor(message) {
    super(message);
    this.name = "ValidationError";
  }
}

function checkAge(age) {
  if (age < 18) {
    throw new ValidationError("You must be 18 or older.");
  }

  return "Access granted!";
}

try {
  console.log(checkAge(16));
} catch (error) {
  console.log(error.name);
  console.log(error.message);
}
```

### Output

```text
ValidationError
You must be 18 or older.
```

### Important Parts

| Code | Purpose |
|---|---|
| `throw` | Generates an error |
| `new Error()` | Creates a standard Error object |
| `extends Error` | Creates a custom error class |
| `super(message)` | Passes the message to the parent Error class |
| `error.message` | Gets the error message |
| `error.name` | Gets the error type or name |

### Important: Validation While Typing

Hindi ibig sabihin na kailangan mong gumamit agad ng `throw new Error()` sa bawat character na tina-type ng user.

Para sa live password validation, mas common na gumamit ng `input` event at mag-display ng validation messages.

```javascript
const password = document.getElementById("password");
const message = document.getElementById("message");

password.addEventListener("input", function() {
  if (password.value.length < 8) {
    message.textContent = "Password must be at least 8 characters.";
  } else {
    message.textContent = "Password length is valid.";
  }
});
```

Mas angkop ang `throw new Error()` kapag may operation na dapat talagang ihinto dahil invalid ang input o may nilabag na rule.

**Security Note:** Ang frontend validation ay hindi kapalit ng backend validation. Dapat i-validate rin ng server ang important data bago ito tanggapin o i-save.

---

## Phase 13 Summary

| Lesson | Topic | Main Purpose |
|---|---|---|
| 91 | Introduction to JSON | Understand JSON data format |
| 92 | JSON.parse() | Convert JSON string into JavaScript value |
| 93 | JSON.stringify() | Convert JavaScript value into JSON string |
| 94 | JavaScript Modules | Organize code into multiple files |
| 95 | Import and Export | Share code between modules |
| 96 | Error Handling | Handle errors using `try...catch` |
| 97 | Throwing Custom Errors | Generate specific errors using `throw` |

## Key Takeaways

- Ang JSON ay lightweight data format para sa data exchange.
- Ang `JSON.parse()` ay nagko-convert ng JSON string into a JavaScript value.
- Ang `JSON.stringify()` ay nagko-convert ng JavaScript value into a JSON string.
- Ang JavaScript Modules ay tumutulong para hatiin at i-organize ang code.
- Ang `export` ay ginagamit para mag-share ng code.
- Ang `import` ay ginagamit para gumamit ng exported code.
- Ang `try...catch` ay ginagamit para mag-handle ng errors.
- Ang `finally` ay ginagamit para sa cleanup o code na kailangang tumakbo pagkatapos ng try/catch.
- Ang `throw new Error()` ay ginagamit para mag-generate ng custom error.
- Dapat may frontend at backend validation ang applications para masigurong valid ang data.

