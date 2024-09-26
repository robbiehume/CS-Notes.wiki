## Things to look into 
* systemctl: [using systemctl to manage systems services](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
* systemd: 
    * [systemd essentials](https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal)
    * [understanding systems units and unit files (more recently updated)](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
* puppet / facter 

## `sudo` / root
* To allow `sudo` access to aliases:
  * Run `sudo visudo` and add `Defaults env_keep += "alias"` to the file

## `.bashrc` / `.bash_profile`
* Aliases can have commands in them: `alias greet="echo Hello, $(whoami)!"`

## How programs get run
* https://unix.stackexchange.com/questions/268766/what-exactly-happens-when-i-execute-a-file-in-my-shell
* [How a Unix / Linux shell script is executed](http://teaching.idallen.com/cst8177/13w/notes/000_shell_script_execution.html)

## Processes & Jobs
* [Linux processes overview (with good diagrams)](https://devconnected.com/understanding-processes-on-linux/)
* Commands:
  * `ps aux`: see list of all running processes
  * `jobs`: see list of current jobs

### Processes

### Jobs
* Jobs have three possible states in Linux: **foreground**, **background**, and **stopped**

## Directory Structure
* [Common Directories Explained](https://www.howtogeek.com/117435/htg-explains-the-linux-directory-structure-explained/)
* [FHS (Filesystem Hierarchy Standard)](https://www.howtogeek.com/117435/htg-explains-the-linux-directory-structure-explained/)
* `/bin`: essential user binaries (programs); important system programs and utilities 
    * `/usr/bin`: non-essential command binaries 
* `/sbin`: similar to **/bin**; contains essential binaries generally intended to be run by root for sysadmin stuff
    * `/usr/sbin`: non-essential system administration binaries 
* `/lib`: libraries essential for binaries in **/bin** and **/sbin**
* `/etc`: contains system-wide configuration files
* `/opt`: contains subdirectories for optional software packages
    * Commonly used by proprietary software that doesn't obey the standard file system hierarchy 
* `/proc`: contains special files that represent system / kernel and process information 
* `/tmp`: used by applications to store temporary files. The files are generally deleted whenever the system is restarted 
* `/usr`: contains apps and files used by users, as opposed to by the system
    * Holds things that are read-only in normal operation 
* `/usr/local`: where locally compiled apps install to by default 
* `/var`: contains variable files, i.e. files whose content is expected to continually change during normal operation of the system, such as logs and temporary e-mail files 
    * `/var/log/messages`: a log file used to store a variety of system messages and information


## systemd, systemctl, and service
* [systemctl vs service command](https://www.makeuseof.com/service-vs-systemctl-in-linux/)
* [systemd service unit configuration](https://www.freedesktop.org/software/systemd/man/255/systemd.service.html)
* [systemd service execution environment config](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
* [systemd unit configuration files (drop-in directory)](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

### Commands
* **See all services**: `sudo systemctl -t service`

### systemctl 
* [using systemctl to manage systems services](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)
* **Syntax: `sudo systemctl <command> <application>`**
* Service application actions
    * **Status**: `sudo systemctl status <application>`; **Starting**: `sudo systemctl start <application>`; **Stopping**: `sudo systemctl stop <application>`;  **Restart**: `sudo systemctl restart <application>`
    * **Start on boot**: `sudo systemctl enable <application>` 
        * **Remove from start on boot**: `sudo systemctl disable <application>`
        * Can add `--now` with `enable` / `disable` to also start / stop the service
    * Reload: `sudo systemctl reload <application>`
    * Reload config w/o restarting if possible, if not then restart: `sudo systemctl reload-or-restart <application>`
        * Some services don't support reload, so this is a good command if you're not sure if it does or doesn't 
### service
* Can do similar commands as `systemctl`^ (start, stop, restart, try-restart, reload, force-reload, status)
* **Syntax: `sudo service <application> <command>`**

### systemd 
* [systemd essentials](https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal)
* [understanding systems units and unit files (more recently updated)](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files)
* [systemd service unit files](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
* The .service file goes in `/etc/systemd/system/<service_name>.service`
* Enable on startup: `sudo systemctl enable <service_name>`
* Environment variables for service: look at [sample_systemd.service](https://github.com/robbiehume/CS-Notes/blob/main/misc/sample_systemd.service)
* Run script before starting: `ExecStartPre`; [link](https://serverfault.com/questions/1052218/executing-a-command-before-starting-a-systemd-service)

## File Descriptors, Redirects (`>`, `<`) and pipes (`|`)
### File descriptors 
1. **fd `0`: standard input (`stdin`); (`<`)**
  * **Purpose**: represents input to a program, typically from the keyboard
  * **Default stream**: reads from the keyboard or any input source
  * **Redirection**: you can redirect input from a file or another command to the standard input of a program
    * **Example**: `command < inputfile`
      * This runs `command` and provides the contents of `inputfile` as input instead of typing from the keyboard 
2. **fd `1`: standard output (`stdout`); (`>`)**
  * **Purpose**: represents normal output from a program, typically from displayed on the terminal
  * **Default stream**: reads from the keyboard or any input source
  * **Redirection**: you can redirect the standard output to a file or another output stream
    * **Example**: `command > outputfile`
      * This writes the standard output of`command` to `outputfile`, overwriting the file's contents if it exists 
3. **fd `2`: standard error (`stderr`); (`2>`)**
  * **Purpose**: represents error messages from a program
  * **Default stream**: writes errors to the terminal
  * **Redirection**: you can redirect error messages to a file, another command, or `/dev/null` to suppress them
    * **Example**: `command 2> errorfile`
      * This writes error messages to `errorfile`
4. **fd `3` and beyond: custom file descriptors**

### Redirects:
* Redirect both `stout` and `stderr` to a file: `ls /nonexistent > all_output.txt 2>&1`

## logrotate
* Should use copytruncate instead of (or with?) create so that the programs writing to the file don't potentially get thrown off with a file descriptor change 
* https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-20-04
* For a sample file look at: [/misc/sample_logrotate](https://github.com/robbiehume/CS-Notes/blob/main/misc/sample_logrotate)
    * The file goes in /etc/logrotate.d and need to set permissions to 644

## Crons
* https://phoenixnap.com/kb/how-to-list-display-view-all-cron-jobs-linux

## Hard Links vs. Symbolic (Soft) Links
* **Hard Links**: Still useful for specific tasks such as backup, file deduplication, atomic updates, and version control
* **Symbolic Links**: More versatile, can cross filesystems, link to directories, and are generally used for convenience and flexibility

| Feature                     | Hard Links                                           | Symbolic Links                                       |
|-----------------------------|-----------------------------------------------------|------------------------------------------------------|
| **Points To**               | The actual data on disk (the inode)                  | The file path (a reference to another file or directory)|
| **Effect on Deletion**      | Original file and hard link are indistinguishable; deleting one does not remove the data until all hard links are deleted | Deleting the original file breaks the link; the symbolic link becomes a "dangling" or "broken" link |
| **Cross-Filesystem Support**| Cannot span across different filesystems (must be on the same partition) | Can span across different filesystems (since it points to a path) |
| **Directory Linking**       | Cannot link to directories (except with special permissions) | Can link to directories, files, or even other symbolic links |
| **Performance**             | Slightly faster access because no path resolution is needed | Slightly slower due to the need for path resolution |
| **Use Cases**               | Backup, version control, deduplication, saving space | Shortcuts, references across filesystems, convenience |


