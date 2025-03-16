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
  * `console`, `process`, `error`, `Buffer`

### `events`
* Need to require it to use it: `const events = require('events');`
* `EventEmitter` class: `const myEmitter = new events.EventEmitter()`
  * `.on()`: assigns a listener callback function to a named event
    * It takes the name of the event as a string and the listener callback function
    * Ex: `myEmitter.on('new user', newUserListener)
    * An event can have more than one listener added to it
  * `.emit()`: execute the named event 
    * It takes the name of the event as a string and the data to pass to the callback defined in `.on()`
    * Ex: `myEmitter.on('new user', newUserListener)
* Listener functions registered using the `.on()` method are called each time their specific event is ommitted
  * To only have it run once, use `.once()` instead: `myEmitter.once('new user', newUserListener)`
* **Handling errors**: errors can cause issues when they occur in an `EventEmitter`
  * If you don't have a listener registered to handle an `error` event, the process will exit and print a stack trace
  * Therefore, it is good coding practice to have a listener for an `error` event:
    * `myEmitter.on('error', handleError)`: handleError function will be called if an error occurs 

### `console`
* Examples:
  * ```js
    console.log('Hello World');
    console.warn('This is a warning!');
    console.error('This is an error');
    console.error(new Error('This is a different error'));
    ```
* `console.trace('output message')`: used to print a **stack trace**
* `console.table(<iterable>)`: outputs an iterable (JSON object, array, etc.) in a nice table format
* `console.time('timer name')`: starts a timer with a name that we pass to it as a string
* `console.timeEnd('timer name')`: stops the specified timer and outputs the time elapsed since it started
* Previously, we were using the **global** `console` for printing to the **console**. What if we wanted to output to a **file**?
  * For that, we can use the `Console` class:
    ```js
    const fs = require('fs');
    const { Console } = require('console');
    const output = fs.createWriteStream('./stdout.log');
    const errorOutput = fs.createWriteStream('./stderr.log');
    const logger = new Console({ stdout: output, stderr: errorOutput });
    logger.log('number:', 5);  // In stdout.log: number 5
    logger.error('error code:', 'code');
    ```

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

### `Buffer`
* Provides us with a class that stores an array of bytes that is used to represent binary data
* `Buffer` objects correspond to fixed-sized blocks of memory, which cannot be changed after they are created
* Different ways to allocate:
  * ```js
    const buf1 = Buffer.alloc(10);  // 10 is the length of the Buffer
    const buf2 = Buffer.alloc(10, 15);  // 15 is the value it fills with; defaults to 0 if not provided
    const buf3 = Buffer.allocUnsafe(10);  // unsafe (Buffer may or may not be empty), but faster
    const buf3.fill(1);  // fills the Buffer with the argument passed (1's)
    const buf2.write('abcdef');  // write a string to the Buffer; only writes the amount that will fit
    const buf4 = Buffer.from([265, 6.5, -255, '7']);  // creates a Buffer from the provided data
    const buf5 = Buffer.from('Hello world');  // can create from a string
    console.log(buf5.toString());  // convert back to string ('Hello world')
    ```

# Express
## Overview
* Express is a framework built on top of Node.js
* Express offers many benefits over Node.js
  * Reduces boilerplate code
  * Simplified routing
  * Built-in Middleware Support
  * Easy Route Management
  * Database Integration 

