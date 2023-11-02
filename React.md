# YouTube Playlist by codevolution

### Source

- (YouTube Playlist by codevolution): https://www.youtube.com/playlist?list=PLC3y8-rFHvwgg3vaYJgHGnModB54rxOk3

### Prerequisites

- HTML, CSS, and JavaScript fundamentals
- ES6 - let and const, arrow functions, template literals, default parameters, object literals, rest and spread operators, and destructuring assignment
- JavaScript - 'this' keyword, filter, map, and reduce

```JavaScript
let myFunction = (a, b) => a * b;                  // arrow function
let text = `Welcome ${firstName}, ${lastName}!`;   // template literals (use back-ticks)
const candidate = {                                // object literal
  title: "Mr.",
  firstname: "Tanka"
};
const candidate2 = {...candidate, firstname: "Guy"}// spread operator
function sum(...theArgs) {                         // rest operator
  let total = 0;
  for (const arg of theArgs) {
    total += arg;
  }
  return total;
}
var x, y;
[x, y] = [10, 20];                                 // destructuring assignment
```