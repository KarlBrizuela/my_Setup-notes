# Phase 09 – Dates & Data Types

## Introduction

May built-in `Date` object ang JavaScript para mag-manage ng dates at time. Mayroon din itong ibang data structures tulad ng `Set` at `Map`, na may special behavior kumpara sa ordinary arrays at objects.

Sa phase na ito, pag-aaralan natin ang:

- Creating and accessing dates
- Formatting date values
- Getters and setters
- JavaScript Sets
- JavaScript Maps
- `typeof` operator
- `undefined`, `null`, at `NaN`

### Practical Uses

- Pag-record ng registration dates.
- Pag-display ng transaction timestamps.
- Pag-manage ng attendance at schedules.
- Pag-store ng unique values.
- Pag-manage ng key-value data.
- Pag-check ng data types at invalid values.

---

## Table of Contents

1. [Lesson 59 – JavaScript Dates](#lesson-59--javascript-dates)
2. [Lesson 60 – Date Formatting](#lesson-60--date-formatting)
3. [Lesson 61 – Getters and Setters](#lesson-61--getters-and-setters)
4. [Lesson 62 – JavaScript Sets](#lesson-62--javascript-sets)
5. [Lesson 63 – JavaScript Maps](#lesson-63--javascript-maps)
6. [Lesson 64 – typeof Operator](#lesson-64--typeof-operator)
7. [Lesson 65 – Undefined, Null and NaN](#lesson-65--undefined-null-and-nan)

---

## Lesson 59 – JavaScript Dates

### Purpose

Matutunan kung paano gumawa at mag-access ng dates and time gamit ang built-in `Date` object.

Useful ito kapag kailangan ng application na mag-record kung kailan ginawa ang isang account, transaction, appointment, o activity.

### Sample Code

```javascript
const currentDate = new Date();

console.log(currentDate);
```

Possible output:

```text
2026-12-15T...
```

Ang exact output ay depende sa current date, time, at timezone ng environment.

### Creating Specific Dates

```javascript
const date1 = new Date("2026-12-15");

const date2 = new Date(2026, 11, 15);

console.log(date1);
console.log(date2);
```

Important: Sa numeric constructor, zero-based ang month.

| Month Value | Actual Month |
|---|---|
| 0 | January |
| 1 | February |
| 2 | March |
| 10 | November |
| 11 | December |

Kaya ang `new Date(2026, 11, 15)` ay December 15, 2026.

### Getting Date Values

```javascript
const date = new Date();

console.log(date.getFullYear());
console.log(date.getMonth());
console.log(date.getDate());
console.log(date.getDay());
console.log(date.getHours());
console.log(date.getMinutes());
console.log(date.getSeconds());
```

### Common Date Getters

| Method | Purpose |
|---|---|
| `getFullYear()` | Gets the year |
| `getMonth()` | Gets the month (0–11) |
| `getDate()` | Gets the day of the month (1–31) |
| `getDay()` | Gets the day of the week (0–6) |
| `getHours()` | Gets the hour |
| `getMinutes()` | Gets the minutes |
| `getSeconds()` | Gets the seconds |
| `getTime()` | Gets milliseconds since January 1, 1970 UTC |

### Important Concept

Magkaiba ang `getDate()` at `getDay()`:

- `getDate()` – araw sa loob ng buwan.
- `getDay()` – araw ng linggo, kung saan Sunday = 0 at Saturday = 6.

Example:

```javascript
const date = new Date("2026-12-15T12:00:00");

console.log(date.getDate());
console.log(date.getDay());
```

### Setting Date Values

Pwede ring baguhin ang parts ng isang existing date.

```javascript
const date = new Date();

date.setFullYear(2030);
date.setMonth(5);
date.setDate(20);

console.log(date);
```

Common setters:

- `setFullYear()`
- `setMonth()`
- `setDate()`
- `setHours()`
- `setMinutes()`
- `setSeconds()`

---

## Lesson 60 – Date Formatting

### Purpose

Matutunan kung paano i-format ang date para mas madaling basahin at i-display sa user.

Ang default output ng `Date` object ay hindi palaging ideal para sa user interface. Kaya gumagamit tayo ng formatting methods.

### Sample Code

```javascript
const date = new Date("2026-12-15T10:30:00");

console.log(date.toDateString());
console.log(date.toTimeString());
console.log(date.toISOString());
```

### Common Date Formatting Methods

**1. `toDateString()`**

Nagbibigay ng readable date string.

```javascript
const date = new Date("2026-12-15T10:30:00");

console.log(date.toDateString());
```

Possible output:

```text
Tue Dec 15 2026
```

**2. `toTimeString()`**

Nagbibigay ng time portion ng date.

```javascript
console.log(date.toTimeString());
```

**3. `toISOString()`**

Nagbibigay ng date and time sa ISO 8601 format, gamit ang UTC.

```javascript
console.log(date.toISOString());
```

Example output:

```text
2026-12-15T10:30:00.000Z
```

**4. `toLocaleDateString()`**

Nagbibigay ng localized date format.

```javascript
const date = new Date("2026-12-15T10:30:00");

console.log(date.toLocaleDateString("en-PH"));
```

Possible output:

```text
12/15/2026
```

**5. `toLocaleString()`**

Nagbibigay ng localized date and time.

```javascript
console.log(
    date.toLocaleString("en-PH", {
        dateStyle: "full",
        timeStyle: "short"
    })
);
```

### Custom Date Formatting

Pwede ring gumamit ng `Intl.DateTimeFormat`.

```javascript
const date = new Date("2026-12-15T10:30:00");

const formatter = new Intl.DateTimeFormat("en-PH", {
    year: "numeric",
    month: "long",
    day: "numeric"
});

console.log(formatter.format(date));
```

Possible output:

```text
December 15, 2026
```

### Important Concept: Timezones

Hindi pare-pareho ang displayed date at time sa lahat ng locations.

- Local date methods use the environment's local timezone.
- UTC methods use Coordinated Universal Time.
- `toISOString()` always produces a UTC timestamp.

Kapag gumagawa ng scheduling system, importanteng malinaw kung anong timezone ang ginagamit para maiwasan ang incorrect schedules.

---

## Lesson 61 – Getters and Setters

### Purpose

Matutunan kung paano gumamit ng getters and setters sa JavaScript objects.

- **Getter:** ginagamit para kunin o i-compute ang value ng property.
- **Setter:** ginagamit para mag-set o mag-update ng property value.

Useful ito kapag gusto mong magkaroon ng controlled access sa object properties.

### Sample Code

```javascript
const person = {
    firstName: "Karl",
    lastName: "Santos",

    get fullName() {
        return this.firstName + " " + this.lastName;
    },

    set fullName(value) {
        const names = value.split(" ");

        this.firstName = names[0];
        this.lastName = names[1];
    }
};

console.log(person.fullName);

person.fullName = "John Cruz";

console.log(person.firstName);
console.log(person.lastName);
```

**Output:**

```text
Karl Santos
John
Cruz
```

### How It Works

**Getter:**

```javascript
get fullName() {
    return this.firstName + " " + this.lastName;
}
```

Kapag ginawa ito:

```javascript
console.log(person.fullName);
```

Automatic na tatawagin ang getter. Hindi kailangan ng parentheses.

**Setter:**

```javascript
set fullName(value) {
    // Update properties
}
```

Kapag ginawa ito:

```javascript
person.fullName = "John Cruz";
```

Automatic na tatawagin ang setter at ipapasa rito ang bagong value.

### Validation Inside Setters

Pwede ring maglagay ng validation sa setter.

```javascript
const user = {
    _age: 0,

    set age(value) {
        if (value < 0) {
            console.log("Age cannot be negative");
            return;
        }

        this._age = value;
    },

    get age() {
        return this._age;
    }
};

user.age = 21;

console.log(user.age);
```

Output: `21`

Note: Ang `_age` ay naming convention na nagsasabing internal property ito. Hindi ito automatic na private property. Para sa tunay na private fields sa JavaScript classes, may `#` syntax.

---

## Lesson 62 – JavaScript Sets

### Purpose

Matutunan kung paano gumamit ng `Set` para mag-store ng unique values.

Ang Set ay collection na hindi nag-a-allow ng duplicate values.

Useful ito kapag kailangan mong alisin ang duplicates o mag-store ng unique items.

### Sample Code

```javascript
const numbers = new Set([10, 20, 20, 30, 30, 40]);

console.log(numbers);
```

Conceptual contents:

```text
Set(4) { 10, 20, 30, 40 }
```

Mapapansin na tinanggal ang duplicate values.

### Adding Values

```javascript
const fruits = new Set();

fruits.add("Apple");
fruits.add("Banana");
fruits.add("Orange");

console.log(fruits);
```

### Checking Values

```javascript
console.log(fruits.has("Apple"));
console.log(fruits.has("Mango"));
```

Output:

```text
true
false
```

### Removing Values

```javascript
fruits.delete("Banana");

console.log(fruits);
```

### Getting Set Size

```javascript
console.log(fruits.size);
```

Ang `size` ay bilang ng unique values sa Set.

### Removing Duplicates from an Array

Isa ito sa common uses ng Set.

```javascript
const numbers = [10, 20, 20, 30, 30, 40];

const uniqueNumbers = [...new Set(numbers)];

console.log(uniqueNumbers);
```

Output:

```text
[10, 20, 30, 40]
```

### Iterating Through a Set

```javascript
const fruits = new Set(["Apple", "Banana", "Orange"]);

for (const fruit of fruits) {
    console.log(fruit);
}
```

### Common Set Methods

| Method / Property | Purpose |
|---|---|
| `add()` | Adds a value |
| `has()` | Checks if a value exists |
| `delete()` | Removes a value |
| `clear()` | Removes all values |
| `size` | Returns number of unique values |

Important: Ang Set ay nag-i-store ng unique values. Pero kung objects ang laman, identity/reference ang ginagamit sa pag-check ng duplicates. Dalawang magkaibang object na pareho ang properties ay maaari pa ring parehong ma-store.

---

## Lesson 63 – JavaScript Maps

### Purpose

Matutunan kung paano gumamit ng `Map` para mag-store ng key-value pairs.

Similar ang Map sa ordinary object, pero mas flexible ito dahil puwedeng gumamit ng iba't ibang data types bilang keys.

### Sample Code

```javascript
const user = new Map();

user.set("name", "Karl");
user.set("age", 21);
user.set("course", "BSIT");

console.log(user);
```

### Adding Values

```javascript
user.set("city", "Gapan");
```

Ginagamit ang `set()` para magdagdag o mag-update ng key-value pair.

### Getting Values

```javascript
console.log(user.get("name"));
console.log(user.get("age"));
```

Output:

```text
Karl
21
```

### Checking Keys

```javascript
console.log(user.has("name"));
console.log(user.has("email"));
```

Output:

```text
true
false
```

### Deleting Values

```javascript
user.delete("age");
```

### Getting Map Size

```javascript
console.log(user.size);
```

### Using Different Data Types as Keys

```javascript
const data = new Map();

const objectKey = { id: 1 };

data.set("name", "Karl");
data.set(100, "Score");
data.set(objectKey, "Object value");

console.log(data.get("name"));
console.log(data.get(100));
console.log(data.get(objectKey));
```

### Iterating Through a Map

```javascript
const user = new Map([
    ["name", "Karl"],
    ["age", 21],
    ["course", "BSIT"]
]);

for (const [key, value] of user) {
    console.log(`${key}: ${value}`);
}
```

Output:

```text
name: Karl
age: 21
course: BSIT
```

### Common Map Methods

| Method / Property | Purpose |
|---|---|
| `set()` | Adds or updates a key-value pair |
| `get()` | Gets a value using its key |
| `has()` | Checks if a key exists |
| `delete()` | Removes a key-value pair |
| `clear()` | Removes all entries |
| `size` | Returns number of entries |

### Object vs Map vs Set

| Feature | Object | Map | Set |
|---|---|---|---|
| Stores | Key-value pairs | Key-value pairs | Unique values |
| Keys | Strings and Symbols | Any value | Not applicable |
| Duplicate values | Allowed | Allowed | Not allowed |
| Size property | No built-in `size` | Yes | Yes |
| Common use | Structured records | Flexible key-value data | Unique collections |

---

## Lesson 64 – typeof Operator

### Purpose

Matutunan kung paano malaman ang data type ng isang value gamit ang `typeof`.

Useful ito kapag kailangan mong mag-check ng data bago gamitin sa calculations o application logic.

### Sample Code

```javascript
let name = "Karl";
let age = 21;
let isStudent = true;

console.log(typeof name);
console.log(typeof age);
console.log(typeof isStudent);
```

**Output:**

```text
string
number
boolean
```

### Common typeof Results

| Value | typeof Result |
|---|---|
| `"Hello"` | `"string"` |
| `100` | `"number"` |
| `true` | `"boolean"` |
| `undefined` | `"undefined"` |
| `10n` | `"bigint"` |
| `Symbol()` | `"symbol"` |
| `{}` | `"object"` |
| `[]` | `"object"` |
| `function() {}` | `"function"` |

### Important Concept: typeof null

```javascript
console.log(typeof null);
```

Output:

```text
object
```

Ito ay isang historical behavior sa JavaScript. Hindi ibig sabihin na ang `null` ay tunay na object.

### Checking Arrays

Dahil ang `typeof` ng array ay `"object"`, gumamit ng `Array.isArray()` para malaman kung array talaga.

```javascript
const fruits = ["Apple", "Banana"];

console.log(typeof fruits);
console.log(Array.isArray(fruits));
```

Output:

```text
object
true
```

### Checking null

```javascript
const value = null;

console.log(value === null);
```

Output: `true`

---

## Lesson 65 – Undefined, Null and NaN

### Purpose

Matutunan ang pagkakaiba ng `undefined`, `null`, at `NaN`.

Mahalaga ang mga ito dahil hindi lahat ng values sa JavaScript ay ordinary strings, numbers, o booleans.

### Part 1 – Undefined

Ang `undefined` ay nangangahulugang wala pang assigned value ang isang variable o hindi available ang isang property.

```javascript
let username;

console.log(username);
console.log(typeof username);
```

Output:

```text
undefined
undefined
```

Example with Object:

```javascript
const user = {
    name: "Karl"
};

console.log(user.age);
```

Output: `undefined`

Walang `age` property sa object kaya `undefined` ang result.

### Part 2 – Null

Ang `null` ay intentional na empty value.

Ibig sabihin, sinasabi ng developer na wala pang value o walang value ang variable.

```javascript
let selectedUser = null;

console.log(selectedUser);
console.log(typeof selectedUser);
```

Output:

```text
null
object
```

Example:

```javascript
let selectedUser = {
    name: "Karl"
};

selectedUser = null;
```

Dito, intentionally na nilagyan ng developer ng `null` ang variable.

### Part 3 – NaN

Ang `NaN` ay nangangahulugang **Not-a-Number**.

Nangyayari ito kapag ang isang mathematical operation o numeric conversion ay hindi makagawa ng valid number.

```javascript
let result = "Hello" / 2;

console.log(result);
console.log(typeof result);
```

Output:

```text
NaN
number
```

Important: Kahit `NaN` ang value, ang result ng `typeof NaN` ay `"number"`.

### Checking NaN

```javascript
let result = Number("Hello");

console.log(Number.isNaN(result));
```

Output: `true`

### NaN Comparison

```javascript
console.log(NaN === NaN);
```

Output: `false`

Hindi equal ang `NaN` sa sarili nito. Gumamit ng `Number.isNaN()` para ma-check ito nang tama.

### Comparison: Undefined vs Null vs NaN

| Value | Meaning | Example |
|---|---|---|
| `undefined` | Walang assigned value | `let name;` |
| `null` | Intentionally empty | `let user = null;` |
| `NaN` | Invalid numeric result | `Number("Hello")` |

### Important Concept: Strict Equality

```javascript
console.log(null == undefined);
console.log(null === undefined);
```

Output:

```text
true
false
```

- `==` allows type coercion.
- `===` checks both value and type without automatic type coercion.

Sa karamihan ng comparisons, mas recommended gamitin ang `===` para predictable ang behavior.

---

## Phase 09 Summary

| Lesson | Topic | Main Concept |
|---|---|---|
| 59 | JavaScript Dates | Creating and accessing dates |
| 60 | Date Formatting | Displaying readable dates |
| 61 | Getters and Setters | Controlled property access |
| 62 | JavaScript Sets | Storing unique values |
| 63 | JavaScript Maps | Flexible key-value storage |
| 64 | typeof Operator | Checking data types |
| 65 | Undefined, Null and NaN | Understanding special values |

## Key Takeaways

After completing this phase, dapat naiintindihan mo na:

1. Ang `Date` object ay ginagamit para mag-manage ng date and time.
2. Ang date formatting methods ay tumutulong para gawing readable ang dates.
3. Ang getters and setters ay nagbibigay ng controlled access sa properties.
4. Ang `Set` ay ginagamit para mag-store ng unique values.
5. Ang `Map` ay flexible na key-value data structure.
6. Ang `typeof` ay ginagamit para malaman ang data type ng isang value.
7. Magkaiba ang meaning ng `undefined`, `null`, at `NaN`.

---

