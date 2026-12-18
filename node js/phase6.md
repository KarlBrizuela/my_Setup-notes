# Phase 06 — Asynchronous Programming in Node.js

## Goal

Mas maintindihan ang asynchronous operations na ginagamit sa backend development gamit ang callbacks, Promises, async/await, at error handling.

---

# Lesson 01 — Synchronous vs Asynchronous

## 1.1 What is Synchronous Programming?

Ang **synchronous programming** ay paraan ng pag-execute ng code kung saan sunod-sunod na ginagawa ang instructions.

Hindi magpapatuloy sa susunod na instruction hangga't hindi natatapos ang kasalukuyang operation.

Example:

```javascript
console.log("First");

console.log("Second");

console.log("Third");
```

Output:

```text
First
Second
Third
```

### Explanation

1. Ipi-print muna ang `First`.
2. Pagkatapos, ipi-print ang `Second`.
3. Panghuli, ipi-print ang `Third`.

Ito ang normal na execution ng synchronous code.

## 1.2 What is Asynchronous Programming?

Ang **asynchronous programming** ay paraan ng pag-handle ng operations kung saan puwedeng magpatuloy ang ibang code habang naghihintay ang isang operation na matapos.

Example:

```javascript
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 2000);

console.log("Third");
```

Possible output:

```text
First
Third
Second
```

### Explanation

1. Ipi-print ang `First`.
2. Mag-schedule ng timer ang `setTimeout()`.
3. Magpapatuloy ang JavaScript sa susunod na instruction.
4. Ipi-print ang `Third`.
5. Kapag eligible na ang timer callback, ipi-print ang `Second`.

**Important:** Ang `2000` milliseconds ay minimum delay, hindi guarantee na eksaktong dalawang segundo ang execution.

## 1.3 Comparison

| Synchronous | Asynchronous |
|---|---|
| Sunod-sunod ang execution | Puwedeng magpatuloy ang ibang code habang naghihintay |
| Hinaharangan ng synchronous operation ang kasalukuyang execution | Hindi kailangang i-block ang JavaScript habang naghihintay sa asynchronous I/O |
| Mas simple sa basic operations | Useful sa file, network, at database operations |
| Example: `readFileSync()` | Example: `readFile()` |

## 1.4 Real-World Backend Example

Isipin mo na may login system.

Kapag nag-login ang user, kailangang:

1. Kunin ang username at password.
2. Hanapin ang user sa database.
3. I-check kung tama ang credentials.
4. Magbalik ng response.

Ang database query ay maaaring asynchronous dahil kailangang maghintay ng response mula sa database.

Hindi kailangang i-block ng application ang JavaScript execution habang naghihintay sa database.

**Remember:** Hindi ibig sabihin ng asynchronous ay maraming JavaScript instructions ang sabay-sabay na tumatakbo sa iisang thread. Ang ibig sabihin nito ay puwedeng magpatuloy ang ibang work habang may asynchronous operation na naghihintay.

---

# Lesson 02 — Callbacks

## 2.1 What is a Callback?

Ang **callback** ay function na ipinapasa bilang argument sa ibang function para matawag sa tamang pagkakataon.

Example:

```javascript
function greet(name, callback) {
    console.log("Hello, " + name);

    callback();
}

function finished() {
    console.log("Greeting completed!");
}

greet("Alex", finished);
```

Output:

```text
Hello, Alex
Greeting completed!
```

### Explanation

**Step 1 — Create a Function**

```javascript
function finished() {
    console.log("Greeting completed!");
}
```

Ito ang function na gusto nating patakbuhin pagkatapos ng greeting.

**Step 2 — Accept a Callback**

```javascript
function greet(name, callback) {
```

May dalawang parameters:

- `name` — pangalan ng user.
- `callback` — function na ipapasa natin.

**Step 3 — Execute the Callback**

```javascript
callback();
```

Tinatawag natin ang function na ipinasa bilang argument.

**Step 4 — Pass the Function**

```javascript
greet("Alex", finished);
```

Ipinasa natin ang `finished` function.

Notice na walang parentheses ang `finished` dahil ipinapasa natin ang function mismo, hindi agad tinatawag.

## 2.2 Callback with Parameters

Puwede ring magpasa ng data sa callback.

```javascript
function calculate(a, b, callback) {
    const result = a + b;

    callback(result);
}

function displayResult(value) {
    console.log("Result:", value);
}

calculate(10, 20, displayResult);
```

Output:

```text
Result: 30
```

## 2.3 Asynchronous Callback

Hindi lahat ng callback ay asynchronous. Pero maraming Node.js APIs ang gumagamit ng callbacks para sa asynchronous operations.

Example gamit ang `setTimeout()`:

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Task completed!");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Task completed!
```

## 2.4 Node.js Error-First Callback

Maraming traditional Node.js callback APIs ang gumagamit ng **error-first callback pattern**.

Karaniwang unang parameter ang error, at pangalawa ang result.

Example gamit ang File System:

```javascript
const fs = require("node:fs");

fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log("Error:", error.message);
        return;
    }

    console.log("File content:", data);
});
```

### Explanation

```javascript
(error, data) => {
```

- `error` — naglalaman ng error kung pumalya ang operation.
- `data` — naglalaman ng result kapag successful.

Bakit inuuna ang error?

Para madaling malaman kung successful o failed ang operation bago gamitin ang result.

---

# Lesson 03 — Callback Hell

## 3.1 What is Callback Hell?

Ang **Callback Hell** ay situation kung saan maraming nested callbacks ang ginagamit sa loob ng isa't isa.

Dahil dito, nagiging mahirap basahin, intindihin, at i-maintain ang code.

Minsan tinatawag din itong Pyramid of Doom dahil sa itsura ng nested code.

## 3.2 Example Without Callback Hell

Isang callback lang:

```javascript
function getUser(callback) {
    setTimeout(() => {
        console.log("User retrieved");

        callback();
    }, 1000);
}

getUser(() => {
    console.log("Process completed");
});
```

## 3.3 Example With Callback Hell

```javascript
function getUser(callback) {
    setTimeout(() => {
        console.log("User retrieved");
        callback();
    }, 1000);
}

function getOrders(callback) {
    setTimeout(() => {
        console.log("Orders retrieved");
        callback();
    }, 1000);
}

function getProducts(callback) {
    setTimeout(() => {
        console.log("Products retrieved");
        callback();
    }, 1000);
}

getUser(() => {
    getOrders(() => {
        getProducts(() => {
            console.log("All tasks completed!");
        });
    });
});
```

Output:

```text
User retrieved
Orders retrieved
Products retrieved
All tasks completed!
```

### Bakit nagiging Callback Hell?

Dahil kailangan munang matapos ang isang operation bago simulan ang susunod.

Habang dumarami ang operations, mas lumalalim ang nesting.

## 3.4 Problems with Callback Hell

1. Mahirap basahin ang code.
2. Mahirap i-debug.
3. Mahirap mag-handle ng errors.
4. Mahirap i-maintain kapag dumami ang operations.
5. Puwedeng magkaroon ng complicated nested logic.

## 3.5 How to Avoid Callback Hell?

May dalawang common approaches:

- Promises
- Async/Await

Sa mga susunod na lessons, matututunan natin kung paano ginagamit ang mga ito para gawing mas readable ang asynchronous code.

---

# Lesson 04 — Promises

## 4.1 What is a Promise?

Ang **Promise** ay JavaScript object na kumakatawan sa result ng isang asynchronous operation.

Hindi pa natin alam kung successful o failed ang operation, pero nangangako ang Promise na magkakaroon ito ng result sa hinaharap.

May tatlong states ang Promise:

| State | Meaning |
|---|---|
| Pending | Hindi pa tapos ang operation |
| Fulfilled | Successful ang operation |
| Rejected | Failed ang operation |

## 4.2 Creating a Promise

Gumagamit tayo ng `new Promise()` para gumawa ng Promise.

```javascript
const myPromise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation successful!");
    } else {
        reject("Operation failed!");
    }
});

console.log(myPromise);
```

Possible output:

```text
Promise { 'Operation successful!' }
```

### Explanation

```javascript
new Promise((resolve, reject) => {
```

May dalawang functions na ibinibigay ang Promise constructor:

- `resolve()` — ginagamit kapag successful ang operation.
- `reject()` — ginagamit kapag failed ang operation.

Example:

```javascript
resolve("Success!");
```

Ibig sabihin, fulfilled ang Promise.

```javascript
reject("Failed!");
```

Ibig sabihin, rejected ang Promise.

## 4.3 Consuming a Promise with then()

Gamitin ang `.then()` para makuha ang successful result ng Promise.

```javascript
const myPromise = new Promise((resolve, reject) => {
    resolve("Data successfully retrieved!");
});

myPromise.then((result) => {
    console.log(result);
});
```

Output:

```text
Data successfully retrieved!
```

## 4.4 Handling Rejected Promises with catch()

Gamitin ang `.catch()` para mag-handle ng rejected Promise.

```javascript
const myPromise = new Promise((resolve, reject) => {
    reject("Something went wrong!");
});

myPromise.catch((error) => {
    console.log("Error:", error);
});
```

Output:

```text
Error: Something went wrong!
```

## 4.5 Using then() and catch()

```javascript
const myPromise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Login successful!");
    } else {
        reject("Login failed!");
    }
});

myPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });
```

Kapag `true` ang `success`:

```text
Login successful!
```

Kapag `false` ang `success`:

```text
Login failed!
```

## 4.6 Promise with setTimeout()

Para mas makita kung paano gumagana ang asynchronous Promise:

```javascript
function getData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve("Data loaded!");
        }, 2000);
    });
}

getData().then((data) => {
    console.log(data);
});
```

Output after the timer becomes eligible:

```text
Data loaded!
```

**Remember:** Ang `resolve()` at `reject()` ay ginagamit para tapusin ang Promise. Kapag settled na ang Promise, hindi na mababago ang state nito.

---

# Lesson 05 — Promise Chaining

## 5.1 What is Promise Chaining?

Ang **Promise Chaining** ay technique kung saan pinagdurugtong ang maraming `.then()` calls para ma-organize ang asynchronous operations.

Useful ito kapag kailangang matapos ang isang operation bago simulan ang susunod.

## 5.2 Basic Promise Chaining

```javascript
const myPromise = new Promise((resolve) => {
    resolve(10);
});

myPromise
    .then((number) => {
        console.log("First:", number);

        return number * 2;
    })
    .then((number) => {
        console.log("Second:", number);

        return number + 5;
    })
    .then((number) => {
        console.log("Third:", number);
    });
```

Output:

```text
First: 10
Second: 20
Third: 25
```

### Explanation

**First then():**

```javascript
.then((number) => {
    return number * 2;
})
```

Ang original value ay `10`.

Minultiply natin sa `2`, kaya naging `20`.

**Second then():**

```javascript
.then((number) => {
    return number + 5;
})
```

Ang natanggap nitong value ay `20`.

Dinagdagan natin ng `5`, kaya naging `25`.

**Third then():**

```javascript
.then((number) => {
    console.log("Third:", number);
});
```

Ipinakita natin ang final result.

## 5.3 Why is return Important?

Sa Promise chaining, importante ang `return`.

Example:

```javascript
Promise.resolve(5)
    .then((number) => {
        return number * 2;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
10
```

Kapag hindi mo ni-return ang value:

```javascript
Promise.resolve(5)
    .then((number) => {
        number * 2;
    })
    .then((result) => {
        console.log(result);
    });
```

Output:

```text
undefined
```

Bakit?

Dahil walang explicit return statement. Kaya `undefined` ang fulfillment value ng unang `.then()`.

## 5.4 Chaining Multiple Asynchronous Operations

```javascript
function getUser() {
    return Promise.resolve({
        id: 1,
        name: "Alex"
    });
}

function getOrders(userId) {
    return Promise.resolve([
        "Keyboard",
        "Mouse"
    ]);
}

getUser()
    .then((user) => {
        console.log("User:", user.name);

        return getOrders(user.id);
    })
    .then((orders) => {
        console.log("Orders:", orders);
    })
    .catch((error) => {
        console.log("Error:", error.message);
    });
```

Output:

```text
User: Alex
Orders: [ 'Keyboard', 'Mouse' ]
```

### Important Concept

Kapag nag-return ka ng Promise sa loob ng `.then()`, ang next `.then()` ay maghihintay sa Promise na iyon bago magpatuloy.

Ito ang dahilan kung bakit powerful ang Promise chaining.

---

# Lesson 06 — Async and Await

## 6.1 What is async?

Ang `async` ay keyword na ginagamit para magdeklara ng asynchronous function.

Ang isang `async` function ay laging nagre-return ng Promise.

Example:

```javascript
async function greet() {
    return "Hello Node.js!";
}

console.log(greet());
```

Output:

```text
Promise { 'Hello Node.js!' }
```

Bakit Promise ang output?

Dahil kahit ordinary string ang ni-return natin, automatically itong bina-wrap ng JavaScript bilang fulfilled Promise.

## 6.2 What is await?

Ang `await` ay keyword na ginagamit para hintayin ang settlement ng isang Promise sa loob ng async function.

Example:

```javascript
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data loaded!");
        }, 2000);
    });
}

async function displayData() {
    const result = await getData();

    console.log(result);
}

displayData();
```

Output after the timer:

```text
Data loaded!
```

### Explanation

```javascript
const result = await getData();
```

Ang `await` ay naghihintay sa Promise result bago gamitin ang value.

Hindi nito bina-block ang buong Node.js process. Sa halip, sinuspinde nito ang execution ng kasalukuyang async function habang hinihintay ang Promise.

## 6.3 Multiple Await Operations

```javascript
function firstTask() {
    return Promise.resolve("First task completed");
}

function secondTask() {
    return Promise.resolve("Second task completed");
}

async function runTasks() {
    const first = await firstTask();

    console.log(first);

    const second = await secondTask();

    console.log(second);
}

runTasks();
```

Output:

```text
First task completed
Second task completed
```

Sequential ang execution dahil hinihintay muna ng function ang unang Promise bago simulan ang pangalawa.

## 6.4 Async/Await vs Promise Chaining

Promise chaining:

```javascript
function getUser() {
    return Promise.resolve("Alex");
}

getUser()
    .then((user) => {
        console.log("User:", user);
    })
    .catch((error) => {
        console.log(error);
    });
```

Async/Await:

```javascript
async function displayUser() {
    try {
        const user = await getUser();

        console.log("User:", user);
    } catch (error) {
        console.log(error);
    }
}

displayUser();
```

Pareho silang gumagamit ng Promises.

Ang async/await ay syntax na nagpapadali sa pagbabasa at pagsulat ng asynchronous code.

---

# Lesson 07 — Try and Catch

## 7.1 What is try...catch?

Ang `try...catch` ay ginagamit para mag-handle ng errors nang hindi basta natitigil ang buong application dahil sa isang unhandled exception.

May dalawang parts:

- `try` — code na susubukan patakbuhin.
- `catch` — code na tatakbo kapag may nahuling error.

## 7.2 Basic try...catch

```javascript
try {
    const result = 10 / 0;

    console.log(result);

    throw new Error("Something went wrong!");
} catch (error) {
    console.log("Error:", error.message);
}
```

Output:

```text
Infinity
Error: Something went wrong!
```

### Explanation

```javascript
throw new Error("Something went wrong!");
```

Manually tayong nag-throw ng error.

Dahil nasa loob ito ng `try`, mahuhuli ito ng `catch`.

## 7.3 Handling Invalid JSON

```javascript
const jsonData = "{ invalid json }";

try {
    const data = JSON.parse(jsonData);

    console.log(data);
} catch (error) {
    console.log("Invalid JSON!");
    console.log(error.message);
}
```

Output:

```text
Invalid JSON!
```

Ang `JSON.parse()` ay nag-throw ng error kapag invalid ang JSON string.

## 7.4 Using finally

May optional na `finally` block na tumatakbo pagkatapos ng `try` at `catch`, whether may error o wala.

```javascript
try {
    console.log("Processing...");
} catch (error) {
    console.log("Error:", error.message);
} finally {
    console.log("Process finished.");
}
```

Output:

```text
Processing...
Process finished.
```

Example kapag may error:

```javascript
try {
    throw new Error("Failed!");
} catch (error) {
    console.log(error.message);
} finally {
    console.log("Cleanup completed.");
}
```

Output:

```text
Failed!
Cleanup completed.
```

---

# Lesson 08 — Error Handling in Async Functions

## 8.1 Why is Error Handling Important?

Sa backend development, hindi lahat ng asynchronous operations ay successful.

Possible problems:

- Hindi mahanap ang file.
- Hindi available ang database.
- May network problem.
- Invalid ang user input.
- May error sa external API.

Kaya kailangan nating mag-handle ng errors.

## 8.2 try...catch with async/await

```javascript
function getUser() {
    return new Promise((resolve, reject) => {
        const success = false;

        if (success) {
            resolve("User found!");
        } else {
            reject(new Error("User not found!"));
        }
    });
}

async function displayUser() {
    try {
        const user = await getUser();

        console.log(user);
    } catch (error) {
        console.log("Error:", error.message);
    }
}

displayUser();
```

Output:

```text
Error: User not found!
```

### Explanation

Kapag rejected ang Promise na hinihintay gamit ang `await`, magti-throw ito ng error sa async function.

Dahil nasa loob ng `try` ang `await`, mahuhuli ito ng `catch`.

## 8.3 Handling Errors Without try...catch

Puwede ring gumamit ng `.catch()` sa Promise na nire-return ng async function.

```javascript
async function getData() {
    throw new Error("Unable to get data!");
}

getData().catch((error) => {
    console.log("Error:", error.message);
});
```

Output:

```text
Error: Unable to get data!
```

## 8.4 Error Handling with fs/promises

Ito ang practical example sa Node.js.

```javascript
const fs = require("node:fs/promises");

async function readFile() {
    try {
        const data = await fs.readFile("message.txt", "utf8");

        console.log(data);
    } catch (error) {
        if (error.code === "ENOENT") {
            console.log("File does not exist!");
        } else {
            console.log("Unexpected error:", error.message);
        }
    }
}

readFile();
```

### Explanation

```javascript
if (error.code === "ENOENT")
```

Ang `ENOENT` ay common error code kapag hindi mahanap ang file o directory.

Puwede nating gamitin ang error code para malaman kung anong klaseng error ang nangyari.

## 8.5 Important: Unhandled Promise Rejections

Kapag may rejected Promise at walang code na nagha-handle nito, maaari itong magresulta sa unhandled rejection.

Example:

```javascript
async function loadData() {
    throw new Error("Failed to load data!");
}

loadData();
```

Walang `.catch()` at wala ring `try...catch` sa loob ng function.

Better:

```javascript
async function loadData() {
    throw new Error("Failed to load data!");
}

loadData().catch((error) => {
    console.log("Handled:", error.message);
});
```

**Best Practice:** Siguraduhing may error handling ang asynchronous operations na puwedeng mag-fail.

---

# Lesson 09 — Promise.all()

## 9.1 What is Promise.all()?

Ang `Promise.all()` ay ginagamit kapag gusto mong hintayin ang maraming Promises at makuha ang lahat ng successful results.

Magiging fulfilled ang `Promise.all()` kapag fulfilled na ang lahat ng Promises.

Pero kapag may isang Promise na na-reject, mare-reject din ang `Promise.all()`.

## 9.2 Basic Promise.all() Example

```javascript
const promise1 = Promise.resolve("Task 1");
const promise2 = Promise.resolve("Task 2");
const promise3 = Promise.resolve("Task 3");

Promise.all([
    promise1,
    promise2,
    promise3
])
.then((results) => {
    console.log(results);
})
.catch((error) => {
    console.log("Error:", error);
});
```

Output:

```text
[ 'Task 1', 'Task 2', 'Task 3' ]
```

## 9.3 Promise.all() with Async Operations

```javascript
function getUser() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("User data");
        }, 2000);
    });
}

function getProducts() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Product data");
        }, 1000);
    });
}

function getOrders() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Order data");
        }, 1500);
    });
}

async function loadDashboard() {
    try {
        const results = await Promise.all([
            getUser(),
            getProducts(),
            getOrders()
        ]);

        console.log(results);
    } catch (error) {
        console.log("Error:", error.message);
    }
}

loadDashboard();
```

Output after all tasks finish:

```text
[
    'User data',
    'Product data',
    'Order data'
]
```

### Explanation

```javascript
await Promise.all([
    getUser(),
    getProducts(),
    getOrders()
]);
```

Ipinapasa natin ang tatlong Promises sa `Promise.all()`.

Hindi kailangang hintayin matapos ang `getUser()` bago simulan ang `getProducts()` at `getOrders()`.

Kapag nagsimula na ang tatlong operations, hihintayin ng `Promise.all()` na matapos ang lahat.

## 9.4 Important: Result Order

Kahit alin ang maunang matapos, ang order ng results ay sumusunod sa order ng Promises sa array.

Example:

```javascript
const first = new Promise((resolve) => {
    setTimeout(() => resolve("First"), 3000);
});

const second = new Promise((resolve) => {
    setTimeout(() => resolve("Second"), 1000);
});

Promise.all([first, second]).then((results) => {
    console.log(results);
});
```

Output:

```text
[ 'First', 'Second' ]
```

Kahit nauna matapos ang `second`, hindi nagbago ang order ng results.

## 9.5 What Happens if One Promise Fails?

```javascript
const promise1 = Promise.resolve("Success 1");

const promise2 = Promise.reject(
    new Error("Task failed!")
);

const promise3 = Promise.resolve("Success 3");

Promise.all([
    promise1,
    promise2,
    promise3
])
.then((results) => {
    console.log(results);
})
.catch((error) => {
    console.log("Error:", error.message);
});
```

Output:

```text
Error: Task failed!
```

**Important:** Fail-fast ang `Promise.all()`. Kapag may rejected Promise, rejected din ang combined Promise. Hindi nito awtomatikong kinakansela ang ibang operations na nagsimula na.

---

# Lesson 10 — Promise.race()

## 10.1 What is Promise.race()?

Ang `Promise.race()` ay ginagamit para hintayin kung alin sa mga Promises ang unang mag-settle.

Ang unang mag-settle ay maaaring:

- Fulfilled
- Rejected

Ibig sabihin, hindi lang successful Promise ang puwedeng manalo.

## 10.2 Basic Promise.race() Example

```javascript
const promise1 = new Promise((resolve) => {
    setTimeout(() => {
        resolve("First promise finished!");
    }, 2000);
});

const promise2 = new Promise((resolve) => {
    setTimeout(() => {
        resolve("Second promise finished!");
    }, 1000);
});

Promise.race([
    promise1,
    promise2
])
.then((result) => {
    console.log(result);
})
.catch((error) => {
    console.log(error);
});
```

Output after around one second or later:

```text
Second promise finished!
```

### Explanation

- Ang `promise1` ay may timer na 2 seconds.
- Ang `promise2` ay may timer na 1 second.
- Mas maagang nag-settle ang `promise2`.
- Kaya ang result ng `Promise.race()` ay result ng `promise2`.

## 10.3 Promise.race() with Rejection

```javascript
const promise1 = new Promise((resolve) => {
    setTimeout(() => {
        resolve("Success!");
    }, 2000);
});

const promise2 = new Promise((resolve, reject) => {
    setTimeout(() => {
        reject(new Error("Failed!"));
    }, 1000);
});

Promise.race([
    promise1,
    promise2
])
.then((result) => {
    console.log(result);
})
.catch((error) => {
    console.log("Error:", error.message);
});
```

Output:

```text
Error: Failed!
```

Bakit?

Dahil ang unang nag-settle ay ang rejected Promise.

## 10.4 Promise.all() vs Promise.race()

| Promise.all() | Promise.race() |
|---|---|
| Hinihintay ang lahat na mag-fulfill | Hinihintay ang unang Promise na mag-settle |
| Returns all successful results | Returns the result of the first settled Promise |
| Mare-reject kapag may isang rejection | Mare-reject kapag ang unang nag-settle ay rejection |
| Useful kapag kailangan lahat ng results | Useful kapag kailangan ang unang result |

## 10.5 Important: Promise.race() Does Not Cancel Other Promises

Halimbawa, kung may tatlong operations at ang pangalawa ang unang natapos, ibabalik ng `Promise.race()` ang result ng pangalawa.

Pero hindi ibig sabihin na automatic na ititigil nito ang unang at pangatlong operations.

Tuloy pa rin ang mga iyon maliban kung may sarili kang cancellation mechanism.

---

# Practice Exercises

Subukan mong sagutan ang exercises bago pumunta sa final project.

## Exercise 01 — Synchronous vs Asynchronous

Predict the output:

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 1000);

console.log("C");
```

Requirements:

- Isulat muna ang expected output.
- Patakbuhin ang code.
- Ipaliwanag kung bakit ganoon ang order.

## Exercise 02 — Callback Function

Gumawa ng function na `calculate()`.

Requirements:

- Tumanggap ng dalawang numbers.
- Tumanggap ng callback.
- I-add ang dalawang numbers.
- Ibigay ang result sa callback.
- I-display ang result.

Expected output:

```text
Result: 30
```

## Exercise 03 — Callback Hell

Gumawa ng tatlong functions:

- `getUser()`
- `getOrders()`
- `getProducts()`

Requirements:

- Gumamit ng callbacks.
- I-execute ang functions nang sunod-sunod.
- I-display ang completion message.

Pagkatapos, isipin kung paano mo ito gagawing mas readable gamit ang Promises.

## Exercise 04 — Create a Promise

Gumawa ng Promise na:

- Magre-resolve kapag `success` ay `true`.
- Magre-reject kapag `success` ay `false`.
- Gumamit ng `.then()` para sa success.
- Gumamit ng `.catch()` para sa error.

## Exercise 05 — Promise Chaining

Starting value:

```javascript
Promise.resolve(10)
```

Requirements:

1. I-multiply sa `2`.
2. Dagdagan ng `5`.
3. I-divide sa `5`.
4. I-display ang final result.

Expected output:

```text
5
```

## Exercise 06 — Async/Await

Gumawa ng function na `getStudent()`.

Requirements:

- Magbalik ng Promise.
- Gumamit ng `setTimeout()` na may 2-second delay.
- I-resolve ang student object.
- Gumamit ng `async/await` para ipakita ang student information.

Expected output:

```text
Student: Alex
Course: Computer Science
```

## Exercise 07 — Error Handling

Gumawa ng Promise na nagre-reject gamit ang:

```javascript
new Error("Database connection failed!")
```

Requirements:

- Gumamit ng `async/await`.
- Gumamit ng `try...catch`.
- I-display ang error message.

## Exercise 08 — Promise.all()

Gumawa ng tatlong asynchronous functions:

- `getUser()`
- `getProducts()`
- `getOrders()`

Requirements:

- Gumamit ng magkakaibang timer delays.
- Patakbuhin gamit ang `Promise.all()`.
- I-display ang lahat ng results.

## Exercise 09 — Promise.race()

Gumawa ng dalawang Promises:

- First Promise: 3-second delay.
- Second Promise: 1-second delay.

Requirements:

- Gumamit ng `Promise.race()`.
- I-display ang unang result.
- Ipaliwanag kung bakit iyon ang nanalo.

---

# Final Project — Asynchronous Student Dashboard

## Project Goal

Gumawa ng simple Student Dashboard na gumagamit ng asynchronous operations.

Ang program ay maglo-load ng:

1. Student information.
2. Student grades.
3. Student subjects.

Gagamit tayo ng simulated asynchronous functions para mag-represent ng database operations.

## Project Structure

```text
async-student-dashboard/
│
└── app.js
```

## Step 01 — Create app.js

```javascript
function getStudent() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({
                id: 1,
                name: "Alex",
                course: "Computer Science"
            });
        }, 1000);
    });
}

function getGrades() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([90, 85, 95]);
        }, 1500);
    });
}

function getSubjects() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve([
                "JavaScript",
                "Node.js",
                "Database"
            ]);
        }, 2000);
    });
}

async function loadDashboard() {
    try {
        console.log("Loading student dashboard...");

        const [student, grades, subjects] = await Promise.all([
            getStudent(),
            getGrades(),
            getSubjects()
        ]);

        console.log("\nSTUDENT INFORMATION");
        console.log("ID:", student.id);
        console.log("Name:", student.name);
        console.log("Course:", student.course);

        console.log("\nSTUDENT GRADES");
        console.log(grades);

        console.log("\nSTUDENT SUBJECTS");
        console.log(subjects);

        console.log("\nDashboard loaded successfully!");

    } catch (error) {
        console.log("Dashboard Error:", error.message);
    }
}

loadDashboard();
```

## Step 02 — Run the Project

Sa terminal:

```bash
node app.js
```

Expected output:

```text
Loading student dashboard...

STUDENT INFORMATION
ID: 1
Name: Alex
Course: Computer Science

STUDENT GRADES
[ 90, 85, 95 ]

STUDENT SUBJECTS
[ 'JavaScript', 'Node.js', 'Database' ]

Dashboard loaded successfully!
```

## Step 03 — Understand the Code

### 1. Asynchronous Functions

```javascript
function getStudent() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve({
                id: 1,
                name: "Alex",
                course: "Computer Science"
            });
        }, 1000);
    });
}
```

Ginagaya natin ang isang asynchronous database operation.

Hindi totoong database connection ang ginagawa nito. Simulated operation lang gamit ang `setTimeout()`.

### 2. Promise.all()

```javascript
const [student, grades, subjects] = await Promise.all([
    getStudent(),
    getGrades(),
    getSubjects()
]);
```

Pinapatakbo natin ang tatlong asynchronous operations nang hindi kailangang hintayin ang bawat isa bago simulan ang kasunod.

Kapag lahat ay successful, makukuha natin ang results sa parehong order ng input Promises.

### 3. Destructuring

```javascript
const [student, grades, subjects] = results;
```

Ginagamit ang array destructuring para mas madaling ma-access ang bawat result.

### 4. Error Handling

```javascript
try {
    // Async operations
} catch (error) {
    console.log(error.message);
}
```

Kapag may rejected Promise sa `Promise.all()`, mahuhuli ito ng `catch`.

## Project Challenges

Kapag gumagana na ang basic project, idagdag ang following:

1. **Add Student Information** — Magdagdag ng student email at year level.
2. **Calculate Average Grade** — Kunin ang average ng grades.
3. **Promise.race()** — Gumawa ng simulated timeout para sa dashboard loading.
4. **Error Simulation** — Gumawa ng function na maaaring mag-reject.
5. **Separate Files** — Ilagay ang student, grades, at subjects functions sa magkakahiwalay na modules.

---

# Phase 06 — Summary Checklist

Pagkatapos ng phase na ito, dapat kaya mo nang:

- [ ] Ipaliwanag ang Synchronous at Asynchronous Programming.
- [ ] Gumawa at gumamit ng Callback Functions.
- [ ] Ipaliwanag ang Callback Hell.
- [ ] Gumawa ng Promises.
- [ ] Gamitin ang `resolve()` at `reject()`.
- [ ] Gamitin ang `.then()` at `.catch()`.
- [ ] Gumamit ng Promise Chaining.
- [ ] Gumamit ng `async` at `await`.
- [ ] Gumamit ng `try...catch`.
- [ ] Mag-handle ng errors sa async functions.
- [ ] Gumamit ng `Promise.all()`.
- [ ] Gumamit ng `Promise.race()`.
- [ ] Gumawa ng simple asynchronous application.

---

# Important Concepts to Remember

| Concept | Purpose |
|---|---|
| Callback | Function na ipinapasa sa ibang function |
| Callback Hell | Maraming nested callbacks |
| Promise | Kumakatawan sa future result ng asynchronous operation |
| `resolve()` | Nagfu-fulfill ng Promise |
| `reject()` | Nagre-reject ng Promise |
| `.then()` | Nagha-handle ng fulfilled Promise |
| `.catch()` | Nagha-handle ng rejected Promise |
| `async` | Nagde-declare ng async function |
| `await` | Naghihintay sa Promise sa loob ng async function |
| `try...catch` | Nagha-handle ng thrown errors |
| `Promise.all()` | Naghihintay sa lahat ng Promises na mag-fulfill |
| `Promise.race()` | Kinukuha ang unang Promise na mag-settle |

**Congratulations! Natapos mo na ang Phase 06 — Asynchronous Programming in Node.js.**



