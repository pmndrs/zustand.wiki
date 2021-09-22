As your project grows with varied forms of data, you want might want to keep your files small and manageable. 
Like `combineReducers` in Redux, you can split your store into various functions that will be able to access each other, keeping track of global state. 

```jsx

import create from 'zustand'

const createBearSlice = (set, get) => ({
   eatFish: () => set((prev) => ({ fishes: prev.fishes > 1 ? prev.fishes - 1 : 0}))
})

const createFishSlice = (set, get) => ({
   fishes: 10
})

const useStore = create( (set, get) => ({
    ...createBearSlice(set, get),
    ...createFishSlice(set, get)
}))

function App() {

  const fishes = useStore(state => state.fishes);
  const eatFish = useStore(state => state.eatFish);

  return (
    <div className="App">
      
      <p>Fishes : {fishes}</p>
      <p><button onClick={eatFish}>Eat</button></p>
    
    </div>
  );
}

export default App;
```

Look at this code working in a structure with different files:   
https://codesandbox.io/s/new-dawn-vl03k?file=/src/App.js

______

Here is the practice for TypeScript users: 

https://github.com/pmndrs/zustand/issues/508#issue-951331506

https://codesandbox.io/s/nostalgic-voice-3knvd?file=/src/App.js


