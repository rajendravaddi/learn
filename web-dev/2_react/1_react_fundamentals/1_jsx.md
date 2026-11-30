# React Fundamentals and JSX

# 1. Introduction to React

React is an open-source JavaScript library used to build user interfaces, particularly interactive and component-based web applications.

React allows developers to break a user interface into small, independent, reusable pieces called **components**.

Instead of manually manipulating the DOM whenever application data changes, developers describe what the user interface should look like, and React manages the necessary updates to the DOM.

## 1.1 Declarative vs Imperative Programming

Traditional DOM manipulation generally follows an imperative approach.

In imperative programming, we explicitly describe how to perform an operation.

### Imperative approach using JavaScript

```javascript
const heading = document.createElement("h1");

heading.textContent = "Welcome to React";
heading.className = "title";

document.getElementById("root").appendChild(heading);
```

Here, we explicitly instruct the browser to:

1. Create an HTML element.
2. Set its text content.
3. Assign a CSS class.
4. Append it to the DOM.

### Declarative approach using React

```jsx
function App() {
  return <h1 className="title">Welcome to React</h1>;
}
```

Here, we describe what the user interface should look like.

React handles the process of creating and updating the corresponding DOM elements.

| Imperative | Declarative |
|---|---|
| Describes how to perform an operation | Describes the desired result |
| Requires explicit DOM manipulation | React manages DOM updates |
| Focuses on individual operations | Focuses on UI representation |
| Can become complex for dynamic interfaces | Simplifies dynamic UI development |

## 1.2 Basic React Application

A minimal React application typically contains an HTML entry point, a JavaScript entry point, and a root component.

### index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>React Application</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### src/main.jsx

```jsx
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

const root = createRoot(document.getElementById("root"));

root.render(<App />);
```

### src/App.jsx

```jsx
function App() {
  return <h1>Hello, React!</h1>;
}

export default App;
```

### Output

```text
Hello, React!
```

### Explanation

- `createRoot()` creates a React root associated with a browser DOM element.
- `document.getElementById("root")` selects the container defined in the HTML file.
- `<App />` creates a React element representing the `App` component.
- `root.render()` requests React to render the application inside the root container.
- The `App` component describes the user interface using JSX.

These examples assume a modern React development environment, such as a Vite project, configured to transform JSX.

---

# 2. JSX

## 2.1 What is JSX?

JSX stands for **JavaScript XML**.

It is a syntax extension for JavaScript that allows developers to write HTML-like markup directly inside JavaScript code.

JSX is commonly used in React to describe the structure and content of user interfaces.

### Basic syntax

```jsx
const element = <h1>Hello, World!</h1>;
```

Although this looks like HTML, it is JSX syntax written inside JavaScript.

JSX can be assigned to variables, returned from functions, passed as arguments, and included inside other JSX expressions.

### Example: JSX stored in a variable

```jsx
function App() {
  const heading = <h1>Welcome to React</h1>;

  return heading;
}
```

### Example: JSX returned directly

```jsx
function App() {
  return <h1>Welcome to React</h1>;
}
```

Both examples produce the same visible output.

### Is JSX required in React?

No. React can be used without JSX.

However, JSX makes React code more readable and easier to maintain, especially when building complex user interfaces.

---

## 2.2 Why JSX?

JSX provides a convenient way to combine UI markup with JavaScript logic.

In traditional web development, HTML and JavaScript are often written separately. React organizes markup and related logic together within components.

### Without JSX

```jsx
import { createElement } from "react";

function App() {
  return createElement(
    "div",
    { className: "container" },
    createElement("h1", null, "Welcome"),
    createElement("p", null, "Learning React")
  );
}
```

### With JSX

```jsx
function App() {
  return (
    <div className="container">
      <h1>Welcome</h1>
      <p>Learning React</p>
    </div>
  );
}
```

Both implementations describe the same user interface.

The JSX version is easier to read because its structure closely resembles the resulting HTML.

### Advantages of JSX

- Provides readable and expressive UI syntax.
- Combines JavaScript expressions with markup.
- Makes nested UI structures easier to understand.
- Supports reusable component-based development.
- Allows development tools to detect certain syntax errors during compilation.
- Automatically escapes ordinary text values rendered through JSX.

---

## 2.3 How JSX Works

Browsers do not natively understand JSX syntax.

JSX must be transformed into regular JavaScript before it can execute in a standard browser environment.

Modern development tools such as Babel, SWC, and esbuild can perform this transformation.

### JSX transformation process

```text
JSX source code
       |
       v
JSX transformation tool
       |
       v
Regular JavaScript
       |
       v
React element creation
       |
       v
React rendering
       |
       v
Browser DOM
```

### Original JSX

```jsx
const element = <h1 className="title">Hello React</h1>;
```

### Classic JSX transformation

The classic JSX transform produces code similar to:

```javascript
const element = React.createElement(
  "h1",
  { className: "title" },
  "Hello React"
);
```

The `createElement()` function accepts:

```javascript
createElement(type, props, ...children);
```

- `type`: HTML tag name or React component.
- `props`: Properties associated with the element.
- `children`: Content or nested elements.

### Modern JSX transformation

Modern React projects commonly use the automatic JSX runtime.

The same JSX may be transformed into code similar to:

```javascript
import { jsx as _jsx } from "react/jsx-runtime";

const element = _jsx("h1", {
  className: "title",
  children: "Hello React",
});
```

The exact generated code depends on the compiler and its configuration.

With the automatic JSX runtime, importing `React` solely to use JSX is generally unnecessary.

However, React APIs such as `useState`, `useEffect`, and `createElement` must still be imported when explicitly used.

### React elements

JSX expressions produce React elements.

A React element is a lightweight description of what React should render.

Conceptually, the following JSX:

```jsx
const element = <h1>Hello</h1>;
```

Describes information similar to:

```javascript
{
  type: "h1",
  props: {
    children: "Hello"
  }
}
```

This is a simplified representation, not the complete internal React element structure.

A React element is not an actual browser DOM element.

React uses element descriptions to determine what should appear in the user interface.

---

## 2.4 JSX vs HTML

JSX resembles HTML, but it follows JavaScript-oriented syntax rules.

| HTML | JSX |
|---|---|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `tabindex` | `tabIndex` |
| `readonly` | `readOnly` |
| `<img>` | `<img />` |
| `<input>` | `<input />` |
| Style attribute uses a string | Style prop uses an object |
| HTML comments | JavaScript comments inside braces |

### Example: HTML

```html
<div class="container">
  <label for="username">Username</label>
  <input id="username" type="text">
  <button onclick="submitForm()">Submit</button>
</div>
```

### Equivalent JSX

```jsx
function App() {
  function submitForm() {
    console.log("Form submitted");
  }

  return (
    <div className="container">
      <label htmlFor="username">Username</label>

      <input id="username" type="text" />

      <button onClick={submitForm}>Submit</button>
    </div>
  );
}
```

### Explanation

- `className` assigns a CSS class.
- `htmlFor` associates the label with an input.
- The input element is explicitly closed.
- `onClick` receives a JavaScript function rather than a string containing JavaScript code.

Event handling will be covered in detail in a later topics.

---

## 2.5 Rules of JSX

### Rule 1: Return a single enclosing JSX expression

A component cannot return multiple adjacent JSX elements without enclosing them in a valid expression.

#### Incorrect

```jsx
function App() {
  return (
    <h1>Welcome</h1>
    <p>Learning React</p>
  );
}
```

This produces a JSX syntax error because the adjacent elements are not enclosed.

#### Correct: Using a parent element

```jsx
function App() {
  return (
    <div>
      <h1>Welcome</h1>
      <p>Learning React</p>
    </div>
  );
}
```

#### Correct: Using a fragment

```jsx
function App() {
  return (
    <>
      <h1>Welcome</h1>
      <p>Learning React</p>
    </>
  );
}
```

Fragments group multiple elements without introducing an additional DOM element.

React components can also return arrays of elements, strings, numbers, and other supported React nodes. The single-enclosing-element rule specifically concerns adjacent JSX expressions.

### Rule 2: Close all tags

Unlike HTML, JSX requires tags to be explicitly closed.

#### Incorrect

```jsx
function App() {
  return (
    <div>
      <img src="/logo.png">
      <input type="text">
      <br>
    </div>
  );
}
```

#### Correct

```jsx
function App() {
  return (
    <div>
      <img src="/logo.png" alt="Application logo" />
      <input type="text" />
      <br />
    </div>
  );
}
```

Elements without children can use self-closing syntax.

```jsx
<div />
<input />
<Header />
```

Elements containing children require opening and closing tags.

```jsx
<div>
  <p>Content</p>
</div>
```

### Rule 3: Use camelCase for most attributes

Many JSX attributes follow camelCase naming conventions.

```jsx
function App() {
  return (
    <input
      className="input"
      tabIndex={0}
      maxLength={50}
      readOnly
    />
  );
}
```

However, `aria-*` and `data-*` attributes retain their hyphenated names.

```jsx
<button
  aria-label="Close dialog"
  data-testid="close-button"
>
  Close
</button>
```

### Rule 4: Use curly braces for JavaScript expressions

Curly braces allow JavaScript expressions to be embedded inside JSX.

```jsx
function App() {
  const username = "Alex";

  return <h1>Hello, {username}</h1>;
}
```

Output:

```text
Hello, Alex
```

### Rule 5: Use parentheses for multiline JSX

Parentheses are recommended when returning multiline JSX.

```jsx
function App() {
  return (
    <section>
      <h1>Welcome</h1>
      <p>Learning JSX</p>
    </section>
  );
}
```

Avoid placing the returned expression on a new line immediately after `return`.

```jsx
function App() {
  return
    <h1>Hello</h1>;
}
```

JavaScript's automatic semicolon insertion can interpret this as:

```javascript
return;
```

As a result, the intended JSX is not returned.

### Rule 6: Use valid element nesting

JSX must follow appropriate HTML nesting rules.

#### Incorrect

```jsx
function App() {
  return (
    <p>
      Introduction
      <div>Additional information</div>
    </p>
  );
}
```

A paragraph should not contain a `div` element.

#### Correct

```jsx
function App() {
  return (
    <div>
      <p>Introduction</p>
      <div>Additional information</div>
    </div>
  );
}
```

Invalid HTML nesting can cause browser parsing differences, React warnings, and hydration problems in server-rendered applications.

---

## 2.6 JavaScript Expressions in JSX

JavaScript expressions can be embedded inside JSX using curly braces.

An expression is a piece of JavaScript code that evaluates to a value.

### 2.6.1 Rendering variables

```jsx
function App() {
  const name = "Alex";
  const age = 23;

  return (
    <div>
      <h1>Name: {name}</h1>
      <p>Age: {age}</p>
    </div>
  );
}
```

Output:

```text
Name: Alex
Age: 23
```

### 2.6.2 Arithmetic expressions

```jsx
function App() {
  const price = 500;
  const quantity = 3;

  return <p>Total: ₹{price * quantity}</p>;
}
```

Output:

```text
Total: ₹1500
```

Any valid arithmetic expression can be evaluated inside curly braces.

```jsx
<p>{10 + 20}</p>
<p>{100 / 5}</p>
<p>{5 ** 2}</p>
```

### 2.6.3 String expressions

```jsx
function App() {
  const firstName = "Alex";
  const lastName = "Morgan";

  return (
    <h1>
      {firstName + " " + lastName}
    </h1>
  );
}
```

Template literals can also be used.

```jsx
function App() {
  const firstName = "Alex";
  const lastName = "Morgan";

  return <h1>{`${firstName} ${lastName}`}</h1>;
}
```

Output:

```text
Alex Morgan
```

### 2.6.4 Accessing object properties

```jsx
function App() {
  const user = {
    name: "Alex",
    role: "Software Developer",
    location: "India",
  };

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.role}</p>
      <p>{user.location}</p>
    </div>
  );
}
```

Output:

```text
Alex
Software Developer
India
```

Individual object properties can be rendered when their values are valid React nodes.

Plain JavaScript objects cannot be rendered directly as children.

### 2.6.5 Calling functions

Functions can be called inside JSX expressions.

```jsx
function formatName(firstName, lastName) {
  return `${firstName} ${lastName}`;
}

function App() {
  return <h1>{formatName("Alex", "Morgan")}</h1>;
}
```

Output:

```text
Alex Morgan
```

Another example:

```jsx
function calculateTotal(price, quantity) {
  return price * quantity;
}

function App() {
  return <p>Total: ₹{calculateTotal(250, 4)}</p>;
}
```

Output:

```text
Total: ₹1000
```

Functions called during rendering should avoid side effects such as modifying external data or making network requests.

### 2.6.6 Calling JavaScript methods

```jsx
function App() {
  const username = "alex";
  const price = 99.5678;

  return (
    <div>
      <p>{username.toUpperCase()}</p>
      <p>Price: ₹{price.toFixed(2)}</p>
    </div>
  );
}
```

Output:

```text
ALEX
Price: ₹99.57
```

### 2.6.7 Conditional expressions

The ternary operator can be used inside JSX.

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <h1>
      {isLoggedIn ? "Welcome back!" : "Please log in"}
    </h1>
  );
}
```

Output:

```text
Welcome back!
```

Logical operators can also be used.

```jsx
function App() {
  const hasNotification = true;

  return (
    <div>
      {hasNotification && <p>You have a new message.</p>}
    </div>
  );
}
```

Conditional rendering will be covered in detail in a later topics.

### 2.6.8 Storing JSX in variables

JSX elements can be stored in variables and inserted into other JSX expressions.

```jsx
function App() {
  const heading = <h1>React Fundamentals</h1>;
  const description = <p>Learn JSX and components.</p>;

  return (
    <section>
      {heading}
      {description}
    </section>
  );
}
```

### 2.6.9 Expressions vs statements

Curly braces inside JSX accept JavaScript expressions, not arbitrary JavaScript statements.

| Valid expressions | Statements not directly allowed |
|---|---|
| `name` | `if` |
| `price * quantity` | `for` |
| `getName()` | `while` |
| `user.name` | `switch` |
| `condition ? a : b` | `const name = "Alex"` |
| `items.map(...)` | `return` |

#### Incorrect

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <div>
      {
        if (isLoggedIn) {
          return <p>Welcome</p>;
        }
      }
    </div>
  );
}
```

#### Correct: Perform the logic before returning JSX

```jsx
function App() {
  const isLoggedIn = true;
  let message;

  if (isLoggedIn) {
    message = "Welcome";
  } else {
    message = "Please log in";
  }

  return <p>{message}</p>;
}
```

#### Correct: Use an expression

```jsx
function App() {
  const isLoggedIn = true;

  return (
    <p>{isLoggedIn ? "Welcome" : "Please log in"}</p>
  );
}
```

---

## 2.7 JSX Attributes

JSX attributes provide additional information to HTML elements and React components.

Attributes can receive static values or dynamic JavaScript expressions.

### 2.7.1 Static string attributes

```jsx
function App() {
  return (
    <img
      src="/profile.png"
      alt="User profile"
      className="profile-image"
    />
  );
}
```

String literals can be passed using quotes.

### 2.7.2 Dynamic attributes

```jsx
function App() {
  const imageUrl = "/profile.png";
  const imageDescription = "User profile";

  return (
    <img
      src={imageUrl}
      alt={imageDescription}
    />
  );
}
```

Curly braces evaluate the JavaScript expressions.

### 2.7.3 Dynamic class names

```jsx
function App() {
  const isActive = true;

  return (
    <button className={isActive ? "active" : "inactive"}>
      Dashboard
    </button>
  );
}
```

If `isActive` is `true`, the button receives the `active` CSS class.

Multiple classes can be combined using template literals.

```jsx
function App() {
  const isActive = true;

  return (
    <button className={`button ${isActive ? "active" : ""}`}>
      Dashboard
    </button>
  );
}
```

### 2.7.4 Numeric attributes

Numeric values are passed using curly braces.

```jsx
function App() {
  return (
    <img
      src="/logo.png"
      alt="Logo"
      width={200}
      height={100}
    />
  );
}
```

### 2.7.5 Boolean attributes

Boolean attributes can receive `true` or `false`.

```jsx
function App() {
  const isDisabled = true;

  return (
    <button disabled={isDisabled}>
      Submit
    </button>
  );
}
```

When a boolean attribute is specified without a value, JSX treats it as `true`.

```jsx
<button disabled>Submit</button>
```

This is equivalent to:

```jsx
<button disabled={true}>Submit</button>
```

Avoid passing the string `"false"` to a boolean DOM attribute.

```jsx
<button disabled="false">Submit</button>
```

The string is not the boolean value `false`, and the button can remain disabled.

Use:

```jsx
<button disabled={false}>Submit</button>
```

### 2.7.6 Data attributes

Custom data attributes can store additional information on DOM elements.

```jsx
function App() {
  const productId = 101;

  return (
    <button data-product-id={productId}>
      View Product
    </button>
  );
}
```

The resulting HTML includes an attribute similar to:

```html
<button data-product-id="101">
  View Product
</button>
```

### 2.7.7 Accessibility attributes

JSX supports standard ARIA attributes.

```jsx
function App() {
  return (
    <button aria-label="Close notification">
      X
    </button>
  );
}
```

ARIA attributes help assistive technologies understand the purpose and state of interface elements.

Prefer semantic HTML elements whenever possible instead of relying entirely on ARIA.

### 2.7.8 Spread attributes

The spread operator can pass multiple attributes from an object.

```jsx
function App() {
  const imageAttributes = {
    src: "/logo.png",
    alt: "Application logo",
    width: 150,
    height: 150,
  };

  return <img {...imageAttributes} />;
}
```

This is equivalent to:

```jsx
<img
  src="/logo.png"
  alt="Application logo"
  width={150}
  height={150}
/>
```

Attribute order matters when properties overlap.

```jsx
const attributes = {
  type: "text",
  placeholder: "Enter text",
};

const input = (
  <input {...attributes} placeholder="Enter username" />
);
```

The final placeholder is `"Enter username"` because the later attribute overrides the earlier one.

Use spread attributes carefully to avoid passing unintended properties to DOM elements.

---

## 2.8 Styling in JSX

React supports several approaches to styling components.

Two fundamental approaches are external CSS and inline styles.

### 2.8.1 External CSS

Define styles in a separate CSS file and assign classes using `className`.

#### App.css

```css
.container {
  padding: 20px;
  background-color: #f5f5f5;
}

.title {
  color: navy;
  font-size: 28px;
}

.description {
  color: gray;
}
```

#### App.jsx

```jsx
import "./App.css";

function App() {
  return (
    <div className="container">
      <h1 className="title">React Fundamentals</h1>
      <p className="description">Learning JSX</p>
    </div>
  );
}

export default App;
```

External CSS is useful for reusable styles, responsive layouts, pseudo-classes, and media queries.

### 2.8.2 Inline styles

The `style` attribute in JSX accepts a JavaScript object rather than a CSS string.

```jsx
function App() {
  return (
    <h1 style={{ color: "blue", fontSize: "24px" }}>
      Hello React
    </h1>
  );
}
```

The double curly braces have different purposes.

- The outer braces enter JavaScript expression mode.
- The inner braces define a JavaScript object.

The syntax is equivalent to:

```jsx
function App() {
  const headingStyle = {
    color: "blue",
    fontSize: "24px",
  };

  return <h1 style={headingStyle}>Hello React</h1>;
}
```

### 2.8.3 CSS property naming

CSS property names generally use camelCase inside style objects.

| CSS | JSX style object |
|---|---|
| `background-color` | `backgroundColor` |
| `font-size` | `fontSize` |
| `margin-top` | `marginTop` |
| `border-radius` | `borderRadius` |
| `text-align` | `textAlign` |

Example:

```jsx
function App() {
  const cardStyle = {
    backgroundColor: "#f5f5f5",
    borderRadius: "8px",
    padding: "20px",
    textAlign: "center",
  };

  return (
    <div style={cardStyle}>
      <h2>Product Card</h2>
    </div>
  );
}
```

### 2.8.4 Numeric CSS values

React automatically adds `px` to numeric values for many CSS properties that require length units.

```jsx
function App() {
  return (
    <div
      style={{
        width: 200,
        height: 100,
        padding: 16,
        opacity: 0.8,
        fontWeight: 600,
      }}
    >
      Content
    </div>
  );
}
```

The resulting styles are approximately:

```css
width: 200px;
height: 100px;
padding: 16px;
opacity: 0.8;
font-weight: 600;
```

Unitless properties such as `opacity` and `fontWeight` do not receive `px`.

For other units, use strings.

```jsx
<div
  style={{
    width: "50%",
    fontSize: "1.5rem",
    marginTop: "2em",
  }}
>
  Content
</div>
```

### 2.8.5 Dynamic inline styles

Inline styles can be calculated using JavaScript expressions.

```jsx
function App() {
  const isAvailable = true;

  const statusStyle = {
    color: isAvailable ? "green" : "red",
    fontWeight: "bold",
  };

  return (
    <p style={statusStyle}>
      {isAvailable ? "Available" : "Unavailable"}
    </p>
  );
}
```

### 2.8.6 CSS custom properties

CSS custom properties retain their original names.

```jsx
function App() {
  return (
    <div
      style={{
        "--accent-color": "royalblue",
        color: "var(--accent-color)",
      }}
    >
      Custom property example
    </div>
  );
}
```

### 2.8.7 External CSS vs inline styles

| External CSS | Inline styles |
|---|---|
| Uses separate CSS rules | Uses JavaScript objects |
| Easily reusable | Useful for dynamic values |
| Supports pseudo-classes | Does not directly support pseudo-classes |
| Supports media queries | Does not directly support media queries |
| Suitable for general styling | Suitable for specific dynamic styling |

Use external CSS for general application styling and inline styles when values depend directly on JavaScript calculations.

---

## 2.9 React Fragments

A React Fragment groups multiple React nodes without adding an extra element to the DOM.

### Without fragments

```jsx
function UserDetails() {
  return (
    <div>
      <h2>Alex</h2>
      <p>Software Developer</p>
    </div>
  );
}
```

Resulting DOM:

```html
<div>
  <h2>Alex</h2>
  <p>Software Developer</p>
</div>
```

The wrapper `div` becomes part of the DOM.

### With fragments

```jsx
function UserDetails() {
  return (
    <>
      <h2>Alex</h2>
      <p>Software Developer</p>
    </>
  );
}
```

Resulting DOM:

```html
<h2>Alex</h2>
<p>Software Developer</p>
```

No additional wrapper element is created.

### 2.9.1 Short fragment syntax

```jsx
<>
  <h1>Heading</h1>
  <p>Description</p>
</>
```

This is the most common fragment syntax.

### 2.9.2 Explicit fragment syntax

```jsx
import { Fragment } from "react";

function App() {
  return (
    <Fragment>
      <h1>Heading</h1>
      <p>Description</p>
    </Fragment>
  );
}
```

Both forms provide the same basic grouping behavior.

### 2.9.3 Fragments in lists

The explicit fragment syntax supports the `key` prop.

```jsx
import { Fragment } from "react";

function App() {
  const users = [
    { id: 1, name: "Alex", role: "Developer" },
    { id: 2, name: "Sam", role: "Designer" },
  ];

  return (
    <section>
      {users.map((user) => (
        <Fragment key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.role}</p>
        </Fragment>
      ))}
    </section>
  );
}
```

The shorthand fragment syntax cannot accept a `key`.

Lists and keys will be covered in detail in a later topics.

### 2.9.4 Fragments for valid HTML structure

Fragments are useful when adding a wrapper element would produce invalid HTML.

```jsx
function TableCells() {
  return (
    <>
      <td>Alex</td>
      <td>Developer</td>
    </>
  );
}

function App() {
  return (
    <table>
      <tbody>
        <tr>
          <TableCells />
        </tr>
      </tbody>
    </table>
  );
}
```

Resulting DOM:

```html
<table>
  <tbody>
    <tr>
      <td>Alex</td>
      <td>Developer</td>
    </tr>
  </tbody>
</table>
```

A `div` wrapper inside the table row would produce invalid HTML.

Use fragments when grouping is required but an additional DOM element is unnecessary.

Use actual HTML elements when the wrapper provides semantic meaning, styling, or layout behavior.

---

## 2.10 Comments in JSX

JavaScript comments inside JSX are written using curly braces and block comment syntax.

### Single-line comment

```jsx
function App() {
  return (
    <div>
      {/* Main heading */}
      <h1>Welcome</h1>
    </div>
  );
}
```

### Multiline comment

```jsx
function App() {
  return (
    <div>
      {/*
        This section contains
        the application heading.
      */}
      <h1>Welcome</h1>
    </div>
  );
}
```

### Commenting out JSX elements

```jsx
function App() {
  return (
    <div>
      <h1>Dashboard</h1>

      {/* <p>This paragraph is temporarily hidden.</p> */}
    </div>
  );
}
```

Outside JSX, normal JavaScript comments can be used.

```jsx
function App() {
  // Application title
  const title = "Dashboard";

  return <h1>{title}</h1>;
}
```

HTML comment syntax is not valid inside JSX.

```html
<!-- HTML comment -->
```

---

## 2.11 Rendering JavaScript Values

React handles different JavaScript values differently when they are used as children.

| Value | Rendering behavior |
|---|---|
| String | Rendered as text |
| Number | Rendered as text |
| React element | Rendered as the described UI |
| Array of valid React nodes | Rendered as a collection |
| `true` | Nothing visible |
| `false` | Nothing visible |
| `null` | Nothing visible |
| `undefined` | Nothing visible |
| Plain object | Runtime error |
| Function | Not valid as a normal rendered child |

### 2.11.1 Rendering strings and numbers

```jsx
function App() {
  return (
    <div>
      <p>{"Hello"}</p>
      <p>{100}</p>
      <p>{0}</p>
    </div>
  );
}
```

Output:

```text
Hello
100
0
```

### 2.11.2 Rendering boolean and empty values

```jsx
function App() {
  return (
    <div>
      <p>Value 1: {true}</p>
      <p>Value 2: {false}</p>
      <p>Value 3: {null}</p>
      <p>Value 4: {undefined}</p>
    </div>
  );
}
```

Output:

```text
Value 1:
Value 2:
Value 3:
Value 4:
```

React does not display these values as text.

To display them explicitly, convert them to strings.

```jsx
function App() {
  return (
    <div>
      <p>{String(true)}</p>
      <p>{String(false)}</p>
      <p>{String(null)}</p>
      <p>{String(undefined)}</p>
    </div>
  );
}
```

### 2.11.3 Rendering objects

#### Incorrect

```jsx
function App() {
  const user = {
    name: "Alex",
    age: 23,
  };

  return <div>{user}</div>;
}
```

React cannot render a plain object directly as a child.

#### Correct: Render individual properties

```jsx
function App() {
  const user = {
    name: "Alex",
    age: 23,
  };

  return (
    <div>
      <p>{user.name}</p>
      <p>{user.age}</p>
    </div>
  );
}
```

#### Correct: Convert the object to a string for debugging

```jsx
function App() {
  const user = {
    name: "Alex",
    age: 23,
  };

  return <pre>{JSON.stringify(user, null, 2)}</pre>;
}
```

Output:

```json
{
  "name": "Alex",
  "age": 23
}
```

The `pre` element preserves whitespace and formatting.

### 2.11.4 Rendering arrays

React can render arrays containing valid React nodes.

```jsx
function App() {
  const numbers = [10, 20, 30];

  return <div>{numbers}</div>;
}
```

Visible output:

```text
102030
```

React does not automatically add separators.

To display comma-separated values:

```jsx
function App() {
  const numbers = [10, 20, 30];

  return <div>{numbers.join(", ")}</div>;
}
```

Output:

```text
10, 20, 30
```

Arrays can also be transformed into JSX elements.

```jsx
function App() {
  const languages = ["JavaScript", "Python", "Java"];

  return (
    <ul>
      {languages.map((language) => (
        <li key={language}>{language}</li>
      ))}
    </ul>
  );
}
```

Here, each language becomes a separate list item.

### 2.11.5 The logical AND rendering pitfall

Consider the following example:

```jsx
function App() {
  const messageCount = 0;

  return (
    <div>
      {messageCount && <p>You have new messages.</p>}
    </div>
  );
}
```

Output:

```text
0
```

The JavaScript `&&` operator returns its first falsy operand when that operand is falsy.

Since `messageCount` is `0`, the expression evaluates to `0`, which React renders.

Correct implementation:

```jsx
function App() {
  const messageCount = 0;

  return (
    <div>
      {messageCount > 0 && <p>You have new messages.</p>}
    </div>
  );
}
```

The comparison evaluates to `false`, which React does not visibly render.

---

## 2.12 JSX Escaping and Security

React automatically escapes ordinary string values rendered through JSX.

This helps prevent cross-site scripting (XSS) vulnerabilities when displaying untrusted text.

### 2.12.1 Rendering untrusted text

```jsx
function App() {
  const userInput = "<strong>Hello</strong>";

  return <div>{userInput}</div>;
}
```

Visible output:

```text
<strong>Hello</strong>
```

The string is displayed as text rather than interpreted as HTML markup.

Similarly:

```jsx
function App() {
  const userInput = "<script>alert('Hello')</script>";

  return <div>{userInput}</div>;
}
```

The script is displayed as text and is not executed through this ordinary JSX interpolation.

### 2.12.2 Rendering raw HTML

React provides `dangerouslySetInnerHTML` for inserting raw HTML into an element.

```jsx
function App() {
  const htmlContent = "<strong>Hello React</strong>";

  return (
    <div
      dangerouslySetInnerHTML={{
        __html: htmlContent,
      }}
    />
  );
}
```

Here, the browser interprets the string as HTML, and the text appears bold.

The required object contains a property named `__html`.

### 2.12.3 Security considerations

Do not pass unsanitized user-controlled HTML to `dangerouslySetInnerHTML`.

Raw HTML may contain malicious markup, event handler attributes, or other content that introduces security vulnerabilities.

If an application must render externally supplied HTML, use an appropriate HTML sanitization library and security policy.

React's automatic text escaping does not eliminate every possible XSS vulnerability. Unsafe URLs, direct DOM manipulation, third-party code, and raw HTML insertion require additional security considerations.

---

## 2.13 Common Mistakes in JSX

### Mistake 1: Using `class` instead of `className`

Incorrect:

```jsx
<div class="container">Content</div>
```

Correct:

```jsx
<div className="container">Content</div>
```

### Mistake 2: Forgetting curly braces

Incorrect:

```jsx
const name = "Alex";

const element = <h1>Hello, name</h1>;
```

Output:

```text
Hello, name
```

Correct:

```jsx
const element = <h1>Hello, {name}</h1>;
```

Output:

```text
Hello, Alex
```

### Mistake 3: Quoting a dynamic attribute

Incorrect:

```jsx
const imageUrl = "/profile.png";

const image = <img src="{imageUrl}" alt="Profile" />;
```

The attribute receives the literal string `"{imageUrl}"`.

Correct:

```jsx
const image = <img src={imageUrl} alt="Profile" />;
```

### Mistake 4: Using CSS strings for inline styles

Incorrect:

```jsx
<h1 style="color: red; font-size: 24px">
  Hello
</h1>
```

Correct:

```jsx
<h1 style={{ color: "red", fontSize: "24px" }}>
  Hello
</h1>
```

### Mistake 5: Rendering plain objects

Incorrect:

```jsx
const user = { name: "Alex" };

const element = <p>{user}</p>;
```

Correct:

```jsx
const element = <p>{user.name}</p>;
```

### Mistake 6: Using statements directly inside JSX

Incorrect:

```jsx
<div>{if (true) { "Hello" }}</div>
```

Correct:

```jsx
<div>{true ? "Hello" : "Goodbye"}</div>
```

### Mistake 7: Calling an event handler immediately

Incorrect:

```jsx
function App() {
  function handleClick() {
    console.log("Clicked");
  }

  return <button onClick={handleClick()}>Click</button>;
}
```

The function executes during rendering rather than waiting for the click.

Correct:

```jsx
function App() {
  function handleClick() {
    console.log("Clicked");
  }

  return <button onClick={handleClick}>Click</button>;
}
```

---

## 2.14 JSX Best Practices

- Use meaningful variable names for dynamic JSX values.
- Keep JSX readable by moving complex calculations outside the returned markup.
- Use fragments instead of unnecessary wrapper elements.
- Prefer semantic HTML elements.
- Use `className` and appropriate CSS classes for general styling.
- Use inline styles primarily for dynamic style values.
- Avoid deeply nested conditional expressions.
- Use parentheses when returning multiline JSX.
- Avoid side effects inside JSX expressions.
- Provide meaningful alternative text for informative images.
- Use empty alternative text for purely decorative images.
- Associate form labels with their corresponding inputs.
- Avoid rendering unsanitized raw HTML.
- Use consistent indentation and formatting.

### Example: Moving complex logic outside JSX

Less readable:

```jsx
function App() {
  const price = 1000;
  const discount = 10;
  const tax = 18;

  return (
    <p>
      Total: ₹
      {(
        (price - (price * discount) / 100) *
        (1 + tax / 100)
      ).toFixed(2)}
    </p>
  );
}
```

More readable:

```jsx
function App() {
  const price = 1000;
  const discount = 10;
  const tax = 18;

  const discountedPrice = price - (price * discount) / 100;
  const total = discountedPrice * (1 + tax / 100);

  return <p>Total: ₹{total.toFixed(2)}</p>;
}
```

Both produce the same result, but the second version separates calculations from UI markup.
