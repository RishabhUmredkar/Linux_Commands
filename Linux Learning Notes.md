# 🐧 Linux Learning Notes
**By Rishabh Umredkar**

---

## 📑 Index

**Day 1: Terminal, Shell & Core Concepts**
  1. [Why Terminal?](#1-why-terminal)
  2. [Shell](#2-shell)
  3. [Root User & Root Folder](#3-root-user--root-folder)
  4. [Environment Variables](#4-environment-variables)

**Day 2: Essential File Commands**
  5. [echo](#5-echo)
  6. [cat](#6-cat)
  7. [tac](#7-tac)
  8. [touch](#8-touch)
  9. [nano](#9-nano)
  10. [wc](#10-wc)

**Day 3: Navigation & File Management**
  11. [ls and ls -R](#11-ls-and-ls--r)
  12. [cd](#12-cd)
  13. [pwd](#13-pwd)
  14. [mkdir](#14-mkdir)
  15. [cp](#15-cp)
  16. [tr](#16-tr)

**Day 4: Search & Filter Commands**
  17. [grep](#17-grep)
  18. [find](#18-find)
  19. [locate](#19-locate)
  20. [Regex (Regular Expressions)](#20-regex-regular-expressions)
  21. [cut](#21-cut)

**Day 5: System & User Management**
  22. [sudo](#22-sudo)
  23. [man](#23-man)
  24. [which](#24-which)
  25. [uname](#25-uname)
  26. [useradd & userdel](#26-useradd--userdel)
  27. [File Permissions & chmod](#27-file-permissions--chmod)

**Day 6: System Monitoring**
  28. [top](#28-top)
  29. [htop](#29-htop)
  30. [free](#30-free)
  31. [vmstat](#31-vmstat)
  32. [df](#32-df)
  33. [kill](#33-kill)
  34. [id](#34-id)
  35. [netstat](#35-netstat)

**Day 7: Advanced Commands & Concepts**
  36. [history](#36-history)
  37. [alias](#37-alias)
  38. [wget](#38-wget)
  39. [zcat](#39-zcat)
  40. [Soft Link & Hard Link](#40-soft-link--hard-link)
  41. [Terminal Shortcuts](#41-terminal-shortcuts)

[📝 Summary](#-summary)

---

## Day 1: Terminal, Shell & Core Concepts

### 1. Why Terminal?

The terminal is a text-based interface where you type commands to talk to Linux directly. Unlike GUI (clicking icons), the terminal gives you **speed**, **power**, and **full control**.

#### 1.1. GUI vs Terminal

| Feature | GUI | Terminal |
|---|---|---|
| Rename 1000 files | 😫 Click each one | ✅ One command |
| Servers | Not available | ✅ Only option |
| Automation | Hard | ✅ Easy with scripts |
| Control | Limited | ✅ Full control |

> 💡 **Tip:** Real-world Linux servers (like cloud/AWS) have **no GUI** — terminal is the only way to control them!

---

### 2. Shell

The shell is the **middleman** between you and Linux. It reads your commands and sends them to the operating system.

#### 2.1. How Shell Works

```
YOU → type command → SHELL → talks to → LINUX (OS)
```

#### 2.2. Types of Shells

| Shell | Description |
|---|---|
| `bash` | Most popular, default in most Linux |
| `sh` | Older, basic shell |
| `zsh` | Modern, used in Mac & some Linux |
| `fish` | Beginner friendly, colorful |

> 💡 **Tip:** **Terminal** = The window you see. **Shell** = The program running INSIDE that window. The terminal is the glass, the shell is the juice! 🧃

---

### 3. Root User & Root Folder

#### 3.1. Root User

Root is the **most powerful user** on Linux. It has unlimited access to everything.

```bash
whoami          # shows your current username
sudo whoami     # shows 'root' — you have root power!
```

#### 3.2. Root Folder `/`

The top-most folder in Linux. Everything starts from here.

```
/              ← Root folder (top of everything)
├── home       ← Where normal users live
├── etc        ← Settings/config files
├── bin        ← Commands/programs
└── var        ← Logs and variable data
```

#### 3.3. Spotting Root in Terminal

```bash
user@linux:~$        # Dollar sign  = Normal user
root@linux:~#        # Hash sign    = Root user (boss mode 👑)
```

> 💡 **Tip:** Root can do ANYTHING — including accidentally breaking the system! Never run as root unless necessary. Use `sudo` instead!

---

### 4. Environment Variables

Environment variables are like **sticky notes** your system keeps for itself — storing important information that programs can use anytime.

#### 4.1. Common Environment Variables

| Variable | What it stores |
|---|---|
| `HOME` | Your home folder location |
| `USER` | Your username |
| `PATH` | Where Linux looks for commands |
| `SHELL` | Which shell you are using |
| `PWD` | Your current folder location |

#### 4.2. Reading Variables

```bash
echo $HOME      # prints your home folder path
echo $USER      # prints your username
echo $SHELL     # prints your shell path
echo $PATH      # prints all command search paths
env             # shows ALL environment variables
printenv        # also shows all environment variables
```

#### 4.3. Creating Variables

```bash
myname=Rishabh          # temporary variable (disappears when terminal closes)
echo $myname            # prints: Rishabh
export myname=Rishabh   # permanent variable (add to .bashrc to make it stick)
```

#### 4.4. The PATH Variable

```bash
echo $PATH
# Output: /usr/bin:/usr/local/bin:/home/rishabh/.local/bin
```

When you type `git` or `ls`, Linux searches through all folders listed in PATH to find the program.

> 💡 **Tip:** PATH is like a **map** that tells Linux where to look for commands! 🗺️

---

## Day 2: Essential File Commands

### 5. echo

`echo` simply **prints text to the screen** — like a parrot that repeats whatever you say! 🦜

#### 5.1. Basic Usage

```bash
echo Hello Rishabh              # prints: Hello Rishabh
echo "I am learning Linux"      # prints with quotes
echo $USER                      # prints variable value
echo $PWD                       # prints current folder
```

#### 5.2. Writing to Files

```bash
echo "Hello World" > myfile.txt     # creates file and writes (OVERWRITES!)
echo "Second line" >> myfile.txt    # adds to end of file (SAFE)
```

#### 5.3. Special Flags

```bash
echo -e "Line 1\nLine 2\nLine 3"   # -e allows special characters, \n = new line
echo -n "No newline here"           # -n = no newline at end
```

> 💡 **Tip:** `>` **overwrites** (dangerous! deletes old content). `>>` **appends** (safe, adds to end). Always double-check which one you're using!

---

### 6. cat

`cat` stands for **concatenate**. Simply — show what's inside a file, like opening a book and reading it aloud.

#### 6.1. Reading Files

```bash
cat myfile.txt              # read a file
cat -n myfile.txt           # read with line numbers
cat file1.txt file2.txt     # read multiple files at once
```

#### 6.2. Creating & Writing Files

```bash
cat > newfile.txt           # create new file (type content, then Ctrl+D to save)
cat file1.txt > file2.txt   # copy file1 content into file2
cat file1.txt >> file2.txt  # append file1 content to end of file2
cat f1.txt f2.txt > combined.txt   # combine two files into one
```

> 💡 **Tip:** For very large files, don't use `cat` — it floods the terminal! Use `less` (scroll up/down), `head` (first 10 lines), or `tail` (last 10 lines) instead.

---

### 7. tac

`tac` is `cat` spelled **backwards** — and it does the exact opposite! Reads files from **bottom to top**.

#### 7.1. Basic Usage

```bash
cat test.txt    # prints: Line1, Line2, Line3, Line4, Line5
tac test.txt    # prints: Line5, Line4, Line3, Line2, Line1
```

#### 7.2. Real World Uses

```bash
tac /var/log/syslog             # see newest log entries first
history | tac                   # see most recent commands first
tac logfile.txt | grep "error"  # find newest errors first
tac test.txt > reversed.txt     # save reversed file
```

> 💡 **Tip:** Log files add new lines at the **bottom**. Use `tac` to see newest events first without scrolling!

---

### 8. touch

`touch` creates a **new empty file** instantly — like placing a blank sheet of paper on the table.

#### 8.1. Basic Usage

```bash
touch myfile.txt                        # create one empty file
touch file1.txt file2.txt file3.txt     # create multiple files at once
touch Documents/myfile.txt              # create file inside a folder
```

#### 8.2. File Types

```bash
touch index.html    # HTML file
touch style.css     # CSS file
touch script.js     # JavaScript file
touch app.py        # Python file
touch README.md     # Markdown file
```

#### 8.3. Special Behavior

- If file **doesn't exist** → creates new empty file ✅
- If file **already exists** → only updates the timestamp (does NOT overwrite!) ✅

> 💡 **Tip:** `touch` vs `echo` vs `cat` for creating files: Use `touch` for empty files, `echo "text" > file` for files with one line, `cat > file` for files with multiple lines typed interactively.

---

### 9. nano

`nano` is a **simple text editor** inside the terminal — like Notepad but in the terminal window!

#### 9.1. Opening Files

```bash
nano myfile.txt         # open/create a file in nano
nano ~/.bashrc          # edit your bash settings
```

#### 9.2. Nano Keyboard Shortcuts

| Key | Action |
|---|---|
| `Ctrl + O` | Save the file |
| `Enter` | Confirm filename |
| `Ctrl + X` | Exit nano |
| `Ctrl + End` | Go to bottom of file |
| `Ctrl + Home` | Go to top of file |
| `Ctrl + W` | Search for a word |

> 💡 **Tip:** Use `nano` for writing multiple lines or editing existing files. Use `echo` for quick one-liners. Nano is the best beginner text editor! 😊

**Q: What is the difference between echo and nano?**
- `echo` = writes **outside** the file, one line at a time, blind writing
- `nano` = opens **inside** the file, you see everything as you type, can edit freely

---

### 10. wc

`wc` stands for **Word Count** — counts lines, words, and characters in a file.

#### 10.1. Basic Usage

```bash
wc myfile.txt       # shows: lines  words  characters  filename
# Example output: 5  12  64  myfile.txt
```

#### 10.2. Specific Counts

```bash
wc -l myfile.txt    # count lines only (most used!)
wc -w myfile.txt    # count words only
wc -c myfile.txt    # count characters only
wc file1 file2      # count multiple files (shows total at bottom)
```

#### 10.3. Using with Pipe

```bash
ls | wc -l                      # how many files in current folder?
ps aux | wc -l                  # how many processes running?
cat /etc/passwd | wc -l         # how many users exist?
grep "error" logfile | wc -l    # how many errors in log?
find . -name "*.java" | wc -l   # how many java files in project?
```

> 💡 **Tip:** `wc -l` is one of the most used combinations! Pipe anything into it to count results.

---

## Day 3: Navigation & File Management

### 11. ls and ls -R

`ls` lists files and folders. `-R` makes it **recursive** — shows everything inside all subfolders too.

#### 11.1. Basic ls

```bash
ls              # list files in current folder
ls Downloads    # list files in specific folder
ls -l           # long format (shows details: size, date, permissions)
ls -a           # show hidden files too (files starting with .)
ls -h           # human readable sizes (KB, MB, GB)
ls -la          # long format + hidden files
```

#### 11.2. ls -R (Recursive)

```bash
ls -R           # show everything in all subfolders
ls -R Downloads # show everything inside Downloads
ls -Rla         # recursive + detailed + hidden files
```

#### 11.3. Common ls Flags

| Flag | Meaning |
|---|---|
| `-l` | Long format (details) |
| `-a` | Show hidden files |
| `-h` | Human readable sizes |
| `-R` | Recursive |
| `-t` | Sort by time |
| `-r` | Reverse order |

> 💡 **Tip:** `-R` means recursive — it "opens every box inside every box" and shows ALL contents! Use carefully on large directories.

---

### 12. cd

`cd` stands for **Change Directory** — navigate into folders.

```bash
cd Downloads                    # go into Downloads folder
cd ..                           # go back one folder
cd ../..                        # go back two folders
cd ~                            # go to home folder
cd /                            # go to root folder
cd ~/Rishabh/Finodyn/baas-finodocs-service   # jump directly to deep path
```

> 💡 **Tip:** Instead of typing `cd ../../../../../../..` to go back many levels, just use the **full path**: `cd ~/Rishabh/Finodyn/baas-finodocs-service` — jump directly! ⚡

---

### 13. pwd

`pwd` stands for **Print Working Directory** — shows where you currently are.

```bash
pwd
# Output: /home/rishabh
```

> 💡 **Tip:** Always use `pwd` when you're lost in the terminal! It shows your exact current location.

---

### 14. mkdir

`mkdir` stands for **Make Directory** — create new folders.

#### 14.1. Basic Usage

```bash
mkdir photos                        # create one folder
mkdir photos videos music           # create multiple folders at once
mkdir photos/holidays               # create folder inside folder (photos must exist!)
```

#### 14.2. Important Flags

```bash
mkdir -p photos/holidays/2024       # create nested folders (even if parents don't exist!)
mkdir -v photos videos              # verbose — show what's being created
mkdir -pv photos/holidays/2024      # nested + show progress
```

#### 14.3. Real World Example

```bash
mkdir -p myproject/src myproject/images myproject/docs
# Creates:
# myproject/
# ├── src/
# ├── images/
# └── docs/
```

> 💡 **Tip:** `-p` means **parents** — it creates ALL parent folders needed. Use `-pv` to see each folder being created!

---

### 15. cp

`cp` stands for **Copy** — like Ctrl+C and Ctrl+V but in terminal.

#### 15.1. Basic Usage

```bash
cp myfile.txt myfile_backup.txt         # copy and rename (duplicate)
cp myfile.txt Downloads/                # copy to another folder
cp myfile.txt Documents/newname.txt     # copy AND rename at same time
cp file1.txt file2.txt file3.txt Downloads/  # copy multiple files
```

#### 15.2. Copying Folders

```bash
cp -r myfolder/ Downloads/      # MUST use -r for folders! (-r = recursive)
cp -rv myproject/ backup/       # copy folder + show progress
```

#### 15.3. Safety Flags

```bash
cp -i myfile.txt Downloads/     # ask before overwriting (-i = interactive)
cp -u myfile.txt Downloads/     # copy only if source is newer (-u = update)
cp -v myfile.txt Downloads/     # show what's being copied (-v = verbose)
```

> 💡 **Tip:** Always use `cp -i` when you're unsure — it asks before overwriting! Without `-r` for folders, cp gives: `cp: myfolder is a directory (not copied)` ❌

**cp vs mv vs rm:**

| Command | Meaning | Original file? |
|---|---|---|
| `cp` | Copy | ✅ Original stays |
| `mv` | Move | ❌ Original is gone |
| `rm` | Remove | ❌ Original deleted |

---

### 16. tr

`tr` stands for **translate** — replace, delete, or squeeze characters. Like Find and Replace but for single characters.

#### 16.1. Basic Usage

```bash
echo "hello" | tr 'l' 'r'              # replace l with r → herro
echo "hello rishabh" | tr 'a-z' 'A-Z' # lowercase to UPPERCASE
echo "HELLO" | tr 'A-Z' 'a-z'         # UPPERCASE to lowercase
```

#### 16.2. Flags

```bash
echo "hello" | tr -d 'l'              # delete all l's → heo
echo "my age is 20" | tr -d '0-9'     # delete all numbers
echo "one two three" | tr ' ' '\n'    # replace spaces with newlines
echo "hellooooo" | tr -s 'o'          # squeeze repeated o's → hello
```

#### 16.3. Swap Case (Your Question! 😄)

```bash
echo "Rishabh" | tr 'a-zA-Z' 'A-Za-z'
# Output: rISHABH  ✅
```

> 💡 **Tip:** `tr` cannot read files directly — always use it with pipe `|` or `<`. The `|` (pipe) sends output of one command as input to the next!

---

## Day 4: Search & Filter Commands

### 17. grep

`grep` stands for **Global Regular Expression Print** — search for words or patterns INSIDE files. One of the top 5 most used Linux commands!

#### 17.1. Basic Usage

```bash
grep "Rishabh" myfile.txt           # search for word in file
grep -i "rishabh" myfile.txt        # case insensitive search
grep -n "rishabh" myfile.txt        # show line numbers
grep -r "hello" .                   # search in ALL files recursively
grep -v "hello" myfile.txt          # show lines that DON'T have the word
grep -c "hello" myfile.txt          # count matching lines
grep -o "hello" myfile.txt          # show only the matching word
```

#### 17.2. Context Flags

```bash
grep -A 2 "hello" myfile.txt    # show 2 lines AFTER match
grep -B 2 "hello" myfile.txt    # show 2 lines BEFORE match
grep -C 2 "hello" myfile.txt    # show 2 lines BEFORE AND AFTER match
```

#### 17.3. Using grep with Pipe

```bash
ps aux | grep chrome            # find chrome processes
history | grep "sudo"           # find all sudo commands
ls -l | grep ".txt"             # show only txt files
```

#### 17.4. grep in Your Java Project

```bash
grep -r "Controller" .          # find all files with "Controller"
grep -rn "public void" .        # find methods with line numbers
grep -rc "import" .             # count imports per file
```

> 💡 **Tip:** `grep` finds words INSIDE files. `find` and `locate` find FILE NAMES. Remember: grep = content search, find/locate = file name search!

---

### 18. find

`find` is the **most powerful search command** — searches live through every folder like a detective! 🕵️

#### 18.1. Basic Syntax

```bash
find WHERE -CONDITION
find /home -name "hello.txt"    # find by name starting from /home
find . -name "myfile.txt"       # find in current folder (. = here)
find . -iname "myfile.txt"      # case insensitive name search
```

#### 18.2. Filter by Type

```bash
find . -type f              # find only FILES (f = file)
find . -type d              # find only FOLDERS (d = directory)
find . -name "*.java"       # find all java files
find . -name "*.txt"        # find all text files
```

#### 18.3. Filter by Size

```bash
find . -size +10M       # files bigger than 10MB
find . -size -1M        # files smaller than 1MB
find . -size 5M         # files exactly 5MB
```

Size units: `k` = KB, `M` = MB, `G` = GB

#### 18.4. Filter by Time

```bash
find . -mtime -1        # modified in last 1 day
find . -mtime +7        # modified more than 7 days ago
find . -empty           # find empty files or folders
```

#### 18.5. Find and Execute Commands

```bash
find . -name "*.txt" -delete                    # find and DELETE all txt files ⚠️
find . -name "*.txt" -exec cat {} \;            # find and run cat on each
find . -name "*.java" -exec echo "=== {} ===" \; -exec cat {} \;   # print with filename header
```

> 💡 **Tip:** `find` is slower than `locate` but ALWAYS accurate and way more powerful. Use `find` when you need filters (size, time, type). Use `locate` for quick name searches.

---

### 19. locate

`locate` uses a **database index** to find files super fast — like a library catalogue.

#### 19.1. Basic Usage

```bash
locate hello.txt            # find file instantly
locate *.txt                # find all text files
locate -i hello.txt         # case insensitive search
locate -n 5 *.txt           # show only first 5 results
locate -c *.txt             # count results only (not filenames)
```

#### 19.2. Updating the Database

```bash
sudo updatedb               # MUST run this to find newly created files!
```

> 💡 **Tip:** `locate` won't find files created after the last `updatedb` run. Always run `sudo updatedb` before searching for new files!

**locate vs find:**

| | `locate` | `find` |
|---|---|---|
| Speed | ⚡ Super fast | 🐢 Slower |
| New files | ❌ Needs updatedb | ✅ Always finds |
| Filters (size, time) | ❌ | ✅ |

---

### 20. Regex (Regular Expressions)

Regex is NOT a command — it's a **pattern language** used inside commands like `grep`, `sed`, `awk`.

#### 20.1. Basic Patterns

| Pattern | Meaning | Example |
|---|---|---|
| `.` | Any single character | `h.t` = hat, hot, hit |
| `^` | Start of line | `^Hello` = lines starting with Hello |
| `$` | End of line | `Linux$` = lines ending with Linux |
| `*` | Zero or more | `lo*` = l, lo, loo |
| `+` | One or more | `lo+` = lo, loo (not l) |
| `?` | Zero or one | `lo?` = l or lo only |
| `[abc]` | Any of these chars | `[aeiou]` = any vowel |
| `[^abc]` | NOT these chars | `[^aeiou]` = consonants |
| `[a-z]` | Range | any lowercase letter |
| `[0-9]` | Number range | any digit |
| `{n}` | Exactly n times | `[0-9]{10}` = 10 digits |

#### 20.2. Using Regex with grep

```bash
grep "^[A-Z]" myfile.txt                       # lines starting with capital
grep "Linux$" myfile.txt                        # lines ending with Linux
grep "[0-9]" myfile.txt                         # lines with any number
grep "^$" myfile.txt                            # empty lines
grep -E "[a-zA-Z]+@[a-zA-Z]+\.[a-zA-Z]+" f     # email pattern
grep -E "[0-9]{10}" myfile.txt                  # 10 digit phone numbers
```

#### 20.3. grep Regex Modes

| Flag | Mode |
|---|---|
| `grep "pattern"` | Basic regex |
| `grep -E "pattern"` | Extended regex (more powerful) |
| `grep -P "pattern"` | Perl regex (most powerful) |

> 💡 **Tip:** Start simple with `^` `$` `.` `[]` first, then slowly learn the rest. Regex looks scary at first but becomes very powerful!

---

### 21. cut

`cut` extracts **specific parts** from each line of text — like picking specific columns from a table.

#### 21.1. Cut by Character Position

```bash
echo "Rishabh" | cut -c1        # get 1st character → R
echo "Rishabh" | cut -c1-3      # get characters 1 to 3 → Ris
echo "Rishabh" | cut -c2-4      # get characters 2 to 4 → ish
```

#### 21.2. Cut by Delimiter

```bash
echo "rishabh:1000:admin" | cut -d: -f1    # get field 1 → rishabh
echo "rishabh:1000:admin" | cut -d: -f2    # get field 2 → 1000
echo "rishabh:1000:admin" | cut -d: -f1,3  # get fields 1 and 3
```

#### 21.3. Real World Example

```bash
cat /etc/passwd | cut -d: -f1       # get all usernames
cat /etc/passwd | cut -d: -f1,3     # get usernames and user IDs
```

> 💡 **Tip:** `-d` sets the delimiter (separator), `-f` selects which field number to get. Fields are numbered starting from 1!

---

## Day 5: System & User Management

### 22. sudo

`sudo` stands for **Super User DO** — run a command with root (boss) power temporarily.

#### 22.1. Basic Usage

```bash
sudo apt install vlc            # install software with root power
sudo apt update                 # update package list
sudo apt upgrade                # upgrade all software
sudo rm /etc/somefile           # delete system file
sudo nano /etc/hosts            # edit system config
```

#### 22.2. sudo Variations

```bash
sudo command        # run ONE command as root
sudo su             # switch to root user completely
sudo -i             # login as root fully
sudo !!             # run LAST command with sudo (super useful!)
```

#### 22.3. Without vs With sudo

```bash
apt install vlc     # Error: Permission denied ❌
sudo apt install vlc # Works! ✅
```

> 💡 **Tip:** Got "Permission denied"? Just type `sudo !!` — it reruns your last command with sudo! `!!` means "last command". sudo remembers your password for **15 minutes** — no need to retype!

---

### 23. man

`man` stands for **Manual** — the built-in instruction manual for every Linux command.

#### 23.1. Basic Usage

```bash
man ls          # open manual for ls
man cp          # open manual for cp
man grep        # open manual for grep
```

#### 23.2. Navigating the Manual

| Key | Action |
|---|---|
| `Space` | Next page |
| `b` | Back one page |
| `↑↓` | Scroll line by line |
| `q` | **Quit** manual |
| `/word` | Search for a word |
| `n` | Go to next search result |

#### 23.3. Quick Help Commands

```bash
whatis ls           # one-line summary of ls
whatis cp           # one-line summary of cp
man -k copy         # find all commands related to "copy"
```

> 💡 **Tip:** Before Googling a Linux command, try `man commandname` first — Linux has the answer built in! Press `q` to exit the manual.

---

### 24. which

`which` tells you **where a program is installed** on your system.

```bash
which git           # shows: /usr/bin/git (if installed)
which python3       # shows path to python3
which ls            # shows: /usr/bin/ls
```

**Q: Why not use `where` like in Windows?**
`where` is a Windows/CMD command. In Linux, use `which` instead!

| Purpose | Windows | Linux |
|---|---|---|
| Find program location | `where git` | `which git` |
| List files | `dir` | `ls` |
| Clear screen | `cls` | `clear` |

> 💡 **Tip:** If `which git` returns nothing — git is NOT installed. If it shows a path — git IS installed!

---

### 25. uname

`uname` stands for **Unix Name** — shows information about your system (like a computer ID card).

#### 25.1. Basic Usage

```bash
uname           # just shows "Linux"
uname -a        # shows EVERYTHING (most used!)
uname -r        # kernel version
uname -n        # hostname (computer name)
uname -m        # CPU type
uname -s        # OS name
uname -o        # operating system
```

#### 25.2. Understanding `uname -a` Output

```
Linux  Rishabh  5.15.0-91-generic  #101-Ubuntu  x86_64  GNU/Linux
  ↑       ↑            ↑               ↑            ↑        ↑
 OS    Hostname   Kernel version    Extra info    CPU type   OS type
```

#### 25.3. CPU Types

| Output | Meaning |
|---|---|
| `x86_64` | 64-bit Intel/AMD processor |
| `i386` | 32-bit processor (old) |
| `aarch64` | 64-bit ARM (Raspberry Pi) |

#### 25.4. Related Commands

```bash
lsb_release -a          # Ubuntu/Debian version details
cat /etc/os-release     # full OS details
nproc                   # number of CPUs
arch                    # CPU architecture
```

> 💡 **Tip:** DevOps engineers use `uname -r` to check kernel version before installing software. Always check your architecture (`uname -m`) before downloading packages!

---

### 26. useradd & userdel

Linux supports multiple users. As admin you can add, delete, and manage users.

#### 26.1. Adding Users

```bash
sudo adduser john               # RECOMMENDED for beginners — interactive, creates home folder, sets password
sudo useradd -m -s /bin/bash john  # basic method — need to set password separately
sudo passwd john                # set/change password for user
```

**adduser vs useradd:**

| | `useradd` | `adduser` |
|---|---|---|
| Home folder | ❌ Manual | ✅ Auto created |
| Password | ❌ Manual | ✅ Asks you |
| Beginner friendly | ❌ | ✅ |

#### 26.2. Deleting Users

```bash
sudo userdel john               # delete user (keeps home folder)
sudo userdel -r john            # delete user AND home folder ✅
sudo deluser --remove-home john # friendlier version
```

#### 26.3. User Management

```bash
sudo usermod -aG sudo john      # give john sudo power
sudo usermod -L john            # lock user (disable login) 🔒
sudo usermod -U john            # unlock user ✅
su username                     # switch to another user
whoami                          # see current username
who                             # see all logged in users
cat /etc/passwd                 # see all users
cat /etc/passwd | grep john     # find specific user
```

> 💡 **Tip:** Always use `adduser` to create users (friendly). Use `userdel -r` to delete (removes everything). Always use `sudo` for user management!

---

### 27. File Permissions & chmod

#### 27.1. Understanding Permissions

Every file has permissions for 3 types of users:

```
-rwxrw-r--
↑└──┘└──┘└──┘
│  │   │   └── Others permissions
│  │   └── Group permissions
│  └── Owner permissions
└── File type (- = file, d = directory)
```

| Letter | Permission | Number |
|---|---|---|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |
| `-` | None | 0 |

#### 27.2. Calculating Permission Numbers

```
rwx = 4+2+1 = 7    (full permission)
rw- = 4+2+0 = 6    (read and write)
r-- = 4+0+0 = 4    (read only)
--- = 0+0+0 = 0    (no permission)
```

#### 27.3. chmod — Change Permissions

```bash
chmod 777 myfile.txt        # everyone full access ⚠️
chmod 755 myfile.txt        # owner all, others read/execute
chmod 644 myfile.txt        # owner read/write, others read only
chmod 600 myfile.txt        # only owner read/write (private!)
chmod 400 myfile.txt        # only owner read (read only)
chmod +x script.sh          # add execute permission (make runnable)
chmod -w myfile.txt         # remove write permission
chmod u+x myfile.txt        # add execute for owner only
chmod o-rwx myfile.txt      # remove all permissions from others
chmod -R 755 myfolder/      # recursive — apply to all files in folder
```

#### 27.4. Common Permission Numbers

| Number | Use case |
|---|---|
| `777` | ⚠️ Everyone full access (dangerous!) |
| `755` | Programs, scripts |
| `644` | Normal files |
| `600` | Private files, .env files |
| `400` | Read-only files |

#### 27.5. chown — Change Owner

```bash
chown rishabh myfile.txt            # change owner
chown rishabh:rishabh myfile.txt    # change owner and group
sudo chown root myfile.txt          # make root the owner
```

#### 27.6. Viewing Permissions

```bash
ls -l               # see permissions of all files
ls -l myfile.txt    # see permissions of specific file
ls -li              # see permissions with inode numbers
```

> 💡 **Tip:** Always give **minimum permissions needed**! Don't use `777` unless absolutely necessary. For scripts, use `chmod +x script.sh`. For secret files (.env, passwords), use `chmod 600`.

---

## Day 6: System Monitoring

### 28. top

`top` shows what's happening inside your computer **right now** — like Task Manager in Windows but in terminal, live updating every second!

#### 28.1. Basic Usage

```bash
top                     # open live system monitor
top -u rishabh          # show only your processes
top -d 5                # refresh every 5 seconds
top -b -n 1 > status.txt  # save system status to file
```

#### 28.2. Understanding top Output

```
top - 23:20:09 up 10:52, 1 user, load average: 1.75, 1.48, 1.19
```

| Part | Meaning |
|---|---|
| `23:20:09` | Current time |
| `up 10:52` | System running for 10 hrs 52 mins |
| `1 user` | One user logged in |
| `load average: 1.75, 1.48, 1.19` | CPU load: last 1 min, 5 min, 15 min |

**Load Average Rule:** If load > number of CPUs → system is overloaded!
```bash
nproc       # check how many CPUs you have
```

#### 28.3. Shortcuts Inside top

| Key | Action |
|---|---|
| `q` | Quit |
| `k` | Kill a process |
| `M` | Sort by memory usage |
| `P` | Sort by CPU usage |
| `1` | Show each CPU separately |
| `h` | Help |

> 💡 **Tip:** Your load average was `1.75, 1.48, 1.19` — trending UP 📈. Run `nproc` to check if this is too high for your system!

---

### 29. htop

`htop` is a **colorful, interactive** version of top — much more beginner friendly!

```bash
sudo apt install htop   # install first
htop                    # run it
```

| Key | Action |
|---|---|
| `F3` | Search process |
| `F6` | Sort by column |
| `F9` | Kill process |
| `F10` | Quit |
| `u` | Filter by user |

> 💡 **Tip:** htop supports **mouse clicks** — you can click on processes! Always prefer `htop` over `top` when available.

---

### 30. free

`free` shows **RAM usage** — how much memory is used and available.

```bash
free -h         # human readable (GB, MB) — ALWAYS use this!
free -m         # show in MB
free -g         # show in GB
free -s 5       # update every 5 seconds
```

**Understanding output:**

| Column | Meaning |
|---|---|
| `total` | Total RAM you have |
| `used` | Currently used RAM |
| `free` | Completely free RAM |
| `available` | RAM available for new programs |
| `Swap` | Virtual RAM (uses disk when RAM is full) |

> 💡 **Tip:** **Swap** is disk space used as extra RAM when real RAM is full. It's slower but prevents crashes. High swap usage = time to upgrade RAM!

---

### 31. vmstat

`vmstat` stands for **Virtual Memory Statistics** — shows CPU, RAM, and disk activity.

```bash
vmstat          # show once
vmstat 2        # update every 2 seconds
vmstat 2 5      # update every 2 seconds, 5 times total
vmstat -m       # show memory stats
vmstat -d       # show disk stats
```

**Key columns:**

| Column | Meaning |
|---|---|
| `r` | Processes waiting for CPU |
| `free` | Free memory |
| `si/so` | Swap in/out (high = bad!) |
| `us` | User CPU % |
| `id` | Idle CPU % |
| `wa` | Waiting for disk % |

> 💡 **Tip:** If `si` and `so` (swap in/out) are consistently high, your system is running out of RAM!

---

### 32. df

`df` stands for **Disk Free** — shows how much disk space is used and available.

```bash
df -h               # human readable — ALWAYS use this!
df -hT              # show with filesystem type
df -h /home         # show specific folder's disk usage
df -h --total       # show total line at bottom
df -BG              # show in GB only
```

**Understanding output:**

| Column | Meaning |
|---|---|
| `Size` | Total disk size |
| `Used` | Space used |
| `Avail` | Free space |
| `Use%` | How full (%) |
| `Mounted on` | Where it is |

**When to worry:**

| Use% | Status |
|---|---|
| 0-70% | ✅ All good |
| 70-90% | ⚠️ Getting full |
| 90-100% | 🚨 Clean up NOW! |

> 💡 **Tip:** `df` shows overall disk space. `du -h foldername` shows how much a specific folder uses. When disk hits 100%, system can crash!

---

### 33. kill

`kill` stops/terminates a running program — like force-closing an app.

#### 33.1. Basic Usage

```bash
ps aux | grep chrome    # find PID of chrome
kill 1234               # politely stop process (PID = 1234)
kill -15 1234           # same as kill (SIGTERM = polite)
kill -9 1234            # FORCE kill immediately (no mercy!)
```

#### 33.2. Kill by Name

```bash
killall chrome          # kill ALL processes named chrome
pkill chrome            # kill by name (partial match works)
```

#### 33.3. Kill Signals

| Signal | Number | Meaning |
|---|---|---|
| `SIGTERM` | `15` | Politely ask to stop (default) |
| `SIGKILL` | `9` | Force kill immediately |
| `SIGHUP` | `1` | Restart process |

> 💡 **Tip:** Always try `kill PID` first (polite). Only use `kill -9 PID` if the process won't respond — it gives no chance to save data!

---

### 34. id

`id` shows **who you are** and what groups you belong to.

```bash
id              # your own info
id username     # specific user info
id -u           # show only user ID number
id -g           # show only group ID
id -G           # show all group IDs
```

**Example output:**
```
uid=1000(rishabh) gid=1000(rishabh) groups=1000(rishabh),27(sudo),1001(docker)
```

> 💡 **Tip:** If you see **sudo** in your groups — you have sudo power! 👑 If you see **docker** — you can run Docker without sudo!

---

### 35. netstat

`netstat` stands for **Network Statistics** — shows all network connections and open ports.

```bash
sudo apt install net-tools   # install if not available
netstat -tulnp               # MOST USEFUL: show all listening ports with program names
netstat -a                   # show all connections
netstat -t                   # TCP connections only
netstat -u                   # UDP connections only
netstat -l                   # listening ports only
```

**Understanding `-tulnp`:**

| Flag | Meaning |
|---|---|
| `-t` | TCP connections |
| `-u` | UDP connections |
| `-l` | Listening ports only |
| `-n` | Show numbers (not names) |
| `-p` | Show program name |

> 💡 **Tip:** `netstat -tulnp` is the most used combination! It shows which programs are using which ports — essential for server management!

---

## Day 7: Advanced Commands & Concepts

### 36. history

`history` shows **every command you've ever typed** — like your phone's call history.

#### 36.1. Basic Usage

```bash
history         # show all commands with numbers
history 10      # show last 10 commands
history 20      # show last 20 commands
```

#### 36.2. Running Old Commands

```bash
!7              # run command number 7 from history
!!              # run LAST command again
!sudo           # run last command that started with "sudo"
sudo !!         # run last command WITH sudo (super useful!)
```

#### 36.3. Searching History

```bash
history | grep "sudo"       # find all sudo commands
history | grep "mkdir"      # find all mkdir commands
# Ctrl+R                    # interactive search — type to find!
```

#### 36.4. Managing History

```bash
history -c          # clear ALL history 🗑️
history -d 7        # delete command number 7
cat ~/.bash_history  # history is saved in this file permanently
echo $HISTSIZE       # how many commands are remembered (default: 1000)
```

> 💡 **Tip:** `Ctrl+R` is your best friend! Press it, type part of a command, and Linux finds it instantly. `sudo !!` saves you from retyping long commands when you forget sudo!

---

### 37. alias

`alias` creates **shortcuts (nicknames)** for long commands — like saving a contact on your phone instead of typing the full number!

#### 37.1. Creating Aliases

```bash
alias ll='ls -lah'                              # shortcut for detailed listing
alias cls='clear'                               # Windows-style clear
alias rm='rm -i'                                # always ask before deleting
alias update='sudo apt update && sudo apt upgrade'  # update everything
alias proj='cd ~/Rishabh/Finodyn'               # jump to project quickly
alias gs='git status'                           # git shortcuts
alias ga='git add .'
alias gp='git push'
```

#### 37.2. Your Kubernetes Alias

```bash
alias kdev='kubectl --context arn:aws:eks:ap-south-1:219916594891:cluster/finodyn-eks --namespace baas'
# Now just type: kdev get pods
```

#### 37.3. Managing Aliases

```bash
alias               # see ALL current aliases
unalias ll          # remove the ll alias
```

#### 37.4. Making Aliases Permanent

```bash
nano ~/.bashrc      # open bash settings file
# Add at the bottom:
# alias ll='ls -lah'
# alias kdev='kubectl --context ...'
# Ctrl+O to save, Ctrl+X to exit

source ~/.bashrc    # reload settings (aliases work immediately!)
```

> 💡 **Tip:** Aliases disappear when terminal closes! To make them permanent, add them to `~/.bashrc` and run `source ~/.bashrc`. The `.bashrc` file runs every time you open a terminal!

**Recommended aliases for your .bashrc:**

```bash
alias ll='ls -lah'
alias cls='clear'
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
alias update='sudo apt update && sudo apt upgrade'
alias home='cd ~'
alias ..='cd ..'
alias ...='cd ../..'
```

---

### 38. wget

`wget` stands for **Web Get** — download anything from the internet directly in terminal, no browser needed!

#### 38.1. Basic Usage

```bash
wget https://example.com/file.zip                   # basic download
wget -O myfile.zip https://example.com/file.zip     # save with custom name
wget -P Downloads/ https://example.com/file.zip     # save to specific folder
wget -c https://example.com/bigfile.zip             # resume interrupted download
wget -b https://example.com/bigfile.zip             # download in background
wget -q https://example.com/file.zip                # silent download
```

#### 38.2. Multiple Downloads

```bash
wget URL1 URL2 URL3                 # download multiple URLs
wget -i links.txt                   # download all URLs from a file
```

#### 38.3. Advanced Options

```bash
wget --limit-rate=500k URL          # limit speed to 500KB/s
wget -r https://example.com         # download entire website ⚠️
wget --user=rishabh --password=pass URL  # download with credentials
tail -f wget-log                    # check background download progress
```

> 💡 **Tip:** Use `-c` to **resume downloads** — if internet cuts off, just run the same command again with `-c` and it continues from where it stopped!

**wget vs curl:**

| | `wget` | `curl` |
|---|---|---|
| Download files | ✅ | ✅ |
| Resume download | ✅ `-c` | ✅ `-C` |
| Download website | ✅ `-r` | ❌ |
| API requests | ❌ | ✅ |
| Beginner friendly | ✅ Easier | More complex |

---

### 39. zcat

`zcat` reads **compressed `.gz` files** without extracting them — like reading through vacuum-sealed packaging!

#### 39.1. Basic Usage

```bash
zcat myfile.txt.gz              # read compressed file directly
zcat myfile.txt.gz | grep "Rishabh"  # search inside compressed file
zcat myfile.txt.gz | cat -n     # read with line numbers
zcat myfile.txt.gz | less       # scroll through large compressed file
zcat myfile.txt.gz > myfile.txt # extract to new file
```

#### 39.2. The `z` Family

| Normal command | z version | Use |
|---|---|---|
| `cat` | `zcat` | Read compressed file |
| `less` | `zless` | Scroll compressed file |
| `grep` | `zgrep` | Search in compressed file |
| `diff` | `zdiff` | Compare compressed files |

#### 39.3. Try it Yourself

```bash
echo "Hello Rishabh" > test.txt     # create file
gzip test.txt                        # compress it (creates test.txt.gz)
zcat test.txt.gz                     # read without extracting!
```

> 💡 **Tip:** Servers keep old log files compressed (`.gz`) to save space. Use `zcat` to read them without extracting — saves time and disk space!

---

### 40. Soft Link & Hard Link

Links are **pointers or shortcuts** to files. There are two types.

#### 40.1. Soft Link (Symbolic Link)

A soft link is like a **Google Maps pin** 📍 — points to the file location. If original is deleted, link breaks!

```bash
ln -s originalfile linkname                 # create soft link (-s = symbolic)
ln -s /home/rishabh/myfile.txt mylink       # example
ls -l                                       # shows: mylink -> /home/rishabh/myfile.txt
```

#### 40.2. Hard Link

A hard link is like a **duplicate key** 🔑 — same file, different name. If original deleted, hard link still works!

```bash
ln originalfile linkname            # create hard link (no -s flag!)
ln myfile.txt myhardlink            # example
ls -li                              # both show SAME inode number!
```

#### 40.3. Comparison

| Feature | Soft Link | Hard Link |
|---|---|---|
| Command | `ln -s original link` | `ln original link` |
| Original deleted | ❌ Link breaks | ✅ Still works! |
| Same inode | ❌ No | ✅ Yes |
| Appears as | Shortcut with `->` | Normal file |
| Works on folders | ✅ | ❌ |
| Cross filesystem | ✅ | ❌ |

#### 40.4. Your Experience

```bash
# Your error was using wrong path:
ln /Rishabh/...     # ❌ Wrong! Looks from root
ln ~/Rishabh/...    # ✅ Correct! ~ = your home folder

# "File exists" error = RegisterFile already existed as soft link
rm RegisterFile     # delete existing link first
ln ~/Rishabh/College/Virtual_Event_Platform/src/Model/RegisterUser.java RegisterFile  # then create hard link
```

#### 40.5. Real World Uses

```bash
# Soft link — jump to deep folder quickly
ln -s ~/Rishabh/Finodyn/baas-finodocs-service ~/finodocs
cd ~/finodocs   # now just type this!

# Hard link — backup important file
ln important.txt important_backup.txt
```

> 💡 **Tip:** Need a shortcut? → Soft Link. Need a backup? → Hard Link. This concept is **asked in every Linux interview!** 🔥

---

### 41. Terminal Shortcuts

Master these shortcuts and your terminal speed will **10x!** ⚡

#### 41.1. Cursor Movement

| Shortcut | Action |
|---|---|
| `Ctrl + A` | Go to **beginning** of line |
| `Ctrl + E` | Go to **end** of line |
| `Ctrl + ←` | Jump one word left |
| `Ctrl + →` | Jump one word right |

#### 41.2. Cutting & Pasting

| Shortcut | Action |
|---|---|
| `Ctrl + U` | Cut everything BEFORE cursor |
| `Ctrl + K` | Cut everything AFTER cursor |
| `Ctrl + W` | Cut one word before cursor |
| `Ctrl + Y` | Paste what you cut |

#### 41.3. Control

| Shortcut | Action |
|---|---|
| `Ctrl + C` | Cancel/Stop current command |
| `Ctrl + Z` | Pause current command |
| `Ctrl + L` | Clear screen |
| `Ctrl + D` | Exit terminal or end input |

#### 41.4. History Navigation

| Shortcut | Action |
|---|---|
| `↑ arrow` | Previous command |
| `↓ arrow` | Next command |
| `Ctrl + R` | Search history interactively |
| `!!` | Repeat last command |
| `sudo !!` | Repeat last command with sudo |

#### 41.5. Tab — Most Important!

```bash
cd Doc[Tab]         # auto-completes to: cd Documents
cd D[Tab][Tab]      # shows: Desktop/ Documents/ Downloads/
```

> 💡 **Tip:** Use **Tab** everywhere! It auto-completes commands and filenames — saves time and prevents typos! `Ctrl+R` is second most important — search any old command instantly!

---

## 📝 Summary

### Core Concepts
- **Terminal** = text interface to control Linux directly
- **Shell** = middleman between you and Linux (bash is most common)
- **Root** = most powerful user (`#` symbol), use `sudo` instead of logging in as root
- **Environment variables** = system sticky notes (`$HOME`, `$PATH`, `$USER`)
- **PATH** = tells Linux where to find commands

### File Operations
- **`cat`** = read files | **`tac`** = read files in reverse
- **`touch`** = create empty file | **`nano`** = edit files
- **`echo`** = print text / write one line | **`nano`** = write multiple lines
- **`cp -r`** = copy folders | **`mkdir -p`** = create nested folders
- **`wc -l`** = count lines | **`tr`** = replace characters

### Search Commands
- **`grep`** = search words INSIDE files
- **`find`** = search file names with powerful filters
- **`locate`** = fast file name search (run `sudo updatedb` first!)
- **`which`** = find where a program is installed
- **`cut`** = extract specific columns from text

### Permissions
- `r=4`, `w=2`, `x=1` — add them up for each user type (Owner/Group/Others)
- `chmod 644` = normal file | `chmod 755` = scripts | `chmod 600` = private files
- **Soft link** (`ln -s`) = shortcut, breaks if original deleted
- **Hard link** (`ln`) = duplicate, survives original deletion

### System Monitoring
- **`top` / `htop`** = live process monitor (Task Manager)
- **`free -h`** = RAM usage | **`df -h`** = disk usage
- **`vmstat`** = CPU/memory/disk performance | **`netstat -tulnp`** = open ports
- **`kill -9 PID`** = force stop a process | **`id`** = see your groups

### Power Commands
- **`sudo !!`** = repeat last command with sudo
- **`Ctrl+R`** = search command history
- **`alias`** = create shortcuts for long commands → save in `~/.bashrc`
- **`wget -c`** = download files (resume if interrupted)
- **`zcat`** = read compressed `.gz` files without extracting
- **`Tab`** = auto-complete everything!

### Key Files
- `~/.bashrc` = runs every time terminal opens (add aliases here!)
- `~/.bash_history` = stores all your commands
- `/etc/passwd` = list of all users
- `/var/log/` = system log files

---

*Happy Learning Rishabh! You're becoming a Linux Pro! 🔥💪*