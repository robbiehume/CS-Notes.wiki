[OS history timeline](https://www.quora.com/What-is-the-difference-between-Linux-Unix-Mac-and-Windows)

[Unix Evolution Tree](https://en.wikipedia.org/wiki/History_of_Unix)

[Unix vs Linux](https://opensource.com/article/18/5/differences-between-linux-and-unix)

[GNU / Linux / BSD history explanation](https://www.reddit.com/r/linuxquestions/comments/1dcvvrx/comment/l80xpdi)

## Unix vs Linux
### Unix
* Developed by Bell Labs in mid-1960s, led by Ken Thompson and Dennis Ritchie 
* Many of its concepts were derivative of its predecessor (Multics), but it was instead written in C so it could be more portable 
* The problem was that Unix was owned by AT&T and wasn't open source
* **BSD** (Berkeley Software Distribution):
    * Initially created as an add-on to to AT&T's Unix
    * Eventually was released as open source under the now-familiar BSD license 
    * macOS is a BSD-derivative

### Linux
* Linux is a kernel, but Linux as referred to today is actually considered GNU/Linux
* Richard Stallman was looking to create a FOSS alternative to Unix and working on utilities and programs under the GNU umbrella
    * GNU also tried to create a kernel but was proving to be difficult and a FOS OS wouldn't be possible without out a kernel
* Then came Linux created by Linus Torvaldes who was creating a FOSS kernel that worked like Unix and combined with some GNU utilities / tools created the complete OS
* Linux distributions were made possible with the components of GNU, the Linux kernel, MIT's X-Windows GUI, and other BSD components that could be used under the open source BSD license


## Linux Distributions
### Red Hat-based
[Fedora vs RHEL vs CentOS](https://danielmiessler.com/study/fedora_redhat_centos/)

[CentOS Changes](https://www.cbtnuggets.com/blog/certifications/open-source/why-centos-linux-is-going-away)
* Originally the development cycle was Fedora --> RHEL --> CentOS Linux
    * Now it will be Fedora --> CentOS Stream --> RHEL 

Distros:
* **RHEL** (Red Hat Enterprise Linux)
    * Red Hat's commercial offering, it replaced the initial Red Hat [Commercial] Linux
* **CentOS 8** (Community Enterprise Operating System)
    * Basically a free version of the stable release of RHEL
    * CentOS 8 discontinued support in favor of CentOS Stream
* **CentOS Stream** 
    * Is a rolling-release distro for RHEL which acts as a gateway between Fedora and RHEL
        * Instead of a stable release, it'll now be based on the RHEL development branch
* **Fedora**
    * FOSS, managed by Fedora Project and sponsored by Red Hat
* **Rocky Linux**
    * Meant to be the unofficial successor to CentOS
* **openSUSE**

Package managers:
* rpm, yum, **dnf**
    

### Debian-based
[Debian vs Ubuntu](https://itsfoss.com/debian-vs-ubuntu/)

Distros:
* **Debian**
* **Ubuntu**
    * Derived from Debian
    * Uses the same package management system and a lot of the same packages as Debian, but also adds some additional packages and changes

Package managers:
* dpkg, **apt** 
* Search for package name by keyword: `apt-cache search --names-only <keyword>`

### FreeBSD
* Technically not a Linux distro, it is an indirect descendant of AT&T Unix via the BSD
