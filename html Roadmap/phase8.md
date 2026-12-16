# Phase 8 – Advanced HTML

**Folder:** `08-advanced-html`




Hindi ibig sabihin na advanced HTML ay kailangan nang gumamit ng JavaScript o CSS. Maraming useful features ang HTML mismo na puwedeng gamitin para gumawa ng mas organized at user-friendly na web pages.

## Lessons

1. [Lesson 36 – HTML Data Attributes](#lesson-36--html-data-attributes)
2. [Lesson 37 – Meta Tags](#lesson-37--meta-tags)
3. [Lesson 38 – HTML Accessibility (ARIA Basics)](#lesson-38--html-accessibility-aria-basics)
4. [Lesson 39 – HTML SEO Fundamentals](#lesson-39--html-seo-fundamentals)
5. [Lesson 40 – Iframe, Details and Summary](#lesson-40--iframe-details-and-summary)

---

# Lesson 36 – HTML Data Attributes

## 1. Ano ang Data Attributes?

Ang **HTML Data Attributes** ay ginagamit para mag-store ng custom information o additional data sa isang HTML element.

Gumagamit ito ng `data-*` attribute, kung saan ang `*` ay puwedeng palitan ng pangalan na ikaw ang pipili.

Useful ito kapag gusto mong mag-attach ng extra information sa isang element na puwedeng basahin ng JavaScript.

### Basic Syntax

```html
<element data-name="value">Content</element>
```

Halimbawa:

```html
<div data-user-id="101">
    Karl
</div>
```

Sa example na ito:

- `data-user-id` – custom data attribute.
- `101` – value na naka-store sa attribute.
- `div` – HTML element na may attached data.

## 2. Rules sa Paggamit ng Data Attributes

May ilang important rules kapag gumagamit ng data attributes:

- Dapat magsimula sa `data-`.
- Puwedeng gumamit ng lowercase letters.
- Puwedeng gumamit ng hyphens para paghiwalayin ang words.
- Puwedeng mag-store ng text, numbers, at iba pang string values.
- Hindi dapat gamitin bilang replacement ng semantic HTML attributes.

Examples:

```html
<div data-product-id="5001"></div>

<button data-action="submit">Submit</button>

<p data-category="technology">Technology</p>

<article data-author="John" data-status="published">
    Article content
</article>
```

## 3. Accessing Data Attributes Using JavaScript

Puwedeng basahin ang data attributes gamit ang JavaScript.

Halimbawa:

```html
<button id="myButton" data-message="Hello World">
    Click Me
</button>

<script>
    const button = document.getElementById("myButton");

    console.log(button.dataset.message);
</script>
```

Output:

```text
Hello World
```

Ang `dataset` ay JavaScript property na nagbibigay ng access sa lahat ng `data-*` attributes ng isang element.

### Paano kino-convert ang Attribute Names?

Kapag gumagamit ng `dataset`, ang hyphenated attribute name ay nagiging camelCase.

| HTML Attribute | JavaScript Dataset |
|---|---|
| `data-user-id` | `dataset.userId` |
| `data-product-name` | `dataset.productName` |
| `data-status` | `dataset.status` |
| `data-user-role` | `dataset.userRole` |

Example:

```html
<div
    id="profile"
    data-user-id="25"
    data-user-name="Karl"
    data-user-role="admin">
</div>

<script>
    const profile = document.getElementById("profile");

    console.log(profile.dataset.userId);
    console.log(profile.dataset.userName);
    console.log(profile.dataset.userRole);
</script>
```

## 4. Updating Data Attributes

Puwede ring baguhin ang value ng data attributes gamit ang JavaScript.

```html
<button id="statusButton" data-status="inactive">
    Change Status
</button>

<script>
    const button = document.getElementById("statusButton");

    button.dataset.status = "active";

    console.log(button.dataset.status);
</script>
```

Ang bagong value ng `data-status` ay magiging `active`.

## 5. Importanteng Tandaan

Ang data attributes ay para sa custom data lamang.

Huwag mag-store ng sensitive information tulad ng:

- Passwords
- Authentication tokens
- Private user information
- Confidential data

Tandaan na visible sa browser ang HTML attributes at madaling mabasa ng users.

**Key Takeaways:**

- Ang `data-*` ay ginagamit para mag-store ng custom information.
- Ginagamit ang `dataset` sa JavaScript para basahin o baguhin ang values.
- Hindi automatic na nagdadagdag ng functionality ang data attributes.
- Hindi ito dapat gamitin para mag-store ng sensitive information.

---

# Lesson 37 – Meta Tags

## 1. Ano ang Meta Tags?

Ang **Meta Tags** ay HTML elements na nagbibigay ng metadata o information tungkol sa isang webpage.

Hindi karaniwang nakikita ng visitors ang meta tags sa mismong page. Nasa loob sila ng `<head>` section ng HTML document.

Ginagamit ang meta tags para magbigay ng information sa:

- Web browsers
- Search engines
- Social media platforms
- Other web services

### Basic Structure

```html
<head>
    <meta name="description" content="Learn HTML step by step.">
</head>
```

## 2. Character Encoding

Ang character encoding ay tumutukoy sa paraan ng pag-represent ng characters sa isang webpage.

Ang commonly recommended encoding ay UTF-8.

```html
<meta charset="UTF-8">
```

Bakit importante ito?

Para ma-display nang tama ang iba't ibang characters tulad ng:

- English letters
- Numbers
- Special symbols
- Filipino characters
- Characters mula sa ibang languages

Mas magandang ilagay ito malapit sa simula ng `<head>` section.

## 3. Viewport Meta Tag

Ginagamit ang viewport meta tag para maayos ang display ng webpage sa iba't ibang screen sizes, lalo na sa mobile devices.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Explanation:

- `width=device-width` – itinutugma ang width ng webpage sa width ng device.
- `initial-scale=1.0` – nagtatakda ng initial zoom level na 100%.

Importanteng tandaan: Hindi nito automatic na ginagawang responsive ang buong website. Kailangan pa rin ng appropriate CSS para sa responsive layout.

## 4. Meta Description

Ang meta description ay maikling summary ng content ng webpage.

```html
<meta
    name="description"
    content="Learn HTML fundamentals, semantic elements, forms, and advanced HTML features.">
```

Mahalaga ito dahil maaaring gamitin ng search engines ang description bilang snippet sa search results.

Best practices:

- Gumamit ng accurate description.
- I-describe ang actual content ng page.
- Gumamit ng natural na language.
- Iwasan ang keyword stuffing.
- Gumawa ng unique description para sa bawat importanteng page.

Hindi guaranteed na ang meta description ang ipapakita ng search engine sa search results.

## 5. Meta Keywords

Example:

```html
<meta name="keywords" content="HTML, CSS, JavaScript, Web Development">
```

Historically, ginagamit ito para magbigay ng keywords tungkol sa webpage.

Pero hindi na ginagamit ng Google ang `meta keywords` bilang ranking factor. Kaya hindi ito kailangang idagdag para lang sa SEO.

## 6. Author Meta Tag

Puwedeng gamitin ang author meta tag para tukuyin kung sino ang gumawa ng page.

```html
<meta name="author" content="Karl">
```

## 7. Robots Meta Tag

Ang robots meta tag ay nagbibigay ng instructions sa search engine crawlers tungkol sa pag-index at pag-follow ng links sa isang page.

```html
<meta name="robots" content="index, follow">
```

Common values:

| Value | Meaning |
|---|---|
| `index` | Pinapayagan ang page na ma-index. |
| `noindex` | Hinihiling sa search engines na huwag i-index ang page. |
| `follow` | Pinapayagan ang crawler na sundan ang links. |
| `nofollow` | Hinihiling na huwag sundan ang links sa page. |

Important: Ang `noindex` ay hindi security feature. Hindi nito pinoprotektahan ang private content.

## 8. Complete Meta Tags Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta
        name="description"
        content="A beginner-friendly guide to learning HTML.">

    <meta name="author" content="Karl">

    <title>HTML Learning Guide</title>
</head>
<body>

    <h1>Welcome to HTML Learning Guide</h1>

    <p>Learn HTML step by step.</p>

</body>
</html>
```

**Key Takeaways:**

- Ang meta tags ay nagbibigay ng additional information tungkol sa webpage.
- Kadalasan ay nasa loob ng `<head>`.
- Ang `charset` ay para sa character encoding.
- Ang `viewport` ay important para sa mobile display.
- Ang `description` ay nagbibigay ng summary ng page.
- Ang robots meta tag ay nagbibigay ng indexing instructions.

---

# Lesson 38 – HTML Accessibility (ARIA Basics)

## 1. Ano ang Web Accessibility?

Ang **Web Accessibility** ay ang practice ng paggawa ng websites na magagamit ng iba't ibang tao, kabilang ang mga taong may disabilities.

Dapat madaling maintindihan at magamit ang website kahit gumagamit ang visitor ng assistive technologies tulad ng screen readers.

Examples ng accessibility considerations:

- Users na may visual impairments.
- Users na gumagamit ng keyboard navigation.
- Users na may hearing impairments.
- Users na gumagamit ng screen readers.
- Users na may motor o cognitive disabilities.

Hindi lang ito tungkol sa paggamit ng ARIA. Kasama rin dito ang tamang HTML structure at accessible content.

## 2. Ano ang ARIA?

Ang **ARIA** ay nangangahulugang Accessible Rich Internet Applications.

Nagbibigay ito ng additional information tungkol sa role, state, at properties ng HTML elements para mas maintindihan ng assistive technologies.

Ginagamit ang ARIA kapag hindi sapat ang native HTML semantics para maipaliwanag ang functionality ng isang custom interface.

### Important Rule

**Prefer native HTML elements whenever possible.**

Halimbawa, kung kailangan mo ng button, gamitin ang `<button>` sa halip na gawing clickable ang isang `<div>`.

Mas accessible ito dahil built-in na ang keyboard behavior at button semantics.

## 3. aria-label

Ang `aria-label` ay nagbibigay ng accessible name sa isang element.

Halimbawa:

```html
<button aria-label="Close menu">
    X
</button>
```

Ang nakikitang content ng button ay `X`, pero ang accessible name nito ay `Close menu`.

Useful ito para sa icon-only buttons na walang descriptive text.

## 4. aria-labelledby

Ginagamit ang `aria-labelledby` para tukuyin ang ibang HTML element na magsisilbing label ng isang element.

```html
<h2 id="profile-title">User Profile</h2>

<section aria-labelledby="profile-title">
    <p>Welcome to your profile.</p>
</section>
```

Dito, ang `profile-title` ang nagbibigay ng accessible label sa section.

## 5. aria-describedby

Ginagamit ang `aria-describedby` para ikonekta ang isang element sa additional descriptive information.

```html
<label for="password">Password</label>

<input
    type="password"
    id="password"
    aria-describedby="password-help">

<p id="password-help">
    Your password must contain at least 8 characters.
</p>
```

Mas madaling maintindihan ng assistive technologies ang additional instructions na connected sa input.

## 6. ARIA Roles

Ang `role` attribute ay ginagamit para tukuyin ang semantic role ng isang element.

Example:

```html
<div role="alert">
    Your changes have been saved.
</div>
```

Ang `alert` role ay nagpapahiwatig na importanteng message ito na dapat ma-announce ng assistive technology.

Pero kung may native HTML element na angkop sa purpose, mas piliin iyon.

Halimbawa:

```html
<main>
    <h1>Dashboard</h1>
</main>
```

Mas mainam ito kaysa:

```html
<div role="main">
    <h1>Dashboard</h1>
</div>
```

Dahil mayroon nang native `<main>` element.

## 7. aria-hidden

Ang `aria-hidden="true"` ay ginagamit para itago ang isang element mula sa accessibility tree.

```html
<span aria-hidden="true">★</span>
```

Useful ito para sa decorative icons na hindi kailangang basahin ng screen reader.

Mag-ingat sa paggamit nito. Huwag itong ilagay sa important content o interactive elements na kailangan ng users.

## 8. Accessible Form Example

```html
<form>

    <div>
        <label for="username">Username</label>

        <input
            type="text"
            id="username"
            name="username"
            aria-describedby="username-help">

        <p id="username-help">
            Enter your preferred username.
        </p>
    </div>

    <div>
        <label for="email">Email Address</label>

        <input
            type="email"
            id="email"
            name="email"
            required>
    </div>

    <button type="submit">Register</button>

</form>
```

Sa example na ito:

- May proper labels ang form fields.
- May description ang username field.
- Gumagamit ng tamang input type.
- May native `required` attribute ang email field.

## 9. Accessibility Best Practices

1. Gumamit ng semantic HTML elements.
2. Lagyan ng descriptive `alt` text ang meaningful images.
3. Gumamit ng proper labels sa form fields.
4. Siguraduhing puwedeng gamitin ang website gamit ang keyboard.
5. Gumamit ng headings sa logical order.
6. Iwasan ang unnecessary ARIA attributes.
7. Huwag gumamit ng ARIA para lang ayusin ang maling HTML structure.
8. Tiyaking may malinaw na accessible name ang interactive controls.

**Key Takeaways:**

- Ang accessibility ay para mas maraming tao ang makagamit ng website.
- Ang ARIA ay nagbibigay ng additional semantic information.
- Ang `aria-label` ay nagbibigay ng accessible name.
- Ang `aria-labelledby` ay kumukuha ng label mula sa ibang element.
- Ang `aria-describedby` ay nagkokonekta ng additional description.
- Ang native HTML ay dapat ang unang piliin bago gumamit ng ARIA.

---

# Lesson 39 – HTML SEO Fundamentals

## 1. Ano ang SEO?

Ang **SEO** ay nangangahulugang Search Engine Optimization.

Ito ang process ng pag-improve ng website para mas madaling ma-discover at maintindihan ng search engines.

Examples ng search engines:

- Google
- Bing
- DuckDuckGo

Hindi lang HTML ang nakakaapekto sa SEO. Mayroon ding content quality, website performance, links, mobile usability, at iba pang factors.

Pero malaking tulong ang proper HTML structure para maintindihan ng search engines ang content ng page.

## 2. Proper Page Title

Ang `<title>` element ay nagtatakda ng title ng webpage.

```html
<head>
    <title>HTML Tutorial for Beginners</title>
</head>
```

Makikita ito sa browser tab at maaari ring gamitin sa search results.

Best practices:

- Gumawa ng descriptive title.
- Dapat related sa content ng page.
- Iwasan ang generic titles tulad ng `Home Page`.
- Gumamit ng unique title para sa bawat importanteng page.

## 3. Proper Heading Structure

Gumamit ng headings para ma-organize ang content.

```html
<h1>HTML Tutorial</h1>

<h2>HTML Fundamentals</h2>

<h3>HTML Elements</h3>

<h3>HTML Attributes</h3>

<h2>Advanced HTML</h2>

<h3>HTML Accessibility</h3>
```

Heading levels:

| Element | Purpose |
|---|---|
| `<h1>` | Main heading ng page |
| `<h2>` | Main section |
| `<h3>` | Subsection |
| `<h4>` | Smaller subsection |
| `<h5>` | Lower-level heading |
| `<h6>` | Lowest heading level |

Gumamit ng headings ayon sa hierarchy ng content, hindi dahil gusto mo lang ng mas malaking font.

## 4. Semantic HTML

Nakakatulong ang semantic HTML para maintindihan ang purpose ng bawat section ng webpage.

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about.html">About</a>
</nav>

<main>
    <article>
        <h2>What is HTML?</h2>
        <p>HTML is the standard markup language for web pages.</p>
    </article>
</main>

<footer>
    <p>Copyright 2026 My Website</p>
</footer>
```

Sa halip na gumamit ng maraming generic `<div>` elements, mas malinaw ang purpose ng content dahil sa semantic elements.

## 5. Image Alt Text

Ang `alt` attribute ay nagbibigay ng text alternative para sa images.

```html
<img
    src="html-logo.png"
    alt="HTML5 logo">
```

Benefits:

- Nakakatulong sa screen reader users.
- Nagbibigay ng context kapag hindi nag-load ang image.
- Tumutulong sa search engines na maintindihan ang image content.

Kung purely decorative ang image, puwedeng gumamit ng empty alt text:

```html
<img src="decorative-line.png" alt="">
```

Huwag maglagay ng keyword-filled alt text na hindi naman naglalarawan sa image.

## 6. Descriptive Links

Mas magandang gumamit ng descriptive link text kaysa generic na `Click here`.

Example:

```html
<a href="/html-tutorial.html">
    Read the HTML beginner tutorial
</a>
```

Ipinapakita nito kung ano ang makikita ng user kapag binuksan ang link.

## 7. Meta Description

Example:

```html
<meta
    name="description"
    content="Learn HTML from basic elements to advanced topics with practical explanations.">
```

Ang meta description ay maaaring gamitin bilang search result snippet.

Dapat accurate at relevant ito sa page content.

## 8. Canonical Link

Ang canonical link ay ginagamit para tukuyin ang preferred URL ng isang webpage kapag may multiple URLs na may pareho o halos parehong content.

Example:

```html
<link
    rel="canonical"
    href="https://example.com/html-tutorial">
```

Nakakatulong ito para maipaalam sa search engines kung aling URL ang preferred version.

Gamitin lamang ang tamang canonical URL. Huwag basta maglagay ng URL na hindi naman tumutukoy sa parehong content.

## 9. Complete SEO-Friendly HTML Example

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
        content="Learn HTML fundamentals, semantic elements, and advanced HTML features.">

    <title>HTML Tutorial for Beginners</title>

    <link
        rel="canonical"
        href="https://example.com/html-tutorial">
</head>

<body>

    <header>
        <h1>HTML Tutorial for Beginners</h1>

        <nav aria-label="Main navigation">
            <a href="/">Home</a>
            <a href="/tutorials.html">Tutorials</a>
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

            <img
                src="html-logo.png"
                alt="HTML5 logo">

            <h2>Why Learn HTML?</h2>

            <p>
                HTML provides the structure and meaning
                of content on the web.
            </p>
        </article>

    </main>

    <footer>
        <p>Copyright 2026 HTML Tutorial</p>
    </footer>

</body>

</html>
```

## 10. Important SEO Reminders

Tandaan na hindi guaranteed ang mataas na search ranking kahit tama ang HTML structure.

Ang good SEO ay combination ng:

- Helpful at original content.
- Clear page structure.
- Descriptive titles.
- Useful meta descriptions.
- Accessible images.
- Descriptive links.
- Mobile-friendly layout.
- Good page performance.
- Proper URL structure.

**Key Takeaways:**

- Ang SEO ay tumutulong para mas madaling ma-discover ang website.
- Ang `<title>` ay mahalaga sa page identification.
- Ang headings ay tumutulong mag-organize ng content.
- Ang semantic HTML ay nagbibigay ng meaning sa page structure.
- Ang `alt` text ay nagbibigay ng image descriptions.
- Ang canonical link ay tumutulong mag-identify ng preferred URL.
- Walang HTML tag na makakapag-guarantee ng top search ranking.

---

# Lesson 40 – Iframe, Details and Summary

## 1. Ano ang Iframe?

Ang `<iframe>` ay nangangahulugang **Inline Frame**.

Ginagamit ito para mag-embed ng external webpage o supported content sa loob ng kasalukuyang webpage.

Common uses:

- Embedded videos
- Maps
- External documents
- Other web applications

### Basic Syntax

```html
<iframe src="https://example.com"></iframe>
```

Ang `src` attribute ang nagtatakda ng content na ilalagay sa iframe.

## 2. Iframe Attributes

May iba't ibang attributes na puwedeng gamitin sa iframe.

### src

Tinutukoy ang URL ng content na i-e-embed.

```html
<iframe src="https://example.com"></iframe>
```

### title

Nagbibigay ng descriptive title para sa iframe.

```html
<iframe
    src="https://example.com"
    title="Example Website">
</iframe>
```

Mahalaga ang `title` para sa accessibility.

### width and height

Tinutukoy ang dimensions ng iframe.

```html
<iframe
    src="https://example.com"
    title="Example Website"
    width="600"
    height="400">
</iframe>
```

### loading

Ginagamit para kontrolin kung kailan maglo-load ang iframe.

```html
<iframe
    src="https://example.com"
    title="Example Website"
    loading="lazy">
</iframe>
```

Ang `lazy` ay maaaring mag-delay ng loading hanggang malapit nang makita ng user ang iframe.

## 3. Iframe Example – Embedded Video

Example gamit ang YouTube embed URL:

```html
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="HTML Tutorial Video"
    loading="lazy"
    allowfullscreen>
</iframe>
```

Palitan ang `VIDEO_ID` ng actual video ID.

Importanteng tandaan:

- Gumamit ng official embed URL.
- Hindi lahat ng websites ay pumapayag na i-embed sila.
- Maaaring i-block ng browser security policies ang iframe content.
- Huwag mag-embed ng unknown o untrusted websites nang walang pag-iingat.

## 4. Iframe Security

Dahil puwedeng mag-load ang iframe ng external content, mahalagang maintindihan ang ilang security attributes.

### sandbox

Ang `sandbox` attribute ay naglalagay ng restrictions sa content ng iframe.

```html
<iframe
    src="https://example.com"
    title="Restricted Embedded Content"
    sandbox>
</iframe>
```

Puwedeng magdagdag ng specific permissions depende sa requirements ng embedded content.

Halimbawa:

```html
<iframe
    src="https://example.com"
    title="Embedded Application"
    sandbox="allow-scripts">
</iframe>
```

Mag-ingat sa pagdaragdag ng permissions dahil nababawasan ang restrictions ng sandbox.

### referrerpolicy

Kinokontrol nito kung anong referrer information ang ipapadala kapag naglo-load ang iframe.

```html
<iframe
    src="https://example.com"
    title="Example Website"
    referrerpolicy="strict-origin-when-cross-origin">
</iframe>
```

## 5. Ano ang Details Element?

Ang `<details>` element ay ginagamit para gumawa ng expandable at collapsible content.

Ibig sabihin, puwedeng itago o ipakita ng user ang isang section ng content.

Example:

```html
<details>
    <p>HTML stands for HyperText Markup Language.</p>
</details>
```

By default, collapsed ang content nito.

## 6. Ano ang Summary Element?

Ang `<summary>` element ay ginagamit bilang visible heading o label ng `<details>` element.

Ito ang clickable section na pinipindot ng user para ipakita o itago ang content.

Example:

```html
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML stands for HyperText Markup Language.
        It is used to structure content on webpages.
    </p>
</details>
```

Sa example na ito:

- `<details>` – container ng expandable content.
- `<summary>` – clickable label.
- `<p>` – content na ipapakita kapag binuksan ang details.

## 7. Open Attribute

Puwedeng gamitin ang `open` attribute para default na expanded ang details section.

```html
<details open>
    <summary>About HTML</summary>

    <p>
        HTML is the standard markup language
        for creating webpages.
    </p>
</details>
```

Kapag may `open` attribute, visible agad ang content pag-load ng page.

## 8. Multiple Details Elements

Puwedeng gumamit ng maraming `<details>` elements sa isang page.

```html
<h2>Frequently Asked Questions</h2>

<details>
    <summary>What is HTML?</summary>
    <p>HTML is a markup language used to structure webpages.</p>
</details>

<details>
    <summary>What is CSS?</summary>
    <p>CSS is used to style HTML elements.</p>
</details>

<details>
    <summary>What is JavaScript?</summary>
    <p>JavaScript adds interactivity to webpages.</p>
</details>
```

Useful ito para gumawa ng FAQ sections.

## 9. Name Attribute sa Details

Puwedeng gamitin ang `name` attribute para gumawa ng group ng related `<details>` elements.

Kapag pare-pareho ang `name` value ng mga elements, browser-supported behavior nito ang pagbubukas ng isa habang isinasara ang ibang nasa parehong group.

```html
<details name="faq">
    <summary>What is HTML?</summary>
    <p>HTML structures webpage content.</p>
</details>

<details name="faq">
    <summary>What is CSS?</summary>
    <p>CSS styles webpage content.</p>
</details>

<details name="faq">
    <summary>What is JavaScript?</summary>
    <p>JavaScript adds interactivity.</p>
</details>
```

## 10. Complete Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0">

    <title>Iframe, Details and Summary</title>
</head>

<body>

    <h1>HTML Advanced Elements</h1>

    <section>
        <h2>Embedded Website</h2>

        <iframe
            src="https://example.com"
            title="Example Website"
            width="600"
            height="400"
            loading="lazy">
        </iframe>
    </section>

    <section>
        <h2>Frequently Asked Questions</h2>

        <details>
            <summary>What is HTML?</summary>

            <p>
                HTML stands for HyperText Markup Language.
            </p>
        </details>

        <details>
            <summary>What is an iframe?</summary>

            <p>
                An iframe allows you to embed external
                content inside a webpage.
            </p>
        </details>

        <details>
            <summary>What is the details element?</summary>

            <p>
                The details element creates expandable
                and collapsible content.
            </p>
        </details>
    </section>

</body>

</html>
```

**Key Takeaways:**

- Ang `<iframe>` ay ginagamit para mag-embed ng external content.
- Ang `title` attribute ay mahalaga para sa iframe accessibility.
- Ang `loading="lazy"` ay makakatulong sa loading performance.
- Ang `sandbox` ay nagbibigay ng restrictions sa embedded content.
- Ang `<details>` ay container ng expandable content.
- Ang `<summary>` ay clickable label ng details section.
- Ang `open` attribute ay nagpapakita ng content by default.
- Ang `name` attribute ay puwedeng gamitin para gumawa ng exclusive group ng details elements.

---

# Phase 8 – Final Review

Congratulations! Natapos mo na ang Phase 8 – Advanced HTML.

Sa phase na ito, natutunan mo ang mga advanced HTML features na tumutulong para maging mas functional, accessible, at search-engine-friendly ang isang website.

## Lessons Completed

- [x] Lesson 36 – HTML Data Attributes
- [x] Lesson 37 – Meta Tags
- [x] Lesson 38 – HTML Accessibility (ARIA Basics)
- [x] Lesson 39 – HTML SEO Fundamentals
- [x] Lesson 40 – Iframe, Details and Summary

