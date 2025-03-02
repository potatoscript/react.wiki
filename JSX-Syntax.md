## JSX Syntax 📚

### What is JSX? 🤔

JSX stands for JavaScript XML. It allows you to write HTML elements in JavaScript. JSX makes it easier to create React components, as it allows you to structure your UI declaratively.

---

### JSX Rules 📏

1. **JSX Elements Must Have One Parent Element**:  
   Every JSX element must have one root element. If you need multiple elements, wrap them in a single container, like a `div`, or use `React.Fragment` (or shorthand `<> </>`).

   Example:

   ```jsx
   // Invalid JSX
   return (
     <h1>Hello!</h1>
     <p>This is a paragraph.</p>
   );

   // Valid JSX
   return (
     <div>
       <h1>Hello!</h1>
       <p>This is a paragraph.</p>
     </div>
   );
   ```

---

### Embedding Expressions in JSX 🖋️

You can embed JavaScript expressions inside JSX by using curly braces `{}`. The expression can be anything like a variable, function, or even an arithmetic operation.

Example:

```jsx
const name = "Lucy";
return <h1>Hello, {name}!</h1>;
```

You can also perform calculations or call functions inside the curly braces:

```jsx
const num1 = 5;
const num2 = 10;
return <p>{num1 + num2}</p>;  // Displays 15
```

---

### Attributes in JSX 🔑

In JSX, attributes are written in camelCase, not the usual HTML attribute names.

1. **class becomes className**:
   
   ```jsx
   return <div className="container">Content</div>;
   ```

2. **for becomes htmlFor**:

   ```jsx
   return <label htmlFor="input-id">Label</label>;
   ```

3. **style**:  
   The `style` attribute is written as an object with camelCase properties:

   ```jsx
   const style = {
     color: 'blue',
     fontSize: '20px'
   };
   return <div style={style}>Styled Text</div>;
   ```

---

### JSX Must Return a Single Element 🧑‍💻

When creating a component, the return statement should have a single root element. If multiple elements are needed, they must be wrapped in one parent element or a fragment.

```jsx
// Invalid JSX
return (
  <h1>Hello</h1>
  <p>World</p>
);

// Valid JSX
return (
  <>
    <h1>Hello</h1>
    <p>World</p>
  </>
);
```

---

### JSX Comments 💬

You can add comments inside JSX, but they must be wrapped in curly braces and follow the JavaScript comment syntax.

Example:

```jsx
return (
  <div>
    {/* This is a comment */}
    <h1>Welcome to JSX!</h1>
  </div>
);
```

---

### JSX and HTML Differences ✍️

1. **HTML attributes**:  
   In HTML, attributes like `class` and `for` are standard. In JSX, they are written as `className` and `htmlFor` respectively.

2. **Self-closing tags**:  
   JSX requires self-closing tags for elements like `<img />`, `<input />`, etc.

   Example:

   ```jsx
   return <img src="logo.png" alt="Logo" />;
   ```

3. **Boolean attributes**:  
   In JSX, boolean attributes (like `checked` or `disabled`) are written as a JavaScript expression.

   Example:

   ```jsx
   return <input type="checkbox" checked={true} />;
   ```

