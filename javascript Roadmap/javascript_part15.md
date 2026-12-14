# Phase 15 – Advanced JavaScript & Projects

Ang Phase 15 ang final phase ng JavaScript roadmap. Dito mas lalalim ang understanding natin sa JavaScript, lalo na sa Object-Oriented Programming (OOP), prototypes, memory management, debugging, clean code, data structures, at algorithms.

Hindi na lang tayo magfo-focus sa syntax. Ang goal ay maintindihan kung paano mag-organize ng code, gumawa ng maintainable applications, at mag-solve ng programming problems.

## Table of Contents

1. [Classes and Constructors](#lesson-107--classes-and-constructors)
2. [Inheritance](#lesson-108--inheritance)
3. [Encapsulation](#lesson-109--encapsulation)
4. [Prototypes](#lesson-110--prototypes)
5. [JavaScript Iterators and Generators](#lesson-111--javascript-iterators-and-generators)
6. [Memory Management](#lesson-112--memory-management)
7. [Debugging and DevTools](#lesson-113--debugging-and-devtools)
8. [Clean Code and Best Practices](#lesson-114--clean-code-and-best-practices)
9. [ES6+ Modern JavaScript Review](#lesson-115--es6-modern-javascript-review)
10. [Introduction to Data Structures](#lesson-116--introduction-to-data-structures)
11. [Algorithms and Problem Solving](#lesson-117--algorithms-and-problem-solving)

---

## Lesson 107 – Classes and Constructors

### Purpose

Ang **Class** ay blueprint o template na ginagamit para gumawa ng multiple objects na may similar properties at methods.

Ang constructor naman ay special method na automatic na tinatawag kapag gumawa tayo ng bagong instance gamit ang `new` keyword.

### Sample Code

```javascript
class Student {
    constructor(name, age, course) {
        this.name = name;
        this.age = age;
        this.course = course;
    }

    introduce() {
        console.log(`Hi! I'm ${this.name}`);
        console.log(`I'm ${this.age} years old.`);
        console.log(`My course is ${this.course}.`);
    }
}

const student1 = new Student("Karl", 21, "BSIT");

student1.introduce();
```

### How It Works

- `class Student` – Gumagawa ng blueprint na pinangalanang Student.
- `constructor()` – Nag-i-initialize ng properties kapag may bagong object.
- `this.name` – Property na pag-aari ng current object.
- `new Student()` – Gumagawa ng bagong instance ng Student class.
- `introduce()` – Method na maaaring gamitin ng instances ng class.

### Important Concept

Puwede kang gumawa ng maraming students gamit ang iisang class.

```javascript
const student1 = new Student("Karl", 21, "BSIT");
const student2 = new Student("John", 22, "BSCS");
```

Magkaiba ang data nila pero pareho silang sumusunod sa Student blueprint.

---

## Lesson 108 – Inheritance

### Purpose

Ang **Inheritance** ay OOP concept kung saan ang isang class ay maaaring magmana ng properties at methods mula sa ibang class.

Nakakatulong ito para maiwasan ang paulit-ulit na code.

### Sample Code

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }

    eat() {
        console.log(`${this.name} is eating.`);
    }
}

class Dog extends Animal {
    bark() {
        console.log(`${this.name} is barking.`);
    }
}

const dog1 = new Dog("Buddy");

dog1.eat();
dog1.bark();
```

### How It Works

- `Animal` – Parent class o base class.
- `Dog` – Child class o derived class.
- `extends` – Ginagamit para mag-inherit ng class.
- `dog1.eat()` – Nagagamit ang method na minana mula sa Animal.
- `dog1.bark()` – Sariling method ng Dog class.

### Using super()

Ginagamit ang `super()` para tawagin ang constructor ng parent class.

```javascript
class Animal {
    constructor(name) {
        this.name = name;
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name);
        this.breed = breed;
    }
}

const dog = new Dog("Buddy", "Golden Retriever");

console.log(dog.name);
console.log(dog.breed);
```

Important: Kapag may sariling constructor ang child class na nag-e-extend ng parent class, kailangan tawagin ang `super()` bago gamitin ang `this`.

---

## Lesson 109 – Encapsulation

### Purpose

Ang **Encapsulation** ay concept kung saan binabalot at kino-control natin ang access sa data at methods ng isang object.

Goal nito na maiwasan ang direct modification ng internal data nang walang proper validation o rules.

### Sample Code

```javascript
class BankAccount {
    #balance = 0;

    deposit(amount) {
        if (amount <= 0) {
            console.log("Invalid amount.");
            return;
        }

        this.#balance += amount;
    }

    getBalance() {
        return this.#balance;
    }
}

const account = new BankAccount();

account.deposit(1000);

console.log(account.getBalance());
```

### How It Works

- `#balance` – Private field na hindi direktang maa-access sa labas ng class.
- `deposit()` – Controlled method para magdagdag ng balance.
- `getBalance()` – Method para makuha ang current balance.
- `account.#balance` – Hindi pinapayagan dahil private ang field.

### Why Encapsulation Matters

Halimbawa, sa banking application, hindi dapat basta-basta mabago ng ibang part ng application ang account balance.

Mas magandang gumamit ng methods na may validation para kontrolado ang pagbabago ng data.

Note: Ang JavaScript private fields ay access control sa language level. Hindi nito awtomatikong pinoprotektahan ang data sa server o database.

---

## Lesson 110 – Prototypes

### Purpose

Ang **Prototype** ay mechanism sa JavaScript na nagbibigay-daan sa objects na mag-inherit ng properties at methods mula sa ibang objects.

Ito ang foundation ng JavaScript inheritance.

### Sample Code

```javascript
function Person(name) {
    this.name = name;
}

Person.prototype.introduce = function() {
    console.log(`My name is ${this.name}`);
};

const person1 = new Person("Karl");

person1.introduce();
```

### How It Works

- `Person` – Constructor function na gumagawa ng objects.
- `Person.prototype` – Object kung saan puwedeng maglagay ng shared methods.
- `new Person()` – Gumagawa ng bagong object na may prototype connection sa `Person.prototype`.
- `person1.introduce()` – Hinahanap ng JavaScript ang method sa object at sa prototype chain kung wala ito sa object mismo.

### Prototype Chain

Kapag hindi makita ng JavaScript ang isang property sa object, susundan nito ang prototype chain hanggang makita ang property o umabot sa `null`.

```javascript
const user = {
    name: "Karl"
};

console.log(user.toString());
```

Walang sariling `toString()` method ang `user`, pero available ito dahil minana ng object ang method mula sa prototype chain.

### Important Concept

Ang JavaScript `class` syntax ay mas convenient na paraan para gumawa ng objects at magtrabaho gamit ang prototype-based inheritance.

---

## Lesson 111 – JavaScript Iterators and Generators

### Purpose

Ang **Iterator** ay object na nagbibigay ng sunod-sunod na values habang ini-iterate ang isang collection.

Ang **Generator** naman ay special function na puwedeng mag-pause at mag-resume ng execution gamit ang `yield`.

### Iterator Sample Code

```javascript
const numbers = [10, 20, 30];

const iterator = numbers[Symbol.iterator]();

console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
console.log(iterator.next());
```

### How It Works

Ang `next()` ay nagre-return ng object na may dalawang properties:

- `value` – Current value.
- `done` – `true` kapag tapos na ang iteration.

Halimbawa, kapag wala nang values, magiging `done: true` ang result.

### Generator Sample Code

```javascript
function* generateNumbers() {
    yield 10;
    yield 20;
    yield 30;
}

const numbers = generateNumbers();

console.log(numbers.next());
console.log(numbers.next());
console.log(numbers.next());
console.log(numbers.next());
```

### How It Works

- `function*` – Gumagawa ng generator function.
- `yield` – Naglalabas ng value at pansamantalang nagpa-pause ng execution.
- `next()` – Nagpapatuloy sa execution hanggang sa susunod na `yield` o matapos ang function.

### When to Use

Useful ang generators kapag gusto mong mag-produce ng values one at a time sa halip na gumawa agad ng buong collection.

---

## Lesson 112 – Memory Management

### Purpose

Ang **Memory Management** ay proseso ng pag-allocate, paggamit, at paglilinis ng memory na ginagamit ng JavaScript application.

Mahalaga ito para maiwasan ang unnecessary memory usage at memory leaks.

### Sample Code

```javascript
let user = {
    name: "Karl",
    age: 21
};

user = null;
```

### How It Works

Sa unang part, ang variable na `user` ay may reference sa object.

```javascript
let user = {
    name: "Karl"
};
```

Kapag ginawa nating:

```javascript
user = null;
```

Wala nang reference ang variable na `user` sa dating object. Kung wala nang ibang reachable references sa object, maaari na itong ma-reclaim ng JavaScript garbage collector.

### Garbage Collection

Ang **Garbage Collector** ay automatic mechanism ng JavaScript engine na naghahanap ng memory na hindi na reachable at maaari nang linisin.

Hindi natin kailangang manually i-free ang memory gaya ng ginagawa sa ilang programming languages.

### Common Causes of Memory Leaks

1. Unnecessary global variables.
2. Event listeners na hindi tinatanggal kapag hindi na kailangan.
3. Timers na patuloy na tumatakbo.
4. References sa objects na hindi na ginagamit.
5. Closures na nagpapanatili ng references sa malaking data.

### Example: Removing Event Listener

```javascript
function handleClick() {
    console.log("Button clicked!");
}

button.addEventListener("click", handleClick);

// Kapag hindi na kailangan:
button.removeEventListener("click", handleClick);
```

Important: Hindi ibig sabihin na automatic memory leak ang bawat event listener o closure. Nagiging problema lang kapag napapanatili nito ang references sa resources na hindi na kailangan.

---

## Lesson 113 – Debugging and DevTools

### Purpose

Ang **Debugging** ay proseso ng paghahanap, pagsusuri, at pag-aayos ng errors sa code.

Ang **Browser DevTools** naman ay collection ng tools na tumutulong para makita kung ano ang nangyayari sa application habang tumatakbo ito.

### Common Debugging Tools

| Tool | Purpose |
|---|---|
| Console | Nagpapakita ng logs at errors |
| Elements | Nag-iinspect ng HTML at CSS |
| Sources | Nag-iinspect at nagde-debug ng JavaScript files |
| Network | Nagmo-monitor ng requests at responses |
| Application | Nag-iinspect ng Local Storage, Cookies, at iba pa |

### Using console.log()

```javascript
let price = 100;
let quantity = 5;

let total = price * quantity;

console.log("Price:", price);
console.log("Quantity:", quantity);
console.log("Total:", total);
```

Useful ito para makita ang current values ng variables.

### Using debugger

```javascript
let x = 10;
let y = 20;

debugger;

let result = x + y;

console.log(result);
```

Kapag binuksan ang browser DevTools, maaaring huminto ang execution sa `debugger` statement para ma-inspect ang variables at execution flow.

### Breakpoints

Ang breakpoint ay marker na inilalagay sa isang line ng code para pansamantalang ihinto ang execution.

Habang naka-pause, puwede mong:

- Tingnan ang current values ng variables.
- Sundan ang execution step by step.
- Tingnan ang call stack.
- Alamin kung saan nanggagaling ang error.

### Important Concept

Huwag basta hulaan kung saan ang bug. Gamitin ang Console, Sources, at Network tabs para mahanap ang actual cause.

---

## Lesson 114 – Clean Code and Best Practices

### Purpose

Ang **Clean Code** ay pagsusulat ng code na madaling basahin, maintindihan, i-maintain, at i-update.

Hindi sapat na gumagana lang ang application. Dapat understandable din ang code para sa ibang developers at sa future version ng sarili mong project.

### Example: Bad Naming

```javascript
let x = 500;
let y = 2;

let z = x * y;
```

Gumagana ang code, pero hindi malinaw kung ano ang purpose ng variables.

### Better Naming

```javascript
let productPrice = 500;
let quantity = 2;

let totalPrice = productPrice * quantity;
```

Mas madaling maintindihan kung ano ang ginagawa ng code.

### Clean Code Best Practices

**1. Use meaningful names**

```javascript
const studentName = "Karl";
```

**2. Avoid unnecessary repetition**

```javascript
function calculateTotal(price, quantity) {
    return price * quantity;
}
```

**3. Keep functions focused**

Mas madaling i-maintain ang functions na may isang malinaw na responsibility.

**4. Use const by default**

```javascript
const appName = "Student Portal";
let currentUser = "Karl";
```

Gumamit ng `let` kapag kailangan talagang palitan ang value.

**5. Avoid deeply nested code**

```javascript
function checkAccess(user) {
    if (!user) return false;
    if (!user.isActive) return false;

    return true;
}
```

**6. Handle errors properly**

```javascript
try {
    const data = JSON.parse('{"name":"Karl"}');
    console.log(data);
} catch (error) {
    console.error("Invalid JSON:", error.message);
}
```

**7. Use comments wisely**

Mag-comment kapag may logic na mahirap maintindihan. Hindi kailangang lagyan ng comment ang bawat line ng code.

### Important Concept

Clean code makes projects easier to debug, collaborate on, and maintain as they grow.

---

## Lesson 115 – ES6+ Modern JavaScript Review

### Purpose

Ang ES6 (ECMAScript 2015) at mga sumunod na JavaScript versions ay nagpakilala ng maraming modern features na nagpapadali sa pagsusulat ng code.

Mahalagang balikan ang mga ito dahil madalas silang ginagamit sa modern JavaScript development.

### 1. let and const

```javascript
let age = 21;
const name = "Karl";
```

- `let` – Reassignable variable.
- `const` – Hindi puwedeng i-reassign ang binding.

### 2. Arrow Functions

```javascript
const greet = (name) => {
    return `Hello, ${name}!`;
};

console.log(greet("Karl"));
```

Mas concise na paraan para gumawa ng function.

### 3. Template Literals

```javascript
const name = "Karl";
const message = `Hello, ${name}!`;

console.log(message);
```

Gumagamit ng backticks at `${}` para mag-insert ng expressions sa string.

### 4. Destructuring

```javascript
const student = {
    name: "Karl",
    age: 21
};

const { name, age } = student;
```

Mas madaling kumuha ng properties mula sa objects.

### 5. Spread Operator

```javascript
const numbers = [10, 20, 30];

const updatedNumbers = [...numbers, 40];

console.log(updatedNumbers);
```

Ginagamit para i-expand ang iterable values.

### 6. Rest Parameters

```javascript
function calculateTotal(...prices) {
    return prices.reduce((total, price) => total + price, 0);
}

console.log(calculateTotal(100, 200, 300));
```

Kinokolekta ang multiple arguments bilang array.

### 7. Default Parameters

```javascript
function greet(name = "Guest") {
    console.log(`Hello, ${name}!`);
}

greet();
```

Nagbibigay ng default value kapag walang argument na ipinasa.

### 8. Modules

```javascript
// math.js
export function add(a, b) {
    return a + b;
}
```

```javascript
// app.js
import { add } from "./math.js";

console.log(add(10, 20));
```

Hinahati ang code sa separate files para mas organized ang application.

### 9. Promises and Async/Await

```javascript
async function getUser() {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    const user = await response.json();

    console.log(user);
}

getUser();
```

Ginagamit para mas madaling mag-handle ng asynchronous operations.

### Important Concept

Hindi lang ES6 ang source ng lahat ng modern JavaScript features. May mga features ding idinagdag sa mga sumunod na ECMAScript versions.

---

## Lesson 116 – Introduction to Data Structures

### Purpose

Ang **Data Structures** ay paraan ng pag-organize at pag-store ng data para mas madaling ma-access, ma-update, at ma-process.

Mahalaga ito sa software development dahil nakakaapekto ang data structure sa efficiency ng application.

### 1. Array

Ang Array ay collection ng values na naka-store sa indexed positions.

```javascript
const numbers = [10, 20, 30];

console.log(numbers[0]);
```

Output:

```text
10
```

Common use: Lists of students, products, tasks, and records.

### 2. Object

Ang Object ay collection ng key-value pairs.

```javascript
const student = {
    name: "Karl",
    age: 21,
    course: "BSIT"
};

console.log(student.name);
```

Common use: Representing users, products, and other entities.

### 3. Set

Ang Set ay collection ng unique values. Hindi ito nag-a-allow ng duplicate values.

```javascript
const numbers = new Set([10, 20, 20, 30]);

console.log(numbers);
```

Ang duplicate na `20` ay isang beses lang mase-save.

Common use: Removing duplicate values.

### 4. Map

Ang Map ay collection ng key-value pairs kung saan puwedeng gumamit ng iba't ibang data types bilang keys.

```javascript
const studentGrades = new Map();

studentGrades.set("Karl", 95);
studentGrades.set("John", 90);

console.log(studentGrades.get("Karl"));
```

Common use: Data lookup at key-value storage.

### 5. Stack

Ang Stack ay sumusunod sa **LIFO (Last In, First Out)**.

Ang huling inilagay ang unang aalisin.

```javascript
const stack = [];

stack.push("First");
stack.push("Second");
stack.push("Third");

console.log(stack.pop());
```

Output:

```text
Third
```

Common use: Undo operations, browser history concepts, and function call management.

### 6. Queue

Ang Queue ay sumusunod sa **FIFO (First In, First Out)**.

Ang unang inilagay ang unang aalisin.

```javascript
const queue = [];

queue.push("First");
queue.push("Second");
queue.push("Third");

console.log(queue.shift());
```

Output:

```text
First
```

Common use: Task scheduling, waiting lists, and request processing.

### 7. Linked List

Ang Linked List ay collection ng nodes kung saan ang bawat node ay may data at reference sa next node.

```javascript
const node1 = {
    value: 10,
    next: null
};

const node2 = {
    value: 20,
    next: null
};

node1.next = node2;

console.log(node1.next.value);
```

Output:

```text
20
```

Common use: Learning how dynamic data structures work.

### 8. Tree

Ang Tree ay hierarchical data structure na binubuo ng nodes.

```text
        A
       / \
      B   C
     / \
    D   E
```

Common use: File systems, organizational structures, and hierarchical data.

### 9. Graph

Ang Graph ay data structure na binubuo ng vertices (nodes) at edges (connections).

```text
A ----- B
|       |
|       |
C ----- D
```

Common use: Social networks, maps, and connection-based systems.

### Important Concept

Hindi iisang data structure ang pinakamaganda para sa lahat ng situations. Dapat piliin ang structure depende sa operations at requirements ng application.

---

## Lesson 117 – Algorithms and Problem Solving

### Purpose

Ang **Algorithm** ay step-by-step procedure para malutas ang isang problem.

Ang Problem Solving naman ay proseso ng pag-unawa sa problem, pag-design ng solution, at pag-implement nito gamit ang code.

### Example 1: Finding the Largest Number

```javascript
const numbers = [10, 50, 20, 80, 30];

let largest = numbers[0];

for (let i = 1; i < numbers.length; i++) {
    if (numbers[i] > largest) {
        largest = numbers[i];
    }
}

console.log(largest);
```

Output:

```text
80
```

### How It Works

1. Kunin ang unang number at gawin itong initial largest value.
2. I-check ang bawat kasunod na number.
3. Kapag mas malaki ang current number, palitan ang largest.
4. Pagkatapos ng loop, makukuha ang pinakamalaking number.

### Example 2: Linear Search

Ang Linear Search ay algorithm na naghahanap ng value sa pamamagitan ng pag-check sa bawat element hanggang makita ang target.

```javascript
function linearSearch(numbers, target) {
    for (let i = 0; i < numbers.length; i++) {
        if (numbers[i] === target) {
            return i;
        }
    }

    return -1;
}

const numbers = [10, 20, 30, 40];

console.log(linearSearch(numbers, 30));
```

Output:

```text
2
```

Ang `-1` ay ginagamit para ipahiwatig na hindi nakita ang target.

### Example 3: Bubble Sort

Ang Bubble Sort ay simple sorting algorithm na paulit-ulit na nagko-compare ng magkatabing values at nagpapalitan kapag mali ang order.

```javascript
function bubbleSort(numbers) {
    const arr = [...numbers];

    for (let i = 0; i < arr.length; i++) {
        for (let j = 0; j < arr.length - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
            }
        }
    }

    return arr;
}

console.log(bubbleSort([5, 3, 8, 1, 2]));
```

Output:

```text
[1, 2, 3, 5, 8]
```

### Big O Notation

Ang Big O Notation ay ginagamit para ilarawan kung paano nagbabago ang performance ng algorithm habang lumalaki ang input size.

| Complexity | Meaning | Example |
|---|---|---|
| O(1) | Constant time | Accessing an array index |
| O(log n) | Logarithmic time | Binary Search |
| O(n) | Linear time | Linear Search |
| O(n log n) | Linearithmic time | Efficient comparison sorting |
| O(n²) | Quadratic time | Basic Bubble Sort |

### Problem-Solving Process

1. Understand the problem – Alamin kung ano talaga ang kailangang solusyunan.
2. Identify the input and output – Alamin kung anong data ang matatanggap at ano ang expected result.
3. Plan the solution – Gumawa ng step-by-step approach.
4. Write the code – I-implement ang solution.
5. Test the code – I-check ang normal at edge cases.
6. Optimize – Pag-aralan kung may mas efficient na solution.

### Important Concept

Hindi lang dapat gumagana ang solution. Dapat naiintindihan mo rin kung bakit gumagana ito at kung gaano ito ka-efficient.

---

## Phase 15 Summary

| Lesson | Topic | Main Purpose |
|---|---|---|
| 107 | Classes and Constructors | Creating object blueprints |
| 108 | Inheritance | Reusing class properties and methods |
| 109 | Encapsulation | Controlling access to data |
| 110 | Prototypes | Understanding JavaScript inheritance |
| 111 | Iterators and Generators | Processing values sequentially |
| 112 | Memory Management | Understanding memory usage |
| 113 | Debugging and DevTools | Finding and fixing errors |
| 114 | Clean Code and Best Practices | Writing maintainable code |
| 115 | ES6+ Modern JavaScript Review | Reviewing modern syntax |
| 116 | Data Structures | Organizing and storing data |
| 117 | Algorithms and Problem Solving | Creating efficient solutions |

## Key Takeaways

After completing Phase 15, dapat mas maintindihan mo na ang:

- Object-Oriented Programming concepts.
- Classes, constructors, inheritance, and encapsulation.
- JavaScript prototype-based inheritance.
- Iterators and generators.
- Memory management and garbage collection.
- Debugging using browser DevTools.
- Clean code principles and best practices.
- Modern ES6+ JavaScript features.
- Common data structures.
- Basic algorithms and Big O notation.
- Step-by-step problem-solving techniques.

---

## JavaScript Roadmap Completed

Congratulations! Natapos mo na ang 15 phases ng JavaScript roadmap, covering Lessons 01–117.

Hindi ibig sabihin na wala ka nang kailangang pag-aralan tungkol sa JavaScript. Ang ibig sabihin nito ay mayroon ka nang foundation para gumawa ng actual applications at mag-aral ng more advanced topics.

