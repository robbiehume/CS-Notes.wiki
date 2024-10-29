## Links
* [bash exit traps](http://redsymbol.net/articles/bash-exit-traps/)
* [bash options that may be useful](https://zwischenzugs.com/2019/04/03/eight-obscure-bash-options-you-might-want-to-know-about/)
* [30 Bash Commands Cheat Sheet](https://phoenixnap.com/kb/bash-commands)

## General notes
* When calling a function within a script, have the callee function echo the response and the caller function call it as `ret_val=$(callee_func $var1)`
    * https://stackoverflow.com/questions/18219262/evaluating-variables-in-a-string-in-bash
    * https://stackoverflow.com/questions/16553089/dynamic-variable-names-in-bash

## Specific notes
- **`shift`**: discards the first positional parameter (``) and moves all the remaining parameters one position to the left
- **`command`**: bypass aliases and functions and run built-in commands explicitly
- **Exit if error occurs**: `set -e`
    - Handle the exit and output message:
        - ```bash
          set -e
          error_handler() {   # Function to handle errors
            echo "An error occurred on line $1. Exiting..."
            exit 1
          }
          trap 'error_handler $LINENO' ERR   # Trap errors and call error_handler with the line number
          ```
    - **See previous command return code**: `$?`
- **Output**:
    - Can do `echo -e` or `printf` to interpret newline characters (\n)
- **Variable**
    - Can do: `my name is $NAME_VAR` or `my name is ${NAME_VAR}`
- **Increment number variable**
    - `((num++))`
	Built-in variables
    - `$@`   //all command line arguments 
    - `$#`    // number of command line arguments
- **Print array values**
    - `echo ${arr[0]}`
- **User input**
    - `read -p "Enter your name: " NAME`
        - Input is stored to NAME variable
    - Multiple input:
        - `read name1 name2`
            - Stores first entered name as name1 and second as name2
- **If statement**
    - ``` 
      if [ "$NAME" == "Robbie" ]
      then
          echo "Your name is Robbie"
      elif [ "$NAME" == "Jack" ]
      then
          echo "Your name is Jack"
      else
          echo "Your name is NOT Robbie or Jack"
      fi
      ```
- **Integer Comparison**
    - Equal/NOT equal: -eq / -ne
    - Greater (Less) than: -gt / -lt
    - Greater (Less) than or equal to: -ge / -le
- **String comparison:**
    - Equal: = or ==
    - NOT Equal: !=
    - Check if string is null (zero length): -z
- **File Condition Flags**
    - For the following flags: <flag> <filename> 
        - -e : true if file exists
        - -f : true if file exists and is a regular file
        - -d : true if file exists and is a directory
        - -s : true if the file has non-zero size
	
- **Case statement**
    - ```
      read - p 'Are you 21 or over? Y/N "  ANSWER
      case "$ANSWER" in 
          [yY] | [yY][eE][sS])
              echo 'You can have a beer :)'
              ;;
          [nN] | [nN][oO])
              echo 'Sorry, no drinking'
              ;;
          *)
              echo 'Please enter y/yes or n/no'
              ;;
      Esac
      ```
	
- **For loop**
    - ```
      FILES=$(ls *.txt)
      for FILE in $FILES
          do 
	      echo "Renaming $FILE to new-$FILE"
	      mv $FILE $NEW-$FILE
      done
      ```
	
- **While loop**
    - ```
      LINE=1
      while read -r CURRENT_LINE
          do
	      echo "$LINE: $CURRENT_LINE"
	      ((LINE++))
      done < "./file.txt"
      ```
	
- **Function**
    - ```
      function sayHello() {   # can also do it without the function keyword
          echo "Hello World, my name is $1"
      }
		
      sayHello "Robbie"
      ```
### String manipulation
* **Uppercase first letter**: `"${str_var^}"`
* **All uppercase**: `"${str_var^^}"`
* **All lowercase**: `"${str_var,,}"`

### Misc.
* **Dynamic variable names**: [link](https://stackoverflow.com/questions/16553089/dynamic-variable-names-in-bash)
    * ```
      stg_release=1.0
      env=stg
      declare -n env_release="${env}_release"
      echo $env_release ${!env_release}  // outputs: 1.0 stg_release
      ```
* **Evaluating variables in a string**: [link](https://stackoverflow.com/questions/18219262/evaluating-variables-in-a-string-in-bash)
* **Understanding backtick**: [link](https://unix.stackexchange.com/questions/48392/understanding-backtick)
* **eval command**: [link](https://phoenixnap.com/kb/bash-evalhttps://phoenixnap.com/kb/bash-eval)
* **Replace (first) occurrences of a string**: [link](https://stackoverflow.com/questions/13210880/replace-one-substring-for-another-string-in-shell-script)
* **Get user input (and confirm?)**: [link](https://stackoverflow.com/questions/18544359/how-do-i-read-user-input-into-a-variable-in-bash)

### Commands for specific scenarios
* **Run command as root with login environment**: `sudo bash -lc "<command>"`
* **Run command as different user** `sudo -u <user>`
* **Run a bash script with current environment** ([link](https://stackoverflow.com/questions/14744904/how-to-execute-script-in-the-current-shell-on-linux)): `. <script_name>`
* **Get absolute path to parent directory of running script**: `dirname "$(realpath $0)"`
* **Get last argument passed to function or script** ([link](https://stackoverflow.com/questions/1853946/getting-the-last-argument-passed-to-a-shell-script)): `${@: -1}` or `for last; do true; done` //value will be in $last
* **Check if variable is one of multiple values**: 
    * ```bash
      acceptable_values=("value1" "value2" "value3")
      if [[ " ${acceptable_values[@]} " =~ " ${my_var} " ]]; then 
      ...
      ```


