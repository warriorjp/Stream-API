# HTML & CSS Interview Questions and Answers (2026)

**Target:** Full-stack developer interviews | **Experience level:** Around 3–4 years  
**Purpose:** Practical revision notes covering HTML fundamentals, accessibility, CSS layout, responsive design, modern CSS, and scenario-based questions.

---

# Part 1 — HTML

## 1. What is HTML?
HTML (HyperText Markup Language) defines the structure and content of a web page. CSS controls presentation, while JavaScript adds behavior and interactivity.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Website</title>
</head>
<body>
  <h1>Hello World</h1>
  <p>Welcome to my website.</p>
</body>
</html>
```

## 2. What is HTML5?
HTML5 is the modern HTML standard. Important capabilities include semantic elements, native audio/video, improved form controls, and APIs such as canvas. Browser storage APIs such as localStorage are commonly used with modern web applications, though they are Web APIs rather than HTML elements.

## 3. What does `<!DOCTYPE html>` do?
It tells the browser to use standards mode for the document. It is the HTML5 doctype declaration.

## 4. What is the difference between an HTML tag and an element?
A tag is the markup, such as `<p>` or `</p>`. An element is the complete structure, including its tags and content.

## 5. What are block and inline elements?
- **Block elements** normally start on a new line and take the available inline width. Examples: `div`, `p`, `h1`.
- **Inline elements** normally flow within text and take the space their content needs. Examples: `span`, `a`, `strong`.
- CSS can change an element's display behavior.

## 6. What are semantic HTML elements?
Semantic elements describe the meaning or role of content. Examples include `header`, `nav`, `main`, `section`, `article`, `aside`, and `footer`.

Benefits:
- Improve document structure and maintainability.
- Help assistive technologies understand the page.
- Provide useful structure for search engines.

Use `section` for a thematic grouping, generally with a heading. Use `div` when a generic container is appropriate.

## 7. What is the difference between `id` and `class`?
- `id` identifies one unique element in a document and is selected in CSS with `#`.
- `class` can be shared by multiple elements and is selected with `.`.
- Avoid duplicate IDs.

## 8. What is the difference between GET and POST?
- **GET** requests data. Parameters commonly appear in the URL; GET requests are intended to be safe and can be cached.
- **POST** submits data for processing and may change server state. Data is usually sent in the request body.
- POST is not automatically secure. Use HTTPS to protect data in transit.

## 9. What is the difference between `required`, `disabled`, and `readonly`?
- `required`: A value must be provided before a form can pass native validation.
- `disabled`: The control cannot be interacted with and is not submitted with the form.
- `readonly`: The user cannot edit the value, but the control is generally submitted with the form.

## 10. What is the difference between localStorage, sessionStorage, and cookies?

| Feature | localStorage | sessionStorage | Cookies |
|---|---|---|---|
| Lifetime | Until cleared | Page session for that tab | Depends on expiry |
| Typical capacity | Several MB, browser-dependent | Several MB, browser-dependent | About 4 KB per cookie |
| Sent automatically with HTTP requests | No | No | Yes, when applicable |
| JavaScript access | Yes | Yes | Depends on attributes |

- `localStorage` persists across browser restarts until cleared.
- `sessionStorage` is scoped to a tab's page session.
- Cookies can use `HttpOnly`, `Secure`, and `SameSite`.
- Consider XSS and CSRF risks when choosing where to store authentication data. Do not assume JavaScript-accessible storage is safe for sensitive tokens.

## 11. What is the difference between `async` and `defer`?
Both allow an external script to download while HTML parsing continues.

```html
<script src="analytics.js" async></script>
<script src="app.js" defer></script>
```

- `async`: Executes as soon as the download completes. Execution order is not guaranteed. Suitable for independent scripts.
- `defer`: Executes after HTML parsing has finished, before `DOMContentLoaded`. Deferred classic scripts execute in document order.
- Use `defer` when scripts depend on the parsed DOM or on earlier deferred scripts.

## 12. What are `data-*` attributes?
They store custom data on HTML elements. JavaScript can read them through `dataset`.

```html
<button data-user-id="101">View User</button>
```

```javascript
const button = document.querySelector("button");
console.log(button.dataset.userId); // "101"
```

## 13. What is the difference between `alt` and `title` on an image?
- `alt` provides alternative text when an image cannot be seen. It is important for screen-reader users.
- `title` provides advisory information and may appear as a tooltip. It is not a substitute for `alt`.
- For decorative images, use an empty `alt=""`.

## 14. What is the difference between Canvas and SVG?
- **Canvas** is a pixel-based drawing surface. JavaScript draws into it; individual drawn shapes are not normally separate DOM elements.
- **SVG** is vector-based markup. Its shapes are DOM elements and can be styled and interacted with.
- Canvas is useful for frequently updated pixel graphics; SVG is useful for scalable icons, diagrams, and charts.

## 15. What is accessibility in HTML?
Accessibility means making web content usable by people with different abilities, including people using screen readers or keyboard navigation.

Good practices:
- Use semantic HTML.
- Give meaningful images appropriate `alt` text.
- Associate labels with form controls.
- Support keyboard navigation and visible focus.
- Use headings in a logical hierarchy.
- Maintain sufficient color contrast.

## 16. What is ARIA?
ARIA (Accessible Rich Internet Applications) adds accessibility roles, names, and states when native HTML semantics are not sufficient.

```html
<button aria-label="Close dialog">X</button>
```

Prefer native semantic HTML first. Incorrect or unnecessary ARIA can make accessibility worse.

## 17. What is the difference between a `button` and an `a` element?
- Use `<button>` to perform an action, such as submitting a form or opening a dialog.
- Use `<a href="...">` to navigate to another URL or location.

## 18. What is the purpose of the viewport meta tag?
It tells mobile browsers how to set the layout viewport so responsive CSS behaves as intended.

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

## 19. What is the difference between `section`, `article`, and `div`?
- `section`: A thematic grouping of related content, usually with a heading.
- `article`: Self-contained content that could be distributed or reused independently, such as a blog post.
- `div`: Generic container with no semantic meaning.

## 20. What is the difference between `defer` and placing a script at the end of `body`?
Both can avoid blocking much of the initial HTML parsing. `defer` allows the browser to download the script in parallel and execute it after parsing, while a normal script at the end of `body` is encountered and executed there. `defer` also makes script ordering clearer for multiple deferred classic scripts.

---

# Part 2 — CSS

## 21. What is CSS?
CSS (Cascading Style Sheets) controls the presentation and layout of HTML elements, including colors, typography, spacing, positioning, and responsive behavior.

CSS can be applied using inline styles, an internal `<style>` element, or an external stylesheet using `<link>`. External stylesheets are generally preferred for maintainability and reuse.

## 22. Explain the CSS box model.
Every element is laid out as a rectangular box containing:
1. **Content** — text, image, or other content.
2. **Padding** — space between content and border.
3. **Border** — edge around padding and content.
4. **Margin** — space outside the border.

With `box-sizing: content-box`, declared width applies to content only.

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid black;
  margin: 10px;
}
```

Total outer width is 200 + 40 + 10 + 20 = **270px**.

## 23. What is `box-sizing: border-box`?
It makes the declared width and height include content, padding, and border.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

If width is 200px, the border-box width remains 200px. This makes sizing and layout calculations easier.

## 24. Difference between `display: none`, `visibility: hidden`, and `opacity: 0`?
- `display: none`: Element is removed from layout.
- `visibility: hidden`: Element keeps its layout space but is hidden and normally not interactive.
- `opacity: 0`: Element is transparent but still occupies space and may remain interactive and focusable.

If an invisible element must not be interactive, handle pointer and keyboard behavior too; opacity alone does not do that.

## 25. What are CSS selectors?
Selectors target elements to which CSS rules apply.

```css
p { color: red; }                 /* Element */
#header { color: blue; }          /* ID */
.card { padding: 10px; }          /* Class */
input[type="text"] { border: 1px solid; } /* Attribute */
div p { color: green; }           /* Descendant */
div > p { color: orange; }        /* Direct child */
```

## 26. What is CSS specificity?
Specificity helps determine which declaration wins when competing rules apply to the same element and property.

A useful selector-weight model is:
- Inline style.
- ID selectors.
- Class, attribute, and pseudo-class selectors.
- Element and pseudo-element selectors.

The full cascade also considers origin, importance, cascade layers, scoping proximity, and source order. `!important` should not be used as a routine fix.

## 27. Difference between pseudo-class and pseudo-element?
- **Pseudo-class** selects an element based on its state or position: `:hover`, `:focus`, `:active`, `:checked`, `:nth-child()`.
- **Pseudo-element** targets a specific part of an element: `::before`, `::after`, `::first-letter`, `::first-line`.

## 28. Explain CSS position values.
- `static`: Default; follows normal document flow.
- `relative`: Remains in normal flow but can be visually offset.
- `absolute`: Removed from normal flow and positioned relative to its containing block.
- `fixed`: Usually positioned relative to the viewport.
- `sticky`: Behaves like normal flow until a scroll threshold, then sticks within its scrolling container.

## 29. Difference between relative and absolute positioning?
A relatively positioned element keeps its original space in normal flow. An absolutely positioned element is removed from normal flow, so other elements behave as if it does not occupy that space.

## 30. What is `z-index`?
`z-index` controls the stacking order of elements within stacking contexts. A higher value generally appears above a lower one within the same stacking context. A child cannot escape its parent's stacking context merely by having an extremely large `z-index`.

Stacking contexts can be created by properties such as positioned elements with a non-auto `z-index`, transforms, opacity below 1, and several other CSS features.

## 31. What is Flexbox?
Flexbox is a one-dimensional layout system. It arranges items along a main axis (row or column) and aligns them along a cross axis.

```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
}
```

Important properties: `flex-direction`, `justify-content`, `align-items`, `align-content`, `flex-wrap`, `gap`, `flex-grow`, `flex-shrink`, and `flex-basis`.

## 32. Difference between `justify-content` and `align-items`?
`justify-content` distributes/alines items along the main axis. `align-items` aligns items along the cross axis.

For `flex-direction: row`, the main axis is horizontal. For `flex-direction: column`, the main axis is vertical.

## 33. What is the difference between Flexbox and Grid?
Flexbox is primarily one-dimensional: it lays out a row or a column. Grid is two-dimensional: it handles rows and columns together. Use Flexbox for component-level alignment and navigation bars. Use Grid for page layouts, dashboards, and structured two-dimensional layouts. They can be combined.

## 34. How do you center a div horizontally and vertically?

Flexbox:

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

Grid:

```css
.parent {
  display: grid;
  place-items: center;
  min-height: 100vh;
}
```

## 35. What is responsive web design?
Responsive design makes a web page adapt to different viewport sizes and devices using fluid layouts, Flexbox/Grid, media queries, relative units, and responsive images.

## 36. What are media queries?

```css
.container {
  width: 80%;
}

@media (max-width: 768px) {
  .container {
    width: 100%;
  }
}
```

Media queries apply styles when conditions such as viewport width or user preferences match.

## 37. What is mobile-first design?
Mobile-first means writing the base styles for smaller screens, then adding enhancements for wider screens.

```css
.card { width: 100%; }

@media (min-width: 768px) {
  .card { width: 50%; }
}

@media (min-width: 1024px) {
  .card { width: 33.33%; }
}
```

## 38. Explain `px`, `%`, `em`, `rem`, `vh`, and `vw`.
- `px`: CSS pixel.
- `%`: Relative to a relevant reference dimension, often the containing block.
- `em`: Relative to the computed font size of the relevant element; for `font-size`, it is based on the parent's font size.
- `rem`: Relative to the root element's font size.
- `vh`: 1% of the viewport height (modern viewport-unit variants are also available).
- `vw`: 1% of the viewport width.

## 39. Difference between `min-width` and `max-width`?
`min-width` sets a lower bound for an element's width. `max-width` sets an upper bound.

```css
.container {
  width: 100%;
  max-width: 1200px;
  margin-inline: auto;
}
```

## 40. What are CSS custom properties (variables)?
Custom properties store reusable values and are accessed with `var()`.

```css
:root {
  --primary-color: blue;
  --spacing: 16px;
}

button {
  background: var(--primary-color);
  padding: var(--spacing);
}
```

They are useful for themes, consistent design tokens, and maintainability.

## 41. Difference between transition and animation?
A **transition** smoothly changes a property when a state/value changes. An **animation** uses keyframes and can run automatically through multiple stages.

```css
button {
  background: blue;
  transition: background-color 0.3s ease;
}
button:hover { background: red; }
```

```css
@keyframes move {
  from { transform: translateX(0); }
  to { transform: translateX(100px); }
}
.box { animation: move 2s infinite alternate; }
```

## 42. Difference between `display: flex` and `display: inline-flex`?
Both create a flex formatting context for their children. `flex` makes the container block-level; `inline-flex` makes the container inline-level.

## 43. What is CSS overflow?
`overflow` controls how content is handled when it exceeds an element's content box. Common values are `visible`, `hidden`, `clip`, `scroll`, and `auto`.

```css
.box {
  width: 200px;
  height: 100px;
  overflow: auto;
}
```

## 44. What is `object-fit`?
It controls how replaced content such as an image or video fits its box:
- `cover`: Fills the box; may crop.
- `contain`: Shows the whole content; may leave empty space.
- `fill`: Fills the box and may distort the aspect ratio.

## 45. What are `min()`, `max()`, and `clamp()`?
They are CSS sizing functions.

```css
.container { width: min(100%, 1200px); }
.heading { font-size: clamp(24px, 4vw, 48px); }
```

`clamp(minimum, preferred, maximum)` keeps a value between a minimum and maximum, using the preferred value when possible.

## 46. Difference between `:nth-child()` and `:nth-of-type()`?
`:nth-child()` counts an element's position among all element siblings. `:nth-of-type()` counts its position among siblings of the same element type.

## 47. What is the difference between `visibility: hidden` and `opacity: 0`?
Both can make an element visually invisible. `visibility: hidden` normally prevents interaction and removes it from the accessibility tree, while `opacity: 0` leaves the element in layout and it can still receive pointer events or keyboard focus.

---

# Part 3 — Practical CSS Coding Questions

## 48. Center a child horizontally and vertically.

```css
.parent {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
}
```

## 49. Create a responsive two-column layout.

```css
.container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}
```

## 50. Create a circular profile image.

```css
img {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  object-fit: cover;
}
```

## 51. Create a sticky header.

```css
header {
  position: sticky;
  top: 0;
  z-index: 100;
}
```

A sticky element can be constrained by its scrolling ancestor. Check ancestor overflow and available scroll space if it does not stick as expected.

## 52. Create a three-column grid.

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

## 53. Create a responsive card grid without fixed breakpoints.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
```

## 54. Create a button hover effect.

```css
button {
  background: blue;
  transition: background-color 0.3s ease;
}
button:hover { background: darkblue; }
```

For production interfaces, also consider `:focus-visible` and reduced-motion preferences.

---

# Part 4 — Scenario-Based Interview Questions

## 55. A page looks good on desktop but breaks on mobile. How would you debug it?
1. Inspect the viewport using browser DevTools.
2. Verify the viewport meta tag.
3. Look for fixed widths/heights and overflowing content.
4. Inspect media queries and breakpoints.
5. Check Flexbox/Grid wrapping and min-content sizing.
6. Check images, tables, and long text.
7. Test at multiple viewport widths and on real devices where possible.

## 56. Two CSS rules apply to the same element. How do you find which one wins?
Explain the cascade: origin and importance, cascade layer, specificity, scoping proximity where applicable, and source order. Use DevTools' Styles and Computed panels to see the winning declaration and overridden rules.

## 57. How would you make a card layout responsive?

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}
```

This fits as many columns as possible while keeping each card at least 250px wide, subject to available space.

## 58. A modal appears behind another component. How would you debug it?
1. Inspect the modal and overlapping element in DevTools.
2. Check their stacking contexts and `z-index`.
3. Inspect ancestors for properties that create stacking contexts, such as `transform` or opacity.
4. Check whether overflow clips the modal.
5. Consider rendering the modal in a portal or using the native `<dialog>` element.

Do not assume that setting an arbitrarily large `z-index` will solve a stacking-context issue.

## 59. How would you improve frontend rendering and CSS performance?
- Remove unused CSS and avoid duplicated overrides.
- Keep DOM structure understandable.
- Optimize images and use appropriate dimensions.
- Avoid repeatedly forcing synchronous layout through read/write patterns.
- Prefer `transform` and `opacity` for many animations.
- Load critical assets efficiently.
- Test performance using browser DevTools and Lighthouse.

## 60. What accessibility problems do you check before release?
- Missing or incorrect image alt text.
- Form controls without labels.
- Insufficient contrast.
- Keyboard traps or missing keyboard access.
- Missing visible focus styles.
- Incorrect heading order or landmarks.
- Interactive controls implemented as non-interactive elements.
- Missing accessible names for icon-only controls.

---

# Part 5 — Quick Revision

| Topic | Must remember |
|---|---|
| Semantic HTML | Meaningful document structure |
| `id` vs `class` | Unique identifier vs reusable grouping |
| GET vs POST | Retrieval vs submission/processing |
| `async` vs `defer` | Execute when downloaded vs after parsing |
| localStorage vs sessionStorage | Persistent vs tab page session |
| Box model | Content + padding + border + margin |
| `border-box` | Width includes padding and border |
| Specificity | ID > class/attribute/pseudo-class > element |
| Relative vs absolute | Keeps flow space vs removed from flow |
| Flexbox vs Grid | One-dimensional vs two-dimensional |
| `justify-content` | Main axis |
| `align-items` | Cross axis |
| Responsive design | Flexible layouts + media queries |
| `rem` vs `em` | Root font size vs contextual font size |
| Transition vs animation | State change vs keyframes |
| `z-index` | Stacking order within stacking contexts |

---

# Suggested Study Order for a Full-Stack Developer

For a full-stack interview at around 3–4 years of experience:

1. Finish HTML fundamentals and semantic HTML.
2. Be confident with the CSS box model, specificity, positioning, Flexbox, Grid, and responsive design.
3. Practice the six layout coding examples in this file.
4. Spend more preparation time on JavaScript, React, Java/Spring Boot, DSA, SQL, and system design.

**Interview tip:** Do not memorize definitions word-for-word. Explain the concept, give a short example, and mention when you would use it in a real application.
