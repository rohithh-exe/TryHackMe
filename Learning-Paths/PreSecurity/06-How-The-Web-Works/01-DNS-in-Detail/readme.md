# 01 — DNS in Detail

[← Module 06: How The Web Works](../readme.md)

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | How The Web Works |
| Room | DNS in Detail |
| Estimated duration | 45 minutes |
| Environment | Guided browser-based DNS query simulator |
| Status | Practical results captured; final room completion not verified |

![DNS in Detail room overview](screenshots/01-room-overview.png)

*Room overview, captured at the beginning of the exercise.*

## Overview

The Domain Name System (DNS) provides a distributed naming mechanism for Internet services. Instead of memorizing numeric addresses, users can request a meaningful domain name. DNS then returns the requested resource records, which may identify IP addresses, aliases, mail servers or text metadata.

This room covered the structure of domain names, common DNS resource records, recursive resolution and caching, followed by a guided query exercise.

## Contents

- [Task 1 — What is DNS?](#task-1--what-is-dns)
- [Task 2 — Domain hierarchy](#task-2--domain-hierarchy)
- [Task 3 — Record types](#task-3--record-types)
- [Task 4 — DNS request lifecycle](#task-4--dns-request-lifecycle)
- [Task 5 — Practical DNS queries](#task-5--practical-dns-queries)
- [Security applications](#security-applications)
- [Key takeaways](#key-takeaways)

## Task 1 — What is DNS?

DNS is a hierarchical, distributed database. Its most familiar function is resolving domain names to addresses, but its design supports other resource types as well.

For instance, a browser accessing `www.example.com` needs to learn a usable destination address if it does not already have one cached. DNS provides that information; it does not itself transfer the web page.

```mermaid
flowchart LR
    A[Browser or application] --> B[DNS resolver]
    B --> C[DNS resource records]
    C --> B
    B --> A
    A --> D[Connect to web service]
```

| Term | Meaning |
| --- | --- |
| Domain name | Human-readable hierarchical name |
| IP address | Logical address used to reach a network interface or service |
| Resolver | Software or service that obtains DNS answers |
| Resource record | Typed data associated with a DNS name |

## Task 2 — Domain hierarchy

DNS names are organized as labels separated by dots. The hierarchy is read from right to left, starting at the root and moving towards increasingly specific names.

![Domain hierarchy diagram from the room](screenshots/02-domain-hierarchy.png)

*The root branches into top-level domains and then into more specific domains.*

Consider the illustrative fully qualified name `portal.example.com.`:

```mermaid
flowchart TD
    R[Root: .] --> T[Top-level domain: com]
    T --> S[Second-level label: example]
    S --> H[Subdomain label: portal]
```

| Component | Example | Role |
| --- | --- | --- |
| Root | `.` | Highest level of the DNS hierarchy |
| Top-level domain | `.com` | Delegation directly beneath the root |
| Second-level label | `example` | Label below the TLD |
| Subdomain label | `portal` | More specific name beneath a domain |

Generic top-level domains (gTLDs) include names such as `.com` and `.org`. Country-code TLDs (ccTLDs) include `.in` and `.uk`. A suffix such as `.co.uk` is under the `.uk` ccTLD; it is not itself a top-level domain.

For ordinary ASCII hostnames, an individual DNS label is limited to 63 octets, and the usual maximum textual domain length is 253 characters without the final root dot. Hostname labels use letters, digits and hyphens, with restrictions on leading and trailing hyphens. DNS service labels can use underscores in specific record contexts. Internationalized names use additional encoding rules. These details are supplementary clarifications to the introductory room material.

## Task 3 — Record types

Different record types serve different purposes. The following examples are illustrative, not copied challenge answers.

| Record | Function | Example data |
| --- | --- | --- |
| A | Maps a name to an IPv4 address | `192.0.2.25` |
| AAAA | Maps a name to an IPv6 address | `2001:db8::25` |
| CNAME | Points an alias to a canonical DNS name | `service.example.net.` |
| MX | Specifies a mail exchanger and preference | `10 mail.example.com.` |
| TXT | Stores text used by applications or verification mechanisms | `v=spf1 -all` |

### Address and alias records

A and AAAA records represent destination addresses for their respective IP versions. A CNAME record instead points to another DNS name, which may require further resolution.

```mermaid
flowchart LR
    A[Alias name] -->|CNAME| B[Canonical name]
    B -->|A| C[IPv4 address]
    B -->|AAAA| D[IPv6 address]
```

### Email and text records

MX records direct mail delivery to designated mail exchangers. Lower numerical preference values are normally tried first; equally preferred exchangers may be selected according to the sending implementation.

TXT records support several uses, including domain ownership verification and publishing email authentication policies. SPF and DMARC use TXT records to publish policy information; DKIM commonly uses them to publish verification keys. These email authentication details extend the room's introductory examples.

## Task 4 — DNS request lifecycle

A typical lookup first checks the client's available cached information. If a fresh answer is required, the configured recursive resolver obtains the requested information, using cached referrals where available.

![DNS request diagram from the room](screenshots/03-dns-resolution.png)

*The course illustration summarizes the main resolution components. The sequence diagram below explicitly includes the TLD referral stage described in the lesson.*

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive resolver
    participant Root as Root server
    participant T as TLD server
    participant A as Authoritative server
    C->>R: Query for www.example.com
    alt Cached valid answer
        R-->>C: Cached resource record
    else No usable cached answer or referral
        R->>Root: Query for name
        Root-->>R: Referral to com servers
        R->>T: Query for name
        T-->>R: Referral to authoritative server
        R->>A: Request resource record
        A-->>R: Resource record and TTL
        R-->>C: Return answer and cache it
    end
```

| Component | Responsibility |
| --- | --- |
| Client | Initiates the DNS lookup |
| Recursive resolver | Obtains answers on behalf of the client |
| Root server | Refers queries towards the relevant TLD servers |
| TLD server | Provides delegation information for domains |
| Authoritative nameserver | Provides authoritative information for its zone |

### Time to live (TTL)

TTL specifies the lifetime of a resource record in a cache, in seconds. Caching reduces repeated upstream queries and latency. For example, a TTL of 300 seconds permits caching for up to five minutes, subject to resolver behavior and the remaining TTL. DNS changes may therefore take time to become visible across caches.

## Task 5 — Practical DNS queries

The exercise used the room's browser-based simulator to build DNS requests and display command-style output. The screenshots show lookups for CNAME, TXT, MX and A records. The following report describes the observations without publishing challenge answer values.

### 5.1 Query troubleshooting

The first CNAME lookup displayed a domain with a duplicated suffix and returned `NXDOMAIN`. After correcting the queried name, the simulator returned a canonical-name response.

![Initial DNS query failure and corrected query](screenshots/04-query-troubleshooting.png)

`NXDOMAIN` means that the queried DNS name does not exist according to the response. This differs from a timeout or a successful DNS response that contains no record of the requested type. In the simulation, an incorrect name was the visible cause of the first failed lookup; no real DNS server was tested outside the lab.

### 5.2 CNAME and TXT records

The corrected alias query returned a canonical name. A separate TXT query returned the text stored for the lab domain. Both results were accepted in the room interface, as shown in the supplied screenshots.

![CNAME and TXT query responses with answer values withheld](screenshots/05-record-query-output.png)

*Selected terminal evidence; response values are intentionally masked.*

### 5.3 MX and A records

The MX output included a numerical preference and a mail exchanger hostname. The A record lookup returned an IPv4 address for the requested host. The MX answer is visibly accepted; the final A answer is entered but its acceptance is not shown.

![MX and IPv4 address query output with values withheld](screenshots/06-address-query-output.png)

The simulator also displayed `NXDOMAIN` for untyped queries before an explicitly selected A query returned an answer. This is a simulator observation, not a general rule: an ordinary `nslookup` normally requests address records, and specifying A should not turn a genuinely nonexistent DNS name into an existing one.

### 5.4 Reading a DNS response

| Output field | Interpretation |
| --- | --- |
| Server | Resolver used by the lookup tool |
| Address | Resolver address and, where displayed, port |
| Non-authoritative answer | Answer returned without the authoritative-answer indication |
| Canonical name | Destination DNS name of an alias |
| Mail exchanger | Hostname used for mail routing, alongside its preference |
| Name and address | Queried name and returned address record |

The displayed resolver address `127.0.0.53` is commonly associated with a local systemd-resolved stub on Linux. In this exercise it is part of simulated command output; it is not evidence that a real local resolver was inspected.

### Practical results

| Record type | Evidence | Result |
| --- | --- | --- |
| CNAME | Query output and accepted response | Confirmed |
| TXT | Query output and accepted response | Confirmed |
| MX | Mail exchanger output and accepted response | Confirmed |
| A | IPv4 result and entered response | Result obtained; submission unverified |
| AAAA | Theory section | Covered conceptually; no practical query evidenced |

## Security applications

DNS knowledge supports defensive network analysis and incident investigation. The following are supplementary applications, not attacks or additional labs performed during this exercise.

| Security concern | Defensive consideration |
| --- | --- |
| Suspicious domain lookups | Correlate DNS logs with endpoint and network events |
| DNS cache poisoning | Use trusted validating resolvers and DNSSEC where appropriate |
| Look-alike domains | Verify the actual domain name rather than relying on visual similarity |
| DNS tunneling indicators | Investigate anomalous query patterns with contextual evidence |
| Email impersonation | Review published SPF, DKIM and DMARC configuration |

DNSSEC authenticates signed DNS data and helps protect its integrity; it does not encrypt DNS queries. Encrypted DNS transports address a different privacy concern. Neither mechanism makes a destination website inherently trustworthy.

## Supplementary command reference

The simulator displayed `nslookup` syntax. The following optional examples use reserved example names or local tools rather than challenge answer values. They are reference commands, not claimed execution results.

```text
nslookup example.com
nslookup -type=AAAA example.com
nslookup -type=MX example.com
```

DNS queries commonly use UDP or TCP port 53; other transports, including DNS over HTTPS and DNS over TLS, also exist. Protocol details are supplementary context for future packet analysis.

## Key takeaways

- DNS resolution connects human-readable names with typed resource records.
- Domain names are hierarchical, and the recursive resolver follows delegations when needed.
- A, AAAA, CNAME, MX and TXT records represent different kinds of information.
- TTL and caching affect how often DNS answers need to be refreshed.
- A failed query must be interpreted using its exact name, record type and response status.
- The guided simulator demonstrated how to read query output and distinguish failed from successful responses.

## Evidence and scope

This write-up is based on the supplied TryHackMe room screenshots. It documents a guided exercise, not independent penetration testing or a real-world investigation. Course illustrations are credited to TryHackMe; terminal captures are selected from the learner's lab screenshots and have been cropped or masked to exclude direct challenge answers. The final 100% completion screen was not provided.

[Return to module overview](../readme.md)
