# Generics

Suppose we need a function that returns the first item from a list. we want it to work with task titles, task IDs, and task objects. The JavaScript logic is the same in every case. In TypeScript, we also want the return type to reflect what was in the list.

A **generic** lets us write that relationship once. A list of strings gives us a string or `undefined`. A list of tasks gives us a task or `undefined`.

## 1. Write a generic function

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const title = first(["Review arrays", "Practise generics"]);
// string | undefined

const id = first([101, 102, 103]);
// number | undefined
```

`<T>` declares a **type parameter**. `T[]` says that the array contains items of type `T`. `T | undefined` says that the function returns an item of that same type or `undefined` if the array is empty.

Each call can use a different type for `T`. TypeScript infers `string` from the first array and `number` from the second. We can also supply a **type argument** explicitly. This is useful when an empty array gives TypeScript no elements to infer from.

```ts
const firstTitle = first<string>([]);
// Type: string | undefined
// Runtime value: undefined
```

A type argument guides the type checker. The array still has zero elements at runtime.

## 2. Preserve information about the input

A union can describe all the kinds of values a function accepts. A generic can also express how the input type determines the output type.

```ts
function firstWithUnion(items: (string | number)[]): string | number | undefined {
  return items[0];
}

const fromUnion = firstWithUnion(["Review arrays"]);
// string | number | undefined

const fromGeneric = first(["Review arrays"]);
// string | undefined
```

Both calls return `"Review arrays"` at runtime. The generic signature gives the caller a more precise type because it connects the array's element type to the return type. We still need to handle `undefined`, as we learned in the narrowing chapter.

```ts
if (fromGeneric !== undefined) {
  console.log(fromGeneric.toUpperCase());
}
```

## 3. Constrain a type parameter with `extends`

Inside a generic function, TypeScript only lets us use properties it knows the type parameter has. If our logic reads `item.id`, use a **constraint** to require an ID.

```ts
function findById<T extends { id: number }>(
  items: T[],
  id: number,
): T | undefined {
  return items.find((item) => item.id === id);
}

const tasks = [
  { id: 1, title: "Review interfaces", done: true },
  { id: 2, title: "Practise generics", done: false },
];

const task = findById(tasks, 2);
// { id: number; title: string; done: boolean } | undefined

if (task !== undefined) {
  console.log(task.title); // "Practise generics"
}

// findById([{ title: "Read notes" }], 1); // Type error. Missing numeric id.
```

`T extends { id: number }` means the item type must include a numeric `id`. The constraint lets the function body read `item.id`, while `T` preserves the full item shape for the caller. That is why `task.title` is available after we check for `undefined`.

## 4. Use generics in interfaces and type aliases

Interfaces and type aliases can also take type parameters. For example, a paginated response can use the same structure for a page of tasks or a page of users.

```ts
interface Page<T> {
  items: T[];
  pageNumber: number;
  totalItems: number;
}

interface Task {
  id: number;
  title: string;
}

interface User {
  id: number;
  name: string;
}

const taskPage: Page<Task> = {
  items: [{ id: 1, title: "Review interfaces" }],
  pageNumber: 1,
  totalItems: 1,
};

const userPage: Page<User> = {
  items: [{ id: 1, name: "Asha" }],
  pageNumber: 1,
  totalItems: 1,
};
```

`Page<Task>` makes `items` a `Task[]`. `Page<User>` makes it a `User[]`. The pagination fields have the same types in both cases.

A generic type alias can also describe a union. This one uses the discriminated union pattern from the previous chapter.

```ts
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: string };

function getTaskTitle(id: number): Result<string> {
  if (id === 1) {
    return { ok: true, value: "Review interfaces" };
  }

  return { ok: false, error: "Task not found" };
}

const result = getTaskTitle(1);

if (result.ok) {
  console.log(result.value.toUpperCase());
} else {
  console.log(result.error);
}
```

`Result<string>` sets the type of `value` in the success case. The `ok` check narrows the union, so `value` is available in the success branch and `error` is available in the failure branch.

## 5. Relate two type parameters with `keyof`

Sometimes one argument determines which values are valid for another. For a function that reads an object property, the key should belong to that object, and the return type should match the selected property.

```ts
function getProperty<T extends object, K extends keyof T>(
  item: T,
  key: K,
): T[K] {
  return item[key];
}

const reviewTask = { id: 1, title: "Review arrays", done: false };

const taskTitle = getProperty(reviewTask, "title"); // string
const isDone = getProperty(reviewTask, "done");    // boolean

// getProperty(reviewTask, "priority"); // Type error. The property does not exist.
```

`T` is the object's type. `keyof T` gives the union of its known keys, so `K extends keyof T` limits the second argument to a valid key. `T[K]` is the type of the property selected by that key. This lets the return type change from `string` to `boolean` based on the argument we pass.

## 6. Practice

Write a generic function called `takeFirst` that accepts an array and a count. Use the JavaScript `slice` method to return up to that many items from the beginning of the array. For this exercise, assume the count is a non-negative integer.

Predict the types of `titles`, `selectedTasks`, and `emptyIds`.

```ts
const titles = takeFirst(["Review arrays", "Study generics"], 1);

const selectedTasks = takeFirst(
  [{ id: 1, title: "Read notes" }],
  1,
);

const emptyIds = takeFirst<number>([], 2);
```

### Worked solution

```ts
function takeFirst<T>(items: T[], count: number): T[] {
  return items.slice(0, count);
}

const titles = takeFirst(["Review arrays", "Study generics"], 1);
// string[]

const selectedTasks = takeFirst(
  [{ id: 1, title: "Read notes" }],
  1,
);
// { id: number; title: string }[]

const emptyIds = takeFirst<number>([], 2);
// number[]
```

`takeFirst` always returns an array, so its return type is `T[]`, including when the result is empty. `count` is always a `number`, so it uses a regular annotation. The type parameter is needed for the element type because that type varies with the input and must be preserved in the output.