# Windows Basics

**TryHackMe | Pre Security | Module 03 — Operating Systems Basics**

## Overview

This room introduces Windows desktop navigation, system information, file management, application installation and built-in security tools. In the onboarding scenario, I inspected a Windows Server 2019 virtual workstation, explored its files, launched a provided application, reviewed regional settings and active users, and examined a Microsoft Defender test-file detection.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | Operating Systems Basics |
| Room | Windows Basics |
| Environment | Windows Server 2019 Datacenter lab VM |
| Exercise Type | Guided hands-on lab |
| Interface | Windows GUI |
| Practical status | Activities documented; final room completion not shown |

## Learning Objectives

- Navigate the desktop, taskbar, Start menu and File Explorer.
- Inspect system specifications and understand Windows account permissions.
- Understand software installation, updates and removal.
- Review active user sessions and system resource usage.
- Understand Microsoft Defender Antivirus and Windows Defender Firewall.

## Task 1 — Introduction

The lab simulates the first day of a new employee. The provided workstation is accessed through TryHackMe's browser-based virtual environment. The activities focus on understanding the system before moving into security administration.

## Task 2 — Exploring the Windows Workspace

### Authentication and account privileges

Authentication verifies identity; authorization determines what an authenticated user can access or change.

| Account | Typical privileges |
|---|---|
| Guest | Restricted temporary access; often disabled |
| Standard user | Everyday applications and permitted personal settings |
| Administrator | Privileged configuration, installation and account management; elevation may still be required |

The lab provides an administrator session. In production, ordinary work should use a least-privileged account when possible.

### Desktop navigation

| Interface or tool | Purpose |
|---|---|
| Desktop icons | Open files, folders and shortcuts |
| Start menu and Search | Find apps, settings and power options |
| Task View and pinned apps | Switch between windows or open frequently used apps |
| Notification area | Network, audio, clock and notifications |
| File Explorer | Browse and manage files |
| Notepad | Read or edit plain-text files |
| Settings / Control Panel | View and configure system options |

### System information

I opened **About your PC** and inspected Device specifications and Windows specifications.

![Device specifications](./screenshots/01-device-specifications.png)

*Figure 1 — Device information in Windows Settings. Device and product identifiers are masked.*

![Windows specifications](./screenshots/02-windows-specifications.png)

*Figure 2 — Operating system edition, version and build.*

| Property | Observed value |
|---|---|
| Device name | `TryHatMe` |
| Processor | AMD EPYC 7571, 2.20 GHz |
| Installed RAM | 4.00 GB |
| System architecture | 64-bit OS, x64-based processor |
| Edition | Windows Server 2019 Datacenter |
| Version | 1809 |
| OS build | 17763.8146 |

The Windows edition identifies the product, while the version and build help identify its release and update level. These details are useful for asset inventories and compatibility or patch assessments. The values above refer only to the lab VM.

### File exploration and management

I opened the onboarding folder in File Explorer and read `Welcome.txt` using Notepad. The lab demonstrated hierarchical folders, filenames, extensions, absolute paths and the distinction between a document and an executable.

```text
C:\Users\Administrator\Desktop\TryHatMe Onboarding\
├── NewHireDocs\
├── TryHatMeWelcome (application installer)
└── Welcome.txt
```

![File Explorer and Notepad](./screenshots/03-file-explorer-and-notepad.png)

*Figure 3 — Onboarding files and the opened text document. The challenge flag is masked.*

The text file was successfully located and opened. File extensions and the Type column help distinguish documents from applications; they do not establish whether a file is trustworthy.

## Task 3 — Configuring and Securing Windows

### Updating, installing and removing applications

Windows Update provides operating system and supported component updates. Third-party software may use its own updater. Security patches address known weaknesses, while other updates may improve reliability or features.

Applications can be installed through approved sources or trusted vendor installers (`.exe` or `.msi`). Microsoft Store availability varies by Windows edition and configuration. Software can be removed through Apps & features, Control Panel or a provided uninstaller.

**Practical activity:** I launched the provided `TryHatMeWelcome` installer from the onboarding folder and ran the application.

![Application launch](./screenshots/04-application-launch.png)

*Figure 4 — Welcome dialog confirming the provided application ran. The challenge flag is masked.*

The screenshot confirms application launch; it does not establish that updates or uninstallation were performed.

### Windows Settings and Control Panel

Settings provides a centralized interface for system, network, personalization and security options. Control Panel exposes traditional configuration and administrative tools. Both remain useful in Windows Server 2019.

I reviewed **Settings → Time & Language → Region**.

![Region settings](./screenshots/05-region-settings.png)

*Figure 5 — Country or region and regional formatting settings.*

The lab workstation was configured for the United States, with English (United States) regional formatting. No region change was recorded.

### Task Manager

Task Manager exposes live information about applications, processes, users and system resources.

| Tab | Purpose |
|---|---|
| Processes | Applications, background processes and resource use |
| Performance | CPU, memory and other resource metrics |
| Users | Signed-in users and their resource usage |
| Details | Process-level information including PIDs |
| Services | Windows services and their running or stopped state |

I opened the **Users** tab to inspect the active session.

![Task Manager Users tab](./screenshots/06-task-manager-users.png)

*Figure 6 — Active Administrator session and resource usage.*

The snapshot displayed 1% overall CPU utilization and 33% overall memory utilization; the Administrator row displayed 92.2 MB of memory use. These are point-in-time readings, not a performance baseline.

### Native Windows Security

| Security area | Purpose |
|---|---|
| Virus & threat protection | Malware detection, scans and remediation |
| Firewall & network protection | Network traffic filtering and profile status |
| App & browser control | Protection against potentially unsafe apps and web content |
| Device security | Hardware-backed security capabilities, where supported |

#### Custom antivirus scan

The lab's workflow uses Windows Security → Virus & threat protection → Scan options → Custom scan, selecting the onboarding folder. The captured detection details show the result of the test-file exercise.

![Defender detection details](./screenshots/07-defender-detection.png)

*Figure 7 — Microsoft Defender detection details showing the EICAR test file in quarantine.*

| Field | Observed result |
|---|---|
| Detection | `Virus:DOS/EICAR_Test_File` |
| Alert level | Severe |
| Status | Quarantined |
| Affected file | `NewHireDocs\tryhatmemaldoc.txt` |

EICAR is a harmless standardized antivirus test file, not actual malware. The detection demonstrates that Defender recognized the test signature and the recorded status was quarantined. It does not demonstrate protection against all malware. The generic threat description in the UI should not be interpreted as evidence that this test file replicated or infected the machine.

### Windows Defender Firewall

The room introduced Windows Defender Firewall and its advanced settings, including inbound rules, outbound rules and connection security rules.

| Network profile | Typical use |
|---|---|
| Domain | Authenticated organizational domain networks |
| Private | Trusted networks |
| Public | Untrusted networks, such as public Wi-Fi |

Firewall rules determine which traffic is permitted or blocked under the applicable profile. Rule details include name, profile, enabled status and action. This was covered as a concept; no independent firewall configuration or traffic testing is shown in the evidence.

## Task 4 — Conclusion

The room connects operating system fundamentals to everyday Windows administration, including system inspection, file navigation, software management and basic endpoint protection. The supplied evidence shows the main practical activities, but not the final room completion indicator.

## Commands Executed

No terminal commands were used in the documented lab. The activities were performed through Windows graphical tools.

### Supplementary command-line reference (not executed in this lab)

The following read-only PowerShell commands can retrieve related information on an authorized Windows system. Output will vary by machine; no fabricated output is included.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
Get-CimInstance Win32_ComputerSystem | Select-Object Name, TotalPhysicalMemory
Get-Process | Select-Object -First 10 Name, Id, CPU
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled
Get-NetFirewallProfile | Select-Object Name, Enabled
```

The Defender status command requires the relevant Windows Defender module and may depend on system configuration and privileges. TotalPhysicalMemory is reported in bytes.

## What Went Wrong

No failed actions or troubleshooting incidents are visible in the supplied screenshots. No fixes have been invented.

## Key Takeaway

Windows already provides useful tools for an initial security assessment. Settings identifies the system, File Explorer reveals its file structure, Task Manager shows current activity, and Windows Security provides endpoint protection information. A detection needs to be interpreted in context: in this lab the severe alert was a deliberately safe test file, not a real infection.

## References

- [TryHackMe — Windows Basics](https://tryhackme.com/room/windowsbasics)
- [Microsoft Learn — Windows Server](https://learn.microsoft.com/en-us/windows-server/)
- [EICAR — Anti-Malware Testfile](https://www.eicar.org/download-anti-malware-testfile/)

---

[Return to Operating Systems Basics](../readme.md)
