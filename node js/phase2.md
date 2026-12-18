# NODE.JS ROADMAP
# PHASE 02 — NPM AND PACKAGE MANAGEMENT

**Level:** Beginner  
**Prerequisite:** Phase 01 — Introduction to Node.js  
**Goal:** Matutunan kung paano gumamit, mag-install, mag-manage, at mag-execute ng external packages sa Node.js projects.

---

# TABLE OF CONTENTS

1. Lesson 01 — What is NPM?
2. Lesson 02 — NPM vs Node.js
3. Lesson 03 — Understanding package.json
4. Lesson 04 — Installing Packages
5. Lesson 05 — Uninstalling Packages
6. Lesson 06 — Understanding node_modules
7. Lesson 07 — Understanding package-lock.json
8. Lesson 08 — NPM Scripts
9. Lesson 09 — Installing Global vs Local Packages
10. Lesson 10 — Using npx
11. Phase 02 — Final Review
12. Phase 02 — Practical Project

---

# LESSON 01 — WHAT IS NPM?

## 1.1 What is NPM?

Ang **NPM (Node Package Manager)** ay default package manager na ginagamit kasama ng Node.js.

Ginagamit ito para mag-install, mag-manage, at mag-maintain ng external packages sa JavaScript at Node.js projects.

Imagine na gumagawa ka ng backend application.

Kailangan mo ng functionality para sa:

- Creating an HTTP server.
- Connecting to a database.
- Handling API requests.
- Validating user input.
- Encrypting passwords.
- Managing authentication.

Puwede mong i-code lahat manually, pero napakaraming oras ang kakailanganin mo.

Instead, puwede kang gumamit ng existing packages na ginawa ng ibang developers.

Dito pumapasok ang NPM.

## 1.2 What is a Package?

Ang package ay collection ng code na puwede mong gamitin sa isang project.

Usually, nagbibigay ito ng specific functionality.

Examples:

| Package | Purpose |
|---|---|
| express | Web application framework |
| mongoose | MongoDB object modeling |
| dotenv | Loads environment variables |
| bcrypt | Password hashing |
| cors | Cross-Origin Resource Sharing middleware |
| nodemon | Automatically restarts Node.js applications during development |

For example, instead na gumawa ka ng sarili mong web framework, puwede kang gumamit ng Express.

Example:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello World!");
});

app.listen(3000, () => {
    console.log("Server is running");
});
```

Don't worry kung hindi mo pa naiintindihan ang Express syntax. Pag-aaralan natin ito sa future phases.

## 1.3 What is the NPM Registry?

Ang NPM Registry ay online database kung saan naka-publish ang maraming JavaScript packages.

Official website:

https://www.npmjs.com/

Dito ka puwedeng:

- Mag-search ng packages.
- Mag-check ng package documentation.
- Mag-check ng package versions.
- Mag-check ng package dependencies.
- Mag-publish ng sarili mong packages.

Example:

Gusto mong gamitin ang Express.

Puwede kang pumunta sa:

https://www.npmjs.com/package/express

Makikita mo roon ang installation instructions at documentation.

## 1.4 What is a Dependency?

Ang dependency ay package na kailangan ng application mo para gumana ang isang functionality.

Example:

May Node.js project ka na gumagamit ng Express.

```text
my-project/
│
├── node_modules/
├── package.json
└── package-lock.json
```

Ang Express ay dependency ng project mo.

Kapag may kailangan pang ibang packages ang Express para gumana, ang mga iyon ay dependencies din nito.

This is called a dependency tree.

## 1.5 NPM Basic Commands

Ito ang mga basic commands na kailangan mong malaman.

| Command | Purpose |
|---|---|
| `npm -v` | Check NPM version |
| `npm init` | Create package.json interactively |
| `npm init -y` | Create package.json with default values |
| `npm install` | Install project dependencies |
| `npm install package-name` | Install a package |
| `npm uninstall package-name` | Remove a package |
| `npm list` | Display installed packages |

## LESSON 01 SUMMARY

- NPM stands for Node Package Manager.
- It is used to manage JavaScript packages.
- Packages provide reusable functionality.
- NPM Registry is where packages are published.
- Dependencies are packages required by your project.

### LESSON 01 EXERCISE

Answer the following:

1. What is NPM?
2. What is a package?
3. What is the NPM Registry?
4. What is a dependency?
5. Why do developers use external packages?
6. Give five examples of popular NPM packages.

---

# LESSON 02 — NPM VS NODE.JS

## 2.1 Understanding the Difference

Common beginner confusion:

Akala ng iba na pareho lang ang Node.js at NPM.

But they have different responsibilities.

**Node.js is the runtime. NPM is the package manager.**

Remember this:

- Node.js runs JavaScript.
- NPM manages packages.

## 2.2 What Does Node.js Do?

Node.js is responsible for executing JavaScript outside the browser.

Example:

```javascript
console.log("Hello from Node.js");
```

Run:

```bash
node app.js
```

Node.js executes the JavaScript file.

## 2.3 What Does NPM Do?

NPM is responsible for managing packages and dependencies.

Example:

```bash
npm install express
```

This command installs Express into your project.

After installation, you can use the package in your JavaScript application.

## 2.4 Comparison

| Node.js | NPM |
|---|---|
| JavaScript runtime | Package manager |
| Executes JavaScript | Installs and manages packages |
| Provides runtime APIs | Manages project dependencies |
| Uses the `node` command | Uses the `npm` command |
| Runs `.js` files | Installs packages and runs scripts |

## 2.5 How Do They Work Together?

Imagine may project ka.

Step 1: Install Node.js.

Step 2: Create a project.

Step 3: Install Express using NPM.

```bash
npm install express
```

Step 4: Use Express in your JavaScript file.

```javascript
const express = require("express");

console.log("Express package loaded");
```

Step 5: Execute your application using Node.js.

```bash
node app.js
```

Simple workflow:

```text
       NODE.JS
          |
          v
   Executes JavaScript
          |
          v
    YOUR APPLICATION
          |
          v
       NPM
          |
          v
  Manages Dependencies
          |
          v
    EXTERNAL PACKAGES
```

Note: Conceptual workflow lamang ito. Magkaibang tools ang Node.js at NPM na nagtutulungan sa development.

## 2.6 Important Commands

Check Node.js:

```bash
node -v
```

Check NPM:

```bash
npm -v
```

Run JavaScript:

```bash
node app.js
```

Install Express:

```bash
npm install express
```

## LESSON 02 SUMMARY

- Node.js executes JavaScript.
- NPM manages packages.
- NPM is commonly installed alongside Node.js.
- Node.js and NPM work together during development.

### LESSON 02 EXERCISE

1. What is the main purpose of Node.js?
2. What is the main purpose of NPM?
3. Which command checks the Node.js version?
4. Which command installs Express?
5. Can NPM execute JavaScript files in the same way as Node.js?
6. Explain how Node.js and NPM work together.

---

# LESSON 03 — UNDERSTANDING package.json

## 3.1 What is package.json?

Ang `package.json` ay isang importanteng file sa isang Node.js project.

It contains information and configuration about your project.

Some information includes:

- Project name.
- Project version.
- Project description.
- Entry point.
- Scripts.
- Dependencies.
- Development dependencies.

Think of `package.json` as the information and configuration file ng project mo.

## 3.2 Creating package.json

Create a new folder:

```text
npm-learning/
```

Open the folder in VS Code.

Open your terminal and execute:

```bash
npm init
```

May interactive questions na lalabas.

Example:

```text
package name: (npm-learning)
version: (1.0.0)
description:
entry point: (index.js)
test command:
git repository:
keywords:
author:
license:
```

Puwede mong sagutan ang questions.

Afterward, gagawa ang NPM ng `package.json`.

## 3.3 Using npm init -y

Kung ayaw mong sagutan manually ang questions, puwede mong gamitin:

```bash
npm init -y
```

The `-y` means yes to the default values.

Example output ng generated file:

```json
{
  "name": "npm-learning",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

Your actual generated file may have slightly different values.

## 3.4 Understanding package.json Properties

Let's understand each property.

### A. name

```json
"name": "npm-learning"
```

Ito ang pangalan ng project/package mo.

Guidelines:

- Usually lowercase.
- Avoid spaces.
- Use hyphens if needed.

Example:

```json
"name": "my-node-project"
```

### B. version

```json
"version": "1.0.0"
```

Ito ang current version ng project mo.

Common format:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
1.2.3
```

Meaning:

- `1` — Major version.
- `2` — Minor version.
- `3` — Patch version.

Simplified explanation:

- Major: May significant changes na maaaring incompatible sa previous versions.
- Minor: May bagong features na generally backward-compatible.
- Patch: Bug fixes at small corrections.

This is called Semantic Versioning.

### C. description

```json
"description": "My first Node.js project"
```

Short description ng project mo.

### D. main

```json
"main": "index.js"
```

Historically, ginagamit itong entry point kapag ang package mo ay nire-require ng ibang project.

Hindi ito ang command na ginagamit para mag-run automatically ng application.

For modern applications, puwede kang magkaroon ng ibang entry point depende sa project setup.

### E. scripts

```json
"scripts": {
    "start": "node app.js"
}
```

Dito ka puwedeng maglagay ng reusable commands para sa project mo.

Example:

```bash
npm run start
```

### F. dependencies

```json
"dependencies": {
    "express": "^5.0.0"
}
```

Ito ang packages na kailangan ng application mo during normal execution.

### G. devDependencies

```json
"devDependencies": {
    "nodemon": "^3.0.0"
}
```

Ito naman ang packages na ginagamit primarily during development.

Example:

- Testing tools.
- Development servers.
- Code formatting tools.
- Development utilities.

## 3.5 Complete package.json Example

```json
{
  "name": "my-node-project",
  "version": "1.0.0",
  "description": "My first Node.js application",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
```

Important:

Sample versions lang ang nasa example. Ang actual versions ay depende sa packages na ini-install mo.

## 3.6 Is package.json Important?

Yes!

Imagine na may project ka at ipinasa mo ito sa ibang developer.

Hindi mo kailangang ipadala ang buong `node_modules` folder.

Basta maibigay mo ang project files kasama ang `package.json` at `package-lock.json`, puwedeng i-install ng ibang developer ang dependencies gamit ang:

```bash
npm install
```

This is one of the reasons why package.json is important.

## LESSON 03 SUMMARY

- package.json stores project information and configuration.
- `npm init` creates package.json.
- `npm init -y` creates it using default values.
- dependencies are normal project dependencies.
- devDependencies are primarily development dependencies.
- scripts define reusable project commands.

### LESSON 03 EXERCISE

1. What is package.json?
2. What is the purpose of the `name` property?
3. What does `version` represent?
4. What is the purpose of `main`?
5. What is the difference between dependencies and devDependencies?
6. What is Semantic Versioning?
7. Why is package.json important when sharing projects?

---

# LESSON 04 — INSTALLING PACKAGES

## 4.1 What is Package Installation?

Ang package installation ay process ng pagkuha at pag-add ng external library sa Node.js project mo.

Example:

Gusto mong gumawa ng backend application.

Instead na gumawa ng sariling HTTP framework, puwede mong i-install ang Express.

## 4.2 Create a Project

Create a folder:

```text
package-installation/
```

Open it in VS Code.

Initialize NPM:

```bash
npm init -y
```

Your project should now contain:

```text
package-installation/
│
└── package.json
```

## 4.3 Install Express

Run:

```bash
npm install express
```

Short version:

```bash
npm i express
```

Both commands perform the same installation.

After installation, your project structure should look similar to this:

```text
package-installation/
│
├── node_modules/
├── package.json
└── package-lock.json
```

The exact dependency contents depend on the Express version.

## 4.4 What Happens When You Install a Package?

Kapag nag-run ka ng:

```bash
npm install express
```

Generally, ginagawa ng NPM ang following:

1. Finds the requested package in the NPM Registry.
2. Resolves the required version.
3. Downloads the package and its dependencies.
4. Installs them into `node_modules`.
5. Updates package.json.
6. Updates package-lock.json.

## 4.5 Using an Installed Package

Create:

```text
app.js
```

Inside `app.js`:

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello from Express!");
});

app.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

Run:

```bash
node app.js
```

Expected terminal output:

```text
Server running on port 3000
```

Open your browser:

```text
http://localhost:3000
```

Expected browser response:

```text
Hello from Express!
```

Congratulations! Nakagamit ka na ng external package sa Node.js.

## 4.6 Installing Multiple Packages

Puwede kang mag-install ng multiple packages in one command.

Example:

```bash
npm install express dotenv cors
```

This installs all three packages.

## 4.7 Installing a Specific Version

Kung gusto mong mag-install ng specific version:

```bash
npm install express@4
```

Or:

```bash
npm install express@5.0.0
```

Useful ito kapag may project kang nangangailangan ng particular package version.

## 4.8 Installing Development Dependencies

Example:

```bash
npm install nodemon --save-dev
```

Short version:

```bash
npm install nodemon -D
```

This installs Nodemon as a development dependency.

## LESSON 04 SUMMARY

- Use `npm install package-name` to install packages.
- Use `npm i` as a shortcut.
- Packages are installed in node_modules.
- package.json is updated.
- package-lock.json is updated.
- Use `--save-dev` for development dependencies.
- You can install specific package versions.

### LESSON 04 EXERCISE

Create a project named `package-practice`.

Tasks:

1. Initialize NPM.
2. Install Express.
3. Install dotenv.
4. Install Nodemon as a development dependency.
5. Inspect your package.json.
6. Check your node_modules folder.
7. Create an `app.js` file.
8. Import Express using `require()`.

---

# LESSON 05 — UNINSTALLING PACKAGES

## 5.1 What is Uninstalling?

Uninstalling means removing a package from your project.

Example:

May package kang hindi na kailangan.

Instead na manatili ito sa dependencies mo, puwede mo itong alisin gamit ang NPM.

## 5.2 Uninstall a Package

Syntax:

```bash
npm uninstall package-name
```

Example:

```bash
npm uninstall express
```

This removes Express from the project.

Usually, NPM also updates:

- package.json
- package-lock.json
- node_modules

## 5.3 Uninstall Multiple Packages

Example:

```bash
npm uninstall express dotenv cors
```

This removes the specified packages from your project.

## 5.4 Uninstall a Development Dependency

Example:

```bash
npm uninstall nodemon
```

Hindi mo kailangang gumamit ng special uninstall command para sa development dependencies.

Aalisin din nito ang Nodemon sa devDependencies.

## 5.5 Check Installed Packages

Run:

```bash
npm list
```

This displays the installed dependency tree.

For a simpler top-level list:

```bash
npm list --depth=0
```

Example:

```text
my-project
├── dotenv@...
└── express@...
```

Your actual output depends on the installed packages.

## 5.6 What Happens If You Uninstall a Package?

Example:

May code ka na ganito:

```javascript
const express = require("express");
```

Then in-uninstall mo ang Express:

```bash
npm uninstall express
```

Kapag ni-run mo ulit ang application, possible na magkaroon ka ng error:

```text
Error: Cannot find module 'express'
```

Bakit?

Dahil tinanggal mo ang package na ginagamit ng application mo.

Solution:

Install it again:

```bash
npm install express
```

## LESSON 05 SUMMARY

- Use `npm uninstall` to remove packages.
- NPM updates the dependency configuration.
- Uninstalling a package used by your application may cause errors.
- Use `npm list --depth=0` to inspect top-level packages.

### LESSON 05 EXERCISE

1. Install Express.
2. Check installed packages.
3. Uninstall Express.
4. Check package.json.
5. Try running code that imports Express.
6. Observe the error.
7. Install Express again.

Answer:

1. What happens when you uninstall a package?
2. Does NPM update package.json?
3. Why might an application stop working after uninstalling a package?

---

# LESSON 06 — UNDERSTANDING node_modules

## 6.1 What is node_modules?

Ang `node_modules` ay folder kung saan ini-store ng NPM ang installed packages at dependencies ng project mo.

Kapag nag-install ka ng package:

```bash
npm install express
```

Automatically na gagawa ang NPM ng `node_modules` folder kung wala pa ito.

## 6.2 Example Folder Structure

```text
my-project/
│
├── node_modules/
│   │
│   ├── express/
│   ├── body-parser/
│   ├── cookie/
│   └── other-packages/
│
├── app.js
├── package.json
└── package-lock.json
```

Note:

Simplified example lang ito. Ang actual dependencies at folder structure ay depende sa installed packages.

## 6.3 Why Does node_modules Contain Many Folders?

Imagine nag-install ka ng Express.

May dependencies ang Express na kailangan din nitong gamitin.

So, hindi lang Express ang kailangang i-download.

Kailangan ding i-install ang dependencies nito.

Example:

```text
Your Application
       |
       v
     Express
       |
       v
   Dependencies
       |
       v
 More Dependencies
```

Ito ang dahilan kung bakit maraming folders ang node_modules.

## 6.4 Can We Delete node_modules?

Yes!

Puwede mong tanggalin ang `node_modules` folder.

Pero tandaan:

Kapag tinanggal mo ito, mawawala rin ang locally installed dependencies ng project.

Hindi ibig sabihin na permanently deleted na ang package information mo.

Kung mayroon kang package.json at package-lock.json, puwede mong i-install ulit ang dependencies.

Run:

```bash
npm install
```

Automatically na ire-resolve at i-install ng NPM ang required dependencies based on the project configuration and lockfile.

## 6.5 Why Is node_modules Usually Included in .gitignore?

Kapag gumagamit ka ng Git, usually hindi mo kailangang i-upload ang `node_modules` sa GitHub.

Why?

1. Maaari itong magkaroon ng maraming files.
2. Malaki ang total folder size.
3. Puwedeng i-reinstall ang dependencies.
4. Nasa package.json at package-lock.json ang dependency information.

Create a file named:

```text
.gitignore
```

Inside:

```gitignore
node_modules/
```

This tells Git to ignore the node_modules directory.

Important:

Ang `.gitignore` ay para sa Git. Hindi nito dini-delete ang files mo.

## 6.6 How Does Node.js Find Installed Packages?

Example:

```javascript
const express = require("express");
```

Kapag gumagamit ka ng `require("express")`, hinahanap ng Node.js module resolution system ang Express package sa appropriate locations.

Sa normal local project setup, isa sa mga lugar na hinahanap nito ay ang `node_modules` folder.

Kapag nahanap ang package, nilo-load ito para magamit ng application.

## LESSON 06 SUMMARY

- node_modules stores installed packages.
- Packages can have their own dependencies.
- This creates a dependency tree.
- You can delete node_modules and reinstall dependencies.
- Usually, node_modules is added to .gitignore.
- Node.js resolves locally installed packages when you import them.

### LESSON 06 EXERCISE

1. Create a new project.
2. Install Express.
3. Open node_modules.
4. Observe the installed folders.
5. Delete node_modules.
6. Run `npm install`.
7. Observe what happens.

Questions:

1. What is node_modules?
2. Why does it contain many folders?
3. Can you delete node_modules?
4. Why do developers ignore node_modules in Git?
5. What command restores project dependencies?

---

# LESSON 07 — UNDERSTANDING package-lock.json

## 7.1 What is package-lock.json?

Ang `package-lock.json` ay file na automatically generated ng NPM.

Its purpose is to record the exact dependency tree and resolved package versions used by your project.

In simple terms:

**package.json describes your dependencies and version requirements.**

**package-lock.json records the exact resolved dependency versions.**

Important ito para maging consistent ang installation ng dependencies sa iba't ibang machines.

## 7.2 How Is It Created?

Create a project:

```bash
npm init -y
```

Install Express:

```bash
npm install express
```

After installation:

```text
my-project/
│
├── node_modules/
├── package.json
└── package-lock.json
```

Automatically na ginawa ng NPM ang package-lock.json.

## 7.3 Understanding package.json vs package-lock.json

Example package.json:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Example package-lock.json concept:

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "packages": {
    "node_modules/express": {
      "version": "5.0.0"
    }
  }
}
```

Simplified example lang ang package-lock.json snippet. Ang actual file ay mas mahaba at may additional metadata.

## 7.4 What Does the Caret (^) Mean?

Example:

```json
"express": "^5.0.0"
```

Ang caret (`^`) ay version range operator.

Generally, pinapayagan nito ang compatible updates na hindi nagbabago ng major version.

For example, with `^5.0.0`, puwedeng ma-resolve ang compatible 5.x release.

Pero hindi nito pinapayagan ang 6.x release.

Other common version symbols:

| Symbol | Meaning |
|---|---|
| `^` | Allows compatible updates without changing the major version |
| `~` | Allows patch updates within the specified minor version |
| No symbol | Exact version requirement |

Examples:

```text
^5.0.0
~5.0.0
5.0.0
```

## 7.5 Why Is package-lock.json Important?

Imagine na may project ka at ipinasa mo sa ibang developer.

Kung package.json lang ang meron, maaaring mag-resolve ng ibang compatible dependency versions ang future installation.

Kapag may package-lock.json, mas consistent ang dependency installation dahil naka-record ang exact resolved versions.

## 7.6 npm install vs npm ci

Important commands:

### npm install

```bash
npm install
```

Used to install dependencies based on package.json and package-lock.json.

It may update the lockfile when necessary.

### npm ci

```bash
npm ci
```

Used for clean and reproducible installations.

Important characteristics:

- Requires package-lock.json or npm-shrinkwrap.json.
- Removes existing node_modules before installing.
- Uses the locked dependency versions.
- Fails if package.json and package-lock.json are inconsistent.

Commonly used in automated build and deployment environments.

## 7.7 Should We Delete package-lock.json?

Usually, no.

Hindi recommended na basta-basta mong burahin ang package-lock.json.

Why?

Dahil importante ito sa consistency ng dependencies.

Kung may problem sa dependencies, mas magandang intindihin muna kung ano ang issue bago baguhin o burahin ang lockfile.

## LESSON 07 SUMMARY

- package-lock.json is generated by NPM.
- It records exact resolved dependency versions.
- package.json describes dependency requirements.
- package-lock.json helps maintain consistent installations.
- `npm install` installs project dependencies.
- `npm ci` performs a clean installation based on the lockfile.

### LESSON 07 EXERCISE

1. Create a new NPM project.
2. Install Express.
3. Open package.json.
4. Open package-lock.json.
5. Compare their contents.

Questions:

1. What is package-lock.json?
2. What is the difference between package.json and package-lock.json?
3. What does the caret symbol mean?
4. Why should we commit package-lock.json to Git?
5. What is the difference between npm install and npm ci?

---

# LESSON 08 — NPM SCRIPTS

## 8.1 What are NPM Scripts?

Ang NPM Scripts ay custom commands na nilalagay natin sa `scripts` property ng package.json.

Instead na paulit-ulit kang mag-type ng long commands, puwede kang gumawa ng shortcuts.

Example:

Instead of:

```bash
node app.js
```

Puwede kang gumawa ng NPM script:

```json
{
  "scripts": {
    "start": "node app.js"
  }
}
```

Then execute:

```bash
npm start
```

Mas convenient, especially sa larger projects.

## 8.2 Creating Your First NPM Script

Create a project:

```bash
npm init -y
```

Create `app.js`:

```javascript
console.log("Hello from NPM Scripts!");
```

Open package.json.

Find the scripts property.

Modify it:

```json
{
  "name": "npm-scripts",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
```

Make sure valid JSON ang file mo. Huwag kalimutang maglagay ng commas kung may additional properties.

Run:

```bash
npm start
```

Expected output:

```text
Hello from NPM Scripts!
```

## 8.3 npm start vs npm run start

Both commands can execute the `start` script.

```bash
npm start
```

```bash
npm run start
```

May special shorthand ang NPM para sa certain scripts tulad ng `start`.

For custom script names, generally use:

```bash
npm run script-name
```

## 8.4 Creating Multiple Scripts

Example:

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "node app.js",
    "test": "node test.js",
    "hello": "echo Hello from NPM"
  }
}
```

Run:

```bash
npm start
```

Run:

```bash
npm run dev
```

Run:

```bash
npm test
```

Run:

```bash
npm run hello
```

## 8.5 Using Nodemon with NPM Scripts

Ang Nodemon ay development tool na automatically nagre-restart ng Node.js application kapag may detected file changes.

Install:

```bash
npm install nodemon --save-dev
```

Update package.json:

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

Run:

```bash
npm run dev
```

Kapag nag-edit ka ng app.js at nag-save, automatically magre-restart ang application.

Important:

Nodemon is primarily a development tool. Hindi ito required para sa normal production execution ng Node.js application.

## 8.6 Passing Arguments to NPM Scripts

Puwede kang mag-pass ng arguments sa NPM scripts gamit ang `--`.

Example package.json:

```json
{
  "scripts": {
    "start": "node app.js"
  }
}
```

Run:

```bash
npm run start -- hello
```

Then in app.js:

```javascript
console.log(process.argv);
```

Makikita mo ang arguments na ipinasa mo.

## LESSON 08 SUMMARY

- NPM Scripts are reusable commands.
- They are defined inside package.json.
- Use `npm start` for the start script.
- Use `npm run` for custom scripts.
- Nodemon can automatically restart applications during development.
- Use `--` to pass arguments to an NPM script.

### LESSON 08 EXERCISE

Create a project named `npm-script-practice`.

Requirements:

1. Create package.json.
2. Create app.js.
3. Add a `start` script.
4. Add a `dev` script.
5. Install Nodemon as a development dependency.
6. Run `npm start`.
7. Run `npm run dev`.
8. Modify app.js and observe the restart.

---

# LESSON 09 — INSTALLING GLOBAL VS LOCAL PACKAGES

## 9.1 What is Local Installation?

Ang local installation ay pag-install ng package sa loob ng isang specific project.

Example:

```bash
npm install express
```

By default, locally installed ang package.

Its files are stored inside:

```text
node_modules/
```

Its dependency information is recorded in package.json and package-lock.json.

## 9.2 Example of Local Installation

Project structure:

```text
my-project/
│
├── node_modules/
├── app.js
├── package.json
└── package-lock.json
```

Kapag nag-install ka ng Express sa project na ito, available ang package sa project mo.

Import example:

```javascript
const express = require("express");
```

## 9.3 What is Global Installation?

Ang global installation ay pag-install ng package sa environment ng computer mo instead na sa isang particular project lang.

Command:

```bash
npm install -g package-name
```

Example:

```bash
npm install -g nodemon
```

This makes Nodemon available as a command in your environment, subject to your system's PATH configuration.

## 9.4 Local vs Global

| Local Installation | Global Installation |
|---|---|
| Installed in a project | Installed in your general environment |
| Stored in project node_modules | Stored in NPM's global package location |
| Used by a specific project | Commonly used as a command-line tool |
| Added to project dependencies | Not automatically added to project dependencies |
| Recommended for project libraries | Useful for certain CLI tools |

## 9.5 When Should You Use Local Installation?

Use local installation kapag package ay direct dependency ng application mo.

Examples:

```bash
npm install express
```

```bash
npm install mongoose
```

```bash
npm install dotenv
```

## 9.6 When Should You Use Global Installation?

Useful ito para sa command-line tools na gusto mong ma-access across different projects.

Example:

```bash
npm install -g nodemon
```

Pero important:

Hindi ibig sabihin na lahat ng command-line tools ay kailangang globally installed.

Maraming tools ang mas magandang i-install locally at patakbuhin gamit ang NPM scripts o npx.

## 9.7 Check Global Packages

Run:

```bash
npm list -g --depth=0
```

This displays globally installed top-level packages.

## 9.8 Check Global Installation Path

Run:

```bash
npm root -g
```

This displays the global node_modules location.

## LESSON 09 SUMMARY

- Local packages belong to a specific project.
- Global packages are installed in the general environment.
- Use local installation for project dependencies.
- Global installation is useful for certain command-line tools.
- Many CLI tools can also be executed using npx.

### LESSON 09 EXERCISE

1. Install a package locally.
2. Check your node_modules.
3. Install Nodemon globally.
4. Check global packages.
5. Compare local and global installation.

Questions:

1. What is local installation?
2. What is global installation?
3. What does `-g` mean?
4. Where are local packages installed?
5. Why are project dependencies usually installed locally?

---

# LESSON 10 — USING npx

## 10.1 What is npx?

Ang `npx` ay command-line tool na kasama sa modern versions ng NPM.

Ginagamit ito para mag-execute ng package binaries.

In simple terms:

**npm install = Install packages.**

**npx = Execute package commands.**

Hindi laging kailangan na permanently i-install globally ang isang CLI tool para magamit mo ito.

## 10.2 Understanding Package Binaries

Some NPM packages provide command-line executables.

Examples:

- Nodemon.
- Vite.
- ESLint.
- TypeScript compiler.
- Other CLI development tools.

Kapag locally installed ang package at may executable ito, karaniwang available ang executable sa:

```text
node_modules/.bin/
```

Puwede itong patakbuhin gamit ang NPM scripts or npx.

## 10.3 Using npx with a Local Package

Install Nodemon locally:

```bash
npm install nodemon --save-dev
```

Then execute:

```bash
npx nodemon app.js
```

Hindi mo kailangang i-install globally ang Nodemon para gumana ito.

Kapag may matching local executable, karaniwang iyon ang gagamitin ng npx.

## 10.4 Using npx with Packages Not Installed Locally

Example:

```bash
npx cowsay "Hello Node.js"
```

Depending on the NPM version and package availability, npx can fetch a package into an appropriate cache and execute its binary without adding it as a project dependency.

Important:

Huwag basta mag-execute ng unfamiliar packages.

Check the package name, publisher, documentation, and source before running it.

## 10.5 npx vs npm

| npm | npx |
|---|---|
| Package manager | Package executable runner |
| Installs packages | Executes package binaries |
| Manages dependencies | Runs CLI tools |
| Uses `npm install` | Uses `npx command-name` |
| Manages package.json scripts | Can run local or fetched package executables |

## 10.6 Using npx to Create a Vite Project

Ang Vite ay frontend development tool.

Puwede mong gamitin ang npx para mag-create ng project.

Example:

```bash
npm create vite@latest
```

Or:

```bash
npx create-vite@latest
```

Note:

Ang `npm create` ay NPM command para mag-run ng project creation package. Ang `npx` naman ay executable runner.

Follow the prompts para makagawa ng project.

Hindi pa natin kailangang aralin ang Vite deeply dahil Node.js muna ang focus natin.

## 10.7 npx vs Global Installation

Before:

```bash
npm install -g nodemon
```

Then:

```bash
nodemon app.js
```

Alternative:

Install locally:

```bash
npm install nodemon --save-dev
```

Then:

```bash
npx nodemon app.js
```

Or use an NPM script:

```json
{
  "scripts": {
    "dev": "nodemon app.js"
  }
}
```

Execute:

```bash
npm run dev
```

For most project-specific development tools, local installation plus NPM scripts is a good approach.

## LESSON 10 SUMMARY

- npx executes package binaries.
- It can use locally installed package executables.
- It can also fetch packages for execution.
- It reduces the need for global CLI installations.
- Always verify unfamiliar packages before executing them.

### LESSON 10 EXERCISE

1. Install Nodemon locally.
2. Execute Nodemon using npx.
3. Create a `dev` NPM script.
4. Execute Nodemon using `npm run dev`.
5. Compare the commands.

Questions:

1. What is npx?
2. What is the difference between npm and npx?
3. What is a package binary?
4. Where are local package executables commonly stored?
5. Why can npx be useful?
6. Does using npx always add a package to package.json?

---

# PHASE 02 — FINAL REVIEW

## 1. Knowledge Checklist

Before moving to Phase 03, make sure naiintindihan mo ang following concepts.

### NPM Fundamentals

- [ ] What is NPM?
- [ ] What is the NPM Registry?
- [ ] What is a package?
- [ ] What is a dependency?
- [ ] NPM vs Node.js.

### Project Configuration

- [ ] What is package.json?
- [ ] How to use `npm init`.
- [ ] How to use `npm init -y`.
- [ ] Understanding package properties.
- [ ] Dependencies vs devDependencies.
- [ ] Semantic Versioning.

### Package Management

- [ ] Installing packages.
- [ ] Uninstalling packages.
- [ ] Understanding node_modules.
- [ ] Understanding package-lock.json.
- [ ] npm install vs npm ci.

### Development Tools

- [ ] NPM Scripts.
- [ ] Local vs Global installation.
- [ ] Understanding package binaries.
- [ ] Using npx.

---

# PHASE 02 — PRACTICAL PROJECT

# PROJECT: NODE.JS PACKAGE MANAGER PRACTICE

**Goal:** Gumawa ng Node.js project na gumagamit ng external packages, NPM Scripts, at local dependencies.

## 1. Create Project Folder

Create:

```text
phase-02-project/
```

Open it in VS Code.

## 2. Initialize NPM

Run:

```bash
npm init -y
```

Expected files:

```text
phase-02-project/
│
└── package.json
```

## 3. Install Required Packages

Install Express:

```bash
npm install express
```

Install Nodemon:

```bash
npm install nodemon --save-dev
```

## 4. Create app.js

Create:

```text
app.js
```

Write this code:

```javascript
const express = require("express");

const app = express();

const PORT = 3000;

app.get("/", (req, res) => {
    res.send("Welcome to my Node.js Phase 02 Project!");
});

app.get("/about", (req, res) => {
    res.send("This is my first Express application.");
});

app.get("/profile", (req, res) => {
    res.json({
        name: "Your Name",
        age: 18,
        course: "Node.js Development"
    });
});

app.listen(PORT, () => {
    console.log(`Server is running at http://localhost:${PORT}`);
});
```

Change the sample profile information to your own test values.

## 5. Configure package.json

Modify your scripts:

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  }
}
```

Important:

Huwag palitan ang buong package.json ng incomplete snippet kung may existing dependencies ka na.

Idagdag lamang ang scripts sa existing package.json.

## 6. Run Your Application

Development mode:

```bash
npm run dev
```

Expected terminal output:

```text
Server is running at http://localhost:3000
```

Open your browser.

### Route 1 — Home

```text
http://localhost:3000/
```

Expected response:

```text
Welcome to my Node.js Phase 02 Project!
```

### Route 2 — About

```text
http://localhost:3000/about
```

Expected response:

```text
This is my first Express application.
```

### Route 3 — Profile

```text
http://localhost:3000/profile
```

Expected JSON response:

```json
{
    "name": "Your Name",
    "age": 18,
    "course": "Node.js Development"
}
```

## 7. Final Project Structure

Your project should look similar to this:

```text
phase-02-project/
│
├── node_modules/
│
├── app.js
│
├── package.json
│
├── package-lock.json
│
└── .gitignore
```

Create `.gitignore`:

```gitignore
node_modules/
```

---

# PHASE 02 — FINAL CHALLENGE

Try completing these tasks without looking at the previous lessons.

- [ ] Create a new Node.js project.
- [ ] Initialize NPM.
- [ ] Install Express.
- [ ] Install Nodemon as a development dependency.
- [ ] Create an app.js file.
- [ ] Import Express.
- [ ] Create three routes.
- [ ] Configure NPM Scripts.
- [ ] Run the application using `npm start`.
- [ ] Run the application using `npm run dev`.
- [ ] Understand your package.json.
- [ ] Understand your package-lock.json.
- [ ] Explain the purpose of node_modules.
- [ ] Explain the difference between npm and npx.

---

# PHASE 02 — COMPLETION

Congratulations!

Natapos mo na ang Phase 02 — NPM and Package Management.

At this point, dapat kaya mo nang:

1. Understand what NPM does.
2. Create and configure package.json.
3. Install and uninstall packages.
4. Understand project dependencies.
5. Understand node_modules.
6. Understand package-lock.json.
7. Create NPM Scripts.
8. Understand local and global packages.
9. Execute package binaries using npx.
10. Create a simple Express application using installed packages.

**IMPORTANT REMINDER:**

Hindi goal na kabisaduhin mo lahat ng NPM commands.

Ang goal ay maintindihan mo kung paano mina-manage ng Node.js project ang external libraries at dependencies.

---



