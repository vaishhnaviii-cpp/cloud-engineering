# Linux Users & Groups Management

## 1. Linux Users
- A user is an account that allows someone or a service to access a Linux system.
- Every user has a unique User ID (UID).
- Linux has normal users and a root user.
- The root user has administrative privileges.

## 2. User ID (UID)
- UID is a numerical identifier assigned to every user.
- Linux uses UID to identify users internally.
- Root user has UID 0.

## 3. Linux Groups
- A group is a collection of users.
- Groups make permission management easier.
- A user can belong to multiple groups.
- Every group has a unique Group ID (GID).

## 4. Group ID (GID)
- GID is a numerical identifier assigned to a group.
- Linux uses GID to identify groups.

## 5. Important Linux Account Files

| File | Purpose |
|---|---|
| /etc/passwd | Stores user account information |
| /etc/shadow | Stores password hashes and password-related information |
| /etc/group | Stores group information |

## 6. User Management
Linux provides commands to create, modify and delete user accounts.

- adduser – creates a user.
- usermod – modifies a user account.
- userdel – deletes a user account.

## 7. Group Management
Groups help manage permissions for multiple users.

- groupadd – creates a group.
- groupmod – modifies a group.
- groupdel – deletes a group.

## 8. Sudo
- sudo stands for Superuser Do.
- It allows an authorized user to execute commands with elevated privileges.
- It is commonly used for administrative tasks.

## Key Takeaway
Users identify who accesses the system, groups organize users, and sudo provides controlled administrative access.