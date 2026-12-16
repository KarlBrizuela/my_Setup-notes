# Phase 2 – Text Formatting and Content



## 📚 Table of Contents

- [Lesson 06 – Bold, Italic, Underline and Strong](#lesson-06--bold-italic-underline-and-strong)
- [Lesson 07 – Line Breaks and Horizontal Rules](#lesson-07--line-breaks-and-horizontal-rules)
- [Lesson 08 – Ordered and Unordered Lists](#lesson-08--ordered-and-unordered-lists)
- [Lesson 09 – Nested Lists](#lesson-09--nested-lists)
- [Lesson 10 – HTML Entities and Special Characters](#lesson-10--html-entities-and-special-characters)

---

# Lesson 06 – Bold, Italic, Underline and Strong



## 1. Introduction to HTML Text Formatting

HTML provides different elements for formatting and describing text.

These elements help developers emphasize important information, highlight specific words, and communicate the meaning of text.

Some text formatting elements affect the default visual appearance, while others provide semantic meaning.

For this lesson, we will focus on:

- `<b>` – Bold text
- `<strong>` – Strong importance
- `<i>` – Italic text
- `<em>` – Emphasized text
- `<u>` – Underlined text

Important: Hindi lahat ng text formatting elements ay interchangeable. Kahit magkapareho minsan ang default appearance nila, magkaiba ang semantic purpose nila.

## 2. Bold Text – The `<b>` Element

The `<b>` element is used to draw attention to text without indicating that the text has additional importance.

By default, browsers display the content inside `<b>` in bold.

### Syntax

```html
<b>This is bold text.</b>
```

### Example

```html
<p>
    Welcome to <b>HTML Fundamentals</b>.
</p>
```

Output:

Welcome to **HTML Fundamentals**.

### When to Use `<b>`

Use `<b>` when you want to visually distinguish text without suggesting that it has a higher level of importance.

Examples:

- Keywords
- Product names
- Important terms that need visual attention
- Labels within a paragraph

## 3. Strong Importance – The `<strong>` Element

The `<strong>` element indicates that its content has strong importance, seriousness, or urgency.

By default, browsers usually display `<strong>` content in bold.

### Syntax

```html
<strong>This is important text.</strong>
```

### Example

```html
<p>
    <strong>Warning:</strong> Do not share your password.
</p>
```

Output:

**Warning:** Do not share your password.

### When to Use `<strong>`

Use `<strong>` when the text itself carries additional importance.

Examples:

- Warnings
- Important instructions
- Critical information
- Serious notices

### Difference Between `<b>` and `<strong>`

| Feature | `<b>` | `<strong>` |
|---|---|---|
| Default appearance | Bold | Bold |
| Semantic meaning | Draws attention | Strong importance |
| Indicates importance | Not necessarily | Yes |
| Main purpose | Visual attention | Meaning and importance |

Example:

```html
<p>
    This product is called <b>HTML Guide</b>.
</p>

<p>
    <strong>Important:</strong> Save your work regularly.
</p>
```

Both may look bold, but their meanings are different.

## 4. Italic Text – The `<i>` Element

The `<i>` element represents text set apart from normal prose, such as technical terms, foreign-language phrases, or alternative voice.

By default, browsers usually display the content in italic.

### Syntax

```html
<i>This is italic text.</i>
```

### Example

```html
<p>
    HTML stands for <i>HyperText Markup Language</i>.
</p>
```

### When to Use `<i>`

Common uses include:

- Technical terms
- Foreign-language phrases
- Scientific names
- Alternative voice or mood
- Titles of certain creative works

The `<i>` element does not automatically indicate importance or emphasis.

## 5. Emphasized Text – The `<em>` Element

The `<em>` element represents stress emphasis.

It indicates that a particular word or phrase should receive emphasis when reading the sentence.

By default, browsers usually display it in italic.

### Syntax

```html
<em>This is emphasized text.</em>
```

### Example

```html
<p>
    You <em>must</em> understand HTML before moving to CSS.
</p>
```

The word "must" receives stress emphasis.

### When to Use `<em>`

Use `<em>` when changing the emphasis of a word or phrase affects the meaning or interpretation of the sentence.

Example:

```html
<p>
    I <em>really</em> like HTML.
</p>
```

The word "really" receives emphasis.

### Difference Between `<i>` and `<em>`

| Feature | `<i>` | `<em>` |
|---|---|---|
| Default appearance | Italic | Italic |
| Semantic meaning | Text set apart from normal prose | Stress emphasis |
| Indicates importance | Not necessarily | Adds emphasis |
| Main purpose | Alternative voice or terminology | Emphasizing meaning |

## 6. Underlined Text – The `<u>` Element

The `<u>` element represents text with a non-textual annotation.

By default, browsers display it with an underline.

### Syntax

```html
<u>This is underlined text.</u>
```

### Example

```html
<p>
    Please check the <u>updated information</u>.
</p>
```

### When to Use `<u>`

The `<u>` element can be used for text that needs a special annotation, such as certain spelling-related annotations.

However, it should not be used just to make ordinary text look like a hyperlink.

Why?

Because users commonly associate underlined text with clickable links.

If you only want to underline text for visual purposes, CSS is generally more appropriate.

Example:

```html
<p class="underline-text">
    This text is underlined using CSS.
</p>
```

```css
.underline-text {
    text-decoration: underline;
}
```

## 7. Combining Text Formatting Elements

You can combine different text formatting elements when they have different semantic purposes.

Example:

```html
<p>
    <strong>
        Important:
        <em>Read the instructions carefully.</em>
    </strong>
</p>
```

You can also combine formatting elements with regular content:

```html
<p>
    Welcome to <b>HTML</b>.
    It is <em>important</em> to understand its fundamentals.
</p>
```

Always make sure that elements are properly nested and closed.

## 8. Other Useful Text Formatting Elements

Aside from bold, italic, underline, and strong, HTML provides other elements for working with text.

### A. `<mark>` – Highlighted Text

Represents text that is highlighted because of its relevance.

```html
<p>
    HTML is a <mark>markup language</mark>.
</p>
```

### B. `<small>` – Smaller Text

Represents side comments or small print.

```html
<p>
    <small>Terms and conditions apply.</small>
</p>
```

### C. `<del>` – Deleted Text

Represents text that has been deleted from a document.

```html
<p>
    Original price: <del>₱1,500</del>
</p>
```

### D. `<ins>` – Inserted Text

Represents text that has been inserted into a document.

```html
<p>
    Updated price: <ins>₱1,000</ins>
</p>
```

### E. `<s>` – No Longer Accurate Text

Represents content that is no longer accurate or relevant.

```html
<p>
    <s>Registration is closed.</s>
</p>
```

Unlike `<del>`, `<s>` does not specifically indicate that text was deleted as part of a document edit.

### F. `<sub>` – Subscript

Displays text slightly below the normal text baseline.

```html
<p>
    H<sub>2</sub>O
</p>
```

### G. `<sup>` – Superscript

Displays text slightly above the normal text baseline.

```html
<p>
    10<sup>2</sup> = 100
</p>
```

## 9. Best Practices for Text Formatting

1. Use `<strong>` when the content has strong importance.
2. Use `<em>` when you want to emphasize the meaning of a word or phrase.
3. Use `<b>` for drawing attention without adding importance.
4. Use `<i>` for technical terms, alternative voice, or other appropriate text.
5. Use `<u>` for its semantic annotation purpose, not as a replacement for links.
6. Use CSS when the goal is purely visual styling.
7. Always close and properly nest HTML elements.

### Key Takeaways

- `<b>` draws attention to text without indicating importance.
- `<strong>` indicates strong importance.
- `<i>` represents text set apart from normal prose.
- `<em>` represents stress emphasis.
- `<u>` represents text with a non-textual annotation.
- `<mark>` highlights relevant text.
- `<small>` represents small print or side comments.
- `<del>` represents deleted text.
- `<ins>` represents inserted text.
- `<s>` represents content that is no longer accurate.
- `<sub>` creates subscript text.
- `<sup>` creates superscript text.
- Semantic meaning is more important than default visual appearance.

---

# Lesson 07 – Line Breaks and Horizontal Rules

**Status:** [ ] Not Started

## 1. Introduction to Line Breaks and Horizontal Rules

HTML provides elements that help organize and separate content.

Two commonly used elements are:

- `<br>` – Creates a line break.
- `<hr>` – Represents a thematic break.

Although they may look simple, they serve different purposes.

## 2. The `<br>` Element

The `<br>` element creates a line break inside text.

It moves the following content to the next line without creating a new paragraph.

### Syntax

```html
<br>
```

The `<br>` element is a void element.

This means:

- It does not contain child content.
- It does not have a closing tag.
- It is written as a standalone element.

### Example

```html
<p>
    Hello World!<br>
    Welcome to HTML.<br>
    Let's learn web development.
</p>
```

The text appears on separate lines but remains inside one paragraph.

### Common Uses of `<br>`

The `<br>` element is useful when line breaks are meaningful to the content.

Examples:

**A. Address**

```html
<p>
    123 Main Street<br>
    Manila, Philippines<br>
    1000
</p>
```

**B. Contact Information**

```html
<p>
    Email: example@email.com<br>
    Phone: +63 900 000 0000
</p>
```

**C. Poetry or Lyrics Formatting**

```html
<p>
    The sun is shining bright,<br>
    The stars appear at night,<br>
    The world is full of light.
</p>
```

## 3. Important: Avoid Using Multiple `<br>` Elements for Spacing

Some beginners use multiple `<br>` elements to create large empty spaces.

Example:

```html
<p>First Section</p>

<br><br><br><br>

<p>Second Section</p>
```

Although browsers may display extra spacing, this is not a good approach.

Why?

Because `<br>` is intended for meaningful line breaks, not page layout or spacing.

Use CSS margins and padding instead.

Example:

```html
<div class="section-one">
    <p>First Section</p>
</div>

<div class="section-two">
    <p>Second Section</p>
</div>
```

```css
.section-one {
    margin-bottom: 50px;
}
```

CSS provides better control over spacing and layout.

## 4. The `<hr>` Element

The `<hr>` element represents a thematic break between paragraph-level sections.

It is commonly displayed as a horizontal line.

### Syntax

```html
<hr>
```

Like `<br>`, the `<hr>` element is a void element.

It does not require a closing tag.

### Example

```html
<h2>About Me</h2>

<p>
    I am learning HTML and web development.
</p>

<hr>

<h2>My Skills</h2>

<p>
    HTML, CSS, and JavaScript.
</p>
```

The horizontal rule separates two related but distinct sections of content.

## 5. Styling the `<hr>` Element Using CSS

By default, browsers display the `<hr>` element with a horizontal line.

You can customize its appearance using CSS.

Example:

```html
<hr class="custom-line">
```

```css
.custom-line {
    border: none;
    height: 2px;
    background-color: black;
    margin: 30px 0;
}
```

Explanation:

- `border: none` removes the default border.
- `height: 2px` sets the line thickness.
- `background-color: black` sets the line color.
- `margin: 30px 0` adds vertical spacing.

You can also create a shorter horizontal line:

```css
.custom-line {
    width: 50%;
    border: none;
    height: 2px;
    background-color: gray;
}
```

## 6. Difference Between `<br>` and `<hr>`

| Feature | `<br>` | `<hr>` |
|---|---|---|
| Purpose | Creates a line break | Represents a thematic break |
| Visual result | Moves text to the next line | Usually displays a horizontal line |
| Semantic meaning | Line break within content | Thematic separation |
| Closing tag | None | None |
| Common use | Addresses and poetry | Separating content sections |

### Key Takeaways

- `<br>` creates a line break within content.
- `<hr>` represents a thematic break.
- Both are void elements.
- Neither requires a closing tag.
- Avoid using multiple `<br>` elements for layout spacing.
- Use CSS margins and padding for spacing.
- CSS can customize the appearance of `<hr>`.

---

# Lesson 08 – Ordered and Unordered Lists

**Status:** [ ] Not Started

## 1. Introduction to HTML Lists

HTML lists are used to organize related information into a structured format.

Lists make content easier to read, understand, and navigate.

HTML provides three main list types:

1. Ordered List – `<ol>`
2. Unordered List – `<ul>`
3. Description List – `<dl>`

This lesson focuses mainly on ordered and unordered lists.

## 2. Ordered Lists – `<ol>`

An ordered list is used when the order of items matters.

By default, browsers display ordered lists using numbers.

### Syntax

```html
<ol>
    <li>First Item</li>
    <li>Second Item</li>
    <li>Third Item</li>
</ol>
```

The `<ol>` element defines the ordered list.

The `<li>` element defines each list item.

### Example

```html
<h2>Steps to Create a Website</h2>

<ol>
    <li>Plan the website</li>
    <li>Create the HTML structure</li>
    <li>Add CSS styling</li>
    <li>Implement JavaScript</li>
    <li>Publish the website</li>
</ol>
```

The browser automatically numbers each item.

### Common Uses of Ordered Lists

Ordered lists are useful for:

- Step-by-step instructions
- Tutorials
- Rankings
- Procedures
- Recipes
- Sequential information

## 3. Ordered List Types

The `<ol>` element supports different numbering styles through the `type` attribute.

Common values:

| Value | Description | Example |
|---|---|---|
| `1` | Numbers | 1, 2, 3 |
| `A` | Uppercase letters | A, B, C |
| `a` | Lowercase letters | a, b, c |
| `I` | Uppercase Roman numerals | I, II, III |
| `i` | Lowercase Roman numerals | i, ii, iii |

### Example: Numbers

```html
<ol type="1">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

### Example: Uppercase Letters

```html
<ol type="A">
    <li>Frontend</li>
    <li>Backend</li>
    <li>Database</li>
</ol>
```

### Example: Lowercase Letters

```html
<ol type="a">
    <li>First Topic</li>
    <li>Second Topic</li>
    <li>Third Topic</li>
</ol>
```

### Example: Roman Numerals

```html
<ol type="I">
    <li>Introduction</li>
    <li>Discussion</li>
    <li>Conclusion</li>
</ol>
```

## 4. Ordered List Start Attribute

The `start` attribute specifies the starting number of an ordered list.

Example:

```html
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

The list starts at 5 instead of 1.

This is useful when a list continues from a previous section.

## 5. Ordered List Reversed Attribute

The `reversed` attribute makes the ordered list count downward instead of upward.

Example:

```html
<ol reversed>
    <li>Third Place</li>
    <li>Second Place</li>
    <li>First Place</li>
</ol>
```

The browser displays descending numbers.

You can also combine attributes:

```html
<ol type="1" start="10" reversed>
    <li>Item One</li>
    <li>Item Two</li>
    <li>Item Three</li>
</ol>
```

## 6. Unordered Lists – `<ul>`

An unordered list is used when the order of items does not matter.

By default, browsers display unordered lists using bullet points.

### Syntax

```html
<ul>
    <li>First Item</li>
    <li>Second Item</li>
    <li>Third Item</li>
</ul>
```

### Example

```html
<h2>Programming Languages</h2>

<ul>
    <li>JavaScript</li>
    <li>Python</li>
    <li>Java</li>
    <li>PHP</li>
</ul>
```

Each item appears with a bullet.

### Common Uses of Unordered Lists

Unordered lists are useful for:

- Navigation menus
- Product features
- Skills
- Categories
- Related information
- General collections of items

## 7. Unordered List Styling

By default, unordered lists use disc-shaped bullets.

However, you can customize their appearance using CSS.

Common CSS `list-style-type` values:

| Value | Description |
|---|---|
| `disc` | Filled circle |
| `circle` | Hollow circle |
| `square` | Square bullet |
| `none` | No bullet |

### Example: Disc

```html
<ul style="list-style-type: disc;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

### Example: Circle

```html
<ul style="list-style-type: circle;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

### Example: Square

```html
<ul style="list-style-type: square;">
    <li>HTML</li>
    <li>CSS</li>
</ul>
```

### Example: No Bullets

```html
<ul style="list-style-type: none;">
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
</ul>
```

For larger projects, CSS is generally preferred over inline styles.

## 8. Description Lists – `<dl>`

A description list is used to represent terms and their corresponding descriptions.

It uses three elements:

- `<dl>` – Defines the description list.
- `<dt>` – Defines a term or name.
- `<dd>` – Provides the description or value.

### Example

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language.</dd>

    <dt>CSS</dt>
    <dd>Cascading Style Sheets.</dd>

    <dt>JavaScript</dt>
    <dd>A programming language used to add interactivity to websites.</dd>
</dl>
```

Description lists are useful for:

- Glossaries
- Definitions
- Technical terms
- Metadata
- Question-and-answer style information

## 9. Difference Between Ordered, Unordered, and Description Lists

| Feature | Ordered List | Unordered List | Description List |
|---|---|---|---|
| Element | `<ol>` | `<ul>` | `<dl>` |
| Main purpose | Ordered information | Unordered information | Terms and descriptions |
| Items | `<li>` | `<li>` | `<dt>` and `<dd>` |
| Default appearance | Numbers | Bullets | Indented descriptions |
| Order important? | Usually yes | Usually no | Depends on content |

### Key Takeaways

- `<ol>` creates an ordered list.
- `<ul>` creates an unordered list.
- `<li>` represents an item inside an ordered or unordered list.
- `<dl>` creates a description list.
- `<dt>` defines a term.
- `<dd>` provides a description.
- The `type` attribute changes ordered list numbering styles.
- The `start` attribute specifies the starting number.
- The `reversed` attribute reverses the numbering.
- CSS `list-style-type` controls unordered list markers.

---

# Lesson 09 – Nested Lists

**Status:** [ ] Not Started

## 1. What are Nested Lists?

A nested list is a list placed inside another list item.

It allows developers to create hierarchical or multi-level information.

In simple terms, kapag may main category ka at may subcategories sa ilalim nito, puwede kang gumamit ng nested lists.

Nested lists can be created using:

- Ordered lists inside unordered lists.
- Unordered lists inside ordered lists.
- Ordered lists inside ordered lists.
- Unordered lists inside unordered lists.

## 2. Basic Nested List Structure

A nested list is created by placing another `<ul>` or `<ol>` inside an existing `<li>` element.

Example:

```html
<ul>
    <li>Frontend Development
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>

    <li>Backend Development
        <ul>
            <li>PHP</li>
            <li>Python</li>
            <li>Node.js</li>
        </ul>
    </li>
</ul>
```

### Understanding the Structure

```text
Frontend Development
    ├── HTML
    ├── CSS
    └── JavaScript

Backend Development
    ├── PHP
    ├── Python
    └── Node.js
```

The main categories are the parent list items.

The technologies inside each category are child list items.

## 3. Ordered List Inside an Unordered List

You can combine different list types.

Example:

```html
<ul>
    <li>Frontend Development
        <ol>
            <li>Learn HTML</li>
            <li>Learn CSS</li>
            <li>Learn JavaScript</li>
        </ol>
    </li>

    <li>Backend Development
        <ol>
            <li>Learn Server-Side Programming</li>
            <li>Learn Databases</li>
            <li>Learn APIs</li>
        </ol>
    </li>
</ul>
```

In this example:

- The main categories use bullet points.
- The sub-items use numbers.

This structure is useful when organizing categories with sequential steps.

## 4. Unordered List Inside an Ordered List

An unordered list can also be placed inside an ordered list.

Example:

```html
<ol>
    <li>Frontend Technologies
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>

    <li>Backend Technologies
        <ul>
            <li>PHP</li>
            <li>Python</li>
            <li>Node.js</li>
        </ul>
    </li>
</ol>
```

The main items are numbered, while their sub-items use bullets.

## 5. Multiple Levels of Nested Lists

HTML allows multiple levels of nesting.

Example:

```html
<ul>
    <li>Web Development
        <ul>
            <li>Frontend
                <ul>
                    <li>HTML</li>
                    <li>CSS</li>
                    <li>JavaScript</li>
                </ul>
            </li>

            <li>Backend
                <ul>
                    <li>PHP</li>
                    <li>Python</li>
                    <li>Node.js</li>
                </ul>
            </li>
        </ul>
    </li>
</ul>
```

Conceptual structure:

```text
Web Development
    ├── Frontend
    │   ├── HTML
    │   ├── CSS
    │   └── JavaScript
    │
    └── Backend
        ├── PHP
        ├── Python
        └── Node.js
```

Each level represents a different relationship between parent and child content.

## 6. Important Rule: Proper Nesting

One of the most important rules when creating nested lists is placing the child list inside the correct `<li>` element.

Correct structure:

```html
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
        </ul>
    </li>
</ul>
```

Incorrect structure:

```html
<ul>
    <li>Frontend</li>

    <ul>
        <li>HTML</li>
        <li>CSS</li>
    </ul>
</ul>
```

The second example places the nested list directly inside `<ul>` instead of inside the parent `<li>`.

For proper HTML structure, nested lists should belong to their corresponding list item.

## 7. Styling Nested Lists with CSS

CSS can be used to customize nested list markers and spacing.

Example:

```html
<ul class="main-list">
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>

    <li>Backend
        <ul>
            <li>PHP</li>
            <li>Python</li>
        </ul>
    </li>
</ul>
```

CSS:

```css
.main-list {
    list-style-type: disc;
}

.main-list ul {
    list-style-type: circle;
}
```

This gives the parent list disc markers and the nested list circle markers.

You can also control spacing:

```css
ul {
    padding-left: 30px;
}

li {
    margin-bottom: 8px;
}
```

## 8. Common Uses of Nested Lists

Nested lists are useful for:

- Website navigation menus
- Course outlines
- Product categories
- Documentation structures
- Organizational hierarchies
- Multi-level instructions
- Topic breakdowns

Example: Course Outline

```html
<h2>Web Development Roadmap</h2>

<ol>
    <li>HTML
        <ul>
            <li>HTML Fundamentals</li>
            <li>Text Formatting</li>
            <li>Links and Images</li>
        </ul>
    </li>

    <li>CSS
        <ul>
            <li>CSS Fundamentals</li>
            <li>Selectors</li>
            <li>Flexbox</li>
            <li>Grid</li>
        </ul>
    </li>

    <li>JavaScript
        <ul>
            <li>Variables</li>
            <li>Functions</li>
            <li>DOM Manipulation</li>
        </ul>
    </li>
</ol>
```

This demonstrates how nested lists can organize a larger learning roadmap.

### Key Takeaways

- A nested list is a list inside another list item.
- Nested lists help organize hierarchical information.
- You can combine ordered and unordered lists.
- You can create multiple levels of nesting.
- Always place nested lists inside their corresponding parent `<li>` elements.
- CSS can customize nested list markers and spacing.
- Nested lists are commonly used for navigation, documentation, and course outlines.

---

# Lesson 10 – HTML Entities and Special Characters

**Status:** [ ] Not Started

## 1. What are HTML Entities?

HTML entities are special codes used to represent characters that have special meanings in HTML or characters that are difficult to type directly.

Some characters are reserved by HTML.

For example:

- `<` is used to start an HTML tag.
- `>` is used to end an HTML tag.
- `&` is used to start a character reference.

If you want to display these characters as regular text, you may need to use HTML entities.

Example:

```html
<p>
    5 &lt; 10
</p>
```

The browser displays:

5 < 10

Instead of interpreting `<` as the beginning of an HTML tag, the browser recognizes `&lt;` as the less-than character.

## 2. HTML Entity Syntax

HTML entities generally use one of two formats:

### A. Named Character References

These use a predefined character name.

Syntax:

```html
&entity_name;
```

Example:

```html
&copy;
```

This displays:

©

### B. Numeric Character References

These use a Unicode code point.

There are two forms:

**Decimal:**

```html
&#number;
```

**Hexadecimal:**

```html
&#xnumber;
```

Example:

```html
&#169;
```

Or:

```html
&#xA9;
```

Both represent:

©

Important: A semicolon is recommended at the end of character references.

## 3. Common HTML Entities

Here are commonly used HTML entities:

| Character | Entity Name | Numeric Reference | Description |
|---|---|---|---|
| `&` | `&amp;` | `&#38;` | Ampersand |
| `<` | `&lt;` | `&#60;` | Less than |
| `>` | `&gt;` | `&#62;` | Greater than |
| `"` | `&quot;` | `&#34;` | Double quotation mark |
| `'` | `&apos;` | `&#39;` | Apostrophe |
| `©` | `&copy;` | `&#169;` | Copyright symbol |
| `®` | `&reg;` | `&#174;` | Registered trademark |
| `™` | `&trade;` | `&#8482;` | Trademark |
| `€` | `&euro;` | `&#8364;` | Euro symbol |
| `£` | `&pound;` | `&#163;` | Pound symbol |
| `¥` | `&yen;` | `&#165;` | Yen symbol |
| `¢` | `&cent;` | `&#162;` | Cent symbol |
| `°` | `&deg;` | `&#176;` | Degree symbol |
| `×` | `&times;` | `&#215;` | Multiplication sign |
| `÷` | `&divide;` | `&#247;` | Division sign |

## 4. Why Do We Need HTML Entities?

HTML entities are useful for several reasons.

### A. Displaying Reserved Characters

Some characters have special meanings in HTML syntax.

Example:

```html
<p>
    HTML uses &lt; and &gt; for tags.
</p>
```

Displayed content:

HTML uses < and > for tags.

### B. Displaying Copyright Information

Example:

```html
<footer>
    <p>&copy; 2026 My Website. All rights reserved.</p>
</footer>
```

Displayed content:

© 2026 My Website. All rights reserved.

### C. Displaying Special Symbols

Example:

```html
<p>
    Temperature: 30&deg;C
</p>
```

Displayed content:

Temperature: 30°C

### D. Displaying Currency Symbols

Example:

```html
<p>
    Price: &euro;100
</p>
```

Displayed content:

Price: €100

## 5. Non-Breaking Space – `&nbsp;`

One of the most commonly used HTML entities is `&nbsp;`.

It stands for **Non-Breaking Space**.

A normal space allows the browser to break a line between words when necessary.

A non-breaking space prevents the browser from breaking the line at that particular space.

Example:

```html
<p>
    100&nbsp;PHP
</p>
```

The browser tries to keep `100` and `PHP` together on the same line.

### When to Use `&nbsp;`

It can be useful for:

- Keeping short text combinations together.
- Preventing line breaks between values and their units.
- Preserving specific spacing in limited situations.

However, avoid using repeated `&nbsp;` characters to control general page layout.

Use CSS for proper spacing and layout.

## 6. HTML Entities for Mathematical Symbols

HTML entities can also represent mathematical and comparison symbols.

Examples:

| Character | Entity | Meaning |
|---|---|---|
| `≤` | `&le;` | Less than or equal to |
| `≥` | `&ge;` | Greater than or equal to |
| `≠` | `&ne;` | Not equal |
| `±` | `&plusmn;` | Plus or minus |
| `∞` | `&infin;` | Infinity |
| `√` | `&radic;` | Square root |
| `≈` | `&asymp;` | Approximately equal |

Example:

```html
<p>
    10 &ge; 5
</p>

<p>
    5 &ne; 10
</p>

<p>
    The value is approximately &asymp; 100.
</p>
```

## 7. HTML Entities for Arrows and Symbols

HTML also supports many arrows and other symbols.

Examples:

| Character | Entity | Description |
|---|---|---|
| `←` | `&larr;` | Left arrow |
| `→` | `&rarr;` | Right arrow |
| `↑` | `&uarr;` | Up arrow |
| `↓` | `&darr;` | Down arrow |
| `↔` | `&harr;` | Left-right arrow |
| `•` | `&bull;` | Bullet |
| `…` | `&hellip;` | Horizontal ellipsis |
| `—` | `&mdash;` | Em dash |
| `–` | `&ndash;` | En dash |

Example:

```html
<p>
    Home &rarr; About &rarr; Contact
</p>
```

Displayed content:

Home → About → Contact

## 8. Emojis and Unicode Characters in HTML

Modern HTML supports Unicode characters.

Unicode is a universal character encoding standard that assigns code points to characters from many writing systems and symbol sets.

This means you can display many characters directly inside HTML documents.

Example:

```html
<p>
    Hello World! 👋
</p>

<p>
    I love coding ❤️
</p>

<p>
    Philippines 🇵🇭
</p>
```

You can also use numeric character references.

Example:

```html
<p>
    &#128512;
</p>
```

This represents a smiling face emoji.

### Important: Use UTF-8 Encoding

For proper character support, include the following inside your document's `<head>`:

```html
<meta charset="UTF-8">
```

UTF-8 supports characters from many languages and symbol sets, including emojis.

However, the actual display of a character may depend on the operating system, browser, and available fonts.

## 9. HTML Entities vs Direct Characters

In modern HTML, many special characters can be written directly into the document, provided the document uses an appropriate character encoding such as UTF-8.

Example:

```html
<p>Copyright © 2026</p>
```

You can also write:

```html
<p>Copyright &copy; 2026</p>
```

Both display the copyright symbol.

However, reserved characters such as `<` and `&` must be handled correctly when they are intended to appear as text.

Example:

```html
<p>5 &lt; 10</p>
```

Instead of:

```html
<p>5 < 10</p>
```

The second version can be interpreted as markup rather than ordinary text.

## 10. Practical Example: Using HTML Entities in a Webpage

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>HTML Entities</title>
</head>

<body>

    <h1>HTML Special Characters</h1>

    <p>
        HTML uses &lt; and &gt; to write tags.
    </p>

    <p>
        The ampersand symbol is written as &amp;.
    </p>

    <p>
        Copyright &copy; 2026 My Website.
    </p>

    <p>
        Temperature: 30&deg;C
    </p>

    <p>
        Price: &pound;100
    </p>

    <p>
        10 &ge; 5
    </p>

    <p>
        Welcome to HTML! &#128512;
    </p>

</body>

</html>
```

This example demonstrates how HTML entities can be used to display reserved characters, symbols, and special characters.

## 11. Best Practices for HTML Entities

1. Use entities when displaying reserved HTML characters such as `<` and `&`.
2. Use UTF-8 encoding for broad character support.
3. Use named entities when they improve readability.
4. Use numeric character references when appropriate.
5. Always include the semicolon at the end of character references.
6. Avoid using repeated `&nbsp;` characters for general layout spacing.
7. Use direct Unicode characters when appropriate and supported by your document encoding.
8. Make sure the characters you use are appropriate for your content.

### Key Takeaways

- HTML entities represent special and reserved characters.
- Named entities use the `&name;` format.
- Decimal numeric references use the `&#number;` format.
- Hexadecimal numeric references use the `&#xnumber;` format.
- `&lt;` represents less than.
- `&gt;` represents greater than.
- `&amp;` represents ampersand.
- `&copy;` represents copyright.
- `&nbsp;` represents a non-breaking space.
- Unicode allows HTML documents to display many international characters and symbols.
- UTF-8 is the recommended character encoding for modern HTML documents.

---

# Phase 2 – Completion Checklist

Track your progress as you complete each lesson.

- [ ] Lesson 06 – Bold, Italic, Underline and Strong
- [ ] Lesson 07 – Line Breaks and Horizontal Rules
- [ ] Lesson 08 – Ordered and Unordered Lists
- [ ] Lesson 09 – Nested Lists
- [ ] Lesson 10 – HTML Entities and Special Characters

## Phase 2 – Learning Goals

After completing Phase 2, you should understand:

- [ ] The difference between `<b>` and `<strong>`.
- [ ] The difference between `<i>` and `<em>`.
- [ ] How to use `<u>` properly.
- [ ] Other HTML text formatting elements.
- [ ] How to create line breaks using `<br>`.
- [ ] How to create thematic breaks using `<hr>`.
- [ ] The difference between line breaks and thematic breaks.
- [ ] How to create ordered lists using `<ol>`.
- [ ] How to create unordered lists using `<ul>`.
- [ ] How to create description lists using `<dl>`.
- [ ] How to customize list numbering and markers.
- [ ] How to create nested lists.
- [ ] How to organize multi-level content.
- [ ] What HTML entities are and why they are important.
- [ ] How to display reserved HTML characters.
- [ ] How to use named and numeric character references.
- [ ] How to display Unicode characters and symbols.

---

**End of Phase 2 – Text Formatting and Content**

