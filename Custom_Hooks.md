# Custom Hooks in React (with useDebugValue)

**Practical 18: Creating custom hooks and using `useDebugValue`**

A complete study guide: theory, analogies, diagrams, workflow, line-by-line code explanation, real-world use cases, solved practice programs, and revision material.

---

## Step 0: Install React Developer Tools (do this first)

Everything in this practical, especially `useDebugValue`, is checked in **React Developer Tools**. It is a free browser extension made by Meta (the company behind React). Install it before you start.

### Install on Google Chrome

1. Open **Google Chrome**.
2. Open the Chrome Web Store page of the extension:
   **https://chromewebstore.google.com/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi**
   (or open the Chrome Web Store and search for **React Developer Tools**; the correct one is "Offered by **Meta**").
3. Click **Add to Chrome**, then click **Add extension** in the popup.
4. Click the **puzzle-piece icon** (Extensions) in the toolbar and click the **pin** next to React Developer Tools, so the icon stays visible.
5. Start any React project (`npm run dev`) and open it in Chrome. On a page that uses React the extension icon becomes coloured (on other pages it stays grey).
6. Press **F12** (or right-click the page and choose **Inspect**) to open Developer Tools.
7. Look for two new tabs: **⚛ Components** and **⚛ Profiler**. If the window is narrow they may be hidden behind the **»** arrow.
8. Click **Components**. Click any component in the left tree; on the right you will see its **props**, **hooks** and more.

```
 Browser page                                Developer Tools (F12)
┌──────────────────────┐        ┌────────────────────────────────────────────────┐
│ your React app       │        │ Elements  Console  Sources  Network  ⚛Components│
│                      │        ├───────────────────────┬────────────────────────┤
│ Users                │        │ ▾ App                 │ DebugDemo              │
│ • Leanne Graham      │        │   ▾ DebugDemo   ◄─────┼─ props                 │
│ • Ervin Howell       │        │       ...             │ hooks                  │
│                      │        │                       │   FetchDebug: "10 items │
└──────────────────────┘        │  (component tree)     │   loaded"  (label)     │
                                └───────────────────────┴────────────────────────┘
```

### What each tab does

| Tab | Purpose |
|---|---|
| ⚛ **Components** | see the component tree, and the props, state and hooks of any component (this is where `useDebugValue` labels appear) |
| ⚛ **Profiler** | record renders and see which component took time (not needed in this practical) |

### Other browsers

| Browser | How |
|---|---|
| Microsoft Edge | open the Edge Add-ons store, search **React Developer Tools** (Edge can also install Chrome Web Store extensions) |
| Firefox | open Firefox Add-ons, search **React Developer Tools** |

### If you do not see the tabs

| Problem | Fix |
|---|---|
| Tabs not visible after install | **reload the page**, then close and reopen Developer Tools |
| Tabs hidden | widen the Developer Tools panel, or click the **»** arrow |
| Icon is grey | the page does not use React, or the React app is not running |
| Using an Incognito window | Extensions → React Developer Tools → Details → turn on **Allow in Incognito** |
| Opening an `html` file directly from disk (`file://...`) | Extensions → React Developer Tools → Details → turn on **Allow access to file URLs**, then reload |
| Extension disabled | open `chrome://extensions` and switch it on |

Note: the extension is only a viewer. It does not change your app and does not send your data anywhere.

---

## Table of contents

- [Step 0: Install React Developer Tools](#step-0-install-react-developer-tools-do-this-first)
- [Part 0: Overview and how to run](#part-0-overview-and-how-to-run)
- [Part 1: Custom hooks, the theory](#part-1-custom-hooks-the-theory)
- [Part 2: Program 1, useToggle](#part-2-program-1-usetoggle)
- [Part 3: Program 2, useFetch (plus Extra: loading and error)](#part-3-program-2-usefetch)
- [Part 4: Program 3, useDebugValue](#part-4-program-3-usedebugvalue)
- [Part 5: Real practical use cases](#part-5-real-practical-use-cases)
- [Part 6: Workflow, from idea to finished hook](#part-6-workflow-from-idea-to-finished-hook)
- [Part 7: Practice programs with solutions](#part-7-practice-programs-with-solutions)
- [Part 8: Advanced theory (B.Tech level)](#part-8-advanced-theory-btech-level)
- [Part 9: Revision material](#part-9-revision-material)
- [Appendix: Quick refresher](#appendix-quick-refresher-basics-used-in-this-guide)

---

# Part 0: Overview and how to run

## The programs

| # | Level | Task | Hooks involved |
|---|---|---|---|
| 1 | A | Create a `useToggle` custom hook that returns a Boolean flag and a function to toggle it (it also carries a `useDebugValue` label) | `useState`, `useDebugValue` |
| 2 | B | Create a custom hook `useFetch` that fetches data from an API and returns it | `useState`, `useEffect` |
| 2 Extra | B | Extended version of the fetch hook that also returns `error` and `isLoading` | `useState`, `useEffect` |
| 3 | B | Use `useDebugValue` in the custom hooks to see their values in React DevTools | `useDebugValue` |

How this guide is organised: **Program 2 stops at fetching the API**, so the core idea is easy to see. The loading state and the error state are explained in a separate **Extra** section (Part 3), with their own hook and component. Program 3 and Program 1 show how `useDebugValue` is added to custom hooks.

Note: the practical text says `is_loading`. In JavaScript the usual style is camelCase, so this guide uses `isLoading`. Both are only names; you may rename it.

## Bonus programs (practice, solved)

| # | Hook | What it teaches |
|---|---|---|
| B1 | `useCounter` | hook with parameters, returning an object with several functions |
| B2 | `useLocalStorage` | lazy initial state, saving data in the browser |
| B3 | `useDebounce` | timers and cleanup inside a hook |
| B4 | `useWindowSize` | browser events inside a hook |
| B5 | `useOnlineStatus` | two events, cleanup of both |

## How to run

**Option 1: no installation.** Open the `html` folder and double-click `P1.html`, `P2.html`, `P2_Extra.html`, `P3.html` (and `B1.html` to `B5.html`). Internet is needed because React is loaded from a CDN. In these files the hook and the component are in the same file; in the project they are in separate files.

**Option 2: Vite project** (needs Node.js 18 or later; check with `node -v`).

```bash
cd custom-hooks-lab
npm install
npm run dev
```

Open the address shown in the terminal (usually http://localhost:5173). Use the buttons at the top to switch between programs.

## Folder structure

```
custom-hooks-lab/
├── html/                   standalone version of each program
├── index.html              has the empty <div id="root">
├── package.json            project name, scripts, libraries
├── vite.config.js          tells Vite to understand React
└── src/
    ├── main.jsx            puts <App /> in the page
    ├── App.jsx             buttons to choose a program
    ├── index.css           styling
    ├── hooks/              ALL custom hooks live here
    │   ├── useToggle.js         (Program 1)
    │   ├── useFetch.js          (Program 2)
    │   ├── useFetchFull.js      (Program 2 Extra: loading and error)
    │   ├── useFetchDebug.js     (Program 3)
    │   └── useCounter.js, useLocalStorage.js, useDebounce.js,
    │       useWindowSize.js, useOnlineStatus.js   (bonus)
    ├── programs/           components that USE the hooks
    │   ├── P1UseToggle.jsx
    │   ├── P2UseFetch.jsx
    │   ├── P2ExtraLoadingError.jsx
    │   └── P3UseDebugValue.jsx
    └── bonus/              B1 to B5 demo components
```

Why two kinds of files? A **custom hook** holds *logic* (no screen). A **component** holds *screen* and calls the hook. Keeping them apart is the main idea of this practical.

---

# Part 1: Custom hooks, the theory

(If any basic word below is unfamiliar, such as Promise or dependency array, see the [Appendix](#appendix-quick-refresher-basics-used-in-this-guide) at the end.)

## 1.1 The problem

Imagine three screens in a project: a *Users* page, a *Posts* page and a *Todos* page. Each needs to call an API and keep the result in state. Without custom hooks every page repeats the same lines:

```jsx
function UsersPage() {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch("/users")
      .then((response) => response.json())
      .then((json) => setData(json));
  }, []);
  // ... the same again in PostsPage and TodosPage
}
```

Problems with copying code:

1. If there is a bug, you must fix it in three places.
2. If you want to add a feature (say, a loading message), you must edit three places.
3. The component becomes long and mixes **what to show** with **how to get the data**.
4. Different people write the same logic slightly differently, so the app becomes inconsistent.
5. It is hard to test logic that is stuck inside a screen.

## 1.2 The solution: a custom hook

A **custom hook** is your own function, whose name starts with `use`, that **calls other hooks** inside it so that stateful logic can be reused.

```jsx
function UsersPage() {
  const users = useFetch("/users");        // one line
}
function PostsPage() {
  const posts = useFetch("/posts");        // one line
}
```

**Definition (write this in exams):** *A custom hook is a JavaScript function whose name starts with "use" and that can call other hooks. It lets us extract component logic into a reusable function.*

**In one sentence:** *Components decide what to show; custom hooks decide how the data and behaviour work.*

## 1.3 Analogies

**Analogy 1: the recipe card.** A recipe card for "tea" lists the steps: boil water, add leaves, add milk, wait, pour. Every home uses the same card, but each person makes **their own cup**. A custom hook is the recipe card; each component that calls it gets **its own state**, not a shared one.

**Analogy 2: the mixer-grinder.** The company designs one machine (the hook). Every kitchen buys one. What you grind (inputs) is yours; the juice (outputs) is yours. Nobody shares the jar.

**Analogy 3: ordering food online (for `useFetch`).**

| Food order | `useFetch` |
|---|---|
| You place the order | the effect calls `fetch(url)` |
| "Preparing your order..." | `isLoading = true` (Extra version) |
| Food arrives | `data` has the result |
| "Restaurant is closed / item unavailable" | `error` has a message (Extra version) |

The simple Program 2 only handles "food arrives" (`data`). Waiting and "unavailable" are added in the Extra section.

**Analogy 4: car dashboard (for `useDebugValue`).** The engine (your hook) is hidden under the bonnet. The dashboard label "Fuel: 40%" lets the mechanic see inside without opening anything. `useDebugValue` puts a label on the hook in React DevTools.

## 1.4 Custom hook vs other things

| | Normal function | Component | Custom hook |
|---|---|---|---|
| Name | any | starts with Capital letter | starts with `use` |
| Returns | anything | JSX (screen) | anything (values, functions) |
| Can call hooks? | **No** | Yes | **Yes** |
| Has own state? | No | Yes | Yes (inside the component that uses it) |
| Used as | `format(x)` | `<Card />` | `useToggle()` |

Before hooks (older React), logic was shared with **higher-order components** and **render props**. They worked but made code deeply nested ("wrapper hell"). Custom hooks do the same job with plain functions.

## 1.5 Rules and conventions for custom hooks

1. **The name must start with `use`** (`useToggle`, `useFetch`). This lets React's ESLint plugin check the rules of hooks for it, and lets other programmers recognise it.
2. **Follow the rules of hooks inside it**: hooks at the top level, not inside `if` or loops.
3. **Call it only from a component or another custom hook.**
4. **State is not shared.** Every call creates fresh state (see the diagram below).
5. **Put hooks in a `hooks/` folder**, one hook per file, file name = hook name.
6. Prefer **one clear job** for each hook.

## 1.6 Each call gets its own state

```
function Header()  { const [isOn, toggle] = useToggle(); ... }   ← its own isOn
function Sidebar() { const [isOn, toggle] = useToggle(); ... }   ← a different isOn

   Header                     Sidebar
 ┌─────────────┐          ┌─────────────┐
 │ useToggle() │          │ useToggle() │
 │  isOn=true  │          │  isOn=false │
 └─────────────┘          └─────────────┘
   separate boxes, same recipe
```

Toggling the header does **not** change the sidebar. If you need *shared* state, use Context (later) or lift the state up to a common parent.

## 1.7 Anatomy of a custom hook

```
export default function useFetch(url) {        ← 1. name starts with "use", takes INPUTS (parameters)
  const [data, setData] = useState(null);      ← 2. state (built-in hook)
  useEffect(() => { ... }, [url]);             ← 3. effect (built-in hook)
  useDebugValue(...);                          ← 4. optional label for React DevTools
  return data;                                 ← 5. OUTPUT (what the component receives)
}
```

```
 INPUT                       HOOK                         OUTPUT
 (url)  ─────►  ┌───────────────────────────┐  ─────►  data
                │ useState  +  useEffect    │
                │ (hidden logic)            │
                └───────────────────────────┘
```

| Part | Purpose | Required? |
|---|---|---|
| `export default function useX` | defines the hook; `export` lets other files import it | yes |
| parameters | make the hook flexible (url, delay, initial value) | optional |
| built-in hooks inside | store state, run effects, keep refs | at least one, or the function is not a hook |
| `useDebugValue` | readable label in DevTools | optional |
| `return` | give results to the component | optional (some hooks return nothing) |

## 1.8 What to return: array or object?

| | Return an array `[a, b]` | Return an object `{ a, b }` | Return a single value |
|---|---|---|---|
| Caller writes | `const [isOn, toggle] = useToggle()` | `const { data, error } = useFetchFull(url)` | `const users = useFetch(url)` |
| Naming | caller chooses any names | caller uses the property names (or renames: `data: users`) | caller chooses the name |
| Order | matters | does not matter | - |
| Best when | 2 values, like `useState` | 3 or more values, or the caller may need only some | exactly one result |

That is why `useToggle` returns an array, the Extra fetch hook returns an object, and the simple `useFetch` returns just the data.

## 1.9 Before and after: toggle logic

**Without a custom hook** (copied in every component):

```jsx
const [isOpen, setIsOpen] = useState(false);
const toggle = () => setIsOpen((prev) => !prev);
```

**With a custom hook:**

```jsx
const [isOpen, toggle] = useToggle(false);
```

## 1.10 Where does the hook run? (render flow)

```
1. React calls your component function  (e.g. FetchDemo)
2. Component calls  useFetch(url)
3.   useFetch calls useState and useEffect   ← React records them for THIS component
4. useFetch returns data (null the first time)
5. Component builds JSX using it
6. React shows the screen
7. After the screen is shown, the effect runs (the fetch starts)
8. Data arrives ─► setData ─► go to step 1 (re-render, now data is filled)
```

A custom hook is not a new React feature. It is just **a normal function call in step 2**. React sees only the built-in hooks inside it.

## 1.11 Benefits of custom hooks (why professionals use them)

| Benefit | Meaning |
|---|---|
| **Reuse** | write once, use in any number of components |
| **Smaller components** | a component with a hook is mostly JSX, easy to read |
| **One place to fix** | a bug fix or new feature reaches every screen at once |
| **Separation of concerns** | UI code and logic code are in different files |
| **Easy testing** | the logic can be tested without any screen |
| **Readable names** | `useOnlineStatus()` explains itself better than 15 lines of effects |
| **Composable** | small hooks combine into bigger hooks |
| **Team friendly** | one developer builds the hook, another builds the screen |

## 1.12 When to create a custom hook, and when not

| Create a custom hook when | Do **not** create one when |
|---|---|
| the same state + effect code appears in **two or more** components | the code is one line and used once |
| a component is long because of logic, not because of JSX | there is no hook inside (then a normal function is enough) |
| you want to give a name to a behaviour (`useOnlineStatus`) | you only want to share a constant or a calculation |
| the logic needs cleanup (timer, event listener) and you keep forgetting it | you would pass ten parameters to make it fit every case |

Rule of thumb: **if you copy-paste a state + effect combination a second time, make it a hook.**

## 1.13 Naming and file conventions

| Item | Convention | Example |
|---|---|---|
| Hook name | starts with `use` + capital letter | `useToggle`, `useFetch` |
| File name | same as the hook | `useToggle.js` |
| Folder | `src/hooks/` | `src/hooks/useToggle.js` |
| Export | `export default function useX` (or a named export) | |
| Extension | `.js` is enough (no JSX inside); `.jsx` if it returns JSX | |
| Returned names | clear and short | `isOn`, `toggle`, `isLoading` |
| Booleans | start with `is`, `has`, `should` | `isOn`, `hasError` |

## 1.14 Kinds of custom hooks (with examples)

| Kind | What it does | Examples |
|---|---|---|
| State helpers | wrap `useState` with ready-made actions | `useToggle`, `useCounter`, `useInput` |
| Data hooks | talk to servers or storage | `useFetch`, `useLocalStorage` |
| Browser hooks | connect to browser features | `useWindowSize`, `useOnlineStatus`, `useDocumentTitle` |
| Timing hooks | timers and delays | `useDebounce`, `useInterval` |
| UI / DOM hooks | work with elements | `useOnClickOutside`, `useHover` |
| App hooks | business rules of your app | `useAuth`, `useCart` |

## 1.15 What can go inside a custom hook

| Allowed | Not allowed |
|---|---|
| any built-in hook (`useState`, `useEffect`, `useRef`, `useContext`, ...) | JSX return meant for the screen (that is a component) |
| other custom hooks | calling hooks inside `if`, loops, or after an early `return` |
| normal JavaScript (functions, loops, calculations) | calling the hook from a normal function or a class component |
| parameters and a return value of any type | changing state during the render itself |

## 1.16 A custom hook and the component life cycle

The hook has no life of its own. It **lives and dies with the component that calls it**.

```
Component appears (mount)  ─►  hook state created, effects run
Component re-renders       ─►  hook returns the latest state, effects re-run only if dependencies changed
Component disappears       ─►  effect cleanup functions run, hook state is thrown away
```

This is why timers and listeners started inside a hook must be stopped in a **cleanup** function: when the component leaves, the cleanup runs automatically.

## 1.17 Custom hook, props, context, Redux: which one when?

| Need | Use |
|---|---|
| send data from parent to child | props |
| reuse **logic** (with its own state per component) | **custom hook** |
| share **the same state** between many distant components | Context |
| large app-wide state | Redux or similar |
| server data with caching | React Query / SWR (these are made of custom hooks) |

A custom hook can also **use** context or a store inside it (for example `useAuth` calls `useContext`).

## 1.18 How custom hooks appear in React DevTools

Open **⚛ Components** and select a component. The right panel lists its hooks. DevTools shows the **name of your custom hook** (without the `use` prefix) and, inside it, the built-in hooks it uses:

```
Without useDebugValue                 With useDebugValue
─────────────────────                 ──────────────────
hooks                                 hooks
  Fetch                                 Fetch: "10 items loaded"   ← your label
    State: [{…}, {…}, …]                  State: [{…}, {…}, …]
    Effect: ƒ ()                          Effect: ƒ ()
```

So **custom hooks are visible in DevTools by their name** and `useDebugValue` adds a human-readable summary next to it. Details in Part 4.

## 1.19 Key points to remember

1. A custom hook = a function named `useSomething` that calls other hooks.
2. It shares **logic**, not **state**: each call gets its own state.
3. Inputs are parameters, outputs are the return value.
4. Follow the rules of hooks inside it.
5. Keep each hook small and focused on one job.
6. Always clean up timers and listeners.
7. Add `useDebugValue` to hooks that are shared or hard to understand in DevTools.

---

# Part 2: Program 1, useToggle

## Aim

Create a custom hook `useToggle` that returns a Boolean flag and a function that flips it. The hook also carries a small `useDebugValue` label, so that DevTools shows `ON` or `OFF`.

## Concepts used

`useState`, functional update `prev => !prev`, default parameter, returning an array, array destructuring, `useDebugValue` (simple form).

## What is a toggle?

A **toggle** is a switch with two positions: on and off. In programs it is a **Boolean** (`true` or `false`). Almost every interface has toggles: a menu that opens and closes, a password that is shown or hidden, dark mode on or off. Writing `useState(false)` and a flip function again and again is boring, so we put it in one hook.

## Code

**The hook:** `src/hooks/useToggle.js`

```js
import { useState, useDebugValue } from "react";

export default function useToggle(initialValue = false) {
  const [isOn, setIsOn] = useState(initialValue);

  useDebugValue(isOn ? "ON" : "OFF");

  const toggle = () => setIsOn((prev) => !prev);

  return [isOn, toggle];
}
```

**A component that uses it** (this file is `P1UseToggle.jsx`)

```jsx
import useToggle from "../hooks/useToggle.js";

export default function ToggleDemo() {
  const [showText, toggleText] = useToggle(false);
  const [isLightOn, toggleLight] = useToggle(true);

  return (
    <div>
      <h2>Demo 1: Show / Hide</h2>
      <button onClick={toggleText}>{showText ? "Hide" : "Show"} text</button>
      {showText && <p>Hello! The flag is true, so you can see me.</p>}

      <h2>Demo 2: Light switch</h2>
      <button onClick={toggleLight}>Switch {isLightOn ? "OFF" : "ON"}</button>
      <p className={isLightOn ? "box on" : "box off"}>
        The light is {isLightOn ? "ON" : "OFF"}
      </p>
    </div>
  );
}
```

## Step by step

1. Create the file `useToggle.js` and a function whose name starts with `use`.
2. Add a parameter `initialValue = false` (if the caller gives nothing, start with `false`).
3. Inside, create state with `useState(initialValue)`.
4. Add `useDebugValue(isOn ? "ON" : "OFF")` so DevTools shows a readable label (optional but useful).
5. Create a function `toggle` that flips the flag using `prev => !prev`.
6. Return `[isOn, toggle]`.
7. In the component, import the hook and call it: `const [showText, toggleText] = useToggle(false);`.
8. Use `showText` to decide what to show and `toggleText` as the button's `onClick`.

## Line-by-line explanation of the hook

| Line | Code | Meaning |
|---|---|---|
| 1 | `import { useState, useDebugValue } from "react";` | bring the two built-in hooks we use |
| 3 | `export default function useToggle(initialValue = false) {` | our hook; name starts with `use`; the parameter has the default `false`; `export default` lets other files import it |
| 4 | `const [isOn, setIsOn] = useState(initialValue);` | state holds the flag; starts with the given value |
| 6 | `useDebugValue(isOn ? "ON" : "OFF");` | tells DevTools to show `ON` or `OFF` next to this hook. It does not change the screen |
| 8 | `const toggle = () => setIsOn((prev) => !prev);` | function that sets the flag to the opposite of its latest value. `!` means NOT |
| 10 | `return [isOn, toggle];` | give the flag and the function to the caller as an array |

## Line-by-line explanation of the component

| Code | Meaning |
|---|---|
| `useToggle(false)` | first flag starts as `false` (text hidden) |
| `useToggle(true)` | second flag starts as `true` (light on). **Two calls, two separate flags** |
| `[showText, toggleText]` | array destructuring: first item is the flag, second is the function |
| `onClick={toggleText}` | pass the function itself (no brackets); React calls it on click |
| `{showText ? "Hide" : "Show"}` | button label depends on the flag |
| `{showText && <p>...</p>}` | paragraph exists only when the flag is `true` |

## Diagram

```
 Component                         useToggle (hook)
┌───────────────────┐   call     ┌──────────────────────────┐
│ useToggle(false)  │ ─────────► │ isOn = useState(false)   │
│                   │ ◄───────── │ useDebugValue("OFF")     │
│ [showText,        │  [false,   │ toggle = () => flip isOn │
│  toggleText]      │   toggle]  └──────────────────────────┘
└───────────────────┘
        │  click button
        ▼
   toggleText()  ─►  setIsOn(prev => !prev)  ─►  re-render  ─►  new screen
```

## Trace table (showText flag)

| Action | prev | new `showText` | Button | Paragraph | DevTools label |
|---|---|---|---|---|---|
| page loads | - | false | Show text | hidden | `"OFF"` |
| click | false | true | Hide text | visible | `"ON"` |
| click | true | false | Show text | hidden | `"OFF"` |

## Expected output

```
Demo 1: Show / Hide
[ Show text ]

Demo 2: Light switch
[ Switch OFF ]
┌───────────────────────┐
│ The light is ON       │   (green box)
└───────────────────────┘
```

## What you see in React DevTools

Open ⚛ Components and select **ToggleDemo**. Because the component calls `useToggle` twice, you see two entries:

```
hooks
  Toggle: "OFF"        ← first call  (showText)
    State: false
  Toggle: "ON"         ← second call (isLightOn)
    State: true
```

Click the buttons on the page and watch the labels change. This also **proves that each call has its own state**.

## Why `prev => !prev` and not `!isOn`?

`setIsOn(!isOn)` uses the value from the render in which the function was created. If it runs twice in one event, both calls use the same old value and the flag flips only once. `prev` is always the latest value, so two calls flip twice.

## Variations of the same hook

**Return an object with more actions:**

```js
export default function useToggle(initialValue = false) {
  const [isOn, setIsOn] = useState(initialValue);
  const toggle = () => setIsOn((prev) => !prev);
  const turnOn = () => setIsOn(true);
  const turnOff = () => setIsOn(false);
  return { isOn, toggle, turnOn, turnOff };
}
// use: const { isOn, toggle, turnOff } = useToggle();
```

**Return the setter too:** `return [isOn, toggle, setIsOn];` so the caller can force a value.

## Key points

1. The hook holds the state; the component only uses the flag and the function.
2. Default parameter makes the argument optional.
3. Array return lets the caller pick any names, like `useState`.
4. Two calls make two independent flags.
5. `useDebugValue` is only a label for DevTools.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Naming it `toggle` instead of `useToggle` | "Invalid hook call" or lint error | start the name with `use` |
| `onClick={toggleText()}` | runs while rendering, "Too many re-renders" | `onClick={toggleText}` |
| `const [toggle, isOn] = useToggle()` (wrong order) | `toggle is not a function` | follow the order the hook returns |
| Calling the hook inside `if` | hooks order error | call at top level |
| Looking for the label on the page | nothing there | it is in DevTools, Components tab |

## Try it yourself

1. Make the hook accept an optional function that runs after each toggle (for example, to log it).
2. Return `[isOn, toggle, setIsOn]` so a menu can be closed with `setIsOn(false)`.
3. Build a modal (popup) with this hook.

## Viva questions

1. **Why must the name start with `use`?** So React tooling and developers recognise it as a hook and check the rules of hooks.
2. **Do two components using `useToggle` share the flag?** No. Each call makes its own state.
3. **Why return an array?** So the caller can choose any names, like with `useState`.
4. **What does `prev` mean in `setIsOn(prev => !prev)`?** The latest state value, supplied by React.
5. **What does the `useDebugValue` line do?** Shows `ON` or `OFF` next to the hook in React DevTools; no effect on the app.

---

# Part 3: Program 2, useFetch

## Aim

Create a custom hook that fetches data from an API and returns it. This program stops at **fetching the API**. The loading state and the error state are in the **Extra** section after it.

## Concepts used

`useState`, `useEffect` with dependency `[url]`, `fetch`, Promise chain (`.then().then()`), returning one value, conditional rendering with `&&`.

## Key words

| Word | Meaning |
|---|---|
| **API** | an address on the internet that gives data when you ask |
| **JSON** | the text format of that data, like `[{"id":1,"name":"Asha"}]` |
| **fetch** | the browser function that asks the API |
| **Promise** | a result that will arrive later |
| **side effect** | work outside rendering (here: network call) |
| **JSONPlaceholder** | a free fake API for practice (`https://jsonplaceholder.typicode.com/users` gives 10 users) |

## Code

**The hook:** `src/hooks/useFetch.js`

```js
import { useState, useEffect } from "react";

export default function useFetch(url) {
  const [data, setData] = useState(null);

  useEffect(() => {
    fetch(url)
      .then((response) => response.json())
      .then((json) => setData(json));
  }, [url]);

  return data;
}
```

**The component that uses it:** `src/programs/P2UseFetch.jsx`

```jsx
import useFetch from "../hooks/useFetch.js";

export default function FetchDemo() {
  const users = useFetch("https://jsonplaceholder.typicode.com/users");

  return (
    <div>
      <h2>Users</h2>
      <ul>
        {users && users.map((user) => (
          <li key={user.id}>
            {user.name} ({user.email})
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## Step by step

1. Create a state `data` that starts as `null` ("nothing yet").
2. Use `useEffect` so that the request runs after the screen is drawn.
3. Call `fetch(url)`; it returns a Promise.
4. First `.then`: convert the response to usable data with `response.json()`.
5. Second `.then`: save the data with `setData(json)`. This changes state, so React draws the screen again.
6. Put `[url]` in the dependency array so the effect runs again if the URL changes.
7. Return `data`.
8. In the component, call `const users = useFetch(url)`.
9. Show the list with `users && users.map(...)`. The `users &&` part prevents a crash while `users` is still `null`.

## Line-by-line explanation of the hook

| Line | Code | Meaning |
|---|---|---|
| 1 | `import { useState, useEffect } from "react";` | two built-in hooks |
| 3 | `export default function useFetch(url) {` | the **input** is the address to call |
| 4 | `const [data, setData] = useState(null);` | `data` is empty at first. `null` means "nothing" |
| 6 | `useEffect(() => {` | run after the screen is shown |
| 7 | `fetch(url)` | send the request; returns a Promise |
| 8 | `.then((response) => response.json())` | when the reply arrives, convert its body from JSON text to JavaScript data. `response.json()` also returns a Promise |
| 9 | `.then((json) => setData(json));` | when the conversion finishes, store the result in state |
| 10 | `}, [url]);` | run once at the start, and again whenever `url` changes |
| 12 | `return data;` | hand the data to the component |

## Line-by-line explanation of the component

| Code | Meaning |
|---|---|
| `const users = useFetch("...users")` | call the hook; `users` is `null` first, then an array of 10 users |
| `{users && users.map(...)}` | `&&` means: only if `users` is not `null`, run `map` |
| `users.map((user) => (<li>...))` | make one `<li>` for each user |
| `key={user.id}` | unique key so React can track each list item |
| `{user.name} ({user.email})` | show name and email |

## The promise chain, explained slowly

```js
fetch(url)                                   // step 1: ask the server      → returns Promise A
  .then((response) => response.json())       // step 2: when A is ready, read the body → returns Promise B
  .then((json) => setData(json));            // step 3: when B is ready, save the data
```

```
 time ──────────────────────────────────────────────────────────────►
 fetch(url) sent ─────► server thinks ─────► response arrives ─► json() ─► setData(json)
 (screen already shown with an empty list)                                  (screen shown again with list)
```

Each `.then` receives **what the previous step returned**. That is why we can write one step after another.

## Data-flow diagram

```
FetchDemo (component)                    useFetch (hook)                     Server
────────────────────                    ───────────────                     ──────
call useFetch(url) ───────────────────► data = null
◄─── returns null
screen: empty list
                                         effect runs ──── fetch(url) ──────► request
                                                                              │
                                         ◄──────────────── JSON ◄─────────────┘
                                         setData(json)
re-render (state changed)
call useFetch(url) ───────────────────► returns [10 users]
screen: list of users
```

## Trace table

| Moment | `data` returned | Screen |
|---|---|---|
| first render | `null` | heading only, no list items |
| response arrives, `setData` called | - | React schedules a re-render |
| second render | array of 10 users | 10 list items |

## Expected output

```
Users
• Leanne Graham (Sincere@april.biz)
• Ervin Howell (Shanna@melissa.tv)
• Clementine Bauch (Nathan@yesenia.net)
... (10 users)
```

## Dependency array `[url]` explained

| Dependency array | Effect runs | Result for `useFetch` |
|---|---|---|
| none | after **every** render | endless loop: fetch → setData → render → fetch ... |
| `[]` | once | the first URL only; changing the URL does nothing |
| `[url]` | first time, and every time `url` changes | correct |

## Things that surprise beginners

1. **Two requests in the Network tab.** In development, `<StrictMode>` runs every effect twice to find bugs. It does not happen in the production build.
2. **The list appears a moment later.** The first render happens before the data exists. That is normal.
3. **Why `users &&`?** Without it, `null.map` crashes the page.
4. **Why not call `fetch` directly in the component?** The component runs again after every state change, so you would send request after request, endlessly.
5. **Why is the effect function not `async`?** React expects the effect to return nothing or a cleanup function, but an `async` function returns a Promise.

## Key points

1. The hook hides how data is fetched; the component only asks for data.
2. Start with `null` and guard with `&&`.
3. `fetch` always goes inside `useEffect`.
4. `[url]` decides when to fetch again.
5. Returning a single value keeps the first version simple.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Forgetting `[url]` | endless requests | add the dependency array |
| `users.map` without checking | "Cannot read properties of null (reading 'map')" | `users && users.map(...)` |
| Calling `fetch` in the component body | request on every render | put it inside `useEffect` |
| Forgetting the second `.then` | `data` is a Promise, not data | return `response.json()` and chain another `.then` |
| Missing `key` | warning in console | `key={user.id}` |
| Misspelled URL | nothing shown and no message (the simple version shows no errors) | see the Extra section |

## Try it yourself

1. Change the URL to `/posts` and display `post.title`.
2. Show only the first 5 items with `users.slice(0, 5)`.
3. Make the hook return the data and also write `console.log` in the effect to see when it runs.

## Viva questions

1. **Why is the request inside `useEffect`?** Fetching is a side effect and must not run during rendering.
2. **What does `[url]` do?** Reruns the effect when the URL changes.
3. **Why start `data` with `null`?** There is no data before the response arrives.
4. **What are the two `.then` calls?** First converts the response to JSON, second stores it in state.
5. **What happens with no dependency array?** The effect runs after every render; with `setData` inside it causes an endless loop.

---

## Extra logic (optional): loading and error states

Learn this after you understand the simple version.

### Why do we need it?

The simple hook has three weaknesses:

| Situation | What the user sees with the simple hook |
|---|---|
| Waiting for a slow server | an empty page, no hint that something is happening |
| Wrong address (404) or server error (500) | an empty page, no reason shown |
| No internet | an empty page, silently |

So we add two more pieces of state, `isLoading` and `error`.

### The three situations of a request

| Situation | `isLoading` | `data` | `error` | What the screen shows |
|---|---|---|---|---|
| waiting | `true` | `null` | `null` | "Loading..." |
| success | `false` | the result | `null` | the list |
| failure | `false` | `null` | message | the error |

```
          url changes (or first load)
                    │
                    ▼
             ┌─────────────┐
             │   LOADING   │  isLoading = true, data = null, error = null
             └──────┬──────┘
        response ok │        │ 404 / 500 / no internet
                    ▼        ▼
             ┌──────────┐  ┌──────────┐
             │ SUCCESS  │  │  ERROR   │
             │ data=[..]│  │ error="…"│
             └──────────┘  └──────────┘
                    isLoading = false in both
```

### Extra code

**The extended hook:** `src/hooks/useFetchFull.js`

```js
import { useState, useEffect, useDebugValue } from "react";

export default function useFetchFull(url) {
  const [data, setData] = useState(null);
  const [error, setError] = useState(null);
  const [isLoading, setIsLoading] = useState(true);

  useDebugValue({ data, error, isLoading }, (state) => {
    if (state.isLoading) return "Loading";
    if (state.error) return "Error: " + state.error;
    return "Success: " + state.data.length + " items";
  });

  useEffect(() => {
    setIsLoading(true);
    setError(null);
    setData(null);

    fetch(url)
      .then((response) => {
        if (!response.ok) throw new Error("HTTP error " + response.status);
        return response.json();
      })
      .then((json) => setData(json))
      .catch((err) => setError(err.message))
      .finally(() => setIsLoading(false));
  }, [url]);

  return { data, error, isLoading };
}
```

**The component:** `src/programs/P2ExtraLoadingError.jsx` (try the "Wrong address" button)

```jsx
import { useState } from "react";
import useFetchFull from "../hooks/useFetchFull.js";

export default function FetchFullDemo() {
  const [resource, setResource] = useState("users");
  const { data, error, isLoading } = useFetchFull(
    "https://jsonplaceholder.typicode.com/" + resource
  );

  return (
    <div>
      <button onClick={() => setResource("users")}>Users</button>
      <button onClick={() => setResource("posts")}>Posts</button>
      <button onClick={() => setResource("todos")}>Todos</button>
      <button onClick={() => setResource("wrong-address")}>Wrong address</button>

      <h2>Showing: {resource}</h2>

      {isLoading && <p>Loading...</p>}
      {error && <p>Error: {error}</p>}
      {data && (
        <ul>
          {data.slice(0, 5).map((item) => (
            <li key={item.id}>{item.name || item.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### What is new compared with the simple hook?

| Addition | Why |
|---|---|
| `useState(null)` for `error` | store the error message |
| `useState(true)` for `isLoading` | start in the waiting situation, because the effect will start a request at once |
| `setIsLoading(true); setError(null); setData(null);` at the start of the effect | reset to "waiting" every time the URL changes, so old data or old error is not shown with a new request |
| `if (!response.ok) throw new Error(...)` | `fetch` does **not** fail on 404 or 500, so we make it fail ourselves; `throw` jumps to `.catch` |
| `.catch((err) => setError(err.message))` | store the text of the error (network failure or our own `throw`) |
| `.finally(() => setIsLoading(false))` | runs after success **and** failure, so loading always stops |
| `return { data, error, isLoading }` | three values, so an **object** is better than an array |
| `useDebugValue(...)` | DevTools shows `"Loading"`, `"Error: ..."` or `"Success: 10 items"` |

### How the call changes

```jsx
// simple
const users = useFetch(url);

// extended
const { data, error, isLoading } = useFetchFull(url);
```

### How the promise chain flows

```
fetch(url)
   │
   ├─ network failure ───────────────────────────────┐
   ▼                                                  │
.then(response)                                       │
   │  response.ok false? ── throw Error ──────────────┤
   ▼                                                  ▼
.then(json) ─► setData(json)                      .catch ─► setError(message)
   │                                                  │
   └──────────────────────┬───────────────────────────┘
                          ▼
                    .finally ─► setIsLoading(false)
```

| Method | Runs when | Used for |
|---|---|---|
| `.then` | the step before succeeded | use the result |
| `.catch` | any earlier step failed or `throw` happened | handle the error |
| `.finally` | always, at the end | stop the loader |

### Trace table (extended version)

| Moment | `url` | `isLoading` | `data` | `error` | Screen |
|---|---|---|---|---|---|
| first render | .../users | true | null | null | Loading... |
| response arrives | .../users | false | 10 users | null | list of 5 names |
| click "Posts" | .../posts | true (reset by effect) | null | null | Loading... |
| response arrives | .../posts | false | 100 posts | null | list of 5 titles |
| click "Wrong address" | .../wrong-address | true | null | null | Loading... |
| server says 404 | .../wrong-address | false | null | "HTTP error 404" | Error: HTTP error 404 |

### Other ways to write the extended hook

**Version A: async / await** (same behaviour, different style)

```js
useEffect(() => {
  async function load() {
    setIsLoading(true);
    setError(null);
    setData(null);
    try {
      const response = await fetch(url);
      if (!response.ok) throw new Error("HTTP error " + response.status);
      const json = await response.json();
      setData(json);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  }
  load();
}, [url]);
```

| `.then` chain | `async/await` |
|---|---|
| `.then(...)` | `await` |
| `.catch(...)` | `try { } catch { }` |
| `.finally(...)` | `finally { }` |

**Version B: protection against race conditions**

A **race condition**: click "Users" and at once "Posts". Two requests are on the way. If the users answer arrives last, it overwrites the posts. Fix:

```js
useEffect(() => {
  let ignore = false;
  setIsLoading(true);
  setError(null);
  setData(null);

  fetch(url)
    .then((response) => {
      if (!response.ok) throw new Error("HTTP error " + response.status);
      return response.json();
    })
    .then((json) => { if (!ignore) setData(json); })
    .catch((err) => { if (!ignore) setError(err.message); })
    .finally(() => { if (!ignore) setIsLoading(false); });

  return () => { ignore = true; };
}, [url]);
```

```
click Users ─► request A (ignore_A = false)
click Posts ─► cleanup: ignore_A = true ─► request B (ignore_B = false)
A arrives late ─► ignore_A is true ─► ignored      ✔
B arrives      ─► ignore_B is false ─► saved       ✔
```

**Version C: cancel the request with AbortController**

```js
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal })
    .then((r) => r.json())
    .then((json) => setData(json))
    .catch((err) => { if (err.name !== "AbortError") setError(err.message); });
  return () => controller.abort();
}, [url]);
```

### Common mistakes (extended version)

| Mistake | Result | Fix |
|---|---|---|
| Not checking `response.ok` | 404 is treated as success; `json()` may fail | `if (!response.ok) throw ...` |
| Not resetting state when the URL changes | old data shown with new URL, or old data together with an error | reset at the start of the effect |
| Showing `data` while `isLoading` | stale items flash | check `isLoading` first, or reset `data` |
| Rendering the `error` object | "Objects are not valid as a React child" | store `err.message` (a string) |
| CORS error in console | the server does not allow your site | use an API that allows it, or a proxy |

### Extra viva questions

1. **Why is `isLoading` initially `true`?** The effect starts a request right after the first render, so the first screen is already a waiting screen.
2. **Why check `response.ok`?** `fetch` only rejects on network failure; HTTP errors like 404 still resolve.
3. **What does `.finally` do?** Runs after success or failure, ideal for turning off the loader.
4. **Why return an object here?** Three values; the caller can pick by name and ignore the order.
5. **Why reset `data` at the start of each request?** To avoid showing old data with a new error or a new loading state.

### Try it (extended version)

1. Add a `refetch` function so a button can reload the data (hint: a `count` state in the dependency array).
2. Convert the hook to async/await and confirm it behaves the same.
3. Add the race-condition protection from Version B.

---

# Part 4: Program 3, useDebugValue

## Aim

Use `useDebugValue` in the custom hooks so that their values can be seen in React DevTools.

## Before you start

Install **React Developer Tools** (see **Step 0** at the top of this guide). Without it you cannot see the result of this program.

## The problem it solves

Your component calls `useFetch(url)`. In React DevTools you can normally see the **raw built-in hooks** inside it:

```
hooks
  Fetch
    State: null
    Effect: ƒ ()
```

For a bigger hook with several states this becomes a puzzle: *which State is `data`? Which is `isLoading`?* With `useDebugValue` we attach a readable label:

```
hooks
  FetchDebug: "10 items loaded"
    State: [{…}, {…}, …]
    Effect: ƒ ()
```

## What is `useDebugValue`?

A built-in hook that lets you add a **label to a custom hook** inside **React DevTools**. It changes nothing on the screen, nothing in the console, and nothing in how the app behaves.

**Syntax**

```js
useDebugValue(value)                 // shows value as it is
useDebugValue(value, formatFunction) // shows formatFunction(value)
```

| Part | Meaning |
|---|---|
| `value` | what you want to see in DevTools |
| `formatFunction` | optional; converts the value into a readable label. React calls it **only when you inspect the component in DevTools**, so it costs nothing during normal running |

**Form 1: simple value** (used in `useToggle`):

```js
useDebugValue(isOn ? "ON" : "OFF");
```

**Form 2: value + formatter** (used in `useFetchDebug`; handy when formatting takes work, such as dates or big arrays):

```js
useDebugValue(data, (value) => (value ? value.length + " items loaded" : "no data yet"));
```

```js
useDebugValue(date, (d) => d.toDateString());      // another example of Form 2
```

## Code

**Hook 1 (already seen):** `useToggle.js` has this line:

```js
useDebugValue(isOn ? "ON" : "OFF");
```

**Hook 2: fetch hook with debug value:** `src/hooks/useFetchDebug.js`

```js
import { useState, useEffect, useDebugValue } from "react";

export default function useFetchDebug(url) {
  const [data, setData] = useState(null);

  useDebugValue(data, (value) => (value ? value.length + " items loaded" : "no data yet"));

  useEffect(() => {
    fetch(url)
      .then((response) => response.json())
      .then((json) => setData(json));
  }, [url]);

  return data;
}
```

**The component:** `src/programs/P3UseDebugValue.jsx` (it uses both hooks, so DevTools shows two labels)

```jsx
import useFetchDebug from "../hooks/useFetchDebug.js";
import useToggle from "../hooks/useToggle.js";

export default function DebugDemo() {
  const users = useFetchDebug("https://jsonplaceholder.typicode.com/users");
  const [showEmail, toggleEmail] = useToggle(false);

  return (
    <div>
      <h2>Users (open React DevTools, Components tab)</h2>
      <button onClick={toggleEmail}>{showEmail ? "Hide" : "Show"} email</button>
      <ul>
        {users && users.map((user) => (
          <li key={user.id}>
            {user.name} {showEmail && "(" + user.email + ")"}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## What is different from Program 2?

Only these lines were added (everything else is identical):

```js
import { ..., useDebugValue } from "react";

useDebugValue(data, (value) => (value ? value.length + " items loaded" : "no data yet"));
```

## Line-by-line explanation

| Code | Meaning |
|---|---|
| `useDebugValue(` | hook call; like any hook, at the top level of the custom hook |
| `data` | the **value**: what we want to watch |
| `(value) => ...` | the **format function**: receives that value and returns the label text |
| `value ? ... : ...` | if there is data, show its count; otherwise show "no data yet" |
| `value.length + " items loaded"` | a readable text such as `10 items loaded` |

## How the formatter works

```
App runs normally                         You open DevTools and select the component
───────────────────                       ──────────────────────────────────────────
useDebugValue(data, formatter)            DevTools asks React: "what is the label?"
   React stores data                         React calls formatter(data)
   formatter is NOT called                   label "10 items loaded" is displayed
   (no work, no slowdown)
```

## How to see it (step by step)

1. Make sure React Developer Tools is installed (Step 0).
2. Run the project (`npm run dev`) and open it in Chrome.
3. Click the **Program 3** button.
4. Press **F12** and click the **⚛ Components** tab.
5. In the tree, select the component **DebugDemo**.
6. In the right panel look under **hooks**. You will see:

```
hooks
  FetchDebug: "10 items loaded"
    State: [{…}, {…}, …]
    Effect: ƒ ()
  Toggle: "OFF"
    State: false
```

(The exact layout can differ a little between DevTools versions. DevTools drops the word `use` from the hook name.)

7. Refresh the page and watch the label go from `"no data yet"` to `"10 items loaded"`.
8. Click **Show email** on the page and watch the Toggle label change to `"ON"`.
9. In `P3UseDebugValue.jsx` change the URL to `.../wrong`. The label stays `"no data yet"`, which shows the simple hook has no error information. Compare with **Program 2 Extra**, where the label becomes `"Error: HTTP error 404"`.

## Diagram

```
 Your app (running)                          Browser DevTools
┌──────────────────────┐                   ┌────────────────────────────┐
│ DebugDemo            │                   │ ⚛ Components tab           │
│   useFetchDebug(url) │  ── inspect ───►  │  DebugDemo                 │
│     useState         │                   │   hooks                    │
│     useDebugValue ───┼─ label ─────────► │    FetchDebug: "10 items…" │
│     useEffect        │                   │                            │
│   useToggle(false)   │                   │    Toggle: "OFF"           │
│     useDebugValue ───┼─ label ─────────► │                            │
└──────────────────────┘                   └────────────────────────────┘
   user sees: list of names                  developer sees: the labels
```

## useDebugValue in the extended hook

The extended hook `useFetchFull` (Program 2 Extra) puts several values in one label:

```js
useDebugValue({ data, error, isLoading }, (state) => {
  if (state.isLoading) return "Loading";
  if (state.error) return "Error: " + state.error;
  return "Success: " + state.data.length + " items";
});
```

| Value | Label in DevTools |
|---|---|
| request in progress | `"Loading"` |
| 404 | `"Error: HTTP error 404"` |
| ok | `"Success: 10 items"` |

Passing an **object** as the first argument and turning it into text in the formatter is a common pattern when you want to watch several variables at once.

## When should you use it?

| Use it | Do not bother |
|---|---|
| in custom hooks shared by many components or by a team | in every small hook |
| when the hook's internal state is confusing in DevTools | when the hook is trivial |
| in hooks of a library you are publishing | when you are only starting; first make the hook work |

React's own advice: do not add debug values to every custom hook. It is most valuable for hooks that are part of shared libraries. In this practical we add it to learn it.

## Other ways to debug a hook

| Method | Good for |
|---|---|
| `console.log` inside the hook | quick checks (remember to remove) |
| React DevTools hook inspection | seeing live state and effects |
| `useDebugValue` | a clean, permanent, readable label |
| Breakpoints in the Sources tab | stepping through the effect |
| Network tab | checking the request, status code, response |

## Debug workflow for hooks

```
Something looks wrong
      │
      ▼
Is the hook called at all? ──► ⚛ Components tab: does the hook name appear?
      │
      ▼
Read the label (useDebugValue) ──► is the value what you expect?
      │
      ▼
Expand the hook ──► check each State / Effect
      │
      ▼
Network tab ──► was the request sent? status code?
      │
      ▼
console.log / breakpoint inside the hook ──► fix ──► remove the log
```

## Key points

1. `useDebugValue` works only inside custom hooks (that is its purpose).
2. It shows in **React DevTools**, not in the page or console.
3. Use the second argument (formatter) for work that should happen only when inspecting.
4. The hook name in DevTools is your function name without `use`.
5. One label per hook is usually enough; use an object to include several values.

## Common mistakes

| Mistake | Result | Fix |
|---|---|---|
| Expecting output in the console or on the page | nothing appears | look in React DevTools, Components tab |
| Calling it inside `if` | hooks-order error | top level only |
| Heavy work directly in the first argument | slows every render | do the work in the **format function** |
| `value.length` when `value` is `null` | crash in DevTools | check `value ?` first, as the code does |
| Forgetting to install the extension | no Components tab | install React Developer Tools (Step 0) |
| Selecting the wrong component | no hooks section | select the component that calls the hook (`DebugDemo`) |

## Try it yourself

1. Add `useDebugValue` to `useCounter` (Bonus 1) to show `count`.
2. Show the URL in the label of `useFetchDebug` too.
3. Show the response time in the label (hint: store `Date.now()` before and after).

## Viva questions

1. **What is `useDebugValue`?** A hook that shows a label for a custom hook in React DevTools.
2. **Does it affect the UI or production behaviour?** No; it is only for debugging.
3. **What is the second argument?** An optional format function, run only when DevTools inspects the hook.
4. **Where do you see the label?** In the ⚛ Components tab, under **hooks**.
5. **Why is it useful?** A custom hook hides several states and effects; the label summarises them.

---

# Part 5: Real practical use cases

## 5.1 Where have you already used custom hooks?

Many popular libraries are collections of custom hooks.

| Library | Hooks | What they do |
|---|---|---|
| React Router | `useNavigate`, `useParams`, `useLocation` | move between pages, read URL data |
| Redux Toolkit | `useSelector`, `useDispatch` | read and update global store |
| React Query / SWR | `useQuery`, `useSWR` | a professional version of our `useFetch` / `useFetchFull`: caching, retry, refetch |
| React Hook Form / Formik | `useForm`, `useFormik` | form values and validation |
| Material UI | `useMediaQuery`, `useTheme` | responsive layout and theme |
| react-use, usehooks-ts, ahooks | hundreds of small hooks | ready-made versions of hooks like ours |

## 5.2 `useToggle` in real projects

| Feature | Flag means |
|---|---|
| Modal / popup | open or closed |
| Dropdown menu, navbar menu on mobile | shown or hidden |
| Sidebar | expanded or collapsed |
| Password field "show / hide" | visible or masked |
| Dark / light mode | dark or not |
| Accordion / FAQ item | open or closed |
| Like / bookmark / favourite button | selected or not |
| "Read more / Read less" | expanded or not |

**Example: password show / hide**

```jsx
function PasswordInput() {
  const [visible, toggleVisible] = useToggle(false);
  return (
    <div>
      <input type={visible ? "text" : "password"} />
      <button onClick={toggleVisible}>{visible ? "Hide" : "Show"}</button>
    </div>
  );
}
```

**Example: modal**

```jsx
function Page() {
  const [isOpen, toggleModal] = useToggle(false);
  return (
    <>
      <button onClick={toggleModal}>Open</button>
      {isOpen && (
        <div className="box">
          <p>I am a popup</p>
          <button onClick={toggleModal}>Close</button>
        </div>
      )}
    </>
  );
}
```

## 5.3 `useFetch` in real projects

| Application | Screen | API call |
|---|---|---|
| College portal | list of students, notices | `/students`, `/notices` |
| E-commerce | product list, product details | `/products`, `/products/42` |
| Weather app | today's weather | `/weather?city=Surat` |
| Social media | feed, profile | `/posts`, `/users/5` |
| Dashboard | charts and counters | `/stats` |
| Movie app | popular movies, search | `/movies?query=...` |

**Example: product list and product detail use the same hook** (these use the extended hook `useFetchFull` from the Extra section of Program 2)

```jsx
function ProductList() {
  const { data, error, isLoading } = useFetchFull("https://fakestoreapi.com/products");
  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;
  return data.map((p) => <p key={p.id}>{p.title}</p>);
}

function ProductDetail({ id }) {
  const { data, error, isLoading } = useFetchFull("https://fakestoreapi.com/products/" + id);
  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>{error}</p>;
  return <h2>{data.title}</h2>;
}
```

Because `id` is part of the URL and the URL is in the dependency array, changing `id` loads the new product automatically.

## 5.4 Hooks that build on other hooks (composition)

A hook can call another custom hook. Domain hooks become one-liners:

```js
export default function useUsers() {
  return useFetch("https://jsonplaceholder.typicode.com/users");
}
export default function useTodos() {
  return useFetch("https://jsonplaceholder.typicode.com/todos");
}
```

```
Component ──► useUsers ──► useFetch ──► useState + useEffect
              (domain)     (generic)     (built-in)
```

## 5.5 Why professionals use custom hooks (separation of concerns)

```
┌──────────────────────────────┐
│ Component (UI)               │   what to show
│   <ProductList />            │
└──────────────┬───────────────┘
               │ calls
┌──────────────▼───────────────┐
│ Custom hook (logic)          │   when and how to get / change data
│   useFetch / useCart / useAuth│
└──────────────┬───────────────┘
               │ calls
┌──────────────▼───────────────┐
│ API / service / localStorage │   where the data lives
└──────────────────────────────┘
```

Benefits: reuse, shorter components, easier testing (test the hook alone), easier change (replace `fetch` with a library in one place), team work (one person writes the hook, another the screen).

---

# Part 6: Workflow, from idea to finished hook

## 6.1 Six-step recipe to create any custom hook

```
 1. SPOT          Same state + effect code appears in 2 or more components
      │
      ▼
 2. COPY          Copy that logic into a new file hooks/useSomething.js
      │
      ▼
 3. WRAP          Put it in function useSomething( ) { ... }  (name starts with "use")
      │
      ▼
 4. INPUTS        What changes from place to place?  → make it a parameter (url, key, delay)
      │
      ▼
 5. OUTPUTS       What does the component need back?  → return it (array or object)
      │
      ▼
 6. REPLACE       In every component, delete the old code and call the hook
```

**Worked example, `useToggle`:**

| Step | Done as |
|---|---|
| Spot | three components have `useState(false)` and `() => setX(!x)` |
| Copy | state + toggle function moved to `useToggle.js` |
| Wrap | `function useToggle() {...}` |
| Inputs | starting value → parameter `initialValue = false` |
| Outputs | flag and toggle function → `return [isOn, toggle]` |
| Replace | `const [isOpen, toggle] = useToggle();` |

## 6.2 Project workflow

```
Plan screen ─► Which logic repeats? ─► Create hooks/useX.js ─► Test hook in one component
     ─► Reuse in other components ─► Add useDebugValue if hook is shared ─► Refactor when needed
```

## 6.3 Checklist before you finish a hook

- Name starts with `use` and describes the job.
- All hooks are at the top level.
- Dependency array lists everything the effect reads (`url`, `key`, `delay`).
- Effects with timers or event listeners return a **cleanup** function.
- The returned value is easy to use (array for two, object for many).
- The first render works (no `null.map` crash).
- Inputs have sensible defaults.

## 6.4 Debugging workflow

```
Something wrong on screen
        │
        ▼
Open Console ─► any red error? ─ yes ─► read the message (see Common errors table)
        │ no
        ▼
Open Network tab ─► request sent? status? response? 
        │
        ▼
Open React DevTools ─► Components ─► select component ─► read hook labels (useDebugValue)
        │
        ▼
Add console.log in the hook ─► find the wrong value ─► fix ─► remove the log
```

---

# Part 7: Practice programs with solutions

Run them from the **Bonus 1 to Bonus 5** buttons, or open `html/B1.html` to `B5.html`. Try to solve each one yourself before reading the solution.

## B1: `useCounter` (Level A)

**Task:** a hook `useCounter(initialValue, step)` returning `count`, `increment`, `decrement`, `reset`.

**Concepts:** parameters with defaults, `useState`, returning an object, two independent counters.

```js
import { useState } from "react";

export default function useCounter(initialValue = 0, step = 1) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount((prev) => prev + step);
  const decrement = () => setCount((prev) => prev - step);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}
```

```jsx
import useCounter from "../hooks/useCounter.js";

export default function CounterDemo() {
  const a = useCounter(0, 1);
  const b = useCounter(100, 10);

  return (
    <div>
      <h2>Counter A (step 1): {a.count}</h2>
      <button onClick={a.decrement}>-</button>
      <button onClick={a.increment}>+</button>
      <button onClick={a.reset}>Reset</button>

      <h2>Counter B (step 10): {b.count}</h2>
      <button onClick={b.decrement}>-</button>
      <button onClick={b.increment}>+</button>
      <button onClick={b.reset}>Reset</button>
    </div>
  );
}
```

**Logic:** `reset` uses `initialValue` from the parameter, so each counter resets to *its own* start. Counter A and Counter B do not affect each other because each call has its own state.

## B2: `useLocalStorage` (Level B)

**Task:** a hook that works like `useState` but also saves the value in the browser, so it is still there after refresh.

**Concepts:** **lazy initial state**, `useEffect` to save, `JSON.stringify` and `JSON.parse`.

```js
import { useState, useEffect } from "react";

export default function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved !== null ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```

```jsx
import useLocalStorage from "../hooks/useLocalStorage.js";

export default function LocalStorageDemo() {
  const [name, setName] = useLocalStorage("student-name", "");

  return (
    <div>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Type your name, then refresh the page"
      />
      <p>Hello, {name || "stranger"}!</p>
    </div>
  );
}
```

**Logic:**

```
First render: read localStorage ──► found? use it : use initialValue
Every change: effect runs ──► save new value to localStorage
Page refresh : state starts again ──► reads the saved value ──► same text appears
```

`useState(() => { ... })` with a function is called **lazy initialisation**: the function runs only on the first render, so the slow read happens once, not on every render.

## B3: `useDebounce` (Level B)

**Task:** return a value that updates only after the user has stopped changing it for some milliseconds. Used in search boxes so the API is not called on every key press.

**Concepts:** `setTimeout`, `clearTimeout`, **cleanup function**.

```js
import { useState, useEffect } from "react";

export default function useDebounce(value, delay = 500) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timerId = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timerId);
  }, [value, delay]);

  return debouncedValue;
}
```

```jsx
import { useState } from "react";
import useDebounce from "../hooks/useDebounce.js";

export default function DebounceDemo() {
  const [text, setText] = useState("");
  const debouncedText = useDebounce(text, 600);

  return (
    <div>
      <input
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type fast..."
      />
      <p>Live value: {text}</p>
      <p>Debounced value (after 600 ms pause): {debouncedText}</p>
    </div>
  );
}
```

**Logic:** every time `value` changes, the old timer is cancelled by the cleanup and a new one starts. Only when the user pauses for the full delay does the timer finish and update `debouncedValue`.

```
type "a"  ─► timer1 starts
type "b"  ─► timer1 cancelled, timer2 starts
type "c"  ─► timer2 cancelled, timer3 starts
(pause 600 ms) ─► timer3 finishes ─► debouncedValue = "abc"
```

**Real use:** pass `debouncedText` (not `text`) to `useFetch` to call the search API once, after typing stops.

## B4: `useWindowSize` (Level B)

**Task:** return the current width and height of the browser window and update on resize.

**Concepts:** `addEventListener`, `removeEventListener` in cleanup, returning an object.

```js
import { useState, useEffect } from "react";

export default function useWindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    };

    window.addEventListener("resize", handleResize);
    return () => window.removeEventListener("resize", handleResize);
  }, []);

  return size;
}
```

```jsx
import useWindowSize from "../hooks/useWindowSize.js";

export default function WindowSizeDemo() {
  const { width, height } = useWindowSize();

  return (
    <div>
      <h2>
        {width} x {height}
      </h2>
      <p>{width < 600 ? "Mobile layout" : "Desktop layout"}</p>
      <p>Resize the browser window to see it change.</p>
    </div>
  );
}
```

**Logic:** the listener is added once (`[]`). On every resize it saves the new size, causing a re-render. The cleanup removes the listener when the component leaves, so it does not leak memory.

## B5: `useOnlineStatus` (Level B)

**Task:** return `true` or `false` depending on whether the browser has internet.

**Concepts:** `navigator.onLine`, two browser events, cleanup for both.

```js
import { useState, useEffect } from "react";

export default function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const goOnline = () => setIsOnline(true);
    const goOffline = () => setIsOnline(false);

    window.addEventListener("online", goOnline);
    window.addEventListener("offline", goOffline);

    return () => {
      window.removeEventListener("online", goOnline);
      window.removeEventListener("offline", goOffline);
    };
  }, []);

  return isOnline;
}
```

```jsx
import useOnlineStatus from "../hooks/useOnlineStatus.js";

export default function OnlineDemo() {
  const isOnline = useOnlineStatus();

  return (
    <div>
      <h2 className={isOnline ? "box on" : "box off"}>
        {isOnline ? "You are online" : "You are offline"}
      </h2>
      <p>Turn Wi-Fi off and on (or use DevTools, Network tab, Offline) to test.</p>
    </div>
  );
}
```

## More practice ideas

Solutions for the first three are given below; try the rest on your own.

| # | Hook | Level | Task | Hint |
|---|---|---|---|---|
| 6 | `usePrevious` | B | return the previous value of something | `useRef` + `useEffect` |
| 7 | `useDocumentTitle` | A | set the browser tab title | `document.title` in an effect |
| 8 | `useInput` | A | manage a text box's value | state + `onChange` |
| 9 | `useCopyToClipboard` | B | copy text and return `copied` flag | `navigator.clipboard.writeText` |
| 10 | `useOnClickOutside` | C | run a function when the user clicks outside an element | `useRef` + `document` listener |
| 11 | `useInterval` | B | run a function every N ms | cleanup with `clearInterval` |
| 12 | `usePagination` | C | page number, next, previous, total pages | `useState` + calculation |
| 13 | `useAuth` | C | logged-in user, login and logout functions | `useState` + `localStorage` |

**Solution 6: `usePrevious`**

```js
import { useRef, useEffect } from "react";

export default function usePrevious(value) {
  const ref = useRef();
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```

The hook returns `ref.current` *before* the effect updates it, so the caller always sees the value from the previous render.

**Solution 7: `useDocumentTitle`**

```js
import { useEffect } from "react";

export default function useDocumentTitle(title) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}
```

Use: `useDocumentTitle("Cart (" + count + ")");`. This hook returns nothing; custom hooks do not have to return a value.

**Solution 8: `useInput`**

```js
import { useState } from "react";

export default function useInput(initialValue = "") {
  const [value, setValue] = useState(initialValue);
  const onChange = (e) => setValue(e.target.value);
  const reset = () => setValue(initialValue);
  return { value, onChange, reset };
}
```

Use: `const name = useInput("");` then `<input value={name.value} onChange={name.onChange} />`.

---

# Part 8: Advanced theory (B.Tech level)

## 8.1 How React remembers hooks internally

React keeps, for each component instance, an ordered list of "slots", one slot per hook call. On each render the hooks must be called in the **same order**, because React finds the data **by position**, not by name.

```
Render 1                       Render 2 (same order ✔)
slot 0: useState → true        slot 0: useState → true
slot 1: useState → null        slot 1: useState → null
slot 2: useEffect              slot 2: useEffect
```

If you call a hook inside an `if`:

```
Render 1 (flag true)           Render 2 (flag false: hook skipped ✘)
slot 0: useState(A)            slot 0: useState(B)  ← React gives it A's data!
slot 1: useState(B)            slot 1: useEffect    ← mismatch
slot 2: useEffect              (missing)
```

React detects this and shows errors such as *"Rendered fewer hooks than expected"* or *"React has detected a change in the order of Hooks"*. This is why the rules of hooks exist, and why a custom hook is safe: all its hooks are simply added to the component's list in order.

## 8.2 Stable functions with `useCallback`

In `useToggle`, `toggle` is a **new function on every render**. That is fine here. But if you pass it to a memoised child (`React.memo`) or put it in a dependency array, the new identity can cause extra work. You can keep one function identity:

```js
import { useState, useCallback } from "react";

export default function useToggle(initialValue = false) {
  const [isOn, setIsOn] = useState(initialValue);
  const toggle = useCallback(() => setIsOn((prev) => !prev), []);
  return [isOn, toggle];
}
```

`[]` is safe because we use the functional form `prev => !prev` and so do not read `isOn` inside.

## 8.3 Dependency arrays and the ESLint plugin

`eslint-plugin-react-hooks` provides two rules:

| Rule | Checks |
|---|---|
| `rules-of-hooks` | hooks only at top level, only in components/hooks (name must start with `use`) |
| `exhaustive-deps` | every value used inside an effect is listed in its dependency array |

Reference equality trap: objects and arrays created in the component are **new on every render**.

```js
const options = { method: "GET" };           // new object each render
useFetch(url, options);                       // if options is a dependency → effect runs every render → endless loop
```

Fix: create it outside the component, use `useMemo`, or depend on individual primitive values.

## 8.4 Stale closures

A function remembers the variables from the render in which it was created. In an effect with `[]`, the function sees only the **first** render's values.

```js
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);   // count is always 0 here → stuck at 1
  return () => clearInterval(id);
}, []);

setCount((prev) => prev + 1);                                 // fix: always latest
```

## 8.5 Custom hook with `useReducer`

When a hook has many related state changes, a reducer is cleaner. Example: the extended fetch hook with a single `state` object.

```js
function reducer(state, action) {
  switch (action.type) {
    case "start":   return { data: null, error: null, isLoading: true };
    case "success": return { data: action.payload, error: null, isLoading: false };
    case "failure": return { data: null, error: action.payload, isLoading: false };
    default:        return state;
  }
}

export default function useFetchFull(url) {
  const [state, dispatch] = useReducer(reducer, { data: null, error: null, isLoading: true });
  useEffect(() => {
    dispatch({ type: "start" });
    fetch(url)
      .then((r) => { if (!r.ok) throw new Error("HTTP error " + r.status); return r.json(); })
      .then((json) => dispatch({ type: "success", payload: json }))
      .catch((err) => dispatch({ type: "failure", payload: err.message }));
  }, [url]);
  return state;
}
```

Benefit: the three values can never be in an impossible combination (for example loading and error at the same time).

## 8.6 Sharing state between components

Custom hooks share **logic**, not **state**. To share *state* use:

| Need | Tool |
|---|---|
| parent and child | props, lifting state up |
| many distant components | Context (`useContext`) |
| large apps | Redux, Zustand, etc. |
| server data shared and cached | React Query / SWR |

## 8.7 Testing a custom hook

A hook cannot be called outside a component, so tests use `renderHook` from React Testing Library.

```js
import { renderHook, act } from "@testing-library/react";
import useToggle from "./useToggle.js";

test("toggles the flag", () => {
  const { result } = renderHook(() => useToggle(false));
  expect(result.current[0]).toBe(false);
  act(() => result.current[1]());
  expect(result.current[0]).toBe(true);
});
```

(The hooks in this project were verified with tests like this: toggling, fetch success, HTTP 404, network failure, debounce timing, localStorage, resize and online/offline events.)

## 8.8 TypeScript signatures (preview)

```ts
function useToggle(initialValue: boolean = false): [boolean, () => void]

function useFetch<T>(url: string): T | null

function useFetchFull<T>(url: string): { data: T | null; error: string | null; isLoading: boolean }
```

## 8.9 Server-side rendering note

Hooks such as `useWindowSize` and `useLocalStorage` read `window` or `localStorage` while the component is being created. On a server (Next.js) these do not exist. Real libraries read them inside `useEffect`, or check `typeof window !== "undefined"`.

## 8.10 Performance basics

- Every state change re-renders the component that owns the hook, and its children.
- Keep state as low in the tree as possible.
- Debounce fast events (typing, resize, scroll).
- Always clean up timers and listeners.
- Cache server data (React Query) so that the same URL is not fetched again and again.

---

# Part 9: Revision material

## 9.1 Cheat sheet

```js
// Create
export default function useX(input = default) {
  const [a, setA] = useState(...);
  useEffect(() => { ...; return () => cleanup; }, [deps]);
  useDebugValue(label);               // optional
  return [a, fn];                     // or { a, fn }
}

// Use
const [a, fn] = useX(input);
const { a, fn } = useX(input);
```

| Remember | |
|---|---|
| Name | starts with `use` |
| Location | top level; only in components or other hooks |
| State | separate for each call |
| Return | array for 2 values, object for many |
| Effect deps | `[]` once, `[x]` when x changes, none = every render |
| Cleanup | timers, listeners, subscriptions |
| `useDebugValue` | only visible in React DevTools |

## 9.2 Comparison tables

| useState | useEffect | useDebugValue |
|---|---|---|
| remember data | do side effects | label in DevTools |
| causes re-render when changed | runs after render | no effect on app |

| Custom hook | Component |
|---|---|
| returns values | returns JSX |
| `useName` | `Name` |
| no screen | has screen |

## 9.3 Common errors

| Message | Cause | Fix |
|---|---|---|
| Invalid hook call | hook used outside a component, or in a normal function, or two copies of React | call only from components/hooks |
| Rendered more / fewer hooks than during the previous render | hook inside `if`, loop or after `return` | move to the top |
| Cannot read properties of null (reading 'map') | used `data` before it arrived | `data && data.map(...)` |
| Too many re-renders | `onClick={fn()}` or setState in the body | `onClick={fn}` / use an effect |
| endless requests | effect without dependency array or object in the array | add proper `[deps]` |
| `x is not a function` | wrong order in array destructuring | match the hook's return order |
| Objects are not valid as a React child | rendering an object such as `error` | render `error.message` or a string |
| Network shows 404 but nothing in UI | `response.ok` not checked | `if (!response.ok) throw ...` |
| Failed to fetch / CORS | network down, or server blocks the site | check internet, use a CORS-enabled API |
| No DevTools Components tab | extension missing | install React Developer Tools |

## 9.4 Viva / exam questions with answers

**Theory**

1. **What is a custom hook?** A function whose name starts with `use` and that calls other hooks to reuse stateful logic.
2. **Why do we need custom hooks?** To avoid repeating logic, keep components small, and make logic testable.
3. **Which rules must a custom hook follow?** Name starts with `use`; hooks at the top level; called only from components or other hooks.
4. **Do components using the same custom hook share state?** No, each call has its own state.
5. **Difference between a custom hook and a component?** Hook returns values and has no UI; component returns JSX.
6. **Difference between a custom hook and a normal function?** A custom hook may call hooks; a normal function may not.
7. **What replaced HOCs and render props for sharing logic?** Custom hooks.
8. **Can a custom hook call another custom hook?** Yes.
9. **Must a custom hook return something?** No (for example `useDocumentTitle`).
10. **Array or object: which to return?** Array for one or two values the caller will rename; object for several.
11. **Why does React need hooks to be called in the same order?** It stores hook data by position.
12. **What is `useDebugValue`?** A hook for showing a label for a custom hook in React DevTools.
13. **Syntax of `useDebugValue`?** `useDebugValue(value, optionalFormatter)`.
14. **Why is a formatter useful?** It runs only when DevTools inspects the hook, so costly formatting is avoided.
15. **Does `useDebugValue` change app behaviour?** No.

**`useToggle`**

16. **Why `setIsOn(prev => !prev)`?** It always uses the latest value and is safe if called many times in one event.
17. **How can `useToggle` offer `turnOn` and `turnOff`?** Return an object with extra functions that call `setIsOn(true)` and `setIsOn(false)`.

**`useFetch`**

18. **Why is the request inside `useEffect`?** Fetching is a side effect and must not run during rendering.
19. **What does `[url]` do?** Reruns the effect when the URL changes.
20. **(Extra version) Why check `response.ok`?** `fetch` does not reject for HTTP errors.
21. **What are `.then`, `.catch`, `.finally`?** Success handler, failure handler, always-run handler.
22. **Why not make the effect function `async`?** It would return a Promise instead of nothing or a cleanup function.
23. **What is a race condition in fetching and how to prevent it?** An older response arriving after a newer one; use an `ignore` flag or `AbortController` in cleanup.
24. **Why do you see two requests in development?** React StrictMode runs effects twice.
25. **What happens with no dependency array?** The effect runs after every render; with `setState` inside it causes an endless loop.
26. **(Extra version) Why start `isLoading` as `true`?** The first thing that happens is a request.
27. **Why reset `data` at the start of each request?** To avoid showing old data with a new error or a new loading state.

**Other**

28. **What is debouncing?** Waiting for the user to stop before acting; implemented with `setTimeout` and cleanup.
29. **What is lazy initial state?** `useState(() => value)`; the function runs only on the first render.
30. **Name three custom hooks from popular libraries.** `useNavigate` (React Router), `useSelector` (Redux), `useQuery` (React Query).

## 9.5 Predict the output

**Puzzle 1**

```jsx
function A() { const [on, toggle] = useToggle(false); return <button onClick={toggle}>{String(on)}</button>; }
function B() { const [on, toggle] = useToggle(false); return <button onClick={toggle}>{String(on)}</button>; }
// Both are on screen. Click the button in A. What do A and B show?
```

Answer: A shows `true`, B still shows `false`. Separate state for each call.

**Puzzle 2**

```js
const toggle = () => setIsOn(!isOn);
// inside one click handler:  toggle(); toggle();
```

Answer: the flag flips **once** (both calls use the same old `isOn`). With `prev => !prev` it flips twice and ends where it started.

**Puzzle 3**

```js
export default function useFetch(url) {
  if (url) {
    const [data, setData] = useState(null);
  }
}
```

Answer: breaks the rules of hooks (conditional hook). When `url` changes between empty and non-empty, React reports a hooks-order error. Call the hook always, and do the condition inside it.

**Puzzle 4**

```js
function Demo() {
  const options = { headers: {} };
  const { data } = useFetchFull(url, options);   // effect depends on [url, options]
}
```

Answer: endless requests. `options` is a new object on every render, so React thinks the dependency changed every time.

**Puzzle 5**

```js
const { data: users, isLoading: waiting } = useFetchFull(url);
```

Answer: the object properties are renamed while destructuring; use `users` and `waiting` in the component.

## 9.6 Glossary

| Term | Meaning |
|---|---|
| Hook | a function that lets a component use React features; name starts with `use` |
| Custom hook | your own hook that calls other hooks |
| State | data a component remembers |
| Re-render | running the component again after state change |
| Side effect | work outside rendering: API call, timer, event |
| Dependency array | list that decides when an effect runs again |
| Cleanup function | function returned by an effect; runs before the next effect and on unmount |
| Mount / unmount | component appears / disappears |
| Promise | an object for a future result |
| API | a service that gives data when requested |
| JSON | text format for data |
| Race condition | result depends on which operation finishes first |
| Debounce | wait until activity stops before acting |
| Lazy initial state | passing a function to `useState` so it runs once |
| Stale closure | a function using old values from an earlier render |
| StrictMode | development tool that runs some code twice to find bugs |
| React DevTools | browser extension to inspect components, state and hooks |
| Composition | building one hook from other hooks |
| Separation of concerns | keeping UI and logic apart |

## 9.7 Further reading

- react.dev: "Reusing Logic with Custom Hooks"
- react.dev: "useDebugValue" (API reference)
- react.dev: "Rules of Hooks"
- react.dev: "You Might Not Need an Effect"
- MDN: "Using the Fetch API" and "Using Promises"

---

# Appendix: Quick refresher (basics used in this guide)

Read this only if you need to revise component, state, Promise or fetch basics. The main guide does not depend on it.

## A.1 Component, props, state

- A **component** is a JavaScript function that returns JSX (what to show on screen). Its name starts with a capital letter.
- **Props** are inputs given by the parent. They are read-only.
- **State** is data that the component remembers. When state changes, React runs the component again (**re-render**) and updates the screen.

```
event (click) ─► setState(newValue) ─► React stores it ─► component runs again ─► screen updated
```

## A.2 Built-in hooks

A **hook** is a special function that lets a component "hook into" React features. All hook names start with `use`.

| Hook | One-line purpose |
|---|---|
| `useState` | remember a value; changing it updates the screen |
| `useEffect` | run code outside rendering (API calls, timers, events) |
| `useRef` | keep a value or a DOM element without re-rendering |
| `useContext` | read shared data from a Provider |
| `useReducer` | state with many related updates |
| `useMemo`, `useCallback` | remember a calculation or a function (performance) |
| `useDebugValue` | show a label for a custom hook in React DevTools (this practical) |

## A.3 The two rules of hooks

1. **Call hooks only at the top level** of a component or custom hook. Never inside `if`, loops, nested functions or after an early `return`.
2. **Call hooks only from React function components or from custom hooks.** Never from normal JavaScript functions or class components.

Why? See [8.1](#81-how-react-remembers-hooks-internally).

## A.4 JavaScript you need

```js
// Array destructuring: take by POSITION (names are your choice)
const [isOn, toggle] = useToggle();

// Object destructuring: take by NAME (order does not matter)
const { data, error, isLoading } = useFetchFull(url);

// Rename while destructuring
const { data: users } = useFetchFull(url);

// Default parameter
function useToggle(initialValue = false) { }

// Ternary and && for conditional rendering
{isOn ? "ON" : "OFF"}
{isLoading && <p>Loading...</p>}

// Arrow function
const toggle = () => setIsOn((prev) => !prev);
```

### Promises and fetch

A **Promise** is an object that stands for a result that will arrive later.

| Promise state | Meaning |
|---|---|
| pending | waiting |
| fulfilled | finished successfully |
| rejected | failed |

```js
fetch(url)                          // returns a Promise
  .then((response) => response.json())   // runs if fulfilled
  .then((json) => console.log(json))     // chain: gets the previous return value
  .catch((err) => console.log(err))      // runs if anything above failed
  .finally(() => console.log("done"));   // runs always
```

| Method | Runs when | Typical use |
|---|---|---|
| `.then(fn)` | promise succeeded | use the result |
| `.catch(fn)` | any earlier step failed or `throw` happened | handle errors |
| `.finally(fn)` | always, at the end | stop the loading spinner |

Important: `fetch` fails (rejects) only for **network problems**. A server answer such as 404 or 500 is still "successful" for `fetch`. So we check `response.ok` ourselves and `throw` an error.
