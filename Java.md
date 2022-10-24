### Links
* [OOP Notes Wiki Page](https://github.com/robbiehume/CS-Notes/wiki/OOP-Notes)
* [Java Refresher](https://web.stanford.edu/class/archive/cs/cs108/cs108.1092/JavaBasicRefresher.pdf)
* [Java Quick Guide](https://www.tutorialspoint.com/java/java_quick_guide.htm)

---

## General
* JVM (Java Virtual Machine) ensures the same Java code can be run on different OS and platforms 
* Java is a compiled language, the source code is transformed to byte code by a compiler before being executed by the JVM
* Compile: `javac file_name.java`
    * It will compile the executable as `file_name.class`
* Run: `java file_name`


## Program file structure
* Most Java programs utilize multiple classes 
* Each class has its own file, but even though they are in different files, various classes can have access to each other 
* Only one file needs a `main()` method, that's the file to run 


## Classes
* Every class has a main() method: `public static void main(String[] args)`
* Define a class:
    * `public class ClassName{}`
* Because of **constructor overloading**, a class can have multiple constructors as long as they have different parameter value types
* An object instance of a class is created with the `new` keyword: `Car ferrari = new Car("Ferrari")`
    * This creates a reference data type, which holds the value of the instance's memory address
* In order to print out an object, it should have a `toString()` method that will be called when the object is passed to  print() or println()
* `this` keyword can be used to reference attributes and methods of the current object 

### Inheritance: 
* Use `extends` keyword: `class Triangle extends Shape` 
* `super()` method acts like the parent constructor and is used inside the child constructor 
    * Don't necessarily have to call the `super()` constructor, could just set the inherited attributes directly 


### Access modifiers (public, private, protected):
* [link1](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html), [link2](https://stackoverflow.com/questions/215497/what-is-the-difference-between-public-protected-package-private-and-private-in)
* `public`: any part of the code can access it 
* `protected`: can also be accessed by a subclass or package member
* `private`: only the class object itself can access it
* `default` (no modifier provided): can be accessed by class or package
* <img src="https://user-images.githubusercontent.com/64663489/197614141-cb181deb-b432-462b-a7f7-ed2f7ed7f34d.png" width="400">
  

## Methods (functions):
* public, static, void
* Types of argument passing: [link1](https://stackoverflow.com/questions/40480/is-java-pass-by-reference-or-pass-by-value), [link2](https://www.tutorialspoint.com/Call-by-value-and-Call-by-reference-in-Java)
    * **Pass by value**: pass the value of the variable; `func(1)`, `func("hi")`
    * **Pass by reference**: pass an object reference; `func(obj)`
        * If the object is modified in the callee function, it is reflected in the variable that was passed from the caller function
        * If a new object is assigned to the argument variable inside the callee function, then it won't be reflected in the caller function
    * Ex: 
    *     
      ```
      func(MyObject obj):
      obj.num = 1;              // will be reflected in the variable object that was passed to func()
      obj = new MyObject(2);    // won't be reflected in the variable object that was passed to func()
      ```

### Static methods and variables
* **static methods** are methods that belong to an entire class, not a specific object of the class
    * They're called using the class name and the `.` operator (ex: Math.random())
* **static variables** belong to the class itself instead of belonging to a specific object of the class
    * They're useful for keeping object instance counts of a class 
* `static` keyword usually comes after the access modifier (public, private, etc.)
* **Note**: static methods can't interact with non-static instance variables 
    * Additionally, the `this` keyword can't be used by a static method since static methods are associated with an entire class, not a specific object of that class 
    * Non-static methods can interact with static variables though 

## Control statement flow
* Any variable defined in a control statement is only accessible in that scope 

## Built-in functions
* Printing: `System.out.println()` or `System.out.print()`

## Variables
* **Primitive types**: int, double, boolean, char, null; **Object types**: String
* Java is **statically-typed**; each variable type must be declared and the value must match that type
* Variable names should be in camelCase: `boolean isCamelCase = true`
* For comparing objects, like String, always use `.eauals()`
* `final` keyword:
    * Used to define a variable value that can't be changed; `final int yearBorn = 1999;`

## Strings
* **String literal**: any sequence of characters enclosed in double-quotes ("")
    * `String str_lit = "Hello";`
* **String object**: an instance of the String class
    * `String str = new String("Hello");`
* **String concatenation**: use `+` operator
* Strings are immutable objects so any string methods don't actually change a String object
* String methods:
    * **Get total number of characters**: `str.length()` // 5
    * **Concatenate two strings**: `str = str.concat(" World);` // "Hello World"
        * Need to reassign str value if wanting to store concatenated string
    * **Compare strings**:
        * **Check if equal**: `str.equals("Hi");` // false
        * **Check if equal (ignoring case)**: `str.equalsIgnoreCase("hello");` // true 
        * **Check lexicographical (dictionary) order**: `str.compareTo("hi");` // -4
            * `0` : the strings are equal
            * `<0` : string object is lex. less than the string argument
            * `>0` : string object is lex. greater than the string argument 
        * **Check lex. order (ignoring case)**: `str.compareToIgnoreCase("Hi");` // -4     
    * **Get index of a character**: `str.indexOf(e);` // 1
    * **Get character at index**: `str.charAt(1);` // 'e'
    * **Get substring**: 
        * **From index to end**: `str.substring(3);` // "lo" 
        * **Index range**: `str.substring(1, 4);` // "ell"
    * **Uppercase / Lowercase**:
        * **Get all uppercase**: `str.toUpperCase();` // "HELLO"
        * **Get all lowercase**: `str.toLowerCase();` // "hello"

## Arrays
* Should import Arrays package: `import java.util.Arrays;`
* `int[] nums = {1, 2, 3}`
* **Get array output**: `Arrays.toString(nums)`
* **Creating an empty array**: `String[] names = new String[5]`
    * Then can set each element: `names[0] = "Robbie"`
* **Get length of array**: `names.length`

## ArrayLists
* **ArrayLists** allow us to create mutable and dynamic lists, unlike regular arrays
* Import ArrayList package: `import java.util.ArrayList;`
* **Create ArrayList**: `ArrayList<Integer> ages = new ArrayList<Integer>();`
    * The `<` `>` (angle brackets) are used for **generics**, which are a Java construct that allows us to define classes and objects as parameters of an ArrayList
    * For that reason, can't use primitive types in an ArrayList
        * int, double, and char need to Integer, Double, or Char type inside the angle brackets 
* **Add item**: 
    * **Add to end**: `ages.add(21);`
    * **Add to specific index**: `ages.add(1, 21);`
        * It keeps the order of the rest of the items, i.e. doesn't just replace the item at the index, it inserts it and any element to the right has its index value increased by 1
* **Get size**: `ages.size();`
* **Getting an index element**: `ages.get(1);` // gets element at index 1
* **Setting an index element**: `ages.set(1, 25);` // sets element at index 1 to the value 25
* **Removing an element**:
    * **By value**: `ages.remove(25);` // removes the first instance of the value
    * **By index**: `ages.remove(1);`
* **Get an elements index**: `ages.indexOf(25);`



