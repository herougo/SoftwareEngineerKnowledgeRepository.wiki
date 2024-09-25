(following tutorial mentioned in the React page)

Hooks

- released in 16.8 (Feb 2019)
- allow React feature use (i.e. componentDidMount) without writing classes
- helps with code organization

Example Hook

```JavaScript
import React, {useState} from 'react'

function HookCounter() {
  const [count, setCount] = useState(0)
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

### useContext

with hooks, the consumption is simpler

```JavaScript
// App.js (same as before)
...
    <UserContext.Provider value={{user, setUser}} ...
    </UserContext.Provider>
...

// ComponentE
...
import { UserContext, ChannelContext } from 'App'

function ComponentE() {
  const {user, setUser} = useContext(UserContext)
  const {channel, setChannel} = useContext(ChannelContext)

  return (
    <div>
      {user} - {channel}
    </div>
  )
}
```

### useReducer

- useReducer -> hook used for state management (alternative to useState)
- note: useState is built using useReducer

```JavaScript
const initialState = 0
const reducer = (state, action) => {
  switch (action) {
    case 'increment':
      return state + 1
    ...
  }
}

function CounterOne() {
  const [count, dispatch] = userReducer(reducer, initialState)
  <button> onClick={() => dispatch("increment")}>Increment</button>
}
```

useReducer with fetching data

```JavaScript
const reducer = (state, action) {
  switch (action.type) {
    case 'FETCH_ERROR':
      return {
         loading: false, post: {}, error: 'Something went wrong!'
      }
    ...
  }

useEffect(() => {
  axios
    .get('...')
    .then(response => {
      dispatch({type: 'FETCH_SUCCESS', payload: response.data})
    })
    .catch(error => {
      dispatch({type: 'FETCH_ERROR'})
    }
}, [])
```

#### When to use useState vs useReducer

| Scenario | useState | useReducer |
| -------- | -------- | ---------- |
| type of state | number, string, boolean | object or array |
| number of state transitions | 1-2 | too many |
| related state transitions | No | Yes |
| business logic | none | complex business logic |
| local vs global | local | global |

Note on local vs global: useReducer avoids passing multiple state transition functions through context, so it's better for global.

### React.memo

A higher order component which prevents a functional component from being re-rendered if the props or state do not change.

```JavaScript
export default React.memo(Button)
```

### useCallback

- useCallback: a hook that will return a memoized version of the callback function that only changes if one of the dependencies has changed
  - helps with preventing unnecessary renders

Problem Below

- Button re-renders every time the parent re-renders because the incrementAge is a "new" function with respect to its reference
  - solution: useCallback

```JavaScript
function ParentComponent(props) {
  ...
  const incrementAge = () => {
    setAge(age + 1)
  }
  ...
  <Button handleClick={incrementAge} ...
  ...
}
```

Example useCallback use

```JavaScript
...
  const incrementAge = useCallback(() => {
    setAge(age + 1)
  }, [age])
...
```

### useMemo

- useMemo: like useCallback, but for constant computed values (e.g. `const isEven = count % 2 === 0`)
  - helps with responsiveness when using expensive operations

Example

- slowIsEven is the cached value unless `count` changes

```JavaScript
...
  const slowIsEven = useMemo(() => {
    slowOperation()
    return count % 2 === 0
  }, [count])
...
```


### useRef

- allows one to access elements in the DOM (or any mutable value)
  - also, it will persist through renders without causing new renders

```JavaScript
function FocusInput() {
  const inputRef =  useRef(null)

  useEffect(() => {
    inputRef.current.focus()
  })

  return <input ref={inputRef} type='text' />
}
```

```JavaScript
...
  useEffect(() => {
    intervalRef.current = setInterval(() => {
      setTimer(prevTimer => prevTimer + 1)
    }, 1000)  // setInterval calls function every second
    return clearInterval(intervalRef.current)
  }, [])
  return (
    <div>
      Hook Timer - {timer}
      <button onClick={() => clearInterval(intervalRef.current)}>Clear Hook Timer</button>
    </div>
  )
```

### Custom Hooks

You can define custom hooks to break up code into reusable modules.

Example 1: useCountDocumentTitle

```JavaScript
function useCountDocumentTitle(count) {
  useEffect(() => {
    document.title = `Count: ${count}`
  }, [count])
}
```

Example 2: useCounter

```JavaScript
function useCounter() {
  ...
  return [count, increment, decrement, reset]
}
```

Example 3: useInput

```JavaScript
function useInput(initialValue) {
  const [value, setValue] = setState(initialValue)
  const reset = () => {
    setValue(initialValue)
  }
  const bind = {
    value,  // shorthand syntax for -> value: value
    onChange: e => {
      setValue(e.target.value)
    }
  }
  return [value, bind, reset]
}

// MyComponent.js
<input {...bind} type='text'/>
```

### Style Guide

- useX for custom hook X