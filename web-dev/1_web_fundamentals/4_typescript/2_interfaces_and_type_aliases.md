# Interfaces and Type aliases

In the basic types chapter, we wrote the shape of a task directly in an array annotation. We also wrote `"pending" | "done"` again in the `addTask` parameter. Interfaces and type aliases let you name those types and reuse them wherever your code works with tasks.

## 1. Name a union with a type alias

The `type` keyword gives an existing type or a type expression a name. Start by naming the union from the previous chapter.

```ts
type TaskStatus = "pending" | "done";

let status: TaskStatus = "pending";

status = "done";
// status = "finished"; // Type error
```

`TaskStatus` means `"pending" | "done"` wherever you use it. You can update the list of allowed statuses in one place, and TypeScript will apply the change everywhere the alias is used. The alias is erased when TypeScript emits JavaScript, so you still assign the plain string `"done"`.

A type alias can also name an object shape, a tuple, or a function type.

```ts
type TaskEntry = [number, string];
type TaskFormatter = (title: string) => string;

const entry: TaskEntry = [1, "Review arrays"];
const formatTitle: TaskFormatter = (title) => title.trim();
```

In `TaskFormatter`, `(title: string) => string` describes a function that takes a string and returns a string. TypeScript uses that description to infer the type of `title` in the arrow function.

## 2. Describe an object with an interface

An `interface` names an object shape. Define the properties that every task should have, along with any optional properties.

```ts
type TaskStatus = "pending" | "done";

interface Task {
  readonly id: number;
  title: string;
  status: TaskStatus;
  dueDate?: string;
}

const task: Task = {
  id: 1,
  title: "Review arrays",
  status: "pending",
};

task.title = "Review arrays and tuples";
task.status = "done";
// task.id = 2; // Type error
```

`dueDate?` means the property may be absent. With strict null checking, reading it gives you `string | undefined`. `readonly id` lets you set the ID when constructing the object and prevents reassignment through a reference typed as `Task`. It does not freeze the object at runtime.

TypeScript compares **shapes**. An object that has the required properties with compatible types can be passed to a function expecting `Task`, even if the object was declared without a `Task` annotation.

```ts
function printTask(task: Task): void {
  console.log(`${task.id}. ${task.title} [${task.status}]`);
}

const status: TaskStatus = "pending";

const importedTask = {
  id: 2,
  title: "Practise interfaces",
  status,
  source: "import",
};

printTask(importedTask); // OK
```

This is called **structural typing**. The extra `source` field does not prevent the existing object from matching `Task`. When you pass an object literal directly, TypeScript also checks for unexpected properties. That helps catch mistakes such as misspelling the optional `dueDate` field.

```ts
// Type error. The object literal has an unexpected property named dueData.
// printTask({ id: 3, title: "Study", status: "pending", dueData: "2026-12-01" });
```

## 3. Choose between `interface` and `type`

Both forms can describe the same object shape. These declarations are equivalent for checking task objects.

```ts
interface Task {
  readonly id: number;
  title: string;
  status: TaskStatus;
  dueDate?: string;
}

type TaskWithAlias = {
  readonly id: number;
  title: string;
  status: TaskStatus;
  dueDate?: string;
};
```

| What you want to describe | Which to use |
|---|---|
| An object shape such as `Task` | Either `interface` or `type`. Follow the convention in your codebase. |
| A union such as `TaskStatus` | `type` |
| A tuple such as `[number, string]` | `type` |
| An object shape that extends another interface | `interface` with `extends` |
| A type that combines multiple requirements | `type` with an intersection (`&`) |

Interfaces with the same name in the same scope can **merge** into one declaration. A type alias cannot be redeclared with the same name in the same scope. For the task list, use `interface Task` for the object and `type TaskStatus` for the union.

## 4. Build on an existing object shape

Suppose recurring tasks need all the fields of a regular task plus an interval. Use `extends` to add that requirement.

```ts
interface RecurringTask extends Task {
  repeatEveryDays: number;
}

const weeklyReview: RecurringTask = {
  id: 4,
  title: "Review TypeScript notes",
  status: "pending",
  repeatEveryDays: 7,
};

printTask(weeklyReview); // OK. It has every field printTask needs.
```

A type alias can express the same requirements here using an **intersection**. The `&` means the value must satisfy **both** types.

```ts
type RecurringTaskWithAlias = Task & {
  repeatEveryDays: number;
};
```

You can use an interface such as `Task` inside a type alias. Remember the distinction between `|` and `&`. A `TaskStatus` can be `"pending"` **or** `"done"`. A recurring task must have the fields from `Task` **and** `repeatEveryDays`.

## 5. Practice

Refactor the task list from the previous chapter.

1. Define `TaskStatus` with the values `"pending"` and `"done"`.
2. Define a `Task` interface with a readonly numeric `id`, a string `title`, a `TaskStatus`, and an optional string `dueDate`.
3. Use `Task[]` for the array. Write `addTask` so it assigns an ID, defaults the status to `"pending"`, and returns the new `Task`.
4. Predict which of these lines will pass TypeScript's checks.

```ts
const task = addTask("Review tuples");
addTask("Review unions", "done");
addTask("Review functions", "finished");
task.title = "Review tuples again";
task.id = 10;
```

### Worked solution

```ts
type TaskStatus = "pending" | "done";

interface Task {
  readonly id: number;
  title: string;
  status: TaskStatus;
  dueDate?: string;
}

const tasks: Task[] = [];
let nextId = 1;

function addTask(
  title: string,
  status: TaskStatus = "pending",
  dueDate?: string,
): Task {
  const task: Task = { id: nextId++, title, status };

  if (dueDate !== undefined) {
    task.dueDate = dueDate;
  }

  tasks.push(task);
  return task;
}

const task = addTask("Review tuples");              // OK. Defaults to "pending".
addTask("Review unions", "done");                    // OK
// addTask("Review functions", "finished");         // Type error. Invalid status.
task.title = "Review tuples again";                  // OK
// task.id = 10;                                    // Type error. ID is readonly.
```

`TaskStatus` defines the allowed values in both the interface and the function parameter. `Task` describes the objects stored in the array and the object returned to the caller.