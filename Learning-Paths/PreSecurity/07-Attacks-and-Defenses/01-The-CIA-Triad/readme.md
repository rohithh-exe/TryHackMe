# The CIA Triad

> TryHackMe · Pre Security · Module 07 — Attacks and Defenses

[← Module overview](../readme.md)

## Room overview

![The CIA Triad room banner](screenshots/01-room-overview.png)

| Detail | Information |
| --- | --- |
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | Attacks and Defenses |
| Room | The CIA Triad |
| Estimated duration | 30 minutes |
| Focus | Information security and incident classification |
| Practical result | 9 out of 9 incidents classified successfully |
| Room status | Practical completed; final room acknowledgement not captured |

## Introduction

After studying the fundamentals of computers, operating systems, software, networking and the web, I moved on to the core principles of cybersecurity. In this room, I focused on what security actually protects rather than just the tools used to protect it.

I learned that protecting information involves more than preventing someone from accessing it. Information must remain accurate and trustworthy, and it must be accessible when legitimate users need it. These three requirements form the CIA Triad.

## Learning objectives

- Understand confidentiality, integrity and availability and their relationship to information security.
- Recognize which security property is affected in a given incident.
- Understand how different protective measures support each property.
- Apply the CIA Triad to practical incident classification.
- Develop a security mindset for evaluating the consequences of incidents.

## 1. Understanding the CIA Triad

![The three pillars of information security](screenshots/02-cia-triad.png)

*Room illustration: confidentiality, integrity and availability form the three pillars of the model.*

The CIA Triad is a model for evaluating the security of information and services. I use each pillar to ask a different question about an asset:

| Pillar | Main objective | Question I ask |
| --- | --- | --- |
| Confidentiality | Limit information access to authorized parties | Who can see the information? |
| Integrity | Preserve accuracy and prevent unauthorized alteration | Can I trust the information? |
| Availability | Keep information and services accessible when required | Can authorized users access it when needed? |

```mermaid
flowchart TD
    A[Information security] --> C[Confidentiality]
    A --> I[Integrity]
    A --> V[Availability]
    C --> C1[Authorized access]
    I --> I1[Accurate and trustworthy data]
    V --> V1[Reliable access to services]
```

![Illustration of information exposure, modification and service disruption](screenshots/03-information-security-risks.png)

The three types of consequences are different: information can be exposed without being changed, changed without being disclosed, or made inaccessible while remaining private and accurate. This distinction helped me identify the primary impact of each scenario.

## 2. Confidentiality

Confidentiality restricts access to sensitive information to the people, applications or systems that are authorized to access it. Unauthorized disclosure can result in privacy violations, financial losses and legal consequences.

The room explained this through the example of a private conversation being overheard and the digital example of credentials being intercepted during a network connection. In both situations, the information reaches a party that should not have access to it. Properly validated HTTPS helps protect credentials in transit, including on shared Wi-Fi.

### Security measures

| Control | Purpose |
| --- | --- |
| Encryption | Makes protected data unreadable without the appropriate key |
| Access control | Restricts access according to identity and permissions |
| Least privilege | Limits access to what a role actually requires |
| Multi-factor authentication | Adds verification beyond a password |

Encryption and access control were introduced in the room; least privilege and MFA are additional security concepts I am connecting to this topic.

```mermaid
flowchart LR
    A[Access request] --> B{Authorized?}
    B -->|Yes| C[Permit appropriate access]
    B -->|No| D[Deny access]
    C --> E[Protected information]
```

## 3. Integrity

Integrity ensures that information remains accurate, complete and protected from unauthorized or unintended changes. It does not mean information must never change: a legitimate, authorized update can preserve integrity.

The room compared this principle to changes made to examination grades without approval and a bank transfer whose destination is altered. In both cases, the original information can no longer be trusted.

### Security measures

| Control | Purpose |
| --- | --- |
| Write permissions | Restrict who can modify a resource |
| Cryptographic hashes | Help detect changes when compared with a trusted reference |
| Digital signatures | Help verify authenticity and integrity |
| Audit logs | Record actions for investigation and accountability |
| Version history | Helps identify and recover from unexpected changes |

These are supplementary examples of controls, not tools I configured during this room. A plain hash alone does not prove authenticity if an attacker can replace both the file and its expected hash.

```mermaid
flowchart TD
    A[Original information] --> B[Trusted reference]
    C[Information under review] --> D[Integrity verification]
    B --> D
    D --> E{Matches reference?}
    E -->|Yes| F[No difference detected]
    E -->|No| G[Investigate unexpected change]
```

## 4. Availability

Availability means that authorized users can access information and services when they need them. Even when a system keeps data private and accurate, a service interruption can prevent an organization from operating normally.

The room used the example of a bank unable to serve customers after a power failure. It also discussed denial of service, where excessive traffic can overwhelm a service. I learned that data does not need to be leaked or altered for a security incident to have a serious impact.

### Security measures

| Control | Purpose |
| --- | --- |
| Rate limiting | Controls excessive request volumes |
| Load balancing | Distributes traffic between available resources |
| Redundancy | Provides alternative resources when a component fails |
| Backups and recovery | Helps restore information or services after loss |
| Monitoring | Helps detect outages and performance problems |
| Backup power | Keeps critical equipment running during interruptions |

These controls are conceptual examples. I did not deploy or test them in the practical exercise.

## 5. How the pillars work together

![Relationship between the three security pillars and a computer system](screenshots/04-pillars-working-together.png)

*Room illustration: the same system depends on all three security properties.*

I understood that these principles should be considered together. For example, an online banking service needs to keep customer details private, ensure that transactions are accurate and remain accessible during normal service hours.

| Example incident (illustrative) | Primary impact | Possible additional impact |
| --- | --- | --- |
| Private medical records are disclosed | Confidentiality | Privacy and regulatory consequences |
| An inventory database is modified without approval | Integrity | Incorrect business decisions |
| A payment service becomes unreachable | Availability | Financial and operational losses |
| Ransomware prevents access to files | Availability | Integrity or confidentiality, depending on the incident |

A single incident can affect several pillars, so classification depends on the actual evidence and consequences rather than the attack name alone.

## 6. Practical exercise — Security incident classification

The practical exercise presented nine security incidents in a browser-based environment. My task was to identify the main security property affected by each incident and place it in the corresponding category.

### My approach

1. I read each incident to understand what happened to the information or service.
2. I considered whether the main problem involved exposure, alteration or loss of access.
3. I classified each incident according to its primary impact on the CIA Triad.
4. I completed the interactive exercise and obtained the mission completion result.

```mermaid
flowchart TD
    A[Read incident and identify the affected asset] --> B[Evaluate observed consequences]
    B --> C[Unauthorized disclosure]
    B --> I[Unauthorized or unintended alteration]
    B --> V[Loss of access or service]
    C --> D[Confidentiality impact]
    I --> E[Integrity impact]
    V --> F[Availability impact]
    D --> G[Assess primary and additional impacts]
    E --> G
    F --> G
```

### Practical result

![Mission completion showing all nine security incidents classified successfully, with flag redacted](screenshots/05-practical-completion.png)

| Category | Correctly classified incidents |
| --- | ---: |
| Confidentiality | 3 |
| Integrity | 3 |
| Availability | 3 |
| **Total** | **9 / 9** |

The practical environment confirmed that I successfully classified all nine incidents. I have excluded the flag and direct question-answer screenshots from this public report. The individual incident cards were not captured in the available screenshots, so I have not reconstructed them as if they were actual lab evidence.

## 7. Applying the CIA Triad in cybersecurity

This room introduced the idea of using the CIA Triad as a security mindset. Instead of simply labeling an event as an attack, I can consider what the event changed about the security of the affected asset.

As additional study notes, I connected the three pillars to common defensive investigation activities:

| Incident impact | Evidence to consider | Defensive objective |
| --- | --- | --- |
| Confidentiality | Access logs and unusual data access | Contain disclosure and review permissions |
| Integrity | Audit records and trusted file or configuration versions | Identify unauthorized changes and restore trusted data |
| Availability | Service health, resource utilization and outage logs | Restore service and reduce recurrence |

These are conceptual applications of the CIA Triad; I did not perform a live incident response investigation in this room.

## Key terminology

| Term | Meaning |
| --- | --- |
| CIA Triad | Confidentiality, Integrity and Availability |
| Authorization | Determining what an authenticated identity is permitted to do |
| Data disclosure | Exposure of information to an unauthorized party |
| Data tampering | Unauthorized modification of information |
| Downtime | A period during which a service is unavailable |
| Security control | A measure used to reduce security risk |

## Learning outcomes

The main thing I took away from this room is that cybersecurity is not limited to keeping information secret. A system also needs trustworthy information and reliable access for its legitimate users.

The interactive exercise helped me distinguish the three security properties and apply the definitions to incident scenarios. I can now use these principles as a starting point when studying attacks, defenses and the purpose of different security controls.

## Next step

My next accessible room in this module is Cryptography. I want to understand how cryptographic mechanisms support confidentiality and integrity, while continuing to build on the CIA Triad.

## Source and scope

- Learning source: TryHackMe — The CIA Triad, Pre Security learning path.
- Practical work: guided browser-based incident classification exercise.
- Selected screenshots are from my room session; room illustrations are credited to TryHackMe and the practical flag is redacted.
- Diagrams, explanatory notes and supplementary control examples are for revision and do not represent additional hands-on tests.
