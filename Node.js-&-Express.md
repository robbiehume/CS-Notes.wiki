# Node.js
## Overview 
* In Node.js, there is no window object because it operates outside the browser environment
* Instead, Node.js uses its own global object, `global`, to store globally accessible properties and functions
* While we can reference properties on the `global` object explicitly, in most cases, we can access global properties directly without needing the `global.` prefix

### Common global properties and functions
* The `setTimeout` function allows us to delay the execution of a function. This can be useful in asynchronous programming when we want to execute code after a certain amount of time
  * ```js
    setTimeout(() => {
      console.log("This message appears after a 1-second delay");
    }, 1000);
    ```
*The `setInterval` function is similar but repeatedly executes the function at specified intervals until stopped.
  * ```js
    const intervalId = setInterval(() => {
      console.log("This message repeats every second");
    }, 1000);

    clearInterval(intervalId);
    ```

## Modules


# Express
## Overview
* Express is a framework built on top of Node.js
* Express offers many benefits over Node.js
  * Reduces boilerplate code
  * Simplified routing
  * Built-in Middleware Support
  * Easy Route Management
  * Database Integration 

