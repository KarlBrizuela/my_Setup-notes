# Phase 14 – Asynchronous JavaScript

Ang **Asynchronous JavaScript** ay nagbibigay-daan sa JavaScript na mag-handle ng operations na nangangailangan ng oras nang hindi kailangang hintayin na matapos ang bawat task bago magpatuloy ang ibang code.

Examples:
- Fetching data from an API
- Loading information from a server
- Reading files
- Database requests through a backend
- Timers and scheduled operations

Sa phase na ito, matututunan natin ang Synchronous at Asynchronous execution, Call Stack, Event Loop, Promises, Promise Chaining, Async/Await, Fetch API, at REST APIs.

## Table of Contents

1. [Lesson 98 – Synchronous vs Asynchronous](#lesson-98--synchronous-vs-asynchronous)
2. [Lesson 99 – Call Stack](#lesson-99--call-stack)
3. [Lesson 100 – Event Loop](#lesson-100--event-loop)
4. [Lesson 101 – setTimeout and setInterval](#lesson-101--settimeout-and-setinterval)
5. [Lesson 102 – Promises](#lesson-102--promises)
6. [Lesson 103 – Promise Chaining](#lesson-103--promise-chaining)
7. [Lesson 104 – Async and Await](#lesson-104--async-and-await)
8. [Lesson 105 – Fetch API](#lesson-105--fetch-api)
9. [Lesson 106 – Working with REST APIs](#lesson-106--working-with-rest-apis)

---

## Lesson 98 – Synchronous vs Asynchronous

### Purpose

Ang **Synchronous** at **Asynchronous** ay dalawang paraan kung paano ine-execute ng JavaScript ang code.

- Synchronous – sunod-sunod na execution. Kailangan munang matapos ang current task bago magpatuloy sa susunod.
- Asynchronous – puwedeng magpatuloy ang ibang code habang naghihintay ng completion ang isang operation.

### 1. Synchronous Example

```javascript
console.log("First");

console.log("Second");

console.log("Third");
```

### Output

```text
First
Second
Third
```

### How It Works

1. I-execute muna ang first statement.
2. Pagkatapos nito, i-execute ang second statement.
3. Huling i-execute ang third statement.

Hindi lilipat sa next statement hangga't hindi natatapos ang current synchronous operation.

### 2. Asynchronous Example

```javascript
console.log("First");

setTimeout(function() {
  console.log("Second");
}, 2000);

console.log("Third");
```

### Output

```text
First
Third
Second
```

### How It Works

1. Ipi-print ang `"First"`.
2. I-schedule ng `setTimeout()` ang callback para tumakbo pagkatapos ng delay.
3. Magpapatuloy ang JavaScript sa next statement.
4. Ipi-print ang `"Third"`.
5. Kapag tapos na ang delay at available na ang event loop, tatakbo ang callback at ipi-print ang `"Second"`.

### Comparison

| Synchronous | Asynchronous |
|---|---|
| Executes in sequence | Allows other code to continue while waiting |
| Current task blocks the next statement | Waiting operations can complete later |
| Easier to follow in simple code | Useful for time-consuming operations |
| Example: normal calculations | Example: API requests |

**Important:** Hindi ibig sabihin na lahat ng asynchronous operations ay tumatakbo sa separate JavaScript thread. Sa browser, maraming operations ang tinutulungan ng browser APIs at event loop para ma-schedule ang kanilang callbacks.

---

## Lesson 99 – Call Stack

### Purpose

Ang **Call Stack** ay isang data structure na ginagamit ng JavaScript engine para subaybayan kung aling functions ang kasalukuyang ine-execute.

Gumagamit ito ng LIFO (Last In, First Out).

Ibig sabihin, ang huling function na pumasok sa stack ang unang matatanggal.

### Sample Code

```javascript
function first() {
  console.log("First function");
}

function second() {
  first();

  console.log("Second function");
}

function third() {
  second();

  console.log("Third function");
}

third();
```

### Output

```text
First function
Second function
Third function
```

### How It Works

Kapag tinawag ang `third()`:

1. Papasok ang `third()` sa Call Stack.
2. Tatawagin nito ang `second()`, kaya papasok din ang `second()`.
3. Tatawagin naman ng `second()` ang `first()`.
4. Tatapusin muna ang `first()`.
5. Pagkatapos, magpapatuloy ang `second()`.
6. Huling matatapos ang `third()`.

### Call Stack Visualization

```text
Step 1:
| third()  |
|__________|

Step 2:
| second() |
| third()  |
|__________|

Step 3:
| first()  |
| second() |
| third()  |
|__________|
```

Kapag natapos ang isang function, aalis ito sa Call Stack.

### Another Example

```javascript
function greet() {
  console.log("Hello!");
}

function start() {
  greet();
  console.log("Program started");
}

start();
```

### Important Concepts

| Concept | Description |
|---|---|
| Call Stack | Tracks currently executing functions |
| Push | Adds a function call to the stack |
| Pop | Removes a completed function call |
| LIFO | Last In, First Out |
| Stack Overflow | Nangyayari kapag sobra ang nested calls, halimbawa sa uncontrolled recursion |

**Important:** Ang Call Stack ay hindi katulad ng Event Loop. Ang Call Stack ang nagma-manage ng currently executing functions, habang ang Event Loop ang tumutulong mag-schedule ng asynchronous callbacks.

---

## Lesson 100 – Event Loop

### Purpose

Ang **Event Loop** ay bahagi ng JavaScript runtime na tumutulong mag-coordinate kung kailan puwedeng patakbuhin ang asynchronous callbacks.

Sinusubaybayan nito kung available na ang Call Stack at kung may callbacks na handa nang i-execute.

### Sample Code

```javascript
console.log("Start");

setTimeout(function() {
  console.log("Timeout callback");
}, 0);

Promise.resolve().then(function() {
  console.log("Promise callback");
});

console.log("End");
```

### Output

```text
Start
End
Promise callback
Timeout callback
```

### How It Works

1. Ipi-print ang `"Start"`.
2. I-schedule ng `setTimeout()` ang callback sa task queue.
3. Ang Promise callback naman ay ilalagay sa microtask queue.
4. Ipi-print ang `"End"`.
5. Kapag empty na ang Call Stack, ipoproseso muna ang microtasks.
6. Pagkatapos ng microtasks, saka maaaring patakbuhin ang ready timer callback.

### Main Parts of the Event Loop

| Component | Purpose |
|---|---|
| Call Stack | Executes JavaScript functions |
| Web APIs | Handles browser operations such as timers and network requests |
| Task Queue | Holds scheduled tasks such as timer callbacks |
| Microtask Queue | Holds Promise callbacks and other microtasks |
| Event Loop | Coordinates when queued work can run |

### Task Queue vs Microtask Queue

**Task Queue example:**

```javascript
setTimeout(() => {
  console.log("Task Queue");
}, 0);
```

**Microtask Queue example:**

```javascript
Promise.resolve().then(() => {
  console.log("Microtask Queue");
});
```

Kapag parehong ready ang microtask at task, karaniwang inuuna ng browser ang microtasks bago ang susunod na task.

**Important:** Ang `setTimeout(..., 0)` ay hindi nangangahulugang tatakbo agad ang callback. Ibig sabihin lang nito ay puwede na itong i-schedule pagkatapos ng minimum delay at kapag available na ang execution environment.

---

## Lesson 101 – setTimeout and setInterval

### Purpose

Ang `setTimeout()` at `setInterval()` ay timer functions na ginagamit para mag-schedule ng JavaScript callbacks.

Pareho silang asynchronous, pero magkaiba ang behavior.

### 1. setTimeout()

Isang beses lang nitong pinapatakbo ang callback pagkatapos ng specified delay.

```javascript
console.log("Start");

setTimeout(function() {
  console.log("Hello after 2 seconds");
}, 2000);

console.log("End");
```

### Output

```text
Start
End
Hello after 2 seconds
```

### 2. setInterval()

Paulit-ulit nitong pinapatakbo ang callback base sa specified interval.

```javascript
let count = 1;

const timer = setInterval(function() {
  console.log(count);

  count++;

  if (count > 5) {
    clearInterval(timer);
  }
}, 1000);
```

### Output

```text
1
2
3
4
5
```

### 3. clearTimeout()

Ginagamit para i-cancel ang scheduled timeout bago ito mag-execute.

```javascript
const timer = setTimeout(function() {
  console.log("This will not appear");
}, 3000);

clearTimeout(timer);
```

### 4. clearInterval()

Ginagamit para ihinto ang repeating interval.

```javascript
let count = 0;

const timer = setInterval(function() {
  count++;

  console.log(count);

  if (count === 3) {
    clearInterval(timer);
  }
}, 1000);
```

### Comparison

| Function | Purpose |
|---|---|
| `setTimeout()` | Runs once after a delay |
| `setInterval()` | Runs repeatedly |
| `clearTimeout()` | Cancels a timeout |
| `clearInterval()` | Stops an interval |

**Important:** Ang timers ay hindi guaranteed na eksaktong tatakbo sa specified milliseconds. Maaari silang ma-delay dahil sa browser workload at event loop scheduling.

---

## Lesson 102 – Promises

### Purpose

Ang **Promise** ay isang JavaScript object na kumakatawan sa resulta ng isang asynchronous operation na maaaring makumpleto ngayon o sa hinaharap.

Halimbawa:
- Pagkuha ng data mula sa server.
- Pag-save ng information.
- Pag-upload ng file.
- Pag-process ng asynchronous task.

May tatlong Promise states:

| State | Description |
|---|---|
| Pending | Hindi pa completed ang operation |
| Fulfilled | Successful ang operation |
| Rejected | Nag-fail ang operation |

### Sample Code

```javascript
const myPromise = new Promise(function(resolve, reject) {
  const success = true;

  if (success) {
    resolve("Operation successful!");
  } else {
    reject("Operation failed!");
  }
});

myPromise
  .then(function(result) {
    console.log(result);
  })
  .catch(function(error) {
    console.log(error);
  });
```

### How It Works

1. Gumawa tayo ng Promise gamit ang `new Promise()`.
2. May dalawang functions na ibinibigay sa executor: `resolve` at `reject`.
3. Kapag successful ang operation, tatawagin ang `resolve()`.
4. Kapag nag-fail, tatawagin ang `reject()`.
5. Ang `.then()` ang humahawak sa successful result.
6. Ang `.catch()` ang humahawak sa rejected result.

### Important Parts

| Code | Purpose |
|---|---|
| `new Promise()` | Creates a Promise |
| `resolve()` | Fulfills the Promise |
| `reject()` | Rejects the Promise |
| `.then()` | Handles fulfillment |
| `.catch()` | Handles rejection |
| `.finally()` | Runs after settlement, whether fulfilled or rejected |

### Example – Promise with Delay

```javascript
function getData() {
  return new Promise(function(resolve, reject) {
    setTimeout(function() {
      resolve("Data received!");
    }, 2000);
  });
}

getData().then(function(result) {
  console.log(result);
});
```

Pagkatapos ng delay, magre-resolve ang Promise at ipapakita ang result.

**Important:** Hindi lahat ng Promise ay kailangang ikaw mismo ang gumawa gamit ang `new Promise()`. Maraming built-in JavaScript at browser APIs, tulad ng `fetch()`, ang nagre-return na ng Promise.

---

## Lesson 103 – Promise Chaining

### Purpose

Ang **Promise Chaining** ay technique kung saan pinagdurugtong ang multiple `.then()` calls para magsagawa ng asynchronous operations nang sunod-sunod.

Useful ito kapag kailangan munang matapos ang isang operation bago simulan ang susunod.

### Sample Code

```javascript
function getUser() {
  return Promise.resolve({
    id: 1,
    name: "Karl"
  });
}

getUser()
  .then(function(user) {
    console.log(user.name);

    return user.id;
  })
  .then(function(userId) {
    console.log("User ID:", userId);

    return "User data loaded!";
  })
  .then(function(message) {
    console.log(message);
  })
  .catch(function(error) {
    console.log("Error:", error);
  });
```

### Output

```text
Karl
User ID: 1
User data loaded!
```

### How It Works

1. Tatawagin ang `getUser()`.
2. Magre-return ito ng resolved Promise.
3. Tatanggapin ng unang `.then()` ang user object.
4. Magre-return ito ng `user.id`.
5. Tatanggapin ng second `.then()` ang returned value.
6. Magpapatuloy ang chain hanggang sa huling `.then()`.

### Why Return Is Important

Tingnan ang example:

```javascript
Promise.resolve(10)
  .then(function(number) {
    return number * 2;
  })
  .then(function(result) {
    console.log(result);
  });
```

Output:

```text
20
```

Ang returned value ng unang `.then()` ay nagiging value na matatanggap ng susunod na `.then()`.

### Error Handling in Promise Chains

```javascript
Promise.reject("Something went wrong!")
  .then(function(result) {
    console.log(result);
  })
  .catch(function(error) {
    console.log(error);
  });
```

Kapag may rejection, puwedeng saluhin ito ng `.catch()` sa chain.

**Important:** Kung hindi ka mag-`return` ng value sa loob ng `.then()`, magiging `undefined` ang value na matatanggap ng susunod na `.then()`, maliban kung may ibang Promise na ibinalik.

---

## Lesson 104 – Async and Await

### Purpose

Ang `async` at `await` ay modern JavaScript syntax na ginagamit para mas madaling magsulat at magbasa ng asynchronous code.

- `async` – ginagamit para gawing asynchronous function ang isang function. Palagi itong nagre-return ng Promise.
- `await` – ginagamit para hintayin ang settlement ng Promise bago magpatuloy sa loob ng async function.

### Sample Code

```javascript
function getData() {
  return new Promise(function(resolve) {
    setTimeout(function() {
      resolve("Data received!");
    }, 2000);
  });
}

async function displayData() {
  const result = await getData();

  console.log(result);
}

displayData();
```

### How It Works

1. Ang `getData()` ay nagre-return ng Promise.
2. Ginagamit ang `async` sa `displayData()`.
3. Ang `await` ay naghihintay sa Promise result.
4. Kapag fulfilled na, ilalagay ang result sa `result` variable.
5. Ipi-print ang data.

### Async Function Always Returns a Promise

```javascript
async function greet() {
  return "Hello, Karl!";
}

greet().then(function(message) {
  console.log(message);
});
```

Output:

```text
Hello, Karl!
```

Kahit ordinary string ang nire-return ng `greet()`, awtomatiko itong naka-wrap sa fulfilled Promise.

### Error Handling with try/catch

```javascript
async function getUser() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users/1");

    const user = await response.json();

    console.log(user);
  } catch (error) {
    console.log("Error:", error.message);
  }
}

getUser();
```

### How It Works

- `try` – naglalaman ng code na maaaring magkaroon ng error.
- `await fetch()` – naghihintay sa network request.
- `await response.json()` – naghihintay sa pag-convert ng response body into JSON.
- `catch` – humahawak ng rejected Promise o ibang thrown error sa try block.

### Promise Chaining vs Async/Await

| Promise Chaining | Async/Await |
|---|---|
| Uses `.then()` | Uses `await` |
| Uses `.catch()` | Commonly uses `try...catch` |
| Can become nested or long chains | Often easier to read step by step |
| Returns Promises | Async functions always return Promises |

**Important:** Ang `await` ay hindi nagba-block sa buong browser. Sinususpinde lamang nito ang execution ng current async function habang hinihintay ang Promise.

---

## Lesson 105 – Fetch API

### Purpose

Ang **Fetch API** ay built-in browser API na ginagamit para gumawa ng HTTP requests sa server o external APIs.

Common uses:
- Pagkuha ng user information.
- Pag-load ng products.
- Pag-submit ng forms.
- Pagkuha ng posts o comments.
- Pagpapadala ng data sa backend.

### Sample Code – GET Request

```javascript
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.log("Request failed:", error.message);
  }
}

getUsers();
```

### How It Works

1. Tinatawag ang `fetch()` at ibinibigay ang API URL.
2. Nagpapadala ito ng HTTP request.
3. Ibinabalik nito ang Promise na may `Response` object.
4. Ginagamit ang `response.json()` para basahin at i-parse ang JSON response body.
5. Ipinapakita ang users sa console.

### Important: Check response.ok

Hindi automatic na papasok sa `catch` ang HTTP errors tulad ng `404 Not Found` o `500 Internal Server Error`.

Kailangan mong i-check ang `response.ok`.

```javascript
async function getUsers() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users"
    );

    if (!response.ok) {
      throw new Error("HTTP Error: " + response.status);
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.log(error.message);
  }
}

getUsers();
```

### Fetch API – POST Request

Ginagamit ang POST para magpadala ng bagong data sa server.

```javascript
async function createUser() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/users",
      {
        method: "POST",
        headers: {
          "Content-Type": "application/json"
        },
        body: JSON.stringify({
          name: "Karl",
          email: "karl@example.com"
        })
      }
    );

    if (!response.ok) {
      throw new Error("Failed to create user");
    }

    const data = await response.json();

    console.log(data);
  } catch (error) {
    console.log(error.message);
  }
}

createUser();
```

### Common HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create or submit data |
| PUT | Replace an existing resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |

### Important Fetch Options

| Option | Purpose |
|---|---|
| `method` | HTTP method |
| `headers` | Request headers |
| `body` | Data sent to the server |
| `credentials` | Controls sending credentials such as cookies |
| `signal` | Allows request cancellation using AbortController |

**Important:** Ang Fetch API ay hindi automatic na nagko-convert ng JavaScript object into JSON. Kailangan mong gumamit ng `JSON.stringify()` kapag JSON ang ipapadala sa request body.

---

## Lesson 106 – Working with REST APIs

### Purpose

Ang **REST API (Representational State Transfer API)** ay isang common architectural style para sa communication ng client at server gamit ang HTTP.

Halimbawa, ang frontend application ay maaaring humingi ng user data mula sa backend API.

### Example API Workflow

```text
Frontend (JavaScript)
        |
        | HTTP Request
        v
Backend REST API
        |
        | Process Request
        v
Database
        |
        | Return Data
        v
Backend REST API
        |
        | HTTP Response (JSON)
        v
Frontend (JavaScript)
```

### Sample REST API Endpoints

Halimbawa, mayroon tayong user management API:

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/users` | Get all users |
| GET | `/api/users/1` | Get one user |
| POST | `/api/users` | Create a user |
| PUT | `/api/users/1` | Replace a user |
| PATCH | `/api/users/1` | Update part of a user |
| DELETE | `/api/users/1` | Delete a user |

### Sample Code – GET All Users

```javascript
async function getUsers() {
  try {
    const response = await fetch("/api/users");

    if (!response.ok) {
      throw new Error("Failed to fetch users");
    }

    const users = await response.json();

    console.log(users);
  } catch (error) {
    console.log(error.message);
  }
}

getUsers();
```

### Sample Code – Display API Data in HTML

```html
<div id="userList"></div>

<script>
  const userList = document.getElementById("userList");

  async function getUsers() {
    try {
      const response = await fetch(
        "https://jsonplaceholder.typicode.com/users"
      );

      if (!response.ok) {
        throw new Error("Failed to load users");
      }

      const users = await response.json();

      users.forEach(function(user) {
        const paragraph = document.createElement("p");

        paragraph.textContent = user.name;

        userList.appendChild(paragraph);
      });

    } catch (error) {
      userList.textContent = error.message;
    }
  }

  getUsers();
</script>
```

### How It Works

1. Kinukuha natin ang `userList` container sa HTML.
2. Gumagawa tayo ng asynchronous function.
3. Nagpapadala tayo ng GET request sa API.
4. Kino-convert ang response into JavaScript data.
5. Ginagamit ang `forEach()` para i-loop ang users.
6. Gumagawa ng paragraph element para sa bawat user.
7. Ipinapasok ang pangalan sa webpage gamit ang `textContent`.

### Sample Code – DELETE Request

```javascript
async function deleteUser(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`, {
      method: "DELETE"
    });

    if (!response.ok) {
      throw new Error("Failed to delete user");
    }

    console.log("User deleted successfully!");

  } catch (error) {
    console.log(error.message);
  }
}

deleteUser(1);
```

### HTTP Status Codes

| Status Code | Meaning |
|---|---|
| `200 OK` | Request successful |
| `201 Created` | Resource successfully created |
| `204 No Content` | Successful request with no response body |
| `400 Bad Request` | Invalid request |
| `401 Unauthorized` | Authentication required or invalid |
| `403 Forbidden` | Access not allowed |
| `404 Not Found` | Resource not found |
| `500 Internal Server Error` | Server encountered an error |

### REST API Best Practices

- Gumamit ng appropriate HTTP methods.
- Gumamit ng meaningful endpoint names.
- I-validate ang incoming data sa backend.
- Gumamit ng proper HTTP status codes.
- Mag-handle ng network at server errors.
- Huwag mag-expose ng sensitive credentials sa frontend.
- Gumamit ng authentication at authorization kapag kailangan.

**Important:** Ang frontend JavaScript ang client na nagpapadala ng requests. Ang backend naman ang nagpo-process ng requests, nag-a-apply ng business rules, nakikipag-communicate sa database, at nagbabalik ng response.

---

## Phase 14 Summary

| Lesson | Topic | Main Purpose |
|---|---|---|
| 98 | Synchronous vs Asynchronous | Understand code execution behavior |
| 99 | Call Stack | Understand function execution order |
| 100 | Event Loop | Understand asynchronous scheduling |
| 101 | setTimeout and setInterval | Schedule delayed and repeated tasks |
| 102 | Promises | Handle asynchronous results |
| 103 | Promise Chaining | Connect asynchronous operations |
| 104 | Async and Await | Write readable asynchronous code |
| 105 | Fetch API | Send HTTP requests |
| 106 | Working with REST APIs | Communicate with backend services |

## Key Takeaways

- Ang Synchronous code ay sunod-sunod na ine-execute.
- Ang Asynchronous code ay nagbibigay-daan para magpatuloy ang ibang tasks habang naghihintay ng operation.
- Ang Call Stack ang nagta-track ng currently executing functions.
- Ang Event Loop ang tumutulong mag-schedule ng asynchronous callbacks.
- Ang Promises ay kumakatawan sa future result ng asynchronous operations.
- Ang `.then()` ay humahawak ng fulfilled Promise.
- Ang `.catch()` ay humahawak ng rejected Promise.
- Ang Promise Chaining ay ginagamit para pagsunod-sunurin ang asynchronous operations.
- Ang `async` at `await` ay nagpapadali sa pagsusulat ng asynchronous code.
- Ang Fetch API ay ginagamit para gumawa ng HTTP requests.
- Ang REST APIs ay nagbibigay ng standardized way para makipag-communicate ang frontend at backend.
- Dapat laging i-check ang `response.ok` dahil hindi automatic na nagre-reject ang Fetch API sa HTTP error status codes.
- Mahalaga ang error handling at backend validation sa real-world applications.



