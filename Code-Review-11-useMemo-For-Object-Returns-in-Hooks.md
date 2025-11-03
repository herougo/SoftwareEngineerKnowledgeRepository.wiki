Summary: this code uses useMemo and React.memo to make sure different instances of Child aren't both rendered when one of the counts changes.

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