## Compiling Process (PCAL)
* PCAL steps
    * Preprocessing
    * Compiling
    * Linking
    * Assembly
* To compile and get executable:
    * **C**: gcc, **C++**: g++
    * `g++ <file_name1> <file_name2> ... -o <executable_name>`
    * clang is another compiler that can be used. It uses CMake
    * Joe recommends CMake (he says its the latest and greatest)

## Make & makefiles
* Allow you to just compile parts you want to 
* Structure:
    * ``` 
      <target>: <dependencies>
           <action>
      ```

### Make:
* Determines what pieces of a large program need to be re-compiled, and issue the commands necessary to recompile them 
* It's typically used to build executable programs and libraries from source code

### CMake:


## Pointers:
* A pointer contains the starting memory address of the data it points to
* **Address operator (`&`)** is used to get the address of a variable
    * `&var`
* **Declare a pointer with `*`**
    * `int *ptr` or `int* ptr`
* Assigning address to pointer variable
    * `ptr = &var`
* Dereferencing a pointer
    * When `*` is used outside of variable declaration, it means dereferencing the pointer 
    * `*ptr` // means the value at the address that ptr points to 
    * When dereferencing a pointer, it looks at the type of pointer to know how many bytes from the base address to retrieve
* Pointer arithmetic:
    *
* **Double pointers** (pointer to a pointer):
    * A pointer itself occupies a memory address, so you can have another pointer that points to it
    * Not really needed in C++
### Header


