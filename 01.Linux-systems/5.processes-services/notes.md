# Linux Processes & Services

## 1. What is a Process?

A process is a program that is currently running on a Linux system.

For example:
- Opening a browser creates a process.
- Running a Python program creates a process.
- Starting an Nginx web server creates a process.

Every process has a unique Process ID (PID).

## 2. Process ID (PID)

PID stands for Process ID.

Linux assigns a unique numerical ID to each running process.

Example:
- Browser → PID 1200
- Python program → PID 1450

## 3. Parent and Child Processes

A parent process can create another process.

- Parent process: The process that creates another process.
- Child process: The process created by the parent.

Every process (except the initial system process) has a parent process.

## 4. Foreground and Background Processes

**Foreground process:**
Runs directly in the terminal and occupies it until the task finishes.

**Background process:**
Runs without blocking the terminal, allowing us to perform other tasks.

## 5. What is a Service?

A service is a program that runs in the background and provides functionality to the system or other applications.

Examples:
- SSH service: Allows remote system access.
- Nginx: Provides web server functionality.
- Cron: Runs scheduled tasks.

Services are commonly managed using systemd.

## 6. What is systemd?

systemd is the system and service manager used by many Linux distributions, including Ubuntu.

It helps:
- Start services during boot.
- Stop and restart services.
- Monitor service status.
- Manage system processes.

## 7. Process vs Service

| Process | Service |
|---|---|
| A running program | A background system/application function |
| Can run in foreground or background | Usually runs in the background |
| Identified by PID | Managed through a service manager |
| Example: Python script | Example: Nginx |

**Cloud Engineering Connection:**

When deploying applications on cloud servers, understanding processes and services helps us check whether applications are running, restart failed services, and troubleshoot server problems.