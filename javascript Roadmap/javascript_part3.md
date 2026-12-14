# Phase 03 – JavaScript Conditions

Ang Conditional Statements ay ginagamit para magdesisyon ang JavaScript kung aling block of code ang dapat i-execute depende sa kung true o false ang isang condition.

Halimbawa:
- Checking kung pasado o bagsak ang student.
- Checking kung valid ang username at password.
- Checking kung allowed ang user na mag-access sa isang page.
- Pagbibigay ng different actions depende sa user input.

## Table of Contents

1. [Lesson 16 – If Statement](#lesson-16--if-statement)
2. [Lesson 17 – Else and Else If](#lesson-17--else-and-else-if)
3. [Lesson 18 – Switch Statement](#lesson-18--switch-statement)
4. [Lesson 19 – Ternary Operator](#lesson-19--ternary-operator)
5. [Lesson 20 – Truthy and Falsy Values](#lesson-20--truthy-and-falsy-values)

---

## Lesson 16 – If Statement

### Purpose

Ang `if` statement ay ginagamit para mag-execute ng code kapag ang isang condition ay `true`.

Kung false naman ang condition, hindi ie-execute ang code sa loob ng `if` block.

### Syntax

```javascript
if (condition) {
    // Code to execute if condition is true
}
```

### Sample Code

```javascript
let age = 21;

if (age >= 18) {
    console.log("You are an adult.");
}
```

### How It Works

1. Gumawa tayo ng variable na `age` na may value na `21`.
2. Chine-check ng `if` statement kung ang `age` ay greater than or equal to `18`.
3. Dahil true ang condition, ie-execute ang code sa loob ng `if` block.
4. Ipapakita sa console ang `"You are an adult."`.

### Important Parts

| Code | Purpose |
|---|---|
| `if` | Nagsisimula ng conditional statement |
| `(age >= 18)` | Condition na kailangang i-check |
| `{ }` | Naglalaman ng code na ie-execute kapag true |
| `console.log()` | Nagpapakita ng output |

### Another Example: Checking Student Grade

```javascript
let grade = 85;

if (grade >= 75) {
    console.log("Passed");
}
```

Kapag 75 or higher ang grade, ipapakita ang `"Passed"`.

Kung below 75 naman, walang output dahil wala tayong ibang condition na nagha-handle nito.

---

## Lesson 17 – Else and Else If

### Purpose

Ang `else` at `else if` ay ginagamit para magkaroon ng multiple possible outcomes ang isang conditional statement.

- `if` – unang condition na iche-check.
- `else if` – additional condition kapag false ang naunang condition.
- `else` – fallback kapag lahat ng previous conditions ay false.

### Sample Code: If and Else

```javascript
let age = 16;

if (age >= 18) {
    console.log("You are an adult.");
} else {
    console.log("You are a minor.");
}
```

### How It Works

1. Chine-check kung ang age ay 18 or above.
2. Dahil 16 lang ang age, false ang condition.
3. Dahil false ang `if`, ie-execute ang `else` block.
4. Ipapakita ang `"You are a minor."`.

### Sample Code: If, Else If, and Else

```javascript
let grade = 85;

if (grade >= 90) {
    console.log("Excellent");
} else if (grade >= 80) {
    console.log("Very Good");
} else if (grade >= 75) {
    console.log("Passed");
} else {
    console.log("Failed");
}
```

### How It Works

Dadaan ang JavaScript sa conditions mula taas pababa.

| Condition | Result |
|---|---|
| `grade >= 90` | false |
| `grade >= 80` | true |
| `grade >= 75` | Hindi na iche-check |
| `else` | Hindi ie-execute |

Dahil 85 ang grade, ang second condition ang unang naging true. Kaya `"Very Good"` ang output.

**Important:** Kapag may condition na naging true, ie-execute na ang corresponding block at hindi na iche-check ang mga kasunod na `else if` conditions.

### Best Practice

Ayusin ang order ng conditions mula sa mas mataas o mas specific na condition papunta sa mas mababa, para maiwasan ang incorrect results.

---

## Lesson 18 – Switch Statement

### Purpose

Ang `switch` statement ay ginagamit kapag kailangan mong ikumpara ang isang value sa maraming possible cases.

Useful ito kapag maraming possible choices gaya ng:
- User roles
- Menu selections
- Days of the week
- Status values
- Payment methods

### Syntax

```javascript
switch (expression) {
    case value1:
        // Code
        break;

    case value2:
        // Code
        break;

    default:
        // Code if no case matches
}
```

### Sample Code

```javascript
let day = 3;

switch (day) {
    case 1:
        console.log("Monday");
        break;

    case 2:
        console.log("Tuesday");
        break;

    case 3:
        console.log("Wednesday");
        break;

    case 4:
        console.log("Thursday");
        break;

    default:
        console.log("Invalid day");
}
```

### How It Works

1. Ang value ng `day` ay `3`.
2. Ikinukumpara ng `switch` ang value sa bawat `case`.
3. Nahanap nito ang `case 3`.
4. Ie-execute ang code sa loob ng matching case.
5. Ang `break` ay nagtatapos sa switch block para hindi magpatuloy sa ibang cases.

Output:

```text
Wednesday
```

### Important Parts

| Keyword | Purpose |
|---|---|
| `switch` | Nagsisimula ng switch statement |
| `case` | Naglalagay ng possible matching value |
| `break` | Humihinto sa switch statement |
| `default` | Fallback kapag walang matching case |

### Why Use Break?

```javascript
let role = "admin";

switch (role) {
    case "admin":
        console.log("Admin Access");
        break;

    case "user":
        console.log("User Access");
        break;

    default:
        console.log("No Access");
}
```

Kapag walang `break`, maaaring magpatuloy ang execution sa mga susunod na cases kahit hindi naman tumugma ang values. Tinatawag itong fall-through.

**Note:** Ang `switch` ay gumagamit ng strict comparison (`===`) sa pag-match ng cases.

---

## Lesson 19 – Ternary Operator

### Purpose

Ang Ternary Operator ay shorthand version ng simple `if...else` statement.

Ginagamit ito kapag gusto mong magsagawa ng conditional decision sa mas maikling expression.

### Syntax

```javascript
condition ? valueIfTrue : valueIfFalse;
```

May tatlong important parts:
- Condition – ang iche-check.
- `?` – naghihiwalay sa condition at true result.
- `:` – naghihiwalay sa true at false results.

### Sample Code

```javascript
let age = 21;

let result = age >= 18 ? "Adult" : "Minor";

console.log(result); // Adult
```

### How It Works

1. Chine-check kung ang `age` ay 18 or above.
2. Dahil 21 ang age, true ang condition.
3. Pinipili ang `"Adult"`.
4. Ini-store ang result sa variable na `result`.

Kung false naman ang condition, `"Minor"` ang magiging value.

### Equivalent If Else Version

Ang ternary expression sa taas ay katumbas ng:

```javascript
let age = 21;
let result;

if (age >= 18) {
    result = "Adult";
} else {
    result = "Minor";
}

console.log(result);
```

### Practical Example: Pass or Fail

```javascript
let grade = 85;

let status = grade >= 75 ? "Passed" : "Failed";

console.log(status); // Passed
```

Mas concise ang ternary operator kapag simple lang ang condition at dalawang possible results.

**Best Practice:** Iwasan ang sobrang nested ternary operators dahil mas mahirap basahin at i-maintain ang code. Gumamit ng `if...else` kapag complicated ang conditions.

---

## Lesson 20 – Truthy and Falsy Values

### Purpose

Ang Truthy and Falsy Values ay tumutukoy sa kung paano kino-convert ng JavaScript ang isang value into Boolean kapag ginagamit ito sa conditional expressions.

Hindi lang `true` at `false` ang puwedeng gamitin sa conditions. Puwede ring gumamit ng strings, numbers, objects, at iba pang values.

### Falsy Values

Ito ang mga values na nagiging `false` kapag kino-convert sa Boolean.

| Value | Description |
|---|---|
| `false` | Boolean false |
| `0` | Number zero |
| `-0` | Negative zero |
| `0n` | BigInt zero |
| `""` | Empty string |
| `null` | Walang value |
| `undefined` | Hindi pa defined ang value |
| `NaN` | Not a Number |

### Truthy Values

Halos lahat ng ibang values ay truthy, kabilang ang:

| Value | Result |
|---|---|
| `"Hello"` | true |
| `"0"` | true |
| `"false"` | true |
| `1` | true |
| `-1` | true |
| `[]` | true |
| `{}` | true |
| `function() {}` | true |

**Important:** Kahit empty array (`[]`) at empty object (`{}`), truthy pa rin sa JavaScript.

### Sample Code

```javascript
let username = "";

if (username) {
    console.log("Username is provided.");
} else {
    console.log("Username is empty.");
}
```

### How It Works

1. Ang `username` ay may empty string na value (`""`).
2. Sa loob ng `if`, kino-convert ni JavaScript ang value into Boolean.
3. Ang empty string ay falsy.
4. Kaya `else` block ang ie-execute.
5. Ipapakita ang `"Username is empty."`.

### Using Boolean()

Puwede mong gamitin ang `Boolean()` para makita kung truthy o falsy ang isang value.

```javascript
console.log(Boolean("Hello")); // true
console.log(Boolean(""));      // false
console.log(Boolean(100));     // true
console.log(Boolean(0));       // false
console.log(Boolean([]));      // true
console.log(Boolean(null));    // false
```

### Practical Example: Checking User Input

```javascript
let username = "Karl";

if (username) {
    console.log("Welcome, " + username);
} else {
    console.log("Please enter your username.");
}
```

Kapag may laman ang `username`, magiging truthy ito at ipapakita ang welcome message.

Kapag empty string naman ang value, falsy ito at ipapakita ang prompt message.

**Important:** Ang truthy/falsy check ay hindi kapalit ng complete input validation. Halimbawa, ang `"   "` (spaces lang) ay truthy pa rin. Kung kailangan mong i-check kung may actual text, puwede mong gamitin ang `.trim()`.

```javascript
let username = "   ";

if (username.trim()) {
    console.log("Username is provided.");
} else {
    console.log("Username is empty.");
}
```

---

## Phase 03 Summary

Sa phase na ito, natutunan natin kung paano gumawa ng decisions gamit ang JavaScript conditions.

| Lesson | Topic | Main Purpose |
|---|---|---|
| 16 | If Statement | Execute code kapag true ang condition |
| 17 | Else and Else If | Handle multiple possible outcomes |
| 18 | Switch Statement | Select code based on matching values |
| 19 | Ternary Operator | Short version ng simple if-else |
| 20 | Truthy and Falsy Values | Understand how JavaScript evaluates values as Boolean |

### Key Takeaways

- Use `if` kapag may condition kang gustong i-check.
- Use `else if` kapag may additional conditions.
- Use `else` bilang fallback kapag walang condition na true.
- Use `switch` kapag maraming possible matching values.
- Use ternary operators para sa simple conditional expressions.
- Understand truthy and falsy values para malaman kung paano nagde-decide ang JavaScript sa conditions.

**End of Phase 03 – JavaScript Conditions**