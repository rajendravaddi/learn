# Basic Types
We already know how to work with strings, numbers, arrays, objects, and functions in JavaScript. In TypeScript, we use those same values and describe what our code expects. The type checker can then flag mistakes such as passing a string where a function expects a number.

```ts
function double(value: number) {
  return value * 2;
}

double(4);   // OK. Returns 8.
// double("4"); // Type error. The argument must be a number.
```

The `: number` annotation is removed when TypeScript emits JavaScript. It gives the type checker information during development and adds no runtime validation. The examples in this chapter assume strict type checking is enabled. Lines that intentionally cause type errors are commented out.

## 1. Quick reference

| Familiar JavaScript value | TypeScript type |
|---|---|
| `"Learn TypeScript"` | `string` |
| `42` | `number` |
| `false` | `boolean` |
| `null` | `null` |
| `undefined` | `undefined` |
| `42n` | `bigint` |
| `Symbol("task")` | `symbol` |
| `["setup", "study"]` | `string[]` |
| `{ title: "Study", done: false }` | `{ title: string; done: boolean }` |

## 2. Type annotations and inference

A **type annotation** states what type a variable, parameter, or return value should have. **Type inference** is how TypeScript determines a type from the code you write.

```ts
let title = "Learn TypeScript";       // Inferred as string
let priority: number = 1;            // Explicitly annotated as number
const defaultTitle = "Untitled";     // Inferred as the literal type "Untitled"

title = "Practise TypeScript";        // OK
// title = 42;                       // Type error
```

`title` can be reassigned, so TypeScript infers the broader `string` type. `defaultTitle` holds a primitive value and cannot be reassigned, so TypeScript keeps the exact string as its type.

Let inference handle obvious initial values. Add an annotation when it communicates what callers can pass, what a function promises to return, or which values you intend to allow later.

```ts
let selectedTaskId: number | null = null;

selectedTaskId = 3;     // OK
selectedTaskId = null;  // OK
```

The `|` means “or.” The annotation lets `selectedTaskId` hold a number or `null`, which here represents having no task selected. With strict null checking, a variable typed as `number` alone cannot hold `null` or `undefined`.

## 3. Typing objects, arrays, and functions

### Objects and optional properties

TypeScript can infer an object's property types from its values. An inline object type lets you specify the shape yourself, including properties that may be absent.

```ts
const task: { title: string; done: boolean; dueDate?: string } = {
  title: "Learn TypeScript",
  done: false,
};

task.done = true;
task.dueDate = "2026-12-01";

// task.done = "yes";  // Type error
```

The `?` makes `dueDate` optional. Reading `task.dueDate` gives you a `string | undefined` because the property may be absent. The next chapter uses interfaces and type aliases to name and reuse shapes like this.

### Arrays and tuples

`string[]` describes an array whose elements must be strings. A **tuple** gives each position its own type.

```ts
const tags: string[] = ["study"];
tags.push("typescript");
// tags.push(42);  // Type error

const taskEntry: [number, string] = [1, "Learn TypeScript"];
const [id, label] = taskEntry; // id is number, label is string

// const reversed: [number, string] = ["Learn TypeScript", 1]; // Type error
```

Use an array for a collection of similar values. A tuple is useful when each position has a specific meaning, such as an ID followed by a label.

### Function parameters and return values

```ts
function formatTask(title: string, dueDate?: string): string {
  if (dueDate === undefined) {
    return title;
  }

  return `${title} (due ${dueDate})`;
}

formatTask("Study");                // "Study"
formatTask("Study", "2026-12-01");  // "Study (due 2026-12-01)"
// formatTask("Study", 42);         // Type error
```

`title: string` declares a required parameter. `dueDate?: string` lets the caller omit the second argument, in which case `dueDate` is `undefined` inside the function. The `: string` after the closing parenthesis declares the return type. TypeScript could infer it here because both branches return strings.

Use `void` when callers should expect no useful return value.

```ts
function logTask(title: string): void {
  console.log(title);
}
```

## 4. Unions, literal types, and enums

### Unions and literal types

A **union** allows a value to have any one of several types. For example, `string | number` can describe a task ID that comes in either format.

```ts
function formatId(id: string | number): string {
  if (typeof id === "number") {
    return id.toFixed(0);
  }

  return id.trim();
}
```

Inside the `if` block, TypeScript knows `id` is a number. After that branch returns, it knows `id` is a string. This is **type narrowing**, which will be discussed in later chapters.

A **literal type** represents an exact value. Combine several literal types to define a fixed set of choices.

```ts
let status: "pending" | "in_progress" | "done" = "pending";

status = "done";       // OK
// status = "finished"; // Type error
```

### Enums

A regular `enum` also defines a fixed set of choices and gives each member a name.

```ts
enum TaskStatus {
  Pending = "pending",
  InProgress = "in_progress",
  Done = "done",
}

let status: TaskStatus = TaskStatus.Pending;
status = TaskStatus.Done;

console.log(status);    // "done"
console.log(TaskStatus); // An object containing the enum members
```

The literal union lets you write `"done"` directly and adds nothing to the generated JavaScript. A regular enum emits a JavaScript object so you can access members such as `TaskStatus.Done` at runtime.

## 5. `any`, `unknown`, and `never`

### `any` disables checking for a value

```ts
const unchecked: any = 42;
// unchecked.toUpperCase(); // TypeScript allows this. It would fail at runtime.
```

`any` lets you access properties and call methods without TypeScript checking whether they exist.

### `unknown` requires a check before use

```ts
function normalizeTitle(value: unknown): string {
  // value.trim(); // Type error. TypeScript does not know if value is a string.

  if (typeof value === "string") {
    return value.trim();
  }

  return "Untitled";
}
```

Use `unknown` when you have a value whose type you haven't established yet. After the `typeof` check, TypeScript lets you use string methods in that branch.

### `never` represents a value that cannot occur

```ts
function fail(message: string): never {
  throw new Error(message);
}
```

`fail` always throws, so execution never reaches the caller with a return value. A `void` function such as `logTask` can finish normally.

## 6. Practice

Here is a small JavaScript task list.

```js
const tasks = [];

function addTask(title, status = "pending", dueDate) {
  tasks.push({ title, status, dueDate });
}
```

Convert it to TypeScript. Each task should have a string title, a status of `"pending"` or `"done"`, and an optional string due date. Keep `"pending"` as the default status. Before looking at the solution, predict which calls TypeScript will accept.

```ts
addTask("Review arrays");
addTask("Practise unions", "done");
addTask("Read about enums", undefined, "2026-12-01");
addTask("Review functions", "finished");
addTask(42);
addTask("Review tuples", "pending", 42);
```

### Worked solution

```ts
const tasks: {
  title: string;
  status: "pending" | "done";
  dueDate?: string;
}[] = [];

function addTask(
  title: string,
  status: "pending" | "done" = "pending",
  dueDate?: string,
): void {
  if (dueDate === undefined) {
    tasks.push({ title, status });
  } else {
    tasks.push({ title, status, dueDate });
  }
}

addTask("Review arrays");
addTask("Practise unions", "done");
addTask("Read about enums", undefined, "2026-12-01");

// addTask("Review functions", "finished");     // Invalid status
// addTask(42);                                // Title must be a string
// addTask("Review tuples", "pending", 42);     // Due date must be a string
```

The array annotation determines which objects you can store in `tasks`. The function's parameter types catch mistakes where `addTask` is called. Passing `undefined` for `status` activates its default value and lets you supply a due date as the third argument.
