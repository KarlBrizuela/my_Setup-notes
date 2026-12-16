# Phase 9 – Professional HTML Practices

**Folder:** `09-professional-html`

## Overview


Hindi sapat na gumagana lang ang isang webpage. Mahalaga rin na valid ang HTML structure, accessible sa iba't ibang users, madaling maintindihan ng search engines, at organized ang code para madali itong baguhin sa future.

Ang mga topics sa phase na ito ay mahalaga kapag nagsisimula ka nang gumawa ng actual websites at professional web development projects.

## Lessons

1. [Lesson 41 – HTML Validation (W3C)](#lesson-41--html-validation-w3c)
2. [Lesson 42 – Accessibility Best Practices](#lesson-42--accessibility-best-practices)
3. [Lesson 43 – SEO-Friendly HTML Structure](#lesson-43--seo-friendly-html-structure)
4. [Lesson 44 – Clean and Maintainable HTML](#lesson-44--clean-and-maintainable-html)
5. [Lesson 45 – Common HTML Mistakes](#lesson-45--common-html-mistakes)

---

# Lesson 41 – HTML Validation (W3C)

## 1. Ano ang HTML Validation?

Ang **HTML Validation** ay ang process ng pag-check kung tama ang pagkakasulat at structure ng HTML code ayon sa HTML standards.

Kapag valid ang HTML, ibig sabihin ay sumusunod ito sa mga rules at specifications ng HTML.

Mahalaga ito dahil nakakatulong ang validation na matukoy ang:

- Missing closing tags.
- Incorrect nesting ng elements.
- Invalid attributes.
- Duplicate attributes.
- Incorrect element usage.
- Iba pang HTML syntax at conformance errors.

Hindi ibig sabihin na kapag valid ang HTML ay automatic nang perfect ang website. Pero magandang starting point ito para masigurong maayos ang document structure.

## 2. Ano ang W3C?

Ang **W3C (World Wide Web Consortium)** ay isang international organization na gumagawa at nagpapanatili ng web standards.

Layunin nitong magkaroon ng consistent at interoperable na web technologies.

Kabilang sa mga web standards na kanilang pinagtatrabahuhan ang:

- HTML
- CSS
- Web Accessibility Guidelines
- Iba pang web technologies

Importanteng tandaan na ang HTML Living Standard ay pinananatili rin ng WHATWG. Ang W3C ay may mahalagang role sa web standards at accessibility.

## 3. W3C Markup Validation Service

May online tool na puwede mong gamitin para i-check ang HTML code mo:

**Official Website:** https://validator.w3.org/

<details>
<summary>Mga paraan ng paggamit ng HTML Validator</summary>

### Method 1 – Validate by URL

Kung may live website ka na:

1. Buksan ang W3C Validator.
2. Piliin ang Validate by URL.
3. Ilagay ang URL ng webpage.
4. I-submit ang URL.
5. Basahin ang validation results.

### Method 2 – Validate by File Upload

Kung may HTML file ka sa computer:

1. Buksan ang W3C Validator.
2. Piliin ang Validate by File Upload.
3. Piliin ang HTML file.
4. I-submit ang file.
5. Tingnan ang errors at warnings.

### Method 3 – Validate by Direct Input

Kung gusto mong mag-check ng code nang hindi nag-a-upload ng file:

1. Buksan ang W3C Validator.
2. Piliin ang Validate by Direct Input.
3. I-paste ang HTML code.
4. I-submit ang code.
5. Tingnan ang results.

</details>

## 4. Example ng Invalid HTML

Tingnan ang example na ito:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <p>This is a paragraph.

    <h1>Welcome to My Website</h1>

    <img src="image.jpg">

</body>
</html>
```

May ilang issues ang code:

- Walang closing `</p>` tag.
- Walang `alt` attribute ang image.
- Hindi kumpleto ang accessibility information ng image.

Ang missing `alt` attribute ay accessibility issue. Hindi ito nangangahulugang lahat ng HTML validator ay magbibigay ng validation error para rito.

## 5. Corrected HTML Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>
</head>

<body>

    <h1>Welcome to My Website</h1>

    <p>This is a paragraph.</p>

    <img src="image.jpg" alt="A beautiful landscape">

</body>

</html>
```

Mas maayos na ngayon ang structure ng HTML document.

## 6. Errors vs Warnings

Kapag nag-validate ka ng HTML, maaaring makakita ka ng errors at warnings.

### Errors

Ang errors ay mga problema na lumalabag sa HTML requirements o rules.

Examples:

- Invalid element nesting.
- Duplicate attributes.
- Invalid attribute values.
- Missing required syntax.

### Warnings

Ang warnings ay mga paalala tungkol sa potential issues o code patterns na dapat suriin.

Hindi lahat ng warnings ay nangangahulugang invalid ang HTML. Pero magandang basahin ang mga ito dahil maaaring may epekto sa quality, accessibility, o compatibility ng webpage.

## 7. Best Practices sa HTML Validation

1. I-validate ang HTML habang ginagawa ang project.
2. Ayusin ang errors bago mag-publish.
3. Basahin ang explanation ng bawat error.
4. Huwag basta burahin ang code para lang mawala ang error.
5. I-check ulit ang HTML pagkatapos ng major changes.
6. Gumamit ng proper HTML document structure.
7. Huwag umasa sa browser rendering para malaman kung valid ang code.

**Key Takeaways:**

- Ang HTML validation ay pag-check ng correctness ng HTML code.
- Ang W3C Validator ay useful tool para makita ang HTML errors.
- Ang errors ay dapat ayusin ayon sa HTML requirements.
- Ang warnings ay dapat suriin para maiwasan ang potential issues.
- Hindi sapat na nagdi-display nang tama ang webpage; mahalaga ring maayos ang HTML structure.

---

# Lesson 42 – Accessibility Best Practices

## 1. Ano ang Accessibility?

Ang **Web Accessibility** ay ang practice ng paggawa ng websites na accessible at usable para sa lahat, kabilang ang mga taong may disabilities.

Dapat kayang maintindihan at gamitin ang website ng visitors kahit gumagamit sila ng assistive technologies.

Examples ng assistive technologies:

- Screen readers.
- Screen magnifiers.
- Voice recognition software.
- Keyboard navigation tools.

Hindi dapat maging hadlang ang website sa users dahil lamang sa kanilang paraan ng pag-access ng information.

## 2. Gumamit ng Semantic HTML

Isa sa pinakamahalagang accessibility practices ang paggamit ng semantic HTML.

Ang semantic elements ay nagbibigay ng meaning sa content at structure ng webpage.

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about.html">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>This is the main content of the website.</p>
</main>

<footer>
    <p>Copyright 2026 My Website</p>
</footer>
```

Mas madaling maintindihan ng assistive technologies ang structure dahil gumagamit tayo ng meaningful HTML elements.

## 3. Gumamit ng Descriptive Alt Text

Ang `alt` attribute ay nagbibigay ng text alternative para sa images.

Example:

```html
<img
    src="developer.jpg"
    alt="A developer working on a laptop">
```

Ang alt text ay dapat mag-describe ng relevant information na ipinapakita ng image.

### Meaningful Images

Para sa images na may important information, gumamit ng descriptive alt text.

```html
<img
    src="company-logo.png"
    alt="ABC Company logo">
```

### Decorative Images

Kung purely decorative ang image at walang additional information na kailangang malaman ng user, gumamit ng empty alt attribute.

```html
<img src="decoration.png" alt="">
```

Important: Huwag basta alisin ang `alt` attribute. Ang missing `alt` at empty `alt` ay magkaiba ang meaning para sa screen readers.

## 4. Gumamit ng Proper Labels sa Forms

Dapat may associated label ang bawat form control na nangangailangan ng user input.

Example:

```html
<form>

    <label for="fullname">Full Name</label>

    <input
        type="text"
        id="fullname"
        name="fullname">

    <label for="email">Email Address</label>

    <input
        type="email"
        id="email"
        name="email">

    <button type="submit">Submit</button>

</form>
```

Ang `for` attribute ng label ay dapat tumugma sa `id` ng input.

Mas madaling malaman ng screen reader users kung anong information ang kailangang ilagay sa bawat field.

## 5. Gumamit ng Logical Heading Structure

Ang headings ay tumutulong mag-organize ng webpage content.

HTML heading elements:

- `<h1>`
- `<h2>`
- `<h3>`
- `<h4>`
- `<h5>`
- `<h6>`

Example:

```html
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>

<h3>CSS</h3>

<h3>JavaScript</h3>

<h2>Backend Development</h2>

<h3>Server-Side Programming</h3>
```

Best practices:

- Gumamit ng headings ayon sa content hierarchy.
- Huwag pumili ng heading level dahil lang sa font size nito.
- Iwasan ang random na pagtalon sa heading levels.
- Gumamit ng descriptive heading text.

Hindi naman absolute requirement na iisa lang ang `<h1>` sa lahat ng HTML documents, pero mahalagang malinaw at logical ang heading structure.

## 6. Keyboard Accessibility

Hindi lahat ng users ay gumagamit ng mouse.

May users na umaasa sa keyboard para mag-navigate sa website.

Common keyboard controls:

| Key | Common Function |
|---|---|
| Tab | Move to the next focusable element |
| Shift + Tab | Move to the previous focusable element |
| Enter | Activate links at buttons |
| Space | Activate buttons at ibang controls |
| Arrow Keys | Navigate sa ilang controls |

Gumamit ng native interactive elements tulad ng:

- `<button>`
- `<a>`
- `<input>`
- `<select>`
- `<textarea>`

Example:

```html
<nav>
    <a href="/">Home</a>
    <a href="/about.html">About</a>
    <a href="/contact.html">Contact</a>
</nav>
```

Ang native links ay built-in nang keyboard accessible.

Iwasan ang paggamit ng clickable `<div>` bilang replacement ng button o link kung mayroon namang native element para rito.

## 7. Visible Focus Indicator

Ang focus indicator ay visual indication kung aling element ang kasalukuyang selected o focused habang gumagamit ng keyboard.

Mahalaga ito para malaman ng keyboard users kung nasaan sila sa webpage.

Example CSS:

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
    outline: 3px solid blue;
    outline-offset: 3px;
}
```

Huwag basta alisin ang browser's default focus outline nang walang accessible replacement.

## 8. Gumamit ng Accessible Button Text

Dapat malinaw ang purpose ng buttons.

Example:

```html
<button type="submit">
    Create Account
</button>
```

Mas descriptive ito kaysa:

```html
<button>
    Click Here
</button>
```

Para sa icon-only buttons, gumamit ng accessible name.

```html
<button type="button" aria-label="Close menu">
    X
</button>
```

## 9. Language Attribute

Gamitin ang `lang` attribute sa `<html>` element para tukuyin ang pangunahing language ng webpage.

Example:

```html
<html lang="en">
```

Kung Filipino ang pangunahing language:

```html
<html lang="fil">
```

Mahalaga ito dahil nakakatulong sa screen readers at iba pang tools na ma-interpret nang tama ang language ng content.

## 10. Color at Contrast

Huwag umasa sa kulay lamang para magbigay ng important information.

Example ng hindi magandang approach:

```html
<p style="color: red;">Required field</p>
```

Mas malinaw kung may text label na nagpapaliwanag kung bakit required ang field.

```html
<label for="email">
    Email Address (Required)
</label>

<input type="email" id="email" name="email" required>
```

Dapat ding sapat ang contrast sa pagitan ng text at background para madaling mabasa ang content.

Ang WCAG ay nagbibigay ng guidelines para sa color contrast at iba pang accessibility requirements.

## 11. Accessibility Best Practices Summary

- Gumamit ng semantic HTML.
- Maglagay ng appropriate alt text.
- Gumamit ng labels sa forms.
- Panatilihing logical ang heading structure.
- Siguraduhing usable ang website gamit ang keyboard.
- Huwag alisin ang visible focus indicators.
- Gumamit ng descriptive button at link text.
- Maglagay ng tamang `lang` attribute.
- Siguraduhing readable ang text at may sufficient color contrast.
- Gumamit lamang ng ARIA kapag kinakailangan.

**Key Takeaways:**

- Ang accessibility ay dapat bahagi ng website development mula sa simula.
- Mas mainam ang native semantic HTML kaysa unnecessary ARIA.
- Dapat accessible ang website sa keyboard at screen readers.
- Mahalaga ang proper labels, alt text, at heading hierarchy.
- Hindi lang visual appearance ang dapat isaalang-alang sa pagbuo ng website.

---

# Lesson 43 – SEO-Friendly HTML Structure

## 1. Ano ang SEO-Friendly HTML?

Ang **SEO-Friendly HTML Structure** ay ang paggamit ng maayos at meaningful HTML elements para mas madaling maintindihan ng search engines ang content ng webpage.

Hindi ito nangangahulugang kailangan mong maglagay ng maraming keywords sa HTML.

Ang goal ay magkaroon ng clear structure, descriptive content, at meaningful information.

## 2. Proper HTML Document Structure

Ang isang maayos na HTML document ay dapat may complete document structure.

Example:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0">

    <meta
        name="description"
        content="Learn web development through beginner-friendly tutorials.">

    <title>Web Development Tutorials</title>
</head>

<body>

    <header>
        <h1>Web Development Tutorials</h1>
    </header>

    <main>
        <h2>Learn HTML</h2>

        <p>
            Start learning HTML and understand
            how webpages are structured.
        </p>
    </main>

    <footer>
        <p>Copyright 2026</p>
    </footer>

</body>

</html>
```

Ang document structure ay nagbibigay ng organized information tungkol sa page.

## 3. Descriptive Title Tag

Ang `<title>` element ay nagtatakda ng title ng webpage.

```html
<title>HTML Tutorial for Beginners | Web Academy</title>
```

Best practices:

- Gumamit ng descriptive page title.
- Iwasan ang generic titles.
- Dapat relevant sa actual content.
- Gumamit ng unique title sa bawat importanteng page.
- Iwasan ang unnecessary keyword repetition.

## 4. Meta Description

Ang meta description ay nagbibigay ng short summary ng page.

```html
<meta
    name="description"
    content="Learn HTML basics, elements, attributes, and semantic HTML with beginner-friendly explanations.">
```

Ang search engines ay maaaring gumamit nito bilang search result snippet.

Hindi guaranteed na ito mismo ang ipapakita dahil puwedeng pumili ang search engine ng ibang relevant text mula sa page.

## 5. Semantic HTML Structure

Gumamit ng semantic elements para malinaw ang purpose ng content.

Example:

```html
<body>

    <header>
        <h1>Technology Blog</h1>

        <nav aria-label="Main navigation">
            <a href="/">Home</a>
            <a href="/articles.html">Articles</a>
            <a href="/about.html">About</a>
        </nav>
    </header>

    <main>

        <article>
            <h2>Introduction to HTML</h2>

            <p>
                HTML is the standard markup language
                used to create webpages.
            </p>
        </article>

        <aside>
            <h2>Related Topics</h2>

            <a href="/css.html">Learn CSS</a>
        </aside>

    </main>

    <footer>
        <p>Technology Blog</p>
    </footer>

</body>
```

Important elements:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content |
| `<nav>` | Navigation links |
| `<main>` | Main page content |
| `<article>` | Independent content |
| `<section>` | Thematic content group |
| `<aside>` | Related or supplementary content |
| `<footer>` | Footer information |

## 6. Descriptive URL Structure

Mas madaling maintindihan ang URLs kapag descriptive at organized ang structure.

Example:

```text
example.com/html-tutorial
example.com/css-basics
example.com/javascript-guide
```

Iwasan ang URLs na puro random characters kung may mas descriptive option.

Example:

```text
example.com/page?id=12345
```

Hindi naman automatic na bad SEO ang URLs na may parameters. Ang important ay consistent, accessible, at appropriate ang URL structure.

## 7. Descriptive Anchor Text

Ang anchor text ay ang clickable text sa loob ng link.

Example:

```html
<a href="/html-basics">
    Learn HTML Basics
</a>
```

Mas informative ito kaysa:

```html
<a href="/html-basics">
    Click Here
</a>
```

Dapat descriptive at relevant ang link text sa destination page.

## 8. Image Optimization

Mahalaga rin ang proper HTML structure ng images.

Example:

```html
<figure>

    <img
        src="html-structure.png"
        alt="Diagram showing the basic structure of an HTML document"
        width="800"
        height="450"
        loading="lazy">

    <figcaption>
        Basic structure of an HTML document.
    </figcaption>

</figure>
```

Benefits:

- May text alternative ang image.
- May caption na nagbibigay ng additional context.
- May dimensions na makakatulong maiwasan ang unexpected layout shifts.
- Ang lazy loading ay puwedeng makatulong kapag below the fold ang image.

Huwag gamitin ang lazy loading sa lahat ng images automatically. Ang importanteng images na visible agad sa unang screen ay maaaring mas magandang i-load normally.

## 9. Internal Linking

Ang internal links ay links na nagdadala sa ibang pages sa loob ng parehong website.

Example:

```html
<nav aria-label="Learning navigation">
    <a href="/html">HTML</a>
    <a href="/css">CSS</a>
    <a href="/javascript">JavaScript</a>
</nav>
```

Benefits:

- Mas madaling mag-navigate ang users.
- Mas madaling ma-discover ang related pages.
- Nakakatulong sa pag-unawa ng relationship ng website content.

## 10. Complete SEO-Friendly Page Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0">

    <meta
        name="description"
        content="A complete beginner-friendly guide to HTML structure and semantic elements.">

    <title>HTML Structure Guide | Web Academy</title>

    <link
        rel="canonical"
        href="https://example.com/html-structure">
</head>

<body>

    <header>

        <h1>Web Academy</h1>

        <nav aria-label="Main navigation">
            <a href="/">Home</a>
            <a href="/tutorials">Tutorials</a>
            <a href="/about">About</a>
        </nav>

    </header>

    <main>

        <article>

            <h2>Understanding HTML Structure</h2>

            <p>
                HTML provides the structure of a webpage
                through elements and attributes.
            </p>

            <figure>
                <img
                    src="html-structure.png"
                    alt="Diagram of an HTML document structure"
                    width="800"
                    height="450">

                <figcaption>
                    An example of HTML document structure.
                </figcaption>
            </figure>

            <section>
                <h3>What is Semantic HTML?</h3>

                <p>
                    Semantic HTML uses meaningful elements
                    to describe the purpose of webpage content.
                </p>
            </section>

            <section>
                <h3>Learn More</h3>

                <p>
                    Continue learning through our
                    <a href="/semantic-html">
                        semantic HTML tutorial
                    </a>.
                </p>
            </section>

        </article>

    </main>

    <footer>
        <p>Copyright 2026 Web Academy.</p>
    </footer>

</body>

</html>
```

**Key Takeaways:**

- Gumamit ng complete HTML document structure.
- Gumawa ng descriptive titles at meta descriptions.
- Gumamit ng semantic HTML elements.
- Panatilihing organized ang URLs.
- Gumamit ng descriptive anchor text.
- Maglagay ng appropriate alt text sa images.
- Gumamit ng internal links para ikonekta ang related content.
- Tandaan na hindi guaranteed ang search rankings kahit maayos ang HTML.

---

# Lesson 44 – Clean and Maintainable HTML

## 1. Ano ang Clean HTML?

Ang **Clean HTML** ay HTML code na organized, consistent, readable, at madaling maintindihan.

Hindi lang functionality ang mahalaga sa web development. Dapat madaling basahin at baguhin ang code, lalo na kapag lumalaki na ang project.

Kapag clean ang HTML:

- Mas madaling maintindihan ang structure.
- Mas mabilis maghanap ng errors.
- Mas madaling mag-update ng content.
- Mas madali itong i-collaborate sa ibang developers.
- Mas simple ang maintenance ng project.

## 2. Gumamit ng Proper Indentation

Ang indentation ay ang paglalagay ng spaces para ipakita ang hierarchy ng HTML elements.

### Bad Example

```html
<html>
<head>
<title>My Website</title>
</head>
<body>
<header>
<h1>My Website</h1>
</header>
<main>
<p>Welcome to my website.</p>
</main>
</body>
</html>
```

Mahirap basahin dahil walang consistent indentation.

### Good Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>My Website</title>
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <main>
        <p>Welcome to my website.</p>
    </main>

</body>

</html>
```

Mas madaling makita ang parent at child relationships ng elements.

Common practice ang paggamit ng 2 o 4 spaces. Ang importante ay consistent ka sa buong project.

## 3. Gumamit ng Descriptive Names

Sa HTML, mahalagang malinaw ang names ng `id`, `class`, at custom attributes.

### Bad Example

```html
<div id="x1">
    <p class="a">Welcome</p>
</div>
```

### Good Example

```html
<div id="user-profile">
    <p class="profile-description">
        Welcome to your profile.
    </p>
</div>
```

Mas madaling maintindihan ang purpose ng elements.

Best practices:

- Gumamit ng meaningful names.
- Iwasan ang random letters at numbers.
- Gumamit ng consistent naming style.
- Iwasan ang names na nakatali lamang sa visual appearance kung hindi naman iyon ang purpose.

## 4. Gumamit ng Semantic Elements

Mas magandang gumamit ng semantic elements kaysa generic containers kung angkop ang semantic element sa purpose.

### Less Semantic

```html
<div class="header">
    <h1>My Website</h1>
</div>

<div class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div class="main-content">
    <p>Welcome to my website.</p>
</div>
```

### More Semantic

```html
<header>
    <h1>My Website</h1>
</header>

<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <p>Welcome to my website.</p>
</main>
```

Mas malinaw ang meaning at purpose ng structure.

Hindi naman kailangang alisin lahat ng `<div>`. Useful pa rin ito kapag kailangan mo ng generic container.

## 5. Avoid Unnecessary Elements

Huwag magdagdag ng HTML elements kung wala namang purpose.

### Unnecessary Nesting

```html
<div>
    <div>
        <div>
            <p>Hello World</p>
        </div>
    </div>
</div>
```

Kung walang specific purpose ang nested containers, puwede itong gawing simpler.

```html
<p>Hello World</p>
```

Mas simple ang code at mas madaling i-maintain.

## 6. Separate HTML, CSS, and JavaScript

Magandang practice na i-organize ang HTML, CSS, at JavaScript sa separate files kapag lumalaki na ang project.

Example project structure:

```text
my-website/
│
├── index.html
│
├── about.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── logo.png
```

Sa HTML:

```html
<head>
    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <h1>My Website</h1>

    <script src="js/script.js" defer></script>
</body>
```

Benefits:

- Mas organized ang files.
- Mas madaling mag-maintain ng code.
- Mas madaling mag-reuse ng styles at scripts.
- Mas madaling magtrabaho sa larger projects.

Para sa maliliit na examples at demos, acceptable pa rin ang inline CSS o JavaScript kung appropriate.

## 7. Gumamit ng Comments Wisely

Ang HTML comments ay ginagamit para magdagdag ng notes sa source code.

Syntax:

```html
<!-- This is an HTML comment -->
```

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<!-- Main page content starts here -->

<main>
    <p>Welcome to my website.</p>
</main>
```

Best practices:

- Mag-comment kapag may explanation na kailangan.
- Gumamit ng comments para sa important sections kung helpful.
- Iwasan ang comments na inuulit lang ang obvious na code.
- Huwag mag-store ng passwords o sensitive information sa comments.

Tandaan: Visible ang comments sa page source.

## 8. Use Proper Attributes

Gumamit lamang ng attributes na relevant sa element.

Example:

```html
<input
    type="email"
    id="email"
    name="email"
    placeholder="Enter your email"
    required>
```

Iwasan ang paglalagay ng unrelated o unnecessary attributes.

Siguraduhin ding tama ang values ng attributes.

## 9. Avoid Deprecated Elements

Ang deprecated elements ay mga HTML features na hindi na recommended gamitin dahil may mas modern at appropriate alternatives.

Examples:

| Old Element | Better Alternative |
|---|---|
| `<font>` | CSS `font-family`, `font-size`, `color` |
| `<center>` | CSS `text-align` |
| `<marquee>` | CSS animations, kung appropriate |
| `<big>` | CSS `font-size` |

Old approach:

```html
<font color="red">Hello World</font>
```

Modern approach:

```html
<p class="highlight">Hello World</p>
```

CSS:

```css
.highlight {
    color: red;
}
```

Mas magandang gamitin ang modern HTML at CSS practices.

## 10. Use a Consistent Coding Style

Dapat consistent ang coding style sa buong project.

Examples ng consistency:

- Consistent indentation.
- Consistent naming conventions.
- Consistent quotation marks.
- Consistent line breaks.
- Consistent file organization.

Example:

```html
<img
    src="profile.jpg"
    alt="User profile photo"
    width="200"
    height="200">
```

Mas readable ito kaysa paghaluin ang iba't ibang formatting styles sa bawat section.

## 11. Complete Clean HTML Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0">

    <title>My Portfolio</title>

    <link rel="stylesheet" href="css/style.css">
</head>

<body>

    <header class="site-header">

        <h1>My Portfolio</h1>

        <nav aria-label="Main navigation">
            <a href="/">Home</a>
            <a href="/projects.html">Projects</a>
            <a href="/contact.html">Contact</a>
        </nav>

    </header>

    <main>

        <section class="introduction">

            <h2>About Me</h2>

            <p>
                Welcome to my personal portfolio website.
            </p>

        </section>

        <section class="projects">

            <h2>My Projects</h2>

            <article class="project-card">

                <h3>HTML Learning Roadmap</h3>

                <p>
                    A structured roadmap for learning HTML.
                </p>

                <a href="/html-roadmap.html">
                    View Project
                </a>

            </article>

        </section>

    </main>

    <footer class="site-footer">

        <p>Copyright 2026 My Portfolio.</p>

    </footer>

    <script src="js/script.js" defer></script>

</body>

</html>
```

**Key Takeaways:**

- Gumamit ng consistent indentation.
- Gumamit ng descriptive `id` at `class` names.
- Piliin ang semantic elements kung appropriate.
- Iwasan ang unnecessary nesting.
- I-organize ang HTML, CSS, at JavaScript files.
- Gumamit ng comments kapag may tunay na purpose.
- Iwasan ang deprecated elements.
- Panatilihing consistent ang coding style.

---

# Lesson 45 – Common HTML Mistakes

## 1. Missing Closing Tags

Isa sa common mistakes ng beginners ang pagkalimot sa closing tags.

Example:

```html
<p>This is a paragraph.
<h1>Welcome</h1>
```

Mas maayos:

```html
<p>This is a paragraph.</p>

<h1>Welcome</h1>
```

May HTML elements na void elements at walang closing tag, tulad ng:

- `<img>`
- `<br>`
- `<hr>`
- `<input>`
- `<meta>`
- `<link>`

Huwag magdagdag ng unnecessary closing tags sa void elements.

## 2. Incorrect Nesting of Elements

Dapat tama ang pagkakasunod-sunod ng opening at closing tags.

Wrong:

```html
<p>
    <strong>Important text
</p>
    </strong>
```

Correct:

```html
<p>
    <strong>Important text</strong>
</p>
```

Ang tamang nesting ay mahalaga para sa predictable na document structure.

## 3. Using Div for Everything

Common mistake ang paggamit ng `<div>` sa lahat ng sections.

Example:

```html
<div class="header">Header</div>
<div class="nav">Navigation</div>
<div class="main">Main Content</div>
<div class="footer">Footer</div>
```

Mas appropriate kung semantic elements ang gagamitin:

```html
<header>Header</header>

<nav aria-label="Main navigation">
    Navigation
</nav>

<main>Main Content</main>

<footer>Footer</footer>
```

Gamitin ang `<div>` kapag kailangan ng generic container at walang mas angkop na semantic element.

## 4. Missing Alt Attribute

Ang images ay dapat may appropriate `alt` attribute.

Wrong:

```html
<img src="cat.jpg">
```

Correct:

```html
<img src="cat.jpg" alt="A cat sitting on a chair">
```

Kung decorative image:

```html
<img src="decoration.png" alt="">
```

Tandaan na dapat appropriate ang alt text sa purpose ng image.

## 5. Using Wrong Heading Levels

Huwag gumamit ng headings dahil lang sa laki ng text.

Wrong:

```html
<h1>Website Title</h1>

<h4>About Us</h4>

<h2>Our Services</h2>
```

Mas logical:

```html
<h1>Website Title</h1>

<h2>About Us</h2>

<h2>Our Services</h2>
```

Kung may subsection ang `Our Services`, puwedeng gumamit ng `<h3>`.

## 6. Missing Lang Attribute

Ang `lang` attribute ay tumutukoy sa pangunahing language ng document.

Wrong:

```html
<html>
```

Better:

```html
<html lang="en">
```

Para sa Filipino content:

```html
<html lang="fil">
```

Nakakatulong ito sa screen readers at language processing tools.

## 7. Duplicate IDs

Ang `id` ay dapat unique sa loob ng isang HTML document.

Wrong:

```html
<div id="profile">User 1</div>

<div id="profile">User 2</div>
```

Correct:

```html
<div id="profile-1">User 1</div>

<div id="profile-2">User 2</div>
```

Puwedeng magamit ang parehong class name sa maraming elements, pero dapat unique ang ID.

## 8. Missing Form Labels

Dapat may proper labels ang form controls.

Wrong:

```html
<input type="text" placeholder="Enter your name">
```

Better:

```html
<label for="name">Full Name</label>

<input
    type="text"
    id="name"
    name="name"
    placeholder="Enter your name">
```

Hindi sapat ang placeholder bilang replacement ng proper label.

## 9. Using the Wrong Input Type

Piliin ang input type na angkop sa data na hinihingi.

Example ng incorrect approach:

```html
<input type="text" name="email">
```

Better:

```html
<input type="email" name="email">
```

Other useful input types:

| Input Type | Purpose |
|---|---|
| `text` | General text |
| `email` | Email address |
| `password` | Password entry |
| `number` | Numeric input |
| `date` | Date selection |
| `tel` | Telephone number |
| `url` | Web address |
| `checkbox` | Multiple independent selections |
| `radio` | One selection from a group |

Ang tamang input type ay nagbibigay ng better browser behavior at built-in validation.

## 10. Using Placeholder as a Label

Wrong:

```html
<input
    type="email"
    placeholder="Email Address">
```

Better:

```html
<label for="email">Email Address</label>

<input
    type="email"
    id="email"
    name="email"
    placeholder="name@example.com">
```

Ang label ay nagbibigay ng persistent identification sa form field. Ang placeholder ay additional hint lamang.

## 11. Missing Button Type

Sa loob ng forms, ang `<button>` ay may default na submit behavior kapag walang ibang type na tinukoy.

Example:

```html
<form>

    <button>Click Me</button>

</form>
```

Kung ang button ay hindi intended para mag-submit ng form, tukuyin ang type:

```html
<button type="button">Open Menu</button>
```

Common button types:

| Type | Purpose |
|---|---|
| `submit` | Submits the form |
| `button` | General button with no automatic form submission |
| `reset` | Resets form controls to their initial values |

## 12. Using Deprecated HTML Elements

Iwasan ang paggamit ng outdated HTML elements tulad ng:

```html
<center>Centered Text</center>

<font color="red">Red Text</font>
```

Gumamit ng CSS para sa presentation:

```html
<p class="centered-text">Centered Text</p>
```

```css
.centered-text {
    text-align: center;
}
```

## 13. Forgetting the Viewport Meta Tag

Kapag walang viewport meta tag, maaaring hindi maayos ang initial display ng webpage sa mobile devices.

Recommended:

```html
<meta
    name="viewport"
    content="width=device-width, initial-scale=1.0">
```

Tandaan: Kailangan pa rin ng responsive CSS para sa proper mobile layout.

## 14. Incorrect Link Usage

Ang `<a>` element ay para sa navigation papunta sa ibang location o resource.

Wrong:

```html
<a>Click Here</a>
```

Walang `href`, kaya hindi ito normal na navigable link.

Correct:

```html
<a href="about.html">About Us</a>
```

Kung action ang kailangan, tulad ng pagbukas ng menu o pag-submit ng form, mas appropriate ang `<button>`.

## 15. Opening Links in a New Tab Without Proper Consideration

Puwedeng gumamit ng `target="_blank"` para magbukas ng link sa bagong tab.

```html
<a
    href="https://example.com"
    target="_blank"
    rel="noopener">
    Visit Example
</a>
```

Ang `noopener` ay tumutulong pigilan ang bagong page na magkaroon ng access sa opening page sa pamamagitan ng `window.opener`.

Sa modern browsers, karaniwang may implicit `noopener` behavior na ang `target="_blank"`, pero explicit na paggamit nito ay maaari pa ring makatulong sa clarity at compatibility.

Huwag magbukas ng links sa bagong tab nang walang magandang dahilan dahil maaaring makaapekto ito sa user experience.

## 16. Using ARIA Unnecessarily

Hindi kailangang lagyan ng ARIA ang lahat ng HTML elements.

Unnecessary:

```html
<button role="button">
    Submit
</button>
```

Better:

```html
<button type="submit">
    Submit
</button>
```

May built-in button semantics na ang `<button>`, kaya hindi na kailangan ang redundant role.

## 17. Putting Sensitive Information in HTML

Huwag mag-store ng confidential information sa HTML attributes o comments.

Example ng unsafe practice:

```html
<div data-password="mysecretpassword">
    User Profile
</div>
```

Ang HTML source ay accessible sa browser users.

Huwag maglagay ng:

- Passwords
- Private API keys
- Authentication tokens
- Confidential user information

Ang client-side HTML ay hindi secure storage.

## 18. Not Validating HTML

Minsan gumagana ang webpage kahit may HTML errors.

Pero hindi ibig sabihin na tama na ang code.

Gumamit ng validator:

https://validator.w3.org/

Regular na i-check ang HTML para makita ang syntax at conformance problems.

## 19. Not Testing Across Browsers and Devices

Huwag ipagpalagay na pare-pareho ang experience ng lahat ng users.

Mahalagang i-check ang webpage sa:

- Desktop browsers.
- Mobile browsers.
- Different screen sizes.
- Keyboard navigation.
- Screen readers, kung available.

Ang testing ay tumutulong makahanap ng usability at compatibility issues na hindi agad nakikita sa code editor.

## 20. Common HTML Mistakes Summary

| Common Mistake | Better Practice |
|---|---|
| Missing closing tags | Close elements properly |
| Incorrect nesting | Follow valid element nesting rules |
| Using div for everything | Use semantic elements when appropriate |
| Missing alt attributes | Add appropriate alt text |
| Wrong heading hierarchy | Use logical heading levels |
| Missing lang attribute | Set the document language |
| Duplicate IDs | Use unique IDs |
| Missing form labels | Associate labels with inputs |
| Wrong input type | Choose the appropriate input type |
| Placeholder as label | Use proper `<label>` elements |
| Missing button type | Specify button behavior |
| Deprecated elements | Use modern HTML and CSS |
| Missing viewport | Add the viewport meta tag |
| Incorrect links | Use valid destinations |
| Unnecessary ARIA | Prefer native HTML semantics |
| Sensitive data in HTML | Keep confidential data out of client-side code |
| No validation | Use an HTML validator |
| No browser testing | Test across devices and browsers |

**Key Takeaways:**

- Iwasan ang common syntax at structure mistakes.
- Gumamit ng appropriate semantic elements.
- Panatilihing unique ang IDs.
- Gumamit ng proper labels at input types.
- Huwag gamitin ang placeholder bilang replacement ng label.
- Iwasan ang deprecated elements at unnecessary ARIA.
- Huwag mag-store ng sensitive data sa HTML.
- I-validate at i-test ang website regularly.

---

# Phase 9 – Final Review

Congratulations! Natapos mo na ang Phase 9 – Professional HTML Practices.

Sa phase na ito, natutunan mo kung paano gumawa ng HTML code na mas professional, organized, accessible, at maintainable.

Hindi lang tayo nag-focus sa kung paano gumagana ang HTML. Inaral din natin kung paano panatilihin ang quality ng code habang lumalaki ang website project.

## Lessons Completed

- [x] Lesson 41 – HTML Validation (W3C)
- [x] Lesson 42 – Accessibility Best Practices
- [x] Lesson 43 – SEO-Friendly HTML Structure
- [x] Lesson 44 – Clean and Maintainable HTML
- [x] Lesson 45 – Common HTML Mistakes

## Skills Learned

Pagkatapos ng phase na ito, dapat familiar ka na sa:

- Pag-validate ng HTML gamit ang W3C Validator.
- Pag-unawa sa HTML errors at warnings.
- Pagsunod sa accessibility best practices.
- Paggamit ng semantic HTML.
- Pagbuo ng accessible forms at navigation.
- Pag-apply ng SEO-friendly HTML structure.
- Paggamit ng descriptive titles, links, at image alt text.
- Pagsulat ng clean at readable HTML.
- Pag-organize ng HTML project files.
- Pag-iwas sa common HTML mistakes.
- Pag-test ng HTML across browsers at devices.

## Professional HTML Checklist

- [ ] Valid at organized ang HTML document.
- [ ] May tamang document structure.
- [ ] May appropriate `lang` attribute.
- [ ] Gumagamit ng semantic HTML elements.
- [ ] May descriptive page title.
- [ ] May appropriate meta description.
- [ ] May proper heading hierarchy.
- [ ] May appropriate alt text ang images.
- [ ] May labels ang form controls.
- [ ] Accessible ang interactive elements.
- [ ] Consistent ang indentation at naming conventions.
- [ ] Walang unnecessary deprecated elements.
- [ ] Walang duplicate IDs.
- [ ] Walang sensitive information sa HTML source.
- [ ] Na-validate at na-test ang webpage.

## Final Reminder

Ang pagiging professional web developer ay hindi lang tungkol sa dami ng HTML tags na alam mo.

Mas mahalaga na naiintindihan mo ang purpose ng bawat element, alam mo kung kailan ito gagamitin, at kaya mong gumawa ng code na madaling maintindihan, gamitin, at i-maintain.

**End of Phase 9 – Professional HTML Practices.**