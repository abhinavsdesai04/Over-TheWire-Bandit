# Bandit Level 6

## Goal
Find the password stored in the only human-readable file inside the `inhere` directory, then use SSH on port `2220` to log in as `bandit5`.

## Why `file` Is Used
The `inhere` directory contains multiple files, most of which contain binary/non-printable data that can garble your terminal if printed directly.
Running `file ./*` inspects each file and identifies the one marked as human-readable text (such as `ASCII text`) rather than `data`.

## Commands Used
- `ssh` — Connect to the remote server over port `2220`
- `cd inhere` — Move into the `inhere` directory
- `file ./*` — Check the file type of every file in `inhere`
- `cat ./<filename>` — Display the contents of the human-readable file
- `reset` — Restore terminal display settings if printing binary bytes scrambles the screen
- `exit` — Close the current `bandit4` session

<img width="697" height="562" alt="image" src="https://github.com/user-attachments/assets/ca4988e3-2a21-400c-aa37-e3f4134141b9" />

<img width="705" height="586" alt="image" src="https://github.com/user-attachments/assets/faffa130-6b50-4da3-9b75-769f36f41423" />

