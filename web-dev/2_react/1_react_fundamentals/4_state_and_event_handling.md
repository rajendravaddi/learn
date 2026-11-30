# State and Event Handling

# 1. Introduction

In the previous files, we learned how JSX describes user interfaces, how components organize applications, and how props allow components to receive external data.

However, displaying static data is not sufficient for most applications.

Modern applications need to respond to user interactions and changing information.

Examples include:

- Updating a counter when a button is clicked.
- Showing or hiding a navigation menu.
- Capturing user input in a form.
- Adding and removing items from a shopping cart.
- Tracking selected products.
- Displaying validation messages.
- Updating a search query.

React provides two fundamental mechanisms for implementing interactive behavior:

- **State:** Allows components to remember information between renders.
- **Event handling:** Allows components to respond to user interactions.

Consider the following example:

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount(count + 1);
  }

  return (
    <section>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>
        Increment
      </button>
    </section>
  );
}
```

When the user clicks the button:

1. React invokes the event handler.
2. The event handler requests a state update.
3. React renders the component using the updated state.
4. React commits the necessary changes to the DOM.

This interaction cycle forms the foundation of interactive React applications.

---

# 2. State

## 2.1 What is State?

State is information that a React component remembers between renders.

Unlike ordinary local variables, state is managed by React.

When state changes, React can render the component again to reflect the updated information.

Common examples of component state include:

- Counter values.
- Form input values.
- Selected items.
- Shopping cart contents.
- Modal visibility.
- Loading status.
- Error messages.
- Search queries.
- Active navigation tabs.

### Basic example

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
```

Initial output:

```text
Count: 0
[Increment]
```

After clicking the button:

```text
Count: 1
[Increment]
```

The `count` variable represents the current state value.

The `setCount` function requests an update to that state.

React preserves the state between renders and updates the interface when necessary.

### State belongs to a component instance

Consider rendering the same component twice.

```jsx
function App() {
  return (
    <>
      <Counter />
      <Counter />
    </>
  );
}
```

Each counter maintains its own independent state because each occupies a separate position in the React tree.

Updating the first counter does not automatically update the second counter.

---

## 2.2 State vs Regular Variables

A common beginner mistake is using regular JavaScript variables to store information that should update the UI.

### Using a regular variable

```jsx
function Counter() {
  let count = 0;

  function handleIncrement() {
    count += 1;
    console.log(count);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>
        Increment
      </button>
    </div>
  );
}
```

Clicking the button changes the local variable and logs the updated value.

However, the displayed count does not update automatically.

There are two problems:

1. Updating a regular variable does not notify React that rendering is required.
2. Local variables are recreated whenever the component function executes again.

### Using state

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount(count + 1);
  }

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={handleIncrement}>
        Increment
      </button>
    </div>
  );
}
```

React remembers the state value and schedules rendering when it changes.

| Regular variables | State |
|---|---|
| Managed by JavaScript | Managed by React |
| Local variables are recreated during rendering | Preserved between renders |
| Changes do not request rendering | Updates can request rendering |
| Suitable for temporary calculations | Suitable for changing UI information |
| Updated using assignment | Updated using state setter functions |

### When should regular variables be used?

Regular variables are appropriate for values that can be calculated during rendering.

```jsx
function ProductPrice({ price, quantity }) {
  const total = price * quantity;

  return <p>Total: ₹{total}</p>;
}
```

The total does not need independent state because it can be calculated from existing inputs.

---

## 2.3 State vs Props

Both state and props influence a component's rendered output.

However, they have different ownership and update mechanisms.

Props are external inputs received from another component.

State is information managed by React on behalf of a component.

### Example using both state and props

```jsx
import { useState } from "react";

function Counter({ title }) {
  const [count, setCount] = useState(0);

  return (
    <section>
      <h2>{title}</h2>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </section>
  );
}

function App() {
  return <Counter title="Product Counter" />;
}
```

Here:

- `title` is a prop supplied by `App`.
- `count` is state owned by `Counter`.
- `setCount` requests updates to the counter state.

| Props | State |
|---|---|
| Received from a parent | Managed by the component |
| Read-only inputs | Updated using setter functions |
| Configure a component externally | Store changing component information |
| Changes originate from the owner supplying them | Changes originate from state updates |
| Can contain any JavaScript value | Can contain any JavaScript value |

A component can pass its state to another component through props.

```jsx
function CountDisplay({ count }) {
  return <p>Count: {count}</p>;
}

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <>
      <CountDisplay count={count} />
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </>
  );
}
```

The same value is state from the parent's perspective and a prop from the child's perspective.

---

## 2.4 Introduction to Hooks

Hooks are React functions that allow components to use React features such as state, context, refs, and synchronization with external systems.

Hooks were introduced in React 16.8.

Before hooks, class components were the primary way to manage local component state.

Modern React applications generally use function components with hooks.

### Common React hooks

| Hook | Purpose |
|---|---|
| `useState` | Manage component state |
| `useEffect` | Synchronize with external systems |
| `useContext` | Read context values |
| `useRef` | Store persistent mutable values or reference DOM elements |
| `useReducer` | Manage state using reducer functions |
| `useMemo` | Cache calculated values |
| `useCallback` | Cache function references |
| `useId` | Generate IDs for accessibility relationships |

This file focuses primarily on `useState`.

### Rules of Hooks

#### Rule 1: Call hooks at the top level

Do not call ordinary hooks inside conditions, loops, nested functions, or after conditional early returns.

Incorrect:

```jsx
function App({ enabled }) {
  if (enabled) {
    const [count, setCount] = useState(0);
  }

  return <h1>Application</h1>;
}
```

Correct:

```jsx
function App({ enabled }) {
  const [count, setCount] = useState(0);

  if (!enabled) {
    return null;
  }

  return <p>{count}</p>;
}
```

React relies on a consistent hook call order between renders.

The React `use` API has different rules, but those exceptions do not apply to `useState`.

#### Rule 2: Call hooks from React functions

Hooks should be called from:

- React function components.
- Custom hooks.

Do not call hooks from ordinary utility functions or event handlers.

Incorrect:

```jsx
function calculateTotal() {
  const [total, setTotal] = useState(0);
  return total;
}
```

Correct:

```jsx
function ProductDetails() {
  const [quantity, setQuantity] = useState(1);

  return <p>Quantity: {quantity}</p>;
}
```

Custom hooks conventionally begin with `use`, such as `useCounter` or `useOnlineStatus`.

---

## 2.5 The `useState` Hook

The `useState` hook allows a function component to declare and manage local state.

### Syntax

```jsx
import { useState } from "react";

const [state, setState] = useState(initialState);
```

The hook returns an array containing two values:

1. The current state value.
2. A setter function that requests an update.

Array destructuring is used to assign these values to variables.

### Without destructuring

```jsx
const result = useState(0);

const count = result[0];
const setCount = result[1];
```

### With destructuring

```jsx
const [count, setCount] = useState(0);
```

The second approach is the standard convention.

### 2.5.1 Numeric state

```jsx
const [count, setCount] = useState(0);
```

### 2.5.2 String state

```jsx
const [username, setUsername] = useState("");
```

### 2.5.3 Boolean state

```jsx
const [isOpen, setIsOpen] = useState(false);
```

### 2.5.4 Array state

```jsx
const [items, setItems] = useState([]);
```

### 2.5.5 Object state

```jsx
const [user, setUser] = useState({
  name: "",
  email: "",
});
```

### 2.5.6 Nullable state

```jsx
const [selectedProduct, setSelectedProduct] = useState(null);
```

The initial value can represent the absence of a selected item.

### 2.5.7 Lazy state initialization

When calculating the initial state requires expensive work, pass an initializer function.

```jsx
function createInitialItems() {
  return Array.from({ length: 1000 }, (_, index) => ({
    id: index + 1,
    name: `Item ${index + 1}`,
  }));
}

function App() {
  const [items, setItems] = useState(createInitialItems);

  return <p>Total items: {items.length}</p>;
}
```

Compare:

```jsx
useState(createInitialItems());
```

```jsx
useState(createInitialItems);
```

The first expression executes `createInitialItems()` whenever the component function runs, even though React ignores the initial state argument after initialization.

The second passes an initializer function that React calls when initializing the state.

Initializer functions should be pure.

In development Strict Mode, React may invoke an initializer twice to detect accidental impurities.

### 2.5.8 State naming conventions

Use meaningful names and corresponding setter names.

```jsx
const [count, setCount] = useState(0);
const [username, setUsername] = useState("");
const [isLoading, setIsLoading] = useState(false);
const [products, setProducts] = useState([]);
```

Avoid generic names such as `value1`, `data2`, and `setSomething` when more descriptive names are available.

---

## 2.6 Reading and Updating State

State is read like an ordinary JavaScript value.

However, updates must be requested using the setter function.

### Basic counter

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <section>
      <p>Count: {count}</p>

      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>

      <button onClick={() => setCount(count - 1)}>
        Decrement
      </button>

      <button onClick={() => setCount(0)}>
        Reset
      </button>
    </section>
  );
}
```

The setter can receive a replacement value.

```jsx
setCount(10);
```

It can also receive a function that calculates the next value.

```jsx
setCount((previousCount) => previousCount + 1);
```

### Boolean state example

```jsx
function ToggleMessage() {
  const [isVisible, setIsVisible] = useState(false);

  return (
    <section>
      <button onClick={() => setIsVisible((value) => !value)}>
        {isVisible ? "Hide" : "Show"}
      </button>

      {isVisible && <p>Hello React!</p>}
    </section>
  );
}
```

### State updates are not direct assignments

Incorrect:

```jsx
count = count + 1;
```

Correct:

```jsx
setCount(count + 1);
```

The setter requests a new render with the updated state.

It does not modify the state variable belonging to the currently executing render.

### Updating state to the same value

React compares the next state with the current state using `Object.is()`.

```jsx
const [count, setCount] = useState(0);

setCount(0);
```

When the values are identical, React can skip unnecessary rendering work.

For objects and arrays, this comparison uses reference identity rather than a deep comparison of their contents.

---

## 2.7 Functional State Updates

Functional state updates are used when the next state depends on the previous state.

### Direct update

```jsx
setCount(count + 1);
```

### Functional update

```jsx
setCount((previousCount) => previousCount + 1);
```

The function passed to the setter is called an updater function.

React supplies the pending state value to that function.

### Example: Incrementing multiple times

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleIncrementThree() {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
  }

  return (
    <button onClick={handleIncrementThree}>
      Count: {count}
    </button>
  );
}
```

Starting from `0`, clicking the button produces `1`, not `3`.

Each expression uses the same `count` snapshot.

Correct implementation:

```jsx
function handleIncrementThree() {
  setCount((count) => count + 1);
  setCount((count) => count + 1);
  setCount((count) => count + 1);
}
```

React processes the updater functions in order.

| Queued update | Pending value | Result |
|---|---:|---:|
| First updater | 0 | 1 |
| Second updater | 1 | 2 |
| Third updater | 2 | 3 |

### Common functional updates

```jsx
setCount((count) => count + 1);

setIsOpen((isOpen) => !isOpen);

setItems((items) => [...items, newItem]);

setUser((user) => ({
  ...user,
  name: "Alex",
}));
```

Updater functions must be pure.

Do not perform network requests, modify external variables, or generate side effects inside them.

React may invoke updater functions more than once in development Strict Mode.

---

## 2.8 State as a Snapshot

State behaves like a snapshot associated with a particular render.

When React calls a component, it provides the state values for that render.

Event handlers created during that render capture those values.

### Example

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    console.log("Before:", count);

    setCount(count + 1);

    console.log("After:", count);
  }

  return (
    <button onClick={handleClick}>
      Count: {count}
    </button>
  );
}
```

On the first click:

```text
Before: 0
After: 0
```

After React renders again, the button displays:

```text
Count: 1
```

The setter does not change the `count` variable captured by the current event handler.

Instead, it requests a future render with a different state value.

### Rendering cycle

```text
Render 1
count = 0
   |
   v
Event handler captures count = 0
   |
   v
setCount(1)
   |
   v
Render 2
count = 1
   |
   v
New event handler captures count = 1
```

### State snapshots in asynchronous callbacks

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);

    setTimeout(() => {
      console.log(count);
    }, 2000);
  }

  return (
    <button onClick={handleClick}>
      Count: {count}
    </button>
  );
}
```

If the initial count is `0`, the callback logs `0` after two seconds.

The callback captures the state snapshot from the render in which it was created.

This behavior is related to JavaScript closures.

### Working with the next value immediately

If the next value is needed within the same event handler, calculate it explicitly.

```jsx
function handleClick() {
  const nextCount = count + 1;

  setCount(nextCount);

  console.log("Next count:", nextCount);
}
```

### State setters are not promises

Incorrect:

```jsx
await setCount(count + 1);
console.log(count);
```

The state setter does not return a promise that resolves when rendering completes.

Using `await` does not update the captured state snapshot.

---

## 2.9 State Update Batching

Batching is the process of grouping multiple state updates into fewer renders.

React uses batching to avoid unnecessary intermediate renders.

### Example

```jsx
function App() {
  const [count, setCount] = useState(0);
  const [isActive, setIsActive] = useState(false);

  function handleClick() {
    setCount((count) => count + 1);
    setIsActive((isActive) => !isActive);
  }

  return (
    <section>
      <p>Count: {count}</p>
      <p>Status: {isActive ? "Active" : "Inactive"}</p>

      <button onClick={handleClick}>
        Update
      </button>
    </section>
  );
}
```

React can process both updates together and render the resulting state without displaying an intermediate state.

### Automatic batching

React 18 introduced automatic batching for modern roots created using `createRoot()`.

Batching can apply to updates originating from:

- React event handlers.
- Promise callbacks.
- Timer callbacks.
- Native event handlers.

Example:

```jsx
setTimeout(() => {
  setCount((count) => count + 1);
  setIsActive((isActive) => !isActive);
}, 1000);
```

Modern React can batch these updates even though they occur inside a timer callback.

React does not generally batch separate intentional user events, such as two separate button clicks, into one event.

### Mixing replacement and functional updates

Assume the current count is `0`.

```jsx
setCount(count + 5);
setCount((count) => count + 1);
```

React queues a replacement with `5`, followed by an updater that adds `1`.

Final state:

```text
6
```

Another example:

```jsx
setCount(count + 5);
setCount((count) => count + 1);
setCount(42);
```

Final state:

```text
42
```

The last replacement overrides the previously calculated pending value.

### Forcing synchronous updates

React DOM provides `flushSync()` for rare situations that require immediate DOM synchronization.

```jsx
import { flushSync } from "react-dom";

flushSync(() => {
  setIsOpen(true);
});
```

This is generally unnecessary for normal application logic and can negatively affect performance.

Prefer React's default update scheduling and batching behavior.

---

## 2.10 Updating Objects in State

Objects are commonly used to represent related state values.

Examples include user profiles, form data, settings, and selected products.

### Initial object state

```jsx
const [user, setUser] = useState({
  name: "Alex",
  email: "alex@example.com",
  age: 23,
});
```

### 2.10.1 Incorrect object mutation

```jsx
user.name = "Sam";
setUser(user);
```

This modifies the existing object and passes the same reference back to React.

React may skip rendering because the reference has not changed.

It also modifies an object belonging to an earlier state snapshot.

### 2.10.2 Updating with object spread

```jsx
setUser({
  ...user,
  name: "Sam",
});
```

The spread operator copies the existing properties into a new object.

The `name` property is then replaced.

Functional update version:

```jsx
setUser((previousUser) => ({
  ...previousUser,
  name: "Sam",
}));
```

### 2.10.3 Updating multiple properties

```jsx
setUser((user) => ({
  ...user,
  name: "Sam",
  age: 25,
}));
```

### 2.10.4 Object state is replaced, not merged

Unlike the traditional class component `setState()` behavior, a `useState` setter does not automatically merge objects.

```jsx
setUser({ name: "Sam" });
```

The next state contains only the `name` property.

Other properties are removed.

To preserve them:

```jsx
setUser((user) => ({
  ...user,
  name: "Sam",
}));
```

### 2.10.5 Updating nested objects

```jsx
const [user, setUser] = useState({
  name: "Alex",
  address: {
    city: "Bengaluru",
    country: "India",
  },
});
```

Update the city without mutating the existing object.

```jsx
setUser((user) => ({
  ...user,
  address: {
    ...user.address,
    city: "Hyderabad",
  },
}));
```

Object spread performs a shallow copy.

Each object along the modified path must be copied separately.

### 2.10.6 Dynamic property names

Dynamic property names are useful when updating multiple form fields.

```jsx
function ProfileForm() {
  const [user, setUser] = useState({
    name: "",
    email: "",
  });

  function handleChange(event) {
    const { name, value } = event.target;

    setUser((user) => ({
      ...user,
      [name]: value,
    }));
  }

  return (
    <>
      <input
        name="name"
        value={user.name}
        onChange={handleChange}
        placeholder="Name"
      />

      <input
        name="email"
        value={user.email}
        onChange={handleChange}
        placeholder="Email"
      />
    </>
  );
}
```

The computed property syntax `[name]` updates the property corresponding to the input's name.

---

## 2.11 Updating Arrays in State

Arrays are commonly used for collections such as products, tasks, messages, and notifications.

Arrays stored in state should be treated as immutable.

### Initial state

```jsx
const [tasks, setTasks] = useState([
  { id: 1, title: "Learn JSX", completed: true },
  { id: 2, title: "Learn State", completed: false },
]);
```

### Common array operations

| Operation | Avoid mutating methods | Prefer |
|---|---|---|
| Adding | `push()`, `unshift()` | Spread, `concat()` |
| Removing | `pop()`, `shift()`, `splice()` | `filter()`, `slice()` |
| Replacing | Index assignment, `splice()` | `map()` |
| Sorting | `sort()` on existing state | `toSorted()` or copy then sort |
| Reversing | `reverse()` on existing state | `toReversed()` or copy then reverse |

### 2.11.1 Adding an item

Incorrect:

```jsx
tasks.push(newTask);
setTasks(tasks);
```

Correct:

```jsx
setTasks((tasks) => [...tasks, newTask]);
```

To add an item at the beginning:

```jsx
setTasks((tasks) => [newTask, ...tasks]);
```

### 2.11.2 Removing an item

```jsx
function removeTask(taskId) {
  setTasks((tasks) =>
    tasks.filter((task) => task.id !== taskId)
  );
}
```

The `filter()` method creates a new array containing the remaining items.

### 2.11.3 Updating an item

```jsx
function updateTask(taskId, newTitle) {
  setTasks((tasks) =>
    tasks.map((task) =>
      task.id === taskId
        ? { ...task, title: newTitle }
        : task
    )
  );
}
```

The matching object is replaced with a new object.

Unchanged objects can retain their existing references.

### 2.11.4 Toggling a boolean property

```jsx
function toggleTask(taskId) {
  setTasks((tasks) =>
    tasks.map((task) =>
      task.id === taskId
        ? { ...task, completed: !task.completed }
        : task
    )
  );
}
```

### 2.11.5 Sorting an array

```jsx
function sortTasks() {
  setTasks((tasks) =>
    [...tasks].sort((a, b) =>
      a.title.localeCompare(b.title)
    )
  );
}
```

The array is copied before calling the mutating `sort()` method.

### 2.11.6 Inserting at a specific position

```jsx
function insertTask(index, newTask) {
  setTasks((tasks) => [
    ...tasks.slice(0, index),
    newTask,
    ...tasks.slice(index),
  ]);
}
```

### 2.11.7 Clearing an array

```jsx
setTasks([]);
```

### 2.11.8 Copying arrays containing objects

A shallow array copy does not copy its nested objects.

Incorrect:

```jsx
const nextTasks = [...tasks];
nextTasks[0].completed = true;

setTasks(nextTasks);
```

The first task object is still shared with the original array.

Correct:

```jsx
setTasks((tasks) =>
  tasks.map((task, index) =>
    index === 0
      ? { ...task, completed: true }
      : task
  )
);
```

Copy both the array and any object that needs modification.

---

## 2.12 Multiple State Variables

A component can declare multiple independent state variables.

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState(null);

  return (
    <section>
      <input
        type="email"
        value={email}
        onChange={(event) => setEmail(event.target.value)}
      />

      <input
        type="password"
        value={password}
        onChange={(event) => setPassword(event.target.value)}
      />

      {error && <p>{error}</p>}

      <button disabled={isLoading}>
        {isLoading ? "Loading..." : "Login"}
      </button>
    </section>
  );
}
```

Each state variable represents a separate piece of information.

### Grouping related state

When multiple values describe the same entity or are frequently updated together, an object can be useful.

```jsx
const [form, setForm] = useState({
  email: "",
  password: "",
});
```

Independent information can remain separate.

```jsx
const [isLoading, setIsLoading] = useState(false);
const [error, setError] = useState(null);
```

### Avoid contradictory state

Consider:

```jsx
const [isLoading, setIsLoading] = useState(false);
const [isSuccess, setIsSuccess] = useState(false);
const [isError, setIsError] = useState(false);
```

These values could accidentally represent contradictory conditions.

For an operation with mutually exclusive statuses, use a single state variable.

```jsx
const [status, setStatus] = useState("idle");
```

Possible values:

```text
idle
loading
success
error
```

Derive the corresponding booleans.

```jsx
const isLoading = status === "loading";
const isSuccess = status === "success";
const isError = status === "error";
```

This structure prevents multiple incompatible statuses from being active simultaneously.

---

## 2.13 State Immutability

Immutability means treating existing state values as read-only and creating new values when changes are required.

React does not require every JavaScript object to be physically frozen.

Instead, components must follow immutable update practices.

### Reference identity

```javascript
const first = { name: "Alex" };
const second = first;

console.log(Object.is(first, second)); // true
```

Both variables reference the same object.

```javascript
const third = { ...first };

console.log(Object.is(first, third)); // false
```

The third variable references a new object.

React uses reference identity when comparing object and array state values.

### Mutation vs immutable update

```javascript
// Mutation
user.name = "Sam";
```

```javascript
// Immutable update
const updatedUser = {
  ...user,
  name: "Sam",
};
```

### Why immutability matters

- Preserves earlier state snapshots.
- Makes changes easier to reason about.
- Prevents unintended modifications to shared data.
- Supports React's state comparison mechanisms.
- Helps optimization techniques based on reference identity.
- Makes debugging and features such as undo easier to implement.

### Local mutation is allowed

Creating a new object and then modifying that new object is acceptable.

```jsx
setUser((user) => {
  const nextUser = { ...user };

  nextUser.name = "Sam";

  return nextUser;
});
```

The important distinction is whether an existing state object is modified.

For complex nested structures, libraries such as Immer can simplify immutable updates, but they are not required for basic React state management.

---

## 2.14 Lifting State Up

Lifting state up means moving shared state to the closest common ancestor of the components that need it.

This allows multiple components to remain synchronized.

### Problem: Independent state

```jsx
function CounterDisplay() {
  const [count, setCount] = useState(0);

  return <p>Count: {count}</p>;
}

function CounterButton() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Increment
    </button>
  );
}
```

Both components maintain separate state.

Updating the button's state does not update the display.

### Solution: Move state to the parent

```jsx
import { useState } from "react";

function CounterDisplay({ count }) {
  return <p>Count: {count}</p>;
}

function CounterButton({ onIncrement }) {
  return (
    <button onClick={onIncrement}>
      Increment
    </button>
  );
}

function App() {
  const [count, setCount] = useState(0);

  function handleIncrement() {
    setCount((count) => count + 1);
  }

  return (
    <>
      <CounterDisplay count={count} />
      <CounterButton onIncrement={handleIncrement} />
    </>
  );
}
```

Data flow:

```text
              App
           count = 0
          /         \
         v           v
CounterDisplay   CounterButton
    count         onIncrement
                       |
                       v
              Updates parent state
```

The parent becomes the single source of truth.

### Example: Synchronized inputs

```jsx
function TextInput({ label, value, onChange }) {
  return (
    <label>
      {label}
      <input
        value={value}
        onChange={(event) => onChange(event.target.value)}
      />
    </label>
  );
}

function App() {
  const [text, setText] = useState("");

  return (
    <>
      <TextInput
        label="First input"
        value={text}
        onChange={setText}
      />

      <TextInput
        label="Second input"
        value={text}
        onChange={setText}
      />
    </>
  );
}
```

Both inputs display the same state value.

Typing into either input updates the shared state and synchronizes both inputs.

### Controlled vs uncontrolled components

At the component design level:

- A controlled component receives important information through props.
- An uncontrolled component manages that information using its own local state.

A component can contain a mixture of controlled and uncontrolled behavior.

Lifting state up commonly involves converting previously local state into parent-controlled props.

---

## 2.15 Derived State

Derived values are values that can be calculated from existing props or state.

They generally do not need separate state variables.

### Incorrect: Redundant state

```jsx
const [price, setPrice] = useState(500);
const [quantity, setQuantity] = useState(2);
const [total, setTotal] = useState(1000);
```

The total must be manually synchronized whenever price or quantity changes.

This introduces unnecessary complexity.

### Correct: Calculate during rendering

```jsx
const [price, setPrice] = useState(500);
const [quantity, setQuantity] = useState(2);

const total = price * quantity;
```

The total automatically reflects the current price and quantity during each render.

### Example: Full name

```jsx
function ProfileForm() {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");

  const fullName = `${firstName} ${lastName}`.trim();

  return (
    <>
      <input
        value={firstName}
        onChange={(event) => setFirstName(event.target.value)}
      />

      <input
        value={lastName}
        onChange={(event) => setLastName(event.target.value)}
      />

      <p>Full Name: {fullName}</p>
    </>
  );
}
```

### Example: Filtered products

```jsx
function ProductList({ products }) {
  const [query, setQuery] = useState("");

  const filteredProducts = products.filter((product) =>
    product.name.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <>
      <input
        value={query}
        onChange={(event) => setQuery(event.target.value)}
      />

      <p>Matching products: {filteredProducts.length}</p>
    </>
  );
}
```

The filtered array is derived from the products and search query.

It does not require independent state.

### Avoid copying props into state unnecessarily

```jsx
function Greeting({ name }) {
  const [displayName, setDisplayName] = useState(name);

  return <h1>{displayName}</h1>;
}
```

The state is initialized from `name`, but subsequent prop changes do not automatically update it.

If independent editing is unnecessary:

```jsx
function Greeting({ name }) {
  return <h1>{name}</h1>;
}
```

Initializing state from a prop can be appropriate when intentionally creating an independent editable value.

For such cases, names like `initialName` help communicate that later prop changes are not automatically synchronized.

### Expensive derived calculations

Most calculations can be performed directly during rendering.

For expensive calculations that have been identified as performance problems, `useMemo` may help cache results.

`useMemo` is a performance optimization, not a replacement for correct state design.

---

## 2.16 State Preservation and Resetting

React associates state with a component's position in the rendered tree.

Whether state is preserved depends on component type, position, and keys.

### 2.16.1 Preserving state during re-renders

```jsx
function Counter({ title }) {
  const [count, setCount] = useState(0);

  return (
    <>
      <h2>{title}</h2>
      <button onClick={() => setCount((count) => count + 1)}>
        {count}
      </button>
    </>
  );
}
```

Changing the `title` prop does not reset the counter state when the component retains its identity.

### 2.16.2 Separate component positions

```jsx
function App() {
  return (
    <>
      <Counter title="First" />
      <Counter title="Second" />
    </>
  );
}
```

Each counter has independent state.

### 2.16.3 Removing a component

```jsx
function App() {
  const [showCounter, setShowCounter] = useState(true);

  return (
    <>
      <button onClick={() => setShowCounter((value) => !value)}>
        Toggle Counter
      </button>

      {showCounter && <Counter title="Counter" />}
    </>
  );
}
```

When the counter is removed, its state is discarded.

When it is rendered again, its state is initialized from the beginning.

### 2.16.4 Changing component types

```jsx
function App({ isCounter }) {
  return isCounter
    ? <Counter title="Counter" />
    : <p>Counter unavailable</p>;
}
```

Replacing a component with a different element type at the same position resets the removed component's state.

### 2.16.5 Resetting state using keys

Keys can explicitly distinguish component identities.

```jsx
function ProfileForm({ username }) {
  const [message, setMessage] = useState("");

  return (
    <section>
      <h2>Message to {username}</h2>
      <textarea
        value={message}
        onChange={(event) => setMessage(event.target.value)}
      />
    </section>
  );
}
```

```jsx
function App() {
  const [username, setUsername] = useState("Alex");

  return (
    <>
      <button onClick={() => setUsername("Alex")}>
        Alex
      </button>

      <button onClick={() => setUsername("Sam")}>
        Sam
      </button>

      <ProfileForm
        key={username}
        username={username}
      />
    </>
  );
}
```

Changing the username changes the component's key.

React treats the form as a different component instance and initializes its state again.

Without the key, the existing message could remain when switching users.

### 2.16.6 Avoid nested component definitions

```jsx
function App() {
  function Counter() {
    const [count, setCount] = useState(0);

    return (
      <button onClick={() => setCount(count + 1)}>
        {count}
      </button>
    );
  }

  return <Counter />;
}
```

A new component function is created whenever `App` renders.

React can interpret it as a different component type and reset its state.

Define components at the module level instead.

---

## 2.17 State with TypeScript

TypeScript can infer state types from initial values or accept explicit generic type parameters.

### Primitive state

```tsx
const [count, setCount] = useState(0);
const [name, setName] = useState("");
const [isOpen, setIsOpen] = useState(false);
```

TypeScript infers `number`, `string`, and `boolean` respectively.

Explicit annotations are also supported.

```tsx
const [count, setCount] = useState<number>(0);
```

### Array state

```tsx
type Task = {
  id: number;
  title: string;
  completed: boolean;
};

const [tasks, setTasks] = useState<Task[]>([]);
```

An explicit type is particularly useful for empty initial arrays.

### Object state

```tsx
type User = {
  name: string;
  email: string;
};

const [user, setUser] = useState<User>({
  name: "",
  email: "",
});
```

### Nullable state

```tsx
const [selectedUser, setSelectedUser] =
  useState<User | null>(null);
```

The component must account for the possibility that no user is selected.

```tsx
return <p>{selectedUser?.name ?? "No user selected"}</p>;
```

### Union state

```tsx
type Status = "idle" | "loading" | "success" | "error";

const [status, setStatus] = useState<Status>("idle");
```

TypeScript rejects unsupported status values.

### Typing a state setter passed through props

```tsx
import type { Dispatch, SetStateAction } from "react";

type CounterProps = {
  count: number;
  setCount: Dispatch<SetStateAction<number>>;
};

function Counter({ count, setCount }: CounterProps) {
  return (
    <button onClick={() => setCount((count) => count + 1)}>
      {count}
    </button>
  );
}
```

For reusable components, a narrower callback interface such as `onIncrement: () => void` is often preferable to exposing the complete state setter.

---

## 2.18 Common Mistakes with State

### Mistake 1: Mutating existing state

Incorrect:

```jsx
items.push(newItem);
setItems(items);
```

Correct:

```jsx
setItems((items) => [...items, newItem]);
```

### Mistake 2: Expecting immediate state changes

```jsx
setCount(count + 1);
console.log(count);
```

The logged value belongs to the current render.

Calculate the next value explicitly when needed.

### Mistake 3: Repeated updates using the same snapshot

Incorrect:

```jsx
setCount(count + 1);
setCount(count + 1);
```

Correct when both increments are required:

```jsx
setCount((count) => count + 1);
setCount((count) => count + 1);
```

### Mistake 4: Storing redundant state

Avoid storing values that can be calculated from existing state or props.

### Mistake 5: Updating state unconditionally during rendering

Incorrect:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  setCount(count + 1);

  return <p>{count}</p>;
}
```

This repeatedly requests rendering and can produce a too-many-re-renders error.

Move user-triggered updates into event handlers.

### Mistake 6: Expecting object state to merge automatically

Use object spread when preserving existing properties.

### Mistake 7: Calling hooks conditionally

Keep ordinary hook calls at the top level of components or custom hooks.

---

## 2.19 State Best Practices

- Store only information that must be remembered between renders.
- Treat existing state as immutable.
- Use functional updates when the next value depends on pending state.
- Calculate derived values during rendering.
- Avoid redundant and contradictory state.
- Group closely related values when appropriate.
- Keep independent state variables separate.
- Keep state close to the components that need it.
- Lift state up when multiple components require synchronized data.
- Use stable component identities and keys.
- Keep initializer and updater functions pure.
- Use TypeScript types for complex state structures.

---

# 3. Event Handling

## 3.1 What is Event Handling?

An event is an action or occurrence that an application can respond to.

Common browser events include:

- Clicking a button.
- Typing into an input.
- Submitting a form.
- Pressing a keyboard key.
- Moving a pointer.
- Focusing or leaving an input.
- Scrolling a page.

Event handling is the process of executing application logic in response to these events.

React allows event handlers to be attached to JSX elements.

```jsx
function App() {
  function handleClick() {
    console.log("Button clicked");
  }

  return <button onClick={handleClick}>Click Me</button>;
}
```

React invokes the supplied function when the corresponding event occurs.

Event handlers can perform side effects, update state, call APIs, and communicate with other components.

---

## 3.2 React Event Handling Syntax

React event names generally use camelCase.

Event handlers receive JavaScript functions rather than strings.

### Traditional HTML

```html
<button onclick="handleClick()">Click Me</button>
```

### React JSX

```jsx
<button onClick={handleClick}>Click Me</button>
```

### Common React events

| React event | Purpose |
|---|---|
| `onClick` | Click or activation |
| `onDoubleClick` | Double-click |
| `onMouseEnter` | Mouse enters an element |
| `onMouseLeave` | Mouse leaves an element |
| `onMouseMove` | Mouse moves |
| `onPointerDown` | Pointer becomes active |
| `onKeyDown` | Keyboard key is pressed |
| `onKeyUp` | Keyboard key is released |
| `onChange` | Input value changes |
| `onInput` | Input event occurs |
| `onSubmit` | Form is submitted |
| `onFocus` | Element receives focus |
| `onBlur` | Element loses focus |
| `onScroll` | Element scrolls |

React also supports touch, drag-and-drop, clipboard, and other browser events.

---

## 3.3 Passing Event Handler Functions

Event handlers can be defined using several JavaScript function patterns.

### Named function

```jsx
function App() {
  function handleClick() {
    console.log("Clicked");
  }

  return <button onClick={handleClick}>Click</button>;
}
```

### Arrow function

```jsx
function App() {
  const handleClick = () => {
    console.log("Clicked");
  };

  return <button onClick={handleClick}>Click</button>;
}
```

### Inline arrow function

```jsx
<button onClick={() => console.log("Clicked")}>
  Click
</button>
```

Named functions are useful for complex or reusable event logic.

Inline functions are convenient for short operations.

### Passing vs calling a function

Correct:

```jsx
<button onClick={handleClick}>Click</button>
```

Incorrect:

```jsx
<button onClick={handleClick()}>Click</button>
```

The incorrect version invokes the function during rendering.

The correct version passes the function so React can invoke it later.

### Passing event handlers through props

```jsx
function Button({ onClick, children }) {
  return <button onClick={onClick}>{children}</button>;
}

function App() {
  function handleSave() {
    console.log("Saving");
  }

  return <Button onClick={handleSave}>Save</Button>;
}
```

This allows reusable components to receive application-specific behavior.

---

## 3.4 Event Objects

React passes an event object to event handlers.

The object provides information about the event and methods for controlling its behavior.

```jsx
function App() {
  function handleClick(event) {
    console.log(event.type);
    console.log(event.target);
  }

  return <button onClick={handleClick}>Click</button>;
}
```

### React event objects

React provides a cross-browser event interface commonly known as `SyntheticEvent`.

It exposes properties and methods similar to native browser events.

The underlying browser event is available through `event.nativeEvent`.

Common properties include:

| Property | Description |
|---|---|
| `type` | Event type |
| `target` | Element where the event originated |
| `currentTarget` | Element whose handler is currently executing |
| `timeStamp` | Event timestamp |
| `defaultPrevented` | Whether default behavior was prevented |
| `nativeEvent` | Underlying browser event |

### Event target vs currentTarget

```jsx
function App() {
  function handleClick(event) {
    console.log("Target:", event.target.tagName);
    console.log("Current target:", event.currentTarget.tagName);
  }

  return (
    <button onClick={handleClick}>
      <span>Click Me</span>
    </button>
  );
}
```

Clicking the text inside the span may produce:

```text
Target: SPAN
Current target: BUTTON
```

`target` identifies where the event originated.

`currentTarget` identifies the element associated with the executing handler.

### Event objects in asynchronous code

Modern React DOM does not pool event objects as older React versions did.

However, properties such as `currentTarget` are meaningful while the handler is executing, and DOM values can change later.

Capture the required information before asynchronous work.

```jsx
async function handleChange(event) {
  const value = event.currentTarget.value;

  await validateValue(value);

  console.log(value);
}
```

Here, `validateValue` represents an application-defined asynchronous function.

---

## 3.5 Passing Arguments to Event Handlers

Sometimes an event handler needs application-specific arguments.

### Using an arrow function

```jsx
function ProductCard({ product }) {
  function handleSelect(productId) {
    console.log("Selected:", productId);
  }

  return (
    <button onClick={() => handleSelect(product.id)}>
      Select
    </button>
  );
}
```

### Passing both arguments and the event object

```jsx
function ProductCard({ product }) {
  function handleSelect(productId, event) {
    console.log(productId);
    console.log(event.type);
  }

  return (
    <button
      onClick={(event) => handleSelect(product.id, event)}
    >
      Select
    </button>
  );
}
```

### Using function binding

JavaScript's `bind()` method can also create a function with predefined arguments.

```jsx
<button onClick={handleSelect.bind(null, product.id)}>
  Select
</button>
```

Arrow functions are generally easier to read in modern React applications.

Creating an inline function during rendering is not inherently a performance problem.

Optimize function identity only when a specific performance requirement justifies it.

---

## 3.6 Mouse Events

Mouse events allow applications to respond to mouse interactions.

### Click event

```jsx
<button onClick={() => console.log("Clicked")}>
  Click
</button>
```

### Double-click event

```jsx
<div onDoubleClick={() => console.log("Double-clicked")}>
  Double-click this area
</div>
```

Do not make double-clicking the only way to perform an essential action.

### Mouse enter and leave

```jsx
function HoverCard() {
  const [isHovered, setIsHovered] = useState(false);

  return (
    <div
      onMouseEnter={() => setIsHovered(true)}
      onMouseLeave={() => setIsHovered(false)}
      style={{
        padding: 20,
        backgroundColor: isHovered ? "lightblue" : "white",
      }}
    >
      Hover over this card
    </div>
  );
}
```

For purely visual hover styling, CSS `:hover` is usually sufficient.

Use state when the interaction affects application behavior or other UI elements.

### Mouse coordinates

```jsx
function MouseTracker() {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  function handleMouseMove(event) {
    setPosition({
      x: event.clientX,
      y: event.clientY,
    });
  }

  return (
    <div
      onMouseMove={handleMouseMove}
      style={{ height: 200, border: "1px solid gray" }}
    >
      X: {position.x}, Y: {position.y}
    </div>
  );
}
```

`clientX` and `clientY` represent coordinates relative to the viewport.

### Pointer events

Pointer events provide a unified interface for mouse, touch, and pen input.

```jsx
<div
  onPointerDown={() => console.log("Pointer down")}
  onPointerUp={() => console.log("Pointer up")}
>
  Interactive area
</div>
```

Prefer semantic buttons for ordinary clickable actions because they provide built-in keyboard accessibility.

---

## 3.7 Keyboard Events

Keyboard events allow components to respond to keyboard input.

### Detecting a key press

```jsx
function SearchInput() {
  function handleKeyDown(event) {
    console.log("Key:", event.key);
  }

  return <input onKeyDown={handleKeyDown} />;
}
```

### Detecting Enter

```jsx
function SearchInput() {
  function handleKeyDown(event) {
    if (event.key === "Enter") {
      console.log("Search requested");
    }
  }

  return (
    <input
      placeholder="Search"
      onKeyDown={handleKeyDown}
    />
  );
}
```

When implementing form submission, prefer a form's `onSubmit` handler rather than manually recreating Enter-key submission behavior.

### Detecting Escape

```jsx
function SearchInput() {
  const [query, setQuery] = useState("");

  function handleKeyDown(event) {
    if (event.key === "Escape") {
      setQuery("");
    }
  }

  return (
    <input
      value={query}
      onChange={(event) => setQuery(event.target.value)}
      onKeyDown={handleKeyDown}
    />
  );
}
```

### Modifier keys

```jsx
function Editor() {
  function handleKeyDown(event) {
    if ((event.ctrlKey || event.metaKey) && event.key === "s") {
      event.preventDefault();
      console.log("Save requested");
    }
  }

  return <textarea onKeyDown={handleKeyDown} />;
}
```

Common keyboard properties:

- `key`: Logical key value.
- `code`: Physical keyboard key identifier.
- `ctrlKey`: Control modifier.
- `shiftKey`: Shift modifier.
- `altKey`: Alt modifier.
- `metaKey`: Meta or Command modifier.
- `repeat`: Whether the key is repeating.

Prefer `onKeyDown` and `onKeyUp` over the deprecated `onKeyPress` event.

---

## 3.8 Input and Form Events

Forms are one of the most common uses of React event handling.

### Text input changes

```jsx
function NameInput() {
  const [name, setName] = useState("");

  return (
    <>
      <input
        value={name}
        onChange={(event) => setName(event.target.value)}
      />

      <p>Hello, {name}</p>
    </>
  );
}
```

For text inputs, React's `onChange` generally fires immediately as the user edits the value.

This differs from the traditional native `change` event, which may wait until the value is committed.

### Checkbox changes

```jsx
function Agreement() {
  const [accepted, setAccepted] = useState(false);

  return (
    <label>
      <input
        type="checkbox"
        checked={accepted}
        onChange={(event) => setAccepted(event.target.checked)}
      />

      Accept terms
    </label>
  );
}
```

Use `checked` instead of `value` to read a checkbox's selection state.

### Select changes

```jsx
function LanguageSelector() {
  const [language, setLanguage] = useState("javascript");

  return (
    <select
      value={language}
      onChange={(event) => setLanguage(event.target.value)}
    >
      <option value="javascript">JavaScript</option>
      <option value="python">Python</option>
      <option value="java">Java</option>
    </select>
  );
}
```

### Number inputs

Input values are normally strings, even when the input type is `number`.

```jsx
function QuantityInput() {
  const [quantity, setQuantity] = useState("1");

  const numericQuantity = Number(quantity);

  return (
    <>
      <input
        type="number"
        min="1"
        value={quantity}
        onChange={(event) => setQuantity(event.target.value)}
      />

      <p>Total: ₹{numericQuantity * 100}</p>
    </>
  );
}
```

Keeping the editable value as a string allows the user to temporarily clear the input.

Validate empty and invalid values before using them for application operations.

The `valueAsNumber` property is another option, but it can return `NaN`.

### Form submission

```jsx
function LoginForm() {
  const [email, setEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    console.log("Submitted email:", email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <label>
        Email
        <input
          type="email"
          required
          value={email}
          onChange={(event) => setEmail(event.target.value)}
        />
      </label>

      <button type="submit">Submit</button>
    </form>
  );
}
```

Using `onSubmit` supports submission through both the submit button and standard keyboard interactions.

### Focus and blur events

```jsx
function EmailInput() {
  const [isFocused, setIsFocused] = useState(false);

  return (
    <>
      <input
        type="email"
        onFocus={() => setIsFocused(true)}
        onBlur={() => setIsFocused(false)}
      />

      {isFocused && <p>Enter your email address.</p>}
    </>
  );
}
```

Focus and blur events are commonly used for contextual help and validation.

---

## 3.9 Event Propagation

Event propagation describes how events travel through the DOM hierarchy.

The main phases are:

1. Capturing phase.
2. Target phase.
3. Bubbling phase.

```text
Capturing phase
       |
       v
Parent element
       |
       v
Child element
       |
       v
Target element
       |
       v
Child element
       |
       v
Parent element

Bubbling phase
```

### Event bubbling

```jsx
function App() {
  return (
    <div onClick={() => console.log("Parent clicked")}>
      <button onClick={() => console.log("Button clicked")}>
        Click
      </button>
    </div>
  );
}
```

Clicking the button produces:

```text
Button clicked
Parent clicked
```

The click event propagates from the button toward its ancestors.

### Event capturing

React supports capture handlers by adding the `Capture` suffix.

```jsx
function App() {
  return (
    <div
      onClickCapture={() => console.log("Parent capture")}
      onClick={() => console.log("Parent bubble")}
    >
      <button onClick={() => console.log("Button clicked")}>
        Click
      </button>
    </div>
  );
}
```

Output:

```text
Parent capture
Button clicked
Parent bubble
```

Capture handlers can be useful for observing interactions before descendant handlers execute.

### React-specific propagation behavior

Most React events propagate through the React tree.

However, `onScroll` does not bubble in React.

React's `onFocus` and `onBlur` do bubble, unlike the corresponding native focus and blur events.

Events originating from portals can also propagate according to the React component tree rather than only the physical DOM hierarchy.

---

## 3.10 Preventing Default Behavior

Some browser events have default actions.

Examples include:

- Submitting a form and navigating to another page.
- Following a hyperlink.
- Opening a context menu.
- Performing certain keyboard shortcuts.

The `preventDefault()` method prevents a cancelable event's default browser action.

### Form submission example

```jsx
function SearchForm() {
  function handleSubmit(event) {
    event.preventDefault();

    console.log("Search submitted");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="query" />
      <button type="submit">Search</button>
    </form>
  );
}
```

The browser does not perform its normal form navigation.

The application can handle the submitted information itself.

### Link example

```jsx
<a
  href="/dashboard"
  onClick={(event) => {
    event.preventDefault();
    console.log("Navigation intercepted");
  }}
>
  Dashboard
</a>
```

The link's normal navigation is prevented.

In a real application, a router or another appropriate navigation mechanism should handle navigation when needed.

### Returning false

Unlike some traditional event-handling approaches, returning `false` from a React event handler does not automatically prevent default behavior.

Use:

```jsx
event.preventDefault();
```

Preventing default behavior does not automatically stop event propagation.

---

## 3.11 Stopping Event Propagation

The `stopPropagation()` method prevents an event from continuing to propagate to other elements along its propagation path.

### Without stopping propagation

```jsx
function ProductCard() {
  return (
    <article onClick={() => console.log("Open product")}>
      <h2>Laptop</h2>

      <button onClick={() => console.log("Add to cart")}>
        Add to Cart
      </button>
    </article>
  );
}
```

Clicking the button produces:

```text
Add to cart
Open product
```

### With stopPropagation

```jsx
function ProductCard() {
  function handleAddToCart(event) {
    event.stopPropagation();

    console.log("Add to cart");
  }

  return (
    <article onClick={() => console.log("Open product")}>
      <h2>Laptop</h2>

      <button onClick={handleAddToCart}>
        Add to Cart
      </button>
    </article>
  );
}
```

Clicking the button now prevents the ancestor's bubbling click handler from executing.

Capture handlers that have already executed are not undone.

For production interfaces, prefer separate semantic links and buttons instead of relying on clickable non-interactive containers.

### preventDefault vs stopPropagation

| `preventDefault()` | `stopPropagation()` |
|---|---|
| Prevents default browser behavior | Prevents further event propagation |
| Does not stop bubbling by itself | Does not prevent default behavior by itself |
| Common in form submission | Useful for nested interactions |

Both methods can be used together when necessary.

```jsx
function handleClick(event) {
  event.preventDefault();
  event.stopPropagation();
}
```

Avoid stopping propagation unnecessarily because ancestor components may legitimately need to observe events.

---

## 3.12 Controlled Inputs

A controlled input is a form element whose current value is controlled by React state or props.

React state becomes the source of truth for the input's displayed value.

### Controlled text input

```jsx
function NameInput() {
  const [name, setName] = useState("");

  return (
    <input
      value={name}
      onChange={(event) => setName(event.target.value)}
    />
  );
}
```

The interaction cycle is:

```text
User types
    |
    v
onChange executes
    |
    v
State update requested
    |
    v
Component renders
    |
    v
Input receives updated value
```

### Controlled checkbox

```jsx
const [enabled, setEnabled] = useState(false);

<input
  type="checkbox"
  checked={enabled}
  onChange={(event) => setEnabled(event.target.checked)}
/>;
```

### Controlled textarea

```jsx
const [message, setMessage] = useState("");

<textarea
  value={message}
  onChange={(event) => setMessage(event.target.value)}
/>;
```

### Controlled radio buttons

```jsx
function ThemeSelector() {
  const [theme, setTheme] = useState("light");

  return (
    <>
      <label>
        <input
          type="radio"
          name="theme"
          value="light"
          checked={theme === "light"}
          onChange={(event) => setTheme(event.target.value)}
        />
        Light
      </label>

      <label>
        <input
          type="radio"
          name="theme"
          value="dark"
          checked={theme === "dark"}
          onChange={(event) => setTheme(event.target.value)}
        />
        Dark
      </label>
    </>
  );
}
```

### Advantages of controlled inputs

- Immediate access to current input values.
- Real-time validation.
- Dynamic UI based on input values.
- Programmatic input resetting.
- Synchronization between multiple components.

### Controlled input without onChange

```jsx
<input value={name} />
```

The input becomes effectively read-only and React may issue a warning.

For an intentionally read-only input:

```jsx
<input value={name} readOnly />
```

Controlled input state should normally be updated synchronously within the input's change handler.

---

## 3.13 Uncontrolled Inputs

An uncontrolled input stores its current value in the browser DOM instead of controlling it through React state.

React can provide an initial value using `defaultValue` or `defaultChecked`.

### Basic uncontrolled input

```jsx
<input defaultValue="Alex" />
```

The user can edit the input independently.

Changing `defaultValue` later is not a mechanism for controlling the current input value.

### Reading values using FormData

```jsx
function ProfileForm() {
  function handleSubmit(event) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("username"));
    console.log(formData.get("email"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="username" defaultValue="Alex" />

      <input
        name="email"
        type="email"
        defaultValue="alex@example.com"
      />

      <button type="submit">Save</button>
    </form>
  );
}
```

The `name` attribute identifies the field in `FormData`.

### Reading values using refs

```jsx
import { useRef } from "react";

function NameInput() {
  const inputRef = useRef(null);

  function handleClick() {
    console.log(inputRef.current?.value);
  }

  return (
    <>
      <input ref={inputRef} defaultValue="Alex" />

      <button onClick={handleClick}>
        Read Value
      </button>
    </>
  );
}
```

The ref provides access to the underlying DOM input.

Refs will be covered separately when learning React hooks.

### File inputs

File inputs are generally uncontrolled.

```jsx
function FileUpload() {
  function handleChange(event) {
    const files = Array.from(event.target.files ?? []);

    console.log(files.map((file) => file.name));
  }

  return (
    <input
      type="file"
      multiple
      onChange={handleChange}
    />
  );
}
```

The browser controls file selection for security reasons.

Applications can read selected files but cannot assign arbitrary local file paths to the input.

### Controlled vs uncontrolled inputs

| Controlled | Uncontrolled |
|---|---|
| Current value managed by React | Current value managed by the DOM |
| Uses `value` or `checked` | Uses `defaultValue` or `defaultChecked` |
| Usually updates state through `onChange` | Values can be read when needed |
| Suitable for dynamic validation | Suitable for simple form submission |
| Easy to synchronize with other UI | Less state management required |

An input should not switch between controlled and uncontrolled behavior during its lifetime.

For controlled text inputs, initialize the state with an empty string rather than `undefined` or `null`.

---

## 3.14 Updating State Through Events

State and event handling work together to implement interactive behavior.

### Example: Toggle a menu

```jsx
function Navigation() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button
        aria-expanded={isOpen}
        onClick={() => setIsOpen((value) => !value)}
      >
        {isOpen ? "Close Menu" : "Open Menu"}
      </button>

      {isOpen && (
        <nav>
          <a href="/">Home</a>
          <a href="/about">About</a>
        </nav>
      )}
    </>
  );
}
```

### Example: Character counter

```jsx
function MessageInput() {
  const [message, setMessage] = useState("");

  const maxLength = 100;
  const remaining = maxLength - message.length;

  return (
    <>
      <textarea
        maxLength={maxLength}
        value={message}
        onChange={(event) => setMessage(event.target.value)}
      />

      <p>Remaining characters: {remaining}</p>
    </>
  );
}
```

The remaining character count is derived rather than stored independently.

### Example: Updating multiple state values

```jsx
function SearchForm() {
  const [query, setQuery] = useState("");
  const [submittedQuery, setSubmittedQuery] = useState("");

  function handleSubmit(event) {
    event.preventDefault();

    setSubmittedQuery(query.trim());
    setQuery("");
  }

  return (
    <>
      <form onSubmit={handleSubmit}>
        <input
          value={query}
          onChange={(event) => setQuery(event.target.value)}
        />

        <button type="submit">Search</button>
      </form>

      <p>Last search: {submittedQuery}</p>
    </>
  );
}
```

The current input and last submitted query represent different information, so separate state variables are appropriate.

### Asynchronous event handlers

Event handlers can perform asynchronous operations.

```jsx
function SaveButton({ onSave }) {
  const [status, setStatus] = useState("idle");

  async function handleSave() {
    setStatus("loading");

    try {
      await onSave();
      setStatus("success");
    } catch {
      setStatus("error");
    }
  }

  return (
    <>
      <button
        disabled={status === "loading"}
        onClick={handleSave}
      >
        {status === "loading" ? "Saving..." : "Save"}
      </button>

      {status === "success" && <p>Saved successfully.</p>}
      {status === "error" && <p>Unable to save.</p>}
    </>
  );
}
```

The parent supplies the asynchronous save operation.

The component manages its local operation status.

Event handlers are appropriate places for user-triggered side effects such as sending requests or saving information.

---

## 3.15 Event Handling with TypeScript

React provides event types for different kinds of interactions.

### Mouse events

```tsx
import type { MouseEvent } from "react";

function App() {
  function handleClick(event: MouseEvent<HTMLButtonElement>) {
    console.log(event.currentTarget.disabled);
  }

  return <button onClick={handleClick}>Click</button>;
}
```

### Input change events

```tsx
import type { ChangeEvent } from "react";

function NameInput() {
  const [name, setName] = useState("");

  function handleChange(event: ChangeEvent<HTMLInputElement>) {
    setName(event.currentTarget.value);
  }

  return <input value={name} onChange={handleChange} />;
}
```

### Keyboard events

```tsx
import type { KeyboardEvent } from "react";

function SearchInput() {
  function handleKeyDown(
    event: KeyboardEvent<HTMLInputElement>
  ) {
    if (event.key === "Escape") {
      console.log("Escape pressed");
    }
  }

  return <input onKeyDown={handleKeyDown} />;
}
```

### Form submission events

```tsx
import type { FormEvent } from "react";

function SearchForm() {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();

    const formData = new FormData(event.currentTarget);

    console.log(formData.get("query"));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="query" />
      <button type="submit">Search</button>
    </form>
  );
}
```

### Common event types

| Event type | Common element |
|---|---|
| `MouseEvent<HTMLButtonElement>` | Button |
| `ChangeEvent<HTMLInputElement>` | Input |
| `ChangeEvent<HTMLSelectElement>` | Select |
| `ChangeEvent<HTMLTextAreaElement>` | Textarea |
| `KeyboardEvent<HTMLInputElement>` | Input |
| `FormEvent<HTMLFormElement>` | Form |
| `FocusEvent<HTMLInputElement>` | Input |
| `PointerEvent<HTMLDivElement>` | Div |

### Inline event type inference

TypeScript can usually infer event types for inline handlers.

```tsx
<input
  onChange={(event) => {
    console.log(event.currentTarget.value);
  }}
/>
```

Explicit event types are especially useful for separately declared handlers.

---

## 3.16 Common Mistakes with Event Handling

### Mistake 1: Invoking handlers during rendering

Incorrect:

```jsx
<button onClick={handleClick()}>Click</button>
```

Correct:

```jsx
<button onClick={handleClick}>Click</button>
```

### Mistake 2: Forgetting preventDefault in client-handled forms

```jsx
function handleSubmit(event) {
  event.preventDefault();
  // Process the form.
}
```

### Mistake 3: Reading checkbox values incorrectly

Use `event.target.checked` instead of `event.target.value` when reading whether a checkbox is selected.

### Mistake 4: Forgetting input value types

```jsx
const quantity = event.target.value;
```

The value is a string.

Convert and validate it when a numeric value is required.

### Mistake 5: Switching input control modes

Avoid:

```jsx
const [name, setName] = useState(undefined);
```

For a controlled text input, prefer:

```jsx
const [name, setName] = useState("");
```

### Mistake 6: Using non-semantic elements as buttons

Avoid:

```jsx
<div onClick={handleClick}>Save</div>
```

Prefer:

```jsx
<button type="button" onClick={handleClick}>
  Save
</button>
```

Native buttons provide keyboard interaction and accessibility semantics.

### Mistake 7: Forgetting button types inside forms

A button inside a form defaults to submission unless another type is specified.

Use `type="button"` for actions that should not submit the form.

### Mistake 8: Performing user-triggered side effects during rendering

Move operations such as submitting data or showing notifications into the corresponding event handlers.

---

## 3.17 Event Handling Best Practices

- Use camelCase React event names.
- Pass handler functions rather than invoking them during rendering.
- Use descriptive handler names such as `handleSubmit`.
- Keep complex event logic in named functions.
- Use semantic HTML elements for interactive controls.
- Handle forms through `onSubmit`.
- Use controlled inputs when UI depends on current input values.
- Use uncontrolled inputs when DOM-managed values are sufficient.
- Validate user input before processing it.
- Use `preventDefault()` only when default behavior must be replaced.
- Avoid unnecessary calls to `stopPropagation()`.
- Capture required event information before asynchronous operations.
- Keep application data updates immutable.
- Use functional state updates when appropriate.
- Provide loading and error feedback for asynchronous operations.
