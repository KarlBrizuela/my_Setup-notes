# CSS – Phase 3: CSS Box Model & Layout

**Goal:** Maintindihan kung paano inaayos ng CSS ang spacing, dimensions, at positioning ng HTML elements.

## Table of Contents

| Lesson | Topic |
|:---:|---|
| 13 | Understanding the CSS Box Model |
| 14 | Margin |
| 15 | Padding |
| 16 | Width and Height |
| 17 | Display Properties |
| 18 | Position Properties (Static, Relative, Absolute, Fixed, Sticky) |

---

# Lesson 13 – Understanding the CSS Box Model

## 1. What is CSS Box Model?

Ang **CSS Box Model** ay concept sa CSS kung saan ang bawat HTML element ay tinatrato ng browser bilang isang rectangular box.

Ibig sabihin, kahit text, image, button, input, o div ang element mo, bawat isa ay may sariling box.

Ang Box Model ang nagde-determine kung gaano kalaki ang element at gaano kalawak ang space na ginagamit nito sa webpage.

May apat na main parts ang CSS Box Model:

1. Content
2. Padding
3. Border
4. Margin

## 2. The Four Parts of CSS Box Model

### A. Content

Ang Content ang pinaka-inner part ng box.

Dito makikita ang actual content ng element tulad ng:

- Text
- Images
- Videos
- Other HTML elements

**Example:**

```html
<div class="box">
    Hello World!
</div>
```

```css
.box {
    width: 200px;
    height: 100px;
}
```

Explanation:

- `width: 200px` – Width ng content area.
- `height: 100px` – Height ng content area.

By default, kapag `content-box` ang box sizing, content area lang ang sinusukat ng width at height.

### B. Padding

Ang Padding ay space sa pagitan ng content at border.

Ginagamit ito para magkaroon ng breathing room ang content sa loob ng element.

**Example:**

```css
.box {
    padding: 20px;
}
```

Meaning: Magkakaroon ng 20px space sa pagitan ng content at border sa lahat ng sides.

**Where is Padding Used?**

- Login cards.
- Buttons.
- Input fields.
- Product cards.
- Navigation bars.
- Containers.

### C. Border

Ang Border ay outline na nakapalibot sa content at padding.

**Example:**

```css
.box {
    border: 2px solid black;
}
```

Meaning:

- `2px` – Border thickness.
- `solid` – Border style.
- `black` – Border color.

**Where is Border Used?**

- Input fields.
- Cards.
- Buttons.
- Tables.
- Containers.

### D. Margin

Ang Margin ay space sa labas ng border ng isang element.

Ginagamit ito para magbigay ng distance sa pagitan ng isang element at iba pang elements.

**Example:**

```css
.box {
    margin: 20px;
}
```

Meaning: Magkakaroon ng 20px outer space sa lahat ng sides ng element.

**Where is Margin Used?**

- Spacing between cards.
- Distance between sections.
- Separation between paragraphs.
- Layout spacing.

---

## 3. CSS Box Model Structure

Ganito ang arrangement ng apat na parts:

```text
+--------------------------------------+
|                MARGIN                |
|                                      |
|   +------------------------------+   |
|   |            BORDER            |   |
|   |                              |   |
|   |   +----------------------+   |   |
|   |   |       PADDING        |   |   |
|   |   |                      |   |   |
|   |   |   +--------------+   |   |   |
|   |   |   |   CONTENT    |   |   |   |
|   |   |   +--------------+   |   |   |
|   |   |                      |   |   |
|   |   +----------------------+   |   |
|   |                              |   |
|   +------------------------------+   |
|                                      |
+--------------------------------------+
```

**Remember:**

- Content – Actual content.
- Padding – Space inside the border.
- Border – Outline ng element.
- Margin – Space outside the border.

## 4. How to Calculate the Total Width

Important na maintindihan mo kung paano kinukuwenta ang actual width ng isang element.

By default, ang CSS ay gumagamit ng:

```css
box-sizing: content-box;
```

Sa `content-box`, ang declared width ay para lang sa content.

### Example

```css
.box {
    width: 200px;
    padding: 20px;
    border: 5px solid black;
    margin: 10px;
}
```

### Calculation

```text
Content Width = 200px

Left Padding = 20px
Right Padding = 20px

Left Border = 5px
Right Border = 5px

Left Margin = 10px
Right Margin = 10px
```

Total width:

```text
200 + 20 + 20 + 5 + 5 + 10 + 10

Total = 280px
```

<text color="secondary" size="sm">280px ang total horizontal space na occupied kasama ang margins.</text>

Pero ang actual border-box width ay 250px lang dahil hindi kasama ang margins.

### Formula

```text
Total Width =
Content Width
+ Left Padding
+ Right Padding
+ Left Border
+ Right Border
+ Left Margin
+ Right Margin
```

## 5. box-sizing Property

Ang `box-sizing` property ay ginagamit para kontrolin kung paano kinukuwenta ng browser ang width at height ng isang element.

May dalawang important values:

### A. content-box

Ito ang default value ng CSS.

```css
.box {
    box-sizing: content-box;
    width: 200px;
    padding: 20px;
    border: 5px solid black;
}
```

Calculation:

```text
Content Width = 200px
Padding = 40px
Border = 10px

Total Width = 250px
```

Hindi kasama ang padding at border sa declared width.

### B. border-box

Sa `border-box`, kasama na ang padding at border sa declared width at height.

```css
.box {
    box-sizing: border-box;
    width: 200px;
    padding: 20px;
    border: 5px solid black;
}
```

Calculation:

```text
Total Width = 200px

Padding = 40px
Border = 10px

Content Width = 150px
```

### Difference Between content-box and border-box

| Property | content-box | border-box |
|---|---|---|
| Width includes content | Yes | Yes |
| Width includes padding | No | Yes |
| Width includes border | No | Yes |
| Easier dimension control | Less predictable | More predictable |

## 6. Why Use box-sizing: border-box?

Commonly ginagamit ang `border-box` para mas madaling kontrolin ang dimensions ng website.

Example:

```css
* {
    box-sizing: border-box;
}
```

Ang universal selector `*` ay pumipili ng lahat ng elements.

Meaning: Lahat ng elements ay gagamit ng border-box sizing.

Mas madaling mag-compute ng card widths, form dimensions, at layouts dahil kasama na sa declared width ang padding at border.

**Best Practice:**

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

Kasama rito ang pseudo-elements na `::before` at `::after`.

## 7. Where is CSS Box Model Used?

Halos lahat ng layout-related styling ay gumagamit ng Box Model.

| Situation | Usage |
|---|---|
| Login Card | Padding, border, margin |
| Buttons | Padding, border |
| Input Fields | Padding, border |
| Product Cards | Width, padding, border |
| Dashboard | Margin, padding, dimensions |
| Website Sections | Width, height, margin |

---

# Lesson 14 – Margin

## 1. What is Margin?

Ang **Margin** ay CSS property na ginagamit para maglagay ng space sa labas ng border ng isang HTML element.

In simple terms, ito ang distance o pagitan ng isang element at iba pang elements.

### Example

```css
.box {
    margin: 20px;
}
```

Meaning: Magkakaroon ng 20px margin sa top, right, bottom, at left.

## 2. Where is Margin Used?

Commonly ginagamit ang margin sa:

1. Paglalagay ng space between cards.
2. Paghiwalay ng sections.
3. Paglalagay ng distance between headings and paragraphs.
4. Pag-position ng containers.
5. Pag-center ng fixed-width elements gamit ang auto margins.

## 3. margin-top

Ang `margin-top` ay ginagamit para maglagay ng space sa ibabaw ng element.

```css
.box {
    margin-top: 20px;
}
```

Meaning: Magkakaroon ng 20px space sa taas ng element.

**Where Used:** Paglalagay ng distance between heading at content sa ilalim nito.

## 4. margin-right

Ang `margin-right` ay ginagamit para maglagay ng space sa right side ng element.

```css
.box {
    margin-right: 20px;
}
```

**Where Used:** Horizontal spacing between elements.

## 5. margin-bottom

Ang `margin-bottom` ay ginagamit para maglagay ng space sa ilalim ng element.

```css
.box {
    margin-bottom: 30px;
}
```

**Where Used:** Spacing between cards, paragraphs, at sections.

## 6. margin-left

Ang `margin-left` ay ginagamit para maglagay ng space sa left side ng element.

```css
.box {
    margin-left: 20px;
}
```

**Where Used:** Horizontal positioning at spacing.

## 7. Margin Shorthand

Puwedeng gamitin ang `margin` para i-set ang apat na sides sa isang declaration.

### One Value

```css
.box {
    margin: 20px;
}
```

Meaning:

```text
Top    = 20px
Right  = 20px
Bottom = 20px
Left   = 20px
```

### Two Values

```css
.box {
    margin: 10px 20px;
}
```

Meaning:

```text
Top    = 10px
Bottom = 10px

Left   = 20px
Right  = 20px
```

### Three Values

```css
.box {
    margin: 10px 20px 30px;
}
```

Meaning:

```text
Top    = 10px
Left   = 20px
Right  = 20px
Bottom = 30px
```

### Four Values

```css
.box {
    margin: 10px 20px 30px 40px;
}
```

Order:

```text
Top → Right → Bottom → Left
```

Remember: Clockwise direction.

## 8. margin: auto

Ang `margin: auto` ay ginagamit para awtomatikong i-distribute ng browser ang available margin space.

Common use nito ay pag-center ng block element horizontally.

### Example

```css
.container {
    width: 500px;
    margin: 0 auto;
}
```

Explanation:

- `0` – Walang top at bottom margin.
- `auto` – Automatic ang left at right margins.

Result: Magiging horizontally centered ang container kung may available space.

**Important:** Kailangan may appropriate width o maximum width ang element para makita ang expected horizontal centering behavior.

## 9. Negative Margin

Puwede ring gumamit ng negative margin para ilapit o i-overlap ang isang element sa ibang elements.

### Example

```css
.box {
    margin-top: -20px;
}
```

Meaning: Ang element ay maaaring umusog pataas ng 20px relative sa normal spacing nito.

### Where is Negative Margin Used?

- Overlapping card designs.
- Pulling elements closer.
- Special layout adjustments.
- Decorative UI arrangements.

**Reminder:** Gamitin ito nang maingat dahil puwede itong magdulot ng overlapping at unexpected layouts.

## 10. Margin Collapse

Ang **Margin Collapse** ay behavior sa CSS kung saan ang certain vertical margins ng block elements ay nagsasama sa halip na simpleng i-add.

### Example

```html
<div class="box1">Box 1</div>
<div class="box2">Box 2</div>
```

```css
.box1 {
    margin-bottom: 30px;
}

.box2 {
    margin-top: 20px;
}
```

Maaaring 30px lang ang actual space sa pagitan ng dalawang boxes, hindi 50px.

Bakit?

Dahil nagko-collapse ang adjoining vertical margins, at sa positive margins, ang mas malaking margin ang karaniwang nagiging resulting gap.

### Important Notes

Margin collapse can happen between:

- Adjacent block elements.
- Parent and child block elements under certain conditions.
- Empty block elements under certain conditions.

Hindi nagko-collapse ang horizontal margins.

Hindi rin nagko-collapse ang margins ng flex items at grid items.

### Where is Margin Collapse Important?

- Vertical page spacing.
- Paragraph layouts.
- Section spacing.
- Nested containers.

---

# Lesson 15 – Padding

## 1. What is Padding?

Ang **Padding** ay CSS property na ginagamit para maglagay ng space sa pagitan ng content at border ng isang element.

In simple terms, ito ang inner spacing ng isang element.

### Example

```css
.card {
    padding: 20px;
}
```

Meaning: Magkakaroon ng 20px space sa pagitan ng content at border sa lahat ng sides.

## 2. Where is Padding Used?

Commonly ginagamit ang padding sa:

1. Login cards.
2. Buttons.
3. Input fields.
4. Navigation bars.
5. Product cards.
6. Dashboard panels.
7. Containers.

## 3. padding-top

Naglalagay ng space sa pagitan ng content at top border.

```css
.box {
    padding-top: 20px;
}
```

## 4. padding-right

Naglalagay ng space sa pagitan ng content at right border.

```css
.box {
    padding-right: 20px;
}
```

## 5. padding-bottom

Naglalagay ng space sa pagitan ng content at bottom border.

```css
.box {
    padding-bottom: 20px;
}
```

## 6. padding-left

Naglalagay ng space sa pagitan ng content at left border.

```css
.box {
    padding-left: 20px;
}
```

## 7. Padding Shorthand

Katulad ng margin, may shorthand din ang padding.

### One Value

```css
.box {
    padding: 20px;
}
```

All sides = 20px.

### Two Values

```css
.box {
    padding: 10px 20px;
}
```

```text
Top    = 10px
Bottom = 10px
Left   = 20px
Right  = 20px
```

### Three Values

```css
.box {
    padding: 10px 20px 30px;
}
```

```text
Top    = 10px
Left   = 20px
Right  = 20px
Bottom = 30px
```

### Four Values

```css
.box {
    padding: 10px 20px 30px 40px;
}
```

Order:

```text
Top → Right → Bottom → Left
```

## 8. Difference Between Margin and Padding

Ito ang isa sa pinakamahalagang differences na kailangan mong maintindihan.

| Margin | Padding |
|---|---|
| Space outside the border | Space inside the border |
| Separates elements | Separates content from border |
| Background does not extend into margin | Background extends behind padding |
| Can use negative values | Cannot use negative values |
| Vertical margins can collapse | Padding does not collapse |

### Visual Example

```text
          MARGIN
     +----------------+
     |     BORDER     |
     |  +----------+  |
     |  | PADDING  |  |
     |  | CONTENT  |  |
     |  +----------+  |
     +----------------+
```

### Practical Example

```html
<div class="card">
    <h2>Hello World</h2>
    <p>Welcome to my website.</p>
</div>
```

```css
.card {
    background-color: white;
    padding: 30px;
    margin: 20px;
    border: 1px solid gray;
}
```

Explanation:

- `padding: 30px` – Space sa loob ng card.
- `margin: 20px` – Space sa labas ng card.
- `border` – Outline ng card.

---

# Lesson 16 – Width and Height

## 1. What are Width and Height?

Ang `width` at `height` ay CSS properties na ginagamit para kontrolin ang dimensions ng isang HTML element.

- `width` – Horizontal dimension.
- `height` – Vertical dimension.

### Example

```css
.box {
    width: 300px;
    height: 200px;
}
```

Meaning:

- Width: 300px.
- Height: 200px.

## 2. Where are Width and Height Used?

| Element | Usage |
|---|---|
| Login Card | Control card dimensions |
| Images | Control image dimensions |
| Buttons | Control button size |
| Containers | Control layout area |
| Sidebar | Control sidebar width |
| Dashboard | Control panel dimensions |

## 3. width

Ang `width` property ay ginagamit para i-set ang horizontal size ng element.

### Example

```css
.container {
    width: 500px;
}
```

Meaning: 500px ang declared width ng element.

Puwede ring gumamit ng different CSS units.

```css
.container {
    width: 80%;
}
```

```css
.container {
    width: 50vw;
}
```

### Where is width Used?

- Cards.
- Forms.
- Containers.
- Images.
- Navigation bars.
- Sidebars.

## 4. height

Ang `height` property ay ginagamit para i-set ang vertical size ng element.

### Example

```css
.box {
    height: 300px;
}
```

Meaning: 300px ang declared height ng element.

### Where is height Used?

- Image containers.
- Hero sections.
- Cards with fixed dimensions.
- Sidebars.
- Full-screen layouts.

**Important:** Kapag content ang lumampas sa fixed height ng element, maaaring mag-overflow ito depende sa overflow settings.

## 5. min-width

Ang `min-width` ay ginagamit para mag-set ng minimum allowed width ng element.

Hindi dapat bumaba sa specified width ang element kapag normal sizing constraints ang pinag-uusapan.

### Example

```css
.container {
    width: 50%;
    min-width: 300px;
}
```

Meaning:

- Target width: 50% ng containing block.
- Minimum width: 300px.

### Where is min-width Used?

- Input fields.
- Navigation components.
- Cards.
- Responsive containers.
- Tables.

## 6. max-width

Ang `max-width` ay ginagamit para mag-set ng maximum allowed width ng element.

### Example

```css
.container {
    width: 100%;
    max-width: 1200px;
}
```

Meaning:

- Puwedeng mag-expand ang container hanggang 100% ng available width.
- Hindi ito lalampas sa 1200px.

### Where is max-width Used?

- Main website containers.
- Article layouts.
- Login forms.
- Dashboard content.
- Responsive cards.

### Common Practical Example

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

Ito ang common approach para magkaroon ng responsive centered container.

## 7. min-height

Ang `min-height` ay ginagamit para mag-set ng minimum height ng element.

### Example

```css
.hero {
    min-height: 400px;
}
```

Meaning: At least 400px ang height ng hero section, pero puwede pa itong lumaki kapag mas marami ang content.

### Where is min-height Used?

- Hero sections.
- Content containers.
- Dashboard panels.
- Page layouts.

## 8. max-height

Ang `max-height` ay ginagamit para mag-set ng maximum height ng element.

### Example

```css
.container {
    max-height: 400px;
}
```

Hindi lalampas sa 400px ang computed height nito under normal sizing constraints.

Pero tandaan: Ang content ay puwedeng lumampas sa visible area depende sa overflow behavior.

### Where is max-height Used?

- Scrollable panels.
- Dropdown menus.
- Modal content.
- Fixed-height sections.

## 9. Difference Between width, min-width, and max-width

| Property | Purpose |
|---|---|
| width | Target width ng element |
| min-width | Minimum allowed width |
| max-width | Maximum allowed width |

Example:

```css
.card {
    width: 100%;
    min-width: 250px;
    max-width: 500px;
}
```

## 10. Difference Between height, min-height, and max-height

| Property | Purpose |
|---|---|
| height | Target height |
| min-height | Minimum allowed height |
| max-height | Maximum allowed height |

Example:

```css
.card {
    min-height: 200px;
    max-height: 500px;
}
```

## 11. auto Value

Ang `auto` ay ginagamit para hayaan ang browser na kalkulahin ang value based sa layout rules at available space.

### Example: Width

```css
.container {
    width: auto;
}
```

### Example: Height

```css
.container {
    height: auto;
}
```

Sa block elements, ang default `width: auto` ay karaniwang nagfi-fill ng available horizontal space.

Ang `height: auto` naman ay karaniwang nakadepende sa content.

## 12. Practical Example – Responsive Card

### HTML

```html
<div class="card">
    <h2>Product Name</h2>

    <p>
        This is a sample product description.
    </p>

    <button>View Product</button>
</div>
```

### CSS

```css
* {
    box-sizing: border-box;
}

.card {
    width: 100%;
    max-width: 400px;
    min-height: 250px;
    padding: 25px;
    margin: 20px auto;
    background-color: white;
    border: 1px solid #dddddd;
    border-radius: 10px;
}
```

Explanation:

- `width: 100%` – Gamitin ang available width.
- `max-width: 400px` – Limitahan ang maximum width.
- `min-height: 250px` – Minimum height ng card.
- `padding: 25px` – Inner spacing.
- `margin: 20px auto` – Vertical spacing at horizontal centering.

---

# Lesson 17 – Display Properties

## 1. What is the display Property?

Ang `display` property ay ginagamit para kontrolin kung paano ipinapakita at inaayos ng browser ang isang HTML element sa layout.

In simple terms, ito ang nagde-determine kung paano kikilos ang isang element pagdating sa layout.

Examples:

- Block elements.
- Inline elements.
- Inline-block elements.
- Flex containers.
- Grid containers.
- Hidden elements.

### Where is display Used?

- Navigation bars.
- Cards.
- Buttons.
- Forms.
- Sidebars.
- Dropdown menus.
- Dashboard layouts.
- Responsive websites.

## 2. display: block

Ang `display: block` ay ginagawang block-level box ang isang element.

Common characteristics:

1. Karaniwang nagsisimula sa bagong line.
2. Karaniwang kino-consume ang available width ng parent.
3. Puwedeng kontrolin ang width at height.
4. Puwedeng gumamit ng margin at padding sa lahat ng sides.

### Example

```html
<div class="box">Box 1</div>
<div class="box">Box 2</div>
```

```css
.box {
    display: block;
    background-color: lightblue;
    margin-bottom: 10px;
}
```

Result: Magkakahiwalay ang boxes sa magkakaibang lines.

### Common Block Elements

- `<div>`
- `<p>`
- `<h1>` hanggang `<h6>`
- `<section>`
- `<article>`

### Where is block Used?

- Main containers.
- Sections.
- Cards.
- Paragraph layouts.
- Content wrappers.

## 3. display: inline

Ang `display: inline` ay ginagamit para gawing inline-level ang isang element.

Common characteristics:

1. Hindi nagsisimula sa bagong line.
2. Umaayon sa text flow.
3. Hindi karaniwang naa-apply ang width at height sa inline non-replaced elements.
4. Horizontal padding, border, at margin ay gumagana, pero vertical margins ay hindi nakakaapekto sa normal line layout sa parehong paraan tulad ng block elements.

### Example

```html
<span>Hello</span>
<span>World</span>
```

```css
span {
    display: inline;
    background-color: yellow;
}
```

Result: Magkatabi ang dalawang spans kung may available space.

### Common Inline Elements

- `<span>`
- `<a>`
- `<strong>`
- `<em>`

### Where is inline Used?

- Text highlighting.
- Inline links.
- Emphasized words.
- Text decorations.

## 4. display: inline-block

Ang `display: inline-block` ay combination ng inline at block behavior.

Common characteristics:

1. Puwedeng pumuwesto katabi ng ibang inline-level content.
2. Puwedeng kontrolin ang width at height.
3. Puwedeng mag-apply ng padding at margins sa lahat ng sides.
4. Hindi ito automatic na nagsisimula sa bagong line.

### Example

```html
<button class="btn">Login</button>
<button class="btn">Register</button>
```

```css
.btn {
    display: inline-block;
    width: 120px;
    height: 40px;
    padding: 10px;
}
```

Result: Magkatabi ang buttons pero may controlled dimensions.

### Where is inline-block Used?

- Buttons.
- Small badges.
- Navigation items.
- Small UI components.
- Inline cards.

## 5. Difference Between block, inline, and inline-block

| Feature | block | inline | inline-block |
|---|---|---|---|
| New line | Yes | No | No |
| Set width | Yes | Generally no | Yes |
| Set height | Yes | Generally no | Yes |
| Padding | All sides | All sides, with vertical layout caveats | All sides |
| Margin | All sides | Horizontal margins affect flow; vertical margins don't affect line layout normally | All sides |

## 6. display: none

Ang `display: none` ay ginagamit para itago ang isang element at alisin ito sa normal layout.

### Example

```css
.menu {
    display: none;
}
```

Result:

- Hindi makikita ang element.
- Hindi ito mag-o-occupy ng space sa normal layout.

### Where is display: none Used?

- Hidden dropdown menus.
- Closed navigation menus.
- Hidden modal windows.
- Conditional interface elements.

## 7. display: flex

Ang `display: flex` ay ginagamit para gumawa ng Flexbox layout.

Ang Flexbox ay one-dimensional layout system na designed para ayusin ang items sa isang row o column.

### Example

```html
<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
</div>
```

```css
.container {
    display: flex;
}
```

Result: Magkakatabi ang items by default.

### Common Flexbox Properties

#### A. flex-direction

Kinokontrol nito kung row o column ang direction ng flex items.

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Common values:

| Value | Meaning |
|---|---|
| row | Horizontal direction |
| row-reverse | Reverse horizontal direction |
| column | Vertical direction |
| column-reverse | Reverse vertical direction |

Example:

```css
.container {
    display: flex;
    flex-direction: column;
}
```

Magiging vertical ang arrangement ng items.

#### B. justify-content

Ginagamit para i-align at i-distribute ang flex items sa main axis.

```css
.container {
    display: flex;
    justify-content: center;
}
```

Common values:

| Value | Meaning |
|---|---|
| flex-start | Start ng main axis |
| flex-end | End ng main axis |
| center | Center |
| space-between | Space between items |
| space-around | Space around items |
| space-evenly | Equal spacing between and around items |

**Important:** Depende sa `flex-direction` ang main axis.

#### C. align-items

Ginagamit para i-align ang flex items sa cross axis.

```css
.container {
    display: flex;
    align-items: center;
}
```

Common values:

- stretch
- flex-start
- flex-end
- center
- baseline

#### D. flex-wrap

Kinokontrol nito kung puwedeng lumipat sa next line ang flex items kapag kulang ang available space.

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

Values:

- nowrap
- wrap
- wrap-reverse

#### E. gap

Ginagamit para maglagay ng spacing sa pagitan ng flex items.

```css
.container {
    display: flex;
    gap: 20px;
}
```

### Where is Flexbox Used?

- Navigation bars.
- Centered login forms.
- Horizontal card layouts.
- Sidebars.
- Button groups.
- Header layouts.

## 8. display: grid

Ang `display: grid` ay ginagamit para gumawa ng CSS Grid layout.

Ang CSS Grid ay two-dimensional layout system na kayang mag-control ng rows at columns simultaneously.

### Example

```html
<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
    <div class="item">4</div>
</div>
```

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
}
```

Result: Dalawang columns ang layout.

### Common Grid Properties

#### A. grid-template-columns

Ginagamit para mag-set ng column structure.

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px;
}
```

Meaning: Dalawang columns na tig-200px.

#### B. grid-template-rows

Ginagamit para mag-set ng row sizes.

```css
.container {
    display: grid;
    grid-template-rows: 100px 200px;
}
```

#### C. gap

Ginagamit para maglagay ng spacing sa rows at columns.

```css
.container {
    display: grid;
    gap: 20px;
}
```

#### D. repeat()

Ginagamit para ulitin ang column o row definitions.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

Meaning: Three equal columns.

#### E. fr Unit

Ang `fr` ay fractional unit na ginagamit para mag-distribute ng available space sa Grid container.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr;
}
```

Meaning:

- First column: 1 fraction.
- Second column: 2 fractions.

### Where is Grid Used?

- Dashboard layouts.
- Product galleries.
- Image galleries.
- Multi-column layouts.
- Complex page structures.

## 9. Difference Between Flexbox and Grid

| Feature | Flexbox | Grid |
|---|---|---|
| Layout | One-dimensional | Two-dimensional |
| Main Focus | Row or column | Rows and columns |
| Best For | Navigation, button groups | Dashboards, galleries |
| Arrangement | Flexible item flow | Structured grid |
| Dimensions | Content-driven flexibility | Row and column control |

**Important:** Hindi ibig sabihin na Flexbox lang o Grid lang ang dapat gamitin. Puwede silang pagsamahin sa isang website.

---

# Lesson 18 – Position Properties

## 1. What are CSS Position Properties?

Ang `position` property ay ginagamit para kontrolin kung paano inilalagay o pinoposisyon ang isang HTML element sa webpage.

Through positioning, puwede nating:

- Ilipat ang element from its normal position.
- Maglagay ng element sa ibabaw ng ibang element.
- I-fix ang element sa viewport.
- Gumawa ng sticky navigation bars.
- Mag-position ng icons inside input fields.

May limang common position values:

1. static
2. relative
3. absolute
4. fixed
5. sticky

## 2. Position: static

Ang `position: static` ang default positioning behavior ng HTML elements.

Meaning: Ang element ay sumusunod sa normal document flow.

### Example

```css
.box {
    position: static;
}
```

Sa static positioning, hindi gumagana ang `top`, `right`, `bottom`, at `left` bilang positioning offsets.

### Where is static Used?

- Normal paragraphs.
- Headings.
- Standard containers.
- Regular content layouts.

### Important

Hindi mo kailangang laging isulat ang `position: static` dahil ito na ang default value ng karamihan ng elements.

---

## 3. Position: relative

Ang `position: relative` ay ginagamit para ilipat ang element relative sa original position nito.

Ang element ay nananatili sa normal document flow.

### Example

```html
<div class="box">
    Hello World!
</div>
```

```css
.box {
    position: relative;
    top: 20px;
    left: 30px;
}
```

### Explanation

- `position: relative` – Ginagawang relative positioned ang element.
- `top: 20px` – Ililipat pababa ng 20px.
- `left: 30px` – Ililipat pakanan ng 30px.

### Important

Kahit nailipat ang element, retained pa rin ang original space nito sa normal layout.

### Where is relative Used?

1. As a reference point for absolute children.
2. Small positioning adjustments.
3. Badge positioning.
4. Icon placement.
5. Decorative elements.

### Practical Example

```html
<div class="card">
    <span class="badge">NEW</span>
    <h2>Product Name</h2>
</div>
```

```css
.card {
    position: relative;
}

.badge {
    position: absolute;
    top: 10px;
    right: 10px;
}
```

Dito, ang `.card` ang magiging positioning reference ng `.badge`.

---

## 4. Position: absolute

Ang `position: absolute` ay ginagamit para mag-position ng element relative sa kanyang nearest positioned ancestor.

Ang positioned ancestor ay ancestor element na may position value na hindi `static`.

Kung walang positioned ancestor, ang containing block ay karaniwang ang initial containing block.

### Example

```html
<div class="container">

    <div class="box">
        Absolute Element
    </div>

</div>
```

```css
.container {
    position: relative;
    width: 300px;
    height: 200px;
    background-color: lightgray;
}

.box {
    position: absolute;
    top: 10px;
    right: 10px;
    background-color: blue;
    color: white;
}
```

### Explanation

- `.container` – Positioned ancestor.
- `.box` – Absolute positioned element.
- `top: 10px` – 10px mula sa top reference.
- `right: 10px` – 10px mula sa right reference.

### Important Characteristics

1. Usually removed from normal document flow.
2. Hindi nagre-reserve ng normal layout space.
3. Puwedeng mag-overlap sa ibang elements.
4. Nakadepende sa containing block ang positioning reference.

### Where is absolute Used?

- Badges sa cards.
- Icons inside inputs.
- Dropdown arrows.
- Image overlays.
- Close buttons sa modal.
- Decorative elements.

### Practical Example: Password Icon

```html
<div class="password-container">
    <input type="password" placeholder="Password">
    <span class="eye-icon">Show</span>
</div>
```

```css
.password-container {
    position: relative;
    width: 300px;
}

.password-container input {
    width: 100%;
    padding: 12px 60px 12px 12px;
}

.eye-icon {
    position: absolute;
    top: 50%;
    right: 12px;
    transform: translateY(-50%);
}
```

Ang eye icon ay naka-position sa loob ng input container.

---

## 5. Position: fixed

Ang `position: fixed` ay ginagamit para i-position ang isang element relative sa viewport o ibang fixed-position containing block.

Karaniwang nananatili ito sa parehong screen position kahit mag-scroll ang user.

### Example

```css
.navbar {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
}
```

Meaning:

- `top: 0` – Nasa pinakataas ng viewport.
- `left: 0` – Naka-align sa left.
- `width: 100%` – Full available width ng containing block.

### Where is fixed Used?

- Fixed navigation bars.
- Floating action buttons.
- Back-to-top buttons.
- Chat widgets.
- Persistent interface controls.

### Important

May ilang ancestor properties tulad ng `transform` na maaaring magbago ng containing block ng fixed-position element. Kaya hindi sa lahat ng cases ay direct viewport ang reference nito.

### Practical Example

```html
<button class="back-to-top">
    Back to Top
</button>
```

```css
.back-to-top {
    position: fixed;
    bottom: 20px;
    right: 20px;
    padding: 12px 20px;
}
```

Mananatili ang button sa lower-right position habang nag-i-scroll.

---

## 6. Position: sticky

Ang `position: sticky` ay combination ng relative at fixed-like positioning behavior.

Initially, sumusunod ang element sa normal document flow.

Kapag naabot nito ang specified threshold habang nag-scroll, maaari itong manatiling naka-stick sa position nito within its scrolling container.

### Example

```css
.navbar {
    position: sticky;
    top: 0;
}
```

Meaning:

Kapag umabot ang navbar sa top threshold na 0 habang nag-scroll, mananatili itong naka-stick sa taas ng scrolling area.

### Important

Kailangan ng kahit isang inset offset tulad ng `top`, `right`, `bottom`, o `left` para magkaroon ng sticky behavior sa corresponding axis.

### Where is sticky Used?

- Sticky navigation bars.
- Table headers.
- Sidebar menus.
- Section headings.
- Documentation navigation.

### Practical Example

```html
<header class="navbar">
    My Website
</header>

<main>
    <section>
        <h1>Welcome</h1>
        <p>Website content...</p>
    </section>
</main>
```

```css
.navbar {
    position: sticky;
    top: 0;
    background-color: white;
    padding: 15px;
    z-index: 10;
}
```

### Difference Between Fixed and Sticky

| Fixed | Sticky |
|---|---|
| Removed from normal flow | Retains normal flow space |
| Usually viewport-relative | Sticks within its scrolling container |
| Positioned based on offsets | Initially behaves like relative |
| Usually always stays at specified position | Sticks after reaching its threshold |

---

## 7. top, right, bottom, and left

Ang `top`, `right`, `bottom`, at `left` ay inset properties na ginagamit para kontrolin ang positioning offsets ng positioned elements.

### Example

```css
.box {
    position: absolute;
    top: 20px;
    right: 30px;
}
```

Meaning:

- `top: 20px` – Top offset.
- `right: 30px` – Right offset.

### Common Properties

| Property | Purpose |
|---|---|
| top | Offset from top |
| right | Offset from right |
| bottom | Offset from bottom |
| left | Offset from left |

**Important:** Hindi ginagamit ang mga offsets na ito para i-position ang normal static elements.

---

## 8. z-index

Ang `z-index` property ay ginagamit para kontrolin ang stacking order ng overlapping elements.

In simple terms, ito ang tumutulong mag-determine kung anong element ang nasa ibabaw o likod ng ibang elements.

### Example

```html
<div class="box box1"></div>
<div class="box box2"></div>
```

```css
.box {
    width: 150px;
    height: 150px;
    position: absolute;
}

.box1 {
    background-color: red;
    z-index: 1;
}

.box2 {
    background-color: blue;
    left: 50px;
    top: 50px;
    z-index: 2;
}
```

Result:

Ang `.box2` ay nasa ibabaw ng `.box1` sa overlapping area.

### How z-index Works

- Higher stacking level – Usually appears in front within the same stacking context.
- Lower stacking level – Usually appears behind.
- `auto` – Default behavior.

### Where is z-index Used?

- Modals.
- Dropdown menus.
- Navigation bars.
- Tooltips.
- Floating buttons.
- Image overlays.

### Important: Stacking Context

Hindi palaging puwedeng talunin ng sobrang taas na `z-index` ang ibang element.

May concept na tinatawag na **Stacking Context**.

Ang ilang CSS properties na puwedeng gumawa ng stacking context ay:

- Positioned elements with a z-index other than auto.
- `position: fixed`.
- `position: sticky`.
- `opacity` less than 1.
- `transform` other than none.
- `isolation: isolate`.

Ang child elements ay constrained sa stacking context ng kanilang parent.

---

## 9. Complete Comparison of Position Properties

| Position | Normal Flow | Positioning Reference | Main Usage |
|---|---|---|---|
| static | Yes | Normal document flow | Default layout |
| relative | Yes | Original position | Small adjustments, positioning parent |
| absolute | No | Nearest positioned ancestor / containing block | Badges, overlays |
| fixed | No | Usually viewport | Floating buttons, fixed navbar |
| sticky | Yes | Scrolling container and sticky threshold | Sticky headers |

## 10. Practical Example – Dashboard Layout

### HTML

```html
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard Layout</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <nav class="navbar">
        <h2>My Dashboard</h2>
    </nav>

    <aside class="sidebar">
        <p>Dashboard</p>
        <p>Users</p>
        <p>Settings</p>
    </aside>

    <main class="content">

        <div class="card">
            <span class="badge">NEW</span>

            <h2>Welcome Back!</h2>

            <p>This is your dashboard content.</p>
        </div>

    </main>

    <button class="floating-button">
        Help
    </button>

</body>
</html>
```

### CSS

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
}

.navbar {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 60px;
    padding: 10px 20px;
    background-color: white;
    z-index: 100;
}

.sidebar {
    position: fixed;
    top: 60px;
    left: 0;
    width: 220px;
    height: calc(100vh - 60px);
    padding: 20px;
    background-color: #222;
    color: white;
}

.content {
    margin-top: 60px;
    margin-left: 220px;
    padding: 30px;
}

.card {
    position: relative;
    max-width: 500px;
    padding: 30px;
    background-color: white;
    border-radius: 10px;
}

.badge {
    position: absolute;
    top: 10px;
    right: 10px;
    padding: 5px 10px;
    background-color: red;
    color: white;
}

.floating-button {
    position: fixed;
    right: 20px;
    bottom: 20px;
    padding: 12px 20px;
    background-color: blue;
    color: white;
    border: none;
    border-radius: 20px;
}
```

### Explanation

| Element | CSS Property | Purpose |
|---|---|---|
| Navbar | `position: fixed` | Manatili sa top |
| Sidebar | `position: fixed` | Manatili sa left |
| Content | `margin-top`, `margin-left` | Iwasan ang overlap sa fixed areas |
| Card | `position: relative` | Reference point ng badge |
| Badge | `position: absolute` | Ilagay sa top-right ng card |
| Help Button | `position: fixed` | Manatili sa bottom-right |

---

# Phase 3 – Summary and Key Takeaways

## What We Learned

| Lesson | Important Concepts |
|---|---|
| 13 – Understanding the CSS Box Model | Content, Padding, Border, Margin, box-sizing |
| 14 – Margin | margin-top, margin-right, margin-bottom, margin-left, shorthand, auto, negative margin, margin collapse |
| 15 – Padding | padding-top, padding-right, padding-bottom, padding-left, shorthand |
| 16 – Width and Height | width, height, min-width, max-width, min-height, max-height, auto |
| 17 – Display Properties | block, inline, inline-block, none, flex, grid |
| 18 – Position Properties | static, relative, absolute, fixed, sticky, offsets, z-index |

## Important Things to Remember

1. Every HTML element is treated as a box in the CSS Box Model.
2. Content is the actual content inside an element.
3. Padding is the space between content and border.
4. Border is the outline surrounding the element.
5. Margin is the space outside the border.
6. `box-sizing: border-box` includes padding and border in declared dimensions.
7. Margin controls external spacing.
8. Padding controls internal spacing.
9. Width controls horizontal dimensions.
10. Height controls vertical dimensions.
11. `min-width` and `max-width` help control responsive dimensions.
12. `display: block` creates block-level layout behavior.
13. `display: inline` follows inline text flow.
14. `display: inline-block` combines inline flow with controllable dimensions.
15. Flexbox is a one-dimensional layout system.
16. Grid is a two-dimensional layout system.
17. `position: relative` retains its original layout space.
18. `position: absolute` is removed from normal document flow.
19. `position: fixed` usually stays relative to the viewport.
20. `position: sticky` sticks after reaching a specified scrolling threshold.
21. `z-index` controls stacking order within stacking contexts.

---

# End of Phase 3

