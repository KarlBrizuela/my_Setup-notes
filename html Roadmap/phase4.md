# Phase 4 – Images and Multimedia



## 📚 Table of Contents

- [Lesson 16 – Adding Images](#lesson-16--adding-images)
- [Lesson 17 – Image Attributes and Alt Text](#lesson-17--image-attributes-and-alt-text)
- [Lesson 18 – Figure and Figcaption](#lesson-18--figure-and-figcaption)
- [Lesson 19 – Audio and Video Elements](#lesson-19--audio-and-video-elements)
- [Lesson 20 – Embedding YouTube and External Content](#lesson-20--embedding-youtube-and-external-content)

---

# Lesson 16 – Adding Images



## 1. What is an HTML Image?

HTML allows developers to display images inside a webpage using the `<img>` element.

Images make websites more visually appealing and help communicate information that may be difficult to explain using text alone.

Common uses of images include:

- Website logos.
- Profile pictures.
- Product photos.
- Illustrations.
- Banners.
- Background-related content.
- Diagrams and infographics.
- Icons and visual content.

Unlike elements such as `<p>` or `<h1>`, the `<img>` element is a void element.

This means it does not need a closing tag.

## 2. Basic Image Syntax

The basic syntax for displaying an image is:

```html
<img src="image.jpg" alt="Description of image">
```

Let's break down the code:

| Part | Description |
|---|---|
| `<img>` | HTML element used to display an image |
| `src` | Specifies the image file location |
| `alt` | Provides alternative text for the image |

Example:

```html
<img src="cat.jpg" alt="A cute orange cat">
```

The browser loads `cat.jpg` and displays it on the webpage.

The `alt` attribute provides a text alternative if the image cannot be displayed or when assistive technology needs to communicate the image's meaning.

## 3. Understanding the src Attribute

The `src` attribute stands for **Source**.

It specifies the location of the image that the browser should load.

Example:

```html
<img src="logo.png" alt="Website Logo">
```

The browser looks for `logo.png` based on the URL resolution rules.

The image can come from different locations.

### A. Image in the Same Directory

Folder structure:

```text
website/
│
├── index.html
└── logo.png
```

HTML:

```html
<img src="logo.png" alt="Website Logo">
```

Since both files are in the same directory, only the filename is needed.

### B. Image in a Subdirectory

Folder structure:

```text
website/
│
├── index.html
│
└── images/
    └── logo.png
```

HTML:

```html
<img src="images/logo.png" alt="Website Logo">
```

The `images/` directory tells the browser where the image is located.

### C. Image in a Parent Directory

Folder structure:

```text
website/
│
├── images/
│   └── logo.png
│
└── pages/
    └── about.html
```

Inside `about.html`:

```html
<img src="../images/logo.png" alt="Website Logo">
```

The `../` moves one directory level upward.

### D. Image from an External Website

You can also load images hosted on another website.

Example:

```html
<img
    src="https://example.com/images/photo.jpg"
    alt="Sample Photo"
>
```

This uses an absolute URL instead of a local file path.

Important: External images depend on the availability and permissions of the hosting website. Some websites may block external embedding.

## 4. Setting Image Width and Height

You can control the displayed dimensions of an image using the `width` and `height` attributes.

Example:

```html
<img
    src="cat.jpg"
    alt="Orange Cat"
    width="300"
    height="200"
>
```

Explanation:

- `width="300"` sets the displayed width to 300 CSS pixels.
- `height="200"` sets the displayed height to 200 CSS pixels.

Specifying the correct dimensions helps the browser reserve space for the image before it finishes loading.

This can reduce unexpected layout movement.

### Important: Preserve the Image Aspect Ratio

An aspect ratio describes the relationship between an image's width and height.

For example:

- 16:9 – Common widescreen format.
- 4:3 – Traditional display format.
- 1:1 – Square format.

If you change an image's width and height without preserving its original aspect ratio, the image may look stretched or compressed.

A common approach is to set dimensions in HTML and use CSS to preserve the aspect ratio:

```html
<img
    src="landscape.jpg"
    alt="Mountain Landscape"
    width="1200"
    height="800"
>
```

```css
img {
    max-width: 100%;
    height: auto;
}
```

This allows the image to scale down while maintaining its proportions.

## 5. Using CSS to Style Images

Although HTML provides basic image attributes, CSS is commonly used to control image appearance.

Example:

```html
<img src="profile.jpg" alt="My Profile" class="profile-image">
```

CSS:

```css
.profile-image {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    object-fit: cover;
}
```

Explanation:

| CSS Property | Purpose |
|---|---|
| `width` | Controls the image width |
| `height` | Controls the image height |
| `border-radius` | Rounds the corners |
| `object-fit` | Controls how the image fits inside its box |

### Understanding object-fit

The `object-fit` property controls how replaced content, such as images and videos, fits within its container.

Common values:

**A. cover**

```css
img {
    width: 300px;
    height: 200px;
    object-fit: cover;
}
```

The image fills the container while maintaining its aspect ratio.

Some parts of the image may be cropped.

**B. contain**

```css
img {
    width: 300px;
    height: 200px;
    object-fit: contain;
}
```

The entire image remains visible inside the container.

However, empty space may appear if the aspect ratios are different.

**C. fill**

```css
img {
    width: 300px;
    height: 200px;
    object-fit: fill;
}
```

The image stretches to fill the container.

This may distort the original image.

## 6. Making Images Responsive

Responsive images automatically adjust according to the available screen space.

This is important because websites are viewed on different devices, such as:

- Desktop computers.
- Laptops.
- Tablets.
- Smartphones.

A common responsive image rule is:

```css
img {
    max-width: 100%;
    height: auto;
}
```

Explanation:

- `max-width: 100%` prevents the image from becoming wider than its container.
- `height: auto` preserves its aspect ratio.

Example:

```html
<img
    src="landscape.jpg"
    alt="Beautiful Mountain Landscape"
    class="responsive-image"
>
```

```css
.responsive-image {
    max-width: 100%;
    height: auto;
    display: block;
}
```

The image can shrink when the available screen width becomes smaller.

## 7. Using the picture Element

HTML also provides the `<picture>` element for responsive image selection.

It allows the browser to choose between different image sources based on conditions.

Example:

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="images/mobile-banner.jpg"
    >

    <source
        media="(max-width: 1200px)"
        srcset="images/tablet-banner.jpg"
    >

    <img
        src="images/desktop-banner.jpg"
        alt="Website Banner"
    >
</picture>
```

Explanation:

- `<picture>` acts as a container for alternative image sources.
- `<source>` provides an alternative image.
- `media` defines the condition for selecting a source.
- `srcset` specifies the image resource.
- `<img>` provides the default or fallback image.

The browser selects an appropriate image based on the available conditions.

The `<picture>` element is useful when you want different image crops or compositions for different screen sizes.

## 8. Understanding srcset and sizes

The `srcset` attribute allows you to provide multiple image files for different display resolutions or widths.

Example:

```html
<img
    src="images/photo-800.jpg"
    srcset="
        images/photo-400.jpg 400w,
        images/photo-800.jpg 800w,
        images/photo-1200.jpg 1200w
    "
    sizes="(max-width: 600px) 100vw, 800px"
    alt="Mountain View"
>
```

### Understanding srcset

The `srcset` attribute lists different versions of an image.

For example:

```text
photo-400.jpg 400w
photo-800.jpg 800w
photo-1200.jpg 1200w
```

The `w` descriptor represents the intrinsic width of each image in pixels.

### Understanding sizes

The `sizes` attribute describes the expected display width of the image under different viewport conditions.

Example:

```html
sizes="(max-width: 600px) 100vw, 800px"
```

This means:

- If the viewport is 600px wide or smaller, the image's display width is expected to be 100% of the viewport width.
- Otherwise, its expected display width is 800px.

The browser uses this information to select an appropriate image resource.

This helps improve image loading efficiency.

## 9. Common Image File Formats

Different image formats are used for different purposes.

| Format | Description | Common Use |
|---|---|---|
| JPEG / JPG | Common lossy compressed image format | Photographs |
| PNG | Supports transparency and lossless compression | Logos and graphics |
| GIF | Supports simple animation | Animated graphics |
| SVG | Vector-based image format | Icons and logos |
| WebP | Modern image format with lossy and lossless compression | General web images |
| AVIF | Modern image format with efficient compression | High-quality web images |

### Raster vs Vector Images

**Raster Images**

Raster images are made up of pixels.

Examples:

- JPG
- PNG
- GIF
- WebP
- AVIF

When enlarged significantly, raster images may become pixelated.

**Vector Images**

Vector images are based on mathematical shapes and paths.

Example:

- SVG

Vector images can scale to different sizes without the same pixelation associated with raster images.

## 10. Best Practices for Adding Images

1. Use meaningful image filenames.
2. Organize image files in a dedicated directory.
3. Use the correct image format for the content.
4. Always provide an appropriate `alt` attribute.
5. Specify image dimensions when possible.
6. Use responsive image styling.
7. Avoid unnecessarily large image files.
8. Compress images when appropriate.
9. Preserve the original image aspect ratio.
10. Use `<picture>` and `srcset` when different image resources are needed.

### Key Takeaways

- The `<img>` element displays images in HTML.
- The `src` attribute specifies the image location.
- The `alt` attribute provides a text alternative.
- The `<img>` element is a void element.
- The `width` and `height` attributes define image dimensions.
- CSS controls image appearance and responsiveness.
- `object-fit` controls how images fit within their containers.
- `<picture>` allows the browser to select between image sources.
- `srcset` provides multiple image resources.
- `sizes` describes the expected rendered image width.
- Common formats include JPG, PNG, SVG, WebP, and AVIF.

---

# Lesson 17 – Image Attributes and Alt Text

**Status:** [ ] Not Started

## 1. Understanding Image Attributes

The `<img>` element supports several attributes that control how an image is loaded, displayed, and interpreted.

These attributes are important for image functionality, performance, accessibility, and responsive design.

Common image attributes include:

- `src`
- `alt`
- `width`
- `height`
- `loading`
- `decoding`
- `fetchpriority`
- `srcset`
- `sizes`
- `usemap`
- `ismap`

Not every attribute is required for every image.

The correct attributes depend on the purpose of the image.

## 2. The src Attribute

The `src` attribute identifies the image resource.

Example:

```html
<img src="images/profile.jpg" alt="Profile Picture">
```

Without a valid source, the browser cannot display the intended image.

The value can be:

- A relative URL.
- An absolute URL.
- A data URL.
- A supported resource URL.

## 3. The alt Attribute

The `alt` attribute stands for **Alternative Text**.

It provides a text alternative that communicates the purpose or meaning of an image.

Example:

```html
<img
    src="dog.jpg"
    alt="A golden retriever playing in a garden"
>
```

The alternative text is useful when:

- The image cannot be loaded.
- A user is using a screen reader.
- Images are unavailable.
- The image contains information that needs a text equivalent.

### Why is Alt Text Important?

Alt text is an important part of web accessibility.

Some users cannot visually perceive images.

Screen readers can use the alternative text to communicate relevant image information.

Without appropriate alternative text, meaningful visual content may become inaccessible.

## 4. Types of Alt Text

The correct alt text depends on the purpose of the image.

### A. Informative Images

Informative images communicate important information.

Example:

```html
<img
    src="sales-chart.png"
    alt="Sales increased from 100 units in January to 250 units in June."
>
```

The alt text communicates the important information contained in the chart.

### B. Decorative Images

Decorative images do not add meaningful information to the content.

For these images, use an empty alt attribute:

```html
<img src="decorative-line.png" alt="">
```

This tells assistive technology that the image can be ignored.

Important: An empty `alt` attribute is different from omitting the `alt` attribute entirely.

### C. Functional Images

Functional images are used as controls or links.

Example:

```html
<a href="index.html">
    <img src="home-icon.png" alt="Home">
</a>
```

The alternative text should communicate the function of the image.

In this example, "Home" describes the link destination or purpose.

### D. Images Containing Text

Sometimes images contain important text.

Example:

```html
<img
    src="event-banner.png"
    alt="Web Development Conference, December 20, 2026, Manila."
>
```

The alternative text should communicate the important information shown in the image.

When possible, important text should be provided as actual HTML text instead of being embedded only inside an image.

## 5. Writing Good Alt Text

Good alternative text should be:

- Clear.
- Concise.
- Relevant.
- Accurate.
- Based on the image's purpose.

Example:

Poor alt text:

```html
<img src="dog.jpg" alt="Image">
```

Better alt text:

```html
<img
    src="dog.jpg"
    alt="Golden retriever sitting on a wooden floor"
>
```

The second example provides meaningful information.

### Avoid Unnecessary Descriptions

You generally do not need to start alternative text with phrases such as:

- "Image of..."
- "Picture of..."
- "Photo of..."

Screen readers already identify the element as an image.

Focus on describing the relevant information instead.

However, context matters. Sometimes mentioning that something is a photograph, illustration, or diagram is useful.

## 6. The width and height Attributes

These attributes define the intrinsic dimensions used for the image's display box.

Example:

```html
<img
    src="images/banner.jpg"
    alt="Website Banner"
    width="1200"
    height="400"
>
```

Providing dimensions helps browsers reserve space before an image loads.

This can improve layout stability.

You can still control responsive behavior using CSS:

```css
img {
    max-width: 100%;
    height: auto;
}
```

## 7. The loading Attribute

The `loading` attribute controls when the browser should load an image.

Common values:

| Value | Description |
|---|---|
| `eager` | Loads the image without lazy-loading delay |
| `lazy` | Delays loading until the image is near the viewport |

Example using eager loading:

```html
<img
    src="hero.jpg"
    alt="Main Website Banner"
    loading="eager"
>
```

Example using lazy loading:

```html
<img
    src="gallery/photo1.jpg"
    alt="Mountain Landscape"
    loading="lazy"
>
```

### Understanding Lazy Loading

Lazy loading means that images are loaded when they are close to becoming visible in the viewport.

This can reduce unnecessary network usage when a webpage contains many images.

Common use cases:

- Image galleries.
- Long articles.
- Product listings.
- Images located farther down the page.

### Important Best Practice

Avoid lazy-loading the main hero image or other important images that appear immediately when the page loads.

These images may be important for the page's initial visual presentation.

## 8. The decoding Attribute

The `decoding` attribute provides a hint to the browser about how image decoding should be handled.

Common values:

| Value | Description |
|---|---|
| `sync` | Requests synchronous decoding |
| `async` | Allows asynchronous decoding |
| `auto` | Lets the browser decide |

Example:

```html
<img
    src="images/photo.jpg"
    alt="Nature Landscape"
    decoding="async"
>
```

This can be useful when handling images that are not critical to the initial presentation.

However, the browser ultimately controls the actual decoding behavior.

## 9. The fetchpriority Attribute

The `fetchpriority` attribute provides a hint about the priority of fetching a resource.

Common values:

- `high`
- `low`
- `auto`

Example:

```html
<img
    src="hero-banner.jpg"
    alt="Main Website Banner"
    fetchpriority="high"
>
```

This tells the browser that the image is important and should receive a higher fetching priority.

Another example:

```html
<img
    src="footer-decoration.jpg"
    alt=""
    loading="lazy"
    fetchpriority="low"
>
```

This provides a lower-priority hint for a less important image.

Use this attribute carefully.

Not every image needs high priority.

## 10. The usemap Attribute

The `usemap` attribute connects an image to an HTML image map.

An image map allows different regions of a single image to become clickable areas.

Example:

```html
<img
    src="workplace.jpg"
    alt="Workplace"
    usemap="#workmap"
>

<map name="workmap">

    <area
        shape="rect"
        coords="34,44,270,350"
        href="computer.html"
        alt="Computer"
    >

    <area
        shape="circle"
        coords="337,300,44"
        href="coffee.html"
        alt="Coffee Cup"
    >

</map>
```

### Understanding the map Element

The `<map>` element defines the image map.

The `name` attribute gives the map a name.

### Understanding the area Element

The `<area>` element defines a clickable region within the image.

Common attributes:

| Attribute | Purpose |
|---|---|
| `shape` | Defines the shape of the clickable region |
| `coords` | Specifies the coordinates of the region |
| `href` | Specifies the destination |
| `alt` | Provides alternative text |

Common shapes include:

- `rect` – Rectangle.
- `circle` – Circle.
- `poly` – Polygon.
- `default` – Entire remaining image area.

Image maps are useful when different parts of a single image need separate links.

## 11. The ismap Attribute

The `ismap` attribute identifies an image as a server-side image map.

Example:

```html
<a href="/map-handler">
    <img
        src="map.jpg"
        alt="Location Map"
        ismap
    >
</a>
```

When a user clicks the image, the browser can send the click coordinates as part of the request URL.

This feature is less commonly used in modern websites.

For most image navigation requirements, client-side image maps using `<map>` and `<area>` are more straightforward.

## 12. Combining Important Image Attributes

Example:

```html
<img
    src="images/featured-product.jpg"
    alt="Black wireless headphones displayed on a white background"
    width="800"
    height="600"
    loading="lazy"
    decoding="async"
>
```

This example combines several attributes:

- `src` loads the image.
- `alt` describes the image.
- `width` and `height` define its dimensions.
- `loading="lazy"` enables lazy loading.
- `decoding="async"` provides an asynchronous decoding hint.

## 13. Common Alt Text Mistakes

### A. Missing Alt Attribute

```html
<img src="profile.jpg">
```

For normal content images, provide an appropriate `alt` attribute.

### B. Using Generic Descriptions

```html
<img src="product.jpg" alt="Photo">
```

This does not communicate useful information.

### C. Repeating Unnecessary Information

```html
<img
    src="dog.jpg"
    alt="Image of a dog image showing a dog"
>
```

This is repetitive and unnecessary.

### D. Describing Irrelevant Details

Alternative text should focus on the image's purpose in context.

Not every visual detail needs to be described.

## 14. Best Practices for Image Attributes

1. Always include the `alt` attribute.
2. Use meaningful descriptions for informative images.
3. Use `alt=""` for purely decorative images.
4. Specify image dimensions when possible.
5. Use `loading="lazy"` for appropriate off-screen images.
6. Avoid lazy-loading important above-the-fold images.
7. Use `fetchpriority="high"` selectively for important images.
8. Use responsive image techniques when needed.
9. Avoid unnecessarily large images.
10. Keep alternative text relevant to the surrounding content.

### Key Takeaways

- The `alt` attribute provides alternative text.
- Alt text improves accessibility.
- Decorative images should generally use `alt=""`.
- Functional images should describe their purpose.
- `width` and `height` help establish image dimensions.
- `loading="lazy"` delays loading until an image is near the viewport.
- `decoding` provides image-decoding hints.
- `fetchpriority` provides resource-priority hints.
- `usemap` connects an image to an image map.
- `ismap` enables server-side image-map behavior.
- Good alt text should be meaningful and relevant.

---

# Lesson 18 – Figure and Figcaption

**Status:** [ ] Not Started

## 1. What are Figure and Figcaption?

HTML provides two semantic elements for grouping visual content with an optional caption:

- `<figure>`
- `<figcaption>`

The `<figure>` element represents self-contained content that is referenced from the main content.

The `<figcaption>` element provides a caption or description for the figure.

These elements are useful for organizing content such as:

- Images.
- Diagrams.
- Charts.
- Illustrations.
- Code examples.
- Videos.
- Other self-contained content.

## 2. Understanding the figure Element

The `<figure>` element groups content that can be referenced independently from the main flow of the document.

Example:

```html
<figure>
    <img
        src="mountain.jpg"
        alt="Mountain covered with snow"
    >
</figure>
```

In this example, the image is placed inside a semantic figure container.

The `<figure>` element does not automatically add a caption.

It simply groups related content.

## 3. Understanding the figcaption Element

The `<figcaption>` element provides a caption for its parent `<figure>`.

Example:

```html
<figure>

    <img
        src="mountain.jpg"
        alt="Snow-covered mountain"
    >

    <figcaption>
        A beautiful snow-covered mountain.
    </figcaption>

</figure>
```

The caption describes the image.

The `<figcaption>` element can appear as the first or last child of a `<figure>` element.

## 4. Figure vs Figcaption

Let's compare their roles.

| Element | Purpose |
|---|---|
| `<figure>` | Groups self-contained content |
| `<figcaption>` | Provides a caption for the figure |

Think of it this way:

- `<figure>` is the container.
- `<figcaption>` is the caption inside that container.

## 5. Using Figure with Images

One of the most common uses is adding captions to images.

Example:

```html
<figure>

    <img
        src="nature.jpg"
        alt="Green forest surrounded by mountains"
        width="600"
    >

    <figcaption>
        A peaceful forest surrounded by mountains.
    </figcaption>

</figure>
```

This is useful for:

- Blog articles.
- News websites.
- Educational content.
- Photography portfolios.
- Documentation.

The caption provides additional context about the image.

## 6. Using Figure with Multiple Images

A single figure can contain multiple related images.

Example:

```html
<figure>

    <img src="before.jpg" alt="Website before redesign">

    <img src="after.jpg" alt="Website after redesign">

    <figcaption>
        Comparison of the website before and after redesign.
    </figcaption>

</figure>
```

The figure groups both images as one related piece of content.

## 7. Using Figure with Code Examples

The `<figure>` element is not limited to images.

It can also be used for code examples.

Example:

```html
<figure>

    <pre>
        <code>
            &lt;h1&gt;Hello World&lt;/h1&gt;
        </code>
    </pre>

    <figcaption>
        Example of an HTML heading element.
    </figcaption>

</figure>
```

Here, the figure represents the code example, while the caption explains what the code demonstrates.

## 8. Using Figure with Charts and Diagrams

You can also use figure elements for charts and diagrams.

Example:

```html
<figure>

    <img
        src="html-structure.png"
        alt="Diagram showing the basic structure of an HTML document"
    >

    <figcaption>
        Figure 1. Basic structure of an HTML document.
    </figcaption>

</figure>
```

This is especially useful for educational materials and technical documentation.

## 9. Styling Figure and Figcaption with CSS

The browser usually applies default spacing to figure elements.

You can customize the appearance using CSS.

HTML:

```html
<figure class="image-card">

    <img
        src="landscape.jpg"
        alt="Beautiful mountain landscape"
    >

    <figcaption>
        Mountain landscape during sunrise.
    </figcaption>

</figure>
```

CSS:

```css
.image-card {
    max-width: 500px;
    margin: 20px auto;
}

.image-card img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 10px;
}

.image-card figcaption {
    margin-top: 10px;
    font-size: 14px;
    color: #666;
    text-align: center;
}
```

Explanation:

- `max-width` limits the maximum container width.
- `margin` controls spacing.
- `width: 100%` makes the image fill its container.
- `height: auto` preserves the aspect ratio.
- `border-radius` rounds the image corners.
- `text-align: center` centers the caption.

## 10. Difference Between Figure and Div

You may wonder why we need `<figure>` when we already have `<div>`.

Both can act as containers, but they have different meanings.

### Using div

```html
<div>
    <img src="photo.jpg" alt="Mountain">
    <p>Mountain during sunrise.</p>
</div>
```

The `<div>` is a generic container.

It does not communicate a specific semantic meaning.

### Using figure

```html
<figure>
    <img src="photo.jpg" alt="Mountain">

    <figcaption>
        Mountain during sunrise.
    </figcaption>
</figure>
```

The `<figure>` element identifies the content as a self-contained figure.

Using the correct semantic element helps browsers and assistive technologies understand document structure.

## 11. Common Mistakes

### A. Using figcaption Outside figure

Incorrect:

```html
<img src="photo.jpg" alt="Mountain">

<figcaption>
    Mountain during sunrise.
</figcaption>
```

A `<figcaption>` should be a child of a `<figure>` element.

Correct:

```html
<figure>
    <img src="photo.jpg" alt="Mountain">

    <figcaption>
        Mountain during sunrise.
    </figcaption>
</figure>
```

### B. Using Figure for Every Container

Not every group of HTML content needs a `<figure>`.

Use it when the content represents a self-contained figure that can be referenced independently.

For ordinary layout containers, `<div>` may be more appropriate.

### C. Using Figcaption for Unrelated Content

The caption should describe or provide context for the content inside its parent figure.

Avoid placing unrelated paragraphs inside a figure simply because you want to use the caption styling.

## 12. Best Practices for Figure and Figcaption

1. Use `<figure>` for self-contained content.
2. Use `<figcaption>` when a caption is needed.
3. Keep captions relevant to their associated content.
4. Use appropriate alternative text for informative images.
5. Remember that a figure does not require a figcaption.
6. Use CSS to customize spacing and appearance.
7. Avoid using figure elements as generic layout containers.

### Key Takeaways

- `<figure>` groups self-contained content.
- `<figcaption>` provides a caption for a figure.
- A figure can contain images, diagrams, charts, and code examples.
- A figure does not always need a caption.
- `<figcaption>` must be inside its parent `<figure>`.
- Semantic HTML communicates the purpose of content.
- `<figure>` and `<div>` are not interchangeable in meaning.

---

# Lesson 19 – Audio and Video Elements

**Status:** [ ] Not Started

## 1. Introduction to HTML Audio and Video

HTML5 introduced native multimedia elements that allow browsers to display audio and video without requiring external plugins.

The two main elements are:

- `<audio>` – Used to embed audio content.
- `<video>` – Used to embed video content.

These elements are commonly used for:

- Music players.
- Podcasts.
- Tutorials.
- Educational videos.
- Recorded presentations.
- Multimedia articles.
- Video demonstrations.

## 2. Understanding the audio Element

The `<audio>` element is used to embed sound content into a webpage.

Basic syntax:

```html
<audio controls>
    <source src="audio/song.mp3" type="audio/mpeg">
</audio>
```

The `controls` attribute tells the browser to display built-in audio controls.

These controls commonly include:

- Play.
- Pause.
- Volume.
- Playback position.

The appearance depends on the browser and operating system.

## 3. Understanding the controls Attribute

The `controls` attribute enables the browser's built-in audio player interface.

Example:

```html
<audio src="audio/music.mp3" controls></audio>
```

Without `controls`, the browser does not display its default playback interface.

This means users may not have an obvious way to control the audio unless you provide custom controls.

For beginner projects, using native controls is usually the simplest approach.

## 4. Understanding the source Element

The `<source>` element allows you to provide multiple media sources.

Example:

```html
<audio controls>

    <source src="audio/music.mp3" type="audio/mpeg">

    <source src="audio/music.ogg" type="audio/ogg">

    Your browser does not support the audio element.

</audio>
```

The browser checks the available sources and selects a supported resource.

### Understanding the type Attribute

The `type` attribute identifies the media type.

Examples:

| File Format | MIME Type |
|---|---|
| MP3 | `audio/mpeg` |
| OGG | `audio/ogg` |
| WAV | `audio/wav` |

Providing the MIME type helps the browser identify the resource format.

## 5. Understanding Common Audio Attributes

The `<audio>` element supports several attributes.

| Attribute | Description |
|---|---|
| `controls` | Displays playback controls |
| `autoplay` | Requests automatic playback |
| `loop` | Repeats the audio |
| `muted` | Starts the audio muted |
| `preload` | Provides a hint about preloading behavior |
| `src` | Specifies the audio resource |

### A. autoplay

```html
<audio src="audio/music.mp3" autoplay controls></audio>
```

This requests automatic playback.

However, browsers commonly restrict autoplay when audio is not muted or when the user has not interacted with the page.

Do not assume autoplay will always work.

### B. loop

```html
<audio src="audio/music.mp3" controls loop></audio>
```

The audio automatically repeats when it reaches the end.

### C. muted

```html
<audio src="audio/music.mp3" controls muted></audio>
```

The audio starts muted.

### D. preload

The `preload` attribute provides a hint about how much media data the browser should load before playback.

Common values:

| Value | Description |
|---|---|
| `none` | Suggests that the browser should not preload media |
| `metadata` | Suggests loading metadata only |
| `auto` | Suggests that the browser may preload the entire resource |

Example:

```html
<audio
    src="audio/music.mp3"
    controls
    preload="metadata"
></audio>
```

The browser is encouraged to load metadata such as the duration without necessarily downloading the entire audio file.

Remember that `preload` is a hint, not an absolute guarantee.

## 6. Understanding the video Element

The `<video>` element is used to embed video content in a webpage.

Basic syntax:

```html
<video controls>
    <source src="videos/sample.mp4" type="video/mp4">
</video>
```

The browser displays the video using its native playback interface.

Common video controls include:

- Play.
- Pause.
- Volume.
- Fullscreen.
- Playback timeline.

The exact controls depend on the browser.

## 7. Common Video Attributes

The `<video>` element supports several important attributes.

| Attribute | Description |
|---|---|
| `controls` | Displays video controls |
| `autoplay` | Requests automatic playback |
| `loop` | Repeats the video |
| `muted` | Starts the video muted |
| `width` | Sets the displayed width |
| `height` | Sets the displayed height |
| `poster` | Specifies an image displayed before playback |
| `preload` | Provides a media preloading hint |
| `playsinline` | Requests inline playback on supported devices |

### A. controls

```html
<video src="videos/tutorial.mp4" controls></video>
```

Displays the native video player controls.

### B. width and height

```html
<video
    src="videos/tutorial.mp4"
    width="640"
    height="360"
    controls
></video>
```

Defines the displayed video dimensions.

### C. poster

The `poster` attribute specifies an image that represents the video before playback begins.

Example:

```html
<video
    src="videos/tutorial.mp4"
    poster="images/video-thumbnail.jpg"
    controls
></video>
```

The poster acts as a preview image.

### D. loop

```html
<video src="videos/animation.mp4" controls loop></video>
```

The video repeats after reaching the end.

### E. muted

```html
<video src="videos/tutorial.mp4" controls muted></video>
```

The video starts with audio muted.

### F. autoplay

```html
<video
    src="videos/background.mp4"
    autoplay
    muted
    loop
    playsinline
></video>
```

This combination is commonly used for background or decorative videos.

Muted autoplay is more likely to be allowed by browsers than autoplay with sound, but playback policies can still vary.

## 8. Understanding Video Source Formats

Different browsers and devices may support different video formats.

Common video formats include:

| Format | MIME Type |
|---|---|
| MP4 | `video/mp4` |
| WebM | `video/webm` |
| OGG | `video/ogg` |

Example:

```html
<video controls width="640">

    <source
        src="videos/sample.mp4"
        type="video/mp4"
    >

    <source
        src="videos/sample.webm"
        type="video/webm"
    >

    Your browser does not support HTML video.

</video>
```

The browser checks the available sources and uses a compatible format when possible.

## 9. Adding Captions and Subtitles with track

The `<track>` element provides timed text tracks for audio and video elements.

It can be used for:

- Subtitles.
- Captions.
- Descriptions.
- Chapters.
- Metadata.

Example:

```html
<video controls width="640">

    <source src="videos/tutorial.mp4" type="video/mp4">

    <track
        src="captions/tutorial-en.vtt"
        kind="captions"
        srclang="en"
        label="English"
        default
    >

</video>
```

### Understanding track Attributes

| Attribute | Description |
|---|---|
| `src` | Location of the text track file |
| `kind` | Type of text track |
| `srclang` | Language of the track |
| `label` | Human-readable track name |
| `default` | Marks the preferred default track |

### Common kind Values

- `subtitles` – Translations or dialogue text.
- `captions` – Dialogue and relevant sound information.
- `descriptions` – Textual descriptions of visual content.
- `chapters` – Navigation chapters.
- `metadata` – Information intended for scripts.

WebVTT files generally use the `.vtt` extension.

Example of a simple WebVTT file:

```text
WEBVTT

00:00:01.000 --> 00:00:04.000
Welcome to this HTML tutorial.

00:00:05.000 --> 00:00:08.000
Today, we will learn about video elements.
```

Captions help make multimedia content more accessible.

## 10. Providing Fallback Content

You can provide fallback text inside audio and video elements.

Example:

```html
<audio controls>
    <source src="audio/podcast.mp3" type="audio/mpeg">

    Your browser does not support the audio element.
</audio>
```

Video example:

```html
<video controls>
    <source src="videos/tutorial.mp4" type="video/mp4">

    Your browser does not support the video element.
</video>
```

This text may be displayed when the browser does not support the media element.

However, modern browsers generally support native audio and video elements.

## 11. Responsive Video Using CSS

Video dimensions should adapt to different screen sizes.

Example:

```html
<video class="responsive-video" controls>
    <source src="videos/tutorial.mp4" type="video/mp4">
</video>
```

CSS:

```css
.responsive-video {
    width: 100%;
    max-width: 800px;
    height: auto;
    display: block;
}
```

This allows the video to shrink according to the available container width.

You can also use `aspect-ratio`:

```css
.video-container {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-container video {
    width: 100%;
    height: 100%;
    object-fit: contain;
}
```

## 12. Audio and Video Accessibility

Multimedia content should be accessible to different types of users.

Important practices include:

- Provide captions for videos containing dialogue.
- Provide transcripts for audio content when appropriate.
- Use descriptive text for important media.
- Avoid autoplaying audio unexpectedly.
- Provide accessible playback controls.
- Make sure captions are synchronized with the media.
- Consider audio descriptions when important visual information is not communicated through dialogue.

Native browser controls are generally preferable to inaccessible custom controls when starting out.

## 13. Common Mistakes

### A. Forgetting the controls Attribute

```html
<audio src="music.mp3"></audio>
```

The browser may not show a visible playback interface.

Use:

```html
<audio src="music.mp3" controls></audio>
```

### B. Incorrect Media File Path

```html
<video src="video.mp4" controls></video>
```

This will fail if the actual file is inside a `videos/` folder.

Correct:

```html
<video src="videos/video.mp4" controls></video>
```

### C. Unsupported Media Format

A browser may not support a particular codec or format.

Providing alternative sources can improve compatibility.

### D. Missing Captions

Videos containing important dialogue should provide appropriate captions.

### E. Relying on Autoplay

Autoplay behavior is controlled by browser policies.

Never assume that autoplay will always work.

## 14. Best Practices for Audio and Video

1. Use `<audio>` for audio content.
2. Use `<video>` for video content.
3. Provide the `controls` attribute when users need playback controls.
4. Use multiple `<source>` elements when appropriate.
5. Provide accurate MIME types.
6. Use `poster` for video previews.
7. Use captions and subtitles when appropriate.
8. Avoid unexpected autoplay with sound.
9. Use responsive CSS.
10. Optimize media files to reduce loading time.
11. Provide transcripts or alternative content when needed.
12. Test media playback on different browsers.

### Key Takeaways

- `<audio>` embeds audio content.
- `<video>` embeds video content.
- `<source>` provides alternative media sources.
- `controls` displays native playback controls.
- `autoplay` requests automatic playback.
- `loop` repeats media.
- `muted` starts media without sound.
- `preload` provides loading hints.
- `poster` displays a video preview image.
- `<track>` provides subtitles, captions, and other timed text.
- WebVTT is a common format for timed text tracks.
- Responsive CSS helps media adapt to different screen sizes.

---

# Lesson 20 – Embedding YouTube and External Content

**Status:** [ ] Not Started

## 1. What is Embedding External Content?

Embedding external content means displaying resources from another website or service directly inside your webpage.

Instead of creating or hosting every media resource yourself, you can display content from an external provider.

Common examples include:

- YouTube videos.
- Google Maps.
- External documents.
- Presentations.
- Third-party widgets.
- Other supported web applications.

HTML commonly uses the `<iframe>` element for this purpose.

## 2. Understanding the iframe Element

The `<iframe>` element stands for **Inline Frame**.

It allows another HTML document or supported external webpage to be displayed inside the current webpage.

Basic syntax:

```html
<iframe src="URL"></iframe>
```

Example:

```html
<iframe
    src="https://example.com"
    width="600"
    height="400"
    title="Example Website"
></iframe>
```

Explanation:

| Attribute | Purpose |
|---|---|
| `src` | Specifies the embedded resource |
| `width` | Defines the iframe width |
| `height` | Defines the iframe height |
| `title` | Provides an accessible description of the iframe |

The iframe creates a separate browsing context inside the current webpage.

## 3. Embedding YouTube Videos

YouTube provides an embed feature that allows videos to be displayed on external websites.

To embed a YouTube video, you typically use an iframe with YouTube's embed URL format.

Example:

```html
<iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video Player"
    allowfullscreen
></iframe>
```

Replace `VIDEO_ID` with the actual video ID.

### Understanding a YouTube Video URL

A normal YouTube URL looks like this:

```text
https://www.youtube.com/watch?v=VIDEO_ID
```

The video ID is the value after `v=`.

For embedding, the URL format becomes:

```text
https://www.youtube.com/embed/VIDEO_ID
```

Example using a placeholder:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="HTML Tutorial"
    width="560"
    height="315"
    allowfullscreen
></iframe>
```

Important: A normal watch URL and an embed URL are not interchangeable in the same way. Use YouTube's embed URL format.

## 4. Understanding Important iframe Attributes

The iframe element supports multiple attributes.

### A. src

Specifies the external document or resource.

```html
<iframe src="https://example.com"></iframe>
```

### B. width and height

Specify the dimensions of the embedded content.

```html
<iframe
    src="https://example.com"
    width="600"
    height="400"
></iframe>
```

### C. title

Provides a descriptive title for the embedded content.

```html
<iframe
    src="https://example.com"
    title="Example Website Preview"
></iframe>
```

This is important for accessibility because assistive technologies can use the title to identify the iframe.

### D. allowfullscreen

Allows the embedded content to request fullscreen mode when supported.

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video"
    allowfullscreen
></iframe>
```

### E. allow

Specifies which features the iframe may use through Permissions Policy-related controls.

Example:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen
></iframe>
```

The permissions requested should match the features needed by the embedded content.

### F. loading

The `loading` attribute controls when the iframe should be loaded.

Common values:

- `eager`
- `lazy`

Example:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video"
    loading="lazy"
></iframe>
```

Lazy loading can improve initial page loading performance when the iframe is not immediately visible.

## 5. Understanding the sandbox Attribute

The `sandbox` attribute applies restrictions to content inside an iframe.

Example:

```html
<iframe
    src="https://example.com"
    sandbox
    title="Sandboxed Content"
></iframe>
```

When used without additional permissions, it applies a restrictive sandbox.

You can selectively allow certain capabilities using sandbox tokens.

Example:

```html
<iframe
    src="https://example.com"
    sandbox="allow-scripts allow-forms"
    title="Sandboxed Content"
></iframe>
```

Common sandbox tokens:

| Token | Purpose |
|---|---|
| `allow-scripts` | Allows scripts to run |
| `allow-forms` | Allows form submission |
| `allow-popups` | Allows popups |
| `allow-downloads` | Allows downloads |
| `allow-same-origin` | Allows the embedded content to retain its origin |

Be careful when using `allow-same-origin` together with `allow-scripts` for content from the same origin. In certain situations, this combination can weaken the security protections provided by sandboxing.

Not every external service works correctly with sandbox restrictions.

Only grant the permissions required by the embedded resource.

## 6. Understanding referrerpolicy

The `referrerpolicy` attribute controls how much referrer information is sent when loading the iframe resource.

Example:

```html
<iframe
    src="https://example.com"
    title="External Website"
    referrerpolicy="strict-origin-when-cross-origin"
></iframe>
```

Some commonly used values include:

- `no-referrer`
- `origin`
- `same-origin`
- `strict-origin`
- `strict-origin-when-cross-origin`

The appropriate value depends on the privacy and functionality requirements of the webpage.

## 7. Making YouTube Embeds Responsive

A common problem with iframes is that fixed width and height values do not automatically adapt to different screen sizes.

CSS can solve this.

HTML:

```html
<div class="video-container">

    <iframe
        src="https://www.youtube.com/embed/VIDEO_ID"
        title="HTML Tutorial"
        allowfullscreen
    ></iframe>

</div>
```

CSS:

```css
.video-container {
    width: 100%;
    aspect-ratio: 16 / 9;
}

.video-container iframe {
    width: 100%;
    height: 100%;
    border: none;
}
```

Explanation:

- `width: 100%` makes the container fill its available width.
- `aspect-ratio: 16 / 9` maintains a widescreen ratio.
- `height: 100%` makes the iframe fill the container.
- `border: none` removes the default iframe border.

This allows the embedded video to adjust to different screen sizes.

## 8. Embedding Google Maps

Google Maps can also be embedded using an iframe.

Example structure:

```html
<iframe
    src="MAP_EMBED_URL"
    width="600"
    height="450"
    style="border:0;"
    loading="lazy"
    allowfullscreen
    title="Google Maps Location"
></iframe>
```

The `MAP_EMBED_URL` should be obtained from the Google Maps Embed feature.

You should not assume that any ordinary Google Maps URL will work as an embed URL.

Depending on the integration method, Google Maps may require a properly configured embed URL or API key.

## 9. Embedding External Documents

Some external services allow documents or presentations to be displayed using an iframe.

Example:

```html
<iframe
    src="DOCUMENT_EMBED_URL"
    width="100%"
    height="500"
    title="Embedded Document"
></iframe>
```

The actual URL depends on the external service.

Not all websites allow their pages to be embedded.

Some websites block iframe embedding through security policies such as:

- `X-Frame-Options`
- Content Security Policy `frame-ancestors`

When a website blocks embedding, the iframe may show an error or refuse to display the content.

This is a security feature and cannot be bypassed simply by changing the HTML.

## 10. Understanding Cross-Origin Restrictions

When an iframe loads content from a different domain, it is considered a cross-origin resource.

For example:

Main website:

```text
https://mysite.com
```

Embedded website:

```text
https://example.com
```

These are different origins.

Browsers enforce the Same-Origin Policy to restrict how documents from different origins interact.

This helps protect users from unauthorized access to information across websites.

For example, JavaScript running on the parent webpage generally cannot freely read the internal document content of a cross-origin iframe.

However, communication between documents can be implemented using supported mechanisms such as `window.postMessage()` with appropriate origin validation.

## 11. Security Considerations When Using iframes

Embedding external content can introduce security and privacy considerations.

Important practices include:

1. Only embed content from trusted providers.
2. Always provide a descriptive `title`.
3. Use `sandbox` when appropriate.
4. Avoid granting unnecessary iframe permissions.
5. Use `loading="lazy"` for off-screen embeds.
6. Understand cross-origin restrictions.
7. Review the privacy implications of third-party content.
8. Follow the official embed instructions of external providers.

Third-party embeds may make network requests to external services and may expose visitor information to those providers.

## 12. Common Mistakes When Embedding Content

### A. Using the Wrong YouTube URL

Incorrect:

```html
<iframe
    src="https://www.youtube.com/watch?v=VIDEO_ID"
></iframe>
```

Correct:

```html
<iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="YouTube Video"
></iframe>
```

### B. Missing the Title Attribute

Avoid:

```html
<iframe src="https://example.com"></iframe>
```

Prefer:

```html
<iframe
    src="https://example.com"
    title="Example Website"
></iframe>
```

### C. Fixed Dimensions Without Responsive Styling

A fixed-width iframe may overflow on smaller screens.

Use responsive CSS to keep the embedded content inside its container.

### D. Embedding a Website That Blocks Iframes

Some websites do not allow their pages to be embedded.

This is controlled by the external website's security configuration.

### E. Granting Too Many Permissions

Avoid giving an iframe permissions that it does not need.

Use only the capabilities required by the embedded content.

## 13. Best Practices for Embedding External Content

1. Use `<iframe>` to embed supported external documents.
2. Use the official embed URL provided by the external service.
3. Always provide a descriptive `title`.
4. Make iframe dimensions responsive.
5. Use `loading="lazy"` for suitable off-screen embeds.
6. Use `sandbox` when appropriate.
7. Grant only necessary iframe permissions.
8. Understand cross-origin security restrictions.
9. Check whether the external provider allows embedding.
10. Consider the privacy and performance impact of third-party content.

### Key Takeaways

- `<iframe>` embeds another document inside a webpage.
- `src` specifies the embedded resource.
- `width` and `height` define iframe dimensions.
- `title` provides an accessible description.
- `allowfullscreen` enables fullscreen requests.
- `allow` controls access to supported iframe features.
- `loading="lazy"` delays loading until the iframe is near the viewport.
- `sandbox` applies security restrictions.
- `referrerpolicy` controls referrer information.
- YouTube uses the `/embed/VIDEO_ID` URL format.
- CSS `aspect-ratio` helps create responsive video embeds.
- Some websites block iframe embedding.
- The Same-Origin Policy restricts cross-origin document access.
- Third-party embeds may affect website performance and privacy.

---

# Phase 4 – Completion Checklist

Track your progress as you complete each lesson.

- [ ] Lesson 16 – Adding Images
- [ ] Lesson 17 – Image Attributes and Alt Text
- [ ] Lesson 18 – Figure and Figcaption
- [ ] Lesson 19 – Audio and Video Elements
- [ ] Lesson 20 – Embedding YouTube and External Content

## Phase 4 – Learning Goals

