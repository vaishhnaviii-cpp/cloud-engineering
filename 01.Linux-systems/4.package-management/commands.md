# Linux Package Management - Commands

## 1. Update Package Information

```bash
sudo apt update
```
Refreshes package information from configured repositories.

## 2. Upgrade Installed Packages

```bash
sudo apt upgrade
```
Upgrades installed packages to available newer versions.

## 3. Install a Package

```bash
sudo apt install git
```
Installs Git.

## 4. Remove a Package

```bash
sudo apt remove git
```
Removes Git while generally retaining system-wide configuration files.

## 5. Purge a Package

```bash
sudo apt purge git
```
Removes Git and its system-wide configuration files.

## 6. Search for a Package

```bash
apt search nginx
```
Searches for packages related to Nginx.

## 7. View Package Information

```bash
apt show git
```
Displays information about the Git package.

## 8. List Installed Packages

```bash
apt list --installed
```
Displays packages currently installed on the system.

## 9. Check Whether a Package Is Installed

```bash
dpkg -l git
```
Displays the installation status of Git.

## 10. Remove Unnecessary Dependencies

```bash
sudo apt autoremove
```
Removes automatically installed packages that are no longer needed.

---

## Quick Reference

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install` | Install software |
| `sudo apt remove` | Remove software |
| `sudo apt purge` | Remove software and system configuration |
| `apt search` | Search packages |
| `apt show` | View package information |
| `apt list --installed` | List installed packages |
| `dpkg -l` | Check package status |
| `sudo apt autoremove` | Remove unnecessary dependencies |

**Note:** Use `sudo` for operations that require administrator privileges.