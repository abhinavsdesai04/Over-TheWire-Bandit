# Bandit Level 1 → Level 2

## Goal
Read the password stored in a file named `-` located in the home directory, then use SSH on port `2220` to log in as `bandit2`.

## Why `-` Needs Special Handling
In many command-line utilities, a standalone `-` represents **standard input** (`stdin`) rather than a filename. Running `cat -` without a path makes `cat` wait for keyboard or piped input instead of opening the file `-`. Prefixing it with `./` (such as `./-`) tells `cat` to open the file inside the current directory.

## Commands Used
- `ssh` — Connect to the remote server over port `2220`
- `ls -la` — List files in the home directory, including hidden files
- `cat ./-` — Read the contents of the file named `-` in the current directory
- `exit` — Close the current `bandit1` session

<img width="797" height="248" alt="image" src="https://github.com/user-attachments/assets/48c2fad2-c9a9-4799-b815-0a742be64814" />
