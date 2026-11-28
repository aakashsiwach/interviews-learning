# Practical Coding Questions

## 1. Explain Event Loop output

```js
console.log("start");

setTimeout(() => console.log("timeout"), 0);
setImmediate(() => console.log("immediate"));

Promise.resolve().then(() => console.log("promise"));
process.nextTick(() => console.log("nextTick"));

console.log("end");
```

At CommonJS top level, `start` and `end` are synchronous, then `nextTick`, then the Promise microtask. The relative order of `timeout` and `immediate` is not guaranteed at top level.

## 2. Implement a closure-based counter

```js
function createCounter(initialValue = 0) {
  let count = initialValue;

  return {
    increment() {
      count += 1;
      return count;
    },
    getValue() {
      return count;
    }
  };
}

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.getValue());  // 2
```

## 3. Redis caching in Node.js

See [Backend & APIs](../backend-apis/README.md#8-how-would-you-use-redis-in-an-invoice-management-system) for a cache-aside implementation with a database fallback and TTL.

## 4. Parameterized SQL query

```js
const result = await pool.query(
  "SELECT id, name FROM employees WHERE email = $1",
  [email]
);
```

## 5. Configure a dynamic Node.js port

```js
const port = Number(process.env.PORT) || 3000;
app.listen(port, () => console.log(`Listening on ${port}`));
```

## 6. Promise methods example

```js
const tasks = [loadUser(), loadInvoices(), loadSettings()];

const [user, invoices, settings] = await Promise.all(tasks);
```

Use `Promise.allSettled(tasks)` when every task outcome is needed even if some fail; `Promise.race(tasks)` for the first settled outcome; and `Promise.any(tasks)` for the first successful outcome.
