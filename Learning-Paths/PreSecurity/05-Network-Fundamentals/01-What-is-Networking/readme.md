# What is Networking?

## Overview

This room introduces the fundamentals of computer networking, including how devices communicate, how the Internet connects individual networks, how IP and MAC addresses identify network interfaces, and how ICMP is used to check connectivity.

The practical exercises demonstrate a weakness in MAC-address-based access control and the use of a simulated ping utility to inspect network reachability.

## Lab Information

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | 05 - Network Fundamentals |
| Room | What is Networking? |
| Estimated Duration | 30 minutes |
| Environment | Browser-based interactive simulations |
| Room Type | Guided theory and practical exercises |
| Status | Both practical results captured; final room completion not verified |

## Learning Objectives

- Understand what a computer network is and why networks are used.
- Distinguish the Internet from individual networks and the World Wide Web.
- Understand IPv4, IPv6, public and private addressing.
- Recognize the role of MAC addresses and the limitations of MAC-based trust.
- Interpret ICMP echo requests, echo replies, round-trip time and packet loss.

## Task 1 - What is Networking?

A network connects devices so that they can exchange data and share resources. Computers, phones, servers, cameras and other connected equipment can all participate in a network.

A small network might connect a laptop and a printer. Larger networks may connect entire organizations.

```mermaid
flowchart LR
    A[Laptop] <--> S[Local network]
    B[Phone] <--> S
    S <--> C[Printer]
    S <--> D[Server]
```

Networks are important in cybersecurity because communication between systems provides evidence of both legitimate activity and potential threats.

## Task 2 - What is the Internet?

The Internet is a global system of interconnected networks. Routers forward traffic between networks using Internet Protocol addressing.

ARPANET was an early precursor to the Internet. The World Wide Web, proposed by Tim Berners-Lee in 1989, is a service that operates over the Internet, rather than the Internet itself.

```mermaid
flowchart LR
    subgraph A[Home network]
        PC[Computer] --- R1[Router]
        Phone[Phone] --- R1
    end
    R1 <--> I[Internet]
    I <--> R2[Router]
    subgraph B[Organization network]
        R2 --- Server[Server]
        R2 --- WS[Workstation]
    end
```

| Network type | Description |
| --- | --- |
| Private network | Network with restricted access, typically used inside a home or organization |
| Public network | Network accessible to a broader population; the Internet interconnects public and private networks |

The Internet supports services other than the Web, including email and remote communication.

## Task 3 - Identifying Devices on a Network

### IP Addresses

An IP address is a logical address associated with a network interface. It is used to deliver packets across IP networks and can change as a device moves between networks or receives a new assignment.

An IPv4 address has four octets, each containing eight bits.

```text
192       . 168       . 1         . 20
11000000    10101000    00000001    00010100

 8 bits      8 bits      8 bits      8 bits
```

Each octet ranges from 0 to 255. Four octets give IPv4 a total of 32 bits.

### Public and Private IP Addresses

| Address type | Purpose | Illustrative example |
| --- | --- | --- |
| Private IPv4 | Internal communication; not globally routed on the public Internet | `192.168.1.20` |
| Public IPv4 | Globally routable addressing | A public address assigned by an ISP or network operator |

Multiple devices with private addresses can share a public IPv4 address through Network Address Translation (NAT), a supplementary concept that explains the shared public address example in the room.

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Notation | Dotted decimal | Colon-separated hexadecimal |
| Theoretical address space | 2^32 | 2^128 |
| Example | `192.168.1.20` | `2001:db8::20` |

The theoretical IPv4 address space is approximately 4.29 billion addresses, although not all are usable as public addresses. IPv6 provides a substantially larger address space. The IPv6 example above uses the documentation prefix.

### MAC Addresses

A Media Access Control (MAC) address identifies a network interface at the data-link layer. A common Ethernet MAC address consists of 48 bits, displayed as six hexadecimal octets.

For globally assigned 48-bit MAC addresses using a traditional 24-bit organizational prefix, the prefix identifies the registered organization and the remaining bits distinguish interfaces. Locally administered and randomized addresses do not necessarily follow that vendor-identification pattern.

| Feature | IP address | MAC address |
| --- | --- | --- |
| Layer | Network layer | Data-link layer |
| Role | Logical addressing and routing | Local-link frame delivery |
| Typical format | IPv4 or IPv6 | Six hexadecimal octets |
| Changeability | Can be reassigned | Can be software-overridden or randomized |

### Practical Exercise - MAC-Based Access Control

The room provides a simulated hotel Wi-Fi network with permitted and restricted clients. The exercise demonstrates that a network policy which trusts only a MAC address can fail when the presented identifier is not trustworthy.

**Observed result:** the lab displayed its success result, demonstrating the limitation of the simulated access-control policy.

![MAC-based access-control simulation](screenshots/01-mac-address-lab.png)

*Figure 1: Actual lab result screen. Challenge result text and address values are redacted in this repository copy.*

### Security Implications

- A MAC address alone is not reliable proof of a user's identity.
- Access decisions should not depend solely on a client-provided network identifier.
- Strong authentication, appropriate network segmentation and monitoring provide additional protection.

These are defensive takeaways from the simulated exercise; no real wireless network was tested.

## Task 4 - Ping (ICMP)

Ping is a basic network diagnostic utility. It typically uses Internet Control Message Protocol (ICMP) echo messages to determine whether an endpoint responds and estimate round-trip latency.

```mermaid
sequenceDiagram
    participant A as Source
    participant B as Destination
    A->>B: ICMP Echo Request
    B-->>A: ICMP Echo Reply
    Note over A,B: Measure round-trip time
```

### Commands Run in the Browser Simulation

The simulated terminal displayed the following Linux-style commands:

```bash
ping -c 4 10.10.10.10
ping -c 4 8.8.8.8
```

`-c 4` specifies four echo requests. These commands are recorded as displayed by the lab; they were not executed against external systems for this write-up.

### Observed Output

```text
4 packets transmitted, 4 received, 0% packet loss, time 4006ms
```

| Destination displayed | Packets sent | Replies | Reported packet loss |
| --- | ---: | ---: | ---: |
| `10.10.10.10` | 4 | 4 | 0% |
| `8.8.8.8` | 4 | 4 | 0% |

![ICMP ping simulation terminal](screenshots/02-icmp-ping-results.png)

*Figure 2: Actual simulated terminal output showing both ping attempts. The challenge flag and unfinished command are outside the crop.*

### Interpreting Ping Output

| Field | Meaning |
| --- | --- |
| `icmp_seq` | Echo request/reply sequence identifier |
| `ttl` | Remaining IPv4 Time to Live in the reply packet |
| `time` | Round-trip latency for an individual reply, usually in milliseconds |
| Packet loss | Percentage of sent requests without a received reply |
| `rtt min/avg/max/mdev` | Reported minimum, average, maximum and variation in round-trip time |

The simulation displays repeated sequence identifiers and identical aggregate RTT values for both targets despite different individual response times. These values are preserved as lab evidence rather than treated as measurements of a real network.

A successful ping shows that an ICMP response was received. It does not prove that every service on the destination is accessible or secure. A failed ping may result from filtering, routing issues, packet loss or an unavailable host.

### Additional Local Practice (Not Performed in the Room)

These read-only diagnostic examples can be run against the loopback interface on one's own machine:

```bash
# Linux
ping -c 4 127.0.0.1
```

```powershell
# Windows
ping -n 4 127.0.0.1
```

The loopback address refers to the local host. A successful test checks the local IP stack, not connectivity to another machine.

## Task 5 - Continue Your Learning: Intro to LAN

The next room is Intro to LAN, which continues the study of local networking. It is available for further study, but is not documented here.

## Troubleshooting and Observations

No failed attempts or specific troubleshooting actions were supplied for this room. Both practical result screens are visible in the provided evidence. The screenshots were taken before the final room completion was confirmed, so this write-up does not claim verified 100% completion.

## Cybersecurity Relevance

- IP addresses help analysts correlate network events and investigate traffic.
- MAC addresses help identify interfaces on a local link, but should not be treated as authentication credentials.
- ICMP helps with initial connectivity diagnosis.
- Understanding addressing and protocol behavior is foundational for packet analysis, network monitoring and incident investigation.

## Key Takeaway

A device can have different identifiers at different layers of networking. Understanding the distinction between IP and MAC addresses makes it easier to interpret network traffic. The practical exercises also highlight that connectivity and trust are separate concepts: a responding device is not necessarily a trusted device.

## Scope

This is a guided TryHackMe learning exercise using browser-based simulations. Supplementary examples and diagrams are explanatory notes, not claims of additional lab work. No challenge flags are reproduced in this public-portfolio version.

[Back to Network Fundamentals](../readme.md)
