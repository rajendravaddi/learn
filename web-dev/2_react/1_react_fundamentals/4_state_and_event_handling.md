# State and Event Handling

## 1. State Fundamentals

State is information React remembers between renders. Event handlers respond to interactions and can request state updates. Together they enable interactive UI.

```jsx
import { useState } from "react";

function Counter({ title }) {
  const [count, setCount] = useState(0);
  return (
    <section>
      <h2>{title}</h2>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <button onClick={() => setCount(c => c - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </section>
  );
}
```

Interaction cycle: event handler executes → state update is requested → React renders with the new state → React commits necessary DOM changes.

| Regular local variables | State | Props |
|---|---|---|
| Managed by JavaScript | Managed by React | Supplied by a parent |
| Recreated on each render | Preserved while component identity remains | Received as inputs on each render |
| Assignment does not request rendering | Setter requests an update | Updated by the supplying component |
| Useful for temporary calculations | Useful for changing UI information | Useful for external configuration |

A regular `let count = 0` inside a component cannot replace state: incrementing it does not notify React, and it is recreated on the next render. Ordinary variables are appropriate for calculations such as `const total = price * quantity`.

Props and state are read-only snapshots from the perspective of a render. A parent can pass its state as a child's prop. Two instances of `Counter` have independent state even though they use the same component function.

## 2. Hooks and `useState`

Hooks are functions that let React components use features such as state, context, refs and synchronization with external systems. Introduced in React 16.8, they allow function components to manage state without classes.

| Hook | Purpose |
|---|---|
| `useState` | Local state |
| `useReducer` | Reducer-based state management |
| `useEffect` | Synchronize with external systems |
| `useContext` | Read context |
| `useRef` | Persistent mutable values or DOM references |
| `useMemo` | Cache calculations |
| `useCallback` | Cache function references |
| `useId` | IDs for accessibility relationships |

### Rules of Hooks

- Call ordinary hooks at the top level, not in loops, conditions, nested functions or after conditional early returns.
- Call hooks only from React function components or custom hooks (conventionally named with a `use` prefix), not ordinary utilities or event handlers.
- React relies on consistent hook call order. The React `use` API has special rules that do not apply to `useState`.

```jsx
function App({ enabled }) {
  const [count, setCount] = useState(0); // Before conditional return
  if (!enabled) return null;
  return <p>{count}</p>;
}
```

### Syntax and initialization

```jsx
const [state, setState] = useState(initialState);
```

`useState` returns a two-element array: the current state and its setter. Array destructuring is conventional; equivalently, `result[0]` is the value and `result[1]` is the setter.

```jsx
const [count, setCount] = useState(0);
const [username, setUsername] = useState("");
const [isOpen, setIsOpen] = useState(false);
const [items, setItems] = useState([]);
const [user, setUser] = useState({ name: "", email: "" });
const [selectedProduct, setSelectedProduct] = useState(null);
```

Use descriptive names and corresponding `setX` names. `null` can represent the absence of a selection.

### Lazy initialization

```jsx
function createInitialItems() {
  return Array.from({ length: 1000 }, (_, index) => ({
    id: index + 1,
    name: `Item ${index + 1}`,
  }));
}

function App() {
  const [items, setItems] = useState(createInitialItems);
  return <p>Total: {items.length}</p>;
}
```

`useState(createInitialItems())` evaluates the function on every render even though React ignores the initial argument after initialization. Passing `createInitialItems` instead lets React call it during initialization. Initializers must be pure; development Strict Mode may call them twice to detect impurities.

## 3. Reading and Updating State

Read state as an ordinary JavaScript value, but request changes through its setter.

```jsx
setCount(10);                    // Replace state
setCount(count + 1);             // Calculate from current render
setCount(previous => previous + 1); // Calculate from pending state
setIsOpen(open => !open);
```

Direct assignment does not update React state. A setter does not modify the state variable in the current render. React compares next and current values using `Object.is()` and can skip rendering when they are identical. Objects and arrays are compared by reference, not deeply.

### Functional updates

Use an updater function when the next value depends on pending state, especially when multiple updates are queued.

```jsx
// Starting at 0: final count is 1
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);

// Starting at 0: final count is 3
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1);
```

The first group queues three replacements with the same value. The second group processes updaters in order: `0 → 1 → 2 → 3`.

Updater functions must be pure: do not mutate previous state, perform network requests or modify external variables inside them. Strict Mode may invoke them more than once in development.

Do not unconditionally call a setter during rendering: `setCount(count + 1)` in the component body can cause a too-many-re-renders error. Put user-triggered updates in event handlers.

## 4. State as a Snapshot

Every render receives its own state values and creates handlers that capture those values through JavaScript closures.

```jsx
function handleClick() {
  console.log(count); // 0
  setCount(count + 1);
  console.log(count); // Still 0
  setTimeout(() => console.log(count), 2000); // Still 0
}
```

Assuming the handler was created when `count` was 0, the next render displays 1, but the existing handler and timer retain the old snapshot.

If the next value is needed immediately, calculate it explicitly:

```jsx
const nextCount = count + 1;
setCount(nextCount);
console.log(nextCount);
```

Setters are not promises. `await setCount(count + 1)` neither waits for a committed render nor changes the captured `count`.

## 5. State Update Batching

Batching groups updates into fewer renders and avoids unnecessary intermediate UI states.

```jsx
function handleClick() {
  setCount(c => c + 1);
  setIsActive(active => !active);
}
```

React 18 introduced automatic batching for modern roots created with `createRoot()`, including updates within React handlers, promise callbacks, timers and native event handlers. Separate intentional user events, such as two clicks, are generally handled separately.

```jsx
setTimeout(() => {
  setCount(c => c + 1);
  setIsActive(active => !active);
}, 1000);
```

### Mixing replacement and functional updates

Starting from `count = 0`:

| Queued operation | Pending result |
|---|---:|
| `setCount(count + 5)` | 5 |
| `setCount(c => c + 1)` | 6 |
| `setCount(42)` | 42 |

A replacement overrides the previously calculated pending value; an updater receives that pending value.

### Synchronous DOM updates

```jsx
import { flushSync } from "react-dom";

flushSync(() => {
  setIsOpen(true);
});
```

`flushSync` is for rare cases requiring immediate DOM synchronization. It can hurt performance; prefer normal scheduling. It does not change the current render's captured state variable.

## 6. State Immutability

Treat existing state as read-only, even when objects are not physically frozen. Mutation can preserve the same reference, cause React to skip work, and alter earlier snapshots or shared data.

```js
const first = { name: "Alex" };
Object.is(first, first); // true
Object.is(first, { ...first }); // false
```

Immutable updates support predictable rendering, reference-based optimizations, debugging and undo. Local mutation of a newly created object is allowed, provided no shared nested state is mutated. Immer can simplify complex immutable updates.

### Updating objects

```jsx
const [user, setUser] = useState({
  name: "Alex", email: "alex@example.com", age: 23,
  address: { city: "Bengaluru", country: "India" },
});

// Incorrect: mutates existing state
user.name = "Sam";
setUser(user);

// Correct: preserve other properties
setUser(u => ({ ...u, name: "Sam", age: 25 }));

// Nested update: copy each object along the changed path
setUser(u => ({
  ...u,
  address: { ...u.address, city: "Hyderabad" },
}));
```

Unlike class component `setState`, `useState` setters replace objects rather than merging them. `setUser({ name: "Sam" })` discards other properties. Spread is shallow, so copying the outer object alone does not protect nested objects.

Dynamic property names allow one handler to update several fields:

```jsx
function ProfileForm() {
  const [user, setUser] = useState({ name: "", email: "" });
  function handleChange(event) {
    const { name, value } = event.currentTarget;
    setUser(u => ({ ...u, [name]: value }));
  }
  return (
    <>
      <input name="name" value={user.name} onChange={handleChange} />
      <input name="email" value={user.email} onChange={handleChange} />
    </>
  );
}
```

### Updating arrays

| Operation | Avoid on existing state | Prefer |
|---|---|---|
| Add | `push`, `unshift` | Spread, `concat` |
| Remove | `pop`, `shift`, `splice` | `filter`, `slice` |
| Replace | Index assignment, `splice` | `map` |
| Sort | `sort` | `toSorted` or copy then sort |
| Reverse | `reverse` | `toReversed` or copy then reverse |

```jsx
const [tasks, setTasks] = useState([
  { id: 1, title: "Learn JSX", completed: true },
  { id: 2, title: "Learn State", completed: false },
]);

// Append / prepend
setTasks(ts => [...ts, newTask]);
setTasks(ts => [newTask, ...ts]);

// Remove
setTasks(ts => ts.filter(t => t.id !== taskId));

// Update an item
setTasks(ts => ts.map(t =>
  t.id === taskId ? { ...t, title: newTitle } : t
));

// Toggle a property
setTasks(ts => ts.map(t =>
  t.id === taskId ? { ...t, completed: !t.completed } : t
));

// Sort / reverse
setTasks(ts => [...ts].sort((a, b) => a.title.localeCompare(b.title)));
setTasks(ts => [...ts].reverse());

// Insert at index
setTasks(ts => [...ts.slice(0, index), newTask, ...ts.slice(index)]);

// Clear
setTasks([]);
```

These are independent operation examples; `newTask`, `taskId`, `newTitle` and `index` represent application-provided values.

A shallow array copy still shares its item objects. `const next = [...tasks]; next[0].completed = true` mutates an existing task. Use `map` and copy the changed item, as above. Unchanged items can retain their references.

## 7. Designing State Structure

Keep independent information separate; group values describing the same entity or frequently updated together.

```jsx
const [form, setForm] = useState({ email: "", password: "" });
const [status, setStatus] = useState("idle");
const [error, setError] = useState(null);
```

Avoid contradictory booleans such as independent `isLoading`, `isSuccess` and `isError` flags for mutually exclusive statuses. Use one status (`idle`, `loading`, `success`, `error`) and derive booleans:

```jsx
const isLoading = status === "loading";
const isSuccess = status === "success";
const isError = status === "error";
```

### Derived values

Do not store information that can be calculated from existing props or state.

```jsx
const [price, setPrice] = useState(500);
const [quantity, setQuantity] = useState(2);
const total = price * quantity;
```

Other examples include full names, remaining character counts and filtered products:

```jsx
const fullName = `${firstName} ${lastName}`.trim();
const remaining = maxLength - message.length;
const filteredProducts = products.filter(product =>
  product.name.toLowerCase().includes(query.toLowerCase())
);
```

Separate state for these results creates synchronization problems. For measured expensive calculations, `useMemo` may help; it is a performance optimization, not a substitute for correct state design.

### Avoid unnecessary copies of props

```jsx
function Greeting({ name }) {
  return <h1>{name}</h1>;
}
```

`useState(name)` initializes state from the prop but does not automatically synchronize subsequent prop changes. This is appropriate only when an independent editable value is intended; a name like `initialName` communicates that behavior.

## 8. Lifting State Up

Keep state close to the components that need it. When multiple components must share information, move state to their closest common ancestor and pass values and callbacks through props. The parent becomes the single source of truth.

```jsx
function CounterDisplay({ count }) {
  return <p>Count: {count}</p>;
}

function CounterButton({ onIncrement }) {
  return <button onClick={onIncrement}>Increment</button>;
}

function App() {
  const [count, setCount] = useState(0);
  return (
    <>
      <CounterDisplay count={count} />
      <CounterButton onIncrement={() => setCount(c => c + 1)} />
    </>
  );
}
```

Independent state in both children would not synchronize. The same pattern synchronizes inputs:

```jsx
function TextInput({ label, value, onChange }) {
  return (
    <label>
      {label}
      <input value={value} onChange={e => onChange(e.currentTarget.value)} />
    </label>
  );
}

function App() {
  const [text, setText] = useState("");
  return (
    <>
      <TextInput label="First" value={text} onChange={setText} />
      <TextInput label="Second" value={text} onChange={setText} />
    </>
  );
}
```

At the component-design level, controlled components receive important information through props; uncontrolled components manage it locally. Components may combine both approaches. This distinction is related to, but broader than, controlled DOM inputs.

## 9. State Preservation and Resetting

React associates state with component identity in the rendered tree: type, position and keys determine whether it is preserved.

| Situation | State behavior |
|---|---|
| Same component type and identity, new props | Preserved |
| Same component rendered at two positions | Independent state |
| Component removed from tree | Discarded |
| Different component type at same position | Reset |
| Key changes | Reset |

```jsx
{showCounter && <Counter title="Counter" />}
```

Removing and restoring this counter initializes it again. Merely changing its title does not reset it.

### Reset with a key

```jsx
function ProfileForm({ username }) {
  const [message, setMessage] = useState("");
  return (
    <section>
      <h2>Message to {username}</h2>
      <textarea value={message} onChange={e => setMessage(e.currentTarget.value)} />
    </section>
  );
}

// In the parent:
<ProfileForm key={username} username={username} />;
```

Switching usernames changes the key and resets the form. Without the key, the previous message could remain.

Avoid defining component functions inside other components: each parent render creates a new function identity, which can reset the nested component's state. Define components at module level.

## 10. Event Handling Fundamentals

Event handlers execute application logic in response to browser interactions. React uses camelCase event names and receives functions rather than strings.

```html
<button onclick="handleClick()">Click</button>
```

```jsx
<button onClick={handleClick}>Click</button>
```

### Passing handlers and arguments

```jsx
function handleClick() { console.log("Clicked"); }
const handleSave = () => console.log("Saving");

<button onClick={handleClick}>Click</button>;
<button onClick={handleSave}>Save</button>;
<button onClick={() => console.log("Clicked")}>Click</button>;
<button onClick={() => handleSelect(product.id)}>Select</button>;
<button onClick={event => handleSelect(product.id, event)}>Select</button>;
<button onClick={handleSelect.bind(null, product.id)}>Select</button>;
```

`onClick={handleClick()}` normally calls the handler during rendering instead of passing it for later execution. Use descriptive names and named handlers for complex logic. Inline functions are not inherently a performance problem; optimize identity only when justified.

Custom components can accept and forward handlers:

```jsx
function Button({ onClick, children }) {
  return <button type="button" onClick={onClick}>{children}</button>;
}
```

### Event objects

React passes a cross-browser event interface commonly called `SyntheticEvent`.

| Property | Meaning |
|---|---|
| `type` | Event type |
| `target` | Originating element |
| `currentTarget` | Element whose handler is executing |
| `timeStamp` | Event timestamp |
| `defaultPrevented` | Whether default behavior was prevented |
| `nativeEvent` | Underlying browser event |

```jsx
<button onClick={event => {
  console.log(event.target.tagName);
  console.log(event.currentTarget.tagName);
}}>
  <span>Click Me</span>
</button>
```

Clicking the span can log `SPAN` and `BUTTON`, respectively.

Modern React DOM no longer pools events. Nevertheless, `currentTarget` is meaningful during handler execution, and DOM values can change later. Capture necessary values before asynchronous work:

```jsx
async function handleChange(event) {
  const value = event.currentTarget.value;
  await validateValue(value);
  console.log(value);
}
```

## 11. Common Event Types

| Event | Purpose |
|---|---|
| `onClick`, `onDoubleClick` | Activation, double-click |
| `onMouseEnter`, `onMouseLeave`, `onMouseMove` | Mouse interactions |
| `onPointerDown`, `onPointerUp` | Mouse, touch or pen interactions |
| `onKeyDown`, `onKeyUp` | Keyboard interactions |
| `onChange`, `onInput` | Input changes |
| `onSubmit` | Form submission |
| `onFocus`, `onBlur` | Focus changes |
| `onScroll` | Scrolling |

React also supports touch, drag-and-drop and clipboard events.

### Mouse and pointer events

```jsx
function MouseTracker() {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPosition({ x: e.clientX, y: e.clientY })}
         style={{ height: 200 }}>
      X: {position.x}, Y: {position.y}
    </div>
  );
}
```

`clientX` and `clientY` are viewport-relative coordinates. Use `onMouseEnter` and `onMouseLeave` for behavior driven by hover; CSS `:hover` is sufficient for purely visual changes. Pointer events unify mouse, touch and pen input. Do not require double-click or hover as the only way to perform essential actions. Prefer semantic buttons over clickable `div` elements for keyboard accessibility.

### Keyboard events

```jsx
function handleKeyDown(event) {
  if (event.key === "Escape") setQuery("");
  if ((event.ctrlKey || event.metaKey) && event.key === "s") {
    event.preventDefault();
    console.log("Save requested");
  }
}
```

`key` identifies the logical key (e.g. `Enter`), `code` identifies the physical key, `ctrlKey`, `shiftKey`, `altKey` and `metaKey` indicate modifiers, and `repeat` indicates repeated keydown. Prefer form `onSubmit` over manually implementing Enter-key submission.

### Focus and blur

```jsx
<input
  onFocus={() => setIsFocused(true)}
  onBlur={() => setIsFocused(false)}
/>;
```

Useful for contextual help and validation. Input and form change events are covered in Section 13.

## 12. Event Propagation and Default Behavior

Events typically travel through capture (ancestors toward target), target and bubble (target toward ancestors) phases.

```jsx
<div
  onClickCapture={() => console.log("Parent capture")}
  onClick={() => console.log("Parent bubble")}
>
  <button onClick={() => console.log("Button clicked")}>Click</button>
</div>
```

Clicking the button logs `Parent capture`, `Button clicked`, then `Parent bubble`. React capture handlers use the `Capture` suffix.

Most React events propagate through the React tree. `onScroll` does not bubble in React; `onFocus` and `onBlur` do, unlike native focus and blur. Portal events can propagate through the React tree rather than only the physical DOM hierarchy.

| Method | Purpose | Does not automatically |
|---|---|---|
| `event.preventDefault()` | Prevent a cancelable browser default action | Stop propagation |
| `event.stopPropagation()` | Stop further propagation | Prevent default behavior |

Default actions include form navigation, link navigation, context menus and certain keyboard shortcuts. Returning `false` from a React handler does not prevent them. Use `preventDefault()` only when replacing the default behavior; intercepted links should still provide appropriate navigation.

```jsx
<article onClick={() => console.log("Open product")}>
  <button onClick={event => {
    event.stopPropagation();
    console.log("Add to cart");
  }}>Add to Cart</button>
</article>
```

Without `stopPropagation`, the ancestor bubbling handler also runs. Capture handlers already executed are not undone. Both methods can be used together if needed. Avoid unnecessary propagation blocking; prefer separate semantic links and buttons over clickable non-interactive containers in production.

## 13. Input and Form Handling

### Controlled inputs

A controlled input receives its current `value` or `checked` from React state or props. The cycle is user edit → `onChange` → state update → render → updated input value.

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
        <input type="email" required value={email}
               onChange={e => setEmail(e.currentTarget.value)} />
      </label>
      <button type="submit">Submit</button>
    </form>
  );
}
```

React text-input `onChange` generally fires immediately as the user edits, unlike native `change`, which may wait for commitment. Use `onSubmit` to support button and keyboard submission; call `preventDefault()` for client-handled forms. Buttons inside forms default to submission, so specify `type="button"` for other actions.

Other controlled input patterns (with corresponding state declared):

```jsx
<input type="checkbox" checked={accepted}
       onChange={e => setAccepted(e.currentTarget.checked)} />;
<textarea value={message} onChange={e => setMessage(e.currentTarget.value)} />;
<select value={language} onChange={e => setLanguage(e.currentTarget.value)}>
  <option value="javascript">JavaScript</option>
  <option value="python">Python</option>
</select>;
```

Checkbox selection uses `checked`, not `value`. Radio buttons share a name and derive their checked status from the selected value:

```jsx
{["light", "dark"].map(option => (
  <label key={option}>
    <input type="radio" name="theme" value={option}
           checked={theme === option}
           onChange={e => setTheme(e.currentTarget.value)} />
    {option}
  </label>
))}
```

### Number inputs

```jsx
const [quantity, setQuantity] = useState("1");
const numericQuantity = Number(quantity);

<input type="number" min="1" value={quantity}
       onChange={e => setQuantity(e.currentTarget.value)} />;
```

Input values are strings even for number inputs. Keeping editable state as a string allows temporary empty values. Convert and validate empty, invalid and out-of-range values before processing. `valueAsNumber` is another option but can return `NaN`.

Controlled inputs support immediate validation, dynamic UI, resetting and synchronization. Update the controlling state synchronously in the change handler. Providing `value` without `onChange` makes a text input effectively read-only and can trigger a warning; use `readOnly` when intentional.

### Uncontrolled inputs

The DOM manages the current value. `defaultValue` and `defaultChecked` provide initial values, not ongoing control.

```jsx
function ProfileForm() {
  function handleSubmit(event) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    console.log(data.get("username"), data.get("email"));
  }
  return (
    <form onSubmit={handleSubmit}>
      <input name="username" defaultValue="Alex" />
      <input name="email" type="email" defaultValue="alex@example.com" />
      <button type="submit">Save</button>
    </form>
  );
}
```

`name` identifies fields in `FormData`. A ref is another way to read a DOM value:

```jsx
import { useRef } from "react";

function NameInput() {
  const inputRef = useRef(null);
  return (
    <>
      <input ref={inputRef} defaultValue="Alex" />
      <button onClick={() => console.log(inputRef.current?.value)}>Read</button>
    </>
  );
}
```

File inputs are generally uncontrolled for browser security reasons:

```jsx
<input type="file" multiple onChange={event => {
  const files = Array.from(event.currentTarget.files ?? []);
  console.log(files.map(file => file.name));
}} />;
```

Applications can read selected files but cannot assign arbitrary local file paths.

| Controlled | Uncontrolled |
|---|---|
| React manages current value | DOM manages current value |
| `value` / `checked` | `defaultValue` / `defaultChecked` |
| Usually updates through `onChange` | Read values when needed |
| Dynamic validation and synchronization | Simple forms with less state management |

Do not switch an input between controlled and uncontrolled modes during its lifetime. Initialize controlled text inputs with `""` rather than `null` or `undefined`, and checkboxes with booleans.

## 14. State and Events in Practice

### Toggle a menu

```jsx
function Navigation() {
  const [isOpen, setIsOpen] = useState(false);
  return (
    <>
      <button aria-expanded={isOpen} onClick={() => setIsOpen(v => !v)}>
        {isOpen ? "Close Menu" : "Open Menu"}
      </button>
      {isOpen && <nav><a href="/">Home</a><a href="/about">About</a></nav>}
    </>
  );
}
```

A character counter similarly derives `remaining = maxLength - message.length` from controlled textarea state instead of storing it separately.

For a search form, the editable query and last submitted query are genuinely distinct state values. A submit handler can call `setSubmittedQuery(query.trim())` and `setQuery("")` together after preventing default submission.

### Asynchronous event handlers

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
      <button disabled={status === "loading"} onClick={handleSave}>
        {status === "loading" ? "Saving..." : "Save"}
      </button>
      {status === "success" && <p>Saved successfully.</p>}
      {status === "error" && <p>Unable to save.</p>}
    </>
  );
}
```

Event handlers are appropriate places for user-triggered side effects such as requests and notifications, unlike rendering or state updater functions. Validate input, capture needed event data before awaiting, and provide loading and error feedback.

## 15. State and Events with TypeScript

### State types

```tsx
type Task = { id: number; title: string; completed: boolean };
type User = { name: string; email: string };
type Status = "idle" | "loading" | "success" | "error";

const [count, setCount] = useState(0); // number inferred
const [name, setName] = useState(""); // string inferred
const [isOpen, setIsOpen] = useState(false); // boolean inferred
const [tasks, setTasks] = useState<Task[]>([]);
const [user, setUser] = useState<User>({ name: "", email: "" });
const [selectedUser, setSelectedUser] = useState<User | null>(null);
const [status, setStatus] = useState<Status>("idle");
```

Explicit generics such as `useState<number>(0)` are supported and especially useful for empty arrays, nullable values and union types. Handle nullable values with `selectedUser?.name ?? "No user selected"`.

### Passing a setter through props

```tsx
import type { Dispatch, SetStateAction } from "react";

type CounterProps = {
  count: number;
  setCount: Dispatch<SetStateAction<number>>;
};

function Counter({ count, setCount }: CounterProps) {
  return <button onClick={() => setCount(c => c + 1)}>{count}</button>;
}
```

A narrower callback such as `onIncrement: () => void` is often preferable for reusable components.

### Event types

```tsx
import type { MouseEvent, ChangeEvent, KeyboardEvent, FormEvent } from "react";

function handleClick(event: MouseEvent<HTMLButtonElement>) {
  console.log(event.currentTarget.disabled);
}
function handleChange(event: ChangeEvent<HTMLInputElement>) {
  console.log(event.currentTarget.value);
}
function handleKeyDown(event: KeyboardEvent<HTMLInputElement>) {
  if (event.key === "Escape") console.log("Escape pressed");
}
function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();
  const data = new FormData(event.currentTarget);
  console.log(data.get("query"));
}
```

| React event type | Common element |
|---|---|
| `MouseEvent<HTMLButtonElement>` | Button |
| `ChangeEvent<HTMLInputElement>` | Input |
| `ChangeEvent<HTMLSelectElement>` | Select |
| `ChangeEvent<HTMLTextAreaElement>` | Textarea |
| `KeyboardEvent<HTMLInputElement>` | Input |
| `FormEvent<HTMLFormElement>` | Form |
| `FocusEvent<HTMLInputElement>` | Input |
| `PointerEvent<HTMLDivElement>` | Div |

Import these types from React rather than confusing them with native DOM event types. Inline handlers usually infer their event types automatically, while separately declared handlers benefit from explicit annotations.

```tsx
<input onChange={event => console.log(event.currentTarget.value)} />;
```