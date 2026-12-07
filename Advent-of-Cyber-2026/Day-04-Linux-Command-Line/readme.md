# Day 04 — Linux Command Line and System Investigation

### Advent of Cyber 2026 | /home Alone

## Executive Summary

Linux is widely used in cybersecurity, server infrastructure, cloud computing, penetration testing and security operations. Understanding the Linux command line is an essential skill for investigating systems, identifying security weaknesses and performing administrative operations.

This exercise focused on investigating a previously unattended Linux machine through terminal-based commands. The investigation covered filesystem navigation, user identification, system information gathering, resource monitoring, service inspection and Bash script analysis.

The exercise also introduced security concerns associated with unmanaged infrastructure, unnecessary running services, inadequate system maintenance and sensitive information embedded within scripts.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 04 |
| Room | /home Alone |
| Difficulty | Beginner |
| Security Domain | Linux and System Security |
| Security Perspective | System Investigation and Blue Team |
| Operating System | Ubuntu Linux |
| Environment | Virtual Machine |
| Interface | Linux Command Line |
| Completion | 100% |
| Exercise Type | Guided Practical Investigation |

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Linux System Investigation](#task-2--linux-system-investigation)
- [Filesystem Navigation](#filesystem-navigation)
- [User and System Identification](#user-and-system-identification)
- [File Content Analysis](#file-content-analysis)
- [System Health Assessment](#system-health-assessment)
- [Service Investigation](#service-investigation)
- [Bash Script Analysis](#bash-script-analysis)
- [Task 3 — Epilogue](#task-3--epilogue)
- [Command Reference](#command-reference)
- [Security Findings](#security-findings)
- [Defensive Countermeasures](#defensive-countermeasures)
- [Real-World Applications](#real-world-applications)
- [Learning Outcomes](#learning-outcomes)

---

## Learning Objectives

- Understand the structure of a Linux filesystem.
- Navigate directories using terminal commands.
- Identify the current user and system hostname.
- Retrieve basic operating system information.
- Examine file contents without modifying them.
- Monitor system memory and disk utilization.
- Understand system uptime and operational health.
- Identify and investigate running services.
- Understand Bash scripts and command pipelines.
- Recognize security risks within unmanaged systems.

---

## Task 1 — Introduction

### Incident Overview

The exercise introduced an infrastructure inventory investigation involving an older Linux machine that had remained operational without regular supervision.

The objective was to understand the machine's identity, operating condition, running services and the applications stored within its filesystem.

An unmanaged system can introduce security risks because its software, configuration and operational status may no longer be monitored by the organization.

### Importance of Asset Inventory

Asset inventory allows organizations to maintain visibility into their infrastructure.

| Inventory Attribute | Security Purpose |
|---|---|
| Hostname | Identifies individual systems |
| Operating system | Supports vulnerability and patch assessment |
| Running services | Identifies potentially exposed applications |
| System uptime | Provides operational history |
| Disk utilization | Identifies resource and maintenance concerns |
| Application files | Supports configuration and security analysis |
| System ownership | Establishes administrative responsibility |

Without accurate asset inventory, organizations may overlook systems that require security updates, configuration changes or decommissioning.

### Lab Connection Architecture

The room provided an authorized virtual machine accessible through the browser-based split-screen environment, with SSH over VPN available as an alternative.

```mermaid
flowchart TD
    A[Security Analyst]
    A --> B[Browser-based terminal]
    A --> C[Authorized VPN connection]
    C --> D[SSH session]
    B --> E[Linux Virtual Machine]
    D --> E
    E --> F[Filesystem]
    E --> G[System resources]
    E --> H[Running services]
    E --> I[Application files]
```

### Secure Shell

SSH, or Secure Shell, is a protocol used to establish encrypted remote connections to systems.

A general SSH connection follows this syntax:

```bash
ssh username@hostname
```

SSH is commonly used for remote system administration, server management and authorized security investigations.

The actual lab credentials are intentionally excluded from this report.

---

## Task 2 — Linux System Investigation

The practical investigation focused on gathering information about the Linux machine without modifying its configuration.

The commands introduced throughout the exercise provided visibility into the filesystem, system identity, resource usage and running applications.

### Investigation Workflow

```mermaid
flowchart TD
    A[Access authorized Linux system]
    A --> B[Identify current location]
    B --> C[Examine directory contents]
    C --> D[Identify user and hostname]
    D --> E[Review system information]
    E --> F[Assess resource utilization]
    F --> G[Inspect running services]
    G --> H[Review application files]
    H --> I[Document security observations]
```

---

## Filesystem Navigation

### Understanding the Linux Filesystem

Linux organizes files and directories within a hierarchical structure beginning at the root directory.

Unlike operating systems that commonly expose separate drive letters, Linux presents mounted filesystems within a unified directory hierarchy.

The root directory is represented by:

```text
/
```

### Common Linux Directories

```text
/
├── etc/          System configuration
├── home/         User home directories
├── root/         Root user's home directory
├── var/
│   ├── log/      Common location for system logs
│   └── www/      Common location for web content
├── tmp/          Temporary files
├── usr/          Applications, libraries and utilities
├── proc/         Virtual process and kernel information
├── dev/          Device files
└── boot/         Boot-related files
```

### Directory Reference

| Directory | Purpose | Security Relevance |
|---|---|---|
| `/etc` | System configuration | Configuration auditing |
| `/home` | User files | User account investigations |
| `/root` | Root user's home | Privileged account security |
| `/var/log` | Common log storage | Incident investigation |
| `/var/www` | Common web application storage | Web server analysis |
| `/tmp` | Temporary files | Investigation of suspicious temporary artifacts |
| `/proc` | Process and kernel information | Runtime system analysis |
| `/dev` | Device interfaces | Hardware and device investigation |
| `/boot` | Boot-related components | System integrity |

### The pwd Command

The `pwd` command displays the current working directory.

```bash
pwd
```

**Purpose:** Establish the current filesystem location before beginning an investigation.

Illustrative output:

```text
/home/analyst
```

Knowing the current directory is important because relative file paths are interpreted from this location.

### The ls Command

The `ls` command lists files and directories.

```bash
ls
```

Additional options provide more detailed information.

```bash
ls -l
ls -a
ls -la
```

| Option | Description |
|---|---|
| `-l` | Displays detailed file information |
| `-a` | Includes hidden files |
| `-h` | Displays file sizes in human-readable units when used with an appropriate listing format |
| `-la` | Combines detailed listing and hidden file visibility |

### Understanding File Permissions

A detailed directory listing may display information similar to the following illustrative example:

```text
-rw-r--r-- 1 analyst analyst 2048 Dec 1 09:00 report.txt
```

| Component | Meaning |
|---|---|
| `-` | Regular file |
| `rw-` | Owner permissions |
| `r--` | Group permissions |
| `r--` | Other user permissions |
| `analyst` | File owner |
| `2048` | File size in bytes |
| `report.txt` | File name |

File permissions are represented using three primary characters:

| Character | Permission |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |

Permission analysis is useful for identifying files that may be accessible or modifiable by unauthorized users.

This permission breakdown is supplementary technical knowledge extending the directory-listing concepts introduced in the room.

### Hidden Files

Linux filenames beginning with a period are conventionally treated as hidden files.

Examples include:

```text
.bashrc
.profile
.config
```

Hidden files are not inherently malicious. However, examining them can be important during an authorized security investigation.

### The cd Command

The `cd` command changes the current working directory.

```bash
cd /var/www
```

Common navigation operations:

| Command | Purpose |
|---|---|
| `cd /` | Navigate to the root directory |
| `cd ~` | Navigate to the current user's home |
| `cd ..` | Navigate to the parent directory |
| `cd -` | Return to the previous working directory |
| `cd directory` | Enter a named directory |

### Absolute and Relative Paths

An absolute path begins at the root directory.

```text
/var/www/html
```

A relative path is interpreted from the current working directory.

```text
html
```

Understanding the difference is essential for locating files accurately and avoiding unintended operations.

---

## User and System Identification

### The whoami Command

The `whoami` command displays the effective username associated with the current session.

```bash
whoami
```

Illustrative output:

```text
analyst
```

This helps establish the identity under which commands are being executed.

From a security perspective, identifying the current account is important when evaluating access permissions and administrative privileges.

### The hostname Command

The `hostname` command displays the system's hostname.

```bash
hostname
```

Illustrative output:

```text
linux-lab
```

Hostnames assist with asset identification, network administration and incident investigation.

### Understanding the Shell Prompt

A common Linux shell prompt follows this structure:

```text
username@hostname:directory$
```

| Component | Meaning |
|---|---|
| `username` | Current user |
| `hostname` | System identifier |
| `directory` | Current working directory |
| `$` | Conventional non-root shell indicator |
| `#` | Conventional root shell indicator |

Shell prompts can be customized, so their appearance alone should not be treated as proof of privileges.

### The uptime Command

The `uptime` command displays information about how long the system has been running.

```bash
uptime
```

A more readable uptime display is available using:

```bash
uptime -p
```

The standard output generally includes:

- Current system time.
- Time elapsed since the last boot.
- Number of logged-in users.
- System load averages.

### Security Significance of Uptime

Extended uptime may indicate a stable system, but it can also suggest that a machine has not been regularly restarted or maintained.

Potential concerns include:

- Pending updates that require a reboot.
- Long-running legacy applications.
- Forgotten infrastructure.
- Inadequate maintenance procedures.

High uptime alone does not establish that a system is vulnerable or compromised. Additional investigation is required.

---

## File Content Analysis

### The cat Command

The `cat` command can display the contents of a file directly in the terminal.

```bash
cat report.txt
```

It is useful for examining short text files, configuration files and scripts.

### The less Command

The `less` command provides an interactive view of text files.

```bash
less report.txt
```

Unlike displaying an entire file at once, `less` allows the investigator to navigate through longer content.

| Key | Function |
|---|---|
| Up and Down arrows | Navigate between lines |
| Space | Move forward by one screen |
| `b` | Move backward by one screen |
| `/` | Search forward |
| `n` | Move to the next search result |
| `q` | Exit the viewer |

### Investigation Relevance

File analysis can reveal useful information about:

- Historical application development.
- System configuration.
- Administrative notes.
- Previously recorded operational activity.
- Application dependencies.
- Potentially sensitive information.

The exercise involved examining an existing text file to understand the historical purpose of the machine and its application.

---

## System Health Assessment

System health checks provide visibility into the operating environment and resource consumption.

### Linux Distribution Information

The following command displays distribution information on systems where the utility is available:

```bash
lsb_release -a
```

The `-a` option requests all supported distribution information.

Typical fields include:

| Field | Description |
|---|---|
| Distributor ID | Linux distribution |
| Description | Distribution and version details |
| Release | Release number |
| Codename | Distribution release codename |

The exercise demonstrated identifying an Ubuntu Linux environment.

Operating system identification helps determine applicable security advisories, software compatibility and maintenance requirements.

### Memory Analysis

The `free` command displays system memory and swap utilization.

```bash
free -h
```

The `-h` option presents values using human-readable units.

### Understanding Memory Information

| Field | Description |
|---|---|
| Total | Total memory available to the system |
| Used | Memory currently accounted for as used |
| Free | Completely unused memory |
| Shared | Memory used by shared-memory facilities |
| Buff/cache | Memory associated with buffers and caches |
| Available | Estimated memory available for new applications without swapping |

Linux uses otherwise available memory for caching to improve performance.

Consequently, a low value in the `free` column does not automatically indicate memory exhaustion. The `available` value and overall system behaviour provide better context.

### Disk Usage Analysis

The `df` command reports filesystem storage utilization.

```bash
df -h
```

### Understanding Disk Information

| Field | Description |
|---|---|
| Filesystem | Filesystem or storage device |
| Size | Total filesystem capacity |
| Used | Consumed storage |
| Avail | Available storage |
| Use% | Percentage of storage in use |
| Mounted on | Filesystem mount location |

The exercise demonstrated a machine with elevated disk utilization, introducing the importance of storage monitoring and log maintenance.

### System Resource Assessment

```mermaid
flowchart TD
    A[System health assessment]
    A --> B[Operating system]
    A --> C[Memory]
    A --> D[Storage]
    A --> E[Uptime]

    B --> B1[lsb_release -a]
    C --> C1[free -h]
    D --> D1[df -h]
    E --> E1[uptime -p]

    B1 --> F[Operational observations]
    C1 --> F
    D1 --> F
    E1 --> F

    F --> G[Maintenance and security assessment]
```

### Security Implications of Resource Exhaustion

Insufficient system resources can affect both operational availability and security monitoring.

| Resource Issue | Potential Impact |
|---|---|
| High disk utilization | Application failures and inability to store logs |
| Memory pressure | Reduced performance and process termination |
| Uncontrolled log growth | Storage exhaustion |
| Unexpected resource consumption | Possible application faults or suspicious activity |

Resource exhaustion is not necessarily evidence of an attack. It may result from normal workloads, configuration problems or inadequate maintenance.

### Log Rotation

Log rotation manages the growth and retention of log files by periodically rotating, compressing or removing older logs according to configured policies.

Appropriate log management helps maintain sufficient storage while preserving records required for investigations.

The room raised log rotation as a possible maintenance concern rather than establishing it as a confirmed root cause.

---

## Service Investigation

### Understanding Linux Services

A Linux service is commonly a background process responsible for providing system or application functionality.

Examples include:

| Service | Function |
|---|---|
| Apache | Web content delivery |
| SSH | Secure remote access |
| Cron | Scheduled task execution |
| Database services | Application data storage |
| Logging services | Event recording and monitoring |

### Systemd

Systemd is a system and service manager used by many Linux distributions.

It manages service execution, dependencies, startup behaviour and system runtime state.

### The systemctl Command

The `systemctl` utility communicates with systemd.

To examine overall system status:

```bash
systemctl status
```

To examine an individual service:

```bash
systemctl status apache2
```

The exercise used service inspection to identify an active Apache HTTP server.

### Understanding Service Status

| Status Field | Meaning |
|---|---|
| Loaded | Indicates whether the service definition is loaded |
| Active | Describes the current runtime state |
| Main PID | Primary process identifier |
| Tasks | Tasks associated with the service |
| Memory | Memory consumption |
| CPU | CPU usage information |
| CGroup | Associated control group and processes |

### Common Service States

| State | Description |
|---|---|
| Active | Service is active |
| Inactive | Service is not currently active |
| Failed | Service encountered a failure |
| Activating | Service is starting |
| Deactivating | Service is stopping |
| Degraded | Overall system state may contain failed units |

An enabled service is configured to start through its associated startup mechanisms, while an active service is currently running or otherwise active according to its unit type.

These are separate concepts.

### Apache HTTP Server

Apache is a web server used to process HTTP requests and deliver web content.

The exercise introduced examining web application files within a common Linux web-content directory.

```mermaid
flowchart TD
    A[Web browser]
    A -->|HTTP request| B[Apache HTTP Server]
    B --> C[Server configuration]
    B --> D[Web application directory]
    D --> E[HTML documents]
    D --> F[Application scripts]
    D --> G[Supporting files]
    E --> H[HTTP response]
    F --> H
    H --> A
```

This diagram represents a simplified web-server architecture. Actual file locations and script execution depend on the server configuration.

### Security Relevance of Service Enumeration

Investigating running services helps security professionals understand the system's attack surface.

Potential concerns include:

- Unnecessary services.
- Unsupported software.
- Insecure configurations.
- Unmonitored web applications.
- Excessive service privileges.
- Unexpected background processes.

The existence of a running service does not establish a vulnerability. Its configuration, exposure, software version and operational purpose must also be evaluated.

---

## Bash Script Analysis

### What Is Bash?

Bash is a command-line shell and scripting language commonly used on Linux systems.

Bash scripts allow multiple commands and operations to be organized into reusable files.

Scripts are commonly used for:

- System administration.
- Task automation.
- File processing.
- Application maintenance.
- Security monitoring.
- Log analysis.

### Bash Script Structure

The following is an original illustrative example:

```bash
#!/bin/bash

echo "System information"
hostname
uptime -p
```

### Script Components

| Component | Purpose |
|---|---|
| `#!/bin/bash` | Specifies the intended script interpreter |
| `echo` | Displays text |
| `hostname` | Retrieves the system hostname |
| `uptime -p` | Displays human-readable system uptime |

The `.sh` extension is a common naming convention rather than a requirement. File extensions and terminal colours alone do not determine whether a file is executable.

### Static Script Inspection

The exercise focused on reading an existing Bash script to understand its functionality.

Inspecting unfamiliar scripts before executing them is an important security practice.

A script may contain:

- System commands.
- Application logic.
- Hardcoded file paths.
- Configuration values.
- Input-processing functions.
- Sensitive information.
- Potentially unsafe operations.

The practical exercise demonstrated why application source files should be included in security reviews.

### Command Pipelines

The pipe operator connects the standard output of one command to the standard input of another command.

```bash
cat example.sh | less
```

The first command reads the file, while the second provides an interactive view of its contents.

For this particular operation, `less example.sh` can also read the file directly.

### Linux Pipeline Architecture

```mermaid
flowchart LR
    A[Text or script file]
    A --> B[cat]
    B -->|Standard output| C[Pipe]
    C -->|Standard input| D[less]
    D --> E[Interactive terminal view]
```

Pipelines are particularly useful when combining multiple command-line utilities to process information.

### Sensitive Information in Source Code

One of the security concepts demonstrated by the exercise was the risk of embedding sensitive information directly inside application scripts.

Hardcoded sensitive values can become exposed through:

- Unauthorized file access.
- Accidental publication.
- Improper filesystem permissions.
- Source code repositories.
- Backup files.
- Application misconfiguration.

The exercise demonstrated sensitive information discovery through source inspection. The challenge-specific secret has been intentionally excluded.

### Static Analysis vs Dynamic Analysis

| Analysis Type | Description |
|---|---|
| Static analysis | Examines code without executing it |
| Dynamic analysis | Observes behaviour during execution |

This exercise primarily involved introductory static inspection of a script rather than advanced automated code analysis.

---

## Task 3 — Epilogue

The final task concluded the investigation by emphasizing the importance of maintaining visibility into operational infrastructure.

The exercise connected basic Linux commands with practical cybersecurity activities such as:

- System inventory.
- Asset discovery.
- Resource monitoring.
- Service identification.
- Application inspection.
- Security risk recognition.

The investigation demonstrated that even basic command-line knowledge can provide valuable information about the condition and security posture of a system.

---

## Command Reference

| Command | Function | Security Application |
|---|---|---|
| `pwd` | Display current directory | Filesystem orientation |
| `ls` | List directory contents | File and directory discovery |
| `ls -l` | Detailed directory listing | Permission and ownership review |
| `ls -a` | Include hidden files | Artifact discovery |
| `ls -la` | Detailed listing including hidden files | Filesystem investigation |
| `cd` | Change directory | Filesystem navigation |
| `whoami` | Display effective username | Account identification |
| `hostname` | Display system hostname | Asset identification |
| `uptime` | Display uptime and load information | Operational assessment |
| `uptime -p` | Human-readable uptime | System maintenance assessment |
| `cat` | Display file contents | File and script analysis |
| `less` | Interactively view file contents | Longer file inspection |
| `lsb_release -a` | Retrieve distribution information | Operating system identification |
| `free -h` | Display memory usage | Resource monitoring |
| `df -h` | Display filesystem usage | Storage analysis |
| `systemctl status` | Examine system runtime status | Service investigation |
| `systemctl status apache2` | Examine Apache service | Web infrastructure assessment |
| `cat example.sh \| less` | View script content through a pipeline | Static script inspection |

### Additional Command Reference

The following commands are useful extensions for future Linux investigations. They were not demonstrated as completed activities in this room.

| Command | Purpose |
|---|---|
| `id` | Display user and group identifiers |
| `uname -a` | Display kernel and system information |
| `ps aux` | List running processes |
| `ss -tuln` | Examine listening TCP and UDP sockets |
| `du -sh directory` | Summarize directory storage utilization |
| `systemctl --failed` | Display failed systemd units |
| `journalctl -u apache2` | Examine journal records associated with Apache |
| `lsblk` | Display block devices |

---

## Security Findings

The following observations summarize the security concerns introduced during the guided investigation.

| Observation | Potential Risk | Recommended Assessment |
|---|---|---|
| Unattended Linux infrastructure | Inadequate maintenance and monitoring | Review asset ownership and operational requirements |
| Extended system uptime | Potential deferred maintenance | Examine update and reboot history |
| Elevated disk utilization | Service disruption or logging failures | Review storage and log retention |
| Degraded system status | Failed system components | Investigate affected units |
| Active legacy web service | Potentially unnecessary attack surface | Validate application purpose and exposure |
| Sensitive information in scripts | Unauthorized information disclosure | Review source code and secret management |

These observations represent potential security and operational risks. They should not be interpreted as confirmed exploitation or evidence of an actual production compromise.

---

## Defensive Countermeasures

The following recommendations extend the room's concepts into real-world Linux security practices.

### Infrastructure Management

- Maintain an accurate inventory of Linux systems.
- Assign responsibility for system administration.
- Review system lifecycle and support status.
- Decommission infrastructure that is no longer required.

### System Hardening

- Apply appropriate operating system and application updates.
- Disable unnecessary services after validating operational dependencies.
- Implement the principle of least privilege.
- Review file ownership and permissions.
- Restrict administrative and remote access.

### Resource Monitoring

- Monitor disk utilization and available memory.
- Configure appropriate log rotation.
- Establish alerts for unusual resource consumption.
- Investigate failed services and recurring operational errors.

### Secure Secret Management

- Avoid embedding credentials directly in source code.
- Use appropriately configured secret management systems.
- Restrict access to sensitive configuration files.
- Rotate exposed credentials.
- Review source code for accidental sensitive information disclosure.

### Preventive and Detective Controls

| Control | Security Benefit |
|---|---|
| Asset inventory | Visibility into operational infrastructure |
| Patch management | Reduction of known software vulnerabilities |
| Service hardening | Reduction of unnecessary attack surface |
| Access control | Prevention of unauthorized access |
| Centralized logging | Improved incident visibility |
| Resource monitoring | Early detection of operational issues |
| Secret management | Reduced credential exposure |
| Source code review | Identification of insecure application practices |

---

## Tools and Technologies

| Technology | Application |
|---|---|
| Ubuntu Linux | Practical operating environment |
| Bash | Command-line interaction |
| Linux core utilities | Filesystem and information gathering |
| Systemd | System and service management |
| Apache HTTP Server | Web service investigation |
| SSH | Available remote-access mechanism |
| Virtual Machine | Authorized isolated lab environment |

---

## Real-World Applications

### Security Operations Centre

SOC analysts use Linux commands to gather system information, inspect artifacts and support security incident investigations.

### Digital Forensics

Filesystem navigation, file inspection and system identification help investigators understand an affected machine and locate relevant evidence.

### Penetration Testing

Authorized security assessments frequently involve understanding system identities, application services and filesystem structures.

### Cloud Security

Linux-based cloud instances require continuous monitoring, secure configuration and appropriate lifecycle management.

### DevSecOps

Source code inspection, secret management and automated system health checks contribute to secure application deployment and infrastructure maintenance.

### System Administration

Linux command-line skills enable administrators to maintain system availability, investigate resource issues and manage operational services.

---

## Learning Outcomes

| Skill | Experience Gained |
|---|---|
| Linux filesystem navigation | Understanding hierarchical directories and paths |
| Account identification | Retrieving user and machine information |
| File inspection | Reviewing text files and scripts |
| Operating system enumeration | Identifying Linux distribution information |
| Resource monitoring | Understanding memory and storage utilization |
| Service investigation | Examining systemd and Apache service information |
| Bash fundamentals | Understanding script structure and functionality |
| Command pipelines | Combining command-line operations |
| Static source inspection | Recognizing sensitive information risks |
| Infrastructure security | Understanding the importance of monitoring and maintenance |

## Key Takeaways

- Linux command-line knowledge is fundamental to cybersecurity investigations.
- System identity should be established before examining an unfamiliar machine.
- Filesystem navigation provides visibility into application and configuration artifacts.
- Uptime, memory and disk usage help assess operational health.
- Running services contribute to a system's potential attack surface.
- Unfamiliar scripts should be inspected before execution.
- Sensitive information should not be embedded directly in source code.
- Effective asset management reduces the risk associated with forgotten infrastructure.
- Security observations require supporting evidence before being classified as confirmed vulnerabilities.

---

## Conclusion

Day 4 established a practical foundation in Linux command-line operations and system investigation.

The guided exercise demonstrated how fundamental Linux utilities can be used to understand system identity, filesystem organization, resource consumption, service activity and application functionality.

It also highlighted the importance of infrastructure maintenance, service monitoring and secure handling of sensitive information.

These skills provide a foundation for further learning in Linux security, system administration, digital forensics, penetration testing and security operations.

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [GNU Coreutils Documentation](https://www.gnu.org/software/coreutils/manual/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/)
- [Ubuntu Documentation](https://documentation.ubuntu.com/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/2.4/)
- [Systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)

---

[Return to Advent of Cyber 2026](../README.md)