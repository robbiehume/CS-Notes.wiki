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
* `Ctrl-D` : delete character under cursor
* `Ctrl-U` : delete all characters before cursor 
* `Ctrl-K` : delete all characters after cursor 
* `Ctrl-W` : delete from cursor to beginning of word 
    * **ALT-BACKSPACE** will count special characters as end of words
        * Ex: /home/robbie/docs
          * **Ctrl-W** will remove it all
          * **ALT-BACKSPACE** will remove up to /home/robbie/
* `Alt-D` : delete from cursor to end of word 
* `Ctrl-Y`: output the characters / line deleted with the commands above^
* `Ctrl-L` : clear the screen 
* `Alt-T` : swap current word with the previous word
* `Ctrl-T` : swap current character with the previous character
* `Ctrl-_` : undo last key press 
* `Ctrl-P` : select previous command from history
    * This is quicker than !!
    * `Ctrl-N` to do next command
* `!<character(s)>`: run last command that starts with character(s)
* Moving cursor
    * `Ctrl-A`: go to beginning of line (Home)
    * `Ctrl-E`: go to end of line (End)
    * `Alt-B`: go back (left) one word
    * `Alt-F`: go forward (right) one word	
    * `Ctrl-B`: go back one character 
    * `Ctrl-F`: go forward one character
    * `Ctrl-XX` move between start of command line and current cursor position (and back again)

## Commands	
* <details>
          <summary><h4>All built-in bash commands (Click me)</h4></summary>
           bash,  :,  .,  [,  alias, bg, bind, break, builtin, caller, cd, command, compgen, complete, compopt, continue, declare, dirs, disown, echo, enable, eval, exec, exit, export, false, fc, fg, getopts, hash, help, history, jobs, kill, let, local, logout, mapfile,  popd,  printf,  pushd,  pwd,  read,  readonly, return,  set,  shift,  shopt,  source, suspend, test, times, trap, true, type, typeset, ulimit, umask, unalias, unset, wait
      </details>
* **`grep`**:
    * **Find word in files of local directory:** `grep <word> ./*`
        * Can add flags:
            * `-i`: ignore case
            * `-v`: inverse
            * `-r`: recursive 
            * `-n`: include line number
            * `-l`: only show filename 

* **`find`:** `find <path> -name <file_name>`
    * **Find file starting from current directory**: `find . -name file.*`
    * **Piping `find` into `grep`** is often more convenient; it gives you the full power of regular expressions for arbitrary wildcard matching: [link](https://stackoverflow.com/a/11965213)
        * Ex: `find . -print | grep foo` // search for foo (not sure if the -print is needed or not)
    * **OR just do** (this excludes searching in full path with directory; only filename): `find . -name '*foo*'` if you don
	
* **`locate`:** `locate <file_name>`
    * Usually preferred over `find` due to it being much faster and efficient, as well as easier to use
    * However, `locate` isn't always up-to-date and requires a periodical update (via cron job)
    * You can manually update it with the `sudo updatedb` command 

* **`xargs`:** 
    * Used to build and execute command lines from standard input. It reads items from the input (usually provided by a pipe or a file) and executes the specified command on those items
    * Ex: `find /path/to/find -name file_name* | xargs ls -l`  // find all files that start with file_name and then ls -l each one
    * Options:
        * `-I {}`: replace `{}` in the command with the current item from input. This is useful when the command requires arguments in specific positions
            * `echo "file1 file2 file3" | xargs -I {} mv {} /new/path/`  // this moves each file (file1, file2, file3) to /new/path/


* **`awk`** : print certain words from output or file 
    * `ls -ltr | awk '{print $6,$7,$9}'`       -->     month day filename

* **`man`** : for info about utilities and programs
    * Search man for keyword: `man -k <keyword>`

* **`help`** : for quick info about built-in shell commands (fg, dirs, pushd, kill, etc.)

* **`cp`** : 
    * **Copy all files in directory to another: `cp -r /source_dir/. /dest_dir/`
    * **Preserve metadata of the file(s)**:
        * `cp -p`: preserve permissions, ownership, and timestamps (modification and access)
        * `cp --preserve=mode,timestamps`: preserve permissions and timestamps, but keeps changes ownership to the new user
    * **Preserve metadata and other properties of the file**: `cp -a src dest`
        * This is similar to `cp -p`, but it additionally preserves symlinks and recursively copies directories

* **`compgen`**: see all available commands, aliases, and functions
    * `compgen -c`

* **`alias`**: see all aliases

* **`sed`** :

* **Search command history**: 
    * Type what you're searching for then do Fn-UP or Fn-DOWN

* **See if certain process is running**: `ps aux | grep <string_to_search_for>`

* **Kill a process**: `sudo kill -9 <process_id>`

* **Create symlink**:
    * Go to directory where you want to create link
    * `ln -s <source_file_path> <sym_link_name>`

* **Run a command / process in the background** (return control to the bash terminal): `sh script.sh &`

* **Find where an alias is set**: 
    * `PS4='${BASH_ALIASES["ll"]+"The ll alias has been defined before"} ${BASH_SOURCE}:$LINENO ' bash -lixc : |& grep 'll alias' -m1 -B1`
    * [Stack Exchange answer](https://unix.stackexchange.com/questions/322459/is-it-possible-to-check-where-an-alias-was-defined)

* **Copy files between machines**:
    * **Copy from local to remote**: `scp <local_file_path> user@remote_host:/<remote_dir_path>`
    * **Copy from remote to local**: `scp user@remotehost:/<remote_file_path> .`

* **See file contents as it changes**: `tail -F file_name`

* **See size of directory**: `du -sh <file_path>` ex: `du -sh .` for current directory 

* **See where bash function is located / defined**: `shopt -s extdebug; declare -F <func_name>`

* **shopt**:
    * Enable (set) option: `shopt -s <opt>`; Disable (unset) option: `shopt -u <opt>`
    * `globstar`: [globstar stack exchange discussion](https://unix.stackexchange.com/questions/117826/bash-globstar-matching)
* **Pipe output to vim**: `vim <(<command>)`; ex: vim <(man grep)

* **See file line changes by word**:
    * Install diff-highlight: `python3 -m pip install diff-highlight`
    * Or just use `/usr/share/git-core/contrib/diff-highlight`
    * Add it to your `~/.gitconfig`:
        * ```ini
          [pager]
              log = diff-highlight | less
              show = diff-highlight | less
              diff = diff-highlight | less
          ```
* **Convert binary file to text file**: `strings <path_to_binary_file>`
* **Run command as root with login environment**: `sudo bash -lc "<command>"`
* **Run command as different user** `sudo -u <user>` or `su -c '<command>' <user>`
* **Run a bash script with current environment** ([link](https://stackoverflow.com/questions/14744904/how-to-execute-script-in-the-current-shell-on-linux)): `. <script_name>`
* **zip directory without including the directory name** ([link](https://unix.stackexchange.com/questions/245856/zip-a-file-without-including-the-parent-directory)): `zip -j <name to give zip file> <path to zip>`
    * or `zip -r`?
* **Fill in environment variables in a file**: `envsubst "\${env_var1} \${env_var2}" < /path/to/in_file > /path/to/out_file`
    * Need to export the environment variable if it's not already set 
* **Show all aliases**: `alias`
* **Get last dirname/filename of a file path** (basename): `basename /path/to/file` ; outputs **file**
* **Get the name of the directory one level higher** (dirname): `dirname /path/to/file` ; outputs **/path/to**
* **Get first part of hostname**: `hostname -f | cut -d '.' -f 1`

