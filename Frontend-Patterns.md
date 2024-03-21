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