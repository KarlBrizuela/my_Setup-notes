# Phase 06 – JavaScript Arrays

Ang Array ay isang data structure na ginagamit para mag-store ng multiple values sa iisang variable.

Instead na gumawa ng separate variable para sa bawat value, puwede mong pagsamahin ang mga ito sa isang array.

Common uses ng arrays:
- Storing lists of users.
- Managing product records.
- Storing student grades.
- Displaying items in a shopping cart.
- Processing data from APIs.
- Filtering, sorting, at calculating data.

## Table of Contents

1. [Lesson 35 – Introduction to Arrays](#lesson-35--introduction-to-arrays)
2. [Lesson 36 – Accessing Array Elements](#lesson-36--accessing-array-elements)
3. [Lesson 37 – Adding and Removing Elements](#lesson-37--adding-and-removing-elements)
4. [Lesson 38 – Array Methods](#lesson-38--array-methods)
5. [Lesson 39 – forEach()](#lesson-39--foreach)
6. [Lesson 40 – map()](#lesson-40--map)
7. [Lesson 41 – filter()](#lesson-41--filter)
8. [Lesson 42 – find(), some(), every()](#lesson-42--find-some-every)
9. [Lesson 43 – reduce(), sort(), slice(), splice()](#lesson-43--reduce-sort-slice-splice)

---

## Lesson 35 – Introduction to Arrays

### Purpose

Ang Array ay ginagamit para mag-store ng multiple values sa isang variable.

Useful ito kapag marami kang related data na kailangang i-manage.

### Sample Code

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits);
```

Output:

```text
["Apple", "Banana", "Mango"]
```

### How It Works

1. Gumawa tayo ng variable na `fruits`.
2. Gumamit tayo ng square brackets `[]` para gumawa ng array.
3. Inilagay natin ang tatlong string values sa loob nito.
4. Ang bawat value ay tinatawag na element.
5. Puwede nating i-access o i-process ang mga elements gamit ang array methods.

### Important Parts

| Part | Purpose |
|---|---|
| `[]` | Creates an array |
| `"Apple"` | Array element |
| `,` | Separator ng elements |
| `fruits` | Variable na naglalaman ng array |

### Different Data Types in an Array

Puwedeng mag-store ang JavaScript array ng iba't ibang data types.

```javascript
let user = [
    "Karl",
    21,
    true,
    null
];

console.log(user);
```

Puwede ring mag-store ng objects sa loob ng arrays.

```javascript
let students = [
    { name: "Karl", grade: 90 },
    { name: "John", grade: 85 },
    { name: "Anna", grade: 95 }
];

console.log(students);
```

### Getting the Array Length

Gamit ang `.length`, malalaman mo kung ilang elements ang nasa array.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.length); // 3
```

**Important:** Ang `length` ay bilang ng elements, hindi index ng last element.

---

## Lesson 36 – Accessing Array Elements

### Purpose

Ang Accessing Array Elements ay tumutukoy sa pagkuha ng specific value mula sa isang array.

Gumagamit ang JavaScript ng zero-based indexing. Ibig sabihin, nagsisimula ang index sa `0`, hindi sa `1`.

### Sample Code

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Banana
console.log(fruits[2]); // Mango
```

### How It Works

| Index | Value |
|---:|---|
| 0 | Apple |
| 1 | Banana |
| 2 | Mango |

Kapag ginamit mo ang `fruits[0]`, kukunin ng JavaScript ang element na nasa index 0.

### Updating Array Elements

Puwede mong palitan ang existing element gamit ang index nito.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits[1] = "Orange";

console.log(fruits);
```

Output:

```text
["Apple", "Orange", "Mango"]
```

Ang value sa index 1 ay napalitan mula `"Banana"` into `"Orange"`.

### Accessing the Last Element

Puwede mong gamitin ang `.length - 1` para makuha ang last element.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

let lastFruit = fruits[fruits.length - 1];

console.log(lastFruit); // Mango
```

### Using at()

Ang `.at()` ay another way para mag-access ng array elements. Puwede itong gumamit ng negative index para magsimula sa dulo.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.at(0));  // Apple
console.log(fruits.at(-1)); // Mango
```

---

## Lesson 37 – Adding and Removing Elements

### Purpose

Ginagamit ang array methods para magdagdag o magtanggal ng elements sa isang existing array.

Important ito kapag dynamic ang data, halimbawa kapag may bagong product na idinadagdag sa shopping cart o may tinatanggal na item.

### Common Methods

| Method | Purpose | Where It Modifies |
|---|---|---|
| `push()` | Adds element at the end | Original array |
| `pop()` | Removes last element | Original array |
| `unshift()` | Adds element at the beginning | Original array |
| `shift()` | Removes first element | Original array |

### push()

Nagdadagdag ng element sa dulo ng array.

```javascript
let fruits = ["Apple", "Banana"];

fruits.push("Mango");

console.log(fruits);
// ["Apple", "Banana", "Mango"]
```

### pop()

Tinatanggal ang last element ng array.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits.pop();

console.log(fruits);
// ["Apple", "Banana"]
```

### unshift()

Nagdadagdag ng element sa beginning ng array.

```javascript
let fruits = ["Banana", "Mango"];

fruits.unshift("Apple");

console.log(fruits);
// ["Apple", "Banana", "Mango"]
```

### shift()

Tinatanggal ang first element ng array.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits.shift();

console.log(fruits);
// ["Banana", "Mango"]
```

### Important: These Methods Modify the Original Array

Ang `push()`, `pop()`, `shift()`, at `unshift()` ay directly nagbabago sa original array.

```javascript
let numbers = [10, 20, 30];

numbers.push(40);

console.log(numbers); // [10, 20, 30, 40]
```

Hindi lang bagong result ang ginagawa nito. Binabago mismo nito ang existing array.

---

## Lesson 38 – Array Methods

### Purpose

Ang Array Methods ay built-in functions ng JavaScript na ginagamit para mag-manage, mag-search, mag-check, at mag-manipulate ng array data.

Instead na gumawa ng sariling logic para sa bawat operation, puwede mong gamitin ang existing array methods.

### Common Array Methods

| Method | Purpose |
|---|---|
| `includes()` | Checks kung may specific value |
| `indexOf()` | Returns index ng specific value |
| `lastIndexOf()` | Returns last matching index |
| `join()` | Combines array elements into a string |
| `concat()` | Combines arrays |
| `reverse()` | Reverses the original array |
| `flat()` | Flattens nested arrays |
| `slice()` | Extracts a portion of an array |
| `splice()` | Adds, removes, or replaces elements |

### includes()

Checks kung may specific element sa array.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.includes("Banana")); // true
console.log(fruits.includes("Orange")); // false
```

### indexOf()

Hinahanap ang index ng isang element.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

console.log(fruits.indexOf("Banana")); // 1
console.log(fruits.indexOf("Orange")); // -1
```

Kapag walang matching element, magre-return ito ng `-1`.

### join()

Pinagsasama ang array elements into one string.

```javascript
let fruits = ["Apple", "Banana", "Mango"];

let result = fruits.join(", ");

console.log(result);
// Apple, Banana, Mango
```

### concat()

Pinagsasama ang dalawang arrays at nagre-return ng bagong array.

```javascript
let first = [1, 2, 3];
let second = [4, 5, 6];

let result = first.concat(second);

console.log(result);
// [1, 2, 3, 4, 5, 6]
```

### reverse()

Binabaliktad ang order ng elements ng original array.

```javascript
let numbers = [1, 2, 3, 4, 5];

numbers.reverse();

console.log(numbers);
// [5, 4, 3, 2, 1]
```

### flat()

Ginagamit para i-flatten ang nested arrays.

```javascript
let numbers = [1, 2, [3, 4], [5, 6]];

let result = numbers.flat();

console.log(result);
// [1, 2, 3, 4, 5, 6]
```

**Important:** Ang `reverse()` ay nagbabago sa original array, habang ang `concat()`, `join()`, at `flat()` ay nagre-return ng bagong result.

---

## Lesson 39 – forEach()

### Purpose

Ang `forEach()` ay ginagamit para i-execute ang isang callback function para sa bawat element ng array.

Useful ito kapag gusto mong:
- I-display ang bawat item.
- I-process ang bawat record.
- Mag-execute ng action para sa bawat element.
- Mag-display ng data sa console o UI.

### Sample Code

```javascript
let numbers = [10, 20, 30];

numbers.forEach(function(number) {
    console.log(number);
});
```

Output:

```text
10
20
30
```

### How It Works

1. Gumawa tayo ng array na `numbers`.
2. Tinawag natin ang `.forEach()` method.
3. Nagpasa tayo ng callback function.
4. Ang parameter na `number` ay tumatanggap ng current element.
5. Sa bawat iteration, ipinapakita ng `console.log()` ang current value.

### Using Arrow Function

```javascript
let numbers = [10, 20, 30];

numbers.forEach((number) => {
    console.log(number);
});
```

Same result lang ito, pero arrow function ang ginamit.

### Accessing Index

Puwede ring makuha ang index ng current element gamit ang second parameter ng callback.

```javascript
let numbers = [10, 20, 30];

numbers.forEach((number, index) => {
    console.log(index + ": " + number);
});
```

Output:

```text
0: 10
1: 20
2: 30
```

### Important Parts

| Parameter | Purpose |
|---|---|
| `number` | Current array element |
| `index` | Current element index |
| `array` | Original array being processed |

### Important: forEach() vs for Loop

```javascript
let numbers = [10, 20, 30];

numbers.forEach(number => {
    console.log(number);
});
```

Equivalent loop:

```javascript
let numbers = [10, 20, 30];

for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

Pareho silang puwedeng gamitin para i-iterate ang array.

**Note:** Ang `forEach()` ay hindi nagre-return ng bagong array. Hindi rin ito directly puwedeng ihinto gamit ang `break` o `continue`. Kung kailangan mo ng ganitong control, puwede kang gumamit ng regular `for` loop o ibang approach.

---

## Lesson 40 – map()

### Purpose

Ang `map()` ay ginagamit para gumawa ng bagong array gamit ang transformed values mula sa original array.

Useful ito kapag gusto mong baguhin ang bawat element nang hindi directly binabago ang original array.

### Sample Code

```javascript
let numbers = [1, 2, 3, 4, 5];

let doubled = numbers.map((number) => {
    return number * 2;
});

console.log(doubled);
```

Output:

```text
[2, 4, 6, 8, 10]
```

### How It Works

1. May original array tayo na `numbers`.
2. Tinawag natin ang `.map()` method.
3. Pinoproseso nito ang bawat element.
4. Minumultiply natin ang current number by 2.
5. Kinokolekta ng `map()` ang returned values sa isang bagong array.
6. Ini-store ang bagong array sa `doubled`.

### Shorter Syntax

```javascript
let numbers = [1, 2, 3, 4, 5];

let doubled = numbers.map(number => number * 2);

console.log(doubled);
```

Automatic ang return kapag single expression lang ang arrow function body.

### Practical Example: Product Prices

```javascript
let prices = [100, 200, 300];

let discountedPrices = prices.map(price => {
    return price - 20;
});

console.log(discountedPrices);
// [80, 180, 280]
```

Ginagamit natin ang `map()` para gumawa ng bagong array na may updated prices.

### Working with Objects

```javascript
let students = [
    { name: "Karl", grade: 90 },
    { name: "John", grade: 85 },
    { name: "Anna", grade: 95 }
];

let names = students.map(student => student.name);

console.log(names);
// ["Karl", "John", "Anna"]
```

Dito, bawat student object ay kino-convert into its name property.

**Important:** Ang `map()` ay dapat gamitin kapag may gusto kang i-transform at gumawa ng bagong array. Kung action lang ang gagawin mo sa bawat element, mas appropriate ang `forEach()`.

---

## Lesson 41 – filter()

### Purpose

Ang `filter()` ay ginagamit para gumawa ng bagong array na naglalaman lamang ng elements na pumasa sa isang condition.

Useful ito kapag gusto mong maghanap ng specific records o mag-display ng selected data.

### Sample Code

```javascript
let numbers = [10, 15, 20, 25, 30];

let result = numbers.filter(number => {
    return number > 20;
});

console.log(result);
// [25, 30]
```

### How It Works

1. May original array tayo na `numbers`.
2. Tinawag natin ang `.filter()` method.
3. Chine-check nito ang bawat element gamit ang callback.
4. Kapag true ang condition, isasama ang element sa bagong array.
5. Kapag false, hindi ito isasama.

### Shorter Syntax

```javascript
let numbers = [10, 15, 20, 25, 30];

let result = numbers.filter(number => number > 20);

console.log(result);
// [25, 30]
```

### Practical Example: Filtering Students

```javascript
let students = [
    { name: "Karl", grade: 90 },
    { name: "John", grade: 70 },
    { name: "Anna", grade: 95 },
    { name: "Mark", grade: 65 }
];

let passedStudents = students.filter(student => {
    return student.grade >= 75;
});

console.log(passedStudents);
```

### How It Works

Ang `filter()` ay magre-return lamang ng student objects na may grade na 75 or higher.

Result:

```javascript
[
    { name: "Karl", grade: 90 },
    { name: "Anna", grade: 95 }
]
```

### Combining Conditions

```javascript
let numbers = [10, 15, 20, 25, 30, 35];

let result = numbers.filter(number => {
    return number % 5 === 0 && number > 15;
});

console.log(result);
// [20, 25, 30, 35]
```

Dito, dalawang conditions ang kailangang matugunan:
- Divisible by 5.
- Greater than 15.

**Important:** Ang `filter()` ay nagre-return ng bagong array at hindi directly nagbabago sa original array.

---

## Lesson 42 – find(), some(), every()

### Purpose

Ang `find()`, `some()`, at `every()` ay ginagamit para maghanap o mag-check ng conditions sa array.

Magkakaiba ang kanilang returned values at purpose.

### 1. find()

Ginagamit ang `find()` para kunin ang first element na pumasa sa condition.

```javascript
let numbers = [10, 20, 30, 40, 50];

let result = numbers.find(number => number > 25);

console.log(result); // 30
```

### How It Works

1. Chine-check ang 10. False.
2. Chine-check ang 20. False.
3. Chine-check ang 30. True.
4. Ire-return agad ang 30.
5. Hindi na nito kailangang i-check ang remaining elements.

Kapag walang matching element, `undefined` ang returned value.

### Practical Example

```javascript
let users = [
    { id: 1, name: "Karl" },
    { id: 2, name: "John" },
    { id: 3, name: "Anna" }
];

let user = users.find(user => user.id === 2);

console.log(user);
// { id: 2, name: "John" }
```

Useful ito kapag gusto mong kunin ang isang specific record base sa ID.

### 2. some()

Ginagamit ang `some()` para malaman kung may at least one element na pumasa sa condition.

Nagbabalik ito ng Boolean value.

```javascript
let numbers = [10, 20, 30, 40];

let result = numbers.some(number => number > 35);

console.log(result); // true
```

### How It Works

May 40 sa array na greater than 35, kaya true ang result.

Kapag walang kahit isang element na pumasa sa condition, false ang returned value.

### Practical Example

```javascript
let students = [
    { name: "Karl", grade: 90 },
    { name: "John", grade: 70 },
    { name: "Anna", grade: 85 }
];

let hasFailed = students.some(student => student.grade < 75);

console.log(hasFailed); // true
```

Ginagamit ito para malaman kung may kahit isang student na may grade below 75.

### 3. every()

Ginagamit ang `every()` para malaman kung lahat ng elements ay pumasa sa condition.

Nagbabalik din ito ng Boolean value.

```javascript
let numbers = [10, 20, 30, 40];

let result = numbers.every(number => number > 5);

console.log(result); // true
```

### How It Works

Lahat ng numbers ay greater than 5, kaya true ang result.

Kapag may kahit isang element na hindi pumasa, false ang returned value.

### Practical Example

```javascript
let students = [
    { name: "Karl", grade: 90 },
    { name: "John", grade: 80 },
    { name: "Anna", grade: 85 }
];

let allPassed = students.every(student => student.grade >= 75);

console.log(allPassed); // true
```

Lahat ng students ay may grade na 75 or higher, kaya true ang result.

### Comparison

| Method | Returns | Purpose |
|---|---|---|
| `find()` | Element or `undefined` | Find the first matching element |
| `some()` | Boolean | Check if at least one element passes |
| `every()` | Boolean | Check if all elements pass |

---

## Lesson 43 – reduce(), sort(), slice(), splice()

### Purpose

Ang methods na ito ay ginagamit para sa more advanced array operations tulad ng pag-compute ng totals, pag-sort ng data, at pagkuha o pagbabago ng selected elements.

### 1. reduce()

Ginagamit ang `reduce()` para pagsamahin ang array elements into a single accumulated result.

Common uses:
- Computing totals.
- Calculating averages.
- Counting records.
- Grouping data.
- Summarizing values.

#### Sample Code

```javascript
let numbers = [10, 20, 30, 40];

let total = numbers.reduce((sum, number) => {
    return sum + number;
}, 0);

console.log(total); // 100
```

#### How It Works

May dalawang important parameters ang callback:

- `sum` – accumulator o temporary storage ng accumulated result.
- `number` – current element na pinoproseso.

Ang `0` sa dulo ang initial value ng accumulator.

| Iteration | sum | number | New sum |
|---|---:|---:|---:|
| 1 | 0 | 10 | 10 |
| 2 | 10 | 20 | 30 |
| 3 | 30 | 30 | 60 |
| 4 | 60 | 40 | 100 |

Sa huli, `100` ang final returned value.

#### Practical Example: Shopping Cart Total

```javascript
let cart = [
    { product: "Mouse", price: 500 },
    { product: "Keyboard", price: 1000 },
    { product: "Monitor", price: 5000 }
];

let total = cart.reduce((sum, item) => {
    return sum + item.price;
}, 0);

console.log(total); // 6500
```

Kinukuha nito ang total price ng lahat ng products sa shopping cart.

### 2. sort()

Ginagamit ang `sort()` para ayusin ang elements ng array.

By default, kino-convert nito ang elements into strings at inaayos ang mga ito according to their string representations.

#### Default Sorting

```javascript
let fruits = ["Mango", "Apple", "Banana"];

fruits.sort();

console.log(fruits);
// ["Apple", "Banana", "Mango"]
```

#### Sorting Numbers

Importanteng gumamit ng compare function kapag numbers ang ise-sort.

```javascript
let numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);
// [10, 20, 30, 40]
```

#### Descending Order

```javascript
let numbers = [40, 10, 30, 20];

numbers.sort((a, b) => b - a);

console.log(numbers);
// [40, 30, 20, 10]
```

#### How It Works

Ang compare function ay nagbibigay ng instruction kung paano paghahambingin ang dalawang values.

| Result | Meaning |
|---|---|
| Negative number | `a` comes before `b` |
| Positive number | `b` comes before `a` |
| Zero | Same sorting position |

**Important:** Ang `sort()` ay nagbabago sa original array.

### 3. slice()

Ginagamit ang `slice()` para kumuha ng selected portion ng array nang hindi binabago ang original array.

#### Syntax

```javascript
array.slice(start, end);
```

- `start` – starting index na kasama sa result.
- `end` – ending index na hindi kasama sa result.

#### Sample Code

```javascript
let fruits = ["Apple", "Banana", "Mango", "Orange"];

let result = fruits.slice(1, 3);

console.log(result);
// ["Banana", "Mango"]
```

#### How It Works

- Index 1 = Banana, kasama.
- Index 2 = Mango, kasama.
- Index 3 = Orange, hindi kasama.

Ang original array ay mananatiling unchanged.

#### Omitting the End Index

```javascript
let fruits = ["Apple", "Banana", "Mango", "Orange"];

let result = fruits.slice(2);

console.log(result);
// ["Mango", "Orange"]
```

Kapag walang end index, kukunin nito ang elements mula sa starting index hanggang sa dulo.

### 4. splice()

Ginagamit ang `splice()` para mag-add, remove, o replace ng elements sa original array.

#### Syntax

```javascript
array.splice(start, deleteCount, item1, item2);
```

- `start` – index kung saan magsisimula.
- `deleteCount` – ilang elements ang tatanggalin.
- `item1`, `item2` – optional values na idadagdag.

#### Removing Elements

```javascript
let fruits = ["Apple", "Banana", "Mango", "Orange"];

fruits.splice(1, 2);

console.log(fruits);
// ["Apple", "Orange"]
```

### How It Works

1. Nagsimula ang operation sa index 1.
2. Tinanggal ang 2 elements.
3. Natanggal ang `"Banana"` at `"Mango"`.
4. Nananatili ang `"Apple"` at `"Orange"`.

#### Adding Elements

```javascript
let fruits = ["Apple", "Mango"];

fruits.splice(1, 0, "Banana");

console.log(fruits);
// ["Apple", "Banana", "Mango"]
```

Dahil zero ang `deleteCount`, walang tatanggalin. Magdadagdag lang ito ng `"Banana"` sa index 1.

#### Replacing Elements

```javascript
let fruits = ["Apple", "Banana", "Mango"];

fruits.splice(1, 1, "Orange");

console.log(fruits);
// ["Apple", "Orange", "Mango"]
```

Tinanggal ang isang element sa index 1 at pinalitan ito ng `"Orange"`.

### Difference Between slice() and splice()

| Feature | slice() | splice() |
|---|---|---|
| Purpose | Extract elements | Add, remove, or replace |
| Original array | Unchanged | Modified |
| Returns | New array | Array of removed elements |
| End parameter | Exclusive end index | Number of elements to delete |

**Important:** Tandaan ang difference ng `slice()` at `splice()`. Magkahawig ang pangalan pero magkaiba ang purpose at behavior nila.

---

## Phase 06 Summary

Sa phase na ito, natutunan natin kung paano mag-store, mag-access, mag-manage, at mag-process ng multiple values gamit ang JavaScript arrays.

| Lesson | Topic | Main Purpose |
|---|---|---|
| 35 | Introduction to Arrays | Store multiple values |
| 36 | Accessing Array Elements | Access and update elements |
| 37 | Adding and Removing Elements | Add or remove array elements |
| 38 | Array Methods | Use built-in array operations |
| 39 | `forEach()` | Execute an action for each element |
| 40 | `map()` | Transform elements into a new array |
| 41 | `filter()` | Select elements based on a condition |
| 42 | `find()`, `some()`, `every()` | Search and check array elements |
| 43 | `reduce()`, `sort()`, `slice()`, `splice()` | Calculate, sort, extract, and modify array data |

### Key Takeaways

- Arrays allow you to store multiple values in one variable.
- Array indexes start at `0`.
- `push()`, `pop()`, `shift()`, and `unshift()` modify arrays.
- `forEach()` executes an action for every element.
- `map()` creates a new array with transformed values.
- `filter()` creates a new array containing matching elements.
- `find()` returns the first matching element.
- `some()` checks if at least one element passes a condition.
- `every()` checks if all elements pass a condition.
- `reduce()` combines elements into one accumulated result.
- `sort()` arranges elements.
- `slice()` extracts elements without changing the original array.
- `splice()` adds, removes, or replaces elements in the original array.

**End of Phase 06 – JavaScript Arrays**