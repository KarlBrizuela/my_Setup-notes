# Phase 11 – Events & Forms

Ang **Events** ay mga actions o pangyayari sa webpage na kayang ma-detect ng JavaScript. Halimbawa nito ang pag-click ng button, pag-type sa input field, paggalaw ng mouse, at pag-submit ng form.

Sa phase na ito, matututunan natin kung paano gawing interactive ang isang website gamit ang event listeners, event objects, event bubbling, form handling, at validation.

## Table of Contents

1. [Lesson 76 – Introduction to Events](#lesson-76--introduction-to-events)
2. [Lesson 77 – addEventListener()](#lesson-77--addeventlistener)
3. [Lesson 78 – Mouse and Keyboard Events](#lesson-78--mouse-and-keyboard-events)
4. [Lesson 79 – Event Object](#lesson-79--event-object)
5. [Lesson 80 – Event Bubbling and Delegation](#lesson-80--event-bubbling-and-delegation)
6. [Lesson 81 – Form Handling](#lesson-81--form-handling)
7. [Lesson 82 – Form Validation](#lesson-82--form-validation)
8. [Lesson 83 – Prevent Default](#lesson-83--prevent-default)

---

## Lesson 76 – Introduction to Events

### Purpose

Ang **Event** ay isang action na nangyayari sa webpage. Puwedeng manggaling ito sa user o sa browser.

Examples:
- Click – kapag pinindot ang button.
- Input – kapag nag-type ang user.
- Submit – kapag nag-submit ng form.
- Change – kapag binago ang value ng input.
- Mouseover – kapag inilagay ang mouse sa ibabaw ng element.

### Sample Code

```html
<button id="myButton">Click Me</button>
<p id="message"></p>

<script>
  const button = document.getElementById("myButton");
  const message = document.getElementById("message");

  button.onclick = function() {
    message.textContent = "Button was clicked!";
  };
</script>
```

### How It Works

1. Kinukuha natin ang button gamit ang `getElementById()`.
2. Ginagamit natin ang `onclick` para makinig sa click event.
3. Kapag na-click ang button, tatakbo ang function.
4. Magbabago ang text ng paragraph.

### Important Parts

| Code | Purpose |
|---|---|
| `onclick` | Nakikinig sa click event |
| `oninput` | Nakikinig sa pagbabago ng input |
| `onsubmit` | Nakikinig sa form submission |
| `onchange` | Nakikinig sa pagbabago ng value |

Ang event ang nagsisilbing signal sa JavaScript na may nangyaring action at kailangan nitong mag-execute ng code.

---

## Lesson 77 – addEventListener()

### Purpose

Ang `addEventListener()` ay ginagamit para mag-register ng event listener sa isang HTML element.

Mas flexible ito kaysa sa paggamit ng `onclick` dahil puwede kang maglagay ng multiple event listeners sa iisang element.

### Syntax

```javascript
element.addEventListener("event", function);
```

### Sample Code

```html
<button id="myButton">Click Me</button>

<script>
  const button = document.getElementById("myButton");

  button.addEventListener("click", function() {
    console.log("Button clicked!");
  });

  button.addEventListener("click", function() {
    console.log("Another event listener!");
  });
</script>
```

### How It Works

- `addEventListener()` – nag-a-attach ng event listener sa element.
- `"click"` – pangalan ng event na gusto nating bantayan.
- `function()` – code na tatakbo kapag nangyari ang event.

Kapag na-click ang button, parehong functions ang mae-execute.

### Removing an Event Listener

Puwede ring alisin ang event listener gamit ang `removeEventListener()`.

```javascript
const button = document.getElementById("myButton");

function showMessage() {
  console.log("Hello!");
}

button.addEventListener("click", showMessage);

// Remove the event listener
button.removeEventListener("click", showMessage);
```

**Important:** Kailangan mong gumamit ng named function para maalis ito gamit ang parehong function reference.

---

## Lesson 78 – Mouse and Keyboard Events

### Purpose

Ang Mouse at Keyboard Events ay ginagamit para ma-detect ang actions ng user gamit ang mouse at keyboard.

### Mouse Events

| Event | Description |
|---|---|
| `click` | Kapag nag-click |
| `dblclick` | Kapag nag-double click |
| `mousedown` | Kapag pinindot ang mouse button |
| `mouseup` | Kapag binitawan ang mouse button |
| `mouseover` | Kapag pumasok ang mouse sa element |
| `mouseout` | Kapag lumabas ang mouse sa element |
| `mousemove` | Kapag gumagalaw ang mouse |

### Sample Code – Mouse Event

```html
<button id="myButton">Hover or Click</button>

<script>
  const button = document.getElementById("myButton");

  button.addEventListener("mouseover", function() {
    console.log("Mouse is over the button!");
  });

  button.addEventListener("click", function() {
    console.log("Button clicked!");
  });
</script>
```

### Keyboard Events

| Event | Description |
|---|---|
| `keydown` | Kapag pinindot ang key |
| `keyup` | Kapag binitawan ang key |

### Sample Code – Keyboard Event

```html
<input type="text" id="username" placeholder="Type something">

<script>
  const input = document.getElementById("username");

  input.addEventListener("keydown", function(event) {
    console.log("Key pressed:", event.key);
  });

  input.addEventListener("keyup", function(event) {
    console.log("Key released:", event.key);
  });
</script>
```

### How It Works

Kapag nag-type ang user sa input field:

1. Nagti-trigger ang `keydown` kapag pinindot ang key.
2. Nagti-trigger ang `keyup` kapag binitawan ang key.
3. Makukuha natin ang key na pinindot gamit ang `event.key`.

Useful ito sa search fields, keyboard shortcuts, games, at interactive applications.

---

## Lesson 79 – Event Object

### Purpose

Ang **Event Object** ay isang object na awtomatikong ipinapasa ng browser sa event handler kapag may event na nangyari.

Naglalaman ito ng information tungkol sa event, gaya ng:
- Anong element ang nag-trigger ng event.
- Anong type ng event ang nangyari.
- Anong key ang pinindot.
- Saan naganap ang mouse click.

### Sample Code

```html
<button id="myButton">Click Me</button>

<script>
  const button = document.getElementById("myButton");

  button.addEventListener("click", function(event) {
    console.log(event.type);
    console.log(event.target);
  });
</script>
```

### How It Works

Kapag na-click ang button:

- `event` – parameter na tumatanggap ng Event Object.
- `event.type` – nagbibigay ng event type, tulad ng `"click"`.
- `event.target` – nagbibigay ng actual element na nag-trigger ng event.

### Useful Event Properties

| Property | Purpose |
|---|---|
| `event.type` | Type ng event |
| `event.target` | Element kung saan nagsimula ang event |
| `event.currentTarget` | Element kung saan naka-attach ang listener |
| `event.key` | Key na pinindot |
| `event.clientX` | Mouse X position sa viewport |
| `event.clientY` | Mouse Y position sa viewport |

### Example – Detecting Keyboard Input

```html
<input type="text" id="username">

<script>
  const input = document.getElementById("username");

  input.addEventListener("keydown", function(event) {
    console.log("You pressed:", event.key);
  });
</script>
```

**Important:** Hindi mo kailangang gumawa ng sarili mong Event Object. Browser na ang nagbibigay nito kapag nag-trigger ang event.

---

## Lesson 80 – Event Bubbling and Delegation

### Purpose

Ang **Event Bubbling** ay behavior kung saan ang event na nagsimula sa isang child element ay umaakyat sa mga parent elements nito.

Ang **Event Delegation** naman ay technique kung saan naglalagay tayo ng isang event listener sa parent element para ma-handle ang events ng mga child elements.

### Event Bubbling Example

```html
<div id="parent">
  <button id="child">Click Me</button>
</div>

<script>
  const parent = document.getElementById("parent");
  const child = document.getElementById("child");

  child.addEventListener("click", function() {
    console.log("Child clicked");
  });

  parent.addEventListener("click", function() {
    console.log("Parent clicked");
  });
</script>
```

### How It Works

Kapag na-click ang button, ang output ay:

```text
Child clicked
Parent clicked
```

Nagsisimula ang event sa button at umaakyat papunta sa parent element.

### Event Delegation Example

```html
<ul id="list">
  <li>Apple</li>
  <li>Banana</li>
  <li>Orange</li>
</ul>

<script>
  const list = document.getElementById("list");

  list.addEventListener("click", function(event) {
    if (event.target.tagName === "LI") {
      console.log("Selected:", event.target.textContent);
    }
  });
</script>
```

### How It Works

1. Isang event listener lang ang inilagay natin sa `<ul>`.
2. Kapag may na-click na `<li>`, aakyat ang click event sa parent.
3. Gagamitin ang `event.target` para malaman kung aling `<li>` ang na-click.
4. Ipi-print ang text ng napiling item.

### Why Use Event Delegation?

- Hindi kailangan ng individual event listener sa bawat child.
- Mas madaling i-manage ang maraming elements.
- Puwede nitong i-handle ang dynamically created elements.

**Important:** Magkaiba ang `event.target` at `event.currentTarget`. Ang `target` ang element na pinanggalingan ng event, samantalang ang `currentTarget` ang element na kasalukuyang nagpapatakbo ng event listener.

---

## Lesson 81 – Form Handling

### Purpose

Ang **Form Handling** ay proseso ng pagkuha at pag-process ng information na inilalagay ng user sa HTML forms.

Examples:
- Login forms
- Registration forms
- Contact forms
- Search forms

### Sample Code

```html
<form id="myForm">
  <input type="text" id="username" placeholder="Enter username">

  <button type="submit">Submit</button>
</form>

<p id="result"></p>

<script>
  const form = document.getElementById("myForm");
  const username = document.getElementById("username");
  const result = document.getElementById("result");

  form.addEventListener("submit", function(event) {
    event.preventDefault();

    const userValue = username.value;

    result.textContent = "Welcome, " + userValue;
  });
</script>
```

### How It Works

1. Kinukuha natin ang form at input element.
2. Naglalagay tayo ng `submit` event listener sa form.
3. Kapag nag-submit ang user, tatakbo ang function.
4. Kinukuha natin ang input value gamit ang `.value`.
5. Ipinapakita natin ang value sa paragraph.

### Important Parts

| Code | Purpose |
|---|---|
| `submit` | Event kapag nagsumite ng form |
| `.value` | Kinukuha ang value ng input |
| `event.preventDefault()` | Pinipigilan ang default form submission |
| `form.reset()` | Nililinis ang form fields |

### Example – Resetting a Form

```javascript
form.addEventListener("submit", function(event) {
  event.preventDefault();

  console.log(username.value);

  form.reset();
});
```

**Important:** Sa real-world applications, ang pagkuha ng form data ay hindi pa nangangahulugang nai-save na ito sa database. Kailangan pa itong ipadala sa backend o API kung gusto mong permanenteng ma-store ang information.

---

## Lesson 82 – Form Validation

### Purpose

Ang **Form Validation** ay proseso ng pag-check kung valid at kumpleto ang information bago ito tanggapin o ipadala.

Examples:
- Required ang username.
- Dapat valid ang email address.
- Dapat sapat ang haba ng password.
- Dapat magkapareho ang password at confirm password.

### Sample Code

```html
<form id="registerForm">
  <input type="text" id="username" placeholder="Username">
  <input type="email" id="email" placeholder="Email">

  <button type="submit">Register</button>
</form>

<p id="message"></p>

<script>
  const form = document.getElementById("registerForm");
  const username = document.getElementById("username");
  const email = document.getElementById("email");
  const message = document.getElementById("message");

  form.addEventListener("submit", function(event) {
    event.preventDefault();

    if (username.value.trim() === "") {
      message.textContent = "Username is required.";
      return;
    }

    if (email.value.trim() === "") {
      message.textContent = "Email is required.";
      return;
    }

    message.textContent = "Registration successful!";
  });
</script>
```

### How It Works

1. Kapag nag-submit ang form, iche-check ang username.
2. Ginagamit ang `.trim()` para alisin ang extra spaces sa simula at dulo.
3. Kapag empty ang username, magpapakita ng error at titigil ang function dahil sa `return`.
4. Kapag valid ang username, susunod namang iche-check ang email.
5. Kapag pumasa ang lahat ng checks, magpapakita ng success message.

### HTML Built-in Validation

May built-in validation din ang HTML.

```html
<form>
  <input type="text" required minlength="3">
  <input type="email" required>
  <input type="password" required minlength="8">

  <button type="submit">Submit</button>
</form>
```

| Attribute | Purpose |
|---|---|
| `required` | Hindi puwedeng empty |
| `minlength` | Minimum number of characters |
| `maxlength` | Maximum number of characters |
| `type="email"` | Checks email format |
| `min` | Minimum numeric value |
| `max` | Maximum numeric value |
| `pattern` | Custom validation pattern |

**Important Security Note:** Ang JavaScript validation sa frontend ay para sa user experience, pero hindi ito sapat para sa security. Dapat mag-validate rin ang backend dahil puwedeng i-bypass ang frontend validation.

---

## Lesson 83 – Prevent Default

### Purpose

Ang `preventDefault()` ay method na ginagamit para pigilan ang default behavior ng isang browser event.

Examples:
- Pagpigil sa automatic form submission.
- Pagpigil sa navigation ng link.
- Pagpigil sa default behavior ng isang form habang chine-check ang input.

### Sample Code – Prevent Form Submission

```html
<form id="myForm">
  <input type="text" placeholder="Enter your name">
  <button type="submit">Submit</button>
</form>

<script>
  const form = document.getElementById("myForm");

  form.addEventListener("submit", function(event) {
    event.preventDefault();

    console.log("Default form submission prevented!");
  });
</script>
```

### Sample Code – Prevent Link Navigation

```html
<a href="https://example.com" id="myLink">Visit Website</a>

<script>
  const link = document.getElementById("myLink");

  link.addEventListener("click", function(event) {
    event.preventDefault();

    console.log("Navigation prevented!");
  });
</script>
```

### How It Works

- `event` – Event Object na ipinasa ng browser.
- `preventDefault()` – Pinipigilan ang default action ng event.
- Hindi nito awtomatikong tinatanggal ang event listener o pinipigilan ang event bubbling.

### preventDefault() vs stopPropagation()

Magkaiba ang dalawang methods na ito:

| Method | Purpose |
|---|---|
| `preventDefault()` | Pinipigilan ang default browser behavior |
| `stopPropagation()` | Pinipigilan ang event na umakyat o kumalat sa ibang elements |

Example:

```javascript
button.addEventListener("click", function(event) {
  event.preventDefault();
  event.stopPropagation();
});
```

Gamitin ang `preventDefault()` kapag gusto mong kontrolin ang default behavior ng browser. Gamitin ang `stopPropagation()` kapag gusto mong pigilan ang event propagation.

---

## Phase 11 Summary

| Lesson | Topic | Main Purpose |
|---|---|---|
| 76 | Introduction to Events | Pag-detect ng user actions |
| 77 | addEventListener() | Pag-register ng event listeners |
| 78 | Mouse and Keyboard Events | Pag-detect ng mouse at keyboard actions |
| 79 | Event Object | Pagkuha ng event information |
| 80 | Event Bubbling and Delegation | Pag-handle ng events sa parent elements |
| 81 | Form Handling | Pagkuha at pag-process ng form data |
| 82 | Form Validation | Pag-check ng user input |
| 83 | Prevent Default | Pag-control sa default browser behavior |

## Key Takeaways

- Ang Events ang nagbibigay ng interactivity sa webpage.
- Ang `addEventListener()` ang recommended way para mag-attach ng event listeners.
- Ang Event Object ay nagbibigay ng information tungkol sa event.
- Ang Event Bubbling ay ang pag-akyat ng event mula child papuntang parent.
- Ang Event Delegation ay nakakatulong para ma-handle ang maraming child elements gamit ang isang parent listener.
- Ang Form Handling ay ginagamit para makuha at maproseso ang user input.
- Ang Form Validation ay tumutulong para masigurong tama at kumpleto ang data.
- Ang `preventDefault()` ay ginagamit para pigilan ang default browser behavior.
- Hindi sapat ang frontend validation para protektahan ang application; kailangan din ng backend validation.

