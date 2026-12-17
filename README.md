# zustand-store

A small React practice project for learning [Zustand](https://github.com/pmndrs/zustand) state
management. It builds a counter store and uses it from React components and from plain
functions outside React.

## What it shows

| Idea | Where |
|---|---|
| Creating a typed store with `create<T>()` | [src/store.ts](src/store.ts) |
| Updating state from the previous state: `set((state) => ...)` | `increment`, `decrement` in [src/store.ts](src/store.ts) |
| An async action that updates the store after `await` | `incrementAsync` in [src/store.ts](src/store.ts) |
| Subscribing to one piece of state with a selector | `useCounterStore((state) => state.count)` in [src/App.tsx](src/App.tsx) |
| Reading and writing the store outside React | `useCounterStore.getState()` and `useCounterStore.setState()` in [src/App.tsx](src/App.tsx) |
| Passing store values to child components as props | `App` → `OtherComponent` in [src/App.tsx](src/App.tsx) |

The store:

```ts
export const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  incrementAsync: async () => {
    await new Promise((resolve) => setTimeout(resolve, 1000));
    set((state) => ({ count: state.count + 1 }));
  },
  decrement: () => set((state) => ({ count: state.count - 1 })),
}));
```

When the page loads, an effect logs the current count to the browser console. It then sets the
count to `1` with `setState`, so the counter starts at 1. **IncrementAsync** adds 1 after one
second, and **Decrement** subtracts 1 at once. In development, React's Strict Mode runs the
effect twice, so the console shows `count: 0` and then `count: 1`.

## Run it

You need [Node.js](https://nodejs.org/) 20.19 or later (or 22.12 or later), which Vite 8
requires.

```bash
git clone https://github.com/ferrdins-selvarajan/zustand-store.git
cd zustand-store
npm install
npm run dev
```

Then open the address Vite prints (usually http://localhost:5173).

| Script | What it does |
|---|---|
| `npm run dev` | Starts the dev server with hot reload |
| `npm run build` | Type-checks, then builds the app into `dist/` |
| `npm run preview` | Serves the built `dist/` folder locally |
| `npm run lint` | Runs ESLint |

## Project structure

```
src/
  store.ts     the Zustand counter store
  App.tsx      components that use the store
  main.tsx     React entry point
  index.css    Tailwind directives
  App.css      page layout styles
index.html     HTML shell (dark Tailwind background)
```

## Built with

React 19, Zustand 4.5, TypeScript 6, Vite 8, Tailwind CSS 3 and ESLint.
