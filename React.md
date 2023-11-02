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

### npx

```
npx create-react-app <project_name>
```

Creates a project with the following (and more):

- public/index.html
  - shouldn't need to modify this file
- public/manifest.json
- package.json
  - contains dependencies
- src

### Components

- You can create class and functional components
- Tip: use functional components as much as possible
  - why?
    - Easier to understand (no added complexity of lifecycle methods, state, and this binding)
    - Better performance
    - Easier to test
    - source: https://www.geeksforgeeks.org/why-it-is-recommended-to-use-functional-components-over-class-components/

### Keyboard Shortcuts

- install the "JS JSX Snippets Extension" in VS Code

1) rfc + tab -> functional component
2) rcc + tab -> class component

### Class Components

Use

```JavaScript
<Welcome name="Bruce">
  <div>child</div>
</Welcome>
```

Definition

```JavaScript
import React, { Component } from 'react';

class Welcome extends Component {
    render() {
        return (
            <div>
                <h1>Hello {this.props.name}</h1>
                {this.props.children}
            </div>
        );
    }
}

export default Welcome;
```

### Functional Components

Use

```JavaScript
<Hello name="Bruce">
  <div>child</div>
</Hello>
```

Definition

```JavaScript
import React from 'react';

const Hello = (props) => {  // can omit props on this line if not needed
    return (
        <div>
            <h1>Hello {props.name}</h1>
            {props.children}
        </div>
    );
}

export default Hello;
```