Useful links
* [CSS Zen Garden](https://www.csszengarden.com/)
* [How CSS is structured](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps/How_CSS_is_structured)

## General Notes
* It's better to use a stylesheet than to do in-line styles (which should be avoided when possible)

### Overview: ([Mozilla getting started tutorial](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps/Getting_started))
* You need to add a dot (`.`) before class names, but not for HTML elements:
    ```
    .green {
      color: green;
    }
    p {
      color: green;
    }
    ```
* Can use an element and class combo (`.`) and assign multiple to the style (`,`):
    * ```
      li.special,
      span.special {
        color: orange;
        font-weight: bold;
      }
      ```
    * This means "target any `li` element that has a class of special"
* **Descendant combinator** (space): style based on location/hierarchy 
    * ```
      li em {
        color: purple;
      }
      ```
    * This selector will select any `<em>` element that is inside (a descendant of) an `<li>`
* **Next-sibling combinator** (+``): style based on the element that came before it at same hierarchy level 
    * ```
      h1 + p {
        font-size: 200%;
      }
      ```
    * This will style a paragraph when it comes directly after a heading at the same hierarchy level in the HTML
* **Styling based on state**:
    * Ex: change <a> tag for a link based on the status(unvisitied, visited, hover)
      ```
      a:link {
        color: pink;
      }
      a:visited {
        color: green;
      }
      a:hover {
        text-decoration: none;
      }
      ```
* **Combining selectors and combinators**:
    * It is worth noting that you can combine multiple selectors and combinators together. For example:
      ```
      /* selects any <span> that is inside a <p>, which is inside an <article>  */
      article p span { }
      /* selects any <p> that comes directly after a <ul>, which comes directly after an <h1>  */
      h1 + ul + p { }
      ```
* **Combining multiple types together**: 
    * ```
      body h1 + p .special {
        color: yellow;
        background-color: black;
        padding: 5px;
      }
      ```
    * This will style any element with a class of special, which is inside a `<p>`, which comes just after an `<h1>`, which is inside a `<body>`


### Selectors: [link1](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps/How_CSS_is_structured#selectors), [link2](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors)
**[Cascade, specifity, and inheritance](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Cascade_and_inheritance)**:  
* You may encounter scenarios where two selectors select the same HTML element
* CSS has two rules to control which selector is stronger in the event of a conflict: **cascade** and **specificity**
* **Cascade**: if two or more selectors are the same, then it will take the one that appears latest in the stylesheet
    * For example, with this stylesheet, the paragraph would be colored blue
      ```
      p { color: red; }
      p { color: blue; }
      ```
* **Specificity**: if there's a conflict between two selectors, then the higher specificity one is used
    * For example, a class selector is rated as being more specific than an element selector, so a paragraph with class of "special" will be red, not blue
      ```
      .special { color: red; }
      p { color: blue; }
      ```

### Functions: [link](https://developer.mozilla.org/en-US/docs/Learn/CSS/First_steps/How_CSS_is_structured#functions)
* While most values are relatively simple keywords or numeric values, there are some values that take the form of a function
**`calc()` function**: do simple math within CSS
* ```
  .box {
    width: calc(90% - 30px);
    background-color: green;
  }
  ```
**Transform functions**:
* Some functions are `rotate()`, `scale()`, `translate()`

### @rules:
* Pronounced "at-rules", they provide instruction for what CSS should perform or how it should behave
* A couple common ones are `@import` and `@media`

### Shorthands
* Some properties like `font`, `background`, `padding`, `border`, and `margin` are called **shorthand properties** 
* Example:
    ```
    padding: 10px 15px 15px 5px; 
        --- is equal to ---
    padding-top: 10px;
    padding-right: 15px;
    padding-bottom: 15px;
    padding-left: 5px;
    ```

## Doing specific things
* Replacing an image with the Kellum Method (may be outdated): [link](https://zeldman.com/2012/03/01/replacing-the-9999px-hack-new-image-replacement/)
    ```
    .hide-text {
    text-indent: 100%;
    white-space: nowrap;
    overflow: hidden;
    }
    ```