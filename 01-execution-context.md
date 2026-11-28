# Execution context
An Execution Context is an environment where JavaScript code is evaluated and executed.
 <br />
Everything happens inside the execution context. You can assume execution context like a big box which has two components:
### 1. Memory component / Variable environment 
- All variables & functions are stored as key value.
### 2. Code component / Thread of execution 
- This is places where code executes one line at a time.

<img src="./assets/images/executioncontext.png" width="400" height="300">

---------------------------------------------------------------------- 

### JS is synchronous single threaded language 
- JS can execute only one command at a time.
- It can execute one command at a time but in specific order.