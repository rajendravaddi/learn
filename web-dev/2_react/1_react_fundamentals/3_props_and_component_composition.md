# Props and Component Composition

## 1. Props Fundamentals

Props (short for **properties**) are read-only inputs supplied to a React component by the component that creates its element. Like function arguments, they configure output and behavior, enabling reuse without duplicating markup or logic.

```jsx
function ProductCard(props) {
  return <h2>{props.name} — ₹{props.price}</h2>;
}

function App() {
  const price = 25000;
  return (
    <>
      <ProductCard name="Laptop" price={50000} />
      <ProductCard name="Phone" price={price} />
      <ProductCard name="Accessories" price={500 * 3} />
    </>
  );
}
```

React supplies a single props object to the function component, such as `{ name: "Laptop", price: 50000 }`. Quoted attributes pass strings; braces evaluate JavaScript expressions. Props establish clear component interfaces, improving maintainability and testability.

**Props are snapshots:** each render receives its current inputs. When the parent supplies new values, React can render the child with those values; no manual monitoring is needed. Props are not necessarily constant throughout a component's lifetime.

## 2. Prop Data Types

Custom components can receive any JavaScript value, although not every value is directly renderable as a React child.

| Type | Example | Typical use |
|---|---|---|
| String | `<Message text="Hello" />` | Text |
| Number | `<Price amount={500} />` | Numeric calculations |
| Boolean | `<Status isOnline={false} />` | Conditions |
| Array | `<SkillList skills={["React", "Python"]} />` | Collections |
| Object | `<Profile user={{ name: "Alex" }} />` | Related data |
| Function | `<Button onClick={handleClick} />` | Behavior |
| React element | `<Panel heading={<h2>Dashboard</h2>} />` | UI content |
| Empty value | `<Message text={null} />` | Missing content |

- `amount="500"` passes a string, not a number; numeric methods such as `toFixed()` would fail.
- `<Status isOnline />` is shorthand for `isOnline={true}`. Omitting the prop normally gives `undefined`, not `false`.
- In `user={{ name: "Alex" }}`, the outer braces enter expression mode and the inner braces create an object.

```jsx
function UserProfile({ user, skills, isOnline }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.address?.city ?? "Unknown city"}</p>
      <p>{isOnline ? "Online" : "Offline"}</p>
      <p>{skills.join(", ")}</p>
      <ul>
        {skills.map((skill) => <li key={skill}>{skill}</li>)}
      </ul>
    </article>
  );
}

<UserProfile
  user={{ name: "Alex", address: { city: "Bengaluru" } }}
  skills={["React", "Python"]}
  isOnline
/>;
```

The list assumes unique skill names. Render object properties rather than plain objects. If `user` itself may be missing, use `user?.address?.city`; if required, enforce that contract instead of silently hiding invalid inputs.

## 3. Destructuring and Default Values

### 3.1 Destructuring

These alternatives demonstrate accessing the same props:

```jsx
function ProfileA(props) {
  return <p>{props.name} — {props.role}</p>;
}

function ProfileB(props) {
  const { name, role } = props;
  return <p>{name} — {role}</p>;
}

function ProfileC({ name, role }) {
  return <p>{name} — {role}</p>;
}
```

Parameter destructuring makes expected inputs explicit. Properties can also be renamed locally or destructured from nested objects:

```jsx
function Profile({ name: username, role: userRole }) {
  return <p>{username} — {userRole}</p>;
}

function NestedProfile({ user: { name, role } }) {
  return <p>{name} — {role}</p>;
}
```

Renaming does not change the external prop name. Nested destructuring fails if the expected object is missing or null; destructuring inside the function may be clearer.

### 3.2 Defaults and fallbacks

```jsx
function Button({ label = "Submit", variant = "primary", disabled = false }) {
  return (
    <button className={`button button-${variant}`} disabled={disabled}>
      {label}
    </button>
  );
}

<Button />;
<Button label="Delete" variant="danger" />;
<Button disabled />;
```

For a parameter `name = "Guest"`:

| Supplied value | Result |
|---|---|
| Omitted or `undefined` | `"Guest"` |
| `null` | `null` |
| `false`, `0`, `""` | Original value |

Use `name ?? "Guest"` to handle both null and undefined while preserving other falsy values. This differs from `name || "Guest"`, which also replaces falsy values.

```jsx
function SkillList({ skills = [] }) {
  return <p>{skills.join(", ")}</p>;
}

function Profile({ user = {} }) {
  return <h2>{user.name ?? "Unknown User"}</h2>;
}
```

Default object and array literals create a new reference whenever evaluated. If stable identity matters, use a shared module-level constant and never mutate it:

```jsx
const EMPTY_SKILLS = [];
function SkillList({ skills = EMPTY_SKILLS }) {
  return <p>{skills.join(", ")}</p>;
}
```

Older function components may use `Greeting.defaultProps = { name: "Guest" }`. React 19 removed function-component `defaultProps` support; use parameter defaults instead. Class components still support `defaultProps`.

## 4. Props Immutability

Never assign to the props object or mutate objects and arrays received through props. React may freeze the props object in development, but nested objects can still be shared with the parent and other components.

```jsx
function UserProfile({ user }) {
  // Wrong: user.name = user.name.toUpperCase();
  const displayName = user.name.toUpperCase();
  return <h2>{displayName}</h2>;
}

function NumberList({ numbers }) {
  // Wrong: numbers.sort((a, b) => a - b);
  const sorted = [...numbers].sort((a, b) => a - b);
  // Alternative: numbers.toSorted((a, b) => a - b)
  return <p>{sorted.join(", ")}</p>;
}
```

Create modified copies when needed:

```js
const discountedProduct = { ...product, price: product.price * 0.9 };
const updatedUser = {
  ...user,
  address: { ...user.address, city: "Hyderabad" },
};
```

Spread creates a shallow copy, so copy each nested level that changes. Immutability keeps rendering predictable, protects shared data, preserves ownership and supports React's optimizations. Request changes to parent-owned data through callbacks rather than mutation.

**Avoid unnecessary prop-to-state copying:** `useState(name)` uses the initial prop value; later prop changes do not automatically synchronize that state. Render `name` directly unless independent editing or another distinct state value is needed.

## 5. Callback Props

Functions passed as props let parents configure behavior and receive information about child actions.

```jsx
function ProductCard({ product, onSelect, onEdit }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <button disabled={!onSelect} onClick={() => onSelect?.(product.id)}>
        Select
      </button>
      <button onClick={onEdit}>Edit</button>
    </article>
  );
}

function App() {
  const product = { id: 101, name: "Laptop" };
  function handleSelect(id) {
    console.log("Selected product:", id);
  }
  return (
    <ProductCard
      product={product}
      onSelect={handleSelect}
      onEdit={() => console.log("Edit requested")}
    />
  );
}
```

- `onClick={onEdit}` passes a function reference for later execution.
- `onClick={() => onSelect(product.id)}` supplies arguments when clicked. Writing `onClick={onSelect(product.id)}` instead invokes it during rendering.
- Callbacks can receive IDs, objects or other values; the child need not know how the parent handles them.
- Optional callbacks can be guarded using `onSelect?.(id)` (skips null or undefined), and unavailable actions can be disabled.
- Custom callback props conventionally start with `on` (`onSave`, `onUpload`); handlers start with `handle` (`handleSave`). Native elements require supported event names such as `onClick` and `onChange`.

## 6. The `children` Prop

Content between opening and closing component tags becomes the `children` prop. A wrapper controls structure while the caller controls content.

```jsx
function Page({ children }) {
  return <main className="page">{children}</main>;
}

function Card({ title, children }) {
  return (
    <article className="card">
      <h2>{title}</h2>
      <div className="card-content">{children}</div>
    </article>
  );
}

function App() {
  return (
    <Page>
      <Card title="Profile"><p>Alex</p></Card>
      <Card title="Settings"><p>Manage preferences.</p></Card>
    </Page>
  );
}
```

Children may contain text, numbers, elements, fragments, components, collections or empty values. A self-closing component can receive no children. Supplied children appear only if the receiver renders them.

### React Children API

`children` is an opaque structure, not necessarily an array. React provides APIs to inspect or transform it:

```jsx
import { Children } from "react";

function Stack({ children }) {
  return (
    <div className="stack">
      {Children.map(children, (child) => (
        <div className="stack-item">{child}</div>
      ))}
    </div>
  );
}
```

| API | Purpose |
|---|---|
| `Children.count` | Counts nodes according to React traversal rules |
| `Children.map` | Transforms children |
| `Children.forEach` | Iterates over children |
| `Children.toArray` | Produces a flat array of children |
| `Children.only` | Requires exactly one React element (not an array) |

These APIs traverse child collections but do not inspect nested components' rendered output or descend into React elements, including fragments. Prefer ordinary composition when possible; manipulating children can make interfaces fragile.

## 7. Spread Syntax and Prop Forwarding

```jsx
const user = { name: "Alex", role: "Developer", location: "India" };

<UserProfile {...user} />; // Three individual props
<UserProfile user={user} />; // One object prop
<UserProfile {...user} role="Manager" />; // Manager
<UserProfile role="Manager" {...user} />; // Developer
```

Later attributes override earlier ones. Rest destructuring collects unconsumed props, which can be forwarded to another component or native element.

```jsx
function Button({
  children,
  variant = "primary",
  className = "",
  type = "button",
  ...rest
}) {
  return (
    <button
      {...rest}
      type={type}
      className={`button button-${variant} ${className}`.trim()}
    >
      {children}
    </button>
  );
}

<Button variant="danger" className="wide" onClick={handleDelete}>
  Delete
</Button>;
```

The component consumes its own configuration and forwards remaining native attributes. Explicitly merge caller classes rather than accidentally overriding them. Destructuring `type` with a default permits callers to override it. Avoid blindly forwarding application-specific props to DOM elements.

## 8. One-Way Data Flow and Special Props

### 8.1 Data ownership

Data flows downward through props. Children communicate actions upward by invoking callbacks supplied by parents.

```jsx
import { useState } from "react";

function CounterView({ count, onIncrement }) {
  return <button onClick={onIncrement}>Count: {count}</button>;
}

function App() {
  const [count, setCount] = useState(0);
  return (
    <CounterView
      count={count}
      onIncrement={() => setCount((previous) => previous + 1)}
    />
  );
}
```

```text
Parent owns count → passes count and callback → child renders
Child invokes callback → parent updates state → new count flows downward
```

**Single source of truth:** each shared state value should have one owner. Siblings coordinate through their common parent rather than directly passing props to each other. This avoids inconsistent independent copies.

### 8.2 Prop drilling

Prop drilling means forwarding data through intermediate components to reach a descendant, even when the intermediate components do not use the data themselves. A few explicit forwarding levels are often fine. Problems arise when many unrelated components forward numerous props and become coupled to deeply nested interfaces.

Options include composition, state colocation (keeping state near its consumers), Context, and external state management. See Section 11 for a composition example.

### 8.3 Special props

- `key` identifies elements among siblings and is not available through ordinary component props. Pass an identifier separately if needed: `<UserCard key={user.id} userId={user.id} user={user} />`.
- `ref` supports DOM access and imperative operations. React 19 function components can receive it as a prop; earlier versions generally use `forwardRef` to forward refs.

```jsx
// React 19
function TextInput({ ref, ...props }) {
  return <input {...props} ref={ref} />;
}
```

## 9. Component Composition

Composition builds complex interfaces from focused components, using props and nested UI rather than duplicating structure. For example, an application can combine `Header`, `Content` and `Footer`, while a reusable card accepts different content through `children`.

### 9.1 Composition vs inheritance

| Composition | Inheritance |
|---|---|
| Combines independent components | Extends existing classes |
| Configures behavior through props | Specializes inherited behavior |
| Flexible relationships | Class hierarchies |
| Preferred for React UI reuse | Rarely needed for React UI reuse |

Class components extend React's `Component` as part of its API; this does not imply application components should inherit from each other. Custom hooks are another way to reuse stateful logic.

### 9.2 Specialization and reusable interfaces

A specialized component configures a general component with domain-specific meaning:

```jsx
function Badge({ variant = "neutral", children }) {
  return <span className={`badge badge-${variant}`}>{children}</span>;
}

function ProductStockBadge({ inStock }) {
  return (
    <Badge variant={inStock ? "success" : "danger"}>
      {inStock ? "In Stock" : "Out of Stock"}
    </Badge>
  );
}

// Reuses the Button from Section 7.
function DeleteButton({ onDelete }) {
  return <Button variant="danger" onClick={onDelete}>Delete</Button>;
}
```

Generic components handle shared presentation; specialized components handle application-specific meaning. Avoid generic components that know about unrelated business entities, excessive configuration flags, and extracting every small HTML element. Extract components for meaningful reuse, clarity, behavior or separation of responsibilities.

### 9.3 Ownership and placement

The component creating an element need not be the one placing it in the rendered UI:

```jsx
function Layout({ children }) {
  return <main>{children}</main>;
}

function App() {
  return <Layout><UserProfile /></Layout>;
}
```

`App` creates the `UserProfile` element; `Layout` determines its placement. Parent-child and sibling relationships can be used to coordinate data and responsibilities without tightly coupling components.

## 10. Composition Patterns

### 10.1 Wrapper components

Wrappers provide shared markup, layout, styling or behavior. Cards and page layouts are common examples (Section 6).

```jsx
function PageLayout({ children }) {
  return (
    <>
      <header>My Application</header>
      <main>{children}</main>
      <footer>Application Footer</footer>
    </>
  );
}

function ConditionalWrapper({ enabled, children }) {
  return enabled ? <section className="highlight">{children}</section> : children;
}

function PermissionGuard({ allowed, children }) {
  return allowed ? children : <p>Access denied.</p>;
}
```

Changing wrapper structure may reset nested component state. Keep the wrapper type stable and change styling or attributes when preservation matters. A permission wrapper controls client-side rendering only; actual authorization must be enforced by the backend.

### 10.2 Container and presentational components

This design pattern separates application coordination from UI presentation. The counter example in Section 8 illustrates it: `App` owns state and behavior, while `CounterView` displays values and invokes callbacks.

| Container | Presentational |
|---|---|
| Obtains or prepares data | Displays supplied data |
| Coordinates application state and behavior | Handles presentation and possibly local UI state |
| Supplies props and callbacks | Consumes props and callbacks |

Custom hooks can also separate reusable stateful logic. A separate container is not required for every component.

### 10.3 Named content slots

Ordinary props containing JSX provide multiple independently configurable content areas:

```jsx
function Card({ header, children, footer }) {
  return (
    <article className="card">
      <header>{header}</header>
      <div>{children}</div>
      <footer>{footer}</footer>
    </article>
  );
}

<Card header={<h2>Product Details</h2>} footer={<button>View</button>}>
  <p>Laptop — ₹50000</p>
</Card>;
```

The caller supplies content; the receiver controls placement. Slots such as `sidebar` and `content` are useful for layouts. Prefer slots over numerous flags such as `showHeader`, `showFooter` and `isProduct` when the variation concerns UI structure.

### 10.4 Elements vs component types

```jsx
function ElementPanel({ content }) {
  return <section>{content}</section>;
}

function TypePanel({ ContentComponent }) {
  return <section><ContentComponent name="Alex" /></section>;
}

<ElementPanel content={<UserProfile name="Alex" />} />;
<TypePanel ContentComponent={UserProfile} />;
```

| Element | Component type |
|---|---|
| `content={<Profile />}` | `ContentComponent={Profile}` |
| Caller creates and configures element | Receiver creates and configures element |
| Render with `{content}` | Render with `<ContentComponent />` |
| Flexible content slots | Interchangeable implementations |

Do not attempt to render an existing element object as a component type.

### 10.5 Render props

A render prop is a function that returns UI. It lets the receiver supply data while the caller controls presentation.

```jsx
function PriceCalculator({ price, discount, render }) {
  return render(price * (1 - discount / 100));
}

<PriceCalculator
  price={1000}
  discount={10}
  render={(finalPrice) => <strong>Final Price: ₹{finalPrice}</strong>}
/>;
```

A function may also be passed as children if the receiver explicitly invokes it:

```jsx
function Discount({ price, children }) {
  return children(price * 0.9);
}

<Discount price={1000}>
  {(price) => <p>Discounted price: ₹{price}</p>}
</Discount>;
```

Ordinary children are rendered directly; function children are invoked according to the component's contract. Custom hooks often simplify shared stateful logic, but render props remain useful for customizable rendering.

## 11. Composition as an Alternative to Prop Drilling

Before composition, intermediate components forward domain-specific data:

```jsx
function Avatar({ user }) {
  return <span>{user.name}</span>;
}
function Navigation({ user }) {
  return <nav><a href="/">Home</a><Avatar user={user} /></nav>;
}
function Header({ user }) {
  return <header><Navigation user={user} /></header>;
}
function App() {
  return <Header user={{ name: "Alex" }} />;
}
```

After composition, the caller configures the avatar directly (the `Avatar` definition remains unchanged):

```jsx
function Navigation({ account }) {
  return <nav><a href="/">Home</a>{account}</nav>;
}
function Header({ children }) {
  return <header>{children}</header>;
}
function App() {
  const user = { name: "Alex" };
  return (
    <Header>
      <Navigation account={<Avatar user={user} />} />
    </Header>
  );
}
```

`Header` and `Navigation` no longer need to know the user object's structure. Composition reduces domain-specific dependencies and improves layout reuse. It does not eliminate all prop passing; when many descendants independently need the same changing data, Context or another shared state mechanism may be more appropriate.

## 12. Props and Composition with TypeScript

### 12.1 Typing component inputs

Use a type alias or interface to define the component contract:

```tsx
type User = { id: number; name: string; role: string };

interface ProfileProps {
  user: User;
  skills: string[];
  age?: number;
  variant?: "primary" | "secondary";
  onSelect: (id: number) => void;
}

function Profile({ user, skills, age, variant = "primary", onSelect }: ProfileProps) {
  return (
    <article className={variant}>
      <h2>{user.name} — {user.role}</h2>
      <p>{skills.join(", ")}</p>
      {age !== undefined && <p>Age: {age}</p>}
      <button onClick={() => onSelect(user.id)}>Select</button>
    </article>
  );
}
```

- `?` marks optional properties; defaults can handle undefined values.
- Union types restrict allowed values; `age="23"` is invalid when a number is expected.
- `(id: number) => void` describes a callback whose result is not used.
- `Readonly<ProfileProps>` prevents top-level reassignment at compile time; it is shallow. TypeScript does not provide runtime validation of external data.

### 12.2 Typing children, slots and component types

| React type | Meaning |
|---|---|
| `ReactNode` | General renderable content, including elements, text, numbers, collections and empty values |
| `ReactElement` | A React element object |
| `ComponentType<P>` | A component type accepting props of type `P` |
| `PropsWithChildren<P>` | Adds optional `children?: ReactNode` to props |

```tsx
import type { ReactNode, PropsWithChildren } from "react";

type LayoutProps = {
  header: ReactNode;
  sidebar?: ReactNode;
  children: ReactNode;
};

function Layout({ header, sidebar, children }: LayoutProps) {
  return (
    <>
      <header>{header}</header>
      {sidebar != null && <aside>{sidebar}</aside>}
      <main>{children}</main>
    </>
  );
}

type CardProps = PropsWithChildren<{ title: string }>;
```

Declare `children: ReactNode` explicitly when the property is required (this does not guarantee nonempty content). Use `ReactElement` when arbitrary text or numbers are not acceptable.

### 12.3 Native element props

```tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary" | "danger";
};

function Button({ variant = "primary", className = "", children, ...props }: ButtonProps) {
  return (
    <button {...props} className={`button button-${variant} ${className}`.trim()}>
      {children}
    </button>
  );
}
```

`ComponentPropsWithoutRef<"button">` includes standard native button props while excluding `ref`, avoiding manual redefinition of attributes and event handlers.

### 12.4 Typing render props

```tsx
import type { ReactNode } from "react";

type PriceCalculatorProps = {
  price: number;
  render: (finalPrice: number) => ReactNode;
};

function PriceCalculator({ price, render }: PriceCalculatorProps) {
  return render(price * 0.9);
}
```

TypeScript checks both the callback's parameter contract and the renderable result.