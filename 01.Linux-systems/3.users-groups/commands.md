# Linux Users \& Groups – Commands

## 1\. User Information

| Command | Description |
| --- | --- |
| `whoami` | Displays current username |
| `id` | Displays UID, GID and groups |
| `users` | Displays logged-in usernames |
| `who` | Shows logged-in users |
| `getent passwd` | Displays user account records |
| `getent passwd username` | Displays a specific user's information |

## 2\. Group Information

| Command | Description |
| --- | --- |
| `groups` | Displays current user's groups |
| `groups username` | Displays groups of a specific user |
| `getent group` | Displays group records |
| `getent group groupname` | Displays information about a specific group |

## 3\. User Management

| Command | Description |
| --- | --- |
| `sudo adduser username` | Creates a new user |
| `sudo usermod -aG groupname username` | Adds a user to a supplementary group |
| `sudo usermod -l newname oldname` | Renames a user |
| `sudo passwd username` | Changes a user's password |
| `sudo userdel username` | Deletes a user account |

## 4\. Group Management

| Command | Description |
| --- | --- |
| `sudo groupadd groupname` | Creates a new group |
| `sudo groupmod -n newname oldname` | Renames a group |
| `sudo groupdel groupname` | Deletes a group |
| `sudo gpasswd -a username groupname` | Adds a user to a group |

## 5\. Sudo Commands

| Command | Description |
| --- | --- |
| `sudo command` | Executes a command with elevated privileges |
| `sudo -l` | Lists commands the user can run with sudo |
| `sudo -i` | Opens a root login shell |
| `sudo whoami` | Displays the effective username (root when successful) |
