# Memoization and Re-renders

Same theme: referential equality, `useMemo`, `React.memo`, and why children re-render.

Came up in **Round 1** (coding + concepts) and **Round 2** (when `useMemo` is worth it).

---

## Coding: Fix the laggy React component

**Ask:** A component is noticeably laggy because an array prop is recreated every render. Find it and fix it.

```jsx
// before: new array every render defeats memoization
<Chart data={[...points]} />

// after: recompute only when points change
const data = React.useMemo(() => [...points], [points]);
<Chart data={data} />
```

**What goes wrong:**

- `[...points]` makes a **new array** on every render, even if `points` did not change.
- If `Chart` is wrapped in `React.memo`, that new array still fails the shallow prop check, so `Chart` re-renders every time.
- `useMemo` keeps the same array reference until `points` changes.

---

## Discussion: What does `React.memo` shallow-compare, and where does it fail?

**Ask:** What does `memo` compare, and when does it not help?

**What to say:**

- `React.memo` does a **shallow compare** of props: same reference and primitive value → skip re-render.
- It fails when you pass a **new object, array, or function** every render (`{}`, `[]`, `() => {}`, `[...x]`).
- It also fails if a parent re-renders and you did not memoize the child, or if you memoize the child but keep giving it unstable props.
- Memo does not deep-compare nested objects.

---

## Discussion: How would you find why a parent re-renders children needlessly?

**Ask:** How do you track down needless child re-renders?

**What to say:**

1. Open **React DevTools Profiler**. Record an interaction.
2. See which children committed and why ("props changed", "parent rendered", "hooks changed").
3. Check whether props are new by reference even when the data looks the same.
4. Fix the cause: move state down, split the component, stabilize props with `useMemo` / `useCallback`, or wrap an expensive child in `memo`.
5. Measure again. Do not sprinkle `useMemo` everywhere first.

---

## Discussion: When does `useMemo` actually earn its cost?

**Ask:** When is `useMemo` worth it, and when is it waste?

Came up in **Round 2: Technical Deep Dive**.

```js
// bad: memoizing a cheap computation adds overhead for nothing
const label = useMemo(() => user.name.toUpperCase(), [user.name]);

// good: stabilizing a prop passed to a memoized heavy child
const sorted = useMemo(
  () => [...rows].sort(comparator), // e.g. 10k rows
  [rows, comparator]
);
```

**What they wanted:**

- Memoization is a **cache**. Every render you pay a dependency check and you keep memory for the cached value.
- It pays off when:
  - the work is **actually expensive**, or
  - you need a **stable reference** so a memoized child does not re-render.
- It does **not** pay off for cheap work like `toUpperCase()` on a short string.
- Prefer reasoning ("why does memoization help here?") over just naming the hook.
