# Phase 3 – Links and Navigation

> **Goal:** Understand how hyperlinks work, navigate between webpages and sections, use different URL types, and create links for email and telephone communication.
>
> **Level:** Beginner  
> **Category:** HTML  
> **Phase:** 03 – Links and Navigation

---

## 📚 Table of Contents

- [Lesson 11 – Anchor Tags](#lesson-11--anchor-tags)
- [Lesson 12 – Absolute vs Relative URLs](#lesson-12--absolute-vs-relative-urls)
- [Lesson 13 – Internal Page Navigation](#lesson-13--internal-page-navigation)
- [Lesson 14 – Opening Links in New Tabs](#lesson-14--opening-links-in-new-tabs)
- [Lesson 15 – Email and Telephone Links](#lesson-15--email-and-telephone-links)

---

# Lesson 11 – Anchor Tags

**Status:** [ ] Not Started

## 1. What are Anchor Tags?

The HTML anchor element, represented by `<a>`, is used to create hyperlinks.

A hyperlink allows users to navigate from one location to another.

For example, kapag nag-click ka ng "Visit Google" sa isang website, dadalhin ka ng browser sa Google website.

The `<a>` element can link to:

- External websites.
- Other HTML pages within the same website.
- Specific sections of the current page.
- Specific sections of another page.
- Email addresses.
- Telephone numbers.
- Downloadable resources.

Anchor tags are one of the most important elements when building website navigation.

## 2. Basic Anchor Tag Syntax

The basic syntax of an anchor element is:

```html
<a href="URL">Link Text</a>
```

Let's break down each part:

| Part | Description |
|---|---|
| `<a>` | Opening anchor tag |
| `href` | Attribute that specifies the destination |
| `"URL"` | Destination address |
| `Link Text` | Clickable text displayed to users |
| `</a>` | Closing anchor tag |

Example:

```html
<a href="https://www.google.com">Visit Google</a>
```

In this example:

- `<a>` creates the hyperlink.
- `href` specifies the destination.
- `https://www.google.com` is the URL.
- `Visit Google` is the clickable text.

When the user clicks the link, the browser navigates to Google.

## 3. Understanding the href Attribute

The `href` attribute stands for **Hypertext Reference**.

It specifies the destination of the hyperlink.

Without an `href` attribute, an anchor element does not behave as a normal hyperlink.

Example:

```html
<a href="https://www.github.com">Visit GitHub</a>
```

You can use different types of destinations inside `href`.

### A. External Website

```html
<a href="https://www.youtube.com">Visit YouTube</a>
```

This links to an external website.

### B. Another HTML Page

```html
<a href="about.html">About Us</a>
```

This links to another HTML file.

### C. A Specific Section

```html
<a href="#contact">Go to Contact</a>
```

This navigates to an element with the corresponding `id`.

### D. Email Address

```html
<a href="mailto:example@email.com">Send Email</a>
```

This opens the user's default email application or configured email handler.

### E. Telephone Number

```html
<a href="tel:+639001234567">Call Us</a>
```

This requests the device to open an appropriate application for calling the specified number.

## 4. Anchor Text

Anchor text is the visible and clickable text inside an anchor element.

Example:

```html
<a href="https://www.github.com">
    Visit GitHub
</a>
```

The words `Visit GitHub` are the anchor text.

Anchor text helps users understand where a link will take them.

### Good Anchor Text

```html
<a href="about.html">Learn More About Us</a>
```

This clearly describes the destination.

### Poor Anchor Text

```html
<a href="about.html">Click Here</a>
```

Although this works, "Click Here" does not explain the destination.

### Best Practices for Anchor Text

- Use descriptive text.
- Make the destination clear.
- Avoid vague phrases such as "Click Here" when possible.
- Keep link text understandable without relying on surrounding text.
- Avoid unnecessarily long anchor text.

Descriptive links are also helpful for screen reader users and search engines.

## 5. Linking Images Using Anchor Tags

You can place an image inside an anchor element.

This makes the image clickable.

Example:

```html
<a href="https://www.google.com">
    <img src="google-logo.png" alt="Visit Google">
</a>
```

In this example:

- `<a>` defines the destination.
- `<img>` displays the image.
- Clicking the image navigates to Google.

You can also combine text and images:

```html
<a href="index.html">
    <img src="logo.png" alt="Website Logo">
    <span>Home</span>
</a>
```

This is commonly used for website logos and navigation elements.

## 6. Using the title Attribute in Links

The `title` attribute can provide additional advisory information about a link.

Example:

```html
<a
    href="https://www.github.com"
    title="Visit the GitHub website"
>
    GitHub
</a>
```

In many desktop browsers, the title may appear as a tooltip when the user hovers over the link.

However, do not rely on `title` as the only way to communicate important information.

The visible anchor text should already explain the link's purpose.

## 7. The download Attribute

The `download` attribute tells the browser that the linked resource is intended to be downloaded rather than simply opened.

Example:

```html
<a href="files/document.pdf" download>
    Download PDF
</a>
```

You can also suggest a filename:

```html
<a
    href="files/document.pdf"
    download="my-document.pdf"
>
    Download Document
</a>
```

In this example, the browser is given `my-document.pdf` as the suggested download filename.

Important notes:

- The browser may handle downloads differently depending on the resource and browser behavior.
- The attribute is generally intended for same-origin URLs and certain `blob:` or `data:` URLs.
- It does not guarantee that every external file will be downloaded.

## 8. Anchor Tags and Accessibility

Links should be understandable and usable by different types of users.

Important accessibility practices include:

**1. Use meaningful anchor text.**

```html
<a href="services.html">View Our Services</a>
```

**2. Make sure links are keyboard accessible.**

Native anchor elements with valid `href` attributes can be accessed using the keyboard.

**3. Avoid using only colors to identify links.**

Make links visually distinguishable in addition to using color, such as through underlines.

**4. Use meaningful alternative text for linked images.**

```html
<a href="index.html">
    <img src="logo.png" alt="Go to homepage">
</a>
```

The image's alternative text communicates the link's purpose.

## 9. Practical Example: Website Navigation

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

        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="services.html">Services</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

    <main>
        <h2>Welcome!</h2>
        <p>Welcome to my personal website.</p>

        <a href="https://github.com">
            Visit GitHub
        </a>
    </main>

</body>

</html>
```

This example demonstrates how anchor elements can be used to create navigation links within a website and links to external websites.

### Key Takeaways

- `<a>` is the HTML anchor element.
- The `href` attribute specifies the destination.
- Anchor text is the visible clickable text.
- Anchor tags can link to external websites and internal pages.
- Images can be placed inside anchor elements.
- The `title` attribute provides advisory information.
- The `download` attribute can indicate that a linked resource should be downloaded.
- Descriptive anchor text improves usability and accessibility.
- A valid `href` makes an anchor element behave as a normal hyperlink.

---

# Lesson 12 – Absolute vs Relative URLs

**Status:** [ ] Not Started

## 1. What is a URL?

URL stands for **Uniform Resource Locator**.

It is an address used to identify and locate a resource on the internet or within a website.

Examples of resources include:

- Webpages.
- Images.
- Videos.
- Documents.
- CSS files.
- JavaScript files.

Example:

```text
https://www.example.com/about.html
```

A URL tells the browser where a resource is located.

In HTML, URLs are commonly used in attributes such as:

- `href`
- `src`
- `action`
- `poster`

## 2. Parts of an Absolute URL

An absolute URL provides the complete address of a resource.

Example:

```text
https://www.example.com/products/item.html
```

Let's break it down:

```text
https://www.example.com/products/item.html
│       │                 │
│       │                 └── Path
│       └── Domain / Host
└── Scheme / Protocol
```

### A. Scheme or Protocol

```text
https://
```

The scheme tells the browser how to access the resource.

Common schemes include:

- `https` – Secure Hypertext Transfer Protocol.
- `http` – Hypertext Transfer Protocol.
- `mailto` – Email link scheme.
- `tel` – Telephone link scheme.

### B. Domain or Host

```text
www.example.com
```

This identifies the website or server hosting the resource.

### C. Path

```text
/products/item.html
```

This identifies the resource's location or route within the website.

## 3. Absolute URLs

An absolute URL contains the complete address needed to identify a resource.

Example:

```html
<a href="https://www.google.com">Google</a>
```

Another example:

```html
<img
    src="https://www.example.com/images/logo.png"
    alt="Website Logo"
>
```

The browser can identify the destination using the full URL.

### When to Use Absolute URLs

Absolute URLs are commonly used when:

- Linking to external websites.
- Referencing resources hosted on another domain.
- Sharing complete website addresses.
- Specifying destinations that should remain tied to a particular domain.

Example:

```html
<a href="https://github.com">
    Visit GitHub
</a>
```

## 4. Relative URLs

A relative URL identifies a resource based on the current document's location or another specified base URL.

Unlike an absolute URL, it does not include the complete domain and scheme.

Example:

```html
<a href="about.html">About Us</a>
```

The browser resolves the URL relative to the current document's location.

Relative URLs are commonly used when linking pages and resources within the same website.

## 5. Types of Relative URL Paths

There are different ways to write relative URLs.

### A. Same Directory

Example:

```text
website/
│
├── index.html
├── about.html
└── contact.html
```

If you are currently inside `index.html`, you can link to `about.html` using:

```html
<a href="about.html">About</a>
```

Because both files are in the same directory, you only need the filename.

### B. Child Directory

Example:

```text
website/
│
├── index.html
│
└── pages/
    ├── about.html
    └── contact.html
```

From `index.html`, you can link to `about.html` using:

```html
<a href="pages/about.html">About</a>
```

The `pages/` part indicates that the file is inside a subdirectory.

### C. Parent Directory

The `../` notation moves one directory level upward.

Example:

```text
website/
│
├── index.html
│
└── pages/
    └── about.html
```

Inside `about.html`, you can link back to `index.html` using:

```html
<a href="../index.html">Home</a>
```

The `../` tells the browser to go to the parent directory.

### D. Multiple Parent Directories

You can use multiple `../` segments to move upward through multiple directory levels.

Example:

```text
website/
│
├── index.html
│
└── pages/
    └── tutorials/
        └── html.html
```

From `html.html`, the path to `index.html` is:

```html
<a href="../../index.html">Home</a>
```

Explanation:

- First `../` moves from `tutorials/` to `pages/`.
- Second `../` moves from `pages/` to `website/`.
- `index.html` identifies the target file.

## 6. Root-Relative URLs

A root-relative URL begins with a forward slash `/`.

It resolves from the root of the current website's origin.

Example:

```html
<a href="/about.html">About</a>
```

Another example:

```html
<img src="/images/logo.png" alt="Logo">
```

Unlike an ordinary relative path, it does not depend on the current document's directory.

For example, whether the current page is:

```text
https://example.com/index.html
```

or:

```text
https://example.com/pages/about.html
```

The path:

```text
/images/logo.png
```

resolves from the root of the website's origin.

Important: A root-relative URL is not a complete absolute URL because it does not include the scheme and domain.

It also depends on the root of the current origin, which matters when a website is hosted inside a subdirectory.

## 7. Absolute vs Relative URLs

Let's compare them.

| Feature | Absolute URL | Relative URL |
|---|---|---|
| Complete domain | Included | Not required |
| Protocol | Usually included for web URLs | Not required |
| Depends on current document location | Generally no | Yes, for ordinary relative paths |
| Common use | External resources | Internal website resources |
| Example | `https://example.com/about.html` | `about.html` |

### Practical Comparison

Absolute URL:

```html
<a href="https://www.github.com">
    GitHub
</a>
```

Relative URL:

```html
<a href="about.html">
    About
</a>
```

Root-relative URL:

```html
<a href="/about.html">
    About
</a>
```

All three are valid URL forms, but they resolve differently.

## 8. Understanding URL Resolution

One of the most important concepts in relative URLs is understanding the current document location.

Consider this folder structure:

```text
my-website/
│
├── index.html
│
├── pages/
│   ├── about.html
│   └── contact.html
│
└── assets/
    ├── css/
    │   └── style.css
    │
    └── images/
        └── logo.png
```

Inside `index.html`, the image path is:

```html
<img src="assets/images/logo.png" alt="Logo">
```

Inside `pages/about.html`, the image path is:

```html
<img src="../assets/images/logo.png" alt="Logo">
```

Why are they different?

Because the browser resolves ordinary relative URLs using the location of the current document.

The first page is already in the root directory.

The second page is inside the `pages/` directory, so it needs `../` to go back to the root.

## 9. Common Mistakes When Using URLs

### A. Incorrect Directory Path

Incorrect:

```html
<a href="pages/about.html">About</a>
```

This may fail if the current document is already inside `pages/`.

Correct path from `pages/contact.html`:

```html
<a href="about.html">About</a>
```

### B. Incorrect Number of Parent Directories

Incorrect:

```html
<img src="../images/logo.png" alt="Logo">
```

This will not work if the image is located two directories above the current page.

Always check the actual folder structure.

### C. Missing File Extension

Example:

```html
<a href="about">About</a>
```

This may work in some server configurations, but a normal static HTML file may be named `about.html`.

For a direct file link, use:

```html
<a href="about.html">About</a>
```

### D. Incorrect Capitalization

Example:

```html
<a href="About.html">About</a>
```

If the actual filename is `about.html`, the link may fail on case-sensitive hosting environments.

Use the exact filename and capitalization.

## 10. Best Practices for URLs

1. Use absolute URLs for external websites.
2. Use relative URLs for resources within your website when appropriate.
3. Understand the current document's directory before writing relative paths.
4. Use `../` when moving to a parent directory.
5. Use `/` for root-relative paths when appropriate.
6. Check filenames and file extensions.
7. Avoid unnecessary spaces in filenames.
8. Use consistent folder naming conventions.
9. Test your links after changing your website structure.

### Key Takeaways

- URL stands for Uniform Resource Locator.
- An absolute URL provides a complete resource address.
- A relative URL resolves based on the current document or base URL.
- `about.html` refers to a file in the same directory.
- `pages/about.html` refers to a file in a child directory.
- `../` moves one directory level upward.
- Multiple `../` segments move upward multiple levels.
- `/images/logo.png` is a root-relative URL.
- Relative paths depend on the location from which they are resolved.
- Correct file paths are essential for working links and resources.

---

# Lesson 13 – Internal Page Navigation

**Status:** [ ] Not Started

## 1. What is Internal Page Navigation?

Internal page navigation allows users to move directly to a specific section within a webpage or another page on the same website.

Instead of manually scrolling through a long webpage, users can click a link and jump to a specific section.

This is especially useful for:

- Long articles.
- Documentation pages.
- Tutorials.
- Frequently Asked Questions.
- Table of Contents.
- Product pages.

Internal navigation commonly uses two HTML features:

- The `id` attribute.
- The `href` attribute with a fragment identifier.

## 2. Understanding the id Attribute

The `id` attribute gives an HTML element a unique identifier within its document.

Example:

```html
<h2 id="about">About Me</h2>
```

In this example:

- `id` is the attribute.
- `about` is the unique identifier.
- `<h2>` is the target element.

The `id` allows other parts of the webpage to reference that element.

Remember: An ID should be unique within the same HTML document.

## 3. Using href with a Fragment Identifier

A fragment identifier starts with a hash symbol `#`.

It identifies a specific location within a document.

Example:

```html
<a href="#about">Go to About Section</a>
```

Target element:

```html
<h2 id="about">About Me</h2>
```

When the user clicks the link, the browser navigates to the element with the matching ID.

### How It Works

Link:

```html
<a href="#contact">Contact</a>
```

Target:

```html
<section id="contact">
    <h2>Contact Us</h2>
</section>
```

The `href="#contact"` matches `id="contact"`.

The browser uses that matching ID to locate the target element.

## 4. Creating a Table of Contents

One of the most common uses of internal navigation is creating a Table of Contents.

Example:

```html
<h1>HTML Documentation</h1>

<nav>
    <h2>Table of Contents</h2>

    <ul>
        <li><a href="#introduction">Introduction</a></li>
        <li><a href="#html">What is HTML?</a></li>
        <li><a href="#css">What is CSS?</a></li>
        <li><a href="#javascript">What is JavaScript?</a></li>
    </ul>
</nav>

<section id="introduction">
    <h2>Introduction</h2>
    <p>Welcome to the documentation.</p>
</section>

<section id="html">
    <h2>What is HTML?</h2>
    <p>HTML defines the structure of a webpage.</p>
</section>

<section id="css">
    <h2>What is CSS?</h2>
    <p>CSS controls the presentation of a webpage.</p>
</section>

<section id="javascript">
    <h2>What is JavaScript?</h2>
    <p>JavaScript adds behavior and interactivity.</p>
</section>
```

Each Table of Contents link points to a specific section.

This makes long documentation pages easier to navigate.

## 5. Navigating to Another Page's Section

Internal navigation is not limited to the current page.

You can also navigate to a specific section on another HTML page.

Example folder structure:

```text
website/
│
├── index.html
│
└── pages/
    └── about.html
```

Inside `index.html`:

```html
<a href="pages/about.html#team">
    Meet Our Team
</a>
```

Inside `pages/about.html`:

```html
<section id="team">
    <h2>Our Team</h2>
    <p>Meet the people behind our website.</p>
</section>
```

The link does two things:

1. Opens `about.html`.
2. Navigates to the element with `id="team"`.

This is useful when creating multi-page websites with detailed content.

## 6. Back to Top Navigation

Another common application is a Back to Top link.

First, create a target at the top of the page:

```html
<body id="top">
```

Then create a link:

```html
<a href="#top">Back to Top</a>
```

When clicked, the browser navigates back to the element with the `top` ID.

You can also use an empty fragment:

```html
<a href="#">Back to Top</a>
```

However, using a meaningful target such as `id="top"` is clearer and more explicit.

## 7. Smooth Scrolling with CSS

By default, browser navigation to a fragment usually jumps directly to the target element.

You can enable smooth scrolling using CSS.

Example:

```css
html {
    scroll-behavior: smooth;
}
```

HTML:

```html
<a href="#services">Go to Services</a>

<section id="services">
    <h2>Our Services</h2>
    <p>Learn more about our services.</p>
</section>
```

The browser smoothly scrolls toward the target section.

Important: Users may have motion preferences that request reduced animation. For accessibility, you can respect that preference:

```css
@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
```

## 8. Preventing Content from Being Hidden Behind a Fixed Header

Sometimes, a website has a fixed navigation bar.

When navigating to a section, the heading may appear behind the fixed header.

CSS provides the `scroll-margin-top` property to help solve this problem.

Example:

```css
section {
    scroll-margin-top: 80px;
}
```

This creates additional scroll spacing before the target section is positioned.

You can also apply it to headings:

```css
h2 {
    scroll-margin-top: 100px;
}
```

This is especially useful for websites with sticky or fixed navigation bars.

## 9. Common Mistakes in Internal Navigation

### A. Mismatched IDs

Incorrect:

```html
<a href="#about">About</a>

<section id="profile">
    <h2>About Me</h2>
</section>
```

The link points to `about`, but the target ID is `profile`.

Correct:

```html
<a href="#about">About</a>

<section id="about">
    <h2>About Me</h2>
</section>
```

### B. Duplicate IDs

Incorrect:

```html
<h2 id="about">About Me</h2>

<h2 id="about">About Our Team</h2>
```

The same ID should not be assigned to multiple elements within the same document.

Use unique identifiers:

```html
<h2 id="about">About Me</h2>

<h2 id="team">About Our Team</h2>
```

### C. Incorrect Use of the Hash Symbol

Correct link:

```html
<a href="#contact">Contact</a>
```

Correct target:

```html
<section id="contact">
```

The hash symbol belongs in the fragment portion of the URL, not in the value of the HTML `id` attribute.

### D. Using Spaces in IDs

Avoid:

```html
<section id="about us">
```

Prefer:

```html
<section id="about-us">
```

Simple IDs without spaces are easier to reference and maintain.

## 10. Best Practices for Internal Navigation

1. Use descriptive and unique IDs.
2. Make sure every fragment link matches an existing target.
3. Use semantic elements such as `<nav>` for navigation sections.
4. Use a Table of Contents for long pages.
5. Use smooth scrolling only when it improves the experience.
6. Consider fixed headers when navigating to sections.
7. Make sure navigation links are keyboard accessible.
8. Use descriptive link text.

### Key Takeaways

- Internal navigation allows users to jump to specific page sections.
- The `id` attribute identifies the target element.
- The `#` symbol introduces a fragment identifier.
- `href="#section-name"` links to an element with a matching ID.
- You can navigate to sections on other HTML pages.
- Table of Contents is a common use of internal navigation.
- `scroll-behavior: smooth` enables smooth scrolling.
- `scroll-margin-top` helps prevent target content from hiding behind fixed headers.
- IDs should be unique within the document.

---

# Lesson 14 – Opening Links in New Tabs

**Status:** [ ] Not Started

## 1. Introduction to Opening Links in New Tabs

By default, when a user clicks an HTML hyperlink, the browser generally navigates within the current browsing context.

However, there are situations where you may want a link to open in a new tab or browsing context.

HTML provides the `target` attribute to control where a linked resource should open.

The most commonly used value is:

```html
target="_blank"
```

## 2. Understanding the target Attribute

The `target` attribute specifies the browsing context where the linked resource should be opened.

Basic syntax:

```html
<a href="URL" target="VALUE">
    Link Text
</a>
```

Common target values:

| Target Value | Description |
|---|---|
| `_self` | Opens in the current browsing context |
| `_blank` | Opens in a new tab or window |
| `_parent` | Opens in the parent browsing context |
| `_top` | Opens in the top-level browsing context |
| `framename` | Opens in a named browsing context |

## 3. Opening Links in the Current Tab

The `_self` value opens the linked resource in the current browsing context.

Example:

```html
<a href="about.html" target="_self">
    About Us
</a>
```

This is also the default behavior for ordinary anchor links.

Therefore, this is usually enough:

```html
<a href="about.html">
    About Us
</a>
```

## 4. Opening Links in a New Tab

The `_blank` value opens the linked resource in a new browsing context, which is commonly a new tab.

Example:

```html
<a
    href="https://www.google.com"
    target="_blank"
>
    Open Google
</a>
```

When the user clicks the link, the browser typically opens Google in a new tab.

### When to Use `_blank`

Common situations include:

- Linking to external resources.
- Opening reference websites.
- Linking to external documentation.
- Opening third-party services.
- Keeping the original webpage available while viewing another resource.

However, opening every link in a new tab is not recommended.

Use it when there is a clear user benefit.

## 5. Understanding the rel Attribute

When using `target="_blank"`, you may also see the `rel` attribute.

Example:

```html
<a
    href="https://www.example.com"
    target="_blank"
    rel="noopener"
>
    Visit Example
</a>
```

The `rel` attribute describes the relationship between the current document and the linked resource.

### What is noopener?

The `noopener` value prevents the newly opened page from receiving access to the original page through the `window.opener` property.

This helps protect the original page from certain forms of unwanted manipulation.

Modern browsers generally treat `target="_blank"` links as having implicit `noopener` behavior.

However, writing it explicitly can make the security intention clear.

### What is noreferrer?

The `noreferrer` value prevents the browser from sending the referrer information to the destination.

It also implies `noopener` behavior.

Example:

```html
<a
    href="https://www.example.com"
    target="_blank"
    rel="noreferrer"
>
    Visit Example
</a>
```

Use `noreferrer` when you also want to suppress referrer information.

### Difference Between noopener and noreferrer

| Attribute Value | Purpose |
|---|---|
| `noopener` | Prevents access to the original page through `window.opener` |
| `noreferrer` | Prevents referrer information from being sent and also implies `noopener` |

## 6. Understanding the referrer Information

When a browser navigates from one page to another, it may send information about the previous page through the HTTP `Referer` header.

This information can tell the destination website where the visitor came from.

For example:

A user visits:

```text
https://mysite.com/articles
```

Then clicks a link to:

```text
https://example.com
```

The destination website may receive information indicating that the visitor came from `mysite.com/articles`.

Using:

```html
rel="noreferrer"
```

prevents this referrer information from being sent through that navigation.

This is useful for certain privacy requirements.

## 7. Combining target and rel Attributes

A commonly used pattern for external links that open in a new tab is:

```html
<a
    href="https://github.com"
    target="_blank"
    rel="noopener noreferrer"
>
    Visit GitHub
</a>
```

Explanation:

- `href` specifies the destination.
- `target="_blank"` requests a new browsing context.
- `rel="noopener noreferrer"` adds security and privacy protections.

Remember that `noreferrer` is optional when you only need `noopener`.

## 8. Named Browsing Contexts

Aside from `_blank`, `_self`, `_parent`, and `_top`, you can specify a custom browsing context name.

Example:

```html
<a href="about.html" target="mywindow">
    Open About
</a>

<a href="contact.html" target="mywindow">
    Open Contact
</a>
```

Links using the same named target may reuse the same browsing context.

This behavior is more commonly relevant when working with frames or specialized browsing workflows.

For ordinary websites, `_self` and `_blank` are generally the most commonly used values.

## 9. Best Practices for Opening Links in New Tabs

1. Use `_blank` only when opening a new browsing context provides a clear benefit.
2. Use `rel="noopener"` explicitly as a good security practice.
3. Use `noreferrer` when suppressing referrer information is also desired.
4. Do not force all website links to open in new tabs.
5. Make it clear to users when a link opens in a new tab.
6. Use descriptive link text.

Example with a visible indication:

```html
<a
    href="https://github.com"
    target="_blank"
    rel="noopener"
>
    Visit GitHub (opens in a new tab)
</a>
```

### Key Takeaways

- The `target` attribute specifies where a link opens.
- `_self` opens in the current browsing context.
- `_blank` requests a new browsing context.
- `_parent` targets the parent browsing context.
- `_top` targets the top-level browsing context.
- Custom target names can identify reusable browsing contexts.
- `rel="noopener"` prevents access through `window.opener`.
- `rel="noreferrer"` suppresses referrer information and also implies `noopener`.
- Use new tabs when they provide a clear benefit to the user.

---

# Lesson 15 – Email and Telephone Links

**Status:** [ ] Not Started

## 1. Introduction to Email and Telephone Links

HTML anchor elements are not limited to website URLs.

They can also be used to create links that open communication applications.

Two common link schemes are:

- `mailto:` – Opens an email application.
- `tel:` – Opens an appropriate telephone application.

These are useful when creating contact pages, business websites, portfolios, and landing pages.

## 2. Email Links Using mailto:

The `mailto:` scheme is used to create a link that opens the user's default email application or configured email handler.

Basic syntax:

```html
<a href="mailto:email@example.com">
    Send Email
</a>
```

Example:

```html
<a href="mailto:contact@example.com">
    Contact Us
</a>
```

When the user clicks the link, the browser asks the operating system or configured handler to open an email application.

The recipient address is generally filled in automatically.

The user can then compose and send the email.

Important: A `mailto:` link does not directly send an email. It opens an email composition interface.

## 3. Adding a Subject to an Email Link

You can add a subject using the `subject` parameter.

Example:

```html
<a href="mailto:contact@example.com?subject=Website%20Inquiry">
    Send an Inquiry
</a>
```

The link opens an email composition interface with:

- Recipient: `contact@example.com`
- Subject: `Website Inquiry`

Notice that `%20` represents a space in URL encoding.

This is called percent-encoding.

## 4. Adding a Body to an Email Link

You can also prefill the email body using the `body` parameter.

Example:

```html
<a
    href="mailto:contact@example.com?body=Hello,%20I%20would%20like%20more%20information."
>
    Send Message
</a>
```

The email body will contain the specified text when the email application opens.

## 5. Combining Email Parameters

You can combine multiple parameters in a single `mailto:` link.

Example:

```html
<a
    href="mailto:contact@example.com?subject=Website%20Inquiry&body=Hello,%20I%20would%20like%20more%20information."
>
    Contact Us
</a>
```

Let's break down the URL:

| Part | Purpose |
|---|---|
| `mailto:` | Identifies the email link scheme |
| `contact@example.com` | Recipient email address |
| `?` | Starts the query parameters |
| `subject=` | Specifies the email subject |
| `&` | Separates multiple parameters |
| `body=` | Specifies the email body |

### Important URL Encoding Characters

Some characters need to be encoded when placed inside URL parameters.

Common examples:

| Character | Encoded Form |
|---|---|
| Space | `%20` |
| `&` | `%26` |
| `?` | `%3F` |
| `#` | `%23` |
| `=` | `%3D` |

For example:

```text
Website Inquiry
```

Becomes:

```text
Website%20Inquiry
```

Correct encoding helps prevent special characters from being interpreted as part of the URL structure.

## 6. Adding CC and BCC to Email Links

The `mailto:` scheme also supports optional email parameters such as `cc` and `bcc`.

### A. CC Parameter

CC stands for Carbon Copy.

It allows another email address to receive a copy of the message.

Example:

```html
<a
    href="mailto:contact@example.com?cc=manager@example.com"
>
    Send Email
</a>
```

### B. BCC Parameter

BCC stands for Blind Carbon Copy.

It allows another recipient to receive a copy without displaying that recipient in the normal recipient list visible to other recipients.

Example:

```html
<a
    href="mailto:contact@example.com?bcc=admin@example.com"
>
    Send Email
</a>
```

### C. Combining CC, BCC, Subject, and Body

```html
<a
    href="mailto:contact@example.com?cc=manager@example.com&bcc=admin@example.com&subject=Website%20Inquiry&body=Hello,%20I%20need%20assistance."
>
    Contact Support
</a>
```

Important: Not every email application supports every `mailto:` feature consistently. Long or complicated email bodies may also be handled differently across devices and browsers.

## 7. Telephone Links Using tel:

The `tel:` scheme is used to create clickable telephone links.

Basic syntax:

```html
<a href="tel:+639001234567">
    Call Us
</a>
```

When clicked on a supported device, the browser or operating system may open an appropriate calling application with the number prepared.

### Understanding the Telephone Number

Example:

```html
<a href="tel:+639001234567">
    +63 900 123 4567
</a>
```

The `tel:` value identifies the telephone number.

For international telephone links, using the international format with the country calling code is generally recommended.

For example:

- `+63` – Philippines
- `+1` – United States and Canada
- `+44` – United Kingdom
- `+81` – Japan

The visible text and the `href` value do not have to be identical, but they should refer to the same number.

## 8. Using Email and Telephone Links Together

Contact pages commonly use both `mailto:` and `tel:` links.

Example:

```html
<section>
    <h2>Contact Us</h2>

    <p>
        Email:
        <a href="mailto:contact@example.com">
            contact@example.com
        </a>
    </p>

    <p>
        Phone:
        <a href="tel:+639001234567">
            +63 900 123 4567
        </a>
    </p>
</section>
```

This allows users to choose their preferred communication method.

## 9. Creating a Complete Contact Section

Here's a more complete example:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Contact Us</title>
</head>

<body>

    <header>
        <h1>Contact Us</h1>
        <p>We would love to hear from you.</p>
    </header>

    <main>

        <section>
            <h2>Email Support</h2>

            <p>
                Send us an email:
                <a href="mailto:support@example.com?subject=Support%20Request">
                    support@example.com
                </a>
            </p>
        </section>

        <section>
            <h2>Telephone Support</h2>

            <p>
                Call us:
                <a href="tel:+639001234567">
                    +63 900 123 4567
                </a>
            </p>
        </section>

    </main>

    <footer>
        <p>&copy; 2026 My Website. All rights reserved.</p>
    </footer>

</body>

</html>
```

This demonstrates how email and telephone links can be integrated into a real webpage.

## 10. Important Limitations of mailto: and tel:

Although these schemes are useful, they have limitations.

### A. mailto: Depends on an Email Handler

A `mailto:` link depends on the user's device having an email application or configured email handler.

If no suitable handler exists, clicking the link may not work as expected.

### B. mailto: Does Not Send Emails Automatically

It only opens an email composition interface.

The user must still review and send the message.

### C. tel: Depends on Device Support

A `tel:` link may work differently depending on the device.

For example:

- Smartphones may open a calling application.
- Desktop computers may open a configured calling application.
- Devices without a supported handler may not be able to process the link.

### D. Avoid Exposing Sensitive Information

Remember that email addresses and telephone numbers written directly into HTML can be viewed by visitors.

Avoid placing private or confidential contact information in public webpages.

## 11. Best Practices for Email and Telephone Links

1. Use `mailto:` for email communication.
2. Use `tel:` for telephone communication.
3. Use descriptive link text.
4. Use international telephone number formats when appropriate.
5. Properly encode spaces and special characters in email parameters.
6. Do not assume every device has a configured email or telephone application.
7. Remember that `mailto:` does not send emails automatically.
8. Avoid exposing private contact information publicly.
9. Test communication links on different devices when possible.

### Key Takeaways

- `mailto:` creates an email link.
- `tel:` creates a telephone link.
- Clicking a `mailto:` link opens an email composition interface.
- The `subject` parameter specifies an email subject.
- The `body` parameter specifies the email message.
- The `cc` parameter adds Carbon Copy recipients.
- The `bcc` parameter adds Blind Carbon Copy recipients.
- `%20` represents a space in URL encoding.
- The `tel:` scheme identifies a telephone number.
- International telephone numbers commonly use the `+` country code format.
- Email and telephone links depend on compatible device applications or handlers.

---

# Phase 3 – Completion Checklist

Track your progress as you complete each lesson.

- [ ] Lesson 11 – Anchor Tags
- [ ] Lesson 12 – Absolute vs Relative URLs
- [ ] Lesson 13 – Internal Page Navigation
- [ ] Lesson 14 – Opening Links in New Tabs
- [ ] Lesson 15 – Email and Telephone Links

## Phase 3 – Learning Goals

