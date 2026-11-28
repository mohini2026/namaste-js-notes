# Functions and Variable Environments

```javascript
var x = 1;

a();
b(); // We are calling the functions before defining them. This will work properly, as seen in Hoisting.

console.log(x); // 1

function a() {
  var x = 10; // Local scope because of a separate Execution Context
  console.log(x); // 10
}

function b() {
  var x = 100;
  console.log(x); // 100
}
```

**Output:**

```text
10
100
1
```

## Code Flow in Terms of Execution Context

- The **Global Execution Context (GEC)** is created (the big box with Memory and Code subparts). The GEC is also pushed into the Call Stack.

- In the first phase of GEC (Memory Creation Phase), variable `x` is initialized with `undefined`, and functions `a` and `b` have their entire function code stored in memory.

<img src="./assets/images/GCS1.png" width="400" height="300">


- In the second phase of GEC (Code Execution Phase), when the code executes, `x = 1` is assigned to the global variable `x`. Then `a()` is called, so a new local Execution Context is created for function `a()`.

- For the local Execution Context of `a()`, a totally different variable `x` is created and initialized with `undefined` during Phase 1 (Memory Creation Phase). In Phase 2 (Code Execution Phase), it is assigned the value `10` and printed in the console.


<img src="./assets/images/GCS3.png" width="400" height="300">

  After printing, there are no more commands to execute inside `a()`. So, the local Execution Context of `a()` is removed from the Call Stack.


- The cursor goes back to the `b()` function call. The same steps are repeated.


  After printing another totally different `x` value (`100`) in the console, the local Execution Context of `b()` is removed from the Call Stack.


<img src="./assets/images/GCS4.png" width="400" height="300">


- Finally, when the global code execution is completed, the GEC is removed from the Call Stack. The program ends.