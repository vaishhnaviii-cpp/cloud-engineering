# Linux Processes & Services - Commands

## Viewing Processes

| Command | Purpose |
|---|---|
| `ps` | Display processes in the current terminal |
| `ps aux` | Display all running processes |
| `top` | Live process monitoring |
| `pgrep nginx` | Find process ID by name |
| `pstree` | Display processes in a tree |

## Managing Processes

| Command | Purpose |
|---|---|
| `sleep 100` | Run a test process |
| `sleep 100 &` | Run a process in background |
| `jobs` | Show background jobs in current shell |
| `fg` | Bring a background job to foreground |
| `bg` | Resume a suspended job in background |
| `kill PID` | Request process termination |
| `kill -9 PID` | Forcefully terminate a process |

## Managing Services

| Command | Purpose |
|---|---|
| `systemctl status nginx` | Check service status |
| `sudo systemctl start nginx` | Start a service |
| `sudo systemctl stop nginx` | Stop a service |
| `sudo systemctl restart nginx` | Restart a service |
| `sudo systemctl reload nginx` | Reload service configuration |
| `sudo systemctl enable nginx` | Enable service at boot |
| `sudo systemctl disable nginx` | Disable automatic startup |
| `systemctl list-units --type=service` | List active service units |

## Logs

| Command | Purpose |
|---|---|
| `journalctl` | View system logs |
| `journalctl -u nginx` | View Nginx service logs |
| `journalctl -f` | Follow new log entries |
| `journalctl -u nginx -f` | Follow Nginx logs |

Note: Some commands require sudo privileges.