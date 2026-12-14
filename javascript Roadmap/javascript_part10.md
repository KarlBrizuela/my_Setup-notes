# Phase 10 – DOM Manipulation

## Introduction

Ang **DOM (Document Object Model)** ay isang representation ng HTML document na ginagawang object structure ng browser.

Sa pamamagitan ng DOM, kayang basahin at baguhin ng JavaScript ang HTML elements ng isang webpage.

For example, pwede mong:
- Palitan ang text ng isang heading.
- Baguhin ang kulay ng isang button.
- Mag-add ng bagong list item.
- Mag-delete ng HTML element.
- Mag-show o mag-hide ng content.
- Mag-navigate sa parent at child elements.

### Practical Uses

- Interactive navigation bars.
- Dynamic forms.
- To-do list applications.
- Calculators.
- Dashboards.
- Dynamic tables.
- Modal dialogs at dropdown menus.

---

## Table of Contents

1. [Lesson 66 – Introduction to DOM](#lesson-66--introduction-to-dom)
2. [Lesson 67 – getElementById()](#lesson-67--getelementbyid)
3. [Lesson 68 – querySelector()](#lesson-68--queryselector)
4. [Lesson 69 – querySelectorAll()](#lesson-69--queryselectorall)
5. [Lesson 70 – Changing HTML Content](#lesson-70--changing-html-content)
6. [Lesson 71 – Changing CSS Styles](#lesson-71--changing-css-styles)
7. [Lesson 72 – Creating HTML Elements](#lesson-72--creating-html-elements)
8. [Lesson 73 – Removing HTML Elements](#lesson-73--removing-html-elements)
9. [Lesson 74 – classList](#lesson-74--classlist)
10. [Lesson 75 – DOM Traversal](#lesson-75--dom-traversal)

---

## Lesson 66 – Introduction to DOM

### Purpose

Matutunan kung ano ang DOM at kung paano nagiging accessible sa JavaScript ang HTML elements.

### Sample Code

HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>DOM Introduction</title>
</head>
<body>
    <h1 id="title">Hello World</h1>

    <script src="script.js"></script>
</body>
</html>
```

JavaScript (`script.js`):

```javascript
const title = document.getElementById("title");

console.log(title);
```

### How It Works

Ang `document` ay kumakatawan sa webpage na naka-load sa browser.

Ang `getElementById()` ay isang DOM method na ginagamit para hanapin ang HTML element gamit ang ID nito.

### Understanding the DOM Structure

Example HTML:

```html
<body>
    <h1>Hello</h1>

    <p>Welcome to JavaScript</p>
</body>
```

Conceptual DOM structure:

```text
document
   |
  html
   |
  body
   |
   |--- h1
   |     |
   |   "Hello"
   |
   |--- p
         |
       "Welcome to JavaScript"
```

Ang HTML elements ay nagiging nodes sa DOM tree.

### Important Concept

Hindi direktang binabago ng JavaScript ang original HTML source file. Binabago nito ang DOM representation na ginagamit ng browser para i-display ang webpage.

---

## Lesson 67 – getElementById()

### Purpose

Matutunan kung paano kunin ang isang HTML element gamit ang unique ID nito.

### Sample Code

HTML:

```html
<h1 id="heading">Hello World</h1>
<p id="description">Learning JavaScript</p>
```

JavaScript:

```javascript
const heading = document.getElementById("heading");
const description = document.getElementById("description");

console.log(heading);
console.log(description);
```

### How It Works

```javascript
document.getElementById("heading");
```

Breakdown:

- `document` – current HTML document.
- `getElementById()` – method para maghanap ng element.
- `"heading"` – ID ng target element.

### Changing the Element

```javascript
const heading = document.getElementById("heading");

heading.textContent = "Welcome to My Website";
```

Result: Magiging `Welcome to My Website` ang heading.

### Important Concept

Ang ID ay dapat unique sa isang HTML document.

Kapag walang element na may matching ID, magre-return ang method ng `null`.

```javascript
const result = document.getElementById("unknown");

console.log(result);
```

Output: `null`

---

## Lesson 68 – querySelector()

### Purpose

Matutunan kung paano kumuha ng HTML element gamit ang CSS selectors.

Ang `querySelector()` ay nagre-return ng first matching element.

### Sample Code

HTML:

```html
<h1 id="title">Hello World</h1>

<p class="description">First paragraph</p>
<p class="description">Second paragraph</p>

<button>Click Me</button>
```

JavaScript:

```javascript
const title = document.querySelector("#title");
const description = document.querySelector(".description");
const button = document.querySelector("button");

console.log(title);
console.log(description);
console.log(button);
```

### How It Works

Gumagamit ang `querySelector()` ng CSS selector syntax.

| Selector | Meaning |
|---|---|
| `#title` | Element with ID = title |
| `.description` | Element with class = description |
| `p` | All paragraph elements, pero first match lang ang ibabalik |
| `button` | First button element |

### Example: Changing First Matching Element

```javascript
const paragraph = document.querySelector(".description");

paragraph.textContent = "Updated paragraph";
```

Ang unang paragraph lang na may class na `description` ang mababago.

### Important Concept

Kapag walang matching element, `null` ang return value ng `querySelector()`.

---

## Lesson 69 – querySelectorAll()

### Purpose

Matutunan kung paano kumuha ng lahat ng HTML elements na tumutugma sa isang CSS selector.

Unlike `querySelector()`, ang `querySelectorAll()` ay nagre-return ng lahat ng matching elements bilang isang static NodeList.

### Sample Code

HTML:

```html
<p class="message">First message</p>
<p class="message">Second message</p>
<p class="message">Third message</p>
```

JavaScript:

```javascript
const messages = document.querySelectorAll(".message");

console.log(messages);
```

### Accessing Elements

```javascript
console.log(messages[0]);
console.log(messages[1]);
console.log(messages[2]);
```

Gumagamit ito ng zero-based indexing tulad ng arrays.

### Using forEach()

```javascript
const messages = document.querySelectorAll(".message");

messages.forEach(function(message) {
    console.log(message.textContent);
});
```

### Changing All Elements

```javascript
const messages = document.querySelectorAll(".message");

messages.forEach(function(message) {
    message.style.color = "blue";
});
```

Lahat ng matching paragraphs ay magiging blue ang text.

### querySelector vs querySelectorAll

| Method | Return Value | Result |
|---|---|---|
| `querySelector()` | Element or null | First matching element |
| `querySelectorAll()` | Static NodeList | All matching elements |

Important: Ang NodeList mula sa `querySelectorAll()` ay static. Hindi ito automatic na nag-a-update kapag may bagong element na idinagdag pagkatapos ng selection.

---

## Lesson 70 – Changing HTML Content

### Purpose

Matutunan kung paano baguhin ang text o HTML content ng isang element gamit ang JavaScript.

### Sample Code

HTML:

```html
<h1 id="title">Old Title</h1>

<div id="container">
    <p>Old Content</p>
</div>
```

JavaScript:

```javascript
const title = document.getElementById("title");

title.textContent = "New Title";
```

Result: Papalitan ang heading text ng `New Title`.

### 1. textContent

Ginagamit para mag-set o kumuha ng text content.

```javascript
const title = document.querySelector("#title");

title.textContent = "Welcome Karl";
```

Kapag may HTML tags sa string, ituturing ang mga ito bilang ordinary text.

```javascript
title.textContent = "<strong>Hello</strong>";
```

Hindi magiging bold ang text. Literal na ipapakita ang tags.

### 2. innerHTML

Ginagamit para mag-set o kumuha ng HTML markup sa loob ng element.

```javascript
const container = document.querySelector("#container");

container.innerHTML = "<h2>New Heading</h2><p>New paragraph</p>";
```

Magiging actual HTML elements ang inserted markup.

### 3. innerText

Ginagamit para kumuha o mag-set ng rendered text content.

```javascript
const title = document.querySelector("#title");

title.innerText = "Updated Heading";
```

### Comparison

| Property | Purpose |
|---|---|
| `textContent` | Gets or sets text content |
| `innerText` | Gets or sets rendered text |
| `innerHTML` | Gets or sets HTML markup |

### Important Security Note

Mag-ingat sa paggamit ng `innerHTML` kapag ang content ay galing sa user input o untrusted sources.

Halimbawa, kung directly mong ilalagay ang user-provided HTML sa `innerHTML`, maaari itong mag-introduce ng Cross-Site Scripting (XSS) vulnerability.

Para sa plain user input, mas safe gamitin ang `textContent`.

---

## Lesson 71 – Changing CSS Styles

### Purpose

Matutunan kung paano baguhin ang CSS styles ng HTML elements gamit ang JavaScript.

Useful ito para sa dynamic interfaces, animations, themes, at interactive components.

### Sample Code

HTML:

```html
<h1 id="title">Hello World</h1>
```

JavaScript:

```javascript
const title = document.getElementById("title");

title.style.color = "blue";
title.style.backgroundColor = "lightgray";
title.style.fontSize = "30px";
```

### How It Works

```javascript
title.style.color = "blue";
```

Ang `style` property ay ginagamit para baguhin ang inline CSS style ng element.

### CSS Property Naming

Kapag JavaScript ang ginagamit, camelCase ang CSS property names.

| CSS | JavaScript |
|---|---|
| `background-color` | `backgroundColor` |
| `font-size` | `fontSize` |
| `border-radius` | `borderRadius` |
| `margin-top` | `marginTop` |
| `text-align` | `textAlign` |

### Changing Multiple Styles

```javascript
const button = document.querySelector("button");

button.style.backgroundColor = "green";
button.style.color = "white";
button.style.padding = "10px 20px";
button.style.borderRadius = "8px";
```

### Better Approach: CSS Classes

Kapag maraming styles ang kailangang baguhin, mas organized kung CSS classes ang gagamitin.

CSS:

```css
.dark-mode {
    background-color: #222;
    color: white;
}
```

JavaScript:

```javascript
document.body.classList.add("dark-mode");
```

Mas madaling i-maintain ito kaysa mag-set ng maraming inline styles gamit ang JavaScript.

---

## Lesson 72 – Creating HTML Elements

### Purpose

Matutunan kung paano gumawa ng bagong HTML elements dynamically gamit ang JavaScript.

Useful ito sa to-do lists, dynamic tables, comments, product cards, at notifications.

### Sample Code

HTML:

```html
<div id="container"></div>
```

JavaScript:

```javascript
const container = document.getElementById("container");

const paragraph = document.createElement("p");

paragraph.textContent = "This is a new paragraph";

container.appendChild(paragraph);
```

### How It Works

**1. Select Parent Element**

```javascript
const container = document.getElementById("container");
```

Ito ang magiging parent container ng bagong element.

**2. Create Element**

```javascript
const paragraph = document.createElement("p");
```

Gumagawa ito ng bagong paragraph element sa memory. Hindi pa ito visible sa webpage.

**3. Add Content**

```javascript
paragraph.textContent = "This is a new paragraph";
```

Nilalagyan natin ng text ang bagong paragraph.

**4. Insert Element**

```javascript
container.appendChild(paragraph);
```

Dito na idinadagdag ang paragraph sa DOM.

### Other Insertion Methods

```javascript
container.append(paragraph);
```

Pwede ring gumamit ng:

- `append()` – inserts content at the end.
- `prepend()` – inserts content at the beginning.
- `before()` – inserts content before an element.
- `after()` – inserts content after an element.

### Example: Creating a List Item

HTML:

```html
<ul id="list"></ul>
```

JavaScript:

```javascript
const list = document.getElementById("list");

const item = document.createElement("li");

item.textContent = "Learn JavaScript";

list.appendChild(item);
```

---

## Lesson 73 – Removing HTML Elements

### Purpose

Matutunan kung paano mag-remove ng HTML elements sa DOM.

Useful ito kapag may delete buttons, removing tasks, deleting comments, o pag-clear ng dynamic content.

### Sample Code

HTML:

```html
<p id="message">This message will be removed.</p>
```

JavaScript:

```javascript
const message = document.getElementById("message");

message.remove();
```

### How It Works

```javascript
message.remove();
```

Tinatanggal nito ang selected element mula sa DOM.

### Removing a Child Element

HTML:

```html
<div id="container">
    <p id="message">Hello World</p>
</div>
```

JavaScript:

```javascript
const container = document.getElementById("container");
const message = document.getElementById("message");

container.removeChild(message);
```

Dito, parent element ang ginagamit para tanggalin ang child element.

### Clearing All Content

```javascript
const container = document.getElementById("container");

container.innerHTML = "";
```

Tinatanggal nito ang lahat ng child content sa container.

Note: Gamitin lang ito kung talagang gusto mong i-clear ang buong content. Mawawala rin ang child elements at associated event listeners ng mga tinanggal na elements.

---

## Lesson 74 – classList

### Purpose

Matutunan kung paano mag-add, remove, toggle, at check ng CSS classes gamit ang `classList`.

Mas organized ito kaysa paulit-ulit na baguhin ang inline styles.

### Sample Code

HTML:

```html
<h1 id="title">Hello World</h1>
```

CSS:

```css
.active {
    color: green;
    font-weight: bold;
}

.hidden {
    display: none;
}
```

JavaScript:

```javascript
const title = document.getElementById("title");

title.classList.add("active");
```

### Common classList Methods

**1. add()**

Nagdadagdag ng CSS class.

```javascript
title.classList.add("active");
```

**2. remove()**

Nagtatanggal ng CSS class.

```javascript
title.classList.remove("active");
```

**3. toggle()**

Kapag wala ang class, idadagdag ito. Kapag existing na, tatanggalin ito.

```javascript
title.classList.toggle("hidden");
```

**4. contains()**

Nagche-check kung existing ang class.

```javascript
console.log(title.classList.contains("active"));
```

Returns `true` or `false`.

**5. replace()**

Pinapalitan ang isang class ng another class.

```javascript
title.classList.replace("active", "hidden");
```

### Practical Example: Dark Mode Toggle

HTML:

```html
<button id="themeButton">Toggle Theme</button>
```

CSS:

```css
.dark-mode {
    background-color: #222;
    color: white;
}
```

JavaScript:

```javascript
const themeButton = document.getElementById("themeButton");

themeButton.addEventListener("click", function() {
    document.body.classList.toggle("dark-mode");
});
```

Every time na i-click ang button, mag-a-add o magre-remove ang `dark-mode` class.

---

## Lesson 75 – DOM Traversal

### Purpose

Matutunan kung paano mag-navigate sa DOM tree para ma-access ang parent, child, at sibling elements.

Useful ito kapag kailangan mong maghanap ng related elements without selecting each one individually.

### Sample Code

HTML:

```html
<div id="container">
    <h2>My List</h2>

    <ul>
        <li>HTML</li>
        <li id="javascript">JavaScript</li>
        <li>CSS</li>
    </ul>
</div>
```

JavaScript:

```javascript
const item = document.getElementById("javascript");

console.log(item.parentElement);
console.log(item.nextElementSibling);
console.log(item.previousElementSibling);
```

### 1. Parent Traversal

Ginagamit para ma-access ang parent element.

```javascript
console.log(item.parentElement);
```

Result: Ang `<ul>` element.

### 2. Children Traversal

Ginagamit para ma-access ang child elements ng isang parent.

```javascript
const container = document.getElementById("container");

console.log(container.children);
```

Ang `children` ay nagre-return ng HTMLCollection ng child elements.

### 3. First Element Child

```javascript
console.log(container.firstElementChild);
```

Result: Ang unang child element ng container.

### 4. Last Element Child

```javascript
console.log(container.lastElementChild);
```

Result: Ang huling child element ng container.

### 5. Next Element Sibling

```javascript
console.log(item.nextElementSibling);
```

Result: Ang next `<li>` element, which is CSS.

### 6. Previous Element Sibling

```javascript
console.log(item.previousElementSibling);
```

Result: Ang previous `<li>` element, which is HTML.

### Common DOM Traversal Properties

| Property | Purpose |
|---|---|
| `parentElement` | Gets the parent element |
| `children` | Gets child elements |
| `firstElementChild` | Gets the first child element |
| `lastElementChild` | Gets the last child element |
| `nextElementSibling` | Gets the next sibling element |
| `previousElementSibling` | Gets the previous sibling element |

### Element vs Node

May difference ang `children` at `childNodes`.

- `children` – element nodes lang ang kinukuha.
- `childNodes` – kasama ang text nodes, comments, at element nodes.

Example:

```javascript
const container = document.getElementById("container");

console.log(container.children);
console.log(container.childNodes);
```

Kapag may spaces o line breaks sa HTML, maaari ring magkaroon ng text nodes sa `childNodes`.

---

## Phase 10 Summary

| Lesson | Topic | Main Concept |
|---|---|---|
| 66 | Introduction to DOM | Understanding the DOM tree |
| 67 | getElementById() | Selecting by ID |
| 68 | querySelector() | Selecting the first matching element |
| 69 | querySelectorAll() | Selecting all matching elements |
| 70 | Changing HTML Content | Updating text and HTML |
| 71 | Changing CSS Styles | Updating element styles |
| 72 | Creating HTML Elements | Creating and inserting elements |
| 73 | Removing HTML Elements | Removing elements from DOM |
| 74 | classList | Managing CSS classes |
| 75 | DOM Traversal | Navigating DOM relationships |

## Key Takeaways

After completing this phase, dapat naiintindihan mo na:

1. Ang DOM ang nagbibigay sa JavaScript ng access sa HTML document.
2. Ang `getElementById()` at `querySelector()` ay ginagamit para pumili ng elements.
3. Ang `querySelectorAll()` ay ginagamit para kumuha ng multiple matching elements.
4. Ang `textContent` at `innerHTML` ay ginagamit para baguhin ang content.
5. Ang `style` property ay ginagamit para baguhin ang inline CSS.
6. Ang `createElement()` ay ginagamit para gumawa ng new HTML elements.
7. Ang `remove()` ay ginagamit para magtanggal ng elements.
8. Ang `classList` ay ginagamit para mag-manage ng CSS classes.
9. Ang DOM Traversal ay ginagamit para mag-navigate sa parent, child, at sibling elements.

**Important:** Ang DOM Manipulation ang foundation ng interactive frontend development. Kapag naiintindihan mo ito, mas madali nang gumawa ng dynamic interfaces gamit ang JavaScript.

---



