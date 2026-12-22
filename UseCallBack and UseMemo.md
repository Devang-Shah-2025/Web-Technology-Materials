# React Built-in Hooks: `useCallback`, `useMemo`, `useRef`, `useReducer` and Custom Hooks

> **Experiment 19** | B.Tech CSE | Programs A-1, A-2, A-3 and B-4 are solved. `useRef` and `useReducer` are covered as theory only.

---

## Table of Contents

1. [Objective and Setup](#1-objective-and-setup)
2. [The One Idea Behind Memoization](#2-the-one-idea-behind-memoization)
3. [useCallback](#3-usecallback)
4. [useMemo](#4-usememo)
5. [Program A-1: Memoized Callback](#5-program-a-1-memoized-callback)
6. [Program A-2: Memoized addItem Handler](#6-program-a-2-memoized-additem-handler)
7. [Program A-3: Factorial with useMemo](#7-program-a-3-factorial-with-usememo)
8. [Program B-4: Full Name with useMemo](#8-program-b-4-full-name-with-usememo)
9. [useRef (Theory)](#9-useref-theory)
10. [useReducer (Theory)](#10-usereducer-theory)
11. [Custom Hooks in Detail](#11-custom-hooks-in-detail)
12. [Choosing the Right Hook](#12-choosing-the-right-hook)
13. [Common Mistakes and Debugging](#13-common-mistakes-and-debugging)
14. [Practice Problems](#14-practice-problems)
15. [Viva Questions](#15-viva-questions)

---

## 1. Objective and Setup

### Objective
- Prevent unnecessary re-renders and recalculations.
- Understand values that persist without causing renders (`useRef`).
- Understand structured state updates (`useReducer`).
- Package reusable logic into custom hooks.

### Setup

```bash
npm create vite@latest hooks-lab -- --template react
cd hooks-lab
npm install
npm run dev
```

### Suggested folder structure

```text
hooks-lab/
└── src/
    ├── App.jsx                  <- import one program at a time
    ├── programs/
    │   ├── MemoCallback.jsx     <- A-1
    │   ├── ItemApp.jsx          <- A-2
    │   ├── Factorial.jsx        <- A-3
    │   └── FullName.jsx         <- B-4
    └── hooks/
        ├── useToggle.js
        ├── useLocalStorage.js
        ├── useDebounce.js
        └── useFetch.js
```

To run a program, change `App.jsx`:

```jsx
import MemoCallback from "./programs/MemoCallback";

export default function App() {
  return <MemoCallback />;
}
```

### Important note about the console

The Vite template wraps the app in `<StrictMode>`. **In development only**, React intentionally calls component bodies, `useMemo` calculations and reducers twice to expose impure code. So you may see logs twice (React DevTools can show the second one dimmed). This is not a bug in your program. The console outputs below show each log once.

---

## 2. The One Idea Behind Memoization

**Memoization** means: *remember a result, and reuse it while the inputs stay the same.*

**Analogy:** You solve `23 × 47` once and write the answer in the margin. If asked again, you read the margin. You recalculate only if the numbers change.

### Why React needs it

A component is a function. A **re-render** means React calls that function again, so everything written inside it is created again.

```jsx
function Parent() {
  const greet = () => console.log("Hi");   // NEW function on every render
  const user = { name: "Asha" };           // NEW object on every render
}
```

JavaScript compares functions and objects by **reference** (memory address), not by content:

```js
5 === 5                        // true
"abc" === "abc"                // true
{} === {}                      // false
(() => {}) === (() => {})      // false
```

```mermaid
flowchart LR
    R1["Render 1"] --> F1["greet at address #101"]
    R2["Render 2"] --> F2["greet at address #202"]
    F1 -.->|"#101 is not #202"| F2
    F2 --> C["Child thinks the prop changed"]
```

### The three tools

| Tool | What it remembers |
|---|---|
| `React.memo` | A component's rendered output, while its props are the same |
| `useCallback` | A **function** |
| `useMemo` | A **value** (the result of a calculation) |

---

## 3. useCallback

### Definition
`useCallback` returns the **same function reference** between renders until one of its dependencies changes.

### Syntax

```jsx
const memoizedFn = useCallback(
  (args) => {
    // function body
  },
  [dependency1, dependency2]
);
```

| Part | Meaning |
|---|---|
| First argument | The function you want to keep. React does **not** call it for you |
| Second argument | Dependency array: every prop, state or component variable the function reads |
| Return value | The cached function |

### Dependency array behaviour

| Written as | A new function is returned |
|---|---|
| `[]` | Never after the first render |
| `[count]` | Only when `count` changes |
| no array | On every render (useless) |

### Workflow

```mermaid
flowchart TD
    A["Component renders"] --> B{"First render?"}
    B -- Yes --> C["Store function and dependencies"]
    B -- No --> D{"Did any dependency change? (Object.is)"}
    D -- No --> E["Return the OLD function"]
    D -- Yes --> F["Store and return the NEW function"]
```

### Analogy
A **visiting card**. You give your friend one phone number and keep it. You do not get a new number every morning. You change it only when something real changes (you move to a new network).

### The golden pair

`useCallback` **alone does not stop a child from re-rendering.** By default, when a parent renders, all its children render. The child must be wrapped in `React.memo`.

| Child wrapped in `memo`? | Function wrapped in `useCallback`? | Child skips re-render? |
|---|---|---|
| No | No | No |
| No | Yes | No |
| Yes | No | No (function prop is new each time) |
| **Yes** | **Yes** | **Yes** (if other props are also unchanged) |

### Practical use cases
- `onDelete` / `onEdit` handlers passed to a long list of memoized rows.
- A function that is a dependency of `useEffect`.
- Functions returned from custom hooks.
- Handlers passed to heavy components such as charts, maps or data grids.

---

## 4. useMemo

### Definition
`useMemo` runs a calculation and **caches its result**. It recalculates only when a dependency changes.

### Syntax

```jsx
const value = useMemo(() => {
  return expensiveCalculation(a, b);
}, [a, b]);
```

Note the difference:

```jsx
useMemo(() => a + b, [a, b]);      // stores the RESULT of the function
useCallback(() => a + b, [a, b]);  // stores the FUNCTION itself
```

In fact, `useCallback(fn, deps)` behaves like `useMemo(() => fn, deps)`.

### Workflow

```mermaid
flowchart TD
    A["Component renders"] --> B{"Dependencies changed?"}
    B -- "First render or Yes" --> C["Run calculation"]
    C --> D["Save result in cache"]
    B -- No --> E["Skip calculation"]
    D --> F["Use value in JSX"]
    E --> F
```

### Analogy
A **result notice board**. The college calculates SGPA once and pins it up. Students read the board. It is recalculated only if marks change.

### Practical use cases
- Filtering or sorting thousands of products in an e-commerce page.
- Computing cart totals, GST and discounts.
- Preparing chart data from raw API data.
- Keeping an object or array prop stable for a `React.memo` child.

### When NOT to use it
- Very cheap work (adding two numbers, joining two strings), except for learning.
- When the dependencies change on every render.
- To make code *work*. It is a **performance optimisation**; your code must still be correct without it.

> **Industry note:** The **React Compiler** can apply this kind of memoization automatically in projects that enable it. You should still learn the manual hooks, because a lot of existing code uses them and interviews ask about them.

---

## 5. Program A-1: Memoized Callback

**Question:** A parent passes a memoized callback to a child that prints a message on click.

### Logic
1. Create the child and wrap it with `memo`.
2. In the parent, create `handleClick` using `useCallback` with `[]`.
3. Add an unrelated counter in the parent to force parent re-renders.
4. Observe that the child does not render again.

### Code: `MemoCallback.jsx`

```jsx
import { useState, useCallback, memo } from "react";

const Child = memo(function Child({ onShowMessage }) {
  console.log("Child rendered");
  return <button onClick={onShowMessage}>Show Message</button>;
});

export default function MemoCallback() {
  const [count, setCount] = useState(0);

  const handleClick = useCallback(() => {
    console.log("Hello from the Child button!");
  }, []);

  console.log("Parent rendered");

  return (
    <div>
      <h2>Parent count: {count}</h2>
      <button onClick={() => setCount(count + 1)}>Increase Count</button>
      <Child onShowMessage={handleClick} />
    </div>
  );
}
```

### Line by line

| Code | Explanation |
|---|---|
| `memo(function Child ...)` | Child re-renders only if its props change |
| `{ onShowMessage }` | Destructures the function received from the parent |
| `useCallback(..., [])` | The function reads no props or state, so it never needs to change |
| `onClick={onShowMessage}` | Passes the function. Writing `onShowMessage()` would call it during render |

### Diagram

```text
┌──────────────── Parent ─────────────────┐
│ count (state)                           │
│ handleClick (cached, same address)      │
└───────────────────┬─────────────────────┘
                    │ prop: onShowMessage
                    ▼
          ┌──── Child (memo) ────┐
          │ [ Show Message ]     │
          └──────────────────────┘
```

### Execution flow

```mermaid
sequenceDiagram
    participant U as User
    participant P as Parent
    participant C as Child
    P->>C: First render, pass handleClick
    U->>P: Click Increase Count
    P->>P: Re-render, handleClick unchanged
    Note over C: Skipped by memo
    U->>C: Click Show Message
    C->>C: Run handleClick, print message
```

### Output

| Action | Console |
|---|---|
| Page load | `Parent rendered`, `Child rendered` |
| Increase Count | `Parent rendered` |
| Show Message | `Hello from the Child button!` |

**Experiment:** Remove `useCallback` and click Increase Count. `Child rendered` now appears every time.

---

## 6. Program A-2: Memoized addItem Handler

**Question:** Add items using a memoized `addItem` handler passed to a child, without unnecessary child re-renders.

### Logic
1. The **list** lives in the parent (it owns the data).
2. The **typed text** lives in the child (only the child needs it).
3. `addItem` uses the functional update `setItems(prev => ...)`, so it does not read `items` and can use `[]`.
4. The child is wrapped in `memo`.

### Why the functional update matters

```jsx
// Changes whenever items changes, so the child re-renders after every add
const addItem = useCallback((text) => {
  setItems([...items, text]);
}, [items]);

// Stable forever
const addItem = useCallback((text) => {
  setItems((prev) => [...prev, text]);
}, []);
```

`prev` is the latest state, supplied by React.

### Code: `ItemApp.jsx`

```jsx
import { useState, useCallback, memo } from "react";

const AddItemForm = memo(function AddItemForm({ onAddItem }) {
  const [text, setText] = useState("");
  console.log("AddItemForm rendered");

  function handleSubmit(event) {
    event.preventDefault();          // stop page reload
    const name = text.trim();
    if (!name) return;               // ignore empty input
    onAddItem(name);
    setText("");                     // clear the box
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Enter item"
      />
      <button type="submit">Add</button>
    </form>
  );
});

export default function ItemApp() {
  const [items, setItems] = useState([]);
  const [count, setCount] = useState(0);

  const addItem = useCallback((name) => {
    const newItem = { id: crypto.randomUUID(), name };
    setItems((prev) => [...prev, newItem]);
  }, []);

  return (
    <div>
      <h2>Shopping List</h2>
      <AddItemForm onAddItem={addItem} />

      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.name}</li>
        ))}
      </ul>

      <button onClick={() => setCount(count + 1)}>
        Unrelated count: {count}
      </button>
    </div>
  );
}
```

> `crypto.randomUUID()` works on `localhost` and HTTPS pages.

### Syntax points

| Code | Meaning |
|---|---|
| `[...prev, newItem]` | Creates a **new** array. Never use `push` on state |
| `key={item.id}` | Helps React identify each list row |
| `value` + `onChange` | A *controlled input* |

### Data flow (props go down, events go up)

```mermaid
flowchart TD
    P["ItemApp: items, addItem"] -->|"onAddItem prop"| C["AddItemForm (memo): text"]
    C -->|"onAddItem(name)"| P
    P -->|"setItems"| L["List updates"]
```

### Who re-renders?

| Action | ItemApp | AddItemForm | Reason |
|---|---|---|---|
| Typing | No | Yes | `text` is the child's own state |
| Clicking Add | Yes | Yes | Child's `text` is cleared |
| Unrelated count | Yes | **No** | `addItem` is unchanged |

A component always re-renders when **its own state** changes. `memo` only protects it from re-renders caused by the parent.

---

## 7. Program A-3: Factorial with useMemo

**Question:** Calculate the factorial of a number (stored as state) using `useMemo`.

### Theory
`n! = n × (n-1) × ... × 2 × 1`, and `0! = 1`. It is defined here for non-negative integers.

### Logic
1. Store the input in state.
2. Validate it.
3. Loop from 2 to `n`, multiplying.
4. Wrap the calculation in `useMemo` with `[number]`.
5. Add a theme toggle to prove that unrelated renders skip the calculation.

### Why `BigInt`?
Normal JavaScript numbers are exact only up to about 9 × 10^15, so factorials pass that safe limit at `19!`, lose precision from `23!` and become `Infinity` at `171!`. `BigInt` (written `1n`) keeps every digit.

### Code: `Factorial.jsx`

```jsx
import { useState, useMemo } from "react";

function factorial(n) {
  let result = 1n;
  for (let i = 2n; i <= BigInt(n); i++) {
    result *= i;
  }
  return result.toString();
}

export default function Factorial() {
  const [number, setNumber] = useState(5);
  const [dark, setDark] = useState(false);

  const result = useMemo(() => {
    console.log("Calculating factorial...");
    if (!Number.isInteger(number) || number < 0 || number > 1000) {
      return "Enter a whole number from 0 to 1000";
    }
    return factorial(number);
  }, [number]);

  const style = {
    background: dark ? "#222" : "#fff",
    color: dark ? "#fff" : "#222",
    padding: 16,
    wordBreak: "break-all",
  };

  return (
    <div style={style}>
      <input
        type="number"
        value={number}
        onChange={(e) => setNumber(Number(e.target.value))}
      />
      <p>Factorial: {result}</p>
      <button onClick={() => setDark((d) => !d)}>Toggle Theme</button>
    </div>
  );
}
```

> An empty input becomes `0` because `Number("")` is `0`.

### Dry run for n = 5

| `i` | `result` |
|---|---|
| start | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | **120** |

**Time complexity:** O(n) multiplications (each gets costlier as BigInt grows). A cached render does no factorial work.

### Workflow

```mermaid
flowchart TD
    A["State changes"] --> B{"Did number change?"}
    B -- Yes --> C["Run factorial loop"]
    B -- "No (only theme)" --> D["Reuse cached result"]
    C --> E["Show result"]
    D --> E
```

---

## 8. Program B-4: Full Name with useMemo

**Question:** Compute `fullName = firstName + lastName` only when either of them changes.

### Logic
1. Keep `firstName` and `lastName` in state.
2. Derive `fullName` with `useMemo` and `[firstName, lastName]`.
3. Do **not** store `fullName` in state. It can be calculated, so storing it creates a second copy that can go out of sync.

### Code: `FullName.jsx`

```jsx
import { useState, useMemo } from "react";

export default function FullName() {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");
  const [count, setCount] = useState(0);

  const fullName = useMemo(() => {
    console.log("Computing full name...");
    return `${firstName} ${lastName}`.trim();
  }, [firstName, lastName]);

  return (
    <div>
      <input
        value={firstName}
        onChange={(e) => setFirstName(e.target.value)}
        placeholder="First name"
      />
      <input
        value={lastName}
        onChange={(e) => setLastName(e.target.value)}
        placeholder="Last name"
      />
      <h3>Full Name: {fullName}</h3>
      <button onClick={() => setCount(count + 1)}>Clicked {count} times</button>
    </div>
  );
}
```

### Diagram

```text
firstName ──┐
            ├──► useMemo ──► fullName ──► <h3>
lastName  ──┘

count ─────────► (not a dependency, so no recompute)
```

### Output

| Action | "Computing full name..." printed? |
|---|---|
| Type in first name | Yes |
| Type in last name | Yes |
| Click counter | No |

> In a real project, a plain `const fullName = ...` is enough here, because joining strings is very cheap. `useMemo` is used to practise the concept.

---

## 9. useRef (Theory)

### Definition
`useRef` returns an object `{ current: value }` that **survives re-renders**. Changing `.current` does **not** cause a re-render.

### Syntax

```jsx
const ref = useRef(initialValue);
ref.current;              // read
ref.current = newValue;   // write (in event handlers or effects)
<input ref={ref} />       // attach to a DOM element
```

Avoid reading or writing `ref.current` during rendering (lazy one-time setup is the usual exception).

### Analogy
A **pocket notebook**. You can write in it at any time, and nobody is notified. State is a **public scoreboard**: changing it makes everyone look again.

### Two jobs

```mermaid
flowchart TD
    R["useRef"] --> A["Access DOM elements"]
    R --> B["Store a mutable value"]
    A --> A1["focus, scroll, play video, measure size"]
    B --> B1["timer id, previous value, request flag"]
```

### DOM ref lifecycle

```text
Render (ref.current is null) -> React updates DOM -> ref.current = element
Element removed              -> ref.current = null
```

### Comparison

| Feature | Normal variable | `useRef` | `useState` |
|---|---|---|---|
| Survives re-render | No | Yes | Yes |
| Change causes re-render | No | No | Yes |
| Updated value readable immediately | Yes | Yes | No (next render) |

### Practical use cases
Auto-focusing a login field, controlling a video player, storing a `setInterval` id in a stopwatch, scrolling a chat to the latest message.

---

## 10. useReducer (Theory)

### Definition
`useReducer` manages state through a single function, the **reducer**, that decides the next state from the current state and an **action**.

### Syntax

```jsx
const [state, dispatch] = useReducer(reducer, initialState);

function reducer(state, action) {
  switch (action.type) {
    case "ACTION_NAME":
      return { ...state /* changed fields */ };
    default:
      return state;
  }
}

dispatch({ type: "ACTION_NAME", payload: data });
```

| Term | Meaning |
|---|---|
| `state` | Current data |
| `action` | Object describing *what happened* |
| `dispatch` | Sends the action. Its identity is stable |
| `reducer` | Pure function that returns the next state |

### Workflow

```mermaid
flowchart LR
    U["User event"] --> D["dispatch(action)"]
    D --> R["reducer(state, action)"]
    R --> S["New state"]
    S --> UI["UI re-renders"]
    UI --> U
```

### Analogy
A **bank**. You do not edit your balance yourself. You submit a slip (action) saying "deposit 500". The cashier (reducer) applies the rules and updates the account (state).

### Rules of a reducer
- **Pure:** no API calls, timers or random values inside it.
- **Immutable:** return a new object; never modify `state` directly.
- Handle unknown actions.

### useState vs useReducer

| Use `useState` when | Use `useReducer` when |
|---|---|
| Values are simple and independent | Many fields change together |
| Few update types | Many update types |
| Logic is short | You want to test update logic separately |

### Practical use cases
Shopping cart, multi-step form, quiz app, undo/redo, loading/success/error states.

---

## 11. Custom Hooks in Detail

### 11.1 What is a custom hook?
A **JavaScript function whose name starts with `use`** and that may call other hooks. It lets you reuse **stateful logic** across components.

### 11.2 Why we need it

```text
BEFORE                               AFTER
┌ Navbar  : toggle logic ┐           ┌──── useToggle() ────┐
│ Modal   : toggle logic │   ───►    └──┬───────┬───────┬──┘
└ FAQ     : toggle logic ┘            Navbar  Modal   FAQ
```

### Analogy
A **mixer-grinder recipe**. Three kitchens follow the same recipe, but each makes its own chutney. **Custom hooks share logic, not data.** Every call gets separate state.

### 11.3 Component vs hook vs utility function

| | Component | Custom hook | Utility function |
|---|---|---|---|
| Returns | JSX / UI | Anything | Anything |
| Can call hooks | Yes | Yes | No |
| Naming | `PascalCase` | `useSomething` | any `camelCase` |
| Example | `<Navbar />` | `useFetch()` | `formatDate()` |

### 11.4 Rules of Hooks
1. Call hooks only at the **top level**: not inside loops, conditions, nested functions or after an early `return`.
2. Call hooks only from **React components** or **other hooks**.

**Reason:** React identifies each hook by the **order** in which it is called.

```text
Render 1:  [0] useState  [1] useMemo  [2] useCallback
Render 2:  [0] useState  [1] useMemo  [2] useCallback    OK
Render 2:  [0] useMemo   [1] useCallback                 BROKEN (first hook skipped)
```

### 11.5 How to build one

```mermaid
flowchart TD
    A["Find repeated logic"] --> B["Move it to a function named useXxx"]
    B --> C["Inputs become parameters"]
    C --> D["Return what the component needs"]
    D --> E["Wrap returned functions in useCallback"]
    E --> F["Use it in components"]
```

**Return style:** use an array `[value, action]` when the caller should rename freely, and an object `{ data, error }` when there are many fields.

### 11.6 Example 1: `useToggle`

```js
import { useState, useCallback } from "react";

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle];
}
```

```jsx
function Faq() {
  const [open, toggleOpen] = useToggle();
  return (
    <>
      <button onClick={toggleOpen}>What is a hook?</button>
      {open && <p>A function that lets you use React features.</p>}
    </>
  );
}
```

### 11.7 Example 2: `useLocalStorage`

**Use case:** remember theme, language or a draft after page refresh.

```js
import { useState, useEffect } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // storage full or blocked
    }
  }, [key, value]);

  return [value, setValue];
}
```

```text
First render -> read storage -> set initial state
State change -> effect runs  -> write storage
```

This version assumes `key` stays the same for the life of the component. Never store passwords or secrets this way.

### 11.8 Example 3: `useDebounce`

**Use case:** wait until the user stops typing before searching.

```js
import { useState, useEffect } from "react";

export function useDebounce(value, delay = 500) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);   // cancel the older timer
  }, [value, delay]);

  return debounced;
}
```

```text
Keys:    r ── re ── rea ── reac ── react ─────(500 ms quiet)───►
Timers:  x    x     x      x       runs once
```

**Combined with `useMemo`:**

```jsx
function ProductSearch({ products }) {
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query, 400);

  const results = useMemo(
    () =>
      products.filter((p) =>
        p.name.toLowerCase().includes(debouncedQuery.toLowerCase())
      ),
    [products, debouncedQuery]
  );

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ul>{results.map((p) => <li key={p.id}>{p.name}</li>)}</ul>
    </>
  );
}
```

### 11.9 Example 4: `useFetch`

**Use case:** every API screen needs loading, data and error handling.

```js
import { useState, useEffect } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setData(null);
    setError(null);
    setLoading(true);

    async function load() {
      try {
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        setData(await res.json());
      } catch (err) {
        if (err.name === "AbortError") return;
        setError(err.message);
      }
      if (!controller.signal.aborted) setLoading(false);
    }

    load();
    return () => controller.abort();   // cancel outdated request
  }, [url]);

  return { data, error, loading };
}
```

```jsx
function Users() {
  const { data, error, loading } = useFetch(
    "https://jsonplaceholder.typicode.com/users"
  );

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <ul>{data.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Success: response OK
    Loading --> Failed: error
    Success --> Loading: url changes
    Failed --> Loading: url changes
```

This is for learning. Larger apps often use a library such as TanStack Query for caching and retries.

### 11.10 Best practices
- One hook, one responsibility.
- Name it by purpose: `useOnlineStatus`, not `useStuff`.
- Do not add the `use` prefix to a function that calls no hooks.
- Clean up timers, listeners and requests in effects.

---

## 12. Choosing the Right Hook

```mermaid
flowchart TD
    Q{"What do you need?"}
    Q -->|"Keep a function reference stable"| A["useCallback"]
    Q -->|"Cache a calculated value"| B["useMemo"]
    Q -->|"Remember without re-rendering, or touch DOM"| C["useRef"]
    Q -->|"Complex state transitions"| D["useReducer"]
    Q -->|"Reuse logic in many components"| E["Custom hook"]
```

| Hook | Returns | Has dependencies | Updating it re-renders |
|---|---|---|---|
| `useCallback` | Function | Yes | Not applicable |
| `useMemo` | Value | Yes | Not applicable |
| `useRef` | `{ current }` | No | No |
| `useReducer` | `[state, dispatch]` | No | Yes, if state changes |

### Real project: how they work together (online store)

| Feature | Hook |
|---|---|
| Cart add, remove, change quantity | `useReducer` |
| Total price and filtered products | `useMemo` |
| "Add to cart" handler for memoized cards | `useCallback` |
| Focus on the search box | `useRef` |
| Saved cart, search delay | Custom hooks |

---

## 13. Common Mistakes and Debugging

| Mistake | Effect | Fix |
|---|---|---|
| `useCallback` without `memo` on the child | No render saved | Use both |
| Missing dependency | **Stale closure**: old value is used | List every value read |
| New object or array prop, e.g. `style={{}}` | `memo` is defeated | `useMemo` or move it outside |
| `onClick={fn()}` | Runs during render | `onClick={fn}` |
| Side effects inside `useMemo` | Unpredictable behaviour | Use `useEffect` or an event handler |
| Memoizing everything | Extra code, little benefit | Measure first |

### Stale closure example

```jsx
const show = useCallback(() => console.log(count), []);      // always logs first value
const show = useCallback(() => console.log(count), [count]); // correct
```

### How to verify your optimisation
1. Add `console.log` in the component body.
2. Open **React DevTools → Profiler**, record, interact, stop.
3. Check which components rendered and why.

---

## 14. Practice Problems

These are unsolved, for you to attempt.

| # | Problem | Concept | Hint |
|---|---|---|---|
| 1 | Delete items from a list with a memoized handler | `useCallback` | Functional update with `filter` |
| 2 | Search and sort a list of 5,000 students | `useMemo` | Copy the array before `sort` |
| 3 | Cart total with GST | `useMemo` | Use `reduce` |
| 4 | Show all primes up to `n` | `useMemo` | Sieve of Eratosthenes |
| 5 | Auto-focus an input on page load | `useRef` | DOM ref with an effect |
| 6 | Stopwatch with start, stop, reset | `useRef` | Keep the interval id |
| 7 | Show the previous value of a counter | `useRef` | Save it at the time of the update |
| 8 | Counter with increment, decrement, reset | `useReducer` | Three action types |
| 9 | To-do list with add, toggle, delete | `useReducer` | Use `map` and `filter` |
| 10 | Track whether the browser is online | Custom hook | `online` and `offline` events |
| 11 | Track window width | Custom hook | Remove the listener in cleanup |
| 12 | Reusable form input handling | Custom hook | Return `value` and `onChange` |

---

## 15. Viva Questions

**1. What is the difference between `useMemo` and `useCallback`?**
`useMemo` caches a returned value. `useCallback` caches the function itself.

**2. Does `useCallback` prevent function creation?**
No. The inline function is still created on each render, but React returns the cached one if dependencies are unchanged.

**3. What does `React.memo` do?**
It skips re-rendering a component when its props are equal by shallow comparison.

**4. How does React compare dependencies?**
Item by item using `Object.is`.

**5. Why use `setItems(prev => ...)`?**
It gets the latest state and removes the need to depend on `items`.

**6. `useRef` vs `useState`?**
Changing a ref does not re-render; setting new state does.

**7. Why must a reducer be pure?**
So the same state and action always give the same result.

**8. Do two components using the same custom hook share state?**
No. Each call has its own state. To share data, lift state up or use Context.

---

## Conclusion

```text
useCallback  ->  remember a FUNCTION
useMemo      ->  remember a VALUE
useRef       ->  remember SILENTLY
useReducer   ->  update state by ACTIONS
Custom hook  ->  REUSE logic
```

Write correct code first, measure, and then optimise.

### References
- React official documentation: https://react.dev/reference/react
- Reusing logic with custom hooks: https://react.dev/learn/reusing-logic-with-custom-hooks
