# Short Response: Intro to React, Components, and useState

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — Components and JSX

What is a React component, and what is JSX? Explain how JSX differs from plain HTML. Use a brief code example to support your answer.

A React component is a JavaScript function that returns a description of what should appear on screen. It is a reusable, self-contained building block for the UI, which can be used together to build larger structures. JSX is the special syntax React uses inside those functions. Although it looks like HTML, it is actually closer to JavaScript. The key difference from plain HTML is that JSX lets you embed live JavaScript expressions directly using curly braces, and it uses slightly different attribute names (e.g., `className` instead of `class`). For example:

```jsx
const Greeting =({ name }) => (
  <h1 className="title">Hello,{name}!</h1>
);

```
Here, `{name}` is a JavaScript expression evaluated at render time, something plain HTML cannot do on its own.

---

## Question 2 — The Build Step and Vite

A browser cannot run a `.jsx` file directly. Why not? Explain the role of a build step and what it means to "compile" code in simple terms.

Browsers only understand plain JavaScript, CSS, and HTML. `.jsx` files contain JSX syntax, which is not valid JavaScript and will cause a syntax error if it is sent directly to the browser. A build step is a process that runs before deployment, transforming the developer friendly code into browser-friendly plain JavaScript. Compiling in this context means translating from one language to another. In React's case, JSX like `<h1>Hello</h1>` gets turned into `React.createElement('h1', 'null', 'Hello')`, which a browser can actually execute.
---

## Question 3 — useState

What does `useState` return, and what are the two things you get back from it? Describe how to use those values to render data and to update that data.

`useState` is a React Hook that returns an array of two things: the current state value, and a setter function that lets you update it. The state value is what you use in your JSX to render data, for example: `<p>{count}</p>` displays whatever number is currently stored in `count`. The setter function is called when something should change, passing it a new value that tells React to re-render the component with that updated value. What makes this different from a plain variable is that React **watches** state. When setter is called, React knows to re-run the component function and update the DOM. It is like the difference between writing on a notepad that nobody's watching versus ringing a bell every time you erase and rewrite, so everyone in the room knows to look up.

---

## Question 4 — Lifting State Up

What does it mean to "lift state up," and when is it necessary? Use a concrete example.

Lifting state up means moving a piece of state from a child component into the nearest common parent component, so that multiple children can both read and respond to the same data. It becomes necessary when two sibling components need to share or coordinate state, since siblings can't directly communicate the parents acts as the single source of truth and passes data and update functions via props.
For example, imagine a temperature converter app with a `CelsiusInput` and a `FahrenheitInput` as siblings. If the user types in the Celsius box, the Fahrenheit box should update too, but they have no way to talk to each other directly, The solution is to lift the temperature value into the shared parent, which then passes the value and an `onChange` handler down to both inputs, keeping them in sync. The parent owns the state; the children just display it and report changes. 

---

## Question 5 — Bug Fix

The component below has a bug. When the user clicks "Add Cherries," the list never updates on screen. Identify what is wrong, write the corrected code, and explain **why** the original code fails in React.

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples', 'bananas']);

  const addItem = () => {
    items.push('cherries');
    setItems(items);
  };

  return (
    <>
      <ul>
        {items.map((item, i) => <li key={i}>{item}</li>)}
      </ul>
      <button onClick={addItem}>Add Cherries</button>
    </>
  );
};
```

The bug is that `items.push('cherries')` mutates the existing array in place, and then `setItems(items)` hands React back the exact same array reference it already had. Because the reference hasn't changed, React's shallow comparison sees no difference and decides there's nothing to re-render. The fix is to create a brand-new array containing all the odd items plus the new one, so React receives a new reference and knows to update the UI:

```jsx
const ShoppingList = () => {
  const [items, setItems] = useState(['apples','bananas']);

  const addItem = () => {
    setItems([...items, 'cherries']); //spread into a new array
  };

return (
  <>
    <ul>
      {items.map((item, i) => <li key={i}>{item}</li>)}
    </ul>
    <button onClick={addItem}>Add Cherries</button>
  </>
);
};

```

---
