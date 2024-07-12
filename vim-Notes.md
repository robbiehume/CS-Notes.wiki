**Links**:
* [Mapping explanations](https://dev.to/iggredible/basic-vim-mapping-5ahj)
* [vim reference guide (intro)](https://learnbyexample.github.io/vim_reference/Introduction.html)
* [vim reference guide (normal mode)](https://learnbyexample.github.io/vim_reference/Normal-mode.html)
* Moving around in normal mode: [link1](https://vim.fandom.com/wiki/Moving_around), [link2](https://www.barbarianmeetscoding.com/boost-your-coding-fu-with-vscode-and-vim/moving-blazingly-fast-with-the-core-vim-motions/)
* VSCode vim: [medium article](https://kevinfeng-cs88.medium.com/visual-studio-code-more-like-vim-studio-code-95b6dafcadc), [GitHub README page](https://github.com/kevinfengcs88/vim-guide)
* Vue / VSCode with vim: [link](https://pragmaticpineapple.com/ultimate-vim-vue-setup/)
* [vim registers](https://www.brianstorti.com/vim-registers/)

**Cheatsheets**:
* [devhints.io](https://devhints.io/vim)
* [fprintf.net](https://www.fprintf.net/vimCheatSheet.html)
* [vim.rtorr.com](https://vim.rtorr.com/)


**Comment multiple lines**:
* Ctrl+V to enter 'visual block mode, then select first character of lines you want to comment out
* Shift+i to enter INSERT mode, then type #
* Then hit ESC

**Find and replace (like Ctrl-D in VScode)**
* [Find and replace instructions](https://medium.com/@schtoeffel/you-don-t-need-more-than-one-cursor-in-vim-2c44117d51db)
* [Find and replace details](https://mmmnnnmmm.com/vim-repeatedly-find-replace-text-with-cgn.html)
* Search for a word, highlight and delete it, then replace it, enter Normal mode and press `.` to replace the next occurrence
* Can press `n` to go to the next highlighted occurrence and skip the current one without replacing it  

**Find and replace current or multiple lines** ([Link](https://www.baeldung.com/linux/vim-search-replace))
* **Current line**: `s/<search_term>/<replace_term>/g`
* **Current line and n-1 lines after**: `s/<search_term>/<replace_term>/g n`
* **Range of lines**: `start_line_number, end_line_number s/<search_term>/<replace_term>/g`



**Copy lines without line numbers (due to mouse=a not allowing copy select):**
* Hold Alt and start selecting from the beginning of line (for Mac, use Ctrl instead)
  * Or Shift+Alt on Windows?
* Or just turn off line numbers (`:set nonu`)
  * Add `nu` and `nnu` shortcuts in vimrc

**To paste with mouse=a**
* `Shift-right_click` (or Shift-\<mouse scroll wheel click\>)

<br/>

**Save and run script:** `:w|!%:p`

![image](https://user-images.githubusercontent.com/64663489/160405793-80e31be6-93c1-4803-9880-b63102f528a6.png)

**Stop and resume vim**: 
    * Stop: `Ctrl-Z`
    * Resume: `fg`

**To 'unset' an option, just do** `:set <option>!`

**Replace all tabs with spaces**: `:%retab`
    * Must have: `set expandtab ts=4 sw=4 ai`

**To indent multiple lines**: enter visual mode then select the lines the do `>`
    * Can do `2>` or any other number to do multiple tabs
    * Can also just do `2>>` (no visual mode) to tab 2 lines starting from the current one (current + next)

## Keyboard shortcuts
* `I` (in normal mode): insert before the first non-blank character of the line
* `S` (in normal mode): forward delete one character and enter insert mode
* `*` (in normal mode): go to next occurrence of word
* `Ctrl-R-"` (in insert mode): paste from vim register
* `".[p / P]` (in normal mode): paste last inserted text
* `x / X` (in normal mode): delete one character forward / back and stay in normal mode
* `Ctrl-V`: record keystroke to get exact key binding
    * Example: converts "Ctrl-S" to "^S"
* Move between tabs: [link](https://superuser.com/questions/410982/in-vim-how-can-i-quickly-switch-between-tabs)

## CLI commands
* `:register`: see the current values of all the registers

## vimdiff
* `Ctrl-W-W`: move between windows
* `Ctrl-W-=`: set window sizes equal 
* When `:set mouse=a` is set, you can use the mouse to move the divider 



