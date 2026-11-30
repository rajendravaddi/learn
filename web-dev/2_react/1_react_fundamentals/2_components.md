# Components

## 1. Component Fundamentals

A component is an independent, reusable unit of a React user interface. It can represent anything from a button or product card to an entire page or application. Components group related markup and logic, improving reusability, maintainability, modularity, testability, separation of concerns, and UI consistency.

```jsx
function Welcome() {
  return <h1>Welcome to React</h1>;
}

function App() {
  return <Welcome />;
}
```

React calls `Welcome` to determine what to render.

### Component vs React element

| Component | React element |
|---|---|
| Defines UI structure and behavior | Describes UI to be rendered |
| Usually a function or class | An element object containing type and props |
| Can contain logic and state | Describes a particular occurrence of UI |

`Welcome` is the component definition, `<Welcome />` is an element whose type is `Welcome`, and `<h1>Welcome to React</h1>` is the element returned when React renders it. An element is not a browser DOM node.

## 2. Types of Components

### Function components

A function component is a JavaScript function that returns a React node, commonly JSX. Function components are recommended for new React code.

```jsx
// Function declaration
function Greeting() {
  return <h1>Hello, React!</h1>;
}

// Arrow function with explicit return
const GreetingArrow = () => {
  return <h1>Hello, React!</h1>;
};

// Arrow function with implicit return
const GreetingShort = () => <h1>Hello, React!</h1>;

// Multiline implicit return
const Introduction = () => (
  <section>
    <h1>Hello, React!</h1>
    <p>Learning components</p>
  </section>
);
```

A function body enclosed in `{}` requires an explicit `return` to return JSX. Merely writing a JSX expression inside the body does not render it. Use parentheses for multiline implicit returns.

### Class components

Class components extend React's `Component` class and implement a `render()` method. React manages the instance and invokes its rendering logic.

```jsx
import { Component } from "react";

class UserProfile extends Component {
  render() {
    const name = "Alex";
    return <h2>{name}</h2>;
  }
}

// Equivalent function component
function UserProfileFunction() {
  const name = "Alex";
  return <h2>{name}</h2>;
}
```

Both can be rendered using JSX, such as `<UserProfile />`.

| Function components | Class components |
|---|---|
| JavaScript functions | JavaScript classes |
| Hooks for stateful React logic | Class state and lifecycle methods |
| No component instance `this` | Commonly use `this` |
| Less boilerplate | More boilerplate |
| Preferred for new code | Supported, common in older codebases |

## 3. Component Naming

Use PascalCase for custom component names, such as `UserProfile`, `ProductCard`, and `NavigationBar`. Lowercase JSX tag names are interpreted as native or custom DOM tag names rather than references to component functions.

```jsx
function Header() {
  return <h1>Application Header</h1>;
}

// <Header /> renders the component.
// <header /> represents the native HTML header element.
```

Choose descriptive names that communicate responsibility. Matching filenames to component names (e.g., `UserProfile.jsx`) improves organization but is not required by React.

## 4. Importing and Exporting Components

Components can be defined in separate JavaScript modules and imported wherever needed.

### Default and named exports

```jsx
// Layout.jsx
export function Header() {
  return <header>Application Header</header>;
}

export function Footer() {
  return <footer>Application Footer</footer>;
}

export default function Layout() {
  return (
    <>
      <Header />
      <main>Application Content</main>
      <Footer />
    </>
  );
}
```

```jsx
// App.jsx
import Layout, { Header, Footer } from "./Layout.jsx";

export default function App() {
  return <Layout />;
}
```

The combined import demonstrates both export styles; in actual code, import only the components you use.

| Default exports | Named exports |
|---|---|
| One per module | Multiple per module |
| `import Layout from "./Layout.jsx"` | `import { Header } from "./Layout.jsx"` |
| Local import name can differ | Name must match unless aliased |
| Useful for the primary export | Useful for related exports |

```jsx
// Renaming a default import
import ApplicationLayout from "./Layout.jsx";

// Aliasing a named import
import { Header as ApplicationHeader } from "./Layout.jsx";
```

Do not use braces for a default import or omit braces for a named import. Both export styles are valid; follow consistent project conventions.

### File organization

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

For example, a default-exported `Header` can be imported into `App.jsx` with `import Header from "./components/Header.jsx";`.

## 5. Rendering and Reusing Components

### Rendering with JSX

Use `<Component />` when no children are supplied. Opening and closing tags pass nested content through the `children` prop, which the receiving component must render for it to appear.

```jsx
function Card({ children }) {
  return <section className="card">{children}</section>;
}

function App() {
  return (
    <Card>
      <h2>Card title</h2>
      <p>Card description</p>
    </Card>
  );
}
```

Render components with JSX rather than calling them as ordinary functions. `return Header()` may appear to work for a simple function but bypasses its React-managed component boundary. `return <Header />` lets React manage identity, hooks, rendering, and reconciliation.

### Reusable and configurable components

```jsx
function Button({ label }) {
  return <button className="primary-button">{label}</button>;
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

The same definition produces three buttons with different inputs (props). Changes to the shared implementation affect all usages. Each occurrence occupies a separate position in the React tree and can maintain independent state.

### When to extract a component

Extract a component when markup is repeated, a section has a clear responsibility or substantial independent logic, the parent becomes difficult to understand, or consistent behavior is needed across pages. Avoid both unnecessarily large components and unnecessary abstractions for simple markup.

## 6. Component Hierarchy

Components can render other components to form a tree. A parent renders child components; components under the same parent are siblings. The root component usually represents the application entry point.

```jsx
function Header() {
  return <h1>Dashboard</h1>;
}

function ProductCard() {
  return <article>Laptop</article>;
}

function Content() {
  return (
    <section>
      <ProductCard />
      <ProductCard />
    </section>
  );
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

Component tree (showing custom components only):

```text
App
├── Header
└── Content
    ├── ProductCard
    └── ProductCard
```

Resulting DOM tree:

```text
main
├── h1: Dashboard
└── section
    ├── article: Laptop
    └── article: Laptop
```

The component tree describes component relationships; the DOM tree contains actual browser nodes. Custom component names do not automatically become HTML tags.

### Rendering vs defining nested components

Rendering a component inside another is normal. Defining its function inside another component is generally discouraged.

```jsx
// Avoid
function App() {
  function Header() {
    return <h1>Welcome</h1>;
  }
  return <Header />;
}
```

Each execution of `App` creates a new `Header` function. React sees a different component type, which can replace the subtree and reset its state. Define `Header` at module scope instead, as in the preceding example.

## 7. Component Rendering Process

Rendering determines what the UI should look like. React's rendering process has three main stages: trigger, render, and commit.

### Trigger

A render can be triggered by:

- The initial `root.render()` call or a subsequent root update.
- A component's state update.
- A parent rendering (children may render even if their props have not changed).
- Changes to context consumed by the component.
- Updates from subscribed external stores.

### Render and reconciliation

React calls function components (or class `render()` methods) to calculate UI descriptions. For the previous hierarchy, React calls `App`, encounters `Header` and `Content`, and processes their returned elements and nested components.

Reconciliation determines how the newly rendered tree relates to the previous one. React considers element types, positions, and keys to determine what can be preserved or must be replaced. Rendering does not necessarily cause a DOM change.

### Commit

React applies necessary DOM changes during the commit phase. The browser subsequently displays the updated UI.

```text
Render triggered → React calculates UI → Reconciliation
→ Commit necessary DOM changes → Browser displays UI
```

| Render phase | Commit phase |
|---|---|
| Calculates the desired UI | Applies necessary changes |
| Calls component rendering logic | Updates the DOM when needed |
| Must remain pure | Performs host environment updates |
| Can be repeated, interrupted or discarded | Commits completed rendering work |

### Example: Updating rendered values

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

The count changes from 1 to 2. React can preserve the existing DOM structure and update only the changed text. Interactive applications normally use component state rather than repeatedly calling `root.render()`.

## 8. Component Purity

React expects rendering logic to be pure:

- The same inputs (props, state, and context) should produce the same UI description.
- Rendering should not mutate external values or perform side effects.

React may repeat, restart, interrupt, or discard rendering work, so rendering must not depend on how many times a component is called.

### Pure vs impure rendering

```jsx
// Pure: calculates a result from inputs
function ProductPrice({ price, quantity }) {
  const total = price * quantity;
  return <p>Total: ₹{total}</p>;
}

// Impure: modifies external state during rendering
let renderCount = 0;

function Counter() {
  renderCount += 1;
  return <p>Render count: {renderCount}</p>;
}
```

The first component produces equivalent UI for the same inputs. The second modifies an external variable and produces different results on successive calls.

### Do not mutate incoming data

```jsx
// Incorrect: modifies the original prop object
function ImpureProfile({ user }) {
  user.name = user.name.toUpperCase();
  return <h1>{user.name}</h1>;
}

// Correct: derives a new value without modifying the prop
function UserProfile({ user }) {
  const displayName = user.name.toUpperCase();
  return <h1>{displayName}</h1>;
}
```

Treat incoming objects and arrays, including props and state, as read-only during rendering.

### Local mutation is allowed

Mutating a value created within the current render is safe if it does not affect anything outside that render.

```jsx
function NumberList() {
  const items = [];
  for (let i = 1; i <= 3; i++) {
    items.push(<li key={i}>{i}</li>);
  }
  return <ul>{items}</ul>;
}
```

The array is recreated on every execution, so pushing into it does not modify external data or previous renders.

### Side effects and non-deterministic values

Avoid network requests, external mutations, local storage writes, timers, direct DOM manipulation, and external subscriptions directly during rendering.

User-triggered side effects generally belong in event handlers; synchronization with external systems may require effects.

```jsx
function App() {
  function handleContinue() {
    localStorage.setItem("visited", "true");
  }
  return <button onClick={handleContinue}>Continue</button>;
}
```

Here, the write occurs on a user action, not during rendering. Also avoid relying on non-deterministic values such as `Math.random()` or the current time during render. Manage persistent random or time-dependent values through appropriate state, event handlers, or synchronization logic.

### Strict Mode

Strict Mode helps detect problems in development.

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

Strict Mode can invoke rendering logic an additional time to expose impurity and perform additional checks involving effects and ref callbacks. These checks do not mean that visible DOM is necessarily committed twice, and the additional checks do not run in production.

### Purity vs PureComponent

Purity is a general requirement for rendering logic. `PureComponent` is a class API that shallowly compares props and state to help skip unnecessary renders. A component can be pure without extending `PureComponent`.

## 9. Component Identity

React associates state with positions in its rendered tree. Component type, position, and key determine whether identity can be preserved.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

function App({ username }) {
  return <Greeting name={username} />;
}
```

Changing `username` can preserve `Greeting` identity because the type and position remain the same.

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

Switching between different component types at the same position replaces the previous subtree and discards its state.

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

Multiple occurrences of the same component can maintain independent state. Keys distinguish siblings, help preserve identity in dynamic lists, and can intentionally reset state when changed. Keys are local to their parent, not globally unique identifiers.

| Situation | Identity and state |
|---|---|
| Same type and position, unchanged key | Generally preserved |
| Different type at the same position | Previous subtree replaced; state reset |
| Separate occurrences of the same type | Independent state |
| Changed key | Previous identity replaced; state reset |
| Component function defined inside another component | New type on parent render; state can reset |

State and list reconciliation are covered in greater detail in later topics.

## 10. Components with TypeScript

TypeScript adds static type checking. Use `.tsx` files for TypeScript code containing JSX. Simple components can remain identical to their JavaScript equivalents because TypeScript infers local variable and return types.

### Return types and typed props

```tsx
import type { ReactElement } from "react";

function Greeting(): ReactElement {
  return <h1>Hello, React!</h1>;
}

function HiddenComponent(): ReactElement | null {
  return null;
}

type GreetingProps = {
  name: string;
};

function NamedGreeting({ name }: GreetingProps) {
  return <h1>Hello, {name}</h1>;
}

// Valid: <NamedGreeting name="Alex" />
// Type error: <NamedGreeting name={123} />
```

Explicit return types are optional. If a component is explicitly typed to return `ReactElement` but can also return `null`, include `null` in its return type. Local annotations such as `const price: number = 50000` are usually unnecessary when the type can be inferred.

### Typing inline styles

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

`CSSProperties` helps detect invalid style property names and incompatible values during development.

### React.FC

`FC` is an optional type for function components, with a generic parameter for props.

```tsx
import type { FC } from "react";

type GreetingProps = {
  name: string;
};

const Greeting: FC<GreetingProps> = ({ name }) => (
  <h1>Hello, {name}</h1>
);
```

A regular function with typed props is often sufficient. Modern React type definitions do not automatically include `children` in every `FC`; declare it explicitly when needed. Detailed props typing belongs in the props topic.