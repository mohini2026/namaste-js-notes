# let & const in JavaScript, Temporal Dead Zone

## 1. Hoisting of let and const

Like `var`, `let` and `const` declarations are also hoisted in JavaScript. However, their behaviour during hoisting is different.

Consider this example:

```js
console.log(a);
console.log(b);

let a = 10;
var b = 20;
```

**Output:**

```text
ReferenceError: Cannot access 'a' before initialization
undefined
```

The first `console.log(a)` throws an error because `a` is declared using `let` and has not been initialized yet.

But `b` is declared using `var`, so it gets the value `undefined` during the memory creation phase.

**This shows that `let` and `const` are hoisted, but they do not behave exactly like `var`.**

## 2. Behind the Scenes of let and const

During the memory creation phase, JavaScript allocates memory for variables declared with `var`, `let`, and `const`.

- Variables declared with `var` are stored in the global memory space and are initialized with `undefined`.
- Variables declared with `let` and `const` are stored in a separate memory space called **Script**.
- They are not initialized with `undefined` like `var`.
- We cannot access them until they are initialized with a value.

This is why accessing a `let` or `const` variable before its initialization gives a ReferenceError.

## 3. Temporal Dead Zone (TDZ)

<blockquote>The time between when a `let` or `const` variable is created and when it is initialized with a value is called the **Temporal Dead Zone**.</blockquote>

Example:

```js
console.log(a); // ReferenceError

let a = 10;

console.log(a); // 10
```

Before the line `let a = 10` executes, variable `a` is in the Temporal Dead Zone.

Once JavaScript executes the initialization, the variable becomes accessible.

The same behaviour applies to variables declared with `const`.

## 4. ReferenceError

A ReferenceError occurs when JavaScript cannot access a variable because it is not available in the current scope.

For example:

```js
console.log(x);
```

If `x` has not been declared, JavaScript throws:

```text
ReferenceError: x is not defined
```

But if a variable is declared with `let` and accessed before initialization, JavaScript throws:

```text
ReferenceError: Cannot access 'a' before initialization
```

Both are ReferenceErrors, but the reasons are different.

## 5. Global Object and var, let & const

In a browser, variables declared globally using `var` become properties of the `window` object.

Variables declared using `let` and `const` do not become properties of the `window` object.

Example:

```js
var b = 15;
let a = 10;

console.log(window.b); // 15
console.log(window.a); // undefined
```

Here, `b` is available through the `window` object, but `a` is not.

## 6. Duplicate Declaration of let and const

JavaScript does not allow us to declare a variable with the same name more than once using `let` in the same scope.

Example:

```js
let a = 10;
let a = 100;
```

This gives a SyntaxError because `a` has already been declared.

The same issue occurs when we try to declare the same variable using `let` and `var` in the same scope.

```js
let a = 10;
var a = 100;
```

This also gives a SyntaxError.

## 7. Difference Between let and const

`let` allows us to declare a variable first and assign a value later.

Example:

```js
let a;
a = 10;

console.log(a); // 10
```

But `const` does not allow us to declare a variable without assigning a value.

Example:

```js
const b;
b = 10;
```

This gives a SyntaxError.

With `const`, we must declare and initialize the variable at the same time.

```js
const b = 10;
```

## 8. SyntaxError

A SyntaxError occurs when the code does not follow JavaScript's syntax rules.

For example:

```js
let a = 10;
let a = 100;
```

Here, the same variable is declared twice in the same scope.

JavaScript identifies this as a SyntaxError before executing the code.

## 9. TypeError

A TypeError occurs when we try to perform an operation that is not allowed.

For example, when we declare a variable using `const`, we cannot assign another value to it later.

```js
const a = 10;
a = 20;
```

This gives a TypeError because we are trying to reassign a `const` variable.

## 10. Difference Between ReferenceError, SyntaxError and TypeError

<blockquote>

**ReferenceError:** Occurs when we try to access a variable that cannot be found or accessed.

**SyntaxError:** Occurs when the code has invalid syntax. JavaScript does not allow the code to execute.

**TypeError:** Occurs when we perform an operation that is not allowed, such as reassigning a `const` variable.</blockquote>

## 11. Difference Between var, let and const

- `var` can be redeclared and reassigned.
- `let` cannot be redeclared in the same scope, but it can be reassigned.
- `const` cannot be redeclared or reassigned.
- All three declarations are hoisted.
- **`var` is initialized with `undefined`, whereas `let` and `const` cannot be accessed before initialization.**

## 12. How to Avoid Temporal Dead Zone

To avoid the Temporal Dead Zone, initialize variables before trying to access them.

Instead of accessing a variable before its declaration:

```js
console.log(a);
let a = 10;
```

Declare and initialize it before using it:

```js
let a = 10;
console.log(a);
```