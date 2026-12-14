# Phase 05 – JavaScript Functions

Ang Functions ay reusable blocks of code na ginagawa para magsagawa ng specific task.

Instead na isulat nang paulit-ulit ang parehong code, puwede natin itong ilagay sa isang function at tawagin whenever needed.

Common uses ng functions:
- Pag-compute ng total price.
- Pag-validate ng user input.
- Pag-handle ng login at registration.
- Pag-process ng data.
- Pag-organize ng application logic.

## Table of Contents

1. [Lesson 26 – Introduction to Functions](#lesson-26--introduction-to-functions)
2. [Lesson 27 – Function Parameters](#lesson-27--function-parameters)
3. [Lesson 28 – Return Statement](#lesson-28--return-statement)
4. [Lesson 29 – Function Expressions](#lesson-29--function-expressions)
5. [Lesson 30 – Arrow Functions](#lesson-30--arrow-functions)
6. [Lesson 31 – Default Parameters](#lesson-31--default-parameters)
7. [Lesson 32 – Callback Functions](#lesson-32--callback-functions)
8. [Lesson 33 – Scope (Global and Local)](#lesson-33--scope-global-and-local)
9. [Lesson 34 – Hoisting and Closures](#lesson-34--hoisting-and-closures)

---

## Lesson 26 – Introduction to Functions

### Purpose

Ang function ay ginagamit para mag-group ng instructions na gumagawa ng isang specific task.

Kapag kailangan ulit gawin ang task, tatawagin lang natin ang function instead na ulitin ang buong code.

### Syntax

```javascript
function functionName() {
    // Code to execute
}

functionName();
```

### Sample Code

```javascript
function sayHello() {
    console.log("Hello, World!");
}

sayHello();
sayHello();
```

Output:

```text
Hello, World!
Hello, World!
```

### How It Works

1. Gumawa tayo ng function gamit ang `function` keyword.
2. Ang pangalan ng function ay `sayHello`.
3. Ang code sa loob ng `{}` ang instructions na gagawin ng function.
4. Tinatawag natin ang function gamit ang `sayHello()`.
5. Every time na tatawagin ito, ie-execute ulit ang code sa loob nito.

### Important Parts

| Part | Purpose |
|---|---|
| `function` | Keyword para mag-declare ng function |
| `sayHello` | Pangalan ng function |
| `()` | Parentheses para sa parameters |
| `{}` | Function body |
| `sayHello()` | Function call o invocation |

### Practical Example

```javascript
function calculateTotal() {
    let price = 500;
    let quantity = 3;

    let total = price * quantity;

    console.log(total);
}

calculateTotal(); // 1500
```

Ang function na `calculateTotal()` ay responsible sa pag-compute ng total price.

**Key Concept:** Ang function ay hindi automatic na tumatakbo kapag dineclare mo ito. Kailangan mo itong tawagin para ma-execute, maliban sa special cases tulad ng callbacks at immediately invoked functions.

---

## Lesson 27 – Function Parameters

### Purpose

Ang Parameters ay ginagamit para makatanggap ng data ang isang function.

Dahil dito, hindi na kailangang gumawa ng separate function para sa bawat possible input. Puwede mong gamitin ang parehong function sa iba't ibang values.

### Parameters vs Arguments

- **Parameter** – variable na inilalagay sa function declaration.
- **Argument** – actual value na ipinapasa kapag tinawag ang function.

### Sample Code

```javascript
function introduce(name, age) {
    console.log("My name is " + name);
    console.log("I am " + age + " years old.");
}

introduce("Karl", 21);
```

Output:

```text
My name is Karl
I am 21 years old.
```

### How It Works

1. Ang `name` at `age` ay parameters ng function.
2. Tinawag natin ang function gamit ang `introduce("Karl", 21)`.
3. Ang `"Karl"` ang magiging value ng `name`.
4. Ang `21` ang magiging value ng `age`.
5. Gagamitin ng function ang mga values para gumawa ng output.

### Another Example: Subtraction

```javascript
function subtract(a, b) {
    console.log(a - b);
}

subtract(20, 5); // 15
subtract(100, 40); // 60
```

Reusable ang function dahil puwede natin itong tawagin gamit ang different arguments.

### Important Parts

| Code | Meaning |
|---|---|
| `a`, `b` | Parameters |
| `20`, `5` | Arguments |
| `subtract(20, 5)` | Function call |

---

## Lesson 28 – Return Statement

### Purpose

Ang `return` statement ay ginagamit para magbalik ng value mula sa function papunta sa code na tumawag dito.

Important ito kapag gusto mong gamitin ulit ang result ng function sa ibang calculations o operations.

### Sample Code

```javascript
function add(a, b) {
    return a + b;
}

let result = add(10, 20);

console.log(result); // 30
```

### How It Works

1. Tinawag natin ang `add(10, 20)`.
2. Ang `a` ay magiging 10 at ang `b` ay magiging 20.
3. Kino-compute ng `return` ang `a + b`.
4. Ibabalik nito ang result na `30`.
5. Isi-store ang returned value sa variable na `result`.

### Return vs Console.log

Importanteng maintindihan na magkaiba ang `return` at `console.log()`.

**Using console.log():**

```javascript
function add(a, b) {
    console.log(a + b);
}

let result = add(10, 20);

console.log(result); // undefined
```

Bakit `undefined` ang result?

Dahil ipinakita lang ng function ang sum sa console. Wala itong ibinalik na value gamit ang `return`.

**Using return:**

```javascript
function add(a, b) {
    return a + b;
}

let result = add(10, 20);

console.log(result); // 30
```

Dito, ibinalik ng function ang result kaya puwede itong i-store at gamitin ulit.

### Return Stops Function Execution

```javascript
function checkNumber(number) {
    if (number > 0) {
        return "Positive";
    }

    return "Not Positive";
}

console.log(checkNumber(10)); // Positive
```

Kapag na-execute ang `return`, matatapos na ang current function execution. Hindi na tatakbo ang remaining statements sa function body.

### Practical Example: Total Price

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}

let total = calculateTotal(500, 3);

console.log(total); // 1500
```

Mas reusable ito dahil puwede mong gamitin ang returned total sa ibang operations, tulad ng discount calculations o payment processing.

---

## Lesson 29 – Function Expressions

### Purpose

Ang Function Expression ay paraan ng paggawa ng function at pag-store nito sa isang variable.

Unlike sa regular function declaration, ang function expression ay assigned sa variable.

### Sample Code

```javascript
const greet = function() {
    console.log("Hello, Karl!");
};

greet();
```

Output:

```text
Hello, Karl!
```

### How It Works

1. Gumawa tayo ng variable na `greet`.
2. In-assign natin dito ang isang anonymous function.
3. Ang anonymous function ay function na walang sariling pangalan.
4. Tinatawag natin ito gamit ang variable name na `greet()`.

### Function Expression with Parameters

```javascript
const multiply = function(a, b) {
    return a * b;
};

let result = multiply(5, 4);

console.log(result); // 20
```

Puwede ring tumanggap ng parameters at mag-return ng values ang function expressions.

### Function Declaration vs Function Expression

**Function Declaration:**

```javascript
function greet() {
    console.log("Hello!");
}

greet();
```

**Function Expression:**

```javascript
const greet = function() {
    console.log("Hello!");
};

greet();
```

| Feature | Function Declaration | Function Expression |
|---|---|---|
| Syntax | `function name()` | `const name = function()` |
| Hoisting | Can be called before declaration | Cannot access the function through its variable before initialization |
| Function name | Usually named | Can be anonymous |
| Usage | General reusable functions | Functions assigned to variables |

---

## Lesson 30 – Arrow Functions

### Purpose

Ang Arrow Functions ay shorter syntax para gumawa ng functions sa JavaScript.

Introduced ito sa ES6 at commonly ginagamit sa modern JavaScript applications.

### Sample Code

```javascript
const sayHello = () => {
    console.log("Hello, World!");
};

sayHello();
```

### How It Works

1. Gumawa tayo ng variable na `sayHello`.
2. Ginamit natin ang `()` para sa parameters.
3. Ang `=>` ang arrow function syntax.
4. Ang `{}` ang naglalaman ng function body.
5. Tinawag natin ito gamit ang `sayHello()`.

### Arrow Function with Parameters

```javascript
const add = (a, b) => {
    return a + b;
};

console.log(add(10, 20)); // 30
```

### Shorter Arrow Function

Kapag isang expression lang ang function body, puwedeng alisin ang `{}` at `return`.

```javascript
const add = (a, b) => a + b;

console.log(add(10, 20)); // 30
```

Tinatawag itong implicit return. Automatic na ibinabalik ang result ng expression.

### Single Parameter

Kapag iisa lang ang parameter, optional ang parentheses.

```javascript
const square = number => number * number;

console.log(square(5)); // 25
```

### Important Difference: Arrow Function and This

Ang arrow functions ay walang sariling `this`. Minamana nila ang `this` value mula sa surrounding scope.

```javascript
const person = {
    name: "Karl",

    greet() {
        console.log("Hello, " + this.name);
    }
};

person.greet(); // Hello, Karl
```

Dito, regular method syntax ang ginamit natin para ma-access ang `this.name` ng object.

**Important:** Hindi laging replacement ng regular functions ang arrow functions. May differences sila sa `this`, `arguments`, at paggamit bilang constructors.

---

## Lesson 31 – Default Parameters

### Purpose

Ang Default Parameters ay ginagamit para magbigay ng default value sa function parameter kapag walang argument na naipasa o `undefined` ang ipinasa.

Useful ito para maiwasan ang unexpected `undefined` values sa function.

### Sample Code

```javascript
function welcome(name = "Guest") {
    console.log("Welcome, " + name);
}

welcome("Karl"); // Welcome, Karl
welcome();       // Welcome, Guest
```

### How It Works

1. Ang `name` ay may default value na `"Guest"`.
2. Kapag may argument na `"Karl"`, iyon ang gagamitin.
3. Kapag walang argument, gagamitin ang default value.
4. Ipapakita ang corresponding welcome message.

### Another Example

```javascript
function calculatePrice(price, quantity = 1) {
    return price * quantity;
}

console.log(calculatePrice(500));    // 500
console.log(calculatePrice(500, 3)); // 1500
```

Kapag hindi nagbigay ng quantity, automatic na magiging 1 ang value nito.

### Important Note

Default parameters are used kapag ang argument ay `undefined`, hindi kapag `null`, `0`, o empty string ang ipinasa.

```javascript
function greet(name = "Guest") {
    console.log(name);
}

greet();          // Guest
greet(undefined); // Guest
greet(null);      // null
greet("");        // empty string
```

---

## Lesson 32 – Callback Functions

### Purpose

Ang Callback Function ay isang function na ipinapasa bilang argument sa ibang function para matawag o ma-execute sa loob nito.

Useful ito kapag gusto mong magbigay ng custom behavior sa isang function.

Common uses:
- Event handling.
- Array methods tulad ng `forEach()`, `map()`, at `filter()`.
- Asynchronous operations.
- Reusable functions na may customizable actions.

### Sample Code

```javascript
function processUser(name, callback) {
    console.log("Processing user: " + name);

    callback();
}

function showMessage() {
    console.log("User processed successfully.");
}

processUser("Karl", showMessage);
```

Output:

```text
Processing user: Karl
User processed successfully.
```

### How It Works

1. Gumawa tayo ng `processUser()` function.
2. May dalawang parameters ito: `name` at `callback`.
3. Tinawag natin ito gamit ang `"Karl"` at `showMessage`.
4. Ang `showMessage` function ang ipinasa bilang callback.
5. Sa loob ng `processUser()`, tinawag natin ang callback gamit ang `callback()`.
6. Dahil dito, na-execute ang `showMessage()` function.

### Important: Function vs Function Call

```javascript
processUser("Karl", showMessage);
```

Tamang paraan ito kung gusto mong ipasa ang function mismo.

```javascript
processUser("Karl", showMessage());
```

Iba ang behavior nito dahil ine-execute agad ang `showMessage()` bago pa maipasa ang result nito bilang argument.

### Using Arrow Function as Callback

```javascript
function calculate(a, b, callback) {
    let result = a + b;

    callback(result);
}

calculate(10, 20, function(total) {
    console.log("Total: " + total);
});
```

Output:

```text
Total: 30
```

### How It Works

1. Kinukuha ng `calculate()` ang dalawang numbers at isang callback.
2. Ina-add nito ang `a` at `b`.
3. Ipinapasa ang result sa callback gamit ang `callback(result)`.
4. Tinatanggap ng callback ang result sa parameter na `total`.
5. Ipinapakita nito ang total sa console.

Ang callback ay nagbibigay ng flexibility dahil puwede kang magpasa ng iba't ibang functions depende sa gusto mong mangyari.

---

## Lesson 33 – Scope (Global and Local)

### Purpose

Ang Scope ay tumutukoy sa kung saan accessible o puwedeng gamitin ang isang variable sa JavaScript.

Important ito para maintindihan kung bakit may variables na accessible sa buong program habang ang iba ay limited lang sa isang function o block.

### Global Scope

Ang variable na declared outside functions and blocks ay generally accessible sa maraming bahagi ng program.

```javascript
let username = "Karl";

function showUsername() {
    console.log(username);
}

showUsername(); // Karl
console.log(username); // Karl
```

### How It Works

1. Ang `username` ay declared outside the function.
2. Dahil global ang scope nito sa example, puwede itong ma-access sa loob ng `showUsername()`.
3. Puwede rin itong gamitin outside the function.

### Local Function Scope

Ang variable na declared sa loob ng function ay accessible lang sa function na iyon.

```javascript
function greet() {
    let message = "Hello, Karl!";

    console.log(message);
}

greet(); // Hello, Karl!

// console.log(message); // ReferenceError
```

### How It Works

Ang `message` ay declared sa loob ng `greet()` function.

Kaya accessible lang ito sa loob ng function. Kapag sinubukan mo itong gamitin sa labas, magkakaroon ng `ReferenceError`.

### Block Scope

Ang `let` at `const` ay block-scoped. Ibig sabihin, accessible lang sila sa block kung saan sila dineclare.

```javascript
if (true) {
    let age = 21;
    const name = "Karl";

    console.log(age);  // 21
    console.log(name); // Karl
}

// console.log(age);  // ReferenceError
// console.log(name); // ReferenceError
```

### Difference Between var, let, and const

```javascript
if (true) {
    var a = 10;
    let b = 20;
    const c = 30;
}

console.log(a); // 10

// console.log(b); // ReferenceError
// console.log(c); // ReferenceError
```

| Keyword | Scope |
|---|---|
| `var` | Function-scoped or global-scoped |
| `let` | Block-scoped |
| `const` | Block-scoped |

**Best Practice:** Prefer `const` by default, use `let` kapag kailangan baguhin ang value, at iwasan ang `var` sa modern JavaScript code unless may specific reason para gamitin ito.

---

## Lesson 34 – Hoisting and Closures

### Part 1: Hoisting

#### Purpose

Ang Hoisting ay JavaScript behavior kung saan ang declarations ay processed bago ma-execute ang code.

Kaya may mga pagkakataon na puwede mong ma-access ang function o variable bago ang actual declaration nito sa source code.

Pero magkakaiba ang behavior ng `var`, `let`, `const`, at function declarations.

#### Function Declaration Example

```javascript
sayHello();

function sayHello() {
    console.log("Hello, World!");
}
```

Output:

```text
Hello, World!
```

### How It Works

Puwedeng tawagin ang function declaration bago ang line kung saan ito nakasulat dahil available ang function declaration bago magsimula ang normal execution.

#### var Hoisting

```javascript
console.log(age); // undefined

var age = 21;
```

Ang declaration ng `age` ay hoisted at initialized with `undefined`. Ang assignment na `21` ay nangyayari lamang kapag naabot na ng execution ang assignment line.

#### let and const Hoisting

```javascript
// console.log(name); // ReferenceError

let name = "Karl";
```

Ang `let` at `const` ay hoisted din, pero hindi sila accessible bago ang initialization. Ang period na ito ay tinatawag na Temporal Dead Zone (TDZ).

### Hoisting Summary

| Declaration | Behavior Before Declaration |
|---|---|
| Function declaration | Can be called |
| `var` | Returns `undefined` |
| `let` | ReferenceError |
| `const` | ReferenceError |

**Best Practice:** Declare variables before using them para mas readable at predictable ang code.

### Part 2: Closures

#### Purpose

Ang Closure ay nangyayari kapag ang isang inner function ay patuloy na may access sa variables ng outer function kahit tapos na ang execution ng outer function.

Useful ito para sa:
- Private variables.
- Data protection within a function.
- Counters.
- Maintaining state.
- Creating reusable function factories.

#### Sample Code

```javascript
function createGreeting() {
    let message = "Hello";

    function greet() {
        console.log(message);
    }

    return greet;
}

const sayHello = createGreeting();

sayHello(); // Hello
```

### How It Works

1. Tinawag natin ang `createGreeting()`.
2. Gumawa ito ng local variable na `message`.
3. Gumawa rin ito ng inner function na `greet()`.
4. Ibinalik ng outer function ang `greet` function gamit ang `return greet`.
5. Ini-store natin ang returned function sa `sayHello`.
6. Kahit tapos na ang execution ng `createGreeting()`, may access pa rin ang returned function sa `message`.
7. Kapag tinawag ang `sayHello()`, ipinapakita nito ang `"Hello"`.

Ito ang closure: napapanatili ng inner function ang access sa variables ng outer function.

### Practical Example: Create a Counter

```javascript
function createCounter() {
    let count = 0;

    return function() {
        count++;
        console.log(count);
    };
}

const counter = createCounter();

counter(); // 1
counter(); // 2
counter(); // 3
```

### How It Works

1. Gumawa ang `createCounter()` ng variable na `count` na nagsisimula sa 0.
2. Nag-return ito ng inner function.
3. Ini-store natin ang returned function sa `counter`.
4. Sa bawat tawag sa `counter()`, nadadagdagan ang `count`.
5. Nananatili ang previous value ng `count` dahil sa closure.

### Why Is This Useful?

Hindi natin direktang kailangang i-expose ang `count` variable sa labas ng function.

```javascript
function createCounter() {
    let count = 0;

    return {
        increment: function() {
            count++;
        },

        getCount: function() {
            return count;
        }
    };
}

const counter = createCounter();

counter.increment();
counter.increment();

console.log(counter.getCount()); // 2
```

Sa example na ito, hindi direktang mababago ang `count` mula sa outside code. Kailangan dumaan sa methods na `increment()` at `getCount()`.

---

## Phase 05 Summary

Sa phase na ito, natutunan natin kung paano gumawa ng reusable functions at kung paano gumagana ang function behavior sa JavaScript.

| Lesson | Topic | Main Purpose |
|---|---|---|
| 26 | Introduction to Functions | Create reusable blocks of code |
| 27 | Function Parameters | Pass data into functions |
| 28 | Return Statement | Return values from functions |
| 29 | Function Expressions | Store functions inside variables |
| 30 | Arrow Functions | Create functions using shorter syntax |
| 31 | Default Parameters | Provide fallback parameter values |
| 32 | Callback Functions | Pass functions as arguments |
| 33 | Scope | Understand variable accessibility |
| 34 | Hoisting and Closures | Understand declaration behavior and preserved outer variables |

### Key Takeaways

- Functions help organize and reuse code.
- Parameters allow functions to receive different inputs.
- `return` allows functions to send values back.
- Function expressions store functions in variables.
- Arrow functions provide a shorter function syntax.
- Default parameters provide fallback values.
- Callbacks allow functions to be passed to other functions.
- Scope determines where variables can be accessed.
- Hoisting affects how declarations behave before their source-code position.
- Closures allow inner functions to retain access to outer variables.

**End of Phase 05 – JavaScript Functions**