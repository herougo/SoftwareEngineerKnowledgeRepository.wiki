Table Test

| Format   | Tag example |
| -------- | ----------- |
| Headings | =heading1=<br>==heading2==<br>===heading3=== |

### Promises

Sources:

- https://www.youtube.com/watch?v=DHvZLI7Db8E
- https://javascript.info/promise-basics
- https://javascript.info/promise-chaining
- others

- The call .catch(f) is a complete analog of .then(null, f), it’s just a shorthand

```JavaScript
p = new Promise((resolve, reject) => {  // function in promise constructor is called an executor
  console.log("Executed 1st"); // called synchronously and immediately
  resolve();
  reject(); // IGNORED: after resolve or reject is called, further calls to either are ignored
}).finally(
  () => {
     // clean-up
  }
).then(
  (result) => {
    console.log("Executed 3rd"); // Executed once after the current thread of execution
    return 0;  // returns result for future then handlers
  }, (error) => {
    console.log("Not executed");
  }
);
console.log("Executed 2nd");
```

Execute all promises and "then" when all are complete.

```JavaScript
Promise.all([
  promise1,
  promise2,
  promise3
]).then((messages) => {
  console.log(messages);
})
```

A handler, used in .then(handler) may create and return a promise. In that case further handlers wait until it settles, and then get its result.

```JavaScript
loadScript("./one.js")
  .then(script => loadScript("./two.js"))
  .then(script => loadScript("./three.js"))
  .then(script => {
    // scripts are loaded, we can use functions declared there
    one();
    two();
    three();
  });
```

### ES6 Modules

Source: https://www.youtube.com/watch?v=cRHQNNcYf6s

```JavaScript
class User {
  constructor(name) {
    this.name = name
  }
}

function printName(user) { ... }

export default User
export { printName }
```

``` JavaScript
import User, { printName } from './thing.js'
```