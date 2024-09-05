### Misc. Helpful Links
* [Sourcing a .bashrc](https://stackoverflow.com/questions/2518127/how-to-reload-bashrc-settings-without-logging-out-and-back-in-again)
* [Explain a shell command](https://explainshell.com/)
* [Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html#Process-Substitution)
* [6 useful CLI tools to look into](https://levelup.gitconnected.com/6-nonobvious-tools-that-should-be-in-your-command-line-toolbox-d821efa3b577)
* [30 Bash Commands Cheat Sheet](https://phoenixnap.com/kb/bash-commands)
___

### Terminal vs shell (bash) vs CLI vs Command Prompt
* [Difference between Terminal, Console, Shell, and Command Line - Article](https://www.geeksforgeeks.org/difference-between-terminal-console-shell-and-command-line/)
* [Terminal vs. Bash vs. Command line vs. Prompt - YT Video](https://www.youtube.com/watch?v=hMSByvFHOro)
* **Terminal** (emulator): the actual window that comes up where you run stuff
    * Emulates the old classical terminal where you put commands 
    * May do additional things also 
* **Shell** (bash): the language that runs in most terminal emulators 
    * It is a program that provides an interface between the user and the OS / kernel
* **Command line** (CLI): the line you're actually typing on 
* **Command prompt** (PS1): the part to the left of the command line 
    * It's built / defined in the shell

## Keyboard Shortcuts
### Navigation Shortcuts
- **Line Navigation:**
  - `Ctrl-A`: Go to the beginning of the line (Home)
  - `Ctrl-E`: Go to the end of the line (End)
- **Word Navigation:**
  - `Alt-B`: Move back (left) one word
  - `Alt-F`: Move forward (right) one word
- **Character Navigation:**
  - `Ctrl-B`: Move back one character
  - `Ctrl-F`: Move forward one character
- **Cursor Movement:**
  - `Ctrl-XX`: Move between the start of the command line and the current cursor position (and back again)

#### Deletion Shortcuts
- **Delete Character:**
  - `Ctrl-D`: Delete the character under the cursor
- **Delete by Word:**
  - `Alt-D`: Delete from the cursor to the end of the word
  - `Ctrl-W`: Delete from the cursor to the beginning of the word
    - **Note:** `Alt-BACKSPACE` will delete up to special characters
      - Example: For `/home/robbie/docs`:
        - `Ctrl-W` will delete it all
        - `Alt-BACKSPACE` will delete up to `/home/robbie/`
- **Delete by Line:**
  - `Ctrl-U`: Delete all characters before the cursor
  - `Ctrl-K`: Delete all characters after the cursor

- **Paste output from above commands ^:**
  - `Ctrl-Y`: Output the characters / line deleted by the above commands

#### Editing Shortcuts
- **Paste:**
  - `Ctrl-Y`: Output the characters / line deleted by the above commands
- **Swap Text:**
  - `Ctrl-T`: Swap the current character with the previous character
  - `Alt-T`: Swap the current word with the previous word
- **Undo:**
  - `Ctrl-_`: Undo the last key press

#### Command History Shortcuts
- **Navigate History:**
  - `Ctrl-P`: Select the previous command from history
    - Faster than using `!!`
  - `Ctrl-N`: Select the next command from history
- **Run Previous Command:**
  - `!<character(s)>`: Run the last command that starts with the given character(s)

#### Miscellaneous Shortcuts
- **Clear Screen:**
  - `Ctrl-L`: Clear the terminal screen



## Commands	
* <details>
  <summary><h4>All built-in bash commands (Click me)</h4></summary>

  `bash`, `:`, `.`, `[`, `alias`, `bg`, `bind`, `break`, `builtin`, `caller`, `cd`, `command`, `compgen`, `complete`, `compopt`, `continue`, `declare`, `dirs`, `disown`, `echo`, `enable`, `eval`, `exec`, `exit`, `export`, `false`, `fc`, `fg`, `getopts`, `hash`, `help`, `history`, `jobs`, `kill`, `let`, `local`, `logout`, `mapfile`, `popd`, `printf`, `pushd`, `pwd`, `read`, `readonly`, `return`, `set`, `shift`, `shopt`, `source`, `suspend`, `test`, `times`, `trap`, `true`, `type`, `typeset`, `ulimit`, `umask`, `unalias`, `unset`, `wait`
  </details>

### File and Directory Operations
- **`cp`**: 
  - Copy all files in a directory to another: `cp -r /source_dir/. /dest_dir/`
  - Preserve metadata of the file(s): 
    - `cp -p`: Preserve permissions, ownership, and timestamps
    - `cp --preserve=mode,timestamps`: Preserve permissions and timestamps, but keeps ownership to the new user
  - Preserve all properties, including symlinks: `cp -a src dest`

- **`find`**: 
  - Find files starting from the current directory: `find . -name file.*`
  - Use with `grep` for powerful searching: `find . -print | grep foo`
    - Example: `find . -name '*foo*'` (search for files containing "foo")

- **`locate`**: 
  - Quickly find files: `locate <file_name>`
  - Update the database: `sudo updatedb`

- **`ln -s <source_file_path> <sym_link_name>`**: 
  - Create a symbolic link

- **`du -sh <file_path>`**: 
  - See the size of a directory (e.g., `du -sh .` for the current directory)

- **`basename`**: 
  - Get the last part of a file path: `basename /path/to/file` (outputs `file`)

- **`dirname`**: 
  - Get the name of the directory one level higher: `dirname /path/to/file` (outputs `/path/to`)

- **`zip -j <name to give zip file> <path to zip>`**: 
  - Zip a directory without including the directory name ([link](https://unix.stackexchange.com/questions/245856/zip-a-file-without-including-the-parent-directory))

### Search and Text Processing
- **`grep`**: 
  - Find a word in files within a local directory: `grep <word> ./*`
    - Common flags:
      - `-i`: Ignore case
      - `-v`: Inverse
      - `-r`: Recursive 
      - `-n`: Include line number
      - `-l`: Show filename only

- **`awk`**: 
  - Print specific columns from output: `ls -ltr | awk '{print $6,$7,$9}'`

- **`sed`**: 
  - Stream editor for filtering and transforming text

- **`strings <path_to_binary_file>`**: 
  - Convert a binary file to a text file

- **`man`**: 
  - Search manual pages: `man -k <keyword>`

- **`help`**: 
  - Quick info about built-in shell commands: `help <command>`

- **Search command history**: 
  - Type what you're searching for, then use `Fn-UP` or `Fn-DOWN` to scroll through matches

### System and Process Management
- **`ps aux | grep <string_to_search_for>`**: 
  - Check if a certain process is running

- **`sudo kill -9 <process_id>`**: 
  - Kill a process by ID

- **`shopt`**: 
  - Enable (set) an option: `shopt -s <opt>`
  - Disable (unset) an option: `shopt -u <opt>`
  - Example: `globstar` [globstar stack exchange discussion](https://unix.stackexchange.com/questions/117826/bash-globstar-matching)

- **`shopt -s extdebug; declare -F <func_name>`**: 
  - Find where a bash function is located/defined

- **Run a command/process in the background**: 
  - Example: `sh script.sh &`

- **Find where an alias is set**: 
  - `PS4='${BASH_ALIASES["ll"]+"The ll alias has been defined before"} ${BASH_SOURCE}:$LINENO ' bash -lixc : |& grep 'll alias' -m1 -B1` ([Stack Exchange answer](https://unix.stackexchange.com/questions/322459/is-it-possible-to-check-where-an-alias-was-defined))

### Networking and Remote Access
- **`scp`**: 
  - Copy files between machines:
    - From local to remote: `scp <local_file_path> user@remote_host:/<remote_dir_path>`
    - From remote to local: `scp user@remotehost:/<remote_file_path> .`

- **`sudo bash -lc "<command>"`**: 
  - Run a command as root with the login environment

- **`sudo -u <user>` or `su -c '<command>' <user>`**: 
  - Run a command as a different user

- **`hostname -f | cut -d '.' -f 1`**: 
  - Get the first part of the hostname

### Scripting and Environment Management
- **`alias`**: 
  - View all aliases: `alias`

- **`compgen`**: 
  - See all available commands, aliases, and functions: `compgen -c`

- **`envsubst "\${env_var1} \${env_var2}" < /path/to/in_file > /path/to/out_file`**: 
  - Fill in environment variables in a file

- **`. <script_name>`**: 
  - Run a bash script with the current environment ([link](https://stackoverflow.com/questions/14744904/how-to-execute-script-in-the-current-shell-on-linux))

- **Run command as a different user**:
  - `sudo -u <user> <command>` or `su -c '<command>' <user>`

### Miscellaneous Utilities
- **`tail -F <file_name>`**: 
  - See file contents as it changes

- **`vim <(<command>)`**: 
  - Pipe output to vim (example: `vim <(man grep)`)

- **`python3 -m pip install diff-highlight`**: 
  - Install diff-highlight 
    - Or use `/usr/share/git-core/contrib/diff-highlight`
    - Add it to your `~/.gitconfig`:
      - ```ini
        [pager]
            log = diff-highlight | less
            show = diff-highlight | less
            diff = diff-highlight | less
        ```