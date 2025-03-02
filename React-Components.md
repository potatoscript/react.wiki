## React Components 🧩

### What are React Components? 🤖

React components are the building blocks of a React application. Each component is a reusable, self-contained piece of code that renders a part of the UI. Components can be classified into two types: **Function Components** and **Class Components**.

---

### Function Components ⚙️

Function components are simpler, easier to write, and are most commonly used in modern React applications. They are just JavaScript functions that return JSX to render UI.

Example:

```jsx
function Welcome() {
  return <h1>Hello, World!</h1>;
}
```

You can also use **props** to pass data into function components.

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

Usage:

```jsx
<Greeting name="Lucy" />
```

---

### Class Components 🏫

Class components are the older way of writing components. They extend the `React.Component` class and must contain a `render()` method that returns JSX.

Example:

```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, World!</h1>;
  }
}
```

Class components allow you to manage state and lifecycle methods, but with the introduction of hooks, function components are now preferred.

---

### Props 📨

**Props** (short for properties) are used to pass data from a parent component to a child component. Props are immutable and cannot be changed by the child component.

Example:

```jsx
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

function App() {
  return <Greeting name="Lucy" />;
}
```

In this example, the `App` component passes the `name` prop to the `Greeting` component, which renders it.

---

### State 🧭

State is used to manage dynamic data within a component. Unlike props, **state** is local to the component and can be updated.

In **class components**, you use `this.state` to declare state, and `this.setState()` to update it.

Example:

```jsx
class Counter extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  increment = () => {
    this.setState({ count: this.state.count + 1 });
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

In **function components**, you use the `useState` hook.

Example:

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  const increment = () => {
    setCount(count + 1);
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

### Lifecycle Methods 🔄 (For Class Components)

In class components, React provides lifecycle methods that allow you to run code at specific points during a component's lifecycle (e.g., when it's mounted, updated, or unmounted).

Some commonly used lifecycle methods:

- **componentDidMount()**: Called after the component is mounted to the DOM.
- **componentDidUpdate()**: Called after the component updates.
- **componentWillUnmount()**: Called before the component is removed from the DOM.

Example:

```jsx
class MyComponent extends React.Component {
  componentDidMount() {
    console.log('Component has been mounted!');
  }

  render() {
    return <h1>My Component</h1>;
  }
}
```

---

### Hooks 🪝 (For Function Components)

**Hooks** are functions that let you "hook into" React features from function components, such as managing state, lifecycle methods, and more.

The most commonly used hooks are:

1. **useState**: Manages state in function components.

   ```jsx
   const [count, setCount] = useState(0);
   ```

2. **useEffect**: Runs side effects (like fetching data or subscribing to services) in function components.

   ```jsx
   useEffect(() => {
     // Code to run after component mounts
   }, []); // Empty dependency array means it runs only once after the initial render.
   ```

3. **useContext**: Accesses context values in function components.

---

### Handling Events 🖱️

You can handle events in React just like in plain HTML, but with some differences. In React, event names are written in camelCase, and you pass a function as the event handler.

Example:

```jsx
function App() {
  const handleClick = () => {
    alert('Button clicked!');
  };

  return <button onClick={handleClick}>Click Me</button>;
}
```

---

### Default Props and PropTypes 📦

You can set default values for props using `defaultProps`.

```jsx
Greeting.defaultProps = {
  name: 'Guest',
};
```

To validate the type of props, you can use **PropTypes**.

```jsx
import PropTypes from 'prop-types';

function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}

Greeting.propTypes = {
  name: PropTypes.string.isRequired,
};
```

