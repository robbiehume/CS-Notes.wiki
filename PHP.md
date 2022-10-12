### Links
* [Conditional assignment operators in PHP](https://www.educative.io/answers/what-are-the-conditional-assignment-operators-in-php)

---

### General
- PHP is processed server side; need a server to run it
- Browsers interact with the web server (Apache), which then runs the needed .php file by sending it to the PHP processor
    - The processor will run the .php file and make any necessary database calls and then return data to Apache
    - Then Apache sends it back to the browser 
- PHP is what's called a preprocessor: it processes on the server side before it sends it back 
- Most of the time PHP code is used to write out or output some kind of HTML, CSS, or JS code

### Characteristics
- Loosely typed 

PHP tag:
- When adding it inside HTML: `<?php *code* ?>`
- When creating pure php file (no HTML just PHP): `<?php *code*` (no closing tag)

Syntax:
- Must add semicolon at end (;)
- Escaping PHP from HTML: separating PHP and HTML from each other to create cleaner code 
    - ```
      <p>This is a paragraph</p>
      <?php
      	echo "This is also a paragraph";
      ?>
      <p>This is another paragraph</p>
      ```
- Comments: // and /* */

## Data types:
10 primitive data types broken into 3 categories:
- Scalar: string ('' or ""), integer, float, boolean (true or false)
- Compound: array, object, callable, iterable 
- Special: resource, NULL

## Variables:
- Variables names start with $
    - `$myVar = "var";`
    - Same with referencing them: `echo $myVar` or `echo "value: $myVar"`
- Constants: 
    - `CONST PI = 3.14;`

## Operators:
Equality:
- `==` (!=) : implicitly cast and check if same value 
    - `1 == "1"` &nbsp; // true
- `===` (!==) : check if they are the same type **and** value 
    - `1 === "1"`&nbsp; // false
- Spaceship (`<=>`): 
    - $x <=> $y returns: 
        - 1 if left ($x) is greater than right ($y)
        - 0 if equal
        - -1 if right ($y) is greater than left ($x)

Logical:
- `and` / `&&`
- `or` / `||`
- `xor`: true only if one of the expressions is true, false otherwise (both true/false)

String operator (`.`):
- Combine strings:
    - ```
      $a = "My name is ";
      $b = $a . "is Robbie";
      ```

Control structures:

## Classes and objects
- [Calling a user-defined function inside constructor?](https://stackoverflow.com/questions/4335618/php-calling-a-user-defined-function-inside-constructor)
