# HTML Roadmap – Phase 1: HTML Fundamentals


## 📚 Table of Contents

- [Lesson 01 – What is HTML?](#lesson-01--what-is-html)
- [Lesson 02 – HTML Document Structure](#lesson-02--html-document-structure)
- [Lesson 03 – HTML Elements and Tags](#lesson-03--html-elements-and-tags)
- [Lesson 04 – HTML Attributes](#lesson-04--html-attributes)
- [Lesson 05 – Headings and Paragraphs](#lesson-05--headings-and-paragraphs)

---

# Lesson 01 – What is HTML?


## 1. What is HTML?

HTML stands for **HyperText Markup Language**.

It is the standard markup language used to create and structure content on web pages.

In simple terms, HTML is responsible for defining the structure and content of a website.

For example, kapag gumawa ka ng website, HTML ang ginagamit mo para sabihin sa browser kung alin ang:

- Heading or title
- Paragraph or text
- Image
- Link
- Button
- List
- Table
- Form

HTML tells the browser what each piece of content represents.

### Important: HTML is NOT a Programming Language

HTML is considered a **Markup Language**, not a programming language.

Why?

Because HTML doesn't contain programming logic such as:

- Conditions
- Loops
- Functions
- Calculations
- Complex data processing

Instead, HTML uses predefined elements and tags to describe the structure of web content.

For example:

```html
<h1>Hello World!</h1>
<p>Welcome to my website.</p>
```

The browser understands that:

- `<h1>` represents a main heading.
- `<p>` represents a paragraph.

HTML describes the content, while other technologies handle different responsibilities.

## 2. The Three Core Technologies of Web Development

Before learning more about HTML, importanteng maintindihan mo muna ang relationship ng HTML, CSS, and JavaScript.

### HTML – Structure

HTML provides the structure of a webpage.

It defines what content exists on the page.

Example:

```html
<h1>My Website</h1>
<p>This is my first website.</p>
<button>Click Me</button>
```

### CSS – Presentation and Design

CSS stands for **Cascading Style Sheets**.

It controls how HTML elements look.

CSS is responsible for:

- Colors
- Fonts
- Backgrounds
- Spacing
- Layouts
- Animations
- Responsive design

Example:

```css
h1 {
    color: blue;
    font-size: 32px;
}

p {
    color: gray;
}
```

### JavaScript – Behavior and Interactivity

JavaScript adds functionality and interactivity to a webpage.

It allows websites to respond to user actions and perform dynamic operations.

Examples:

- Clicking a button
- Opening a dropdown menu
- Validating forms
- Updating content dynamically
- Creating interactive components

Example:

```javascript
alert("Welcome to my website!");
```

### How They Work Together

Think of building a website like building a house:

| Technology | Responsibility | Analogy |
|---|---|---|
| HTML | Structure | Foundation and walls |
| CSS | Design | Paint and decoration |
| JavaScript | Behavior | Electrical systems and functionality |

**Key Takeaway:**

HTML builds the structure, CSS makes it beautiful, and JavaScript makes it interactive.

## 3. How Does HTML Work?

HTML works by providing instructions about the structure of a webpage.

Here's the basic process:

1. A developer writes HTML code.
2. The HTML file is saved with an `.html` extension.
3. The browser reads and parses the HTML.
4. The browser creates a document structure called the DOM.
5. The browser renders the content on the screen.

### What is a Web Browser?

A web browser is an application used to access and display websites.

Examples:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari
- Opera

The browser interprets HTML and displays the webpage to the user.

### What is DOM?

DOM stands for **Document Object Model**.

It is a programming interface that represents an HTML document as a tree-like structure of objects.

The DOM allows JavaScript to access and manipulate HTML elements.

For example, this HTML:

```html
<html>
    <body>
        <h1>Hello World</h1>
        <p>Welcome!</p>
    </body>
</html>
```

Can be represented conceptually as:

```text
Document
└── html
    └── body
        ├── h1
        │   └── "Hello World"
        └── p
            └── "Welcome!"
```

Each element becomes part of the document structure.

## 4. What is an HTML File?

An HTML file is a text file containing HTML markup.

It normally uses the `.html` file extension.

Examples:

- `index.html`
- `about.html`
- `contact.html`
- `services.html`

The `index.html` file is commonly used as the default homepage of a website.

Example:

```text
my-website/
│
├── index.html
├── about.html
├── contact.html
│
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

This is a basic example of how website files can be organized.

## 5. Why is HTML Important?

HTML is one of the foundations of web development.

Without HTML, browsers would not have a standard way to understand the structure and meaning of webpage content.

HTML is also important for:

- **Accessibility:** Semantic HTML helps assistive technologies understand webpage content.
- **SEO:** Proper HTML structure helps search engines understand your content.
- **Maintainability:** Organized HTML makes code easier to read and maintain.
- **Compatibility:** HTML is supported by modern web browsers.

### Key Takeaways

- HTML stands for HyperText Markup Language.
- HTML is a markup language, not a programming language.
- HTML defines the structure of a webpage.
- CSS handles presentation and styling.
- JavaScript handles behavior and interactivity.
- Browsers parse and render HTML documents.
- DOM represents the document as a tree-like structure.
- HTML files commonly use the `.html` extension.

---

# Lesson 02 – HTML Document Structure

**Status:** [ ] Not Started

## 1. What is HTML Document Structure?

HTML Document Structure refers to the standard arrangement of elements inside an HTML document.

Every properly structured HTML page follows a basic document format.

This structure helps browsers understand:

- What type of document is being displayed.
- Where the document starts and ends.
- What metadata belongs to the page.
- What content should appear on the webpage.

Here's a basic HTML document:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
</head>

<body>

    <h1>Hello World!</h1>
    <p>Welcome to my first website.</p>

</body>
</html>
```

Let's break down each part.

## 2. The DOCTYPE Declaration

```html
<!DOCTYPE html>
```

The `DOCTYPE` declaration tells the browser that the document uses modern HTML, specifically the HTML Living Standard (commonly called HTML5).

Important things to remember:

- It is written at the very beginning of the HTML document.
- It is not an HTML element.
- It helps the browser render the document using standards mode.
- It does not require a closing tag.

Without a proper DOCTYPE declaration, browsers may enter Quirks Mode, which can cause differences in how the page is rendered.

## 3. The HTML Element

```html
<html lang="en">
    
</html>
```

The `<html>` element is called the **root element** of an HTML document.

It contains all other HTML elements, except the DOCTYPE declaration.

The `lang="en"` attribute specifies that the primary language of the document is English.

For a Filipino-language document, you can use:

```html
<html lang="fil">
```

For a document primarily written in Filipino and English, choose the language that best represents the main language of the content.

The HTML document is generally divided into two major sections:

1. `<head>`
2. `<body>`

## 4. The Head Element

```html
<head>

</head>
```

The `<head>` element contains metadata and other information about the webpage.

Metadata means information about the document itself.

The content inside `<head>` is generally not displayed as regular page content.

Common elements inside `<head>` include:

### A. Character Encoding

```html
<meta charset="UTF-8">
```

This tells the browser which character encoding should be used to interpret the document.

UTF-8 supports a wide range of characters, including:

- English letters
- Numbers
- Symbols
- Special characters
- Many international characters

It helps prevent text from displaying incorrectly.

### B. Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

This helps webpages display properly on different screen sizes, especially mobile devices.

Let's understand the properties:

- `name="viewport"` identifies the viewport settings.
- `width=device-width` makes the layout viewport match the device's screen width.
- `initial-scale=1.0` sets the initial zoom level.

This is important when creating responsive websites.

### C. Title Element

```html
<title>My First Website</title>
```

The `<title>` element defines the title of the HTML document.

It commonly appears in:

- The browser tab
- Browser bookmarks
- Search engine results, when selected by the search engine

Example:

```html
<title>About Me - My Website</title>
```

Remember that `<title>` belongs inside the `<head>` element.

### D. Linking an External CSS File

```html
<link rel="stylesheet" href="style.css">
```

The `<link>` element connects an external resource to the HTML document.

In this example:

- `rel="stylesheet"` identifies the relationship as a stylesheet.
- `href="style.css"` specifies the location of the CSS file.

### E. Adding a Favicon

```html
<link rel="icon" href="favicon.ico">
```

A favicon is a small icon associated with a website.

It commonly appears in the browser tab beside the page title.

## 5. The Body Element

```html
<body>

</body>
```

The `<body>` element contains the actual content displayed on the webpage.

Unlike the `<head>` element, the content inside `<body>` is generally visible to users.

Common elements inside the body include:

- Headings
- Paragraphs
- Images
- Links
- Lists
- Tables
- Forms
- Buttons
- Navigation menus
- Sections

Example:

```html
<body>

    <h1>Welcome to My Website</h1>

    <p>This is my homepage.</p>

    <a href="https://example.com">Visit Example</a>

</body>
```

## 6. Complete HTML Boilerplate

A boilerplate is a basic starting structure used when creating a new HTML document.

Here's a commonly used HTML5 boilerplate:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link rel="stylesheet" href="css/style.css">
    <link rel="icon" href="favicon.ico">
</head>

<body>

    <header>
        <h1>My Website</h1>
    </header>

    <main>
        <p>Welcome to my website!</p>
    </main>

    <footer>
        <p>Copyright 2026 My Website.</p>
    </footer>

</body>

</html>
```

Notice that the document has a clear hierarchy.

The `<html>` element contains the `<head>` and `<body>` elements.

The `<body>` contains the visible webpage content.

## 7. HTML Comments

HTML comments allow developers to write notes inside their code.

Syntax:

```html
<!-- This is an HTML comment -->
```

Comments are not displayed as webpage content.

Example:

```html
<body>

    <!-- Website Header -->
    <h1>My Website</h1>

    <!-- Main Content -->
    <p>Welcome to my website.</p>

</body>
```

Comments are useful for:

- Explaining code sections.
- Organizing large HTML documents.
- Leaving notes for other developers.
- Temporarily documenting code.

Important: HTML comments are still visible to anyone who views the page source. Do not put passwords or sensitive information inside comments.

### Key Takeaways

- `<!DOCTYPE html>` declares the document type.
- `<html>` is the root element.
- `<head>` contains document metadata and linked resources.
- `<body>` contains the visible webpage content.
- `<meta>` provides document metadata.
- `<title>` defines the document title.
- `<link>` connects external resources.
- HTML comments are written using `<!-- -->`.
- A boilerplate is a reusable starting structure for HTML documents.

---

# Lesson 03 – HTML Elements and Tags

**Status:** [ ] Not Started

## 1. What are HTML Tags?

HTML tags are special keywords enclosed in angle brackets.

They tell the browser what type of element is being used.

Examples:

```html
<h1>
<p>
<div>
<span>
```

Most HTML tags have:

- An opening tag.
- A closing tag.

Example:

```html
<p>This is a paragraph.</p>
```

In this example:

- `<p>` is the opening tag.
- `</p>` is the closing tag.

Notice that the closing tag contains a forward slash `/`.

## 2. What are HTML Elements?

An HTML element is the complete structure consisting of an opening tag, content, and usually a closing tag.

Example:

```html
<h1>Hello World</h1>
```

The parts are:

```text
<h1>         Opening Tag
Hello World  Content
</h1>        Closing Tag
```

Together, they form an HTML element.

### Difference Between Tags and Elements

These two terms are related but not exactly the same.

| Term | Meaning |
|---|---|
| Tag | The markup written inside angle brackets |
| Element | The complete HTML structure |

For example:

```html
<p>Hello World</p>
```

The `<p>` and `</p>` are tags.

The entire `<p>Hello World</p>` structure is an element.

## 3. Opening Tags and Closing Tags

Most HTML elements use opening and closing tags.

### Opening Tag

An opening tag marks the beginning of an element.

Example:

```html
<h1>
```

### Closing Tag

A closing tag marks the end of an element.

Example:

```html
</h1>
```

Example in context:

```html
<h1>My Website</h1>
<p>Welcome to my website.</p>
```

Always remember that the closing tag must match the corresponding opening tag.

## 4. Empty Elements (Void Elements)

Not all HTML elements require closing tags.

Some elements are called **Void Elements**.

Void elements cannot contain child content and do not have closing tags.

Common examples:

| Element | Purpose |
|---|---|
| `<br>` | Creates a line break |
| `<hr>` | Represents a thematic break |
| `<img>` | Embeds an image |
| `<input>` | Creates an input control |
| `<meta>` | Provides metadata |
| `<link>` | Connects external resources |
| `<area>` | Defines an area inside an image map |
| `<source>` | Specifies media resources |
| `<wbr>` | Indicates an optional line-break opportunity |

Example:

```html
<p>Hello<br>World</p>

<hr>

<img src="image.jpg" alt="Sample image">
```

You may sometimes see this syntax:

```html
<br />
<img src="image.jpg" alt="Sample image" />
```

In HTML5, the trailing slash is optional for void elements.

The standard HTML style is commonly written without it:

```html
<br>
<img src="image.jpg" alt="Sample image">
```

## 5. Nested HTML Elements

HTML elements can be placed inside other HTML elements.

This is called **Nesting**.

Example:

```html
<div>
    <h1>Welcome</h1>

    <p>This is my <strong>first website</strong>.</p>
</div>
```

In this example:

- `<div>` is the parent element.
- `<h1>` and `<p>` are child elements of `<div>`.
- `<strong>` is nested inside `<p>`.

Nesting helps organize webpage content into logical sections.

### Important: Proper Nesting

HTML elements should be closed in the correct order.

Correct:

```html
<p>This is <strong>important</strong> text.</p>
```

Incorrect:

```html
<p>This is <strong>important</p></strong>
```

The second example has incorrectly ordered closing tags.

Proper nesting makes HTML easier to read and helps browsers interpret the document correctly.

## 6. Block-Level and Inline Elements

HTML elements have different default display behaviors.

Two common display categories are:

- Block-level elements
- Inline elements

### A. Block-Level Elements

Block-level elements generally start on a new line and occupy the available width of their containing block by default.

Examples:

- `<div>`
- `<p>`
- `<h1>` to `<h6>`
- `<section>`
- `<article>`
- `<header>`
- `<footer>`
- `<ul>`
- `<ol>`

Example:

```html
<h1>Main Heading</h1>
<p>First paragraph.</p>
<p>Second paragraph.</p>
```

Each element normally appears on its own line.

### B. Inline Elements

Inline elements generally flow within the surrounding text and only occupy the space required by their content.

Examples:

- `<span>`
- `<a>`
- `<strong>`
- `<em>`
- `<b>`
- `<i>`
- `<code>`

Example:

```html
<p>
    This is a <strong>very important</strong> message.
</p>
```

The `<strong>` element stays within the paragraph's text flow.

### Block vs Inline

| Feature | Block-Level | Inline |
|---|---|---|
| Starts on a new line | Usually yes | Usually no |
| Takes full available width | Usually yes | No |
| Flows with text | No, generally | Yes |
| Examples | `<div>`, `<p>` | `<span>`, `<a>` |

Important: These are default browser display behaviors. CSS can change an element's display behavior using properties such as `display: block`, `display: inline`, and `display: inline-block`.

## 7. Semantic and Non-Semantic Elements

HTML elements can also be understood based on their meaning.

### A. Semantic Elements

Semantic elements clearly describe their purpose and meaning.

Examples:

| Element | Purpose |
|---|---|
| `<header>` | Introductory content or a section header |
| `<nav>` | Navigation links |
| `<main>` | Main content of the document |
| `<section>` | A thematic section |
| `<article>` | Self-contained content |
| `<aside>` | Related or supplementary content |
| `<footer>` | Footer information |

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
    <section>
        <h2>About Me</h2>
        <p>Welcome to my personal website.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

Semantic HTML helps improve:

- Accessibility
- Code readability
- Document structure
- Search engine understanding

### B. Non-Semantic Elements

Non-semantic elements do not describe the meaning of their content by themselves.

Two common examples:

**`<div>`**

A generic container used to group content, especially when no more suitable semantic element applies.

```html
<div>
    <h2>My Profile</h2>
    <p>This is my profile information.</p>
</div>
```

**`<span>`**

A generic inline container used to group or target a small portion of text.

```html
<p>
    My favorite color is <span>blue</span>.
</p>
```

The `<div>` and `<span>` elements do not provide specific semantic meaning by themselves.

## 8. Common HTML Elements

Here are some commonly used HTML elements:

| Element | Description |
|---|---|
| `<h1>` – `<h6>` | Headings |
| `<p>` | Paragraph |
| `<a>` | Hyperlink |
| `<img>` | Image |
| `<div>` | Generic block container |
| `<span>` | Generic inline container |
| `<strong>` | Strong importance |
| `<em>` | Stress emphasis |
| `<br>` | Line break |
| `<hr>` | Thematic break |
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |

### Key Takeaways

- Tags are markup enclosed in angle brackets.
- Elements are complete HTML structures.
- Most elements have opening and closing tags.
- Void elements do not have closing tags.
- Nesting means placing elements inside other elements.
- Proper nesting is important.
- Block and inline elements have different default display behaviors.
- Semantic elements describe the meaning of content.
- Non-semantic elements such as `<div>` and `<span>` are generic containers.

---

# Lesson 04 – HTML Attributes

**Status:** [ ] Not Started

## 1. What are HTML Attributes?

HTML attributes provide additional information or configuration about an HTML element.

They are written inside the opening tag.

Example:

```html
<a href="https://google.com">Visit Google</a>
```

In this example:

- `<a>` is the HTML element.
- `href` is the attribute name.
- `"https://google.com"` is the attribute value.

Attributes help define how an element behaves or what information it contains.

## 2. Basic Attribute Syntax

The general syntax of an HTML attribute is:

```html
<element attribute="value">Content</element>
```

Example:

```html
<p class="description">This is a paragraph.</p>
```

Breakdown:

- `p` – HTML element.
- `class` – Attribute name.
- `description` – Attribute value.
- `This is a paragraph.` – Element content.

An element can also have multiple attributes.

Example:

```html
<img
    src="profile.jpg"
    alt="My profile picture"
    width="300"
    height="300"
>
```

Here, the `<img>` element has four attributes:

- `src`
- `alt`
- `width`
- `height`

## 3. Common HTML Attributes

### A. href Attribute

The `href` attribute specifies the destination URL of a hyperlink.

It is commonly used with the `<a>` element.

Example:

```html
<a href="https://www.google.com">Visit Google</a>
```

When a user clicks the link, the browser navigates to the specified destination.

### B. src Attribute

The `src` attribute specifies the source or location of an external resource.

It is commonly used with:

- `<img>`
- `<script>`
- `<iframe>`
- `<audio>`
- `<video>`

Example:

```html
<img src="images/profile.jpg" alt="Profile picture">
```

The browser uses the `src` value to locate the image.

### C. alt Attribute

The `alt` attribute provides alternative text for an image.

Example:

```html
<img src="dog.jpg" alt="A brown dog sitting on the grass">
```

The alternative text is useful when:

- An image cannot load.
- A user relies on a screen reader.
- The image needs a text alternative.

Important: The `alt` text should describe the image's purpose or relevant content.

For decorative images that do not add meaningful information, an empty alternative text is generally appropriate:

```html
<img src="decoration.png" alt="">
```

### D. class Attribute

The `class` attribute assigns one or more class names to an HTML element.

It is commonly used for CSS styling and JavaScript element selection.

Example:

```html
<p class="description">
    This is a description.
</p>
```

CSS:

```css
.description {
    color: blue;
    font-size: 18px;
}
```

Multiple elements can share the same class.

```html
<p class="text">First paragraph</p>
<p class="text">Second paragraph</p>
```

An element can also have multiple classes:

```html
<div class="container active">
    Content
</div>
```

### E. id Attribute

The `id` attribute assigns a unique identifier to an HTML element within the document.

Example:

```html
<h1 id="main-title">Welcome</h1>
```

CSS:

```css
#main-title {
    color: red;
}
```

The `id` attribute is useful for:

- Identifying a specific element.
- CSS targeting.
- JavaScript DOM manipulation.
- Linking to a specific section of a page.

Example of an internal page link:

```html
<a href="#about">Go to About Section</a>

<section id="about">
    <h2>About Me</h2>
</section>
```

Important: An `id` should be unique within the HTML document.

### F. style Attribute

The `style` attribute allows developers to apply inline CSS directly to an HTML element.

Example:

```html
<p style="color: blue; font-size: 20px;">
    Hello World!
</p>
```

This applies the following styles:

- `color: blue` changes the text color.
- `font-size: 20px` changes the text size.

Although inline CSS is valid, external stylesheets are generally better for organizing and maintaining larger projects.

### G. title Attribute

The `title` attribute provides advisory information about an element.

Example:

```html
<p title="Additional information">
    Hover over this text.
</p>
```

In many desktop browsers, the title may appear as a tooltip when the user hovers over the element.

Do not rely on this attribute as the only way to provide important information.

### H. target Attribute

The `target` attribute specifies where a linked document should open.

It is commonly used with the `<a>` element.

Example:

```html
<a href="https://google.com" target="_blank">
    Open Google in a New Tab
</a>
```

Common values:

| Value | Description |
|---|---|
| `_self` | Opens in the current browsing context |
| `_blank` | Opens in a new tab or window |
| `_parent` | Opens in the parent browsing context |
| `_top` | Opens in the top-level browsing context |

For external links opened using `_blank`, adding `rel="noopener"` is a good security practice:

```html
<a
    href="https://example.com"
    target="_blank"
    rel="noopener"
>
    Visit Example
</a>
```

## 4. Boolean Attributes

Boolean attributes represent true or false states based on their presence or absence.

If the attribute is present, it is generally considered true.

If it is absent, it is generally considered false.

Examples include:

- `disabled`
- `checked`
- `required`
- `readonly`
- `multiple`
- `autofocus`
- `hidden`

Example:

```html
<input type="text" disabled>
```

The `disabled` attribute prevents the user from interacting with the input normally.

Another example:

```html
<input type="checkbox" checked>
```

The `checked` attribute makes the checkbox checked by default.

A boolean attribute does not need a value such as `"true"`.

Standard HTML syntax:

```html
<button disabled>Submit</button>
```

## 5. Global Attributes

Global attributes are attributes that can be used on most HTML elements.

Common global attributes include:

| Attribute | Purpose |
|---|---|
| `id` | Unique element identifier |
| `class` | Assigns one or more class names |
| `style` | Applies inline CSS |
| `title` | Provides advisory information |
| `hidden` | Hides an element |
| `lang` | Specifies the language |
| `dir` | Specifies text direction |
| `tabindex` | Controls keyboard focus order |
| `contenteditable` | Makes element content editable |
| `data-*` | Stores custom data attributes |

Example:

```html
<p
    id="description"
    class="text"
    lang="en"
    title="Website description"
>
    Welcome to my website.
</p>
```

## 6. Data Attributes

Data attributes allow developers to store custom information directly on HTML elements.

They use the `data-*` naming format.

Example:

```html
<div data-user-id="101" data-role="admin">
    User Information
</div>
```

In this example:

- `data-user-id` stores a user identifier.
- `data-role` stores a role value.

JavaScript can access these values through the `dataset` property.

Example:

```javascript
const element = document.querySelector("div");

console.log(element.dataset.userId);
console.log(element.dataset.role);
```

Output:

```text
101
admin
```

Data attributes are useful for attaching custom information to elements without creating non-standard HTML attributes.

## 7. Attribute Quotation Marks

HTML attribute values should generally be enclosed in quotation marks.

Recommended:

```html
<input type="text" placeholder="Enter your name">
```

Although HTML permits some unquoted attribute values under specific conditions, using quotation marks consistently improves readability and avoids syntax problems.

Both single and double quotation marks are valid:

```html
<p class="description">Hello</p>
```

```html
<p class='description'>Hello</p>
```

Double quotation marks are commonly used in HTML.

### Key Takeaways

- Attributes provide additional information or configuration to HTML elements.
- Attributes are written inside opening tags.
- Attributes generally follow the `name="value"` format.
- `href` defines a link destination.
- `src` specifies a resource location.
- `alt` provides alternative image text.
- `class` assigns reusable class names.
- `id` identifies a unique element.
- Boolean attributes work based on presence or absence.
- Global attributes can be used on most HTML elements.
- `data-*` attributes store custom data.
- Quotation marks are recommended for attribute values.

---

# Lesson 05 – Headings and Paragraphs

**Status:** [ ] Not Started

## 1. HTML Headings

HTML headings are used to define titles and subtitles within a webpage.

HTML provides six heading levels:

- `<h1>` – Highest-level heading
- `<h2>` – Second-level heading
- `<h3>` – Third-level heading
- `<h4>` – Fourth-level heading
- `<h5>` – Fifth-level heading
- `<h6>` – Sixth-level heading

Example:

```html
<h1>Main Heading</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
<h4>Fourth-Level Heading</h4>
<h5>Fifth-Level Heading</h5>
<h6>Sixth-Level Heading</h6>
```

By default, browsers display headings with different font sizes and bold styling.

However, headings are not simply for making text bigger.

Their main purpose is to establish the structure and hierarchy of webpage content.

## 2. Understanding Heading Hierarchy

Heading hierarchy refers to the logical organization of headings within a webpage.

Think of it like organizing a document:

```text
H1 - Main Topic
│
├── H2 - First Section
│   ├── H3 - Subsection
│   └── H3 - Another Subsection
│
├── H2 - Second Section
│   ├── H3 - Subsection
│   └── H3 - Another Subsection
│
└── H2 - Third Section
```

Example:

```html
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>
<p>HTML provides the structure of a webpage.</p>

<h3>CSS</h3>
<p>CSS controls the presentation of a webpage.</p>

<h3>JavaScript</h3>
<p>JavaScript adds interactivity to a webpage.</p>

<h2>Backend Development</h2>

<h3>Server-Side Programming</h3>
<p>Backend development handles server-side operations.</p>
```

This creates a logical content hierarchy.

### Best Practices for Headings

**1. Use headings based on their meaning.**

Choose a heading level based on the importance and hierarchy of the content, not just its visual appearance.

**2. Maintain a logical structure.**

Avoid jumping between heading levels without a meaningful reason.

For example, moving from `<h1>` directly to `<h3>` may indicate that an intermediate heading level is missing.

**3. Use CSS for visual styling.**

If you want to change the size or appearance of a heading, use CSS rather than choosing an incorrect heading level.

**4. Use descriptive headings.**

Headings should clearly describe the content of the section.

**5. Use one main page heading when appropriate.**

A webpage commonly has one primary `<h1>` representing its main topic. HTML does not technically prohibit multiple `<h1>` elements, but a clear heading hierarchy is generally easier to understand and navigate.

## 3. HTML Paragraphs

The `<p>` element is used to define a paragraph.

Paragraphs are commonly used for:

- Descriptions
- Explanations
- Articles
- Blog content
- General text
- Website information

Example:

```html
<p>
    HTML stands for HyperText Markup Language.
    It is used to structure content on the web.
</p>
```

The browser automatically adds default spacing around paragraphs.

You do not need to manually insert spaces or line breaks to separate normal paragraphs.

Example:

```html
<p>This is the first paragraph.</p>

<p>This is the second paragraph.</p>

<p>This is the third paragraph.</p>
```

Each paragraph is displayed as a separate block by default.

## 4. The Difference Between Headings and Paragraphs

Although both elements display text, they have different purposes.

| Feature | Heading | Paragraph |
|---|---|---|
| Purpose | Defines a title or section heading | Defines a block of text |
| Elements | `<h1>` to `<h6>` | `<p>` |
| Content role | Establishes hierarchy | Provides information |
| Default appearance | Usually larger and bold | Normal text |

Example:

```html
<h1>About HTML</h1>

<p>
    HTML is the standard markup language
    used to structure web content.
</p>
```

The heading describes the topic, while the paragraph explains it.

## 5. HTML Line Breaks

The `<br>` element creates a line break within text.

It is a void element, meaning it does not have a closing tag.

Example:

```html
<p>
    Hello World!<br>
    Welcome to HTML.<br>
    Let's learn web development.
</p>
```

The text appears on separate lines.

### When Should You Use `<br>`?

Use `<br>` when a line break is meaningful within the same piece of content.

Common examples:

- Addresses
- Poems
- Song titles or verse formatting
- Short lines of contact information

Avoid using multiple `<br>` elements just to create large spaces between sections.

Use CSS margins and padding for layout and spacing instead.

## 6. HTML Horizontal Rule

The `<hr>` element represents a thematic break between sections of content.

Example:

```html
<h2>About Me</h2>

<p>I am learning web development.</p>

<hr>

<h2>My Skills</h2>

<p>HTML, CSS, and JavaScript.</p>
```

By default, browsers display a horizontal line.

The `<hr>` element is not simply a decorative line. It represents a thematic change or separation in the content.

It is also a void element and does not require a closing tag.

## 7. Text Formatting Elements

HTML provides different elements for representing emphasis, importance, and other text-related meanings.

### A. Strong Element

The `<strong>` element indicates that its content has strong importance, seriousness, or urgency.

```html
<p>
    <strong>Important:</strong> Always save your HTML files.
</p>
```

Browsers commonly display it in bold.

### B. Emphasis Element

The `<em>` element indicates stress emphasis.

```html
<p>
    You <em>must</em> understand HTML fundamentals first.
</p>
```

Browsers commonly display it in italic.

### C. Bold Element

The `<b>` element draws attention to text without necessarily indicating additional importance.

```html
<p>
    This is a <b>bold</b> word.
</p>
```

### D. Italic Element

The `<i>` element represents text set apart from normal prose, such as technical terms or alternative voice.

```html
<p>
    The term <i>HyperText</i> is part of HTML's full name.
</p>
```

### E. Mark Element

The `<mark>` element represents text highlighted for reference or relevance.

```html
<p>
    HTML is a <mark>markup language</mark>.
</p>
```

### F. Small Element

The `<small>` element represents side comments or small print.

```html
<p>
    <small>Terms and conditions apply.</small>
</p>
```

### G. Delete Element

The `<del>` element represents deleted text.

```html
<p>
    Price: <del>₱1,000</del> ₱800
</p>
```

### H. Insert Element

The `<ins>` element represents inserted text.

```html
<p>
    My favorite language is <ins>HTML</ins>.
</p>
```

### I. Subscript Element

The `<sub>` element displays subscript text.

```html
<p>H<sub>2</sub>O</p>
```

Commonly used for chemical formulas.

### J. Superscript Element

The `<sup>` element displays superscript text.

```html
<p>10<sup>2</sup> = 100</p>
```

Commonly used for mathematical expressions and footnote references.

## 8. Combining Headings and Paragraphs

In an actual webpage, headings and paragraphs work together to organize information.

Example:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>About HTML</title>
</head>

<body>

    <h1>Introduction to HTML</h1>

    <p>
        HTML stands for HyperText Markup Language.
        It is the standard markup language used
        to create and structure web pages.
    </p>

    <hr>

    <h2>Why Learn HTML?</h2>

    <p>
        HTML is one of the fundamental technologies
        used in web development.
    </p>

    <h2>HTML, CSS, and JavaScript</h2>

    <h3>HTML</h3>
    <p>HTML provides the structure of a webpage.</p>

    <h3>CSS</h3>
    <p>CSS controls the design and presentation.</p>

    <h3>JavaScript</h3>
    <p>JavaScript adds functionality and interactivity.</p>

</body>

</html>
```

This example demonstrates how headings, paragraphs, and thematic breaks can create a readable and organized webpage.

### Key Takeaways

- HTML provides six heading levels: `<h1>` to `<h6>`.
- Headings establish content hierarchy.
- `<p>` defines a paragraph.
- `<br>` creates a line break.
- `<hr>` represents a thematic break.
- `<strong>` indicates strong importance.
- `<em>` indicates stress emphasis.
- `<b>` and `<i>` have different semantic purposes from `<strong>` and `<em>`.
- `<mark>` highlights relevant text.
- `<small>` represents small print or side comments.
- `<del>` represents deleted text.
- `<ins>` represents inserted text.
- `<sub>` displays subscript text.
- `<sup>` displays superscript text.
- Use proper heading hierarchy to organize webpage content.

---

# Phase 1 – Completion Checklist

Track your progress as you complete each lesson.

- [ ] Lesson 01 – What is HTML?
- [ ] Lesson 02 – HTML Document Structure
- [ ] Lesson 03 – HTML Elements and Tags
- [ ] Lesson 04 – HTML Attributes
- [ ] Lesson 05 – Headings and Paragraphs

## Phase 1 – Learning Goals

After completing Phase 1, you should understand:

- [ ] What HTML is and why it is important.
- [ ] The difference between HTML, CSS, and JavaScript.
- [ ] How browsers interpret and display HTML.
- [ ] The basic structure of an HTML document.
- [ ] The purpose of `DOCTYPE`, `html`, `head`, and `body`.
- [ ] The difference between HTML tags and elements.
- [ ] Opening tags, closing tags, and void elements.
- [ ] Proper HTML nesting.
- [ ] Block-level and inline elements.
- [ ] Semantic and non-semantic elements.
- [ ] How HTML attributes work.
- [ ] Common HTML attributes and their purposes.
- [ ] How to use headings and paragraphs properly.
- [ ] How to organize content using a logical heading hierarchy.

---

**End of Phase 1 – HTML Fundamentals**

**Next:** Phase 2 – HTML Text Formatting, Links, Images, and Lists.