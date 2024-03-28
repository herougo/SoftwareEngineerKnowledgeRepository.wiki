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