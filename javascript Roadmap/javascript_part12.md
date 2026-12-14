# Phase 12 – Browser APIs & Storage

Ang **Browser APIs** ay mga built-in features ng web browser na puwedeng gamitin ng JavaScript para makipag-interact sa browser at sa device ng user.

Sa phase na ito, matututunan natin kung paano gamitin ang `window` object, mag-save ng data gamit ang Local Storage at Session Storage, gumamit ng Cookies, mag-set ng timers, mag-navigate sa browser, at gumamit ng Clipboard API.

## Table of Contents

1. [Lesson 84 – Window and Browser Objects](#lesson-84--window-and-browser-objects)
2. [Lesson 85 – Local Storage](#lesson-85--local-storage)
3. [Lesson 86 – Session Storage](#lesson-86--session-storage)
4. [Lesson 87 – Cookies](#lesson-87--cookies)
5. [Lesson 88 – Timers (setTimeout / setInterval)](#lesson-88--timers-settimeout--setinterval)
6. [Lesson 89 – Browser Location and History](#lesson-89--browser-location-and-history)
7. [Lesson 90 – Clipboard and Other Browser APIs](#lesson-90--clipboard-and-other-browser-apis)

---

## Lesson 84 – Window and Browser Objects

### Purpose

Ang `window` object ay ang global object ng browser environment. Dito matatagpuan ang maraming browser-related properties at methods na ginagamit ng JavaScript.

Kapag gumagawa ka ng JavaScript sa browser, maraming functions tulad ng `alert()`, `setTimeout()`, at `localStorage` ang available sa pamamagitan ng `window`.

### Sample Code

```javascript
console.log(window);
console.log(window.innerWidth);
console.log(window.innerHeight);

window.alert("Welcome to my website!");
```

### How It Works

- `window` – kumakatawan sa browser window.
- `window.innerWidth` – width ng browser viewport.
- `window.innerHeight` – height ng browser viewport.
- `window.alert()` – nagpapakita ng alert dialog.

### Common Window Properties and Methods

| Property / Method | Purpose |
|---|---|
| `window.innerWidth` | Viewport width |
| `window.innerHeight` | Viewport height |
| `window.location` | Current page URL information |
| `window.history` | Browser history controls |
| `window.localStorage` | Access sa Local Storage |
| `window.sessionStorage` | Access sa Session Storage |
| `window.alert()` | Displays an alert |
| `window.confirm()` | Displays a confirmation dialog |
| `window.prompt()` | Requests user input |
| `window.open()` | Opens a new browsing context, subject to browser restrictions |

### Example – Confirm Dialog

```javascript
const answer = window.confirm("Do you want to continue?");

if (answer) {
  console.log("User clicked OK");
} else {
  console.log("User clicked Cancel");
}
```

### Important Concept: window vs document

Magkaugnay ang `window` at `document`, pero magkaiba ang kanilang responsibilities.

- `window` – kumakatawan sa browser window at browser-related features.
- `document` – kumakatawan sa HTML document na naka-load sa browser.

Example:

```javascript
console.log(window.document);
console.log(document.title);
```

Ang `document` ay property ng `window`, kaya puwede mong gamitin ang `document` nang direkta sa browser.

---

## Lesson 85 – Local Storage

### Purpose

Ang **Local Storage** ay browser storage na ginagamit para mag-save ng data kahit isara o i-restart ang browser.

Nananatili ang data hanggang manual itong burahin o tanggalin ng application.

Useful ito para sa:
- Theme preferences
- User settings
- Shopping cart data
- Temporary application preferences

### Sample Code

```javascript
// Save data
localStorage.setItem("username", "Karl");

// Get data
const username = localStorage.getItem("username");

console.log(username);

// Remove specific data
localStorage.removeItem("username");

// Remove all data from this origin's local storage
localStorage.clear();
```

### How It Works

| Method | Purpose |
|---|---|
| `setItem(key, value)` | Saves data |
| `getItem(key)` | Retrieves data |
| `removeItem(key)` | Removes specific data |
| `clear()` | Removes all Local Storage entries for the current origin |

### Important: Local Storage Stores Strings

Ang Local Storage ay string-based. Kung object o array ang gusto mong i-save, kailangan mong gamitin ang `JSON.stringify()`.

### Example – Saving an Object

```javascript
const user = {
  name: "Karl",
  age: 21,
  course: "BSIT"
};

// Convert object into JSON string
localStorage.setItem("user", JSON.stringify(user));

// Retrieve and convert back into object
const savedUser = JSON.parse(localStorage.getItem("user"));

console.log(savedUser.name);
console.log(savedUser.age);
```

### How It Works

1. Gumawa tayo ng JavaScript object.
2. Ginamit ang `JSON.stringify()` para gawing string ang object.
3. In-save ito sa Local Storage.
4. Kinuha ulit gamit ang `getItem()`.
5. Ginamit ang `JSON.parse()` para maibalik ito bilang JavaScript object.

**Important Security Note:** Huwag mag-store ng passwords, authentication secrets, o sensitive information sa Local Storage. Puwedeng ma-access ang data nito ng JavaScript na tumatakbo sa parehong origin, kaya vulnerable ito kapag may XSS vulnerability ang application.

---

## Lesson 86 – Session Storage

### Purpose

Ang **Session Storage** ay browser storage na ginagamit para mag-save ng data sa loob ng isang browser tab session.

Karaniwang nawawala ang data kapag isinara ang tab o window na may session.

Useful ito para sa:
- Temporary form data
- Multi-step forms
- Temporary filters
- Data na kailangan lang habang bukas ang isang tab

### Sample Code

```javascript
// Save data
sessionStorage.setItem("username", "Karl");

// Get data
const username = sessionStorage.getItem("username");

console.log(username);

// Remove specific data
sessionStorage.removeItem("username");

// Clear all session storage entries for this tab and origin
sessionStorage.clear();
```

### How It Works

Pareho ang basic methods ng Local Storage at Session Storage.

| Method | Purpose |
|---|---|
| `setItem()` | Saves data |
| `getItem()` | Retrieves data |
| `removeItem()` | Removes specific data |
| `clear()` | Removes all entries |

### Local Storage vs Session Storage

| Feature | Local Storage | Session Storage |
|---|---|---|
| Data lifetime | Persistent | Tab session |
| Survives browser restart | Usually yes | No |
| Shared across tabs | Same origin storage is shared | Separate per tab |
| Storage format | Strings | Strings |
| Common use | Preferences | Temporary tab data |

### Example – Saving Temporary Form Data

```javascript
const username = "Karl";

sessionStorage.setItem("currentUser", username);

const currentUser = sessionStorage.getItem("currentUser");

console.log(currentUser);
```

**Important:** Ang Session Storage ay hindi permanent storage. Huwag itong gamitin para sa data na kailangang manatili kahit isara ang browser tab.

---

## Lesson 87 – Cookies

### Purpose

Ang **Cookies** ay maliliit na pieces of data na ini-store ng browser para sa isang website.

Madalas itong ginagamit para sa:
- Session management
- User preferences
- Website settings
- Tracking, depende sa website at consent settings

Isa sa mga importanteng features ng Cookies ay puwede silang awtomatikong ipadala ng browser sa server kasama ng HTTP requests kapag tugma ang kanilang domain, path, at iba pang rules.

### Sample Code – Creating a Cookie

```javascript
document.cookie = "username=Karl; max-age=3600; path=/";
```

### How It Works

- `username=Karl` – cookie name at value.
- `max-age=3600` – cookie lifetime in seconds (1 hour).
- `path=/` – available ang cookie sa buong website path.

### Reading Cookies

```javascript
console.log(document.cookie);
```

Ang `document.cookie` ay nagbibigay ng string na naglalaman ng cookies na accessible sa current page.

### Deleting a Cookie

```javascript
document.cookie = "username=; max-age=0; path=/";
```

Para matanggal ang cookie, kailangang tumugma ang path at domain settings sa cookie na gusto mong burahin.

### Common Cookie Attributes

| Attribute | Purpose |
|---|---|
| `expires` | Sets expiration date |
| `max-age` | Sets lifetime in seconds |
| `path` | Defines the URL path where cookie is available |
| `domain` | Defines the domain scope |
| `secure` | Sends cookie only over HTTPS |
| `samesite` | Controls cross-site cookie behavior |
| `httponly` | Prevents JavaScript access to the cookie |

### Example – Cookie with Security Attributes

```javascript
document.cookie =
  "theme=dark; max-age=3600; path=/; Secure; SameSite=Lax";
```

### Important Security Note

Hindi lahat ng cookie ay dapat gawin gamit ang `document.cookie`.

- Ang `HttpOnly` cookies ay hindi puwedeng basahin o baguhin gamit ang JavaScript.
- Ang `Secure` cookies ay ipinapadala lamang sa HTTPS connections.
- Ang `SameSite` ay tumutulong sa pag-control ng cross-site cookie requests.

Para sa sensitive authentication sessions, mas mainam na ang server ang mag-set ng secure, `HttpOnly` cookies kaysa mag-store ng session secrets sa JavaScript-accessible storage.

---

## Lesson 88 – Timers (setTimeout / setInterval)

### Purpose

Ang Timers ay ginagamit para magpatakbo ng JavaScript code pagkatapos ng isang delay o paulit-ulit sa isang interval.

Dalawang common timer functions ang:
- `setTimeout()`
- `setInterval()`

### 1. setTimeout()

Ang `setTimeout()` ay nagpapatakbo ng function nang isang beses pagkatapos ng specified delay.

### Sample Code

```javascript
console.log("Start");

setTimeout(function() {
  console.log("This message appears later");
}, 2000);

console.log("End");
```

### Output

```text
Start
End
This message appears later
```

### How It Works

- First argument – function na tatakbo.
- Second argument – delay in milliseconds.
- `2000` milliseconds = 2 seconds.

Hindi nito pinapatigil ang buong JavaScript program habang naghihintay. I-schedule lang nito ang callback para tumakbo kapag available na ang event loop.

### 2. setInterval()

Ang `setInterval()` ay nagpapatakbo ng function repeatedly base sa specified interval.

### Sample Code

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

### How It Works

1. Nagsisimula ang `count` sa 1.
2. Every 1000 milliseconds, tatakbo ang callback.
3. Ipi-print ang current count.
4. Dadagdagan ang count.
5. Kapag lumampas sa 5, ititigil ang interval.

### Timer Methods

| Method | Purpose |
|---|---|
| `setTimeout()` | Runs once after a delay |
| `setInterval()` | Runs repeatedly |
| `clearTimeout()` | Cancels a scheduled timeout |
| `clearInterval()` | Cancels a scheduled interval |

**Important:** Ang timer delay ay minimum waiting time, hindi guaranteed exact execution time. Puwedeng ma-delay ang callback dahil sa browser workload o event loop.

---

## Lesson 89 – Browser Location and History

### Purpose

Ang Browser Location at History APIs ay nagbibigay ng paraan para malaman ang current URL at makontrol ang browser navigation gamit ang JavaScript.

### 1. Location Object

Ang `window.location` ay nagbibigay ng information tungkol sa current URL.

### Sample Code

```javascript
console.log(location.href);
console.log(location.hostname);
console.log(location.pathname);
console.log(location.protocol);
```

### Common Location Properties

| Property | Purpose |
|---|---|
| `location.href` | Complete URL |
| `location.hostname` | Domain name |
| `location.pathname` | URL path |
| `location.protocol` | Protocol, such as `https:` |
| `location.search` | URL query string |
| `location.hash` | URL fragment |

### Navigation Example

```javascript
// Navigate to another page
location.href = "https://example.com";
```

Puwede ring gamitin ang:

```javascript
location.assign("https://example.com");
```

Para i-reload ang current page:

```javascript
location.reload();
```

### 2. History Object

Ang `window.history` ay nagbibigay ng access sa browser session history.

### Sample Code

```javascript
// Go to the previous page
history.back();

// Go to the next page
history.forward();

// Move through history entries
history.go(-1);
history.go(1);
```

### How It Works

| Method | Purpose |
|---|---|
| `history.back()` | Goes to previous history entry |
| `history.forward()` | Goes to next history entry |
| `history.go(-1)` | Moves one entry backward |
| `history.go(1)` | Moves one entry forward |
| `history.pushState()` | Adds a new history entry |
| `history.replaceState()` | Replaces the current history entry |

### Example – pushState()

```javascript
history.pushState(
  { page: "profile" },
  "",
  "/profile"
);

console.log(location.pathname);
```

Puwedeng gamitin ang `pushState()` sa Single Page Applications (SPA) para mag-update ng URL nang hindi nagre-reload ng buong page.

**Important:** Ang `pushState()` ay hindi awtomatikong naglo-load ng bagong page. Kailangan mong gumawa ng sariling navigation logic at mag-handle ng `popstate` event para sa browser Back at Forward actions.

---

## Lesson 90 – Clipboard and Other Browser APIs

### Purpose

Ang Clipboard API ay ginagamit para mag-copy o magbasa ng text gamit ang browser.

May iba pang Browser APIs na nagbibigay ng access sa features tulad ng device information, network status, at user permissions.

### 1. Clipboard API – Copy Text

```html
<button id="copyButton">Copy Text</button>

<script>
  const button = document.getElementById("copyButton");

  button.addEventListener("click", async function() {
    try {
      await navigator.clipboard.writeText("Hello JavaScript!");

      console.log("Text copied!");
    } catch (error) {
      console.error("Copy failed:", error);
    }
  });
</script>
```

### How It Works

- `navigator.clipboard` – nagbibigay ng access sa Clipboard API.
- `writeText()` – kinokopya ang text sa clipboard.
- `await` – naghihintay sa completion ng asynchronous operation.
- `try...catch` – humahawak ng possible errors.

Karaniwang nangangailangan ng secure context (HTTPS o localhost) at user permission o user interaction ang Clipboard API.

### 2. Clipboard API – Read Text

```javascript
async function readClipboard() {
  try {
    const text = await navigator.clipboard.readText();

    console.log(text);
  } catch (error) {
    console.error("Unable to read clipboard:", error);
  }
}
```

Ang `readText()` ay nagbabasa ng text mula sa clipboard. Maaaring mangailangan ito ng permission at user interaction.

### 3. Navigator Object

Ang `navigator` object ay nagbibigay ng information tungkol sa browser at ilang capabilities ng device.

```javascript
console.log(navigator.language);
console.log(navigator.onLine);
console.log(navigator.userAgent);
```

| Property | Purpose |
|---|---|
| `navigator.language` | Preferred browser language |
| `navigator.onLine` | Browser's reported online status |
| `navigator.userAgent` | Browser identification string |

**Note:** Ang `navigator.onLine` ay hindi guarantee na may working internet connection ang user. Ipinapakita lang nito ang browser's reported network status.

### 4. Geolocation API

Ang Geolocation API ay ginagamit para humingi ng location information mula sa device ng user.

```javascript
navigator.geolocation.getCurrentPosition(
  function(position) {
    console.log(position.coords.latitude);
    console.log(position.coords.longitude);
  },
  function(error) {
    console.log("Location access failed:", error.message);
  }
);
```

### How It Works

1. Tinatawag ang `getCurrentPosition()`.
2. Hihingi ang browser ng permission sa user.
3. Kapag pinayagan, ibabalik ang coordinates.
4. Kapag hindi pinayagan o nagkaroon ng error, tatakbo ang error callback.

**Important:** Sensitive ang location information. Dapat humingi ng permission at malinaw na ipaliwanag kung bakit kailangan ang location ng user.

### Other Common Browser APIs

| API | Purpose |
|---|---|
| Clipboard API | Copy and read clipboard text |
| Geolocation API | Access device location with permission |
| Notifications API | Display browser notifications with permission |
| Fetch API | Make HTTP requests |
| Web Storage API | Store browser-side data |
| Fullscreen API | Enter or exit fullscreen mode |

Hindi lahat ng Browser APIs ay available sa lahat ng browsers o environments. Dapat i-check ang browser support at permissions bago gamitin.

---

## Phase 12 Summary

| Lesson | Topic | Main Purpose |
|---|---|---|
| 84 | Window and Browser Objects | Access browser features |
| 85 | Local Storage | Persistent browser storage |
| 86 | Session Storage | Temporary tab-based storage |
| 87 | Cookies | Store small website data |
| 88 | Timers | Schedule delayed or repeated tasks |
| 89 | Browser Location and History | Control navigation and URL information |
| 90 | Clipboard and Other Browser APIs | Access browser and device capabilities |

## Key Takeaways

- Ang `window` object ang pangunahing global object ng browser.
- Ang Local Storage ay ginagamit para sa persistent browser-side data.
- Ang Session Storage ay ginagamit para sa temporary data sa isang tab session.
- Ang Cookies ay maaaring gamitin para sa session management at user preferences.
- Ang `setTimeout()` ay nagpapatakbo ng function pagkatapos ng delay.
- Ang `setInterval()` ay nagpapatakbo ng function repeatedly.
- Ang `location` object ay nagbibigay ng information tungkol sa current URL.
- Ang `history` object ay nagbibigay ng access sa browser navigation history.
- Ang Clipboard API ay ginagamit para mag-copy at mag-read ng text.
- Ang ibang Browser APIs ay maaaring mangailangan ng permissions at secure context.
- Hindi dapat i-store ang sensitive authentication information sa JavaScript-accessible storage.

