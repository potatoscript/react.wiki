## State and Props 🧑‍💻

### What are Props? 📨

**Props** (short for properties) are used to pass data from a parent component to a child component in React. They are **immutable** (cannot be changed by the child component) and allow components to be dynamic and reusable.

Props are like function arguments, and each component can receive different props.

---

### How to Use Props? 🔑

To pass props, you just add them as attributes in the JSX tag of the child component.

Example:

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Greeting name="Lucy" />;
}
```

In this example, the `App` component passes the `name` prop to the `Greeting` component, which displays it in the `h1` tag.

---

### Prop Types 🔤

You can define the type of props using `PropTypes`, ensuring that the passed props have the correct type.

```jsx
import PropTypes from 'prop-types';

function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

Greeting.propTypes = {
  name: PropTypes.string.isRequired, // name must be a string
};
```

You can use different types like `PropTypes.number`, `PropTypes.array`, `PropTypes.func`, and others to define the type of props passed.

---

### Default Props 📦

Sometimes, you may want to provide a default value for a prop if it’s not passed. You can achieve this using `defaultProps`.

Example:

```jsx
Greeting.defaultProps = {
  name: 'Guest',  // Default name if no prop is passed
};
```

Now, if no `name` prop is passed, it will default to `'Guest'`.

---

### What is State? 💡

**State** is a way for React components to track and manage dynamic data that can change over time. Unlike props, **state is mutable** and can be updated by the component itself.

State allows a component to re-render when the data changes, making it suitable for things like form inputs, buttons, and other interactive elements.

---

### How to Use State? 🧭

In **class components**, state is defined in the constructor and updated using `this.setState()`.

Example:

```jsx
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 }; // Initial state
  }

  increment = () => {
    this.setState({ count: this.state.count + 1 }); // Update state
  };

  render() {
    return (
      <div>
        <p>Count: {this.state.count}</p>
        <button onClick={this.increment}>Increment</button>
      </div>
    );
  }
}
```

In **function components**, state is managed with the `useState` hook.

Example:

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0); // Initial state

  const increment = () => {
    setCount(count + 1); // Update state
  };

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>Increment</button>
    </div>
  );
}
```

---

### Updating State 🔄

To update the state, you use the `this.setState()` method in class components or the `setCount()` method in function components (from the `useState` hook). The component re-renders when the state is updated.

---

### State vs Props Comparison ⚖️

| **Aspect**          | **Props**                              | **State**                              |
|---------------------|----------------------------------------|----------------------------------------|
| **Mutability**      | Immutable (cannot be changed by the child component) | Mutable (can be changed by the component itself) |
| **Passed From**     | Parent component to child component    | Defined and managed within the component |
| **Usage**           | To pass data down the component tree   | To track and manage dynamic data within the component |
| **Example**         | `Greeting name="Lucy" />`              | `this.setState({ count: 1 })` or `setCount(1)` |

---

### When to Use State vs Props? 🤔

- **Use props** when you need to pass data from a parent to a child component.
- **Use state** when you need to store data that can change or be updated within a component.

