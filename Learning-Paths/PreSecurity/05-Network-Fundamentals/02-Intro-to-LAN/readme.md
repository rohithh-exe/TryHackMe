# Intro to LAN

## Overview

This room explores how local area networks are organized, how network devices forward traffic, and how IPv4 hosts obtain addresses and discover neighbouring devices. The interactive topology exercise demonstrates why network availability depends on the underlying design.

## Lab Information

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | 05 - Network Fundamentals |
| Room | 02 - Intro to LAN |
| Estimated duration | 15 minutes |
| Environment | Browser-based guided lab |
| Access | Free |
| Evidence status | Topology practical completed; ARP questions accepted; final room completion not captured |

## Learning Objectives

- Compare star, bus and ring network topologies.
- Distinguish switches from routers.
- Understand IPv4 subnet masks, network addresses, host addresses and gateways.
- Explain ARP requests, replies and caching.
- Understand automatic IP configuration through DHCP.

## Task 1 - Introducing LAN Topologies

A local area network (LAN) connects devices within a limited area, such as a home, school or office. A topology describes the arrangement of its devices and links.

### Star topology

Each endpoint connects to a central device, usually an Ethernet switch. Adding a device is straightforward when ports are available. A failed endpoint cable normally affects only that endpoint, but failure of the central switch can affect the entire segment.

```mermaid
flowchart TD
    S[Switch] --- A[PC A]
    S --- B[PC B]
    S --- C[PC C]
    S --- D[Printer]
```

### Bus topology

Devices share a common backbone. This reduces the amount of cabling and dedicated equipment, but shared bandwidth and backbone faults can affect many devices.

```mermaid
flowchart LR
    T1[Terminator] --- X(( ))
    X --- Y(( ))
    Y --- Z(( ))
    Z --- T2[Terminator]
    X --- A[PC A]
    Y --- B[PC B]
    Z --- C[PC C]
```

### Ring topology

Devices form a closed loop. In a simple unidirectional ring, traffic passes through intermediate nodes. A single break can interrupt communication unless the design provides recovery or redundancy.

![Ring topology illustration](screenshots/01-ring-topology.png)

| Topology | Advantages | Limitations |
| --- | --- | --- |
| Star | Expandable, individual link faults are isolated | Central device dependency, additional cabling |
| Bus | Low initial cabling cost | Shared medium, difficult fault isolation |
| Ring | Predictable access in token-based designs | Intermediate hops, simple rings vulnerable to link failures |

### Switches and routers

A switch connects devices within a LAN and typically forwards Ethernet frames using learned destination MAC addresses. Unknown unicast and broadcast frames can be flooded within the relevant broadcast domain. A router forwards IP packets between networks using routing information.

![Switches connecting devices to a router](screenshots/02-switch-network.png)

| Device | Main purpose | Forwarding identifier |
| --- | --- | --- |
| Hub | Repeats incoming signals to other ports | No address-based decision |
| Layer 2 switch | Connects devices in a local network | MAC address |
| Router | Connects separate IP networks | Destination IP address |

### Redundancy

Multiple network paths can reduce the impact of a failed link. Properly configured routing and switching protocols are needed to use alternate paths safely; redundant links alone do not guarantee uninterrupted service.

![Alternate routing paths between hosts](screenshots/03-redundant-routing.png)

### Practical activity - Topology failure simulation

The guided browser exercise compared how the three network layouts behave when parts of a simulated network fail. The result screen confirms that all topology flaws in the exercise were identified.

![Successful topology practical result](screenshots/04-topology-lab-result.png)

**Observed result:** `Completed - You found all the topology flaws`.

This was an authorized simulation, not a test against a physical or production network. No terminal commands were required for this activity.

## Task 2 - A Primer on Subnetting

Subnetting divides an IP network into smaller logical networks. This makes address allocation and traffic management easier, and can support security segmentation when combined with access controls.

An IPv4 subnet mask is 32 bits long. Each octet is represented by a number from 0 to 255; conventional subnet masks use contiguous leading one bits followed by zero bits.

### Address types

The following example assumes a `/24` subnet.

| Address type | Example | Purpose |
| --- | --- | --- |
| Network address | `192.168.1.0` | Identifies the subnet |
| Host address | `192.168.1.100` | Identifies a host interface |
| Default gateway | `192.168.1.254` | Next hop for traffic to other networks |
| Subnet mask | `255.255.255.0` | Separates network and host bits |
| Broadcast address | `192.168.1.255` | IPv4 broadcast destination for this subnet |

### Supplementary example - CIDR and host capacity

CIDR `/24` means 24 network bits and 8 host bits.

```text
Network:      192.168.1.0/24
Subnet mask:  255.255.255.0
Total:        2^8 = 256 addresses
Usable:       256 - 2 = 254 conventional host addresses
Host range:   192.168.1.1 - 192.168.1.254
Broadcast:    192.168.1.255
```

For ordinary IPv4 subnets with prefixes up to `/30`, usable host capacity is `2^(32 - prefix) - 2`. `/31` point-to-point networks and `/32` host routes are exceptions.

### Security application

A business can separate employee computers, finance systems and guest Wi-Fi into different subnets. Firewall rules or access control lists then determine which networks may communicate.

```mermaid
flowchart TD
    I[Internet] --- F[Router / Firewall]
    F --- E["Employee network - 192.168.10.0/24"]
    F --- A["Finance network - 192.168.20.0/24"]
    F --- G["Guest network - 192.168.30.0/24"]
```

This is an illustrative design, not a configuration deployed in the room. Subnetting alone does not enforce access restrictions.

## Task 3 - ARP

ARP stands for Address Resolution Protocol. It resolves an IPv4 next-hop address to a link-layer MAC address on a local network.

- **ARP request:** Normally broadcast when the required mapping is not already known.
- **ARP reply:** Typically sent directly to the requesting device with the requested MAC address.
- **ARP cache:** Stores discovered IP-to-MAC mappings for later use.

```mermaid
sequenceDiagram
    participant A as Host A
    participant L as Local network
    participant B as Host B
    A->>L: Broadcast ARP request for Host B IP
    L->>B: Deliver request
    B-->>A: ARP reply with Host B MAC
    Note over A: Cache IP-to-MAC mapping
```

For a remote IP destination, the sending host normally resolves the local gateway's MAC address rather than the remote host's MAC address.

| Identifier | Role |
| --- | --- |
| MAC address | Link-layer interface identifier |
| IP address | Logical network-layer address |

**Security relevance:** ARP does not inherently authenticate address mappings. Unexpected changes to gateway mappings may warrant investigation. Managed-switch features such as Dynamic ARP Inspection, where supported and configured correctly, can help validate ARP traffic.

## Task 4 - DHCP

Dynamic Host Configuration Protocol automatically supplies hosts with network configuration, usually including an IPv4 address, subnet mask, default gateway, DNS servers and a lease duration.

### DHCP DORA sequence

| Stage | Direction | Purpose |
| --- | --- | --- |
| Discover | Client to network | Locate a DHCP server |
| Offer | Server to client | Propose configuration |
| Request | Client to server(s) | Request the selected offer |
| ACK | Server to client | Confirm the lease and configuration |

![DHCP Discover, Offer, Request and ACK](screenshots/05-dhcp-dora.png)

In the room's illustrated example, the offered address is `192.168.1.10` with a 24-hour lease. Lease duration and assigned addresses depend on server configuration.

DHCPv4 normally uses UDP ports 67 (server) and 68 (client). An ACK confirms the allocation; the client can then configure its interface, subject to any required address checks.

**Security relevance:** Unauthorized DHCP servers may supply incorrect network settings. DHCP snooping on compatible managed switches helps restrict DHCP server messages to trusted interfaces.

## Commands Run and Reproduction Reference

The recorded room activity used a browser simulation and guided questions. No command-line execution or packet capture is shown in the supplied evidence.

The following read-only commands are supplementary practice for inspecting your own machine or authorized lab. They were not executed as part of the recorded exercise.

### Windows

```powershell
ipconfig /all
arp -a
route print -4
```

### Linux

```bash
ip -4 addr show
ip neigh show
ip -4 route show
```

| Command | Output to inspect |
| --- | --- |
| `ipconfig /all` | IPv4 address, mask, DHCP server, default gateway and lease information |
| `arp -a` | Cached IPv4-to-MAC mappings |
| `route print -4` | IPv4 routing table |
| `ip -4 addr show` | Interface addresses and prefixes |
| `ip neigh show` | Neighbour cache entries |
| `ip -4 route show` | Connected networks and default routes |

Outputs vary by device. No invented terminal output is included.

## Troubleshooting and Observations

No failed attempts or command errors were captured. The exercise highlighted the difference between an individual link failure and a shared infrastructure failure. The subnet mask, gateway and ARP cache also provide different clues when diagnosing connectivity problems.

## Key Takeaway

A working LAN depends on more than connected cables. Switches handle local frame forwarding, routers move packets between networks, ARP connects local IP and MAC addressing, and DHCP supplies network configuration. Understanding these responsibilities helps identify where connectivity or security issues may originate.

## Evidence and Scope

The topology completion screenshot confirms the practical result. ARP answers were accepted, and the final DHCP ACK answer was entered; its acceptance and the final 100% progress screen are not visible in the supplied screenshots.

The cropped lesson illustrations are credited to TryHackMe's Intro to LAN room. The Mermaid diagrams and supplementary command reference are explanatory additions. The practical screenshot excludes the challenge flag for the portfolio; full originals are retained separately for private study.

[Back to Network Fundamentals](../readme.md)
