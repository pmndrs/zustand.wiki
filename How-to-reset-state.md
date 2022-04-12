## The following pattern can be used to reset the state to its initial value.

```typescript
//define types for state values and actions separately

type State = {
  salmon: number;
  tuna: number;
};

type Actions = { 
  addSalmon: (qty: number) => void; 
  addTuna: (qty: number) => void; 
  reset: () => void 
};

//define the initial state
const initalState: State = {
  salmon: 0;
  tuna: 0;
};

//create store
const useSlice = create<State & StateActions>((set, get) => ({
  ...initialState,

  addSalmon: (qty: number) => {
    set({ salmon: get().salmon + qty });
  },
	
  addTuna: (qty: number) => {
    set({ tuna: get().tuna + qty });
  },
	
  reset: () => {
    set({ ...initialState })
  },
}));
```

***

## Resetting multiple stores at once instead of individual stores
(inspired from [here](https://github.com/pmndrs/zustand/issues/271)) We can create a wrapper method for create and keep a track of reset callbacks which we can loop through and execute.
```typescript
import actualCreate, { GetState, SetState, State, StateCreator, StoreApi, UseBoundStore } from 'zustand';

const resetters: (() => void)[] = [];

export const create: typeof actualCreate = <TState extends State>(
  createState: StateCreator<TState, SetState<TState>, GetState<TState>, any> | StoreApi<TState>
): UseBoundStore<TState, StoreApi<TState>> => {
  const slice = actualCreate(createState);
  const initialState = slice.getState();

  const resetter = () => {
    slice.setState(initialState, true);
  };
  resetters.push(resetter);

  return slice;
};

export const resetAllSlices = () => {
  for (const resetter of resetters) {
    resetter();
  }
};
```