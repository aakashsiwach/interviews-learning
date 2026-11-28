# React.js Interview Questions

## 1. What lifecycle methods are available in React?

Class components have lifecycle methods grouped into three phases:

- **Mounting:** `constructor()`, `static getDerivedStateFromProps()`, `render()`, `componentDidMount()`.
- **Updating:** `static getDerivedStateFromProps()`, `shouldComponentUpdate()`, `render()`, `getSnapshotBeforeUpdate()`, `componentDidUpdate()`.
- **Unmounting:** `componentWillUnmount()`.

Error boundaries can use `static getDerivedStateFromError()` and `componentDidCatch()`.

Functional components use Hooks such as `useEffect` to handle side effects and cleanup. Hooks are not lifecycle methods, but they cover many equivalent use cases.

## 2. Class components vs functional components

Class components use ES6 classes, `this`, state, and lifecycle methods. Functional components are regular functions and use Hooks such as `useState`, `useEffect`, and `useContext`.

I generally prefer functional components because they are simpler to reuse and maintain, and Hooks allow stateful logic to be shared through custom Hooks.

## 3. What are React Hooks?

Hooks are functions that let functional components use React features such as state, context, refs, and effects.

Common examples:
- `useState`: component state.
- `useEffect`: synchronize with external systems and handle side effects.
- `useContext`: consume context.
- `useRef`: hold a mutable value or DOM reference.
- `useMemo`: memoize a computed value.
- `useCallback`: memoize a function reference.

Hooks must be called at the top level of React components or custom Hooks, not inside conditions or loops.

## 4. What is the difference between useCallback and useMemo?

- `useCallback(fn, deps)` memoizes a function reference.
- `useMemo(() => value, deps)` memoizes the result of a calculation.

Use them when profiling shows that referential stability or an expensive calculation matters. They are performance optimizations, not defaults to add everywhere.

## 5. Give an example of useCallback and useMemo in a project

A practical example in a Test Case Management UI:

```jsx
const filteredCases = useMemo(() => {
  return testCases.filter((item) =>
    item.title.toLowerCase().includes(search.toLowerCase())
  );
}, [testCases, search]);

const handleSelect = useCallback((caseId) => {
  setSelectedCaseId(caseId);
}, []);
```

Here, `useMemo` avoids recalculating the filtered list unless its inputs change. `useCallback` keeps the handler reference stable when passing it to memoized child components. Use this only where it improves rendering behavior.

## 6. A React page is slow to load. How would you optimize it?

First measure the problem using browser Performance tools, React Profiler, and network inspection. Then investigate:

1. Bundle size: code splitting, lazy loading, tree shaking, remove unused dependencies.
2. Network: compress assets, optimize images, use caching and a CDN.
3. Rendering: avoid unnecessary state updates, use stable keys, virtualize long lists, memoize only measured hotspots.
4. Data: pagination, request deduplication, caching, and avoid fetching unnecessary fields.
5. Delivery: SSR/streaming where appropriate, and optimize Core Web Vitals.

I would compare before-and-after measurements rather than assume an optimization helped.

## 7. What is Redux?

Redux is a predictable state-management library. It stores shared application state in a central store and updates that state through dispatched actions handled by reducers. It is useful when many components need to share or coordinate state.

## 8. What is Redux Toolkit?

Redux Toolkit (RTK) is the recommended way to write Redux logic. It reduces boilerplate and provides utilities such as `configureStore`, `createSlice`, and `createAsyncThunk`. It also includes good defaults such as Redux DevTools integration and thunk middleware.

## 9. What are useSelector and useDispatch?

- `useSelector()` reads selected data from the Redux store and subscribes the component to relevant store updates.
- `useDispatch()` returns the dispatch function used to dispatch actions or thunks.

```jsx
const count = useSelector((state) => state.counter.value);
const dispatch = useDispatch();

<button onClick={() => dispatch(increment())}>Increment</button>
```

## 10. What is Redux Thunk?

Thunk middleware allows action creators to return functions instead of plain action objects. A thunk can perform asynchronous work and dispatch actions before and after that work.

## 11. What is Redux Saga?

Redux Saga is middleware that manages side effects using generator functions. It provides effects such as `call`, `put`, `takeEvery`, and `takeLatest`. It can be useful for complex workflows, cancellation, and orchestration, but adds concepts and setup compared with thunks.

## 12. Redux Thunk vs Redux Saga

Thunk is usually simpler and suitable for common asynchronous requests. Saga offers richer orchestration for complex workflows, concurrency, cancellation, and long-running processes. Choose based on workflow complexity; avoid adding middleware complexity without a requirement.
