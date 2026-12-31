# Lab 20: useFormStatus, useActionState and useImperativeHandle

| No. | Level | Program | Hook |
|---|---|---|---|
| 5 | A | Disable submit button and show "Submitting…" | `useFormStatus` |
| 6 | B | Show success message from server | `useActionState` |
| 7 | A | Child input exposes `.focus()` to parent | `useImperativeHandle` |
| 8 | C | Child video exposes play and pause | `useImperativeHandle` |

## Setup (React 19)

```bash
npm create vite@latest lab20 -- --template react
cd lab20
npm install
npm run dev
```

Paste one complete program into `src/App.jsx` and save.

**Quick recall:** state change causes a re-render; a ref holds a value or DOM element without re-rendering; an `async` function returns a Promise.

---

# Part A: Forms

## 1. The Problem

A form sends data to a server. The server takes a few seconds. Run this:

```jsx
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

export default function App() {
  async function handleSubmit(e) {
    e.preventDefault();
    console.log("Request sent");
    await wait(3000);
    console.log("Saved");
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" placeholder="Your name" />
      <button>Submit</button>
    </form>
  );
}
```

Click Submit three times and open the console: "Request sent" appears three times.

```
User            Screen                 Server
 | click -------> no change ----------> request 1
 | "did it work?"
 | click -------> no change ----------> request 2  (duplicate)
 | click -------> no change ----------> request 3  (duplicate)
```

Problems: no feedback, duplicate records or payments, and no message after saving.

### The manual fix

We can add `loading`, `message` and `error` states, then set each one before and after the request.

```
preventDefault -> read inputs -> setLoading(true) -> setError("")
   -> await request -> setMessage / setError -> setLoading(false)
```

It works, but every form repeats this code, and one forgotten `setLoading(false)` leaves the button stuck.

### React 19 answer: form Actions

Give the form a function in `action`. React calls it with a `FormData` object and tracks its progress.

```jsx
<form action={myFunction}>
```

| Need | Hook |
|---|---|
| Is the form being sent? | `useFormStatus` |
| What did the action return? | `useActionState` |

---

## 2. useFormStatus

### 2.1 Theory

```jsx
import { useFormStatus } from "react-dom";
const { pending, data, method, action } = useFormStatus();
```

| Value | Meaning | When not submitting |
|---|---|---|
| `pending` | `true` while submitting | `false` |
| `data` | submitted `FormData` | `null` |
| `method` | `"get"` or `"post"` | `"get"` |
| `action` | function given to the form | `null` |

### 2.2 The most important rule

The hook reads the **parent** form, so call it in a child component of `<form>`.

```
App                      <-- useFormStatus here: pending always false
 └── <form>
      ├── <input>
      └── <SubmitButton> <-- useFormStatus here: correct
```

### 2.3 Workflow

```
Click Submit
     |
React builds FormData from fields having "name"
     |
pending = true  --> button disabled, "Submitting…"
     |
await action(formData)
     |
pending = false --> button enabled, uncontrolled fields reset
```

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

function Preview() {
  const { pending, data } = useFormStatus();
  return pending ? <p>Sending data of {data.get("name")}…</p> : null;
}

export default function App() {
  async function sendData(formData) {
    await wait(3000); // fake server delay
    console.log("Saved:", formData.get("name"));
  }

  return (
    <form action={sendData}>
      <input name="name" placeholder="Your name" required />
      <SubmitButton />
      <Preview />
    </form>
  );
}
```

**Explanation**

| Code | What it does |
|---|---|
| `wait(3000)` | pretends to be a slow server |
| `SubmitButton` | child of the form, so it can read status |
| `disabled={pending}` | blocks a second click |
| `data.get("name")` | shows what is being sent |
| `action={sendData}` | no `onSubmit` or `preventDefault` needed |
| `name="name"` | without it the value is not in `FormData` |
| `required` | browser stops empty submission |

### 2.4 Use cases

- Login, signup and OTP verify buttons.
- Payment and order buttons.
- File upload: show "Uploading…".
- Spinner inside a design-system button that works in any form.
- Disable all fields while sending, using `<fieldset disabled={pending}>` in a child component.
- Comment or chat send button.

Disabling the button improves the user experience. The server must still reject duplicates.

---

## 3. useActionState

### 3.1 Why?

`useFormStatus` knows **that** the form is sending. It does not give the **result**. `useActionState` stores what the action returns.

### 3.2 Theory

```jsx
const [state, formAction, isPending] = useActionState(actionFn, initialState);
```

| Part | Meaning |
|---|---|
| `actionFn` | your function: `(previousState, formData) => newState` |
| `initialState` | value before first submit |
| `state` | latest returned value |
| `formAction` | give this to `<form action>` |
| `isPending` | `true` while running |

It is imported from `react`. Note that `previousState` comes **first** and `formData` second.

```
initialState
     |
Submit --> actionFn(previousState, formData) --> server
                          |
                     return newState
                          |
                  state updates --> re-render --> message shown
```

If you submit again before the first finishes, the actions run **one after another**, each receiving the previous result.

### Program 6: Success message from server

```jsx
import { useActionState } from "react";
import { useFormStatus } from "react-dom";

const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

// pretend server
async function fakeServer(name) {
  await wait(2000);
  if (name.length < 3) {
    return { ok: false, message: "Name must have at least 3 letters" };
  }
  return { ok: true, message: `Welcome ${name}, registration successful!` };
}

async function register(previousState, formData) {
  const name = formData.get("name").trim();
  const result = await fakeServer(name);
  return {
    ...result,
    name: result.ok ? "" : name, // keep the typed name if failed
    attempts: previousState.attempts + 1,
  };
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Submitting…" : "Register"}</button>;
}

const initialState = { ok: false, message: "", name: "", attempts: 0 };

export default function App() {
  const [state, formAction] = useActionState(register, initialState);

  return (
    <form action={formAction}>
      <input name="name" defaultValue={state.name} placeholder="Your name" required />
      <SubmitButton />
      <p style={{ color: state.ok ? "green" : "red" }}>{state.message}</p>
      <p>Attempts: {state.attempts}</p>
    </form>
  );
}
```

**Explanation, step by step**

1. `initialState` has the same shape as every returned object, so the screen never reads a missing field.
2. User clicks Register and React calls `register(state, formData)`.
3. `SubmitButton` shows "Submitting…".
4. `fakeServer` waits 2 seconds, then validates.
5. `register` returns a **new** object. It becomes `state`.
6. The message is green for success and red for failure.
7. React resets the form after the action. `defaultValue={state.name}` puts the name back after a failure.
8. `previousState.attempts + 1` shows why the previous state is passed.

| Submit | Returned state |
|---|---|
| "Al" | `ok: false`, name kept, attempts 1 |
| "Alka" | `ok: true`, field empty, attempts 2 |

For a real server, replace `fakeServer` with `fetch` inside `try...catch` and return an error message in `catch`.

### 3.3 Use cases

- Server validation errors ("Email already registered").
- "Added to cart" message with item count.
- Like or vote counter updated by the server.
- Feedback and contact forms.
- Multi-step form keeping the current step.
- Without a form: call `formAction` from a button inside `startTransition`.

### 3.4 Comparison

| Point | useState | useFormStatus | useActionState |
|---|---|---|---|
| Purpose | any local data | parent form status | action result |
| Package | `react` | `react-dom` | `react` |
| Where | any component | child of form | where the action is set up |
| Pending | you manage | `pending` | `isPending` |

---

# Part B: Refs

## 4. useImperativeHandle

### 4.1 The Problem

A parent wants to focus a child's input. If the child passes the parent's ref straight to the `<input>`, the parent can do **anything** to it. Run this:

```jsx
import { useRef } from "react";

function MyInput({ ref }) {
  return <input ref={ref} defaultValue="Important text" />;
}

export default function App() {
  const inputRef = useRef(null);

  return (
    <div>
      <MyInput ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
      <button onClick={() => { inputRef.current.value = ""; inputRef.current.style.background = "red"; }}>
        Misuse
      </button>
    </div>
  );
}
```

The parent only needed `focus()`, but it erased the text and changed the style.

```
Without:  Parent --ref--> <input>  { value, style, remove(), focus(), ... }
With:     Parent --ref--> handle   { focus() }
```

This is **encapsulation**, like a TV remote: you get buttons, not the circuit board.

### 4.2 Theory

```jsx
useImperativeHandle(ref, createHandle, dependencies);
```

| Argument | Meaning |
|---|---|
| `ref` | ref sent by the parent |
| `createHandle` | returns the object for `ref.current` |
| `dependencies` | values used by the handle; it is rebuilt when they change |

- **Declarative:** describe the result with props, e.g. `<Modal isOpen={true} />`.
- **Imperative:** give a command, e.g. `modalRef.current.open()`.

Prefer declarative. Use imperative for actions such as focus, play or scroll.

In React 19 `ref` is a normal prop. React 18 and older need `forwardRef`.

### 4.3 Workflow

```
1. Parent:  childRef = useRef(null)
2. Parent:  <Child ref={childRef} />
3. Child:   privateRef -> real DOM element
4. Child:   useImperativeHandle puts { methods } in childRef.current
5. Click:   childRef.current.method()
6. Child:   method works on privateRef.current
7. Unmount: childRef.current = null
```

### Program 7: Expose focus()

```jsx
import { useRef, useImperativeHandle } from "react";

function MyInput({ ref }) {
  const inputRef = useRef(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current.focus();
    },
  }), []);

  return <input ref={inputRef} defaultValue="Important text" />;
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

**Explanation**
1. `inputRef` is private. The parent cannot reach it.
2. `childRef` belongs to the parent and receives only `{ focus }`.
3. `childRef.current.value` is `undefined`, so the text is protected.
4. `[]` is used because the handle depends on no props or state.
5. The click handler is an arrow function, so `current` is read only on click.

### Program 8: Video play and pause

```jsx
import { useRef, useImperativeHandle } from "react";

function VideoPlayer({ ref, src }) {
  const videoRef = useRef(null);

  useImperativeHandle(ref, () => ({
    play() {
      videoRef.current.play();
    },
    pause() {
      videoRef.current.pause();
    },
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

**Explanation**

```
[Play button] --> playerRef.current.play() --> videoRef.current.play() --> video runs
     Parent                 handle                    real <video>
```

1. `src` is a normal prop (data).
2. `play` and `pause` are commands, so they are exposed through the ref.
3. The child can later change its player without changing the parent.
4. If the video does not load, keep `sample.mp4` in `public` and use `src="/sample.mp4"`.

### 4.4 Use cases

| Component | Methods exposed |
|---|---|
| Form input | `focus()`, `clear()`, `shake()` |
| OTP boxes | `reset()`, `focusFirst()` |
| Video or audio player | `play()`, `pause()`, `seek(10)` |
| Modal or drawer | `open()`, `close()` |
| Chat window | `scrollToBottom()` |
| Image slider | `next()`, `previous()` |
| Signature pad | `clear()`, `getImage()` |
| Map or chart | `zoomIn()`, `resetView()` |

---

## 5. Common Mistakes

| Mistake | Result | Fix |
|---|---|---|
| `useFormStatus` in the form's own component | `pending` stays `false` | move to a child |
| Input without `name` | `formData.get` gives `null` | add `name` |
| Writing `(formData)` only with `useActionState` | gets previous state instead | `(previousState, formData)` |
| Changing `previousState` directly | screen may not update | return a new object |
| Exposing the whole DOM node | no protection | expose only methods |

## 6. Viva Questions

| Question | Answer |
|---|---|
| Which package gives `useFormStatus`? | `react-dom` |
| What is the first argument of the action in `useActionState`? | previous state |
| Can `useFormStatus` and `useActionState` be used together? | Yes, as in Program 6 |
| Why `useImperativeHandle`? | to control what the parent's ref can do |

## 7. Practice

1. Add an email field to Program 6 and validate it.
2. Add `clear()` to Program 7.
3. Add `restart()` to Program 8 using `videoRef.current.currentTime = 0`.
