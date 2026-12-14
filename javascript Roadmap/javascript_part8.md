# Phase 08 – Strings, Numbers & Math

## Introduction

Ang JavaScript ay may built-in methods at objects para mas madaling mag-manage ng strings at numbers.

Sa phase na ito, pag-aaralan natin ang:

- String manipulation
- Template literals
- Number conversion and formatting
- Mathematical operations
- Random number generation
- Rounding methods
- Regular expressions
- Input validation

### Practical Uses

- Pag-format ng names at text.
- Pag-compute at pag-format ng prices.
- Pag-generate ng random numbers.
- Pag-validate ng email, phone number, at numeric input.
- Pag-check kung valid ang user input sa registration forms.

---

## Table of Contents

1. [Lesson 51 – String Methods](#lesson-51--string-methods)
2. [Lesson 52 – Template Literals](#lesson-52--template-literals)
3. [Lesson 53 – Number Methods](#lesson-53--number-methods)
4. [Lesson 54 – Math Object](#lesson-54--math-object)
5. [Lesson 55 – Random Numbers](#lesson-55--random-numbers)
6. [Lesson 56 – Rounding Methods](#lesson-56--rounding-methods)
7. [Lesson 57 – Regular Expressions](#lesson-57--regular-expressions)
8. [Lesson 58 – String and Number Validation](#lesson-58--string-and-number-validation)

---

## Lesson 51 – String Methods

### Purpose

Matutunan kung paano gamitin ang built-in string methods para mag-manipulate, mag-search, at mag-extract ng text.

Ang string ay data type na ginagamit para mag-store ng text.

### Sample Code

```javascript
let name = "  karl santos  ";

console.log(name.length);
console.log(name.trim());
console.log(name.toUpperCase());
console.log(name.toLowerCase());
```

**Output:**

```text
15
karl santos
KARL SANTOS
karl santos
```

### Common String Methods

**1. `length`**

Binibilang kung ilang characters ang laman ng string.

```javascript
let message = "Hello";

console.log(message.length);
```

Output: `5`

**2. `trim()`**

Tinatanggal ang whitespace sa simula at dulo ng string.

```javascript
let name = "  Karl  ";

console.log(name.trim());
```

Output: `Karl`

**3. `toUpperCase()`**

Ginagawang uppercase ang lahat ng letters.

```javascript
let name = "karl";

console.log(name.toUpperCase());
```

Output: `KARL`

**4. `toLowerCase()`**

Ginagawang lowercase ang lahat ng letters.

```javascript
let name = "KARL";

console.log(name.toLowerCase());
```

Output: `karl`

**5. `includes()`**

Tinitingnan kung may specific text sa loob ng string. Returns `true` or `false`.

```javascript
let message = "I am learning JavaScript";

console.log(message.includes("JavaScript"));
```

Output: `true`

**6. `replace()`**

Pinapalitan ang matching text.

```javascript
let message = "Hello World";

console.log(message.replace("World", "JavaScript"));
```

Output: `Hello JavaScript`

Note: Ang `replace()` ay karaniwang unang matching occurrence lang ang pinapalitan. Para palitan ang lahat ng matching occurrences, gamitin ang `replaceAll()`.

**7. `slice()`**

Kumukuha ng part ng string gamit ang start at end indexes.

```javascript
let name = "JavaScript";

console.log(name.slice(0, 4));
```

Output: `Java`

### Important Concept

Hindi binabago ng mga common string methods ang original string. Nagre-return sila ng bagong string.

```javascript
let name = "karl";

name.toUpperCase();

console.log(name);
```

Output: `karl`

Kung gusto mong ma-save ang result:

```javascript
name = name.toUpperCase();
```

---

## Lesson 52 – Template Literals

### Purpose

Matutunan kung paano gumawa ng strings na may dynamic values nang hindi gumagamit ng maraming concatenation.

Gumagamit ang template literals ng backticks (`` ` ``) sa halip na ordinary double quotes o single quotes.

### Sample Code

```javascript
let firstName = "Karl";
let age = 21;
let course = "BSIT";

let message = `My name is ${firstName}. I am ${age} years old and taking ${course}.`;

console.log(message);
```

**Output:**

```text
My name is Karl. I am 21 years old and taking BSIT.
```

### How It Works

```javascript
${firstName}
```

Ang `${}` ay tinatawag na interpolation. Dito natin inilalagay ang variable o expression na gusto nating isama sa string.

### String Concatenation vs Template Literals

**Using Concatenation:**

```javascript
let name = "Karl";
let age = 21;

console.log("My name is " + name + " and I am " + age + " years old.");
```

**Using Template Literals:**

```javascript
console.log(`My name is ${name} and I am ${age} years old.`);
```

Mas readable ang template literals kapag maraming variables ang kailangan isama.

### Expressions Inside Template Literals

Pwede ring maglagay ng mathematical expressions.

```javascript
let price = 35000;
let quantity = 2;

console.log(`Total: ${price * quantity}`);
```

Output: `Total: 70000`

### Multiline Strings

Hindi na kailangan ng `\n` para gumawa ng bagong line.

```javascript
let message = `Hello Karl,
Welcome to JavaScript!
Keep learning and practicing.`;

console.log(message);
```

---

## Lesson 53 – Number Methods

### Purpose

Matutunan kung paano mag-convert, mag-check, at mag-format ng numerical values.

Important ito kapag ang user input ay galing sa HTML forms dahil ang values mula sa input fields ay karaniwang strings.

### Sample Code

```javascript
let price = "1500";

let convertedPrice = Number(price);

console.log(convertedPrice);
console.log(typeof convertedPrice);
```

**Output:**

```text
1500
number
```

### Common Number Methods and Functions

**1. `Number()`**

Nagko-convert ng value into a number kapag possible.

```javascript
let value = "100";

console.log(Number(value));
```

Output: `100`

Kapag hindi valid ang conversion:

```javascript
console.log(Number("Hello"));
```

Output: `NaN`

**2. `parseInt()`**

Kinukuha ang integer portion ng string.

```javascript
console.log(parseInt("25"));
console.log(parseInt("25.75"));
```

Output:

```text
25
25
```

**3. `parseFloat()`**

Nagko-convert ng string into a floating-point number.

```javascript
console.log(parseFloat("25.75"));
```

Output: `25.75`

**4. `toFixed()`**

Ginagamit para mag-format ng number sa specified decimal places. Ang result nito ay string.

```javascript
let price = 99.5678;

console.log(price.toFixed(2));
```

Output: `99.57`

**5. `Number.isInteger()`**

Tinitingnan kung ang value ay integer.

```javascript
console.log(Number.isInteger(100));
console.log(Number.isInteger(100.5));
```

Output:

```text
true
false
```

**6. `Number.isNaN()`**

Tinitingnan kung ang value ay mismong `NaN`.

```javascript
console.log(Number.isNaN(NaN));
console.log(Number.isNaN("Hello"));
```

Output:

```text
true
false
```

### Important Concept: Number Conversion

| Function | Purpose |
|---|---|
| `Number()` | Converts an entire value into a number |
| `parseInt()` | Parses an integer |
| `parseFloat()` | Parses a decimal number |
| `toFixed()` | Formats decimal places |
| `Number.isInteger()` | Checks if integer |
| `Number.isNaN()` | Checks if value is NaN |

Note: Magkaiba ang `Number("25abc")` at `parseInt("25abc")`. Ang una ay `NaN`, habang ang pangalawa ay `25`.

---

## Lesson 54 – Math Object

### Purpose

Matutunan kung paano gamitin ang built-in `Math` object para sa mathematical calculations.

Hindi kailangang gumawa ng sariling function para sa common mathematical operations dahil may built-in methods na ang JavaScript.

### Sample Code

```javascript
console.log(Math.PI);
console.log(Math.abs(-10));
console.log(Math.sqrt(64));
console.log(Math.pow(2, 3));
console.log(Math.max(10, 20, 30));
console.log(Math.min(10, 20, 30));
```

**Output:**

```text
3.141592653589793
10
8
8
30
10
```

### Common Math Methods

**1. `Math.PI`**

Returns the mathematical constant pi.

```javascript
console.log(Math.PI);
```

**2. `Math.abs()`**

Returns the absolute value.

```javascript
console.log(Math.abs(-25));
```

Output: `25`

**3. `Math.sqrt()`**

Kinukuha ang square root.

```javascript
console.log(Math.sqrt(81));
```

Output: `9`

**4. `Math.pow()`**

Kinukuha ang power ng isang number.

```javascript
console.log(Math.pow(2, 3));
```

Output: `8`

Equivalent:

```javascript
console.log(2 ** 3);
```

**5. `Math.max()`**

Hinahanap ang pinakamataas na value.

```javascript
console.log(Math.max(10, 50, 20));
```

Output: `50`

**6. `Math.min()`**

Hinahanap ang pinakamababang value.

```javascript
console.log(Math.min(10, 50, 20));
```

Output: `10`

---

## Lesson 55 – Random Numbers

### Purpose

Matutunan kung paano mag-generate ng random numbers gamit ang `Math.random()`.

Useful ito sa games, randomized selections, simulations, at iba pang applications.

### Sample Code

```javascript
let randomNumber = Math.random();

console.log(randomNumber);
```

Possible output:

```text
0.7358291
```

Ang `Math.random()` ay nagre-return ng pseudo-random number na greater than or equal to `0` at less than `1`.

### Generate Random Integer from 1 to 10

```javascript
let randomNumber = Math.floor(Math.random() * 10) + 1;

console.log(randomNumber);
```

Possible output: `7`

### Generate Random Integer from 1 to 100

```javascript
let randomNumber = Math.floor(Math.random() * 100) + 1;

console.log(randomNumber);
```

Possible output: `85`

### Reusable Random Number Function

```javascript
function getRandomNumber(min, max) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(getRandomNumber(1, 100));
console.log(getRandomNumber(50, 200));
```

### How It Works

```javascript
Math.floor(Math.random() * (max - min + 1)) + min;
```

Breakdown:

1. `Math.random()` – generates a decimal from 0 up to, but not including, 1.
2. `max - min + 1` – calculates the number of possible integer values.
3. Multiplication – scales the random decimal.
4. `Math.floor()` – removes the decimal portion by rounding down.
5. `+ min` – shifts the range to start at the minimum value.

Note: `Math.random()` is not suitable for security-sensitive values such as passwords, authentication tokens, or cryptographic keys. For those, use the Web Crypto API.

---

## Lesson 56 – Rounding Methods

### Purpose

Matutunan kung paano mag-round ng decimal numbers depending sa kailangan ng application.

Useful ito sa prices, measurements, grades, at calculations.

### Common Rounding Methods

**1. `Math.round()`**

Rounds to the nearest integer.

```javascript
console.log(Math.round(4.4));
console.log(Math.round(4.5));
```

Output:

```text
4
5
```

**2. `Math.floor()`**

Always rounds down toward negative infinity.

```javascript
console.log(Math.floor(4.9));
console.log(Math.floor(4.1));
```

Output:

```text
4
4
```

**3. `Math.ceil()`**

Always rounds up toward positive infinity.

```javascript
console.log(Math.ceil(4.1));
console.log(Math.ceil(4.9));
```

Output:

```text
5
5
```

**4. `Math.trunc()`**

Tinatanggal lang ang decimal portion without rounding.

```javascript
console.log(Math.trunc(4.9));
console.log(Math.trunc(-4.9));
```

Output:

```text
4
-4
```

### Comparison

| Method | Behavior | Example |
|---|---|---|
| `Math.round()` | Nearest integer | `4.6` → `5` |
| `Math.floor()` | Down toward -Infinity | `4.9` → `4` |
| `Math.ceil()` | Up toward +Infinity | `4.1` → `5` |
| `Math.trunc()` | Removes decimal part | `4.9` → `4` |

Important: Magkaiba ang `Math.floor(-4.5)` at `Math.trunc(-4.5)`. Ang una ay `-5`, habang ang pangalawa ay `-4`.

---

## Lesson 57 – Regular Expressions

### Purpose

Matutunan kung paano gumamit ng Regular Expressions o RegEx para mag-search, mag-match, at mag-validate ng text patterns.

Useful ito sa email validation, phone number validation, password rules, at text searching.

### Sample Code

```javascript
let message = "I am learning JavaScript";

let pattern = /JavaScript/;

console.log(pattern.test(message));
```

Output: `true`

### How It Works

```javascript
/JavaScript/
```

Ito ang regular expression pattern na hahanapin sa text.

```javascript
pattern.test(message);
```

Ang `test()` ay nagre-return ng `true` kapag may matching pattern at `false` kapag wala.

### Common RegEx Patterns

| Pattern | Meaning |
|---|---|
| `.` | Any character except line terminators by default |
| `\d` | Any digit (0–9) |
| `\D` | Any non-digit |
| `\w` | Word character (letters, digits, underscore) |
| `\s` | Whitespace |
| `^` | Start of string |
| `$` | End of string |
| `+` | One or more |
| `*` | Zero or more |
| `?` | Zero or one |
| `{n}` | Exactly n repetitions |
| `[abc]` | Any one of a, b, or c |

### Example: Check if Text Contains Numbers

```javascript
let message = "My age is 21";

let pattern = /\d/;

console.log(pattern.test(message));
```

Output: `true`

### Example: Check if Text Contains Only Digits

```javascript
let number = "12345";

let pattern = /^\d+$/;

console.log(pattern.test(number));
```

Output: `true`

### Example: Replace Matching Text

```javascript
let message = "Hello 123";

let result = message.replace(/\d/g, "");

console.log(result);
```

Output: `Hello `

Ang `g` flag ay nangangahulugang global matching, kaya lahat ng matching digits ay papalitan.

### Common RegEx Flags

| Flag | Purpose |
|---|---|
| `g` | Global matching |
| `i` | Case-insensitive matching |
| `m` | Multiline matching |

---

## Lesson 58 – String and Number Validation

### Purpose

Matutunan kung paano i-check kung valid ang user input bago ito gamitin sa application.

Important ito sa forms tulad ng registration, login, checkout, at student information systems.

### Part 1 – String Validation

Example: Checking if a username is empty.

```javascript
let username = "Karl";

if (username.trim() === "") {
    console.log("Username is required");
} else {
    console.log("Username is valid");
}
```

**Output:**

```text
Username is valid
```

Bakit ginagamit ang `trim()`?

Para hindi maituring na valid ang input na puro spaces lang.

### Part 2 – Number Validation

Example: Checking if the input is a valid number.

```javascript
let age = "21";

if (age.trim() === "" || !Number.isFinite(Number(age))) {
    console.log("Invalid age");
} else {
    console.log("Valid age");
}
```

**Output:**

```text
Valid age
```

Ang `Number.isFinite()` ay nagche-check kung ang value ay finite number at hindi `NaN`, `Infinity`, o `-Infinity`.

### Part 3 – Range Validation

Example: Checking if the age is within an allowed range.

```javascript
let age = 21;

if (!Number.isInteger(age) || age < 18 || age > 100) {
    console.log("Invalid age");
} else {
    console.log("Age accepted");
}
```

**Output:**

```text
Age accepted
```

### Part 4 – RegEx Validation

Example: Checking if a username contains only letters and numbers.

```javascript
let username = "Karl123";

let pattern = /^[a-zA-Z0-9]+$/;

if (pattern.test(username)) {
    console.log("Valid username");
} else {
    console.log("Invalid username");
}
```

**Output:**

```text
Valid username
```

### Part 5 – Combining Validations

Example: Basic registration input validation.

```javascript
let username = "Karl123";
let age = "21";

let usernamePattern = /^[a-zA-Z0-9]+$/;

let isUsernameValid = usernamePattern.test(username);
let isAgeValid = age.trim() !== "" &&
    Number.isInteger(Number(age)) &&
    Number(age) >= 18;

if (isUsernameValid && isAgeValid) {
    console.log("Registration input accepted");
} else {
    console.log("Please check your information");
}
```

### Important Validation Concepts

- `trim()` – removes whitespace sa simula at dulo.
- `Number()` – converts string into number.
- `Number.isFinite()` – checks if finite number.
- `Number.isInteger()` – checks if integer.
- `RegEx.test()` – checks if text matches a pattern.
- `&&` – ensures na lahat ng required conditions ay true.
- `||` – ginagamit kapag kahit isa sa conditions ay invalid.

**Important:** Client-side validation improves user experience, pero hindi ito sapat para sa security. Dapat may validation din sa backend dahil puwedeng i-bypass ang JavaScript sa browser.

---

## Phase 08 Summary

| Lesson | Topic | Main Concept |
|---|---|---|
| 51 | String Methods | Manipulating text |
| 52 | Template Literals | Dynamic and multiline strings |
| 53 | Number Methods | Converting and formatting numbers |
| 54 | Math Object | Mathematical operations |
| 55 | Random Numbers | Generating random values |
| 56 | Rounding Methods | Handling decimal numbers |
| 57 | Regular Expressions | Matching text patterns |
| 58 | String and Number Validation | Checking user input |

## Key Takeaways

After completing this phase, dapat naiintindihan mo na:

1. Ang string methods ay ginagamit para mag-manipulate ng text.
2. Ang template literals ay nagpapadali sa pag-combine ng strings at variables.
3. Ang number methods ay useful sa conversion at formatting.
4. Ang `Math` object ay may built-in mathematical functions.
5. Ang `Math.random()` ay ginagamit para mag-generate ng pseudo-random values.
6. Magkakaiba ang behavior ng `round()`, `floor()`, `ceil()`, at `trunc()`.
7. Ang RegEx ay ginagamit para mag-match ng text patterns.
8. Ang validation ay tumutulong para maiwasan ang invalid user input.

