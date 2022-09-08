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

