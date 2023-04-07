Comment multiple lines:
* Ctrl+V to enter 'visual block mode, then select first character of lines you want to comment out
* Shift+i to enter INSERT mode, then type #
* Then hit ESC

Copy lines without line numbers (due to mouse=a not allowing copy select):
* Hold Alt and start selecting from the beginning of line (for Mac, use Ctrl instead)
  * Or Shift+Alt on Windows?
* Or just turn off line numbers (`:set nonu`)
  * Add `nu` and `nnu` shortcuts in vimrc

To paste with mouse=a
* `Shift-right_click` (or Shift-<mouse scroll wheel click>)

<br/>

**Save and run script:** `:w|!%:p`

![image](https://user-images.githubusercontent.com/64663489/160405793-80e31be6-93c1-4803-9880-b63102f528a6.png)
