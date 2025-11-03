Summary: this code uses useMemo and React.memo to make sure different instances of Child aren't both rendered when one of the counts changes. Note that both useMemo and React.memo are needed to achieve this goal!

```JavaScript
import React from 'react';
import { useState, useCallback, useMemo } from 'react'

function useCountState() {
  const [count, setCount] = useState(0);
  
  // const increment = useCallback(() => setCount((c) => c+1), [count]);
  // const decrement = useCallback(() => setCount((c) => c-1), [count]);
  const increment = () => setCount((c) => c+1);
  const decrement = () => setCount((c) => c-1);
  
  const result = useMemo(() => {
    return {count, increment, decrement};
  }, [count]);
  // const result = {count, increment, decrement};
  return result;
}

function Child({myid, data}) {
  console.log('Child ' + myid);
  
  return (
    <div>
      <h1>Hello, World!</h1>
      <div>
        <button onClick={data.increment}>
          count {data.count}
        </button>
      </div>
    </div>
  );
}

Child = React.memo(Child);

function Stuff() {
  console.log('Stuff')
  
  const data1 = useCountState();
  const data2 = useCountState();
  
  return (
    <div>
      <Child myid={0} data={data1} />
      <Child myid={1} data={data2} />
    </div>
  );
}

function App() {
  console.log('App');

  return (
    <Stuff></Stuff>
  )
}

export default App
```

Similarly, you can do this with React Redux to abstract away Redux.

```JavaScript
import React, { useMemo } from 'react'
import { useSelector, useDispatch } from 'react-redux'
import { decrement, increment } from './counterSlice'

const useCountGlobalState = () => {
  // abstracts away Redux useSelector and useDispatch
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.value);

  const dispatchIncrement = () => dispatch(increment());
  const dispatchDecrement = () => dispatch(decrement());

  return useMemo(() => {
    return {count, increment: dispatchIncrement, decrement: dispatchDecrement};
  }, [count]);
}

function Child({data}) {
  return (
    <div>
      <h1>Hello, World!</h1>
      <div>
        <button onClick={data.increment}>
          count {data.count}
        </button>
      </div>
    </div>
  );
}

function Parent() {
  let data = useCountGlobalState();

  return (
    <Child data={data}/>
  );
}
```

### Review

Improvement (from ChatGPT): useCallback

```JavaScript
const useCountGlobalState = () => {
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.value);

  const dispatchIncrement = useCallback(() => dispatch(increment()), [dispatch]);
  const dispatchDecrement = useCallback(() => dispatch(decrement()), [dispatch]);

  return useMemo(() => ({
    count,
    increment: dispatchIncrement,
    decrement: dispatchDecrement
  }), [count, dispatchIncrement, dispatchDecrement]);
};
```