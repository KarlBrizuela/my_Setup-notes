# Phase 4 – Flexbox & Grid

## Goal: Matutong gumawa ng modern layouts without relying on excessive positioning.

---

# Lesson 19 – Introduction to Flexbox

## 1. What is Flexbox?

Ang **Flexbox** o Flexible Box Layout ay isang CSS layout system na ginagamit para ayusin, i-align, at ipamahagi ang mga elements sa loob ng isang container.

Ginagamit ito kapag gusto mong maglagay ng elements:
- Magkatabi (horizontal).
- Patayo (vertical).
- Pantay-pantay ang spacing.
- Naka-center horizontally at vertically.
- Flexible ang arrangement depende sa available space.

### Simple Analogy

Imagine mo na may isang kahon ka na may tatlong libro.

Gusto mong:
- Ilagay sila sa isang row.
- Pantayin ang pagitan nila.
- I-center sila sa gitna ng kahon.

Instead na gumamit ka ng maraming `margin`, `position`, at `left`, puwede mong gamitin ang Flexbox para automatic na ayusin ang arrangement.

## 2. Important Concepts in Flexbox

May dalawang importanteng parts ang Flexbox:

**A. Flex Container**

Ito ang parent element na naglalaman ng mga flex items.

**B. Flex Items**

Ito naman ang child elements sa loob ng flex container.

Example:

```html
<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
</div>
```

```css
.container {
    display: flex;
}

.box {
    background-color: lightblue;
    padding: 20px;
    margin: 5px;
}
```

Dahil ginamit natin ang:

```css
display: flex;
```

Ang mga child elements na `Box 1`, `Box 2`, at `Box 3` ay automatically na magkakatabi sa isang row.

## 3. How to Activate Flexbox

Para magamit ang Flexbox, kailangan mong lagyan ng:

```css
display: flex;
```

sa parent container.

Example:

```css
.container {
    display: flex;
}
```

Importanteng tandaan:

Ang `display: flex` ay inilalagay sa parent element, hindi sa bawat child element.

## 4. Main Axis and Cross Axis

Dalawang importanteng direction ang dapat mong maintindihan sa Flexbox.

**Main Axis**

Ito ang pangunahing direction kung saan naka-arrange ang flex items.

**Cross Axis**

Ito naman ang direction na perpendicular o perpendicular sa main axis.

Kapag default ang Flexbox (`flex-direction: row`):

- Main Axis = Horizontal
- Cross Axis = Vertical

Kapag `flex-direction: column`:

- Main Axis = Vertical
- Cross Axis = Horizontal

Mahalaga ito dahil ang `justify-content` ay nag-aayos sa Main Axis, habang ang `align-items` ay nag-aayos sa Cross Axis.

## 5. Saan Ginagamit ang Flexbox?

Common examples:

- Navigation bars.
- Header layouts.
- Centering elements.
- Login forms.
- Product cards.
- Buttons na magkatabi.
- Sidebar at main content arrangements.
- Responsive components.

---

# Lesson 20 – Flex Direction and Flex Wrap

## Part A: Flex Direction

### 1. What is flex-direction?

Ang `flex-direction` ay ginagamit para kontrolin kung saang direction naka-arrange ang flex items.

Syntax:

```css
.container {
    display: flex;
    flex-direction: value;
}
```

May apat na values ang `flex-direction`:

### 1. row

Default value ng Flexbox.

Inilalagay ang items horizontally mula left to right.

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Visual arrangement:

```text
[Box 1] [Box 2] [Box 3]
```

### 2. row-reverse

Inilalagay ang items horizontally pero reversed ang order.

```css
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

Visual arrangement:

```text
[Box 3] [Box 2] [Box 1]
```

### 3. column

Inilalagay ang items vertically mula top to bottom.

```css
.container {
    display: flex;
    flex-direction: column;
}
```

Visual arrangement:

```text
[Box 1]

[Box 2]

[Box 3]
```

### 4. column-reverse

Inilalagay ang items vertically pero reversed ang order.

```css
.container {
    display: flex;
    flex-direction: column-reverse;
}
```

Visual arrangement:

```text
[Box 3]

[Box 2]

[Box 1]
```

### Comparison

| Value | Arrangement |
|---|---|
| row | Horizontal, normal order |
| row-reverse | Horizontal, reversed order |
| column | Vertical, normal order |
| column-reverse | Vertical, reversed order |

## Part B: Flex Wrap

### 1. What is flex-wrap?

Ang `flex-wrap` ay ginagamit para kontrolin kung papayagan bang lumipat sa next line ang flex items kapag kulang na ang available space sa container.

Halimbawa, may limang cards ka. Kapag hindi na kasya ang lahat sa isang row, puwedeng ilipat ng Flexbox ang ibang cards sa next row.

Syntax:

```css
.container {
    display: flex;
    flex-wrap: value;
}
```

### 2. Values of flex-wrap

**A. nowrap**

Default value.

Hindi lilipat sa next line ang items kahit kulang na ang space.

```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

**B. wrap**

Pinapayagan ang items na lumipat sa next line kapag wala nang sapat na space.

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

**C. wrap-reverse**

Pinapayagan ang items na mag-wrap pero reversed ang direction ng cross-axis lines.

```css
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

## 3. Flex Flow Shorthand

Ang `flex-flow` ay shorthand property na pinagsasama ang `flex-direction` at `flex-wrap`.

Instead na:

```css
.container {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
}
```

Puwede mong gamitin:

```css
.container {
    display: flex;
    flex-flow: row wrap;
}
```

## 4. Saan Ginagamit ang Flex Direction at Flex Wrap?

- `row` para sa navigation bars.
- `column` para sa vertical forms.
- `row-reverse` para sa reversed horizontal arrangement.
- `wrap` para sa responsive card layouts.
- `nowrap` para sa layouts na kailangang manatili sa isang line.

---

# Lesson 21 – Justify Content and Align Items

Ito ang dalawang pinaka-importanteng Flexbox properties pagdating sa alignment.

## Part A: justify-content

### 1. What is justify-content?

Ang `justify-content` ay ginagamit para ayusin ang spacing at position ng flex items along the **Main Axis**.

Tandaan: Ang Main Axis ay nakadepende sa `flex-direction`.

Kapag `row`, horizontal ang Main Axis.

Kapag `column`, vertical ang Main Axis.

Syntax:

```css
.container {
    display: flex;
    justify-content: value;
}
```

### 2. Values of justify-content

**A. flex-start**

I-a-align ang items sa simula ng Main Axis.

```css
.container {
    display: flex;
    justify-content: flex-start;
}
```

**B. flex-end**

I-a-align ang items sa dulo ng Main Axis.

```css
.container {
    display: flex;
    justify-content: flex-end;
}
```

**C. center**

I-a-align ang items sa gitna ng Main Axis.

```css
.container {
    display: flex;
    justify-content: center;
}
```

**D. space-between**

Pantay ang space between items. Walang extra space sa magkabilang outer edges.

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

**E. space-around**

May space sa paligid ng bawat item. Ang space sa outer edges ay kalahati ng space sa pagitan ng dalawang items.

```css
.container {
    display: flex;
    justify-content: space-around;
}
```

**F. space-evenly**

Pantay-pantay ang spacing sa pagitan ng items at sa dalawang outer edges.

```css
.container {
    display: flex;
    justify-content: space-evenly;
}
```

### Comparison

| Value | Behavior |
|---|---|
| flex-start | Nasa simula ang items |
| flex-end | Nasa dulo ang items |
| center | Nasa gitna ang items |
| space-between | Space between items, walang outer spacing |
| space-around | May space sa paligid ng bawat item |
| space-evenly | Pantay ang lahat ng spacing |

## Part B: align-items

### 1. What is align-items?

Ang `align-items` ay ginagamit para i-align ang flex items along the **Cross Axis**.

Kung `flex-direction: row`, vertical alignment ang kinokontrol nito.

Kung `flex-direction: column`, horizontal alignment ang kinokontrol nito.

Syntax:

```css
.container {
    display: flex;
    align-items: value;
}
```

### 2. Values of align-items

**A. stretch**

Default value.

I-stretch ang items para punan ang available space sa Cross Axis, kung wala silang fixed size na pumipigil dito.

```css
.container {
    display: flex;
    align-items: stretch;
}
```

**B. flex-start**

I-aalign ang items sa simula ng Cross Axis.

```css
.container {
    display: flex;
    align-items: flex-start;
}
```

**C. flex-end**

I-aalign ang items sa dulo ng Cross Axis.

```css
.container {
    display: flex;
    align-items: flex-end;
}
```

**D. center**

I-aalign ang items sa gitna ng Cross Axis.

```css
.container {
    display: flex;
    align-items: center;
}
```

**E. baseline**

I-aalign ang text baselines ng mga items.

Useful ito kapag magkakaiba ang font sizes ng text sa loob ng flex items.

```css
.container {
    display: flex;
    align-items: baseline;
}
```

## 3. Difference Between justify-content and align-items

Ito ang dapat mong tandaan:

| Property | Purpose |
|---|---|
| justify-content | Alignment along Main Axis |
| align-items | Alignment along Cross Axis |

Example:

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 300px;
}
```

Sa example na ito, naka-center ang items horizontally at vertically dahil `row` ang default direction.

## 4. Saan Ginagamit?

- Centering login forms.
- Pag-aayos ng navbar links.
- Paglalagay ng buttons sa magkabilang dulo.
- Pag-align ng icons at text.
- Pagpapantay ng product cards.
- Pag-aayos ng content sa header at footer.

---

# Lesson 22 – Flex Grow, Shrink and Basis

Ang lesson na ito ay tungkol sa kung paano nag-a-adjust ang flex items depende sa available space sa container.

May tatlong importanteng properties:

1. `flex-grow`
2. `flex-shrink`
3. `flex-basis`

## Part A: flex-grow

### 1. What is flex-grow?

Ang `flex-grow` ay nagtatakda kung gaano kalaking bahagi ng extra available space ang puwedeng kunin ng isang flex item.

Simple explanation:

Kapag may extra space sa container, puwedeng lumaki ang flex items depende sa kanilang `flex-grow` values.

Syntax:

```css
.item {
    flex-grow: number;
}
```

Example:

```css
.container {
    display: flex;
}

.box1 {
    flex-grow: 1;
}

.box2 {
    flex-grow: 2;
}

.box3 {
    flex-grow: 1;
}
```

Ang ratio ng extra space ay:

- Box 1 = 1 part
- Box 2 = 2 parts
- Box 3 = 1 part

Ibig sabihin, dalawang beses ang share ni Box 2 sa extra space kumpara sa Box 1 at Box 3.

Important: Hindi ibig sabihin nito na automatic na dalawang beses ang total width ng Box 2. Ang `flex-grow` ay naghahati lamang ng extra available space ayon sa ratio.

## Part B: flex-shrink

### 1. What is flex-shrink?

Ang `flex-shrink` ay nagtatakda kung gaano kalaki ang puwedeng ibawas sa size ng isang flex item kapag kulang ang space sa container.

Syntax:

```css
.item {
    flex-shrink: number;
}
```

Example:

```css
.box1 {
    flex-shrink: 1;
}

.box2 {
    flex-shrink: 0;
}
```

Explanation:

- `flex-shrink: 1` – Puwedeng lumiit ang item kapag kulang ang space.
- `flex-shrink: 0` – Hindi ito liliit dahil sa flex shrinking.

Default value:

```css
flex-shrink: 1;
```

Important: Hindi simpleng fixed ratio ang final reduction kapag magkakaiba ang base sizes ng items. Isinasaalang-alang din ng browser ang kanilang flex basis at sizing constraints.

## Part C: flex-basis

### 1. What is flex-basis?

Ang `flex-basis` ay nagtatakda ng initial main size ng isang flex item bago i-distribute ang extra space o i-apply ang shrinking.

Simple explanation:

Ito ang panimulang size ng item along the Main Axis.

Syntax:

```css
.item {
    flex-basis: value;
}
```

Example:

```css
.box1 {
    flex-basis: 200px;
}

.box2 {
    flex-basis: 300px;
}
```

Kung `flex-direction: row`, ang `flex-basis` ay karaniwang tumutukoy sa initial width.

Kung `flex-direction: column`, ang `flex-basis` ay karaniwang tumutukoy sa initial height.

Common values:

- `auto`
- `0`
- `200px`
- `50%`

## Part D: flex Shorthand

Puwedeng pagsamahin ang `flex-grow`, `flex-shrink`, at `flex-basis` gamit ang `flex` shorthand.

Syntax:

```css
.item {
    flex: grow shrink basis;
}
```

Example:

```css
.item {
    flex: 1 1 200px;
}
```

Meaning:

- `1` = flex-grow
- `1` = flex-shrink
- `200px` = flex-basis

May common shorthand din:

```css
.item {
    flex: 1;
}
```

Sa common browser implementation, ito ay katumbas ng `flex: 1 1 0%`.

Ibig sabihin, ang items ay maaaring lumaki at lumiit, at nagsisimula sa zero percent basis.

## 3. Comparison

| Property | Purpose |
|---|---|
| flex-grow | Pagpapalaki ng item gamit ang extra space |
| flex-shrink | Pagpapaliit ng item kapag kulang ang space |
| flex-basis | Initial main size ng item |

## 4. Saan Ginagamit?

- Equal-width columns.
- Responsive navigation items.
- Dashboard panels.
- Product cards.
- Sidebar at main content layouts.
- Flexible content containers.

---

# Lesson 23 – Introduction to CSS Grid

## 1. What is CSS Grid?

Ang **CSS Grid** ay isang CSS layout system na ginagamit para gumawa ng two-dimensional layouts.

Ang ibig sabihin ng two-dimensional ay kaya nitong kontrolin ang arrangement ng elements sa dalawang directions:

- Rows – Horizontal arrangement.
- Columns – Vertical arrangement.

Mas useful ang Grid kapag gumagawa ka ng layouts na may maraming rows at columns.

### Simple Analogy

Imagine mo ang isang chessboard.

May rows at columns ito. Bawat cell ay may sariling position.

Ganoon din ang CSS Grid. Maaari mong kontrolin kung ilang columns at rows ang gusto mo at kung gaano kalaki ang bawat isa.

## 2. Flexbox vs CSS Grid

Pareho silang layout systems pero may pagkakaiba sa kanilang pangunahing purpose.

| Flexbox | CSS Grid |
|---|---|
| One-dimensional layout | Two-dimensional layout |
| Focus sa isang axis at a time | Focus sa rows at columns |
| Best for rows or columns | Best for structured grids |
| Flexible arrangement ng items | Structured arrangement ng items |

### Example: Flexbox

```css
.container {
    display: flex;
    gap: 10px;
}
```

Useful ito kapag gusto mong ayusin ang elements sa isang row o column.

### Example: CSS Grid

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}
```

Useful ito kapag gusto mong gumawa ng three-column layout.

## 3. How to Activate CSS Grid

Para magamit ang Grid, kailangan mong lagyan ng:

```css
.container {
    display: grid;
}
```

Example:

```html
<div class="container">
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
    <div class="box">Box 4</div>
</div>
```

```css
.container {
    display: grid;
}
```

Kapag `display: grid` lang ang ginamit, automatic na gumagawa ang browser ng grid layout. Pero mas makokontrol mo ang arrangement kapag gumamit ka ng `grid-template-columns` at iba pang Grid properties.

## 4. Important Grid Concepts

**A. Grid Container**

Ito ang parent element na may `display: grid`.

**B. Grid Items**

Ito ang direct child elements ng Grid container.

**C. Grid Lines**

Ito ang mga linya na naghihiwalay sa rows at columns.

**D. Grid Tracks**

Ito ang spaces sa pagitan ng dalawang grid lines. Puwede itong row track o column track.

**E. Grid Cell**

Ito ang isang unit o area na nabubuo sa intersection ng isang row at isang column.

**F. Grid Gap**

Ito ang spacing sa pagitan ng rows at columns.

## 5. What is the fr Unit?

Ang `fr` ay nangangahulugang fraction ng available space sa CSS Grid.

Ginagamit ito para hatiin ang available space sa columns o rows.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

Ibig sabihin, hahatiin sa tatlong equal fractions ang available space para sa columns.

Another example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

Meaning:

- First column = 1 fraction
- Second column = 2 fractions
- Third column = 1 fraction

Mas malaki ang second column dahil doble ang share nito sa available space kumpara sa first at third columns.

## 6. Saan Ginagamit ang CSS Grid?

- Website dashboards.
- Image galleries.
- Product listings.
- Admin panels.
- Magazine layouts.
- Website page structures.
- Responsive card layouts.

---

# Lesson 24 – Grid Columns, Rows and Gap

Sa lesson na ito, matututunan natin kung paano kontrolin ang number at size ng columns at rows sa CSS Grid.

## Part A: grid-template-columns

### 1. What is grid-template-columns?

Ginagamit ang `grid-template-columns` para tukuyin kung ilang columns ang gusto mo at kung gaano kalaki ang bawat isa.

Syntax:

```css
.container {
    display: grid;
    grid-template-columns: value;
}
```

### Example 1: Three Equal Columns

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

Meaning:

Gagawa ito ng tatlong columns na may equal available space.

### Example 2: Fixed Width Columns

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

Meaning:

Bawat column ay may 200px na track size.

### Example 3: Different Column Sizes

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 2fr;
}
```

Meaning:

- First column = 200px
- Second column = 1 fraction
- Third column = 2 fractions

## Part B: grid-template-rows

### 1. What is grid-template-rows?

Ginagamit ang `grid-template-rows` para tukuyin ang size ng rows sa Grid container.

Syntax:

```css
.container {
    display: grid;
    grid-template-rows: value;
}
```

Example:

```css
.container {
    display: grid;
    grid-template-rows: 100px 200px 100px;
}
```

Meaning:

- First row = 100px
- Second row = 200px
- Third row = 100px

Puwede ring gumamit ng `fr`:

```css
.container {
    display: grid;
    grid-template-rows: 1fr 2fr 1fr;
    height: 500px;
}
```

Ang available height ay hahatiin sa ratio na 1:2:1, subject sa iba pang sizing constraints.

## Part C: gap

### 1. What is gap?

Ang `gap` ay ginagamit para maglagay ng spacing sa pagitan ng Grid items.

Syntax:

```css
.container {
    display: grid;
    gap: value;
}
```

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 20px;
}
```

Meaning:

Magkakaroon ng 20px spacing sa pagitan ng rows at columns.

### 2. row-gap

Ang `row-gap` ay ginagamit para kontrolin ang spacing sa pagitan ng rows.

```css
.container {
    display: grid;
    row-gap: 20px;
}
```

### 3. column-gap

Ang `column-gap` ay ginagamit para kontrolin ang spacing sa pagitan ng columns.

```css
.container {
    display: grid;
    column-gap: 30px;
}
```

### 4. Difference Between gap, row-gap, and column-gap

| Property | Purpose |
|---|---|
| gap | Spacing ng rows at columns |
| row-gap | Spacing between rows |
| column-gap | Spacing between columns |

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;

    row-gap: 20px;
    column-gap: 30px;
}
```

Puwede rin itong gawing shorthand:

```css
.container {
    display: grid;
    gap: 20px 30px;
}
```

Meaning:

- First value = row-gap (20px)
- Second value = column-gap (30px)

## Part D: repeat() Function

Ang `repeat()` ay ginagamit para hindi mo na kailangang ulit-ulitin ang parehong column o row values.

Instead na:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr 1fr;
}
```

Puwede mong gamitin:

```css
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
}
```

Meaning:

Gumawa ng apat na columns na may equal fraction.

Another example:

```css
.container {
    display: grid;
    grid-template-rows: repeat(3, 100px);
}
```

Meaning:

Gumawa ng tatlong rows na tig-100px.

## Part E: minmax() Function

Ang `minmax()` ay ginagamit para magtakda ng minimum at maximum size ng isang Grid track.

Syntax:

```css
minmax(minimum, maximum)
```

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, minmax(200px, 1fr));
}
```

Meaning:

Bawat column ay may minimum size na 200px at puwedeng lumaki hanggang sa makuha nito ang available fraction.

Important: Kung hindi kasya ang tatlong minimum 200px columns sa container, hindi automatic na bababa sa 200px ang kanilang size. Puwedeng mag-overflow ang layout. Para sa responsive layouts, maaari mong gamitin ang `auto-fit` o `auto-fill` kasama ng `minmax()`.

Example:

```css
.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}
```

Meaning:

- `auto-fit` – Ina-adjust ng Grid ang bilang ng columns depende sa available space at available items.
- `minmax(200px, 1fr)` – Bawat column ay may minimum na 200px at puwedeng lumaki.
- `gap: 20px` – May 20px spacing sa pagitan ng items.

Useful ito para gumawa ng responsive card layouts.

## 7. Complete CSS Grid Example

HTML:

```html
<div class="container">
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>
    <div class="card">Card 3</div>
    <div class="card">Card 4</div>
    <div class="card">Card 5</div>
    <div class="card">Card 6</div>
</div>
```

CSS:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.card {
    background-color: lightblue;
    padding: 30px;
    text-align: center;
    border-radius: 10px;
}
```

Result:

Magkakaroon ka ng three-column layout na may six cards at 20px spacing.

---

# Phase 4 – Summary

## Flexbox Properties

| Property | Purpose |
|---|---|
| display: flex | Activates Flexbox |
| flex-direction | Controls the direction of items |
| flex-wrap | Controls whether items can move to another line |
| flex-flow | Shorthand for direction and wrap |
| justify-content | Aligns items along the Main Axis |
| align-items | Aligns items along the Cross Axis |
| flex-grow | Controls how items use extra space |
| flex-shrink | Controls how items shrink |
| flex-basis | Sets the initial main size |
| flex | Shorthand for grow, shrink, and basis |

## CSS Grid Properties

| Property | Purpose |
|---|---|
| display: grid | Activates CSS Grid |
| grid-template-columns | Defines column sizes |
| grid-template-rows | Defines row sizes |
| gap | Sets spacing between rows and columns |
| row-gap | Sets spacing between rows |
| column-gap | Sets spacing between columns |
| repeat() | Repeats column or row definitions |
| minmax() | Sets minimum and maximum track sizes |
| fr | Represents a fraction of available space |

## Flexbox vs Grid – Kailan Gagamitin?

| Situation | Recommended Layout |
|---|---|
| Navbar links | Flexbox |
| Centering a login form | Flexbox |
| Buttons beside each other | Flexbox |
| Horizontal card arrangement | Flexbox |
| Product gallery with rows and columns | Grid |
| Dashboard layout | Grid |
| Image gallery | Grid |
| Complex page layout | Grid |

**Important Takeaway:**

- Use **Flexbox** kapag kailangan mong ayusin ang elements sa isang direction, either row or column.
- Use **CSS Grid** kapag kailangan mong kontrolin ang rows at columns nang sabay.
- Hindi magkalaban ang Flexbox at Grid. Puwede mo silang gamitin together sa isang website.

Example: Puwede kang gumamit ng CSS Grid para sa overall dashboard layout, tapos Flexbox naman para sa navbar sa loob nito.