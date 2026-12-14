# Measuring Performance Before You Fix

Same theme: find the real bottleneck before you optimize.

Came up in **Round 2: Technical Deep Dive** (~1 hour). Not a quiz. A discussion with follow-ups.

---

## Discussion: Measuring first

**Ask:** A page "feels slow." How do you start?

**What they wanted:** Do not jump to `useMemo`. Ask **slow how?**

| Symptom | What it often means | Where to look |
| --- | --- | --- |
| Slow first paint / blank screen | Large JS, big images, blocked render | Lighthouse, Network, LCP |
| Slow clicks / typing feels stuck | Main thread busy, heavy re-renders | Performance tab, INP |
| Layout jumps | Images or late content without size | CLS, element dimensions |
| One interaction is janky | One subtree doing too much work | React Profiler flamegraph |

**Tools to name concretely:**

- **Web Vitals:** LCP (largest contentful paint), INP (interaction to next paint), CLS (layout shift).
- **Chrome Performance tab:** long tasks on the main thread.
- **React DevTools Profiler:** which components committed and how long they took.
- **Bundle analyzer:** what is inside the JavaScript you ship.

---

## Discussion: What "measure before you fix" looks like

**Ask:** What does measuring before fixing look like in practice?

**What to say:**

1. Reproduce the slow path once.
2. Flamegraph the **commit** in the React Profiler (or the Performance recording).
3. Find the **subtree that costs the most**, not a random child.
4. Fix that cause: fewer renders, smaller work per render, less JS on first load, virtualize a huge list, debounce a hot input.
5. Measure again. Keep the change only if the number moved.

They cared about **reasoning**, not a list of API names. "Why does this fix help this measurement?" mattered more than saying `useMemo` out of habit.

**Blind `useMemo` sweep:** usually wrong. Memoization costs a check every render. Use it where the profiler shows expensive work or where unstable props force a memoized child to re-render.
