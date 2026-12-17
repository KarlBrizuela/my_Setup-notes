# CSS – Phase 1: CSS Fundamentals

## Table of Contents

| Lesson | Topic |
|:---:|---|
| 01 | What is CSS? |
| 02 | Ways to Apply CSS (Inline, Internal, External) |
| 03 | CSS Syntax and Structure |
| 04 | CSS Selectors |
| 05 | Colors and Backgrounds |
| 06 | Units (px, %, em, rem, vh, vw) |

---

# Lesson 01 – What is CSS?

## 1. What is CSS?

**CSS (Cascading Style Sheets)** is a stylesheet language na ginagamit para i-design at i-style ang isang HTML document.

Kung ang HTML ang responsible sa structure at content ng isang website, ang CSS naman ang responsible sa itsura o appearance nito.

Sa madaling salita:

- **HTML** – Structure ng website.
- **CSS** – Design at layout ng website.
- **JavaScript** – Behavior at functionality ng website.

### Example: HTML Without CSS

```html
<h1>Hello World!</h1>
<p>Welcome to my website.</p>
<button>Click Me</button>
```

Without CSS, basic HTML elements lang ang makikita natin. Browser default styles ang ginagamit.

### Example: HTML With CSS

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>

    <style>
        body {
            background-color: lightgray;
            font-family: Arial, sans-serif;
        }

        h1 {
            color: blue;
            text-align: center;
        }

        p {
            color: gray;
            font-size: 18px;
        }

        button {
            background-color: blue;
            color: white;
            padding: 10px 20px;
            border: none;
        }
    </style>
</head>

<body>
    <h1>Hello World!</h1>
    <p>Welcome to my website.</p>
    <button>Click Me</button>
</body>
</html>
```

Dito, CSS na ang nag-control ng colors, fonts, spacing, at appearance ng HTML elements.

## 2. What Can CSS Do?

Maraming bagay ang kayang gawin ng CSS.

| CSS Capability | Description | Example |
|---|---|---|
| Colors | Maglagay ng kulay sa text | `color: red;` |
| Backgrounds | Maglagay ng background color o image | `background-color: black;` |
| Typography | Baguhin ang font at text appearance | `font-size: 20px;` |
| Spacing | Mag-adjust ng space sa elements | `margin: 20px;` |
| Layout | Ayusin ang position at arrangement | `display: flex;` |
| Borders | Maglagay ng border sa elements | `border: 1px solid black;` |
| Animation | Magdagdag ng movement o effects | `animation: fade 2s;` |
| Responsive Design | I-adjust ang website sa iba't ibang screen sizes | `@media` |

## 3. Where is CSS Used?

Ginagamit ang CSS sa halos lahat ng websites at web applications.

**Examples:**

1. Login Pages – Pag-design ng input fields, buttons, at login cards.
2. Navigation Bars – Pag-design ng navbar at dropdown menus.
3. Dashboards – Pag-arrange ng sidebar, cards, tables, at charts.
4. E-commerce Websites – Product cards, shopping buttons, at layouts.
5. Responsive Websites – Pag-adjust ng website para sa mobile, tablet, at desktop.

## 4. Advantages of CSS

- Separation of Concerns – Hiwalay ang design sa HTML structure.
- Reusability – Puwedeng gamitin ang isang CSS rule sa maraming HTML elements.
- Maintainability – Mas madaling mag-update ng design.
- Consistency – Mas madaling panatilihing consistent ang appearance ng website.
- Responsive Design – Nakakatulong gumawa ng website na compatible sa iba't ibang devices.

## 5. HTML vs CSS vs JavaScript

| Technology | Main Purpose | Example |
|---|---|---|
| HTML | Structure | Heading, paragraph, button |
| CSS | Presentation | Colors, fonts, layout |
| JavaScript | Functionality | Click events, validation, dropdown |

**Simple Analogy:**

Isipin mo na gumagawa ka ng bahay.

- HTML – Structure ng bahay, tulad ng walls, doors, at windows.
- CSS – Paint, decorations, tiles, at interior design.
- JavaScript – Electricity, switches, at automated doors.

---

# Lesson 02 – Ways to Apply CSS

May tatlong common ways para mag-apply ng CSS sa HTML:

1. Inline CSS
2. Internal CSS
3. External CSS

## 1. Inline CSS

Ang Inline CSS ay paraan ng paglalagay ng CSS directly sa HTML element gamit ang `style` attribute.

### Syntax

```html
<element style="property: value;">
```

### Example

```html
<h1 style="color: blue; font-size: 30px;">
    Hello World!
</h1>
```

### Explanation

- `style` – Attribute na ginagamit para maglagay ng CSS.
- `color` – Property na nagse-set ng text color.
- `blue` – Value ng color property.
- `font-size` – Property na nagse-set ng laki ng text.
- `30px` – Value ng font-size property.

### Where is Inline CSS Used?

- Quick styling sa isang specific element.
- Testing ng CSS properties.
- HTML email templates na may limited CSS support.
- Special cases kung saan kailangan ng element-specific styling.

### Advantages

- Mabilis gamitin.
- Directly nakikita sa HTML element ang styling.
- Useful para sa quick testing.

### Disadvantages

- Mahirap i-maintain kapag marami nang elements.
- Paulit-ulit ang CSS.
- Hindi magandang approach para sa malalaking projects.

---

## 2. Internal CSS

Ang Internal CSS ay paraan ng paglalagay ng CSS inside the HTML document gamit ang `<style>` tag.

Usually, inilalagay ito sa loob ng `<head>` section.

### Syntax

```html
<head>
    <style>
        selector {
            property: value;
        }
    </style>
</head>
```

### Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>Internal CSS</title>

    <style>
        h1 {
            color: blue;
            font-size: 30px;
        }

        p {
            color: gray;
        }
    </style>
</head>

<body>

    <h1>Hello World!</h1>
    <p>This is my website.</p>

</body>
</html>
```

### Explanation

Ang CSS rules ay nasa loob ng `<style>` tag.

Kapag may `h1` element sa HTML, ia-apply ng browser ang CSS rule para sa `h1`.

### Where is Internal CSS Used?

- Small websites na may single HTML page.
- Single-page prototypes.
- Quick demonstrations at experiments.
- Small projects na hindi nangangailangan ng separate CSS file.

### Advantages

- Hindi na kailangan ng separate CSS file.
- Mas organized kaysa Inline CSS.
- Puwedeng mag-style ng multiple HTML elements.

### Disadvantages

- Hindi madaling i-reuse sa ibang HTML pages.
- Puwedeng humaba ang HTML file.
- Mahirap i-maintain kapag malaki na ang project.

---

## 3. External CSS

Ang External CSS ay paraan ng paglalagay ng CSS sa isang separate `.css` file.

Kinokonekta ito sa HTML gamit ang `<link>` tag.

Ito ang commonly recommended approach para sa medium to large web projects.

### Example Folder Structure

```text
my-website/
│
├── index.html
│
└── css/
    └── style.css
```

### HTML File (index.html)

```html
<!DOCTYPE html>
<html>
<head>
    <title>External CSS</title>

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <h1>Hello World!</h1>
    <p>This is my website.</p>

</body>
</html>
```

### CSS File (style.css)

```css
h1 {
    color: blue;
    font-size: 30px;
}

p {
    color: gray;
}
```

### Explanation

```html
<link rel="stylesheet" href="css/style.css">
```

- `<link>` – HTML element na ginagamit para mag-connect ng external resource.
- `rel="stylesheet"` – Sinasabi sa browser na stylesheet ang kino-connect.
- `href="css/style.css"` – File path ng CSS file.

### Where is External CSS Used?

- Business websites.
- E-commerce websites.
- Admin dashboards.
- Web applications.
- Multi-page websites.
- Laravel, React, at iba pang web development projects.

### Advantages

- Mas organized ang project.
- Reusable ang CSS sa multiple HTML pages.
- Mas madaling i-maintain.
- Separate ang design sa structure ng HTML.
- Puwedeng i-cache ng browser ang CSS file.

### Disadvantages

- Kailangan ng additional file.
- Kailangang tama ang file path.
- Kapag mali ang path, hindi maloload ang stylesheet.

---

## 4. Comparison of the Three CSS Methods

| Feature | Inline | Internal | External |
|---|---|---|---|
| Location | HTML element | `<style>` tag | Separate `.css` file |
| Reusable | Limited | Same page | Multiple pages |
| Organization | Low | Medium | High |
| Maintenance | Difficult | Moderate | Easier |
| Best For | Quick styling | Small pages | Large projects |

## 5. CSS Priority and Cascade

Kapag maraming CSS rules ang nag-a-apply sa isang element, may rules ang CSS para malaman kung alin ang susundin.

Example:

```html
<h1 id="title" style="color: red;">
    Hello World!
</h1>
```

```css
h1 {
    color: blue;
}

#title {
    color: green;
}
```

Ang magiging text color ay red dahil may Inline CSS na mas mataas ang priority kaysa sa ordinary ID selector rule.

**Important:** Hindi lang order ang basis ng CSS. May tinatawag na specificity, source order, at `!important`.

Simplified priority:

1. `!important` declarations
2. Inline styles
3. ID selectors
4. Class, attribute, and pseudo-class selectors
5. Element and pseudo-element selectors

Note: Mas complex ang actual CSS cascade dahil may origin, cascade layers, at iba pang rules.

---

# Lesson 03 – CSS Syntax and Structure

## 1. What is CSS Syntax?

Ang CSS Syntax ay ang standard structure o format kung paano magsulat ng CSS code.

Bawat CSS rule ay binubuo ng:

1. Selector
2. Declaration Block
3. Property
4. Value

### Basic Syntax

```css
selector {
    property: value;
}
```

### Example

```css
h1 {
    color: blue;
    font-size: 30px;
}
```

## 2. Understanding Each Part

### A. Selector

Ang Selector ay ginagamit para piliin kung anong HTML element ang gusto nating lagyan ng style.

Example:

```css
h1 {
    color: blue;
}
```

Ang `h1` ang selector.

Meaning: Piliin lahat ng `<h1>` elements.

### B. Declaration Block

Ang Declaration Block ay collection ng CSS declarations na nakalagay sa loob ng curly braces `{ }`.

Example:

```css
h1 {
    color: blue;
    font-size: 30px;
}
```

Ang buong content sa loob ng `{ }` ang declaration block.

### C. Property

Ang Property ay nagsasabi kung anong aspect ng element ang gusto nating baguhin.

Examples:

```css
color
background-color
font-size
width
height
margin
padding
border
```

### D. Value

Ang Value ang nagse-set ng actual setting para sa property.

Example:

```css
color: red;
```

- Property: `color`
- Value: `red`

## 3. CSS Declaration

Ang Declaration ay combination ng Property at Value.

Syntax:

```css
property: value;
```

Example:

```css
background-color: black;
```

Dito:

- `background-color` – Property.
- `black` – Value.
- `;` – Terminates the declaration.

## 4. Multiple CSS Declarations

Puwedeng magkaroon ng multiple declarations sa isang selector.

Example:

```css
.card {
    width: 300px;
    height: 200px;
    background-color: white;
    border: 1px solid gray;
    padding: 20px;
}
```

Ibig sabihin, lahat ng declarations ay ia-apply sa elements na may `card` class.

## 5. CSS Comments

Ang CSS Comments ay ginagamit para maglagay ng notes o explanations sa code.

Syntax:

```css
/* This is a CSS comment */
```

Example:

```css
/* Main heading styles */
h1 {
    color: blue;
    font-size: 30px;
}

/* Paragraph styles */
p {
    color: gray;
}
```

Hindi binabasa bilang CSS instructions ang comments.

### Where are CSS Comments Used?

- Explaining complicated CSS.
- Separating sections.
- Documenting specific styles.
- Helping developers understand the code.

## 6. CSS Formatting and Best Practices

Recommended format:

```css
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}
```

Best practices:

- Gumamit ng consistent indentation.
- Gumamit ng meaningful class names.
- I-group ang related CSS properties.
- Maglagay ng comments kapag kailangan.
- Iwasan ang unnecessary duplicate CSS rules.

---

# Lesson 04 – CSS Selectors

## 1. What are CSS Selectors?

Ang CSS Selectors ay ginagamit para piliin ang HTML elements na gusto nating lagyan ng styling.

Example:

```css
p {
    color: blue;
}
```

Dito, lahat ng `<p>` elements ay magkakaroon ng blue text.

May iba't ibang types ng CSS selectors.

## 2. Element Selector

Ang Element Selector ay pumipili ng HTML elements gamit ang kanilang tag name.

### Syntax

```css
element {
    property: value;
}
```

### Example

```css
h1 {
    color: blue;
}

p {
    font-size: 18px;
}

button {
    background-color: black;
}
```

### Where is it Used?

Ginagamit kapag gusto nating pare-pareho ang style ng lahat ng elements na may parehong HTML tag.

---

## 3. Class Selector

Ang Class Selector ay ginagamit para pumili ng HTML elements na may specific class attribute.

Gumagamit ito ng period `.` bago ang class name.

### HTML

```html
<h1 class="title">Welcome</h1>

<p class="description">This is my website.</p>
```

### CSS

```css
.title {
    color: blue;
}

.description {
    font-size: 18px;
}
```

### Important

Puwedeng gamitin ang same class sa maraming HTML elements.

Example:

```html
<button class="btn">Login</button>
<button class="btn">Register</button>
<button class="btn">Submit</button>
```

```css
.btn {
    background-color: blue;
    color: white;
    padding: 10px;
}
```

### Where is Class Selector Used?

- Buttons.
- Cards.
- Navigation links.
- Form elements.
- Reusable components.
- Layout containers.

**Best Practice:** Class selectors ang commonly ginagamit para sa reusable styling.

---

## 4. ID Selector

Ang ID Selector ay ginagamit para pumili ng HTML element na may specific ID.

Gumagamit ito ng hashtag `#` bago ang ID name.

### HTML

```html
<h1 id="main-title">Welcome to My Website</h1>
```

### CSS

```css
#main-title {
    color: red;
    font-size: 35px;
}
```

### Important

Ang ID ay intended na maging unique sa isang HTML document.

Hindi tulad ng class na puwedeng gamitin sa maraming elements, dapat isang element lang ang gumagamit ng isang particular ID.

### Where is ID Selector Used?

- Unique page sections.
- Specific elements.
- Anchor targets.
- JavaScript DOM selection.

Example:

```javascript
const title = document.querySelector("#main-title");
```

---

## 5. Universal Selector

Ang Universal Selector ay pumipili ng lahat ng HTML elements.

Gumagamit ito ng asterisk `*`.

### Example

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

### Explanation

- `margin: 0` – Tinatanggal ang default margins.
- `padding: 0` – Tinatanggal ang default padding.
- `box-sizing: border-box` – Isinasama ang padding at border sa declared width at height.

### Where is it Used?

Commonly ginagamit sa CSS Reset o CSS Global Setup para magkaroon ng consistent starting styles ang elements.

---

## 6. Grouping Selector

Ang Grouping Selector ay ginagamit kapag gusto nating i-apply ang same styles sa multiple selectors.

Gumagamit ito ng comma `,`.

### Example

```css
h1, h2, p {
    font-family: Arial, sans-serif;
    color: blue;
}
```

### Explanation

Lahat ng `h1`, `h2`, at `p` elements ay magkakaroon ng parehong font at text color.

### Where is it Used?

Kapag may multiple HTML elements na nangangailangan ng same CSS properties.

---

## 7. Descendant Selector

Ang Descendant Selector ay pumipili ng element na nasa loob ng isang parent element, kahit ilang levels pa ang pagitan.

Gumagamit ito ng space.

### HTML

```html
<div class="container">
    <p>Hello World!</p>

    <section>
        <p>Welcome!</p>
    </section>
</div>
```

### CSS

```css
.container p {
    color: blue;
}
```

### Explanation

Lahat ng `<p>` elements na nasa loob ng `.container` ay magkakaroon ng blue text.

Kasama pati ang paragraph sa loob ng `<section>`.

### Where is it Used?

- Styling paragraphs inside cards.
- Styling links inside navigation bars.
- Styling elements inside specific containers.

---

## 8. Child Selector

Ang Child Selector ay pumipili lamang ng direct children ng isang parent element.

Gumagamit ito ng greater-than symbol `>`.

### Example

```css
.container > p {
    color: red;
}
```

### HTML

```html
<div class="container">

    <p>Direct child</p>

    <section>
        <p>Nested child</p>
    </section>

</div>
```

Ang direct child na paragraph lang ang magkakaroon ng red text.

Hindi kasama ang paragraph na nasa loob ng section.

### Descendant vs Child Selector

| Selector | Meaning |
|---|---|
| `.container p` | Lahat ng paragraphs sa loob ng container |
| `.container > p` | Direct child paragraphs lang |

---

## 9. Attribute Selector

Ang Attribute Selector ay ginagamit para pumili ng elements base sa kanilang HTML attributes.

### Example 1: Exact Attribute Value

```css
input[type="text"] {
    border: 1px solid gray;
}
```

Pipiliin ang mga input na may `type="text"`.

### Example 2: Attribute Exists

```css
input[required] {
    border-color: red;
}
```

Pipiliin ang inputs na may `required` attribute.

### HTML

```html
<input type="text" required>

<input type="email">
```

### Where is it Used?

- Form styling.
- Required input fields.
- Specific input types.
- Links with particular attributes.

---

## 10. Pseudo-class Selector

Ang Pseudo-class Selector ay ginagamit para mag-style ng element based sa particular state o condition nito.

Gumagamit ito ng colon `:`.

### A. :hover

Ginagamit kapag ang mouse pointer ay nasa ibabaw ng element.

```css
button:hover {
    background-color: blue;
    color: white;
}
```

**Where Used:** Buttons, navigation links, cards.

### B. :focus

Ginagamit kapag ang element ay naka-focus.

```css
input:focus {
    border: 2px solid blue;
    outline: none;
}
```

**Where Used:** Input fields at forms.

### C. :active

Ginagamit habang ina-activate o pinipindot ang element.

```css
button:active {
    transform: scale(0.95);
}
```

**Where Used:** Buttons at clickable elements.

### D. :first-child

Pumipili ng element na unang child ng parent nito.

```css
li:first-child {
    color: red;
}
```

### E. :last-child

Pumipili ng element na huling child ng parent nito.

```css
li:last-child {
    color: blue;
}
```

### F. :nth-child()

Pumipili ng element base sa position nito sa list of siblings.

```css
li:nth-child(2) {
    color: green;
}
```

Pipiliin ang second child.

Example:

```css
li:nth-child(odd) {
    background-color: lightgray;
}
```

Pipiliin ang odd-numbered children.

### Where are Pseudo-classes Used?

- Hover effects.
- Form validation styling.
- Interactive buttons.
- Navigation menus.
- Alternating table rows.
- First and last elements.

---

## 11. Pseudo-element Selector

Ang Pseudo-element Selector ay ginagamit para i-style ang specific part ng isang element o mag-insert ng generated content.

Karaniwang gumagamit ito ng double colon `::`.

### A. ::before

Naglalagay ng generated content bago ang actual content ng element.

```css
.title::before {
    content: "★ ";
    color: gold;
}
```

### B. ::after

Naglalagay ng generated content pagkatapos ng actual content.

```css
.title::after {
    content: " ✓";
    color: green;
}
```

### C. ::first-letter

Ina-apply ang style sa unang letter ng text.

```css
p::first-letter {
    font-size: 30px;
    color: red;
}
```

### D. ::first-line

Ina-apply ang style sa unang line ng text.

```css
p::first-line {
    font-weight: bold;
}
```

### E. ::placeholder

Ina-apply ang style sa placeholder text ng input.

```css
input::placeholder {
    color: gray;
    font-style: italic;
}
```

### Where are Pseudo-elements Used?

- Decorative icons.
- Custom quotation marks.
- Text decorations.
- Placeholder styling.
- Special text effects.

---

## 12. CSS Specificity

Ang Specificity ay ginagamit ng browser para malaman kung anong CSS rule ang mas may priority kapag may conflicting styles.

Simplified specificity levels:

| Selector | Specificity |
|---|---|
| Element (`p`) | 0-0-1 |
| Class (`.title`) | 0-1-0 |
| ID (`#title`) | 1-0-0 |
| Inline style | Higher than normal selector rules |

### Example

```html
<p id="message" class="text">
    Hello World!
</p>
```

```css
p {
    color: blue;
}

.text {
    color: green;
}

#message {
    color: red;
}
```

Result: Red.

Reason: Mas mataas ang specificity ng ID selector kaysa class at element selector.

**Important:** Ang CSS specificity ay hindi simpleng bilang lang ng selectors. May detailed cascade rules na dapat pag-aralan habang nag-a-advance sa CSS.

---

# Lesson 05 – Colors and Backgrounds

## 1. CSS Colors

Ang CSS Colors ay ginagamit para maglagay ng kulay sa text, backgrounds, borders, at iba pang visual elements.

Example:

```css
h1 {
    color: red;
}
```

Ang `color` property ang ginagamit para baguhin ang text color.

## 2. Named Colors

Ang Named Colors ay predefined color names na recognized ng CSS.

Example:

```css
h1 {
    color: red;
}

body {
    background-color: white;
}

p {
    color: blue;
}
```

Other examples:

- black
- white
- gray
- green
- yellow
- orange
- purple
- pink
- tomato
- transparent

### Where is it Used?

Kapag basic colors lang ang kailangan sa website.

---

## 3. HEX Colors

Ang HEX ay color format na gumagamit ng hexadecimal values.

Syntax:

```css
#RRGGBB
```

Meaning:

- RR – Red
- GG – Green
- BB – Blue

### Example

```css
h1 {
    color: #ff0000;
}

body {
    background-color: #ffffff;
}
```

Examples of HEX Colors:

| HEX | Color |
|---|---|
| `#000000` | Black |
| `#ffffff` | White |
| `#ff0000` | Red |
| `#00ff00` | Green |
| `#0000ff` | Blue |
| `#808080` | Gray |
| `#ffff00` | Yellow |

Mayroon ding shorthand HEX format kapag pairs ng digits ay pare-pareho.

Example:

```css
#ffffff
```

Can be shortened to:

```css
#fff
```

---

## 4. RGB Colors

Ang RGB ay nangangahulugang Red, Green, Blue.

Gumagamit ito ng values mula 0 hanggang 255 para sa bawat color channel.

### Syntax

```css
rgb(red, green, blue)
```

### Example

```css
h1 {
    color: rgb(255, 0, 0);
}
```

Meaning:

- Red: 255
- Green: 0
- Blue: 0

Result: Red.

### More Examples

```css
.black {
    color: rgb(0, 0, 0);
}

.white {
    color: rgb(255, 255, 255);
}

.blue {
    color: rgb(0, 0, 255);
}
```

---

## 5. RGBA Colors

Ang RGBA ay RGB na may additional Alpha channel.

Ang Alpha ay ginagamit para kontrolin ang transparency o opacity ng color.

### Syntax

```css
rgba(red, green, blue, alpha)
```

Ang alpha value ay from 0 hanggang 1.

- 0 – Fully transparent.
- 0.5 – 50% opacity.
- 1 – Fully opaque.

### Example

```css
.box {
    background-color: rgba(255, 0, 0, 0.5);
}
```

Meaning: Red background na may 50% opacity.

### Where is RGBA Used?

- Transparent overlays.
- Modal backgrounds.
- Shadows.
- Hover effects.
- Layered designs.

---

## 6. HSL Colors

Ang HSL ay nangangahulugang:

- Hue – Actual color.
- Saturation – Intensity o vividness ng color.
- Lightness – Gaano ito kaliwanag o kadilim.

### Syntax

```css
hsl(hue, saturation, lightness)
```

### Example

```css
h1 {
    color: hsl(0, 100%, 50%);
}
```

Meaning:

- Hue: 0 degrees (Red).
- Saturation: 100%.
- Lightness: 50%.

### Where is HSL Used?

Useful kapag gusto mong gumawa ng color variations tulad ng lighter at darker versions ng isang base color.

---

## 7. CSS Color Property

Ang `color` property ay ginagamit para baguhin ang text color.

Example:

```css
p {
    color: blue;
}
```

**Where Used:**

- Headings.
- Paragraphs.
- Navigation links.
- Button text.
- Labels.

---

## 8. Background-color Property

Ang `background-color` ay ginagamit para maglagay ng background color sa isang element.

Example:

```css
body {
    background-color: lightgray;
}

.card {
    background-color: white;
}
```

**Where Used:**

- Website backgrounds.
- Cards.
- Buttons.
- Navigation bars.
- Sections.

---

## 9. Background-image Property

Ang `background-image` ay ginagamit para maglagay ng image bilang background ng isang element.

### Syntax

```css
background-image: url("image.jpg");
```

### Example

```css
.hero {
    background-image: url("images/banner.jpg");
}
```

### Where is it Used?

- Hero sections.
- Landing pages.
- Banner backgrounds.
- Promotional sections.

---

## 10. Background-repeat Property

Ang `background-repeat` ay ginagamit para kontrolin kung uulit ang background image.

Common values:

| Value | Meaning |
|---|---|
| `repeat` | Uulitin horizontally at vertically |
| `repeat-x` | Uulitin horizontally |
| `repeat-y` | Uulitin vertically |
| `no-repeat` | Hindi uulitin |

### Example

```css
.hero {
    background-image: url("banner.jpg");
    background-repeat: no-repeat;
}
```

---

## 11. Background-size Property

Ang `background-size` ay ginagamit para kontrolin ang size ng background image.

Common values:

### cover

```css
.hero {
    background-size: cover;
}
```

Sinasakop ng image ang buong container. Puwedeng may part ng image na ma-crop.

### contain

```css
.hero {
    background-size: contain;
}
```

Pinapanatili ang buong image na visible sa container, pero maaaring may extra space.

### Custom Size

```css
.hero {
    background-size: 300px 200px;
}
```

### Where is it Used?

- Hero banners.
- Full-screen backgrounds.
- Background images ng cards.
- Promotional sections.

---

## 12. Background-position Property

Ang `background-position` ay ginagamit para kontrolin kung saan nakapuwesto ang background image.

Examples:

```css
.hero {
    background-position: center;
}
```

Other values:

- left
- right
- top
- bottom
- center
- top left
- top right
- bottom left
- bottom right

### Example

```css
.hero {
    background-image: url("banner.jpg");
    background-size: cover;
    background-position: center;
}
```

---

## 13. Background Shorthand Property

Ang Background Shorthand ay ginagamit para pagsamahin ang multiple background properties sa isang declaration.

### Example

```css
.hero {
    background: url("banner.jpg") center / cover no-repeat;
}
```

Equivalent properties:

```css
.hero {
    background-image: url("banner.jpg");
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
}
```

---

# Lesson 06 – CSS Units (px, %, em, rem, vh, vw)

## 1. What are CSS Units?

Ang CSS Units ay ginagamit para mag-set ng measurements o sizes ng HTML elements.

Examples:

- Width
- Height
- Font size
- Margin
- Padding
- Border spacing

May dalawang major categories ng CSS units:

1. Absolute Units
2. Relative Units

## 2. Absolute Units

Ang Absolute Units ay units na may fixed physical measurement relationship.

Sa web development, ang commonly used absolute unit ay `px`.

### A. px (Pixels)

Ang `px` ay CSS pixel unit na ginagamit para mag-set ng specific size.

### Example

```css
.box {
    width: 300px;
    height: 200px;
    font-size: 16px;
}
```

Meaning:

- Width: 300 CSS pixels.
- Height: 200 CSS pixels.
- Font size: 16 CSS pixels.

### Where is px Used?

- Borders.
- Small icons.
- Fixed spacing.
- Small UI details.
- Specific dimensions.

### Advantages

- Easy to understand.
- Predictable sizing.
- Useful for precise design details.

### Disadvantages

- Hindi naturally nag-a-adjust base sa parent font size.
- Puwedeng maging less flexible kung puro fixed dimensions ang gagamitin.

---

## 3. Relative Units

Ang Relative Units ay units na ang size ay naka-depend sa ibang measurement, tulad ng parent element, root font size, o viewport size.

Useful ang relative units para sa responsive web design.

---

## 4. Percentage (%)

Ang `%` ay ginagamit para mag-set ng size relative sa containing block o parent context, depende sa CSS property.

### Example

HTML:

```html
<div class="parent">
    <div class="child"></div>
</div>
```

CSS:

```css
.parent {
    width: 500px;
    height: 300px;
    background-color: lightgray;
}

.child {
    width: 50%;
    height: 50%;
    background-color: blue;
}
```

Result:

- Child width: 250px.
- Child height: 150px.

Dahil 50% ang width at height relative sa parent dimensions sa example na ito.

### Where is % Used?

- Responsive widths.
- Flexible containers.
- Image sizing.
- Layout proportions.
- Progress bars.

### Example: Responsive Image

```css
img {
    width: 100%;
    height: auto;
}
```

Ang image ay mag-a-adjust sa available width ng containing block.

---

## 5. em

Ang `em` ay relative unit na ang meaning ay depende sa computed font size ng element o sa parent context, depende sa property.

Para sa `font-size`, relative ito sa computed font size ng parent.

### Example

```css
.parent {
    font-size: 20px;
}

.child {
    font-size: 2em;
}
```

Result:

Child font size = 40px.

Calculation:

```text
20px × 2 = 40px
```

### Another Example

```css
button {
    font-size: 16px;
    padding: 1em 2em;
}
```

Result:

- Vertical padding: 16px.
- Horizontal padding: 32px.

Dahil ang `em` sa padding ay naka-base sa computed font size ng button.

### Where is em Used?

- Component spacing.
- Button padding.
- Scalable UI components.
- Text-related spacing.
- Components na gusto mong mag-scale kasama ng font size.

### Important Reminder

Puwedeng mag-compound ang `em` kapag nested elements ang gumagamit ng relative font sizes.

---

## 6. rem

Ang `rem` ay nangangahulugang Root EM.

Relative ito sa computed font size ng root element, usually ang `<html>` element.

### Example

```css
html {
    font-size: 16px;
}

h1 {
    font-size: 2rem;
}

p {
    font-size: 1rem;
}
```

Result:

- h1 = 32px.
- p = 16px.

Calculation:

```text
1rem = 16px

2rem = 2 × 16px

2rem = 32px
```

### Where is rem Used?

- Font sizes.
- Margin.
- Padding.
- Width and height.
- Consistent spacing systems.

### Why is rem Useful?

Mas predictable ito kaysa nested `em` dahil naka-base ito sa root font size.

Kapag binago ang root font size, mag-a-adjust ang lahat ng measurements na gumagamit ng `rem`.

---

## 7. vh (Viewport Height)

Ang `vh` ay relative sa height ng viewport.

Ang viewport ay visible area ng browser window.

Sa standard viewport unit:

```text
1vh = 1% of viewport height
```

### Example

```css
.hero {
    height: 100vh;
}
```

Meaning: Ang height ng hero section ay 100% ng viewport height.

### Another Example

```css
.section {
    height: 50vh;
}
```

Meaning: Ang height ay 50% ng viewport height.

### Where is vh Used?

- Full-screen hero sections.
- Landing pages.
- Full-screen layouts.
- Sections na kailangang magkaroon ng viewport-based height.

### Important Reminder

Sa mobile browsers, maaaring magbago ang visible viewport dahil sa browser UI. May newer viewport units tulad ng `svh`, `lvh`, at `dvh` para sa mas specific na behavior.

---

## 8. vw (Viewport Width)

Ang `vw` ay relative sa width ng viewport.

```text
1vw = 1% of viewport width
```

### Example

```css
.container {
    width: 80vw;
}
```

Meaning: Ang width ng container ay 80% ng viewport width.

### Another Example

```css
h1 {
    font-size: 5vw;
}
```

Ang font size ay mag-a-adjust base sa viewport width.

### Where is vw Used?

- Responsive layouts.
- Full-width sections.
- Fluid typography.
- Viewport-based spacing.

### Important Reminder

Mag-ingat sa paggamit ng `vw` sa font sizes dahil puwedeng maging sobrang laki o sobrang liit ng text sa iba't ibang screen sizes.

---

## 9. Comparison of CSS Units

| Unit | Meaning | Relative To | Common Usage |
|---|---|---|---|
| px | Pixels | CSS pixel | Borders, precise sizing |
| % | Percentage | Containing context | Flexible widths |
| em | Relative font unit | Parent/current font context | Component spacing |
| rem | Root em | Root font size | Font sizes, spacing |
| vh | Viewport height | Viewport height | Full-screen sections |
| vw | Viewport width | Viewport width | Responsive widths |

## 10. Practical Example: Using Different CSS Units

HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>CSS Units</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <section class="hero">
        <div class="card">
            <h1>Welcome!</h1>
            <p>Learning CSS Units.</p>
            <button>Get Started</button>
        </div>
    </section>

</body>
</html>
```

CSS:

```css
* {
    box-sizing: border-box;
}

html {
    font-size: 16px;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
}

.hero {
    width: 100%;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: lightgray;
}

.card {
    width: 80%;
    max-width: 500px;
    padding: 2rem;
    background-color: white;
    border-radius: 10px;
}

.card h1 {
    font-size: 2rem;
}

.card p {
    font-size: 1rem;
}

.card button {
    padding: 0.75em 1.5em;
    font-size: 1rem;
    border: none;
    background-color: blue;
    color: white;
}
```

### Explanation

- `100%` – Ginagamit para sakupin ang available width.
- `100vh` – Ginagamit para magkaroon ng minimum height na katumbas ng viewport height.
- `80%` – Ginagamit para mag-adjust ang card width relative sa parent.
- `500px` – Maximum width ng card.
- `2rem` – Padding relative sa root font size.
- `2rem` – Heading font size.
- `0.75em` – Button vertical padding relative sa button font size.

---

# Phase 1 – Summary and Key Takeaways

## What We Learned

| Lesson | Important Concept |
|---|---|
| 01 – What is CSS? | CSS is responsible for website presentation and styling. |
| 02 – Ways to Apply CSS | Inline, Internal, and External CSS. |
| 03 – CSS Syntax and Structure | Selector, Declaration, Property, and Value. |
| 04 – CSS Selectors | Element, Class, ID, Universal, Attribute, Pseudo-class, and Pseudo-element. |
| 05 – Colors and Backgrounds | Named Colors, HEX, RGB, RGBA, HSL, and Background Properties. |
| 06 – CSS Units | px, %, em, rem, vh, and vw. |

## Important Things to Remember

1. HTML creates the structure of a website.
2. CSS controls the appearance and layout.
3. External CSS is commonly recommended for organized projects.
4. Class selectors are useful for reusable styles.
5. ID selectors are intended for unique elements.
6. Specificity helps determine which CSS declaration wins.
7. HEX, RGB, RGBA, and HSL are different ways to define colors.
8. Relative units are useful for flexible and responsive designs.
9. `rem` is based on the root font size.
10. `vh` and `vw` are based on viewport dimensions.

---

# Phase 1 – Practice Exercises

## Exercise 1: Basic CSS

Create an HTML page containing:

- One heading.
- Two paragraphs.
- One button.

Requirements:

- Use External CSS.
- Change the heading color to blue.
- Change paragraph font size to 18px.
- Give the button a black background.
- Make the button text white.

## Exercise 2: CSS Selectors

Create the following:

- One element selector.
- Two class selectors.
- One ID selector.
- One grouping selector.
- One descendant selector.
- One hover pseudo-class.

## Exercise 3: Colors and Backgrounds

Create a hero section with:

- A background color.
- A background image.
- A centered heading.
- A button with a hover effect.

Use at least three different color formats.


