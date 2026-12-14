# useEffect Cleanup and Subscriptions

Same theme: what the cleanup function prevents when you subscribe to something outside React.

Came up in **Round 1: Online Assessment** (concepts asked in that round).

---

## Discussion: What does `useEffect` cleanup prevent in subscriptions?

**Ask:** What does the cleanup function in `useEffect` prevent when you set up a subscription?

**What to say:**

- Effects often subscribe to something: `addEventListener`, WebSocket, `setInterval`, an external store.
- Cleanup runs when the component unmounts, and before the effect re-runs after dependency changes.
- Without cleanup you get **leaks and stale updates**:
  - listeners keep firing after the component is gone
  - intervals keep running
  - a late async response can call `setState` on an unmounted tree (or update the wrong version of the UI)
- Cleanup is where you unsubscribe, remove the listener, clear the timer, and abort the fetch.

```js
useEffect(() => {
  const onResize = () => setWidth(window.innerWidth);
  window.addEventListener("resize", onResize);

  return () => {
    window.removeEventListener("resize", onResize);
  };
}, []);
```

**One line for the interview:** Cleanup tears down the subscription so the old effect does not keep talking to a component that has already moved on.
