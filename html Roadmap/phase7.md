# Phase 7 – Semantic HTML5



Ang semantic HTML ay tungkol sa paggamit ng HTML elements na may malinaw na meaning o purpose. Sa halip na gumamit ng generic elements para sa lahat ng parts ng webpage, gumagamit tayo ng specific elements na naglalarawan kung anong role ng bawat section.

Halimbawa, sa halip na gumamit ng `<div>` para sa lahat ng sections, maaari nating gamitin ang:
- `<header>` – Para sa introductory content o header ng isang section.
- `<nav>` – Para sa navigation links.
- `<main>` – Para sa primary content ng webpage.
- `<section>` – Para sa thematic grouping ng content.
- `<article>` – Para sa independent content.
- `<aside>` – Para sa supplementary content.
- `<footer>` – Para sa footer information.

By the end of this phase, maiintindihan mo kung paano gumawa ng mas organized at meaningful na HTML document structure.

---

## Table of Contents

- [Lesson 31 – What is Semantic HTML?](#lesson-31--what-is-semantic-html)
- [Lesson 32 – Header, Nav and Main](#lesson-32--header-nav-and-main)
- [Lesson 33 – Section and Article](#lesson-33--section-and-article)
- [Lesson 34 – Aside and Footer](#lesson-34--aside-and-footer)
- [Lesson 35 – Semantic vs Non-Semantic Elements](#lesson-35--semantic-vs-non-semantic-elements)

---

# Lesson 31 – What is Semantic HTML?

## 1. Understanding Semantic HTML

Ang word na **semantic** ay nangangahulugang may meaning o kahulugan.

Sa HTML, ang semantic elements ay mga elements na malinaw na nagsasabi kung anong purpose o role ng content na nasa loob nila.

Halimbawa:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome!</h2>
    <p>This is the main content of the website.</p>
</main>

<footer>
    <p>Copyright 2026 My Website</p>
</footer>
```

Sa example na ito, madaling maintindihan ang structure dahil bawat element ay may specific na purpose.

- `<header>` – Naglalaman ng introductory content.
- `<nav>` – Naglalaman ng navigation links.
- `<main>` – Naglalaman ng primary content.
- `<footer>` – Naglalaman ng footer information.

Hindi lang basta container ang mga elements na ito. May meaning ang bawat isa.

## 2. What are Non-Semantic Elements?

Ang non-semantic elements ay mga HTML elements na walang specific na meaning tungkol sa type ng content na nasa loob nila.

Ang dalawang pinaka-common na examples ay:

### A. `<div>`

Ang `<div>` ay generic block-level container.

Ginagamit ito para mag-group ng elements kapag walang mas appropriate na semantic element para sa purpose ng group.

Example:

```html
<div>
    <h1>My Website</h1>
    <p>Welcome to my website.</p>
</div>
```

Hindi sinasabi ng `<div>` kung header ba ito, article, navigation, o ibang type ng content.

### B. `<span>`

Ang `<span>` ay generic inline container.

Karaniwang ginagamit ito para mag-group o mag-style ng maliit na bahagi ng text o inline content.

Example:

```html
<p>
    Welcome to
    <span>My Website</span>.
</p>
```

Ang `<span>` ay walang sariling semantic meaning.

## 3. Why is Semantic HTML Important?

May ilang importanteng benefits ang paggamit ng semantic HTML.

### A. Better Accessibility

Nakakatulong ang semantic elements para mas maintindihan ng assistive technologies, tulad ng screen readers, ang structure at purpose ng webpage.

Halimbawa, mas madaling ma-identify ang navigation area kapag gumagamit ng `<nav>` kaysa sa generic `<div>` lamang.

### B. Better Code Organization

Mas madaling basahin ang HTML kapag descriptive ang element names.

Compare:

Non-semantic:

```html
<div>
    <div>
        <h1>My Website</h1>
    </div>

    <div>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </div>

    <div>
        <h2>Welcome</h2>
        <p>Welcome to my website.</p>
    </div>
</div>
```

Semantic:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>Welcome to my website.</p>
</main>
```

Mas madaling makita ang purpose ng bawat section sa semantic version.

### C. Easier Maintenance

Kapag malinaw ang structure ng HTML, mas madaling mag-edit, mag-update, at mag-maintain ng code.

### D. Better Document Structure

Nakakatulong ang semantic elements para magkaroon ng logical organization ang webpage.

### E. Helps Search Engines Understand Content

Nagbibigay ang semantic HTML ng additional context tungkol sa structure at purpose ng content.

Hindi nito ginagarantiyang magiging mataas ang search ranking ng website, pero nakakatulong ito para mas maunawaan ang document structure.

## 4. Common Semantic HTML5 Elements

Narito ang ilan sa mga importanteng semantic elements na dapat mong malaman:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content o header ng page o section. |
| `<nav>` | Major navigation links. |
| `<main>` | Primary content ng webpage. |
| `<section>` | Thematic grouping ng content. |
| `<article>` | Independent, self-contained content. |
| `<aside>` | Supplementary content. |
| `<footer>` | Footer information ng page o section. |
| `<figure>` | Self-contained content tulad ng image, diagram, o illustration. |
| `<figcaption>` | Caption ng isang figure. |
| `<details>` | Expandable content na maaaring buksan o isara. |
| `<summary>` | Visible heading o label ng `<details>`. |
| `<time>` | Represents a date, time, o duration. |

## 5. Semantic HTML Does Not Automatically Change Appearance

Importanteng maintindihan na ang semantic HTML ay tungkol sa meaning at structure, hindi sa visual design.

Halimbawa:

```html
<header>
    <h1>My Website</h1>
</header>
```

At:

```html
<div>
    <h1>My Website</h1>
</div>
```

Maaaring magkapareho ang appearance ng dalawang examples na ito kapag walang additional CSS.

Ang difference nila ay nasa meaning at semantic structure.

Ang CSS pa rin ang ginagamit para kontrolin ang:
- Colors
- Font sizes
- Spacing
- Borders
- Layout
- Backgrounds

### Key Takeaways

- Ang semantic HTML ay gumagamit ng meaningful HTML elements.
- Ang `<div>` at `<span>` ay non-semantic elements.
- Nakakatulong ang semantic HTML sa accessibility at code organization.
- Mas madaling maintindihan ang structure ng webpage.
- Ang semantic HTML ay hindi kapalit ng CSS.

---

# Lesson 32 – Header, Nav and Main

Sa lesson na ito, pag-aaralan natin ang tatlong importanteng semantic elements na karaniwang ginagamit sa main structure ng webpage.

- `<header>`
- `<nav>`
- `<main>`

## 1. The `<header>` Element

Ang `<header>` ay ginagamit para sa introductory content ng isang webpage o ng isang specific section.

Karaniwang nilalagay dito ang:
- Website logo
- Website title
- Introductory text
- Search form
- Navigation-related introductory content

Example:

```html
<header>
    <h1>My Website</h1>
    <p>Welcome to my personal website.</p>
</header>
```

Sa example, ang `<header>` ay naglalaman ng website title at introductory text.

### Can a Page Have Multiple Headers?

Yes.

Puwedeng magkaroon ng maraming `<header>` elements ang isang webpage.

Halimbawa, puwedeng may:
- Main website header.
- Header ng isang article.
- Header ng isang section.

Example:

```html
<header>
    <h1>My Blog</h1>
</header>

<main>
    <article>
        <header>
            <h2>Introduction to HTML</h2>
            <p>Published on December 16, 2026</p>
        </header>

        <p>HTML is the standard markup language for webpages.</p>
    </article>
</main>
```

Sa example:
- Ang first `<header>` ay para sa website.
- Ang second `<header>` ay para sa article.

Important: Hindi ibig sabihin na bawat webpage section ay kailangang may sariling header. Gamitin lamang ito kung may appropriate na introductory content.

## 2. The `<nav>` Element

Ang `<nav>` ay ginagamit para sa major navigation links ng isang website.

Karaniwang naglalaman ito ng links papunta sa importanteng pages o sections.

Examples:
- Home
- About
- Services
- Blog
- Contact

Example:

```html
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
    <a href="/services">Services</a>
    <a href="/contact">Contact</a>
</nav>
```

Puwede ring gumamit ng unordered list para mas organized ang navigation links.

```html
<nav>
    <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/about">About</a></li>
        <li><a href="/services">Services</a></li>
        <li><a href="/contact">Contact</a></li>
    </ul>
</nav>
```

### Why Use `<nav>`?

May ilang benefits ang paggamit nito:

- Malinaw na navigation area ang kinakatawan nito.
- Nakakatulong ito sa screen reader users.
- Mas madaling maintindihan ang structure ng website.
- Mas organized ang navigation code.

### Can a Website Have Multiple `<nav>` Elements?

Yes.

Puwedeng magkaroon ng multiple navigation sections kung may iba't ibang major navigation areas ang webpage.

Example:

```html
<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<nav aria-label="Account navigation">
    <a href="/profile">Profile</a>
    <a href="/settings">Settings</a>
</nav>
```

Ginamit ang `aria-label` para magkaroon ng distinct accessible names ang dalawang navigation areas.

Important: Hindi lahat ng group ng links ay kailangang nasa `<nav>`. Gamitin ito para sa major navigation blocks, hindi sa bawat random group ng links.

## 3. The `<main>` Element

Ang `<main>` ay ginagamit para sa primary content ng isang webpage.

Ito ang main information o content na unique at central sa purpose ng page.

Example:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome to My Website</h2>
    <p>This is the main content of the page.</p>
</main>
```

Sa example, ang content sa loob ng `<main>` ang pangunahing information ng webpage.

### Important Rules for `<main>`

- Karaniwang isang visible `<main>` element lamang ang ginagamit sa isang webpage.
- Hindi ito dapat ilagay sa loob ng `<header>`, `<footer>`, `<nav>`, `<article>`, `<aside>`, o `<section>`.
- Dapat nitong katawanin ang primary content ng page.
- Hindi dapat gamitin bilang generic container para sa lahat ng elements.

## 4. Complete Example Using Header, Nav and Main

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>
</head>
<body>

    <header>
        <h1>My Website</h1>
        <p>Your source for learning web development.</p>
    </header>

    <nav aria-label="Main navigation">
        <ul>
            <li><a href="/">Home</a></li>
            <li><a href="/about">About</a></li>
            <li><a href="/tutorials">Tutorials</a></li>
            <li><a href="/contact">Contact</a></li>
        </ul>
    </nav>

    <main>
        <h2>Welcome!</h2>

        <p>
            Learn HTML, CSS, and JavaScript
            through organized tutorials.
        </p>
    </main>

</body>
</html>
```

## 5. Difference Between Header, Nav and Main

| Element | Purpose |
|---|---|
| `<header>` | Introductory content o header information. |
| `<nav>` | Main navigation links. |
| `<main>` | Primary content ng webpage. |

### Key Takeaways

- Ang `<header>` ay para sa introductory content.
- Ang `<nav>` ay para sa major navigation links.
- Ang `<main>` ay para sa primary content ng webpage.
- Puwedeng magkaroon ng multiple headers at nav elements.
- Karaniwang isang visible main element lamang ang ginagamit sa isang webpage.

---

# Lesson 33 – Section and Article

Sa lesson na ito, pag-aaralan natin ang pagkakaiba at tamang paggamit ng `<section>` at `<article>`.

Pareho silang ginagamit para mag-organize ng content, pero magkaiba ang kanilang purpose.

## 1. The `<section>` Element

Ang `<section>` ay ginagamit para mag-group ng related content na may common theme o topic.

Karaniwang may heading ang isang section para malinaw kung tungkol saan ang content nito.

Example:

```html
<section>
    <h2>About Us</h2>

    <p>
        We provide tutorials about web development
        and programming.
    </p>
</section>
```

Sa example, ang section ay naglalaman ng information tungkol sa isang specific topic: About Us.

### Common Uses of `<section>`

- About section
- Services section
- Features section
- Contact information section
- FAQ section
- Product information section

Example:

```html
<main>

    <section>
        <h2>About Us</h2>
        <p>Learn more about our company.</p>
    </section>

    <section>
        <h2>Our Services</h2>
        <p>We offer web development services.</p>
    </section>

    <section>
        <h2>Contact Us</h2>
        <p>Send us your questions and inquiries.</p>
    </section>

</main>
```

Bawat section ay may sariling topic at heading.

## 2. The `<article>` Element

Ang `<article>` ay ginagamit para sa independent o self-contained content.

Ibig sabihin, ang content sa loob nito ay may sariling meaning at puwedeng maintindihan kahit ihiwalay sa ibang parts ng webpage.

Common examples:
- Blog posts
- News articles
- Forum posts
- Product reviews
- User comments
- Independent tutorials

Example:

```html
<article>
    <h2>Introduction to HTML</h2>

    <p>
        HTML is the standard markup language
        used to create webpages.
    </p>

    <p>
        It provides the structure of a webpage
        through different HTML elements.
    </p>
</article>
```

Ang article na ito ay may sariling topic at content.

## 3. Understanding the Difference

Ang pinakamadaling paraan para maintindihan ang difference:

**`<section>`**

Ginagamit para mag-group ng related content sa isang particular na topic.

**`<article>`**

Ginagamit para mag-represent ng independent content na puwedeng tumayo sa sarili nito.

Example:

```html
<main>

    <section>
        <h2>Latest Blog Posts</h2>

        <article>
            <h3>Learning HTML</h3>
            <p>HTML is used to structure webpages.</p>
        </article>

        <article>
            <h3>Learning CSS</h3>
            <p>CSS is used to style webpages.</p>
        </article>

        <article>
            <h3>Learning JavaScript</h3>
            <p>JavaScript adds interactivity to webpages.</p>
        </article>

    </section>

</main>
```

Sa example:
- Ang `<section>` ay nagre-represent ng Latest Blog Posts category.
- Ang bawat `<article>` ay isang independent blog post.

## 4. Can an Article Contain a Section?

Yes.

Puwedeng magkaroon ng `<section>` sa loob ng `<article>` kapag may distinct topics o parts ang article.

Example:

```html
<article>

    <header>
        <h2>Introduction to HTML</h2>
        <p>Beginner Web Development Guide</p>
    </header>

    <section>
        <h3>What is HTML?</h3>
        <p>
            HTML stands for HyperText Markup Language.
        </p>
    </section>

    <section>
        <h3>Why Learn HTML?</h3>
        <p>
            HTML is the foundation of web development.
        </p>
    </section>

</article>
```

Ang article ay isang complete tutorial, habang ang sections ay nag-oorganize ng individual topics sa loob nito.

## 5. Can a Section Contain Articles?

Yes.

Puwedeng magkaroon ng multiple `<article>` elements sa loob ng isang `<section>`.

Example:

```html
<section>
    <h2>Latest News</h2>

    <article>
        <h3>Technology News</h3>
        <p>Latest updates about technology.</p>
    </article>

    <article>
        <h3>Business News</h3>
        <p>Latest updates about business.</p>
    </article>

</section>
```

Ang section ang grouping ng news content, habang ang bawat article ay independent news item.

## 6. Using Headings Properly

Karaniwang may heading ang `<section>` at `<article>` para malinaw ang topic ng content.

Example:

```html
<section>
    <h2>Our Services</h2>

    <article>
        <h3>Web Development</h3>
        <p>We create websites for businesses.</p>
    </article>

    <article>
        <h3>UI Design</h3>
        <p>We design user-friendly interfaces.</p>
    </article>
</section>
```

Sa example:
- `<h2>` ang heading ng overall section.
- `<h3>` ang headings ng individual articles.

Pumili ng heading levels batay sa document hierarchy, hindi lang sa desired font size. CSS ang gamitin para baguhin ang visual size.

## 7. When Should You Use Section or Article?

| Situation | Recommended Element |
|---|---|
| About Us area | `<section>` |
| Services area | `<section>` |
| Blog post | `<article>` |
| News story | `<article>` |
| Product review | `<article>` |
| Group of related blog posts | `<section>` |
| Independent tutorial | `<article>` |
| Topic grouping inside a long article | `<section>` |

Important: Hindi lahat ng content grouping ay kailangang `<section>`. Kung generic styling o layout container lamang ang kailangan at walang distinct semantic theme, maaaring mas appropriate ang `<div>`.

### Key Takeaways

- Ang `<section>` ay para sa thematic grouping ng related content.
- Ang `<article>` ay para sa independent at self-contained content.
- Puwedeng mag-contain ng articles ang sections.
- Puwedeng mag-contain ng sections ang articles.
- Gumamit ng meaningful headings para sa content hierarchy.

---

# Lesson 34 – Aside and Footer

Sa lesson na ito, pag-aaralan natin ang dalawang semantic elements na ginagamit para sa supplementary information at footer content.

- `<aside>`
- `<footer>`

## 1. The `<aside>` Element

Ang `<aside>` ay ginagamit para sa supplementary content na related sa main content pero hindi bahagi ng primary flow nito.

Karaniwang examples:
- Sidebar
- Related articles
- Author information
- Additional resources
- Advertisements
- Related links
- Supporting notes

Example:

```html
<main>
    <article>
        <h2>Introduction to HTML</h2>

        <p>
            HTML is the standard markup language
            used to create webpages.
        </p>
    </article>

    <aside>
        <h3>Related Topics</h3>

        <ul>
            <li><a href="/css">Learn CSS</a></li>
            <li><a href="/javascript">Learn JavaScript</a></li>
        </ul>
    </aside>
</main>
```

Sa example:
- Ang `<article>` ang primary content.
- Ang `<aside>` ay nagbibigay ng related topics.

## 2. Common Uses of Aside

### A. Sidebar

```html
<aside>
    <h2>Categories</h2>

    <ul>
        <li><a href="/html">HTML</a></li>
        <li><a href="/css">CSS</a></li>
        <li><a href="/javascript">JavaScript</a></li>
    </ul>
</aside>
```

### B. Related Articles

```html
<aside>
    <h2>Related Articles</h2>

    <article>
        <h3>HTML Basics</h3>
        <p>Learn the fundamentals of HTML.</p>
    </article>

    <article>
        <h3>CSS Basics</h3>
        <p>Learn how to style webpages.</p>
    </article>
</aside>
```

### C. Additional Information

```html
<aside>
    <h3>Did You Know?</h3>

    <p>
        HTML stands for HyperText Markup Language.
    </p>
</aside>
```

Important: Hindi ibig sabihin na lahat ng content na nasa side ng screen ay dapat `<aside>`. Ang semantic purpose nito ay supplementary o tangentially related content, hindi visual position lamang.

## 3. The `<footer>` Element

Ang `<footer>` ay ginagamit para sa footer information ng isang webpage o ng isang specific section.

Common footer content:
- Copyright information
- Contact information
- Author details
- Privacy policy links
- Terms and conditions
- Related navigation links
- Organization information

Example:

```html
<footer>
    <p>Copyright 2026 My Website.</p>
    <p>All rights reserved.</p>
</footer>
```

## 4. Can a Website Have Multiple Footers?

Yes.

Puwedeng magkaroon ng multiple `<footer>` elements kung may iba't ibang sections o articles na may sariling footer information.

Example:

```html
<main>
    <article>
        <h2>Introduction to HTML</h2>

        <p>
            HTML is used to structure webpages.
        </p>

        <footer>
            <p>Written by John Santos</p>
            <p>Published on December 16, 2026</p>
        </footer>
    </article>
</main>

<footer>
    <p>Copyright 2026 My Website.</p>
</footer>
```

Sa example:
- Ang first `<footer>` ay para sa article.
- Ang second `<footer>` ay para sa buong website.

## 5. Complete Example Using Aside and Footer

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Web Development Blog</title>
</head>
<body>

    <header>
        <h1>Web Development Blog</h1>
        <p>Learn the basics of building websites.</p>
    </header>

    <nav aria-label="Main navigation">
        <a href="/">Home</a>
        <a href="/articles">Articles</a>
        <a href="/about">About</a>
    </nav>

    <main>

        <article>
            <header>
                <h2>What is HTML?</h2>
                <p>Introduction to Web Development</p>
            </header>

            <p>
                HTML stands for HyperText Markup Language.
                It is used to structure content on the web.
            </p>

            <footer>
                <p>Author: John Santos</p>
            </footer>
        </article>

        <aside>
            <h2>Related Topics</h2>

            <ul>
                <li><a href="/css">CSS</a></li>
                <li><a href="/javascript">JavaScript</a></li>
                <li><a href="/web-design">Web Design</a></li>
            </ul>
        </aside>

    </main>

    <footer>
        <p>Copyright 2026 Web Development Blog.</p>
        <p>All rights reserved.</p>
    </footer>

</body>
</html>
```

## 6. Difference Between Aside and Footer

| Element | Purpose |
|---|---|
| `<aside>` | Supplementary content related to the main content. |
| `<footer>` | Footer information para sa page o section. |

### Key Takeaways

- Ang `<aside>` ay para sa supplementary content.
- Ang `<footer>` ay para sa footer information.
- Puwedeng magkaroon ng multiple footers sa isang webpage.
- Ang footer ay puwedeng para sa buong page o isang specific article.
- Hindi visual position lamang ang basehan sa paggamit ng semantic elements.

---

# Lesson 35 – Semantic vs Non-Semantic Elements

Sa final lesson ng Phase 7, pagsasamahin natin ang lahat ng concepts tungkol sa semantic HTML at ikukumpara natin ito sa non-semantic HTML.

Mahalagang maintindihan ang difference para makapili ka ng tamang HTML elements sa actual projects.

## 1. What are Semantic Elements?

Ang semantic elements ay may malinaw na meaning at purpose.

Examples:

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <section>
        <h2>About Us</h2>
        <p>Welcome to our website.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026 My Website.</p>
</footer>
```

Sa example, malinaw ang role ng bawat element.

## 2. What are Non-Semantic Elements?

Ang non-semantic elements ay generic containers na walang specific na meaning tungkol sa content na nilalaman nila.

Ang pinaka-common ay:
- `<div>`
- `<span>`

Example:

```html
<div>
    <h1>My Website</h1>
</div>

<div>
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div>
    <h2>About Us</h2>
    <p>Welcome to our website.</p>
</div>

<div>
    <p>Copyright 2026 My Website.</p>
</div>
```

Puwedeng gamitin ang `<div>` para sa lahat ng groups na ito, pero hindi nito ipinapaliwanag ang semantic purpose ng bawat section.

## 3. Semantic vs Non-Semantic Comparison

| Semantic Element | Non-Semantic Alternative | Purpose |
|---|---|---|
| `<header>` | `<div>` | Header or introductory content. |
| `<nav>` | `<div>` | Navigation links. |
| `<main>` | `<div>` | Primary page content. |
| `<section>` | `<div>` | Thematic content grouping. |
| `<article>` | `<div>` | Independent content. |
| `<aside>` | `<div>` | Supplementary content. |
| `<footer>` | `<div>` | Footer information. |
| `<span>` | `<span>` | Generic inline grouping. |

Important: Hindi ibig sabihin na masama ang paggamit ng `<div>` at `<span>`. Useful pa rin ang mga ito kapag walang appropriate semantic element para sa content.

## 4. Example: Non-Semantic Website Structure

Narito ang isang simplified webpage na gumagamit lamang ng generic `<div>` containers.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Blog</title>
</head>
<body>

    <div class="header">
        <h1>My Blog</h1>
    </div>

    <div class="navigation">
        <a href="/">Home</a>
        <a href="/blog">Blog</a>
        <a href="/contact">Contact</a>
    </div>

    <div class="main-content">

        <div class="blog-post">
            <h2>Learning HTML</h2>
            <p>HTML is the foundation of web development.</p>
        </div>

        <div class="sidebar">
            <h3>Related Topics</h3>
            <a href="/css">Learn CSS</a>
        </div>

    </div>

    <div class="footer">
        <p>Copyright 2026 My Blog.</p>
    </div>

</body>
</html>
```

Gumagana ang structure na ito, pero kailangan pang basahin ang class names para maintindihan ang purpose ng bawat `<div>`.

## 5. Example: Semantic Website Structure

Ngayon, tingnan naman natin ang semantic version ng parehong webpage.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Blog</title>
</head>
<body>

    <header>
        <h1>My Blog</h1>
    </header>

    <nav aria-label="Main navigation">
        <a href="/">Home</a>
        <a href="/blog">Blog</a>
        <a href="/contact">Contact</a>
    </nav>

    <main>

        <article>
            <h2>Learning HTML</h2>
            <p>HTML is the foundation of web development.</p>
        </article>

        <aside>
            <h3>Related Topics</h3>
            <a href="/css">Learn CSS</a>
        </aside>

    </main>

    <footer>
        <p>Copyright 2026 My Blog.</p>
    </footer>

</body>
</html>
```

Mas malinaw ang structure dahil gumagamit tayo ng elements na may specific semantic meaning.

## 6. When Should You Use Semantic Elements?

Gumamit ng semantic elements kapag may specific purpose ang content.

Examples:

| Content | Recommended Element |
|---|---|
| Website introduction | `<header>` |
| Main menu | `<nav>` |
| Primary page content | `<main>` |
| Group of related topics | `<section>` |
| Blog post | `<article>` |
| Related links or sidebar | `<aside>` |
| Copyright information | `<footer>` |
| Generic layout container | `<div>` |
| Inline text grouping | `<span>` |

## 7. When Should You Use `<div>`?

Hindi kailangang palitan lahat ng `<div>` ng semantic elements.

May mga pagkakataon na `<div>` pa rin ang best choice.

Example:

```html
<div class="card-container">
    <div class="card">
        <h2>HTML</h2>
        <p>Learn HTML fundamentals.</p>
    </div>

    <div class="card">
        <h2>CSS</h2>
        <p>Learn how to style webpages.</p>
    </div>
</div>
```

Kung ang purpose ng `<div>` ay grouping para sa CSS layout at walang specific semantic meaning, appropriate itong gamitin.

Puwede ring gumamit ng semantic elements sa loob ng generic containers.

Example:

```html
<div class="card-container">

    <article class="card">
        <h2>HTML</h2>
        <p>Learn HTML fundamentals.</p>
    </article>

    <article class="card">
        <h2>CSS</h2>
        <p>Learn how to style webpages.</p>
    </article>

</div>
```

Dito:
- Ang `<div>` ay ginagamit para sa layout grouping.
- Ang `<article>` ay ginagamit dahil independent content ang bawat card.

## 8. Semantic HTML Best Practices

Kapag gumagawa ng actual webpages, tandaan ang mga sumusunod:

**1. Use Elements Based on Meaning**

Piliin ang HTML element base sa purpose ng content, hindi lang sa appearance nito.

**2. Use One Main Element**

Karaniwang isang visible `<main>` element lamang ang ginagamit sa isang webpage.

**3. Use Headings Properly**

Panatilihing logical ang heading hierarchy gamit ang `<h1>` hanggang `<h6>`.

**4. Use Navigation for Major Navigation**

Huwag ilagay sa `<nav>` ang bawat random group ng links.

**5. Use Article for Independent Content**

Kung ang content ay may sariling meaning at puwedeng tumayo nang mag-isa, maaaring appropriate ang `<article>`.

**6. Use Section for Thematic Grouping**

Gamitin ang `<section>` kapag may distinct topic o theme ang group ng content.

**7. Do Not Replace Every Div**

Kung generic layout container lang ang kailangan, okay lang gamitin ang `<div>`.

**8. Consider Accessibility**

Gumamit ng semantic structure, proper labels, meaningful headings, at accessible names kung kinakailangan.

**9. Do Not Choose Elements Based on Appearance**

Hindi dahil nasa left side ang content ay automatic na `<aside>` na ito. Ang semantic purpose ang dapat maging basehan.

**10. Keep Your HTML Structure Logical**

Siguraduhing madaling sundan ang hierarchy at relationship ng bawat section.

---

# 9. Complete Semantic HTML5 Website Example

Ito ang final example na pinagsasama ang lahat ng semantic elements na pinag-aralan natin sa Phase 7.

Ang example ay isang simple Web Development Blog.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Web Development Blog</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f4f4;
            line-height: 1.6;
        }

        header,
        nav,
        main,
        footer {
            padding: 20px;
        }

        header {
            background-color: #333;
            color: white;
            text-align: center;
        }

        nav {
            background-color: #444;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 10px;
        }

        main {
            display: flex;
            gap: 20px;
            max-width: 1100px;
            margin: auto;
        }

        .content {
            flex: 3;
        }

        aside {
            flex: 1;
            background-color: #ddd;
            padding: 15px;
        }

        section,
        article {
            background-color: white;
            padding: 20px;
            margin-bottom: 20px;
        }

        footer {
            background-color: #333;
            color: white;
            text-align: center;
        }
    </style>
</head>
<body>

    <!-- Website Header -->
    <header>
        <h1>Web Development Blog</h1>
        <p>Learn how to build websites.</p>
    </header>

    <!-- Main Navigation -->
    <nav aria-label="Main navigation">
        <a href="/">Home</a>
        <a href="/articles">Articles</a>
        <a href="/tutorials">Tutorials</a>
        <a href="/contact">Contact</a>
    </nav>

    <!-- Main Content -->
    <main>

        <div class="content">

            <!-- Featured Section -->
            <section>
                <h2>Featured Topics</h2>

                <article>
                    <h3>HTML Fundamentals</h3>
                    <p>
                        Learn how HTML provides the structure
                        of webpages.
                    </p>
                </article>

                <article>
                    <h3>CSS Fundamentals</h3>
                    <p>
                        Learn how CSS controls the appearance
                        of webpages.
                    </p>
                </article>
            </section>

            <!-- Latest Articles Section -->
            <section>
                <h2>Latest Articles</h2>

                <article>
                    <header>
                        <h3>Getting Started with JavaScript</h3>
                        <p>Beginner Programming Guide</p>
                    </header>

                    <p>
                        JavaScript adds interactivity and
                        dynamic behavior to websites.
                    </p>

                    <footer>
                        <p>Author: John Santos</p>
                    </footer>
                </article>

            </section>

        </div>

        <!-- Supplementary Content -->
        <aside>
            <h2>Related Resources</h2>

            <ul>
                <li><a href="/html-guide">HTML Guide</a></li>
                <li><a href="/css-guide">CSS Guide</a></li>
                <li><a href="/js-guide">JavaScript Guide</a></li>
            </ul>
        </aside>

    </main>

    <!-- Website Footer -->
    <footer>
        <p>Copyright 2026 Web Development Blog.</p>
        <p>All rights reserved.</p>
    </footer>

</body>
</html>
```

## 10. Understanding the Complete Project

### A. Website Header

```html
<header>
    <h1>Web Development Blog</h1>
    <p>Learn how to build websites.</p>
</header>
```

Ginagamit ang `<header>` para sa introductory content ng website.

### B. Navigation

```html
<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/articles">Articles</a>
    <a href="/tutorials">Tutorials</a>
</nav>
```

Ginagamit ang `<nav>` para sa major navigation links.

### C. Main Content

```html
<main>
    <!-- Primary page content -->
</main>
```

Ang `<main>` ang naglalaman ng pangunahing content ng webpage.

### D. Section

```html
<section>
    <h2>Featured Topics</h2>
</section>
```

Ginagamit ang `<section>` para sa related content na may common theme.

### E. Article

```html
<article>
    <h3>HTML Fundamentals</h3>
    <p>Learn the basics of HTML.</p>
</article>
```

Ginagamit ang `<article>` para sa independent content.

### F. Aside

```html
<aside>
    <h2>Related Resources</h2>
</aside>
```

Ginagamit ang `<aside>` para sa supplementary content.

### G. Footer

```html
<footer>
    <p>Copyright 2026 Web Development Blog.</p>
</footer>
```

Ginagamit ang `<footer>` para sa footer information.

### H. Div

```html
<div class="content">
    <!-- Grouped content -->
</div>
```

Ginagamit ang `<div>` bilang generic layout container dahil walang mas specific na semantic purpose ang grouping na ito.

---

# 11. Phase 7 Key Takeaways

Congratulations! Natapos mo ang Phase 7 – Semantic HTML5.

Sa phase na ito, natutunan natin kung paano gumawa ng meaningful webpage structure gamit ang semantic HTML elements.

Important elements:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content. |
| `<nav>` | Major navigation links. |
| `<main>` | Primary webpage content. |
| `<section>` | Thematic content grouping. |
| `<article>` | Independent, self-contained content. |
| `<aside>` | Supplementary content. |
| `<footer>` | Footer information. |
| `<div>` | Generic block container. |
| `<span>` | Generic inline container. |

Important concepts:

- Semantic HTML provides meaning to webpage structure.
- Non-semantic elements are useful for generic grouping.
- Semantic elements improve document organization and support accessibility.
- `<section>` and `<article>` have different purposes.
- `<aside>` is for supplementary content.
- `<header>` and `<footer>` can be used for a page or a specific section.
- HTML defines structure, while CSS controls visual presentation.

---



