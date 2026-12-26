# Linux File System Permissions

## 1. Permission Categories

Every file and directory has permissions for:

- **User (owner)**: The account that owns the file
- **Group**: Members of the file's group
- **Others**: Everyone else

For example:

```text
-rwxr-xr--
```

The first character shows the file type:

- `-` regular file
- `d` directory
- `l` symbolic link

The remaining characters are grouped into owner, group, and others:

```text
rwx r-x r--
|   |   |
|   |   └── Others: read
|   └────── Group: read and execute
└────────── Owner: read, write, and execute
```

## 2. Permission Types

| Symbol | Value | File | Directory |
|---|---:|---|---|
| `r` | 4 | Read the file contents | List directory contents |
| `w` | 2 | Modify or remove the file contents | Create or remove entries |
| `x` | 1 | Execute the file | Enter or traverse the directory |

Each category is calculated by adding the numeric values:

- `rwx` = 4 + 2 + 1 = 7
- `rw-` = 4 + 2 + 0 = 6
- `r-x` = 4 + 0 + 1 = 5
- `r--` = 4 + 0 + 0 = 4
- `---` = 0

Common permission values include:

- `755`: Owner can read, write, and execute; group and others can read and execute
- `644`: Owner can read and write; group and others can read
- `700`: Only the owner can read, write, and execute
- `600`: Only the owner can read and write

## 3. Viewing Permissions

Use `ls -l` to view permissions and ownership:

```bash
ls -l
```

Example output:

```text
-rw-r--r-- 1 ubuntu ubuntu 1024 Jan 1 10:00 notes.txt
drwxr-xr-x 2 ubuntu ubuntu 4096 Jan 1 10:00 documents
```

The fields identify:

- Permissions
- Link count
- Owner
- Group
- Size
- Last modified date and time
- Name

Use `ls -ld directory-name` to inspect a directory itself instead of its contents.

## 4. Changing Permissions with chmod

### Symbolic Mode

Symbolic mode modifies permissions using a category, an operator, and a permission:

```text
[who][operator][permissions]
```

Categories:

- `u`: Owner
- `g`: Group
- `o`: Others
- `a`: All

Operators:

- `+`: Add a permission
- `-`: Remove a permission
- `=`: Set exact permissions

Examples:

```bash
chmod u+x script.sh       # Give the owner execute permission
chmod g-w file.txt        # Remove write permission from the group
chmod o-rwx private.txt   # Remove all permissions from others
chmod a+r report.txt      # Give all users read permission
chmod u=rwx,g=rx,o= file  # Set exact owner, group, and other permissions
```

### Numeric Mode

Numeric mode sets one value for each permission category:

```bash
chmod 755 script.sh
chmod 644 file.txt
chmod 600 private.txt
```

Changing permissions:

- `chmod +x script.sh` adds execute permission using the default symbolic behavior
- `chmod -R 755 directory` applies permissions recursively

Be careful with recursive commands because they change every file and subdirectory below the target.

## 5. Changing Ownership

Use `chown` to change the owner or owner and group:

```bash
sudo chown username file.txt
sudo chown username:groupname file.txt
```

Use `chgrp` to change only the group:

```bash
sudo chgrp groupname file.txt
```

Ownership changes usually require root or sudo privileges.

## 6. Recursive Ownership and Permissions

Apply ownership or permissions to a directory and everything inside it:

```bash
sudo chown -R username:groupname directory
sudo chmod -R 755 directory
```

Directories and files often need different permissions. For example:

```bash
find directory -type d -exec chmod 755 {} +
find directory -type f -exec chmod 644 {} +
```

## 7. Default Permissions and umask

`umask` defines permissions removed from newly created files and directories.

```bash
umask
```

A common `022` umask means:

- Files are commonly created as `644`
- Directories are commonly created as `755`

Set the umask for the current shell:

```bash
umask 027
```

To make it persistent, add the umask to the user's shell configuration file, such as `~/.bashrc`.

## 8. Special Permissions

### Set User ID (setuid)

When set on an executable file, it runs with the file owner's permissions:

```text
-rwsr-xr-x
```

```bash
chmod u+s program
```

### Set Group ID (setgid)

When set on a file, it executes with the file group's permissions. When set on a directory, new files inherit the directory's group:

```text
-rwxr-sr-x
drwxr-sr-x
```

```bash
chmod g+s directory
```

### Sticky Bit

The sticky bit prevents users from deleting or renaming files they do not own inside a shared directory. The `/tmp` directory commonly uses this permission:

```text
drwxrwxrwt
```

```bash
chmod +t shared-directory
```

Numeric special permission values:

- setuid: 4
- setgid: 2
- sticky: 1

They are placed before the three-digit mode:

```bash
chmod 4755 program
chmod 2775 shared-directory
chmod 1777 /tmp
```

## 9. Access Control Lists

For permissions more detailed than owner, group, and others, use ACLs:

```bash
getfacl file.txt
setfacl -m u:username:rwx file.txt
setfacl -m g:groupname:r-- file.txt
setfacl -x u:username file.txt
setfacl -b file.txt
```

- `getfacl`: View ACL entries
- `setfacl -m`: Modify or add ACL entries
- `setfacl -x`: Remove a specific ACL entry
- `setfacl -b`: Remove all ACL entries

## 10. Common Troubleshooting

### Permission Denied

Check:

- File and directory permissions
- Parent directory permissions
- Whether the file owner or group is applicable
- Whether the user is in the required group
- SELinux or AppArmor policies

Useful commands:

```bash
ls -l file.txt
namei -l /path/to/file
id
groups
```

### Cannot Execute a Script

The file needs execute permission and a valid interpreter:

```bash
chmod u+x script.sh
./script.sh
```

### Cannot Access a Directory

All parent directories must permit traversal with execute permission:

```bash
chmod 755 /path/to/directory
```

### Cannot Delete a File

Deleting an entry depends on write and execute permissions for its containing directory, not only the file's permissions.