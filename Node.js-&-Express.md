# Node.js
## Overview 
* In Node.js, there is no window object because it operates outside the browser environment
* Instead, Node.js uses its own global object, `global`, to store globally accessible properties and functions
* While we can reference properties on the `global` object explicitly, in most cases, we can access global properties directly without needing the `global.` prefix
* Node is often described as having event-driven architecture 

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
* Modules in `global` scope (don't need to call `require()`
  * `process`, `error`
### `events`
* Need to require it to use it: `const events = require('events');`
* `EventEmitter` class: `const myEmitter = new events.EventEmitter()`
  * `.on()`: assigns a listener callback function to a named event
    * It takes the name of the event as a string and the listener callback function
    * Ex: `myEmitter.on('new user', newUserListener)
  * `.emit()`: execute the named event 
    * It takes the name of the event as a string and the data to pass to the callback defined in `.on()`
    * Ex: `myEmitter.on('new user', newUserListener)

### `process`


### User input/output (`process`, `readline`)
* `process.argv`: array of command line arguments passed to the program
  * `argv[0]`: the path of the node executable (`process.execPath`)
  * `argv[1]`: the path of the JavaScript file that is being run
  * `argv[2], argv[3], ...`: the command line argument(s)
  * There are also packages, such as [yargs](http://yargs.js.org/docs/) that make parsing CLI arguments easier
* `process.stdin`: get input
  * `.stdin.on()`: retrieve input from the user
  * ```js
    process.stdin.on('data', (userInput) => {
      let input = userInput.toString()
      console.log(input)
    });
    ```
  * Here, we were able to use `.on()` because under the hood `process.stdin` is an instance of `EventEmitter`
  * When a user enters text into the terminal and hits enter, a `'data'` event will be fired and our anonymous listener callback will be invoked
  * The `userInput` we receive is an instance of the Node `Buffer` class ([link(https://nodejs.org/api/buffer.html#buffer_buffer)), so we convert it to a string before printing
* `process.stdout`: write input
  * `.stdout.write()`: write to the console
    * The `console.log()` method is a “thin wrapper” on the `process.stdout.write()` method
* `readline`: get input
  * The `readline` module needs an **interface** to work
    * It can be a file, or in the example below, the console
  * Ex:
    ```js
    const readline = require('readline');
    const rl = readline.createInterface({
      input: process.stdin,
      output: process.stdout
    });
    let query = 'What is your name?\n'
    rl.question(query, (answer) => {
      console.log(`Hello ${answer}!`);
      rl.close();
    });
    ```

### `error`
* The `error` module has all the standard JS errors Cush as EvalError, SyntaxError, RangeError, ReferenceError, TypeError, and URIError as well as the JavaScript Error class for creating new error instances
* Within our own code, we can generate errors and `throw` them, and, with synchronous code in Node, we can use error handling techniques such as `try...catch` statements
* Many asynchronous Node APIs use **error-first** callback functions—callback functions which have an **error as the first expected argument** and the **data as the second argument**
  * If no error was thrown, the first argument will be `undefined`
  * Ex:
    ```js
    const errorFirstCallback = (err, data)  => {
      if (err) {
         console.log(`There WAS an error: ${err}`);
      } else { // err was falsy  
        console.log(`There was NO error. Event data: ${data}`);
      }
    }
    ```
* Node uses error-first callbacks in many of its asynchronous APIs because traditional `try...catch` statements won't work for error thrown during asynchronous operations


# Express
## Overview
* Express is a framework built on top of Node.js
* Express offers many benefits over Node.js
  * Reduces boilerplate code
  * Simplified routing
  * Built-in Middleware Support
  * Easy Route Management
  * Database Integration 

