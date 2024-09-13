## Cards

### Cards with Aligned Footers

2 cards, both same height with footers that we want to align at the bottom

```CSS
.cards {
  display: flex;
}
.card {
  display: flex;
  flex-direction: column;
}
.card__body {
  flex-grow: 1;
}
/* card__footer has flex-grow 0 (default) */
```

## Layouts

### Holy Grail Layout

```
    HEADER

NAV ARTICLE ASIDE

    FOOTER
```

Source: https://www.youtube.com/watch?v=lbTvAYGUxP4

```CSS
.flex-main {
  display: flex;
}
.flex-nav {
  flex: 1 1 5rem;
}
.flex-article {
  flex: 3 3;
}
.flex-aside {
  flex: 1 1 5rem;
}

@media (max-width: 540px) {
  .flex-main {
    flex-direction: column;
  }
}
```

### Content with "Constant Length" Sidebar

```CSS
.main-with-sidebar {
  display: flex;
  flex-wrap: wrap;
}
.main-with-sidebar > :first-child {
  flex-basis: 500px;
  flex-grow: 9999;
}
.main-with-sidebar > :last-child {
  flex-basis: 300px;
  flex-grow: 1; /* make sure it grows on 2nd row */
}
```

### Responsive Navbar Menu (Hamburger at Small Screen Sizes)

Inspired by

- Kevin Powell's sliding behaviour: https://www.youtube.com/watch?v=8QKOaTYvYUA
- Web Dev Simplified for everything else: https://youtu.be/At4B7A4GOPg

[See Code (Without Padding and Font Sizing)](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Frontend-Patterns-Responsive-Navbar)

## Simple Layout

### Evenly Distributed Columns

```CSS
.even-columns-flex {
  display: flex;
}
.even-columns-flex > * {
  flex-basis: 100%;
}

.even-columns-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
}
```

### Evenly Distributed Columns With Minimum Column Size

```CSS
.grid {
  --min-col-size: 200px;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(var(--min-col-size), 1fr));
}
```

Explanation

- minmax
    - takes in 2 arguments minmax(min, max)
    - Defines a size range greater than or equal to min and less than or equal to max.
    - if max < min, then max is ignored and minmax(min,max) is treated as min.
    - e.g. minmax(30%, 70%) 1fr 1fr -> 70% 1fr 1fr
    - minmax(30%, 70%) minmax(30%, 70%) 1fr -> 246px 246px 8px (3rd using minimum size for the content)
    - What exactly does it do? I don't know!
- auto-fill
    - If the grid container has a definite or maximal size in the relevant axis, then the number of repetitions is the largest possible positive integer that does not cause the grid to overflow its grid container.

### Wrapper/Container

```CSS
.wrapper {
  margin-right: auto; /* centres the content */
  margin-left:  auto;
  max-width: 960px;
  padding-right: 10px; /* make sure content isn't next to the edge */
  padding-left:  10px;
}
```

### Centre a Div

Flexbox

```CSS
.container {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

Grid

```CSS
.container {
  display: grid;
  place-content: center; /* shorthand for align-content and justify-content
                            (1 value means set both to be that value). */
}
```
Margin
```CSS
.element {
  margin-inline: auto;
}
```

### Left and Right Aligned Divs

For example, have icon and title aligned to the left and buttons aligned on the right.

```HTML
<div class="left-right-aligned">
  <div>
    <img />
    <p>Stuff</p>
  </div>
  <div>
    <button>Hi</button>
  </div>
</div>

```

```CSS
.left-right-aligned {
  display: flex;
  justify-content: space-between;
}
```

## CSS Code Patterns

### Colour Reuse Within a Div

```CSS
.summary-item[data-item-type="accent1"] {
  --item-color-hsl: var(--clr-hsl-accent1);
}
.summary-item__title {
  color: hsl(var(--item-color-hsl), 0.5);
}
```

### Column of Spaced Content

```CSS
.grid-flow {
  display: grid;
  direction: column;

  gap: 1rem;
}

.grid-flow[data-spacing="large"] {
  gap: 2rem;
}
```
### Colour SVG

```CSS
.summary-icon {
  stroke: hsl(var(--item-color));
}

<svg class="summary-icon" ... />
```

### Separate Icon and Text with Gap

```CSS
<div class="flex-group">
  <svg ... />
  <h3 ... ></h3>
</div>

.flex-group {
  display: flex;
  align-items: center;
  gap: .5rem;
  flex-wrap: wrap;
}
```

Question: Why do it this way?