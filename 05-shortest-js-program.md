# Shortest JS program

- An empty JavaScript file is considered the shortest JS program. Even when there is no code written, the JavaScript engine still performs some internal operations. It creates the Global Execution Context (GEC), which contains the Memory and Code Execution phases.

- JS engine creates something known as 'window'. It is an object, which is created in the global space. It contains lots of functions and variables. These functions and variables can be accessed from anywhere in the program. JS engine also creates a this keyword, which points to the window object at the global level. So, in summary, along with GEC, a global object (window) and a this variable are created.

- In different engines, the name of global object changes. Window in browsers, but in nodeJS it is called something else. At global level, this === window

- If we create any variable in the global scope, then the variables get attached to the global object.

```JS
var x = 10;
console.log(window.x); // 10
console.log(this.x); // 10
console.log(x); // 10
```

