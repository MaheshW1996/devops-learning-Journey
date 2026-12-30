# 🚀 Day 04 - Linux Operating System and Shell Scripting

## Learning Objectives

- Understand operating system fundamentals.
- Understand Linux and its importance in DevOps.
- Learn Linux architecture and file system hierarchy.
- Understand basic and advanced Linux commands.
- Learn file permissions and ownership.
- Understand process and service management.
- Learn networking and troubleshooting commands.
- Understand shell scripting.
- Automate repetitive tasks using shell scripts.
- Prepare for Linux and Shell Scripting interview questions.

---

## Topic 1: What is an Operating System?

### Definition

An Operating System (OS) is system software that manages computer hardware and software resources and provides an interface between users, applications and hardware.

### Responsibilities of an Operating System

- Process management
- Memory management
- File system management
- Device management
- Network management
- User management
- Security and access control

### Examples of Operating Systems

| Operating System | Common Usage |
|---|---|
| Windows | Personal and enterprise computers |
| Linux | Servers, cloud infrastructure and DevOps |
| macOS | Apple computers |
| Android | Mobile devices |
| Unix | Enterprise and specialized systems |

---

## Topic 2: What is Linux?

Linux is an open-source, Unix-like operating system kernel.

Linux distributions combine the Linux kernel with system utilities, package managers and other software to provide a complete operating system.

### Why Linux is Important in DevOps

1. **Open Source** - Source code is publicly available.
2. **Stability** - Suitable for long-running server workloads.
3. **Security** - Supports permissions and access control.
4. **Automation** - Supports powerful shell scripting.
5. **Performance** - Efficient resource utilization.
6. **Cloud Compatibility** - Widely used in cloud infrastructure.
7. **Container Support** - Provides kernel features used by containers.
8. **Flexibility** - Supports customization and configuration.

### Popular Linux Distributions

| Distribution | Common Usage |
|---|---|
| Ubuntu | Cloud servers and development |
| Amazon Linux | AWS workloads |
| Red Hat Enterprise Linux | Enterprise environments |
| Debian | Stable server environments |
| Rocky Linux | Enterprise servers |
| AlmaLinux | Enterprise servers |
| Fedora | Development and newer technologies |

### Learning References

- [Linux Foundation](https://www.linuxfoundation.org/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Amazon Linux 2023 Documentation](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html)

---

## Topic 3: Linux Architecture

Linux consists of several layers that work together to manage system resources.

### Components of Linux Architecture

| Component | Purpose |
|---|---|
| Hardware | CPU, memory, storage and network devices |
| Kernel | Manages hardware and system resources |
| System Libraries | Provide interfaces for applications |
| Shell | Interprets user commands |
| System Utilities | Perform system administration tasks |
| Applications | Programs used by users |

### What is a Kernel?

The kernel is the core component of an operating system.

It manages:

- CPU scheduling
- Memory allocation
- Process execution
- Device drivers
- File systems
- Networking
- System calls

### What is a Shell?

A shell is a command interpreter that allows users to interact with the operating system.

### Popular Linux Shells

| Shell | Description |
|---|---|
| Bash | Bourne Again Shell |
| sh | Traditional shell interface |
| Zsh | Feature-rich interactive shell |
| Ksh | Korn Shell |
| Fish | Friendly Interactive Shell |

### Architecture References

- [Linux Kernel Documentation](https://docs.kernel.org/)
- [GNU Bash Documentation](https://www.gnu.org/software/bash/manual/)

---

## Topic 4: Linux File System Hierarchy

Linux organizes files and directories in a hierarchical structure starting from the root directory (/).

| Directory | Purpose |
|---|---|
| / | Root directory |
| /bin | Essential user commands |
| /sbin | System administration commands |
| /etc | System configuration files |
| /home | User home directories |
| /root | Root user's home directory |
| /var | Variable data and logs |
| /var/log | System and application logs |
| /tmp | Temporary files |
| /usr | Applications, libraries and utilities |
| /opt | Optional application software |
| /boot | Boot-related files |
| /dev | Device files |
| /proc | Process and kernel information |
| /sys | Kernel and device information |
| /mnt | Temporary mount points |
| /media | Removable media mount points |

On modern Linux distributions, some directories such as /bin and /sbin may be symbolic links to directories under /usr.

### File System Reference

- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)

---

## Topic 5: Basic Linux Commands

### File and Directory Management

| Command | Purpose |
|---|---|
| pwd | Display current working directory |
| ls | List files and directories |
| ls -l | Display detailed file information |
| ls -a | Display hidden files |
| ls -lah | Display detailed information with readable sizes |
| cd | Change directory |
| mkdir | Create a directory |
| mkdir -p | Create nested directories |
| touch | Create an empty file or update timestamps |
| cp | Copy files |
| cp -r | Copy directories recursively |
| mv | Move or rename files |
| rm | Remove files |
| rm -r | Remove directories recursively |
| rmdir | Remove empty directories |
| tree | Display directory structure, if installed |

### Hands-on Practice

    mkdir -p devops-practice/linux
    cd devops-practice/linux
    touch notes.txt
    echo "Learning Linux for DevOps" > notes.txt
    cat notes.txt
    cp notes.txt backup.txt
    mv backup.txt linux-backup.txt
    ls -lah

### Important Note

Be careful when using rm -rf.

It recursively removes files and directories without confirmation. Always verify the target path before executing destructive commands.

---

## Topic 6: File Viewing and Text Processing

| Command | Purpose |
|---|---|
| cat | Display file contents |
| less | View large files interactively |
| more | View files page by page |
| head | Display the first lines |
| tail | Display the last lines |
| tail -f | Follow file updates |
| grep | Search for matching text |
| awk | Process structured text |
| sed | Transform text |
| sort | Sort lines |
| uniq | Remove adjacent duplicate lines |
| wc | Count lines, words and bytes |
| cut | Extract selected fields |
| tr | Translate or remove characters |
| tee | Write output to a file and standard output |

### Create a Sample Log File

    printf "INFO Application started\nERROR Database unavailable\nINFO Request completed\nERROR Connection failed\n" > app.log

### Search for Errors

    grep "ERROR" app.log

### Case-Insensitive Search

    grep -i "error" app.log

### Count Error Lines

    grep -c "ERROR" app.log

### Display the Last 10 Lines

    tail -n 10 app.log

### Monitor Logs in Real Time

    tail -f app.log

Press Ctrl+C to stop monitoring.

### Extract the First Column

    awk '{print $1}' app.log

### Replace Text

    sed 's/ERROR/WARNING/g' app.log

This command displays the modified text without changing the original file.

### Count Unique Log Levels

    awk '{print $1}' app.log | sort | uniq -c

### Real-World DevOps Use Cases

- Troubleshooting application failures.
- Searching CI/CD pipeline logs.
- Analyzing error messages.
- Monitoring application logs.
- Extracting information from configuration files.

---

## Topic 7: Linux File Permissions

Linux uses file permissions to control who can read, write and execute files.

### Permission Types

| Permission | Symbol | Numeric Value |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

### Permission Categories

| Category | Description |
|---|---|
| User (u) | File owner |
| Group (g) | Associated group |
| Others (o) | Other users |

### Understanding File Permissions

Example:

    -rwxr-xr--

Explanation:

| Section | Meaning |
|---|---|
| - | Regular file |
| rwx | Owner can read, write and execute |
| r-x | Group can read and execute |
| r-- | Others can only read |

### Common Permission Values

| Permission | Meaning |
|---|---|
| 400 | Owner read only |
| 600 | Owner read and write |
| 644 | Owner read/write, others read |
| 700 | Owner has full permissions |
| 755 | Owner has full permissions, others read/execute |
| 777 | Everyone has full permissions |

Avoid using 777 unless there is a specific and justified requirement.

### chmod - Change Permissions

    chmod 755 script.sh

    chmod +x script.sh

    chmod 600 private.key

### chown - Change Ownership

    sudo chown user:group filename

Replace user and group with existing system accounts.

### chgrp - Change Group Ownership

    sudo chgrp developers filename

### Directory Permissions

- Read: List directory entries.
- Write: Create, remove or rename entries when other required permissions allow.
- Execute: Access or traverse the directory.

### Real-World DevOps Example

Before connecting to an AWS EC2 instance using an SSH client on Linux:

    chmod 400 devops-learning-key.pem

This restricts access to the private key.

---

## Topic 8: Linux User and Group Management

| Command | Purpose |
|---|---|
| whoami | Display current username |
| who | Display logged-in users |
| id | Display user and group IDs |
| groups | Display group membership |
| useradd | Create a user |
| usermod | Modify a user |
| userdel | Delete a user |
| groupadd | Create a group |
| passwd | Change a password |
| sudo | Execute authorized commands with elevated privileges |
| su | Switch user |

### Important Configuration Files

| File | Purpose |
|---|---|
| /etc/passwd | User account information |
| /etc/shadow | Protected password hashes and aging information |
| /etc/group | Group information |
| /etc/sudoers | Sudo access configuration |

### Create a User

    sudo useradd -m devopsuser

    sudo passwd devopsuser

### Create a Group

    sudo groupadd developers

### Add a User to a Group

    sudo usermod -aG developers devopsuser

### Verify Group Membership

    id devopsuser

### Security Best Practice

- Follow the principle of least privilege.
- Avoid using the root account for daily activities.
- Grant only the required permissions.
- Use visudo when editing sudoers configuration.

---

## Topic 9: Linux Process Management

A process is an instance of a running program.

Each process has a unique Process ID (PID) while it exists.

### Process Management Commands

| Command | Purpose |
|---|---|
| ps | Display process information |
| ps -ef | Display running processes |
| ps aux | Display detailed process information |
| top | Monitor processes in real time |
| htop | Interactive process monitoring, if installed |
| pgrep | Find process IDs by name |
| kill | Send a signal to a process |
| pkill | Send signals based on process names |
| jobs | Display shell background jobs |
| bg | Resume a job in the background |
| fg | Bring a job to the foreground |
| nohup | Run a command ignoring hangup signals |

### View Running Processes

    ps -ef

### Find a Specific Process

    pgrep -a nginx

### Monitor CPU and Memory

    top

### Gracefully Terminate a Process

    kill -15 PID

### Forcefully Terminate a Process

    kill -9 PID

Replace PID with the actual process ID.

SIGTERM (15) requests graceful termination.

SIGKILL (9) immediately terminates the process and cannot be handled by the application.

Always attempt graceful termination before using SIGKILL.

### Run a Command in the Background

    sleep 300 &

### View Background Jobs

    jobs

### Run a Command After Logout

    nohup sleep 300 > output.log 2>&1 &

For production services, prefer a service manager such as systemd.

---

## Topic 10: Linux Service Management

Modern Linux distributions commonly use systemd to manage system services.

### systemctl Commands

| Command | Purpose |
|---|---|
| systemctl status nginx | Check service status |
| systemctl start nginx | Start a service |
| systemctl stop nginx | Stop a service |
| systemctl restart nginx | Restart a service |
| systemctl reload nginx | Reload supported configuration |
| systemctl enable nginx | Enable startup at boot |
| systemctl disable nginx | Disable startup at boot |
| systemctl is-active nginx | Check whether service is active |
| systemctl list-units --type=service | List loaded service units |

### Practical Example

After installing Nginx:

    sudo systemctl start nginx
    sudo systemctl enable nginx
    systemctl status nginx

### View Service Logs

    sudo journalctl -u nginx

### Follow Service Logs

    sudo journalctl -u nginx -f

### View Recent Logs

    sudo journalctl -u nginx --since "1 hour ago"

### Reference

- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)

---

## Topic 11: Linux Package Management

Package managers install, update and remove software packages and manage dependencies.

### Common Package Managers

| Distribution | Package Manager |
|---|---|
| Ubuntu / Debian | APT |
| Amazon Linux 2023 | DNF |
| Amazon Linux 2 | YUM |
| RHEL / Rocky Linux | DNF |
| Fedora | DNF |
| Alpine Linux | APK |

### Ubuntu and Debian Commands

    sudo apt update
    sudo apt install nginx
    sudo apt upgrade
    sudo apt remove nginx

### Amazon Linux 2023 Commands

    sudo dnf check-update
    sudo dnf install nginx
    sudo dnf upgrade
    sudo dnf remove nginx

### Difference Between Update and Upgrade in APT

| Command | Purpose |
|---|---|
| apt update | Refreshes package metadata |
| apt upgrade | Installs available package upgrades |

### DevOps Dependency Management

Operating system dependencies are managed using package managers.

Application dependencies are managed using ecosystem-specific tools.

| Technology | Dependency Tool |
|---|---|
| Python | pip |
| Node.js | npm |
| Java | Maven / Gradle |
| Go | Go Modules |
| .NET | NuGet |

### Dependency Management Best Practices

- Maintain dependency manifests.
- Use lock files where supported.
- Pin or constrain dependency versions.
- Scan dependencies for vulnerabilities.
- Use Dependabot or Renovate for automated update pull requests.
- Test dependency updates through CI/CD pipelines.
- Replace unsupported or end-of-life dependencies.
- Avoid uncontrolled production upgrades.

Dependencies do not normally expire automatically. They may become outdated, vulnerable or unsupported.

---

## Topic 12: Linux System Monitoring

### CPU, Memory and Disk Commands

| Command | Purpose |
|---|---|
| uptime | System uptime and load averages |
| top | CPU, memory and process monitoring |
| free -h | Memory utilization |
| df -h | File system disk utilization |
| df -i | File system inode utilization |
| du -sh | Directory or file size |
| lsblk | Display block devices |
| lscpu | CPU information |
| nproc | Number of available processing units |
| vmstat | System resource statistics |
| iostat | CPU and storage I/O statistics, if installed |

### Check Memory

    free -h

### Check Disk Space

    df -h

### Find Large Directories

    sudo du -xhd1 /var | sort -hr

### Check System Load

    uptime

### Check Operating System Version

    cat /etc/os-release

### Check Kernel Version

    uname -r

### Real-World Scenario

If an application becomes slow:

1. Check CPU usage using top.
2. Check available memory using free -h.
3. Check disk space using df -h.
4. Check disk I/O using iostat.
5. Check running processes.
6. Review application and system logs.
7. Identify the root cause before restarting services.

---

## Topic 13: Linux Networking Commands

| Command | Purpose |
|---|---|
| ip addr | Display network interfaces and IP addresses |
| ip route | Display routing information |
| ping | Test ICMP connectivity |
| curl | Send network requests |
| wget | Retrieve files from network locations |
| ss | Display network sockets |
| dig | Query DNS records |
| nslookup | Perform DNS lookups |
| traceroute | Trace network paths |
| nc | Test TCP or UDP connectivity |
| hostname | Display system hostname |
| ssh | Connect securely to remote servers |

Some networking utilities may require installation.

### Check IP Addresses

    ip addr

### Check Routing

    ip route

### Test Network Connectivity

    ping -c 4 example.com

### Check HTTP Response Headers

    curl -I https://example.com

### Check Listening Ports

    sudo ss -tulnp

### Check DNS Resolution

    dig example.com

### Test Port Connectivity

    nc -vz example.com 443

### Troubleshooting Application Connectivity

1. Verify that the application is running.
2. Check whether the required port is listening.
3. Test the application locally using curl.
4. Check firewall rules.
5. Check AWS security groups and network ACLs.
6. Verify DNS resolution and routing.
7. Review application logs.

---

## Topic 14: Linux Pipes and Redirection

### Standard Streams

| Stream | File Descriptor | Purpose |
|---|---|---|
| stdin | 0 | Standard input |
| stdout | 1 | Standard output |
| stderr | 2 | Standard error |

### Redirection Operators

| Operator | Purpose |
|---|---|
| > | Redirect output and overwrite a file |
| >> | Append output to a file |
| < | Read input from a file |
| 2> | Redirect standard error |
| 2>&1 | Redirect standard error to standard output |
| Pipe symbol | Pass output from one command to another |

### Examples

Write output to a file:

    echo "DevOps Learning" > notes.txt

Append output:

    echo "Linux and Shell Scripting" >> notes.txt

Redirect errors:

    ls /nonexistent-directory 2> errors.log

Redirect both output and errors:

    ls /etc /nonexistent-directory > output.log 2>&1

Filter running processes:

    ps -ef | grep nginx

Count error lines:

    grep "ERROR" app.log | wc -l

---

## Topic 15: Environment Variables

Environment variables store configuration values used by processes and applications.

### Common Environment Variables

| Variable | Purpose |
|---|---|
| PATH | Directories searched for executable commands |
| HOME | User home directory |
| USER | Current user name |
| SHELL | User's configured shell |
| PWD | Current working directory |

### Display Environment Variables

    printenv

### Display a Specific Variable

    echo "$PATH"

### Create an Environment Variable

    export APP_ENV=development

### Verify the Variable

    echo "$APP_ENV"

### Remove the Variable

    unset APP_ENV

### Persistent Environment Variables

For Bash interactive sessions, user-specific configuration can be added to:

    ~/.bashrc

Reload the configuration:

    source ~/.bashrc

### DevOps Use Cases

- Application configuration.
- CI/CD pipeline parameters.
- Environment-specific deployments.
- Docker container configuration.
- Kubernetes application configuration.

Never commit sensitive environment variables or credentials to public GitHub repositories.

---

## Topic 16: What is Shell Scripting?

Shell scripting is the process of writing a sequence of shell commands in a file to automate tasks.

### Why Shell Scripting is Important in DevOps

- Automates repetitive tasks.
- Reduces manual errors.
- Automates deployments.
- Performs server health checks.
- Monitors system resources.
- Processes logs.
- Supports CI/CD pipelines.
- Automates backups.

### What is a Shebang?

The shebang specifies the interpreter used to execute a script.

Example:

    #!/bin/bash

A portable alternative for locating Bash is:

    #!/usr/bin/env bash

### Create Your First Shell Script

Create a file:

    nano hello.sh

Add the following content:

    #!/bin/bash

    echo "Hello, DevOps!"
    echo "Welcome to Shell Scripting"

Save the file and provide execute permission:

    chmod +x hello.sh

Execute the script:

    ./hello.sh

Alternatively:

    bash hello.sh

---

## Topic 17: Shell Scripting Fundamentals

### Variables

    #!/bin/bash

    name="DevOps Engineer"
    echo "Hello, $name"

Do not add spaces around the assignment operator.

### User Input

    #!/bin/bash

    read -r -p "Enter your name: " name
    echo "Welcome, $name"

### Command Substitution

    #!/bin/bash

    current_date=$(date)
    echo "Current date: $current_date"

### Positional Arguments

| Argument | Purpose |
|---|---|
| $0 | Script name |
| $1 | First argument |
| $2 | Second argument |
| $# | Number of arguments |
| $@ | All arguments |
| $? | Exit status of the previous command |
| $$ | Current shell process ID |

### Example

    #!/bin/bash

    echo "Script name: $0"
    echo "Application: $1"
    echo "Environment: $2"

Execute:

    bash deploy.sh nginx development

### Exit Codes

| Exit Code | Meaning |
|---|---|
| 0 | Successful execution |
| Non-zero | Failure or another command-specific status |
| 126 | Command found but cannot execute |
| 127 | Command not found |

Check the previous command's exit status:

    echo "$?"

---

## Topic 18: Conditional Statements

Conditional statements allow scripts to make decisions.

### If-Else Statement

    #!/bin/bash

    number=10

    if [ "$number" -gt 5 ]; then
        echo "Number is greater than 5"
    else
        echo "Number is less than or equal to 5"
    fi

### Numeric Comparison Operators

| Operator | Meaning |
|---|---|
| -eq | Equal |
| -ne | Not equal |
| -gt | Greater than |
| -lt | Less than |
| -ge | Greater than or equal |
| -le | Less than or equal |

### File Test Operators

| Operator | Meaning |
|---|---|
| -f | Regular file exists |
| -d | Directory exists |
| -e | Path exists |
| -r | Readable |
| -w | Writable |
| -x | Executable |
| -s | File exists and is not empty |

### Check Whether a File Exists

    #!/bin/bash

    if [ -f "app.log" ]; then
        echo "Log file exists"
    else
        echo "Log file not found"
    fi

### Check Whether a Service is Running

    #!/bin/bash

    if systemctl is-active --quiet nginx; then
        echo "Nginx is running"
    else
        echo "Nginx is not running"
        exit 1
    fi

---

## Topic 19: Loops in Shell Scripting

Loops execute commands repeatedly.

### For Loop

    #!/bin/bash

    for number in 1 2 3 4 5; do
        echo "$number"
    done

### While Loop

    #!/bin/bash

    count=1

    while [ "$count" -le 5 ]; do
        echo "$count"
        count=$((count + 1))
    done

### Loop Through Environments

    #!/bin/bash

    for environment in dev test prod; do
        echo "Environment: $environment"
    done

### Loop Through Files

    #!/bin/bash

    for file in ./*.log; do
        [ -f "$file" ] || continue
        echo "Processing $file"
    done

### DevOps Use Cases

- Checking multiple servers.
- Processing multiple log files.
- Validating application environments.
- Automating repeated operations.

---

## Topic 20: Functions in Shell Scripting

Functions allow commands to be grouped into reusable blocks.

### Example

    #!/bin/bash

    check_disk() {
        echo "Checking disk utilization"
        df -h
    }

    check_memory() {
        echo "Checking memory utilization"
        free -h
    }

    check_disk
    check_memory

### Benefits

- Code reusability.
- Better readability.
- Easier maintenance.
- Reduced duplication.

---

## Topic 21: Shell Scripting Best Practices

### Error Handling

    #!/bin/bash

    set -euo pipefail

| Option | Purpose |
|---|---|
| set -e | Exit on many unhandled command failures |
| set -u | Treat unset variables as errors |
| set -o pipefail | Detect failures within pipelines |
| set -x | Print expanded commands for debugging |

These options have exceptions and do not replace explicit error handling.

Avoid using set -x when handling secrets because expanded commands may expose sensitive values.

### Additional Best Practices

1. Use meaningful variable names.
2. Quote variable expansions.
3. Validate input arguments.
4. Check command exit statuses.
5. Avoid hardcoding credentials.
6. Use functions for reusable logic.
7. Include comments where necessary.
8. Follow the principle of least privilege.
9. Test scripts before production execution.
10. Use ShellCheck for static analysis.

### Validate Script Syntax

    bash -n script.sh

### Debug a Script

    bash -x script.sh

### Static Analysis

    shellcheck script.sh

ShellCheck must be installed before use.

### References

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [ShellCheck](https://www.shellcheck.net/)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)

---

## Topic 22: Cron Job Scheduling

Cron is used to schedule recurring tasks on Linux systems.

### Cron Syntax

    * * * * * command

| Position | Meaning |
|---|---|
| First | Minute (0-59) |
| Second | Hour (0-23) |
| Third | Day of month (1-31) |
| Fourth | Month (1-12) |
| Fifth | Day of week (0-6, Sunday is 0) |

### Common Cron Expressions

| Expression | Schedule |
|---|---|
| */5 * * * * | Every five minutes |
| 0 * * * * | Every hour |
| 0 2 * * * | Every day at 2 AM |
| 0 9 * * 1 | Every Monday at 9 AM |
| 0 0 1 * * | First day of every month |

### Edit Cron Jobs

    crontab -e

### List Cron Jobs

    crontab -l

### Schedule a Health Check Script

    */5 * * * * /bin/bash /home/ec2-user/scripts/health-check.sh >> /home/ec2-user/health-check.log 2>&1

Create the script at the specified location before scheduling it.

Cron runs with a limited environment. Use absolute paths where necessary.

### DevOps Use Cases

- Scheduled backups.
- Health checks.
- Log maintenance.
- Automated reports.
- Periodic maintenance tasks.

---

## Topic 23: Real-World Shell Scripting Projects

### Project 1: Server Health Check

Filename: health-check.sh

    #!/bin/bash

    set -euo pipefail

    echo "===== SERVER HEALTH REPORT ====="
    echo "Date: $(date)"
    echo "Hostname: $(hostname)"

    echo "===== SYSTEM UPTIME ====="
    uptime

    echo "===== CPU LOAD ====="
    cat /proc/loadavg

    echo "===== MEMORY USAGE ====="
    free -h

    echo "===== DISK USAGE ====="
    df -h

    echo "===== TOP CPU PROCESSES ====="
    ps -eo pid,comm,%cpu,%mem --sort=-%cpu | sed -n '1,6p'

    echo "===== HEALTH CHECK COMPLETED ====="

### Project 2: Disk Usage Alert

Filename: disk-alert.sh

    #!/bin/bash

    set -euo pipefail

    threshold=80

    usage=$(df -P / | awk 'NR==2 {gsub(/%/,"",$5); print $5}')

    if [ "$usage" -ge "$threshold" ]; then
        echo "WARNING: Root disk usage is ${usage}%"
        exit 1
    else
        echo "Disk usage is normal: ${usage}%"
    fi

This script checks the root file system and reports an alert when utilization reaches 80 percent.

### Project 3: Application Health Check

Filename: app-health-check.sh

    #!/bin/bash

    set -euo pipefail

    url="${1:-http://localhost}"

    if curl --fail --silent --show-error --max-time 10 "$url" > /dev/null; then
        echo "Application is responding successfully"
    else
        echo "Application health check failed"
        exit 1
    fi

Execute:

    bash app-health-check.sh http://localhost

### Project 4: Automated Backup

Filename: backup.sh

    #!/bin/bash

    set -euo pipefail

    source_dir="$HOME/devops-practice"
    backup_dir="$HOME/backups"
    timestamp=$(date +%Y%m%d_%H%M%S)

    mkdir -p "$backup_dir"

    if [ ! -d "$source_dir" ]; then
        echo "Source directory does not exist"
        exit 1
    fi

    backup_file="$backup_dir/backup_$timestamp.tar.gz"

    tar -czf "$backup_file" -C "$HOME" devops-practice

    echo "Backup completed: $backup_file"

This script creates a compressed backup of the practice directory.

For production backups, include encryption, retention policies, off-site storage and restore testing.

### Project 5: Log Error Analyzer

Filename: log-analyzer.sh

    #!/bin/bash

    set -euo pipefail

    log_file="${1:-app.log}"

    if [ ! -r "$log_file" ]; then
        echo "Log file is missing or unreadable"
        exit 1
    fi

    error_count=$(awk '/ERROR/ {count++} END {print count+0}' "$log_file")

    echo "Log file: $log_file"
    echo "Total error lines: $error_count"

    if [ "$error_count" -gt 0 ]; then
        echo "Errors detected"
        grep "ERROR" "$log_file"
    else
        echo "No errors detected"
    fi

Execute:

    bash log-analyzer.sh app.log

---

## Topic 24: Linux Interview Questions and Answers

### Q1. What is Linux?

Linux is an open-source, Unix-like operating system kernel. Linux distributions combine the kernel with utilities and applications to provide a complete operating system.

### Q2. What is the difference between Linux and Unix?

Unix refers to a family of operating systems and standards, while Linux is an independently developed Unix-like kernel distributed under an open-source license.

### Q3. What is the difference between Kernel and Shell?

The kernel manages hardware and system resources.

The shell interprets commands and allows users to interact with the operating system.

### Q4. What is the difference between chmod and chown?

chmod changes file permissions.

chown changes file ownership and optionally group ownership.

### Q5. What does chmod 755 mean?

The owner has read, write and execute permissions.

The group and others have read and execute permissions.

### Q6. What is the difference between a process and a thread?

A process has its own virtual address space and resources.

Threads within a process share its address space and many resources while executing independently.

### Q7. What is the difference between kill -15 and kill -9?

kill -15 sends SIGTERM, requesting graceful termination.

kill -9 sends SIGKILL, immediately terminating the process.

### Q8. How do you check CPU and memory utilization?

Use:

    top
    free -h
    vmstat

### Q9. How do you check disk utilization?

Use:

    df -h
    du -sh /path/to/directory

### Q10. How do you find large files?

    sudo find /var -type f -size +100M -print

### Q11. How do you check which process is listening on a port?

    sudo ss -ltnp 'sport = :8080'

### Q12. How do you check whether a service is running?

    systemctl status nginx

### Q13. What is the difference between grep, awk and sed?

| Command | Purpose |
|---|---|
| grep | Searches and filters matching text |
| awk | Processes records and fields |
| sed | Performs text transformations |

### Q14. What is a cron job?

A cron job is a scheduled task that runs automatically according to a configured schedule.

### Q15. What is the difference between a hard link and a symbolic link?

| Hard Link | Symbolic Link |
|---|---|
| References the same inode | References a path |
| Normally cannot cross file systems | Can cross file systems |
| Remains valid when another filename is removed | May break when the target path is removed |

### Q16. What is an inode?

An inode stores file metadata and information used to locate file data.

File names are stored in directory entries that reference inodes.

### Q17. What is the difference between df and du?

df reports file system space utilization.

du reports space used by files and directories.

### Q18. What is a zombie process?

A zombie is a terminated process whose exit status has not yet been collected by its parent process.

### Q19. What is load average?

Load average represents the average number of tasks that are runnable or in uninterruptible sleep over 1, 5 and 15 minutes.

### Q20. What is Shell Scripting?

Shell scripting is writing shell commands and control logic in a file to automate tasks.

### Q21. What is the difference between $@ and $#?

$@ represents all positional arguments.

$# represents the number of positional arguments.

### Q22. What is the purpose of set -euo pipefail?

It enables stricter Bash error handling for command failures, unset variables and pipeline failures.

### Q23. How do you debug a shell script?

    bash -n script.sh
    bash -x script.sh
    shellcheck script.sh

### Q24. How do you monitor application logs in real time?

    tail -f app.log

For systemd services:

    journalctl -u nginx -f

### Q25. How do you automate repetitive Linux tasks?

Using shell scripts, cron jobs, systemd timers, Ansible and CI/CD pipelines.

---

## Topic 25: Real-World DevOps Troubleshooting Scenarios

### Scenario 1: Server Disk Usage Reaches 95 Percent

Troubleshooting commands:

    df -h
    df -i
    sudo du -xhd1 /var | sort -hr
    sudo find /var -type f -size +100M -print

Identify large files, logs and unnecessary data.

Do not delete application files or production logs without verifying their purpose and retention requirements.

### Scenario 2: Application is Not Accessible

Troubleshooting commands:

    systemctl status nginx
    sudo ss -tulnp
    curl -I http://localhost
    sudo journalctl -u nginx -n 50

Check application health, listening ports, firewall rules and network connectivity.

### Scenario 3: High CPU Utilization

Troubleshooting commands:

    top
    uptime
    ps -eo pid,comm,%cpu,%mem --sort=-%cpu | head

Identify the process consuming CPU and investigate the application before taking corrective action.

### Scenario 4: Server Memory Utilization is High

Troubleshooting commands:

    free -h
    vmstat 1 5
    ps -eo pid,comm,%cpu,%mem --sort=-%mem | head

Check available memory, swap activity and memory-intensive processes.

Linux uses available memory for caching, so low free memory alone does not indicate a problem.

### Scenario 5: Permission Denied While Executing a Script

Troubleshooting commands:

    ls -l script.sh
    whoami
    id
    chmod +x script.sh

Verify ownership, permissions, interpreter and file system execution restrictions.

### Scenario 6: SSH Connection Failure

Check:

- EC2 instance status.
- Correct public IP address.
- Security group inbound rules.
- SSH port 22.
- Correct username.
- Correct private key.
- Network connectivity.
- SSH service status.

Debug using:

    ssh -v -i key.pem ec2-user@PUBLIC_IP

---

## Topic 26: Linux Security Best Practices

1. Follow the principle of least privilege.
2. Use SSH key-based authentication.
3. Avoid direct root SSH login.
4. Restrict unnecessary network ports.
5. Apply tested operating system security updates.
6. Protect private keys and credentials.
7. Monitor system and application logs.
8. Use appropriate file permissions.
9. Remove unnecessary software and services.
10. Maintain and test backups.
11. Avoid running applications as root unless required.
12. Never commit passwords, tokens or private keys to GitHub.

---

## Hands-on Practice Checklist

- [ ] Connect to an AWS EC2 Linux instance.
- [ ] Practice file and directory commands.
- [ ] Understand Linux file system hierarchy.
- [ ] Practice grep, awk and sed.
- [ ] Configure file permissions.
- [ ] Create Linux users and groups.
- [ ] Monitor CPU, memory and disk usage.
- [ ] Install and manage Nginx.
- [ ] Troubleshoot network connectivity.
- [ ] Create environment variables.
- [ ] Write a basic shell script.
- [ ] Practice conditional statements.
- [ ] Practice loops and functions.
- [ ] Create a server health check script.
- [ ] Create a disk utilization alert script.
- [ ] Create an application health check script.
- [ ] Create an automated backup script.
- [ ] Create a log analyzer script.
- [ ] Schedule a cron job.
- [ ] Validate scripts using ShellCheck.
- [ ] Clean up unused AWS resources.

---

## Key Takeaways

- Linux is a foundational skill for DevOps Engineers.
- Linux commands are essential for server administration and troubleshooting.
- File permissions and ownership improve system security.
- Process and service management help maintain application availability.
- Networking commands help diagnose connectivity issues.
- Shell scripting automates repetitive operational tasks.
- Cron enables scheduled automation.
- Monitoring and troubleshooting are essential production responsibilities.
- Secure and maintainable automation is a core DevOps practice.

---

## Learning Resources

### Course Reference

- [Abhishek Veeramalla - YouTube Channel](https://www.youtube.com/@AbhishekVeeramalla)

### Linux Documentation

- [Linux Foundation](https://www.linuxfoundation.org/)
- [Linux Kernel Documentation](https://docs.kernel.org/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Amazon Linux 2023 Documentation](https://docs.aws.amazon.com/linux/al2023/ug/what-is-amazon-linux.html)
- [GNU Coreutils Manual](https://www.gnu.org/software/coreutils/manual/)
- [Filesystem Hierarchy Standard](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)

### Shell Scripting Resources

- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [ShellCheck](https://www.shellcheck.net/)
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)
- [GNU Awk Manual](https://www.gnu.org/software/gawk/manual/)
- [GNU Sed Manual](https://www.gnu.org/software/sed/manual/)

### System Administration

- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
- [Cron Manual](https://man7.org/linux/man-pages/man5/crontab.5.html)

---

**Learning | Practicing | Sharing 🚀**
