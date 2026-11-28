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
