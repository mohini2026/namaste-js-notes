# Block

- A block is defined by curly braces {}.
- A block is also known as a Compound Statement.
- A block is used to combine multiple JavaScript statements into one group.
- We group multiple statements together in a block so that we can use them in a place where JavaScript expects only one statement.

### Example:

```JS
{
    var a = 10;
    let b = 20;
    const c = 30;
}
```


If we want to write multiple statements inside an if condition, we use a block to group them together.

```js
if (true) {
    var a = 10;
    let b = 20;
    const c = 30;
}

```

# Block Scope
- Block scope means what all variables and functions we can access inside a block.
- To understand block scope, we declare three types of variables: var, let, and const.
```JS
{
    var a = 10;
    let b = 20;
    const c = 30;
}
```


When we put a debugger inside the block and run the code, we can observe:
- let and const are stored inside a separate memory space reserved for that block.
- var is stored inside the global scope.
- let and const are block-scoped.
Once JavaScript finishes executing the block, let and const are no longer accessible outside that block.
```js
{
    var a = 10;
    let b = 20;
    const c = 30;
}

console.log(a); // 10
console.log(b); // ReferenceError
console.log(c); // ReferenceError
```


Here, a is accessible outside the block, but b and c are not accessible.

# Shadowing in JavaScript
- If we have a variable outside a block and another variable with the same name inside the block, the inner variable shadows the outer variable.
- When we try to access that variable inside the block, the inner variable is accessed.
Example using var:
```js
var a = 100;

{
    var a = 10;
    console.log(a);
}

console.log(a);

```
<pre>
Output:
10
10
</pre>

Here, both variables are pointing to the same memory location because var is not block-scoped.

When we change the value of a inside the block, the value in the global memory is also changed.

# Shadowing with let

Now, let's use let instead of var.
```js
let b = 100;

{
    let b = 20;
    console.log(b);
}

console.log(b);
```

<pre>
Output:
20
100
</pre>


Here:
- The outer b belongs to the script scope.
- The inner b belongs to the block scope.
- Both variables have different memory spaces.
- The inner b shadows the outer b inside the block.
- Changing the inner variable does not change the outer variable.
The same behaviour applies to const also.

# Three Types of Scopes

While explaining shadowing, Akshay shows three different scopes:
1. **Global Scope**: Where var attaches to the global object.
2. **Script Scope**: Where the outer let and const variables are stored.
3. **Block Scope**: Where the let and const variables declared inside a block are stored.

# Shadowing in Functions

Shadowing is not only a concept of blocks. It behaves the same way inside functions also.

If we have variables with the same name in an outer scope and inside a function, the inner variable shadows the outer variable.
const a = 100;

```js
function x() {
    const a = 20;
    console.log(a);
}

x();
console.log(a);
```

<pre>
Output:
20
100
</pre>


# Illegal Shadowing

We can shadow a var variable using another var inside a block.

But if we try to shadow a let variable using var inside a block, JavaScript throws an error.

Example:
```js
let a = 20;

{
    var a = 30;
}
```


<pre>
Output:
SyntaxError: Identifier 'a' has already been declared
</pre>


This is known as Illegal Shadowing.

We cannot shadow a let variable using var.

However, we can shadow a let variable using another let.
```js
let a = 20;

{
    let a = 30;
}
```

This is perfectly valid.

# Why Does Illegal Shadowing Happen?
- When a variable shadows another variable, it should not cross the boundary of its scope.
- A let variable cannot be redeclared in the same scope.
- var is function-scoped, so its scope boundary is the function.
- If we put var inside a function, it stays within its function boundary.
Example:
```js
let a = 20;

function x() {
    var a = 30;
}
```


This is valid because the var variable is inside its own function scope and does not interfere with the outer let.

The same concept applies to const as well.

# Lexical Scope in Blocks

Block scope also follows lexical scope.

Lexical means one inside another.

Every block has its own lexical scope.

Example:
```js
const a = 100;

{
    const a = 200;

    {
        const a = 300;
        console.log(a);
    }
}
```

<pre>
Output:
300
</pre>


When we try to access a variable inside a function or block, JavaScript accesses the nearest variable available in its lexical scope.

If the variable is not available in the current scope, JavaScript goes to the outer scope to find it.

This follows the same lexical scope chain pattern explained in the previous video.

# Scope in Arrow Functions

Akshay also explains that whether we declare a function using the function keyword or an arrow function, the scope rules are exactly the same.
```js
function x() {
    const a = 10;
}
```


Arrow function:
```js
const x = () => {
    const a = 10;
};
```

Both follow the same scope rules.

There is no need to learn different scope rules for arrow functions and normal functions.
