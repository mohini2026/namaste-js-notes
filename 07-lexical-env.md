# Lexical Environment

## 1. What is Scope?

- Scope means where we can access a particular variable or function in our code.
- If a variable is declared inside a function, we can access it inside that function.
- If we try to access it outside that function, JavaScript will throw an error.

Example:

```javascript
var b = 10;

function a() {
  console.log(b);
}

a(); // 10
```

Here, `b` is declared outside the function, but we can still access it inside the function.

Now let's take another example:

```javascript
function a() {
  var b = 10;
  console.log(b); // 10
}

a();

console.log(b); // ReferenceError
```

Here, `b` is declared inside function `a()`, so it cannot be accessed outside that function.

## 2. What is Lexical Environment?

- Whenever an Execution Context is created, a Lexical Environment is also created.
- A Lexical Environment consists of two things:
  1. Local memory (variables and functions).
  2. Reference to the Lexical Environment of its parent.

In simple words, **Lexical Environment = Local Memory + Reference to Parent's Lexical Environment.**

## 3. What does Lexical mean?

- Lexical means where something is written or placed in the code.
- For example, if function `C` is written inside function `A`, then `C` is lexically inside `A`.
- Similarly, if function `A` is written in the global scope, then its lexical parent is the Global Scope.

Example:

```javascript
function a() {
  function c() {
    // Function c is lexically inside a
  }
}
```

Here, `a` is the lexical parent of `c`.

## 4. How does Lexical Environment work?

Let's understand with an example:

```javascript
function a() {
  var b = 10;

  function c() {
    console.log(b);
  }

  c();
}

a();
```

Output:

```text
10
```

When this code executes:

- First, the Global Execution Context is created.
- Then function `a()` is called, creating a new Execution Context.
- Inside `a()`, memory is allocated for variable `b` and function `c`.
- When `c()` is called, another Execution Context is created.
- Now, when JavaScript tries to access `b` inside `c()`, it first searches in the local memory of `c`.
- Since `b` is not available there, it moves to the Lexical Environment of its parent, which is function `a`.
- It finds `b = 10` there and prints `10`.

## 5. Reference to the Parent Lexical Environment

- Every Lexical Environment has a reference to its parent Lexical Environment.
- For function `c`, the parent is function `a`.
- For function `a`, the parent is the Global Scope.
- The Global Scope has no parent, so its outer reference points to `null`.

## 6. What happens if a variable is not found?

Let's understand with another example:

```javascript
function a() {
  function c() {
    console.log(b);
  }

  c();
}

a();
```

Output:

```text
ReferenceError: b is not defined
```

Why?

- JavaScript first searches for `b` inside the local memory of `c`.
- It doesn't find it, so it moves to the Lexical Environment of `a`.
- It still doesn't find `b`.
- Then it searches in the Global Lexical Environment.
- If the variable is not found there either, it reaches `null`.
- Since JavaScript cannot find `b` anywhere, it throws a ReferenceError.

## 7. What is Scope Chain?

- When JavaScript cannot find a variable in the current local memory, it searches in the parent Lexical Environment.
- If it doesn't find the variable there, it continues searching in the next parent environment.
- This process continues until the variable is found or the search reaches `null`.
- This chain of Lexical Environments is called the **Scope Chain**.

## 8. How to check Lexical Environment in the browser?

 <img src="./assets/images/lexical.png" width="400" height="300">
 
 <img src="./assets/images/lexical1.png" width="400" height="300">

## 9. Summary

- **Scope:** Where a variable or function can be accessed.
- **Lexical:** Where a function is written in the code.
- **Lexical Environment:** Local memory plus reference to the parent's Lexical Environment.
- **Scope Chain:** The chain of Lexical Environments that JavaScript searches when looking for a variable.
- The Global Lexical Environment has no parent, so its outer reference points to `null`.