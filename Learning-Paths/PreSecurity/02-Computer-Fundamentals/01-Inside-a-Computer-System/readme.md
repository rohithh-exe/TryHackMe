# Inside a Computer System

**TryHackMe | Pre Security | Module 02 — Computer Fundamentals**

## Overview

This room introduces the fundamental hardware components of a computer system, their responsibilities and how they communicate with each other.

The practical exercise, titled **Cold Boot**, involves a simulated forensic investigation of a disassembled workstation recovered from a cybersecurity incident.

The objective was to inspect the recovered hardware, identify the relevant components, reconstruct the workstation and retrieve simulated forensic evidence.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | Computer Fundamentals |
| Room | Inside a Computer System |
| Practical Lab | Cold Boot |
| Difficulty | Beginner |
| Environment | Interactive 3D Simulation |
| Focus Areas | Computer Hardware, System Architecture, Digital Forensics |
| Practical Outcome | Evidence Successfully Recovered |

## Learning Objectives

- Identify the fundamental hardware components of a computer.
- Understand the functionality of individual components.
- Recognize motherboard slots and hardware interfaces.
- Differentiate between volatile and non-volatile memory.
- Understand the computer startup process.
- Explore the relationship between hardware and digital forensic investigations.

---

## 1. Case Briefing

The investigation involved a workstation recovered from a simulated security breach.

The recovered hardware included components that did not belong to the original workstation. The exercise required inspecting the components and understanding their responsibilities before reconstructing the machine.

![Cold Boot Recovery Workbench](./screenshots/01-recovery-workbench.webp)

*Figure 1 — Cold Boot interactive forensic recovery environment.*

The environment provided a motherboard, disassembled components, a recovery monitor and investigation materials.

### Investigation Workflow

```mermaid
flowchart LR
    A[Case Briefing] --> B[Component Inspection]
    B --> C[System Reconstruction]
    C --> D[System Startup]
    D --> E[Evidence Verification]
    E --> F[Evidence Recovery]
```

---

## 2. Central Processing Unit — CPU

![CPU Inspection](./screenshots/02-cpu.webp)

*Figure 2 — Central Processing Unit inspection within the Cold Boot lab.*

The CPU is responsible for executing program instructions, performing calculations and coordinating system operations.

| Attribute | Description |
|---|---|
| Full Name | Central Processing Unit |
| Category | Processor |
| Primary Function | Instruction execution |
| Connection | CPU socket |
| Importance | Essential for conventional computer operation |

### Internal Components

| Component | Function |
|---|---|
| ALU | Performs arithmetic and logical operations |
| Control Unit | Coordinates instruction execution |
| Registers | Temporarily hold processor data and state |
| Cache | Provides fast access to frequently required data |
| Cores | Execute instruction streams |

### Instruction Execution Cycle

```mermaid
flowchart LR
    A[Fetch] --> B[Decode]
    B --> C[Execute]
    C --> D[Write Result if Required]
    D --> A
```

This is a simplified representation of the CPU instruction cycle.

### Cybersecurity Relevance

Understanding CPU operations provides a foundation for studying software execution, operating system security, malware behaviour and low-level system architecture.

---

## 3. Graphics Processing Unit — GPU

![GPU Inspection](./screenshots/03-gpu.webp)

*Figure 3 — Desktop graphics card inspection and motherboard interface information.*

The GPU specializes in graphics processing and highly parallel computational operations.

| Attribute | Description |
|---|---|
| Full Name | Graphics Processing Unit |
| Category | Visual Output |
| Primary Function | Graphics and parallel computation |
| Connection | PCIe x16 for typical desktop graphics cards |
| Memory | Dedicated or shared graphics memory |

### Common Applications

- Image and video rendering.
- Three-dimensional graphics.
- Artificial intelligence and machine learning.
- Parallel scientific computation.

### CPU vs GPU

| Attribute | CPU | GPU |
|---|---|---|
| Purpose | General-purpose processing | Parallel processing |
| Architecture | General-purpose processor cores | Numerous parallel execution units |
| Workloads | Operating systems and applications | Graphics and parallel computation |
| Memory | System RAM and cache | Dedicated or shared graphics memory |

A dedicated GPU is not required in every computer. Some systems use integrated graphics, while others operate without a local display.

---

## 4. Random Access Memory — RAM

![RAM Inspection](./screenshots/04-ram.webp)

*Figure 4 — Desktop RAM module and DIMM slot information.*

RAM provides temporary working storage for active programs and data.

| Attribute | Description |
|---|---|
| Full Name | Random Access Memory |
| Category | Memory |
| Memory Type | Volatile |
| Primary Function | Temporary working storage |
| Connection | DIMM slots |

### Volatile Memory

Ordinary system RAM requires power to retain its contents. Information is normally lost when power is removed.

RAM may contain:

- Running process information.
- Active application data.
- Temporary session information.
- Network connection information.
- Other data associated with running programs.

### Cybersecurity Relevance

RAM is an important source of volatile digital evidence. Investigators must consider the possibility of losing valuable information when changing a system's power state.

---

## 5. Power Supply Unit — PSU

![PSU Inspection](./screenshots/05-psu.webp)

*Figure 5 — Power Supply Unit inspection within the simulated workstation.*

The PSU converts alternating current from the electrical supply into regulated direct-current power required by computer components.

| Attribute | Description |
|---|---|
| Full Name | Power Supply Unit |
| Category | Power |
| Primary Function | Electrical power conversion and delivery |
| Position | Mounted inside the chassis |
| Importance | Supplies power to system components |

### Common Desktop Power Connectors

| Connector | Application |
|---|---|
| 24-pin ATX | Motherboard power |
| 4/8-pin EPS | CPU power |
| PCIe power | Compatible dedicated graphics cards |
| SATA power | Compatible storage devices |

These connectors are supplementary hardware references.

A faulty or incompatible power supply can prevent a computer from starting and may affect hardware reliability.

---

## 6. Solid State Drive — SSD

![SSD Inspection](./screenshots/06-ssd.webp)

*Figure 6 — Solid-state storage device and M.2 interface information.*

An SSD provides persistent storage for operating systems, applications and files.

Unlike RAM, an SSD retains stored information after the computer is powered off.

| Attribute | Description |
|---|---|
| Full Name | Solid State Drive |
| Category | Storage |
| Memory Type | Non-volatile |
| Storage Technology | Flash memory |
| Connection | M.2 or SATA, depending on the device |

### SSD vs HDD

| Attribute | SSD | HDD |
|---|---|---|
| Storage Technology | Flash memory | Magnetic storage |
| Moving Parts | None | Mechanical components |
| Access Speed | Generally faster | Generally slower |
| Data Persistence | Non-volatile | Non-volatile |

### RAM vs SSD

| Attribute | RAM | SSD |
|---|---|---|
| Primary Purpose | Active working data | Persistent storage |
| Volatility | Volatile | Non-volatile |
| Power-off Behaviour | Normally loses data | Retains stored data |
| Forensic Relevance | Running system state | Files and historical artifacts |

### M.2 and NVMe

M.2 describes a physical form factor, while NVMe is a storage communication protocol commonly used over PCIe.

Not every M.2 SSD uses NVMe; compatible M.2 drives may also use SATA.

### Cybersecurity Relevance

Persistent storage devices may contain system logs, application records, user files and other artifacts relevant to digital forensic investigations.

---

## 7. Input/Output Panel — I/O

![Input Output Panel Inspection](./screenshots/07-io-panel.webp)

*Figure 7 — Inspection of the simulated input/output panel and external connectivity interfaces.*

Input and output interfaces allow a computer to communicate with external devices and peripherals.

| Attribute | Description |
|---|---|
| Full Name | Input/Output Panel |
| Category | Input and Output |
| Primary Function | External device connectivity |
| Position | Typically located at the rear or front of the chassis |

### Common Interfaces

| Interface | Purpose |
|---|---|
| USB | Connects peripherals and external storage |
| HDMI | Digital video and audio output |
| DisplayPort | Digital display communication |
| Ethernet | Wired network connectivity |
| Audio | Microphone, speaker and headphone connectivity |

### Cybersecurity Relevance

External interfaces introduce physical access considerations, including unauthorized peripherals and removable storage devices.

Organizations may restrict external interfaces according to their security requirements.

---

## 8. Network Adapter

![Network Adapter Inspection](./screenshots/08-network-adapter.webp)

*Figure 8 — Internal network adapter inspection and expansion slot information.*

A network adapter provides the hardware interface required for communication with other devices over a network.

| Attribute | Description |
|---|---|
| Common Name | Network Interface Card (NIC) |
| Category | Connectivity |
| Primary Function | Sending and receiving network data |
| Connection | PCIe, USB or integrated motherboard interface |

### Types of Network Interfaces

| Type | Description |
|---|---|
| Ethernet Adapter | Wired network communication |
| Wireless Adapter | Wi-Fi network communication |
| USB Network Adapter | External network connectivity |
| Integrated NIC | Network interface built into the motherboard |

### Cybersecurity Relevance

Network interfaces are fundamental to:

- Network traffic monitoring.
- Packet analysis.
- Network access control.
- Identifying suspicious communication.
- Investigating network-related security incidents.

---

## 9. Motherboard and System Architecture

The motherboard is the main circuit board that provides the physical and electrical infrastructure connecting computer components.

### Motherboard Interfaces

| Interface | Purpose |
|---|---|
| CPU Socket | Connects a compatible processor |
| DIMM Slots | Connect system memory |
| PCIe x16 | Commonly connects graphics cards |
| PCIe x1 | Supports compatible expansion cards |
| M.2 Slot | Supports compatible storage and expansion devices |
| SATA Ports | Connect compatible storage devices |
| Rear I/O | Supports external peripherals |

### Computer Hardware Architecture

```mermaid
flowchart TD
    PSU[Power Supply] -. Power .-> MB[Motherboard]

    MB <--> CPU[Central Processing Unit]
    CPU <--> RAM[System Memory]
    MB <--> SSD[Persistent Storage]
    MB <--> GPU[Graphics Processor]
    MB <--> NIC[Network Adapter]
    MB <--> IO[Input and Output Interfaces]

    GPU --> DISPLAY[Display]
    NIC <--> NETWORK[Network]
    IO <--> DEVICES[External Devices]
```

The diagram represents a simplified logical architecture. Actual communication paths depend on the hardware platform.

### Hardware Component Summary

| Component | Responsibility |
|---|---|
| CPU | Processing |
| GPU | Graphics and parallel computation |
| RAM | Temporary memory |
| SSD/HDD | Persistent storage |
| PSU | Power delivery |
| Motherboard | Component interconnection |
| I/O Interfaces | External device communication |
| Network Adapter | Network communication |

---

## 10. Practical Workstation Reconstruction

After inspecting the recovered components, the workstation was reconstructed within the interactive environment.

The exercise demonstrated the importance of understanding hardware compatibility, component responsibilities and appropriate motherboard interfaces.

![Workstation Reconstruction](./screenshots/09-workstation-assembly.webp)

*Figure 9 — Reconstructed workstation during the Cold Boot practical exercise.*

The assembled workstation provided access to the next stage of the simulated forensic investigation.

### System Startup Process

```mermaid
flowchart LR
    A[Power On] --> B[BIOS or UEFI]
    B --> C[Hardware Initialization]
    C --> D[Boot Device Selection]
    D --> E[Bootloader]
    E --> F[Operating System]
```

| Stage | Responsibility |
|---|---|
| Power On | Supplies electrical power |
| BIOS/UEFI | Initializes the hardware platform |
| Hardware Initialization | Prepares essential components |
| Boot Device Selection | Identifies an appropriate startup device |
| Bootloader | Initiates operating system loading |
| Operating System | Manages hardware and software resources |

The startup sequence is supplementary technical context for the simulated exercise.

---

## 11. Evidence Verification and Recovery

Following the simulated startup, the evidence viewer presented a hardware knowledge assessment covering processor functionality, graphics processing, power delivery and motherboard architecture.

After completing the assessment, the simulated forensic recovery report became accessible.

![Forensic Recovery Report](./screenshots/10-recovery-report.png)

*Figure 10 — Recovered forensic report displayed within the simulated environment.*

### Investigation Findings

The recovered report indicated:

- Remote access to an internal network through a compromised VPN.
- Successful retrieval of a simulated cold boot image.
- Successful extraction of simulated evidence from memory.

### Practical Results

| Investigation Stage | Result |
|---|---|
| Hardware identification | Performed |
| Component inspection | Performed |
| Workstation reconstruction | Successful |
| Simulated startup | Successful |
| Hardware knowledge verification | Completed |
| Evidence recovery | Successful |
| Evidence delivery to senior analyst | Not verified |

All findings relate to the fictional investigation provided by the learning environment.

---

## 12. Digital Forensics Relevance

Computer hardware knowledge helps investigators understand where digital evidence may exist and how system operations can affect evidence preservation.

| Component | Potential Forensic Evidence |
|---|---|
| RAM | Active processes and volatile system information |
| SSD/HDD | Files, system logs and historical artifacts |
| Network Interfaces | Network communication capabilities |
| Firmware | Startup configuration and security settings |
| External Devices | Connected peripherals and removable storage |

### Cold Boot Concept

A cold boot refers to starting a computer from a powered-off state.

In computer security, a cold boot attack concerns the potential recovery of residual information from volatile memory under particular conditions.

The exercise introduced forensic recovery through a simplified simulation. No real cold boot attack, physical memory extraction or forensic disk imaging was performed.

Real forensic investigations require appropriate evidence acquisition procedures, integrity verification and chain-of-custody documentation.

---

## Commands Executed

No terminal commands were required during this exercise.

All practical activities were performed through the interactive Cold Boot environment, including:

- Hardware component inspection.
- Workstation reconstruction.
- Simulated system startup.
- Hardware knowledge verification.
- Simulated evidence recovery.

## What Went Wrong

No specific hardware assembly failures or troubleshooting incidents were recorded in the supplied screenshots.

The main challenge presented by the exercise was distinguishing relevant workstation components from unrelated recovered hardware.

## Key Takeaway

Understanding computer hardware is an important foundation for cybersecurity. Each component has a specific responsibility, and knowing how these components work together helps explain system behaviour.

The distinction between RAM and persistent storage is especially important in digital forensics because different types of evidence have different preservation requirements.

## Learning Outcomes

- Identified major computer hardware components.
- Understood component functionality and motherboard interfaces.
- Differentiated CPU and GPU responsibilities.
- Understood volatile and non-volatile storage.
- Explored the computer startup process.
- Reconstructed a workstation within a simulated environment.
- Successfully recovered simulated forensic evidence.

## References

- [TryHackMe — Inside a Computer System](https://tryhackme.com/room/insideacomputer)
- [TryHackMe — Computer Fundamentals](https://tryhackme.com/module/computer-fundamentals)
- [NIST SP 800-86 — Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final)
- [UEFI Forum](https://uefi.org/)

---

[Return to Computer Fundamentals](../readme.md)