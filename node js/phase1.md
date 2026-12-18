# NODE.JS ROADMAP
# PHASE 01 — INTRODUCTION TO NODE.JS

**Level:** Beginner    
**Goal:** Maintindihan kung ano ang Node.js, paano ito gumagana, at paano mag-run ng JavaScript outside the browser.

---

# TABLE OF CONTENTS

1. [Lesson 01 — What is Node.js?](#lesson-01--what-is-nodejs)
2. [Lesson 02 — History and Purpose of Node.js](#lesson-02--history-and-purpose-of-nodejs)
3. [Lesson 03 — Node.js vs JavaScript](#lesson-03--nodejs-vs-javascript)
4. [Lesson 04 — Node.js vs Browser Environment](#lesson-04--nodejs-vs-browser-environment)
5. [Lesson 05 — Installing Node.js](#lesson-05--installing-nodejs)
6. [Lesson 06 — Installing and Using VS Code](#lesson-06--installing-and-using-vs-code)
7. [Lesson 07 — Running Your First Node.js Program](#lesson-07--running-your-first-nodejs-program)
8. [Lesson 08 — Understanding the Node.js Runtime](#lesson-08--understanding-the-nodejs-runtime)

---

# LESSON 01 — WHAT IS NODE.JS?

## 1.1 What is Node.js?

Ang **Node.js** ay isang JavaScript runtime environment na nagbibigay-daan para makapag-run tayo ng JavaScript outside the web browser.

Normally, kapag naririnig natin ang JavaScript, iniisip natin na ginagamit lang ito para sa websites.

For example:

- Button click events.
- Form validation.
- Website animations.
- Updating website content.
- Interactive user interfaces.

Pero paano kung gusto nating gamitin ang JavaScript para gumawa ng:

- Backend applications.
- REST APIs.
- Web servers.
- File management systems.
- Real-time applications.
- Command-line tools.

Dito pumapasok ang Node.js.

With Node.js, puwede nating gamitin ang JavaScript para gumawa ng backend applications.

### Simple Definition

**Node.js = JavaScript Runtime Environment**

Meaning, ito ang environment na nagbibigay ng capability para patakbuhin ang JavaScript code outside the browser.

## 1.2 What is a Runtime Environment?

Bago natin maintindihan ang Node.js, kailangan muna nating maintindihan ang runtime environment.

Ang runtime environment ay environment kung saan ine-execute o pinapatakbo ang isang program.

For example:

Kapag gumawa ka ng JavaScript code:

```javascript
console.log("Hello World");
```

Kailangan mo ng environment na magpapatakbo sa code na ito.

Puwedeng browser ang gamitin mo, tulad ng:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge

Puwede ring Node.js.

Pareho nilang kayang mag-execute ng JavaScript, pero magkaiba ang capabilities nila.

## 1.3 What Can Node.js Do?

Ito ang ilan sa mga applications na puwede mong gawin gamit ang Node.js.

### A. Backend Development

Puwede kang gumawa ng backend logic para sa isang application.

Example:

```javascript
console.log("Backend Server Running");
```

Sa future lessons, gagamit tayo ng Node.js para gumawa ng actual server.

### B. REST API Development

Puwede kang gumawa ng API na ginagamit ng frontend para makakuha o makapag-send ng data.

Example scenario:

May login page ka.

Kapag nag-login ang user:

1. Ise-send ng frontend ang username at password.
2. Tatanggapin ng backend ang request.
3. Iche-check ng backend ang credentials.
4. Magbabalik ang backend ng response.

Node.js can handle this backend process.

### C. File System Operations

Puwede kang gumawa, magbasa, mag-update, at mag-delete ng files.

Example:

```javascript
const fs = require("fs");

fs.writeFileSync("sample.txt", "Hello from Node.js!");
```

Explanation:

- `const` — ginagamit para mag-declare ng variable na hindi ire-reassign.
- `fs` — variable na naglalaman ng File System module.
- `require("fs")` — naglo-load ng built-in Node.js module.
- `writeFileSync()` — nagsusulat ng content sa isang file.
- `"sample.txt"` — pangalan ng file.
- `"Hello from Node.js!"` — content na ilalagay sa file.

Note: Huwag muna mag-alala kung hindi mo pa naiintindihan lahat ng syntax. Pag-aaralan natin ang modules sa future phases.

### D. Real-Time Applications

Puwede kang gumawa ng applications na nangangailangan ng real-time communication.

Examples:

- Chat applications.
- Live notifications.
- Collaborative applications.
- Real-time dashboards.

## 1.4 Is Node.js a Programming Language?

**No. Node.js is NOT a programming language.**

Ang programming language na ginagamit natin ay JavaScript.

Ang Node.js naman ang runtime environment na ginagamit para patakbuhin ang JavaScript outside the browser.

Tandaan:

| Technology | Purpose |
|---|---|
| JavaScript | Programming language |
| Node.js | JavaScript runtime |
| VS Code | Code editor |
| npm | Package manager |

## 1.5 Important Terms

| Term | Meaning |
|---|---|
| JavaScript | Programming language |
| Runtime | Environment kung saan tumatakbo ang code |
| Node.js | Runtime para sa JavaScript |
| Backend | Part ng application na nagha-handle ng server-side logic |
| Server | System na tumatanggap at nagpo-process ng requests |
| API | Interface na ginagamit para mag-communicate ang applications |

## LESSON 01 SUMMARY

- Node.js is a JavaScript runtime environment.
- It allows JavaScript to run outside the browser.
- Node.js is commonly used for backend development.
- Node.js is not a programming language.
- JavaScript is the programming language.

### LESSON 01 EXERCISE

Sagutin gamit ang sarili mong understanding.

1. What is Node.js?
2. Is Node.js a programming language? Why?
3. What is a runtime environment?
4. Give three examples of applications that can be developed using Node.js.
5. What is the difference between JavaScript and Node.js?

---

# LESSON 02 — HISTORY AND PURPOSE OF NODE.JS

## 2.1 History of Node.js

Ang Node.js ay unang ginawa ni **Ryan Dahl** noong 2009.

Bago ang Node.js, ang JavaScript ay mostly ginagamit sa browser.

Ang idea ni Ryan Dahl ay magkaroon ng paraan para magamit ang JavaScript sa server-side development.

Isa sa mga naging inspiration sa development nito ay ang pangangailangan para sa efficient handling ng maraming concurrent connections.

## 2.2 Why Was Node.js Created?

Para maintindihan natin kung bakit ginawa ang Node.js, kailangan nating maintindihan ang problemang gusto nitong solusyunan.

Imagine na mayroon kang web server.

May 1,000 users na sabay-sabay nagre-request ng data.

Gusto nating ma-handle ng server ang requests nang efficiently.

Traditional blocking operations can cause a program to wait for one operation to finish before continuing.

Node.js uses an event-driven, non-blocking I/O model.

Meaning, maraming I/O operations ang puwedeng i-handle nang hindi kinakailangang hintayin matapos ang bawat operation bago magpatuloy sa ibang work.

## 2.3 What is I/O?

Ang I/O ay nangangahulugang Input/Output.

Ito ang communication ng application sa external resources.

Examples:

- Reading files.
- Writing files.
- Database operations.
- Network requests.
- Receiving HTTP requests.

Example:

```javascript
console.log("Start");

const fs = require("fs");

fs.readFile("sample.txt", "utf8", (error, data) => {
    if (error) {
        console.log(error);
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
[Content ng sample.txt]
```

Bakit ganito ang output?

Dahil asynchronous ang `readFile()`.

Habang binabasa ang file, puwedeng magpatuloy ang ibang JavaScript code.

Huwag muna mag-alala sa callback. Pag-aaralan natin nang mas malalim ang asynchronous JavaScript sa future phase.

## 2.4 What is Event-Driven Architecture?

Ang event-driven architecture ay programming approach kung saan ang execution ng certain operations ay triggered by events.

Examples ng events:

- User clicks a button.
- Server receives a request.
- File reading finishes.
- Timer expires.
- Data arrives from a network.

Sa Node.js, malaking bahagi ng architecture nito ang event-driven programming.

Simple example:

```javascript
const EventEmitter = require("events");

const eventEmitter = new EventEmitter();

eventEmitter.on("greet", () => {
    console.log("Hello! Welcome to Node.js.");
});

eventEmitter.emit("greet");
```

Output:

```text
Hello! Welcome to Node.js.
```

Explanation:

- `EventEmitter` — built-in Node.js class for working with events.
- `new EventEmitter()` — gumagawa ng event emitter instance.
- `.on()` — nagre-register ng event listener.
- `.emit()` — nagti-trigger ng event.

## 2.5 Why Is Node.js Popular?

Some reasons:

1. JavaScript can be used for frontend and backend.
2. It has a large package ecosystem through npm.
3. It supports asynchronous and non-blocking I/O.
4. It is useful for building APIs and network applications.
5. It has a large developer community.

## LESSON 02 SUMMARY

- Node.js was created by Ryan Dahl in 2009.
- It was created to enable JavaScript outside the browser.
- It uses an event-driven architecture.
- It supports non-blocking I/O.
- It is commonly used for backend applications.

### LESSON 02 EXERCISE

1. Who created Node.js?
2. When was Node.js introduced?
3. Why was Node.js created?
4. What does I/O mean?
5. What is event-driven architecture?
6. What is the difference between blocking and non-blocking operations?

---

# LESSON 03 — NODE.JS VS JAVASCRIPT

## 3.1 Understanding the Difference

Common beginner mistake:

Iniisip ng iba na ang JavaScript at Node.js ay dalawang magkaibang programming languages.

But that's incorrect.

**JavaScript is the language. Node.js is the runtime.**

Think of it this way:

Ang JavaScript ang language na sinusulat mo.

Ang Node.js naman ang environment na ginagamit para patakbuhin ang JavaScript code mo outside the browser.

## 3.2 JavaScript

JavaScript is a programming language.

It is commonly used for:

- Frontend development.
- Website interactions.
- DOM manipulation.
- Form validation.
- Dynamic web content.

Example:

```javascript
let name = "Karl";

console.log("Hello " + name);
```

Output:

```text
Hello Karl
```

This JavaScript code can run in a browser console or Node.js.

## 3.3 Node.js

Node.js allows us to use JavaScript for server-side and other non-browser applications.

Example:

```javascript
const os = require("os");

console.log(os.platform());
console.log(os.arch());
```

Output depends on your operating system.

Explanation:

- `os` — built-in Node.js module.
- `require("os")` — imports the operating system module.
- `os.platform()` — returns the operating system platform.
- `os.arch()` — returns the operating system architecture.

This code requires a Node.js environment because it uses the built-in `os` module.

## 3.4 Comparison

| JavaScript | Node.js |
|---|---|
| Programming language | Runtime environment |
| Defines syntax and language features | Executes JavaScript outside browser |
| Used in browsers | Used for backend and other applications |
| Can manipulate the DOM in browsers | Does not provide the browser DOM by default |
| Has browser APIs when running in browsers | Has Node.js APIs such as File System |
| Can run with Node.js | Uses JavaScript |

## 3.5 Can JavaScript Run Without Node.js?

Yes!

JavaScript existed before Node.js.

You can run JavaScript using browsers such as Chrome, Firefox, and Edge.

Node.js was created later to allow JavaScript to run outside the browser.

## 3.6 Can Node.js Run Without JavaScript?

No, not in the usual sense of Node.js development.

Node.js is designed as a runtime for JavaScript.

## LESSON 03 SUMMARY

- JavaScript is a programming language.
- Node.js is a runtime environment.
- JavaScript can run in browsers.
- Node.js can execute JavaScript outside browsers.
- Node.js provides additional APIs that are not available in the browser environment by default.

### LESSON 03 EXERCISE

1. What is the main difference between JavaScript and Node.js?
2. Can JavaScript run without Node.js?
3. Give three examples of JavaScript use cases.
4. Give three examples of Node.js use cases.
5. Why is it incorrect to call Node.js a programming language?

---

# LESSON 04 — NODE.JS VS BROWSER ENVIRONMENT

## 4.1 What is a Browser Environment?

Ang browser environment ay environment kung saan tumatakbo ang JavaScript sa loob ng web browser.

Examples:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

Kapag nag-open ka ng website, puwedeng mag-execute ng JavaScript ang browser.

For example:

```javascript
console.log("Hello from Browser");
```

## 4.2 What Can JavaScript Access in a Browser?

Ang browser ay may sariling APIs.

Examples:

### A. window

Ang `window` ay global object sa browser environment.

```javascript
console.log(window);
```

### B. document

Ang `document` ay ginagamit para makipag-interact sa HTML page.

```javascript
console.log(document.title);
```

### C. alert()

Used to display a browser alert dialog.

```javascript
alert("Hello User!");
```

### D. localStorage

Used to store data in the browser.

```javascript
localStorage.setItem("username", "Karl");

console.log(localStorage.getItem("username"));
```

## 4.3 What Can Node.js Access?

Node.js has its own built-in APIs.

Examples:

### A. process

Provides information about the current Node.js process.

```javascript
console.log(process.version);
```

### B. os

Provides operating system information.

```javascript
const os = require("os");

console.log(os.platform());
```

### C. fs

Used for file system operations.

```javascript
const fs = require("fs");

fs.writeFileSync("hello.txt", "Hello Node.js");
```

### D. path

Used for working with file and directory paths.

```javascript
const path = require("path");

console.log(path.join("folder", "file.txt"));
```

## 4.4 Comparison

| Feature | Browser | Node.js |
|---|---|---|
| JavaScript execution | Yes | Yes |
| window object | Yes | No |
| document object | Yes | No |
| DOM manipulation | Yes | No built-in browser DOM |
| File System API | Browser-managed file access | Node.js filesystem APIs |
| process object | No Node.js process object | Yes |
| os module | No | Yes |
| Backend development | Not directly as a server runtime | Yes |

Important:

Hindi ibig sabihin na walang file access ang browser.

May browser APIs for files, pero limited at controlled ito for security.

## 4.5 Important Concept: Global Objects

Ang global object ay object na nagbibigay ng access sa certain variables and functions without explicitly importing them.

Sa browser, ang global object ay commonly `window`.

Sa Node.js, ang global object ay `global`.

Example:

Browser:

```javascript
console.log(window);
```

Node.js:

```javascript
console.log(global);
```

Modern JavaScript also provides `globalThis`, which refers to the global object in different JavaScript environments.

```javascript
console.log(globalThis);
```

## LESSON 04 SUMMARY

- Browser and Node.js are different JavaScript environments.
- Browser provides APIs such as `window` and `document`.
- Node.js provides APIs such as `process`, `fs`, and `os`.
- Browser JavaScript is commonly used for frontend development.
- Node.js is commonly used for backend development.

### LESSON 04 EXERCISE

Classify kung Browser or Node.js ang API.

1. `window`
2. `document`
3. `process`
4. `fs`
5. `localStorage`
6. `os`
7. `alert()`
8. `path`

---

# LESSON 05 — INSTALLING NODE.JS

## 5.1 Why Do We Need to Install Node.js?

Para makapag-run tayo ng JavaScript outside the browser, kailangan nating magkaroon ng Node.js runtime.

Hindi sapat ang VS Code lang.

Remember:

- VS Code = Code editor.
- Node.js = Runtime environment.

## 5.2 Download Node.js

Official website:

https://nodejs.org/

May dalawang commonly available release options:

### LTS (Long-Term Support)

Recommended para sa beginners and most production projects.

It provides a supported and stable release line.

### Current

Contains newer features and updates.

For beginners, recommended gamitin ang LTS version.

## 5.3 Installation Steps (Windows)

1. Open https://nodejs.org/
2. Download the LTS installer for Windows.
3. Open the downloaded installer.
4. Click Next.
5. Accept the license agreement.
6. Choose the installation location.
7. Make sure Node.js runtime and npm are included.
8. Continue the installation.
9. Click Install.
10. Wait until installation finishes.

Note: Panatilihing enabled ang default PATH configuration para magamit natin ang `node` at `npm` commands sa terminal.

## 5.4 Verify Node.js Installation

After installation, open Command Prompt or VS Code terminal.

Type:

```bash
node -v
```

Example output:

```text
v22.x.x
```

Your actual version may be different.

This command checks the installed Node.js version.

Next:

```bash
npm -v
```

This checks the installed npm version.

## 5.5 What is npm?

npm stands for **Node Package Manager**.

It is commonly used to:

- Install packages.
- Manage project dependencies.
- Run project scripts.
- Publish JavaScript packages.

Example:

```bash
npm install express
```

This installs the Express package in your project.

Don't worry about Express yet. Pag-aaralan natin ito sa backend development phases.

## 5.6 What If node Is Not Recognized?

Example error:

```text
'node' is not recognized as an internal or external command
```

Possible reasons:

1. Hindi successful ang Node.js installation.
2. Hindi properly configured ang PATH.
3. Hindi pa na-restart ang terminal.
4. Kailangan i-restart ang VS Code.

Possible solution:

1. Close your terminal.
2. Restart VS Code.
3. Open a new terminal.
4. Run:

```bash
node -v
```

Kung hindi pa rin gumana, check your Node.js installation and PATH configuration.

## LESSON 05 SUMMARY

- Download Node.js from the official website.
- Choose LTS for beginners.
- Use `node -v` to verify installation.
- Use `npm -v` to verify npm.
- npm is the package manager commonly used with Node.js.

### LESSON 05 EXERCISE

Complete these tasks:

- [ ] Install Node.js LTS.
- [ ] Open Command Prompt.
- [ ] Run `node -v`.
- [ ] Run `npm -v`.
- [ ] Record your installed versions.

---

# LESSON 06 — INSTALLING AND USING VS CODE

## 6.1 What is VS Code?

Visual Studio Code (VS Code) is a source code editor developed by Microsoft.

Ginagamit natin ito para:

- Write code.
- Edit files.
- Manage projects.
- Debug programs.
- Use an integrated terminal.
- Install extensions.

Official website:

https://code.visualstudio.com/

## 6.2 Install VS Code

1. Open https://code.visualstudio.com/
2. Download the Windows installer.
3. Run the installer.
4. Accept the agreement.
5. Follow the installation steps.
6. Finish installation.
7. Open VS Code.

## 6.3 Important VS Code Interface

### A. Explorer

Dito makikita ang files and folders ng project mo.

### B. Editor

Dito ka magsusulat ng code.

### C. Terminal

Dito ka magru-run ng commands.

Shortcut:

```text
Ctrl + `
```

### D. Extensions

Dito ka puwedeng mag-install ng additional tools.

### E. Source Control

Used for Git version control.

## 6.4 Create Your First Node.js Folder

Create a folder named:

```text
nodejs-learning
```

Inside that folder, create another folder:

```text
phase-01-introduction
```

Your structure should look like this:

```text
nodejs-learning/
│
└── phase-01-introduction/
```

Open the `phase-01-introduction` folder in VS Code.

## 6.5 Create a JavaScript File

Inside the folder, create:

```text
app.js
```

Important:

Ang `.js` extension ay ginagamit para sa JavaScript files.

Example:

```text
app.js
index.js
server.js
main.js
```

All of these are valid JavaScript filenames.

## 6.6 Open the Integrated Terminal

Inside VS Code:

1. Click Terminal.
2. Click New Terminal.

Or use:

```text
Ctrl + `
```

Make sure na nasa project directory ka.

You can check your current directory using:

Windows:

```bash
cd
```

## LESSON 06 SUMMARY

- VS Code is a code editor.
- The Explorer displays project files.
- The Editor is where you write code.
- The Terminal is where you execute commands.
- JavaScript files commonly use the `.js` extension.

### LESSON 06 EXERCISE

- [ ] Install VS Code.
- [ ] Create `nodejs-learning` folder.
- [ ] Create `phase-01-introduction` folder.
- [ ] Open the folder in VS Code.
- [ ] Create `app.js`.
- [ ] Open the integrated terminal.

---

# LESSON 07 — RUNNING YOUR FIRST NODE.JS PROGRAM

## 7.1 Create Your First Program

Open your `app.js` file.

Write this code:

```javascript
console.log("Hello World!");
```

Congratulations! You have written your first Node.js program.

Pero hindi pa ito tatakbo automatically.

Kailangan natin itong i-execute using Node.js.

## 7.2 Run the Program

Open the VS Code terminal.

Make sure nasa folder ka kung saan naka-save ang `app.js`.

Execute:

```bash
node app.js
```

Expected output:

```text
Hello World!
```

## 7.3 Understanding the Code

Let's break down the code:

```javascript
console.log("Hello World!");
```

### console

Ang `console` ay object na nagbibigay ng methods para mag-display ng information sa console.

### log()

Ang `log()` ay method na ginagamit para mag-print ng information.

### "Hello World!"

Ito ang string na gusto nating ipakita.

### ;

Ang semicolon ay ginagamit para tapusin ang JavaScript statement.

Optional ito sa maraming JavaScript cases, pero magandang habit na maging consistent sa paggamit nito.

## 7.4 Using Variables

Let's create a more interesting program.

```javascript
let name = "Karl";
let age = 18;

console.log("My name is " + name);
console.log("I am " + age + " years old");
```

Output:

```text
My name is Karl
I am 18 years old
```

Explanation:

- `let` — declares a variable.
- `name` — variable name.
- `"Karl"` — string value.
- `age` — another variable.
- `18` — number value.

Note: Sample values lamang ang name at age. Palitan mo ng sarili mong test values.

## 7.5 Using Template Literals

Mas readable ang template literals kapag may variables sa string.

Example:

```javascript
let name = "Karl";
let age = 18;

console.log(`My name is ${name}`);
console.log(`I am ${age} years old`);
```

Output:

```text
My name is Karl
I am 18 years old
```

Ang backticks (`` ` ``) ang ginagamit sa template literals.

Ang `${}` naman ang ginagamit para mag-insert ng variable o expression sa loob ng string.

## 7.6 Creating a Simple Calculator

Let's create a simple calculator.

```javascript
let num1 = 10;
let num2 = 5;

let addition = num1 + num2;
let subtraction = num1 - num2;
let multiplication = num1 * num2;
let division = num1 / num2;

console.log(`Addition: ${addition}`);
console.log(`Subtraction: ${subtraction}`);
console.log(`Multiplication: ${multiplication}`);
console.log(`Division: ${division}`);
```

Expected output:

```text
Addition: 15
Subtraction: 5
Multiplication: 50
Division: 2
```

## 7.7 Understanding process.argv

Ang `process.argv` ay ginagamit para makuha ang command-line arguments na ipinasa sa Node.js program.

Example:

```javascript
console.log(process.argv);
```

Run:

```bash
node app.js hello
```

Makikita mo ang array na may information tungkol sa Node.js executable, file path, at arguments na ipinasa mo.

More practical example:

```javascript
const name = process.argv[2];

console.log(`Hello ${name}!`);
```

Run:

```bash
node app.js Karl
```

Output:

```text
Hello Karl!
```

Explanation:

- `process` — global object sa Node.js.
- `argv` — array ng command-line arguments.
- `[2]` — kinukuha ang third element ng array.

Bakit index 2?

Dahil:

| Index | Value |
|---|---|
| 0 | Node.js executable path |
| 1 | JavaScript file path |
| 2 | First custom argument |

## 7.8 Common Beginner Errors

### Error 1: Cannot find module

Example:

```text
Error: Cannot find module
```

Possible reason:

Mali ang filename o hindi ka nasa tamang directory.

Solution:

Check your current folder and filename.

### Error 2: Missing quotation mark

Incorrect:

```javascript
console.log("Hello World);
```

Correct:

```javascript
console.log("Hello World");
```

### Error 3: Running the wrong filename

Incorrect:

```bash
node index.js
```

Pero ang actual filename mo ay `app.js`.

Correct:

```bash
node app.js
```

## LESSON 07 SUMMARY

- Create a JavaScript file using `.js`.
- Use `node filename.js` to execute it.
- `console.log()` displays output.
- Variables store data.
- Template literals make strings more readable.
- `process.argv` accepts command-line arguments.

### LESSON 07 EXERCISE

Create a file named `profile.js`.

Requirements:

1. Create a variable named `name`.
2. Create a variable named `age`.
3. Create a variable named `course`.
4. Display all three using `console.log()`.
5. Use template literals.
6. Run your program using Node.js.

Expected output format:

```text
===== MY PROFILE =====

Name: Your Name
Age: Your Age
Course: Your Course
```

BONUS:

Create a calculator that performs:

- Addition.
- Subtraction.
- Multiplication.
- Division.

---

# LESSON 08 — UNDERSTANDING THE NODE.JS RUNTIME

## 8.1 What Happens When We Run Node.js?

Sa previous lesson, natutunan natin na puwede nating patakbuhin ang JavaScript gamit ang command:

```bash
node app.js
```

Pero may interesting question:

**Ano ba talaga ang nangyayari kapag nag-run tayo ng JavaScript file using Node.js?**

Hindi basta binabasa lang ni Node.js ang code at ipinapakita ang output.

May components na nagtutulungan para ma-execute ang JavaScript.

## 8.2 Main Components of Node.js Runtime

Some important components:

1. V8 JavaScript Engine.
2. Node.js APIs.
3. Event Loop.
4. libuv.
5. Operating System.

## 8.3 What is V8?

Ang V8 ay JavaScript engine na originally developed by Google.

Ginagamit ito ng Node.js para i-execute ang JavaScript code.

In simple terms:

**V8 = Engine na nagpapatakbo ng JavaScript code.**

Example:

```javascript
let x = 10;
let y = 20;

console.log(x + y);
```

Ang V8 ang responsible sa execution ng JavaScript code na ito.

Important:

Hindi Node.js ang mismong JavaScript engine. Gumagamit ang Node.js ng V8 engine.

## 8.4 What are Node.js APIs?

Bukod sa JavaScript engine, nagbibigay rin ang Node.js ng APIs na puwedeng gamitin ng JavaScript programs.

Examples:

- File System API.
- HTTP API.
- Path API.
- Operating System API.
- Process API.

Example:

```javascript
const fs = require("fs");

fs.writeFileSync("message.txt", "Hello Node.js");
```

Ang `fs` ay Node.js built-in module.

Nagbibigay ito ng access sa file system operations.

## 8.5 What is libuv?

Ang libuv ay isang cross-platform library na ginagamit ng Node.js para sa asynchronous I/O operations.

Some of its responsibilities include:

- Event loop implementation.
- Asynchronous I/O support.
- Thread pool management for certain operations.
- Cross-platform abstraction.

Simple explanation:

Tinutulungan ng libuv ang Node.js na mag-handle ng asynchronous operations efficiently.

## 8.6 What is the Event Loop?

Ang Event Loop ay important mechanism sa Node.js.

Ito ang tumutulong para ma-coordinate ang execution ng JavaScript callbacks at asynchronous operations.

Example:

```javascript
console.log("First");

setTimeout(() => {
    console.log("Second");
}, 1000);

console.log("Third");
```

Expected output:

```text
First
Third
Second
```

Bakit?

Step-by-step:

1. Una, ine-execute ang `console.log("First")`.
2. Next, nire-register ang timer operation.
3. Hindi hinihintay ng JavaScript ang timer para magpatuloy.
4. Ine-execute ang `console.log("Third")`.
5. Kapag natapos na ang timer at eligible nang tumakbo ang callback, ibe-verify ng event loop kung kailan ito puwedeng i-execute.
6. Lalabas ang `Second`.

Important:

Ang `1000` ay milliseconds, equivalent to one second.

Hindi guaranteed na eksaktong after one second ay tatakbo agad ang callback. It means eligible na itong i-execute after the delay, depending on the event loop.

## 8.7 Synchronous vs Asynchronous

### Synchronous

Ang synchronous operation ay ginagawa in sequence.

Usually, kailangang matapos muna ang current operation bago magpatuloy sa next statement.

Example:

```javascript
console.log("One");
console.log("Two");
console.log("Three");
```

Output:

```text
One
Two
Three
```

### Asynchronous

Ang asynchronous operation ay nagbibigay-daan para magpatuloy ang ibang work habang hinihintay ang completion ng isang operation.

Example:

```javascript
console.log("One");

setTimeout(() => {
    console.log("Two");
}, 1000);

console.log("Three");
```

Output:

```text
One
Three
Two
```

## 8.8 How Node.js Handles Requests

Imagine na may backend server ka na tumatanggap ng requests.

Example scenario:

A user requests information from your API.

Simplified process:

1. Node.js receives the incoming request.
2. JavaScript code processes the request.
3. If an asynchronous I/O operation is needed, Node.js delegates the work through its runtime mechanisms.
4. The application can continue processing other eligible work.
5. When the operation completes, its callback or continuation becomes eligible for execution.
6. The application sends the appropriate response.

This is one reason why Node.js is useful for I/O-heavy applications.

Important:

Hindi ibig sabihin na lahat ng operations sa Node.js ay automatically non-blocking.

May synchronous APIs at CPU-heavy JavaScript operations na puwedeng mag-block sa event loop.

## 8.9 Is Node.js Single-Threaded?

Common question:

**Is Node.js single-threaded?**

The answer needs a little explanation.

The JavaScript execution in a typical Node.js application runs on a main thread.

However, Node.js itself uses additional mechanisms such as:

- Operating system asynchronous I/O.
- libuv thread pool for certain operations.
- Worker threads when explicitly used.

So, mas accurate sabihin na ang normal JavaScript execution ay primarily single-threaded, pero ang Node.js runtime ay may additional capabilities for handling work.

## 8.10 Simple Node.js Runtime Diagram

```text
             YOUR JAVASCRIPT CODE
                      |
                      v
             NODE.JS RUNTIME
                      |
          +-----------+-----------+
          |                       |
          v                       v
     V8 ENGINE                NODE.JS APIs
          |                       |
          v                       v
   EXECUTE JAVASCRIPT       FILE / NETWORK I/O
          |                       |
          |                       v
          |                     LIBUV
          |                       |
          +-----------+-----------+
                      |
                      v
                  EVENT LOOP
                      |
                      v
             CALLBACK EXECUTION
```

Simplified conceptual diagram ito. Hindi nito ipinapakita ang lahat ng internal runtime details.

## 8.11 Important Concepts to Remember

| Component | Purpose |
|---|---|
| V8 | Executes JavaScript |
| Node.js APIs | Provides additional capabilities |
| libuv | Supports asynchronous I/O and event loop functionality |
| Event Loop | Coordinates callback execution |
| Operating System | Provides underlying system and I/O capabilities |

## LESSON 08 SUMMARY

- Node.js uses the V8 JavaScript engine.
- V8 executes JavaScript code.
- Node.js provides built-in APIs.
- libuv supports asynchronous operations.
- The Event Loop coordinates callback execution.
- Node.js uses a primarily single-threaded JavaScript execution model.
- Node.js can handle many I/O operations efficiently.

### LESSON 08 EXERCISE

Answer the following:

1. What is V8?
2. What is the purpose of libuv?
3. What is the Event Loop?
4. What is the difference between synchronous and asynchronous execution?
5. Is Node.js single-threaded?
6. What happens when you execute `node app.js`?
7. Why is Node.js useful for backend applications?

### CODING EXERCISE

Create a file named:

```text
event-loop.js
```

Write the following code:

```javascript
console.log("Program Started");

setTimeout(() => {
    console.log("Timer Finished");
}, 2000);

console.log("Program Ended");
```

Run:

```bash
node event-loop.js
```

Observe the output.

Then answer:

1. Which statement executes first?
2. Why does `Program Ended` appear before `Timer Finished`?
3. What does `2000` represent?
4. What role does the Event Loop play?

---

# PHASE 01 — FINAL REVIEW

## 1. Knowledge Checklist

Before moving to Phase 02, make sure naiintindihan mo ang following concepts.

- [ ] What is Node.js?
- [ ] What is a Runtime Environment?
- [ ] History of Node.js.
- [ ] Why Node.js was created.
- [ ] JavaScript vs Node.js.
- [ ] Browser vs Node.js environment.
- [ ] How to install Node.js.
- [ ] How to install and use VS Code.
- [ ] How to execute JavaScript files using Node.js.
- [ ] How to use `console.log()`.
- [ ] How to declare variables.
- [ ] How to use template literals.
- [ ] How to use `process.argv`.
- [ ] What is V8?
- [ ] What is libuv?
- [ ] What is the Event Loop?
- [ ] Synchronous vs Asynchronous execution.

## 2. Phase 01 Practical Project

**Project Name: Personal Information CLI**

Goal:

Create a simple Node.js program that displays personal information using the terminal.

### Requirements

Create:

```text
personal-info.js
```

Your program should:

1. Store your name in a variable.
2. Store your age in a variable.
3. Store your course in a variable.
4. Store your favorite programming language in a variable.
5. Display all information using `console.log()`.
6. Use template literals.
7. Run the program using Node.js.

### Expected Output

```text
================================
       PERSONAL INFORMATION
================================

Name: Your Name
Age: Your Age
Course: Your Course
Favorite Language: JavaScript

================================
       END OF PROGRAM
================================
```

### Bonus Challenge

Modify your program to accept your name through `process.argv`.

Example:

```bash
node personal-info.js Karl
```

Expected output:

```text
Hello Karl!
```

---

# PHASE 01 — COMPLETION

Congratulations!

After completing this phase, dapat naiintindihan mo na ang fundamentals ng Node.js.

Hindi pa natin pinag-aaralan ang advanced backend development dahil ang objective muna natin ay magkaroon ng strong foundation.

**Remember: Don't memorize everything. Understand how and why things work.**

Next phase:

# PHASE 02 — NODE.JS FUNDAMENTALS

Topics to study:

- Understanding JavaScript in Node.js.
- Variables and Data Types.
- Operators.
- Conditional Statements.
- Loops.
- Functions.
- Arrays.
- Objects.
- Error Handling.

