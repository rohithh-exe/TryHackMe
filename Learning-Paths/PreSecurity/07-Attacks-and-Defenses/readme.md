# Module 07 — Attacks and Defenses

> TryHackMe · Pre Security learning path · Core cybersecurity principles

[← How The Web Works](../06-How-The-Web-Works/readme.md) · [Pre Security](../readme.md)

## Overview

This module marks my transition from understanding how computer systems and networks work to understanding how they can be protected. In the earlier modules, I studied hardware, operating systems, software, networking and web communication. I am now connecting those concepts to the security of information and digital services.

My focus is on understanding the consequences of security incidents, the purpose of defensive controls and the principles behind protecting information. I am documenting the rooms I can access and separating completed practical exercises from topics I have not yet practised.

## Room index

| No. | Room / learning area | Main focus | Progress | Report |
| --- | --- | --- | --- | --- |
| 01 | The CIA Triad | Information security principles and incident classification | Practical completed (9/9) | [Read report](01-The-CIA-Triad/readme.md) |
| 02 | Cryptography | Cryptographic foundations | Accessible; next to study | — |
| — | Remaining rooms | Further attacks and defenses topics | Deferred — premium access required | — |

**Documentation progress:** 1 room report available. I currently have access to two rooms in this module. The final CIA Triad room acknowledgement is not recorded in my screenshots, but the practical completion is confirmed. I will update the module after completing Cryptography.

## Learning map

```mermaid
flowchart TD
    A[Computer, network and web fundamentals] --> B[Information security]
    B --> C[CIA Triad]
    C --> D[Confidentiality]
    C --> E[Integrity]
    C --> F[Availability]
    D --> G[Cryptography and access control]
    E --> H[Integrity verification and authorized changes]
    F --> I[Resilience and recovery]
    G --> J[Security controls and incident assessment]
    H --> J
    I --> J
```

This is my conceptual learning map rather than a list of completed labs.

## Technical knowledge map

| Concept | What I am learning | Relevance to cybersecurity |
| --- | --- | --- |
| Confidentiality | Restricting information access | Preventing unauthorized disclosure |
| Integrity | Maintaining accurate, trustworthy information | Detecting tampering and unauthorized changes |
| Availability | Maintaining access to services and data | Understanding outages and resilience |
| Incident classification | Identifying affected security properties | Assessing impact before selecting a response |
| Cryptography | Protecting information using cryptographic mechanisms | Understanding privacy, integrity and authentication |

## Practical experience so far

In The CIA Triad room, I used an interactive browser-based exercise to classify nine security incidents according to their primary impact. The exercise confirmed that all nine were classified correctly, with three incidents in each category.

| Activity | Result |
| --- | --- |
| Identify confidentiality-related incidents | 3/3 |
| Identify integrity-related incidents | 3/3 |
| Identify availability-related incidents | 3/3 |
| Overall practical classification | 9/9 |
| Cryptography practical | Not yet attempted |

The detailed room report contains my approach, explanations, diagrams and selected evidence from the exercise. I have not performed live attack simulation or configured the supplementary security controls described in my notes.

## Security perspective

I learned that the three pillars are complementary rather than interchangeable. A service can be available while leaking information, or private while returning inaccurate data. Understanding these differences helps me evaluate the security of systems more systematically.

For the next room, I want to connect this model to cryptography. Encryption can support confidentiality, while mechanisms such as authenticated encryption, message authentication codes and digital signatures can help protect integrity or authenticity. Availability also requires separate operational controls. These are connections for further study, not claims of completed cryptography practice.

## Access limitations

I am currently following the Pre Security path using the rooms available to me without a premium subscription. The CIA Triad and Cryptography are accessible, but the remaining rooms in this module require access I do not currently have. I will leave those rooms marked as deferred rather than treating them as completed. I can revisit them when access becomes available.

## Documentation approach

Each accessible room has its own report with technical notes, practical observations, relevant diagrams and selected screenshots. I keep challenge flags out of public documentation and distinguish hands-on work from additional theory.

## Next step

Continue with Cryptography, document the concepts and practical work, and update this module index before moving to the next accessible module.
