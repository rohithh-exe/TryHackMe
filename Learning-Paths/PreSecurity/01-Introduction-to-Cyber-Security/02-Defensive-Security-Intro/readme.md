# Defensive Security Intro

**TryHackMe | Pre Security | Module 01 — Introduction to Cyber Security**

## Overview

This room introduces defensive cybersecurity through a simulated Security Operations Centre (SOC) investigation.

The practical exercise involved identifying suspicious activity, investigating attempted access to web resources and deploying defensive controls to contain a simulated threat.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning Path | Pre Security |
| Module | Introduction to Cyber Security |
| Room | Defensive Security Intro |
| Difficulty | Beginner |
| Security Domain | Defensive Security |
| Environment | Simulated Security Hub |
| Exercise Type | Guided Practical Investigation |
| Completion | 100% |

## Learning Objectives

- Understand the responsibilities of a cybersecurity defender.
- Identify suspicious activity through security alerts.
- Investigate attempted access to sensitive web resources.
- Understand IP-based blocking and rate limiting.
- Deploy defensive controls.
- Verify successful threat containment.

---

## Task 1 — You're the First Line of Defence

Defensive security focuses on protecting systems, detecting suspicious activity, investigating security incidents and responding to threats.

Unlike offensive security, which focuses on identifying and evaluating weaknesses, defensive security focuses on preventing, detecting and mitigating security threats.

### Responsibilities of a Defender

| Responsibility | Purpose |
|---|---|
| Monitoring | Observe systems and network activity |
| Detection | Identify potentially malicious behaviour |
| Investigation | Determine the nature and scope of suspicious activity |
| Containment | Limit the impact of a threat |
| Prevention | Reduce the likelihood of similar incidents |

The responsibility of a defender is to investigate and contain threats through authorized defensive actions.

---

## Task 2 — Something Looks Wrong

The practical investigation began with examining the simulated Security Hub dashboard.

The dashboard displayed a critical alert indicating that an external source was attempting to discover sensitive administrative resources on a banking website.

### Practical Evidence

![Security Alert Dashboard](./screenshots/01-alert-triage.png)

*Figure 1 — Security Hub dashboard displaying a critical alert associated with suspicious website activity.*

### Observed Alert Information

| Attribute | Observation |
|---|---|
| Alert severity | Critical |
| Systems monitored | 8 |
| Alerts requiring attention | 1 |
| Activity | Administrative resource probing |
| Confidence score | 0.94 |
| MITRE ATT&CK reference | T1595.001 |

### Alert Triage

Alert triage is the process of reviewing and prioritizing security alerts according to their severity, relevance and potential impact.

During the exercise, the suspicious alert provided information about the source of the activity and the nature of the attempted reconnaissance.

The presence of a critical alert does not automatically establish that a system has been compromised. Further investigation is required.

### Security Indicators

| Indicator | Significance |
|---|---|
| Source IP address | Helps identify the apparent origin of suspicious requests |
| Alert severity | Supports investigation prioritization |
| Confidence score | Indicates the detection system's reported confidence |
| Activity description | Provides context about suspected behaviour |
| Targeted resources | Helps determine the potential objective |

A source IP address identifies an apparent network origin, not necessarily the identity of an individual attacker.

---

## Task 3 — What Are Hackers Looking For?

The investigation continued by examining the website resources that the suspicious source had attempted to access.

The dashboard showed attempts involving administrative, authentication and backup-related resources.

### Practical Evidence

![Investigation Dashboard](./screenshots/02-investigation.png)

*Figure 2 — Investigation view displaying attempted resource access and the most recent activity.*

### Investigation Results

| Metric | Result |
|---|---|
| Pages attempted | 3 |
| Successful access attempts | 0 |
| Activity classification | Suspicious web resource discovery |
| Sensitive resource access | Not observed |

### Understanding Reconnaissance

Reconnaissance involves gathering information about a system to understand its structure, available services and potential weaknesses.

Repeated attempts to discover administrative or other sensitive resources may indicate that an attacker is searching for exposed functionality.

This connects directly with the content discovery technique explored in the previous Offensive Security Intro room.

| Offensive Perspective | Defensive Perspective |
|---|---|
| Discover accessible resources | Monitor resource access attempts |
| Identify administrative interfaces | Detect suspicious administrative requests |
| Examine application responses | Analyse security alerts and logs |
| Evaluate exposed functionality | Restrict unauthorized access |

The investigation demonstrated how knowledge of offensive techniques can help defenders recognize suspicious behaviour.

---

## Task 4 — Stop the Hack

The final task involved deploying three defensive controls through the Security Hub response interface.

### Defensive Controls

| Control | Purpose |
|---|---|
| IP Blocking | Restrict requests from the identified suspicious source |
| Rate Limiting | Reduce the frequency of repeated requests |
| Protective Filtering | Filter suspicious resource-probing activity |

### IP Blocking

IP blocking restricts communication associated with a specified source IP address.

It can provide immediate containment, although attackers may change their network addresses.

### Rate Limiting

Rate limiting restricts the number or frequency of requests permitted within a defined period.

It can help reduce automated scanning, excessive authentication attempts and application resource exhaustion.

### Protective Filtering

Protective filtering identifies and restricts traffic that matches defined suspicious patterns or security rules.

In production environments, similar capabilities may be implemented using web application firewalls, API gateways and other security technologies.

### Defensive Investigation Workflow

```mermaid
flowchart TD
    A[Security Alert] --> B[Alert Triage]
    B --> C[Investigate Suspicious Activity]
    C --> D[Assess Potential Impact]

    D --> E[IP Blocking]
    D --> F[Rate Limiting]
    D --> G[Protective Filtering]

    E --> H[Verify Containment]
    F --> H
    G --> H

    H --> I[Document Investigation]
```

### Practical Result

![Threat Neutralised](./screenshots/03-containment-result.png)

*Figure 3 — Successful threat containment after all three defensive controls were deployed.*

### Final Results

| Metric | Result |
|---|---|
| Pages attempted | 3 |
| Successful access attempts | 0 |
| Defensive controls deployed | 3/3 |
| Threat status | Neutralised |
| Room completion | 100% |

The simulated dashboard confirmed that the suspicious activity had been contained before sensitive resources were accessed.

---

## Commands Executed

No terminal commands were required during this room.

The investigation and defensive response were performed entirely through the browser-based Security Hub interface.

## Security Findings

| Finding | Security Implication |
|---|---|
| Administrative resource probing | Potential reconnaissance activity |
| Repeated suspicious requests | Possible automated content discovery |
| Multiple targeted resources | Attempt to identify accessible functionality |
| No successful access | No successful intrusion observed |
| Successful defensive response | Demonstrated the effectiveness of layered containment within the simulation |

## Defensive Recommendations

- Monitor web application traffic for unusual request patterns.
- Protect administrative functionality through server-side authorization.
- Implement appropriate request rate limits.
- Use protective filtering mechanisms.
- Maintain centralized security logs.
- Investigate suspicious alerts before drawing conclusions.
- Verify the effectiveness of containment measures.

These recommendations extend the defensive concepts introduced in the exercise. Production security controls were not independently configured or tested during this room.

## Tools and Technologies

| Technology | Application |
|---|---|
| Security Hub | Simulated security monitoring and response dashboard |
| Web Browser | Interaction with the practical environment |
| Security Alerts | Identification of suspicious activity |
| IP Blocking | Network-based containment |
| Rate Limiting | Request frequency control |
| Protective Filtering | Suspicious traffic mitigation |
| MITRE ATT&CK | Classification of adversarial behaviour |

## What Went Wrong

No errors or troubleshooting incidents were recorded in the supplied lab evidence.

An important analytical consideration was distinguishing attempted resource access from successful access. The dashboard reported three attempted pages but no successful entry.

## Key Takeaway

Detecting an alert is only the beginning of a defensive security investigation. Understanding the activity, assessing its impact and verifying the effectiveness of the response are equally important.

This exercise also demonstrates why understanding offensive security techniques is useful when investigating suspicious behaviour from a defensive perspective.

## Learning Outcomes

- Gained introductory experience with a simulated security monitoring dashboard.
- Understood basic alert triage and investigation.
- Recognized suspicious web reconnaissance activity.
- Distinguished attempted access from successful intrusion.
- Understood IP blocking, rate limiting and protective filtering.
- Successfully completed the simulated threat containment exercise.

## References

- [TryHackMe — Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro)
- [MITRE ATT&CK — Active Scanning](https://attack.mitre.org/techniques/T1595/)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

---

[Return to Module Index](../readme.md)