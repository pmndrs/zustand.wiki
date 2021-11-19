The usage in readme is to put actions in store.

```js
export const useStore = create((set) => ({
  count: 0,
  text: 'hello',
  inc: () => set((state) => ({ count: state.count + 1 })),
  setText: (text) => set({ text }),
})
```

This creates a self-contained store with actions.

---

The alternative approach is to define actions at module level.

```js
export const useStore = create(() => ({
  count: 0,
  text: 'hello',
})

export const inc = () => useStore.setState((state) => ({ count: state.count + 1 }))

export const setText = (text) => useStore.setState({ text })
```

This is more efficient because:
- It doesn't require a hook to get an action, and
- Code splitting is possible.
