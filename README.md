# 📚 My Frontend Notes

> A collection of verified frontend development notes.

## 📋 Table of Contents

- [Chapter 1: HTML Components](#chapter-1-html-components)
- [Chapter 2: CSS & SASS](#chapter-2-css--sass)
- [Chapter 3: Tailwind CSS](#chapter-3-tailwind-css)
- [Chapter 4: React Fundamentals](#chapter-4-react-fundamentals)
- [Chapter 5: Components and Props](#chapter-5-components-and-props)
- [Chapter 6: Handling Events](#chapter-6-handling-events)
- [Chapter 7: Forms and Controlled Components](#chapter-7-forms-and-controlled-components)
- [Chapter 8: React Router](#chapter-8-react-router)
- [Chapter 9: Handling and Debugging](#chapter-9-handling-and-debugging)
- [Chapter 10: Integrating with APIs](#chapter-10-integrating-with-apis)
- [Chapter 11: Unit Testing](#chapter-11-unit-testing)
- [Chapter 12: Storybook & Chromatic](#chapter-12-storybook--chromatic)
- [Chapter 13: Advanced Topics](#chapter-13-advanced-topics)
- [Chapter 14: Redux & SAGA Design Patterns](#chapter-14-redux--saga-design-patterns)
<!-- The table of contents will be automatically updated as chapters are added -->

---

# Chapter 1: HTML Components

HTML (HyperText Markup Language) is the "Skeleton" of every website. It provides the raw structure that browsers use to display content.

## 1. Basic Structure of an HTML Document

**Theory:** Every HTML document requires a specific boilerplate to tell the browser it is an HTML5 document and to set up essential metadata (like page titles and character encoding).

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Webpage</title>
  </head>
  <body>
    <!-- All visible content goes here -->
    <h1>Welcome to My Site</h1>
  </body>
</html>
```

> [!TIP]
> **Understand it as... The Human Body**
>
> - The `<!DOCTYPE>` is the ID card saying you are human.
> - The `<html>` is the skin holding everything in.
> - The `<head>` is the brain (thoughts/info you can't see), and the `<body>` is the physical person that everyone actually sees.

## 2. Common HTML Tags & Usage

**Theory:** Tags are the building blocks of a page. They define the type of content being displayed.

- `<h1>` - `<h6>`: Headings (1 is the most important).
- `<p>`: Paragraphs for text.
- `<img>`: Self-closing tag to embed images (requires `src` and `alt`).
- `<a>`: Anchor tag for links (requires `href`).

```html
<h1>Main Headline</h1>
<p>
  This is a paragraph with a <a href="https://google.com">link to Google</a>.
</p>
<img src="https://via.placeholder.com/150" alt="Sample Image" />
```

**Input / Output:**

- **Input:** The code above.
- **Output:** A large bold title, a block of text with a clickable blue link, and a 150px square image.

## 3. Creating Lists and Tables

**Theory:**

- **Lists:** Used to group related items. `<ul>` is bulleted (Unordered); `<ol>` is numbered (Ordered).
- **Tables:** Used for displaying structured data in rows (`<tr>`) and cells (`<td>` for data, `<th>` for headers).

```html
<!-- List -->
<ul>
  <li>Coffee</li>
  <li>Tea</li>
</ul>

<!-- Table -->
<table border="1">
  <tr>
    <th>Product</th>
    <th>Price</th>
  </tr>
  <tr>
    <td>Laptop</td>
    <td>$999</td>
  </tr>
</table>
```

> [!TIP]
> **Understand it as...**
>
> - **Lists = A Grocery List:** If you don't care about the order, it's a bulleted list (`<ul>`). If you are following a recipe step-by-step, it's an ordered list (`<ol>`).
> - **Tables = An Excel Spreadsheet:** `<tr>` is a horizontal row, and `<td>` is a single little box where you type your data.

## 4. Using HTML Forms for User Input

**Theory:** Forms allow users to interact with your site. They collect data (Input) and send it to a server (Request).

```html
<form action="/submit-form" method="POST">
  <label for="name">Name:</label>
  <input type="text" id="name" name="user_name" placeholder="Type here..." />

  <label for="email">Email:</label>
  <input type="email" id="email" name="user_email" required />

  <button type="submit">Submit</button>
</form>
```

**Input / Output (Req & Response):**

- **Input (User):** User types "Alex" and "alex@mail.com" then clicks Submit.
- **Request (Browser):** Sends a POST request containing `{user_name: "Alex", user_email: "alex@mail.com"}`.
- **Response (Server):** The server processes the data and sends back a response (e.g., "Account Created!").

## 5. Semantic HTML

**Theory:** Semantic tags describe their meaning rather than their appearance. This helps Search Engines (SEO) and screen readers understand the page structure.

**Key Tags:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`.

> [!TIP]
> **Understand it as... Labeling Boxes for a Move**
> You could put everything in plain brown boxes (non-semantic `<div>`). But if you label them "Kitchen Tools" and "Bedroom Clothes" (Semantic tags), anyone knows exactly what is inside without having to open them.

## 6. HTML5 New Tags and Attributes

**Theory:** HTML5 introduced native support for multimedia and better form validation without needing JavaScript.

**New Tags:** `<video>`, `<audio>`, `<canvas>`.
**New Attributes:** `required`, `placeholder`, `autofocus`, `type="date"`.

```html
<video controls width="250">
  <source src="movie.mp4" type="video/mp4" />
  Your browser does not support the video tag.
</video>

<input type="date" required />
<!-- User must pick a date -->
```

> [!TIP]
> **Understand it as... A Smartphone Upgrade**
> Older phones needed a separate camera and MP3 player. A "Smartphone" (HTML5) has the camera (`<video>`) and music player (`<audio>`) built right into it automatically.

---

# Chapter 2: CSS & SASS

While HTML is the skeleton, **CSS (Cascading Style Sheets)** is the skin and clothing. **SASS (Syntactically Awesome Style Sheets)** is a "supercharged" version of CSS that makes writing styles faster and more organized.

## 1. Selectors and Cascading

**Theory:** Selectors target HTML elements. Cascading is the hierarchy used to resolve conflicts. If two rules apply to the same element, the most "specific" one wins.

```css
p {
  color: black;
} /* Specificity: 0,0,1 */
.highlight {
  color: red;
} /* Specificity: 0,1,0 (Wins over 'p') */
#main-text {
  color: blue;
} /* Specificity: 1,0,0 (Wins over all) */
```

> [!TIP]
> **Understand it as... A Uniform Policy**
> A general rule says "Everyone wears white" (Element selector). A more specific rule says "The Soccer Team wears Blue" (Class selector). The Soccer Team will wear Blue because their rule is more specific than the general one.

## 2. Box Model and Layout

**Theory:** Every element is a rectangular box. The total size of an element is calculated by adding: **Content + Padding + Border + Margin**.

```css
.box {
  width: 300px;
  padding: 20px; /* Internal space */
  border: 5px solid; /* The frame */
  margin: 10px; /* External space */
  box-sizing: border-box; /* Makes width include padding/border */
}
```

> [!TIP]
> **Understand it as... A Framed Photo**
>
> - The **Content** is the photo.
> - The **Padding** is the white matting inside the frame.
> - The **Border** is the wooden frame itself.
> - The **Margin** is the empty wall space between this photo and the next one.

## 3. Display and Visibility Properties

**Theory:** These control how an element sits in the document flow.

- `display: block`: Takes up the full width available.
- `display: inline`: Takes up only as much width as its content.
- `display: none`: Removes the element entirely (no space taken).
- `visibility: hidden`: Hides the element, but it still occupies its space.

> [!TIP]
> **Understand it as... The Invisible Man**
>
> - `display: none` is like the man never existed—other people can stand where he was.
> - `visibility: hidden` is like a man wearing an invisibility cloak—you can't see him, but you'll still bump into him if you walk into his space.

## 4. Positioning and Z-Index

**Theory:**

- **Relative:** Moves an element relative to where it would have been.
- **Absolute:** Positions an element relative to its nearest "positioned" parent.
- **Fixed:** Sticks the element to the viewport (doesn't move on scroll).
- **Z-Index:** Controls the "stacking order" (depth) of elements.

```css
.parent {
  position: relative;
}
.child {
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 10; /* Sits on top of other elements */
}
```

## 5. Floating and Clearing

**Theory:** `float` pushes elements to the left or right, allowing text to wrap. `clear` prevents elements from wrapping around a float. (Note: Modern layouts use Flex/Grid, but this is essential for legacy code).

> [!TIP]
> **Understand it as... Magazine Layout**
> A "Float" is like a photo pushed to the left so text flows around it. "Clearing" is like starting a new paragraph that is forced to start under the photo instead of beside it.

## 6. Text and Font Properties

**Theory:** Controls the typography of the page.

- `font-family`: The typeface (e.g., 'Roboto', sans-serif).
- `font-weight`: Thickness of the text (e.g., 700 for bold).
- `line-height`: Vertical spacing between lines.

## 7. Backgrounds and Borders

**Theory:**

- **Backgrounds:** Can be color, image, or linear-gradient.
- **Borders:** Defined by width, style (solid, dashed, dotted), and color. Use `border-radius` for rounded corners.

```css
.card {
  background: linear-gradient(to right, red, yellow);
  border: 2px dashed #000;
  border-radius: 15px; /* Rounded corners */
}
```

## 8. Transitions and Animations

**Theory:**

- **Transitions:** Smoothly change a property (e.g., color) when a state changes (e.g., `:hover`).
- **Animations:** Use `@keyframes` to create complex, multi-stage movements.

```css
.btn {
  transition: background-color 0.3s ease;
}
.btn:hover {
  background-color: blue;
}
```

## 9. Media Queries (Responsive Design)

**Theory:** Applies CSS rules only if certain conditions are met, such as screen width.

```css
/* Tablet and Mobile view */
@media (max-width: 768px) {
  .sidebar {
    display: none; /* Hide sidebar on small screens */
  }
}
```

## 10. CSS Grid and Flexbox

**Theory:**

- **Flexbox:** 1-Dimensional layout (Items in a single row or column).
- **Grid:** 2-Dimensional layout (Items in rows AND columns).

**Input (Flexbox):**

```css
.nav {
  display: flex;
  justify-content: space-around; /* Distribute items evenly */
  align-items: center; /* Vertical center */
}
```

## 11. CSS Preprocessors (SASS/SCSS)

**Theory:** A language that compiles into CSS. It allows Variables, Nesting, and Mixins (reusable blocks).

**Code Snippet (SASS):**

```scss
$primary-color: #ff5733;

.nav {
  background: $primary-color;
  ul {
    margin: 0;
    li {
      display: inline-block;
    }
  }
}
```

> [!TIP]
> **Understand it as... A Power Tool**
> Writing plain CSS is like using a manual screwdriver. SASS is like a power drill—it does the same job, but it's much faster and more organized once you know how to trigger the trigger.

# Chapter 3: Tailwind CSS

**Tailwind CSS** is a utility-first CSS framework. Unlike traditional CSS where you write custom classes like `.btn-blue`, Tailwind provides low-level utility classes that you apply directly in your HTML to build designs.

## 1. Utility-First Fundamentals

**Theory:** Instead of jumping back and forth between an HTML file and a CSS file, you build your UI by composing small, single-purpose classes directly on the elements.

**Code Snippet (Comparison):**

```html
<!-- Traditional CSS -->
<div class="my-custom-card">Hello</div>

<!-- Tailwind CSS -->
<div class="bg-blue-500 p-4 text-white rounded-lg shadow-md">Hello</div>
```

> [!TIP]
> **Understand it as... Legos vs. Sculpting**
>
> - **Traditional CSS** is like sculpting a statue from a single block of clay (one big custom class).
> - **Tailwind** is like building with **Legos**. You have small, pre-made bricks (classes for color, spacing, size) and you snap them together to build whatever you want.

## 2. Layout & Spacing (Padding/Margin)

**Theory:** Tailwind uses a numeric scale for spacing (0.25rem per unit).

- `p-`: Padding (e.g., `p-4` = 1rem).
- `m-`: Margin.
- `x` and `y` modifiers: `px-4` (padding left & right), `my-2` (margin top & bottom).

```html
<div class="m-8 p-10 bg-gray-100">
  This box has a large outer margin and internal padding.
</div>
```

## 3. Flexbox & Grid in Tailwind

**Theory:** Tailwind makes complex layouts much faster by turning display properties into simple classes.

**Code Snippet (Flexbox):**

```html
<div class="flex items-center justify-between">
  <div>Logo</div>
  <nav>Links</nav>
</div>
```

**Code Snippet (Grid):**

```html
<div class="grid grid-cols-3 gap-4">
  <div>1</div>
  <div>2</div>
  <div>3</div>
</div>
```

## 4. Responsive Design (Breakpoints)

**Theory:** Tailwind uses mobile-first design. You apply a base style, then use prefixes like `md:`, `lg:`, or `xl:` to change it for larger screens.

```html
<div class="w-full md:w-1/2 lg:w-1/3 bg-red-500 md:bg-blue-500">
  I am red on mobile, blue on tablets, and get narrower on desktops.
</div>
```

> [!TIP]
> **Understand it as... The Transformer**
> It’s like a car that knows how to change its shape based on the road it’s on. By default, it’s a compact car (`w-full`), but when the road gets wider (`md:`), it transforms into a truck.

## 5. Hover, Focus, and Other States

**Theory:** Interactive states are handled with prefixes, just like media queries. No need to write `:hover` in a separate CSS file.

```html
<button class="bg-blue-500 hover:bg-blue-700 focus:outline-none focus:ring-2">
  Click Me
</button>
```

## 6. The Configuration File (tailwind.config.js)

**Theory:** This is where you customize your theme. You can add your own colors, fonts, and breakpoints here to keep your design system consistent.

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        brand: "#3b82f6",
      },
    },
  },
};
```

## 7. Input & Output (The Build Process)

**Theory:** Tailwind is a PostCSS plugin. It scans your HTML files, finds the classes you used, and generates a tiny CSS file containing only those classes.

**Input / Output:**

- **Input:** You write `<div class="p-4 bg-red-500">`.
- **Processing:** Tailwind sees `p-4` and `bg-red-500`.
- **Output:** A final CSS file that includes only the code for those two specific classes, making your website load incredibly fast.

# Chapter 4: React Fundamentals

**React** is a JavaScript library for building user interfaces. It focuses on breaking the UI into small, isolated pieces called **Components** that manage their own state.

## 1. Component-Based Architecture

**Theory:** Instead of writing one giant HTML file, React allows you to build small, reusable pieces of UI. These components can be nested inside one another to create complex applications.

```javascript
function Navbar() {
  return <nav>My Logo</nav>;
}

function App() {
  return (
    <div>
      <Navbar /> <!-- Reusing the Navbar component -->
      <h1>Welcome to React</h1>
    </div>
  );
}
```

> [!TIP]
> **Understand it as... Lego Bricks**
> Instead of building a castle out of one giant block of plastic, you build it using many small bricks. If the "Door" brick breaks, you only fix that one piece without rebuilding the whole castle.

## 2. JSX (JavaScript XML)

**Theory:** JSX is a syntax extension for JavaScript that looks like HTML. It allows you to write your UI structure directly inside your JavaScript logic.

**Difference from HTML:** Use `className` instead of `class`, and use camelCase for attributes (e.g., `onClick`).

```javascript
const name = "Alex";
const element = <h1 className="title">Hello, {name}</h1>;
// The curly braces {} allow us to inject JS variables into the UI
```

> [!TIP]
> **Understand it as... A Smart Blueprint**
> HTML is a regular blueprint. JSX is a "Smart Blueprint" that can change its own lines based on instructions (JavaScript) written right on the page.

## 3. Virtual DOM

**Theory:** The DOM is the browser's "map" of the page. Updating it is slow. React creates a "Virtual" copy in memory. When something changes, React compares the Virtual DOM to the real one and only updates the specific parts that changed.

> [!TIP]
> **Understand it as... The Painter's Sketch**
> Imagine a painter wants to change the color of a flower in a massive mural. Instead of repainting the whole wall (Real DOM), they sketch the change on a small notepad first (Virtual DOM) to see exactly what needs to move, then only paint over that one specific flower.

## 4. Props and State

**Theory:**

- **Props (Properties):** Data passed from a parent component to a child (Read-only).
- **State:** Data managed inside a component that can change over time (Triggers a re-render).

```javascript
import React, { useState } from "react";

function Greeting(props) {
  return <h2>Hello, {props.userName}!</h2>; // Using Props
}

function Counter() {
  const [count, setCount] = useState(0); // Using State

  return (
    <div>
      <Greeting userName="Alex" /> {/* Passing a Prop */}
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

**Input / Output:**

- **Input:** User clicks the "Increment" button.
- **Internal Process:** `setCount` updates the state from 0 to 1.
- **Output (Visual):** React re-renders the component, and the text instantly updates to "You clicked 1 times."

> [!TIP]
> **Understand it as...**
>
> - **Props = A Gift:** Your parents give you a gift (Props). You cannot change what the gift is; you just use it.
> - **State = Your Mood:** Your mood is internal. You can change it yourself from "Happy" to "Excited," and that change reflects on your face (the UI).

## 5. Lifecycle Methods (Hooks)

**Theory:** Components go through a "life" cycle: they are created (Mount), updated, and destroyed (Unmount). In modern React, we use the `useEffect` hook to tap into these stages.

```javascript
import React, { useEffect } from "react";

function Timer() {
  useEffect(() => {
    console.log("Component Mounted!"); // Runs when the component appears

    return () => {
      console.log("Component Unmounted!"); // Runs when the component disappears
    };
  }, []); // Empty array means "Run only once"

  return <div>I am a Timer</div>;
}
```

> [!TIP]
> **Understand it as... Stages of a Plant**
>
> - **Mounting:** Planting the seed (The component appears on screen).
> - **Updating:** Watering the plant (The component's data changes).
> - **Unmounting:** Removing the plant from the garden (The component is removed from the screen).

# Chapter 5: Components and Props

In this chapter, we explore the two types of components in React and master the flow of data through **Props** and the management of internal data through **State**.

## 1. Functional vs. Class-Based Components

**Theory:**

- **Functional Components:** These are simple JavaScript functions that return JSX. Since the introduction of Hooks (like `useState`), they are the industry standard.
- **Class Components:** The older way to write components using ES6 classes. They require `extends React.Component` and a `render()` method.

```javascript
// 1. Functional Component (Modern)
function WelcomeMessage() {
  return <h1>Hello from a Function!</h1>;
}

// 2. Class Component (Legacy)
class GoodbyeMessage extends React.Component {
  render() {
    return <h1>Goodbye from a Class!</h1>;
  }
}
```

> [!TIP]
> **Understand it as... Automatic vs. Manual Cars**
>
> - **Class Component:** Like a **manual car**—you have to handle more "gears" (lifecycle methods, `this` binding).
> - **Functional Component:** Like an **automatic car**—it’s newer, easier to drive, and handles most of the complex work for you under the hood.

## 2. Difference Between Props and State

**Theory:** This is the most critical distinction in React.

- **Props:** Short for "Properties." They are passed into a component from the outside (like function arguments). They are read-only.
- **State:** Data that is created and managed inside the component. It is mutable (changeable) and triggers a re-render when it changes.

| Feature         | Props                       | State                          |
| :-------------- | :-------------------------- | :----------------------------- |
| **Origin**      | External (Passed by Parent) | Internal (Owned by Component)  |
| **Changeable?** | No (Read-only)              | Yes (via setter function)      |
| **Purpose**     | To configure the component  | To track user interaction/data |

## 3. Using Props to Pass Data

**Theory:** React uses **"Unidirectional Data Flow"**. This means data only flows **downwards** from Parent to Child. The parent provides data, and the child receives it via a props object.

```javascript
// The Child
function UserProfile(props) {
  return <p>Username: {props.name}</p>;
}

// The Parent
function App() {
  return (
    <div>
      <UserProfile name="CyberNinja99" />
      <UserProfile name="ReactMaster" />
    </div>
  );
}
```

**Input / Output:**

- **Input:** The Parent passes the string "CyberNinja99" into the `name` attribute.
- **Output:** The screen displays: "Username: CyberNinja99".

> [!TIP]
> **Understand it as... A Restaurant Order**
> You (the Parent) tell the Chef (the Child) what you want: "One Burger, no onions." Those are the **Props**. The Chef cannot decide to give you a pizza instead; they must use the "Props" you provided to fulfill the order.

## 4. Managing and Updating State

**Theory:** To update the UI, you must update the state. You never change a state variable directly (e.g., `count = 5`). Instead, you use the setter function provided by the `useState` hook. This tells React: "The data changed, please redraw the screen!"

```javascript
import React, { useState } from "react";

function LightSwitch() {
  const [isOn, setIsOn] = useState(false); // Initial State: Off

  const toggleSwitch = () => {
    setIsOn(!isOn); // Flips true to false, or false to true
  };

  return (
    <div style={{ background: isOn ? "yellow" : "gray" }}>
      <p>The light is {isOn ? "ON" : "OFF"}</p>
      <button onClick={toggleSwitch}>Flip Switch</button>
    </div>
  );
}
```

**Input / Output:**

- **Action:** User clicks the "Flip Switch" button.
- **Internal Process:** `setIsOn` changes the state from `false` to `true`.
- **Output:** React detects the change and re-renders the component. The background color changes to yellow and the text updates to "The light is ON."

> [!TIP]
> **Understand it as... A Digital Scoreboard**
> If you are playing a game and score a point, you don't paint over the old number on the screen. You press a button on the controller, and the System (React) wipes the old number away and writes the new one instantly.

# Chapter 6: Handling Events

Handling events in React is very similar to handling events on **DOM** elements, but there are some syntax differences and a powerful system running under the hood called **Synthetic Events**.

## 1. Synthetic Event System

**Theory:** React doesn't use native browser events directly. Instead, it wraps them in a `SyntheticEvent` object. This ensures that events have the same properties across all browsers (Chrome, Safari, Firefox), fixing inconsistencies automatically.

> [!TIP]
> **Understand it as... A Universal Translator**
> Imagine you are at a meeting with people speaking 10 different languages. A Synthetic Event is like a high-tech headset that translates everyone into one language you understand perfectly. You don't have to learn 10 languages (browser quirks); you just listen to the translator.

## 2. Using Event Handlers

**Theory:** In React, you pass a function as the event handler rather than a string. We use camelCase naming (e.g., `onClick` instead of `onclick`).

```javascript
function AlertButton() {
  const handleClick = (event) => {
    console.log("Event type:", event.type); // Accessing the Synthetic Event
    alert("Button was clicked!");
  };

  return <button onClick={handleClick}>Click Me</button>;
}
```

**Input / Output:**

- **Input:** User clicks the button.
- **Internal Process:** The `handleClick` function is triggered, receiving the event object.
- **Output:** An alert box appears on the screen and "Event type: click" appears in the console.

## 3. Event Bubbling and Capturing

**Theory:** When an event happens on an element, it doesn't just stay there.

- **Capturing Phase:** The event goes down from the root to the target element.
- **Bubbling Phase:** The event "bubbles" up from the target back to the root. By default, React handlers listen to the bubbling phase.

```javascript
function ParentChild() {
  return (
    <div
      onClick={() => console.log("Parent Clicked!")}
      style={{ padding: "20px", background: "lightgray" }}
    >
      <button onClick={() => console.log("Button Clicked!")}>Click Me</button>
    </div>
  );
}
```

**Input / Output:**

- **Action:** User clicks the button.
- **Output:** "Button Clicked!" then "Parent Clicked!" (Because the event bubbled up to the div).

> [!TIP]
> **Understand it as... Ripples in a Pond**
> If you throw a stone (the click) into a small bucket inside a pond, the splash starts in the bucket, but the ripples spread outward to the rest of the pond. Every "layer" of the pond feels the ripple.

## 4. Using preventDefault

**Theory:** Many HTML elements have default behaviors (e.g., clicking a link opens a URL, submitting a form refreshes the page). `event.preventDefault()` tells the browser not to do that default action.

```javascript
function SignupForm() {
  const handleSubmit = (event) => {
    event.preventDefault(); // Stops the page from refreshing
    console.log("Form submitted via JavaScript!");
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" placeholder="Username" />
      <button type="submit">Register</button>
    </form>
  );
}
```

**Input / Output (Req & Response):**

- **Input:** User clicks "Register".
- **Default Behavior:** Browser tries to refresh the page and send data via the URL.
- **React Process:** `preventDefault()` stops the refresh.
- **Output:** The page stays exactly as it is, and the message appears in the console instead.

> [!TIP]
> **Understand it as... The "Wait!" Command**
> Imagine a dog (the browser) sees a squirrel (a form submit) and starts to bolt. `preventDefault()` is like you pulling the leash and saying "Stay!" The dog sees the squirrel, but it doesn't run.

# Chapter 7: Forms and Controlled Components

In React, handling forms is a bit different than in plain HTML. We want React to be the "source of truth" for all the data the user types.

## 1. Controlled vs. Uncontrolled Components

**Theory:**

- **Controlled Components:** The form data is handled by a React component's state. The input's value is bound to the state, and every change updates that state.
- **Uncontrolled Components:** The form data is handled by the DOM itself. You use refs to pull the values out when you need them.

> [!TIP]
> **Understand it as... The Steering Wheel (Controlled)**
> Imagine you are driving a car.
>
> - **Controlled Component:** Like a high-tech steering wheel that is perfectly synced to a computer screen. Every millimeter you move the wheel, the computer updates the display instantly.
> - **Uncontrolled Component:** Like a toy car—you push it, it goes where it wants, and you only check where it ended up after it stops moving.

## 2. Creating Forms and Handling Changes

**Theory:** To create a controlled component, you use the `value` attribute to set the input text and the `onChange` event to update the state as the user types.

```javascript
import React, { useState } from "react";

function SimpleForm() {
  const [name, setName] = useState("");

  const handleChange = (event) => {
    setName(event.target.value); // Updates state with every keystroke
  };

  return (
    <form>
      <label>Name: </label>
      <input type="text" value={name} onChange={handleChange} />
      <p>Current Value: {name}</p>
    </form>
  );
}
```

**Input / Output:**

- **Input:** User types "R".
- **React Process:** `handleChange` fires -> `setName("R")` -> Component re-renders with `value="R"`.
- **Output:** The input box shows "R", and the text below it says "Current Value: R".

## 3. Handling Multiple Inputs

**Theory:** Instead of creating a separate function for every input, you can use the `name` attribute to handle them all with one function.

```javascript
function SignupForm() {
  const [formData, setFormData] = useState({ username: "", email: "" });

  const handleChange = (e) => {
    // Uses [e.target.name] to dynamically update the correct field
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  return (
    <form>
      <input
        name="username"
        value={formData.username}
        onChange={handleChange}
      />
      <input name="email" value={formData.email} onChange={handleChange} />
    </form>
  );
}
```

## 4. Other Form Elements (Textarea & Select)

**Theory:** In HTML, `<textarea>` uses inner text and `<select>` uses `<option selected>`. In React, they both consistently use the `value` attribute just like inputs.

```javascript
// Textarea
<textarea value={message} onChange={e => setMessage(e.target.value)} />

// Select Dropdown
<select value={fruit} onChange={e => setFruit(e.target.value)}>
  <option value="apple">Apple</option>
  <option value="banana">Banana</option>
</select>
```

> [!TIP]
> **Understand it as... Standardized Forms**
> In the old days (HTML), filling out a form meant writing on some lines, checking some boxes, and circling other options differently. React controls make every question on the form "Standardized"—you answer everything the exact same way (using `value` and `onChange`), no matter what type of question it is.

# Chapter 8: React Router

React Router is the standard library for routing in React. It enables the creation of **Single Page Applications (SPAs)** where navigation happens without a full page refresh.

## 1. Role of React Router in Client-Side Routing

**Theory:** In traditional websites, clicking a link asks the server for a new HTML file. In **Client-Side Routing**, React Router intercepts the link click, changes the URL in the address bar, and swaps out the components on the screen—all without ever leaving the page.

> [!TIP]
> **Understand it as... A TV with a Remote**
> A traditional website is like a library where you have to stand up and walk to a different room to see a new book. React Router is like a **TV remote**. You stay sitting on the couch (the page never reloads), but the content on the screen changes instantly when you press a button.

## 2. Setting up Routes and Links

**Theory:** You wrap your app in a `BrowserRouter`. You define specific paths using `Route` and navigate between them using `Link` (instead of `<a>` tags, which cause refreshes).

```javascript
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

**Input / Output:**

- **Input:** User clicks the `<Link to="/about">`.
- **Process:** React Router updates the URL to `/about` and renders the `<About />` component.
- **Output:** The browser address bar changes, and the "About" page content appears instantly without a spinning loading icon in the tab.

## 3. Dynamic Routes and Parameters

**Theory:** Sometimes you need a "template" route for many items (like a profile page for thousands of users). We use **URL Parameters** (indicated by a colon `:`) and the `useParams` hook to read them.

```javascript
import { useParams } from "react-router-dom";

function UserProfile() {
  const { username } = useParams(); // Reads 'alex' from /user/alex

  return <h1>Profile of {username}</h1>;
}

// In your Routes setup:
<Route path="/user/:username" element={<UserProfile />} />;
```

> [!TIP]
> **Understand it as... Mail Slots**
> Instead of building a new house for every person, you have one apartment building with many **mail slots**. The address is the same (`/user/`), but the name on the slot (`:username`) changes depending on who you are looking for.

## 4. Protecting Routes with Authentication

**Theory:** You can create a "Guard" component that checks if a user is logged in. If they aren't, it redirects them to the login page using the `Navigate` component.

```javascript
import { Navigate } from "react-router-dom";

function ProtectedRoute({ isAuthenticated, children }) {
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }
  return children;
}

// Usage in App:
<Route
  path="/dashboard"
  element={
    <ProtectedRoute isAuthenticated={isLoggedIn}>
      <Dashboard />
    </ProtectedRoute>
  }
/>;
```

**Input / Output (Req & Response):**

- **Input:** An unauthenticated user tries to visit `/dashboard`.
- **Internal Process:** `isAuthenticated` is `false`. The `ProtectedRoute` triggers the `Navigate` component.
- **Output:** The user is instantly "kicked back" to the `/login` page before the dashboard can even blink onto the screen.

> [!TIP]
> **Understand it as... The Bouncer**
> The `ProtectedRoute` is a bouncer standing in front of a VIP room. He checks your ID (`isAuthenticated`). If you have it, he lets you in (`children`). If you don't, he points you toward the exit (`Navigate to="/login"`).

# Chapter 9: Handling and Debugging

As applications grow, bugs happen. React provides powerful tools and patterns to find, fix, and handle errors gracefully without crashing the entire app.

## 1. Understanding and Using React Developer Tools

**Theory:** React Developer Tools is a browser extensions (for Chrome/Firefox) that allows you to inspect the component hierarchy, including their **props**, **state**, and **hooks**. Regular elements panel only shows the final DOM (HTML), but React DevTools shows the _Virtual DOM_.

**Key Features:**

- **Components Tab:** View the tree of components, edit props/state on the fly to test behavior.
- **Profiler:** Record performance to see which components are rendering too often or taking too long.

> [!TIP]
> **Understand it as... Medical X-Ray**
> The standard browser "Inspect Element" only shows the skin (the final HTML). React DevTools gives you **X-Ray vision** to see the skeleton and internal organs (Components and State) underneath the skin.

## 2. Handling Errors and Debugging in React

**Theory:** Debugging in React involves standard JavaScript techniques plus React-specific aids.

- **Console:** React prints helpful warnings and errors (e.g., "Each child in a list should have a unique 'key' prop").
- **Error Overlay:** In development mode, React shows a full-screen overlay with the exact error message and file line when the app crashes.

**Code Snippet (Debugging):**

```javascript
function UserList({ users }) {
  // Debugging Tip: Use console.log to inspect data before rendering
  console.log("Users Data:", users);

  if (!users) return <div>Loading...</div>; // Handling missing data

  return users.map((user) => <div key={user.id}>{user.name}</div>);
}
```

## 3. Understanding and Using Error Boundaries

**Theory:** By default, if a JavaScript error happens inside a component, it breaks the entire app (White Screen of Death). **Error Boundaries** are special Class Components that catch errors in their child tree, log them, and display a "Fallback UI" instead of crashing.

_Note: Error Boundaries must currently be Class Components, detailed below._

```javascript
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    // Update state so the next render shows the fallback UI.
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    // You can interpret the error or send it to an error reporting service
    console.log("Error caught:", error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong. Please try refreshing.</h1>;
    }

    return this.props.children;
  }
}

// Usage: Wrap components that might fail
<ErrorBoundary>
  <MyComplexWidget />
</ErrorBoundary>;
```

**Input / Output:**

- **Input:** `<MyComplexWidget />` throws a JavaScript error (e.g., trying to access `undefined.property`).
- **Process:** The `ErrorBoundary` catches it. `getDerivedStateFromError` sets `hasError` to `true`.
- **Output:** The user sees "Something went wrong..." instead of a blank white screen, and the rest of the app keeps working.

> [!TIP]
> **Understand it as... A Fuse Box**
> If one toaster in your house has a short circuit, you don't want your whole house to burn down. The **Fuse Box (Error Boundary)** detects the surge and shuts off power _only to that one circuit_, keeping the rest of the house safe.

<!-- Chapters will go here -->

# Chapter 10: Integrating with APIs

Modern web apps rarely work in isolation. They need to talk to servers to save data or fetch information. This is done through **APIs (Application Programming Interfaces)**, primarily using **REST** or **GraphQL** architectures.

## 1. REST (Representational State Transfer)

**Theory:** REST is the most common way for a client (your React app) to talk to a server. It uses standard HTTP methods to perform actions:

- **GET:** Retrieve data.
- **POST:** Create new data.
- **PUT/PATCH:** Update existing data.
- **DELETE:** Remove data.

```javascript
// Fetching data from a REST API
const fetchData = async () => {
  const response = await fetch("https://api.example.com/users");
  const data = await response.json();
  console.log(data);
};

// Sending data to a REST API
const sendData = async (newUser) => {
  await fetch("https://api.example.com/users", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(newUser),
  });
};
```

**Input / Output (Req & Response):**

- **Request (GET):** `GET /users`
- **Response:** `[{"id": 1, "name": "Alex"}, {"id": 2, "name": "Sam"}]`

> [!TIP]
> **Understand it as... The Fixed Menu**
> Imagine a restaurant with a fixed menu. If you want a burger, you order "Item #5." You get exactly what the menu says—no more, no less. If you want fries too, you have to place a second order for "Item #2."

## 2. GraphQL

**Theory:** GraphQL is a query language for APIs. Unlike REST, which has many different "endpoints" (URLs), GraphQL usually has just one endpoint. The client sends a specific "query" describing exactly which pieces of data it needs.

```javascript
// A GraphQL Query
const GET_USER_DATA = `
  query {
    user(id: "1") {
      name
      email
      posts {
        title
      }
    }
  }
`;
```

**Input / Output (Req & Response):**

- **Request (Query):** "Give me the user's name and their post titles."
- **Response:** `{"data": {"user": {"name": "Alex", "posts": [{"title": "Hello World"}]}}}`

_Note: Even if the user has 50 other properties (age, address, etc.), GraphQL only sends back the name and posts because that's all you asked for._

> [!TIP]
> **Understand it as... The Grocery List**
> Instead of buying a pre-packaged "Dinner Box" (REST) that might contain items you don't like, GraphQL is like going to the store with a **Grocery List**. You walk in and say, "I only want 2 apples and 1 loaf of bread." You get exactly what is on your list and nothing else.

## 3. Comparison: REST vs. GraphQL

| Feature            | REST                                 | GraphQL                                  |
| :----------------- | :----------------------------------- | :--------------------------------------- |
| **Endpoint**       | Many (e.g., `/users`, `/posts`)      | One (e.g., `/graphql`)                   |
| **Data Size**      | Often "Overfetches" (gives too much) | Perfect fit (gives exactly what you ask) |
| **Flexibility**    | Server defines the data shape        | Client defines the data shape            |
| **Learning Curve** | Simple and standard                  | Slightly more complex to set up          |

## 4. Handling API State in React

**Theory:** When fetching data, you must handle three states: **Loading**, **Success**, and **Error**.

```javascript
function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://api.example.com/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Loading...</p>;
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

<!-- Chapters will go here -->

# Chapter 11: Unit Testing

Unit testing is the process of testing the smallest "units" of your code (like functions or components) in isolation to ensure they work exactly as expected before they are combined into a larger system.

## 1. What is Unit Testing?

**Theory:** A "unit" is the smallest testable part of an application. Unit testing ensures that when you change one part of your code, you don't accidentally break another. It is the foundation of the Testing Pyramid.

> [!TIP]
> **Understand it as... The Lightbulb Check**
> Imagine you are building a massive, expensive chandelier. Unit Testing is like checking every single lightbulb individually to make sure it works before you screw it into the ceiling. You don't want to find the broken bulb after the whole thing is hanging up!

## 2. Coverage & Quality of Tests

**Theory:**

- **Coverage:** A percentage that tells you how much of your code is actually executed during tests (Line coverage, Branch coverage, Function coverage).
- **Quality:** Just because code is "covered" doesn't mean the test is good. High-quality tests check for "edge cases" (like what happens if a user enters a negative number or a blank name).

> [!TIP]
> **Understand it as... The Raincoat**
> Coverage is like having a raincoat. 100% coverage means your whole body is technically under the coat. Quality is making sure the coat doesn't have a giant hole in the chest. If the coat is full of holes, it doesn't matter how much it "covers"—you're still going to get wet!

## 3. Jest: The Testing Framework

**Theory:** Jest is a delightful JavaScript Testing Framework with a focus on simplicity. It provides a "test runner" to execute your tests and an "assertion library" to check if results are correct.

```javascript
// math.js - The code we want to test
export const add = (a, b) => a + b;

// math.test.js - The Jest test file
import { add } from "./math";

test("adds 1 + 2 to equal 3", () => {
  expect(add(1, 2)).toBe(3); // This is an "Assertion"
});
```

**Input / Output:**

- **Input:** You run the command `npm test`.
- **Process:** Jest finds all files ending in `.test.js`, executes the `add(1, 2)` function, and compares the result to `3`.
- **Output (Terminal):** `PASS  ./math.test.js  (1.2s)  1 passed, 1 total.`

## 4. Testing React Components

**Theory:** When testing React, we often use Jest along with React Testing Library. Instead of testing internal logic, we test what the user sees and does.

```javascript
import { render, screen, fireEvent } from "@testing-library/react";
import MyButton from "./MyButton";

test("changes text when clicked", () => {
  render(<MyButton />);

  const buttonElement = screen.getByText(/click me/i);
  fireEvent.click(buttonElement);

  const updatedText = screen.getByText(/thank you/i);
  expect(updatedText).toBeInTheDocument();
});
```

> [!TIP]
> **Understand it as... The Secret Shopper**
> A "Secret Shopper" doesn't go into a store to read the employee handbook (the code). They go in, try to buy a shirt (click a button), and see if the cashier is nice to them (check if the UI updates). They test the experience, not the internal rules.

## 5. Mocking in Jest

**Theory:** Sometimes a unit depends on something external, like an API call. Since we want to test the unit in isolation, we use "Mocks" to simulate that external dependency.

```javascript
const fetchData = jest.fn(() => Promise.resolve({ data: "Success" }));

test("simulates an API call", async () => {
  const result = await fetchData();
  expect(result.data).toBe("Success");
  expect(fetchData).toHaveBeenCalledTimes(1);
});
```

> [!TIP]
> **Understand it as... The Stunt Double**
> If you are filming a movie where a character jumps off a building, you don't actually throw your lead actor off a skyscraper. You use a Stunt Double (a Mock) to act out the dangerous part so you can finish the scene safely.

<!-- Chapters will go here -->

# Chapter 12: Storybook & Chromatic

In modern web development, we don't just build pages; we build design systems. **Storybook** and **Chromatic** are the industry-standard tools for building, documenting, and testing UI components in total isolation.

## 1. Storybook: Component-Driven Development

**Theory:** Storybook is a development environment tool that runs alongside your app. It allows you to build and interact with your React components in a "sandbox" without worrying about the rest of the application's logic, APIs, or data.

> [!TIP]
> **Understand it as... The Car Showroom**
> Imagine you are designing a car. You don't want to build the whole car just to see if the steering wheel looks good. Storybook is like a **showroom** where you put just the steering wheel on a pedestal, turn the lights on, and rotate it to make sure every detail is perfect before putting it inside the actual vehicle.

## 2. Creating a "Story"

**Theory:** A "Story" is a single state of a component. For example, a Button might have a "Primary" story, a "Disabled" story, and a "Loading" story. You define these using a `.stories.jsx` file.

```javascript
// Button.stories.jsx
import { Button } from "./Button";

export default {
  title: "Components/Button",
  component: Button,
};

// This defines the "Primary" state of the button
export const Primary = {
  args: {
    label: "Click Me",
    backgroundColor: "blue",
  },
};

// This defines the "Red" version
export const Warning = {
  args: {
    label: "Delete",
    backgroundColor: "red",
  },
};
```

**Input / Output:**

- **Input:** You change the label argument from "Click Me" to "Submit" in the Storybook UI panel.
- **Output:** The button in the center of the screen updates instantly to say "Submit" without you having to refresh the browser or navigate through your app.

## 3. Chromatic: Visual Regression Testing

**Theory:** Storybook is for building; Chromatic is for testing. Chromatic is a cloud service that integrates with your Storybook. Every time you push code, it takes a "snapshot" of your components and compares them to the previous version to see if even a single pixel has changed unexpectedly.

> [!TIP]
> **Understand it as... "Spot the Difference"**
> Chromatic is like a professional "Spot the Difference" player. When you change your code, Chromatic takes a photo of the "Before" and "After." If you accidentally moved a button 2 pixels to the left, it highlights that area in bright red and asks, "Did you mean to do this?"

## 4. The Workflow: Chromatic & CI/CD

**Theory:** Chromatic usually runs in your CI/CD pipeline (like GitHub Actions). It prevents "visual bugs" from reaching your users.

**Input / Output (The Workflow):**

- **Input:** Developer changes a global CSS variable for "padding."
- **Process:** Chromatic takes snapshots of all 100 components in the library. It detects that 40 of them now have slightly different spacing.
- **Review:** The developer gets a notification: "40 visual changes detected." They must go to the Chromatic website and click "Approve" or "Reject" for each change.
- **Output:** If approved, the new look becomes the new "baseline." If rejected, the code build fails, preventing a broken UI from going live.

## 5. Summary: Why use both?

- **Storybook** makes development faster because you don't have to stay in the main app to see what you are building.
- **Chromatic** makes your UI "bulletproof" because it catches visual mistakes that standard Unit Tests (like Jest) cannot see.

<!-- Chapters will go here -->

# Chapter 13: Advanced Topics

This chapter dives into optimization, reusability patterns, and architectural concepts that take your React skills from "Intermediate" to "Advanced."

## 1. Optimizing Performance (shouldComponentUpdate, PureComponent)

**Theory:** By default, when a parent component updates, _all_ its children re-render, even if their props didn't change. This is wasted effort.

- **shouldComponentUpdate:** A lifecycle method where you return `false` to tell React "Stop! Don't re-render me."
- **PureComponent:** A base class that automatically implements `shouldComponentUpdate` by doing a "shallow comparison" of props.
- **React.memo:** The modern functional component equivalent of PureComponent.

```javascript
// Class Component Optimization
class MyComponent extends React.PureComponent {
  render() {
    return <div>{this.props.label}</div>;
  }
}

// Functional Component Optimization
const MyComponent = React.memo(function ({ label }) {
  return <div>{label}</div>;
});
```

> [!TIP]
> **Understand it as... The Strict Teacher**
> Normal components are like students who rewrite their entire essay just because the teacher fixed one typo in the title. `PureComponent` is like a student who says, "The instructions (props) didn't fundamentally change, so I'm not doing the work again."

## 2. React Context

**Theory:** passing data through many layers of components (Prop Drilling) is messy. **Context** provides a way to pass data through the component tree without having to pass props down manually at every level.

```javascript
const ThemeContext = React.createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  // We don't need to pass 'theme' prop here intentionally
  return <ThemedButton />;
}

function ThemedButton() {
  const theme = useContext(ThemeContext); // Reads "dark" directly
  return <button className={theme}>I am styled!</button>;
}
```

> [!TIP]
> **Understand it as... The PA System**
> Prop drilling is like whispering a message from student to student until it reaches the back of the class. Context is like using the **School PA System**—the principal speaks, and every classroom hears it efficiently without passing notes.

## 3. Refs and the DOM

**Theory:** React usually handles DOM updates for you. However, sometimes you need direct access to a DOM node (e.g., to focus an input, scroll to a specific position, or trigger a library like D3.js). We use `useRef` (hooks) or `React.createRef()` (class).

```javascript
function TextInput() {
  const inputEl = useRef(null);

  const onButtonClick = () => {
    // strict access to the DOM node
    inputEl.current.focus();
  };

  return (
    <>
      <input ref={inputEl} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
```

> [!TIP]
> **Understand it as... The Laser Pointer**
> React usually controls the puppets (DOM elements) from behind the curtain. A `Ref` is like stepping out from behind the curtain and using a **Laser Pointer** to point directly at one specific puppet and say, "You! Do this specific thing right now."

## 4. Higher-Order Components (HOC)

**Theory:** A HOC is a function that takes a component and returns a _new_ component with added features. It’s a pattern for reusing component logic (like authentication checks or analytic tracking).

```javascript
// The HOC
function withAuth(Component) {
  return function WrappedComponent(props) {
    if (!props.isAuthenticated) return <div>Please Login</div>;
    return <Component {...props} />;
  };
}

// Usage
const SecureDashboard = withAuth(Dashboard);
```

> [!TIP]
> **Understand it as... The Iron Man Suit**
> Tony Stark (The Component) is just a human. But when you wrap him in the Iron Man functionality (The HOC), he becomes a superhero. The person inside is the same, but the wrapper gives him flight and lasers.

## 5. Render Props

**Theory:** A generic technique for sharing code between components using a prop whose value is a function. The component calls this function to decide _what_ to render.

```javascript
<DataProvider render={(data) => <h1>Hello {data.target}</h1>} />
```

> [!TIP]
> **Understand it as... The Custom Pizza**
> A normal component is a frozen pizza—you get what you get. A Render Prop component is a "Make Your Own" pizza place. They provide the dough and oven (logic), but they ask _you_ (via the render function), "What toppings do you want on this?"

## 6. Server-Side Rendering (SSR)

**Theory:**

- **CSR (Client-Side Rendering):** The browser downloads a blank HTML page and a huge JS file, then builds the UI. (Slow initial load, bad for SEO).
- **SSR:** The server runs the React code, generates the full HTML string, and sends a viewable page immediately. React then "hydrates" (attaches event listeners) to make it interactive.

> [!TIP]
> **Understand it as... Flat-Pack Furniture**
>
> - **CSR:** You get a box of parts (IKEA). You have to build the chair before you can sit.
> - **SSR:** You buy a pre-built chair. You can sit on it immediately, even if you might need to tighten a screw (Hydration) a moment later.

## 7. Accessibility (A11y)

**Theory:** Building web apps that work for everyone, including people with disabilities (vision, motor, hearing).

- **Semantic HTML:** Use `<button>` instead of `<div onClick>`.
- **ARIA Attributes:** `aria-label="Close"` helps screen readers describe icons.
- **Focus Management:** Ensure users can navigate via keyboard (`Tab` key).

> [!TIP]
> **Understand it as... Curb Cuts**
> Sidewalk ramps (curb cuts) were invented for wheelchairs, but they help everyone—people with strollers, suitcases, or delivery carts. Accessible code improves the experience for **all users** (and search engines too!).

<!-- Chapters will go here -->

# Chapter 14: Redux & SAGA Design Patterns

Redux Saga is a middleware library used to handle "Side Effects" (like data fetching, browser cache access, or impure logic) in a Redux application. It uses **Generator Functions** to make asynchronous code look and behave like synchronous code.

## 1. Introduction to Sagas

**Theory:** In standard Redux, Action Creators return simple objects. For async work (API calls), you need middleware. Unlike Thunks (which are functions), Sagas are **Daemon processes** that run in the background, listening for dispatched actions and triggering side effects.

> [!TIP]
> **Understand it as... The Chef's Assistant**
>
> - **Redux Store (The Chef):** Is busy updating the menu (State) and cannot leave the kitchen.
> - **Saga (The Assistant):** Waits for an order. When the Chef says "We need tomatoes" (Action), the Assistant leaves the kitchen, goes to the market (API), buys tomatoes, and comes back to give them to the Chef (`put` success action).

## 2. Generator Functions

**Theory:** Sagas rely on Javascript Generators (`function*`). Unlike normal functions that run to completion, a Generator can **pause** execution using the `yield` keyword and resume later.

```javascript
function* numberGenerator() {
  yield 1;
  yield 2;
  yield 3;
}
const gen = numberGenerator();
console.log(gen.next().value); // 1 (Pauses here)
console.log(gen.next().value); // 2 (Resumes and pauses here)
```

> [!TIP]
> **Understand it as... A VCR Remote**
> A normal function is like a movie in a theater—once it starts, it plays to the end. A Generator is like watching a tape on a VCR. You can hit **Pause** (`yield`), go do something else, and then hit **Play** (`next()`) to resume exactly where you left off.

## 3. Setting up a Saga

**Theory:** You need to create the middleware, apply it to the Redux store, and then "run" your root saga.

```javascript
import createSagaMiddleware from "redux-saga";
import { createStore, applyMiddleware } from "redux";
import mySaga from "./sagas";

const sagaMiddleware = createSagaMiddleware();
const store = createStore(reducer, applyMiddleware(sagaMiddleware));

sagaMiddleware.run(mySaga); // Starts the background process
```

## 4. Effects (The Instructions)

**Theory:** "Effects" are plain objects that tell the middleware what to do. You `yield` them.

- `call(fn, args)`: Calls a function/promise and waits for it to finish (Blocking).
- `put(action)`: Dispatches an action to the Redux store (Non-blocking).
- `take(actionType)`: Pauses the Saga until a specific action is dispatched.
- `fork(fn)`: Starts a task in the background without waiting for it (Non-blocking).

```javascript
import { call, put, takeEvery } from "redux-saga/effects";

function* fetchUser(action) {
  const user = yield call(Api.fetchUser, action.payload.userId); // Wait for API
  yield put({ type: "USER_FETCH_SUCCEEDED", user: user }); // Dispatch Success
}
```

## 5. Helpers: takeEvery vs takeLatest

**Theory:**

- **takeEvery:** Spawns a saga for _every_ action dispatched. (Good for analytics).
- **takeLatest:** If a new action comes in while the previous one is still working, it **cancels** the previous one and takes only the latest. (Good for API calls to prevent race conditions).

> [!TIP]
> **Understand it as... The Elevator Button**
>
> - `takeEvery`: Every time you press the button, a _new_ elevator is sent. If you press it 10 times, 10 elevators arrive.
> - `takeLatest`: If you press the button 10 times rapidly, the system ignores the first 9 and only sends the elevator for the _last_ press.

## 6. Handling Errors

**Theory:** Since Sagas look like synchronous code, we can use standard JavaScript `try/catch` blocks for error handling.

```javascript
function* fetchProducts() {
  try {
    const products = yield call(Api.getProducts);
    yield put({ type: "PRODUCTS_SUCCESS", products });
  } catch (error) {
    yield put({ type: "PRODUCTS_FAILURE", error });
  }
}
```

## 7. Testing Sagas

**Theory:** Sagas are easy to test because they yield plain objects. You don't need to mock the API; you just check if the Saga yielded the correct `call` object. Libraries like `redux-saga-test-plan` make this even easier.

```javascript
import { testSaga } from "redux-saga-test-plan";

test("fetches user successfully", () => {
  testSaga(fetchUser, { payload: { userId: 1 } })
    .next()
    .call(Api.fetchUser, 1) // Assert it called API
    .next(fakeUser) // Simulate API return
    .put({ type: "USER_FETCH_SUCCEEDED", user: fakeUser }) // Assert it dispatched success
    .next()
    .isDone();
});
```

## 8. Advanced Topics

- **Race:** Run multiple effects, but only the winner (first to finish) counts. Useful for timeouts.
- **Select:** Get data from the Redux state (like `useSelector`).
- **Cancel:** Manually cancel a forked task.

```javascript
import { race, take, call } from 'redux-saga/effects';

function* fetchWithTimeout() {
  const { posts, timeout } = yield race({
    posts: call(Api.fetchPosts),
    timeout: delay(1000)
  });

  if (posts) // Process posts...
  else // Handle timeout...
}
```

<!-- Chapters will go here -->
