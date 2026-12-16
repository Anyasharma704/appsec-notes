# Linux basics (Days 10–11)

## Part 1 — files, permissions, users
- Almost every web server runs on Linux, and file permissions are access control.
- `ls -l` shows permissions as rwx for owner / group / others.

## Part 2 — SSH, flags, directories
- SSH (`ssh user@IP`) logs into a remote Linux machine securely.
- Flags change a command: `ls -a` shows hidden files, `ls -h` shows human-readable sizes. `man ls` opens the manual.
- Filesystem commands: touch, mkdir, cp, mv, rm, file.
- Permissions: r = read, w = write, x = execute. `su user2` switches users.
- Common directories: /etc = config files, /var/log = logs, /root = root user's home, /tmp = temporary files, cleared on restart.
- 
