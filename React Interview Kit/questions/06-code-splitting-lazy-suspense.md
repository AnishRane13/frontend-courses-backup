# Code Splitting with React.lazy and Suspense

Same theme: load less JavaScript up front by splitting routes and heavy widgets.

Came up in **Round 1** (concepts) and **Round 2** (performance discussion).

---

## Discussion: React.lazy + Suspense for a heavy route

**Ask:** How would you code-split a heavy route with `React.lazy` and `Suspense`?

**What to say:**

- Put the route component in a **dynamic import** so it is not in the main bundle.
- Wrap it in `<Suspense fallback={...}>` so React can show a loading UI while the chunk downloads.
- Start with **route-level** splitting. That usually cuts the most from first load.
- Then split **heavy widgets** (charts, editors, rich text) that only some screens need.

```jsx
const ReportsPage = React.lazy(() => import("./ReportsPage"));

function App() {
  return (
    <Suspense fallback={<p>Loading…</p>}>
      <Routes>
        <Route path="/reports" element={<ReportsPage />} />
      </Routes>
    </Suspense>
  );
}
```

**Round 2 nuance they liked:**

- Route-level first.
- Component-level next for charts, PDF viewers, map libraries.
- Do not invent splits everywhere. Split where the bundle analyzer shows real weight.
