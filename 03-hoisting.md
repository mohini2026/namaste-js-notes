# Hoisting (Variables & Functions)

- Here is example

```javascript
getName(); // Namaste JavaScript
console.log(x); // undefined

var x = 7;

function getName() {
  console.log("Namaste JavaScript");
}
```

- It should have been an outright error in many other languages, as it is not possible to access something that has not even been created (defined) yet. But in JavaScript, we know that during the **Memory Creation Phase**, it assigns `undefined` to variables and puts the entire function code into the function's memory. During execution, it then executes whatever is asked.

  Here, as execution goes line by line and not after compilation, it can print `undefined` and nothing else for `x`. This phenomenon does not cause an error. However, if we remove `var x = 7`, then it gives an error:

  `Uncaught ReferenceError: x is not defined`

# Hoisting
- **Hoisting** is a concept that allows us to access variables and functions before their actual initialization or assignment, without getting an error in certain cases. This happens due to the first phase (**Memory Creation Phase**) of the Execution Context.

- Previous, we learnt that the Execution Context gets created in two phases. So, even before code execution, memory is created. In the case of a variable declared with `var`, it is initialized as `undefined`, while in the case of a function declaration, the entire function code is placed in memory.

  Example:

```javascript
getName(); // Namaste JavaScript
console.log(x); // Uncaught ReferenceError: x is not defined
console.log(getName); // f getName() { ... }

function getName() {
  console.log("Namaste JavaScript");
}
```

- Now, let's observe a different example and try to understand the output.

```javascript
getName(); // Uncaught TypeError: getName is not a function

console.log(getName);

var getName = function () {
  console.log("Namaste JavaScript");
};

// The code won't execute further because the first line itself throws a TypeError.
```

  In this example, `getName` is treated as a variable because we are assigning a function to it. During the Memory Creation Phase, `getName` is initialized with `undefined`. So, when JavaScript tries to execute `getName()` before the assignment, it throws a `TypeError` because `undefined` is not a function.