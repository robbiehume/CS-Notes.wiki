Links:
* [Free TypeScript book pdf](https://books.goalkicker.com/TypeScriptBook2/)
* [TypeScript Tutorial](https://www.typescripttutorial.net/)

## Overview
Compiling / running:
* `tsc`: used to compile .ts file to a .js file
* `ts-node`: used to run TypeScript code for backend


## General Notes

### Defining an interface
* ```ts
  interface Product{
    id: number,
    name: string,
    price: number
  };
  ```

### Function parameter type adherence 
* ```
  const showProduct = (name: string, price:number)  => {
    console.log(`The product ${name} costs $${price}.`);
  };
  ```

### Types
* In TypeScript (TS), a type is a convenient way to refer to the different **properties** and **functions** that a **value** has
* A value is anything that you can assign to a variable e.g., a number, string, array, object, function, etc.
* **Primitive types** in JS/TS: string, number, boolean, null, undefined, symbol
* **Object types**: functions, arrays, classes, etc.

### Understanding Type Annotations
* TS uses type annotations to explicity specify types for identifiers such as variables, functions, objects, etc
* TS uses the syntax `: type` after an identifier as the type annotation, which `type` can be any valid type
* Once an identifier is annotated with a type, it can be used as that type only
* Example:
  ```ts
  let tmp: string;
  let name: string = 'John';
  let age: number = 25;
  let active: boolean = true;
  ```
* Type annotation examples:
  * To annotate an array type you use a specific type followed by a square bracket `: type[]`
    ```ts
    let arrayName: type[];
    let names: string[] = ['John', 'Jane', 'Peter', 'David', 'Mary'];
    ```

  * To specify a type for an object, you use the object type annotation
  * In this example, the person variable only accepts an object that has two properties
    ```ts
    let person: {
      name: string;
      age: number };

    person = {
      name: 'John',
      age: 25
    }; // valid
    ```

* Function arguments & return types 
  * The following shows a function annotation with parameter type annotation and return type annotation:
    * `let greeting : (name: string) => string;`
  * In this example, you can assign any function that accepts a string and returns a string to the `greeting` variable:
    * ```ts
      greeting = function (name: string) {
        return `Hi ${name}`;
      };
      ```

### TypeScript Type Inference
* Type inference describes where and how TS infers types when you don't explicitly annotate them
* If you initialize a variable with a number, it will infer that the type is number:
  * `let counter = 0;` is equivalent to `let counter: number = 0;`


