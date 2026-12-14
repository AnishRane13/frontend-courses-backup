# Debounce and Throttle

Same theme: controlling how often work runs when the user types or scrolls fast.

Came up in **Round 1: Online Assessment** (~90 minutes, 4 questions).

---

## Coding: Debounce for a search bar

**Ask:** Implement debouncing for an input that fires API calls on every keystroke.

**Why they ask:** Without debounce, every keystroke is a network call. They want performance thinking, not only the syntax.

```js
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// usage
const onSearch = debounce((q) => fetchResults(q), 300);
input.addEventListener("input", (e) => onSearch(e.target.value));
```

**What to say:**

- Debounce waits until the user pauses, then runs once.
- Each new keystroke cancels the previous timer and starts a new one.
- A search box usually wants debounce (one call after typing stops), not a call on every key.

---

## Discussion: Debounce vs throttle (search-box example)

**Ask:** What is the difference between debounce and throttle? Use a search box as the example.

| | Debounce | Throttle |
| --- | --- | --- |
| Idea | Run after things go quiet | Run at most once per interval |
| Search box | Wait ~300ms after the last keystroke, then fetch | Fetch at most once every 300ms while typing |
| Better for search? | Usually yes | Rarely for type-ahead search |

**What to say:**

- Debounce: "call me once the user has stopped typing."
- Throttle: "call me at a steady rate while the event keeps firing" (scroll, resize, drag).
- For search, debounce cuts useless mid-word requests. Throttle still fires while the user is typing.
