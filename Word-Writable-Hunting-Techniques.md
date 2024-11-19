find / -type f -perm -o=w -name "s*" ! -path "/proc/*" ! -path "/sys/*" 2>/dev/null

/: Starts the search from the root directory.

-type f: Limits the search to files only (avoids directories).

-perm -o=w: Looks for files with "others" (o) write permission.

2>/dev/null: Suppresses permission-denied errors.

-path "/proc/*" ! -path "/sys/*" ignores the sys and proc directories

find / -perm /4000 -name "b*" 2>/dev/null

find: searches files and directories

-perm /4000 searches SUID permission with 4000 bit value

-name "b*" searches for files starting with the letter b

/dev/null discards error messages