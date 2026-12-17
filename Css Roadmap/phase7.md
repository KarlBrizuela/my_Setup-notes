# Phase 7 – Professional CSS Techniques

**Goal:** Matutong magsulat ng maintainable at reusable CSS code.

---

# Lesson 37 – CSS Specificity

## 1. What is CSS Specificity?

Ang **CSS Specificity** ay system na ginagamit ng browser para malaman kung aling CSS selector ang mas may priority kapag maraming CSS rules ang nag-aapply sa iisang HTML element.

Isipin mo na may tatlong tao na nagbibigay ng instructions sa isang employee. Susundin niya ang instruction na may pinakamataas na priority.

Ganoon din ang CSS. Kapag maraming selectors ang nagse-set ng magkaibang value para sa parehong property, gagamitin ng browser ang specificity para malaman kung alin ang mananaig.

## 2. Example of CSS Specificity

HTML:

```html
<p id="message" class="text">
    Hello World!
</p>
```

CSS:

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

**Result:** Red ang magiging kulay ng text.

Bakit?

Dahil mas mataas ang specificity ng ID selector kaysa class selector at element selector.

## 3. Specificity Hierarchy

Ganito ang general priority ng CSS selectors:

| Selector Type | Example | Specificity |
|---|---|---|
| Inline Style | `style="color:red"` | 1-0-0-0 |
| ID Selector | `#header` | 1-0-0 |
| Class Selector | `.container` | 0-1-0 |
| Attribute Selector | `[type="text"]` | 0-1-0 |
| Pseudo-class | `:hover` | 0-1-0 |
| Element Selector | `p`, `h1` | 0-0-1 |
| Pseudo-element | `::before` | 0-0-1 |
| Universal Selector | `*` | 0-0-0 |

Note: Ang `!important` ay hindi ordinaryong specificity level. Isa itong priority override na may sariling rules.

## 4. Understanding Specificity Values

Karaniwang ipinapakita ang specificity gamit ang tatlong groups:

- **ID:** bilang ng ID selectors.
- **Class:** bilang ng class, attribute, at pseudo-class selectors.
- **Type:** bilang ng element at pseudo-element selectors.

Example:

```css
#header .navigation p {
    color: blue;
}
```

Specificity:

- ID: 1 (`#header`)
- Class: 1 (`.navigation`)
- Type: 1 (`p`)

Result: `1-1-1`

Another example:

```css
.container .card .title {
    color: red;
}
```

Specificity:

- ID: 0
- Class: 3
- Type: 0

Result: `0-3-0`

Mas mataas ang specificity ng unang example dahil mayroon itong ID selector.

## 5. What Happens When Specificity Is Equal?

Kapag pareho ang specificity ng dalawang CSS rules, ang rule na mas huling nadeclare ang susundin ng browser.

Example:

```css
.title {
    color: blue;
}

.title {
    color: red;
}
```

Result: Red.

Bakit? Pareho silang class selector, kaya ang last declared rule ang mananalo.

## 6. What is !important?

Ang `!important` ay ginagamit para bigyan ng mas mataas na priority ang isang CSS declaration.

Example:

```css
p {
    color: blue !important;
}

#message {
    color: red;
}
```

Result: Blue.

Kahit mas mataas ang specificity ng ID selector, mananaig ang `!important` sa normal declaration.

Pero dapat iwasan ang sobrang paggamit nito dahil mahirap nang i-override at i-maintain ang CSS kapag marami kang `!important`.

```css
.button {
    background-color: blue !important;
}
```

Gamitin lamang kapag may valid na dahilan.

## 7. Why is CSS Specificity Important?

Mahalaga ito dahil:

- Maiiwasan ang unexpected styling.
- Mas madaling mag-debug ng CSS.
- Hindi ka basta magdadagdag ng `!important`.
- Mas magiging predictable ang behavior ng styles.
- Mas madaling mag-maintain ng large projects.

**Summary:**

| Concept | Meaning |
|---|---|
| Specificity | Determines selector priority |
| ID | Higher priority than class |
| Class | Higher priority than element |
| Element | Lower priority than class and ID |
| Same specificity | Later rule usually wins |
| !important | Overrides normal declarations according to cascade priority |

---

# Lesson 38 – Inheritance and Cascade

## 1. What is CSS Inheritance?

Ang **CSS Inheritance** ay process kung saan ang isang child element ay nakakakuha ng certain CSS properties mula sa parent element nito.

Parang family inheritance: may characteristics ang parent na maaaring mamana ng anak.

Example:

```html
<div class="parent">
    <p>Hello World!</p>
</div>
```

```css
.parent {
    color: blue;
    font-family: Arial, sans-serif;
}
```

Result: Blue ang text ng paragraph at gagamit ito ng Arial font.

Bakit? Dahil ang `color` at `font-family` ay properties na normally inherited.

## 2. Inherited vs Non-Inherited Properties

Hindi lahat ng CSS properties ay namamana ng child element.

### Common inherited properties

| Property | Purpose |
|---|---|
| `color` | Text color |
| `font-family` | Font style |
| `font-size` | Text size |
| `font-weight` | Font thickness |
| `line-height` | Spacing between lines |
| `text-align` | Text alignment |
| `visibility` | Element visibility |
| `cursor` | Mouse cursor style |

### Common non-inherited properties

| Property | Purpose |
|---|---|
| `margin` | Outer spacing |
| `padding` | Inner spacing |
| `border` | Element border |
| `width` | Element width |
| `height` | Element height |
| `background-color` | Background color |
| `position` | Positioning method |
| `display` | Element display behavior |

Example:

```html
<div class="parent">
    <p>Child Element</p>
</div>
```

```css
.parent {
    color: blue;
    margin: 30px;
    background-color: yellow;
}
```

The paragraph will inherit the blue text color, but it will not automatically inherit the parent's margin or background color.

## 3. How to Force Inheritance

May CSS keyword na `inherit` para piliting gamitin ng child ang value ng parent.

Example:

```css
.parent {
    color: blue;
}

.child {
    color: inherit;
}
```

Kahit may sariling styling ang child, ang `inherit` ay magsasabi na kunin ang value mula sa parent.

## 4. Other CSS Global Values

May iba pang keywords na puwedeng gamitin sa CSS declarations:

### inherit

Kunin ang computed value mula sa parent.

```css
.child {
    color: inherit;
}
```

### initial

I-reset ang property sa initial value na defined ng CSS specification.

```css
p {
    color: initial;
}
```

### unset

Kung normally inherited ang property, behave ito tulad ng `inherit`. Kung non-inherited naman, behave ito tulad ng `initial`.

```css
p {
    color: unset;
}
```

### revert

Ibinabalik ang property sa value na magreresulta mula sa previous cascade origin.

```css
p {
    color: revert;
}
```

## 5. What is CSS Cascade?

Ang **CSS Cascade** ay process kung paano pinipili ng browser ang final style na ilalapat sa isang element kapag may multiple CSS declarations.

Hindi lang specificity ang tinitingnan ng browser.

May mga factors na nakakaapekto sa decision:

1. Origin and importance ng CSS declaration.
2. Cascade layers.
3. Specificity.
4. Scoping proximity kapag applicable.
5. Source order.

Sa beginner level, tandaan na ang browser ay may rules para mag-decide kung alin sa conflicting CSS declarations ang gagamitin.

Example:

```css
p {
    color: blue;
}

p {
    color: red;
}
```

Result: Red, dahil pareho ang origin, importance, layer, at specificity. Mas huli itong declaration.

## 6. Difference Between Inheritance and Cascade

| Inheritance | Cascade |
|---|---|
| Parent-to-child value sharing | Choosing the winning CSS declaration |
| Applies to inherited properties | Resolves conflicts between declarations |
| Example: child gets parent's text color | Example: browser chooses between two colors |

**Analogy:**

- Inheritance: Namamana ng anak ang eye color ng magulang.
- Cascade: Kapag maraming instructions, may rules para malaman kung aling instruction ang susundin.

**Summary:**

- Hindi lahat ng CSS properties ay inherited.
- `inherit` forces a child to use its parent's value.
- `initial` uses the property's initial value.
- `unset` behaves like inherit or initial depending on the property.
- Cascade determines which declaration wins.

---

# Lesson 39 – CSS Overflow and Z-Index

## Part A – CSS Overflow

### 1. What is CSS Overflow?

Ang **CSS Overflow** ay tumutukoy sa behavior ng content kapag lumampas ito sa available width o height ng isang container.

Halimbawa, may container kang 200px ang height, pero ang text sa loob nito ay nangangailangan ng 400px na space.

Ano ang mangyayari sa extra content?

Dito ginagamit ang `overflow`.

### 2. Overflow Property

Syntax:

```css
.container {
    width: 300px;
    height: 150px;
    overflow: hidden;
}
```

### 3. Types of Overflow

#### visible

Default value. Makikita ang content kahit lumampas ito sa container.

```css
.container {
    overflow: visible;
}
```

#### hidden

Itatago ang content na lumampas sa container.

```css
.container {
    overflow: hidden;
}
```

#### scroll

Maglalagay ng scrollbars para ma-access ang overflowing content, kahit hindi pa kailangan.

```css
.container {
    overflow: scroll;
}
```

#### auto

Maglalagay lamang ng scrollbar kapag kailangan.

```css
.container {
    overflow: auto;
}
```

### 4. Overflow-x and Overflow-y

Puwede ring kontrolin nang magkahiwalay ang horizontal at vertical overflow.

- `overflow-x`: Horizontal direction.
- `overflow-y`: Vertical direction.

Example:

```css
.container {
    width: 300px;
    height: 200px;

    overflow-x: hidden;
    overflow-y: auto;
}
```

Meaning:
- Hindi makikita ang content na lumampas sa horizontal direction.
- Magkakaroon ng vertical scrolling kapag kailangan.

### 5. Practical Example

HTML:

```html
<div class="card">
    <p>
        This is a very long content that may exceed
        the available height of the card.
    </p>
</div>
```

CSS:

```css
.card {
    width: 300px;
    height: 100px;

    border: 1px solid black;
    padding: 10px;

    overflow-y: auto;
}
```

Kapag masyadong mahaba ang text, puwedeng i-scroll ang content sa loob ng card.

---

## Part B – CSS Z-Index

### 1. What is Z-Index?

Ang **z-index** ay CSS property na ginagamit para kontrolin kung aling element ang nasa ibabaw o likod ng ibang elements.

Isipin mo na may tatlong papel sa ibabaw ng mesa.

- Papel A: nasa ilalim.
- Papel B: nasa gitna.
- Papel C: nasa ibabaw.

Ganoon ang concept ng z-index.

### 2. Basic Z-Index Example

HTML:

```html
<div class="box box1">Box 1</div>
<div class="box box2">Box 2</div>
```

CSS:

```css
.box {
    width: 150px;
    height: 150px;
    position: absolute;
}

.box1 {
    background-color: blue;
    z-index: 1;
}

.box2 {
    background-color: red;
    z-index: 2;
}
```

Result: Ang Box 2 ang nasa ibabaw ng Box 1 dahil mas mataas ang z-index nito.

### 3. Understanding Z-Index Values

```css
.box1 {
    z-index: 1;
}

.box2 {
    z-index: 5;
}

.box3 {
    z-index: 10;
}
```

Kapag nasa parehong stacking context ang elements, ang mas mataas na z-index ay nasa ibabaw ng mas mababa.

Puwede ring gumamit ng negative values:

```css
.background {
    z-index: -1;
}
```

### 4. Does Z-Index Work on Every Element?

Hindi lahat ng elements ay basta-basta sumusunod sa `z-index`.

Sa common use cases, kailangan positioned ang element gamit ang:

- `position: relative`
- `position: absolute`
- `position: fixed`
- `position: sticky`

Mayroon ding ibang layout situations na maaaring lumikha ng stacking context.

### 5. What is Stacking Context?

Ang **stacking context** ay parang sariling layer system ng isang group of elements.

Kahit mataas ang z-index ng isang child element, hindi nito basta malalampasan ang ibang stacking context ng parent nito.

Example:

```css
.parent1 {
    position: relative;
    z-index: 1;
}

.child {
    position: absolute;
    z-index: 9999;
}

.parent2 {
    position: relative;
    z-index: 2;
}
```

Kahit `9999` ang z-index ng child, maaari pa rin itong manatili sa likod ng `parent2` dahil mas mababa ang stacking level ng `parent1`.

### 6. Common Uses of Z-Index

- Dropdown menus
- Navigation bars
- Modal dialogs
- Popups
- Tooltips
- Floating buttons
- Background overlays

**Summary:**

| Property | Purpose |
|---|---|
| `overflow` | Controls overflowing content |
| `overflow: visible` | Shows overflowing content |
| `overflow: hidden` | Hides overflowing content |
| `overflow: scroll` | Always provides scrolling |
| `overflow: auto` | Provides scrolling when needed |
| `z-index` | Controls stacking order |
| `stacking context` | Creates an independent stacking environment |

---

# Lesson 40 – CSS Functions (calc, min, max, clamp)

## 1. What are CSS Functions?

Ang **CSS Functions** ay special functions na ginagamit para gumawa ng dynamic at flexible CSS values.

Instead na puro fixed values lang tulad ng `300px`, puwede kang gumamit ng calculations at conditions para mas responsive ang layout.

Apat na important functions ang pag-aaralan natin:

- `calc()`
- `min()`
- `max()`
- `clamp()`

## 2. calc()

Ang `calc()` ay ginagamit para mag-compute ng mathematical expressions sa CSS.

Syntax:

```css
property: calc(expression);
```

Example:

```css
.container {
    width: calc(100% - 40px);
}
```

Meaning:

Kunin ang full available width, tapos bawasan ng 40px.

Another example:

```css
.box {
    width: calc(100% / 2);
}
```

Meaning: Kalahati ng available width.

Puwede rin mag-combine ng different units:

```css
.main {
    width: calc(100% - 250px);
}
```

Useful ito kapag may sidebar kang fixed width at gusto mong kunin ang remaining space para sa main content.

Note: Sa `calc()`, gumamit ng spaces sa paligid ng `+` at `-` operators.

## 3. min()

Ang `min()` ay pumipili ng pinakamaliit na value sa mga provided values.

Example:

```css
.container {
    width: min(90%, 1200px);
}
```

Meaning:

Pipiliin ng browser ang mas maliit sa `90%` at `1200px`.

Kung maliit ang screen, puwedeng maging 90% ang width.

Kung malaki naman ang screen, hindi lalampas sa 1200px.

## 4. max()

Ang `max()` ay pumipili ng pinakamalaking value sa mga provided values.

Example:

```css
.container {
    width: max(80%, 500px);
}
```

Meaning:

Pipiliin ng browser ang mas malaking value sa `80%` at `500px`.

Useful ito kung gusto mong magkaroon ng minimum width ang isang element.

## 5. clamp()

Ang `clamp()` ay ginagamit para magtakda ng minimum, preferred, at maximum value.

Syntax:

```css
clamp(minimum, preferred, maximum);
```

Example:

```css
h1 {
    font-size: clamp(24px, 5vw, 60px);
}
```

Meaning:

- Minimum: 24px
- Preferred: 5vw
- Maximum: 60px

Habang lumalaki ang screen, maaaring lumaki rin ang font size, pero hindi ito bababa sa 24px at hindi lalampas sa 60px.

### Understanding 5vw

Ang `vw` ay viewport width.

Ang `5vw` ay 5% ng width ng browser viewport.

Kung ang viewport width ay 1000px:

```text
5vw = 50px
```

Pero dahil may `clamp()`, limitado pa rin ang font size sa minimum at maximum values.

## 6. Comparison of CSS Functions

| Function | Purpose | Example |
|---|---|---|
| `calc()` | Mathematical calculation | `calc(100% - 20px)` |
| `min()` | Chooses the smallest value | `min(90%, 1200px)` |
| `max()` | Chooses the largest value | `max(80%, 500px)` |
| `clamp()` | Sets minimum, preferred, maximum | `clamp(20px, 4vw, 50px)` |

## 7. Practical Example – Responsive Container

```css
.container {
    width: min(90%, 1200px);
    margin: 0 auto;
    padding: 20px;
}

h1 {
    font-size: clamp(24px, 5vw, 60px);
}

.card {
    width: calc(50% - 10px);
}
```

Explanation:

- `min()` limits the container width.
- `margin: 0 auto` centers the container horizontally.
- `clamp()` makes the heading responsive.
- `calc()` calculates the card width.

**Summary:**

- Use `calc()` kapag kailangan mo ng calculation.
- Use `min()` kapag gusto mo ng upper limit based on the smaller value.
- Use `max()` kapag gusto mo ng lower limit based on the larger value.
- Use `clamp()` kapag gusto mo ng responsive value na may minimum at maximum boundaries.

---

# Lesson 41 – CSS Architecture and Organization

## 1. What is CSS Architecture?

Ang **CSS Architecture** ay paraan ng pag-organize at pag-structure ng CSS code para maging readable, reusable, scalable, at madaling i-maintain.

Kapag maliit pa lang ang project, puwedeng isang CSS file lang ang gamitin.

Pero kapag lumalaki na ang project, mas mahirap nang hanapin at baguhin ang styles kapag hindi organized ang code.

Example ng unorganized CSS:

```css
h1 {
    color: blue;
}

button {
    background: red;
}

.card {
    padding: 20px;
}

h1 {
    font-size: 30px;
}

button {
    border-radius: 5px;
}
```

Mapapansin mong paulit-ulit ang selectors at magkakahiwalay ang related styles.

Mas magandang i-organize ang CSS para mas madaling maintindihan.

## 2. Use Meaningful Class Names

Pumili ng class names na naglalarawan kung ano ang purpose ng element.

Not recommended:

```css
.box1 {
    color: red;
}

.blue {
    padding: 20px;
}

.test {
    margin: 10px;
}
```

Recommended:

```css
.product-card {
    padding: 20px;
}

.product-title {
    color: red;
}

.product-description {
    margin: 10px;
}
```

Mas madaling maintindihan kung ano ang ginagawa ng bawat class.

## 3. Organize CSS Properties

Mas madaling basahin ang CSS kapag consistent ang arrangement ng properties.

Example:

```css
.card {
    /* Layout */
    display: flex;
    justify-content: center;
    align-items: center;

    /* Dimensions */
    width: 300px;
    min-height: 200px;

    /* Spacing */
    padding: 20px;
    margin: 10px;

    /* Appearance */
    background-color: white;
    border: 1px solid #ddd;
    border-radius: 10px;

    /* Typography */
    color: #333;
    font-size: 16px;
}
```

Hindi required ng CSS ang ganitong order, pero nakakatulong ito sa readability.

## 4. Separate CSS Files by Purpose

Sa mas malalaking projects, puwede mong hatiin ang CSS files base sa kanilang responsibility.

Example folder structure:

```text
project/
│
├── index.html
│
├── css/
│   ├── reset.css
│   ├── variables.css
│   ├── global.css
│   ├── layout.css
│   ├── components.css
│   └── responsive.css
│
└── images/
```

### reset.css

Ginagamit para i-reset o i-normalize ang default browser styles.

Example:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

### variables.css

Dito nilalagay ang reusable CSS variables.

```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #64748b;
    --text-color: #333;

    --border-radius: 8px;
    --spacing: 16px;
}
```

### global.css

Dito nilalagay ang general styles ng website.

```css
body {
    font-family: Arial, sans-serif;
    color: var(--text-color);
}
```

### layout.css

Dito nilalagay ang major layout styles.

```css
.container {
    width: min(90%, 1200px);
    margin: 0 auto;
}
```

### components.css

Dito nilalagay ang reusable components tulad ng buttons, cards, at forms.

```css
.button {
    padding: 10px 20px;
    border: none;
    border-radius: var(--border-radius);
    background-color: var(--primary-color);
    color: white;
}
```

### responsive.css

Dito nilalagay ang media queries.

```css
@media (max-width: 768px) {
    .container {
        width: 95%;
    }
}
```

## 5. What is BEM?

Ang **BEM** ay naming convention na ginagamit para maging consistent at organized ang CSS class names.

BEM stands for:

- Block
- Element
- Modifier

### Block

Ang independent component.

Example:

```css
.card {
    padding: 20px;
}
```

### Element

Part ng isang block.

Gumagamit ng double underscore `__`.

```css
.card__title {
    font-size: 20px;
}

.card__description {
    color: gray;
}
```

### Modifier

Variation o modified version ng isang block o element.

Gumagamit ng double hyphen `--`.

```css
.card--featured {
    border: 2px solid blue;
}

.card__button--primary {
    background-color: blue;
}
```

Complete HTML example:

```html
<div class="card card--featured">

    <h2 class="card__title">
        Product Name
    </h2>

    <p class="card__description">
        Product description.
    </p>

    <button class="card__button card__button--primary">
        Buy Now
    </button>

</div>
```

## 6. What is DRY in CSS?

Ang **DRY** ay nangangahulugang Don't Repeat Yourself.

Goal nito na iwasan ang unnecessary duplication ng code.

Not recommended:

```css
.button-primary {
    padding: 10px 20px;
    border-radius: 5px;
    color: white;
}

.button-secondary {
    padding: 10px 20px;
    border-radius: 5px;
    color: white;
}
```

May duplicated properties.

Better approach:

```css
.button {
    padding: 10px 20px;
    border-radius: 5px;
    color: white;
}

.button-primary {
    background-color: blue;
}

.button-secondary {
    background-color: gray;
}
```

HTML:

```html
<button class="button button-primary">
    Save
</button>

<button class="button button-secondary">
    Cancel
</button>
```

Ngayon, shared styles ay nasa `.button`, habang ang unique styles ay nasa modifier classes.

## 7. Why is CSS Architecture Important?

- Mas madaling basahin ang code.
- Mas madaling maghanap ng specific styles.
- Mas kaunti ang duplicated code.
- Mas madaling mag-update ng design.
- Mas madaling mag-collaborate sa ibang developers.
- Mas scalable kapag lumalaki ang project.

**Summary:**

| Concept | Purpose |
|---|---|
| CSS Architecture | Organizing CSS structure |
| Meaningful Naming | Clear class names |
| CSS Variables | Reusable values |
| Separate Files | Organize styles by responsibility |
| BEM | Consistent class naming convention |
| DRY | Avoid repeating code |

---

# Lesson 42 – CSS Debugging using DevTools

## 1. What is CSS Debugging?

Ang **CSS Debugging** ay process ng paghahanap at pag-aayos ng problems sa CSS code.

Halimbawa:

- Hindi gumagana ang `margin`.
- Mali ang kulay ng button.
- Hindi nag-aapply ang `display: flex`.
- Nasa likod ang dropdown menu.
- Hindi nagiging responsive ang website.
- Hindi gumagana ang CSS selector.

Instead na hulaan lang kung ano ang problema, puwede mong gamitin ang browser's Developer Tools.

## 2. What is DevTools?

Ang **Developer Tools (DevTools)** ay built-in browser tool na ginagamit ng developers para mag-inspect, mag-test, at mag-debug ng HTML, CSS, JavaScript, at network requests.

Available ito sa browsers tulad ng:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox

Sa Google Chrome, puwede mong buksan ang DevTools gamit ang:

```text
F12
```

or:

```text
Ctrl + Shift + I
```

Puwede ka ring mag-right-click sa isang element at piliin ang **Inspect**.

## 3. Elements Panel

Ang **Elements Panel** ay ginagamit para makita ang HTML structure ng webpage.

Example HTML:

```html
<div class="card">
    <h2 class="card-title">Hello</h2>
    <p>Welcome to my website.</p>
</div>
```

Kapag in-inspect mo ang card, makikita mo ang HTML elements at hierarchy nito.

Puwede mong i-click ang specific element para makita ang corresponding CSS rules.

## 4. Styles Panel

Ang **Styles Panel** ay nagpapakita ng CSS rules na applicable sa selected element.

Example:

```css
.card {
    background-color: white;
    padding: 20px;
    border-radius: 10px;
}
```

Sa Styles Panel, puwede mong:

- Tingnan ang applied CSS properties.
- I-enable o i-disable ang properties.
- Baguhin ang CSS values.
- Magdagdag ng temporary CSS declarations.
- Tingnan kung may overridden styles.

Important: Ang changes na ginagawa mo sa DevTools ay temporary lamang. Hindi nito automatic na binabago ang actual CSS file mo.

## 5. Understanding Overridden CSS

Minsan may CSS rule kang hindi gumagana dahil natatalo ito ng ibang rule.

Example:

```css
.title {
    color: blue;
}

#header-title {
    color: red;
}
```

HTML:

```html
<h1 class="title" id="header-title">
    Welcome
</h1>
```

Red ang magiging kulay dahil mas mataas ang specificity ng ID selector.

Sa DevTools Styles Panel, makikita mong may crossed-out property sa `.title`.

Meaning: May ibang declaration na mas mataas ang priority at iyon ang ginagamit ng browser.

## 6. Computed Panel

Ang **Computed Panel** ay nagpapakita ng final computed CSS values ng selected element.

Example:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
}
```

Sa Computed Panel, makikita mo ang final dimensions at values pagkatapos ma-resolve ang CSS rules.

Useful ito kapag:

- Hindi mo alam kung bakit iba ang actual width.
- May inherited styles.
- May overridden properties.
- Gusto mong malaman ang final margin o padding.
- Gusto mong makita ang computed font size.

## 7. Box Model Inspection

May Box Model visualization din sa DevTools.

Makikita mo rito ang:

- Content
- Padding
- Border
- Margin

Example:

```css
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
    margin: 10px;
}
```

Kung default `content-box` ang box sizing:

```text
Total width = 300px + 40px padding + 4px border
            = 344px
```

Hindi kasama sa 344px ang margin.

Kapag:

```css
.card {
    box-sizing: border-box;
}
```

Kasama na sa declared 300px width ang padding at border.

## 8. Responsive Mode

Sa DevTools, puwede mong i-test ang website sa iba't ibang screen sizes.

Sa Chrome:

1. Open DevTools.
2. Click ang Toggle Device Toolbar icon.
3. Pumili ng device preset.
4. Baguhin ang viewport width at height.
5. Tingnan kung maayos ang layout.

Shortcut:

```text
Ctrl + Shift + M
```

Useful ito para ma-test ang:

- Mobile layout
- Tablet layout
- Desktop layout
- Media queries
- Responsive navigation
- Responsive images

## 9. Common CSS Problems and How to Debug Them

| Problem | Possible Cause | What to Check |
|---|---|---|
| CSS not applying | Wrong selector | Check HTML class or ID |
| Wrong color | Overridden CSS | Check specificity |
| Element too wide | Incorrect width or box sizing | Check Box Model |
| Dropdown behind another element | Stacking context or z-index | Check stacking order |
| Content disappearing | Overflow hidden | Check overflow property |
| Layout not responsive | Missing or incorrect media query | Test viewport sizes |
| Flexbox not working | Wrong parent element | Check `display: flex` on parent |
| Unexpected spacing | Default browser styles | Check margin and padding |

## 10. Practical Debugging Workflow

Kapag may CSS problem, sundin ang ganitong process:

**Step 1 – Inspect the Element**

Right-click sa element at piliin ang Inspect.

**Step 2 – Check the Styles Panel**

Tingnan kung anong CSS rules ang applicable.

**Step 3 – Look for Crossed-Out Properties**

Baka may ibang rule na nag-o-override sa property mo.

**Step 4 – Check the Computed Panel**

Tingnan ang final values na ginagamit ng browser.

**Step 5 – Test Changes**

Baguhin muna ang CSS values sa DevTools para makita kung maaayos ang layout.

**Step 6 – Update Your Actual CSS File**

Kapag nahanap mo na ang solution, ilagay ang correct changes sa CSS file mo.

**Summary:**

| DevTools Feature | Purpose |
|---|---|
| Elements Panel | Inspect HTML structure |
| Styles Panel | Inspect and test CSS rules |
| Computed Panel | View final computed values |
| Box Model | Inspect content, padding, border, margin |
| Device Toolbar | Test responsive layouts |

---

# Phase 7 – Overall Summary

Sa Phase 7, natutunan natin kung paano gawing mas professional, organized, at maintainable ang CSS code.

| Lesson | Topic | Main Concept |
|---|---|---|
| 37 | CSS Specificity | Understanding selector priority |
| 38 | Inheritance and Cascade | How CSS values are inherited and selected |
| 39 | CSS Overflow and Z-Index | Managing overflowing content and stacking order |
| 40 | CSS Functions | Using `calc()`, `min()`, `max()`, and `clamp()` |
| 41 | CSS Architecture and Organization | Writing organized and reusable CSS |
| 42 | CSS Debugging using DevTools | Inspecting and fixing CSS problems |

**Key Takeaway:**

Ang professional CSS development ay hindi lang tungkol sa paggawa ng magandang website. Kasama rin dito ang pagsusulat ng code na madaling maintindihan, reusable, predictable, at madaling i-maintain kahit lumaki na ang project.