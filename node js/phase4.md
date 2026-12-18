# Phase 04 — File System (FS)

## Goal

Matutunan kung paano magbasa, gumawa, mag-update, mag-delete, at mag-rename ng files gamit ang Node.js.

---

# Lesson 01 — What is File System?

## 1.1 What is a File System?

Ang **File System (FS)** ay paraan kung paano inaayos at ini-store ng operating system ang files at folders sa computer.

Examples ng files:

- `notes.txt`
- `users.json`
- `index.html`
- `data.csv`

Sa Node.js, puwede nating gamitin ang built-in `fs` module para mag-manage ng files.

Halimbawa, puwedeng gumawa ng program na:

- Nagbabasa ng text file.
- Gumagawa ng bagong file.
- Nag-a-update ng existing file.
- Nagde-delete ng file.
- Nagbabasa at nagsusulat ng JSON data.

## 1.2 What is the FS Module?

Ang `fs` ay short for **File System**.

Built-in module ito ng Node.js, kaya hindi mo kailangang mag-install ng package gamit ang NPM.

Basic example:

```javascript
const fs = require("fs");
```

Kung ES Modules ang ginagamit mo:

```javascript
import fs from "node:fs";
```

**Important:** Sa phase na ito, gagamit tayo ng CommonJS (`require`) muna para mas madaling sundan. Pagkatapos, makikita rin natin ang `fs/promises`.

---

# Lesson 02 — Importing the FS Module

## 2.1 Importing FS

Gumawa ng bagong file:

`app.js`

```javascript
const fs = require("fs");

console.log("File System Module Loaded!");
```

Output:

```text
File System Module Loaded!
```

Hindi pa tayo nagbabasa o gumagawa ng file. Ini-import pa lang natin ang module.

## 2.2 Using Specific FS Methods

Maraming methods ang `fs` module. Ilan sa mga common methods:

| Method | Purpose |
|---|---|
| `readFile()` | Magbasa ng file |
| `writeFile()` | Gumawa o mag-overwrite ng file |
| `appendFile()` | Magdagdag ng content |
| `unlink()` | Mag-delete ng file |
| `rename()` | Mag-rename o maglipat ng file |
| `mkdir()` | Gumawa ng folder |
| `readdir()` | Mag-list ng files sa folder |
| `stat()` | Kumuha ng information tungkol sa file |

Example:

```javascript
const fs = require("fs");

console.log(typeof fs.readFile);
console.log(typeof fs.writeFile);
```

Output:

```text
function
function
```

---

# Lesson 03 — Reading Files

## 3.1 What is Reading a File?

Ang reading ay proseso ng pagkuha ng content mula sa isang existing file.

Halimbawa, mayroon kang file na `message.txt`.

Content ng `message.txt`:

```text
Hello from Node.js!
I am learning File System.
```

Gamit ang `readFile()`, puwede nating basahin ang content nito.

## 3.2 Using readFile()

```javascript
const fs = require("fs");

fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log("Error reading file:", error.message);
        return;
    }

    console.log(data);
});
```

Output:

```text
Hello from Node.js!
I am learning File System.
```

### Explanation

```javascript
fs.readFile("message.txt", "utf8", (error, data) => {
```

- `message.txt` — pangalan ng file na babasahin.
- `utf8` — encoding para mabasa natin ang content bilang text.
- `error` — naglalaman ng error kung may naging problema.
- `data` — naglalaman ng file content kapag successful.

Bakit may callback?

Dahil asynchronous ang `readFile()`. Hindi kailangang hintayin ng Node.js na matapos ang file operation bago magpatuloy sa ibang tasks.

## 3.3 Handling Errors

Paano kung wala ang file?

```javascript
const fs = require("fs");

fs.readFile("unknown.txt", "utf8", (error, data) => {
    if (error) {
        console.log("File not found!");
        return;
    }

    console.log(data);
});
```

Output:

```text
File not found!
```

**Important:** Laging mag-handle ng errors kapag nagbabasa ng files.

---

# Lesson 04 — Creating Files

## 4.1 What is Creating a File?

Puwede tayong gumawa ng bagong file gamit ang `writeFile()`.

Kung hindi pa existing ang file, gagawin ito ng Node.js.

Kung existing naman, papalitan nito ang dating content.

## 4.2 Using writeFile()

```javascript
const fs = require("fs");

fs.writeFile("notes.txt", "Hello Node.js!", (error) => {
    if (error) {
        console.log("Error creating file:", error.message);
        return;
    }

    console.log("File created successfully!");
});
```

Output:

```text
File created successfully!
```

Makikita mo ang bagong file:

```text
notes.txt
```

Content:

```text
Hello Node.js!
```

## 4.3 Writing Multiple Lines

```javascript
const fs = require("fs");

const content = `My Node.js Notes

1. Node.js uses JavaScript.
2. FS means File System.
3. writeFile() creates or overwrites files.
`;

fs.writeFile("notes.txt", content, (error) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("Notes saved!");
});
```

## 4.4 Important: writeFile() Overwrites Existing Content

Halimbawa, may `notes.txt` ka na may content na:

```text
Old content
```

Kapag ginawa mo ito:

```javascript
fs.writeFile("notes.txt", "New content", callback);
```

Magiging:

```text
New content
```

Mapapalitan ang dating content.

Kung gusto mong magdagdag lang, gamitin ang `appendFile()`.

---

# Lesson 05 — Updating Files

## 5.1 What is Updating a File?

Ang updating ay pagbabago o pagdaragdag ng content sa isang existing file.

May dalawang common ways:

1. `writeFile()` — papalitan ang buong content.
2. `appendFile()` — magdadagdag ng content sa dulo.

## 5.2 Using appendFile()

```javascript
const fs = require("fs");

fs.appendFile("notes.txt", "\nThis is another note.", (error) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("Content added successfully!");
});
```

Kung ang dating content ay:

```text
Hello Node.js!
```

Magiging:

```text
Hello Node.js!
This is another note.
```

## 5.3 Updating Using writeFile()

```javascript
const fs = require("fs");

const newContent = "This is the updated content.";

fs.writeFile("notes.txt", newContent, (error) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("File updated!");
});
```

Result:

```text
This is the updated content.
```

**Tandaan:**

- `writeFile()` — replace existing content.
- `appendFile()` — add content at the end.

---

# Lesson 06 — Deleting Files

## 6.1 What is Deleting a File?

Ang deleting ay permanenteng pag-alis ng file mula sa file system, depende sa operating system at storage behavior.

Sa Node.js, ginagamit ang `unlink()` para mag-delete ng file.

## 6.2 Using unlink()

```javascript
const fs = require("fs");

fs.unlink("notes.txt", (error) => {
    if (error) {
        console.log("Error deleting file:", error.message);
        return;
    }

    console.log("File deleted successfully!");
});
```

Output:

```text
File deleted successfully!
```

Kapag successful, wala na ang `notes.txt` sa folder.

## 6.3 Handling Missing Files

Kung wala ang file, magkakaroon ng error.

```javascript
const fs = require("fs");

fs.unlink("unknown.txt", (error) => {
    if (error) {
        console.log("Unable to delete file:", error.message);
        return;
    }

    console.log("File deleted!");
});
```

**Important:** Mag-ingat sa deletion. Siguraduhing tama ang file na dine-delete mo.

---

# Lesson 07 — Renaming Files

## 7.1 What is Renaming?

Ang renaming ay pagpapalit ng pangalan ng isang file.

Sa Node.js, ginagamit ang `rename()`.

## 7.2 Using rename()

Halimbawa, mayroon kang:

```text
old-notes.txt
```

Gusto mong palitan ang pangalan nito ng:

```text
new-notes.txt
```

Code:

```javascript
const fs = require("fs");

fs.rename("old-notes.txt", "new-notes.txt", (error) => {
    if (error) {
        console.log("Error renaming file:", error.message);
        return;
    }

    console.log("File renamed successfully!");
});
```

Output:

```text
File renamed successfully!
```

## 7.3 Renaming vs Moving

Puwede ring gamitin ang `rename()` para ilipat ang file sa ibang folder.

Example:

```javascript
const fs = require("fs");

fs.rename("notes.txt", "backup/notes.txt", (error) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("File moved successfully!");
});
```

**Note:** Dapat existing na ang destination folder na `backup`.

---

# Lesson 08 — Synchronous vs Asynchronous FS

Isa ito sa pinakamahalagang concepts sa Node.js.

## 8.1 What is Synchronous?

Ang synchronous operation ay ginagawa nang sunod-sunod.

Hihintayin munang matapos ang isang operation bago magpatuloy sa susunod na statement.

Example:

```javascript
const fs = require("fs");

console.log("Start");

const data = fs.readFileSync("message.txt", "utf8");

console.log(data);

console.log("End");
```

Possible output:

```text
Start
Hello from Node.js!
End
```

Ang `readFileSync()` ay synchronous version ng `readFile()`.

## 8.2 What is Asynchronous?

Ang asynchronous operation ay hindi kailangang i-block ang execution habang naghihintay sa file operation.

Example:

```javascript
const fs = require("fs");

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

Bakit nauna ang `End`?

Dahil hindi hinintay ng Node.js na matapos ang `readFile()` bago ipagpatuloy ang susunod na statement.

## 8.3 Comparison

| Synchronous | Asynchronous |
|---|---|
| Naghihintay matapos ang operation | Hindi bina-block ang execution habang naghihintay |
| May `Sync` sa method name | Karaniwang walang `Sync` |
| Mas madaling basahin sa simpleng scripts | Mas angkop sa maraming normal Node.js applications |
| Puwedeng mag-block ng event loop | Hindi bina-block ang event loop habang naghihintay sa I/O |

## 8.4 Common Sync Methods

| Asynchronous | Synchronous |
|---|---|
| `readFile()` | `readFileSync()` |
| `writeFile()` | `writeFileSync()` |
| `appendFile()` | `appendFileSync()` |
| `unlink()` | `unlinkSync()` |
| `rename()` | `renameSync()` |

**Best Practice:** Sa normal server applications, mas piliin ang asynchronous methods para hindi ma-block ang event loop ng Node.js.

---

# Lesson 09 — Working with JSON Files

## 9.1 What is JSON?

Ang **JSON (JavaScript Object Notation)** ay format na ginagamit para mag-store at mag-exchange ng structured data.

Example ng `user.json`:

```json
{
    "name": "Alex",
    "age": 17,
    "course": "Programming"
}
```

Madalas ginagamit ang JSON para mag-store ng:

- User information
- Product information
- Application settings
- Records
- Simple application data

## 9.2 Reading JSON Files

Gamitin ang `readFile()` para basahin ang JSON file.

```javascript
const fs = require("fs");

fs.readFile("user.json", "utf8", (error, data) => {
    if (error) {
        console.log(error.message);
        return;
    }

    const user = JSON.parse(data);

    console.log(user.name);
    console.log(user.age);
    console.log(user.course);
});
```

Output:

```text
Alex
17
Programming
```

### Explanation: JSON.parse()

Ang `JSON.parse()` ay nagko-convert ng JSON string into a JavaScript value, usually an object or array.

Example:

```javascript
const jsonData = '{"name":"Alex","age":17}';

const user = JSON.parse(jsonData);

console.log(user.name);
```

Output:

```text
Alex
```

## 9.3 Writing JSON Files

Paano kung gusto nating gumawa ng JSON file gamit ang JavaScript object?

Gamitin ang `JSON.stringify()`.

```javascript
const fs = require("fs");

const user = {
    name: "Alex",
    age: 17,
    course: "Programming"
};

const jsonData = JSON.stringify(user, null, 4);

fs.writeFile("user.json", jsonData, (error) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log("JSON file saved!");
});
```

Generated `user.json`:

```json
{
    "name": "Alex",
    "age": 17,
    "course": "Programming"
}
```

### Explanation: JSON.stringify()

```javascript
JSON.stringify(user, null, 4);
```

- `user` — object na iko-convert.
- `null` — walang custom replacer.
- `4` — number of spaces para sa indentation.

## 9.4 Updating JSON Data

Example: Basahin muna ang JSON, baguhin ang value, pagkatapos isulat ulit sa file.

```javascript
const fs = require("fs");

fs.readFile("user.json", "utf8", (error, data) => {
    if (error) {
        console.log(error.message);
        return;
    }

    const user = JSON.parse(data);

    user.course = "Backend Development";

    const updatedData = JSON.stringify(user, null, 4);

    fs.writeFile("user.json", updatedData, (writeError) => {
        if (writeError) {
            console.log(writeError.message);
            return;
        }

        console.log("User data updated!");
    });
});
```

Updated JSON:

```json
{
    "name": "Alex",
    "age": 17,
    "course": "Backend Development"
}
```

**Important:** Ang `JSON.parse()` ay maaaring mag-throw ng error kapag invalid ang JSON. Sa actual applications, magandang i-handle rin ang parsing errors gamit ang `try...catch`.

---

# Lesson 10 — fs/promises

## 10.1 What is fs/promises?

Sa mga previous lessons, gumamit tayo ng callback-based methods.

Example:

```javascript
fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log(error.message);
        return;
    }

    console.log(data);
});
```

Pero may mas convenient na paraan gamit ang **Promises**.

Ang `fs/promises` ay nagbibigay ng Promise-based versions ng maraming File System methods.

Import:

```javascript
const fs = require("fs/promises");
```

## 10.2 Reading Files with Promises

```javascript
const fs = require("fs/promises");

async function readMessage() {
    try {
        const data = await fs.readFile("message.txt", "utf8");

        console.log(data);
    } catch (error) {
        console.log("Error:", error.message);
    }
}

readMessage();
```

### Explanation

- `async` — ginagamit para makagawa ng async function.
- `await` — naghihintay sa Promise sa loob ng async function.
- `try` — code na susubukan patakbuhin.
- `catch` — hahawak sa error kapag may problema.

## 10.3 Creating Files with Promises

```javascript
const fs = require("fs/promises");

async function createFile() {
    try {
        await fs.writeFile("notes.txt", "Learning Node.js FS");

        console.log("File created!");
    } catch (error) {
        console.log(error.message);
    }
}

createFile();
```

## 10.4 Updating Files with Promises

```javascript
const fs = require("fs/promises");

async function updateFile() {
    try {
        await fs.appendFile("notes.txt", "\nLearning Promises!");

        console.log("File updated!");
    } catch (error) {
        console.log(error.message);
    }
}

updateFile();
```

## 10.5 Deleting Files with Promises

```javascript
const fs = require("fs/promises");

async function deleteFile() {
    try {
        await fs.unlink("notes.txt");

        console.log("File deleted!");
    } catch (error) {
        console.log(error.message);
    }
}

deleteFile();
```

## 10.6 Renaming Files with Promises

```javascript
const fs = require("fs/promises");

async function renameFile() {
    try {
        await fs.rename("old.txt", "new.txt");

        console.log("File renamed!");
    } catch (error) {
        console.log(error.message);
    }
}

renameFile();
```

## 10.7 Reading and Writing JSON with fs/promises

Ito ang mas organized na paraan ng pag-manage ng JSON files.

```javascript
const fs = require("fs/promises");

async function manageUser() {
    try {
        const data = await fs.readFile("user.json", "utf8");

        const user = JSON.parse(data);

        user.course = "Node.js";

        const updatedData = JSON.stringify(user, null, 4);

        await fs.writeFile("user.json", updatedData);

        console.log("User updated successfully!");
    } catch (error) {
        console.log("Error:", error.message);
    }
}

manageUser();
```

---

# Practice Exercises

Subukan mong sagutan ang exercises na ito bago pumunta sa final project.

## Exercise 01 — Create a File

Gumawa ng file na `profile.txt`.

Dapat laman nito ang:

```text
Name: Alex
Age: 17
Favorite Language: JavaScript
```

Requirements:

- Gamitin ang `fs.writeFile()`.
- Mag-display ng success message.
- Mag-handle ng errors.

## Exercise 02 — Read a File

Basahin ang `profile.txt`.

Requirements:

- Gamitin ang `fs.readFile()`.
- I-display ang buong content.
- Mag-handle ng errors.

## Exercise 03 — Append Content

Magdagdag ng bagong line sa `profile.txt`:

```text
Current Level: Beginner
```

Requirements:

- Gamitin ang `fs.appendFile()`.
- Huwag burahin ang existing content.

## Exercise 04 — Rename a File

Palitan ang pangalan ng:

```text
profile.txt
```

Into:

```text
student-profile.txt
```

Requirements:

- Gamitin ang `fs.rename()`.

## Exercise 05 — JSON File

Gumawa ng `student.json`.

Dapat mayroon itong:

```json
{
    "name": "Alex",
    "age": 17,
    "skills": ["HTML", "CSS", "JavaScript"]
}
```

Requirements:

- Gamitin ang `JSON.stringify()`.
- Gamitin ang `fs.writeFile()`.
- Basahin ulit ang file gamit ang `fs.readFile()`.
- Gamitin ang `JSON.parse()` para ma-access ang data.

## Exercise 06 — Promises

Ulitin ang Exercises 01 hanggang 05 gamit ang `fs/promises` at `async/await`.

---

# Final Project — Student File Manager

## Project Goal

Gumawa ng simple Student File Manager gamit ang Node.js at File System.

Ang program ay magse-save ng student records sa isang JSON file.

## Project Structure

```text
student-file-manager/
│
├── app.js
│
└── students.json
```

## Step 01 — Create students.json

```json
[]
```

Empty array muna dahil wala pang students.

## Step 02 — Create app.js

```javascript
const fs = require("fs/promises");

const FILE_NAME = "students.json";

async function readStudents() {
    try {
        const data = await fs.readFile(FILE_NAME, "utf8");

        return JSON.parse(data);
    } catch (error) {
        if (error.code === "ENOENT") {
            await fs.writeFile(FILE_NAME, "[]");
            return [];
        }

        throw error;
    }
}

async function saveStudents(students) {
    const data = JSON.stringify(students, null, 4);

    await fs.writeFile(FILE_NAME, data);
}

async function addStudent(name, age, course) {
    const students = await readStudents();

    const newStudent = {
        id: Date.now(),
        name: name,
        age: age,
        course: course
    };

    students.push(newStudent);

    await saveStudents(students);

    console.log("Student added successfully!");
}

async function viewStudents() {
    const students = await readStudents();

    if (students.length === 0) {
        console.log("No students found.");
        return;
    }

    console.log("\nSTUDENT LIST");

    students.forEach((student) => {
        console.log("--------------------");
        console.log("ID:", student.id);
        console.log("Name:", student.name);
        console.log("Age:", student.age);
        console.log("Course:", student.course);
    });
}

async function main() {
    try {
        await addStudent("Alex", 17, "Computer Science");
        await addStudent("Jordan", 16, "Information Technology");

        await viewStudents();
    } catch (error) {
        console.log("Application Error:", error.message);
    }
}

main();
```

## Step 03 — Run the Program

Sa terminal:

```bash
node app.js
```

Possible output:

```text
Student added successfully!
Student added successfully!

STUDENT LIST
--------------------
ID: 1760000000000
Name: Alex
Age: 17
Course: Computer Science
--------------------
ID: 1760000000001
Name: Jordan
Age: 16
Course: Information Technology
```

*Note: Ang ID values ay generated gamit ang `Date.now()`, kaya mag-iiba ang actual output.*

## Step 04 — Check students.json

Pagkatapos patakbuhin ang program, magiging ganito ang content ng `students.json`:

```json
[
    {
        "id": 1760000000000,
        "name": "Alex",
        "age": 17,
        "course": "Computer Science"
    },
    {
        "id": 1760000000001,
        "name": "Jordan",
        "age": 16,
        "course": "Information Technology"
    }
]
```

*Ang IDs sa actual file ay magkakaiba dahil dynamic silang ginagawa.*

## Project Challenges

Kapag gumagana na ang basic project, subukan mong idagdag ang mga features na ito:

1. **Search Student** — Hanapin ang student gamit ang ID.
2. **Update Student** — Baguhin ang name, age, o course.
3. **Delete Student** — Alisin ang student record.
4. **Prevent Duplicate IDs** — Siguraduhing walang duplicate student ID.
5. **Menu System** — Gumamit ng `readline` para makapili ang user ng action.

---

# Phase 04 — Summary

Pagkatapos ng phase na ito, dapat alam mo na kung paano:

- [ ] Ipaliwanag kung ano ang File System.
- [ ] I-import ang `fs` module.
- [ ] Magbasa ng files gamit ang `readFile()`.
- [ ] Gumawa ng files gamit ang `writeFile()`.
- [ ] Magdagdag ng content gamit ang `appendFile()`.
- [ ] Mag-delete ng files gamit ang `unlink()`.
- [ ] Mag-rename ng files gamit ang `rename()`.
- [ ] I-differentiate ang synchronous at asynchronous operations.
- [ ] Magbasa at magsulat ng JSON files.
- [ ] Gumamit ng `fs/promises`.
- [ ] Gumamit ng `async/await` sa file operations.

**Congratulations! Natapos mo na ang Phase 04 — File System (FS).**

Next recommended phase:


