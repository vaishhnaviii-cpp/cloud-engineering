# Linux File System Permissions - Commands

## Permission Basics

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `u` | Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |

| Numeric Value | Permission |
|---:|---|
| `4` | Read |
| `2` | Write |
| `1` | Execute |
| `7` | `rwx` |
| `6` | `rw-` |
| `5` | `r-x` |
| `4` | `r--` |
| `0` | `---` |

## View Permissions

| Command | Purpose |
|---|---|
| `ls -l` | List files with permissions and ownership |
| `ls -l file.txt` | View permissions for a file |
| `ls -ld directory` | View permissions for a directory itself |
| `stat file.txt` | Show detailed file metadata |
| `namei -l /path/to/file` | Check permissions for each path component |

## Symbolic `chmod`

| Command | Purpose |
|---|---|
| `chmod u+x script.sh` | Add execute permission for the owner |
| `chmod u-x script.sh` | Remove execute permission from the owner |
| `chmod g+w file.txt` | Add write permission for the group |
| `chmod g-w file.txt` | Remove write permission from the group |
| `chmod o-rwx private.txt` | Remove all permissions from others |
| `chmod a+r report.txt` | Add read permission for everyone |
| `chmod u=rwx,g=rx,o=r file.txt` | Set exact permissions for owner, group, and others |
| `chmod u=rw,g=r,o= file.txt` | Set exact read/write permissions |

## Numeric `chmod`

| Command | Purpose |
|---|---|
| `chmod 755 script.sh` | Owner: `rwx`; group and others: `r-x` |
| `chmod 644 file.txt` | Owner: `rw-`; group and others: `r--` |
| `chmod 600 private.txt` | Only the owner can read and write |
| `chmod 700 directory` | Only the owner has full access |
| `chmod 777 shared-directory` | Give everyone full access |

## Recursive Permissions

| Command | Purpose |
|---|---|
| `chmod -R 755 directory` | Apply mode `755` recursively |
| `chmod -R u+x directory` | Add owner execute permission recursively |
| `find directory -type d -exec chmod 755 {} +` | Set all directories to `755` |
| `find directory -type f -exec chmod 644 {} +` | Set all files to `644` |

## Change Ownership

| Command | Purpose |
|---|---|
| `sudo chown username file.txt` | Change the owner |
| `sudo chown username:groupname file.txt` | Change owner and group |
| `sudo chown :groupname file.txt` | Change only the group |
| `sudo chown -R username:groupname directory` | Change ownership recursively |

## Change Group

| Command | Purpose |
|---|---|
| `sudo chgrp groupname file.txt` | Change a file's group |
| `sudo chgrp -R groupname directory` | Change group recursively |

## Check User and Group

| Command | Purpose |
|---|---|
| `id` | Show current UID, GID, and groups |
| `id username` | Show a user's UID, GID, and groups |
| `whoami` | Show the current username |
| `groups` | Show the current user's groups |
| `groups username` | Show a user's groups |

## `umask`

| Command | Purpose |
|---|---|
| `umask` | Display the numeric umask |
| `umask -S` | Display the symbolic umask |
| `umask 022` | Set umask `022` for the shell |
| `umask 027` | Set a more restrictive umask |
| `echo "umask 027" >> ~/.bashrc` | Persist the umask in Bash |
| `source ~/.bashrc` | Reload the Bash configuration |

## Special Permissions

| Command | Permission | Purpose |
|---|---|---|
| `chmod u+s program` | Setuid | Run the executable with the owner's permissions |
| `chmod 4755 program` | Setuid numeric | Set setuid with mode `755` |
| `chmod g+s directory` | Setgid | New directory files inherit the group |
| `chmod 2775 directory` | Setgid numeric | Set setgid with mode `775` |
| `chmod +t shared-directory` | Sticky bit | Users cannot remove others' files |
| `chmod 1777 /tmp` | Sticky bit numeric | Set sticky bit with mode `777` |

## Access Control Lists

| Command | Purpose |
|---|---|
| `getfacl file.txt` | Display ACL entries |
| `setfacl -m u:username:rwx file.txt` | Give a user `rwx` |
| `setfacl -m u:username:r-- file.txt` | Give a user read-only access |
| `setfacl -m g:groupname:r-- file.txt` | Give a group read-only access |
| `setfacl -x u:username file.txt` | Remove a user's ACL entry |
| `setfacl -x g:groupname file.txt` | Remove a group's ACL entry |
| `setfacl -b file.txt` | Remove all ACL entries |
| `setfacl -R -m u:username:rwx directory` | Apply a user ACL recursively |

## Troubleshooting

| Command | Purpose |
|---|---|
| `ls -l file.txt` | Check file permissions |
| `ls -ld directory` | Check directory permissions |
| `ls -ld /path/to/directory` | Check permissions of a specific directory |
| `namei -l /path/to/file` | Check all parent-directory permissions |
| `stat file.txt` | Inspect owner, group, mode, and timestamps |
| `id` | Check the current user's groups |
| `groups` | Check the current user's group membership |
| `sudo su - username` | Test access as another user |
| `sudo tail -f /var/log/auth.log` | Watch authentication logs |
| `sudo dmesg \| tail` | Inspect recent system messages |

## File Operations

| Command | Purpose |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir directory` | Create a directory |
| `mkdir -p parent/child` | Create nested directories |
| `cp file.txt copy.txt` | Copy a file |
| `mv file.txt directory/` | Move a file |
| `rm file.txt` | Remove a file |
| `rmdir directory` | Remove an empty directory |
| `rm -rf directory` | Remove a directory and its contents |
