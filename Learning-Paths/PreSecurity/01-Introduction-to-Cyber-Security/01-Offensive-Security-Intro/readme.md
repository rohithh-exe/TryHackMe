# Offensive Security Intro

**TryHackMe | Pre Security | Introduction to Cyber Security**

## Overview

Offensive security involves evaluating systems from an attacker's perspective to identify security weaknesses before malicious actors can exploit them.

This introductory room provided practical experience with web application reconnaissance, content discovery and access-control weaknesses through an authorized simulated banking application.

The exercise demonstrated how an administrative function that is not visible through normal website navigation can still create a security risk when appropriate authorization controls are missing.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | Introduction to Cyber Security |
| Room | Offensive Security Intro |
| Difficulty | Beginner |
| Security Domain | Offensive Security |
| Target | Simulated Banking Application |
| Environment | Virtual Linux Desktop |
| Primary Tool | DIRB |
| Exercise Type | Guided Practical Lab |
| Practical Outcome | Successful |

## Learning Objectives

- Understand the purpose of offensive security.
- Develop an introductory attacker-oriented mindset.
- Understand website content discovery.
- Explore the DIRB command-line utility.
- Recognize the limitations of hidden administrative pages.
- Understand the importance of server-side authorization.
- Identify the potential consequences of broken access control.

---

## Task 1 — Think Like a Hacker!

Offensive security aims to identify vulnerabilities through authorized security assessments.

It involves understanding how systems operate, identifying possible weaknesses and evaluating their security implications.

### Offensive vs Defensive Security

| Offensive Security | Defensive Security |
|---|---|
| Identifies security weaknesses | Protects systems against threats |
| Simulates attacker behaviour | Detects and responds to suspicious activity |
| Conducts authorized penetration testing | Implements defensive security controls |
| Evaluates potential attack surfaces | Reduces and monitors attack surfaces |
| Identifies exploitable vulnerabilities | Investigates and mitigates vulnerabilities |

Both disciplines contribute to improving an organization's security posture.

## Task 2 — Starting the Lab

The practical exercise used a virtual Linux desktop containing a browser and terminal.

The target was a simulated banking application designed specifically for introductory security training.

### Lab Environment

![Simulated Banking Application](./screenshots/01-lab-interface.png)

*Figure 1 — Banking application within the authorized TryHackMe environment. Account identifiers have been redacted.*

The initial investigation involved examining the application interface and understanding its normal functionality.

The application displayed account information, balances and transaction records.

### Technical Significance

Understanding an application's intended functionality helps establish a baseline before investigating potential security weaknesses.

In a banking application, sensitive operations such as deposits, transfers and account modifications should be restricted to appropriately authorized users.

---

## Task 3 — Find Hidden Pages

### Web Content Discovery

Web content discovery is the process of identifying website resources that may not be visible through normal navigation.

These resources may include:

- Unlinked webpages.
- Administrative interfaces.
- Application directories.
- Static resources.
- Legacy application components.

A resource being absent from a website's navigation menu does not mean it is protected.

### DIRB

DIRB is a command-line web content scanner that uses wordlists to discover potentially accessible resources.

It sends HTTP requests for candidate resource names and evaluates the resulting server responses.

The practical exercise used DIRB against the authorized simulated application.

### General Command Syntax

```bash
dirb http://example.com
```

The domain above is illustrative. Content discovery should only be conducted against systems for which explicit testing authorization has been granted.

### DIRB Workflow

```mermaid
flowchart TD
    A[Authorized Web Application] --> B[DIRB Content Discovery]
    C[Wordlist] --> B
    B --> D[HTTP Requests]
    D --> E[Web Server Responses]
    E --> F[Response Analysis]
    F --> G[Discovered Resources]
    G --> H[Security Assessment]
```

### Practical Investigation

![DIRB Content Discovery](./screenshots/02-content-discovery.png)

*Figure 2 — DIRB terminal output from the guided practical exercise. Challenge-specific resource paths have been redacted.*

The scan identified additional resources associated with the application, demonstrating that website functionality may extend beyond the pages visible to ordinary visitors.

### Understanding DIRB Output

| Output Component | Description |
|---|---|
| Scanning URL | Base address of the target application |
| Discovered resource | Resource identified during enumeration |
| CODE | HTTP response status code |
| SIZE | Reported response size |
| DOWNLOADED | Number of responses processed |
| FOUND | Number of resources reported as discovered |

### HTTP Response Interpretation

HTTP response codes provide useful context when examining discovered resources.

| Status Code | Meaning |
|---|---|
| 200 | Successful request |
| 301 | Permanent redirection |
| 302 | Temporary redirection |
| 401 | Authentication required |
| 403 | Forbidden |
| 404 | Resource not found |

A successful response does not automatically establish the existence of a vulnerability. Further authorized assessment is required to determine whether the resource exposes restricted functionality.

---

## Task 4 — Attack the Admin Page

The final practical task demonstrated the security implications of an administrative function that was insufficiently protected.

Within the controlled banking simulation, a sensitive operation intended for administrative use was accessible without appropriate authorization.

The guided exercise successfully demonstrated the resulting modification of simulated account information.

### Practical Result

![Lab Investigation Result](./screenshots/03-lab-result.png)

*Figure 3 — Successful practical outcome within the simulated banking application. The challenge answer and resource address have been redacted.*

No real banking systems, financial accounts or monetary transactions were involved.

## Vulnerability Analysis

### Broken Access Control

Broken access control occurs when an application fails to properly enforce restrictions on the resources or operations available to a user.

An application should evaluate whether a user is authorized to perform an operation rather than relying on whether that operation is visible through the interface.

### Authentication vs Authorization

| Concept | Purpose |
|---|---|
| Authentication | Establishes the identity of a user |
| Authorization | Determines which resources and operations that user may access |

A successfully authenticated user should not automatically receive access to administrative functionality.

### Secure Access-Control Model

```mermaid
flowchart TD
    A[User Requests Sensitive Operation]
    A --> B{Authenticated?}
    B -->|No| C[Deny Request]
    B -->|Yes| D{Authorized for Operation?}
    D -->|No| C
    D -->|Yes| E[Validate Operation]
    E --> F[Process Approved Request]
    F --> G[Record Audit Event]
```

### Potential Security Impact

If similar access-control weaknesses existed in a production financial application, they could potentially result in:

- Unauthorized account modifications.
- Financial fraud.
- Exposure of sensitive records.
- Loss of data integrity.
- Regulatory and operational consequences.

These consequences are hypothetical real-world implications. The practical activity was limited to an authorized training environment.

---

## Security Findings

| Observation | Security Implication |
|---|---|
| Unlinked application functionality | Hidden navigation is not a security boundary |
| Discoverable administrative resource | Increased exposure of sensitive functionality |
| Insufficient authorization controls | Unauthorized execution of restricted operations |
| Successful simulated account modification | Demonstrated impact on application data integrity |

## Defensive Countermeasures

- Enforce server-side authorization for sensitive operations.
- Apply the principle of least privilege.
- Deny access by default unless explicitly permitted.
- Separate administrative and standard-user permissions.
- Validate sensitive requests before processing them.
- Maintain audit logs for important application operations.
- Conduct regular authorized application security assessments.

These are recommended defensive practices rather than controls deployed during the lab.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| DIRB | Web content discovery |
| Mozilla Firefox | Web application inspection |
| Linux Terminal | Command-line security tool execution |
| TryHackMe Virtual Desktop | Authorized practical environment |
| HTTP | Client-server web communication |

## Learning Outcomes

- Understood the fundamental purpose of offensive security.
- Gained introductory practical experience with web content discovery.
- Learned to interpret basic DIRB output.
- Recognized the difference between hidden and protected resources.
- Understood the importance of authentication and authorization.
- Observed the potential impact of broken access control in a controlled environment.

## Technical Takeaway

The main lesson from this exercise is that security through obscurity does not replace proper access control.

Sensitive functionality must be protected through server-side authorization, regardless of whether its location is publicly visible or discoverable.

## References

- [TryHackMe — Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro)
- [OWASP — Broken Access Control](https://owasp.org/Top10/2021/A01_2021-Broken_Access_Control/)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [DIRB Documentation](https://www.kali.org/tools/dirb/)

---

*Practical exercise completed independently within an authorized guided learning environment. Documentation prepared with AI assistance. Challenge-specific answers and restricted solution details are excluded.*