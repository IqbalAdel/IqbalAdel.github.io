---
title: "Basic Commands for Linux Systems and other tidbits"
date: 2026-11-30T16:25:00
categories:
  - technology
  - software
tags:
  - linux
---

I am doing an online course for Linux and using the following sections and chapters to gather my thoughts as I study along. Therefore this commit will not be as polished to read and might get edited in the future:

To run a command with administrator rights, use sudo in the beginnin like: 
``` linux
sudo apt update  
```

to clear the terminal of lines for better overview, use 

```linux
clear
```

The terminal is the graphical window that takes in user input, the shell is the program that interprets and executes user commands via the operating system's kernel.
Different kinds of terminals: 
gnome-terminal, iTerm2, Windows Terminal
Different kinds of shells: 
bash, zsh, fish, PowerShell, sh

to get into the man(ual) page of a linux command, use the man command:

```linux
man ls
```

Ctrl+F or space moves forward in the man page, Ctrl+B backwards, lower case g to the very beginning and Shift+g (Uppercase g) to the end

Use /string (any string) to search for keywords, and navigate or skip with n or Shift+n
Search for keywords in all files via
man -k "string" or just man -k keyword or apropos

Also helpful to use the help command via help or command --help
help is only usable for shell-builtin commands, --help can also support external programms
To find out which commands are which, use "type" for identification

use tab to autocomplete words in the terminal, or double tab to display similiar possible matches

use Ctrl+a and Ctrl+e to move to the beginning or end of a line

ctrl+d or exit to close the terminal
ctrl+u to remove the typed text in a line
ctrl+c stops a process and starts a new line

Access the file .bash_history to see all previously used commands in the shell (current session is not included), or simply via the command history
echo $HISTFILESIZE tells you how many commands are stored in the file, HISTSIZE for the number in memory using history

to run a specific command from history use
!number or !10
run the previous command with !!
!-number to run the nth last command
!command to run a specific command last used
--> can be dangerous to run 
!command:p to only print out the command

use ctrl+r for special search mode of previously used command

use history -d number to delete a line in history
use history -c to delete all content in history

history documentation can configured with HISTCONTROL=ignorespace or ignoredups or ignoreboth to save different commands
whitespace used before commands are usually not saved in history otherwise

changes to settings are lost after current session, and need to be saved in source file (e.g. .bashrc) to become persistent

Use HISTTIMEFORMAT to enable date and time information for commands in history

---
root working enviroment activated with sudo su -
temporary root acces with sudo su
