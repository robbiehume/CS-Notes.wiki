[JavaScript Colab Notes](https://colab.research.google.com/drive/1Cd26j1jZG0ft76WzmP4MrDYXpOvUjPii?usp=sharing)

## Useful links
* [Different ways to loop through array in JS](https://stackoverflow.com/questions/3010840/loop-through-an-array-in-javascript)
* [JS vs jQuery vs Ajax](https://bsscommerce.com/blog/javascript-jquery-ajax-are-they-the-same-or-different/)
* [JavaScript Overview (MDN)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Language_overview)
* [Complete JavaScript handbook (free codecamp)](https://www.freecodecamp.org/news/the-complete-javascript-handbook-f26b2c71719c/)

## Look into:
* Prototypes / classes: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_classes)
* Promises
* `let` vs `var`

## Asynchronous 
* [Synchronous vs Asynchronous JavaScript – Call Stack, Promises, and More](https://www.freecodecamp.org/news/synchronous-vs-asynchronous-in-javascript/)
* JavaScript is synchronous by default, but it is possible to asynchronous tasks 
* We can classify most asynchronous JavaScript operations with two primary triggers:
    1. Browser API/Web API events or functions: these include methods like `setTimeout`, or event handlers like click, mouse over, scroll, and many more
    2. Promises: unique JavaScript object that allows us to perform asynchronous operations
* Browser APIs like `setTimeout` and event handlers rely on `callback` functions. A callback function executes when an asynchronous operation completes
* The **event loop** manages the call stack and receives browser APIs / callback function calls 
* There is also a special callback queue / task queue that holds tasks to run once the call stack is empty

### Async / await / promises
#### Promises
* [Guide to JS promises (free code camp)](https://www.freecodecamp.org/news/guide-to-javascript-promises/)
* 

#### await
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


## Syntax Notes
* `||` operator in variable definition: [link](https://stackoverflow.com/questions/2802055/what-does-the-construct-x-x-y-mean)
    * Ex. `z = x || y`: z will be set to x if x is 'truthy', otherwise it will be set to the value of y

## Specific scenarios
* **Get difference between two arrays**: [link](https://dev.to/oaraujocesar/how-to-get-the-difference-between-two-arrays-1hhc)
* **Slice an array**: `arr.slice(start_index, end_index)`; ex: arr.slice(0,3); The last index is **non-inclusive**
* **Find certain values of an array**: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* **Sleep function**:
    ```javascript
    function sleep(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    }
    ```

## Arrays & array methods
* `.every()`: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/every)
* `.forEach()`: [link](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach)

