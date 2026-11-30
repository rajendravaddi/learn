# Conditional Rendering, Lists and Keys

# 1. Introduction

In the previous files, we learned how JSX describes user interfaces, how components organize applications, how props transfer information between components, and how state and event handling enable interactive behavior.

However, real-world applications rarely display the same interface at all times.

The displayed content often depends on:

- Application state.
- User interactions.
- User permissions.
- API responses.
- Available data.
- Selected filters.
- Loading and error conditions.

Applications also frequently display collections of information, such as products, messages, notifications, documents, and search results.

React provides two fundamental techniques for handling these requirements:

- **Conditional rendering:** Displaying different JSX depending on conditions.
- **List rendering:** Transforming collections of data into JSX elements or components.

Keys complement list rendering by helping React identify individual elements across renders.

Consider the following example:

```jsx
function ProductList({ products, isLoading }) {
  if (isLoading) {
    return <p>Loading products...</p>;
  }

  if (products.length === 0) {
    return <p>No products available.</p>;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

This component combines three concepts:

1. Conditional rendering to handle loading and empty states.
2. List rendering to display products.
3. Keys to identify individual product elements.

These concepts are essential for building dynamic and data-driven React applications.

---

# 2. Conditional Rendering

## 2.1 What is Conditional Rendering?

Conditional rendering is the process of displaying different UI elements depending on a condition.

React does not introduce a separate conditional rendering language.

Instead, it uses standard JavaScript expressions and control flow.

Common approaches include:

- `if/else` statements.
- Ternary operators.
- Logical AND operators.
- Returning `null`.
- Assigning JSX to variables.
- Selecting components based on conditions.

### Basic example

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }

  return <h1>Please log in.</h1>;
}
```

Usage:

```jsx
<Greeting isLoggedIn={true} />
<Greeting isLoggedIn={false} />
```

Output:

```text
Welcome back!
Please log in.
```

The rendered output depends on the value of the `isLoggedIn` prop.

Conditions can depend on props, state, or values calculated during rendering.

### Conditional rendering with state

```jsx
import { useState } from "react";

function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <section>
      <button onClick={() => setIsVisible((value) => !value)}>
        {isVisible ? "Hide" : "Show"}
      </button>

      {isVisible && <p>Welcome to React!</p>}
    </section>
  );
}
```

Initially, the message is hidden.

Clicking the button updates the state and causes React to render the appropriate interface.

---

## 2.2 Using if/else

The `if/else` statement is useful when a component needs to choose between different rendering paths.

### Syntax

```jsx
function Component({ condition }) {
  if (condition) {
    return <p>Condition is true</p>;
  } else {
    return <p>Condition is false</p>;
  }
}
```

### Example: Authentication status

```jsx
function AuthenticationStatus({ isAuthenticated }) {
  if (isAuthenticated) {
    return <p>You are logged in.</p>;
  } else {
    return <p>You are not logged in.</p>;
  }
}
```

### Using early returns

An `else` block is unnecessary when the `if` block already returns a value.

```jsx
function AuthenticationStatus({ isAuthenticated }) {
  if (isAuthenticated) {
    return <p>You are logged in.</p>;
  }

  return <p>You are not logged in.</p>;
}
```

Early returns often make components easier to read.

### Example: User profile

```jsx
function UserProfile({ user }) {
  if (!user) {
    return <p>User information is unavailable.</p>;
  }

  return (
    <section>
      <h2>{user.name}</h2>
      <p>Email: {user.email}</p>
    </section>
  );
}
```

The early return prevents the component from accessing properties on a missing user object.

### Using multiple early returns

```jsx
function ProductDetails({ product, isLoading, error }) {
  if (isLoading) {
    return <p>Loading product...</p>;
  }

  if (error) {
    return <p role="alert">{error}</p>;
  }

  if (!product) {
    return <p>Product not found.</p>;
  }

  return (
    <section>
      <h2>{product.name}</h2>
      <p>Price: ₹{product.price}</p>
    </section>
  );
}
```

Each condition handles a separate rendering scenario.

### if/else inside JSX

JavaScript statements cannot be placed directly inside JSX expression braces.

Incorrect:

```jsx
return (
  <div>
    {if (isLoggedIn) {
      return <p>Welcome</p>;
    }}
  </div>
);
```

JSX braces accept JavaScript expressions, not statements such as `if`, `for`, or `switch`.

Use an `if` statement before returning JSX or use a conditional expression inside JSX.

---

## 2.3 Using Ternary Operators

The ternary operator is a JavaScript expression that selects one of two values based on a condition.

### Syntax

```javascript
condition ? valueIfTrue : valueIfFalse;
```

Because it is an expression, it can be used directly inside JSX.

### Basic example

```jsx
function Greeting({ isLoggedIn }) {
  return (
    <h1>
      {isLoggedIn ? "Welcome back!" : "Please log in."}
    </h1>
  );
}
```

### Rendering different JSX elements

```jsx
function AuthenticationButton({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <button>Logout</button>
      ) : (
        <button>Login</button>
      )}
    </div>
  );
}
```

### Conditional attributes

Ternary operators can also determine JSX attribute values.

```jsx
function StatusBadge({ isActive }) {
  return (
    <span className={isActive ? "active" : "inactive"}>
      {isActive ? "Active" : "Inactive"}
    </span>
  );
}
```

### Conditional inline styles

```jsx
function StockStatus({ inStock }) {
  return (
    <p style={{ color: inStock ? "green" : "red" }}>
      {inStock ? "In Stock" : "Out of Stock"}
    </p>
  );
}
```

### Nested ternary operators

```jsx
function OrderStatus({ status }) {
  return (
    <p>
      {status === "pending"
        ? "Order pending"
        : status === "shipped"
          ? "Order shipped"
          : status === "delivered"
            ? "Order delivered"
            : "Unknown status"}
    </p>
  );
}
```

Although valid, deeply nested ternary expressions can become difficult to maintain.

For complex conditions, prefer early returns, a `switch` statement, or an object lookup.

---

## 2.4 Using Logical AND (`&&`)

The logical AND operator is commonly used when an element should be rendered only if a condition is truthy.

### Syntax

```jsx
{condition && <Component />}
```

JavaScript evaluates the left operand first.

If it is falsy, JavaScript returns that operand.

If it is truthy, JavaScript evaluates and returns the right operand.

### Basic example

```jsx
function Notification({ hasNotification }) {
  return (
    <div>
      <h2>Dashboard</h2>

      {hasNotification && <p>You have a new notification.</p>}
    </div>
  );
}
```

When `hasNotification` is `true`, the paragraph is rendered.

When it is `false`, React renders nothing for that expression.

### Example: Admin controls

```jsx
function Dashboard({ isAdmin }) {
  return (
    <section>
      <h1>Dashboard</h1>

      {isAdmin && (
        <div>
          <h2>Administration</h2>
          <button>Manage Users</button>
        </div>
      )}
    </section>
  );
}
```

Hiding administrative controls is a UI behavior, not a security mechanism.

Actual authorization must also be enforced by the backend.

### Rendering multiple elements

Use a fragment or parent element when the condition controls multiple JSX elements.

```jsx
{isLoggedIn && (
  <>
    <p>Welcome back!</p>
    <button>Logout</button>
  </>
)}
```

### The zero-rendering problem

Consider the following example:

```jsx
function Notifications({ count }) {
  return (
    <div>
      {count && <p>You have {count} notifications.</p>}
    </div>
  );
}
```

When `count` is `0`, the expression evaluates to `0`.

React renders numeric values, so the interface displays:

```text
0
```

Correct implementation:

```jsx
function Notifications({ count }) {
  return (
    <div>
      {count > 0 && <p>You have {count} notifications.</p>}
    </div>
  );
}
```

The comparison produces a boolean value instead of returning the number directly.

### Falsy values and React rendering

| Value | JavaScript falsy? | React output |
|---|---|---|
| `false` | Yes | Nothing |
| `null` | Yes | Nothing |
| `undefined` | Yes | Nothing |
| `0` | Yes | `0` |
| `NaN` | Yes | `NaN` |
| `""` | Yes | No visible text |

Use explicit boolean conditions when the left operand may contain a number or another non-boolean value.

---

## 2.5 Returning null

A component can return `null` when it should not produce any visible output.

### Example

```jsx
function WarningMessage({ showWarning }) {
  if (!showWarning) {
    return null;
  }

  return <p role="alert">Warning: Something went wrong.</p>;
}
```

Usage:

```jsx
<WarningMessage showWarning={false} />
```

The component produces no visible DOM elements.

### Returning null vs conditional mounting

Consider these two approaches.

Approach 1: The component decides whether to display content.

```jsx
<WarningMessage showWarning={isVisible} />
```

Approach 2: The parent decides whether the component exists.

```jsx
{isVisible && <WarningMessage showWarning={true} />}
```

These approaches have different implications for component state.

When a mounted component returns `null`, its own state can remain preserved.

When the parent removes the component from the React tree, its state is discarded.

### Example: Preserving component state

```jsx
import { useState } from "react";

function Counter({ visible }) {
  const [count, setCount] = useState(0);

  if (!visible) {
    return null;
  }

  return (
    <button onClick={() => setCount((count) => count + 1)}>
      Count: {count}
    </button>
  );
}

function App() {
  const [visible, setVisible] = useState(true);

  return (
    <>
      <button onClick={() => setVisible((value) => !value)}>
        Toggle Counter
      </button>

      <Counter visible={visible} />
    </>
  );
}
```

If the counter is incremented, hidden, and displayed again, its count is preserved.

If the parent instead uses:

```jsx
{visible && <Counter visible={true} />}
```

Hiding the counter removes the component and resets its state when it is mounted again.

Returning `null` does not necessarily stop the component's own effects or other lifecycle behavior.

---

## 2.6 Conditional JSX Assignment

JSX expressions can be stored in JavaScript variables.

This is useful when conditional logic is too complex to place directly inside JSX.

### Basic example

```jsx
function Greeting({ isLoggedIn }) {
  let message;

  if (isLoggedIn) {
    message = <h2>Welcome back!</h2>;
  } else {
    message = <h2>Please log in.</h2>;
  }

  return (
    <section>
      <h1>Application</h1>
      {message}
    </section>
  );
}
```

The outer layout remains unchanged while the message varies.

### Assigning JSX using a ternary operator

```jsx
function Dashboard({ isAdmin }) {
  const content = isAdmin
    ? <AdminDashboard />
    : <UserDashboard />;

  return (
    <main>
      <h1>Dashboard</h1>
      {content}
    </main>
  );
}
```

### Using a switch statement

```jsx
function StatusMessage({ status }) {
  let content;

  switch (status) {
    case "loading":
      content = <p>Loading...</p>;
      break;

    case "success":
      content = <p>Operation successful.</p>;
      break;

    case "error":
      content = <p role="alert">Operation failed.</p>;
      break;

    default:
      content = <p>Ready.</p>;
  }

  return <section>{content}</section>;
}
```

A `switch` statement is useful when a single value determines several possible rendering outcomes.

### Using an object lookup

```jsx
function OrderStatus({ status }) {
  const messages = {
    pending: "Order pending",
    processing: "Order processing",
    shipped: "Order shipped",
    delivered: "Order delivered",
  };

  const message = Object.hasOwn(messages, status)
    ? messages[status]
    : "Unknown status";

  return <p>{message}</p>;
}
```

Object lookups are convenient when conditions correspond to predefined values.

---

## 2.7 Multiple Conditions

Components often need to evaluate more than one condition.

JavaScript logical operators can be combined to express these requirements.

### Logical AND

All conditions must be truthy.

```jsx
{isLoggedIn && isAdmin && <AdminPanel />}
```

The admin panel is rendered only when both conditions are satisfied.

### Logical OR

At least one condition must be truthy.

```jsx
{(isAdmin || isModerator) && <ModerationPanel />}
```

Parentheses make the intended condition explicit.

### Logical NOT

The NOT operator reverses the truthiness of a value.

```jsx
{!isLoggedIn && <LoginForm />}
```

### Combining multiple operators

```jsx
function EditButton({ isLoggedIn, isOwner, isAdmin }) {
  const canEdit = isLoggedIn && (isOwner || isAdmin);

  return (
    <div>
      {canEdit && <button>Edit</button>}
    </div>
  );
}
```

Extracting complex conditions into descriptive variables improves readability.

### Nullish coalescing

The nullish coalescing operator provides a fallback only when a value is `null` or `undefined`.

```jsx
function UserName({ user }) {
  return <p>{user?.name ?? "Guest"}</p>;
}
```

Compare:

```javascript
0 || 10; // 10
0 ?? 10; // 0

"" || "Default"; // "Default"
"" ?? "Default"; // ""
```

Use `??` when values such as `0`, `false`, and empty strings are valid and should be preserved.

---

## 2.8 Conditional Component Rendering

Conditional rendering can determine which component is included in the React tree.

### Example: Authentication interface

```jsx
function LoginForm() {
  return <h2>Login Form</h2>;
}

function Dashboard() {
  return <h2>User Dashboard</h2>;
}

function App({ isLoggedIn }) {
  return isLoggedIn ? <Dashboard /> : <LoginForm />;
}
```

Only the selected component is rendered.

### Example: Tab navigation

```jsx
import { useState } from "react";

function Overview() {
  return <p>Application overview.</p>;
}

function Settings() {
  return <p>Application settings.</p>;
}

function Profile() {
  return <p>User profile information.</p>;
}

function App() {
  const [activeTab, setActiveTab] = useState("overview");

  return (
    <section>
      <nav>
        <button onClick={() => setActiveTab("overview")}>
          Overview
        </button>

        <button onClick={() => setActiveTab("settings")}>
          Settings
        </button>

        <button onClick={() => setActiveTab("profile")}>
          Profile
        </button>
      </nav>

      {activeTab === "overview" && <Overview />}
      {activeTab === "settings" && <Settings />}
      {activeTab === "profile" && <Profile />}
    </section>
  );
}
```

Changing the selected tab updates the state and renders the corresponding component.

### Selecting a component dynamically

```jsx
const pages = {
  overview: Overview,
  settings: Settings,
  profile: Profile,
};

function PageContent({ activeTab }) {
  const ActivePage = Object.hasOwn(pages, activeTab)
    ? pages[activeTab]
    : Overview;

  return <ActivePage />;
}
```

`ActivePage` must begin with an uppercase letter because JSX interprets lowercase names as intrinsic elements.

### Conditional rendering vs CSS hiding

Conditional rendering:

```jsx
{isVisible && <Profile />}
```

CSS hiding:

```jsx
<div style={{ display: isVisible ? "block" : "none" }}>
  <Profile />
</div>
```

| Conditional rendering | CSS hiding |
|---|---|
| Can remove components from the tree | Keeps components mounted |
| Removed DOM elements no longer exist | DOM elements remain present |
| Removed component state is discarded | Component state is preserved |
| Removed component effects are cleaned up | Component effects may continue |

Choose the approach based on whether the component should remain mounted while hidden.

---

## 2.9 Loading, Error and Empty States

Data-driven applications need to handle more than successful responses.

A well-designed interface considers:

- Idle state.
- Loading state.
- Error state.
- Empty state.
- Successful state.

### Loading state

```jsx
function LoadingIndicator() {
  return <p role="status">Loading data...</p>;
}
```

### Error state

```jsx
function ErrorMessage({ message, onRetry }) {
  return (
    <section>
      <p role="alert">{message}</p>
      <button onClick={onRetry}>Try Again</button>
    </section>
  );
}
```

### Empty state

```jsx
function EmptyState() {
  return (
    <section>
      <h2>No products found</h2>
      <p>Try changing your search or filters.</p>
    </section>
  );
}
```

An empty state is not necessarily an error.

A request can succeed while returning an empty collection.

### Combining all states

```jsx
function ProductResults({ status, products, error, onRetry }) {
  if (status === "idle") {
    return <p>Start searching for products.</p>;
  }

  if (status === "loading") {
    return <LoadingIndicator />;
  }

  if (status === "error") {
    return (
      <ErrorMessage
        message={error ?? "Unable to load products."}
        onRetry={onRetry}
      />
    );
  }

  if (products.length === 0) {
    return <EmptyState />;
  }

  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

This example assumes `products` is always an array and `status` is one of the supported application statuses.

### Why rendering order matters

Incorrect:

```jsx
if (products.length === 0) {
  return <p>No products found.</p>;
}

if (isLoading) {
  return <p>Loading...</p>;
}
```

If products are initially an empty array, the component displays the empty state even while data is loading.

Correct:

```jsx
if (isLoading) {
  return <p>Loading...</p>;
}

if (products.length === 0) {
  return <p>No products found.</p>;
}
```

Loading and error conditions should be evaluated before interpreting the result collection.

Some applications intentionally preserve previously loaded content while refreshing data. In that case, a loading indicator can be displayed alongside existing results instead of replacing them.

---

## 2.10 Common Conditional Rendering Pitfalls

### Mistake 1: Using statements directly inside JSX

Incorrect:

```jsx
<div>{if (isActive) <p>Active</p>}</div>
```

Correct:

```jsx
<div>{isActive && <p>Active</p>}</div>
```

### Mistake 2: Accidentally rendering zero

Incorrect:

```jsx
{items.length && <ItemList items={items} />}
```

Correct:

```jsx
{items.length > 0 && <ItemList items={items} />}
```

### Mistake 3: Using overly complex nested ternaries

Incorrect approach:

```jsx
{isLoading
  ? <Loading />
  : error
    ? <Error />
    : items.length === 0
      ? <Empty />
      : <ItemList items={items} />}
```

Although valid, this becomes difficult to read as conditions increase.

Prefer early returns or extract the rendering logic into a separate component.

### Mistake 4: Calling hooks conditionally

Incorrect:

```jsx
function Profile({ user }) {
  if (!user) {
    return null;
  }

  const [isEditing, setIsEditing] = useState(false);

  return <p>{user.name}</p>;
}
```

Correct:

```jsx
function Profile({ user }) {
  const [isEditing, setIsEditing] = useState(false);

  if (!user) {
    return null;
  }

  return <p>{user.name}</p>;
}
```

Ordinary hooks must be called in a consistent order on every render.

### Mistake 5: Accessing missing data

Incorrect:

```jsx
<h2>{user.name}</h2>
```

This throws an error if `user` is `null` or `undefined`.

Possible solution:

```jsx
<h2>{user?.name ?? "Unknown user"}</h2>
```

Alternatively, handle the missing user with an early return.

### Mistake 6: Using conditional rendering as authorization

```jsx
{isAdmin && <DeleteUserButton />}
```

This hides the button from unauthorized users but does not secure the underlying operation.

Backend authorization is still required.

### Mistake 7: Unintentionally resetting component state

Removing a component through conditional rendering discards its local state.

Keep shared or persistent information in an appropriate parent component when it must survive conditional removal.

---

## 2.11 Conditional Rendering Best Practices

- Use early returns for distinct rendering scenarios.
- Use ternary operators for simple two-way choices.
- Use logical AND when content should appear only under a condition.
- Use explicit boolean comparisons with numeric values.
- Extract complex conditions into descriptive variables.
- Extract complex rendering logic into smaller components.
- Handle loading, error, empty, and successful states explicitly.
- Keep ordinary hook calls above conditional returns.
- Understand the difference between hiding and unmounting components.
- Avoid duplicating large sections of JSX unnecessarily.

### Choosing a conditional rendering technique

| Technique | Suitable use case |
|---|---|
| `if/else` | Multiple rendering paths |
| Early return | Loading, error, missing data |
| Ternary | Choosing between two values |
| Logical AND | Optional UI elements |
| Returning `null` | Component produces no visible output |
| JSX variable | Conditional content within a shared layout |
| `switch` | Multiple predefined statuses |
| Object lookup | Mapping values to messages or components |
| `??` | Fallback for null or undefined |

---

# 3. Lists and Keys

## 3.1 Introduction to List Rendering

Applications frequently display collections of information.

Examples include:

- Product catalogs.
- Task lists.
- Chat messages.
- Uploaded documents.
- Search results.
- Notifications.
- Navigation menus.
- User records.

Instead of manually creating JSX for every item, React allows JavaScript arrays to be transformed into collections of JSX elements.

### Manual rendering

```jsx
function Languages() {
  return (
    <ul>
      <li>JavaScript</li>
      <li>Python</li>
      <li>Java</li>
    </ul>
  );
}
```

This works for a small static collection.

However, manually writing elements is impractical when data is dynamic.

### Dynamic rendering

```jsx
function Languages() {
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

The rendered output is equivalent, but the UI is now generated from data.

The language name is a suitable key here because the values are unique and stable.

---

## 3.2 Rendering Arrays Using map()

The JavaScript `map()` method transforms each element of an array into a new value.

It returns a new array without modifying the original array.

### JavaScript example

```javascript
const numbers = [1, 2, 3, 4];

const doubled = numbers.map((number) => number * 2);

console.log(doubled); // [2, 4, 6, 8]
```

In React, `map()` can transform array elements into JSX.

### Basic React example

```jsx
function NumberList() {
  const numbers = [10, 20, 30, 40];

  return (
    <ul>
      {numbers.map((number) => (
        <li key={number}>{number}</li>
      ))}
    </ul>
  );
}
```

Output:

```text
- 10
- 20
- 30
- 40
```

### Understanding the transformation

```text
Original array:
[10, 20, 30]

        |
        | map()
        v

Array of React elements:
[
  <li key={10}>10</li>,
  <li key={20}>20</li>,
  <li key={30}>30</li>
]

        |
        v

Rendered list
```

React can render arrays of elements as children.

### Implicit return

```jsx
items.map((item) => (
  <li key={item.id}>{item.name}</li>
));
```

The parentheses contain an expression that is returned automatically.

### Explicit return

```jsx
items.map((item) => {
  return <li key={item.id}>{item.name}</li>;
});
```

Both approaches produce the same result.

Use an explicit return when additional calculations are needed.

```jsx
products.map((product) => {
  const discountedPrice = product.price * 0.9;

  return (
    <li key={product.id}>
      {product.name}: ₹{discountedPrice.toFixed(2)}
    </li>
  );
});
```

---

## 3.3 Rendering Filtered Lists Using filter()

The JavaScript `filter()` method creates a new array containing elements that satisfy a condition.

### JavaScript example

```javascript
const numbers = [10, 15, 20, 25, 30];

const filtered = numbers.filter((number) => number >= 20);

console.log(filtered); // [20, 25, 30]
```

In React, `filter()` is commonly combined with `map()`.

### Example: Display active users

```jsx
function ActiveUsers() {
  const users = [
    { id: 1, name: "Alex", active: true },
    { id: 2, name: "Sam", active: false },
    { id: 3, name: "John", active: true },
  ];

  const activeUsers = users.filter((user) => user.active);

  return (
    <ul>
      {activeUsers.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

Output:

```text
- Alex
- John
```

### Chaining filter and map

```jsx
<ul>
  {users
    .filter((user) => user.active)
    .map((user) => (
      <li key={user.id}>{user.name}</li>
    ))}
</ul>
```

Both approaches are valid.

Assigning the filtered collection to a variable is useful when it is also needed for counts or empty-state checks.

### Example: Search filtering

```jsx
import { useState } from "react";

function SearchableList() {
  const [query, setQuery] = useState("");

  const languages = ["JavaScript", "Python", "Java", "Rust"];

  const filteredLanguages = languages.filter((language) =>
    language.toLowerCase().includes(query.trim().toLowerCase())
  );

  return (
    <section>
      <input
        aria-label="Search languages"
        value={query}
        onChange={(event) => setQuery(event.target.value)}
      />

      <p>Results: {filteredLanguages.length}</p>

      {filteredLanguages.length === 0 ? (
        <p>No matching languages.</p>
      ) : (
        <ul>
          {filteredLanguages.map((language) => (
            <li key={language}>{language}</li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

The filtered collection is derived from the original data and current search query.

It does not need independent state.

---

## 3.4 Rendering Lists of Objects

Real-world collections usually contain objects rather than primitive values.

### Example data

```javascript
const products = [
  { id: 101, name: "Laptop", price: 55000 },
  { id: 102, name: "Keyboard", price: 1500 },
  { id: 103, name: "Mouse", price: 800 },
];
```

### Rendering object properties

```jsx
function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name} — ₹{product.price}
        </li>
      ))}
    </ul>
  );
}
```

Output:

```text
- Laptop — ₹55000
- Keyboard — ₹1500
- Mouse — ₹800
```

### Using destructuring

```jsx
<ul>
  {products.map(({ id, name, price }) => (
    <li key={id}>
      {name} — ₹{price}
    </li>
  ))}
</ul>
```

Destructuring can reduce repetitive property access.

### Rendering objects directly

Incorrect:

```jsx
<li>{product}</li>
```

React cannot render an ordinary JavaScript object directly as a child.

Render its properties instead.

```jsx
<li>{product.name}</li>
```

For debugging purposes, an object can be converted into a string.

```jsx
<pre>{JSON.stringify(product, null, 2)}</pre>
```

---

## 3.5 Rendering Lists of Components

For more complex list items, extract the item structure into a reusable component.

### ProductCard component

```jsx
function ProductCard({ product }) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>Price: ₹{product.price}</p>
      <p>{product.inStock ? "In Stock" : "Out of Stock"}</p>
    </article>
  );
}
```

### ProductList component

```jsx
function ProductList({ products }) {
  return (
    <section>
      {products.map((product) => (
        <ProductCard
          key={product.id}
          product={product}
        />
      ))}
    </section>
  );
}
```

### Rendering with individual props

```jsx
{products.map((product) => (
  <ProductCard
    key={product.id}
    name={product.name}
    price={product.price}
    inStock={product.inStock}
  />
))}
```

This approach requires `ProductCard` to accept the corresponding individual props.

Passing the entire object is convenient when the component needs several related properties.

Passing individual props can make the component's dependencies more explicit.

### Correct key placement

The key belongs on the element directly returned by `map()`.

Correct:

```jsx
{products.map((product) => (
  <ProductCard key={product.id} product={product} />
))}
```

Incorrect:

```jsx
{products.map((product) => (
  <ProductCard product={product} />
))}
```

Adding a key to an element inside `ProductCard` does not identify the `ProductCard` elements in the parent's list.

---

## 3.6 Nested Lists

Nested lists occur when each item contains another collection.

Examples include categories containing products, departments containing employees, and conversations containing messages.

### Example data

```javascript
const categories = [
  {
    id: "electronics",
    name: "Electronics",
    products: [
      { id: 1, name: "Laptop" },
      { id: 2, name: "Mouse" },
    ],
  },
  {
    id: "books",
    name: "Books",
    products: [
      { id: 1, name: "Clean Code" },
      { id: 2, name: "Design Patterns" },
    ],
  },
];
```

### Rendering nested collections

```jsx
function CategoryList({ categories }) {
  return (
    <div>
      {categories.map((category) => (
        <section key={category.id}>
          <h2>{category.name}</h2>

          <ul>
            {category.products.map((product) => (
              <li key={product.id}>{product.name}</li>
            ))}
          </ul>
        </section>
      ))}
    </div>
  );
}
```

Output:

```text
Electronics
- Laptop
- Mouse

Books
- Clean Code
- Design Patterns
```

Both the outer and inner lists require keys.

Product IDs can repeat across different categories because keys only need to be unique among siblings in the same collection.

### Extracting nested components

```jsx
function Category({ category }) {
  return (
    <section>
      <h2>{category.name}</h2>

      <ul>
        {category.products.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}

function CategoryList({ categories }) {
  return categories.map((category) => (
    <Category key={category.id} category={category} />
  ));
}
```

Extracting components makes deeply nested rendering logic easier to maintain.

---

## 3.7 Purpose of Keys

A key is a special React attribute that identifies an element among its siblings.

Keys help React match elements between previous and subsequent renders.

When a list changes, React needs to determine:

- Which items were added.
- Which items were removed.
- Which items changed.
- Which items moved.
- Which component instances should be preserved.

This process is part of React's reconciliation mechanism.

### Example

Initial list:

```text
Key 101 → Laptop
Key 102 → Keyboard
Key 103 → Mouse
```

Updated list:

```text
Key 103 → Mouse
Key 101 → Laptop
Key 104 → Monitor
```

Using keys, React can identify that:

- Mouse moved to the first position.
- Laptop moved to the second position.
- Keyboard was removed.
- Monitor was added.

React can preserve the identity of the existing Laptop and Mouse components rather than treating their new positions as entirely different items.

### Keys and reconciliation

```jsx
{products.map((product) => (
  <ProductCard key={product.id} product={product} />
))}
```

The key helps React associate each `ProductCard` with the corresponding product.

Keys are not ordinary HTML attributes.

They are used internally by React and are not automatically passed to the component as props.

### Accessing an item's ID

Incorrect:

```jsx
function ProductCard(props) {
  return <p>{props.key}</p>;
}
```

Correct:

```jsx
function ProductCard({ productId, name }) {
  return <p>{productId}: {name}</p>;
}

<ProductCard
  key={product.id}
  productId={product.id}
  name={product.name}
/>
```

Pass the ID explicitly when the child component needs to access it.

Keys help determine component identity; they do not automatically prevent components from rendering again.

---

## 3.8 Choosing Stable and Unique Keys

A suitable key has two important properties:

1. It is unique among siblings.
2. It remains stable for the same item across renders.

### Database identifiers

```jsx
{users.map((user) => (
  <UserCard key={user.id} user={user} />
))}
```

Database IDs are generally the preferred choice when available.

### Locally generated identifiers

For locally created items, generate an ID when the item is created.

```jsx
function handleAdd(title) {
  const newTask = {
    id: crypto.randomUUID(),
    title,
  };

  setTasks((tasks) => [...tasks, newTask]);
}
```

The ID becomes part of the stored item data.

### Composite keys

When an item does not have a single unique identifier, a combination of stable properties can be used.

```jsx
{enrollments.map((enrollment) => (
  <Enrollment
    key={`${enrollment.studentId}:${enrollment.courseId}`}
    enrollment={enrollment}
  />
))}
```

This assumes the combination is unique and the identifiers cannot produce ambiguous combinations.

### Avoid mutable properties

```jsx
<UserCard key={user.name} user={user} />
```

A name may not be unique and can change.

If the name changes, React may treat the element as a different component.

### Avoid random keys during rendering

Incorrect:

```jsx
{items.map((item) => (
  <Item key={Math.random()} item={item} />
))}
```

Incorrect:

```jsx
{items.map((item) => (
  <Item key={crypto.randomUUID()} item={item} />
))}
```

These expressions generate different keys on subsequent renders.

React may repeatedly unmount and recreate the components, losing their local state and DOM identity.

Generate identifiers when creating the data, not while rendering it.

---

## 3.9 Problems with Array Indices as Keys

JavaScript's `map()` method provides the current array index.

```jsx
{items.map((item, index) => (
  <Item key={index} item={item} />
))}
```

This may appear to work, but the index identifies a position rather than the actual item.

### Example: Removing the first item

Initial collection:

| Index key | Item |
|---|---|
| 0 | Laptop |
| 1 | Keyboard |
| 2 | Mouse |

After removing Laptop:

| Index key | Item |
|---|---|
| 0 | Keyboard |
| 1 | Mouse |

React may associate the component previously used for Laptop with Keyboard because both occupy key `0`.

Similarly, the component previously used for Keyboard may now represent Mouse.

This can produce incorrect local state, input values, focus behavior, or animations.

### Demonstrating the problem

```jsx
import { useState } from "react";

function TaskRow({ task }) {
  const [note, setNote] = useState("");

  return (
    <li>
      <span>{task.title}</span>

      <input
        aria-label={`Note for ${task.title}`}
        value={note}
        onChange={(event) => setNote(event.target.value)}
      />
    </li>
  );
}

function App() {
  const [tasks, setTasks] = useState([
    { id: 1, title: "Learn JSX" },
    { id: 2, title: "Learn Props" },
    { id: 3, title: "Learn State" },
  ]);

  return (
    <>
      <button onClick={() => setTasks((tasks) => tasks.slice(1))}>
        Remove First Task
      </button>

      <ul>
        {tasks.map((task, index) => (
          <TaskRow key={index} task={task} />
        ))}
      </ul>
    </>
  );
}
```

Enter a note for the first task, then remove that task.

The note can appear beside the next task because React preserves state according to the index-based identity.

### Correct implementation

```jsx
{tasks.map((task) => (
  <TaskRow key={task.id} task={task} />
))}
```

The note now remains associated with the correct task identity.

### When are index keys acceptable?

Index keys can be reasonable for truly static collections where:

- Items are never inserted or removed.
- Items are never reordered or filtered.
- The positions themselves represent stable identities.

For dynamic application data, prefer stable item identifiers.

---

## 3.10 Keys and Component Identity

React associates state with a component's identity in the rendered tree.

Component type, position, and keys influence whether state is preserved.

### Preserving identity during reordering

```jsx
{tasks.map((task) => (
  <TaskRow key={task.id} task={task} />
))}
```

When tasks are reordered within the same parent, React can preserve the state associated with each keyed component.

### Resetting identity using a key

Keys are not limited to lists.

They can also intentionally reset a component's state.

```jsx
function Editor({ document }) {
  const [draft, setDraft] = useState(document.content);

  return (
    <textarea
      value={draft}
      onChange={(event) => setDraft(event.target.value)}
    />
  );
}
```

```jsx
<Editor
  key={selectedDocument.id}
  document={selectedDocument}
/>
```

Selecting a different document changes the key.

React creates a new editor instance and initializes its state from the selected document.

Without the key, the editor might preserve the draft from the previous document.

### Identity and filtering

Stable keys do not preserve state after a component has been removed from the React tree.

If a filtered list excludes an item, that item's component is unmounted.

When the item becomes visible again, its local state is initialized again.

Store information in a parent component if it must survive filtering or removal from the rendered collection.

---

## 3.11 Adding List Items

Dynamic lists are commonly stored in state.

Adding an item requires creating a new array.

### Example

```jsx
import { useState } from "react";

function TaskList() {
  const [tasks, setTasks] = useState([]);
  const [title, setTitle] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    if (!title.trim()) {
      return;
    }

    const newTask = {
      id: crypto.randomUUID(),
      title: title.trim(),
    };

    setTasks((tasks) => [...tasks, newTask]);
    setTitle("");
  }

  return (
    <section>
      <form onSubmit={handleSubmit}>
        <input
          aria-label="Task title"
          value={title}
          onChange={(event) => setTitle(event.target.value)}
        />

        <button type="submit">Add</button>
      </form>

      <ul>
        {tasks.map((task) => (
          <li key={task.id}>{task.title}</li>
        ))}
      </ul>
    </section>
  );
}
```

Each submitted task receives a stable ID.

The spread operator creates a new array containing existing tasks and the new task.

To insert an item at the beginning:

```jsx
setTasks((tasks) => [newTask, ...tasks]);
```

Existing item identities remain unchanged.

---

## 3.12 Updating List Items

The `map()` method can create a new array while replacing a specific item.

### Updating a task title

```jsx
function handleRename(taskId, newTitle) {
  setTasks((tasks) =>
    tasks.map((task) =>
      task.id === taskId
        ? { ...task, title: newTitle }
        : task
    )
  );
}
```

Only the matching task object is replaced.

The item's ID remains unchanged, preserving its component identity.

### Toggling completion status

```jsx
function handleToggle(taskId) {
  setTasks((tasks) =>
    tasks.map((task) =>
      task.id === taskId
        ? { ...task, completed: !task.completed }
        : task
    )
  );
}
```

Rendering:

```jsx
{tasks.map((task) => (
  <li key={task.id}>
    <label>
      <input
        type="checkbox"
        checked={task.completed}
        onChange={() => handleToggle(task.id)}
      />

      {task.title}
    </label>
  </li>
))}
```

The checkbox is controlled by the task's completion state.

---

## 3.13 Removing List Items

The `filter()` method is commonly used to remove items from state.

```jsx
function handleRemove(taskId) {
  setTasks((tasks) =>
    tasks.filter((task) => task.id !== taskId)
  );
}
```

Rendering:

```jsx
<ul>
  {tasks.map((task) => (
    <li key={task.id}>
      {task.title}

      <button onClick={() => handleRemove(task.id)}>
        Remove
      </button>
    </li>
  ))}
</ul>
```

React removes the component corresponding to the deleted key.

Other keyed components can retain their identities.

### Removing multiple items

```jsx
function handleClearCompleted() {
  setTasks((tasks) =>
    tasks.filter((task) => !task.completed)
  );
}
```

### Removing all items

```jsx
setTasks([]);
```

All list item components are removed from the rendered tree.

---

## 3.14 Conditional Rendering Within Lists

Conditional rendering can be applied independently to each item in a collection.

### Example: Product availability

```jsx
function ProductList({ products }) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          <strong>{product.name}</strong>

          {product.inStock ? (
            <span> — Available</span>
          ) : (
            <span> — Out of stock</span>
          )}

          {product.inStock && <button>Buy</button>}
        </li>
      ))}
    </ul>
  );
}
```

Each product displays content based on its own properties.

### Conditionally applying CSS classes

```jsx
{tasks.map((task) => (
  <li
    key={task.id}
    className={task.completed ? "completed" : "pending"}
  >
    {task.title}
  </li>
))}
```

### Returning null inside map()

```jsx
{products.map((product) => {
  if (!product.inStock) {
    return null;
  }

  return <ProductCard key={product.id} product={product} />;
})}
```

Unavailable products produce no visible output.

When the intention is simply to exclude items, `filter()` followed by `map()` is often clearer.

```jsx
{products
  .filter((product) => product.inStock)
  .map((product) => (
    <ProductCard key={product.id} product={product} />
  ))}
```

### Rendering different component types

```jsx
{messages.map((message) =>
  message.role === "user" ? (
    <UserMessage key={message.id} message={message} />
  ) : (
    <AssistantMessage key={message.id} message={message} />
  )
)}
```

Even with the same key, changing the component type can reset its local state.

---

## 3.15 Sorting and Reordering Lists

Sorting determines the order in which items are rendered.

### Sorting by name

```jsx
const sortedProducts = [...products].sort((a, b) =>
  a.name.localeCompare(b.name)
);
```

### Sorting by price

```jsx
const sortedProducts = [...products].sort(
  (a, b) => a.price - b.price
);
```

The original array is copied because `sort()` mutates the array on which it operates.

Modern JavaScript also provides the non-mutating `toSorted()` method.

```jsx
const sortedProducts = products.toSorted(
  (a, b) => a.price - b.price
);
```

Use it when supported by the target environment.

### Rendering sorted results

```jsx
<ul>
  {sortedProducts.map((product) => (
    <li key={product.id}>
      {product.name}: ₹{product.price}
    </li>
  ))}
</ul>
```

Stable keys allow React to associate each item with its existing identity after sorting.

---

## 3.16 Rendering Lists with Fragments

Sometimes a single list item needs to produce multiple sibling elements without an additional DOM wrapper.

The shorthand fragment syntax cannot receive a key.

Incorrect:

```jsx
{users.map((user) => (
  <>
    <h2>{user.name}</h2>
    <p>{user.email}</p>
  </>
))}
```

Use the explicit `Fragment` component instead.

```jsx
import { Fragment } from "react";

function UserList({ users }) {
  return (
    <section>
      {users.map((user) => (
        <Fragment key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </Fragment>
      ))}
    </section>
  );
}
```

The fragment groups the elements without introducing an extra DOM element.

The key identifies the entire group.

---

## 3.17 Lists with TypeScript

TypeScript provides static type checking for list data and component props.

### Defining an item type

```tsx
type Product = {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
};
```

### Typing list component props

```tsx
type ProductListProps = {
  products: Product[];
};

function ProductList({ products }: ProductListProps) {
  return (
    <ul>
      {products.map((product) => (
        <li key={product.id}>
          {product.name}: ₹{product.price}
        </li>
      ))}
    </ul>
  );
}
```

TypeScript automatically infers the type of `product` inside `map()`.

### Typing list state

```tsx
import { useState } from "react";

const [products, setProducts] = useState<Product[]>([]);
```

An explicit generic type is useful when initializing state with an empty array.

### Typing item callbacks

```tsx
type ProductCardProps = {
  product: Product;
  onRemove: (id: number) => void;
};

function ProductCard({ product, onRemove }: ProductCardProps) {
  return (
    <article>
      <h2>{product.name}</h2>

      <button onClick={() => onRemove(product.id)}>
        Remove
      </button>
    </article>
  );
}
```

### Typing conditional rendering states

```tsx
type Status = "idle" | "loading" | "success" | "error";

type ResultsProps = {
  status: Status;
  products: Product[];
};

function Results({ status, products }: ResultsProps) {
  if (status === "loading") {
    return <p>Loading...</p>;
  }

  if (status === "error") {
    return <p role="alert">Unable to load products.</p>;
  }

  if (status === "idle") {
    return <p>Start searching.</p>;
  }

  return <ProductList products={products} />;
}
```

Union types restrict status values to the supported rendering scenarios.

---

## 3.18 Common Mistakes with Lists and Keys

### Mistake 1: Forgetting to return JSX from map()

Incorrect:

```jsx
items.map((item) => {
  <li key={item.id}>{item.name}</li>;
});
```

Correct:

```jsx
items.map((item) => {
  return <li key={item.id}>{item.name}</li>;
});
```

Alternatively, use an implicit return.

### Mistake 2: Missing keys

Incorrect:

```jsx
items.map((item) => <li>{item.name}</li>);
```

Correct:

```jsx
items.map((item) => <li key={item.id}>{item.name}</li>);
```

### Mistake 3: Using duplicate keys

```jsx
items.map((item) => (
  <Item key={item.category} item={item} />
));
```

Multiple items may belong to the same category.

Use an identifier that uniquely identifies each sibling.

### Mistake 4: Generating keys during rendering

Avoid random values or timestamps generated inside `map()`.

Store stable identifiers in the data itself.

### Mistake 5: Mutating list state

Incorrect:

```jsx
items.push(newItem);
setItems(items);
```

Correct:

```jsx
setItems((items) => [...items, newItem]);
```

### Mistake 6: Using forEach() to generate JSX

Incorrect:

```jsx
{items.forEach((item) => (
  <li key={item.id}>{item.name}</li>
))}
```

`forEach()` returns `undefined`, not an array of transformed values.

Use `map()` instead.

### Mistake 7: Storing filtered lists unnecessarily

Avoid maintaining both the original list and its filtered version as separate state variables when the filtered version can be calculated during rendering.

### Mistake 8: Calling map() on missing data

Incorrect when `products` may be undefined:

```jsx
products.map((product) => <ProductCard product={product} />);
```

Initialize collection state with an empty array or handle missing data explicitly.

```jsx
const [products, setProducts] = useState([]);
```

When receiving optional collection props:

```jsx
function ProductList({ products = [] }) {
  return products.map((product) => (
    <ProductCard key={product.id} product={product} />
  ));
}
```

Default prop values handle `undefined`, not an explicitly supplied `null`.

---

## 3.19 Lists and Keys Best Practices

- Use `map()` to transform collections into JSX.
- Use `filter()` to select items before rendering.
- Use stable data identifiers as keys.
- Ensure keys are unique among siblings.
- Place keys on the elements directly returned by list rendering.
- Avoid index keys for dynamic collections.
- Never generate random keys during rendering.
- Treat arrays and their nested objects as immutable.
- Preserve item IDs when updating existing items.
- Extract complex list items into reusable components.
- Calculate filtered and sorted collections during rendering when appropriate.
- Provide meaningful empty states.
- Use explicit keyed fragments when rendering multiple sibling elements per item.
