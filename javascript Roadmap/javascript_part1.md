# Phase 1 – JavaScript Fundamentals

This phase covers the basic concepts of JavaScript, including its purpose, syntax, output methods, variables, data types, and type conversion.

Ang goal ng phase na ito ay maintindihan kung paano gumagana ang JavaScript at kung paano magsulat ng basic JavaScript code bago tayo pumunta sa more advanced programming concepts.

---

## Table of Contents

1. [Lesson 01 – Introduction to JavaScript](#lesson-01--introduction-to-javascript)
2. [Lesson 02 – JavaScript Where to](#lesson-02--javascript-where-to)
3. [Lesson 03 – JavaScript Output](#lesson-03--javascript-output)
4. [Lesson 04 – JavaScript Statements](#lesson-04--javascript-statements)
5. [Lesson 05 – JavaScript Syntax](#lesson-05--javascript-syntax)
6. [Lesson 06 – JavaScript Comments](#lesson-06--javascript-comments)
7. [Lesson 07 – JavaScript Variables](#lesson-07--javascript-variables)
8. [Lesson 08 – JavaScript Data Types](#lesson-08--javascript-data-types)
9. [Lesson 09 – JavaScript Type Conversion](#lesson-09--javascript-type-conversion)

---

# Lesson 01 – Introduction to JavaScript

## What is JavaScript?

JavaScript is a programming language primarily used to make websites interactive and dynamic.

Kung ang HTML ang nagbibigay ng structure ng website at ang CSS ang nag-aayos ng itsura nito, JavaScript naman ang nagdadagdag ng functionality at behavior.

### The Three Core Technologies of Web Development

| Technology | Purpose |
|---|---|
| HTML | Creates the structure and content of a webpage. |
| CSS | Controls the design, layout, and appearance. |
| JavaScript | Adds functionality, logic, and interactivity. |

### Sample Code

```javascript
console.log("Hello, JavaScript!");
```

### How It Works

Kapag ni-run mo ang code na ito, magpi-print ang JavaScript ng text na `Hello, JavaScript!` sa browser console.

Hindi ito direktang magdi-display sa webpage. Makikita mo ito sa Developer Tools ng browser.

### Code Breakdown

| Code | Explanation |
|---|---|
| `console` | Built-in object na nagbibigay ng access sa browser console. |
| `.log()` | Method na ginagamit para mag-display ng information sa console. |
| `"Hello, JavaScript!"` | String value na gusto nating i-display. |
| `;` | Marks the end of the statement. |

### Where JavaScript Can Be Used

JavaScript is commonly used for:

- Frontend development – interactive websites and user interfaces.
- Backend development – server-side applications using Node.js.
- Mobile development – mobile applications using JavaScript frameworks.
- Desktop development – desktop applications.
- API integration – communicating with external services and databases through APIs.

**Important:** Hindi lang pang-frontend ang JavaScript. Maaari rin itong gamitin sa backend development gamit ang Node.js.

---

# Lesson 02 – JavaScript Where to

## Where Can We Write JavaScript?

May three common ways para maglagay ng JavaScript sa HTML document:

1. Inline JavaScript
2. Internal JavaScript
3. External JavaScript

### 1. Inline JavaScript

Ang Inline JavaScript ay direktang inilalagay sa HTML element gamit ang event attributes.

**Sample Code:**

```html
<button onclick="alert('Hello World!')">
    Click Me
</button>
```

**How It Works:**

Kapag pinindot ng user ang button, mae-execute ang JavaScript code na nasa `onclick` attribute.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `<button>` | Creates a clickable button. |
| `onclick` | Event attribute na tumatakbo kapag na-click ang button. |
| `alert()` | Displays a popup message. |

**Purpose:** Useful for understanding basic interaction, pero hindi recommended sa larger applications dahil naghahalo ang HTML at JavaScript logic.

### 2. Internal JavaScript

Ang Internal JavaScript ay inilalagay sa loob ng `<script>` tag sa HTML document.

**Sample Code:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Example</title>
</head>
<body>

    <h1>Hello World</h1>

    <script>
        console.log("Hello from Internal JavaScript");
    </script>

</body>
</html>
```

**How It Works:**

Ang browser ay magbabasa ng HTML document. Kapag naabot nito ang `<script>` tag, ie-execute nito ang JavaScript code sa loob nito.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `<script>` | Defines a JavaScript section. |
| `console.log()` | Displays a message in the browser console. |
| `</script>` | Marks the end of the script section. |

**Purpose:** Useful for small projects or testing JavaScript code inside an HTML file.

### 3. External JavaScript

Ang External JavaScript ay inilalagay sa isang separate `.js` file. Ito ang recommended approach kapag gusto mong mas organized at maintainable ang project.

**HTML File (index.html):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>External JavaScript</title>
</head>
<body>

    <h1>My Website</h1>

    <script src="script.js" defer></script>

</body>
</html>
```

**JavaScript File (script.js):**

```javascript
console.log("Hello from External JavaScript");
```

**How It Works:**

1. Ang `src` attribute ang nagsasabi kung saan matatagpuan ang JavaScript file.
2. Babasahin ng browser ang `script.js`.
3. Ang `defer` attribute ay nagsisigurong ie-execute ang script pagkatapos ma-parse ang HTML document.
4. Mae-execute ang JavaScript code.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `<script>` | Loads a JavaScript file. |
| `src="script.js"` | Specifies the location of the JavaScript file. |
| `defer` | Delays execution until HTML parsing is complete. |
| `script.js` | External JavaScript file. |

### Comparison

| Method | Description | Recommended Usage |
|---|---|---|
| Inline | JavaScript inside an HTML attribute. | Simple demonstrations. |
| Internal | JavaScript inside a `<script>` tag. | Small projects and testing. |
| External | JavaScript in a separate `.js` file. | Actual projects and applications. |

**Best Practice:** Use External JavaScript para separated ang structure, design, at functionality ng application.

---

# Lesson 03 – JavaScript Output

## What is JavaScript Output?

JavaScript Output refers to the different ways of displaying information or results.

May iba't ibang methods na puwedeng gamitin depende kung saan mo gustong ipakita ang output.

### 1. console.log()

**Purpose:** Ginagamit para mag-display ng information sa browser console. Commonly used for debugging at pag-check ng variable values.

**Sample Code:**

```javascript
let name = "Karl";

console.log(name);
console.log("Welcome to JavaScript!");
```

**Output:**

```text
Karl
Welcome to JavaScript!
```

**How It Works:**

Binabasa ng `console.log()` ang value na ipinasa natin at ipinapakita ito sa Developer Tools Console.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `let name` | Creates a variable named `name`. |
| `"Karl"` | Value assigned to the variable. |
| `console.log(name)` | Displays the value stored in `name`. |

### 2. alert()

**Purpose:** Displays a popup message sa browser.

**Sample Code:**

```javascript
alert("Welcome to my website!");
```

**How It Works:**

Kapag na-execute ang `alert()`, magpapakita ang browser ng popup na may message. Kailangan munang i-dismiss ng user ang popup bago magpatuloy ang normal interaction sa page.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `alert()` | Built-in browser function for displaying a dialog. |
| `"Welcome to my website!"` | Message displayed inside the popup. |

### 3. document.write()

**Purpose:** Writes content directly into the HTML document.

**Sample Code:**

```javascript
document.write("Hello from JavaScript!");
```

**How It Works:**

Ang `document.write()` ay naglalagay ng text sa document habang ito ay binubuo ng browser.

**Important:** Kapag ginamit ito pagkatapos ma-load ang page, maaari nitong i-overwrite ang buong document content. Kaya hindi ito recommended para sa normal website development.

### 4. textContent

**Purpose:** Ginagamit para mag-display o mag-update ng text content ng isang HTML element.

**HTML:**

```html
<h1 id="title">Old Title</h1>
```

**JavaScript:**

```javascript
document.getElementById("title").textContent = "New Title";
```

**Output on Webpage:**

```text
New Title
```

**How It Works:**

1. `document.getElementById("title")` finds the HTML element with the ID `title`.
2. `.textContent` accesses the text content of that element.
3. `= "New Title"` replaces the existing text.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `document` | Represents the current HTML document. |
| `getElementById()` | Finds an element using its ID. |
| `"title"` | ID of the target HTML element. |
| `textContent` | Gets or changes the text inside the element. |
| `=` | Assignment operator used to assign a new value. |

### Summary of Output Methods

| Method | Purpose |
|---|---|
| `console.log()` | Displays information in the browser console. |
| `alert()` | Displays a popup message. |
| `document.write()` | Writes content directly into the document. |
| `textContent` | Displays or updates text inside an HTML element. |

**Best Practice:** Use `console.log()` for debugging and DOM methods such as `textContent` when displaying content on an actual webpage.

---

# Lesson 04 – JavaScript Statements

## What is a JavaScript Statement?

A JavaScript statement is an instruction na kailangang i-execute ng JavaScript engine.

Ang isang program ay binubuo ng multiple statements na nagtutulungan para makumpleto ang isang task.

### Sample Code

```javascript
let price = 100;
let quantity = 2;

let total = price * quantity;

console.log(total);
```

**Output:**

```text
200
```

### How It Works

JavaScript executes the statements in order:

1. Creates a variable named `price` with a value of `100`.
2. Creates a variable named `quantity` with a value of `2`.
3. Multiplies `price` by `quantity`.
4. Stores the result inside the `total` variable.
5. Displays the result using `console.log()`.

### Code Breakdown

| Statement | Explanation |
|---|---|
| `let price = 100;` | Declares a variable and assigns 100. |
| `let quantity = 2;` | Declares another variable and assigns 2. |
| `let total = price * quantity;` | Calculates the total price. |
| `console.log(total);` | Displays the calculated result. |

### Semicolon (`;`)

Ang semicolon ay ginagamit para markahan ang end ng isang JavaScript statement.

```javascript
let name = "Karl";
let age = 21;

console.log(name);
console.log(age);
```

May Automatic Semicolon Insertion (ASI) ang JavaScript, pero magandang practice ang consistent na paggamit ng semicolons para mas readable ang code.

**Important:** Ang statement ay instruction na ine-execute ng JavaScript, habang ang expression ay code na nagpo-produce ng value.

Example of an expression:

```javascript
10 + 20
```

Ang result nito ay `30`.

---

# Lesson 05 – JavaScript Syntax

## What is JavaScript Syntax?

Syntax refers to the rules and structure na kailangang sundin kapag nagsusulat ng JavaScript code.

Parang grammar sa isang language: kapag mali ang structure, maaaring magkaroon ng syntax error o ibang unexpected behavior.

### 1. Case Sensitivity

JavaScript is case-sensitive. Ibig sabihin, magkaiba ang uppercase at lowercase letters.

```javascript
let username = "Karl";

console.log(username);

// console.log(UserName); // ReferenceError
```

**Explanation:**

Ang `username` at `UserName` ay dalawang magkaibang identifiers. Dahil walang variable na `UserName`, magkakaroon ng error.

### 2. Curly Braces `{}`

Ginagamit ang curly braces para mag-group ng code blocks.

```javascript
if (true) {
    console.log("Condition is true");
}
```

**Explanation:**

Ang code sa loob ng `{}` ang kabilang sa body ng `if` statement.

### 3. Parentheses `()`

Ginagamit ang parentheses para sa function calls, parameters, at conditions.

```javascript
console.log("Hello");

if (10 > 5) {
    console.log("Ten is greater than five");
}
```

**Explanation:**

- `console.log()` – function call.
- `if (10 > 5)` – condition na kailangang i-check.

### 4. Strings and Quotes

Strings are text values. Maaari silang gumamit ng single quotes, double quotes, or backticks.

```javascript
let firstName = 'Karl';
let lastName = "Santos";

let fullName = `${firstName} ${lastName}`;

console.log(fullName);
```

**Explanation:**

Ang backticks ay ginagamit sa template literals para madaling mag-insert ng variables gamit ang `${}`.

### 5. Whitespace and Indentation

Whitespace generally helps organize code. Hindi nito binabago ang meaning ng most JavaScript expressions, pero may cases kung saan important ang spaces, tulad ng paghihiwalay ng keywords at identifiers.

```javascript
if (true) {
    let message = "Hello";
    console.log(message);
}
```

**Explanation:**

Ang indentation ay nakakatulong para makita agad kung aling statements ang nasa loob ng isang block.

### Common Syntax Rules

| Rule | Explanation |
|---|---|
| Case-sensitive | `name` and `Name` are different. |
| Curly braces `{}` | Define code blocks and object literals. |
| Parentheses `()` | Used for function calls and conditions. |
| Quotes | Used to define string values. |
| Semicolon `;` | Marks the end of a statement. |
| Indentation | Improves code readability. |

**Best Practice:** Follow consistent formatting para madaling maintindihan at ma-maintain ang code, lalo na kapag lumalaki na ang project.

---

# Lesson 06 – JavaScript Comments

## What are JavaScript Comments?

Comments are notes or explanations written inside the source code.

Hindi sila ine-execute ng JavaScript engine. Ginagamit sila para ipaliwanag ang purpose ng code at makatulong sa developers na maintindihan ang program.

### 1. Single-Line Comment

Uses two forward slashes (`//`).

**Sample Code:**

```javascript
// This is a single-line comment

let age = 21;

console.log(age);
```

**How It Works:**

Lahat ng text pagkatapos ng `//` hanggang sa end ng line ay considered comment at hindi ie-execute.

### 2. Multi-Line Comment

Uses `/*` to start and `*/` to end.

**Sample Code:**

```javascript
/*
    This is a multi-line comment.
    It can contain multiple lines.
*/

let name = "Karl";

console.log(name);
```

**How It Works:**

Lahat ng content sa pagitan ng `/*` at `*/` ay ignored ng JavaScript engine.

### When Should We Use Comments?

```javascript
// Calculate the total price based on quantity.
let price = 100;
let quantity = 2;

let total = price * quantity;
```

Mas useful ang comment kapag ipinapaliwanag nito kung bakit ginagawa ang isang operation, lalo na kapag hindi obvious ang logic.

### Comment Types

| Type | Syntax | Purpose |
|---|---|---|
| Single-line | `//` | Short explanation or note. |
| Multi-line | `/* ... */` | Longer explanation across multiple lines. |

**Best Practice:** Huwag maglagay ng comment sa bawat line kung obvious naman ang code. Keep comments meaningful and updated.

---

# Lesson 07 – JavaScript Variables (`var`, `let`, `const`)

## What are Variables?

Variables are containers used to store data or values that can be accessed and used throughout a program, depending on their scope.

Halimbawa, kung gagawa ka ng student management system, maaari kang gumamit ng variables para mag-store ng student name, age, grade, at course.

### Sample Code

```javascript
let studentName = "Karl";
let age = 21;

const course = "BSIT";

console.log(studentName);
console.log(age);
console.log(course);
```

**Output:**

```text
Karl
21
BSIT
```

### How It Works

1. `let studentName = "Karl"` creates a variable and stores a string.
2. `let age = 21` stores a number.
3. `const course = "BSIT"` creates a variable whose binding cannot be reassigned.
4. `console.log()` displays the stored values.

## 1. `var`

`var` is an older way of declaring variables in JavaScript.

**Sample Code:**

```javascript
var name = "Karl";

name = "Juan";

console.log(name);
```

**Output:**

```text
Juan
```

**How It Works:**

Puwedeng palitan ang value ng variable na dineclare gamit ang `var`.

**Characteristics:**

- Function-scoped, not block-scoped.
- Can be reassigned.
- Can be redeclared in the same scope.
- Can be accessed before its declaration due to hoisting, but its initial value is `undefined`.

Example of function scope:

```javascript
function showName() {
    var name = "Karl";

    console.log(name);
}

showName();

// console.log(name); // ReferenceError
```

Ang variable na `name` ay available sa loob ng function kung saan ito dineclare.

## 2. `let`

`let` is used to declare variables whose values may change.

**Sample Code:**

```javascript
let age = 21;

age = 22;

console.log(age);
```

**Output:**

```text
22
```

**How It Works:**

Una, nag-store tayo ng `21` sa variable na `age`. Pagkatapos, pinalitan natin ito ng `22`.

**Characteristics:**

- Block-scoped.
- Can be reassigned.
- Cannot be redeclared in the same scope.
- Cannot be accessed before its declaration.

Example of block scope:

```javascript
if (true) {
    let message = "Hello";
    console.log(message);
}

// console.log(message); // ReferenceError
```

Ang `message` ay available lang sa loob ng `{}` block kung saan ito dineclare.

## 3. `const`

`const` is used to declare variables that cannot be reassigned after initialization.

**Sample Code:**

```javascript
const country = "Philippines";

console.log(country);
```

**How It Works:**

Kapag gumamit ka ng `const`, kailangan mong bigyan ito ng initial value during declaration.

Hindi mo na puwedeng i-reassign ang variable sa ibang value.

```javascript
const country = "Philippines";

// country = "Japan"; // TypeError
```

**Characteristics:**

- Block-scoped.
- Cannot be reassigned.
- Cannot be redeclared in the same scope.
- Must be initialized when declared.

### Important: `const` with Arrays and Objects

Hindi ibig sabihin na kapag `const` ang ginamit mo ay completely unchangeable na ang laman ng variable.

Ang hindi puwede ay i-reassign ang variable sa ibang array or object. Pero puwede mong baguhin ang contents nito.

**Example with Array:**

```javascript
const numbers = [10, 20, 30];

numbers.push(40);

console.log(numbers);
```

**Output:**

```text
[10, 20, 30, 40]
```

**Example with Object:**

```javascript
const student = {
    name: "Karl",
    age: 21
};

student.age = 22;

console.log(student);
```

Puwede nating baguhin ang property na `age`, pero hindi puwedeng palitan ang buong object binding.

### Comparison of `var`, `let`, and `const`

| Feature | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Reassignable | Yes | Yes | No |
| Redeclarable in same scope | Yes | No | No |
| Must initialize immediately | No | No | Yes |
| Modern usage | Generally avoid | When reassignment is needed | Default choice |

### Best Practice

In modern JavaScript:

- Use `const` by default.
- Use `let` when the variable needs to be reassigned.
- Avoid `var` in modern code unless may specific reason para gamitin ito.

---

# Lesson 08 – JavaScript Data Types

## What are Data Types?

Data types define kung anong klaseng value ang naka-store sa isang variable.

Important ito dahil hindi pare-pareho ang operations na puwede nating gawin sa bawat type of data.

For example, puwedeng mag-add ng numbers, mag-combine ng strings, at mag-check ng true or false conditions.

JavaScript has two main categories of data types:

1. Primitive Data Types
2. Non-Primitive Data Types

## 1. String

A String represents text or characters.

**Sample Code:**

```javascript
let firstName = "Karl";
let message = 'Hello World';

console.log(firstName);
console.log(message);
```

**Output:**

```text
Karl
Hello World
```

**How It Works:**

Ang values na nasa loob ng quotes ay considered strings.

**Code Breakdown:**

| Code | Explanation |
|---|---|
| `"Karl"` | String value. |
| `'Hello World'` | Another way to define a string. |
| `firstName` | Variable storing the string. |

## 2. Number

The Number data type represents integers and decimal numbers.

**Sample Code:**

```javascript
let age = 21;
let price = 99.50;

console.log(age);
console.log(price);
```

**Output:**

```text
21
99.5
```

**How It Works:**

Hindi kailangang lagyan ng quotes ang numeric values. Kapag nilagyan mo ng quotes, magiging string ang value.

```javascript
let number = 100;
let text = "100";

console.log(typeof number); // number
console.log(typeof text);   // string
```

## 3. Boolean

Boolean has only two possible values:

- `true`
- `false`

**Sample Code:**

```javascript
let isLoggedIn = true;
let isAdmin = false;

console.log(isLoggedIn);
console.log(isAdmin);
```

**How It Works:**

Commonly ginagamit ang Boolean sa conditions, authentication checks, at application logic.

Example:

```javascript
let age = 21;

let isAdult = age >= 18;

console.log(isAdult); // true
```

Ang expression na `age >= 18` ay nagre-return ng Boolean value.

## 4. Undefined

Undefined means a variable has been declared but has not yet been assigned a value.

**Sample Code:**

```javascript
let username;

console.log(username);
```

**Output:**

```text
undefined
```

**How It Works:**

Nag-declare tayo ng variable na `username`, pero hindi tayo nag-assign ng value.

Kaya ang default value nito ay `undefined`.

## 5. Null

Null represents an intentional absence of a value.

**Sample Code:**

```javascript
let selectedUser = null;

console.log(selectedUser);
```

**Output:**

```text
null
```

**How It Works:**

Ibig sabihin, intentionally nating sinet na walang selected user sa ngayon.

Difference between `undefined` and `null`:

| Type | Meaning |
|---|---|
| `undefined` | Walang assigned value. |
| `null` | Intentionally walang value. |

## 6. BigInt

BigInt is used for integers that are larger than the maximum safe integer supported by the Number type.

**Sample Code:**

```javascript
let bigNumber = 123456789012345678901234567890n;

console.log(bigNumber);
```

**How It Works:**

Ang `n` sa dulo ng number ay nagsasabi sa JavaScript na BigInt ang value.

Useful ito kapag kailangan mong mag-work with very large integers.

## 7. Symbol

Symbol creates a unique identifier.

**Sample Code:**

```javascript
let id1 = Symbol("id");
let id2 = Symbol("id");

console.log(id1 === id2); // false
```

**How It Works:**

Kahit pareho ang description na `"id"`, unique pa rin ang bawat Symbol.

Commonly ginagamit ang Symbol bilang unique object property keys at sa ilang built-in JavaScript behaviors.

## 8. Object

Objects store related information using key-value pairs.

**Sample Code:**

```javascript
let student = {
    name: "Karl",
    age: 21,
    course: "BSIT"
};

console.log(student.name);
console.log(student.age);
```

**Output:**

```text
Karl
21
```

**How It Works:**

Ang object na `student` ay may tatlong properties:

- `name`
- `age`
- `course`

Maaari nating i-access ang values gamit ang dot notation.

```javascript
console.log(student.name);
```

## 9. Array

An Array stores multiple values in a single variable.

**Sample Code:**

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits[0]);
console.log(fruits[1]);
console.log(fruits[2]);
```

**Output:**

```text
Apple
Banana
Mango
```

**How It Works:**

Ang array ay gumagamit ng index para ma-access ang bawat element.

Important: Array indexing starts at `0`, hindi `1`.

| Index | Value |
|---|---|
| 0 | Apple |
| 1 | Banana |
| 2 | Mango |

### Primitive vs Non-Primitive Data Types

| Category | Data Type | Description |
|---|---|---|
| Primitive | String | Text values. |
| Primitive | Number | Numeric values. |
| Primitive | Boolean | True or false. |
| Primitive | Undefined | Unassigned value. |
| Primitive | Null | Intentional absence of value. |
| Primitive | BigInt | Very large integers. |
| Primitive | Symbol | Unique identifiers. |
| Non-Primitive | Object | Collection of key-value pairs. |
| Non-Primitive | Array | Ordered collection of values. |
| Non-Primitive | Function | Reusable block of executable code. |

**Important:** Arrays and functions are technically objects in JavaScript, although they have special behavior and are commonly discussed separately.

### Checking Data Types Using `typeof`

The `typeof` operator is used to determine the type of a value.

```javascript
let name = "Karl";
let age = 21;
let isStudent = true;

console.log(typeof name);      // string
console.log(typeof age);       // number
console.log(typeof isStudent); // boolean
```

One important JavaScript behavior:

```javascript
console.log(typeof null); // object
```

This is a historical JavaScript quirk. To check if a value is null, use:

```javascript
console.log(null === null); // true
```

---

# Lesson 09 – JavaScript Type Conversion

## What is Type Conversion?

Type Conversion is the process of changing a value from one data type to another.

Important ito kapag kumukuha tayo ng user input, nagpe-perform ng calculations, o nagha-handle ng data galing sa APIs.

For example, kapag nag-input ang user ng `25` sa HTML input, usually string ang makukuha natin kahit number ang tinype niya.

Kailangan natin itong i-convert kung gagamitin natin sa mathematical operations.

There are two main types of conversion:

1. Explicit Type Conversion
2. Implicit Type Conversion

## 1. Explicit Type Conversion

Explicit conversion happens kapag tayo mismo ang nagko-convert ng data type using JavaScript functions.

### Number()

Converts a value into a number.

**Sample Code:**

```javascript
let age = "21";

let convertedAge = Number(age);

console.log(convertedAge);
console.log(typeof convertedAge);
```

**Output:**

```text
21
number
```

**How It Works:**

1. Ang `age` ay may string value na `"21"`.
2. Ginamit natin ang `Number(age)` para i-convert ito into a number.
3. In-store natin ang result sa `convertedAge`.
4. Ang `typeof` ay nag-confirm na number na ang converted value.

### String()

Converts a value into a string.

**Sample Code:**

```javascript
let price = 100;

let convertedPrice = String(price);

console.log(convertedPrice);
console.log(typeof convertedPrice);
```

**Output:**

```text
100
string
```

**How It Works:**

Ang numeric value na `100` ay naging string na `"100"`.

### Boolean()

Converts a value into a Boolean.

**Sample Code:**

```javascript
let value1 = Boolean(1);
let value2 = Boolean(0);
let value3 = Boolean("");

console.log(value1); // true
console.log(value2); // false
console.log(value3); // false
```

**How It Works:**

Ginagamit ng `Boolean()` ang truthy and falsy behavior ng JavaScript.

### parseInt()

Converts the beginning of a string into an integer.

**Sample Code:**

```javascript
let value = "25px";

let result = parseInt(value);

console.log(result); // 25
```

**How It Works:**

Binabasa ng `parseInt()` ang numeric portion sa simula ng string hanggang sa makakita ito ng character na hindi valid sa integer parsing.

### parseFloat()

Converts the beginning of a string into a floating-point number.

**Sample Code:**

```javascript
let value = "25.75px";

let result = parseFloat(value);

console.log(result); // 25.75
```

**How It Works:**

Unlike `parseInt()`, pinapanatili ng `parseFloat()` ang decimal portion.

### Comparison of Conversion Methods

| Method | Purpose | Example | Result |
|---|---|---|---|
| `Number()` | Converts to number | `Number("25")` | `25` |
| `String()` | Converts to string | `String(100)` | `"100"` |
| `Boolean()` | Converts to Boolean | `Boolean(1)` | `true` |
| `parseInt()` | Parses an integer | `parseInt("25px")` | `25` |
| `parseFloat()` | Parses a decimal number | `parseFloat("25.75px")` | `25.75` |

**Important Difference:**

```javascript
console.log(Number("25px"));    // NaN
console.log(parseInt("25px"));  // 25
console.log(parseFloat("25px")); // 25
```

Ang `Number()` ay nangangailangan ng buong string na valid numeric representation. Ang `parseInt()` at `parseFloat()` naman ay nagpa-parse ng numeric portion sa simula ng string.

## 2. Implicit Type Conversion

Implicit conversion happens kapag JavaScript automatically converts a value into another data type during an operation.

**Sample Code 1: String Conversion**

```javascript
let result = "10" + 5;

console.log(result);
console.log(typeof result);
```

**Output:**

```text
105
string
```

**How It Works:**

Kapag gumamit ng `+` operator at may string operand, maaaring i-convert ng JavaScript ang kabilang value into a string.

Kaya ang `"10" + 5` ay nagiging `"105"` imbes na `15`.

**Sample Code 2: Number Conversion**

```javascript
let result = "10" - 5;

console.log(result);
console.log(typeof result);
```

**Output:**

```text
5
number
```

**How It Works:**

Unlike the `+` operator, ang subtraction operator ay para sa mathematical operations.

Kaya kino-convert ng JavaScript ang `"10"` into a number bago gawin ang subtraction.

### Explicit vs Implicit Conversion

| Type | Description |
|---|---|
| Explicit | Developer manually converts the value. |
| Implicit | JavaScript automatically converts the value. |

### Important Notes About Type Conversion

Hindi lahat ng string ay puwedeng maging valid number.

```javascript
console.log(Number("100"));  // 100
console.log(Number("Hello")); // NaN
console.log(Number(""));      // 0
```

`NaN` means Not-a-Number. Ibig sabihin, hindi valid numeric result ang conversion.

Para ma-check kung valid number ang result:

```javascript
let value = Number("Hello");

console.log(Number.isNaN(value)); // true
```

### Practical Example: Converting User Input

HTML:

```html
<input type="text" id="age" placeholder="Enter your age">
<button id="checkButton">Check Age</button>
```

JavaScript:

```javascript
const ageInput = document.getElementById("age");
const checkButton = document.getElementById("checkButton");

checkButton.addEventListener("click", () => {
    const age = Number(ageInput.value);

    if (ageInput.value.trim() === "" || !Number.isFinite(age)) {
        console.log("Please enter a valid number.");
        return;
    }

    console.log("Your age is:", age);
});
```

**How It Works:**

1. `getElementById("age")` gets the input element.
2. `getElementById("checkButton")` gets the button.
3. `addEventListener("click", ...)` listens for a button click.
4. `ageInput.value` retrieves the user's input as a string.
5. `Number()` converts the input into a number.
6. `Number.isFinite()` checks kung valid finite number ang result.
7. `console.log()` displays the converted value.

**Important:** Client-side validation helps improve user experience, pero kailangan pa rin ng backend validation kapag actual application na ang ginagawa mo.

---

# Phase 1 – Summary

After completing Phase 1, you should understand the following JavaScript fundamentals:

| Lesson | Topic | Main Concept |
|---|---|---|
| 01 | Introduction to JavaScript | Purpose and uses of JavaScript. |
| 02 | JavaScript Where to | Inline, Internal, and External JavaScript. |
| 03 | JavaScript Output | Displaying information and results. |
| 04 | JavaScript Statements | Instructions executed by JavaScript. |
| 05 | JavaScript Syntax | Rules and structure of JavaScript code. |
| 06 | JavaScript Comments | Writing notes inside source code. |
| 07 | JavaScript Variables | Storing and managing values using `var`, `let`, and `const`. |
| 08 | JavaScript Data Types | Understanding different types of values. |
| 09 | JavaScript Type Conversion | Converting values from one data type to another. |

## Key Takeaways

- JavaScript adds functionality and interactivity to websites.
- External JavaScript helps separate application logic from HTML.
- `console.log()` is useful for debugging.
- Statements are instructions executed by the JavaScript engine.
- Syntax rules must be followed when writing code.
- Comments help explain source code.
- Variables store values that can be used throughout a program.
- Data types determine the kind of values being handled.
- Type conversion is important when working with user input and external data.

---

**End of Phase 1 – JavaScript Fundamentals**

Next Phase: **Phase 2 – JavaScript Operators and Conditional Statements**