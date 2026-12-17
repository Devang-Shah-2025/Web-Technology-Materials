# React Practical: useState, useEffect and useContext

Eight small programs, each explained with the idea, syntax, diagram, code, logic and common mistakes.

| # | Group | Program | Main concept |
|---|---|---|---|
| 1 | A | Counter with + and - | useState |
| 2 | B | Show / hide paragraph | useState with boolean |
| 3 | C | Live text box | controlled input |
| 4 | A | List users from an API | useEffect + fetch |
| 5 | B | Number increasing every second | useEffect + setInterval |
| 6 | A | Theme shared by child components | useContext |
| 7 | B | Logged-in user in context | useContext + useState |
| 8 | C | Language selection | useContext + lookup object |

## How to run

**Option 1: no installation.** Open the `html` folder and double-click `program1.html` to `program8.html`. An internet connection is needed because React is loaded from a CDN (an online library server).

In these files, `const { useState } = React;` does the job of `import { useState } from "react";`, and Babel converts JSX to JavaScript in the browser. Use this only for learning.

**Option 2: Vite project.** You need Node.js 18 or later (check with `node -v`).

```bash
cd react-lab
npm install      # downloads React and Vite (needed once)
npm run dev      # starts the development server
```

Open the address shown in the terminal (usually http://localhost:5173) and click a program button. Program 4 needs an internet connection.

Note: switching to another program removes the old one from the screen, so its state starts fresh when you come back.

## Folder structure

```
react-lab/
├── html/               standalone version of each program
├── index.html          has the empty <div id="root">
├── package.json        project name, scripts, libraries
├── vite.config.js      tells Vite to understand React
└── src/
    ├── main.jsx        puts <App /> inside #root
    ├── App.jsx         buttons to choose a program
    ├── index.css       styling
    └── programs/       programs 1-5: one file each; programs 6-8: one folder each
```

```
index.html  →  main.jsx  →  App.jsx  →  selected program
```

---

# Part 1: Basics you need first

## Component

A component is a JavaScript function that returns what should appear on screen. Its name starts with a capital letter.

```jsx
function Welcome() {
  return <h1>Hello</h1>;
}
// use it like a tag
<Welcome />
```

## JSX

JSX looks like HTML but is written inside JavaScript.

| Rule | Example |
|---|---|
| Return one parent element | wrap in `<div>` or `<>...</>` |
| Use `{ }` for JavaScript values | `<p>{count}</p>` |
| Use `className`, not `class` | `<div className="box">` |
| Events are camelCase | `onClick`, `onChange`, `onSubmit` |
| Close every tag | `<input />` |

## JavaScript syntax used here

```js
// Arrow function
const add = (a, b) => a + b;

// Array destructuring: take items by position
const [first, second] = [10, 20];

// Object destructuring: take items by name
const { name } = { name: "Asha", age: 20 };

// Ternary: condition ? ifTrue : ifFalse
const label = visible ? "Hide" : "Show";

// && : show the right side only if the left side is true
visible && <p>Hi</p>

// map: make a new list from an old list
[1, 2, 3].map((n) => n * 2);   // [2, 4, 6]

// Template string
`box ${theme}`                 // "box dark"
```

## State and re-rendering

A normal variable can change, but React does not notice, so the screen stays the same. **State** is a value that React remembers and watches.

```
User does something
        │
        ▼
Setter function is called  (setCount)
        │
        ▼
React stores the new value
        │
        ▼
Component function runs again (re-render)
        │
        ▼
Screen shows the new value
```

## Rules of hooks

Hooks are functions whose names start with `use`.

1. Call them at the top of a component (or of your own hook).
2. Do not call them inside `if`, loops or event handlers.

---

# Part 2: The programs

## Program 1: Counter

**Aim:** Increase and decrease a number with two buttons.

**Concept:** `useState`

```js
const [count, setCount] = useState(0);
//     │      │                   └─ starting value (used only the first time)
//     │      └─ function that changes the value
//     └─ current value
```

**Diagram**

```
 [ - ] ──► setCount(prev - 1) ─┐
                               ├─► count changes ─► re-render ─► new number
 [ + ] ──► setCount(prev + 1) ─┘
```

**Code** (`src/programs/P1Counter.jsx`)

```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Counter: {count}</h2>
      <button onClick={() => setCount((prev) => prev - 1)}>-</button>
      <button onClick={() => setCount((prev) => prev + 1)}>+</button>
    </div>
  );
}
```

**Steps**
1. Import `useState`.
2. Create the state `count` with value 0.
3. Show `{count}` in the heading.
4. Give each button an `onClick` that calls `setCount`.

**Logic:** `prev` is the latest value, which React passes to your function.

| Click | prev | new count |
|---|---|---|
| start | - | 0 |
| + | 0 | 1 |
| + | 1 | 2 |
| - | 2 | 1 |

**Why `prev`?** `setCount(count + 1)` written twice in one click adds only 1, because both lines see the same old `count`. `setCount(prev => prev + 1)` written twice adds 2.

**Common mistakes**
- `onClick={setCount(count + 1)}` runs during rendering and causes an endless loop. Write `onClick={() => ...}`.
- `count++` changes the variable directly. Always use the setter.

**Try it:** Add a Reset button. Stop the counter from going below 0.

---

## Program 2: Show / hide a paragraph

**Aim:** A toggle button switches a state between `true` and `false`.

**Concept:** boolean state and conditional rendering.

```js
setVisible((prev) => !prev);   // ! means NOT: true becomes false, false becomes true
{visible && <p>...</p>}        // paragraph exists only when visible is true
```

**Diagram**

```
            click
  visible=false ───────► visible=true
  button: Show           button: Hide
  no paragraph ◄───────  paragraph shown
            click
```

**Code** (`src/programs/P2Toggle.jsx`)

```jsx
import { useState } from "react";

export default function Toggle() {
  const [visible, setVisible] = useState(false);

  return (
    <div>
      <button onClick={() => setVisible((prev) => !prev)}>
        {visible ? "Hide" : "Show"}
      </button>
      {visible && <p>Hello! You can see me because visible is true.</p>}
    </div>
  );
}
```

**Steps**
1. Create `visible` with value `false`.
2. On click, flip the value.
3. Use a ternary for the button text.
4. Use `&&` to show the paragraph.

**Logic:** The paragraph is not hidden with CSS. When `visible` is false it is not in the page at all.

**Common mistake:** Using `&&` with a number. `{0 && <p/>}` prints `0` on the screen.

**Try it:** Change the initial value to `true` and predict the first screen.

---

## Program 3: Live text box

**Aim:** A paragraph shows whatever is typed.

**Concept:** **Controlled input**: React state holds the value of the text box.

```js
value={text}                              // box shows the state
onChange={(e) => setText(e.target.value)} // typing updates the state
// e = event, e.target = the input, e.target.value = its text
```

**Diagram**

```
  type a letter ─► onChange ─► setText(value) ─► text state
        ▲                                           │
        └──────── input and <p> both show it ◄──────┘
```

**Code** (`src/programs/P3LiveText.jsx`)

```jsx
import { useState } from "react";

export default function LiveText() {
  const [text, setText] = useState("");

  return (
    <div>
      <input
        type="text"
        value={text}
        onChange={(e) => setText(e.target.value)}
        placeholder="Type something"
      />
      <p>You typed: {text}</p>
    </div>
  );
}
```

**Steps**
1. Create `text` with an empty string.
2. Connect the input using `value` and `onChange`.
3. Display `{text}` in a paragraph.

**Logic**

| Key pressed | text | Paragraph |
|---|---|---|
| R | "R" | You typed: R |
| e | "Re" | You typed: Re |
| Backspace | "R" | You typed: R |

**Common mistake:** Giving `value` without `onChange` makes the box read-only.

**Try it:** Show the number of characters using `text.length`.

---

## Program 4: Users from an API

**Aim:** Call a public API once when the component loads and list the users.

**Concept:** `useEffect` is for work outside rendering, such as network calls and timers.

```js
useEffect(() => {
  // the effect: runs after the screen is drawn
  return () => { /* cleanup: runs when the component is removed */ };
}, [dependencies]);
```

| Second argument | When the effect runs |
|---|---|
| not given | after every render |
| `[]` | once when the component loads |
| `[id]` | on load, and whenever `id` changes |

**Words to know**
- **API:** an address that returns data.
- **JSON:** the text format of that data.
- **fetch:** the browser function that requests it. It returns a **Promise**, which is a result that arrives later.
- **then:** says what to do when that result arrives.

```js
fetch(url)                              // 1. ask the server
  .then((response) => response.json())  // 2. convert the reply to JavaScript data
  .then((data) => setUsers(data));      // 3. store the data in state
```

**Diagram**

```
First render: users = [] (empty list)
     │
     ▼
useEffect ─► fetch ─► server
                        │
      first then  ◄─────┘  response.json()
      second then ─► setUsers(data)
     │
     ▼
Second render: list of users
```

**Code** (`src/programs/P4Users.jsx`)

```jsx
import { useState, useEffect } from "react";

export default function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => response.json())
      .then((data) => setUsers(data));
  }, []);

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} ({user.email})
        </li>
      ))}
    </ul>
  );
}
```

**Steps**
1. Create the `users` state with an empty array.
2. Call `fetch` inside `useEffect`.
3. In the first `then`, convert the response with `response.json()`.
4. In the second `then`, call `setUsers(data)`.
5. Use `map` to create one `<li>` for each user.

**Logic:** The list is empty on the first render. When the data arrives, the state changes and React draws the list. `key={user.id}` lets React identify each item. `[]` makes the effect run when the component loads. In development, `<StrictMode>` runs it twice, so the Network tab may show two requests.

**Common mistake:** Leaving out `[]`. Every new data array causes a re-render, which fetches again, without end.

### Extra logic (optional): loading and error states

The program above is complete. Learn this after you understand it. Replace the code of `P4Users.jsx` with:

```jsx
import { useState, useEffect } from "react";

export default function Users() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((response) => {
        if (!response.ok) throw new Error("HTTP error " + response.status);
        return response.json();
      })
      .then((data) => setUsers(data))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Could not load users: {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>
          {user.name} ({user.email})
        </li>
      ))}
    </ul>
  );
}
```

| Addition | Purpose |
|---|---|
| `loading` | show a message while waiting |
| `response.ok` | `fetch` does not fail by itself on 404 or 500 |
| `catch` | handle errors |
| `finally` | stop loading after success or failure |

**Try it:** Also show each user's city using `user.address.city`.

---

## Program 5: Timer

**Aim:** Increase a number every second.

**Concept:** `setInterval` inside `useEffect`, with cleanup.

```js
const id = setInterval(fn, 1000);  // run fn every 1000 ms
clearInterval(id);                 // stop it
```

**Diagram**

```
load ─► start interval
            │
            ├─ 1s ─► seconds = 1 ─► re-render
            ├─ 2s ─► seconds = 2 ─► re-render
            └─ ...
leave ─► cleanup ─► clearInterval
```

**Code** (`src/programs/P5Timer.jsx`)

```jsx
import { useState, useEffect } from "react";

export default function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setSeconds((prev) => prev + 1);
    }, 1000);

    return () => clearInterval(id);
  }, []);

  return <h2>Seconds passed: {seconds}</h2>;
}
```

**Steps**
1. Create `seconds` with 0.
2. Start the interval in `useEffect` with `[]`.
3. Add 1 using `prev`.
4. Return a cleanup that clears the interval.

**Logic:** Because of `[]`, the effect sees only the first value of `seconds`, which is 0. So `setSeconds(seconds + 1)` would stay at 1 forever (called a **stale closure**). `prev => prev + 1` always gets the latest value.

**Common mistake:** Forgetting cleanup leaves old timers running, and the count may jump by 2.

`setInterval` is not perfectly precise, so do not use this as an exact stopwatch.

**Try it:** Add Pause and Resume using a `running` state in the dependency array.

---

## Understanding context (Programs 6, 7, 8)

**Problem, called prop drilling:** data passes through components that do not need it.

```
App (theme) ─props─► Layout ─props─► Panel ─props─► Button (uses theme)
```

**Solution:** context lets any component inside the Provider read the value directly.

```
<Context.Provider value={data}>
        │
        ├── Child A  ── useContext(Context) ──► data
        └── Child B
                └── Grandchild ── useContext(Context) ──► data
```

Three steps:

```js
const MyContext = createContext(defaultValue);   // 1. create
<MyContext.Provider value={data}> ... </MyContext.Provider>  // 2. provide
const data = useContext(MyContext);              // 3. consume
```

The default value is used only when there is no Provider above the component. When the Provider's value changes, the components that read it re-render.

---

## Program 6: Theme

**Aim:** Provide a theme string and use it in several child components.

**Why separate components?** `Header` and `Content` are two levels below the Provider. `Layout` sits between them and receives no props, yet both can read the theme. That is what context does.

**Component structure** (folder `src/programs/program6/`)

```
ThemeApp          Provider (state: theme)
└── Layout        does NOT use context, passes nothing
    ├── Header    useContext
    └── Content   useContext
```

**Code**

`ThemeContext.js`

```jsx
import { createContext } from "react";

export const ThemeContext = createContext("light");
```

`ThemeApp.jsx`

```jsx
import { useState } from "react";
import { ThemeContext } from "./ThemeContext.js";
import Layout from "./Layout.jsx";

export default function ThemeApp() {
  const [theme, setTheme] = useState("light");

  return (
    <ThemeContext.Provider value={theme}>
      <button onClick={() => setTheme((t) => (t === "light" ? "dark" : "light"))}>
        Change theme
      </button>
      <Layout />
    </ThemeContext.Provider>
  );
}
```

`Layout.jsx`

```jsx
import Header from "./Header.jsx";
import Content from "./Content.jsx";

export default function Layout() {
  return (
    <>
      <Header />
      <Content />
    </>
  );
}
```

`Header.jsx`

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext.js";

export default function Header() {
  const theme = useContext(ThemeContext);
  return <div className={`box ${theme}`}>Header: theme is {theme}</div>;
}
```

`Content.jsx`

```jsx
import { useContext } from "react";
import { ThemeContext } from "./ThemeContext.js";

export default function Content() {
  const theme = useContext(ThemeContext);
  return <div className={`box ${theme}`}>Content: theme is {theme}</div>;
}
```

**Steps**
1. Create `ThemeContext` with default `"light"`.
2. Keep the current theme in state.
3. Wrap the children in the Provider.
4. Each child calls `useContext(ThemeContext)`.

**Logic:** The theme string is also used as a CSS class (`box light` or `box dark`). Neither child receives a prop.

**Common mistake:** Writing `<ThemeContext.Provider theme={theme}>`. The prop must be named `value`.

**Try it:** Add a `Footer` that also reads the theme.

---

## Program 7: Logged-in user

**Aim:** Store name and email in context and show them in child components.

**Concept:** The context holds both the data and the function that changes it: `{ user, setUser }`.

Each component is in its own file and takes only what it needs from context. None of them receives a prop.

`value={{ ... }}` has two pairs of braces: the outer pair means "JavaScript here", the inner pair creates an object.

**Component structure** (folder `src/programs/program7/`)

```
UserApp              Provider (state: user)
└── Screen           useContext: user
    ├── LoginForm    useContext: setUser
    ├── Profile      useContext: user
    ├── Contact      useContext: user
    └── LogoutButton useContext: setUser
```

**Code**

`UserContext.js`

```jsx
import { createContext } from "react";

export const UserContext = createContext(null);
```

`UserApp.jsx`

```jsx
import { useState } from "react";
import { UserContext } from "./UserContext.js";
import Screen from "./Screen.jsx";

export default function UserApp() {
  const [user, setUser] = useState(null);

  return (
    <UserContext.Provider value={{ user, setUser }}>
      <Screen />
    </UserContext.Provider>
  );
}
```

`Screen.jsx`

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext.js";
import LoginForm from "./LoginForm.jsx";
import Profile from "./Profile.jsx";
import Contact from "./Contact.jsx";
import LogoutButton from "./LogoutButton.jsx";

export default function Screen() {
  const { user } = useContext(UserContext);

  if (!user) return <LoginForm />;

  return (
    <>
      <Profile />
      <Contact />
      <LogoutButton />
    </>
  );
}
```

`LoginForm.jsx`

```jsx
import { useContext, useState } from "react";
import { UserContext } from "./UserContext.js";

export default function LoginForm() {
  const { setUser } = useContext(UserContext);
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  function handleSubmit(e) {
    e.preventDefault();
    setUser({ name, email });
  }

  return (
    <form onSubmit={handleSubmit}>
      <input placeholder="Name" value={name} onChange={(e) => setName(e.target.value)} required />
      <input type="email" placeholder="Email" value={email} onChange={(e) => setEmail(e.target.value)} required />
      <button type="submit">Log in</button>
    </form>
  );
}
```

`Profile.jsx`

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext.js";

export default function Profile() {
  const { user } = useContext(UserContext);
  return <p>Name: {user.name}</p>;
}
```

`Contact.jsx`

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext.js";

export default function Contact() {
  const { user } = useContext(UserContext);
  return <p>Email: {user.email}</p>;
}
```

`LogoutButton.jsx`

```jsx
import { useContext } from "react";
import { UserContext } from "./UserContext.js";

export default function LogoutButton() {
  const { setUser } = useContext(UserContext);
  return <button onClick={() => setUser(null)}>Log out</button>;
}
```

**Steps**
1. Create the context.
2. Keep `user` in state, starting with `null`.
3. The form collects name and email in local state.
4. On submit, `preventDefault()` stops the page reload and `setUser` saves the details.
5. Child components read and display them.

**Logic:** What is being typed is needed only by the form, so it is local state. The logged-in user is needed by many components, so it is in context.

This is a demo only. It does not check any password, and the data disappears on refresh.

**Try it:** Add a course field and display it in a new component.

---

## Program 8: Language selection

**Aim:** Save the selected language in context and show messages in that language.

**Concept:** context plus a lookup object.

```js
messages[language].greeting
// language = "hi"  →  messages.hi.greeting
```

**Diagram**

```
 <select> ─► setLanguage("gu") ─► Provider value changes
                                       │
                    ┌──────────────────┴──────────────┐
                    ▼                                 ▼
          LanguageSelector (label)          Messages (greeting, bye)
```

**Component structure** (folder `src/programs/program8/`)

```
LanguageApp           Provider (state: language)
├── LanguageSelector  useContext: language, setLanguage
└── MessagePanel      does NOT use context
    ├── Greeting      useContext: language
    └── Farewell      useContext: language
```

**Code**

`messages.js`

```jsx
export const messages = {
  en: { label: "Choose language", greeting: "Hello! Welcome.", bye: "Have a nice day." },
  hi: { label: "भाषा चुनें", greeting: "नमस्ते! आपका स्वागत है।", bye: "आपका दिन शुभ हो।" },
  gu: { label: "ભાષા પસંદ કરો", greeting: "નમસ્તે! તમારું સ્વાગત છે.", bye: "તમારો દિવસ શુભ રહે." },
};
```

`LanguageContext.js`

```jsx
import { createContext } from "react";

export const LanguageContext = createContext(null);
```

`LanguageApp.jsx`

```jsx
import { useState } from "react";
import { LanguageContext } from "./LanguageContext.js";
import LanguageSelector from "./LanguageSelector.jsx";
import MessagePanel from "./MessagePanel.jsx";

export default function LanguageApp() {
  const [language, setLanguage] = useState("en");

  return (
    <LanguageContext.Provider value={{ language, setLanguage }}>
      <LanguageSelector />
      <MessagePanel />
    </LanguageContext.Provider>
  );
}
```

`LanguageSelector.jsx`

```jsx
import { useContext } from "react";
import { LanguageContext } from "./LanguageContext.js";
import { messages } from "./messages.js";

export default function LanguageSelector() {
  const { language, setLanguage } = useContext(LanguageContext);

  return (
    <label>
      {messages[language].label}:{" "}
      <select value={language} onChange={(e) => setLanguage(e.target.value)}>
        <option value="en">English</option>
        <option value="hi">हिन्दी</option>
        <option value="gu">ગુજરાતી</option>
      </select>
    </label>
  );
}
```

`MessagePanel.jsx`

```jsx
import Greeting from "./Greeting.jsx";
import Farewell from "./Farewell.jsx";

export default function MessagePanel() {
  return (
    <>
      <Greeting />
      <Farewell />
    </>
  );
}
```

`Greeting.jsx`

```jsx
import { useContext } from "react";
import { LanguageContext } from "./LanguageContext.js";
import { messages } from "./messages.js";

export default function Greeting() {
  const { language } = useContext(LanguageContext);
  return <p>{messages[language].greeting}</p>;
}
```

`Farewell.jsx`

```jsx
import { useContext } from "react";
import { LanguageContext } from "./LanguageContext.js";
import { messages } from "./messages.js";

export default function Farewell() {
  const { language } = useContext(LanguageContext);
  return <p>{messages[language].bye}</p>;
}
```

**Steps**
1. Store all messages in one object, one entry per language code.
2. Create the context and keep `language` in state.
3. The `<select>` changes the language.
4. `Messages` picks the text using the language code.

**Logic:** No `if` or `switch` is needed. To add a language, add one object entry and one `<option>`.

**Common mistake:** Using a code in `<option value>` that has no entry in `messages`, which causes an "undefined" error.

**Try it:** Add one more language.

---

# Part 3: Revision

| Hook | Purpose | Example |
|---|---|---|
| useState | remember a value and update the screen | counter, toggle, input |
| useEffect | connect with things outside React | API, timer |
| useContext | share data without passing props | theme, user, language |

## Common errors

| Problem | Likely reason |
|---|---|
| "Too many re-renders" | setter called directly during rendering |
| Screen does not update | state was changed directly instead of using the setter |
| Context value is the default or null | component is outside the Provider |
| API called again and again | missing dependency array |
| Warning about `key` | list items have no unique `key` |

## Viva questions

1. **What is state?** Data a component remembers between renders; changing it with the setter updates the screen.
2. **Difference between props and state?** Props come from the parent and are read-only. State belongs to the component.
3. **What does `[]` mean in useEffect?** Run when the component loads (development StrictMode runs it one extra time).
4. **Why is cleanup needed?** To stop timers and requests that are no longer needed.
5. **What is prop drilling?** Passing props through components that do not use them.
6. **When should you use context?** When many components at different levels need the same data.
7. **Why do lists need keys?** So React can tell which item changed, was added or removed.
