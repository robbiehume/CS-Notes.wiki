[JavaScript Colab Notes](https://colab.research.google.com/drive/1Cd26j1jZG0ft76WzmP4MrDYXpOvUjPii?usp=sharing)

## Related Wiki links
* [Vue](https://github.com/robbiehume/CS-Notes/wiki/Vue-Notes)
    * [Vue related packages (PrimeVue, Pinia, Axios)](https://github.com/robbiehume/CS-Notes/wiki/Vue-related-packages)
* [npm & Vite](https://github.com/robbiehume/CS-Notes/wiki/npm-&-vite-notes)


## Useful links
* [Different ways to loop through array in JS](https://stackoverflow.com/questions/3010840/loop-through-an-array-in-javascript)
* [JS vs jQuery vs Ajax](https://bsscommerce.com/blog/javascript-jquery-ajax-are-they-the-same-or-different/)
* [JavaScript Overview (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Language_overview)
* [Complete JavaScript handbook (free codecamp)](https://www.freecodecamp.org/news/the-complete-javascript-handbook-f26b2c71719c/)
* [Demystifying JS Promises and `async`/`await`](https://blog.greenroots.info/series/javascript-promises)

## Useful sites
* [StackBlitz](https://stackblitz.com/)
* [CodePen](https://codepen.io/pen/)

## Look into:
* Prototypes / classes: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes)
* OOP: [link](https://www.freecodecamp.org/news/how-javascript-implements-oop/)
* Promises: [Demystifying JS Promises and `async`/`await`](https://blog.greenroots.info/series/javascript-promises)
* Default / named imports and exports: [link](https://stackoverflow.com/questions/36795819/when-should-i-use-curly-braces-for-es6-import)

## General notes
* All numbers are stored as the `Number` type, which are represented as floating point numbers 
  * For example `1 === 1.0` is `true`

#### Semicolons (`;`)
* Semicolons are technically only needed before a line that starts with `[`, `(`, `/`, `+`, `-` or **IIFEs**

### `let` vs `var`: [link](https://stackoverflow.com/questions/762011/what-is-the-difference-between-let-and-var)
* In modern JS, **always use `let` over `var`**
* [Other link showing loop use case](https://dev.to/richardbray/why-the-var-and-let-keywords-shouldnt-be-used-interchangeably-3n07)
* The main difference is scoping rules. Variables declared by `var` keyword are scoped to the immediate function body (hence the function scope) while `let` variables are scoped to the immediate enclosing block denoted by `{ }` (hence the block scope) 

### CommonJS (`require()`) vs ES Modules (`import`)

## Syntax Notes
* `||` and `??` operator in variable definition: [link](https://stackoverflow.com/questions/61480993/when-should-i-use-nullish-coalescing-vs-logical-or); [link2](https://stackoverflow.com/questions/2802055/what-does-the-construct-x-x-y-mean)
    * `||` (logical OR): 
        * Returns the **first truthy value**
        * If the left-hand side is falsy (like `0`, `''`, `false`, `null`, or `undefined`), it returns the right-hand side
        * Ex: `const value = '' || 'default'` // Since '' is falsy, it outputs 'default'
    * `??` (nullish coalescing):
        * Returns the **first non-null / undefined** value
        * Only `null` and `undefined` trigger the fallback to the right-hand side
        * Ex: `const value = '' ?? 'default'`  // Since '' is neither null or undefined, it outputs '', even though it's falsy
    * `&&`:
    * The main difference is that `||` will treat all falsy values as if they need the fallback, whereas `??` only applies the fallback if the value is `null` or `undefined`; it is more restrictive 
* Ternary operator: `(test condition) ? expression1 : expression2;`


## Data types
* Primitive data types: `Number`, `String`, `Boolean`, `null`, `undefined`
* Non-primitive (reference) data types: `Object`, `Array`, `Function`
* Get data type: `typeof <var name or value>` (e.g. `typeof 42`)

## Data type conversions

### Converting to a String
* ```js
  String(42);        // "42"
  (42).toString();   // "42"
  true.toString();   // "true"
  ```

### Converting to a Number
* ✅ Explicit Conversion (Recommended)
  ```js
  Number("42");       // 42
  parseInt("42");     // 42 (Removes decimals)
  parseFloat("42.5"); // 42.5
  ```
* ⚠ Watch out for invalid conversions
  ```js
  Number("hello");  // NaN
  parseInt("42px"); // 42 (Stops at first non-number character)
  ```

### Converting to a String
* ```js
  Boolean(0);        // false
  Boolean(1);        // true
  Boolean("");       // false
  Boolean("hello");  // true
  ```

### Converting an Object to a String or JSON
* ```js
  // convert to String
  JSON.stringify({ name: "Alice" }); // '{"name":"Alice"}'

  // convert from JSON to Object
  JSON.parse('{"name":"Alice"}');    // { name: "Alice" }
  ```

### Converting an Array to a String or Number
* ```js
  // convert to String
  [1, 2, 3].toString();  // "1,2,3"
  [1, 2, 3].join('-');   // "1-2-3"

  // convert to Number (caution with Implicit Conversion)
  [10] * 2;      // 20 (Array coerced to number)
  [10, 20] * 2;  // NaN (Multiple elements cause failure)
  ```

## Strings
* **NOTE**: strings cannot be modified directly, but they can be reassigned with a whole new value
* String literal to embed variables: `` let msg = `Hi ${name}, it's ${time} o'clock!` ``
* Access a character: `str[index]` or `str.charAt(index)`
  * Difference is what happens when you access a non-existing string index:
    * With `[]` you get an `undefined`
    * With `charAt()` you get an empty string
* Just like with arrays, you can loop through strings:
  * `for` loop or `for...of` loop
  * Ex:
    ```js
    for (let char of strName) {
      console.log(char);
    }
    ```
### String methods
* `.slice()`:
  * `strName.slice(startIndex, stopIndex)`: get slice from start to stop index
    * `startIndex` is inclusive, `stopIndex` is exclusive, just like python 
    * Ex: `'hi there'.slice(0, 2)` → `'hi'`
  * `strName.slice(startIndex)`: get slice from start index to the end
    * `startIndex` can be positive (count from beginning) or negative (count from the end)
    * Ex: `'hello'.slice(3)` → `'lo'`; `'hello'.slice(-2)` → `'lo'`
  * It doesn't modify the original, but returns a new one
* `.concat()`: works similar to `+`
  * It can take any number of arguments
  * Ex: `firstName.concat(lastName)`
* `.toUpperCase()`: change all letters to up percase
* `.toLowerCase()`: change all letters to lowercase
* `.trim()`: remove unwanted spaces from both ends of the string
  * Ex: `'   hello  '.trim()` →  `'hello'`
* `.replace()`: replace a substring with another
  * Ex: `'hello there'.replace('hello', 'hi')` → `'hi there'`
  * **NOTE**: the `replace()` method only changes the first occurrence, use `replaceAll()` to change all
* `.split()`: divide a string into an array of substrings based on a specified separator


## JavaScript Objects and JSON
### Comparison table
  * | Feature               | JavaScript Object                           | JSON                |
    |----------------------|---------------------------------|----------------------------------|
    | Quotes around keys  | **Optional** (except special cases) | **Mandatory** (must use `"` only) |
    | Data type flexibility | Can store functions, `undefined` | Only supports strings, numbers, `null`, arrays, and objects |
    | Execution            | Can contain executable code      | Pure data format, no code execution |
    | Comments allowed?    | ✅ Yes                           | ❌ No (JSON does not support comments) |
### Functions:
* **Convert JSON string to object**: `JSON.parse('{ "name": "John", "age": 22 }')`  →  `{ name: "John", age: 22 }`
* **Convert object to JSON string**: `JSON.stringify({ name: "John", age: 22 })`  →  `{"name": "John", "age": 22}`
### JavaScript Objects
* Can **access values with `.`**: `objectName.keyName`
  * Can also do **brackets (`[]`)**: `objectName['keyName']`
  * When the key is a variable, it's best to use brackets: `objectName[keyVar]`
* Can do **both** `.` and `[]` notations for **setting/updating** values as well:
  * `objectName.keyName = value` or `objectName['keyName'] = value`
* **Same for deleting**: `delete objectName.keyName` or `delete objectName['keyName']`
* **Get all keys from an object**: `Object.keys(objectName)`  // returns an array
* **Get all values from an object**: `Object.values(objectName)`  // returns an array
* **Get all key-value pairs from an object**: `entries(objectName)`  // returns an array of arrays (key is first element, value is second)
* **Get length (# of keys) of an object**: `Object.keys(objectName).length`
  * Objects don’t have a `.length`, need to get length of keys array
* Objects can also have methods:
  * ```js
    const book = {
        title: 'The Hobbit',
        author: 'J.R.R. Tolkien',
        year: 1937,
        genres: ['Fantasy', 'Adventure', 'Classic']

        displayInfo: function () {
            console.log(this.title + ' by ' + this.author);
        }
    };
    book.displayInfo();   // 'The Hobbit by J.R.R. Tolkien'
    ```
* Can do something similar to python `.get()` 
  ```js
  const d = { a: 1, b: 2 };
  const val = d['c'] ?? 'default_val`;  // outputs: 'default_val'
  ```

## Arrays & array methods
* **Add element to end of array**: `arr.push(val)`
* **Remove element from end of array**: `arr.pop(val)`
* **Check if a value is in an array**: `arr.includes(val)`
* **Flatten multi-dimensional array**: `[].concat(...arr)`
* **Looping through array**: [link (forEach, for(i in arr), for(x of arr), etc.)](https://www.freecodecamp.org/news/how-to-loop-through-an-array-in-javascript-js-iterate-tutorial/)
* [`.filter()` / `.map()` / `.reduce()`](https://medium.com/poka-techblog/simplify-your-javascript-use-map-reduce-and-filter-bd02c593cc2d)
  * ```js
    const numbers = [1, 2, 3, 4];
    const evenNumbers = numbers.filter(num => num % 2 === 0);  // [2,4]
    const doubled = numbers.map(num => num * 2);  // [2, 4, 6, 8]
    const sum = numbers.reduce((acc, num) => acc + num, 0);  // 10
    ```
  * Can also use `reduce()` to find an object in the array with a certain value criteria 
    * Ex. find the oldest person object: `people.reduce((max, person) => person.age > max.age ? person : max)`
* JavaScript doesn't have a built-in `sum()` function, but it can be accomplished with `.reduce()`:
  * ```js
    const numbers = [1, 2, 3];
    const sum = numbers.reduce((acc, num) => acc + num, 0);  // 1 + 2 + 3 = 6
    ```
* `.forEach()`: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)
* `.some()` / `.every()` / `.find()`: [link](https://medium.com/poka-techblog/simplify-your-javascript-use-some-and-find-f9fb9826ddfd)
    * `some()` / `every()` is equivalent to `any()` / `all()` in Python
      * `some()`: `const containsPositive = numbers.some(num => num > 0)`  // true for numbers = [-1,2,3], false for [-1,-2]
      * `every()`: `const containsAllPositive = numbers.every(num => num > 0)`  // true for numbers = [1,2,3], false for [-1,2,3]
    * `find()` is the same syntax as `some()` / `every()`, except instead of a boolean it returns the object 
      * Ex: `firstPositiveNumber = numbers.find(num => num > 0)`  // 1 for [1,2,3]

### `.map()`, `.filter()`, `.reduce()`
* `.map()`: `arrayName.map(<function>)`
  * Transforms each element in an array (e.g., increasing every item price by $20)
  * It doesn't modify the original array in-place and instead returns a new, modified array
  * It's a cleaner and more efficient than doing a for loop through every element
  * It's called on the array and takes in a function (pre-defined or arrow function)
  * Ex: apply $20 discount to all prices 
    ```js
    const prices = [200, 300, 400];
    const discountedPrices = prices.map(p => p - 20)
    ```
* `.filter()`: `arrayName.filter(<function>)`
  * Selects only the elements that pass a certain condition (e.g., keeping only item prices greater than $250)
  * Like `.map()`, it creates and returns a new array
  * Ex: find even numbers
    ```js
    const numbers = [1, 4, 7, 10, 9, 2];
    const filteredNumbers = numbers.filter(n => n % 2 == 0)   // [4, 10, 2]
    ```
* `.reduce()`: `arrayName.reduce(<function>, initialValue)`
  * Processes the entire array to produce a single value (e.g., calculating the total price of all items)
  * Ex: get product of integer array
    ```js
    const numbers = [1, 2, 3, 4, 5];
    const total = numbers.reduce((acc, price) => acc * price, 1)   // 120
    ```

## For loops
### Python `for...in` comparison
* | **Python `for i in x`**          | **JavaScript Equivalent**              |
  |----------------------------------|--------------------------------------|
  | `for i in x:`                    | ✅ `for (const i of x) {}`           |
  | `for i in range(len(x)):`        | ✅ `for (let i = 0; i < x.length; i++) {}` |
  | `for i, v in enumerate(x):`      | ✅ `x.forEach((v, i) => console.log(i, v))` |

### Basic `for` loop:
* ```js
  for (let i = 0; i < 10; i++) {
    console.log(i);
  }
  ```

### `for...of` (closest equivalent to Python `for...in`; preferred for Iterables):
* ```js
  const x = [10, 20, 30];
  for (const i of x) {
    console.log(i);
  }
  ```
* Works on arrays, strings, Maps, Sets, and other iterables
* **Best choice for iterating over values**

### `for...in` (loops over Object keys, not array elements)
* ```js
  for (const i in x) {   // can do let instead of const
    console.log(x[i]); // Access value using index
  }
  ```
* Iterates over **keys** (indexes for arrays, property names for objects)

### `.forEach()` (functional approach):
* ```js
  x.forEach(i => console.log(i));
  ```
* Uses a `callback function` to iterate over elements
* **Good for clean, functional-style loops**

## `while` loops
* Normal `while` loop
  ```js
  while (x < 10) {
    i -= 1
  }
  ```
* `do...while` loop
  ```js
  do {
    // statement(s)
  } while (boolean_expression);
  ```

## Error handling
### Syntax vs Runtime errors
* Syntax errors can't be handled
  * The only way to fix a syntax error is to correct the mistake before running the program
* Runtime errors (exceptions) can be handled
  * You can prevent your program from crashing when a runtime error occurs by using error-handling techniques, which allow the program to continue running despite the error

### `try...catch` block
* Ex: 
  ```js
  try {
    // Code that might cause an exception
  } catch (error) {
    // Code to handle the exception
  } finally {
    // Code that always runs
  }
  ```
* The `error` variable (commonly named `error` or `err`) holds an object with details about the exception
  * This helps with diagnosing and handling issues effectively
* The error object typically has these properties:
  * `name`: Specifies the type of exception that occurred.
  * `message`: Provides a description of what went wrong, offering helpful context about the issue.
* **Note**: When an exception is encountered inside the `try` block, the program immediately exits the `try` block and jumps to the `catch` block
  * This means any code after the exception-causing code in the `try` block does not execute
* The `finally` block always runs, regardless of whether an exception occurs
* **Note**: you must use either the `catch` or `finally` statement after a `try` block

### `throw` statement
* The `throw` statement allows you to generate a custom error that crashes the program
  * It helps you detect an error before it happens, so you an customize the error 
* You can use `throw` with or without `try...catch`
* Throwing a custom error looks like: `throw new Error('custom error message')`
* Ex: 
  ```js
    const numerator = 5;
    const denominator = 0;
    try {
        if (denominator === 0) {  // Check if denominator is 0
            throw new Error("Cannot divide by zero");  // Generate error
        }
        console.log(numerator / denominator);
    } catch (error) {
        console.log(`Error caught: ${error.message}`);
    }
  ```

## Asynchronous 
### Overview
* [Demystifying JS Promises and `async`/`await`](https://blog.greenroots.info/series/javascript-promises)
* [Synchronous vs Asynchronous JavaScript – Call Stack, Promises, and More](https://www.freecodecamp.org/news/synchronous-vs-asynchronous-in-javascript/)
* JavaScript is synchronous by default, but it is possible to asynchronous tasks 
* We can classify most asynchronous JavaScript operations with two primary triggers:
    1. **Browser API/Web API** events or functions: these include methods like `setTimeout`, or event handlers like click, mouse over, scroll, and many more
    2. **Promises**: unique JavaScript object that allows us to perform asynchronous operations
* Browser APIs like `setTimeout` and event handlers rely on `callback` functions. A callback function executes when an asynchronous operation completes
* The **event loop** manages the call stack and receives browser APIs / callback function calls 
* There is also a special `callback queue` / `task queue` that holds tasks to run once the call stack is empty
* For promises, the JavaScript engine doesn't use the `callback queue`; it uses another special queue called the `job queue`
* Items in the `job queue` are given priority over the `callback queue` items
* Order of precedence (first to last): call stack, promises, browser APIs (async callbacks)
* <img src="https://www.freecodecamp.org/news/content/images/2021/09/fourth-flow.gif" width="400">

### Built-in asynchronous functions
* `setTimeout()`: run a function after a specific delay
  * `setTimeout(function, milliseconds)`
* `setInterval()`: run a function repeatedly on an interval
  * `setInterval(function, milliseconds)`
* `clearInterval()`: stop the execution of a running interval
  * ```js
    let intervalID = setInterval(function() {
      console.log('This message repeats every 3 seconds.');
    }, 3000); // 3000 milliseconds = 3 seconds
    setTimeout(() => {
      clearInterval(intervalID);
    }, 10000);
    ```
* `fetch()`

### Callbacks
* A callback is a function passed into another function as an argument. It is executed after some operation has been completed
* Ex: 
    ```js
    function readFile(callback) {
        setTimeout(() => {
            console.log("Reading file...");
            const fileContent = "Hello, this is the file content!";
            callback(fileContent);
        }, 1000);
    }

    function processFileContent(content) {
        console.log("Processing file content to uppercase:");
        console.log(content.toUpperCase());
    }

    // Reading file and then processing its content
    readFile(processFileContent);
    ```
* **Callback Hell**
  * Callbacks are simple when it's a small amount, but when it's a large number it creates ugly nesting
  * The modern solution is to use **Promises** instead 

### Promises
* [Guide to JS promises (free code camp)](https://www.freecodecamp.org/news/guide-to-javascript-promises/)
* In JavaScript, promises are special objects that help you perform asynchronous operations
* You can create a promise using the `Promise` constructor, which takes an `executor` function 
* In the executor function, you define what you want to do when a promise returns successfully or when it throws an error
    * You can do that by calling the `resolve` and `reject` methods, respectively
* Example: `const promise = new Promise((resolve, reject) => resolve('I am a resolved promise'))`
* After the promise is executed, we can handle the result using the `.then()` method and any errors with the `.catch()` method
    * `promise.then(result => console.log(result))`
* For promises, the JavaScript engine doesn't use the same `callback queue` we have seen earlier for browser APIs. It uses another special queue called the `job queue`
* Can chain `.then()` where it will pass the return value onto the next
  * Ex: 
    ```js
    fetch(url)
      .then(response => response.json())
      .then(data => console.log(data));
    ```

### Job Queue
* Every time a promise occurs in the code, the executor function gets into the job queue
* The event loop works, as usual, to look into the queues but gives priority to the `job queue` items over the `callback queue` items when the stack is free
* The item in the callback queue is called a `macro task`, whereas the item in the job queue is called a `micro task`


### await
* **`await`** is usually used to unwrap promises by passing a [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) as the expression
* Using `await` pauses the execution of its surrounding `async` function until the promise is settled (that is, fulfilled or rejected)

## jQuery
* [jQuery Examples](https://www.w3schools.com/jquery/jquery_examples.asp)
* The standalone $ stands for jQuery. Ex: `$.each()` is equivalent to `jQuery.each()`
    * Side note: `$.each()` is not the same as `$(selector).each()`; [source](https://api.jquery.com/jquery.each/)
* There is also the $() method used to get HTML elements
    * `$("p")` : get all \<p\> elements
    * `$("#test")` : get all elements with id="test"
    * `$(".test")` : get all elements with class="test"
    * `$(this)` : get the current HTML element 

## Angular vs React vs Vue
* [Comparison link](https://www.codeinwp.com/blog/angular-vs-vue-vs-react/)


## `this` Keyword
* **Understanding `this` is crucial for working with object methods, event handlers, and callbacks in JavaScript**
  * The `bind` method can be used to ensure `this` has the correct context
* The value of `this` is determined by how a function is called, not where it is defined (except for arrow functions)
  * For arrow functions, the value of `this` is determined by where it's defined
  * Example:
    * ```js
      const user = {
        name: 'Alice',
        greet() { console.log(`Hello, ${this.name}`); }
      };

      user.greet();   // "Hello, Alice"
      const greet = user.greet;
      greet();   // "Hello, undefined" (or "Hello, window.name" in non-strict mode)
      ```
* You can explicitly bind `this` using `bind`, `call`, or `apply`
  * ```js
    const greet = user.greet.bind(user);
    greet();   // "Hello, Alice"
    ```
* `this` in different contexts:
  * In the **global execution context** (outside of any function), this refers to the global object
  * When a method is called as a **property of an object**, this refers to the object itself
  * In **event handlers**, this typically refers to the element that fired the event, but in modern JavaScript frameworks, this behavior can be customized
* Deciding how you want use `this` depends on which type you use
  * **Traditional function**: the value of `this` depends on how the function is called
    * ```js
      function Person() {
        this.age = 0;
        setInterval(function() {
            this.age++; // `this` refers to the global object, not the `Person` instance
            console.log(this.age);
        }, 1000);
      }

      const p = new Person(); // `this` inside setInterval does not refer to `p`
      ```
  * **Arrow function**: the value of this is inherited from the outer scope (lexical binding)
    * ```js
      function Person() {
        this.age = 0;
        setInterval(() => {
            this.age++; // `this` refers to the instance of `Person`
            console.log(this.age);
        }, 1000);
      }

      const p = new Person(); // `this` inside the arrow function refers to `p`
      ```

## Function Definitions 
### Anonymous functions
* An anonymous function is simply a function without a name
* They're often used in places where a function is passed as an argument to another function, such as callbacks, event handler, or function expressions
* Example:
  * ```js
    setTimeout(function() {
      console.log('This is an anonymous function');
    }, 1000);
    ```
### Comparison table
*
  | Feature                    |        **Function Declaration**        |        **Function Expression**        |        **Arrow Function**        |
  |----------------------------|:--------------------------------------:|:-------------------------------------:|:--------------------------------:|
  | **Syntax**                  | `function name() {}`                   | `const name = function() {}`          | `const name = () => {}`          |
  | **Hoisting**                | Yes (can be called before defined)      | No (must be defined before use)       | No (must be defined before use)  |
  | **`this` Binding**          | Has its own `this`                     | Has its own `this`                    | Inherits `this` from the surrounding scope |
  | **Anonymous**               | No (must have a name)                  | Can be anonymous or named             | Always anonymous                 |
  | **`arguments` object**      | Yes                                    | Yes                                  | No (use rest parameters `...args` instead) |
  | **Pros**                    |       Clear, named functions, hoisted   |       More flexible (anonymous/named), context-aware | Concise syntax, easy handling of `this`, good for callbacks |
  | **Cons**                    |       Verbose for simple functions, `this` can be confusing | Not hoisted, `this` binding can be tricky | Lack of own `this` and `arguments`, less readable for complex logic |
  | **Use Cases**               | Named functions, reusable logic        | Callback functions, passing functions around | Short callbacks, avoiding `this` issues |

### Function declaration:
* The most common way to define a function; uses the `function` keyword
* **Hoisting**: function declarations are hoisted to the top of their scope. This means you can call the function before it is defined in the code
* When to use function declarations:
    * **Top-level functions**: when you need functions that should be available throughout a scope (e.g., utility functions)
    * **Consistency**: function declarations are straightforward and consistent, making your code easier to read and understand

### Function expression:
* Involves creating a function and assigning it to a variable. It can be anonymous or named
* Example
  * ```js
    // Anonymous function expression; for named, there would be a space and a function name after the function keyword
    const greet = function(name) {
      return `Hello, ${name}!`;
    };
    ```
* **Hoisting**: func. expressions are not hoisted like func. declarations. The variable that holds the function is hoisted, but its value (the function itself) is not. This means you cannot call the function before it is defined
* When to use functional expression:
    * **Callbacks**: function expressions are often used as arguments in higher-order functions like `setTimeout`, `map`, `filter`, etc.
    * **Closures**: when you need a function that retains access to its surrounding (lexical) scope
    * **Conditional definitions**: if you need to define a function based on certain conditions
    * **IIFE**: Function expressions are commonly used in Immediately Invoked Function Expressions (IIFE), which execute immediately after they are defined:
        * ```js
          (function() {
            console.log('This function runs immediately!');
          })();
          ```

### Arrow function 
* Gets access to `...args` object, which is a syntax that allows you to represent an indefinite number of arguments as an array, similar to `*args` unpacking in python 
* **Note**: it's considered good practice to use `const` over `let` for declaring arrow functions so that once an arrow function is defined, it can't be reassigned

### `arguments` vs `...args` (rest parameters)
* When to use which:
  * Use `...args`: always prefer `...args` in modern JavaScript because it’s more flexible and works seamlessly with arrays and arrow functions.
  * Use `arguments`: only in legacy codebases where ES6 features aren’t available, or for specific reasons like accessing arguments in a non-rest-parameter function.
#### `arguments` object
* 
  ```js
  function showArguments() {
    console.log(arguments);
  }
  showArguments(1, 2, 3); // Outputs: { 0: 1, 1: 2, 2: 3 }
  ```

#### Rest parameters (`...args` ): **preferred / modern way**
* Similar to `*args` unpacking in python, but in JS it's an array instead of tuple 
*
  ```js
  function showArguments(...args) {
    console.log(args);
  }
  showArguments(1, 2, 3); // Outputs: [1, 2, 3]
  ```


## Misc.

### Data Manipulation: Destructuring, Spread, and Rest
* **Destructuring**: allows you to unpack values from arrays or properties from objects into distinct variables 
    * ```js
      const person = { name: 'John', age: 30, city: 'Nashville', job: 'Developer' };
      const { name, age } = person;   // name = 'John'; age = 30
      const { name, age, ...otherInfo } = person;   // name = 'John'; age = 30; otherInfo = {city: 'Nashville', job: 'Developer'}

      const fruits = ['apple', 'banana', 'kiwi'];
      let [fruit1, fruit2, fruit3] = fruits;   // fruit1 = 'apple', fruit2 = 'banana', fruit3 = 'kiwi'
      ```
* **Spread Operator** (`...`): equivalent to Python unpacking
  * **Purpose**: expands (spreads) the elements of an array, object, or iterable into individual elements
  * **Used in**: array/object creation, function arguments, or combining structures
    * Also useful for creating a shallow copy of an array: `[...arr]` 
      * This will create a **new array** with the **same primitive values** as `arr
      * But if the array contains **objects** or **nested arrays**, the inner values are still **references**, not copies
  * ```js
    const nums = [1, 2, 3];
    const [first, ...last] = nums;   // first = 1; last = [2, 3]
    const newNums = [...nums, 4, 5]   // spreads elements of 'nums' into a new array; outputs [1,2,3,4,5]
    const sum = (a, b, c) => a + b + c;
    sum(...nums)  // can also be passed as function arguments; outputs 6
    ```
* **Rest Parameters** (`...`): equivalent to Python `*args` packing
  * **Purpose**: gathers (collects) multiple arguments into a single array
  * **Used in**: function parameter lists to handle an indefinite number of arguments
  * ```js
    function sumAll(...numbers) {
      return numbers.reduce((acc, num) => acc + num, 0);
    }
    console.log(sumAll(1, 2, 3, 4)); // Outputs: 10
    ```
* **Key differences**:
  * **Spread**: expands elements or values out of an iterable (e.g., array → individual items)
  * **Rest**: collects multiple elements or values into a single array (e.g., multiple arguments → array)
  * They are similar to how `*args` is handled in Python for (un)packing depending on if it's in the function definition or call

### JavaScript Modules: `import` and `export`
* Modules allow you to split your code into reusable pieces
  * ```js
    // utils.js
    export function add(a, b) {
      return a + b;
    }

    // main.js
    import { add } from './utils';
    console.log(add(2, 3)); // 5
    ```
#### Default and Named Exports
* **Named Exports**: You can export multiple values from a module
  * ```js
    export const name = 'Alice';
    export function greet() {
      console.log('Hello!');
    }
    ```
* **Default Exports**: Each module can have one default export, which can be imported without curly braces
  * ```js
    export default function() {
      console.log('Default Export');
    }
    ```

### localStorage
* Can use localStorage to persist data in the browser. Useful instead of cookies because they last longer 

### Optional chaining (`?.`) 
* Allows you to safely access deeply nested properties of an object without having to check each level for null or undefined
* Works on multiple types: `obj?.property`; `obj?.[expression]`; `obj?.method()`
* Example: 
  * ```js
    let user = {};
    console.log(user.profile.name);    // throws an error: Cannot read property 'name' of undefined
    console.log(user.profile?.name);   // returns undefined, no error
    ```

## Specific scenarios
* **Get difference between two arrays**: [link](https://dev.to/oaraujocesar/how-to-get-the-difference-between-two-arrays-1hhc)
* **Slice an array**: `arr.slice(start_index, end_index)`; ex: arr.slice(0,3); The last index is **non-inclusive**
* **Find certain values of an array**: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* **Sleep function**:
    ```js
    function sleep(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    }
    sleep(1000).then(() => console.log('sleep'))
    ```
* **Set value after specific time interval**: `setTimeout(() => {button.textContent = 'temp value'}, 1000);
* **Adding clear button for input field**: [link](https://stackoverflow.com/questions/6258521/clear-icon-inside-input-text); [link2](https://stackoverflow.com/questions/917610/put-icon-inside-input-element-in-a-form)
    * Example in this repo: (link)[https://github.com/robbiehume/CS-Notes/blob/main/javascript/clearable_input.vue)
* **Keep footer where it belongs**: [link](https://www.freecodecamp.org/news/how-to-keep-your-footer-where-it-belongs-59c6aa05c59c/)
* **Get certain key value from list of JSON objects**: `cats.map((c) => c.name)` // get a list of all the names of cats 
* **Access key as variable**: `obj[var_name]`
* **Get browser to navigate to a URL**: [link](https://stackoverflow.com/questions/1226714/how-to-get-the-browser-to-navigate-to-url-in-javascript)
* **Set element to same with as another element**: [link](https://stackoverflow.com/questions/35070308/how-to-set-width-of-div-to-another-divs-width)
* **Check if a variable is equal to one of 2 or more possible values**: `['val1', 'val2', 'val3'].inlcudes(var_name)`