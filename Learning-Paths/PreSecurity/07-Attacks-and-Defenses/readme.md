# Module 07 — Attacks and Defenses

> TryHackMe · Pre Security · Information security foundations

[← How The Web Works](../06-How-The-Web-Works/readme.md) · [Pre Security](../readme.md)

## Overview

In this module, I moved from computer, networking and web fundamentals into the principles that define cybersecurity. I studied how to identify the impact of a security incident and how cryptography helps protect information during communication.

I completed the two rooms available to me on the free tier. The other two rooms require premium access, so I have not marked them as completed.

## Module progress

| No. | Room | Focus | Status | Documentation |
| --- | --- | --- | --- | --- |
| 01 | The CIA Triad | Confidentiality, integrity and availability | Completed | [Report](01-The-CIA-Triad/readme.md) |
| 02 | Cryptography Concepts | Encryption, key distribution and HTTPS | Completed | [Report](02-Cryptography-Concepts/readme.md) |
| 03 | Become a Hacker | Offensive security concepts | Deferred — premium | — |
| 04 | Become a Defender | Defensive security concepts | Deferred — premium | — |

**Accessible rooms:** 2/2 completed.  
**Full module:** 2/4 rooms completed, based on the room sequence and my access.

## Knowledge map

```mermaid
flowchart TD
    A[Cybersecurity foundations] --> B[CIA Triad]
    B --> C[Confidentiality]
    B --> D[Integrity]
    B --> E[Availability]
    C --> F[Cryptography]
    D --> F
    F --> G[Symmetric encryption]
    F --> H[Public-key cryptography]
    G --> I[Protected HTTPS communication]
    H --> I
    E --> J[Resilience and recovery]
```

## Practical work

| Exercise | Result | Evidence |
| --- | --- | --- |
| CIA incident classification | 9/9 incidents classified correctly | [CIA Triad report](01-The-CIA-Triad/readme.md) |
| Secret Message Rescue | Mission completed (100% lab progress) | [Cryptography report](02-Cryptography-Concepts/readme.md) |
| Caesar cipher transformations | Encryption and decryption questions validated | Cryptography report |
| Premium rooms | Not attempted | — |

## Technical understanding

| Topic | What I learned |
| --- | --- |
| CIA Triad | Evaluate information exposure, unauthorized changes and service outages. |
| Encryption | Transform plaintext into protected ciphertext using a key. |
| Symmetric cryptography | Efficient data encryption using a shared secret. |
| Public-key cryptography | Use public and private keys for operations such as authenticated key establishment. |
| HTTPS | Combine TLS authentication, key establishment and symmetric traffic protection. |
| Certificates | Bind public keys to identities through trusted validation. |

## Reflection

The CIA Triad gave me a way to think about what security protects. Cryptography helped me understand how some of those security goals are achieved in practice. I now have a basic foundation for further study of offensive security, defensive monitoring and secure communications.

My reports document guided learning and practical exercises; they do not claim that I performed live attacks or deployed cryptographic systems.

## Module status

I have finished the accessible rooms in this module. My completion records are based on my learning progress; the lab screenshots confirm the practical results, not every final room acknowledgement.

The premium rooms remain pending and can be revisited if I gain access later.

---

[← Pre Security overview](../readme.md)
