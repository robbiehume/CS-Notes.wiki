<details>
<summary><h2>Table of Contents (Click me)</h2></summary>

1. [Terminal vs shell (bash) vs CLI vs Command Prompt](#terminal-vs-shell-bash-vs-cli-vs-command-prompt)
   - [Terminal](#terminal-emulator-the-actual-window-that-comes-up-where-you-run-stuff)
   - [Shell (bash)](#shell-bash-the-language-that-runs-in-most-terminal-emulators)
   - [Command line (CLI)](#command-line-cli-the-line-youre-actually-typing-on)
   - [Command prompt (PS1)](#command-prompt-ps1-the-part-to-the-left-of-the-command-line)
2. [Keyboard Shortcuts](#keyboard-shortcuts)
   - [Navigation Shortcuts (moving cursor)](#navigation-shortcuts-moving-cursor)
   - [Deletion Shortcuts](#deletion-shortcuts)
   - [Editing Shortcuts](#editing-shortcuts)
   - [Command History Shortcuts](#command-history-shortcuts)
   - [Miscellaneous Shortcuts](#miscellaneous-shortcuts)
3. [Commands](#commands)
   - [Command info](#command-info)
   - [File and Directory Operations](#file-and-directory-operations)
   - [Search and Text Processing](#search-and-text-processing)
   - [System and Process Management](#system-and-process-management)
   - [Networking and Remote Access](#networking-and-remote-access)
   - [Scripting and Environment Management](#scripting-and-environment-management)
   - [See file contents](#see-file-contents)
   - [Miscellaneous Utilities](#miscellaneous-utilities)
</details>

### Misc. Helpful Links
* [Sourcing a .bashrc](https://stackoverflow.com/questions/2518127/how-to-reload-bashrc-settings-without-logging-out-and-back-in-again)
* [Explain a shell command](https://explainshell.com/)
* [Bash reference manual](https://www.gnu.org/software/bash/manual/bash.html#Process-Substitution)
* [6 useful CLI tools to look into](https://levelup.gitconnected.com/6-nonobvious-tools-that-should-be-in-your-command-line-toolbox-d821efa3b577)
* [30 Bash Commands Cheat Sheet](https://phoenixnap.com/kb/bash-commands)
___

### Commands to look into
* `tee`
* `uniq`
* `sort`
* Bracket wildcards (`{1..4}`, `{a,b,c}`)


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
### Navigation Shortcuts (moving cursor)
- **Line Navigation:**
  - `Ctrl-A`: go to the beginning of the line (Home)
  - `Ctrl-E`: go to the end of the line (End)
- **Word Navigation:**
  - `Alt-B`: move back (left) one word
  - `Alt-F`: move forward (right) one word
- **Character Navigation:**
  - `Ctrl-B`: move back one character
  - `Ctrl-F`: move forward one character
- **Cursor Movement:**
  - `Ctrl-XX`: move between the start of the command line and the current cursor position (and back again)

#### Deletion Shortcuts
- **Delete Character:**
  - `Ctrl-D`: delete the character under the cursor
- **Delete by Word:**
  - `Alt-D`: delete from the cursor to the end of the word
  - `Ctrl-W`: delete from the cursor to the beginning of the word
    - **Note:** `Alt-BACKSPACE` will delete up to special characters
      - Example: for `/home/robbie/docs`:
        - `Ctrl-W` will delete it all
        - `Alt-BACKSPACE` will delete up to `/home/robbie/`
- **Delete by Line:**
  - `Ctrl-U`: delete all characters before the cursor
  - `Ctrl-K`: delete all characters after the cursor

- **Paste output from above commands ^:**
  - `Ctrl-Y`: paste the characters / line deleted by the above commands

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
  - Type what you're searching for, then use `Fn-UP` or `Fn-DOWN` to scroll through matches (doesn't work on all machines)

#### Miscellaneous Shortcuts
- **Clear Screen:**
  - `Ctrl-L`: Clear the terminal screen



## Commands	
* <details>
  <summary><h4>All built-in bash commands (Click me)</h4></summary>

  `bash`, `:`, `.`, `[`, `alias`, `bg`, `bind`, `break`, `builtin`, `caller`, `cd`, `command`, `compgen`, `complete`, `compopt`, `continue`, `declare`, `dirs`, `disown`, `echo`, `enable`, `eval`, `exec`, `exit`, `export`, `false`, `fc`, `fg`, `getopts`, `hash`, `help`, `history`, `jobs`, `kill`, `let`, `local`, `logout`, `mapfile`, `popd`, `printf`, `pushd`, `pwd`, `read`, `readonly`, `return`, `set`, `shift`, `shopt`, `source`, `suspend`, `test`, `times`, `trap`, `true`, `type`, `typeset`, `ulimit`, `umask`, `unalias`, `unset`, `wait`
  </details>

### Command info

- **`whatis`**: displays one-line manual page descriptions
  - `whatis <command>`

- **Search manual page names and descriptions**
  - **`apropos`**: `apropos <search_term>`
  - **`man -k`**: `man -k <keyword>`

- **`man`**: &nbsp; `man <command_name>`
  - Gets info about utilities, programs, and commands
  - **Alternative to `man` pages**: `info`

- **`help`**: &nbsp; `help <command>`
  - Quick info about built-in shell commands(fg, dirs, pushd, kill, etc.)

- **`type`**:  &nbsp; `type <name>`
  - See definition or path of a function, alias, command, etc.
  - Can be more useful than `which`

### File and Directory Operations
- **`cp`**: 
  - **Copy all files in a directory to another**: `cp -r /source_dir/. /dest_dir/`
  - **Preserve metadata of the file(s)**: 
    - `cp -p`: preserve permissions, ownership, and timestamps
    - `cp --preserve=mode,timestamps`: preserve permissions and timestamps, but changes ownership to the new user
  - Preserve metadata and other properties of the file: `cp -a src dest`
    - This is similar to `cp -p`, but it additionally preserves symlinks and recursively copies directories

- **`find`**: &nbsp; `find <path> -name <file_name>`
  - **Find files starting from the current directory**: `find . -name file.*`
  - **Piping `find` into `grep`** is often more convenient; it gives you the full power of regular expressions for arbitrary wildcard matching: [link](https://stackoverflow.com/a/11965213)
    - Ex: `find . | grep foo` // search for files containing "foo"
  - **OR just do**: `find . -name '*foo*'`
    - This excludes searching in full path with directory names; only filename

- **`locate`**: &nbsp; `locate <file_name>`
  - Usually preferred over `find` due to it being much faster and efficient, as well as easier to use
  - However, locate isn't always up-to-date and requires a periodical update (via cron job)
  - You can manually update it with the `sudo updatedb` command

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
      - `-i`: ignore case
      - `-v`: inverse
      - `-r`: recursive 
      - `-n`: include line number
      - `-l`: show filename only
  - If wanting to search all subdirectories, include the `-r` flag

- **`awk`**: 
  - Prints specific columns from output
  - Ex: `ls -ltr | awk '{print $6,$7,$9}'` --> month day filename

- **`sed`**: 
  - Stream editor for filtering and transforming text

- **`strings <path_to_binary_file>`**: 
  - Convert a binary file to a text file

- **`xargs`**:
  - Used to build and execute command lines from standard input. It reads items from the input (usually provided by a pipe or a file) and executes the specified command on those items
  - Ex: `find /path/to/find -name file_name* | xargs ls -l` // find all files that start with file_name and then `ls -l` each one
  - Options:
    - `-I {}`: replace `{}` in the command with the current item from input. This is useful when the command requires arguments in specific positions
      - `echo "file1 file2 file3" | xargs -I {} mv {} /new/path/` // this moves each file (file1, file2, file3) to /new/path/
- **Brace expansion (`{}`)**
  - Brace expansion is powerful for generating multiple arguments or files/paths quickly and efficiently
  - Types:
    - **Comma-separated values**: `ls {a,b,c}.txt` --> `ls a.txt b.txt c.txt`
    - **Range expression (`..`)**: `touch {1..3}.txt` --> `touch 1.txt 2.txt 3.txt`
        - Can also do letters: `echo {a..c}` --> `a b c`
    - **Combining multiple expansions**: `echo {A,B}{1,2}` --> `A1 A2 B1 B2`
    - **Specifying steps in ranges**: `echo {1..10..2}` --> `1 3 5 7 9`
    - **Nested brace expansion**: `mkdir -p project/{src,bin,docs}/{main,test}` creates `project/src/main`, `project/src/test`, `project/bin/main`, etc.
  - How it compares to wildcards (`*` and `?`):
    - **Wildcards** are used for pattern matching (e.g., `*.txt` matches all `.txt` files), while **brace expansion** generates specific strings before executing the command
    - Wildcards are expanded by the shell **after the command runs**, whereas brace expansions occur **before the command executes**
    - Use **wildcards** when you need to match patterns, and **brace expansion** when you want to generate exact sets of strings or file names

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

- **Run a command / process in the background** (return control to the bash terminal): 
  - Example: `sh script.sh &`

- **Find where an alias is set**: 
  - `PS4='${BASH_ALIASES["ll"]+"The ll alias has been defined before"} ${BASH_SOURCE}:$LINENO ' bash -lixc : |& grep 'll alias' -m1 -B1` 
  - ([Stack Exchange answer](https://unix.stackexchange.com/questions/322459/is-it-possible-to-check-where-an-alias-was-defined))

- **Run multiple commands at once**:
  - `&&`: command runs only if previous command didn't fail
  - `||`: command runs only if previous command fails

### Networking and Remote Access
- **`scp`**: 
  - Copy files between machines:
    - **From local to remote**: `scp <local_file_path> user@remote_host:/<remote_dir_path>`
    - **From remote to local**: `scp user@remotehost:/<remote_file_path> .`

- **`hostname -f | cut -d '.' -f 1`**: 
  - Get the first part of the hostname

- **Get public IP**: &nbsp; `curl ifconfig.me`

### Scripting and Environment Management
- **`alias`**: 
  - View all aliases: `alias`
  - View specific alias: `alias <alias_name>`

- **type**: 
  - See function or alias definition: `type <func_or_alias_name>`

- **`unalias`:
  - Remove an alias: `unalias <alias-name>`

- **`compgen`**: 
  - See all available commands, aliases, and functions: `compgen -c`

- **`envsubst "\${env_var1} \${env_var2}" < /path/to/in_file > /path/to/out_file`**: 
  - Fill in environment variables in a file
  - Need to export the environment variable if it's not already set

- **`. <script_name>`**: 
  - Run a bash script with the current environment ([link](https://stackoverflow.com/questions/14744904/how-to-execute-script-in-the-current-shell-on-linux))

- **`sudo bash -lc "<command>"`**: 
  - Run a command as root with the login environment

- **`sudo -u <user> <command>`** or **`su -c '<command>' <user>`**: 
  - Run a command as a different user
  - **As root**: `sudo bash -c '<command>'`

- **`sudo bash -c 'cd /your/directory && command'`**:
  - Run command as root in specific directory

- `sudo -i` vs `bash -l`:
  - `sudo -i` is for running commands with root privileges in the root environment, while `bash -l` is for starting a new login shell for any user, including your own

- **View exit code of previous command**: &nbsp; `echo $?`

### See file contents
- **`less`**: 
  - Viewing a file with large data using `cat` spams the whole window, using `less` shows a chunk of content and then you can scroll up or down
  - Can search and navigate same as in `vim`
- **Other options**: various options to customize behavior, such as `-N` (display line numbers), `-i` (ignore case in search), `-S` (disable text wrapping), etc.

- **`tail -F <file_name>`**: 
  - See file contents as it changes
  - **Filter contents**: `tail -F <file_name> | grep "filter_term"`

- **`column`**
  - Allows you to view the output of text files or command outputs in a more readable format
  - Use **`-t`** to show in tabular format and **`-s`** to specify the delimiter 
  - Uses:
    - Call it with a file: `column -s ',' -t data.csv` //shows tabular data from the file, separated values
    - Pipe other output to it: `cat /etc/passwd | column -s ':' -t`

- **`vim <(<command>)`**: 
  - Pipe output to vim (example: `vim <(man grep)`)

- **See file line changes by word**: 
  - Install diff-highlight: `python3 -m pip install diff-highlight`
  - Or use `/usr/share/git-core/contrib/diff-highlight`
  - Add it to your `~/.gitconfig`:
    - ```ini
      [pager]
          log = diff-highlight | less
          show = diff-highlight | less
          diff = diff-highlight | less
      ```
  - Or even better, install `diff-so-fancy`
    - Then run:
        ```bash
        git config --global core.pager "diff-so-fancy | less --tabs=4 -RF"
        git config --global interactive.diffFilter "diff-so-fancy --patch"
        ```

### Miscellaneous Utilities