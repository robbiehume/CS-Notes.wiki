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

## Makefiles
* Allow you to just compile parts you want to 
* Structure:
    * ``` 
      <target>: <dependencies>
           <action>
      ```
* CMake: