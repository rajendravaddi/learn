# Utility Types

In the generics chapter, we wrote types such as `Page<Task>` to reuse a common structure. TypeScript also provides **utility types** that take an existing type and derive a new one. For example, `Pick<Task, "id" | "title">` describes just the fields a task list row needs.

We'll use this `Task` interface throughout the chapter.

```ts
type TaskStatus = "pending" | "done";

interface Task {
  readonly id: number;
  title: string;
  status: TaskStatus;
  dueDate?: string;
}
```

## 1. `Partial<T>` makes every property optional

A task update might change the title, the status, or both. `Partial<Task>` lets the caller supply only the fields they want to change.

```ts
const changes: Partial<Task> = {
  status: "done",
};

// const invalid: Partial<Task> = { status: "finished" }; // Type error
```

`Partial` preserves each property's value type. If we supply `status`, it must still be `"pending"` or `"done"`. It also preserves `readonly`, so `id` becomes optional and remains readonly. An object literal can still **supply** an ID when it is created. To exclude the ID from an update, combine `Partial` with `Omit`.

## 2. `Pick<T, Keys>` keeps selected properties

A list row might need the task ID and title. `Pick` takes the source type and a union of the property names to keep.

```ts
type TaskRow = Pick<Task, "id" | "title">;

function toTaskRow(task: Task): TaskRow {
  return {
    id: task.id,
    title: task.title,
  };
}
```

`TaskRow` has a readonly numeric `id` and a required string `title`, just like `Task`. The `return` statement creates the smaller object. `Pick` itself only describes its type.

The `Keys` argument must use keys that exist on the source type. This builds on `keyof` from the generics chapter. For example, `Pick<Task, "priority">` is a type error because `priority` isn't a key of `Task`.

## 3. `Omit<T, Keys>` leaves out selected properties

When creating a task, the caller provides its details and the application assigns its ID. `Omit` describes the input without the generated field.

```ts
type NewTask = Omit<Task, "id">;

function createTask(id: number, input: NewTask): Task {
  return { ...input, id };
}

const task = createTask(1, {
  title: "Practise utility types",
  status: "pending",
});
```

`NewTask` keeps `title`, `status`, and the optional `dueDate`. To describe an update, start with those same fields and make each one optional.

```ts
type TaskUpdate = Partial<NewTask>;
// Equivalent to Partial<Omit<Task, "id">>

const update: TaskUpdate = { status: "done" };

// const invalidUpdate: TaskUpdate = { id: 2 }; // Type error
```

Read the nested expression from the inside out. `Omit<Task, "id">` selects the fields callers can update. `Partial` lets them supply any subset, including an empty object.

## 4. `Readonly<T>` prevents property reassignment through that type

A function that displays a task can accept a read-only view of it.

```ts
function printTask(task: Readonly<Task>): void {
  console.log(`${task.id}. ${task.title} [${task.status}]`);

  // task.title = "New title"; // Type error
}

printTask(task);
```

`Readonly<Task>` marks every top-level property as readonly. The restriction is **shallow**. If a readonly property holds a mutable array, we cannot replace the array through that property, but we can still call methods such as `push` on it. `Readonly` is a compile-time check and does not freeze the object at runtime.

## 5. `Record<Keys, Value>` defines a lookup object

Suppose we want a display label for every task status. `Record` takes the keys the object must provide and the type of the value at each key.

```ts
const statusLabels: Record<TaskStatus, string> = {
  pending: "Pending",
  done: "Completed",
};

function getStatusLabel(status: TaskStatus): string {
  return statusLabels[status];
}

getStatusLabel("done"); // "Completed"
```

Here, `TaskStatus` supplies the keys `"pending"` and `"done"`, and each label must be a string. If we add `"blocked"` to `TaskStatus`, TypeScript flags `statusLabels` until we supply a label for it.

## Quick reference

| Utility type | What it gives us | Example |
|---|---|---|
| `Partial<T>` | All properties made optional | `Partial<NewTask>` |
| `Pick<T, Keys>` | Only the selected properties | `Pick<Task, "id" \| "title">` |
| `Omit<T, Keys>` | All properties except the selected ones | `Omit<Task, "id">` |
| `Readonly<T>` | Top-level properties marked readonly | `Readonly<Task>` |
| `Record<Keys, Value>` | A lookup object with a value for each specified key | `Record<TaskStatus, string>` |

## Practice

Using the `Task` interface from the start of the chapter, define these types and values.

1. `TaskCard` contains only `id`, `title`, and `status`.
2. `TaskPatch` allows partial updates to task fields and excludes `id`.
3. `TaskSnapshot` marks all top-level task properties readonly.
4. `tasksByStatus` holds a separate array of `TaskCard` objects for each task status.

Then predict what TypeScript will flag if we include `id` in a `TaskPatch` object literal, assign a new title through a `TaskSnapshot`, or leave `done` out of `tasksByStatus`.

### Worked solution

```ts
type TaskCard = Pick<Task, "id" | "title" | "status">;
type TaskPatch = Partial<Omit<Task, "id">>;
type TaskSnapshot = Readonly<Task>;

const tasksByStatus: Record<TaskStatus, TaskCard[]> = {
  pending: [{ id: 1, title: "Review generics", status: "pending" }],
  done: [],
};

const patch: TaskPatch = { title: "Review utility types" };

const snapshot: TaskSnapshot = {
  id: 1,
  title: "Review generics",
  status: "pending",
};

// const invalidPatch: TaskPatch = { id: 2 }; // Type error. Unexpected property.
// snapshot.title = "New title";             // Type error. Title is readonly.
```

Removing `done` from the lookup also produces a type error. `Record<TaskStatus, TaskCard[]>` requires a bucket for each status, even when a bucket is empty. Both buckets accept `TaskCard[]`, so our code still decides which tasks to put in each one.