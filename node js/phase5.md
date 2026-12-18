# Phase 05 — Events and Event Loop

## Goal

Maintindihan kung paano hinahandle ng Node.js ang iba't ibang tasks gamit ang event-driven programming, EventEmitter, at Event Loop.

---

# Lesson 01 — What is Event-Driven Programming?

## 1.1 What is an Event?

Ang **event** ay isang action o pangyayari sa isang program na puwedeng ma-detect at ma-respondan ng code.

Examples:

- User clicks a button.
- User submits a form.
- May dumating na HTTP request.
- May natapos na file operation.
- May nag-connect na client sa server.
- May naganap na error.

Sa madaling salita, may nangyayari sa program, at may code na naghihintay para mag-react dito.

## 1.2 What is Event-Driven Programming?

Ang **Event-Driven Programming** ay programming approach kung saan ang flow ng application ay nakadepende sa mga events.

Instead na basta sunod-sunod lang ang execution ng code, may mga event na nagti-trigger ng specific functions.

Example:

```javascript
function greet() {
    console.log("Hello!");
}

function buttonClicked() {
    console.log("Button was clicked!");
}

buttonClicked();
```

Output:

```text
Button was clicked!
```

Sa example, tinawag natin ang `buttonClicked()` function.

Pero sa event-driven programming, ang isang event ang maaaring mag-trigger sa function na iyon.

## 1.3 Real-World Example

Isipin mo ang isang online shopping application.

1. Nag-click ang user ng "Place Order".
2. May `orderPlaced` event.
3. May function na naghahandle sa event.
4. Ise-save ang order.
5. Magpapadala ng confirmation.

Conceptually:

```text
User places order
       |
       v
  orderPlaced event
       |
       v
 Event listener
       |
       v
 Process the order
       |
       v
 Send confirmation
```

## 1.4 Why is Event-Driven Programming Important in Node.js?

Node.js is commonly used for event-driven applications.

Examples:

- Web servers
- Chat applications
- Real-time notifications
- APIs
- File operations
- Database operations

Nakakatulong ang event-driven approach para makapag-respond ang application sa iba't ibang activities habang nagpo-process ng ibang tasks.

---

# Lesson 02 — EventEmitter

## 2.1 What is EventEmitter?

Ang `EventEmitter` ay built-in class ng Node.js na ginagamit para gumawa at mag-handle ng custom events.

Makikita ito sa built-in `events` module.

Import:

```javascript
const EventEmitter = require("node:events");
```

Gumawa ng instance:

```javascript
const eventEmitter = new EventEmitter();
```

Ang instance na ito ang gagamitin natin para mag-emit at makinig sa events.

## 2.2 Basic EventEmitter Example

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("greet", () => {
    console.log("Hello from EventEmitter!");
});

eventEmitter.emit("greet");
```

Output:

```text
Hello from EventEmitter!
```

### Explanation

**1. Import EventEmitter**

```javascript
const EventEmitter = require("node:events");
```

Ini-import natin ang `EventEmitter` class.

**2. Create an Instance**

```javascript
const eventEmitter = new EventEmitter();
```

Gumagawa tayo ng object na puwedeng gamitin para mag-manage ng events.

**3. Register an Event Listener**

```javascript
eventEmitter.on("greet", () => {
    console.log("Hello from EventEmitter!");
});
```

Sinasabi natin na kapag nangyari ang event na `greet`, patakbuhin ang callback function.

**4. Emit an Event**

```javascript
eventEmitter.emit("greet");
```

Ito ang nagti-trigger sa event.

**Tandaan:**

- `.on()` — makinig sa event.
- `.emit()` — mag-trigger ng event.

---

# Lesson 03 — Creating Custom Events

## 3.1 What is a Custom Event?

Ang custom event ay event na ikaw mismo ang nagbigay ng pangalan at purpose.

Hindi ka limitado sa event names tulad ng `greet`.

Puwede kang gumawa ng:

- `userRegistered`
- `orderPlaced`
- `paymentCompleted`
- `messageReceived`
- `studentAdded`

## 3.2 Creating a Custom Event

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("userRegistered", () => {
    console.log("A new user has registered!");
});

eventEmitter.emit("userRegistered");
```

Output:

```text
A new user has registered!
```

## 3.3 Passing Data to an Event

Puwede kang magpasa ng arguments kapag nag-e-emit ng event.

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("userRegistered", (username, email) => {
    console.log("New User Registered!");
    console.log("Username:", username);
    console.log("Email:", email);
});

eventEmitter.emit(
    "userRegistered",
    "alex",
    "alex@example.com"
);
```

Output:

```text
New User Registered!
Username: alex
Email: alex@example.com
```

### Explanation

Sa `.emit()`:

```javascript
eventEmitter.emit(
    "userRegistered",
    "alex",
    "alex@example.com"
);
```

Ang unang argument ay event name.

Ang mga sumusunod na arguments ay ipapasa sa callback function ng listener.

```javascript
eventEmitter.on("userRegistered", (username, email) => {
```

Dito matatanggap ng callback ang values na ipinasa natin.

## 3.4 Practical Example — Order System

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("orderPlaced", (order) => {
    console.log("New order received!");
    console.log("Product:", order.product);
    console.log("Quantity:", order.quantity);
});

const order = {
    product: "Keyboard",
    quantity: 2
};

eventEmitter.emit("orderPlaced", order);
```

Output:

```text
New order received!
Product: Keyboard
Quantity: 2
```

---

# Lesson 04 — Event Listeners

## 4.1 What is an Event Listener?

Ang **event listener** ay function na naghihintay sa isang specific event.

Kapag na-emit ang event, tatakbo ang listener.

Example:

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

function sayHello() {
    console.log("Hello!");
}

eventEmitter.on("greet", sayHello);

eventEmitter.emit("greet");
```

Output:

```text
Hello!
```

## 4.2 Using once()

Ang `.once()` ay listener na isang beses lang tatakbo.

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.once("welcome", () => {
    console.log("Welcome!");
});

eventEmitter.emit("welcome");
eventEmitter.emit("welcome");
eventEmitter.emit("welcome");
```

Output:

```text
Welcome!
```

Bakit isang beses lang?

Dahil tinanggal na ng EventEmitter ang listener pagkatapos nitong unang ma-trigger.

## 4.3 Removing an Event Listener

Gamitin ang `.off()` o `.removeListener()` para tanggalin ang registered listener.

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

function greet() {
    console.log("Hello!");
}

eventEmitter.on("greet", greet);

eventEmitter.emit("greet");

eventEmitter.off("greet", greet);

eventEmitter.emit("greet");
```

Output:

```text
Hello!
```

Ang unang `.emit()` lang ang nag-print dahil tinanggal na natin ang listener bago ang pangalawang `.emit()`.

**Important:** Kailangang accessible ang original function reference para matanggal mo ang listener gamit ang `.off()`.

## 4.4 Multiple Listeners

Puwedeng magkaroon ng maraming listeners ang isang event.

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("orderPlaced", () => {
    console.log("Saving order...");
});

eventEmitter.on("orderPlaced", () => {
    console.log("Sending confirmation...");
});

eventEmitter.on("orderPlaced", () => {
    console.log("Updating inventory...");
});

eventEmitter.emit("orderPlaced");
```

Output:

```text
Saving order...
Sending confirmation...
Updating inventory...
```

By default, sabay-sabay silang hindi tumatakbo; tinatawag sila synchronously, sunod-sunod, sa order kung paano sila ni-register.

## 4.5 Special Event — error

May special behavior ang event na pinangalanang `error`.

Kapag nag-emit ka ng `error` event at walang registered error listener, maaaring mag-throw ng error ang EventEmitter at mag-terminate ang process.

Example:

```javascript
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("error", (error) => {
    console.log("Something went wrong:", error.message);
});

eventEmitter.emit("error", new Error("Something failed"));
```

Output:

```text
Something went wrong: Something failed
```

---

# Lesson 05 — Understanding the Event Loop

## 5.1 What is the Event Loop?

Ang **Event Loop** ay isa sa pinakamahalagang concepts sa Node.js.

Ito ang mechanism na tumutulong sa Node.js na mag-manage ng asynchronous operations at callbacks.

Sa madaling salita, tumutulong ito para malaman kung kailan puwedeng patakbuhin ang mga naghihintay na callbacks.

## 5.2 Why Do We Need an Event Loop?

Isipin mo na may Node.js application na gumagawa ng tatlong tasks:

1. Nagbabasa ng file.
2. Nagpapadala ng network request.
3. Nagpi-print ng message.

Kung kailangang hintayin ng program na matapos ang bawat I/O operation bago gumawa ng iba, magiging mabagal at hindi efficient ang application.

Dito pumapasok ang asynchronous operations at Event Loop.

## 5.3 Simplified Event Loop Flow

```text
        JavaScript Code
               |
               v
           Call Stack
               |
               v
      Asynchronous Operations
               |
               v
       Event Loop / Queues
               |
               v
     Callback Execution
               |
               v
           Call Stack
```

Simplified illustration lang ito. Sa actual Node.js, may mas specific na event loop phases, task queues, microtask handling, at interaction sa libuv.

## 5.4 Simple Example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer finished");
}, 1000);

console.log("End");
```

Output:

```text
Start
End
Timer finished
```

### Explanation

**Step 1**

```javascript
console.log("Start");
```

Immediate na tumakbo at nag-print ng `Start`.

**Step 2**

```javascript
setTimeout(() => {
    console.log("Timer finished");
}, 1000);
```

Nag-schedule ng timer. Hindi nito bina-block ang JavaScript execution habang naghihintay.

**Step 3**

```javascript
console.log("End");
```

Nag-print ng `End` habang naghihintay ang timer.

**Step 4**

Kapag ready nang patakbuhin ang timer callback at available na ang event loop, maaari na itong patakbuhin.

Nag-print ng `Timer finished`.

**Important:** Ang `1000` milliseconds ay minimum delay para maging eligible ang timer callback, hindi guarantee na eksaktong isang segundo itong tatakbo.

---

# Lesson 06 — Call Stack

## 6.1 What is a Call Stack?

Ang **Call Stack** ay structure na ginagamit ng JavaScript engine para subaybayan kung anong functions ang kasalukuyang tumatakbo.

Gumagamit ito ng LIFO:

**LIFO = Last In, First Out**

Ibig sabihin, ang huling function na pumasok sa stack ang unang aalis.

## 6.2 Simple Example

```javascript
function first() {
    console.log("First function");
}

function second() {
    console.log("Second function");
}

first();
second();
```

Output:

```text
First function
Second function
```

## 6.3 Understanding Function Calls

```javascript
function third() {
    console.log("Third");
}

function second() {
    third();
    console.log("Second");
}

function first() {
    second();
    console.log("First");
}

first();
```

Output:

```text
Third
Second
First
```

### Bakit ganito ang output?

Ganito ang flow:

1. Tinawag ang `first()`.
2. Sa loob ng `first()`, tinawag ang `second()`.
3. Sa loob ng `second()`, tinawag ang `third()`.
4. Natapos ang `third()`.
5. Nagpatuloy ang `second()`.
6. Natapos ang `second()`.
7. Nagpatuloy ang `first()`.

## 6.4 Call Stack Visualization

```text
first()
   |
   v
second()
   |
   v
third()
```

Habang tumatakbo ang `third()`, nasa stack pa rin ang mga function na naghihintay na matapos ang nested function calls.

---

# Lesson 07 — Callback Queue

## 7.1 What is a Callback?

Ang callback ay function na ipinapasa bilang argument sa ibang function para matawag sa isang partikular na pagkakataon.

Example:

```javascript
function greet(name, callback) {
    console.log("Hello", name);

    callback();
}

function finished() {
    console.log("Greeting finished!");
}

greet("Alex", finished);
```

Output:

```text
Hello Alex
Greeting finished!
```

## 7.2 What is a Callback Queue?

Ang callback queue ay simplified term para sa queue kung saan naghihintay ang ilang callbacks na ma-execute kapag available na ang JavaScript execution thread.

Sa browser, karaniwang tinatawag na task queue ang mga ganitong queued tasks.

Sa Node.js, mas specific ang event loop phases at may iba't ibang queues para sa iba't ibang callbacks.

## 7.3 setTimeout Example

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");
```

Output:

```text
A
C
B
```

### Explanation

1. Nag-print ang `A`.
2. Nag-schedule ng timer callback ang `setTimeout()`.
3. Nag-print ang `C`.
4. Kapag eligible na ang timer callback at available na ang event loop, ipapatakbo ito.
5. Nag-print ang `B`.

Kahit `0` ang delay, hindi ibig sabihin na immediate itong tatakbo.

---

# Lesson 08 — Microtask Queue

## 8.1 What is a Microtask?

Ang microtask ay isang uri ng scheduled task na pinoproseso sa microtask checkpoint pagkatapos ng kasalukuyang JavaScript execution.

Examples:

- Promise callbacks (`.then()`, `.catch()`, `.finally()`)
- `queueMicrotask()`

Sa Node.js, mayroon ding special `process.nextTick()` queue na may sariling priority behavior.

## 8.2 Promise Example

```javascript
console.log("Start");

Promise.resolve().then(() => {
    console.log("Promise callback");
});

console.log("End");
```

Output:

```text
Start
End
Promise callback
```

### Explanation

1. Nag-print ang `Start`.
2. Nag-schedule ng Promise callback.
3. Nag-print ang `End`.
4. Pagkatapos ng kasalukuyang synchronous JavaScript execution, ipinatupad ang Promise callback.

## 8.3 Comparing setTimeout and Promise

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timeout");
}, 0);

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Typical output sa normal Node.js execution:

```text
Start
End
Promise
Timeout
```

Bakit?

- Ang `Start` at `End` ay synchronous.
- Ang Promise callback ay microtask.
- Ang timer callback ay hinahandle sa timer phase ng event loop.

Sa ordinaryong example na ito, nauuna ang Promise callback bago ang timer callback.

## 8.4 process.nextTick()

May special queue ang Node.js para sa `process.nextTick()`.

```javascript
console.log("Start");

process.nextTick(() => {
    console.log("Next Tick");
});

Promise.resolve().then(() => {
    console.log("Promise");
});

console.log("End");
```

Typical output sa CommonJS:

```text
Start
End
Next Tick
Promise
```

Sa CommonJS execution context, pinoproseso ang `process.nextTick()` callbacks bago ang Promise microtasks sa ganitong example.

**Important:** May nuances ang ordering sa ESM at sa iba't ibang event loop contexts. Huwag munang gawing universal rule ang ordering na ito para sa lahat ng situations.

---

# Lesson 09 — Non-blocking I/O

## 9.1 What is I/O?

Ang I/O ay short for **Input/Output**.

Examples:

- Reading a file.
- Writing a file.
- Sending a network request.
- Receiving data from a client.
- Communicating with a database.

## 9.2 What is Non-blocking I/O?

Ang **Non-blocking I/O** ay approach kung saan hindi kailangang hintayin ng JavaScript thread na matapos ang I/O operation bago magpatuloy sa ibang work.

Example:

```javascript
const fs = require("node:fs");

console.log("Start");

fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("File content:", data);
});

console.log("End");
```

Possible output:

```text
Start
End
File content: Hello from Node.js!
```

### Explanation

Habang hinihintay ang file operation:

- Puwedeng magpatuloy ang JavaScript sa ibang synchronous code.
- Kapag natapos ang I/O operation, magiging eligible ang callback para patakbuhin sa tamang event loop phase.

Hindi ibig sabihin na walang naghihintay na operation. Ibig sabihin, hindi kailangang i-block ang main JavaScript execution habang hinihintay ang result.

## 9.3 Why is Non-blocking I/O Important?

Mahalaga ito dahil maraming Node.js applications ang kailangang humawak ng maraming requests at I/O operations.

Examples:

- REST APIs
- Chat applications
- Web servers
- Real-time systems

Nakakatulong ang non-blocking I/O para hindi basta huminto ang JavaScript execution sa tuwing naghihintay ng I/O result.

---

# Lesson 10 — Blocking vs Non-blocking Operations

## 10.1 What is Blocking?

Ang blocking operation ay operation na pumipigil sa kasalukuyang JavaScript thread na magpatuloy hangga't hindi natatapos ang operation.

Example:

```javascript
const fs = require("node:fs");

console.log("Start");

const data = fs.readFileSync("message.txt", "utf8");

console.log(data);

console.log("End");
```

Output:

```text
Start
Hello from Node.js!
End
```

Ang `readFileSync()` ay naghihintay matapos ang file reading bago magpatuloy ang code.

## 10.2 What is Non-blocking?

Ang non-blocking operation ay nagpapahintulot sa JavaScript execution na magpatuloy habang naghihintay sa asynchronous I/O operation.

Example:

```javascript
const fs = require("node:fs");

console.log("Start");

fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log(data);
});

console.log("End");
```

Possible output:

```text
Start
End
Hello from Node.js!
```

## 10.3 Comparison

| Blocking | Non-blocking |
|---|---|
| Naghihintay matapos ang operation | Nagpapatuloy ang JavaScript habang naghihintay |
| Puwedeng humarang sa ibang JavaScript work | Hindi bina-block ang JavaScript thread habang naghihintay sa I/O |
| Example: `readFileSync()` | Example: `readFile()` |
| Useful sa ilang scripts at startup tasks | Common sa Node.js servers at applications |

## 10.4 Blocking CPU Work

Hindi lang synchronous file operations ang puwedeng mag-block ng Node.js.

Ang mabibigat na CPU operations ay puwede ring humarang sa event loop.

Example:

```javascript
console.log("Start");

for (let i = 0; i < 1000000000; i++) {
    // Heavy computation
}

console.log("Finished");
```

Habang tumatakbo ang loop, hindi makakapagpatuloy ang main JavaScript thread sa ibang callbacks.

**Important:** Kahit asynchronous ang application mo, puwede pa rin itong maging unresponsive kapag may mabigat na synchronous computation.

---

# Important Concepts to Remember

## 1. Event-Driven Programming

Ang application ay nagre-respond sa events.

## 2. EventEmitter

Built-in Node.js class para gumawa at mag-handle ng custom events.

## 3. Event Listener

Function na naghihintay sa isang event.

## 4. Event Loop

Mechanism na tumutulong sa Node.js na mag-schedule at magpatakbo ng asynchronous callbacks.

## 5. Call Stack

Structure na sumusubaybay sa kasalukuyang function calls.

## 6. Callback Queue

Queue para sa callbacks na naghihintay ng execution sa event loop.

## 7. Microtask Queue

Queue para sa Promise callbacks at iba pang microtasks.

## 8. Non-blocking I/O

Nagbibigay-daan para magpatuloy ang JavaScript habang naghihintay sa I/O operations.

---

# Practice Exercises

Subukan mong sagutan ang exercises bago pumunta sa final project.

## Exercise 01 — Basic EventEmitter

Gumawa ng event na:

```text
userLogin
```

Requirements:

- Import `EventEmitter`.
- Gumawa ng instance.
- Mag-register ng listener gamit ang `.on()`.
- I-emit ang `userLogin`.
- Mag-print ng `User successfully logged in!`.

Expected output:

```text
User successfully logged in!
```

## Exercise 02 — Custom Event with Data

Gumawa ng event na:

```text
studentAdded
```

Requirements:

- Magpasa ng student name at course.
- I-display ang name at course sa listener.

Expected output:

```text
Student Added!
Name: Alex
Course: Computer Science
```

## Exercise 03 — Using once()

Gumawa ng event na:

```text
welcome
```

Requirements:

- Gumamit ng `.once()`.
- I-emit ang event nang tatlong beses.
- Dapat isang beses lang mag-print ang listener.

## Exercise 04 — Removing Listeners

Requirements:

- Gumawa ng function na `notify()`.
- I-register gamit ang `.on()`.
- I-emit ang event.
- Alisin ang listener gamit ang `.off()`.
- I-emit ulit ang event.

Expected behavior:

Isang beses lang mag-print ang `notify()`.

## Exercise 05 — Event Loop

Predict the output bago patakbuhin ang code:

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

Promise.resolve().then(() => {
    console.log("C");
});

console.log("D");
```

Pagkatapos, ipaliwanag kung bakit ganoon ang order.

## Exercise 06 — Call Stack

Predict the output:

```javascript
function one() {
    console.log("One");

    two();

    console.log("Four");
}

function two() {
    console.log("Two");

    three();
}

function three() {
    console.log("Three");
}

one();
```

Ipaliwanag kung paano gumalaw ang function calls sa Call Stack.

## Exercise 07 — Blocking vs Non-blocking

Gumawa ng dalawang programs:

1. Gumamit ng `readFileSync()`.
2. Gumamit ng `readFile()`.

Requirements:

- Mag-print ng `Start`.
- Basahin ang `message.txt`.
- Mag-print ng `End`.
- I-compare ang output.

---

# Final Project — Event-Driven Student Management System

## Project Goal

Gumawa ng simple Student Management System na gumagamit ng custom events.

Kapag may student na idinagdag, ia-update, o dinelete, magti-trigger ang corresponding event.

## Project Structure

```text
student-event-system/
│
├── app.js
│
└── studentManager.js
```

## Step 01 — Create studentManager.js

```javascript
const EventEmitter = require("node:events");

class StudentManager extends EventEmitter {
    constructor() {
        super();

        this.students = [];
    }

    addStudent(name, course) {
        const student = {
            id: Date.now(),
            name,
            course
        };

        this.students.push(student);

        this.emit("studentAdded", student);
    }

    viewStudents() {
        return this.students;
    }

    updateStudent(id, newCourse) {
        const student = this.students.find((student) => {
            return student.id === id;
        });

        if (!student) {
            this.emit("studentNotFound", id);
            return;
        }

        student.course = newCourse;

        this.emit("studentUpdated", student);
    }

    deleteStudent(id) {
        const studentIndex = this.students.findIndex((student) => {
            return student.id === id;
        });

        if (studentIndex === -1) {
            this.emit("studentNotFound", id);
            return;
        }

        const deletedStudent = this.students.splice(studentIndex, 1)[0];

        this.emit("studentDeleted", deletedStudent);
    }
}

module.exports = StudentManager;
```

### Explanation

Gumawa tayo ng class na `StudentManager`.

```javascript
class StudentManager extends EventEmitter
```

Ibig sabihin, nag-inherit ang `StudentManager` class mula sa `EventEmitter`.

Kaya puwede nitong gamitin ang methods tulad ng:

- `.on()`
- `.emit()`
- `.once()`
- `.off()`

Ginagamit natin ang `this.emit()` para mag-trigger ng events kapag may pagbabago sa student records.

## Step 02 — Create app.js

```javascript
const StudentManager = require("./studentManager");

const manager = new StudentManager();

// Student Added Event
manager.on("studentAdded", (student) => {
    console.log("\nStudent Added!");
    console.log("ID:", student.id);
    console.log("Name:", student.name);
    console.log("Course:", student.course);
});

// Student Updated Event
manager.on("studentUpdated", (student) => {
    console.log("\nStudent Updated!");
    console.log("Name:", student.name);
    console.log("New Course:", student.course);
});

// Student Deleted Event
manager.on("studentDeleted", (student) => {
    console.log("\nStudent Deleted!");
    console.log("Name:", student.name);
});

// Student Not Found Event
manager.on("studentNotFound", (id) => {
    console.log("\nStudent not found!");
    console.log("ID:", id);
});

// Add Students
manager.addStudent("Alex", "Computer Science");
manager.addStudent("Jordan", "Information Technology");

// View Students
console.log("\nAll Students:");
console.log(manager.viewStudents());

// Update Student
const students = manager.viewStudents();

manager.updateStudent(
    students[0].id,
    "Software Engineering"
);

// Delete Student
manager.deleteStudent(students[1].id);

// View Updated Students
console.log("\nRemaining Students:");
console.log(manager.viewStudents());
```

## Step 03 — Run the Project

Sa terminal:

```bash
node app.js
```

Possible output:

```text
Student Added!
ID: 1760000000000
Name: Alex
Course: Computer Science

Student Added!
ID: 1760000000001
Name: Jordan
Course: Information Technology

All Students:
[
  {
    id: 1760000000000,
    name: 'Alex',
    course: 'Computer Science'
  },
  {
    id: 1760000000001,
    name: 'Jordan',
    course: 'Information Technology'
  }
]

Student Updated!
Name: Alex
New Course: Software Engineering

Student Deleted!
Name: Jordan

Remaining Students:
[
  {
    id: 1760000000000,
    name: 'Alex',
    course: 'Software Engineering'
  }
]
```

*Note: Generated ang IDs gamit ang `Date.now()`, kaya magkakaiba ang actual values.*

## Project Challenges

Kapag gumagana na ang project, subukan mong idagdag ang following:

1. **Search Student Event** — Mag-trigger ng `studentFound` kapag may nakita kang student.
2. **Duplicate Student Event** — Mag-trigger ng `duplicateStudent` kapag may duplicate record.
3. **Count Students Event** — Mag-trigger ng event kapag ipinakita ang total number of students.
4. **Clear Students Event** — Mag-trigger ng `allStudentsDeleted` kapag na-clear ang records.
5. **Event Logging** — I-log sa console ang lahat ng actions na ginawa sa system.

---

# Phase 05 — Summary Checklist

Pagkatapos ng phase na ito, dapat kaya mo nang:

- [ ] Ipaliwanag ang Event-Driven Programming.
- [ ] Ipaliwanag kung ano ang EventEmitter.
- [ ] Gumawa ng custom events.
- [ ] Mag-register ng event listeners.
- [ ] Gumamit ng `.on()` at `.emit()`.
- [ ] Gumamit ng `.once()` at `.off()`.
- [ ] Ipaliwanag ang Event Loop.
- [ ] Ipaliwanag ang Call Stack.
- [ ] Maintindihan ang callback queue.
- [ ] Maintindihan ang microtask queue.
- [ ] Ipaliwanag ang Non-blocking I/O.
- [ ] I-compare ang Blocking at Non-blocking Operations.
- [ ] Gumawa ng simple event-driven application.

**Congratulations! Natapos mo na ang Phase 05 — Events and Event Loop.**

# Next Recommended Phase

