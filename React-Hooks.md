(following tutorial mentioned in the React page)

Hooks

- released in 16.8 (Feb 2019)
- allow React feature use without writing classes
- helps with code organization

Example Hook

```JavaScript
import React, {useState} from 'react'

function HookCounter() {
  const {count, setCount} = useState(0)
  return (
    <button onClick={() => setCount(prevCount => prevCount + 1)}>Count {count}</button>
  )
}
```

Rules of Hooks

- only call at the top level
  - don't call them inside loops, conditions, or nested functions
- only call hooks from React functions
  - i.e. custom hooks or functional components

### useEffect

- **useEffect**: lets you perform side effects in functional components
  - close replacement for componentDidMount, componentDidUpdate, and componentWillUnmount

```JavaScript
function HookCounter() {
  const {count, setCount} = useState(0)
  useEffect(() => {
    console.log("I'm running once at every render")
  })
  useEffect(() => {
    console.log("I'm running once at component MOUNT")
    const cleanupFunc = () {
      console.log("I'm running once at component UNMOUNT")
    }
    return cleanupFunc
  }, [])
  useEffect(() => {
    document.title = `You clicked ${count} times`
  }, [count]) // only run when count is updated
  return (
    <button onClick={() => setCount(prevCount => prevCount + 1)}>Count {count}</button>
  )
}
```

### Context

with hooks, the consumption is simpler

```JavaScript
// App.js (same as before)
...
    <UserContext.Provider ...
    </UserContext.Provider>
...

// ComponentE
...
import { UserContext, ChannelContext } from 'App'

function ComponentE() {
  const user = useContext(UserContext)
  const channel = useContext(ChannelContext)

  return (
    <div>
      {user} - {channel}
    </div>
  )
}



```



Questions

- does the context need to be defined in App.js for useContext?