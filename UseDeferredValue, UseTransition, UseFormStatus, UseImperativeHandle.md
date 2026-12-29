# Practical 20: useDeferredValue, useTransition, useFormStatus, useImperativeHandle

| No. | Level | Program | Hook |
|---|---|---|---|
| 1 | A | Search a large array with smooth typing | `useDeferredValue` |
| 2 | B | Instant main text, slow preview | `useDeferredValue` |
| 3 | A | Filter a huge list without blocking | `startTransition` |
| 4 | B | "Loading…" while switching tabs | `useTransition` |
| 5 | A | Disable button and show "Submitting…" | `useFormStatus` |
| 6 | B | Show success message from server | `useActionState` + `useFormStatus` |
| 7 | A | Parent focuses a child input | `useImperativeHandle` |
| 8 | C | Parent plays and pauses a child video | `useImperativeHandle` |

## 1. Setup

These programs need **React 19**.

```bash
npm create vite@latest hooks20 -- --template react
cd hooks20
npm install
npm run dev
```

Paste one complete program into `src/App.jsx` and save.

## 2. Quick Recall

- A state change causes a re-render.
- JavaScript in the browser does one thing at a time on the **main thread**.
- While React is busy rendering, typing and clicking have to wait.

---

## 3. The Problem: a slow screen

Run this first. Type quickly in the box.

```jsx
import { useState } from "react";

const items = Array.from({ length: 10000 }, (_, i) => `Product ${i + 1}`);

function SlowRow({ text }) {
  const start = performance.now();
  while (performance.now() - start < 1) {} // artificial delay: 1 ms per row
  return <li>{text}</li>;
}

export default function App() {
  const [query, setQuery] = useState("");
  const results = items.filter((item) => item.includes(query)).slice(0, 250);

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Type a number" />
      <ul>
        {results.map((item) => <SlowRow key={item} text={item} />)}
      </ul>
    </div>
  );
}
```

**What you see:** letters appear late and typing feels stuck.

**Why:** one key press updates the input **and** the list in the same render. 250 rows × 1 ms = at least 250 ms of waiting. (In development, Strict Mode renders twice, so it can feel even slower.)

```
Key press
   |
setQuery
   |
Render input + 250 slow rows   <-- main thread busy
   |
Screen updates (late letter)
```

**Idea of the solution:** split the work into two priorities.

| Urgent | Non-urgent (can wait) |
|---|---|
| typing, clicking, pressing | big lists, charts, previews, new tab content |

```
Key press --> update input now --> screen shows letter
                    |
                    +--> render list in background
                             |
                    new key press? --> drop old work, start again
```

This background rendering is called **concurrent rendering**.

**Note:** these hooks do not make slow code faster. They keep the screen **responsive** while the slow work happens.

---

## 4. useDeferredValue

### 4.1 Theory

```jsx
const deferredValue = useDeferredValue(value);
```

It gives a copy of a value that is allowed to **lag behind**.

```
value = "12", deferred = "1"

Render 1 (urgent):      input shows "12", list still shows "1"
Render 2 (background):  deferred becomes "12", list updates
```

Rules:
1. The slow child must be wrapped in `memo`. Otherwise it re-renders in the urgent render too, and you gain nothing.
2. `value !== deferredValue` means the screen is showing old data (stale).
3. It is **not** debounce. There is no fixed waiting time.
4. It does not reduce API calls.
5. Pass strings, numbers or objects created outside rendering. A new object on every render causes extra background renders.

**Real life:** product search in shopping apps, searching contacts, live preview in Markdown or resume builders, filtering dashboard tables.

### Program 1: Search a large array

```jsx
import { useState, useDeferredValue, memo } from "react";

const items = Array.from({ length: 10000 }, (_, i) => `Product ${i + 1}`);

function SlowRow({ text }) {
  const start = performance.now();
  while (performance.now() - start < 1) {}
  return <li>{text}</li>;
}

const ProductList = memo(function ProductList({ query }) {
  const results = items.filter((item) => item.includes(query)).slice(0, 250);
  return (
    <ul>
      {results.map((item) => <SlowRow key={item} text={item} />)}
    </ul>
  );
});

export default function App() {
  const [query, setQuery] = useState("");
  const deferredQuery = useDeferredValue(query);
  const isStale = query !== deferredQuery;

  return (
    <div>
      <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Type a number" />
      <div style={{ opacity: isStale ? 0.5 : 1 }}>
        <ProductList query={deferredQuery} />
      </div>
    </div>
  );
}
```

**Logic**
1. `query` updates the input immediately.
2. `deferredQuery` updates the list a little later.
3. `memo` skips the list during the urgent render because its prop has not changed yet.
4. The list looks faded while it is old.

### Program 2: Fast text, slow preview

```jsx
import { useState, useDeferredValue, memo } from "react";

const Preview = memo(function Preview({ text }) {
  const start = performance.now();
  while (performance.now() - start < 300) {} // artificial delay
  return <p>Preview: {text}</p>;
});

export default function App() {
  const [text, setText] = useState("");
  const deferredText = useDeferredValue(text);

  return (
    <div>
      <textarea value={text} onChange={(e) => setText(e.target.value)} />
      <h3>Main: {text}</h3>
      <Preview text={deferredText} />
    </div>
  );
}
```

**Logic**
1. The textarea and heading use `text`, so they are urgent.
2. The preview uses `deferredText`, so it can wait.
3. A single slow component cannot be stopped in the middle. A key typed during its 300 ms can still wait. Program 1 is smoother because React can pause **between** rows.

---

## 5. useTransition and startTransition

### 5.1 Theory

```jsx
const [isPending, startTransition] = useTransition();

startTransition(() => {
  setSomething(newValue);   // marked as non-urgent
});
```

- `isPending` is `true` while the transition is in progress.
- `startTransition` can also be imported directly from `react`, but then there is no `isPending`.
- A transition can be interrupted by an urgent update.
- Do **not** use it for the value of a controlled input. Keep a second state.
- After an `await` inside a transition, wrap later state updates in another `startTransition`.

```
Click
  |
isPending = true   --> screen shows "Loading…"
  |
React prepares new content in background (old content stays)
  |
Ready --> new content shown, isPending = false
```

| Point | useDeferredValue | useTransition |
|---|---|---|
| You delay | a **value** | a **state update** |
| Use when | you only receive the value | you own the setter |
| Pending flag | compare old and new | `isPending` |

**Real life:** switching dashboard tabs, changing filters, pagination, opening a heavy report page.

### Program 3: Filter a huge list with startTransition

```jsx
import { useState, startTransition, memo } from "react";

const items = Array.from({ length: 10000 }, (_, i) => `Student ${i + 1}`);

function SlowRow({ text }) {
  const start = performance.now();
  while (performance.now() - start < 1) {}
  return <li>{text}</li>;
}

const StudentList = memo(function StudentList({ filter }) {
  const results = items.filter((item) => item.includes(filter)).slice(0, 250);
  return (
    <ul>
      {results.map((item) => <SlowRow key={item} text={item} />)}
    </ul>
  );
});

export default function App() {
  const [input, setInput] = useState("");
  const [filter, setFilter] = useState("");

  function handleChange(e) {
    const value = e.target.value;
    setInput(value);                       // urgent
    startTransition(() => setFilter(value)); // non-urgent
  }

  return (
    <div>
      <input value={input} onChange={handleChange} placeholder="Type a number" />
      <StudentList filter={filter} />
    </div>
  );
}
```

**Logic:** two states do two jobs. `input` controls the box and `filter` controls the list.

### Program 4: Tabs with "Loading…"

```jsx
import { useState, useTransition } from "react";

function SlowRow({ n }) {
  const start = performance.now();
  while (performance.now() - start < 5) {} // 100 rows x 5 ms = 500 ms
  return <li>Post {n}</li>;
}

function Posts() {
  return (
    <ul>
      {Array.from({ length: 100 }, (_, i) => <SlowRow key={i} n={i + 1} />)}
    </ul>
  );
}

export default function App() {
  const [tab, setTab] = useState("home");
  const [isPending, startTransition] = useTransition();

  function openTab(name) {
    startTransition(() => setTab(name));
  }

  return (
    <div>
      <button onClick={() => openTab("home")}>Home</button>
      <button onClick={() => openTab("posts")}>Posts</button>
      <button onClick={() => openTab("contact")}>Contact</button>

      {isPending && <p>Loading…</p>}

      {tab === "home" && <h2>Home Page</h2>}
      {tab === "posts" && <Posts />}
      {tab === "contact" && <h2>Contact Page</h2>}
    </div>
  );
}
```

**Logic**
1. Click **Posts**. "Loading…" appears and the old tab stays.
2. While it loads, click **Contact**. React leaves the Posts work and opens Contact.

---

## 6. useFormStatus

### 6.1 The problem

Without a pending state, a user clicks **Pay** three times and three requests may be sent.

```
Click --> request 1 ----------------> response
Click --> request 2 ----------------> response   (duplicate!)
```

### 6.2 Theory

```jsx
import { useFormStatus } from "react-dom";   // note: react-dom

const { pending, data, method, action } = useFormStatus();
```

- It reads the status of the **parent** `<form>`.
- It must be called in a component placed **inside** the form. In the component that renders the `<form>`, `pending` is always `false`.
- It works with `<form action={asyncFunction}>`.
- `data` holds the submitted `FormData`.

```
<form action={sendData}>
   |
   +-- <input name="name" />
   +-- <SubmitButton />  --> useFormStatus() --> pending

Submit --> pending = true --> await sendData --> pending = false
```

**Real life:** login, payment, admission form, feedback form, file upload.

### Program 5: "Submitting…"

```jsx
import { useFormStatus } from "react-dom";

const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Submitting…" : "Submit"}
    </button>
  );
}

export default function App() {
  async function sendData(formData) {
    await wait(2000); // fake server delay
    console.log("Sent:", formData.get("name"));
  }

  return (
    <form action={sendData}>
      <input name="name" placeholder="Your name" required />
      <SubmitButton />
    </form>
  );
}
```

**Logic**
1. `formData.get("name")` reads the input using its `name` attribute.
2. No `onSubmit`, `preventDefault` or loading state is needed.
3. After the action succeeds, React clears uncontrolled fields.

### Program 6: Success message from server

`useFormStatus` tells **whether** the form is pending. To get the **result** back we use `useActionState`.

```jsx
const [state, formAction, isPending] = useActionState(actionFn, initialState);
// actionFn receives (previousState, formData) and returns the next state
```

```
Submit --> actionFn --> server --> returns message --> state --> shown on screen
```

```jsx
import { useActionState } from "react";
import { useFormStatus } from "react-dom";

async function register(previousMessage, formData) {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ name: formData.get("name") }),
    });
    if (!response.ok) return "Server error. Try again.";
    const user = await response.json();
    return `Success! ${user.name} saved with id ${user.id}`;
  } catch {
    return "Network error. Check your internet.";
  }
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Submitting…" : "Register"}</button>;
}

export default function App() {
  const [message, formAction] = useActionState(register, "");

  return (
    <form action={formAction}>
      <input name="name" placeholder="Your name" required />
      <SubmitButton />
      <p>{message}</p>
    </form>
  );
}
```

**Note:** JSONPlaceholder is a fake server. It replies as if the data was saved, but stores nothing.

---

## 7. useImperativeHandle

### 7.1 The problem

A parent sometimes needs to tell a child to **do** something: focus, play, scroll, reset. If we give the parent the whole DOM element, it can also change styles, remove text or anything else.

```
Without:  Parent --ref--> full <input>   (everything is accessible)
With:     Parent --ref--> { focus() }    (only what child allows)
```

### 7.2 Theory

```jsx
useImperativeHandle(ref, () => {
  return { focus: () => inputRef.current.focus() };
}, []);
```

| Argument | Meaning |
|---|---|
| `ref` | ref received from parent |
| function | returns the object the parent will get |
| dependencies | recreate the object when these change |

In React 19, `ref` is a normal prop. In React 18 and older you need `forwardRef`.

```
Parent: childRef = useRef(null)
   |  <Child ref={childRef} />
Child: inputRef (private) + useImperativeHandle(ref, ...)
   |
Parent button --> childRef.current.focus() --> inputRef.current.focus()
```

Use it only for actions. If props can do the job (`isOpen={true}`), use props.

**Real life:** custom input libraries, video and audio players, modal `open()` and `close()`, resetting a signature pad, scrolling a chat window.

### Program 7: Child exposes focus()

```jsx
import { useRef, useImperativeHandle } from "react";

function MyInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
  }), []);

  return <input ref={inputRef} placeholder="Child input" />;
}

export default function App() {
  const childRef = useRef(null);

  return (
    <div>
      <MyInput ref={childRef} />
      <button onClick={() => childRef.current.focus()}>Focus Input</button>
    </div>
  );
}
```

**Logic:** `childRef.current` is not the input. It is the object `{ focus }`.

### Program 8: Video player with play and pause

```jsx
import { useRef, useImperativeHandle } from "react";

function VideoPlayer({ ref, src }) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play: () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
  }), []);

  return <video ref={videoRef} src={src} width="320" />;
}

export default function App() {
  const playerRef = useRef(null);

  return (
    <div>
      <VideoPlayer ref={playerRef} src="https://mdn.github.io/shared-assets/videos/flower.mp4" />
      <br />
      <button onClick={() => playerRef.current.play()}>Play</button>
      <button onClick={() => playerRef.current.pause()}>Pause</button>
    </div>
  );
}
```

If the online video does not load, put any `.mp4` file in the `public` folder as `sample.mp4` and use `src="/sample.mp4"`.

---

## 8. Short Revision

| Hook | One line | Imported from |
|---|---|---|
| `useDeferredValue` | let a value lag behind | `react` |
| `useTransition` | mark an update non-urgent and track it | `react` |
| `useFormStatus` | read parent form's pending status | `react-dom` |
| `useImperativeHandle` | decide what a parent's ref can do | `react` |

### Viva questions

| Question | Answer |
|---|---|
| Do transitions make code faster? | No, they keep the UI responsive |
| Why `memo` with `useDeferredValue`? | to skip the slow child in the urgent render |
| Why is `pending` always false? | the hook is not in a child of the form |
| `useDeferredValue` vs debounce? | no fixed delay, work can be interrupted |

### Practice
1. Show "Updating…" in Program 1 when `isStale` is true.
2. Highlight the active tab in Program 4.
3. Add `restart()` to the video player.
