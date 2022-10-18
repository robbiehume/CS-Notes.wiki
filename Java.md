### Links
* [OOP Notes Wiki Page](https://github.com/robbiehume/CS-Notes/wiki/OOP-Notes)
* [Java Refresher](https://web.stanford.edu/class/archive/cs/cs108/cs108.1092/JavaBasicRefresher.pdf)
* [Java Quick Guide](https://www.tutorialspoint.com/java/java_quick_guide.htm)

---

## General
* JVM (Java Virtual Machine) ensures the same Java code can be run on different OS and platforms 
* Java is a compiled language, the source code is transformed to byte code by a compiler before being executed by the JVM
* Compile: `Java file_name.java`
    * It will compile the executable as `file_name.class`
* Run: `java file_name`

## Classes
* Every class has a main() method: `public static void main(String[] args)`
* Define a class:
    * `public class ClassName{}`
* Because of **constructor overloading**, a class can have multiple constructors as long as they have different parameter value types
* An object instance of a class is created with the `new` keyword: `Car ferrari = new Car("Ferrari")`
    * This creates a reference data type, which holds the value of the instance's memory address
* In order to print out an object, it should have a `toString()` method that will be called when the object is passed to  print() or println()
  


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

## Built-in functions
* Printing: `System.out.println()` or `System.out.print()`


## Variables
* **Primitive types**: int, double, boolean, char, null; **Object types**: String
* Java is **statically-typed**; each variable type must be declared and the value must match that type
* Variable names should be in camelCase: `boolean isCamelCase = true`
* For comparing objects, like String, always use `.eauals()`
* `final` keyword:
    * Used to define a variable value that can't be changed; `final int yearBorn = 1999;`
* **Strings: **
    * String literal: any sequence of characters enclosed in double-quotes ("")
        * `String greeting = "Hello World";`
    * String object: an instance of the String class
        * `String greeting = new String("Hello World");`
    * String concatenation: use `+` operator

## Program file structure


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
    * **Add to end**: `ages.add(21)`
    * **Add to specific index**: `ages.add(1, 21)`
        * It keeps the order of the rest of the items, i.e. doesn't just replace the item at the index, it inserts it and any element to the right has its index value increased by 1




