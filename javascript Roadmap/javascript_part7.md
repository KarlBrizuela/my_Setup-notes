# Phase 07 – JavaScript Objects

## Introduction

Ang **JavaScript Object** ay isang data structure na ginagamit para mag-store ng related information gamit ang `key: value` pairs.

Unlike arrays na gumagamit ng numerical indexes, ang objects ay gumagamit ng property names o keys para ma-access ang data.

### Example

```javascript
const student = {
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

### Practical Uses

- Pag-store ng user information.
- Pag-manage ng products at orders.
- Pag-organize ng employee records.
- Pag-handle ng API responses.
- Pagbuo ng structured application data.

---

## Table of Contents

1. [Lesson 44 – Introduction to Objects](#lesson-44--introduction-to-objects)
2. [Lesson 45 – Object Properties](#lesson-45--object-properties)
3. [Lesson 46 – Object Methods](#lesson-46--object-methods)
4. [Lesson 47 – this Keyword](#lesson-47--this-keyword)
5. [Lesson 48 – Nested Objects](#lesson-48--nested-objects)
6. [Lesson 49 – Destructuring](#lesson-49--destructuring)
7. [Lesson 50 – Spread and Rest Operators](#lesson-50--spread-and-rest-operators)

---

## Lesson 44 – Introduction to Objects

### Purpose

Matutunan kung paano gumawa ng objects at mag-store ng multiple related values sa isang variable.

### Sample Code

```javascript
const person = {
    name: "Karl",
    age: 21,
    address: "Philippines"
};

console.log(person);
console.log(person.name);
```

### How It Works

- `const person` – variable na naglalaman ng object.
- `name`, `age`, `address` – properties o keys ng object.
- `"Karl"`, `21`, `"Philippines"` – values ng bawat property.
- `person.name` – ginagamit para ma-access ang specific property.

Ang object ay enclosed sa curly braces `{}` at bawat property ay may key at value.

### Important Concept

```javascript
const user = {};
```

Pwede ring gumawa ng empty object at lagyan ito ng properties later.

---

## Lesson 45 – Object Properties

### Purpose

Matutunan kung paano mag-access, mag-add, mag-update, at mag-delete ng object properties.

### Sample Code

```javascript
const student = {
    name: "Karl",
    age: 21
};

// Access property
console.log(student.name);

// Add property
student.course = "BSIT";

// Update property
student.age = 22;

// Delete property
delete student.name;

console.log(student);
```

### How It Works

**1. Accessing Properties**

```javascript
console.log(student.name);
console.log(student["age"]);
```

May dalawang common ways para mag-access ng properties:

- Dot notation: `student.name`
- Bracket notation: `student["name"]`

**2. Adding Properties**

```javascript
student.email = "karl@example.com";
```

Kapag wala pang property na `email`, automatic itong maidagdag sa object.

**3. Updating Properties**

```javascript
student.age = 23;
```

Papaltan nito ang existing value ng `age`.

**4. Deleting Properties**

```javascript
delete student.age;
```

Tatanggalin nito ang `age` property sa object.

### Important Concept

Gamitin ang bracket notation kapag dynamic ang property name.

```javascript
const property = "name";

console.log(student[property]);
```

---

## Lesson 46 – Object Methods

### Purpose

Matutunan kung paano maglagay ng functions sa loob ng objects.

Ang function na nasa loob ng object ay tinatawag na **method**.

### Sample Code

```javascript
const user = {
    name: "Karl",

    greet: function() {
        console.log("Hello, " + this.name);
    }
};

user.greet();
```

**Output:**
```text
Hello, Karl
```

### How It Works

- `user` – object.
- `name` – property.
- `greet` – method.
- `function()` – function na naka-store sa object.
- `user.greet()` – paraan para tawagin ang method.

### Modern Method Syntax

Pwede ring isulat ang object methods nang mas simple:

```javascript
const user = {
    name: "Karl",

    greet() {
        console.log(`Hello, ${this.name}`);
    }
};

user.greet();
```

### Passing Parameters to Methods

```javascript
const calculator = {
    add(a, b) {
        return a + b;
    }
};

console.log(calculator.add(10, 20));
```

**Output:**
```text
30
```

---

## Lesson 47 – this Keyword

### Purpose

Matutunan kung paano ginagamit ang `this` para i-reference ang object na tumatawag sa isang method.

### Sample Code

```javascript
const person = {
    firstName: "Karl",
    lastName: "Santos",

    getFullName() {
        return this.firstName + " " + this.lastName;
    }
};

console.log(person.getFullName());
```

**Output:**
```text
Karl Santos
```

### How It Works

Ang `this` ay tumutukoy sa object kung saan tinawag ang method.

```javascript
this.firstName
```

Meaning, kunin ang `firstName` property mula sa object na tumatawag sa method.

Sa example:

```javascript
person.getFullName();
```

Ang `this` sa method ay tumutukoy sa `person` object.

### Important Concept: Arrow Functions

Magkaiba ang behavior ng `this` sa regular functions at arrow functions.

```javascript
const person = {
    name: "Karl",

    greet: () => {
        console.log(this.name);
    }
};

person.greet();
```

Hindi nito automatically nire-reference ang `person` object. Ang arrow function ay kumukuha ng `this` mula sa surrounding scope.

**Remember:** Para sa regular object methods, mas madaling gamitin ang method shorthand o regular function kapag kailangan mo ng `this`.

---

## Lesson 48 – Nested Objects

### Purpose

Matutunan kung paano maglagay ng object sa loob ng another object.

Useful ito kapag may data na may sariling group o category.

### Sample Code

```javascript
const student = {
    name: "Karl",
    age: 21,

    address: {
        city: "Gapan",
        province: "Nueva Ecija",
        country: "Philippines"
    }
};

console.log(student.name);
console.log(student.address.city);
console.log(student.address.province);
```

**Output:**
```text
Karl
Gapan
Nueva Ecija
```

### How It Works

Ang `address` ay isang property na ang value ay another object.

Para ma-access ang nested property:

```javascript
student.address.city
```

Breakdown:

1. `student` – parent object.
2. `address` – nested object.
3. `city` – property sa loob ng nested object.

### Multiple Nested Objects

```javascript
const employee = {
    name: "Karl",

    department: {
        name: "IT",
        manager: {
            name: "John",
            position: "IT Manager"
        }
    }
};

console.log(employee.department.manager.name);
```

**Output:**
```text
John
```

### Optional Chaining

Kapag hindi sigurado kung existing ang nested property, pwede gamitin ang `?.`.

```javascript
console.log(employee.department?.manager?.name);
```

Kapag `null` o `undefined` ang isang property sa chain, hindi mag-e-error ang access; magre-return ito ng `undefined`.

---

## Lesson 49 – Destructuring

### Purpose

Matutunan kung paano kunin ang properties ng object at ilagay ang values sa separate variables.

Instead na paulit-ulit gumamit ng dot notation, pwede gumamit ng destructuring.

### Sample Code

```javascript
const user = {
    name: "Karl",
    age: 21,
    course: "BSIT"
};

const { name, age, course } = user;

console.log(name);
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

```javascript
const { name, age } = user;
```

Meaning:

- Kunin ang value ng `name` mula sa `user`.
- Kunin ang value ng `age` mula sa `user`.
- Gumawa ng variables na `name` at `age`.

### Renaming Variables

Pwede ring palitan ang pangalan ng variable.

```javascript
const user = {
    name: "Karl",
    age: 21
};

const { name: userName, age: userAge } = user;

console.log(userName);
console.log(userAge);
```

**Output:**
```text
Karl
21
```

### Default Values

Pwede ring magbigay ng default value kapag walang existing property o `undefined` ang value.

```javascript
const user = {
    name: "Karl"
};

const { name, age = 18 } = user;

console.log(age);
```

**Output:**
```text
18
```

### Nested Destructuring

```javascript
const student = {
    name: "Karl",
    address: {
        city: "Gapan"
    }
};

const {
    address: { city }
} = student;

console.log(city);
```

**Output:**
```text
Gapan
```

---

## Lesson 50 – Spread and Rest Operators

### Purpose

Matutunan ang dalawang uses ng `...` operator:

- **Spread:** ginagamit para i-expand ang values ng array o object.
- **Rest:** ginagamit para pagsama-samahin ang remaining values sa isang array o object.

Magkapareho ang syntax nila (`...`), pero magkaiba ang purpose depende sa context.

### Part 1 – Spread Operator

Ginagamit ang spread para i-expand o ikalat ang contents ng isang array o object.

#### Spread with Arrays

```javascript
const numbers = [10, 20, 30];

const newNumbers = [...numbers, 40, 50];

console.log(newNumbers);
```

**Output:**
```text
[10, 20, 30, 40, 50]
```

Dito, kinopya ang values ng `numbers` papunta sa bagong array at nagdagdag ng additional values.

#### Spread with Objects

```javascript
const user = {
    name: "Karl",
    age: 21
};

const updatedUser = {
    ...user,
    course: "BSIT"
};

console.log(updatedUser);
```

**Output:**
```text
{
    name: "Karl",
    age: 21,
    course: "BSIT"
}
```

Pwede ring i-override ang existing property:

```javascript
const updatedUser = {
    ...user,
    age: 22
};
```

Ang `age` ay magiging `22` sa bagong object.

### Part 2 – Rest Operator

Ginagamit ang rest para pagsama-samahin ang remaining values into one array or object.

#### Rest with Functions

```javascript
function getTotal(...numbers) {
    return numbers.reduce((total, number) => total + number, 0);
}

console.log(getTotal(10, 20, 30, 40));
```

**Output:**
```text
100
```

### How It Works

```javascript
function getTotal(...numbers)
```

Ang `...numbers` ay kumukuha sa lahat ng arguments at pinagsasama ang mga ito sa isang array.

Equivalent result:

```javascript
numbers = [10, 20, 30, 40];
```

Pagkatapos, ginagamit ang `reduce()` para pagsamahin ang lahat ng numbers.

#### Rest with Array Destructuring

```javascript
const numbers = [10, 20, 30, 40, 50];

const [first, second, ...remaining] = numbers;

console.log(first);
console.log(second);
console.log(remaining);
```

**Output:**
```text
10
20
[30, 40, 50]
```

#### Rest with Object Destructuring

```javascript
const user = {
    name: "Karl",
    age: 21,
    course: "BSIT",
    city: "Gapan"
};

const { name, ...otherDetails } = user;

console.log(name);
console.log(otherDetails);
```

**Output:**
```text
Karl

{
    age: 21,
    course: "BSIT",
    city: "Gapan"
}
```

### Spread vs Rest

| Spread | Rest |
|---|---|
| Nag-e-expand ng values | Nagco-collect ng remaining values |
| Commonly used sa arrays at objects | Commonly used sa functions at destructuring |
| `...array` | `...parameters` |

### Important Notes

- Ang spread ay gumagawa ng shallow copy, hindi deep copy.
- Ang nested objects o arrays ay maaari pa ring shared references.
- Sa function parameters, dapat nasa huli ang rest parameter.
- Sa destructuring, ang rest element ay dapat nasa huli rin.

---

## Phase 07 Summary

| Lesson | Topic | Main Concept |
|---|---|---|
| 44 | Introduction to Objects | Creating objects |
| 45 | Object Properties | Access, add, update, delete |
| 46 | Object Methods | Functions inside objects |
| 47 | this Keyword | Referencing the calling object |
| 48 | Nested Objects | Objects inside objects |
| 49 | Destructuring | Extracting object properties |
| 50 | Spread and Rest Operators | Expanding and collecting values |

## Key Takeaways

After completing this phase, dapat naiintindihan mo na:

1. Ang objects ay ginagamit para mag-store ng related data using key-value pairs.
2. Ang properties ang naglalaman ng information ng object.
3. Ang methods ay functions na naka-store sa loob ng objects.
4. Ang `this` ay ginagamit para i-reference ang object sa regular method calls.
5. Ang nested objects ay useful para mag-organize ng complex data.
6. Ang destructuring ay shortcut para kumuha ng object properties.
7. Ang spread ay nag-e-expand ng values, habang ang rest ay nagco-collect ng remaining values.

**Objects are one of the most important foundations of JavaScript**, lalo na kapag gumagawa ka na ng real-world applications at nakikipag-communicate sa APIs.

---



