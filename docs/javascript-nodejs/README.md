# JavaScript & Node.js Interview Questions

## 1. Have you worked with Node.js?

Yes. I have worked with Node.js and Express on backend APIs, including the Test Case Management project. The backend used PostgreSQL and Redis, with Playwright tests supporting the application. My broader backend experience also includes Python/FastAPI and Java/Spring Boot.

## 2. What is the Event Loop?

Node.js runs JavaScript callbacks on a main call stack and uses the event loop to coordinate asynchronous work. Operations such as timers and I/O are handled by the runtime; their callbacks are scheduled into queues/phases. The event loop runs callbacks when the call stack is available.

## 3. Explain the execution order of console.log, setTimeout, setImmediate, Promise, and process.nextTick

For this example, assume CommonJS code running at the top level in Node.js:

```js
console.log("A");

setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));

Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));

console.log("B");
```

Typical order:
1. `A`
2. `B`
3. `nextTick`
4. `promise`
5. `timeout` and `immediate` — their relative order at top level is not guaranteed.

Important: `process.nextTick()` callbacks are processed before Promise microtasks in the usual Node.js scheduling model. The relative order of a zero-delay timer and `setImmediate()` depends on context and runtime timing. Inside an I/O callback, `setImmediate()` generally runs before a timer scheduled there.

## 4. What is a closure?

A closure is a function bundled with references to variables from its outer lexical scope. It allows a function to access those variables even after the outer function has returned.

```js
function createCounter() {
  let count = 0;

  return function increment() {
    count += 1;
    return count;
  };
}

const counter = createCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

The returned function retains access to `count`.

## 5. What are Stack Memory and Heap Memory?

The stack manages function execution contexts, local execution state, and call frames. The heap stores dynamically allocated objects and data whose lifetime is not simply tied to one function call.

In JavaScript, primitive values and object references may be represented in implementation-specific ways, so avoid claiming every variable has a fixed physical location.

## 6. What is Heap Memory?

Heap memory is a memory area used by the JavaScript runtime for dynamically allocated objects, arrays, functions, and related data. The garbage collector can reclaim objects that are no longer reachable.

## 7. How does Garbage Collection work in Node.js?

Node.js uses the V8 garbage collector. It identifies objects that are reachable from roots such as active stack references and global references, and reclaims memory for objects that are no longer reachable.

V8 uses generational collection: short-lived objects are commonly allocated in the young generation, while longer-lived objects may be promoted. Developers should avoid unintended references, unbounded caches, and event listeners that are never removed.

## 8. What is a Promise?

A Promise represents the eventual completion or failure of an asynchronous operation. It lets us chain work using `.then()`, handle errors with `.catch()`, and run cleanup with `.finally()`.

## 9. What are the three states of a Promise?

- **Pending:** initial state; operation has not settled.
- **Fulfilled:** operation completed successfully.
- **Rejected:** operation failed.

A settled Promise is either fulfilled or rejected.

## 10. What are the different Promise methods?

Instance methods:
- `then()`: handle fulfillment (and optionally rejection).
- `catch()`: handle rejection.
- `finally()`: run cleanup regardless of outcome.

Static methods:
- `Promise.all()`
- `Promise.allSettled()`
- `Promise.race()`
- `Promise.any()`
- `Promise.resolve()`
- `Promise.reject()`

## 11. Promise.all vs allSettled vs race vs any

| Method | Behavior |
|---|---|
| `Promise.all()` | Fulfills when all fulfill; rejects as soon as one rejects. |
| `Promise.allSettled()` | Waits for all to settle and returns each outcome. |
| `Promise.race()` | Settles with the first Promise to settle, fulfillment or rejection. |
| `Promise.any()` | Fulfills with the first fulfillment; rejects with AggregateError if all reject. |

Example:

```js
const results = await Promise.all([
  fetchUser(),
  fetchInvoices()
]);
```

Use `all` when every result is required. Use `allSettled` when each outcome must be reported independently.
