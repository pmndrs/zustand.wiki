As your project grows with varied forms of data, you might want to keep your files small and manageable. 
Like `combineReducers` in Redux, you can split your store into various functions that will be able to access each other, keeping track of global state. 

```jsx
export type StoreSlice<T extends object, E extends object = T> = (
  set: SetState<E extends T ? E : E & T>,
  get: GetState<E extends T ? E : E & T>
) => T;

interface IBearSlice {
  eatFish: () => void;
}

const createBearSlice: StoreSlice<IBearSlice, IFishSlice> = (set, get) => ({
  eatFish: () =>
    set((prev) => ({ fishes: prev.fishes > 1 ? prev.fishes - 1 : 0 })),
  sayHello: () => {
    console.log(`hello ${get().fishes} fishes`);
  },
});

interface IFishSlice {
  fishes: number;
}

const createFishSlice: StoreSlice<IFishSlice> = (set, get) => ({
  fishes: 10,
});

const createRootSlice = (set: SetState<any>, get: GetState<any>) => ({
  ...createBearSlice(set, get),
  ...createFishSlice(set, get),
});

const useStore = create(createRootSlice);

function App() {
  const fishes = useStore((state) => state.fishes);
  const eatFish = useStore((state) => state.eatFish);

  return (
    <div className="App">
      <p>Fishes : {fishes}</p>
      <p>
        <button onClick={eatFish}>Eat</button>
      </p>
    </div>
  );
}
```

Look at this code working in a structure with different files:   
https://codesandbox.io/s/new-dawn-vl03k?file=/src/App.js

______

Here is the practice for TypeScript users: 

https://github.com/pmndrs/zustand/issues/508#issue-951331506

https://codesandbox.io/s/nostalgic-voice-3knvd?file=/src/App.js


