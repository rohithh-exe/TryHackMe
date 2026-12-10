# Module 06 — How The Web Works

> TryHackMe · Pre Security learning path · Web and Internet fundamentals

[← Network Fundamentals](../05-Network-Fundamentals/readme.md) · [Pre Security](../readme.md)

## Overview

This module connects networking fundamentals to the services that make websites usable. A network connection alone is not enough: a browser must find the destination, establish a connection, exchange requests and responses, and interpret the returned content. Understanding these layers helps distinguish DNS failures, transport issues, web application errors and security alerts.

The notes in this module are organized as individual room reports, combining original explanations, selected lab evidence, diagrams and practical observations. The emphasis is on understanding how the web functions before studying web security.

## Learning map

```mermaid
flowchart TD
    A[Network fundamentals] --> B[DNS: locate a service]
    B --> C[Connection and optional TLS]
    C --> D[HTTP request and response]
    D --> E[Web server and application]
    E --> F[Browser renders content]
    B -.-> G[DNS troubleshooting]
    D -.-> H[Web traffic analysis]
    E -.-> I[Web application security]
```

This diagram is a conceptual overview of the learning sequence, not a claim that every stage was practised in the current room.

## Room index

| No. | Room / learning area | Focus | Progress | Report |
| --- | --- | --- | --- | --- |
| 01 | DNS in Detail | Name resolution, hierarchy, records and queries | Practical evidence captured | [Read report](01-DNS-in-Detail/readme.md) |
| 02 | HTTP in Detail | Requests, responses, methods, headers and status codes | Practical evidence captured | [Read report](02-HTTP-in-Detail/readme.md) |
| 03 | How Websites Work | Browser, page content and application fundamentals | Not yet documented | — |
| 04 | Putting It All Together | Relationship between web components | Not yet documented | — |

**Documentation progress:** 2 room reports available. Final 100% room completion is not independently verified from the supplied DNS or HTTP screenshots. Access to the remaining rooms has not yet been confirmed.

## Technical knowledge map

| Layer / concept | Responsibility | Why it matters for security |
| --- | --- | --- |
| DNS | Maps names to resource records | Investigating suspicious domains and name-resolution anomalies |
| IP and transport | Delivers traffic between endpoints | Understanding connectivity and interpreting packet captures |
| TLS | Authenticates endpoints and protects traffic in transit when correctly configured | Certificate validation and encrypted communication |
| HTTP | Defines how clients and servers exchange messages | Understanding web logs, requests and responses |
| Web application | Processes requests and applies application logic | Authentication, authorization and input handling |
| Browser | Interprets and renders content | Understanding client-side trust and security boundaries |

## Practical experience so far

The DNS room introduced hierarchical domain names and the roles of recursive resolvers, root servers, TLD servers and authoritative nameservers. The browser-based query lab provided evidence of CNAME, TXT, MX and A record lookups, including a failed query and a corrected query. The A record result was obtained, although its final submission is not shown as accepted.

| Tool / technique | Purpose | Evidence |
| --- | --- | --- |
| DNS query simulator | Examine responses by record type | Observed in DNS room |
| `nslookup` command syntax | Interpret query commands and responses | Displayed by simulator |
| NXDOMAIN troubleshooting | Distinguish a nonexistent queried name from a successful lookup | Observed in DNS room |
| HTTP request emulator | Inspect requests, responses and rendered HTML | Observed in HTTP room |
| HTTP methods and form parameters | Distinguish retrieval, update, deletion and submission | Five successful simulated operations captured |
| Response correlation | Compare request intent against status, timestamp and response body | Mismatched POST response followed by successful login response |
| Wireshark / browser developer tools | Future packet and HTTP analysis practice | Planned, not performed here |

## Security perspective

DNS is a foundational dependency for web access. Knowing what a resolver returns, whether a response comes from an authoritative server, and how long cached data remains valid is useful when investigating connectivity and domain-related incidents. The HTTP room extended this foundation by examining request methods, query strings, form bodies, headers and response content. An earlier POST displayed a response associated with a previous operation, demonstrating why the status code alone is not enough to verify an application outcome.

A useful habit throughout this module is to distinguish evidence from assumptions: a resolved domain is not automatically trustworthy, an encrypted connection does not establish that a website is safe, and a failed lookup does not by itself prove an attack.

## Documentation conventions

- Each room has its own `readme.md` and, where relevant, a `screenshots/` directory.
- Screenshots are selected for technical value; challenge flags and direct lab answer values are withheld from public evidence.
- Observed work is separated from supplementary theory and proposed practice.
- Rooms requiring premium access will be recorded as deferred only once the access limitation is confirmed.

## Next step

Continue with How Websites Work if accessible, building on DNS resolution and HTTP message exchange to understand browser rendering and web application structure. Update the index as new work is documented.
