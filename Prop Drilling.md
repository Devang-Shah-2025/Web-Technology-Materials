# Lab-2: Props Deep Dive & Prop Drilling

This lab covers advanced props usage including list rendering patterns, form handling with props, and a comprehensive visualization of **prop drilling** - a common React anti-pattern where data passes through multiple intermediate components.

---

## 📁 File Structure

```
src/Labs/Lab-2/
├── StudentList.jsx           # Basic list rendering
├── ProductList.jsx           # Basic list rendering
├── FacultyList.jsx           # Basic list rendering
├── LoginForm.jsx             # Props for static data & callbacks
├── components-1/             # Prop Drilling Example 1 (6 levels)
│   ├── A.jsx                 # Root - receives name/setName from parent
│   ├── B.jsx                 # Middle - has own state, passes props down
│   ├── C.jsx                 # Pass-through only
│   ├── D.jsx                 # Pass-through only
│   ├── E.jsx                 # Pass-through only (drops setName)
│   └── F.jsx                 # Leaf - consumes name only
└── components-2/             # Prop Drilling Example 2 (6 levels)
    ├── A.jsx                 # Root - has own state, passes text+name+setName
    ├── B.jsx                 # Middle - passes text+name+setName
    ├── C.jsx                 # Pass-through only
    ├── D.jsx                 # Pass-through only (drops setName)
    ├── E.jsx                 # Pass-through only
    └── F.jsx                 # Leaf - consumes name only
```

---

## 🎯 Part 1: List Rendering Components

### StudentList.jsx, ProductList.jsx, FacultyList.jsx

These three components demonstrate the same **list rendering pattern** with different data:

```jsx
// StudentList.jsx
function StudentList() {
  const students = ["Drashti", "Pratham", "Tirth", "Devkaran", "Yash"];

  return (
    <div>
      <h2>Student List</h2>
      <ul>
        {students.map((student, index) => (
          <li key={index}>{student}</li>
        ))}
      </ul>
    </div>
  );
}
```

**Key Concepts:**
- **Static Data**: Arrays defined inside component (not from props)
- **Array.map()**: Transform data → JSX elements
- **Key Prop**: Using `index` (acceptable for static, non-reordering lists)

> **Visual Representation:**
> ```
> students array:  ["Drashti", "Pratham", "Tirth", "Devkaran", "Yash"]
>                        ↓ .map()
>                  ┌───┴───┬───┬───┬───┐
>                  ▼       ▼   ▼   ▼   ▼
>               <li>   <li> <li> <li> <li>
>              Drashti Pratham Tirth Devkaran Yash
> ```

---

## 🎯 Part 2: LoginForm - Props for Data & Callbacks

### LoginForm.jsx

```jsx
function LoginForm({ username, password, onLogin }) {
  return (
    <div style={{ padding: "20px", border: "1px solid black", width: "250px" }}>
      <h3>Static Login</h3>

      <p><strong>Username:</strong> {username}</p>
      <p><strong>Password:</strong> {password}</p>

      <button onClick={onLogin}>Login</button>
    </div>
  );
}
```

**Props Received:**
| Prop | Type | Purpose |
|------|------|---------|
| `username` | string | Display static username |
| `password` | string | Display static password (demo only!) |
| `onLogin` | function | Callback when button clicked |

**Usage from Parent (App.jsx):**
```jsx
const [username] = useState("admin");
const [password] = useState("1234");

const handleLogin = () => {
  alert("Logged in with static credentials!");
};

<LoginForm 
  username={username} 
  password={password} 
  onLogin={handleLogin} 
/>
```

**Data Flow Visualization:**
```
Parent (App)                          Child (LoginForm)
┌─────────────────────┐              ┌─────────────────────┐
│ username: "admin"   │─────────────►│ {username}          │
│ password: "1234"    │─────────────►│ {password}          │
│ handleLogin: ()=>{} │─────────────►│ onClick={onLogin}   │
└─────────────────────┘              └─────────────────────┘
```

---

## 🎯 Part 3: Prop Drilling - The Core Concept

### What is Prop Drilling?

**Prop Drilling** occurs when you pass data through multiple intermediate components that **don't need the data themselves** - they only pass it down to their children.

```
PROBLEM: Data travels through components that don't use it
         │
         ▼
┌─────────────────────────────────────────────────────────┐
│  App                                                      │
│   │                                                       │
│   ▼                                                       │
│  Component A  ◄─── Receives props, passes to B           │
│   │                                                       │
│   ▼                                                       │
│  Component B  ◄─── Receives props, passes to C           │
│   │                    (B doesn't use 'name'!)           │
│   ▼                                                       │
│  Component C  ◄─── Receives props, passes to D           │
│   │                    (C doesn't use 'name'!)           │
│   ▼                                                       │
│  Component D  ◄─── Receives props, passes to E           │
│   │                    (D doesn't use 'name'!)           │
│   ▼                                                       │
│  Component E  ◄─── Receives props, passes to F           │
│   │                    (E doesn't use 'name'!)           │
│   ▼                                                       │
│  Component F  ◄─── FINALLY uses 'name'                   │
└─────────────────────────────────────────────────────────┘
```

**Why is this problematic?**
- ❌ **Maintenance burden**: Adding/removing props requires editing every intermediate component
- ❌ **Tight coupling**: Middle components know about data they don't use
- ❌ **Refactoring difficulty**: Changing component hierarchy breaks prop chains
- ❌ **Performance**: Unnecessary re-renders of intermediate components

**Better Solutions (Future Labs):**
- Context API (Lab-17)
- Redux/Zustand (Lab-22)
- Component composition

---

## 🎯 Part 4: Prop Drilling Example 1 - components-1

### Component Hierarchy

```
App.jsx
  │
  ├── A (receives: name, setName)
  │     │
  │     ├── B (receives: name, setName) ← has own state [input]
  │     │     │
  │     │     ├── C (receives: name, setName) ← pass-through
  │     │     │     │
  │     │     │     ├── D (receives: name, setName) ← pass-through
  │     │     │     │     │
  │     │     │     │     ├── E (receives: name) ← drops setName!
  │     │     │     │     │     │
  │     │     │     │     │     └── F (receives: name) ← CONSUMES HERE
  │     │     │     │     │
```

---

### Step-by-Step Code Walkthrough

#### **Level 0: App.jsx (The Source)**
```jsx
// In App.jsx
const [name, setName] = useState("Default Name");

<A name={name} setName={setName} />
```
**Props sent:** `name` (string), `setName` (function)

---

#### **Level 1: Component A** (`components-1/A.jsx`)
```jsx
import React from "react";
import B from "./B";

export default function A({ name, setName }) {
  return <B name={name} setName={setName} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Uses** | Neither! Just passes to B |
| **Passes to B** | `name`, `setName` |
| **Problem** | A is a "middleman" - adds no value |

**Visual:**
```
App ──name, setName──► A ──name, setName──► B
```

---

#### **Level 2: Component B** (`components-1/B.jsx`)
```jsx
import React, { useState } from "react";
import C from "./C";

export default function B({ name, setName }) {
  const [input, setInput] = useState("");

  return (
    <div>
      <h3>Component B</h3>

      <input
        type="text"
        placeholder="Enter name"
        value={input}
        onChange={(e) => setInput(e.target.value)}
      />

      <button onClick={() => setName(input)}>Set Name</button>

      <C name={name} setName={setName} />
    </div>
  );
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Own State** | `input` (local, for the text field) |
| **Uses** | `setName` (to update parent's state) |
| **Passes to C** | `name`, `setName` |
| **Note** | B **actually uses** `setName` - this is legitimate! |

**Visual:**
```
A ──name, setName──► B ──name, setName──► C
          │
          ▼ uses setName(input) to update App's state
```

---

#### **Level 3: Component C** (`components-1/C.jsx`)
```jsx
import React from "react";
import D from "./D";

export default function C({ name, setName }) {
  return <D name={name} setName={setName} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Uses** | **Nothing!** Pure pass-through |
| **Passes to D** | `name`, `setName` |
| **Problem** | **Classic prop drilling** - C is useless middleware |

**Visual:**
```
B ──name, setName──► C ──name, setName──► D
     (C does nothing but forward)
```

---

#### **Level 4: Component D** (`components-1/D.jsx`)
```jsx
import React from "react";
import E from "./E";

export default function D({ name, setName }) {
  return <E name={name} setName={setName} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Uses** | **Nothing!** Pure pass-through |
| **Passes to E** | `name`, `setName` |
| **Problem** | Another layer of unnecessary drilling |

---

#### **Level 5: Component E** (`components-1/E.jsx`)
```jsx
import React from "react";
import F from "./F";

export default function E({ name }) {
  return <F name={name} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name` only (setName **dropped**!) |
| **Uses** | **Nothing!** Pure pass-through |
| **Passes to F** | `name` only |
| **Key Change** | `setName` is no longer forwarded - F can't update state |

---

#### **Level 6: Component F** (`components-1/F.jsx`) - **THE CONSUMER**
```jsx
import React from "react";

export default function F({ name }) {
  return <h2>Final Name: {name}</h2>;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name` |
| **Uses** | **Finally!** Displays the name |
| **Purpose** | The only component that actually needs `name` |

---

### 📊 Complete Prop Flow Diagram - Example 1

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ APP.JSX                                                                     │
│   const [name, setName] = useState("Default Name");                        │
│   ──────────────────────────────────────────────────────────────────────── │
│   name = "Default Name"     setName = function                             │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT A (components-1/A.jsx)                                            │
│   export default function A({ name, setName }) {                            │
│     return <B name={name} setName={setName} />;                            │
│   }                                                                         │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ❌ NOTHING                                                          │
│   FORWARDS: name, setName                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT B (components-1/B.jsx)                                            │
│   export default function B({ name, setName }) {                            │
│     const [input, setInput] = useState("");                                 │
│     return (                                                                  │
│       <div>                                                                   │
│         <input value={input} onChange={e => setInput(e.target.value)} />    │
│         <button onClick={() => setName(input)}>Set Name</button>            │
│         <C name={name} setName={setName} />                                  │
│       </div>                                                                  │
│     );                                                                        │
│   }                                                                           │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ✅ setName (to update App's state)                                  │
│   OWN STATE: input (local)                                                  │
│   FORWARDS: name, setName                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT C (components-1/C.jsx)  ← PROP DRILLING STARTS HERE              │
│   export default function C({ name, setName }) {                            │
│     return <D name={name} setName={setName} />;                            │
│   }                                                                         │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ❌ NOTHING                                                          │
│   FORWARDS: name, setName                                                   │
│   ⚠️  PROBLEM: C knows about setName but never uses it!                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT D (components-1/D.jsx)                                            │
│   export default function D({ name, setName }) {                            │
│     return <E name={name} setName={setName} />;                            │
│   }                                                                         │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ❌ NOTHING                                                          │
│   FORWARDS: name, setName                                                   │
│   ⚠️  PROBLEM: D knows about setName but never uses it!                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT E (components-1/E.jsx)                                            │
│   export default function E({ name }) {                                     │
│     return <F name={name} />;                                               │
│   }                                                                         │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name only (setName DROPPED!)                                    │
│   USES: ❌ NOTHING                                                          │
│   FORWARDS: name only                                                       │
│   ⚠️  PROBLEM: E doesn't need setName - correctly doesn't receive it       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT F (components-1/F.jsx)  ← ONLY COMPONENT THAT NEEDS 'name'       │
│   export default function F({ name }) {                                     │
│     return <h2>Final Name: {name}</h2>;                                     │
│   }                                                                         │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name                                                            │
│   USES: ✅ DISPLAYS name                                                    │
│   PURPOSE: The actual consumer                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 📈 Prop Drilling Metrics - Example 1

| Component | Receives Props | Uses Props | Forwards Props | Drilling? |
|-----------|---------------|------------|----------------|-----------|
| App | - | Creates state | name, setName | Source |
| A | name, setName | ❌ None | name, setName | ✅ YES |
| B | name, setName | ✅ setName | name, setName | Partial |
| C | name, setName | ❌ None | name, setName | ✅ YES |
| D | name, setName | ❌ None | name, setName | ✅ YES |
| E | name | ❌ None | name | ✅ YES |
| F | name | ✅ name | - | Consumer |

**Summary:** 4 out of 6 intermediate components (A, C, D, E) are pure prop drilling!

---

## 🎯 Part 5: Prop Drilling Example 2 - components-2

### Key Differences from Example 1

| Aspect | Example 1 (components-1) | Example 2 (components-2) |
|--------|-------------------------|-------------------------|
| **State location** | App.jsx | Component A |
| **Input location** | Component B | Component A |
| **Props passed** | name, setName | text, name, setName |
| **setName dropped at** | Component E | Component D |

---

### Step-by-Step Code Walkthrough

#### **Level 1: Component A** (`components-2/A.jsx`) - **Now has state!**
```jsx
import React, { useState } from "react";
import B from "./B";

export default function A({ name, setName }) {
  const [text, setText] = useState("");

  return (
    <div>
      <h3>Component A</h3>

      <input
        type="text"
        placeholder="Enter name"
        value={text}
        onChange={(e) => setText(e.target.value)}
      />

      <B text={text} setName={setName} name={name} />
    </div>
  );
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` (from App) |
| **Own State** | `text` (input value) |
| **Passes to B** | `text` (new!), `setName`, `name` |
| **Change** | Input moved from B → A |

---

#### **Level 2: Component B** (`components-2/B.jsx`)
```jsx
import React from "react";
import C from "./C";

export default function B({ text, setName, name }) {
  return (
    <div>
      <h3>Component B</h3>

      <button onClick={() => setName(text)}>Set Name</button>

      <C name={name} setName={setName} />
    </div>
  );
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `text`, `setName`, `name` |
| **Uses** | `text` + `setName` (button click) |
| **Passes to C** | `name`, `setName` (drops `text`!) |
| **Key** | `text` consumed here, not forwarded |

---

#### **Level 3: Component C** (`components-2/C.jsx`)
```jsx
import React from "react";
import D from "./D";

export default function C({ name, setName }) {
  return <D name={name} setName={setName} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Uses** | ❌ Nothing |
| **Passes to D** | `name`, `setName` |
| **Drilling** | ✅ Pure pass-through |

---

#### **Level 4: Component D** (`components-2/D.jsx`)
```jsx
/* eslint-disable no-unused-vars */
import React from "react";
import E from "./E";

export default function D({ name, setName }) {
  return <E name={name} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name`, `setName` |
| **Uses** | ❌ Nothing (eslint-disable for unused setName) |
| **Passes to E** | `name` only (drops `setName`!) |
| **Key Change** | `setName` stops here - earlier than Example 1 |

---

#### **Level 5: Component E** (`components-2/E.jsx`)
```jsx
import React from "react";
import F from "./F";

export default function E({ name }) {
  return <F name={name} />;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name` only |
| **Uses** | ❌ Nothing |
| **Passes to F** | `name` only |
| **Drilling** | ✅ Pure pass-through |

---

#### **Level 6: Component F** (`components-2/F.jsx`) - **Consumer**
```jsx
import React from "react";

export default function F({ name }) {
  return <h2>Final Name: {name}</h2>;
}
```
| Aspect | Details |
|--------|---------|
| **Receives** | `name` |
| **Uses** | ✅ Displays name |

---

### 📊 Complete Prop Flow Diagram - Example 2

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ APP.JSX                                                                     │
│   const [name, setName] = useState("Default Name");                        │
│   ──────────────────────────────────────────────────────────────────────── │
│   <A name={name} setName={setName} />                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT A (components-2/A.jsx)  ← NOW HAS STATE!                         │
│   const [text, setText] = useState("");                                     │
│   <B text={text} setName={setName} name={name} />                          │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   OWN STATE: text (input value)                                             │
│   USES: text (in input), passes text to B                                   │
│   FORWARDS: text, name, setName (3 props!)                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT B (components-2/B.jsx)  ← CONSUMES 'text'                        │
│   <button onClick={() => setName(text)}>Set Name</button>                  │
│   <C name={name} setName={setName} />                                      │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: text, name, setName                                             │
│   USES: ✅ text + setName (button handler)                                  │
│   FORWARDS: name, setName only (text CONSUMED here)                         │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT C (components-2/C.jsx)  ← PROP DRILLING                          │
│   <D name={name} setName={setName} />                                      │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ❌ Nothing                                                          │
│   FORWARDS: name, setName                                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT D (components-2/D.jsx)  ← setName DROPPED HERE                   │
│   <E name={name} />  // setName NOT forwarded!                             │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name, setName                                                   │
│   USES: ❌ Nothing (setName marked unused)                                  │
│   FORWARDS: name only                                                       │
│   ⚠️  setName journey ends here!                                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT E (components-2/E.jsx)  ← PROP DRILLING                          │
│   <F name={name} />                                                        │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name                                                            │
│   USES: ❌ Nothing                                                          │
│   FORWARDS: name                                                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ COMPONENT F (components-2/F.jsx)  ← CONSUMER                               │
│   <h2>Final Name: {name}</h2>                                              │
│   ──────────────────────────────────────────────────────────────────────── │
│   RECEIVES: name                                                            │
│   USES: ✅ Displays name                                                    │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 📈 Prop Drilling Metrics - Example 2

| Component | Receives | Uses | Forwards | Drilling? |
|-----------|----------|------|----------|-----------|
| App | - | Creates | name, setName | Source |
| A | name, setName | text (own) | text, name, setName | Partial |
| B | text, name, setName | text, setName | name, setName | Partial |
| C | name, setName | ❌ None | name, setName | ✅ YES |
| D | name, setName | ❌ None | name | ✅ YES |
| E | name | ❌ None | name | ✅ YES |
| F | name | ✅ name | - | Consumer |

**Summary:** 3 out of 5 intermediate components (C, D, E) are pure prop drilling!

---

## 🎯 Part 6: Comparing Both Examples

### Visual Comparison

```
EXAMPLE 1 (components-1):          EXAMPLE 2 (components-2):
                                  
App                                App
  │                                  │
  ▼                                  ▼
A ◄── name, setName                 A ◄── name, setName
  │         │                            │  │
  │         │                            │  └─ has own state [text]
  ▼         ▼                            ▼  ▼
B ◄── name, setName                 B ◄── text, name, setName
  │         │                            │       │
  │         │ (uses setName)             │       │ (uses text, setName)
  ▼         ▼                            ▼       ▼
C ◄── name, setName                 C ◄── name, setName
  │         │                            │       │
  │         │                            │       │
  ▼         ▼                            ▼       ▼
D ◄── name, setName                 D ◄── name, setName
  │         │                            │       │ (DROPS setName!)
  │         │                            ▼       ▼
  ▼         ▼                         E ◄── name
E ◄── name                                │
  │                                       │
  ▼                                       ▼
F ◄── name                              F ◄── name
```

### Key Differences Summary

| Feature | Example 1 | Example 2 |
|---------|-----------|-----------|
| **Where state lives** | App.jsx | Component A |
| **Where input lives** | Component B | Component A |
| **Props at deepest level** | name only | name only |
| **setName dropped at** | Component E | Component D (earlier!) |
| **Extra prop (`text`)** | No | Yes (A→B only) |
| **Drilling components** | A, C, D, E (4) | C, D, E (3) |

---

## 🎯 Part 7: How to Run These Examples

### In App.jsx, uncomment the relevant imports:

```jsx
// For basic lists:
import StudentList from "./Labs/Lab-2/StudentList";
import ProductList from "./Labs/Lab-2/ProductList";
import FacultyList from "./Labs/Lab-2/FacultyList";

// For LoginForm:
import LoginForm from "./Labs/Lab-2/LoginForm";

// For Prop Drilling Example 1:
import A from "./Labs/Lab-2/components-1/A";

// For Prop Drilling Example 2:
import A from "./Labs/Lab-2/components-2/A";  // Note: different import path!
```

### Usage in App component:

```jsx
function App() {
  const [name, setName] = useState("Default Name");
  const [username] = useState("admin");
  const [password] = useState("1234");

  const handleLogin = () => {
    alert("Logged in with static credentials!");
  };

  return (
    <div>
      {/* Basic Lists */}
      <StudentList />
      <ProductList />
      <FacultyList />

      {/* Login Form */}
      <LoginForm 
        username={username} 
        password={password} 
        onLogin={handleLogin} 
      />

      {/* Prop Drilling Example 1 */}
      <h2>Prop Drilling - Example 1</h2>
      <A name={name} setName={setName} />

      {/* Prop Drilling Example 2 */}
      <h2>Prop Drilling - Example 2</h2>
      <A name={name} setName={setName} />
    </div>
  );
}
```

> **Note**: You can only use ONE `import A` at a time since they have the same name. Comment out one before using the other.

---

## 🎯 Part 8: Identifying Prop Drilling - Checklist

Use this checklist to spot prop drilling in your own code:

```
☐ Does a component receive props it doesn't use?
☐ Does a component only pass props to its children?
☐ Are there 3+ levels of components passing the same props?
☐ Do intermediate components have no logic of their own?
☐ Would adding a new prop require editing 3+ files?
☐ Do you see eslint-disable for unused props?
```

**If you checked 2+ boxes → You likely have prop drilling!**

---

## 🎯 Part 9: Solutions Preview (Future Labs)

| Solution | Lab | Best For |
|----------|-----|----------|
| **Context API** | Lab-17 | Global theme, auth, language |
| **Redux Toolkit** | Lab-22 | Complex app state, async logic |
| **Zustand** | External | Simple global state |
| **Component Composition** | Anytime | Avoiding drilling entirely |
| **Custom Hooks** | Lab-2+ | Reusable stateful logic |

---

## 🧪 Practice Exercises

### Exercise 1: Trace the Props
For **Example 1**, trace what happens when user:
1. Types "Hello" in B's input
2. Clicks "Set Name" button
3. What value appears in Component F?

**Answer:** "Hello" - flows: B's input → B's setName(input) → App's setName → App's name → A → B → C → D → E → F

---

### Exercise 2: Trace the Props (Example 2)
For **Example 2**, trace what happens when user:
1. Types "World" in A's input
2. Clicks "Set Name" button in B
3. What value appears in Component F?

**Answer:** "World" - flows: A's text state → B receives text → B's setName(text) → App's setName → App's name → A → B → C → D → E → F

---

### Exercise 3: Refactor Challenge
**Goal**: Eliminate prop drilling in Example 1 without using Context/Redux.

**Hint**: Move the `name` state to the component that actually needs it, or use component composition.

**Solution approach**:
```jsx
// Instead of drilling, compose:
function App() {
  return (
    <NameProvider>
      <NameDisplay />  {/* Only component that needs name */}
      <NameEditor />   {/* Component that updates name */}
    </NameProvider>
  );
}
```

---

### Exercise 4: Add a New Prop
**Task**: Add a `theme` prop ("light"/"dark") that should be available in **Component F**.

**Current cost**: Edit 6 files (App, A, B, C, D, E) to pass `theme` down.

**After Context**: Edit 2 files (Provider + Consumer).

---

## 📚 Key Takeaways

1. **Props are for parent→child communication** - unidirectional data flow
2. **Prop drilling = passing props through uninterested components** - an anti-pattern
3. **Signs of drilling**: Unused props, eslint-disables, deep component chains
4. **Both examples show**: Same end result, different internal structure
5. **Real solutions**: Context API, State Management, Composition
6. **Not all prop passing is drilling!** B in both examples legitimately uses props

---

## 📖 Additional Resources

- [React Docs - Composition vs Inheritance](https://react.dev/learn/composition-vs-inheritance)
- [React Docs - Context](https://react.dev/learn/passing-data-deeply-with-context)
- [Kent C. Dodds - Prop Drilling](https://kentcdodds.com/blog/prop-drilling)
- [React Patterns - Props Drilling](https://reactpatterns.com/#prop-drilling)

---

*Lab-2 demonstrates why "lifting state up" sometimes creates prop drilling, and why we need better state management solutions (Context, Redux, etc.) for larger applications.*