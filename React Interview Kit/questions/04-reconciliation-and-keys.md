# Reconciliation and Keys

Same theme: what React does on a state change, and how `key` controls identity.

Came up in **Round 1** (concepts) and **Round 2** (deep dive on reconciliation).

---

## Discussion: Walk me through what React does when state changes

**Ask:** Walk me through what React does when state changes.

**Expected path:**

1. A state update is scheduled.
2. React **re-renders**: your component function runs again and returns a new element tree (the Virtual DOM description).
3. React **diffs** (reconciles) that tree against the previous one.
4. It commits the **smallest set of real DOM updates** that match the new tree.

Say it in plain words: React does not wipe the whole page. It compares trees and patches only what changed.

---

## Discussion: Why does `key={index}` break on reorders?

**Ask:** Why is using the array index as `key` a problem when the list can reorder or delete items?

This follow-up separates juniors from mids.

**What to say:**

- React matches list children by **key**.
- If keys are indices `0, 1, 2, …` and you delete row 0, every later row gets a new index key.
- React thinks "row 0's content changed, row 1's content changed, …" instead of "remove one item."
- So it can **repaint N rows** instead of removing one.
- Worse: **component state follows the key**. An open dropdown on the old row 2 can jump to the wrong row after a delete or reorder, because that key now points at different data.

**Rule:** Prefer a stable id from your data (`key={item.id}`), not the position in the array.

---

## Discussion: How `key` resets component state on list reorder

**Ask:** How can changing `key` reset component state?

**What to say:**

- React treats a different key as a **different component instance**.
- Mount a new one, unmount the old one → local state, effects, and DOM for that subtree start fresh.
- Useful on purpose: remount a form when the selected user id changes (`key={userId}`).
- Dangerous by accident: index keys on a sortable list move state to the wrong item.

Same idea as the reorder bug: keys are identity, not decoration.
