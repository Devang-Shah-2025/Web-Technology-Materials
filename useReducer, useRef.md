# React Hooks Practical: useMemo, useRef and useReducer

| No. | Level | Program | Hook |
|---|---|---|---|
| 4 | B | Compute `fullName` only when `firstName` or `lastName` changes | `useMemo` |
| 5 | A | Read an input value without a controlled component | `useRef` |
| 6 | A | Focus a specific input on button click | `useRef` |
| 7 | A | Add, toggle and remove todos | `useReducer` |

## Contents
1. Setup
2. Quick recall
3. useMemo and Program 4
4. useRef in detail, Programs 5 and 6
5. useReducer in detail, Program 7
6. Redux vs useReducer
7. Common mistakes, viva questions, practice

---

## 1. Setup

```bash
npm create vite@latest hooks-lab -- --template react
cd hooks-lab
npm install
npm run dev
```

To run a program, paste its code into `src/App.jsx` and save.

---

## 2. Quick Recall

- **State** is data that changes and must show on screen.
- A **render** is React calling your component function again.
- A component renders again when its state changes, its parent renders, or a context it reads changes.
- Normal variables are recreated on every render.
- Hooks are called only at the top level of a component or custom hook, never inside `if`, loops or nested functions.

---

## 3. useMemo

`useMemo` remembers the **result** of a calculation between renders.

```jsx
const value = useMemo(() => calculate(a, b), [a, b]);
```

```
Render
  |
  v
Did a or b change?
  |-- Yes --> run calculate() --> store new result
  |-- No  --> return stored result
```

**Real-life uses:** filtering or sorting a large product list, cart totals with tax and discount, dashboard chart data.

### Program 4: fullName

```jsx
import { useState, useMemo } from "react";

export default function App() {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");
  const [count, setCount] = useState(0);

  const fullName = useMemo(() => {
    console.log("Computing fullName");
    return `${firstName} ${lastName}`.trim();
  }, [firstName, lastName]);

  return (
    <div>
      <input placeholder="First name" value={firstName}
        onChange={(e) => setFirstName(e.target.value)} />
      <input placeholder="Last name" value={lastName}
        onChange={(e) => setLastName(e.target.value)} />
      <h2>Full Name: {fullName}</h2>
      <button onClick={() => setCount(count + 1)}>Clicked {count}</button>
    </div>
  );
}
```

**Logic**
1. `firstName` and `lastName` are the inputs of the calculation, so both are dependencies.
2. `count` is unrelated. It exists only to force a re-render.
3. Typing in a name box logs "Computing fullName".
4. Clicking the button re-renders but logs nothing, because the stored value is reused.

**Important:** joining two strings is very cheap. In a real project write `const fullName = firstName + " " + lastName;`. We use `useMemo` here to learn how it works. Also, never keep `fullName` in a separate state updated by `useEffect`, since that causes an extra render.

---

## 4. useRef

### 4.1 What is it?

`useRef` gives you a box that survives re-renders. Changing what is inside the box does **not** re-render the component.

```jsx
const myRef = useRef(initialValue);   // { current: initialValue }
myRef.current = newValue;             // no re-render
```

**Analogy:** state is a classroom notice board; when it changes, everyone sees it. A ref is a note in your pocket; you can change it any time and nobody is informed.

### 4.2 Two jobs of useRef

1. **Access a DOM element:** focus, scroll, play, measure.
2. **Store a value that the screen does not need:** timer ID, previous value, click flag.

### 4.3 DOM ref workflow

```
1. const inputRef = useRef(null)      current = null
            |
2. <input ref={inputRef} />           described in JSX
            |
3. React creates the DOM node
            |
4. React sets inputRef.current = <input>
            |
5. Event handler uses it: inputRef.current.focus()
            |
6. Element removed -> React sets current back to null
```

So the DOM node is **not available during the first render**. Use it in event handlers or in `useEffect`.

### 4.4 useRef vs useState vs normal variable

| Point | useState | useRef | `let` variable |
|---|---|---|---|
| Survives re-render | Yes | Yes | No |
| Change causes re-render | Yes | No | No |
| How to update | setter function | assign `.current` | assign directly |
| New value visible | on next render | immediately | immediately |
| Use for | UI data | DOM, hidden values | temporary calculation |

### 4.5 Controlled vs uncontrolled input

```
Controlled:    type -> onChange -> setState -> re-render -> input shows state
Uncontrolled:  type -> DOM keeps the value -> read it with ref when needed
```

| Point | Controlled | Uncontrolled |
|---|---|---|
| Source of truth | React state | DOM |
| Re-render per keystroke | Yes | No |
| Initial value | `value` | `defaultValue` |
| Best for | live validation, live search, disabling buttons | simple forms, file upload |

A file input (`type="file"`) is always uncontrolled.

### Program 5: Read input using useRef

```jsx
import { useRef, useState } from "react";

export default function App() {
  const nameRef = useRef(null);
  const [submitted, setSubmitted] = useState("");

  function handleRead() {
    setSubmitted(nameRef.current.value);
  }

  console.log("Rendered");

  return (
    <div>
      <input ref={nameRef} defaultValue="" placeholder="Enter your name" />
      <button onClick={handleRead}>Read Value</button>
      <p>You entered: {submitted}</p>
    </div>
  );
}
```

**Logic**
1. `ref={nameRef}` connects the box to the input.
2. Typing changes only the DOM, so "Rendered" is not logged.
3. On click, `nameRef.current.value` reads the current text.
4. `submitted` is state only because we want to **show** the result.

### Program 6: Focus a specific input

```jsx
import { useRef } from "react";

export default function App() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);
  const phoneRef = useRef(null);

  return (
    <div>
      <input ref={nameRef} placeholder="Name" /><br />
      <input ref={emailRef} placeholder="Email" /><br />
      <input ref={phoneRef} placeholder="Phone" /><br />

      <button onClick={() => nameRef.current.focus()}>Focus Name</button>
      <button onClick={() => emailRef.current.focus()}>Focus Email</button>
      <button onClick={() => phoneRef.current.focus()}>Focus Phone</button>
    </div>
  );
}
```

**Logic**
1. Each input gets its own ref.
2. Each button calls the browser's `focus()` on one input.
3. No state changes, so nothing re-renders.

Write `onClick={() => nameRef.current.focus()}`. Without the arrow function the call runs during render, when `current` is still `null`.

### 4.6 Real-life uses of useRef

| Application | Use |
|---|---|
| Login or OTP screen | focus the first box, jump to the next digit |
| Chat app | scroll to the newest message |
| Video or music player | `play()` and `pause()` |
| Stopwatch, OTP countdown | store the interval ID |
| Search box | store the debounce timer |
| Payment button | block a double submit instantly |
| Charts and maps | hold the element a library draws into |

Example of storing a hidden value:

```jsx
const timerRef = useRef(null);

const start = () => {
  clearInterval(timerRef.current);
  timerRef.current = setInterval(() => setSeconds((s) => s + 1), 1000);
};
const stop = () => clearInterval(timerRef.current);
```

### 4.7 Extra points
- Do not read or write `ref.current` while rendering (except one-time initialisation).
- In React 19, a child function component can receive `ref` as a normal prop. Older versions need `forwardRef`.
- For a list of elements, use a callback ref or keep a `Map` inside one ref. Do not call `useRef` inside a loop.

---

## 5. useReducer

### 5.1 What is it?

`useReducer` manages state where all update rules are written in one function called the **reducer**.

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

| Term | Meaning |
|---|---|
| `state` | current data |
| `action` | object saying what happened, e.g. `{ type: "add", text: "Study" }` |
| `dispatch` | function that sends the action |
| `reducer` | `(state, action) => newState` |

**Analogy:** at a bank you do not open the vault yourself. You fill a slip (action), hand it to the cashier (dispatch), and the cashier follows bank rules (reducer) to update your balance (state).

### 5.2 Workflow

```
+-------------+
|     UI      |<-------------------------+
+------+------+                          |
       | user clicks                     |
       v                                 |
+-------------+                          |
| dispatch(   |                          |
|   action)   |                          |
+------+------+                          |
       v                                 |
+-------------+      +-------------+     |
|  reducer(   |----->|  new state  |-----+
| state,action)|     +-------------+  re-render
+-------------+
```

Data flows in one direction only, which makes bugs easier to trace.

### 5.3 Rules of a reducer
1. **Pure:** same input gives same output.
2. **No mutation:** return a new array or object.
3. **No side effects:** no API calls, timers or `localStorage` inside it.
4. **Handle unknown actions:** throw an error or return the old state.

In development, Strict Mode calls the reducer twice to expose impure code.

| Operation | Wrong | Right |
|---|---|---|
| Add | `state.push(item)` | `[...state, item]` |
| Update | `item.done = true` | `state.map(...)` with `{ ...item }` |
| Remove | `state.splice(i, 1)` | `state.filter(...)` |

### 5.4 useState vs useReducer

| Choose useState | Choose useReducer |
|---|---|
| one or two simple values | several related values |
| simple updates | many kinds of updates |
| logic is short | logic should be tested separately |

### Program 7: Todo app

```jsx
import { useReducer, useState } from "react";

function todoReducer(todos, action) {
  switch (action.type) {
    case "add":
      return [...todos, { id: action.id, text: action.text, done: false }];
    case "toggle":
      return todos.map((t) =>
        t.id === action.id ? { ...t, done: !t.done } : t
      );
    case "remove":
      return todos.filter((t) => t.id !== action.id);
    default:
      throw new Error("Unknown action: " + action.type);
  }
}

export default function App() {
  const [todos, dispatch] = useReducer(todoReducer, []);
  const [text, setText] = useState("");

  function handleAdd() {
    if (text.trim() === "") return;
    dispatch({ type: "add", id: Date.now(), text: text.trim() });
    setText("");
  }

  return (
    <div>
      <input value={text} placeholder="New task"
        onChange={(e) => setText(e.target.value)} />
      <button onClick={handleAdd}>Add</button>

      <ul>
        {todos.map((t) => (
          <li key={t.id}>
            <span
              onClick={() => dispatch({ type: "toggle", id: t.id })}
              style={{ textDecoration: t.done ? "line-through" : "none", cursor: "pointer" }}
            >
              {t.text}
            </span>
            <button onClick={() => dispatch({ type: "remove", id: t.id })}>
              Remove
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

**Logic**
1. The reducer is outside the component because it does not depend on props or state.
2. `add` copies the old array and appends one object.
3. `toggle` copies only the matching todo and flips `done`.
4. `remove` keeps every todo except the matching one.
5. The `id` is created in the event handler, so the reducer stays pure.
6. `text` uses `useState` because it is one simple value. Both hooks can be used together.

**Trace**

| Action | State after |
|---|---|
| start | `[]` |
| add "Study" (id 1) | `[{1, Study, false}]` |
| add "Play" (id 2) | `[{1, Study, false}, {2, Play, false}]` |
| toggle 1 | `[{1, Study, true}, {2, Play, false}]` |
| remove 2 | `[{1, Study, true}]` |

### 5.5 Real-life uses of useReducer

| Application | Actions |
|---|---|
| Shopping cart | add item, change quantity, remove, apply coupon |
| Multi-step admission form | next, back, update field, reset |
| Data loading | start, success, error |
| Online quiz | select answer, next question, submit |
| Text editor | type, undo, redo |

---

## 6. Redux vs useReducer

`useReducer` is a **hook** inside React. Redux is a **separate library** that keeps one store for the whole app. Today Redux is written with **Redux Toolkit (RTK)**. Both use the same idea of actions and reducers.

### 6.1 Architecture

```
useReducer                        Redux

  Component (owns state)            +---------------+
       |                            |     STORE     |
     props / context                +--+---------+--+
       |                               |         ^
     Children                 useSelector        | dispatch
                                       v         |
                                    Any component
                                  dispatch -> middleware -> reducers -> store
```

### 6.2 Detailed comparison

| Point | useReducer | Redux (RTK) |
|---|---|---|
| Type | built-in hook | external library |
| Installation | none | `@reduxjs/toolkit react-redux` |
| State location | inside one component | central store outside components |
| Scope | that component and whoever it passes to | entire app |
| Sharing | props or Context | `useSelector` anywhere under `Provider` |
| Re-renders | with Context, all consumers re-render | only when the selected value changes |
| Async work | handlers or effects | thunks, RTK Query |
| Middleware | no | yes (logging, analytics) |
| DevTools | component state in React DevTools | action history and time travel |
| Immutability | you copy manually | Immer allows "mutating" syntax in slices |
| Boilerplate | very little | moderate |
| Lifetime | lost when component unmounts | stays while the app is loaded |
| Survives page refresh | no | no, needs persistence code |
| Best for | local, complex state | large, shared, frequently updated state |

### 6.3 Same todo logic in Redux Toolkit

```jsx
import { configureStore, createSlice, nanoid } from "@reduxjs/toolkit";
import { Provider, useSelector, useDispatch } from "react-redux";

const todoSlice = createSlice({
  name: "todos",
  initialState: [],
  reducers: {
    add: (state, action) => {
      state.push({ id: nanoid(), text: action.payload, done: false });
    },
    toggle: (state, action) => {
      const t = state.find((x) => x.id === action.payload);
      t.done = !t.done;
    },
    remove: (state, action) => state.filter((x) => x.id !== action.payload),
  },
});

const store = configureStore({ reducer: { todos: todoSlice.reducer } });

// Inside any component:
// const todos = useSelector((s) => s.todos);
// const dispatch = useDispatch();
// dispatch(todoSlice.actions.add("Study"));

// Root: <Provider store={store}><App /></Provider>
```

`push` is safe here only because Immer creates the new copy. (In strict Redux style, the random id belongs in a `prepare` callback, not in the reducer.)

### 6.4 Which one?

```
Is the state used by only one component or a small section?
  |-- Yes --> useState (simple) or useReducer (complex)
  |-- No  --> Shared widely and changes often?
                |-- No  --> useReducer + Context
                |-- Yes --> Redux Toolkit
```

Example: in an e-commerce site, a checkout form suits `useReducer`; a cart shown in the navbar, product page and checkout can suit Redux.

---

## 7. Revision Corner

### Common mistakes
- Missing a dependency in `useMemo`, which gives an old value.
- Expecting the screen to update after changing `ref.current`.
- Using both `value` and a ref-only approach: `value` without `onChange` makes the input read-only.
- Mutating state in a reducer: the screen may not update.
- Calling `dispatch` and reading the new state on the next line. It updates on the next render.

### Viva questions

| Question | Answer |
|---|---|
| `useMemo` vs `useCallback`? | one remembers a value, the other a function |
| Does changing a ref re-render? | No |
| Why `defaultValue`? | sets the start value of an uncontrolled input |
| What does `dispatch` do? | sends an action to the reducer |
| Why must reducers be pure? | predictable, testable results |
| Is `useReducer` a replacement for Redux? | Not fully; it has no central store or middleware |
| Is `useMemo` guaranteed to cache? | No, it is a performance hint only |

React Compiler can add memoization automatically in projects that enable it, but you should still understand `useMemo`.

### Practice
1. Show the number of characters in `fullName`.
2. Clear the input in Program 5 using the ref.
3. Press Enter to move focus to the next input in Program 6.
4. Add `clearCompleted` and `edit` actions to Program 7.
5. Save todos to `localStorage` using `useEffect`, not inside the reducer.
