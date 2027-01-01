# Bandit Level 4

## Goal
Read the password stored in a file named `--spaces in this filename--` located in the home directory, then use SSH on port `2220` to log in as `bandit3`.

## Why Spaces Need Quoting or Escaping
By default, the shell splits command arguments on whitespace (spaces and tabs). Running `cat --spaces in this filename--` without quotes or escapes causes the shell to treat each word as a separate argument. Wrapping the filename in quotes (`"..."` or `'...'`) or escaping spaces with a backslash (`\ `) keeps the filename intact as a single argument.

## Commands Used
- `ssh` — Connect to the remote server over port `2220`
- `ls -la` — List files in the home directory
- `cat "./--spaces in this filename--"` — Read the spaced filename safely as a single path
- `exit` — Close the current `bandit2` session

<img width="713" height="557" alt="image" src="https://github.com/user-attachments/assets/a13cbe2f-d0da-4373-894c-9e5f2ea2eda3" />

<img width="747" height="569" alt="image" src="https://github.com/user-attachments/assets/19ff0acf-2569-4fbc-b841-130983e54ef1" />

