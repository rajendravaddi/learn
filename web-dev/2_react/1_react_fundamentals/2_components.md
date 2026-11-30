# Components

## 1. What is a Component?

A component is a reusable and independent unit of a React user interface.

Components allow developers to divide a complex user interface into smaller, manageable pieces.

A component can represent:

- A button.
- A navigation bar.
- A product card.
- A search bar.
- A login form.
- A complete page.
- An entire application.

A React function component is a JavaScript function that React calls to determine what should be rendered.

### Basic example

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}
```

The `Welcome` function defines a React component.

To use the component:

```jsx
function App() {
  return <Welcome />;
}
```

Output:

```text
Welcome to React
```

### Component vs React element

A component defines how a part of the UI should be rendered.

A React element describes a particular instance of UI.

```jsx
function Welcome() {
  return <h1>Welcome</h1>;
}

const element = <Welcome />;
```

Here:

- `Welcome` is the component definition.
- `<Welcome />` is a React element whose type is the `Welcome` component.
- `<h1>Welcome</h1>` is the element returned by the component when React renders it.

| Component | React element |
|---|---|
| Defines UI behavior and structure | Describes UI to be rendered |
| Usually a function or class | A React element object |
| Can be reused | Represents a particular element description |
| Can contain logic and state | Contains element type and properties |

---

## 2. Why Components?

Consider a web application containing a header, sidebar, main content area, and footer.

Without separating the interface into components, all markup and logic may be placed in one large function.

Component-based development divides the interface into smaller pieces.

```text
Application
├── Header
├── Sidebar
├── MainContent
│   ├── ProductCard
│   ├── ProductCard
│   └── ProductCard
└── Footer
```

Each component is responsible for a particular part of the interface.

### Advantages of components

**Reusability:** The same component can be used in multiple locations.

**Maintainability:** Changes to one component are easier to manage.

**Separation of concerns:** Related markup and logic can be grouped together.

**Modularity:** Complex interfaces can be constructed from smaller units.

**Testability:** Individual components can be tested independently.

**Consistency:** Reusable components help maintain consistent appearance and behavior.

---

## 3. Types of Components

React primarily supports two traditional ways of defining components:

1. Function components.
2. Class components.

| Function components | Class components |
|---|---|
| Defined using JavaScript functions | Defined using JavaScript classes |
| Use hooks for stateful React logic | Use class state and lifecycle methods |
| Do not use `this` | Commonly use `this` |
| Usually less boilerplate | Usually more boilerplate |
| Recommended for new React code | Common in older React codebases |

Function components are the preferred approach for modern React development.

Class components remain supported and are useful to understand when maintaining existing applications.

---

## 4. Function Components

A function component is a JavaScript function that returns a React node, commonly written using JSX.

### 4.1 Function declaration

```jsx
function Greeting() {
  return <h1>Hello, React!</h1>;
}

export default Greeting;
```

### 4.2 Arrow function component

```jsx
const Greeting = () => {
  return <h1>Hello, React!</h1>;
};

export default Greeting;
```

### 4.3 Implicit return

An arrow function can return JSX without explicitly using the `return` keyword.

```jsx
const Greeting = () => <h1>Hello, React!</h1>;
```

For multiline JSX:

```jsx
const Greeting = () => (
  <div>
    <h1>Hello, React!</h1>
    <p>Learning function components</p>
  </div>
);
```

All three forms define valid function components.

---

## 5. Class Components

A class component is defined using a JavaScript class that extends React's `Component` class.

A class component must provide a `render()` method.

### Basic class component

```jsx
import { Component } from "react";

class Greeting extends Component {
  render() {
    return <h1>Hello, React!</h1>;
  }
}

export default Greeting;
```

Usage:

```jsx
function App() {
  return <Greeting />;
}
```

Output:

```text
Hello, React!
```

### Explanation

- `Component` is imported from React.
- The `Greeting` class extends `Component`.
- The `render()` method describes the component's UI.
- React manages the class component instance and calls its rendering logic.

### Class component with local data

```jsx
import { Component } from "react";

class UserProfile extends Component {
  render() {
    const name = "Alex";
    const role = "Developer";

    return (
      <div>
        <h2>{name}</h2>
        <p>{role}</p>
      </div>
    );
  }
}
```

### Equivalent function component

```jsx
function UserProfile() {
  const name = "Alex";
  const role = "Developer";

  return (
    <div>
      <h2>{name}</h2>
      <p>{role}</p>
    </div>
  );
}
```

Both implementations describe the same UI.

Function components require less boilerplate and integrate naturally with modern React hooks.

---

## 6. Component Naming Conventions

React component names must begin with an uppercase letter when used as JSX tags.

This allows React and the JSX transform to distinguish custom components from built-in HTML elements.

### Correct

```jsx
function Header() {
  return <h1>Application Header</h1>;
}

function App() {
  return <Header />;
}
```

### Incorrect

```jsx
function header() {
  return <h1>Application Header</h1>;
}

function App() {
  return <header />;
}
```

The lowercase `<header />` is interpreted as the native HTML `header` element, not the JavaScript function named `header`.

### Naming conventions

Use PascalCase for component names.

```text
Header
UserProfile
ProductCard
NavigationBar
LoginForm
```

Use descriptive names that communicate the component's responsibility.

Less descriptive:

```jsx
function Box1() {
  return <div>User Information</div>;
}
```

More descriptive:

```jsx
function UserInformation() {
  return <div>User Information</div>;
}
```

Use consistent file naming conventions.

```text
UserProfile.jsx
ProductCard.jsx
NavigationBar.jsx
```

React does not require component filenames to match their component names, but doing so improves project organization.

---

## 7. Importing and Exporting Components

Components can be defined in separate files and imported wherever they are required.

This helps organize applications as they grow.

JavaScript provides two primary export mechanisms:

- Default exports.
- Named exports.

### 7.1 Default exports

A module can contain one default export.

#### Header.jsx

```jsx
function Header() {
  return <h1>My Application</h1>;
}

export default Header;
```

#### App.jsx

```jsx
import Header from "./Header.jsx";

function App() {
  return <Header />;
}

export default App;
```

A default import does not require curly braces.

The importing module can choose a different local name.

```jsx
import ApplicationHeader from "./Header.jsx";
```

Usage:

```jsx
function App() {
  return <ApplicationHeader />;
}
```

Although renaming is allowed, keeping the original component name generally improves readability.

### 7.2 Named exports

A module can contain multiple named exports.

#### Layout.jsx

```jsx
export function Header() {
  return <header>Application Header</header>;
}

export function Footer() {
  return <footer>Application Footer</footer>;
}
```

#### App.jsx

```jsx
import { Header, Footer } from "./Layout.jsx";

function App() {
  return (
    <>
      <Header />
      <main>Application Content</main>
      <Footer />
    </>
  );
}

export default App;
```

Named imports require curly braces and must match the exported names unless an alias is used.

### 7.3 Renaming named imports

```jsx
import { Header as ApplicationHeader } from "./Layout.jsx";
```

Usage:

```jsx
function App() {
  return <ApplicationHeader />;
}
```

### 7.4 Combining default and named exports

#### Dashboard.jsx

```jsx
export function DashboardHeader() {
  return <h1>Dashboard</h1>;
}

function Dashboard() {
  return (
    <section>
      <DashboardHeader />
      <p>Dashboard content</p>
    </section>
  );
}

export default Dashboard;
```

#### App.jsx

```jsx
import Dashboard, {
  DashboardHeader,
} from "./Dashboard.jsx";

function App() {
  return (
    <>
      <DashboardHeader />
      <Dashboard />
    </>
  );
}
```

### Default exports vs named exports

| Default exports | Named exports |
|---|---|
| One default export per module | Multiple named exports per module |
| Imported without braces | Imported with braces |
| Import name can be chosen freely | Export name must match or be aliased |
| Useful for a module's primary component | Useful for multiple related exports |

Both approaches are valid. Consistency within a project is more important than universally preferring one approach.

### 7.5 Organizing component files

A simple project structure might look like:

```text
src/
├── components/
│   ├── Header.jsx
│   ├── Footer.jsx
│   └── UserProfile.jsx
├── App.jsx
├── App.css
└── main.jsx
```

Components can be imported using relative paths.

```jsx
import Header from "./components/Header.jsx";
import Footer from "./components/Footer.jsx";
import UserProfile from "./components/UserProfile.jsx";
```

---

## 8. Rendering Components

Components are normally rendered using JSX syntax.

```jsx
function Header() {
  return <h1>Welcome</h1>;
}

function App() {
  return (
    <div>
      <Header />
    </div>
  );
}
```

### Self-closing component syntax

Use self-closing syntax when the component receives no children.

```jsx
<Header />
<Footer />
<UserProfile />
```

### Opening and closing component tags

Components can also be written with opening and closing tags.

```jsx
<Card>
  <h2>Card title</h2>
  <p>Card description</p>
</Card>
```

The nested content is passed to the component through its `children` prop.

The `Card` component must render that content for it to appear.

```jsx
function Card({ children }) {
  return <section className="card">{children}</section>;
}
```

Props and component composition will be covered in the next file.

### Rendering multiple instances

```jsx
function Greeting() {
  return <p>Hello!</p>;
}

function App() {
  return (
    <div>
      <Greeting />
      <Greeting />
      <Greeting />
    </div>
  );
}
```

Output:

```text
Hello!
Hello!
Hello!
```

Each occurrence represents a separate component position in the React tree.

When components use state, separate positions generally maintain independent state.

### Do not call components directly

Avoid invoking React components as ordinary functions.

```jsx
function App() {
  return Header();
}
```

Although a simple component may appear to work when called directly, this bypasses the normal component boundary managed by React.

Prefer:

```jsx
function App() {
  return <Header />;
}
```

Using JSX allows React to manage component identity, rendering, hooks, and reconciliation correctly.

---

## 9. Nested Components

Components can render other components to construct larger user interfaces.

### Basic example

```jsx
function Header() {
  return <header>Application Header</header>;
}

function MainContent() {
  return <main>Application Content</main>;
}

function Footer() {
  return <footer>Application Footer</footer>;
}

function App() {
  return (
    <>
      <Header />
      <MainContent />
      <Footer />
    </>
  );
}
```

Here, `App` is the parent component.

`Header`, `MainContent`, and `Footer` are child components.

### Multiple levels of nesting

```jsx
function ProductTitle() {
  return <h2>Laptop</h2>;
}

function ProductPrice() {
  return <p>Price: ₹50000</p>;
}

function ProductCard() {
  return (
    <article>
      <ProductTitle />
      <ProductPrice />
    </article>
  );
}

function ProductSection() {
  return (
    <section>
      <h1>Products</h1>
      <ProductCard />
    </section>
  );
}

function App() {
  return <ProductSection />;
}
```

Component hierarchy:

```text
App
└── ProductSection
    └── ProductCard
        ├── ProductTitle
        └── ProductPrice
```

### Rendering nested components vs defining nested components

Rendering one component inside another is a normal React pattern.

However, defining a component function inside another component function is generally discouraged.

#### Avoid

```jsx
function App() {
  function Header() {
    return <h1>Welcome</h1>;
  }

  return <Header />;
}
```

Every time `App` executes, a new `Header` function is created.

React can interpret the new function as a different component type, causing the previous component subtree to be replaced and its state to reset.

#### Prefer

```jsx
function Header() {
  return <h1>Welcome</h1>;
}

function App() {
  return <Header />;
}
```

Define components at the module level and render them inside other components.

---

## 10. Reusable Components

Reusability is one of the central benefits of React components.

A component can be defined once and rendered multiple times.

### Example: Reusable button

```jsx
function PrimaryButton() {
  return (
    <button className="primary-button">
      Continue
    </button>
  );
}

function App() {
  return (
    <div>
      <PrimaryButton />
      <PrimaryButton />
      <PrimaryButton />
    </div>
  );
}
```

The same button structure is reused in three places.

If its markup or styling changes, the change is reflected wherever the component is rendered.

### Configurable reusable components

Hardcoded components are reusable, but their flexibility is limited.

Props allow a component to receive different input values.

```jsx
function Button({ label }) {
  return (
    <button className="primary-button">
      {label}
    </button>
  );
}

function App() {
  return (
    <div>
      <Button label="Save" />
      <Button label="Continue" />
      <Button label="Submit" />
    </div>
  );
}
```

Output:

```text
[Save] [Continue] [Submit]
```

The same component definition produces different button labels.

Here, `label` is a prop passed from the parent component.

### When should a component be extracted?

Consider extracting a separate component when:

- A UI section is repeated.
- A section has a clear responsibility.
- A section contains substantial independent logic.
- A section makes its parent component difficult to understand.
- A UI element needs consistent behavior across multiple pages.

Not every HTML element needs to become a separate component.

Avoid creating unnecessary abstractions for simple markup that is unlikely to be reused or independently maintained.

---

## 11. Component Hierarchy

A React application can be understood as a tree of components and elements.

The root component usually represents the application entry point.

Example:

```text
App
├── Header
│   ├── Logo
│   └── Navigation
├── MainContent
│   ├── Sidebar
│   └── ProductSection
│       ├── ProductCard
│       └── ProductCard
└── Footer
```

### Parent component

A component that renders another component.

```jsx
function Parent() {
  return <Child />;
}
```

### Child component

A component rendered within another component.

```jsx
function Child() {
  return <p>Child component</p>;
}
```

### Sibling components

Components rendered under the same parent.

```jsx
function App() {
  return (
    <>
      <Header />
      <MainContent />
      <Footer />
    </>
  );
}
```

`Header`, `MainContent`, and `Footer` are siblings.

### Component tree vs DOM tree

The component tree describes relationships between React components.

The DOM tree describes actual browser nodes.

Consider:

```jsx
function Header() {
  return <h1>Dashboard</h1>;
}

function Content() {
  return <p>Dashboard content</p>;
}

function App() {
  return (
    <main>
      <Header />
      <Content />
    </main>
  );
}
```

Component tree:

```text
App
├── Header
└── Content
```

Resulting DOM tree:

```text
main
├── h1
│   └── Dashboard
└── p
    └── Dashboard content
```

Custom component names such as `App`, `Header`, and `Content` do not become corresponding HTML tags in the browser DOM.

React renders the elements described by those components.

---

## 12. Component Rendering Process

Rendering is the process through which React determines what the user interface should look like.

React's rendering process can be understood through three main stages:

1. Triggering a render.
2. Rendering components.
3. Committing changes to the DOM.

### 12.1 Triggering a render

Rendering can be triggered by:

- The initial `root.render()` call.
- A component's state update.
- Rendering of a parent component.
- Changes to context consumed by a component.
- Updates from subscribed external stores.

A component receiving different props through a parent render may produce different UI.

### 12.2 Rendering components

During the render phase, React calls function components to determine their returned UI descriptions.

```jsx
function Header() {
  return <h1>Welcome</h1>;
}

function App() {
  return (
    <main>
      <Header />
      <p>Application content</p>
    </main>
  );
}
```

Conceptually, React:

1. Calls `App`.
2. Examines the elements returned by `App`.
3. Encounters the `Header` component.
4. Calls `Header`.
5. Determines the resulting UI structure.

Rendering a component does not necessarily mean that the browser DOM changes.

### 12.3 Reconciliation

Reconciliation is the process React uses to determine how the newly rendered UI relates to the previous UI.

React considers element types, component positions, and keys when determining which parts of the existing tree can be preserved or need to be replaced.

### 12.4 Committing changes

During the commit phase, React applies the necessary changes to the DOM.

```text
Render triggered
       |
       v
React calls components
       |
       v
React determines UI changes
       |
       v
React commits DOM changes
       |
       v
Browser displays updated UI
```

### Example: Rendering different values

```jsx
import { createRoot } from "react-dom/client";

function App({ count }) {
  return (
    <div>
      <h1>Counter</h1>
      <p>Count: {count}</p>
    </div>
  );
}

const root = createRoot(document.getElementById("root"));

root.render(<App count={1} />);

setTimeout(() => {
  root.render(<App count={2} />);
}, 1000);
```

Initial output:

```text
Counter
Count: 1
```

After the second render:

```text
Counter
Count: 2
```

React can preserve the existing DOM structure and update the changed text.

In normal interactive applications, component state is generally used to trigger such updates rather than repeatedly calling `root.render()`.

### Render vs commit

| Render phase | Commit phase |
|---|---|
| Determines what the UI should look like | Applies necessary changes |
| Calls component rendering logic | Updates the DOM |
| Must remain pure | Performs host environment updates |
| Can be repeated or interrupted | Commits a completed update |
| Does not guarantee a DOM change | Changes the DOM when necessary |

---

## 13. Component Purity

React expects component rendering logic to be pure.

A pure function has two fundamental characteristics:

- Given the same inputs, it produces the same result.
- It does not modify values outside its local scope or perform unintended side effects.

For React components, the rendered result should be determined by their props, state, and context.

### 13.1 Pure JavaScript function

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}
```

Calling the function with the same inputs produces the same result.

```javascript
calculateTotal(100, 3); // 300
calculateTotal(100, 3); // 300
```

### 13.2 Impure JavaScript function

```javascript
let total = 0;

function addPrice(price) {
  total += price;
  return total;
}
```

Calling the function with the same input can produce different results.

```javascript
addPrice(100); // 100
addPrice(100); // 200
```

The function modifies an external variable.

### 13.3 Pure React component

```jsx
function ProductPrice({ price, quantity }) {
  const total = price * quantity;

  return <p>Total: ₹{total}</p>;
}
```

Given the same input values, the component produces the same UI description.

### 13.4 Impure React component

```jsx
let renderCount = 0;

function Counter() {
  renderCount += 1;

  return <p>Render count: {renderCount}</p>;
}
```

This component modifies an external variable during rendering.

React may call components multiple times, restart rendering, or discard rendering work. Therefore, relying on external mutations during rendering can produce unpredictable results.

### 13.5 Mutating incoming data

Avoid modifying objects or arrays received from outside a component.

Incorrect:

```jsx
function UserProfile({ user }) {
  user.name = user.name.toUpperCase();

  return <h1>{user.name}</h1>;
}
```

The component modifies the original `user` object.

Correct:

```jsx
function UserProfile({ user }) {
  const displayName = user.name.toUpperCase();

  return <h1>{displayName}</h1>;
}
```

The original object remains unchanged.

### 13.6 Local mutation is allowed

Mutating a value created locally during rendering is allowed when that mutation does not affect anything outside the current render.

```jsx
function NumberList() {
  const items = [];

  for (let i = 1; i <= 3; i++) {
    items.push(<li key={i}>{i}</li>);
  }

  return <ul>{items}</ul>;
}
```

The `items` array is created during each component execution.

Mutating this local array does not modify previous renders or external application data.

### 13.7 Side effects

A side effect is an operation that affects something outside the current rendering calculation.

Examples include:

- Sending a network request.
- Modifying an external variable.
- Writing to local storage.
- Starting a timer.
- Directly modifying the DOM.
- Subscribing to external events.

Avoid performing these operations directly during rendering.

User-triggered side effects generally belong in event handlers.

Synchronization with external systems may require effects, which will be covered when learning React hooks.

### 13.8 Non-deterministic values during rendering

Avoid generating non-deterministic values during rendering when the UI depends on stable results.

```jsx
function RandomNumber() {
  return <p>{Math.random()}</p>;
}
```

The output can change even when the component's props, state, and context remain unchanged.

Similarly, reading the current time directly during rendering can produce inconsistent results.

When random or time-dependent values must persist, manage them through appropriate state, event handlers, or synchronization logic.

### 13.9 React Strict Mode

Strict Mode is a development tool that helps identify certain problems in React components.

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

In development, Strict Mode can invoke component rendering logic an additional time to help expose impure rendering.

It can also perform additional checks involving effects and ref callbacks.

These development checks do not imply that the component's visible DOM is committed twice.

Strict Mode's additional checks do not run in production builds.

### Component purity vs `PureComponent`

Component purity is a general requirement for React rendering logic.

React also provides a class API named `PureComponent`, which performs shallow comparisons of props and state to help skip unnecessary renders.

These are related but distinct concepts.

A component can follow pure rendering principles without using `PureComponent`.

---

## 14. Component Identity

React uses a component's type, position in the rendered tree, and key when determining its identity.

Component identity matters because React associates component state with positions in its rendered tree.

### Same component type at the same position

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

function App({ username }) {
  return <Greeting name={username} />;
}
```

When `username` changes, React can preserve the existing `Greeting` component identity because the component type and position remain the same.

### Different component types at the same position

```jsx
function AdminDashboard() {
  return <h1>Admin Dashboard</h1>;
}

function UserDashboard() {
  return <h1>User Dashboard</h1>;
}

function App({ isAdmin }) {
  return isAdmin ? <AdminDashboard /> : <UserDashboard />;
}
```

When the condition changes, React encounters a different component type at that position.

The previous component subtree is removed and the new subtree is mounted.

Any state associated with the removed subtree is discarded.

### Multiple instances of the same component

```jsx
function App() {
  return (
    <div>
      <Greeting name="Alex" />
      <Greeting name="Sam" />
    </div>
  );
}
```

Although both elements use the same component definition, they occupy different positions in the React tree.

They can maintain separate state when stateful logic is introduced.

### Keys and identity

Keys help React distinguish sibling elements.

```jsx
function App() {
  return (
    <div>
      <Greeting key="alex" name="Alex" />
      <Greeting key="sam" name="Sam" />
    </div>
  );
}
```

Keys are particularly important when rendering dynamic lists or intentionally resetting component state.

These concepts will be covered in more detail in the state and lists sections of later files.

---

## 15. Components with TypeScript

TypeScript adds static type checking to JavaScript.

React components written with TypeScript generally use the `.tsx` file extension when they contain JSX.

### JavaScript component

#### Greeting.jsx

```jsx
function Greeting() {
  return <h1>Hello, React!</h1>;
}

export default Greeting;
```

### TypeScript component

#### Greeting.tsx

```tsx
function Greeting() {
  return <h1>Hello, React!</h1>;
}

export default Greeting;
```

For a simple component without typed inputs, the code can remain identical.

TypeScript can infer the return type automatically.

### 15.1 Explicit component return types

A component return type can be specified explicitly when necessary.

```tsx
import type { ReactElement } from "react";

function Greeting(): ReactElement {
  return <h1>Hello, React!</h1>;
}
```

If the component can return `null`, the type must account for it.

```tsx
import type { ReactElement } from "react";

function HiddenComponent(): ReactElement | null {
  return null;
}
```

For most simple components, return type inference is sufficient.

### 15.2 Typing JavaScript values

```tsx
function ProductDetails() {
  const productName: string = "Laptop";
  const price: number = 50000;
  const isAvailable: boolean = true;

  return (
    <article>
      <h2>{productName}</h2>
      <p>Price: ₹{price}</p>
      <p>{isAvailable ? "Available" : "Unavailable"}</p>
    </article>
  );
}
```

Explicit annotations are unnecessary when TypeScript can infer the types.

### 15.3 Typing component props

```tsx
type GreetingProps = {
  name: string;
};

function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}
```

Valid usage:

```tsx
<Greeting name="Alex" />
```

Invalid usage:

```tsx
<Greeting name={123} />
```

TypeScript reports an error because `name` must be a string.

Props typing will be covered in detail in the next file.

### 15.4 Typing inline styles

```tsx
import type { CSSProperties } from "react";

function App() {
  const headingStyle: CSSProperties = {
    color: "navy",
    fontSize: 24,
    textAlign: "center",
  };

  return <h1 style={headingStyle}>Welcome</h1>;
}
```

The `CSSProperties` type helps detect invalid CSS property names and unsupported property values during development.

### 15.5 React.FC

React provides the `FC` type for function components.

```tsx
import type { FC } from "react";

const Greeting: FC = () => {
  return <h1>Hello, React!</h1>;
};
```

With props:

```tsx
import type { FC } from "react";

type GreetingProps = {
  name: string;
};

const Greeting: FC<GreetingProps> = ({ name }) => {
  return <h1>Hello, {name}</h1>;
};
```

Using `FC` is optional.

A regular function with explicitly typed props is often sufficient.

```tsx
function Greeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}
```

Modern React TypeScript definitions do not automatically add a `children` prop to every `FC`. Declare it explicitly when required.

---

## 16. Common Mistakes with Components

### Mistake 1: Lowercase component names

Incorrect:

```jsx
function greeting() {
  return <h1>Hello</h1>;
}

function App() {
  return <greeting />;
}
```

Correct:

```jsx
function Greeting() {
  return <h1>Hello</h1>;
}

function App() {
  return <Greeting />;
}
```

### Mistake 2: Forgetting to return JSX

Incorrect:

```jsx
function Greeting() {
  <h1>Hello</h1>;
}
```

The JSX expression is created but not returned.

Correct:

```jsx
function Greeting() {
  return <h1>Hello</h1>;
}
```

### Mistake 3: Incorrect arrow function syntax

Incorrect:

```jsx
const Greeting = () => {
  <h1>Hello</h1>;
};
```

Correct:

```jsx
const Greeting = () => {
  return <h1>Hello</h1>;
};
```

Or use an implicit return:

```jsx
const Greeting = () => <h1>Hello</h1>;
```

### Mistake 4: Mixing default and named imports

Given:

```jsx
export default function Header() {
  return <h1>Header</h1>;
}
```

Incorrect import:

```jsx
import { Header } from "./Header.jsx";
```

Correct import:

```jsx
import Header from "./Header.jsx";
```

For a named export:

```jsx
export function Header() {
  return <h1>Header</h1>;
}
```

Use:

```jsx
import { Header } from "./Header.jsx";
```

### Mistake 5: Defining components inside other components

Incorrect:

```jsx
function App() {
  function Header() {
    return <h1>Header</h1>;
  }

  return <Header />;
}
```

Correct:

```jsx
function Header() {
  return <h1>Header</h1>;
}

function App() {
  return <Header />;
}
```

### Mistake 6: Calling components as ordinary functions

Avoid:

```jsx
function App() {
  return Header();
}
```

Prefer:

```jsx
function App() {
  return <Header />;
}
```

### Mistake 7: Performing side effects during rendering

Incorrect:

```jsx
function App() {
  localStorage.setItem("visited", "true");

  return <h1>Welcome</h1>;
}
```

Writing to local storage during rendering introduces a side effect.

If the operation is associated with a user action, move it into an event handler.

```jsx
function App() {
  function handleContinue() {
    localStorage.setItem("visited", "true");
  }

  return (
    <button onClick={handleContinue}>
      Continue
    </button>
  );
}
```

### Mistake 8: Creating unnecessarily large components

A component containing unrelated sections, calculations, and responsibilities becomes difficult to maintain.

Instead of:

```jsx
function App() {
  return (
    <div>
      {/* Large navigation section */}
      {/* Large product section */}
      {/* Large account section */}
      {/* Large footer section */}
    </div>
  );
}
```

Separate meaningful sections:

```jsx
function App() {
  return (
    <div>
      <Navigation />
      <ProductSection />
      <AccountSection />
      <Footer />
    </div>
  );
}
```

Each extracted component can be maintained independently.
