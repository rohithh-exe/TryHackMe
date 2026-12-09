# Operating Systems: Introduction

**TryHackMe | Pre Security | Module 03 — Operating Systems Basics**

## Overview

This room explores the operating system as the layer that manages hardware, applications and system resources. The practical scenario involved inspecting a previously used computer to understand its operating environment, hardware configuration, filesystem and stored files.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | Operating Systems Basics |
| Room | Operating Systems: Introduction |
| Environment | Ubuntu Linux with the MATE desktop |
| Exercise Type | Theory and guided GUI lab |
| Tools | System Monitor, file manager, Pluma |
| Practical Outcome | System inspected and challenge file located |

## Learning Objectives

- Explain the role and core duties of an operating system.
- Understand kernel space, user space and system calls.
- Recognize fundamental operating system security mechanisms.
- Differentiate graphical and command-line interfaces.
- Identify common operating system categories and use cases.
- Gather system information and inspect files using a Linux desktop.

---

## Task 1 — Introduction

An operating system (OS) provides the services that allow applications to use computer hardware safely and efficiently. It coordinates processing, memory, storage and connected devices rather than requiring each application to manage hardware directly.

The practical scenario was to investigate an unfamiliar computer before deciding how it could be used.

## Task 2 — The Invisible Manager

### Operating System Architecture

The kernel is the privileged core of the operating system. Ordinary applications run in user space and request kernel services through controlled interfaces such as system calls.

```mermaid
flowchart TD
    U[User] --> A[Applications and GUI or CLI]
    A --> S[System call interface]
    S --> K[Kernel space]
    K --> H[Hardware resources]
    H --> K
    K --> A
```

| Layer | Function |
|---|---|
| User space | Runs ordinary applications with restricted privileges |
| System calls | Allow applications to request services from the kernel |
| Kernel space | Manages resources and performs privileged operations |
| Hardware | CPU, RAM, storage and peripheral devices |

Privilege separation helps prevent a faulty or malicious application from directly interfering with other processes or protected system resources. It reduces risk but does not eliminate all vulnerabilities.

### Core Operating System Duties

| Responsibility | Function | Example |
|---|---|---|
| Process management | Schedules processes and allocates CPU time | Running a browser and music player simultaneously |
| Memory management | Allocates, isolates and reclaims memory | Keeping application address spaces separate |
| File system management | Organizes files, directories, permissions and metadata | Saving a document |
| User management | Manages identities, authentication and access rights | Restricting access to another user's files |
| Device management | Uses drivers and hardware interfaces to manage devices | Connecting a printer or storage device |

Virtual memory gives processes a virtual address space and can support paging to storage. It is not simply extra physical RAM.

### Operating System Security

| Mechanism | Purpose |
|---|---|
| Authentication | Establishes a user's identity |
| Authorization and permissions | Determine allowed operations on resources |
| Process isolation | Restricts interference between running applications |
| System protection | Helps protect critical files, settings and privileged operations |

### Practical Investigation — System Monitor

The lab's desktop shortcut opened System Monitor, where the System tab provided information about the distribution, kernel, desktop environment and hardware.

![System Monitor](./screenshots/01-system-monitor.png)

*Figure 1 — System Monitor captured during the guided Linux lab. Challenge-specific values are omitted in this public version.*

| Observed attribute | Result |
|---|---|
| Distribution | Ubuntu 24.04.1 LTS (Noble Numbat) |
| Architecture | 64-bit |
| Kernel | Linux 6.8.0-1016-aws |
| Desktop environment | MATE |
| Processor | AMD EPYC 7571, two reported logical processors |
| Graphics | llvmpipe (software rendering) |
| Available disk space | 9.1 GB at the time of inspection |

The Ubuntu release, Linux kernel version and MATE desktop version describe different software layers. The available disk space is not the total disk capacity.

---

## Task 3 — OS Interaction and Landscape

### GUI vs CLI

| Attribute | GUI | CLI |
|---|---|---|
| Interaction | Windows, menus and icons | Text commands |
| Typical strengths | Visual navigation and discovery | Precision, scripting and repeatability |
| Example | File manager | Shell |
| Security use | Visual system inspection | Log analysis and automated administrative tasks |

Both interfaces can access operating system services subject to the user's permissions. A CLI does not automatically grant higher privileges.

### Operating System Categories

| Category | Typical use | Examples |
|---|---|---|
| Desktop | Personal computing and productivity | Windows, macOS, Ubuntu |
| Server | Hosting services and managing infrastructure | Windows Server, Ubuntu Server, Debian |
| Mobile | Smartphones and tablets | Android, iOS |
| Embedded and real-time | Dedicated devices and time-sensitive workloads | OpenWrt, FreeRTOS, QNX |
| Virtual and cloud | Guest systems and cloud workloads | Amazon Linux, Rocky Linux, Ubuntu |

These are overlapping deployment categories, not mutually exclusive OS families. A server can have a GUI; cloud virtual machines can run general-purpose operating systems. Containers generally share a host kernel rather than booting a separate guest kernel.

### Practical Investigation — File Systems and User Directories

The lab involved examining the filesystem information in System Monitor and inspecting the home directory using the graphical file manager.

![Home Directory](./screenshots/02-home-directory.png)

*Figure 2 — File manager during the home directory investigation. Challenge-specific directory entries are omitted.*

The filesystem type describes how information is organized on a storage volume. The home directory convention groups personal files and settings into user-specific directories on typical Linux systems.

A directory listing alone does not establish the complete set of operating system accounts, because some accounts do not have directories under the standard home location.

### Practical Investigation — File Inspection

A text file was located and opened using the Pluma text editor.

![File Inspection](./screenshots/03-file-inspection.png)

*Figure 3 — Text file opened in the lab. The challenge value and specific location are omitted.*

The title bar indicated read-only mode. This shows the editor's current state; determining the underlying filesystem permissions would require additional inspection.

The supplied screenshots show that the challenge file was located and read successfully. They do not show the final answer submission or a 100% room completion indicator.

---

## Task 4 — Conclusion

The exercise connected operating system theory with practical inspection of a Linux workstation. System Monitor provided a hardware and software overview, while the file manager and text editor allowed inspection of stored information.

## Commands Executed

No terminal commands were evidenced in this practical exercise. The investigation was performed using graphical tools.

### Supplementary CLI Reference

The following read-only commands can be tried independently on an authorized Linux system to reinforce the same concepts. They were not recorded as executed during this lab.

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Inspect distribution information |
| `uname -r` | Display kernel release |
| `lscpu` | Inspect CPU architecture and topology |
| `free -h` | Display memory information in readable units |
| `df -hT` | Inspect mounted filesystems, types and space |
| `pwd` | Display the current directory |
| `ls -l` | List files and directory entries with details |

```bash
cat /etc/os-release
uname -r
lscpu
free -h
df -hT
pwd
ls -l
```

Outputs depend on the system used. No terminal outputs are claimed for these supplementary commands.

## What Went Wrong

No specific failed commands or troubleshooting incidents are visible in the supplied evidence. A useful distinction during system inspection is that the distribution release, desktop version and kernel release identify different parts of the system.

## Key Takeaway

Operating system fundamentals are important for security investigations because they explain how applications obtain resources, how permissions are enforced and where system information can be found. The GUI provides useful evidence even before using command-line tools.

## References

- [TryHackMe — Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction)
- [TryHackMe — Pre Security](https://tryhackme.com/path/outline/presecurity)

---

[Return to Module Index](../readme.md)
