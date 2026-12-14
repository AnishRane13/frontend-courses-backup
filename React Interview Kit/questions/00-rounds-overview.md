# Interview rounds overview

Questions from a frontend interview, grouped by type under this folder. Same kind of question lives in one file.

## Round 1: Online Assessment

**Duration:** about 90 minutes.  
**Shape:** MCQs on JavaScript fundamentals and CSS, plus a React coding section. Four questions total. Tighter than it sounds.

| # | Question | File |
| --- | --- | --- |
| 1 | Debounce for a search bar (coding) | [01-debounce-and-throttle.md](01-debounce-and-throttle.md) |
| 2 | Fix the re-rendering React component (coding) | [02-memoization-and-rerenders.md](02-memoization-and-rerenders.md) |
| 3 | CSS Grid dashboard (coding) | [03-css-grid-dashboard.md](03-css-grid-dashboard.md) |
| — | Concepts asked in that round (below) | several files |

**Concepts asked in Round 1:**

| Concept | File |
| --- | --- |
| Debounce vs throttle (search box) | [01-debounce-and-throttle.md](01-debounce-and-throttle.md) |
| What `memo` shallow-compares and where it fails | [02-memoization-and-rerenders.md](02-memoization-and-rerenders.md) |
| Why a parent re-renders children needlessly | [02-memoization-and-rerenders.md](02-memoization-and-rerenders.md) |
| What `useEffect` cleanup prevents in subscriptions | [05-useeffect-cleanup.md](05-useeffect-cleanup.md) |
| `React.lazy` + `Suspense` for a heavy route | [06-code-splitting-lazy-suspense.md](06-code-splitting-lazy-suspense.md) |
| How `key` resets component state on list reorder | [04-reconciliation-and-keys.md](04-reconciliation-and-keys.md) |

**Ideas Round 1 was testing:**

- Performance thinking behind debounce, not only the syntax
- `useMemo` against referential equality issues
- `grid-template-areas` for responsive layouts

---

## Round 2: Technical Deep Dive

**Duration:** about 1 hour.  
**Shape:** Not a quiz. A real discussion on React internals and frontend performance, with follow-ups that dig.

| # | Question | File |
| --- | --- | --- |
| 1 | Reconciliation: what happens when state changes; why `key={index}` breaks | [04-reconciliation-and-keys.md](04-reconciliation-and-keys.md) |
| 2 | When `useMemo` actually earns its cost | [02-memoization-and-rerenders.md](02-memoization-and-rerenders.md) |
| — | Measure first, code splitting, fix the real bottleneck | [07-measuring-performance.md](07-measuring-performance.md), [06-code-splitting-lazy-suspense.md](06-code-splitting-lazy-suspense.md) |

**What they wanted in Round 2:** reasoning, not API name lists. "Why does memoization help here?" mattered more than naming the hook.
