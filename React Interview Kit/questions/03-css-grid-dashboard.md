# CSS Grid Dashboard Layout

Same theme: responsive layout with CSS Grid, especially `grid-template-areas`.

Came up in **Round 1: Online Assessment**.

---

## Coding: Responsive dashboard with CSS Grid

**Ask:** Build a responsive dashboard layout using CSS Grid.

**Idea they test:** `grid-template-areas` for a clear desktop layout, then a media query that stacks the areas on small screens.

```css
.dashboard {
  display: grid;
  grid-template-areas:
    "nav nav"
    "side main";
  grid-template-columns: 240px 1fr;
}

.nav  { grid-area: nav; }
.side { grid-area: side; }
.main { grid-area: main; }

@media (max-width: 768px) {
  .dashboard {
    grid-template-areas:
      "nav"
      "side"
      "main";
    grid-template-columns: 1fr;
  }
}
```

**What to say:**

- Desktop: nav spans the top; side and main sit in a second row (`240px` + `1fr`).
- Mobile: one column. Areas stack as nav → side → main.
- Named areas make the layout readable and easy to rearrange in a media query without rewriting lots of placement rules.

**Related concepts:** `display: grid`, `grid-template-columns`, `grid-template-areas`, `grid-area`, responsive breakpoints.
