# Undefined VS defined

## 1. What is Undefined?

- When we declare a variable using `var` but don't assign any value to it, JavaScript gives it a default value of `undefined`.
- It means the variable exists, but we haven't assigned any value to it yet.

Example:

```javascript
var a;

console.log(a); // undefined

a = 10;

console.log(a); // 10
```

Here, initially `a` has no value, so JavaScript gives it `undefined`. Later, we assign `10` to it.

## 2. What is Not Defined?

- When we try to access a variable that we have not declared, JavaScript throws an error.
- This error is called `ReferenceError`.

Example:

```javascript
console.log(b); // ReferenceError: b is not defined
```

Here, we haven't declared `b`, so JavaScript doesn't know about it.

## 3. Difference Between Undefined and Not Defined

- **Undefined:** The variable is declared, but no value is assigned to it.
- **Not Defined:** The variable has not been declared.

Example:

```javascript
var x;

console.log(x); // undefined

console.log(y); // ReferenceError: y is not defined
```

## 4. JavaScript is a Dynamically Typed Language

- In JavaScript, we don't need to specify the data type when declaring a variable.
- We can assign different types of values to the same variable.

Example:

```javascript
var a = 10;

a = "Hello";

a = true;

console.log(a); // true
```

Here, `a` stores a number first, then a string, and finally a boolean value.

# Summary

- JavaScript automatically assigns `undefined` to a declared variable if no value is given.
- `undefined` and `not defined` are different.
- Avoid manually assigning `undefined` just to indicate that a variable has no value.
- JavaScript allows the same variable to store different data types. JS is a **loosely typed / weakly typed language**.