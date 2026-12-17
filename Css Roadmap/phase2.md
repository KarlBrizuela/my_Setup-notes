# CSS – Phase 2: Text, Fonts & Styling

**Goal:** Matutong mag-style ng text at basic HTML elements gamit ang CSS.

## Table of Contents

| Lesson | Topic |
|:---:|---|
| 07 | Font Properties |
| 08 | Text Properties |
| 09 | Google Fonts |
| 10 | Borders and Border Radius |
| 11 | Box Shadow and Text Shadow |
| 12 | Opacity and Visibility |

---

# Lesson 07 – Font Properties

## 1. What are Font Properties?

Ang Font Properties ay CSS properties na ginagamit para kontrolin ang appearance ng text sa isang HTML element.

Through Font Properties, puwede nating baguhin ang:

- Font family – Anong style o type ng font ang gagamitin.
- Font size – Gaano kalaki ang text.
- Font weight – Gaano kakapal o kanipis ang text.
- Font style – Normal, italic, at iba pa.
- Line height – Spacing sa pagitan ng lines ng text.
- Font variant – Special font variations tulad ng small caps.

### Where are Font Properties Used?

Commonly ginagamit ang Font Properties sa:

1. Website headings.
2. Paragraphs.
3. Navigation bars.
4. Buttons.
5. Login forms.
6. Dashboard interfaces.
7. E-commerce product descriptions.

## 2. font-family

Ang `font-family` property ay ginagamit para pumili ng font na gagamitin ng isang HTML element.

### Syntax

```css
selector {
    font-family: font-name;
}
```

### Example

```css
body {
    font-family: Arial;
}
```

Meaning: Gagamitin ng body at ng mga anak nitong elements ang Arial font bilang inherited font, maliban kung may ibang font na naka-apply sa kanila.

### Multiple Font Families

Puwede tayong maglagay ng multiple fonts bilang fallback options.

```css
body {
    font-family: Arial, Helvetica, sans-serif;
}
```

### Explanation

Kapag available ang Arial, iyon ang gagamitin.

Kapag hindi available ang Arial, susubukan ang Helvetica.

Kapag wala rin ang Helvetica, gagamit ang browser ng available sans-serif font.

### Common Font Families

| Font Family | Description |
|---|---|
| Arial | Common sans-serif font |
| Helvetica | Clean sans-serif font |
| Times New Roman | Serif font |
| Georgia | Serif font |
| Courier New | Monospace font |
| Verdana | Readable sans-serif font |

### Generic Font Families

May generic font families din na puwedeng gamitin bilang fallback.

| Generic Family | Description |
|---|---|
| serif | May small decorative strokes sa letters |
| sans-serif | Walang decorative strokes |
| monospace | Pare-pareho ang width ng characters |
| cursive | Handwriting-style appearance |
| fantasy | Decorative o artistic fonts |

### Where is font-family Used?

- Arial o sans-serif para sa modern business websites.
- Serif para sa editorial websites at formal designs.
- Monospace para sa code editors at programming examples.
- Cursive para sa decorative headings.

---

## 3. font-size

Ang `font-size` property ay ginagamit para kontrolin ang laki ng text.

### Syntax

```css
selector {
    font-size: value;
}
```

### Example

```css
h1 {
    font-size: 32px;
}

p {
    font-size: 16px;
}
```

Meaning:

- Heading: 32px.
- Paragraph: 16px.

### Common font-size Units

| Unit | Example |
|---|---|
| px | `font-size: 20px;` |
| em | `font-size: 1.5em;` |
| rem | `font-size: 1.5rem;` |
| % | `font-size: 120%;` |
| vw | `font-size: 4vw;` |

### Example Using rem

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

### Where is font-size Used?

- Headings.
- Paragraphs.
- Buttons.
- Navigation links.
- Labels.
- Error messages.

**Best Practice:** Gumamit ng consistent font-size scale para organized ang typography ng website.

---

## 4. font-weight

Ang `font-weight` property ay ginagamit para kontrolin ang kapal o bigat ng text.

### Syntax

```css
selector {
    font-weight: value;
}
```

### Common Values

| Value | Meaning |
|---|---|
| `100` | Thin |
| `200` | Extra Light |
| `300` | Light |
| `400` | Normal |
| `500` | Medium |
| `600` | Semi Bold |
| `700` | Bold |
| `800` | Extra Bold |
| `900` | Black / Heavy |
| `normal` | Usually equivalent to 400 |
| `bold` | Usually equivalent to 700 |

### Example

```css
h1 {
    font-weight: 700;
}

p {
    font-weight: 400;
}

strong {
    font-weight: bold;
}
```

### Explanation

Ang `font-weight: 700` ay ginagamit para gawing bold ang text.

Ang `font-weight: 400` naman ay normal thickness.

### Where is font-weight Used?

- Bold headings.
- Important labels.
- Button text.
- Navigation links.
- Emphasized content.

**Important:** Hindi lahat ng fonts ay may available na weights from 100 to 900. Depende ito sa font file o font service na ginagamit.

---

## 5. font-style

Ang `font-style` property ay ginagamit para baguhin ang style ng text.

### Common Values

| Value | Meaning |
|---|---|
| `normal` | Normal text |
| `italic` | Italic text |
| `oblique` | Slanted text |

### Example

```css
p {
    font-style: italic;
}
```

Result: Magiging italic ang paragraph.

### Another Example

```css
h1 {
    font-style: normal;
}

em {
    font-style: italic;
}
```

### Where is font-style Used?

- Quotes.
- Emphasized text.
- Book titles.
- Special descriptions.
- Editorial content.

---

## 6. line-height

Ang `line-height` property ay ginagamit para kontrolin ang vertical spacing ng text lines.

Hindi ito direktang nagse-set ng font size. Kinokontrol nito ang taas ng bawat line box.

### Example

```css
p {
    font-size: 16px;
    line-height: 1.5;
}
```

Meaning:

Ang line height ay 1.5 times ng font size.

Calculation:

```text
16px × 1.5 = 24px
```

### Other Examples

```css
p {
    line-height: 1;
}
```

Mas compact ang lines.

```css
p {
    line-height: 1.8;
}
```

Mas maluwag ang spacing ng lines.

### Where is line-height Used?

- Paragraphs.
- Long descriptions.
- Blog articles.
- Documentation.
- Text-heavy websites.

**Best Practice:** Para sa body text, common starting point ang `line-height: 1.5` hanggang `1.7`, pero i-adjust pa rin depende sa design at readability.

---

## 7. font-variant

Ang `font-variant` property ay ginagamit para mag-apply ng variations sa appearance ng font.

Isang common value nito ay `small-caps`.

### Example

```css
h2 {
    font-variant: small-caps;
}
```

Ang lowercase letters ay ipapakita gamit ang smaller capital letter forms kung supported ng font.

### Where is font-variant Used?

- Decorative headings.
- Formal document designs.
- Editorial typography.
- Special text formatting.

---

## 8. font Shorthand Property

Ang `font` shorthand ay ginagamit para pagsamahin ang multiple font properties sa isang declaration.

### Separate Properties

```css
p {
    font-style: italic;
    font-weight: bold;
    font-size: 18px;
    line-height: 1.5;
    font-family: Arial, sans-serif;
}
```

### Using font Shorthand

```css
p {
    font: italic bold 18px/1.5 Arial, sans-serif;
}
```

### Common Syntax

```css
selector {
    font: font-style font-weight font-size/line-height font-family;
}
```

Note: May required parts ang shorthand, particularly font-size at font-family. Hindi rin kailangang ilagay lahat ng optional values.

### Where is font Shorthand Used?

Kapag gusto mong pagsamahin ang multiple font declarations para mas compact ang CSS code.

---

## 9. Practical Example – Font Properties

### HTML

```html
<div class="card">
    <h1>Welcome to My Website</h1>

    <p>
        Learning CSS is important for every web developer.
        It helps us create beautiful and readable websites.
    </p>

    <button>Get Started</button>
</div>
```

### CSS

```css
body {
    font-family: Arial, sans-serif;
}

.card h1 {
    font-size: 32px;
    font-weight: 700;
    font-style: normal;
}

.card p {
    font-size: 16px;
    font-weight: 400;
    line-height: 1.6;
}

.card button {
    font-family: Arial, sans-serif;
    font-size: 14px;
    font-weight: 600;
}
```

---

# Lesson 08 – Text Properties

## 1. What are Text Properties?

Ang Text Properties ay CSS properties na ginagamit para kontrolin kung paano ipinapakita, ina-align, at dini-display ang text sa isang HTML element.

Habang ang Font Properties ay nakatuon sa font appearance, ang Text Properties naman ay mas nakatuon sa text alignment, decoration, spacing, transformation, at wrapping.

### Where are Text Properties Used?

- Headings.
- Paragraphs.
- Navigation links.
- Buttons.
- Product descriptions.
- Forms.
- Articles and blogs.

---

## 2. text-align

Ang `text-align` property ay ginagamit para kontrolin ang horizontal alignment ng inline content sa loob ng block container.

### Common Values

| Value | Meaning |
|---|---|
| `left` | Align sa left |
| `right` | Align sa right |
| `center` | Align sa center |
| `justify` | I-adjust ang spacing para pantay ang lines sa left at right |

### Example

```css
h1 {
    text-align: center;
}
```

Result: Nasa center ang heading.

### Another Example

```css
p {
    text-align: justify;
}
```

Ang text ay i-aalign sa both left and right edges, maliban sa final line ng paragraph.

### Where is text-align Used?

- Centered headings.
- Navigation content.
- Article paragraphs.
- Card descriptions.
- Text inside buttons.

---

## 3. text-decoration

Ang `text-decoration` property ay ginagamit para magdagdag o mag-alis ng decorative lines sa text.

### Common Values

| Value | Meaning |
|---|---|
| `none` | Walang decoration |
| `underline` | Line sa ilalim ng text |
| `overline` | Line sa ibabaw ng text |
| `line-through` | Line na tumatawid sa text |

### Example

```css
a {
    text-decoration: none;
}
```

Tinatanggal ang default underline ng links.

### Another Example

```css
h1 {
    text-decoration: underline;
}

.old-price {
    text-decoration: line-through;
}
```

### Where is text-decoration Used?

- Removing link underlines.
- Highlighting text.
- Displaying discounted prices.
- Styling headings.
- Indicating deleted content.

### Additional Properties

Puwede ring kontrolin ang details ng text decoration.

```css
h1 {
    text-decoration-line: underline;
    text-decoration-color: red;
    text-decoration-style: wavy;
    text-decoration-thickness: 2px;
}
```

---

## 4. text-transform

Ang `text-transform` property ay ginagamit para baguhin ang capitalization o letter case ng text.

### Common Values

| Value | Meaning |
|---|---|
| `uppercase` | All capital letters |
| `lowercase` | All lowercase letters |
| `capitalize` | First letter ng bawat word ay capitalized |
| `none` | Normal text transformation |

### Example

```css
h1 {
    text-transform: uppercase;
}
```

Input:

```text
welcome to my website
```

Displayed result:

```text
WELCOME TO MY WEBSITE
```

### Another Example

```css
p {
    text-transform: capitalize;
}
```

Displayed result:

```text
Welcome To My Website
```

### Where is text-transform Used?

- Navigation menus.
- Buttons.
- Section labels.
- Headings.
- Product categories.

**Important:** Visual presentation lang ang binabago nito. Hindi nito binabago ang actual text stored sa HTML.

---

## 5. letter-spacing

Ang `letter-spacing` property ay ginagamit para kontrolin ang horizontal space sa pagitan ng characters.

### Example

```css
h1 {
    letter-spacing: 3px;
}
```

Mas maluwag ang spacing sa pagitan ng letters.

### Another Example

```css
p {
    letter-spacing: 1px;
}
```

### Negative Letter Spacing

```css
h1 {
    letter-spacing: -1px;
}
```

Mas magiging dikit ang characters.

### Where is letter-spacing Used?

- Logo text.
- Headings.
- Uppercase navigation links.
- Small labels.
- Decorative typography.

---

## 6. word-spacing

Ang `word-spacing` property ay ginagamit para kontrolin ang horizontal space sa pagitan ng words.

### Example

```css
p {
    word-spacing: 10px;
}
```

Mas lalaki ang space between words.

### Where is word-spacing Used?

- Decorative headings.
- Special text effects.
- Typography experiments.

**Difference:**

- `letter-spacing` – Space between characters.
- `word-spacing` – Space between words.

---

## 7. text-indent

Ang `text-indent` property ay ginagamit para maglagay ng indentation sa first line ng text block.

### Example

```css
p {
    text-indent: 40px;
}
```

Ang first line ng paragraph ay magkakaroon ng 40px indentation.

### Where is text-indent Used?

- Articles.
- Essays.
- Formal documents.
- Book-style paragraphs.

---

## 8. text-shadow

Ang `text-shadow` property ay ginagamit para maglagay ng shadow sa text.

### Syntax

```css
selector {
    text-shadow: horizontal vertical blur color;
}
```

### Example

```css
h1 {
    text-shadow: 2px 2px 5px gray;
}
```

Meaning:

- First `2px` – Horizontal shadow offset.
- Second `2px` – Vertical shadow offset.
- `5px` – Blur radius.
- `gray` – Shadow color.

### Where is text-shadow Used?

- Hero headings.
- Promotional banners.
- Decorative titles.
- Text placed over images.

---

## 9. white-space

Ang `white-space` property ay ginagamit para kontrolin kung paano hinahandle ng browser ang spaces at line breaks sa text.

### Common Values

| Value | Meaning |
|---|---|
| `normal` | Default wrapping behavior |
| `nowrap` | Hindi mag-wrap ang text |
| `pre` | Pinapanatili ang spaces at line breaks |
| `pre-wrap` | Pinapanatili ang spaces at line breaks, pero puwedeng mag-wrap |
| `pre-line` | Pinapanatili ang line breaks pero pinagsasama ang repeated spaces |

### Example

```css
p {
    white-space: nowrap;
}
```

Hindi magwa-wrap ang text sa next line dahil sa normal wrapping.

### Where is white-space Used?

- Navigation menus.
- Tables.
- Code examples.
- Text containers.
- Special formatting.

---

## 10. text-overflow

Ang `text-overflow` property ay ginagamit para kontrolin kung paano ipinapakita ang text na lumalampas sa available space ng container.

Common values:

- `clip`
- `ellipsis`

### Example

```css
.description {
    width: 200px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```

Result:

Ang sobrang text ay maaaring mapalitan ng `...`.

### Important

Hindi sapat ang `text-overflow: ellipsis` lang. Kailangan ding i-configure ang available width, `overflow`, at text wrapping behavior.

### Where is text-overflow Used?

- Product cards.
- Dashboard tables.
- Navigation items.
- User names.
- Short descriptions.

---

## 11. Practical Example – Text Properties

### HTML

```html
<div class="product-card">
    <h2 class="product-title">Wireless Headphones</h2>

    <p class="product-description">
        Experience high-quality audio with comfortable
        wireless headphones.
    </p>

    <p class="old-price">₱2,500</p>

    <p class="new-price">₱1,999</p>

    <button>Buy Now</button>
</div>
```

### CSS

```css
.product-title {
    text-align: center;
    text-transform: capitalize;
    letter-spacing: 1px;
}

.product-description {
    text-align: justify;
    line-height: 1.6;
}

.old-price {
    text-decoration: line-through;
    color: gray;
}

.new-price {
    font-weight: bold;
    color: red;
}

button {
    text-transform: uppercase;
    letter-spacing: 1px;
}
```

---

# Lesson 09 – Google Fonts

## 1. What are Google Fonts?

Ang Google Fonts ay isang free font library na nagbibigay ng iba't ibang fonts na puwedeng gamitin sa websites at web applications.

Instead na umasa lang sa fonts na installed sa user's computer, puwede tayong mag-load ng fonts from Google Fonts.

Website:

https://fonts.google.com/

### Where are Google Fonts Used?

- Business websites.
- Landing pages.
- Login pages.
- Dashboards.
- Portfolio websites.
- E-commerce websites.

---

## 2. Why Use Google Fonts?

Advantages:

1. Maraming available fonts.
2. May iba't ibang font weights.
3. May different font styles.
4. Madaling i-integrate sa HTML at CSS.
5. Helps create consistent typography across devices.

---

## 3. How to Use Google Fonts

May dalawang common ways para mag-load ng Google Fonts:

1. Using `<link>` in HTML.
2. Using `@import` in CSS.

### Method 1: Using HTML Link

Step 1: Visit Google Fonts.

https://fonts.google.com/

Step 2: Search for a font.

Example: Poppins.

Step 3: Select the font weights na kailangan mo.

Example:

- 400 – Regular.
- 500 – Medium.
- 600 – Semi Bold.
- 700 – Bold.

Step 4: Copy the generated HTML link.

### HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Google Fonts</title>

    <link rel="preconnect" href="https://fonts.googleapis.com">

    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <h1>Hello World!</h1>
    <p>Learning Google Fonts.</p>

</body>
</html>
```

### CSS

```css
body {
    font-family: 'Poppins', sans-serif;
}
```

### Explanation

- `preconnect` – Nagbibigay ng early connection sa Google Fonts servers.
- `fonts.googleapis.com` – Nagbibigay ng stylesheet information.
- `fonts.gstatic.com` – Nagho-host ng font files.
- `display=swap` – Pinapayagan ang fallback font na ma-display habang nilo-load ang custom font.

### Where is this Method Used?

Commonly ginagamit sa websites na may external stylesheet.

---

## 4. Method 2: Using @import

Ang `@import` ay CSS at-rule na ginagamit para mag-load ng external stylesheet sa loob ng CSS file.

### Example

```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&display=swap');

body {
    font-family: 'Poppins', sans-serif;
}
```

### Where is @import Used?

- Small CSS experiments.
- Projects na mas convenient ang CSS-only font import.
- Special stylesheet organization.

**Best Practice:** Para sa typical website setup, mas preferred ang HTML `<link>` approach dahil mas maaga itong nadidiscover ng browser kaysa CSS `@import`.

---

## 5. Applying Different Font Weights

Hindi sapat na nag-load ka ng font family. Kailangan ding gamitin ang available font weights.

### Example

```css
h1 {
    font-family: 'Poppins', sans-serif;
    font-weight: 700;
}

p {
    font-family: 'Poppins', sans-serif;
    font-weight: 400;
}

button {
    font-family: 'Poppins', sans-serif;
    font-weight: 600;
}
```

### Explanation

- Heading – Bold.
- Paragraph – Regular.
- Button – Semi Bold.

**Important:** I-load lang ang weights na kailangan mo para hindi unnecessary ang font downloads.

---

## 6. Google Fonts with Multiple Font Families

Puwede kang gumamit ng multiple Google Fonts sa isang project.

Example:

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&family=Poppins:wght@400;500;600;700&display=swap" rel="stylesheet">
```

CSS:

```css
h1 {
    font-family: 'Montserrat', sans-serif;
}

body {
    font-family: 'Poppins', sans-serif;
}
```

### Where is this Used?

Kapag gusto mo ng different typography styles para sa headings at body text.

**Best Practice:** Iwasang gumamit ng sobrang daming font families dahil puwede itong makaapekto sa loading performance at consistency ng design.

---

## 7. Google Fonts Troubleshooting

Kapag hindi gumagana ang Google Font:

1. Check kung tama ang font-family name.
2. Check kung tama ang Google Fonts URL.
3. Check kung loaded ang stylesheet.
4. Check kung included ang required font weight.
5. Check ang browser internet connection.
6. Check kung may CSS rule na nag-o-override sa font-family.

### Example

```css
body {
    font-family: 'Poppins', sans-serif;
}
```

Tandaan na dapat mag-match ang font name sa actual family na in-import mo.

### Privacy and Performance Reminder

Ang paggamit ng Google Fonts through external requests ay nagko-connect sa Google servers. Kung may privacy requirements ang project, puwedeng mag-host ng font files locally. Maaari ring gumamit ng system fonts bilang fallback.

---

# Lesson 10 – Borders and Border Radius

## 1. What are CSS Borders?

Ang Border ay ginagamit para maglagay ng visible outline sa paligid ng isang HTML element.

Puwede nating kontrolin ang:

- Border width.
- Border style.
- Border color.
- Specific border sides.
- Rounded corners.

### Where are Borders Used?

- Input fields.
- Buttons.
- Cards.
- Tables.
- Navigation bars.
- Containers.
- Images.

---

## 2. border-width

Ang `border-width` property ay ginagamit para kontrolin ang kapal ng border.

### Example

```css
.box {
    border-width: 2px;
}
```

### Common Values

- thin
- medium
- thick
- Specific units such as `1px`, `2px`, or `5px`.

### Example

```css
.box {
    border-width: 5px;
}
```

---

## 3. border-style

Ang `border-style` property ay ginagamit para piliin ang appearance ng border.

### Common Values

| Value | Description |
|---|---|
| `none` | Walang border |
| `solid` | Solid line |
| `dashed` | Dashed line |
| `dotted` | Dotted line |
| `double` | Double line |
| `groove` | Grooved appearance |
| `ridge` | Ridged appearance |
| `inset` | Inset appearance |
| `outset` | Outset appearance |

### Example

```css
.box {
    border-style: solid;
}
```

**Important:** Kapag `border-style: none`, hindi makikita ang border kahit may border width at color.

---

## 4. border-color

Ang `border-color` property ay ginagamit para baguhin ang kulay ng border.

### Example

```css
.box {
    border-color: red;
}
```

Puwede ring gumamit ng HEX, RGB, RGBA, at HSL.

```css
.box {
    border-color: #333333;
}
```

---

## 5. border Shorthand

Ang `border` shorthand ay ginagamit para pagsamahin ang width, style, at color.

### Syntax

```css
selector {
    border: width style color;
}
```

### Example

```css
.card {
    border: 2px solid black;
}
```

Equivalent:

```css
.card {
    border-width: 2px;
    border-style: solid;
    border-color: black;
}
```

### Where is border Used?

Kapag gusto mong maglagay ng outline sa buong element gamit ang isang declaration.

---

## 6. Individual Border Sides

Puwede ring lagyan ng border ang specific side lang ng element.

### Properties

```css
border-top
border-right
border-bottom
border-left
```

### Example

```css
.card {
    border-bottom: 2px solid gray;
}
```

Meaning: Bottom border lang ang lalagyan ng style.

### Another Example

```css
.card {
    border-top: 2px solid red;
    border-right: 2px solid blue;
    border-bottom: 2px solid green;
    border-left: 2px solid orange;
}
```

### Where is this Used?

- Separators.
- Navigation indicators.
- Card accents.
- Section dividers.
- Table styling.

---

## 7. border-radius

Ang `border-radius` property ay ginagamit para gawing rounded ang corners ng isang HTML element.

### Example

```css
.card {
    border-radius: 10px;
}
```

Result: Rounded corners ang card.

### Common Values

| Value | Appearance |
|---|---|
| `0` | Square corners |
| `5px` | Slightly rounded |
| `10px` | Rounded |
| `20px` | More rounded |
| `50%` | Percentage-based rounded corners |

### Example: Rounded Button

```css
button {
    padding: 10px 20px;
    border: none;
    border-radius: 8px;
}
```

### Example: Circle

```css
.profile-image {
    width: 100px;
    height: 100px;
    border-radius: 50%;
}
```

Kapag equal ang width at height, magiging circular ang image o element.

### Where is border-radius Used?

- Login cards.
- Buttons.
- Input fields.
- Profile pictures.
- Product cards.
- Modal windows.
- Badges.

---

## 8. Different Border Radius Values

Puwedeng i-control ang bawat corner individually.

```css
.card {
    border-top-left-radius: 10px;
    border-top-right-radius: 20px;
    border-bottom-right-radius: 30px;
    border-bottom-left-radius: 40px;
}
```

Puwede ring shorthand:

```css
.card {
    border-radius: 10px 20px 30px 40px;
}
```

Order:

1. Top-left.
2. Top-right.
3. Bottom-right.
4. Bottom-left.

---

## 9. Practical Example – Login Form

### HTML

```html
<div class="login-card">

    <h2>Sign In</h2>

    <input type="email" placeholder="Enter your email">

    <input type="password" placeholder="Enter your password">

    <button>Login</button>

</div>
```

### CSS

```css
.login-card {
    width: 350px;
    padding: 30px;
    background-color: white;
    border: 1px solid #dddddd;
    border-radius: 12px;
}

.login-card input {
    width: 100%;
    padding: 12px;
    margin-bottom: 15px;
    border: 1px solid #cccccc;
    border-radius: 6px;
}

.login-card button {
    width: 100%;
    padding: 12px;
    border: none;
    border-radius: 6px;
    background-color: blue;
    color: white;
}
```

---

# Lesson 11 – Box Shadow and Text Shadow

## 1. What is Box Shadow?

Ang `box-shadow` property ay ginagamit para maglagay ng shadow sa paligid ng isang HTML element.

Ginagamit ito para magbigay ng depth o 3D-like appearance sa design.

### Where is Box Shadow Used?

- Cards.
- Login forms.
- Buttons.
- Modals.
- Dropdown menus.
- Navigation bars.
- Floating components.

---

## 2. box-shadow Syntax

```css
selector {
    box-shadow: horizontal vertical blur spread color;
}
```

### Example

```css
.card {
    box-shadow: 2px 4px 10px 0px gray;
}
```

### Explanation

| Value | Meaning |
|---|---|
| `2px` | Horizontal offset |
| `4px` | Vertical offset |
| `10px` | Blur radius |
| `0px` | Spread radius |
| `gray` | Shadow color |

### Horizontal Offset

```css
.card {
    box-shadow: 10px 0px 5px gray;
}
```

Positive horizontal value: Shadow moves to the right.

Negative horizontal value: Shadow moves to the left.

### Vertical Offset

```css
.card {
    box-shadow: 0px 10px 5px gray;
}
```

Positive vertical value: Shadow moves downward.

Negative vertical value: Shadow moves upward.

### Blur Radius

```css
.card {
    box-shadow: 0px 5px 20px gray;
}
```

Mas malaki ang blur radius, mas malambot at diffuse ang shadow.

### Spread Radius

```css
.card {
    box-shadow: 0px 5px 10px 5px gray;
}
```

Kinokontrol nito kung gaano kalawak o kaliit ang shadow bago ang blur.

---

## 3. box-shadow with RGBA

Puwedeng gumamit ng RGBA para kontrolin ang transparency ng shadow.

### Example

```css
.card {
    box-shadow: 0px 4px 15px rgba(0, 0, 0, 0.15);
}
```

Meaning:

- Black shadow.
- 15% opacity.
- 4px vertical offset.
- 15px blur.

Mas subtle ang ganitong shadow kaysa solid black.

### Where is it Used?

Commonly ginagamit sa modern UI designs dahil mas natural at less distracting ang transparent shadows.

---

## 4. inset Box Shadow

Ang `inset` ay ginagamit para ilagay ang shadow sa loob ng element.

### Example

```css
.input {
    box-shadow: inset 0px 2px 5px rgba(0, 0, 0, 0.2);
}
```

Meaning: Ang shadow ay nasa loob ng input field.

### Where is it Used?

- Input fields.
- Pressed buttons.
- Inner containers.
- Recessed UI effects.

---

## 5. Multiple Box Shadows

Puwedeng magkaroon ng multiple shadows ang isang element.

### Example

```css
.card {
    box-shadow:
        0px 2px 5px rgba(0, 0, 0, 0.1),
        0px 10px 20px rgba(0, 0, 0, 0.08);
}
```

Meaning: May dalawang shadow layers ang card.

### Where is it Used?

- Modern cards.
- Floating UI elements.
- Layered design effects.

---

## 6. What is Text Shadow?

Ang `text-shadow` property ay ginagamit para maglagay ng shadow sa text mismo.

Unlike `box-shadow`, hindi ang buong element box ang nilalagyan ng shadow. Ang text glyphs ang may shadow.

### Syntax

```css
selector {
    text-shadow: horizontal vertical blur color;
}
```

### Example

```css
h1 {
    text-shadow: 2px 2px 5px gray;
}
```

### Explanation

- First value: Horizontal offset.
- Second value: Vertical offset.
- Third value: Blur radius.
- Fourth value: Shadow color.

### Where is Text Shadow Used?

- Hero headings.
- Text over background images.
- Promotional banners.
- Decorative titles.
- Special typography effects.

---

## 7. Difference Between Box Shadow and Text Shadow

| Property | Purpose | Applied To |
|---|---|---|
| `box-shadow` | Shadow around an element's box | Element box |
| `text-shadow` | Shadow behind text characters | Text glyphs |

### Example

```css
.card {
    box-shadow: 0px 4px 10px gray;
}

h1 {
    text-shadow: 2px 2px 5px gray;
}
```

---

## 8. Practical Example – Modern Card Design

### HTML

```html
<div class="card">

    <h2>Welcome Back!</h2>

    <p>Sign in to continue.</p>

    <button>Login</button>

</div>
```

### CSS

```css
body {
    background-color: #f4f4f4;
    font-family: Arial, sans-serif;
}

.card {
    width: 350px;
    padding: 30px;
    background-color: white;
    border-radius: 12px;

    box-shadow:
        0px 4px 10px rgba(0, 0, 0, 0.08),
        0px 10px 25px rgba(0, 0, 0, 0.05);
}

.card h2 {
    color: #222222;
    text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.1);
}

.card button {
    padding: 12px 20px;
    border: none;
    border-radius: 6px;
    background-color: blue;
    color: white;
    box-shadow: 0px 3px 8px rgba(0, 0, 0, 0.2);
}
```

---

# Lesson 12 – Opacity and Visibility

## 1. What is Opacity?

Ang `opacity` property ay ginagamit para kontrolin kung gaano ka-transparent o ka-visible ang isang element.

Ang value nito ay mula 0 hanggang 1.

### Values

| Value | Meaning |
|---|---|
| `0` | Fully transparent |
| `0.1` | 10% opacity |
| `0.25` | 25% opacity |
| `0.5` | 50% opacity |
| `0.75` | 75% opacity |
| `1` | Fully opaque |

### Example

```css
.box {
    opacity: 0.5;
}
```

Meaning: Ang element ay may 50% opacity.

### Another Example

```css
.box {
    opacity: 1;
}
```

Fully visible ang element.

---

## 2. Where is Opacity Used?

Common uses:

1. Hover effects.
2. Transparent cards.
3. Image overlays.
4. Disabled-looking elements.
5. Modal backgrounds.
6. Decorative UI elements.

### Example: Image Opacity

```css
img {
    opacity: 0.5;
}
```

Magiging semi-transparent ang image.

### Example: Hover Effect

```css
button {
    opacity: 1;
}

button:hover {
    opacity: 0.7;
}
```

Kapag tinapatan ng mouse pointer ang button, magiging 70% opacity ito.

---

## 3. Important: Opacity Affects Child Elements

Kapag nilagyan mo ng opacity ang parent element, pati ang lahat ng children nito ay maaapektuhan.

### Example

HTML:

```html
<div class="card">

    <h2>Welcome</h2>

    <button>Login</button>

</div>
```

CSS:

```css
.card {
    opacity: 0.5;
}
```

Result:

- Card becomes transparent.
- Heading becomes transparent.
- Button becomes transparent.

### Alternative: Using RGBA

Kung background lang ang gusto mong gawing transparent, puwedeng gumamit ng RGBA sa background color.

```css
.card {
    background-color: rgba(255, 255, 255, 0.5);
}
```

Sa ganitong approach, transparent ang background color pero hindi automatically nagiging transparent ang text at child elements.

---

## 4. What is Visibility?

Ang `visibility` property ay ginagamit para kontrolin kung visible o hidden ang isang element.

### Common Values

| Value | Meaning |
|---|---|
| `visible` | Visible ang element |
| `hidden` | Hidden ang element |
| `collapse` | Special behavior, mainly for table rows/columns |

### Example

```css
.box {
    visibility: hidden;
}
```

Hindi makikita ang element pero occupied pa rin ang space nito sa layout.

### Another Example

```css
.box {
    visibility: visible;
}
```

Babalik sa visible state ang element.

### Where is visibility Used?

- Temporarily hiding elements.
- UI state changes.
- Tooltip visibility.
- Interface components.
- Table row or column handling.

---

## 5. What is display: none?

Ang `display: none` ay ginagamit para alisin ang element sa normal layout rendering.

### Example

```css
.box {
    display: none;
}
```

Result:

- Hindi makikita ang element.
- Hindi rin ito mag-o-occupy ng space sa normal layout.

### Where is display: none Used?

- Hidden dropdown menus.
- Closed navigation menus.
- Hidden modal windows.
- Conditional UI components.
- Elements na hindi pa kailangang ipakita.

---

## 6. Difference Between opacity, visibility, and display

Mahalagang maintindihan ang pagkakaiba ng tatlong properties na ito.

| Property | Visible? | Occupies Layout Space? |
|---|---|---|
| `opacity: 0` | No, visually transparent | Yes |
| `visibility: hidden` | No | Yes |
| `display: none` | No | No |

### Example

```css
.box1 {
    opacity: 0;
}

.box2 {
    visibility: hidden;
}

.box3 {
    display: none;
}
```

Explanation:

- `.box1` – Invisible pero puwede pa ring makatanggap ng pointer events at focus.
- `.box2` – Hidden pero retained ang layout space.
- `.box3` – Removed from normal layout.

**Important:** Hindi ibig sabihin na secured o inaccessible na ang content kapag hidden gamit ang CSS. Kung sensitive ang data, huwag umasa sa CSS visibility para protektahan ito.

---

## 7. Visibility vs Opacity in Hover Effects

### Using Opacity

```css
.card {
    opacity: 0.5;
    transition: opacity 0.3s ease;
}

.card:hover {
    opacity: 1;
}
```

Meaning: Nagiging fully visible ang card kapag naka-hover.

### Using Visibility

```css
.tooltip {
    visibility: hidden;
}

.container:hover .tooltip {
    visibility: visible;
}
```

Meaning: Ipinapakita ang tooltip kapag naka-hover ang container.

### Using display

```css
.dropdown-menu {
    display: none;
}

.dropdown:hover .dropdown-menu {
    display: block;
}
```

Meaning: Ipinapakita ang dropdown kapag naka-hover ang parent.

Note: Ang `visibility` at `opacity` ay puwedeng i-transition. Ang `display` ay hindi traditionally animated in the same way, although may newer CSS capabilities for certain display transitions.

---

## 8. Practical Example – Dropdown Menu

### HTML

```html
<div class="dropdown">

    <button class="dropdown-btn">
        Menu
    </button>

    <div class="dropdown-menu">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Contact</a>
    </div>

</div>
```

### CSS

```css
.dropdown {
    position: relative;
    display: inline-block;
}

.dropdown-btn {
    padding: 10px 20px;
    background-color: blue;
    color: white;
    border: none;
    cursor: pointer;
}

.dropdown-menu {
    display: none;
    position: absolute;
    background-color: white;
    min-width: 150px;
    box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.15);
}

.dropdown-menu a {
    display: block;
    padding: 10px;
    color: black;
    text-decoration: none;
}

.dropdown:hover .dropdown-menu {
    display: block;
}
```

**Reminder:** Hover-only dropdowns are not ideal for every device. Sa production websites, consider keyboard accessibility at click/tap behavior.

---

# Phase 2 – Summary and Key Takeaways

## What We Learned

| Lesson | Important Concepts |
|---|---|
| 07 – Font Properties | font-family, font-size, font-weight, font-style, line-height, font-variant, font shorthand |
| 08 – Text Properties | text-align, text-decoration, text-transform, letter-spacing, word-spacing, text-indent, white-space, text-overflow |
| 09 – Google Fonts | Loading external fonts using HTML link and CSS @import |
| 10 – Borders and Border Radius | border-width, border-style, border-color, border shorthand, border-radius |
| 11 – Box Shadow and Text Shadow | Shadow effects for elements and text |
| 12 – Opacity and Visibility | opacity, visibility, display: none |

## Important Things to Remember

1. `font-family` controls the typeface.
2. `font-size` controls text size.
3. `font-weight` controls font thickness.
4. `line-height` controls vertical line spacing.
5. `text-align` controls text alignment.
6. `text-decoration` adds or removes decorative lines.
7. `text-transform` changes the displayed letter case.
8. Google Fonts provides externally hosted fonts.
9. `border` creates an outline around elements.
10. `border-radius` rounds corners.
11. `box-shadow` adds shadow to element boxes.
12. `text-shadow` adds shadow to text.
13. `opacity` controls transparency.
14. `visibility: hidden` hides an element but retains its layout space.
15. `display: none` removes an element from normal layout.

---

# Phase 2 – Practice Exercises

## Exercise 1: Typography

Create a profile card containing:

- Full name.
- Job title.
- Short description.
- Contact button.

Requirements:

- Use Google Fonts.
- Use at least three different font weights.
- Apply different font sizes.
- Use line-height for the description.
- Center-align the name.

## Exercise 2: Text Styling

Create a navigation bar containing:

- Home.
- About.
- Services.
- Contact.

Requirements:

- Remove default link underlines.
- Use uppercase text.
- Apply letter-spacing.
- Add a hover effect.
- Use different text colors.

## Exercise 3: Borders and Shadows

Create a login card.

Requirements:

- Add a border.
- Apply border-radius.
- Add box-shadow.
- Style the input fields.
- Add a shadow to the login button.

## Exercise 4: Opacity and Visibility

Create three boxes.

Requirements:

- First box uses `opacity: 0`.
- Second box uses `visibility: hidden`.
- Third box uses `display: none`.

Observe the differences in layout space.



