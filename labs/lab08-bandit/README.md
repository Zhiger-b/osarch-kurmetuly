# Lab 8 — Bandit 0–12, and your first bash script

Pair:   Zhiger    Driver first half: Zhiger
Machine: Laptop
Date: 06.12.26

## Lab 8 — Bandit 0-12

| Level | Command                                                                                                                                | Reasoning                                                                                                                                                          |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 0     | `ssh bandit0@bandit.labs.overthewire.org -p 2220`, then `cat readme`                                                                   | The server listens on 2220, not the default 22, so the port has to be given with -p. The password sits in a plain file, so cat prints it.                          |
| 1     | `cat ./-`                                                                                                                              | The name - is read by cat as standard input, so I gave it a path, ./-, which can only mean a file.                                                                 |
| 2     | `cat spaces\ in\ this\ filename`                                                                                                       | The shell splits arguments on spaces, so escaping each space keeps the name as one argument.                                                                       |
| 3     | `cd inhere`, `ls -a`, `cat ...Hiding-From-You`                                                                                         | Names starting with a dot are skipped by plain ls, so -a is needed to list them.                                                                                   |
| 4     | `file ./*`, then `cat` the file reported as ASCII text                                                                                 | The names don't reveal the type, so file inspects the contents to find the only readable one.                                                                      |
| 5     | `find . -type f -size 1033c ! -executable`                                                                                             | find can combine tests on type, exact size and permissions, so only one file matches all of them.                                                                  |
| 6     | `find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null`                                                                    | Owner, group and size narrow the whole filesystem down to one file, and 2>/dev/null hides the many permission-denied errors.                                       |
| 7     | `grep millionth data.txt`                                                                                                              | The file is far too long to read, so grep prints only the line containing the word.                                                                                |
| 8     | `sort data.txt \| uniq -u`                                                                                                             | uniq only compares neighbouring lines, so sort must come first to put duplicates together; -u keeps lines that occur once.                                         |
| 9     | `strings data.txt \| grep '=='`                                                                                                        | The file is mostly binary, so strings extracts the readable text and grep picks the line with the marker.                                                          |
| 10    | `base64 -d data.txt`                                                                                                                   | The data is base64 text, and -d decodes it back to the original.                                                                                                   |
| 11    | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt`                                                                                                | ROT13 shifts every letter by 13, so tr maps the alphabet onto itself rotated by 13, which reverses it.                                                             |
| 12    | Create new directory, `cp ~/data.txt` there, `xxd -r`, then repeat `file` and `gzip -d` / `bzip2 -d` / `tar xf` until text, then `cat` | The data is a hex dump, so xxd -r restores the binary, and file tells which decompressor each layer needs; I repeated this 7 (gz, bz, gz, tar, bz, tar, gz) times. |

## Evidence

- [evidence/](evidence/) — one line per file on what it proves
