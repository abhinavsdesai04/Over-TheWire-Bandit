# Bandit Level 5

## Goal
Find the password stored in a hidden file inside the `inhere` directory, then use SSH on port `2220` to log in as `bandit4`.

## How Hidden Files Work in Linux
In Linux/Unix filesystems, any file or directory whose name starts with a dot (`.`)—such as `.hidden`—is treated as a **hidden file**. Standard `ls` omits dot-prefixed entries by default; passing the `-a` (all) flag to `ls` reveals them.

## Commands Used
- `ssh` — Connect to the remote server over port `2220`
- `cd inhere` — Move into the `inhere` directory
- `ls -la` — List all files, including hidden (dot) files and permissions
- `cat <filename>` — Display the contents of the hidden file
- `exit` — Close the current `bandit3` session
<img width="629" height="572" alt="image" src="https://github.com/user-attachments/assets/b3a2bf9c-6abc-440c-a0dc-d90da36af6c4" />

<img width="625" height="584" alt="image" src="https://github.com/user-attachments/assets/f864cb40-eb50-4034-a0a2-4100b86dd098" />

