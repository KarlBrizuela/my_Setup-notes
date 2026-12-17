# Phase 6 – CSS Advanced Styling

**Level:** Intermediate

**Goal:** Gumawa ng mas interactive at polished na designs.

---

# Lesson 31 – Pseudo-Classes (:hover, :focus, :active)

## 1. What are Pseudo-Classes?

Ang **Pseudo-Classes** ay special keywords sa CSS na ginagamit para i-style ang isang HTML element kapag nasa isang particular state ito.

Sa madaling salita, nagbabago ang appearance ng element depende sa interaction ng user o sa current condition nito.

Halimbawa:

- Kapag tinapat ang mouse sa button.
- Kapag pinindot ang button.
- Kapag nag-click ang user sa input field.
- Kapag unang child element ang target.
- Kapag valid o invalid ang input.

Ang pseudo-class ay gumagamit ng single colon (`:`).

### Syntax

```css
selector:pseudo-class {
    property: value;
}
```

Example:

```css
button:hover {
    background-color: blue;
}
```

Meaning:

Kapag tinapat ng user ang mouse sa button, magiging blue ang background nito.

## 2. Common Pseudo-Classes

### A. :hover

Ang `:hover` ay ginagamit kapag ang mouse pointer ay nasa ibabaw ng isang element.

Example:

```html
<button class="btn">Click Me</button>
```

```css
.btn {
    background-color: blue;
    color: white;
    padding: 12px 20px;
    border: none;
    cursor: pointer;
}

.btn:hover {
    background-color: darkblue;
}
```

Explanation:

- Default state – Blue ang button.
- Hover state – Dark blue ang button.

**Saan ginagamit?**

- Buttons.
- Navigation links.
- Product cards.
- Images.
- Dropdown menus.

### B. :focus

Ang `:focus` ay ginagamit kapag ang isang element ay kasalukuyang may focus.

Karaniwang nangyayari ito kapag:
- Nag-click ang user sa input field.
- Gumamit ang user ng Tab key para piliin ang isang element.
- Nag-focus ang browser sa isang interactive element.

Example:

```html
<input type="text" placeholder="Enter your name">
```

```css
input {
    border: 1px solid gray;
    padding: 10px;
    outline: none;
}

input:focus {
    border-color: blue;
    box-shadow: 0 0 5px lightblue;
}
```

Explanation:

Kapag nag-focus ang user sa input field, magiging blue ang border at magkakaroon ito ng shadow.

**Saan ginagamit?**

- Login forms.
- Registration forms.
- Search bars.
- Text inputs.
- Buttons at links na keyboard-accessible.

Important: Huwag basta alisin ang focus indicator nang walang kapalit. Mahalaga ito para sa users na keyboard ang ginagamit sa navigation.

### C. :active

Ang `:active` ay ginagamit habang ina-activate o pinipindot ang isang element.

Example:

```css
.btn {
    background-color: blue;
}

.btn:active {
    background-color: red;
}
```

Explanation:

- Normal – Blue.
- Habang pinipindot – Red.

**Saan ginagamit?**

- Buttons.
- Navigation links.
- Clickable cards.
- Interactive controls.

## 3. Difference Between :hover, :focus, and :active

| Pseudo-Class | Kailan Nag-a-apply? |
|---|---|
| `:hover` | Kapag nasa ibabaw ng element ang pointer |
| `:focus` | Kapag naka-focus ang element |
| `:active` | Habang ina-activate o pinipindot ang element |

## 4. Other Useful Pseudo-Classes

### A. :first-child

Tinatarget ang element na unang child ng parent nito.

```css
li:first-child {
    color: red;
}
```

Meaning:

Ang unang `li` na child ng parent nito ang magiging red.

### B. :last-child

Tinatarget ang element na huling child ng parent nito.

```css
li:last-child {
    color: blue;
}
```

### C. :nth-child()

Tinatarget ang child element batay sa position nito.

```css
li:nth-child(2) {
    color: green;
}
```

Meaning:

Ang pangalawang `li` child ang magiging green.

Puwede ring gumamit ng pattern:

```css
li:nth-child(even) {
    background-color: lightgray;
}
```

Meaning:

Lahat ng even-numbered child positions ang tatargetin.

```css
li:nth-child(odd) {
    background-color: white;
}
```

Meaning:

Lahat ng odd-numbered child positions ang tatargetin.

### D. :checked

Tinatarget ang checked radio button o checkbox.

```css
input:checked {
    accent-color: green;
}
```

### E. :disabled

Tinatarget ang disabled form elements.

```css
button:disabled {
    background-color: gray;
    cursor: not-allowed;
}
```

### F. :required

Tinatarget ang form elements na may `required` attribute.

```css
input:required {
    border-left: 3px solid red;
}
```

### G. :valid and :invalid

Ginagamit para i-style ang form inputs depende sa validity state nila.

```css
input:valid {
    border-color: green;
}

input:invalid {
    border-color: red;
}
```

Note: Ang behavior ng `:valid` at `:invalid` ay nakadepende sa validation rules ng input.

## 5. Saan Ginagamit ang Pseudo-Classes?

- Interactive buttons.
- Form validation indicators.
- Navigation hover effects.
- Table row highlighting.
- Checkbox at radio styling.
- Dropdown menus.
- Keyboard focus indicators.

---

# Lesson 32 – Pseudo-Elements (::before, ::after)

## 1. What are Pseudo-Elements?

Ang **Pseudo-Elements** ay special CSS keywords na ginagamit para i-style ang isang specific part ng element o magdagdag ng generated content sa isang element.

Halimbawa:

- Magdagdag ng decorative line bago ang heading.
- Maglagay ng icon pagkatapos ng text.
- Gumawa ng overlay sa image.
- Magdagdag ng visual decoration nang hindi gumagawa ng extra HTML element.

Ang pseudo-elements ay karaniwang gumagamit ng double colon (`::`).

### Syntax

```css
selector::pseudo-element {
    property: value;
}
```

## 2. ::before

Ang `::before` ay ginagamit para mag-insert ng generated content bago ang actual content ng selected element.

Example:

```html
<h2 class="title">Welcome</h2>
```

```css
.title::before {
    content: "★ ";
    color: gold;
}
```

Result:

```text
★ Welcome
```

Explanation:

- `::before` – Naglalagay ng generated content bago ang text.
- `content` – Nagtatakda kung anong content ang ilalagay.
- `"★ "` – Ang symbol na idaragdag.

Important: Kailangan ang `content` property para gumana ang `::before`, kahit empty string lang ang value.

## 3. ::after

Ang `::after` naman ay naglalagay ng generated content pagkatapos ng actual content ng selected element.

Example:

```html
<p class="price">500</p>
```

```css
.price::after {
    content: " PHP";
    color: green;
}
```

Result:

```text
500 PHP
```

## 4. Difference Between ::before and ::after

| Pseudo-Element | Purpose |
|---|---|
| `::before` | Naglalagay ng generated content bago ang element's content |
| `::after` | Naglalagay ng generated content pagkatapos ng element's content |

## 5. Creating Decorative Lines

Puwede mong gamitin ang pseudo-elements para gumawa ng design decorations.

Example:

```html
<h2 class="heading">Our Services</h2>
```

```css
.heading::after {
    content: "";
    display: block;
    width: 80px;
    height: 4px;
    background-color: blue;
    margin-top: 10px;
}
```

Explanation:

- `content: ""` – Gumagawa ng empty generated content.
- `display: block` – Ginagawang block-level box ang pseudo-element.
- `width: 80px` – Itinatakda ang lapad.
- `height: 4px` – Itinatakda ang taas.
- `background-color: blue` – Ginagawang blue ang decorative line.

## 6. Creating an Overlay Using ::before

Example:

```html
<div class="card">
    <h2>My Card</h2>
</div>
```

```css
.card {
    position: relative;
    background-image: url("image.jpg");
    background-size: cover;
    height: 250px;
}

.card::before {
    content: "";
    position: absolute;
    inset: 0;
    background-color: rgba(0, 0, 0, 0.4);
}
```

Explanation:

- `position: relative` – Ginagawang positioning reference ang card.
- `position: absolute` – Ipo-position ang pseudo-element relative sa card.
- `inset: 0` – Ise-set ang top, right, bottom, at left sa zero.
- `rgba()` – Nagbibigay ng semi-transparent black overlay.

Important: Kung may text sa loob ng card, maaaring kailanganin mong lagyan ito ng `position: relative` at mas mataas na `z-index` para lumitaw sa ibabaw ng overlay.

## 7. Other Common Pseudo-Elements

### A. ::first-letter

Tinatarget ang unang letter ng text.

```css
p::first-letter {
    font-size: 30px;
    color: red;
    font-weight: bold;
}
```

### B. ::first-line

Tinatarget ang unang formatted line ng text.

```css
p::first-line {
    color: blue;
    font-weight: bold;
}
```

### C. ::selection

Tinatarget ang text na pinili o na-highlight ng user.

```css
::selection {
    background-color: yellow;
    color: black;
}
```

### D. ::placeholder

Tinatarget ang placeholder text sa input fields.

```css
input::placeholder {
    color: gray;
    font-style: italic;
}
```

### E. ::marker

Tinatarget ang marker ng list items gaya ng bullets at numbers.

```css
li::marker {
    color: blue;
}
```

## 8. Difference Between Pseudo-Class and Pseudo-Element

| Pseudo-Class | Pseudo-Element |
|---|---|
| Targets an element's state or condition | Targets a specific part or generated content |
| Usually uses `:` | Usually uses `::` |
| Example: `:hover` | Example: `::before` |
| Example: `:focus` | Example: `::after` |

**Tandaan:** Pseudo-classes ay tungkol sa state o condition. Pseudo-elements naman ay tungkol sa specific part ng element o generated content.

## 9. Saan Ginagamit ang Pseudo-Elements?

- Decorative lines.
- Icons and symbols.
- Image overlays.
- Custom list markers.
- Drop caps.
- Custom quotation marks.
- Additional visual decorations.

---

# Lesson 33 – CSS Transitions

## 1. What are CSS Transitions?

Ang **CSS Transition** ay ginagamit para magkaroon ng smooth at gradual na pagbabago sa CSS property kapag nagbago ang value nito.

Without transition, biglaan ang pagbabago ng style.

With transition, unti-unting nagbabago ang appearance ng element sa loob ng specified duration.

### Simple Analogy

Imagine mo ang isang light switch.

Kapag pinatay mo ang ilaw, biglang mawawala ang liwanag.

Pero kung may dimmer switch, unti-unting hihina ang liwanag.

Ganoon ang CSS Transition. Hindi biglaan ang visual change, kundi smooth.

## 2. Without Transition vs With Transition

Without transition:

```css
.button {
    background-color: blue;
}

.button:hover {
    background-color: red;
}
```

Kapag nag-hover ka, biglang magiging red ang button.

With transition:

```css
.button {
    background-color: blue;
    transition: background-color 0.3s;
}

.button:hover {
    background-color: red;
}
```

Kapag nag-hover ka, smooth na magbabago ang background color mula blue papuntang red sa loob ng 0.3 seconds.

## 3. Transition Syntax

```css
selector {
    transition: property duration timing-function delay;
}
```

May apat na common parts ang transition shorthand.

### A. transition-property

Tinutukoy kung anong CSS property ang magta-transition.

Example:

```css
.button {
    transition-property: background-color;
}
```

Puwede ring:

```css
.button {
    transition-property: width;
}
```

Puwede ring multiple properties:

```css
.button {
    transition-property: background-color, transform, opacity;
}
```

### B. transition-duration

Tinutukoy kung gaano katagal ang transition.

Example:

```css
.button {
    transition-duration: 0.5s;
}
```

Meaning:

0.5 seconds ang duration ng transition.

Puwede ring milliseconds:

```css
.button {
    transition-duration: 500ms;
}
```

Conversion:

- 1s = 1000ms
- 0.5s = 500ms
- 0.2s = 200ms

### C. transition-timing-function

Kinokontrol nito kung paano nagbabago ang speed ng transition habang tumatakbo.

Common values:

| Value | Behavior |
|---|---|
| `ease` | Slow start, fast middle, slow end |
| `linear` | Constant speed |
| `ease-in` | Slow start |
| `ease-out` | Slow end |
| `ease-in-out` | Slow start and slow end |
| `steps()` | Changes in defined steps |

Example:

```css
.button {
    transition: transform 0.5s ease-in-out;
}
```

### D. transition-delay

Tinutukoy kung gaano katagal maghihintay bago magsimula ang transition.

Example:

```css
.button {
    transition-delay: 0.2s;
}
```

Meaning:

Maghihintay muna ng 0.2 seconds bago magsimula ang transition.

## 4. Transition Shorthand

Puwede mong pagsamahin ang transition properties.

Instead na:

```css
.button {
    transition-property: background-color;
    transition-duration: 0.3s;
    transition-timing-function: ease;
    transition-delay: 0s;
}
```

Puwede mong gamitin:

```css
.button {
    transition: background-color 0.3s ease 0s;
}
```

## 5. Transition Multiple Properties

Example:

```css
.card {
    background-color: white;
    transform: translateY(0);
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);

    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease,
        background-color 0.3s ease;
}

.card:hover {
    background-color: lightblue;
    transform: translateY(-5px);
    box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
}
```

Meaning:

Kapag nag-hover ang user sa card:

- Magbabago ang background.
- Aangat nang 5px ang card.
- Lalakas ang shadow.
- Smooth ang lahat ng changes.

## 6. Using transition: all

Puwede ring gamitin:

```css
.button {
    transition: all 0.3s ease;
}
```

Meaning:

Lahat ng eligible na nagbabagong CSS properties ay magkakaroon ng transition.

Pero mas recommended na tukuyin ang specific properties na gusto mong i-animate dahil maaaring magkaroon ng unexpected transitions kapag maraming properties ang nagbabago.

## 7. Saan Ginagamit ang CSS Transitions?

- Button hover effects.
- Card hover effects.
- Navigation hover effects.
- Smooth color changes.
- Expand/collapse effects.
- Opacity changes.
- Interactive UI components.

---

# Lesson 34 – CSS Transforms

## 1. What are CSS Transforms?

Ang **CSS Transform** ay ginagamit para baguhin ang visual position, size, rotation, o shape ng isang element.

Sa madaling salita, puwede mong:

- Ilipat ang element.
- Palakihin o paliitin.
- I-rotate.
- I-skew o i-slant.

Ang transform ay nagbabago sa visual rendering ng element nang hindi normal na binabago ang layout space na inookupahan nito.

## 2. Transform Syntax

```css
selector {
    transform: function(value);
}
```

Example:

```css
.box {
    transform: translateX(50px);
}
```

Meaning:

Ililipat ang element nang 50px pakanan mula sa original visual position nito.

## 3. Common Transform Functions

### A. translate()

Ang `translate()` ay ginagamit para ilipat ang element horizontally at vertically.

Syntax:

```css
transform: translate(x, y);
```

Example:

```css
.box {
    transform: translate(50px, 20px);
}
```

Meaning:

- 50px pakanan.
- 20px pababa.

### B. translateX()

Ginagamit para ilipat ang element horizontally.

```css
.box {
    transform: translateX(50px);
}
```

Positive value = kanan.

Negative value = kaliwa.

### C. translateY()

Ginagamit para ilipat ang element vertically.

```css
.box {
    transform: translateY(30px);
}
```

Positive value = pababa.

Negative value = pataas.

### D. scale()

Ginagamit para palakihin o paliitin ang element.

```css
.box {
    transform: scale(1.5);
}
```

Meaning:

Palalakihin ang element sa 1.5 times ng original size nito.

Examples:

```css
.box {
    transform: scale(0.5);
}
```

Paliitin sa kalahati.

```css
.box {
    transform: scale(2);
}
```

Palakihin nang dalawang beses.

### E. scaleX()

Binabago ang horizontal scale ng element.

```css
.box {
    transform: scaleX(1.5);
}
```

Meaning:

Palalawakin ang element horizontally.

### F. scaleY()

Binabago ang vertical scale ng element.

```css
.box {
    transform: scaleY(1.5);
}
```

Meaning:

Palalakihin ang element vertically.

### G. rotate()

Ginagamit para i-rotate ang element.

```css
.box {
    transform: rotate(45deg);
}
```

Meaning:

Iro-rotate ang element nang 45 degrees clockwise.

Negative value:

```css
.box {
    transform: rotate(-45deg);
}
```

Iro-rotate nang counterclockwise.

### H. skew()

Ginagamit para i-slant ang element.

```css
.box {
    transform: skew(20deg, 10deg);
}
```

Meaning:

- 20 degrees horizontal skew.
- 10 degrees vertical skew.

### I. skewX()

```css
.box {
    transform: skewX(20deg);
}
```

Slant horizontally.

### J. skewY()

```css
.box {
    transform: skewY(20deg);
}
```

Slant vertically.

## 4. Combining Transform Functions

Puwede mong pagsamahin ang iba't ibang transform functions.

Example:

```css
.box {
    transform: translateX(20px) rotate(10deg) scale(1.2);
}
```

Meaning:

- Ilipat nang 20px pakanan.
- I-rotate nang 10 degrees.
- Palakihin nang 1.2 times.

Important: Ang order ng transform functions ay mahalaga dahil nakakaapekto ito sa final transformation.

## 5. transform-origin

Ang `transform-origin` ay ginagamit para kontrolin kung saan magsisimula ang rotation, scaling, o iba pang transformations.

Default value:

```css
transform-origin: 50% 50%;
```

Ito ay center ng element.

Example:

```css
.box {
    transform-origin: top left;
    transform: rotate(45deg);
}
```

Meaning:

Sa halip na center, sa top-left corner magsisimula ang rotation.

Common values:

- `center`
- `top`
- `bottom`
- `left`
- `right`
- `top left`
- `bottom right`

## 6. Transform vs Transition

Magkaiba ang purpose nila.

| Transform | Transition |
|---|---|
| Binabago ang visual appearance o position | Ginagawang gradual ang pagbabago |
| May translate, scale, rotate, skew | May duration, timing, delay |
| Can work instantly | Controls how a change happens over time |

Puwede silang gamitin together.

Example:

```css
.box {
    transition: transform 0.3s ease;
}

.box:hover {
    transform: scale(1.1);
}
```

Meaning:

Kapag nag-hover, lalaki ang box nang smooth.

## 7. Saan Ginagamit ang CSS Transforms?

- Hover effects.
- Card animations.
- Image zoom effects.
- Rotating icons.
- Dropdown indicators.
- Button interactions.
- Modal animations.
- Loading visuals.

---

# Lesson 35 – CSS Animations and Keyframes

## 1. What are CSS Animations?

Ang **CSS Animations** ay ginagamit para gumawa ng movement o visual changes sa isang element over time.

Hindi tulad ng basic transition na karaniwang nangangailangan ng pagbabago ng state, ang CSS animation ay puwedeng tumakbo automatically gamit ang animation properties at keyframes.

Examples:

- Moving objects.
- Loading spinners.
- Bouncing icons.
- Fading elements.
- Sliding text.
- Pulsing buttons.

## 2. What are Keyframes?

Ang `@keyframes` ay ginagamit para tukuyin ang iba't ibang stages ng isang animation.

Sa madaling salita, ito ang nagdidikta kung ano ang magiging appearance ng element sa iba't ibang points ng animation.

Syntax:

```css
@keyframes animation-name {
    from {
        /* Starting styles */
    }

    to {
        /* Ending styles */
    }
}
```

Example:

```css
@keyframes moveBox {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}
```

Explanation:

- `@keyframes moveBox` – Gumagawa ng animation na pinangalanang `moveBox`.
- `from` – Starting state.
- `to` – Ending state.
- `translateX(200px)` – Ililipat ang element nang 200px pakanan.

## 3. Applying Animation

Hindi sapat na gumawa ka lang ng `@keyframes`. Kailangan mo ring i-apply ito sa element gamit ang `animation` property.

Example:

```css
.box {
    width: 100px;
    height: 100px;
    background-color: blue;

    animation: moveBox 2s;
}
```

Meaning:

Ang `.box` ay tatakbo sa `moveBox` animation sa loob ng 2 seconds.

## 4. Using Percentage in Keyframes

Puwede kang gumamit ng percentages para magkaroon ng maraming stages ang animation.

Example:

```css
@keyframes colorChange {
    0% {
        background-color: red;
    }

    50% {
        background-color: yellow;
    }

    100% {
        background-color: blue;
    }
}
```

Explanation:

- `0%` – Starting state.
- `50%` – Middle state.
- `100%` – Ending state.

Application:

```css
.box {
    animation: colorChange 3s;
}
```

## 5. CSS Animation Properties

May iba't ibang properties na ginagamit para kontrolin ang animation.

### A. animation-name

Tinutukoy ang pangalan ng keyframes na gagamitin.

```css
.box {
    animation-name: moveBox;
}
```

### B. animation-duration

Tinutukoy kung gaano katagal ang isang animation cycle.

```css
.box {
    animation-duration: 2s;
}
```

Meaning:

2 seconds ang isang animation cycle.

### C. animation-timing-function

Kinokontrol ang speed pattern ng animation.

Common values:

| Value | Behavior |
|---|---|
| `ease` | Slow start, fast middle, slow end |
| `linear` | Constant speed |
| `ease-in` | Slow start |
| `ease-out` | Slow end |
| `ease-in-out` | Slow start and end |
| `steps()` | Moves in defined steps |

Example:

```css
.box {
    animation-timing-function: ease-in-out;
}
```

### D. animation-delay

Tinutukoy kung gaano katagal maghihintay bago magsimula ang animation.

```css
.box {
    animation-delay: 1s;
}
```

Meaning:

Maghihintay muna ng one second bago magsimula.

### E. animation-iteration-count

Tinutukoy kung ilang beses uulit ang animation.

```css
.box {
    animation-iteration-count: 3;
}
```

Meaning:

Tatlong beses tatakbo ang animation.

Puwede ring:

```css
.box {
    animation-iteration-count: infinite;
}
```

Meaning:

Paulit-ulit itong tatakbo hanggang sa ma-stop o ma-override.

### F. animation-direction

Tinutukoy kung anong direction tatakbo ang animation.

| Value | Behavior |
|---|---|
| `normal` | Forward direction bawat cycle |
| `reverse` | Reverse direction bawat cycle |
| `alternate` | Forward, then reverse |
| `alternate-reverse` | Reverse, then forward |

Example:

```css
.box {
    animation-direction: alternate;
}
```

### G. animation-fill-mode

Kinokontrol nito kung anong styles ang ilalapat bago magsimula at pagkatapos matapos ang animation.

| Value | Behavior |
|---|---|
| `none` | Walang retained animation styles |
| `forwards` | Retains the final keyframe styles |
| `backwards` | Applies starting keyframe styles during delay |
| `both` | Combines backwards and forwards behavior |

Example:

```css
.box {
    animation: moveBox 2s forwards;
}
```

Meaning:

Pagkatapos ng animation, mananatili ang element sa final keyframe style nito.

### H. animation-play-state

Ginagamit para i-pause o i-resume ang animation.

```css
.box {
    animation-play-state: paused;
}
```

Puwede ring:

```css
.box {
    animation-play-state: running;
}
```

## 6. Animation Shorthand

Puwedeng pagsamahin ang animation properties gamit ang `animation` shorthand.

Syntax:

```css
animation: name duration timing-function delay iteration-count direction fill-mode;
```

Example:

```css
.box {
    animation: moveBox 2s ease-in-out 0s infinite alternate;
}
```

Meaning:

- `moveBox` – Animation name.
- `2s` – Duration.
- `ease-in-out` – Timing function.
- `0s` – Delay.
- `infinite` – Repeats forever.
- `alternate` – Salit-salitang forward at reverse.

## 7. Complete Animation Example

HTML:

```html
<div class="box"></div>
```

CSS:

```css
.box {
    width: 100px;
    height: 100px;
    background-color: blue;

    animation: bounce 1s ease-in-out infinite alternate;
}

@keyframes bounce {
    from {
        transform: translateY(0);
    }

    to {
        transform: translateY(-50px);
    }
}
```

Result:

Paulit-ulit na gagalaw pataas at pababa ang box.

## 8. Difference Between Transition and Animation

| CSS Transition | CSS Animation |
|---|---|
| Usually triggered by a state change | Can start automatically |
| Commonly transitions between two states | Can have multiple keyframe stages |
| Uses `transition` properties | Uses `animation` and `@keyframes` |
| Great for hover effects | Great for repeated or multi-stage motion |

## 9. Saan Ginagamit ang CSS Animations?

- Loading spinners.
- Notification effects.
- Bouncing icons.
- Animated banners.
- Progress indicators.
- Page entrance effects.
- Moving decorative elements.
- Attention indicators.

## 10. Animation Best Practices

### A. Avoid Excessive Animations

Huwag lagyan ng animation ang lahat ng elements. Puwede itong maka-distract sa users.

### B. Prefer transform and opacity

Para sa maraming common animations, mas magandang starting point ang `transform` at `opacity` dahil madalas mas efficient ang mga ito kaysa sa pag-animate ng layout properties gaya ng `width`, `height`, `top`, at `left`.

### C. Consider Reduced Motion

May users na mas gusto ang kaunti o walang animation dahil sa motion sensitivity.

Puwede mong gamitin ang:

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}
```

Meaning:

Kapag naka-enable ang reduced motion preference ng user, babawasan o halos aalisin ang animations at transitions.

---

# Lesson 36 – CSS Variables (Custom Properties)

## 1. What are CSS Variables?

Ang **CSS Variables**, na tinatawag ding **CSS Custom Properties**, ay ginagamit para mag-store ng reusable values sa CSS.

Sa halip na ulit-ulitin ang parehong color, font size, spacing, o ibang values sa maraming selectors, puwede kang gumawa ng variable at gamitin ito sa iba't ibang parts ng stylesheet.

### Simple Analogy

Imagine mo na mayroon kang isang notebook kung saan nakasulat ang mga importanteng values:

- Primary color = Blue
- Secondary color = Gray
- Main font size = 16px
- Main spacing = 20px

Kapag kailangan mo ang blue color, hindi mo na kailangang tandaan o isulat ulit ang exact color code. Gagamitin mo na lang ang variable na naglalaman nito.

Ganoon ang CSS Variables.

## 2. CSS Variable Syntax

Ang custom properties ay nagsisimula sa dalawang hyphens (`--`).

Syntax:

```css
selector {
    --variable-name: value;
}
```

Para gamitin ang variable, gagamit ka ng `var()` function.

Syntax:

```css
property: var(--variable-name);
```

## 3. Creating CSS Variables

Example:

```css
:root {
    --primary-color: blue;
    --secondary-color: gray;
    --main-spacing: 20px;
}
```

Explanation:

- `:root` – Selects the document root element, karaniwang `<html>`.
- `--primary-color` – Pangalan ng variable.
- `blue` – Value ng variable.
- `--secondary-color` – Another reusable variable.
- `--main-spacing` – Variable para sa spacing.

Bakit ginagamit ang `:root`?

Dahil ang variables na dineclare sa `:root` ay available sa descendants ng document, maliban kung may ibang variable na nag-override nito sa mas malapit na scope.

## 4. Using CSS Variables

Example:

```css
:root {
    --primary-color: blue;
    --main-spacing: 20px;
}

.button {
    background-color: var(--primary-color);
    padding: var(--main-spacing);
}
```

Meaning:

- Ang button background ay blue.
- Ang padding ay 20px.

Kung gagamitin mo rin ang `--primary-color` sa ibang element, pareho ang source value na gagamitin nila.

```css
.heading {
    color: var(--primary-color);
}

.link {
    color: var(--primary-color);
}
```

## 5. Changing CSS Variables

Isa sa advantages ng CSS Variables ay madaling baguhin ang values.

Example:

```css
:root {
    --primary-color: blue;
}

.button {
    background-color: var(--primary-color);
}

.heading {
    color: var(--primary-color);
}
```

Kung babaguhin mo ang variable:

```css
:root {
    --primary-color: red;
}
```

Magiging red na ang background ng button at color ng heading.

Hindi mo na kailangang hanapin at baguhin ang bawat selector na gumagamit nito.

## 6. CSS Variable Scope

Ang scope ay tumutukoy kung saan available ang variable.

### A. Global Scope

Kapag dineclare sa `:root`, available ito sa buong document.

```css
:root {
    --main-color: purple;
}

h1 {
    color: var(--main-color);
}

button {
    background-color: var(--main-color);
}
```

### B. Local Scope

Kapag dineclare sa isang specific element, available ito sa element at sa descendants nito.

```css
.card {
    --card-color: lightblue;

    background-color: var(--card-color);
}

.card h2 {
    color: var(--card-color);
}
```

Ang `--card-color` ay available sa `.card` at sa descendants nito.

Pero hindi ito automatically available sa ibang elements na wala sa loob ng `.card`.

## 7. CSS Variables with Fallback Values

Puwede kang magbigay ng fallback value sa `var()` function.

Ang fallback ay gagamitin kapag walang valid value na available para sa variable.

Syntax:

```css
property: var(--variable-name, fallback-value);
```

Example:

```css
.button {
    background-color: var(--primary-color, blue);
}
```

Meaning:

Kung walang valid na `--primary-color` sa current scope, gagamitin ang blue.

Important: Ang fallback ay hindi general CSS error fixer. Kapag may variable na defined pero invalid ang resulting value para sa property, hindi palaging fallback ang gagamitin.

## 8. CSS Variables for Dark Mode

Isa sa common uses ng CSS Variables ay paggawa ng light at dark themes.

Example:

```css
:root {
    --background-color: white;
    --text-color: black;
    --card-color: #f2f2f2;
}

.dark-theme {
    --background-color: #121212;
    --text-color: white;
    --card-color: #222222;
}

body {
    background-color: var(--background-color);
    color: var(--text-color);
}

.card {
    background-color: var(--card-color);
}
```

Explanation:

**Default Theme**

Kapag walang `.dark-theme` class, light theme ang gagamitin.

**Dark Theme**

Kapag nilagyan ang parent element ng `.dark-theme` class, mao-override ang variables at magiging dark ang theme.

Puwede mong ilagay ang `.dark-theme` sa `body` para maapektuhan ang buong page.

## 9. CSS Variables vs Sass Variables

Magkaiba ang CSS Custom Properties at Sass Variables.

| CSS Variables | Sass Variables |
|---|---|
| Native CSS feature | Feature ng Sass preprocessor |
| Gumagamit ng `--name` | Gumagamit ng `$name` |
| Runtime values | Usually compiled during build |
| Can be changed through the CSS cascade | Not directly changed through the browser's CSS cascade |
| Supports scope and inheritance | Sass variable scope follows Sass rules |

Example CSS Variable:

```css
:root {
    --primary-color: blue;
}

.button {
    background-color: var(--primary-color);
}
```

Example Sass Variable:

```scss
$primary-color: blue;

.button {
    background-color: $primary-color;
}
```

## 10. Saan Ginagamit ang CSS Variables?

- Website color themes.
- Dark mode and light mode.
- Reusable spacing.
- Typography systems.
- Button styles.
- Card designs.
- Consistent UI components.
- Design systems.

---

# Phase 6 – Summary

## Pseudo-Classes and Pseudo-Elements

| Topic | Purpose |
|---|---|
| `:hover` | Style kapag nasa ibabaw ng element ang pointer |
| `:focus` | Style kapag naka-focus ang element |
| `:active` | Style habang ina-activate ang element |
| `:first-child` | Targets the first child |
| `:last-child` | Targets the last child |
| `:nth-child()` | Targets children based on position |
| `::before` | Adds generated content before an element's content |
| `::after` | Adds generated content after an element's content |
| `::first-letter` | Styles the first letter |
| `::first-line` | Styles the first formatted line |
| `::placeholder` | Styles placeholder text |

## Transitions and Transforms

| Property | Purpose |
|---|---|
| `transition` | Smoothly changes CSS property values |
| `transition-property` | Selects properties to transition |
| `transition-duration` | Sets transition duration |
| `transition-timing-function` | Controls transition speed pattern |
| `transition-delay` | Delays transition start |
| `translate()` | Moves an element |
| `scale()` | Changes element size |
| `rotate()` | Rotates an element |
| `skew()` | Slants an element |
| `transform-origin` | Changes the transformation origin |

## Animations

| Property | Purpose |
|---|---|
| `@keyframes` | Defines animation stages |
| `animation-name` | Selects the keyframes animation |
| `animation-duration` | Sets animation duration |
| `animation-timing-function` | Controls animation speed pattern |
| `animation-delay` | Delays animation start |
| `animation-iteration-count` | Sets how many times it repeats |
| `animation-direction` | Controls animation direction |
| `animation-fill-mode` | Controls styles before and after animation |
| `animation-play-state` | Pauses or resumes animation |

## CSS Variables

| Feature | Purpose |
|---|---|
| `--variable-name` | Declares a custom property |
| `var()` | Uses a custom property |
| `:root` | Common location for global variables |
| Local scope | Limits variable availability to an element and its descendants |
| Fallback value | Provides a value when a custom property is unavailable |

## Important Takeaways

1. **Pseudo-Classes** – Ginagamit para mag-style ng elements depende sa state o condition nila.
2. **Pseudo-Elements** – Ginagamit para mag-style ng specific parts o magdagdag ng generated content.
3. **CSS Transitions** – Ginagamit para gawing smooth ang pagbabago ng CSS properties.
4. **CSS Transforms** – Ginagamit para ilipat, palakihin, paliitin, i-rotate, o i-skew ang elements.
5. **CSS Animations** – Ginagamit para gumawa ng automatic at multi-stage visual effects gamit ang keyframes.
6. **CSS Variables** – Ginagamit para magkaroon ng reusable at maintainable CSS values.

**Remember:** Ang goal ng advanced styling ay hindi lang gawing maganda ang website. Dapat interactive, consistent, smooth, accessible, at madaling i-maintain ang design.