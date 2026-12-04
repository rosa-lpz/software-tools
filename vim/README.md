# Vim

## Quick reference

| Command            | Description                                  |
| ------------------ | -------------------------------------------- |
| `:w`               | Save the file                                |
| `:w filename`      | Save a copy under another name               |
| `:saveas filename` | Save under a new name and keep editing it    |
| `:up`              | Save only if there are unsaved changes       |
| `:wq`              | Save and quit                                |
| `:wq!`             | Save and quit, overriding the read-only flag |
| `:x`               | Save (if changed) and quit                   |
| `ZZ`               | Save (if changed) and quit (shortcut)        |
| `:q`               | Quit (only if no unsaved changes)            |
| `:q!`              | Quit and discard changes                     |
| `ZQ`               | Quit and discard changes (shortcut)          |
| `:wa`              | Save all open buffers                        |
| `:qa`              | Quit all buffers                             |
| `:qa!`             | Quit all buffers, discard changes            |
| `:wqa`             | Save all and quit                            |
| `:w !sudo tee %`   | Save a read-only file with sudo              |

## Save file

To save a file and exit Vim, press `Esc`, type `:wq`, and press Enter. To quit without saving, use `:q!` instead. This guide explains how to save a file in Vim, quit the editor, and handle common situations like read-only files.

## Exit Vim

If you're in `vi` or `vim` and need to get out—with or without saving your changes—here's how:

* First, press the Esc key a few times. This will ensure `vi` is out of Insert mode and in Command mode.                        
* Second, type `:q!` and press Enter. This tells `vi` to quit without saving any changes. (If you do want to save your changes, type `:wq` instead.)                        



# References

* https://www.howtogeek.com/411210/how-to-exit-the-vi-or-vim-editor/
* https://linuxize.com/post/how-to-save-file-in-vim-quit-editor/