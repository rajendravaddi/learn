# React Fundamentals and JSX

## 1. Introduction to React

React is an open-source JavaScript library for building interactive user interfaces using independent, reusable pieces called **components**. Developers describe the desired UI, and React manages the necessary DOM updates when application data changes.

### 1.1 Declarative vs Imperative Programming

Imperative programming specifies **how** to perform an operation, whereas declarative programming describes **what** result is desired.

**Imperative JavaScript:**

```javascript
const heading = document.createElement("h1");
heading.textContent = "Welcome to React";
heading.className = "title";
document.getElementById("root").appendChild(heading);
```

**Declarative React:**

```jsx
function App() {
  return <h1 className="title">Welcome to React</h1>;
}
```

| Imperative | Declarative |
|---|---|
| Specifies individual operations | Describes the desired UI |
| Manually manipulates the DOM | React manages DOM updates |
| Can become complex as interfaces change | Simplifies dynamic UI development |

### 1.2 Basic React Application

A minimal application contains an HTML entry point, a JavaScript entry point, and a root component. These examples assume a JSX-enabled development environment such as Vite.

**`index.html`**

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

**`src/main.jsx`**

```jsx
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

const root = createRoot(document.getElementById("root"));
root.render(<App />);
```

**`src/App.jsx`**

```jsx
export default function App() {
  return <h1>Hello, React!</h1>;
}
```

- `createRoot()` creates a React root associated with the selected DOM container.
- `<App />` creates a React element representing the `App` component.
- `root.render()` requests React to render that element inside the root container.

## 2. Introduction to JSX

### 2.1 What is JSX and why use it?

JSX (JavaScript XML) is a JavaScript syntax extension that allows HTML-like markup inside JavaScript. It describes UI structure and content while keeping related markup and logic together within components.

JSX is optional: React can create elements using `createElement()` directly.

```jsx
import { createElement } from "react";

// Without JSX
const first = createElement(
  "div",
  { className: "container" },
  createElement("h1", null, "Welcome"),
  createElement("p", null, "Learning React")
);

// With JSX: equivalent UI
const second = (
  <div className="container">
    <h1>Welcome</h1>
    <p>Learning React</p>
  </div>
);
```

JSX improves readability of nested UI structures, supports JavaScript expressions, and allows tooling to detect syntax errors during compilation. Ordinary interpolated text is also escaped by React.

JSX expressions can be assigned to variables, returned from functions, passed as arguments, or embedded in other JSX.

### 2.2 How JSX Works

Browsers do not natively understand JSX. Tools such as Babel, SWC, and esbuild transform it into regular JavaScript.

```text
JSX → JavaScript transformation → React elements → React rendering → DOM updates
```

**Original JSX:**

```jsx
const element = <h1 className="title">Hello React</h1>;
```

**Classic JSX transform:**

```javascript
const element = React.createElement("h1", { className: "title" }, "Hello React");
```

The signature is `createElement(type, props, ...children)`:

- `type`: HTML tag name or React component.
- `props`: properties associated with the element.
- `children`: text, nested elements, or other supported nodes.

**Automatic JSX runtime:**

```javascript
import { jsx as _jsx } from "react/jsx-runtime";

const element = _jsx("h1", {
  className: "title",
  children: "Hello React",
});
```

The exact generated code depends on the compiler configuration. With the automatic runtime, importing `React` solely for JSX is generally unnecessary. Explicitly used APIs such as `useState`, `useEffect`, and `createElement` still require imports.

### 2.3 React Elements

A React element is a lightweight description of what React should render, not an actual browser DOM element.

```jsx
const element = <h1>Hello</h1>;
```

Conceptually, this describes an object similar to:

```javascript
{
  type: "h1",
  props: { children: "Hello" }
}
```

This is a simplified representation, not the complete internal element structure. React uses these descriptions to determine the UI.

## 3. JSX Syntax and Rules

### 3.1 JSX vs HTML

| HTML | JSX |
|---|---|
| `class` | `className` |
| `for` | `htmlFor` |
| `onclick` | `onClick` |
| `tabindex` | `tabIndex` |
| `readonly` | `readOnly` |
| `<img>` | `<img />` |
| `<input>` | `<input />` |
| String-valued `style` | JavaScript object-valued `style` |
| `<!-- comment -->` | `{/* comment */}` |

```jsx
function App() {
  function submitForm() {
    console.log("Form submitted");
  }

  return (
    <div className="container">
      <label htmlFor="username">Username</label>
      <input id="username" type="text" tabIndex={0} />
      <button onClick={submitForm}>Submit</button>
    </div>
  );
}
```

Most DOM attributes use camelCase, but `aria-*` and `data-*` retain their hyphenated names. Event handlers receive functions rather than strings of JavaScript code.

### 3.2 Enclose Adjacent JSX Elements

Adjacent JSX elements must form a single valid expression.

```jsx
// Invalid JSX
return (
  <h1>Welcome</h1>
  <p>Learning React</p>
);
```

Use a parent element or a fragment:

```jsx
return (
  <>
    <h1>Welcome</h1>
    <p>Learning React</p>
  </>
);
```

This is a JSX syntax rule, not a requirement that every component return exactly one DOM element. Components may also return arrays, strings, numbers, or other supported React nodes.

### 3.3 React Fragments

Fragments group nodes without introducing an extra DOM element. Use a real wrapper when it provides semantic meaning, styling, or layout behavior.

The shorthand syntax `<>...</>` and explicit `<Fragment>...</Fragment>` provide the same basic grouping behavior. Use the explicit syntax when a fragment needs a `key`:

```jsx
import { Fragment } from "react";

function UserDetails() {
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

Shorthand fragments cannot accept a `key`. Fragments also help preserve valid HTML structure, for example when a component returns multiple table cells:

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
        <tr><TableCells /></tr>
      </tbody>
    </table>
  );
}
```

A `div` wrapper inside the table row would be invalid.

### 3.4 Close Tags and Use Valid Nesting

All JSX tags must be explicitly closed. Elements without children can use self-closing syntax; elements with children need matching opening and closing tags.

```jsx
<div>
  <img src="/logo.png" alt="Application logo" />
  <input type="text" />
  <br />
  <p>Content</p>
</div>
```

Follow HTML nesting rules. For example, `<p><div>Content</div></p>` is invalid; use a `div` containing a paragraph and other elements instead. Invalid nesting can cause browser parsing differences, React warnings, and hydration problems in server-rendered applications.

### 3.5 Multiline JSX and Automatic Semicolon Insertion

Use parentheses for multiline JSX and place the opening parenthesis on the same line as `return`.

```jsx
return (
  <section>
    <h1>Welcome</h1>
    <p>Learning JSX</p>
  </section>
);
```

Writing `return` on a line by itself before the JSX can cause JavaScript's automatic semicolon insertion to interpret it as `return;`, so the intended JSX is not returned.

### 3.6 Comments

Inside JSX, use JavaScript block comments within curly braces. Outside JSX, ordinary JavaScript comments work normally.

```jsx
function App() {
  // Application title
  const title = "Dashboard";

  return (
    <div>
      {/* Main heading */}
      <h1>{title}</h1>
      {/*
        Multiline comment
        describing this section.
      */}
      {/* <p>Temporarily hidden content</p> */}
    </div>
  );
}
```

HTML comment syntax (`<!-- ... -->`) is not valid inside JSX.

## 4. JavaScript Expressions in JSX

Curly braces embed JavaScript expressions in JSX. An expression evaluates to a value.

```jsx
function App() {
  const user = { name: "Alex", role: "Developer" };
  const price = 500;
  const quantity = 3;
  const isLoggedIn = true;
  const hasNotification = true;
  const heading = <h1>Dashboard</h1>;

  function formatName(name) {
    return name.toUpperCase();
  }

  return (
    <section>
      {heading}
      <p>Hello, {user.name}</p>
      <p>{`${user.name} - ${user.role}`}</p>
      <p>Total: ₹{price * quantity}</p>
      <p>Price: ₹{price.toFixed(2)}</p>
      <p>{formatName(user.name)}</p>
      <p>{isLoggedIn ? "Welcome back!" : "Please log in"}</p>
      {hasNotification && <p>You have a new message.</p>}
    </section>
  );
}
```

This demonstrates variables, object properties, string and arithmetic expressions, method and function calls, stored JSX, ternary expressions, and logical AND. Functions called during rendering should avoid side effects such as modifying external data or making network requests.

Without braces, `<h1>Hello, name</h1>` renders the literal word `name`, not the variable's value.

### 4.1 Expressions vs Statements

| Valid expressions | Statements not directly allowed inside braces |
|---|---|
| `name`, `user.name` | `const name = "Alex"` |
| `price * quantity` | `if`, `switch` |
| `getName()` | `for`, `while` |
| `condition ? a : b` | `return` |
| `items.map(...)` | |

Use a ternary expression or perform statement-based logic before returning JSX:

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

Equivalent JSX: `<p>{isLoggedIn ? "Welcome" : "Please log in"}</p>`.

## 5. JSX Attributes

Attributes provide information to DOM elements and components. Use quotes for literal strings and curly braces for JavaScript expressions.

```jsx
function App() {
  const imageUrl = "/profile.png";
  const isActive = true;
  const isDisabled = false;
  const productId = 101;

  return (
    <div>
      <img src={imageUrl} alt="User profile" width={200} height={100} />
      <button
        className={`button ${isActive ? "active" : "inactive"}`}
        disabled={isDisabled}
        data-product-id={productId}
        aria-label="View product details"
      >
        View Product
      </button>
    </div>
  );
}
```

| Attribute type | Example |
|---|---|
| Static string | `alt="User profile"` |
| Dynamic value | `src={imageUrl}` |
| Dynamic class | `className={isActive ? "active" : "inactive"}` |
| Numeric | `width={200}` |
| Boolean | `disabled={isDisabled}` |
| Custom data | `data-product-id={101}` |
| Accessibility | `aria-label="Close notification"` |

- `src="{imageUrl}"` passes a literal string, not the variable value.
- A boolean attribute without a value, such as `disabled`, is equivalent to `disabled={true}`.
- `disabled="false"` is a string, not the boolean `false`, and can leave the button disabled. Use `disabled={false}` instead.
- Custom data attributes appear in the DOM as strings (e.g., `data-product-id="101"`).
- ARIA attributes help assistive technologies understand UI purpose and state. Prefer semantic HTML whenever possible.

### 5.1 Spread Attributes

Spread syntax passes multiple properties from an object:

```jsx
const attributes = {
  src: "/logo.png",
  alt: "Application logo",
  width: 150,
  height: 150,
};

const image = <img {...attributes} width={200} />;
```

Attribute order matters: later values override earlier ones. Here the final width is `200`. Use spreads carefully to avoid forwarding unintended properties to DOM elements.

### 5.2 Event Handler References

```jsx
<button onClick={handleClick}>Click</button>   // Pass the function
<button onClick={handleClick()}>Click</button> // Call during rendering
```

For an ordinary event handler, pass the function rather than invoking it immediately. Event handling is covered separately.

## 6. Styling in JSX

### 6.1 External CSS

Define CSS rules in a separate file and assign classes using `className`.

**`App.css`**

```css
.container {
  padding: 20px;
  background-color: #f5f5f5;
}
.title {
  color: navy;
  font-size: 28px;
}
```

**`App.jsx`**

```jsx
import "./App.css";

export default function App() {
  return (
    <div className="container">
      <h1 className="title">React Fundamentals</h1>
    </div>
  );
}
```

### 6.2 Inline Styles

The `style` prop accepts a JavaScript object, not a CSS string.

```jsx
<h1 style={{ color: "blue", fontSize: "24px" }}>Hello React</h1>
```

The outer braces enter JavaScript expression mode; the inner braces create an object. The object may also be stored in a variable and calculated dynamically:

```jsx
function App() {
  const isAvailable = true;
  const statusStyle = {
    color: isAvailable ? "green" : "red",
    backgroundColor: "#f5f5f5",
    borderRadius: 8,
    padding: 16,
    width: "50%",
    fontSize: "1.5rem",
    marginTop: "2em",
    opacity: 0.8,
    fontWeight: 600,
    textAlign: "center",
    "--accent-color": "royalblue",
    borderColor: "var(--accent-color)",
  };

  return <p style={statusStyle}>{isAvailable ? "Available" : "Unavailable"}</p>;
}
```

- CSS property names generally use camelCase: `background-color` becomes `backgroundColor`, and `font-size` becomes `fontSize`.
- React appends `px` to numeric values for many length-based properties, such as `padding: 16` and `borderRadius: 8`.
- Unitless properties such as `opacity` and `fontWeight` do not receive `px`.
- Use strings for other units, such as `"50%"`, `"1.5rem"`, and `"2em"`.
- CSS custom properties retain their original names, such as `"--accent-color"`.

### 6.3 External CSS vs Inline Styles

| External CSS | Inline styles |
|---|---|
| Separate, reusable CSS rules | JavaScript style objects |
| Supports pseudo-classes and media queries | Does not directly support either |
| Suitable for general and responsive styling | Useful for calculated, dynamic values |

Prefer CSS classes for general styling and inline styles when values depend directly on JavaScript calculations.

## 7. Rendering JavaScript Values

React treats different values differently when they appear as children.

| Value | Rendering behavior |
|---|---|
| String | Rendered as text |
| Number (including `0`) | Rendered as text |
| React element | Rendered as the described UI |
| Array of valid React nodes | Rendered as a collection |
| `true`, `false`, `null`, `undefined` | Nothing visible |
| Plain object | Runtime error |
| Function | Not valid as an ordinary rendered child |

Use `String(value)` to display boolean or empty values explicitly, for example `<p>{String(false)}</p>` displays `false`.

### 7.1 Objects and Arrays

```jsx
function App() {
  const user = { name: "Alex", age: 23 };
  const numbers = [10, 20, 30];
  const languages = ["JavaScript", "Python", "Java"];

  return (
    <div>
      <p>{user.name}</p>
      <pre>{JSON.stringify(user, null, 2)}</pre>
      <p>{numbers}</p>
      <p>{numbers.join(", ")}</p>
      <ul>
        {languages.map((language) => (
          <li key={language}>{language}</li>
        ))}
      </ul>
    </div>
  );
}
```

- Rendering `{user}` directly causes an error. Render individual properties or use `JSON.stringify()` for debugging; `pre` preserves formatting.
- Rendering `{numbers}` displays `102030` because React does not automatically insert separators.
- `numbers.join(", ")` displays `10, 20, 30`.
- `map()` transforms array items into JSX elements. Lists and keys are covered separately.

### 7.2 Logical AND Rendering Pitfall

```jsx
const messageCount = 0;

// Renders 0
{messageCount && <p>You have new messages.</p>}

// Renders nothing when the count is zero
{messageCount > 0 && <p>You have new messages.</p>}
```

These are JSX child expressions. JavaScript's `&&` returns the first operand if it is falsy, otherwise the second operand. Since React renders numeric `0`, use an explicit boolean comparison when the condition is numeric.

## 8. JSX Escaping and Security

React automatically escapes ordinary string values rendered through JSX, helping prevent cross-site scripting (XSS) when displaying untrusted text.

```jsx
const userInput = "<strong>Hello</strong>";
const element = <div>{userInput}</div>;
```

The browser displays the literal text `<strong>Hello</strong>` rather than interpreting it as markup. Similarly, a string containing a script tag is displayed as text rather than executed through ordinary interpolation.

### 8.1 Rendering Raw HTML

`dangerouslySetInnerHTML` inserts a string as HTML instead of rendering it as escaped text. It accepts an object with an `__html` property.

```jsx
const htmlContent = "<strong>Hello React</strong>";
const element = <div dangerouslySetInnerHTML={{ __html: htmlContent }} />;
```

The text now appears bold because the browser interprets the HTML.

Never pass unsanitized user-controlled HTML to `dangerouslySetInnerHTML`. Use an appropriate HTML sanitization library and security policy when rendering externally supplied HTML. Automatic escaping does not eliminate every XSS risk: unsafe URLs, direct DOM manipulation, third-party code, and raw HTML insertion require additional care.

## 9. JSX Best Practices

- Use meaningful names, consistent indentation, and readable JSX.
- Move complex calculations outside markup and avoid deeply nested conditional expressions.
- Keep rendering free of side effects.
- Prefer semantic HTML and fragments over unnecessary wrappers.
- Prefer CSS classes for general styling and inline styles for calculated values.
- Provide meaningful `alt` text for informative images and `alt=""` for purely decorative images.
- Associate form labels with inputs using `htmlFor` and matching `id` values.
- Avoid unsanitized raw HTML.

For example, calculate the total before returning JSX instead of embedding the entire formula in markup:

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