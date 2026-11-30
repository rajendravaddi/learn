# Props and Component Composition

# 1. Introduction

React applications are constructed using components.

In the previous topic, we learned how to define components, render JSX, organize components into separate files, and construct component hierarchies.

However, components containing only hardcoded values have limited flexibility.

Consider the following component:

```jsx
function Greeting() {
  return <h1>Hello, Alex!</h1>;
}
```

This component always displays the same message.

To display different names, we need a mechanism for providing external data to the component.

React provides this mechanism through **props**.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

function App() {
  return (
    <>
      <Greeting name="Alex" />
      <Greeting name="Sam" />
    </>
  );
}
```

Output:

```text
Hello, Alex!
Hello, Sam!
```

Props make components configurable.

Component composition builds on this capability by allowing developers to combine smaller components into larger, flexible user interfaces.

Together, props and composition are fundamental to building reusable and maintainable React applications.

---

# 2. Props

## 2.1 What are Props?

Props is short for **properties**.

Props are values passed to a React component by the component that renders it.

They allow a component to receive external information and customize its rendered output or behavior.

Props are similar to function arguments in JavaScript.

### Regular JavaScript function

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}

greet("Alex");
greet("Sam");
```

### React component

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Greeting name="Alex" />;
}
```

Output:

```text
Hello, Alex!
```

When React renders `Greeting`, it provides an object containing the props supplied through JSX.

Conceptually, the props object contains:

```javascript
{
  name: "Alex"
}
```

The component accesses the value using `props.name`.

A component can receive multiple props through the same object.

```jsx
function UserProfile(props) {
  return (
    <article>
      <h2>{props.name}</h2>
      <p>{props.role}</p>
    </article>
  );
}

function App() {
  return <UserProfile name="Alex" role="Developer" />;
}
```

Props should be treated as read-only inputs.

---

## 2.2 Why Props?

Without props, components generally depend on hardcoded values or external data.

### Without props

```jsx
function LaptopCard() {
  return <h2>Laptop — ₹50000</h2>;
}

function PhoneCard() {
  return <h2>Phone — ₹25000</h2>;
}
```

Both components have similar markup but contain different values.

Creating separate components for every product introduces unnecessary duplication.

### With props

```jsx
function ProductCard({ name, price }) {
  return <h2>{name} — ₹{price}</h2>;
}

function App() {
  return (
    <>
      <ProductCard name="Laptop" price={50000} />
      <ProductCard name="Phone" price={25000} />
    </>
  );
}
```

Output:

```text
Laptop — ₹50000
Phone — ₹25000
```

The same component definition is reused with different input values.

### Benefits of props

- Make components reusable and configurable.
- Enable data sharing between components.
- Reduce duplicated markup and logic.
- Allow parents to configure child component behavior.
- Establish clear component interfaces.
- Improve component maintainability and testability.

---

## 2.3 Passing and Receiving Props

Props are passed to components using JSX attributes.

### Basic syntax

```jsx
<ComponentName propertyName={value} />
```

The receiving component accesses the value through its props object.

```jsx
function ComponentName(props) {
  return <p>{props.propertyName}</p>;
}
```

### 2.3.1 Passing a single prop

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Greeting name="Alex" />;
}
```

Here:

- `App` renders the `Greeting` component.
- `name` is the prop name.
- `"Alex"` is the prop value.
- `props.name` accesses the supplied value.

### 2.3.2 Passing multiple props

```jsx
function Employee(props) {
  return (
    <article>
      <h2>{props.name}</h2>
      <p>Department: {props.department}</p>
      <p>Experience: {props.experience} years</p>
    </article>
  );
}

function App() {
  return (
    <Employee
      name="Alex"
      department="Engineering"
      experience={2}
    />
  );
}
```

Output:

```text
Alex
Department: Engineering
Experience: 2 years
```

The component receives a single props object containing all three properties.

### 2.3.3 Passing dynamic values

Props can receive values stored in variables.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

function App() {
  const username = "Sam";

  return <Greeting name={username} />;
}
```

Curly braces evaluate the JavaScript expression before passing its value.

### 2.3.4 Passing calculated values

```jsx
function Price({ amount }) {
  return <p>Total: ₹{amount}</p>;
}

function App() {
  const price = 500;
  const quantity = 3;

  return <Price amount={price * quantity} />;
}
```

Output:

```text
Total: ₹1500
```

### 2.3.5 Props are snapshots

A component receives props for its current render.

When a parent renders with different prop values, React can render the child using those new values.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}</h1>;
}

function App({ username }) {
  return <Greeting name={username} />;
}
```

The child does not need to manually monitor the prop for changes.

React handles the rendering process when updates occur.

Props should not be treated as permanent values that remain unchanged throughout a component's lifetime.

---

## 2.4 Passing Different Data Types

Props can contain any JavaScript value.

Common examples include strings, numbers, booleans, arrays, objects, functions, and React elements.

However, not every JavaScript value can be rendered directly as a JSX child.

### 2.4.1 Strings

Strings can be passed using quotation marks.

```jsx
function Message({ text }) {
  return <p>{text}</p>;
}

function App() {
  return <Message text="Welcome to React" />;
}
```

Dynamic strings use curly braces.

```jsx
const message = "Welcome to React";

<Message text={message} />;
```

Both approaches pass a string value.

### 2.4.2 Numbers

Numbers should be passed using curly braces.

```jsx
function ProductPrice({ price }) {
  return <p>Price: ₹{price.toFixed(2)}</p>;
}

function App() {
  return <ProductPrice price={499.5} />;
}
```

Output:

```text
Price: ₹499.50
```

The following values have different types:

```jsx
<ProductPrice price={500} />
<ProductPrice price="500" />
```

The first passes a number.

The second passes a string and would cause an error in this component because strings do not provide the numeric `toFixed()` method.

### 2.4.3 Booleans

```jsx
function Status({ isOnline }) {
  return <p>{isOnline ? "Online" : "Offline"}</p>;
}

function App() {
  return (
    <>
      <Status isOnline={true} />
      <Status isOnline={false} />
    </>
  );
}
```

A prop without an explicitly assigned value is equivalent to passing `true`.

```jsx
<Status isOnline />
```

Equivalent to:

```jsx
<Status isOnline={true} />
```

Omitting a prop entirely normally results in `undefined`, not `false`.

### 2.4.4 Arrays

```jsx
function SkillList({ skills }) {
  return <p>Skills: {skills.join(", ")}</p>;
}

function App() {
  const skills = ["JavaScript", "React", "Python"];

  return <SkillList skills={skills} />;
}
```

Output:

```text
Skills: JavaScript, React, Python
```

An array can also be passed directly.

```jsx
<SkillList skills={["JavaScript", "React", "Python"]} />
```

### Rendering arrays as lists

```jsx
function SkillList({ skills }) {
  return (
    <ul>
      {skills.map((skill) => (
        <li key={skill}>{skill}</li>
      ))}
    </ul>
  );
}
```

This assumes the skill names are unique.

Lists and keys will be covered in detail in a later file.

### 2.4.5 Objects

Objects are useful when several related values belong to the same entity.

```jsx
function UserProfile({ user }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
      <p>{user.location}</p>
    </article>
  );
}

function App() {
  const user = {
    name: "Alex",
    role: "Developer",
    location: "India",
  };

  return <UserProfile user={user} />;
}
```

Objects can also be passed directly.

```jsx
<UserProfile
  user={{
    name: "Alex",
    role: "Developer",
    location: "India",
  }}
/>
```

The outer braces enter JavaScript expression mode, while the inner braces define the object.

### 2.4.6 Nested objects

```jsx
function Employee({ employee }) {
  return (
    <article>
      <h2>{employee.name}</h2>
      <p>{employee.address.city}</p>
      <p>{employee.address.country}</p>
    </article>
  );
}

function App() {
  const employee = {
    name: "Alex",
    address: {
      city: "Bengaluru",
      country: "India",
    },
  };

  return <Employee employee={employee} />;
}
```

### 2.4.7 Functions

Functions can be passed as props to allow a parent to configure child component behavior.

```jsx
function Button({ onClick }) {
  return <button onClick={onClick}>Click Me</button>;
}

function App() {
  function handleClick() {
    console.log("Button clicked");
  }

  return <Button onClick={handleClick} />;
}
```

When the button is clicked, the supplied function executes.

Function props are explained in detail in Section 2.8.

### 2.4.8 JSX elements

JSX elements can be passed as prop values.

```jsx
function Panel({ heading, content }) {
  return (
    <section>
      {heading}
      {content}
    </section>
  );
}

function App() {
  return (
    <Panel
      heading={<h2>Dashboard</h2>}
      content={<p>Welcome to your dashboard.</p>}
    />
  );
}
```

This allows the parent to provide UI structure rather than only raw data.

### 2.4.9 Null and undefined

```jsx
function Message({ text }) {
  return <p>{text ?? "No message available"}</p>;
}

function App() {
  return (
    <>
      <Message text={null} />
      <Message text={undefined} />
      <Message />
    </>
  );
}
```

All three instances display the fallback message.

The nullish coalescing operator `??` uses its right-hand value only when the left-hand value is `null` or `undefined`.

It preserves valid falsy values such as `0`, `false`, and an empty string.

---

## 2.5 Props Destructuring

Destructuring is a JavaScript feature that extracts values from objects or arrays.

It is commonly used in React to simplify access to props.

### 2.5.1 Without destructuring

```jsx
function UserProfile(props) {
  return (
    <article>
      <h2>{props.name}</h2>
      <p>{props.role}</p>
      <p>{props.location}</p>
    </article>
  );
}
```

Every property is accessed through the `props` object.

### 2.5.2 Destructuring inside the component

```jsx
function UserProfile(props) {
  const { name, role, location } = props;

  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>{location}</p>
    </article>
  );
}
```

### 2.5.3 Destructuring function parameters

```jsx
function UserProfile({ name, role, location }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>{location}</p>
    </article>
  );
}
```

Usage:

```jsx
<UserProfile
  name="Alex"
  role="Developer"
  location="India"
/>
```

Parameter destructuring is commonly preferred because it clearly identifies the component's expected inputs.

### 2.5.4 Renaming destructured props

A destructured property can be assigned a different local variable name.

```jsx
function UserProfile({ name: username, role: userRole }) {
  return (
    <article>
      <h2>{username}</h2>
      <p>{userRole}</p>
    </article>
  );
}
```

Usage:

```jsx
<UserProfile name="Alex" role="Developer" />
```

The external prop names remain `name` and `role`.

Only their local variable names change.

### 2.5.5 Nested destructuring

```jsx
function UserProfile({ user: { name, role } }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}
```

Usage:

```jsx
<UserProfile user={{ name: "Alex", role: "Developer" }} />
```

Deeply nested destructuring can reduce readability and throw an error when an expected object is missing.

A more readable alternative is:

```jsx
function UserProfile({ user }) {
  const { name, role } = user;

  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
    </article>
  );
}
```

Both versions assume that `user` is provided.

---

## 2.6 Default Prop Values

Default prop values allow components to operate when optional props are not supplied.

Modern function components commonly use JavaScript default parameter values.

### 2.6.1 Basic default values

```jsx
function Greeting({ name = "Guest" }) {
  return <h1>Hello, {name}!</h1>;
}

function App() {
  return (
    <>
      <Greeting name="Alex" />
      <Greeting />
    </>
  );
}
```

Output:

```text
Hello, Alex!
Hello, Guest!
```

### 2.6.2 Multiple default values

```jsx
function Button({
  label = "Submit",
  variant = "primary",
  disabled = false,
}) {
  return (
    <button
      className={`button button-${variant}`}
      disabled={disabled}
    >
      {label}
    </button>
  );
}
```

Usage:

```jsx
<Button />
<Button label="Save" />
<Button label="Delete" variant="danger" />
<Button disabled />
```

The parent only needs to provide values that differ from the defaults.

### 2.6.3 Undefined vs null

Default parameter values are applied when a property is missing or explicitly set to `undefined`.

They are not applied when the value is `null`, `false`, `0`, or an empty string.

```jsx
function Greeting({ name = "Guest" }) {
  return <p>Hello, {name}!</p>;
}
```

| Usage | Value received by `name` |
|---|---|
| `<Greeting />` | `"Guest"` |
| `<Greeting name={undefined} />` | `"Guest"` |
| `<Greeting name={null} />` | `null` |
| `<Greeting name="" />` | Empty string |
| `<Greeting name={false} />` | `false` |
| `<Greeting name={0} />` | `0` |

To handle both `null` and `undefined`, use nullish coalescing.

```jsx
function Greeting({ name }) {
  const displayName = name ?? "Guest";

  return <h1>Hello, {displayName}!</h1>;
}
```

### 2.6.4 Default arrays and objects

```jsx
function SkillList({ skills = [] }) {
  return <p>{skills.join(", ")}</p>;
}
```

```jsx
function UserProfile({ user = {} }) {
  return <h2>{user.name ?? "Unknown User"}</h2>;
}
```

Default arrays and objects created inside parameter declarations receive a new reference whenever the default is evaluated.

When stable reference identity matters, a shared constant can be used.

```jsx
const EMPTY_SKILLS = [];

function SkillList({ skills = EMPTY_SKILLS }) {
  return <p>{skills.join(", ")}</p>;
}
```

The shared default value must not be mutated.

### 2.6.5 Default props in older React code

Older React code may use the `defaultProps` property.

```jsx
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}

Greeting.defaultProps = {
  name: "Guest",
};
```

This is a legacy pattern for function components.

React 19 removed support for `defaultProps` on function components in favor of JavaScript default parameters.

Class components continue to support `defaultProps`.

For modern function components, prefer:

```jsx
function Greeting({ name = "Guest" }) {
  return <h1>Hello, {name}!</h1>;
}
```

---

## 2.7 Props Immutability

Props are read-only inputs.

A component should never modify the props it receives.

This includes mutating objects and arrays passed through props.

### 2.7.1 Modifying a props object

Incorrect:

```jsx
function Greeting(props) {
  props.name = "Sam";

  return <h1>Hello, {props.name}</h1>;
}
```

The component attempts to modify its input.

React may freeze the props object in development, causing this assignment to fail.

Correct:

```jsx
function Greeting({ name }) {
  const displayName = name.toUpperCase();

  return <h1>Hello, {displayName}</h1>;
}
```

The component derives a new value without modifying its input.

### 2.7.2 Mutating object props

Incorrect:

```jsx
function UserProfile({ user }) {
  user.name = user.name.toUpperCase();

  return <h2>{user.name}</h2>;
}
```

Objects are reference values in JavaScript.

The mutation may affect the original object owned by the parent and other components that receive the same object.

Correct:

```jsx
function UserProfile({ user }) {
  const displayName = user.name.toUpperCase();

  return <h2>{displayName}</h2>;
}
```

### 2.7.3 Mutating array props

Incorrect:

```jsx
function NumberList({ numbers }) {
  numbers.sort((a, b) => a - b);

  return <p>{numbers.join(", ")}</p>;
}
```

The `sort()` method modifies the original array.

Correct:

```jsx
function NumberList({ numbers }) {
  const sortedNumbers = [...numbers].sort((a, b) => a - b);

  return <p>{sortedNumbers.join(", ")}</p>;
}
```

The spread operator creates a new array before sorting.

Modern JavaScript also provides a non-mutating alternative:

```jsx
const sortedNumbers = numbers.toSorted((a, b) => a - b);
```

### 2.7.4 Creating modified object copies

```jsx
function ProductDetails({ product }) {
  const discountedProduct = {
    ...product,
    price: product.price * 0.9,
  };

  return <p>Discounted Price: ₹{discountedProduct.price}</p>;
}
```

The original `product` object remains unchanged.

Object spread creates a shallow copy. Nested objects still share references unless they are copied separately.

```javascript
const updatedUser = {
  ...user,
  address: {
    ...user.address,
    city: "Hyderabad",
  },
};
```

### 2.7.5 Why immutability matters

Treating props as immutable helps:

- Keep component rendering predictable.
- Prevent unintended changes to shared data.
- Maintain clear data ownership.
- Support React's rendering and optimization mechanisms.
- Avoid inconsistencies between components.

If a child needs to request a change to parent-owned data, it should use a callback supplied by the parent.

The parent can then update its state and provide new props.

---

## 2.8 Passing Functions as Props

Functions are JavaScript values and can be passed to React components through props.

Function props allow parents to configure child behavior and receive information about actions occurring inside children.

### 2.8.1 Passing a callback

```jsx
function Button({ onClick }) {
  return <button onClick={onClick}>Click Me</button>;
}

function App() {
  function handleClick() {
    console.log("Button clicked");
  }

  return <Button onClick={handleClick} />;
}
```

Execution flow:

```text
App defines handleClick
        |
        v
App passes handleClick to Button
        |
        v
User clicks the button
        |
        v
Button invokes the supplied callback
        |
        v
handleClick executes
```

The child does not need to know what the parent does inside the callback.

### 2.8.2 Passing arguments to callbacks

```jsx
function ProductCard({ product, onSelect }) {
  return (
    <article>
      <h2>{product.name}</h2>

      <button onClick={() => onSelect(product.id)}>
        Select
      </button>
    </article>
  );
}

function App() {
  const product = { id: 101, name: "Laptop" };

  function handleSelect(productId) {
    console.log("Selected product:", productId);
  }

  return (
    <ProductCard
      product={product}
      onSelect={handleSelect}
    />
  );
}
```

When the button is clicked:

```text
Selected product: 101
```

The arrow function delays the callback invocation until the click occurs.

### 2.8.3 Passing data from child to parent

```jsx
function UserCard({ user, onView }) {
  return (
    <article>
      <h2>{user.name}</h2>

      <button onClick={() => onView(user)}>
        View Profile
      </button>
    </article>
  );
}

function App() {
  function handleView(user) {
    console.log("Viewing:", user.name);
  }

  return (
    <UserCard
      user={{ id: 1, name: "Alex" }}
      onView={handleView}
    />
  );
}
```

The child communicates information to the parent by invoking the callback with an argument.

The callback itself was still passed downward as a prop.

### 2.8.4 Passing multiple callbacks

```jsx
function ProductActions({ onEdit, onDelete }) {
  return (
    <>
      <button onClick={onEdit}>Edit</button>
      <button onClick={onDelete}>Delete</button>
    </>
  );
}

function App() {
  return (
    <ProductActions
      onEdit={() => console.log("Edit requested")}
      onDelete={() => console.log("Delete requested")}
    />
  );
}
```

The parent controls the behavior associated with each action.

### 2.8.5 Optional callbacks

When a callback is optional, the child should account for its absence.

```jsx
function ProductCard({ name, onSelect }) {
  return (
    <article>
      <h2>{name}</h2>

      <button
        disabled={!onSelect}
        onClick={() => onSelect?.(name)}
      >
        Select
      </button>
    </article>
  );
}
```

Optional chaining invokes the function only when it is not `null` or `undefined`.

The button is disabled when no selection behavior is supplied.

### 2.8.6 Callback naming conventions

A common convention is:

- Callback props begin with `on`.
- Handler functions begin with `handle`.

```jsx
function Button({ onSave }) {
  return <button onClick={onSave}>Save</button>;
}

function App() {
  function handleSave() {
    console.log("Saving...");
  }

  return <Button onSave={handleSave} />;
}
```

Custom callback props can have application-specific names such as `onSelect`, `onRemove`, or `onUpload`.

Native DOM elements use supported React event names such as `onClick` and `onChange`.

---

## 2.9 The `children` Prop

The `children` prop represents content placed between a component's opening and closing JSX tags.

It allows a component to accept arbitrary nested content.

### 2.9.1 Basic children usage

```jsx
function Card({ children }) {
  return <section className="card">{children}</section>;
}

function App() {
  return (
    <Card>
      <h2>Welcome</h2>
      <p>Learning React composition.</p>
    </Card>
  );
}
```

The resulting DOM structure is approximately:

```html
<section class="card">
  <h2>Welcome</h2>
  <p>Learning React composition.</p>
</section>
```

The `Card` component controls the outer structure.

The parent controls the content placed inside it.

### 2.9.2 Different children values

Children can contain text, numbers, JSX elements, fragments, other components, or collections of React nodes.

```jsx
<Card>Hello React</Card>
<Card>{100}</Card>
<Card><h2>Heading</h2></Card>
<Card><UserProfile /></Card>
```

A component may also receive no children.

```jsx
<Card />
```

### 2.9.3 Combining children with other props

```jsx
function Card({ title, children }) {
  return (
    <section className="card">
      <h2>{title}</h2>
      <div className="card-content">{children}</div>
    </section>
  );
}

function App() {
  return (
    <Card title="Account Information">
      <p>Name: Alex</p>
      <p>Role: Developer</p>
    </Card>
  );
}
```

The component provides a consistent card structure while allowing flexible content.

### 2.9.4 Nested children

```jsx
function Page({ children }) {
  return <main className="page">{children}</main>;
}

function Card({ children }) {
  return <article className="card">{children}</article>;
}

function App() {
  return (
    <Page>
      <Card>
        <h2>Profile</h2>
        <p>Alex</p>
      </Card>

      <Card>
        <h2>Settings</h2>
        <p>Manage your account.</p>
      </Card>
    </Page>
  );
}
```

Each component renders its own structure and receives nested content from its parent.

### 2.9.5 Children must be rendered explicitly

Incorrect:

```jsx
function Card({ children }) {
  return <section className="card" />;
}
```

Even if content is supplied, it will not appear because the component does not render `children`.

Correct:

```jsx
function Card({ children }) {
  return <section className="card">{children}</section>;
}
```

### 2.9.6 Working with the Children API

React treats `children` as an opaque data structure.

It should not be assumed to always be an array.

React provides the `Children` API for situations where a component needs to inspect or transform its direct children.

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

Usage:

```jsx
<Stack>
  <p>First item</p>
  <p>Second item</p>
</Stack>
```

Common APIs include:

| API | Purpose |
|---|---|
| `Children.count()` | Counts child nodes according to React's traversal rules |
| `Children.map()` | Transforms direct children |
| `Children.forEach()` | Iterates over direct children |
| `Children.toArray()` | Converts children into a flat array |
| `Children.only()` | Requires a single React element |

These APIs do not inspect the rendered output of nested components or traverse inside React elements.

Prefer ordinary composition with `children` whenever possible. Manipulating children can make component interfaces more fragile.

---

## 2.10 Spread Syntax with Props

The JavaScript spread operator can be used to pass multiple object properties as individual props.

### 2.10.1 Passing props individually

```jsx
function UserProfile({ name, role, location }) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>{location}</p>
    </article>
  );
}

function App() {
  const user = {
    name: "Alex",
    role: "Developer",
    location: "India",
  };

  return (
    <UserProfile
      name={user.name}
      role={user.role}
      location={user.location}
    />
  );
}
```

### 2.10.2 Using spread syntax

```jsx
function App() {
  const user = {
    name: "Alex",
    role: "Developer",
    location: "India",
  };

  return <UserProfile {...user} />;
}
```

The spread expression passes the object's properties as individual props.

It does not pass the entire object under a prop named `user`.

Compare:

```jsx
<UserProfile {...user} />
<UserProfile user={user} />
```

The first passes `name`, `role`, and `location`.

The second passes one prop named `user`.

### 2.10.3 Combining spread and explicit props

```jsx
const user = {
  name: "Alex",
  role: "Developer",
};

<UserProfile {...user} location="India" />;
```

Additional props can be supplied alongside spread attributes.

### 2.10.4 Overriding props

Attribute order determines which value wins when the same prop is supplied multiple times.

```jsx
const user = {
  name: "Alex",
  role: "Developer",
};

<UserProfile {...user} role="Manager" />;
```

The final role is `"Manager"`.

Reversing the order changes the result:

```jsx
<UserProfile role="Manager" {...user} />;
```

The final role is `"Developer"`.

### 2.10.5 Rest syntax and prop forwarding

Rest syntax collects properties that have not been destructured.

```jsx
function Button({ children, variant = "primary", ...rest }) {
  return (
    <button
      {...rest}
      className={`button button-${variant}`}
    >
      {children}
    </button>
  );
}
```

Usage:

```jsx
<Button
  variant="primary"
  type="button"
  disabled={false}
  onClick={() => console.log("Clicked")}
>
  Save
</Button>
```

The component consumes `children` and `variant`.

The remaining properties are forwarded to the native button element.

This pattern is useful for reusable UI components.

However, the implementation above overrides any `className` supplied through `rest`.

To support custom classes explicitly:

```jsx
function Button({
  children,
  variant = "primary",
  className = "",
  ...rest
}) {
  return (
    <button
      {...rest}
      className={`button button-${variant} ${className}`.trim()}
    >
      {children}
    </button>
  );
}
```

Avoid blindly forwarding arbitrary application-specific properties to DOM elements.

---

## 2.11 One-Way Data Flow

React follows a one-way data flow model.

Data is passed from parent components to child components through props.

```text
Parent Component
       |
       | Props
       v
Child Component
       |
       | Props
       v
Grandchild Component
```

Children cannot directly modify the props owned by their parents.

### 2.11.1 Passing data downward

```jsx
function UserName({ name }) {
  return <h2>{name}</h2>;
}

function UserProfile({ user }) {
  return <UserName name={user.name} />;
}

function App() {
  const user = { name: "Alex" };

  return <UserProfile user={user} />;
}
```

Data flows from `App` to `UserProfile` and then to `UserName`.

### 2.11.2 Communicating actions upward

A parent can provide a callback to a child.

```jsx
function CounterButton({ count, onIncrement }) {
  return (
    <button onClick={onIncrement}>
      Count: {count}
    </button>
  );
}
```

The parent owns the data and determines how it changes.

```jsx
import { useState } from "react";

function App() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount((previousCount) => previousCount + 1);
  }

  return (
    <CounterButton
      count={count}
      onIncrement={handleIncrement}
    />
  );
}
```

Execution flow:

```text
Parent owns count
        |
        | count and onIncrement
        v
Child renders button
        |
        | User clicks
        v
Child invokes onIncrement
        |
        v
Parent updates count
        |
        v
Parent passes updated count
        |
        v
Child renders updated value
```

Although the child communicates an action upward, the data itself still flows downward.

The `useState` hook will be explained in detail in the next file.

### 2.11.3 Single source of truth

For each piece of shared application state, there should generally be one component responsible for owning that state.

Other components receive the relevant data and callbacks through props.

This avoids maintaining multiple independent copies of the same information that can become inconsistent.

---

## 2.12 Prop Drilling

Prop drilling occurs when data is passed through multiple intermediate components to reach a deeply nested component.

Some intermediate components may not use the data themselves and only forward it.

### Example

```jsx
function Avatar({ username }) {
  return <span>{username}</span>;
}

function Navigation({ username }) {
  return <Avatar username={username} />;
}

function Header({ username }) {
  return (
    <header>
      <Navigation username={username} />
    </header>
  );
}

function App() {
  return <Header username="Alex" />;
}
```

Data flow:

```text
App
 |
 | username
 v
Header
 |
 | username
 v
Navigation
 |
 | username
 v
Avatar
```

Only `Avatar` directly displays the username.

`Header` and `Navigation` forward the value.

### Is prop drilling always bad?

No.

Passing props explicitly through a few components is often simple, predictable, and easy to understand.

Prop drilling becomes problematic when:

- Data must pass through many unrelated components.
- Intermediate components receive numerous forwarding props.
- Changes to a deeply nested component require modifying several ancestors.
- Component interfaces become unnecessarily coupled.

### Approaches to reducing prop drilling

| Approach | Description |
|---|---|
| Component composition | Pass already-configured UI through children or named slots |
| State colocation | Keep state near the components that actually need it |
| Context API | Share data with descendants without explicit forwarding at every level |
| External state management | Manage shared application state outside individual component hierarchies |

Composition is often worth considering before introducing additional state management mechanisms.

Section 3.10 demonstrates this approach.

---

## 2.13 Special Props

React treats certain properties differently from ordinary component props.

### 2.13.1 The `key` prop

The `key` prop helps React identify elements among siblings.

```jsx
<UserCard key={user.id} user={user} />
```

The component cannot access the key through its ordinary props.

```jsx
function UserCard({ key, user }) {
  // key is not available as an ordinary prop.
  return <h2>{user.name}</h2>;
}
```

If the component needs the identifier, pass it separately.

```jsx
<UserCard
  key={user.id}
  userId={user.id}
  user={user}
/>
```

Keys will be covered in detail in the lists and keys file.

### 2.13.2 The `ref` prop

Refs allow components to reference DOM elements or expose certain imperative operations.

In React 19, function components can receive `ref` as a prop.

```jsx
function TextInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}
```

Earlier React versions generally require `forwardRef` to forward a ref through a function component.

Refs will be covered separately when learning React hooks and DOM interaction.

---

## 2.14 Props with TypeScript

TypeScript allows component interfaces to explicitly define which props are accepted and their expected types.

### 2.14.1 Defining a props type

```tsx
type UserProfileProps = {
  name: string;
  role: string;
  age: number;
};

function UserProfile({ name, role, age }: UserProfileProps) {
  return (
    <article>
      <h2>{name}</h2>
      <p>{role}</p>
      <p>Age: {age}</p>
    </article>
  );
}
```

Valid usage:

```tsx
<UserProfile name="Alex" role="Developer" age={23} />
```

Invalid usage:

```tsx
<UserProfile name="Alex" role="Developer" age="23" />
```

TypeScript detects the incorrect type before runtime.

### 2.14.2 Using interfaces

An interface can also describe component props.

```tsx
interface UserProfileProps {
  name: string;
  role: string;
}

function UserProfile({ name, role }: UserProfileProps) {
  return <p>{name} — {role}</p>;
}
```

Both type aliases and interfaces are commonly used for props.

### 2.14.3 Optional props

The `?` modifier marks a property as optional.

```tsx
type ButtonProps = {
  label: string;
  disabled?: boolean;
};

function Button({ label, disabled = false }: ButtonProps) {
  return <button disabled={disabled}>{label}</button>;
}
```

Both usages are valid:

```tsx
<Button label="Save" />
<Button label="Save" disabled />
```

### 2.14.4 Object and array props

```tsx
type User = {
  id: number;
  name: string;
  role: string;
};

type UserProfileProps = {
  user: User;
  skills: string[];
};

function UserProfile({ user, skills }: UserProfileProps) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
      <p>{skills.join(", ")}</p>
    </article>
  );
}
```

### 2.14.5 Function props

```tsx
type ProductCardProps = {
  productId: number;
  onSelect: (productId: number) => void;
};

function ProductCard({
  productId,
  onSelect,
}: ProductCardProps) {
  return (
    <button onClick={() => onSelect(productId)}>
      Select Product
    </button>
  );
}
```

The callback accepts a numeric identifier and its return value is not used by the component.

### 2.14.6 Union types

Union types restrict props to a set of permitted values.

```tsx
type ButtonProps = {
  label: string;
  variant?: "primary" | "secondary" | "danger";
};

function Button({
  label,
  variant = "primary",
}: ButtonProps) {
  return (
    <button className={`button-${variant}`}>
      {label}
    </button>
  );
}
```

TypeScript rejects unsupported variants.

### 2.14.7 Read-only props

```tsx
type UserProfileProps = Readonly<{
  name: string;
  role: string;
}>;
```

The `Readonly` utility prevents reassignment of these properties through TypeScript's type system.

It is shallow and does not automatically make nested objects immutable.

TypeScript types also do not provide runtime validation for external data.

---

## 2.15 Common Mistakes with Props

### Mistake 1: Mutating props

Incorrect:

```jsx
function Product({ product }) {
  product.price = 100;

  return <p>{product.price}</p>;
}
```

Correct:

```jsx
function Product({ product }) {
  const discountedPrice = product.price * 0.9;

  return <p>{discountedPrice}</p>;
}
```

### Mistake 2: Calling a callback during rendering

Incorrect:

```jsx
<button onClick={onSelect(product.id)}>Select</button>
```

Correct:

```jsx
<button onClick={() => onSelect(product.id)}>Select</button>
```

### Mistake 3: Passing incorrect data types

Incorrect:

```jsx
<ProductPrice price="500" />
```

Correct when a number is expected:

```jsx
<ProductPrice price={500} />
```

### Mistake 4: Forgetting to render children

Incorrect:

```jsx
function Card({ children }) {
  return <div className="card" />;
}
```

Correct:

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}
```

### Mistake 5: Copying props into state unnecessarily

```jsx
function UserProfile({ name }) {
  const [displayName, setDisplayName] = useState(name);

  return <h2>{displayName}</h2>;
}
```

The initial state is initialized from `name`, but subsequent changes to the prop do not automatically update that state.

If no independent editing behavior is required, render the prop directly.

```jsx
function UserProfile({ name }) {
  return <h2>{name}</h2>;
}
```

### Mistake 6: Assuming nested properties always exist

```jsx
function UserProfile({ user }) {
  return <p>{user.address.city}</p>;
}
```

This throws an error if `user` or `address` is missing.

When missing data is a valid possibility:

```jsx
function UserProfile({ user }) {
  return <p>{user?.address?.city ?? "Unknown city"}</p>;
}
```

If the data is required, enforce that requirement through a clear component interface instead of silently hiding invalid input.

---

# 3. Component Composition

## 3.1 What is Component Composition?

Component composition is the practice of constructing complex user interfaces by combining smaller components.

Instead of creating a single component responsible for an entire interface, React encourages developers to build focused components and assemble them together.

### Basic example

```jsx
function Header() {
  return <header>My Application</header>;
}

function Content() {
  return <main>Application content</main>;
}

function Footer() {
  return <footer>Application footer</footer>;
}

function App() {
  return (
    <>
      <Header />
      <Content />
      <Footer />
    </>
  );
}
```

The `App` component composes three independent components.

Composition can also involve passing JSX elements or components through props.

```jsx
function Card({ children }) {
  return <article className="card">{children}</article>;
}

function App() {
  return (
    <Card>
      <h2>Profile</h2>
      <p>Software Developer</p>
    </Card>
  );
}
```

The `Card` component provides a reusable structure without controlling its specific content.

---

## 3.2 Why Component Composition?

Composition helps create flexible components without duplicating common UI structures.

Consider two components with similar layouts.

```jsx
function ProfileCard() {
  return (
    <article className="card">
      <h2>Profile</h2>
      <p>Alex</p>
    </article>
  );
}

function SettingsCard() {
  return (
    <article className="card">
      <h2>Settings</h2>
      <p>Manage preferences.</p>
    </article>
  );
}
```

The card structure is duplicated.

A composed approach extracts the shared structure.

```jsx
function Card({ title, children }) {
  return (
    <article className="card">
      <h2>{title}</h2>
      {children}
    </article>
  );
}

function App() {
  return (
    <>
      <Card title="Profile">
        <p>Alex</p>
      </Card>

      <Card title="Settings">
        <p>Manage preferences.</p>
      </Card>
    </>
  );
}
```

Benefits include:

- Reduced code duplication.
- Flexible component customization.
- Clear separation of responsibilities.
- Easier maintenance and testing.
- Consistent layouts and styling.
- Reduced coupling between generic and application-specific components.

---

## 3.3 Composition vs Inheritance

Inheritance allows a class to acquire behavior from another class.

Composition builds functionality by combining independent units.

### Traditional JavaScript inheritance

```javascript
class Animal {
  speak() {
    console.log("Animal sound");
  }
}

class Dog extends Animal {
  speak() {
    console.log("Bark");
  }
}
```

The `Dog` class inherits from `Animal` and specializes its behavior.

React generally favors composition over inheritance for sharing UI structure and behavior.

### Inheritance-based thinking

An inheritance-oriented design might attempt to create:

```text
BaseButton
├── PrimaryButton
├── SecondaryButton
└── DangerButton
```

Each specialized button would inherit behavior from a base class.

### Composition-based approach

```jsx
function Button({ variant = "primary", children, ...props }) {
  return (
    <button
      {...props}
      className={`button button-${variant}`}
    >
      {children}
    </button>
  );
}

function DeleteButton({ onDelete }) {
  return (
    <Button variant="danger" onClick={onDelete}>
      Delete
    </Button>
  );
}
```

`DeleteButton` uses the existing `Button` component instead of inheriting from it.

| Composition | Inheritance |
|---|---|
| Combines independent components | Extends existing classes |
| Configures behavior through props | Specializes inherited behavior |
| Encourages flexible relationships | Establishes class hierarchies |
| Generally reduces coupling | Can tightly couple subclasses to base classes |
| Preferred for React UI reuse | Rarely needed for React UI reuse |

React class components extend React's `Component` class as part of the class component API.

That does not mean application components should inherit from one another to share UI functionality.

For shared stateful logic between function components, custom hooks are another important reuse mechanism.

---

## 3.4 Parent-Child Component Relationships

A parent component renders one or more child components.

Children can receive data, behavior, and JSX from their parents.

```jsx
function ProductTitle({ name }) {
  return <h2>{name}</h2>;
}

function ProductPrice({ price }) {
  return <p>Price: ₹{price}</p>;
}

function ProductCard({ product }) {
  return (
    <article>
      <ProductTitle name={product.name} />
      <ProductPrice price={product.price} />
    </article>
  );
}

function App() {
  const product = {
    name: "Laptop",
    price: 50000,
  };

  return <ProductCard product={product} />;
}
```

Component hierarchy:

```text
App
└── ProductCard
    ├── ProductTitle
    └── ProductPrice
```

Each component receives the information relevant to its responsibility.

### Sibling relationships

Sibling components are rendered under the same parent.

```jsx
function App() {
  const user = { name: "Alex", role: "Developer" };

  return (
    <>
      <UserName name={user.name} />
      <UserRole role={user.role} />
    </>
  );
}
```

Sibling components do not directly pass props to each other.

Their common parent can coordinate shared data and behavior.

### Component ownership and placement

The component that creates a JSX element does not necessarily have to be the component that places it in the final UI.

```jsx
function Layout({ children }) {
  return <main>{children}</main>;
}

function App() {
  return (
    <Layout>
      <UserProfile />
    </Layout>
  );
}
```

`App` creates the `UserProfile` element and passes it to `Layout`.

`Layout` decides where that element is rendered.

This distinction is important when using composition to reduce prop drilling.

---

## 3.5 Reusable Components

A reusable component provides a general interface that can support multiple use cases.

### Example: Reusable badge

```jsx
function Badge({ variant = "neutral", children }) {
  return (
    <span className={`badge badge-${variant}`}>
      {children}
    </span>
  );
}

function App() {
  return (
    <>
      <Badge variant="success">Active</Badge>
      <Badge variant="danger">Failed</Badge>
      <Badge variant="neutral">Pending</Badge>
    </>
  );
}
```

The component controls its common structure and styling.

The parent supplies the content and variant.

### Reusable components should not know unnecessary business details

Less flexible:

```jsx
function ProductStockBadge({ product }) {
  return (
    <span className="badge">
      {product.inStock ? "In Stock" : "Out of Stock"}
    </span>
  );
}
```

This component is specifically tied to product data.

A general badge can be composed into a product-specific component.

```jsx
function ProductStockBadge({ inStock }) {
  return (
    <Badge variant={inStock ? "success" : "danger"}>
      {inStock ? "In Stock" : "Out of Stock"}
    </Badge>
  );
}
```

Both components are useful.

`Badge` handles general presentation, while `ProductStockBadge` handles product-specific meaning.

A reusable component should provide meaningful flexibility without becoming unnecessarily configurable.

---

## 3.6 Wrapper Components

A wrapper component surrounds other content with shared markup, styling, layout, or behavior.

The `children` prop is commonly used to implement wrapper components.

### 3.6.1 Card wrapper

```jsx
function Card({ children }) {
  return <article className="card">{children}</article>;
}
```

Usage:

```jsx
<Card>
  <h2>Account</h2>
  <p>Manage your account information.</p>
</Card>
```

### 3.6.2 Layout wrapper

```jsx
function PageLayout({ children }) {
  return (
    <>
      <header>My Application</header>
      <main className="page-content">{children}</main>
      <footer>Application Footer</footer>
    </>
  );
}
```

Usage:

```jsx
function App() {
  return (
    <PageLayout>
      <h1>Dashboard</h1>
      <p>Welcome to your dashboard.</p>
    </PageLayout>
  );
}
```

### 3.6.3 Conditional wrapper

```jsx
function ConditionalWrapper({ enabled, children }) {
  return enabled
    ? <section className="highlight">{children}</section>
    : children;
}
```

Usage:

```jsx
<ConditionalWrapper enabled={true}>
  <p>Highlighted content</p>
</ConditionalWrapper>
```

Changing the wrapper structure can cause nested component state to reset because React may encounter a different tree structure.

When preserving state matters, prefer keeping the same wrapper element and changing its styling or attributes.

### 3.6.4 Behavior wrapper

A wrapper can also provide shared behavior.

```jsx
function PermissionGuard({ allowed, children }) {
  if (!allowed) {
    return <p>Access denied.</p>;
  }

  return children;
}
```

Usage:

```jsx
<PermissionGuard allowed={true}>
  <AdminDashboard />
</PermissionGuard>
```

This only controls what is rendered in the client interface.

Real authorization must also be enforced by the backend.

---

## 3.7 Container Components

Container components are components responsible for coordinating data, state, and application behavior.

Presentational components primarily describe how data should appear.

This is a design pattern rather than a special React API.

### Presentational component

```jsx
function UserProfile({ user }) {
  return (
    <article>
      <h2>{user.name}</h2>
      <p>{user.role}</p>
    </article>
  );
}
```

The component receives data and renders it.

### Container component

```jsx
function UserProfileContainer() {
  const user = {
    name: "Alex",
    role: "Developer",
  };

  return <UserProfile user={user} />;
}
```

The container obtains or prepares the data and passes it to the presentational component.

### Example with state

```jsx
import { useState } from "react";

function CounterView({ count, onIncrement }) {
  return (
    <section>
      <p>Count: {count}</p>
      <button onClick={onIncrement}>Increment</button>
    </section>
  );
}

function CounterContainer() {
  const [count, setCount] = useState(0);

  return (
    <CounterView
      count={count}
      onIncrement={() => setCount((value) => value + 1)}
    />
  );
}
```

| Container component | Presentational component |
|---|---|
| Coordinates application data | Displays supplied data |
| May manage state | May manage local UI state |
| Handles application behavior | Handles presentation concerns |
| Supplies props and callbacks | Consumes props and callbacks |

Modern React also uses custom hooks to separate reusable stateful logic from UI components.

Not every component requires a separate container and presentation layer. Apply the pattern when it provides a meaningful separation of responsibilities.

---

## 3.8 Passing JSX as Props

The `children` prop provides one natural location for nested content.

Sometimes a component needs multiple independently configurable content areas.

These can be implemented using ordinary props containing JSX elements.

Such content areas are often called **slots**.

### 3.8.1 Named content slots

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

function App() {
  return (
    <Card
      header={<h2>Product Details</h2>}
      footer={<button>View Product</button>}
    >
      <p>Laptop — ₹50000</p>
    </Card>
  );
}
```

The parent controls the content supplied to each area.

The `Card` component controls where those areas appear.

### 3.8.2 Layout slots

```jsx
function DashboardLayout({ sidebar, content }) {
  return (
    <div className="dashboard">
      <aside>{sidebar}</aside>
      <main>{content}</main>
    </div>
  );
}

function App() {
  return (
    <DashboardLayout
      sidebar={<Navigation />}
      content={<Dashboard />}
    />
  );
}
```

The layout does not need to know the internal implementation of `Navigation` or `Dashboard`.

### 3.8.3 Passing elements vs component types

Passing a React element:

```jsx
function Panel({ content }) {
  return <section>{content}</section>;
}

<Panel content={<UserProfile name="Alex" />} />;
```

The parent creates and configures the element.

Passing a component type:

```jsx
function Panel({ ContentComponent }) {
  return (
    <section>
      <ContentComponent name="Alex" />
    </section>
  );
}

<Panel ContentComponent={UserProfile} />;
```

The receiving component creates the element and supplies its props.

| Passing an element | Passing a component type |
|---|---|
| `content={<Profile />}` | `ContentComponent={Profile}` |
| Parent configures the element | Receiver configures the element |
| Receiver renders the supplied node | Receiver creates a new element |
| Useful for flexible content slots | Useful for interchangeable implementations |

### 3.8.4 Render props

A render prop is a function prop that returns UI.

It is useful when the receiving component owns information that the parent needs to customize the rendered output.

```jsx
function PriceCalculator({ price, discount, render }) {
  const finalPrice = price * (1 - discount / 100);

  return render(finalPrice);
}

function App() {
  return (
    <PriceCalculator
      price={1000}
      discount={10}
      render={(finalPrice) => (
        <strong>Final Price: ₹{finalPrice}</strong>
      )}
    />
  );
}
```

Output:

```text
Final Price: ₹900
```

The calculator owns the calculation.

The parent controls how the calculated result appears.

A function can also be supplied through `children` when the component explicitly defines that contract.

```jsx
function PriceCalculator({ price, children }) {
  return children(price * 0.9);
}

<PriceCalculator price={1000}>
  {(price) => <p>Discounted price: ₹{price}</p>}
</PriceCalculator>;
```

Ordinary React children are rendered directly, while function children must be explicitly invoked by a component that expects them.

Render props remain useful, although custom hooks often provide a simpler way to share stateful logic.

---

## 3.9 Component Specialization

Component specialization creates a more specific component by composing and configuring a general-purpose component.

### Generic button

```jsx
function Button({ variant = "primary", children, ...props }) {
  return (
    <button
      {...props}
      className={`button button-${variant}`}
    >
      {children}
    </button>
  );
}
```

### Specialized buttons

```jsx
function SaveButton({ onSave }) {
  return (
    <Button variant="primary" onClick={onSave}>
      Save
    </Button>
  );
}

function DeleteButton({ onDelete }) {
  return (
    <Button variant="danger" onClick={onDelete}>
      Delete
    </Button>
  );
}
```

The specialized components reuse the generic component while providing application-specific meaning.

### Example: Specialized cards

```jsx
function Card({ title, children }) {
  return (
    <article className="card">
      <h2>{title}</h2>
      {children}
    </article>
  );
}

function UserCard({ user }) {
  return (
    <Card title={user.name}>
      <p>{user.role}</p>
    </Card>
  );
}

function ProductCard({ product }) {
  return (
    <Card title={product.name}>
      <p>Price: ₹{product.price}</p>
    </Card>
  );
}
```

The general component handles shared structure.

The specialized components handle domain-specific data and presentation.

This avoids inheritance and keeps the general component independent of specific application entities.

---

## 3.10 Composition as an Alternative to Prop Drilling

Composition can reduce unnecessary prop forwarding by allowing a parent to pass already-configured JSX elements through intermediate components.

### 3.10.1 Before composition

```jsx
function Avatar({ user }) {
  return <span>{user.name}</span>;
}

function Navigation({ user }) {
  return (
    <nav>
      <a href="/">Home</a>
      <Avatar user={user} />
    </nav>
  );
}

function Header({ user }) {
  return (
    <header>
      <Navigation user={user} />
    </header>
  );
}

function App() {
  const user = { name: "Alex" };

  return <Header user={user} />;
}
```

Data flow:

```text
App
 └── Header (forwards user)
      └── Navigation (forwards user)
           └── Avatar (uses user)
```

The intermediate components depend on the `user` prop even though they do not use its contents.

### 3.10.2 After composition

```jsx
function Avatar({ user }) {
  return <span>{user.name}</span>;
}

function Navigation({ account }) {
  return (
    <nav>
      <a href="/">Home</a>
      {account}
    </nav>
  );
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

`App` creates the `Avatar` element with the required data.

`Navigation` receives a configurable account element.

`Header` receives its content through `children`.

Neither intermediate component needs to know the structure of the user object.

### Benefits

- Intermediate components have fewer domain-specific dependencies.
- Layout components become more reusable.
- Changes to avatar data do not require changing the header interface.
- The parent retains control over the configuration of the supplied content.

### Limitations

Composition does not eliminate every form of prop passing.

It works particularly well when intermediate components only need to provide layout or placement.

When many deeply nested components independently require the same changing data, Context or another shared state mechanism may be more appropriate.

---

## 3.11 Component Composition with TypeScript

TypeScript provides React-specific types for describing component content and interfaces.

### 3.11.1 Typing children

```tsx
import type { ReactNode } from "react";

type CardProps = {
  title: string;
  children: ReactNode;
};

function Card({ title, children }: CardProps) {
  return (
    <article>
      <h2>{title}</h2>
      {children}
    </article>
  );
}
```

`ReactNode` represents values that React can render, including elements, strings, numbers, fragments, collections, and empty values.

### 3.11.2 ReactNode vs ReactElement

| Type | Purpose |
|---|---|
| `ReactNode` | General renderable content |
| `ReactElement` | A React element object |
| `ComponentType<P>` | A component type accepting props of type `P` |

For flexible children and content slots, `ReactNode` is generally appropriate.

Use `ReactElement` when the component specifically requires an element rather than arbitrary renderable content.

### 3.11.3 PropsWithChildren

React provides a utility type for adding an optional children property.

```tsx
import type { PropsWithChildren } from "react";

type CardProps = PropsWithChildren<{
  title: string;
}>;

function Card({ title, children }: CardProps) {
  return (
    <article>
      <h2>{title}</h2>
      {children}
    </article>
  );
}
```

`PropsWithChildren` adds `children?: ReactNode`.

If the component must receive a children property, declare it explicitly instead.

### 3.11.4 Typing named slots

```tsx
import type { ReactNode } from "react";

type LayoutProps = {
  header: ReactNode;
  sidebar?: ReactNode;
  children: ReactNode;
};

function Layout({ header, sidebar, children }: LayoutProps) {
  return (
    <>
      <header>{header}</header>
      <div>
        {sidebar && <aside>{sidebar}</aside>}
        <main>{children}</main>
      </div>
    </>
  );
}
```

### 3.11.5 Typing native element props

A reusable button can support the standard props accepted by a native HTML button.

```tsx
import type { ComponentPropsWithoutRef } from "react";

type ButtonProps = ComponentPropsWithoutRef<"button"> & {
  variant?: "primary" | "secondary" | "danger";
};

function Button({
  variant = "primary",
  className = "",
  children,
  ...props
}: ButtonProps) {
  return (
    <button
      {...props}
      className={`button button-${variant} ${className}`.trim()}
    >
      {children}
    </button>
  );
}
```

Usage:

```tsx
<Button
  variant="danger"
  type="button"
  disabled={false}
  onClick={() => console.log("Delete requested")}
>
  Delete
</Button>
```

This avoids manually redefining standard button properties.

`ComponentPropsWithoutRef` excludes the ref property from the forwarded interface.

### 3.11.6 Typing render props

```tsx
import type { ReactNode } from "react";

type PriceCalculatorProps = {
  price: number;
  render: (finalPrice: number) => ReactNode;
};

function PriceCalculator({
  price,
  render,
}: PriceCalculatorProps) {
  return render(price * 0.9);
}
```

TypeScript checks both the callback parameter and its returned content.

---

## 3.12 Common Mistakes with Component Composition

### Mistake 1: Creating overly configurable components

```jsx
<Card
  showHeader
  showFooter
  showImage
  showButton
  showDescription
  showBadge
  isProduct
  isUser
/>
```

Too many configuration flags can make the component difficult to understand and maintain.

Prefer flexible content slots when the variation concerns UI structure.

```jsx
<Card
  header={<ProductTitle />}
  footer={<ProductActions />}
>
  <ProductDetails />
</Card>
```

### Mistake 2: Making generic components domain-specific

A general-purpose card should not need to understand products, users, orders, and unrelated application entities.

Keep the generic structure independent and create specialized components around it.

### Mistake 3: Excessive component extraction

Extracting every heading, paragraph, or wrapper into a separate component can make the code unnecessarily difficult to navigate.

Extract components when they provide meaningful reuse, clarity, behavior, or separation of responsibilities.

### Mistake 4: Confusing component types with elements

Incorrect when `content` contains a React element:

```jsx
function Panel({ content: Content }) {
  return <Content />;
}

<Panel content={<UserProfile />} />;
```

Correct:

```jsx
function Panel({ content }) {
  return <section>{content}</section>;
}
```

Alternatively, pass a component type and render it using JSX.

### Mistake 5: Accidentally overriding forwarded props

```jsx
function Button({ onClick, ...props }) {
  return (
    <button
      onClick={onClick}
      {...props}
      type="button"
    />
  );
}
```

The explicit `type="button"` overrides any type supplied by the caller.

If the type should be configurable, destructure it with a default.

```jsx
function Button({ type = "button", ...props }) {
  return <button {...props} type={type} />;
}
```
