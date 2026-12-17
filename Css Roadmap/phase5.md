# Phase 5 – Responsive Web Design

## Goal: Gumawa ng websites na maayos tingnan sa desktop, tablet, at mobile.

---

# Lesson 25 – What is Responsive Web Design?

## 1. What is Responsive Web Design?

Ang **Responsive Web Design (RWD)** ay isang approach sa web development kung saan ang website ay kusang nag-a-adjust depende sa screen size at device na ginagamit ng user.

Ibig sabihin, kahit buksan mo ang website sa:

- Desktop
- Laptop
- Tablet
- Mobile phone

Dapat maayos pa rin ang layout, images, text, navigation, at iba pang elements.

### Simple Analogy

Imagine mo na mayroon kang isang damit.

Gusto mong kasya at comfortable ito sa iba't ibang body sizes. Hindi puwedeng pang-isang size lang ang design.

Ganoon din ang Responsive Web Design. Dapat flexible ang website para mag-adjust sa iba't ibang screen sizes.

## 2. Responsive vs Non-Responsive Website

**Non-Responsive Website**

Ang website ay designed lang para sa isang specific screen size.

Possible problems:

- May horizontal scrolling.
- Masyadong maliit ang text sa mobile.
- Lumalabas sa screen ang ibang elements.
- Hindi maayos ang navigation.
- Nagsasapawan ang images at content.

**Responsive Website**

Ang website ay nag-a-adjust depende sa screen size.

Advantages:

- Mas madaling gamitin sa mobile.
- Organized ang layout.
- Readable ang text.
- Properly sized ang images.
- Mas magandang user experience.

## 3. Example of Responsive Layout

Halimbawa, mayroon kang tatlong cards.

Sa desktop, puwede silang magkakatabi:

```text
Desktop:

[ Card 1 ] [ Card 2 ] [ Card 3 ]
```

Sa tablet, puwede silang maging dalawang columns:

```text
Tablet:

[ Card 1 ] [ Card 2 ]
[ Card 3  ]
```

Sa mobile, puwede silang maging isang column:

```text
Mobile:

[ Card 1 ]

[ Card 2 ]

[ Card 3 ]
```

Hindi ibig sabihin na kailangang pareho ang layout sa lahat ng devices. Ang goal ay panatilihing readable at usable ang content.

## 4. Important Parts of Responsive Web Design

### A. Flexible Layouts

Gumagamit ng flexible sizing para hindi nakadepende sa fixed pixel sizes ang buong layout.

Example:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

Explanation:

- `width: 90%` – Gumagamit ang container ng 90% ng available width.
- `max-width: 1200px` – Hindi ito lalampas sa 1200px.
- `margin: 0 auto` – Ika-center ang container horizontally kapag may extra space.

### B. Media Queries

Ginagamit para mag-apply ng CSS styles depende sa screen characteristics, gaya ng viewport width.

### C. Responsive Images

Ginagamit para hindi lumampas o masira ang image layout kapag nagbago ang screen size.

### D. Responsive Typography

Ina-adjust ang font sizes para readable pa rin ang text sa iba't ibang devices.

## 5. Viewport Meta Tag

Isa sa pinaka-importanteng requirements sa responsive web design ang viewport meta tag.

Ilagay ito sa loob ng `head` section ng HTML:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Explanation:

- `width=device-width` – Itinatakda ang viewport width na sumunod sa width ng device.
- `initial-scale=1.0` – Itinatakda ang initial zoom level sa 100%.

Bakit importante ito?

Kung wala ito, maaaring i-render ng mobile browser ang page gamit ang mas malawak na virtual viewport, kaya magiging maliit ang content at hindi gagana gaya ng inaasahan ang responsive layouts.

## 6. Saan Ginagamit ang Responsive Web Design?

- E-commerce websites.
- School websites.
- Admin dashboards.
- Portfolio websites.
- Business websites.
- Web applications.
- Social media platforms.

---

# Lesson 26 – Media Queries

## 1. What are Media Queries?

Ang **Media Queries** ay isang CSS feature na ginagamit para mag-apply ng styles depende sa characteristics ng device o viewport.

Pinaka-common itong ginagamit para baguhin ang layout kapag nagbabago ang screen width.

Halimbawa:

- Sa desktop, three-column layout.
- Sa tablet, two-column layout.
- Sa mobile, one-column layout.

Sa madaling salita, puwede mong sabihin sa CSS:

"Kapag ganito kalaki ang screen, gamitin mo itong styles."

## 2. Media Query Syntax

```css
@media media-type and (condition) {
    /* CSS rules */
}
```

Example:

```css
@media screen and (max-width: 768px) {
    .container {
        background-color: lightblue;
    }
}
```

Explanation:

- `@media` – Nagsisimula ng media query.
- `screen` – Target ang screen-based devices.
- `max-width: 768px` – I-aapply ang styles kapag ang viewport width ay 768px o mas maliit.
- `.container` – Element na babaguhin ang style.

## 3. max-width vs min-width

Dalawang common conditions ang ginagamit sa responsive design.

### A. max-width

Ang `max-width` ay ginagamit kapag gusto mong i-apply ang CSS kapag ang viewport width ay equal to or smaller than a specific value.

Example:

```css
@media (max-width: 768px) {
    body {
        background-color: lightblue;
    }
}
```

Meaning:

Kapag 768px pababa ang viewport width, magiging light blue ang background.

Common usage:

- Mobile adjustments.
- Pagpapaliit ng font size.
- Pag-stack ng columns.
- Pagtago ng desktop navigation.

### B. min-width

Ang `min-width` ay ginagamit kapag gusto mong i-apply ang CSS kapag ang viewport width ay equal to or greater than a specific value.

Example:

```css
@media (min-width: 768px) {
    .container {
        display: flex;
    }
}
```

Meaning:

Kapag 768px pataas ang viewport width, magiging Flexbox ang container.

Common usage:

- Tablet layouts.
- Desktop layouts.
- Pagdagdag ng columns.
- Pagpapakita ng desktop navigation.

## 4. Common Responsive Breakpoints

Ang **breakpoint** ay isang screen width kung saan nagbabago ang layout ng website.

Walang universal breakpoints na required sa lahat ng websites. Depende ito sa design at kung saan nagsisimulang hindi magkasya ang content.

Narito ang common starting points:

| Device Category | Example Breakpoint |
|---|---:|
| Small Mobile | 320px – 480px |
| Mobile / Large Phone | 481px – 767px |
| Tablet | 768px – 1023px |
| Desktop | 1024px and above |

Important: Guide lang ang mga values na ito. Hindi ibig sabihin na lahat ng phones ay may parehong viewport width o lahat ng tablets ay pareho ang resolution.

## 5. Multiple Media Queries

Puwede kang gumamit ng maraming media queries para magkaroon ng iba't ibang layouts.

Example:

```css
/* Default: Mobile */
.container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 15px;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

Explanation:

- Below 768px – One column.
- 768px and above – Two columns.
- 1024px and above – Three columns.

Dahil `min-width` ang ginamit, nag-a-apply ang desktop styles kasama ang naunang tablet styles. Ang mga properties na binago sa mas malaking breakpoint ang mag-o-override sa naunang values.

## 6. Combining Media Query Conditions

Puwede kang gumamit ng `and` para pagsamahin ang conditions.

Example:

```css
@media (min-width: 768px) and (max-width: 1024px) {
    .container {
        background-color: lightgreen;
    }
}
```

Meaning:

I-aapply lang ang style kapag ang viewport width ay nasa range na 768px hanggang 1024px, inclusive.

## 7. Media Types

May media types din ang CSS:

| Media Type | Purpose |
|---|---|
| all | Applies to all media types |
| screen | Screen-based devices |
| print | Printed documents and print preview |

Example:

```css
@media print {
    nav,
    button {
        display: none;
    }
}
```

Meaning:

Kapag ipi-print ang page, itatago ang navigation at buttons.

## 8. Saan Ginagamit ang Media Queries?

- Pagbabago ng columns depende sa screen width.
- Pag-adjust ng font sizes.
- Pagpapalit ng navigation layout.
- Pagtago o pagpapakita ng elements.
- Pagbabago ng spacing.
- Pag-a-adjust ng images.
- Print-specific styles.

---

# Lesson 27 – Mobile-First Approach

## 1. What is Mobile-First Approach?

Ang **Mobile-First Approach** ay isang web design strategy kung saan inuuna mong idisenyo ang website para sa small screens bago mo ito i-expand para sa tablet at desktop.

Ibig sabihin:

1. Unahin ang mobile layout.
2. Siguraduhing maayos ang content at functionality.
3. Dagdagan ang layout features para sa tablet.
4. I-expand ang layout para sa desktop.

Instead na unahin ang desktop at piliting paliitin ang lahat para sa mobile, magsisimula ka sa simple at compact layout.

## 2. Simple Analogy

Imagine mo na gagawa ka ng bahay.

Mas magandang unahin mo muna ang essential parts:

- Bedroom.
- Kitchen.
- Bathroom.
- Living area.

Pagkatapos, kapag may extra space ka, saka ka magdadagdag ng extra rooms at features.

Ganoon ang Mobile-First Approach.

Unahin ang pinaka-importanteng content at functionality para sa maliit na screen. Pagkatapos, magdagdag ng layout improvements kapag mas malaki na ang screen.

## 3. Mobile-First vs Desktop-First

| Mobile-First | Desktop-First |
|---|---|
| Starts with small screens | Starts with large screens |
| Uses `min-width` commonly | Uses `max-width` commonly |
| Adds styles as screen grows | Adjusts styles as screen shrinks |
| Focuses on essential content first | Often starts with a more complex layout |

## 4. Mobile-First CSS Example

```css
/* Mobile First */
.container {
    display: grid;
    grid-template-columns: 1fr;
    padding: 15px;
}

.card {
    padding: 15px;
    font-size: 14px;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
        padding: 25px;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
        padding: 40px;
    }

    .card {
        font-size: 16px;
    }
}
```

Explanation:

**Default CSS**

Ito ang mobile styles. Walang media query dahil ito ang starting layout.

**Tablet Media Query**

Kapag umabot sa 768px ang viewport, magiging two-column layout ang container.

**Desktop Media Query**

Kapag umabot sa 1024px ang viewport, magiging three-column layout ang container.

## 5. Why Use Mobile-First?

### A. Better Mobile Experience

Mas inuuna mong ayusin ang experience ng mobile users.

### B. Simpler Layout

Dahil limited ang screen space, natututo kang mag-focus sa essential content.

### C. Easier to Expand

Mas madaling magdagdag ng columns, spacing, at additional layout features kapag lumaki ang screen.

### D. Better Content Prioritization

Mas napag-iisipan mo kung anong information ang dapat unang makita ng user.

## 6. Common Mobile-First Mistakes

**Mistake 1: Fixed Width**

```css
.container {
    width: 1200px;
}
```

Problem: Maaaring lumampas sa screen ng mobile.

Better:

```css
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
}
```

**Mistake 2: Too Many Elements in One Row**

```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

Problem: Maaaring hindi magkasya ang items sa mobile.

Better:

```css
.container {
    display: flex;
    flex-direction: column;
}

@media (min-width: 768px) {
    .container {
        flex-direction: row;
    }
}
```

**Mistake 3: Very Small Text**

Huwag gawing sobrang liit ang text para lang magkasya sa screen. Dapat readable pa rin ito.

## 7. Saan Ginagamit ang Mobile-First Approach?

- E-commerce websites.
- School portals.
- Portfolio websites.
- Business websites.
- Web applications.
- Dashboard interfaces.
- Landing pages.

---

# Lesson 28 – Responsive Units

## 1. What are Responsive Units?

Ang **Responsive Units** ay CSS units na ginagamit para gumawa ng flexible sizing depende sa parent element, root font size, viewport size, o available space.

Sa previous phases, natutunan natin ang `px`, `%`, `em`, `rem`, `vh`, at `vw`.

Ngayon, mas pagtutuunan natin ng pansin kung paano ginagamit ang mga ito para gumawa ng responsive layouts.

## 2. Fixed Units vs Relative Units

**Fixed Units**

Ang fixed units ay hindi direktang nag-a-adjust depende sa parent element o viewport.

Example:

```css
.container {
    width: 500px;
}
```

Kahit lumiit ang screen, 500px pa rin ang declared width nito. Maaari itong mag-cause ng horizontal overflow.

**Relative Units**

Ang relative units ay nakadepende sa ibang measurement, gaya ng parent size, root font size, o viewport.

Example:

```css
.container {
    width: 90%;
}
```

Mas flexible ito dahil nakadepende ang width sa parent element.

## 3. Common Responsive Units

### A. Percentage (%)

Ang `%` ay relative sa corresponding size ng containing block o parent context.

Example:

```css
.container {
    width: 80%;
}
```

Meaning:

Gagamit ang container ng 80% ng available width ng parent nito.

Another example:

```css
.card {
    width: 50%;
}
```

Kung 1000px ang containing block width, approximately 500px ang card width.

**Saan ginagamit?**

- Flexible containers.
- Responsive cards.
- Images.
- Content sections.

### B. em

Ang `em` ay relative sa computed font size ng element o parent context, depende sa property na ginagamit.

Example:

```css
.parent {
    font-size: 20px;
}

.child {
    font-size: 1.5em;
}
```

Meaning:

Ang child font size ay 1.5 times ng inherited font size na 20px, kaya magiging 30px.

Important: Sa properties gaya ng `padding` at `margin`, ang `em` ay nakabase sa computed font size ng element mismo.

Example:

```css
.button {
    font-size: 16px;
    padding: 1em 2em;
}
```

Meaning:

- Top and bottom padding = 16px.
- Left and right padding = 32px.

**Saan ginagamit?**

- Buttons.
- Component spacing.
- Elements na gusto mong mag-scale kasabay ng font size.

### C. rem

Ang `rem` ay nangangahulugang root em. Nakadepende ito sa font size ng root element, karaniwang ang `html`.

Example:

```css
html {
    font-size: 16px;
}

.heading {
    font-size: 2rem;
}
```

Meaning:

2rem = 32px dahil 16px ang root font size.

Another example:

```css
.card {
    padding: 1.5rem;
    margin-bottom: 2rem;
}
```

Kung 16px ang root font size:

- Padding = 24px.
- Margin bottom = 32px.

**Saan ginagamit?**

- Typography.
- Consistent spacing.
- Padding at margins.
- Design systems.

### D. vw – Viewport Width

Ang `vw` ay percentage ng viewport width.

1vw = 1% ng viewport width.

Example:

```css
.container {
    width: 80vw;
}
```

Kung 1000px ang viewport width:

80vw = 800px.

**Saan ginagamit?**

- Fluid layouts.
- Responsive typography.
- Full-width sections.
- Hero sections.

### E. vh – Viewport Height

Ang `vh` ay percentage ng viewport height.

1vh = 1% ng viewport height.

Example:

```css
.hero {
    height: 100vh;
}
```

Meaning:

Ang hero section ay may height na katumbas ng 100% ng viewport height.

**Saan ginagamit?**

- Full-screen hero sections.
- Landing pages.
- Full-height sections.

Note: Sa mobile browsers, maaaring magbago ang visible viewport kapag lumalabas o nawawala ang browser toolbar. May newer viewport units gaya ng `svh`, `lvh`, at `dvh` para mas maayos na mahawakan ang ganitong behavior.

### F. fr – Fraction Unit

Ang `fr` ay ginagamit sa CSS Grid para hatiin ang available space sa grid tracks.

Example:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr;
}
```

Meaning:

Ang second column ay may dalawang beses na share ng available fractional space kumpara sa first column.

**Saan ginagamit?**

- Grid layouts.
- Responsive columns.
- Dashboard layouts.
- Card arrangements.

## 4. clamp() Function

Ang `clamp()` ay ginagamit para magtakda ng minimum, preferred, at maximum values ng isang CSS property.

Syntax:

```css
clamp(minimum, preferred, maximum)
```

Example:

```css
.heading {
    font-size: clamp(24px, 5vw, 48px);
}
```

Meaning:

- Minimum = 24px.
- Preferred = 5vw.
- Maximum = 48px.

Mag-a-adjust ang font size depende sa viewport, pero hindi ito bababa sa 24px at hindi lalampas sa 48px.

Useful ito para sa responsive typography.

Another example:

```css
.container {
    width: clamp(300px, 90%, 1200px);
    margin: 0 auto;
}
```

Meaning:

- Minimum width = 300px.
- Preferred width = 90% ng containing block.
- Maximum width = 1200px.

Note: Kung mas maliit ang available space kaysa sa minimum value, maaaring lumampas ang element sa container. Kaya dapat piliin ang minimum value ayon sa layout requirements.

## 5. Comparison of Responsive Units

| Unit | Based On | Common Usage |
|---|---|---|
| px | CSS pixels | Borders, precise sizing |
| % | Containing block or property context | Flexible widths |
| em | Element or parent font-size context | Component sizing |
| rem | Root font size | Typography and spacing |
| vw | Viewport width | Fluid width and text |
| vh | Viewport height | Full-screen sections |
| fr | Available Grid space | Grid columns and rows |
| clamp() | Minimum, preferred, maximum | Responsive sizing |

## 6. Practical Responsive Example

```css
html {
    font-size: 16px;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}

.heading {
    font-size: clamp(1.5rem, 4vw, 3rem);
}

.card {
    padding: 1.5rem;
}
```

Explanation:

- `90%` – Flexible container width.
- `max-width: 1200px` – Limits the maximum width.
- `clamp()` – Makes the heading responsive.
- `rem` – Provides consistent sizing based on root font size.

---

# Lesson 29 – Responsive Images

## 1. What are Responsive Images?

Ang **Responsive Images** ay mga images na nag-a-adjust depende sa available screen size at layout ng website.

Ang goal ay maiwasan ang:

- Images na lumalampas sa container.
- Images na nagiging distorted.
- Images na masyadong malaki sa mobile.
- Images na hindi kasya sa layout.

## 2. The Problem with Fixed Image Sizes

Example:

```css
img {
    width: 800px;
    height: 500px;
}
```

Problem:

Kapag 375px lang ang viewport width, maaaring lumampas ang 800px image sa mobile screen.

## 3. max-width: 100%

Isa sa pinaka-common na techniques para maging responsive ang images.

```css
img {
    max-width: 100%;
    height: auto;
}
```

Explanation:

- `max-width: 100%` – Hindi lalampas ang image sa width ng containing block.
- `height: auto` – Pinapanatili ang original aspect ratio ng image.

Important: Kung mas maliit ang natural size ng image kaysa sa container, hindi ito automatic na palalakihin dahil `max-width` lang ang ginamit.

## 4. width: 100% vs max-width: 100%

Magkaiba ang dalawang properties na ito.

### width: 100%

```css
img {
    width: 100%;
    height: auto;
}
```

Meaning:

I-stretch ang image para punan ang available width ng parent container, habang pinapanatili ang aspect ratio.

### max-width: 100%

```css
img {
    max-width: 100%;
    height: auto;
}
```

Meaning:

Puwedeng lumiit ang image kapag mas malaki ito sa parent container, pero hindi ito lalampas sa natural size nito kung mas maliit ito sa container.

| Property | Behavior |
|---|---|
| width: 100% | Fills the available width |
| max-width: 100% | Prevents the image from exceeding the parent width |

## 5. object-fit

Ang `object-fit` ay ginagamit para kontrolin kung paano magfi-fit ang image sa dimensions ng image element.

Common values:

### A. fill

Default value.

Ini-stretch ang image para punan ang container. Maaaring ma-distort ang image.

```css
img {
    width: 300px;
    height: 200px;
    object-fit: fill;
}
```

### B. contain

Pinapanatili ang buong image sa loob ng container nang hindi kino-crop.

```css
img {
    width: 300px;
    height: 200px;
    object-fit: contain;
}
```

Maaaring magkaroon ng empty spaces dahil kailangang makita ang buong image.

### C. cover

Pinupuno ang buong container habang pinapanatili ang aspect ratio.

```css
img {
    width: 300px;
    height: 200px;
    object-fit: cover;
}
```

Maaaring ma-crop ang ilang bahagi ng image.

### D. none

Hindi nire-resize ang image para mag-fit sa container. Ipapakita nito ang natural sizing behavior ng image.

### E. scale-down

Pipiliin nito ang mas maliit sa `none` at `contain` behavior.

### Comparison

| Value | Behavior |
|---|---|
| fill | Fills container, may distortion |
| contain | Shows entire image |
| cover | Fills container, may cropping |
| none | Keeps natural image sizing |
| scale-down | Uses smaller sizing result |

## 6. object-position

Ang `object-position` ay ginagamit para kontrolin kung aling part ng image ang visible kapag gumagamit ng `object-fit`.

Example:

```css
.card img {
    width: 100%;
    height: 250px;
    object-fit: cover;
    object-position: center;
}
```

Puwede ring:

```css
.card img {
    object-position: top;
}
```

Useful ito kapag gusto mong manatiling visible ang important part ng image, gaya ng mukha ng tao.

## 7. HTML picture Element

Ang `<picture>` element ay ginagamit kapag gusto mong magbigay ng iba't ibang image sources depende sa screen conditions o image format support.

Example:

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="images/mobile-banner.jpg">

    <source
        media="(min-width: 601px)"
        srcset="images/desktop-banner.jpg">

    <img
        src="images/desktop-banner.jpg"
        alt="Website banner">
</picture>
```

Explanation:

- Kapag 600px pababa ang viewport, mobile banner ang gagamitin.
- Kapag mas malaki sa 600px, desktop banner ang gagamitin.
- Ang `<img>` ang fallback image.

## 8. srcset and sizes

Ang `srcset` at `sizes` ay ginagamit para bigyan ang browser ng iba't ibang image files at impormasyon kung gaano kalaki ang image na ipapakita.

Example:

```html
<img
    src="images/photo-800.jpg"
    srcset="
        images/photo-400.jpg 400w,
        images/photo-800.jpg 800w,
        images/photo-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 50vw"
    alt="Sample landscape">
```

Explanation:

**srcset**

Nagbibigay ng iba't ibang image files na may corresponding intrinsic widths.

**sizes**

Nagbibigay ng estimate sa browser kung gaano kalaki ang image sa layout.

Sa example:

- Kapag 600px pababa ang viewport, approximately 100% ng viewport width ang image slot.
- Kapag mas malaki sa 600px, approximately 50% ng viewport width ang image slot.

Gagamitin ng browser ang information na ito kasama ang device pixel ratio para pumili ng angkop na image resource.

## 9. Saan Ginagamit ang Responsive Images?

- Product images.
- Image galleries.
- Hero banners.
- Portfolio websites.
- Blog thumbnails.
- Profile pictures.
- Background visuals.

---

# Lesson 30 – Responsive Navigation Bar

## 1. What is a Responsive Navigation Bar?

Ang **Responsive Navigation Bar** ay navigation menu na nag-a-adjust depende sa screen size ng device.

Sa desktop, karaniwang nakikita ang lahat ng navigation links.

Example:

```text
Desktop:

LOGO     Home   About   Services   Contact
```

Sa mobile, maaaring itago ang navigation links sa isang menu na bubuksan gamit ang hamburger button.

Example:

```text
Mobile:

LOGO                         ☰
```

Kapag pinindot ang hamburger button:

```text
LOGO                         ☰

Home
About
Services
Contact
```

## 2. Why Use Responsive Navigation?

Dahil limitado ang horizontal space sa mobile devices.

Kung ilalagay mo pa rin lahat ng navigation links sa isang row, maaaring:

- Mag-overflow ang navbar.
- Magsiksikan ang links.
- Maging maliit ang clickable areas.
- Maging mahirap gamitin ang navigation.

Kaya kailangan itong magkaroon ng mobile-friendly layout.

## 3. Basic Responsive Navbar Structure

HTML:

```html
<nav class="navbar">

    <div class="logo">
        MyWebsite
    </div>

    <button class="menu-toggle" aria-label="Open navigation" aria-expanded="false">
        ☰
    </button>

    <ul class="nav-links">
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">Contact</a></li>
    </ul>

</nav>
```

CSS:

```css
/* General Navbar */

.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px;
    background-color: #222;
}

.logo {
    color: white;
    font-size: 24px;
    font-weight: bold;
}

.nav-links {
    display: flex;
    gap: 25px;
    list-style: none;
}

.nav-links a {
    color: white;
    text-decoration: none;
}

.menu-toggle {
    display: none;
}

/* Mobile */

@media (max-width: 767px) {

    .menu-toggle {
        display: block;
    }

    .nav-links {
        display: none;
        flex-direction: column;
        position: absolute;
        top: 60px;
        right: 0;
        width: 100%;
        padding: 20px;
        background-color: #222;
    }

    .nav-links.active {
        display: flex;
    }

}
```

Important: Ang CSS sa example ay basic starting point. Sa actual project, dapat mong i-adjust ang navbar positioning, width, top offset, at stacking behavior ayon sa height ng navbar at page layout. Maaari ring gumamit ng CSS Grid o ibang positioning strategy para sa mobile menu.

## 4. Understanding the Navbar CSS

### A. Desktop Layout

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

Explanation:

- `display: flex` – Ginagawang Flexbox container ang navbar.
- `justify-content: space-between` – Pinaghihiwalay ang logo at navigation links.
- `align-items: center` – VERTICALLY centered ang elements.

### B. Hide Hamburger Button on Desktop

```css
.menu-toggle {
    display: none;
}
```

Meaning:

Hindi ipapakita ang hamburger button sa desktop.

### C. Show Hamburger Button on Mobile

```css
@media (max-width: 767px) {
    .menu-toggle {
        display: block;
    }
}
```

Meaning:

Kapag 767px pababa ang viewport, ipapakita ang hamburger button.

### D. Change Navigation Direction

```css
.nav-links {
    display: flex;
    flex-direction: column;
}
```

Meaning:

Magiging vertical ang navigation links sa mobile menu.

## 5. JavaScript for Hamburger Menu

Hindi sapat ang CSS kung gusto mong magkaroon ng click interaction ang hamburger button.

Kailangan ng JavaScript para buksan at isara ang menu.

JavaScript:

```javascript
const menuToggle = document.querySelector(".menu-toggle");
const navLinks = document.querySelector(".nav-links");

menuToggle.addEventListener("click", () => {

    navLinks.classList.toggle("active");

    const isOpen = navLinks.classList.contains("active");

    menuToggle.setAttribute("aria-expanded", isOpen);

    menuToggle.setAttribute(
        "aria-label",
        isOpen ? "Close navigation" : "Open navigation"
    );

});
```

### Explanation

**1. Selecting the Button**

```javascript
const menuToggle = document.querySelector(".menu-toggle");
```

Kinukuha nito ang hamburger button sa HTML.

**2. Selecting the Navigation Links**

```javascript
const navLinks = document.querySelector(".nav-links");
```

Kinukuha nito ang navigation list.

**3. Adding a Click Event**

```javascript
menuToggle.addEventListener("click", () => {
```

Kapag pinindot ang hamburger button, tatakbo ang code sa loob ng function.

**4. Toggling the active Class**

```javascript
navLinks.classList.toggle("active");
```

Kapag wala ang `active` class, idaragdag ito.

Kapag mayroon na, aalisin ito.

**5. Checking if the Menu is Open**

```javascript
const isOpen = navLinks.classList.contains("active");
```

Ibabalik nito ang `true` kung may `active` class at `false` kung wala.

**6. Updating Accessibility Attributes**

```javascript
menuToggle.setAttribute("aria-expanded", isOpen);
```

Ina-update nito ang `aria-expanded` para malaman ng assistive technologies kung open o closed ang menu.

## 6. Important Navbar Best Practices

### A. Use Semantic HTML

Gumamit ng `<nav>` para sa navigation area at `<button>` para sa hamburger menu.

### B. Make Buttons Easy to Click

Huwag gawing sobrang liit ang hamburger button. Dapat madaling pindutin sa touchscreen.

### C. Use aria-expanded

Nakakatulong ito sa accessibility para malaman kung expanded o collapsed ang navigation menu.

### D. Close the Menu When a Link Is Selected

Sa mobile, magandang behavior na magsara ang menu pagkatapos pumili ng navigation link.

Example:

```javascript
document.querySelectorAll(".nav-links a").forEach((link) => {

    link.addEventListener("click", () => {

        navLinks.classList.remove("active");

        menuToggle.setAttribute("aria-expanded", "false");

        menuToggle.setAttribute("aria-label", "Open navigation");

    });

});
```

### E. Consider Keyboard Accessibility

Dapat gumana ang navigation gamit ang keyboard, lalo na ang Tab, Enter, at Space keys.

Ang paggamit ng actual `<button>` element ay nakakatulong dahil built-in na ang keyboard interaction nito.

## 7. Saan Ginagamit ang Responsive Navigation Bar?

- Business websites.
- Portfolio websites.
- E-commerce websites.
- School portals.
- Admin dashboards.
- Landing pages.
- Web applications.

---

# Phase 5 – Summary

## Responsive Web Design Concepts

| Lesson | Topic | Main Purpose |
|---|---|---|
| 25 | Responsive Web Design | Gumawa ng websites na nag-a-adjust sa iba't ibang screens |
| 26 | Media Queries | Mag-apply ng CSS depende sa viewport conditions |
| 27 | Mobile-First Approach | Unahin ang mobile layout bago i-expand sa larger screens |
| 28 | Responsive Units | Gumamit ng flexible sizing units |
| 29 | Responsive Images | I-adjust ang images para hindi masira ang layout |
| 30 | Responsive Navigation Bar | Gumawa ng navigation na usable sa desktop at mobile |

## Important CSS Properties and Features

| Property / Feature | Purpose |
|---|---|
| `width: 100%` | Punan ang available width |
| `max-width` | Limitahan ang maximum width |
| `min-width` | Magtakda ng minimum width |
| `@media` | Gumawa ng responsive style conditions |
| `min-width` media condition | Mag-apply ng styles sa viewport na equal to or wider than a value |
| `max-width` media condition | Mag-apply ng styles sa viewport na equal to or narrower than a value |
| `clamp()` | Magtakda ng minimum, preferred, at maximum sizing |
| `object-fit` | Kontrolin kung paano magfi-fit ang image |
| `object-position` | Kontrolin ang visible position ng image |
| `srcset` | Magbigay ng multiple image sources |
| `sizes` | Ilarawan ang expected image display size |
| `flex-wrap` | Payagan ang Flexbox items na lumipat ng line |

## Important Takeaways

1. Ang Responsive Web Design ay hindi lang tungkol sa pagpapaliit ng website. Tungkol ito sa pag-a-adjust ng layout para maging usable sa iba't ibang screen sizes.
2. Ang Media Queries ang ginagamit para baguhin ang CSS depende sa viewport conditions.
3. Ang Mobile-First Approach ay nagsisimula sa small screens bago magdagdag ng styles para sa larger screens.
4. Ang Responsive Units ay nagbibigay ng flexibility sa sizing.
5. Ang Responsive Images ay tumutulong para maiwasan ang distorted at overflowing images.
6. Ang Responsive Navigation Bar ay nagbibigay ng mas magandang navigation experience sa mobile devices.

**Remember:** Hindi sapat na maganda lang ang website sa desktop. Dapat readable, accessible, at functional din ito sa tablet at mobile.