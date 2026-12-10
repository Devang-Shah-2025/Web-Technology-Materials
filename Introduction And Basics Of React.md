# Lab-1: React Fundamentals

This lab covers the foundational concepts of React including functional components, class components, props, event handling, conditional rendering, and list rendering.

## 📁 File Structure

```
src/Labs/Lab-1/
├── MyComponent.jsx        # Basic functional component
├── MyClassComponent.jsx   # Class component syntax
├── Message.jsx            # Props demonstration
├── ListDisplay.jsx        # List rendering with .map()
├── EventDemo.jsx          # Event handling
└── DisplayBox.jsx         # Conditional rendering
```

---

## 1. MyComponent.jsx - Basic Functional Component

### Code
```jsx
import React from "react";

function MyComponent() {
  return <h2>Hello from MyComponent!</h2>;
}

export default MyComponent;
```

### Concepts Covered

#### **Functional Components**
- Modern React component syntax using JavaScript functions
- Simpler and more concise than class components
- Returns JSX (JavaScript XML) - a syntax extension that looks like HTML

#### **JSX (JavaScript XML)**
- Allows writing HTML-like syntax in JavaScript
- Transpiled by Babel to `React.createElement()` calls
- Must return a single root element (or use fragments `<>...</>`)

#### **Component Export/Import**
- `export default` allows importing with any name
- Import: `import MyComponent from "./MyComponent"`

#### **Component Naming Convention**
- Must start with a capital letter (e.g., `MyComponent`, not `myComponent`)
- React treats lowercase names as HTML elements

---

## 2. MyClassComponent.jsx - Class Component

### Code
```jsx
import React, { Component } from "react";

class MyClassComponent extends Component {
  render() {
    return <h2>Hello from Class Component!</h2>;
  }
}

export default MyClassComponent;
```

### Concepts Covered

#### **Class Components (Legacy)**
- Older React component syntax using ES6 classes
- Must extend `React.Component`
- Requires a `render()` method that returns JSX

#### **Key Differences from Functional Components**

| Aspect | Functional Component | Class Component |
|--------|---------------------|-----------------|
| Syntax | Function declaration | ES6 class |
| State | `useState` hook | `this.state` |
| Lifecycle | `useEffect` hook | `componentDidMount`, etc. |
| `this` binding | Not needed | Required for methods |
| Boilerplate | Minimal | More verbose |

#### **When to Use Class Components**
- Legacy codebases
- Certain edge cases with error boundaries
- Learning historical React patterns

> **Note**: Functional components with hooks are now the recommended approach for new code.

---

## 3. Message.jsx - Props (Properties)

### Code
```jsx
import React from "react";

function Message(props) {
  return <h2>Hello, {props.name}!</h2>;
}

export default Message;
```

### Concepts Covered

#### **Props (Properties)**
- Mechanism for passing data from parent to child components
- Read-only (immutable) - child cannot modify props
- Similar to function parameters in JavaScript

#### **Props Destructuring (Recommended)**
```jsx
function Message({ name }) {
  return <h2>Hello, {name}!</h2>;
}
```

#### **Passing Props in Parent (from App.jsx)**
```jsx
<Message name="Deep" />
<Message name="Drashti" />
<Message name="Tushar" />
```

#### **Props Types**
- **Primitive values**: `string`, `number`, `boolean`
- **Objects/Arrays**: Passed by reference
- **Functions**: For event handlers/callbacks
- **JSX/Elements**: Children or render props

#### **Default Props (Legacy)**
```jsx
Message.defaultProps = {
  name: "Guest"
};
```

#### **Modern Alternative: Default Parameters**
```jsx
function Message({ name = "Guest" }) {
  return <h2>Hello, {name}!</h2>;
}
```

---

## 4. ListDisplay.jsx - List Rendering

### Code
```jsx
import React from "react";

function ListDisplay() {
  const fruits = ["Apple", "Banana", "Orange", "Mango"];

  return (
    <div>
      <h2>Fruit List</h2>
      <ul>
        {fruits.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
}

export default ListDisplay;
```

### Concepts Covered

#### **Array.map() for Rendering Lists**
- Transform array data into JSX elements
- Most common pattern for dynamic lists in React

#### **Keys - Critical Concept**
```jsx
<li key={index}>{item}</li>
```

**Why Keys Matter:**
- Help React identify which items changed, added, or removed
- Enable efficient DOM updates (reconciliation)
- Must be unique among siblings
- Should be stable, predictable identifiers

**Key Best Practices:**
| ✅ Good Keys | ❌ Bad Keys |
|--------------|-------------|
| Database IDs (`item.id`) | Array index (if list can reorder) |
| Stable unique identifiers | Random values (`Math.random()`) |
| UUIDs | Keys that change on render |

> **Warning**: Using `index` as key is acceptable only for static lists that never reorder, filter, or insert items.

#### **JSX Expressions in Curly Braces**
- `{fruits.map(...)}` - Embedding JavaScript expressions in JSX
- Only expressions allowed (no statements like `if`, `for`, `const`)

#### **Fragment Wrapper**
```jsx
return (
  <>  {/* Fragment - no extra DOM node */}
    <h2>Fruit List</h2>
    <ul>...</ul>
  </>
);
```

---

## 5. EventDemo.jsx - Event Handling

### Code
```jsx
import React from "react";

export default function EventDemo() {
  function handleClick() {
    alert("Button was clicked!");
  }

  return (
    <div>
      <h2>Event Handling Demo</h2>
      <button onClick={handleClick}>Click Me</button>
    </div>
  );
}
```

### Concepts Covered

#### **Synthetic Events**
- React wraps native browser events in `SyntheticEvent`
- Cross-browser consistent API
- Pooled for performance (reused)

#### **Event Handler Naming Convention**
- Use `handle` prefix: `handleClick`, `handleSubmit`, `handleChange`
- PascalCase for component props: `onClick`, `onSubmit`, `onChange`

#### **Inline vs. Separate Handlers**

**Separate Function (Recommended for reusability):**
```jsx
function handleClick() {
  alert("Clicked!");
}

<button onClick={handleClick}>Click</button>
```

**Inline Arrow Function (For simple cases):**
```jsx
<button onClick={() => alert("Clicked!")}>Click</button>
```

**Inline with Arguments:**
```jsx
<button onClick={() => handleClick(id)}>Click</button>
```

#### **Common React Events**
| Event | Trigger |
|-------|---------|
| `onClick` | Mouse click / tap |
| `onChange` | Input value change |
| `onSubmit` | Form submission |
| `onMouseEnter` | Mouse enters element |
| `onMouseLeave` | Mouse leaves element |
| `onKeyDown` | Key pressed |
| `onFocus` / `onBlur` | Focus gained/lost |

#### **Event Object**
```jsx
function handleClick(event) {
  console.log(event.type);        // "click"
  console.log(event.target);      // The element that triggered
  console.log(event.currentTarget); // The element with handler
  event.preventDefault();         // Prevent default behavior
}
```

#### **Binding in Class Components (Legacy)**
```jsx
class MyComponent extends Component {
  constructor(props) {
    super(props);
    this.handleClick = this.handleClick.bind(this);
  }
  
  handleClick() { ... }
}
```
> Functional components don't need binding!

---

## 6. DisplayBox.jsx - Conditional Rendering

### Code
```jsx
import React from "react";

function DisplayBox({ isDisplay }) {
  return (
    <div>
      {isDisplay && <h2>This element is visible because isDisplay = true</h2>}
    </div>
  );
}

export default DisplayBox;
```

### Concepts Covered

#### **Conditional Rendering Patterns**

**1. Logical && Operator (Short-circuit evaluation)**
```jsx
{condition && <Component />}
```
- Renders component only if condition is truthy
- If falsy, renders nothing (not even `null`)

**2. Ternary Operator**
```jsx
{isLoggedIn ? <Dashboard /> : <Login />}
```

**3. If/Else in Component Body**
```jsx
function DisplayBox({ isDisplay }) {
  if (!isDisplay) return null;
  
  return <h2>Visible content</h2>;
}
```

**4. Early Return Pattern**
```jsx
function DisplayBox({ isDisplay }) {
  if (!isDisplay) return <div>Hidden</div>;
  
  return <h2>Visible content</h2>;
}
```

#### **Usage from Parent (App.jsx)**
```jsx
<DisplayBox isDisplay={true} />   {/* Shows content */}
<DisplayBox isDisplay={false} />  {/* Hides content */}
<DisplayBox isDisplay={someCondition} />
```

#### **Truthy/Falsy Values in JavaScript**
| Falsy (won't render) | Truthy (will render) |
|---------------------|---------------------|
| `false` | `true` |
| `0` | Any non-zero number |
| `""` (empty string) | `"text"` |
| `null` | `{}` (object) |
| `undefined` | `[]` (array) |
| `NaN` | Functions |

---

## 🎯 Lab-1 Learning Objectives Summary

| Component | Core Concept | Key Takeaway |
|-----------|-------------|--------------|
| `MyComponent` | Functional Components | Modern, recommended component syntax |
| `MyClassComponent` | Class Components | Legacy syntax; understand for maintenance |
| `Message` | Props | Data flow: Parent → Child (unidirectional) |
| `ListDisplay` | List Rendering + Keys | `map()` + unique `key` for efficient updates |
| `EventDemo` | Event Handling | Synthetic events, handler patterns |
| `DisplayBox` | Conditional Rendering | `&&`, ternary, early returns |

---

## 🔗 How to Run These Components

In `src/App.jsx`, uncomment the imports and component usage:

```jsx
// Imports
import MyComponent from "./Labs/Lab-1/MyComponent";
import MyClassComponent from "./Labs/Lab-1/MyClassComponent";
import Message from "./Labs/Lab-1/Message";
import ListDisplay from "./Labs/Lab-1/ListDisplay";
import EventDemo from "./Labs/Lab-1/EventDemo";
import DisplayBox from "./Labs/Lab-1/DisplayBox";

// Usage in App component
function App() {
  return (
    <div>
      <MyComponent />
      <MyClassComponent />
      <Message name="Student" />
      <ListDisplay />
      <EventDemo />
      <DisplayBox isDisplay={true} />
    </div>
  );
}
```

---

## 📚 Additional Resources

- [React Official Docs - Components](https://react.dev/learn/your-first-component)
- [React Official Docs - Props](https://react.dev/learn/passing-props-to-a-component)
- [React Official Docs - Conditional Rendering](https://react.dev/learn/conditional-rendering)
- [React Official Docs - Lists and Keys](https://react.dev/learn/rendering-lists)
- [React Official Docs - Events](https://react.dev/learn/responding-to-events)
- [React Official Docs - Functional vs Class Components](https://react.dev/learn/function-and-class-components)

---

## 🧪 Practice Exercises

1. **Modify Message**: Add `age` prop and display "Hello, {name}! You are {age} years old."

2. **Enhance ListDisplay**: 
   - Add a "Add Fruit" button that adds a new fruit to the list
   - Use `useState` hook (preview of Lab-2)

3. **Extend EventDemo**: 
   - Add `onMouseEnter` and `onMouseLeave` to change button color
   - Add an input with `onChange` to show typed text live

4. **Experiment with DisplayBox**: 
   - Toggle visibility with a button click
   - Show different messages based on multiple conditions

5. **Create a Card Component**: 
   - Accept `title`, `description`, `imageUrl` as props
   - Conditionally render image only if `imageUrl` is provided

---

*Lab-1 provides the essential building blocks for all React applications. Master these concepts before moving to state management (Lab-2) and hooks!*