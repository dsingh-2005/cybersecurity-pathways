# cybersecurity-pathways
A log of what I learn, the labs I complete and the projects I build.

## Day 1
- Started TryHackMe Pre Security.
- **Connecting:** I connect over SSH on port 2220 from Windows PowerShell.
  `ssh bandit0@bandit.labs.overthewire.org -p 2220`

| Level | Challenge | Commands I used | What I learned |
|---|---|---|---|
| 0 | Find the password in a file | `ls`, `cat` | `cat` prints a file's contents; `cd` only works on directories |
| 1 | File named `-` | cat ./- | A leading dash is read as an option, so `./` makes it a path |
| 2 | Filename with spaces | cat ./"--spaces in this filename--" | Quotes (or backslashes) keep a name with spaces as one argument |
| 3 | Hidden file | `ls -a` | Files starting with a dot are hidden; `-a` shows them |
| 4 | Find the human-readable file among many | `file ./*` | `file` identifies type by content, which is useful in forensics |
| 5 | Find a file by size and properties | `find . -type f -size 1033c ! -executable` | `find` searches by properties; `c` means bytes, and the default unit is blocks |

**Takeaways:**
- `man <command>` is the built-in manual; inside it, `/` searches.
- Hidden files are where attackers and malware often hide things.
- Wildcards (`./*`) let me act on many files at once.
