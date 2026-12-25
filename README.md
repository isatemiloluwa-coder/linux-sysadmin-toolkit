# Linux Sysadmin Toolkit

A Bash-based Linux system administration toolkit that combines four common system administration tasks into one interactive script.

The project focuses on automating routine Linux maintenance, monitoring, service management, user auditing, and log management.

## Features

### 1. Disk Usage Monitoring
- Accepts user-supplied file or directory paths.
- Checks the disk usage of the filesystem containing each supplied path.
- Uses an 80% threshold to identify high disk usage.
- Displays usage status in the terminal and records results in `diskspace.log`.
- Automatically creates the log file when needed.

### 2. Service Health Check
- Accepts a service name from the user.
- Checks whether the specified systemd service is active.
- Attempts to restart the service if it is inactive.
- Records restart success or failure in `services.log`.

### 3. User Auditing
- Identifies users configured with `/bin/bash` as their login shell.
- Retrieves their last login information.
- Checks password expiry information.
- Identifies users with sudo privileges.
- Records audit information in `usermanage.log`.

### 4. Log Rotation
- Accepts an existing log file path.
- Checks whether the file has reached the 5,000-byte rotation threshold.
- Renames the existing log with a timestamp.
- Compresses the rotated log using gzip.
- Creates a fresh empty log file.
- Deletes matching compressed archives older than seven days.

## Requirements

- Linux operating system.
- Bash.
- systemd and `systemctl`.
- `sudo` privileges for service management and certain user audit operations.
- Standard Linux utilities: `df`, `awk`, `grep`, `stat`, `find`, `gzip`, `lastlog`, and `chage`.

## Usage

Clone the repository:

```bash
git clone <repository-url>
cd linux-sysadmin-toolkit
```

Make the script executable:

```bash
chmod +x fullscript
```

Run it:

```bash
./fullscript
```

Follow the interactive menu and select the operation you want to perform.

Some operations require elevated privileges. Run the script with `sudo` when necessary:

```bash
sudo ./fullscript
```

## Log Files

The script generates the following log files in the directory from which it is executed:

| Log file | Purpose |
|---|---|
| `diskspace.log` | Disk usage monitoring results |
| `services.log` | Service health and restart results |
| `usermanage.log` | User audit information |

These files are created automatically when the script first writes to them.

## Notes

- Disk monitoring accepts multiple paths separated by spaces.
- Disk usage is reported for the filesystem containing each supplied path, not the individual directory's size.
- Log rotation requires the specified log file to exist.
- Service restart operations may require root privileges.
- The log rotation threshold is currently set to 5,000 bytes.
- The retention cleanup targets matching compressed archives older than seven days.

## Skills Practised

- Bash scripting and functions.
- Conditional statements and loops.
- User input and command-line arguments.
- Linux service management with systemd.
- Filesystem monitoring.
- Linux user and privilege auditing.
- Log management and compression.
- Error handling and exit statuses.
- Automating routine Linux administration tasks.

## Project Status

Completed as a practical Linux system administration and Bash automation project.
