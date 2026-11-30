# Conditional Rendering, Lists and Keys

## 1. Conditional Rendering

Conditional rendering displays different UI based on props, state or values calculated during rendering. React uses ordinary JavaScript control flow and expressions rather than a separate conditional language.

### 1.1 `if/else` and early returns

Use statements outside JSX to choose rendering paths. An `else` is unnecessary when the preceding branch returns.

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

Early returns handle missing data and distinct rendering scenarios. JSX braces accept expressions, not statements such as `if`, `for` or `switch`. For example, `<div>{if (active) ...}</div>` is invalid.

### 1.2 Ternary operator

Use `condition ? valueIfTrue : valueIfFalse` for simple two-way choices. Both branches may contain text, JSX or attribute values.

```jsx
function StatusBadge({ isActive }) {
  return (
    <span
      className={isActive ? "active" : "inactive"}
      style={{ color: isActive ? "green" : "red" }}
    >
      {isActive ? "Active" : "Inactive"}
    </span>
  );
}
```

```jsx
{isLoggedIn ? <LogoutButton /> : <LoginButton />}
```

Nested ternaries are valid but become difficult to maintain. Prefer early returns, a switch or an object lookup for complex branches.

### 1.3 Logical AND (`&&`)

Use `condition && <Component />` when content should appear only when a condition is truthy. JavaScript returns the left operand if falsy; otherwise it evaluates and returns the right operand.

```jsx
import { useState } from "react";

function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <section>
      <button onClick={() => setIsVisible(value => !value)}>
        {isVisible ? "Hide" : "Show"}
      </button>
      {isVisible && <p>Welcome to React!</p>}
    </section>
  );
}
```

Use a fragment or parent element for multiple conditional siblings:

```jsx
{isLoggedIn && (
  <>
    <p>Welcome back!</p>
    <button>Logout</button>
  </>
)}
```

**The zero-rendering problem:** `count && <Notification />` returns `0` when count is zero, and React renders that number. Use `count > 0 && <Notification />` instead.

| Falsy value | React output |
|---|---|
| `false`, `null`, `undefined` | Nothing |
| `0` | `0` |
| `NaN` | `NaN` |
| `""` | No visible text |

Use explicit boolean conditions when operands may be non-boolean. Hiding admin controls with `isAdmin && <AdminPanel />` is not authorization; the backend must enforce permissions.

### 1.4 Returning `null`

A component can return `null` to produce no visible DOM output.

```jsx
function Counter({ visible }) {
  const [count, setCount] = useState(0);

  if (!visible) return null;

  return (
    <button onClick={() => setCount(c => c + 1)}>
      Count: {count}
    </button>
  );
}
```

Compare these parent expressions:

```jsx
<Counter visible={visible} />
{visible && <Counter visible={true} />}
```

In the first approach, Counter remains mounted and its own state is preserved while it returns null. Its own effects may continue. In the second, hiding removes Counter from the tree, discards its state and cleans up its effects; showing it again mounts a new instance.

Keep ordinary hooks above conditional returns so their call order remains consistent:

```jsx
function Profile({ user }) {
  const [isEditing, setIsEditing] = useState(false);
  if (!user) return null;
  return <p>{user.name}</p>;
}
```

Calling `useState` after the conditional return would violate the Rules of Hooks if the condition changes.

## 2. Complex Conditional Rendering

### 2.1 Assigning JSX to variables

Compute conditional content before returning JSX to preserve a shared layout without duplicating markup.

```jsx
function Greeting({ isLoggedIn }) {
  let message;
  if (isLoggedIn) {
    message = <h2>Welcome back!</h2>;
  } else {
    message = <h2>Please log in.</h2>;
  }
  return <section><h1>Application</h1>{message}</section>;
}
```

A ternary assignment is also useful: `const content = isAdmin ? <AdminDashboard /> : <UserDashboard />;`.

### 2.2 Switch and object lookup

Use a switch when one value determines several outcomes:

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

An object lookup is convenient for predefined mappings:

```jsx
function OrderStatus({ status }) {
  const messages = {
    pending: "Order pending",
    processing: "Order processing",
    shipped: "Order shipped",
    delivered: "Order delivered",
  };
  return <p>{Object.hasOwn(messages, status) ? messages[status] : "Unknown status"}</p>;
}
```

### 2.3 Combining conditions and fallbacks

```jsx
{isLoggedIn && isAdmin && <AdminPanel />}
{(isAdmin || isModerator) && <ModerationPanel />}
{!isLoggedIn && <LoginForm />}
```

`&&` requires all conditions to be truthy, `||` requires at least one, and `!` reverses truthiness. Extract complex conditions into descriptive variables:

```jsx
const canEdit = isLoggedIn && (isOwner || isAdmin);
return <div>{canEdit && <button>Edit</button>}</div>;
```

Optional chaining avoids accessing properties on missing data; nullish coalescing supplies a fallback only for null or undefined.

```jsx
<p>{user?.name ?? "Guest"}</p>
```

```js
0 || 10; // 10
0 ?? 10; // 0
"" || "Default"; // "Default"
"" ?? "Default"; // ""
```

Use `??` when zero, false or empty strings are valid values.

## 3. Conditional Component Rendering

Conditions can select which component exists in the React tree:

```jsx
function App({ isLoggedIn }) {
  return isLoggedIn ? <Dashboard /> : <LoginForm />;
}
```

For tab navigation, store the selected tab in state and render the corresponding component. Component references can be selected dynamically:

```jsx
const pages = { overview: Overview, settings: Settings, profile: Profile };

function PageContent({ activeTab }) {
  const ActivePage = Object.hasOwn(pages, activeTab)
    ? pages[activeTab]
    : Overview;
  return <ActivePage />;
}

function App() {
  const [activeTab, setActiveTab] = useState("overview");
  return (
    <section>
      <nav>
        <button onClick={() => setActiveTab("overview")}>Overview</button>
        <button onClick={() => setActiveTab("settings")}>Settings</button>
        <button onClick={() => setActiveTab("profile")}>Profile</button>
      </nav>
      <PageContent activeTab={activeTab} />
    </section>
  );
}
```

Here Overview, Settings and Profile are assumed to be defined components. `ActivePage` must start with an uppercase letter so JSX treats it as a component reference rather than an intrinsic element.

### Conditional rendering vs CSS hiding

```jsx
{isVisible && <Profile />}
<div style={{ display: isVisible ? "block" : "none" }}>
  <Profile />
</div>
```

| Conditional removal | CSS hiding |
|---|---|
| Removes component from tree | Keeps component mounted |
| Removes its DOM elements | DOM elements remain |
| Discards local state | Preserves local state |
| Cleans up effects | Effects may continue |

Lift information into an appropriate parent if it must survive unmounting. Choose hiding or removal based on whether the component should remain mounted.

## 4. Application UI States

Data-driven interfaces should distinguish idle, loading, error, empty and successful states. An empty successful response is not necessarily an error.

```jsx
function ProductResults({ status, products, error, onRetry }) {
  if (status === "idle") return <p>Start searching for products.</p>;
  if (status === "loading") return <p role="status">Loading products...</p>;
  if (status === "error") {
    return (
      <section>
        <p role="alert">{error ?? "Unable to load products."}</p>
        <button onClick={onRetry}>Try Again</button>
      </section>
    );
  }
  if (products.length === 0) {
    return <p>No products found. Try changing your filters.</p>;
  }
  return (
    <ul>
      {products.map(product => <li key={product.id}>{product.name}</li>)}
    </ul>
  );
}
```

This assumes products is an array and status is a supported value. Check loading and error before empty results: an initially empty array otherwise displays the empty message while loading. When refreshing previously loaded results, it may be preferable to show loading alongside existing data.

| Technique | Best suited to |
|---|---|
| Early return / `if` | Distinct scenarios, missing data |
| Ternary | Two-way choices |
| `&&` | Optional content |
| `null` | No visible component output |
| JSX variable | Shared layout with varying content |
| Switch / object lookup | Predefined statuses or components |
| `??` | Nullish fallback |

## 5. List Rendering

React renders arrays of elements as children. Instead of manually writing each product, message or task, transform data into JSX using JavaScript array methods.

### 5.1 `map()`

`map()` returns a new array of transformed values without itself mutating the original array.

```js
[1, 2, 3, 4].map(number => number * 2); // [2, 4, 6, 8]
```

```jsx
function Languages() {
  const languages = ["JavaScript", "Python", "Java"];
  return (
    <ul>
      {languages.map(language => <li key={language}>{language}</li>)}
    </ul>
  );
}
```

Language names work as keys here because they are stable and unique. The transformation is data array → array of React elements → rendered list.

Arrow functions support implicit and explicit returns:

```jsx
items.map(item => <li key={item.id}>{item.name}</li>);
items.map(item => {
  return <li key={item.id}>{item.name}</li>;
});
```

Use a block body when calculations are needed:

```jsx
products.map(product => {
  const discountedPrice = product.price * 0.9;
  return <li key={product.id}>{product.name}: ₹{discountedPrice.toFixed(2)}</li>;
});
```

A block body without `return` produces undefined entries. `forEach()` also returns undefined rather than a transformed array; use `map()` to generate JSX.

### 5.2 `filter()` and derived collections

`filter()` returns a new array containing elements that satisfy a condition. Combine it with `map()`:

```jsx
<ul>
  {users.filter(user => user.active).map(user => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>
```

Assign filtered data to a variable when it is also needed for counts or empty states.

```jsx
function SearchableList() {
  const [query, setQuery] = useState("");
  const languages = ["JavaScript", "Python", "Java", "Rust"];
  const filtered = languages.filter(language =>
    language.toLowerCase().includes(query.trim().toLowerCase())
  );

  return (
    <section>
      <input aria-label="Search languages" value={query}
        onChange={event => setQuery(event.target.value)} />
      <p>Results: {filtered.length}</p>
      {filtered.length === 0 ? <p>No matching languages.</p> : (
        <ul>{filtered.map(language => <li key={language}>{language}</li>)}</ul>
      )}
    </section>
  );
}
```

Filtered results are derived from data and query; avoid storing them in independent state unnecessarily.

### 5.3 Objects and reusable components

```jsx
const products = [
  { id: 101, name: "Laptop", price: 55000 },
  { id: 102, name: "Keyboard", price: 1500 },
];

function ProductList({ products }) {
  return (
    <ul>
      {products.map(({ id, name, price }) => (
        <li key={id}>{name} — ₹{price}</li>
      ))}
    </ul>
  );
}
```

Destructuring reduces repetitive property access. Ordinary objects cannot be rendered directly as children (`<li>{product}</li>`); render properties or use `<pre>{JSON.stringify(product, null, 2)}</pre>` for debugging.

Extract complex item markup into reusable components:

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

function ProductCards({ products = [] }) {
  return products.map(product => (
    <ProductCard key={product.id} product={product} />
  ));
}
```

Passing an object is convenient for related properties; individual props make dependencies explicit. Place the key on the component returned by map, not inside ProductCard.

Initialize collection state with `useState([])` or handle missing data before mapping. A default prop `products = []` handles undefined, not explicit null.

### 5.4 Nested lists

Each level of a nested collection needs keys.

```jsx
const categories = [
  { id: "electronics", name: "Electronics", products: [{ id: 1, name: "Laptop" }] },
  { id: "books", name: "Books", products: [{ id: 1, name: "Clean Code" }] },
];

function Category({ category }) {
  return (
    <section>
      <h2>{category.name}</h2>
      <ul>
        {category.products.map(product => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </section>
  );
}

function CategoryList({ categories }) {
  return categories.map(category => (
    <Category key={category.id} category={category} />
  ));
}
```

Product IDs can repeat across categories because keys need to be unique only among siblings. Extract nested components to keep rendering logic manageable.

## 6. Keys and Reconciliation

A key is a special React attribute identifying an element among siblings. During reconciliation, keys help React match elements across renders, recognize additions, removals and moves, and preserve existing component identities when appropriate.

| Previous list | Updated list |
|---|---|
| 101: Laptop | 103: Mouse |
| 102: Keyboard | 101: Laptop |
| 103: Mouse | 104: Monitor |

React can identify Mouse and Laptop as moved, Keyboard as removed and Monitor as added. Keys do not automatically prevent re-rendering.

### 6.1 Choosing keys

Keys must be **unique among siblings** and **stable for the same item across renders**.

| Key source | Guidance |
|---|---|
| Database ID | Preferred when available |
| Locally generated ID | Generate once when creating the item |
| Composite key | Use stable fields whose combination is unique and unambiguous |
| Name/category | Avoid if mutable or duplicated |
| Array index | Only suitable for stable positional identities |
| Random number, UUID or timestamp generated during render | Avoid; changing keys cause remounts |

```jsx
<UserCard key={user.id} user={user} />
<Enrollment key={`${enrollment.studentId}:${enrollment.courseId}`} enrollment={enrollment} />
```

Store generated identifiers in item data, rather than generating them inside map. Missing or duplicate keys undermine reliable matching and can produce React warnings.

### 6.2 Key placement and props

The key belongs on the element directly returned by list rendering. It is not an ordinary HTML attribute or a prop available as `props.key`. Pass the identifier separately if needed:

```jsx
function ProductCard({ productId, name }) {
  return <p>{productId}: {name}</p>;
}

// Inside the parent's list:
products.map(product => (
  <ProductCard key={product.id} productId={product.id} name={product.name} />
));
```

## 7. Keys and Component Identity

Component type, position and keys determine whether React preserves state in the rendered tree.

### 7.1 Problems with index keys

An index identifies a position, not an item. After removing the first item, subsequent items receive different index keys:

| Index key | Before | After removing Laptop |
|---|---|---|
| 0 | Laptop | Keyboard |
| 1 | Keyboard | Mouse |
| 2 | Mouse | — |

React may reuse the previous component state for a different item, causing incorrect inputs, focus or animations.

```jsx
function TaskRow({ task }) {
  const [note, setNote] = useState("");
  return (
    <li>
      <span>{task.title}</span>
      <input aria-label={`Note for ${task.title}`} value={note}
        onChange={event => setNote(event.target.value)} />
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
      <button onClick={() => setTasks(tasks => tasks.slice(1))}>Remove First Task</button>
      <ul>{tasks.map((task, index) => <TaskRow key={index} task={task} />)}</ul>
    </>
  );
}
```

Enter a note for the first task and remove it. The note can appear beside the next task. Replace the mapping with:

```jsx
{tasks.map(task => <TaskRow key={task.id} task={task} />)}
```

Stable keys preserve the identity of remaining items, including when reordered within the same parent. Index keys can be reasonable for truly static collections with no insertion, removal, filtering or reordering, where positions represent stable identities.

### 7.2 Resetting state with keys

Keys also work outside lists. Changing a key intentionally resets component identity:

```jsx
function Editor({ document }) {
  const [draft, setDraft] = useState(document.content);
  return <textarea value={draft} onChange={event => setDraft(event.target.value)} />;
}

// In the parent:
<Editor key={selectedDocument.id} document={selectedDocument} />
```

Selecting a different document creates a new editor and initializes its draft from the selected document. Without the key, the old draft may persist. Changing component type can also reset state even with the same key.

### 7.3 Filtering and state preservation

Stable keys do not preserve state after an item is removed from the tree. Filtering out an item unmounts its component; showing it again initializes local state anew. Store information in a parent if it must survive filtering or removal.

## 8. Dynamic List Operations

Treat arrays and nested objects in state as immutable. Use functional updates when the new list depends on the previous list. Preserve IDs when updating existing items.

```jsx
function TaskList() {
  const [tasks, setTasks] = useState([]);
  const [title, setTitle] = useState("");

  function handleSubmit(event) {
    event.preventDefault();
    if (!title.trim()) return;
    const newTask = { id: crypto.randomUUID(), title: title.trim(), completed: false };
    setTasks(tasks => [...tasks, newTask]);
    setTitle("");
  }

  function handleRename(taskId, newTitle) {
    setTasks(tasks => tasks.map(task =>
      task.id === taskId ? { ...task, title: newTitle } : task
    ));
  }

  function handleToggle(taskId) {
    setTasks(tasks => tasks.map(task =>
      task.id === taskId ? { ...task, completed: !task.completed } : task
    ));
  }

  function handleRemove(taskId) {
    setTasks(tasks => tasks.filter(task => task.id !== taskId));
  }

  return (
    <section>
      <form onSubmit={handleSubmit}>
        <input aria-label="Task title" value={title}
          onChange={event => setTitle(event.target.value)} />
        <button type="submit">Add</button>
      </form>
      <ul>
        {tasks.map(task => (
          <li key={task.id} className={task.completed ? "completed" : "pending"}>
            <label>
              <input type="checkbox" checked={task.completed}
                onChange={() => handleToggle(task.id)} />
              {task.title}
            </label>
            <input aria-label={`Rename ${task.title}`} value={task.title}
              onChange={event => handleRename(task.id, event.target.value)} />
            <button onClick={() => handleRemove(task.id)}>Remove</button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

| Operation | Immutable update expression |
|---|---|
| Append | `setTasks(tasks => [...tasks, newTask])` |
| Prepend | `setTasks(tasks => [newTask, ...tasks])` |
| Rename/toggle | `map()` with a new object for the matching ID |
| Remove one | `filter(task => task.id !== taskId)` |
| Clear completed | `setTasks(tasks => tasks.filter(task => !task.completed))` |
| Clear all | `setTasks([])` |

Generate the ID once when creating the task, outside the state updater. Updating a task replaces only the matching object and preserves its ID. Removing a task unmounts the matching keyed component while other keyed components can retain identity. Avoid `tasks.push(newTask); setTasks(tasks);`, which mutates state and reuses the same array reference.

### 8.1 Sorting and reordering

`sort()` mutates its array, so copy state before sorting:

```js
const byName = [...products].sort((a, b) => a.name.localeCompare(b.name));
const byPrice = [...products].sort((a, b) => a.price - b.price);
```

Modern JavaScript offers non-mutating `toSorted()` where supported:

```js
const sortedProducts = products.toSorted((a, b) => a.price - b.price);
```

Render the sorted collection using stable item IDs. Derive sorted collections during rendering when appropriate rather than storing redundant state.

## 9. Conditional Rendering Within Lists

Each item can render different content, attributes or components based on its own data.

```jsx
<ul>
  {products.map(product => (
    <li key={product.id} className={product.inStock ? "available" : "unavailable"}>
      <strong>{product.name}</strong>
      <span>{product.inStock ? " — Available" : " — Out of stock"}</span>
      {product.inStock && <button>Buy</button>}
    </li>
  ))}
</ul>
```

Returning null from a map callback excludes visible output for that item:

```jsx
{products.map(product => {
  if (!product.inStock) return null;
  return <ProductCard key={product.id} product={product} />;
})}
```

When simply excluding items, filter followed by map is often clearer:

```jsx
{products.filter(product => product.inStock).map(product => (
  <ProductCard key={product.id} product={product} />
))}
```

Different component types can be selected for each item:

```jsx
{messages.map(message => message.role === "user" ? (
  <UserMessage key={message.id} message={message} />
) : (
  <AssistantMessage key={message.id} message={message} />
))}
```

Changing the type can reset local state despite an unchanged key.

## 10. Lists with Fragments

When one item produces multiple siblings without an extra DOM wrapper, use an explicit keyed Fragment. Shorthand `<>...</>` cannot receive a key.

```jsx
import { Fragment } from "react";

function UserList({ users }) {
  return (
    <section>
      {users.map(user => (
        <Fragment key={user.id}>
          <h2>{user.name}</h2>
          <p>{user.email}</p>
        </Fragment>
      ))}
    </section>
  );
}
```

The key identifies the entire group without introducing another DOM element.

## 11. Lists with TypeScript

Type item data, component props, list state and callbacks. TypeScript infers the item type inside map from the array type.

```tsx
import { useState } from "react";

type Product = {
  id: number;
  name: string;
  price: number;
  inStock: boolean;
};

type ProductCardProps = {
  product: Product;
  onRemove: (id: number) => void;
};

function ProductCard({ product, onRemove }: ProductCardProps) {
  return (
    <article>
      <h2>{product.name}</h2>
      <p>₹{product.price}</p>
      <button onClick={() => onRemove(product.id)}>Remove</button>
    </article>
  );
}

type ProductListProps = {
  products: Product[];
  onRemove: (id: number) => void;
};

function ProductList({ products, onRemove }: ProductListProps) {
  return products.map(product => (
    <ProductCard key={product.id} product={product} onRemove={onRemove} />
  ));
}

function App() {
  const [products, setProducts] = useState<Product[]>([]);
  return <ProductList products={products}
    onRemove={id => setProducts(items => items.filter(item => item.id !== id))} />;
}
```

An explicit generic is useful when initializing list state with an empty array.

### Typing conditional statuses

Union types restrict status values to supported scenarios.

```tsx
type Status = "idle" | "loading" | "success" | "error";
type ResultsProps = ProductListProps & { status: Status };

function Results({ status, products, onRemove }: ResultsProps) {
  if (status === "idle") return <p>Start searching.</p>;
  if (status === "loading") return <p role="status">Loading...</p>;
  if (status === "error") return <p role="alert">Unable to load products.</p>;
  if (products.length === 0) return <p>No products found.</p>;
  return <ProductList products={products} onRemove={onRemove} />;
}
```