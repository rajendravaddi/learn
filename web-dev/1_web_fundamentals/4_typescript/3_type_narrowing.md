# Type narrowing

In the previous chapter, `Task` had an optional `dueDate`. With strict null checking enabled, reading that property gives us `string | undefined`. We can use a string method once TypeScript knows the value is a string.

```ts
function formatDueDate(dueDate: string | undefined): string {
  // return dueDate.trim(); // Type error. dueDate might be undefined.

  if (dueDate === undefined) {
    return "No due date";
  }

  return dueDate.trim();
}
```

This is **type narrowing**. TypeScript follows our JavaScript control flow and uses checks to determine which types are possible at each point. In this example, the `undefined` case exits early, so only `string` can reach the last line.

## 1. Narrow primitive types with `typeof`

Suppose tasks can have numeric IDs or string IDs imported from another system. The type `string | number` accepts both. Use `typeof` to choose which operation to perform.

```ts
function normalizeTaskId(id: string | number): string {
  if (typeof id === "string") {
    return id.trim().toLowerCase();
  }

  return id.toString();
}

normalizeTaskId(" TASK-42 "); // "task-42"
normalizeTaskId(42);          // "42"
```

Inside the `if`, TypeScript narrows `id` to `string`. At the final `return`, only `number` remains because the string branch has already returned. A check that TypeScript uses to narrow a type is called a **type guard**.

## 2. Check for missing values explicitly

An explicit check helps when a valid value would fail a truthiness check. For example, `0` could mean a task is due today.

```ts
function describeDeadline(daysUntilDue: number | undefined): string {
  if (daysUntilDue === undefined) {
    return "No deadline";
  }

  if (daysUntilDue === 0) {
    return "Due today";
  }

  return `Days until due: ${daysUntilDue}`;
}

describeDeadline(undefined); // "No deadline"
describeDeadline(0);         // "Due today"
```

Using `if (!daysUntilDue)` for the first check would send both `undefined` and `0` down the same branch. The same issue occurs with `""` when an empty string is a meaningful value. Check for the specific value that represents absence in our code.

## 3. Narrow object unions with `in`

When each object shape has a distinct required property, we can check for that property with `in`.

```ts
interface LocalTask {
  id: number;
  title: string;
}

interface ImportedTask {
  externalId: string;
  title: string;
}

function getTaskKey(task: LocalTask | ImportedTask): string {
  if ("externalId" in task) {
    return `imported:${task.externalId}`;
  }

  return `local:${task.id}`;
}
```

TypeScript narrows `task` to `ImportedTask` in the first branch because `externalId` is required there and does not appear in `LocalTask`. The remaining branch uses `LocalTask`.

An **optional** property can be absent even when the object belongs to the type that declares it. If `externalId` were optional, the branch where the property is absent could still receive an `ImportedTask`.

## 4. Use a discriminated union when each case has its own data

The previous chapter used `TaskStatus` to describe a string field. Sometimes a status also tells us which other properties are available. For example, a completed task might always have a completion date.

```ts
interface PendingTask {
  title: string;
  status: "pending";
}

interface CompletedTask {
  title: string;
  status: "done";
  completedAt: string;
}

type Task = PendingTask | CompletedTask;

function describeTask(task: Task): string {
  if (task.status === "done") {
    return `${task.title} was completed on ${task.completedAt}`;
  }

  return `${task.title} is pending`;
}
```

Both shapes have a `status` field, and each gives it a different literal type. This shared field is the **discriminant**. Checking it narrows the **whole object**, so TypeScript knows `completedAt` is available when the status is `"done"`.

The same design catches invalid combinations when we create a task.

```ts
const pending: Task = {
  title: "Review interfaces",
  status: "pending",
};

// Type error. A task with status "done" needs completedAt.
// const completed: Task = { title: "Review unions", status: "done" };
```

## 5. Check that we handled every case with `never`

A `switch` works well when a discriminated union has several cases. After we handle every case and return from each branch, TypeScript narrows the remaining value to `never`.

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected task state: ${JSON.stringify(value)}`);
}

function summarizeTask(task: Task): string {
  switch (task.status) {
    case "pending":
      return `${task.title} is pending`;

    case "done":
      return `${task.title} was completed on ${task.completedAt}`;

    default:
      return assertNever(task);
  }
}
```

If we add a `"blocked"` variant to `Task`, TypeScript flags `assertNever(task)`. The default branch can now receive a blocked task, and that value cannot be passed to a parameter of type `never`. This is called **exhaustiveness checking**.

## 6. Practice

Add a blocked task to the union.

```ts
interface BlockedTask {
  title: string;
  status: "blocked";
  reason: string;
}

type Task = PendingTask | CompletedTask | BlockedTask;
```

With the updated `Task` alias, look at `summarizeTask` before making any changes. Which line should TypeScript flag? Then update the function so a blocked task includes its `reason` in the returned string.

### Worked solution

```ts
function summarizeTask(task: Task): string {
  switch (task.status) {
    case "pending":
      return `${task.title} is pending`;

    case "done":
      return `${task.title} was completed on ${task.completedAt}`;

    case "blocked":
      return `${task.title} is blocked because ${task.reason}`;

    default:
      return assertNever(task);
  }
}

summarizeTask({
  title: "Deploy the demo",
  status: "blocked",
  reason: "the build is failing",
});
// "Deploy the demo is blocked because the build is failing"
```

Before we add the `"blocked"` branch, `assertNever(task)` receives a `BlockedTask` in the default branch and fails the type check. Adding the branch gives us access to `reason` there and leaves no variants for the default branch.