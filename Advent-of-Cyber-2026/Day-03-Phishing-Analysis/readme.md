# Day 03 — Phishing Analysis

### Advent of Cyber 2026 | Gone Phishing

## Executive Summary

Phishing is a social engineering attack that exploits human trust, judgment and decision-making rather than relying solely on technical vulnerabilities.

This exercise focused on understanding the psychology behind phishing attacks, identifying suspicious email characteristics, examining sender identities and link destinations, and distinguishing legitimate communications from malicious messages.

The practical component involved analysing messages within a simulated inbox, identifying phishing indicators and making security decisions based on the available evidence.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 03 |
| Room | Gone Phishing |
| Difficulty | Beginner |
| Security Domain | Social Engineering and Email Security |
| Security Perspective | Blue Team |
| Environment | Interactive browser-based simulation |
| Completion | 100% |
| Exercise Type | Guided practical investigation |

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — Understanding Phishing](#task-2--understanding-phishing)
- [Task 3 — Reading the Red Flags](#task-3--reading-the-red-flags)
- [Task 4 — The Verdict](#task-4--the-verdict)
- [Phishing Attack Lifecycle](#phishing-attack-lifecycle)
- [Technical Security Analysis](#technical-security-analysis)
- [Detection and Response](#detection-and-response)
- [Defensive Countermeasures](#defensive-countermeasures)
- [Real-World Applications](#real-world-applications)
- [Learning Outcomes](#learning-outcomes)

---

## Learning Objectives

- Understand phishing as a form of social engineering.
- Identify psychological manipulation techniques used in fraudulent communications.
- Recognize suspicious email characteristics and deceptive domains.
- Differentiate between sender display names and actual email addresses.
- Examine hyperlink destinations without opening suspicious websites.
- Understand the importance of independent verification.
- Analyse and classify emails within a simulated environment.
- Develop a structured approach to phishing detection.

---

## Task 1 — Introduction

### Incident Overview

The exercise introduced a simulated security incident in which employees received deceptive communications impersonating a trusted authority.

The messages persuaded recipients to perform an action that appeared legitimate. Instead of directly exploiting a software vulnerability, the attack manipulated human behaviour.

This scenario demonstrates that an organization can possess effective technical security controls and still remain vulnerable to fraudulent communications.

### Attack Surface

| Attack Surface | Security Concern |
|---|---|
| Email inbox | Delivery of malicious communications |
| Employee trust | Manipulation through impersonation |
| Hyperlinks | Redirection to fraudulent websites |
| Authentication systems | Potential credential compromise |
| Organizational operations | Disruption caused by deceptive instructions |

### Security Observation

Cybersecurity is not limited to protecting operating systems, networks and applications. Human decision-making is also a significant part of an organization's security posture.

---

## Task 2 — Understanding Phishing

### What Is Phishing?

Phishing is a deceptive communication technique intended to persuade individuals into performing actions that benefit an attacker.

These actions may include disclosing confidential information, visiting fraudulent websites, opening suspicious attachments or approving unauthorized requests.

### Social Engineering

Social engineering exploits psychological and behavioural characteristics to influence human decisions.

Unlike attacks that primarily exploit software vulnerabilities, social engineering targets the relationship between trust and authority.

### Psychological Manipulation Techniques

The exercise introduced three major persuasion mechanisms.

| Technique | Description | Security Implication |
|---|---|---|
| Authority | Impersonating a trusted person or organization | Recipients may comply without verification |
| Reward | Presenting an attractive benefit or opportunity | Excitement may reduce critical judgment |
| Urgency | Applying time pressure to a request | Recipients may act before checking legitimacy |

### Relationship Between Persuasion and Risk

```mermaid
flowchart TD
    A[Deceptive communication]

    A --> B[Claimed authority]
    A --> C[Attractive reward]
    A --> D[Time pressure]

    B --> E[Reduced critical judgment]
    C --> E
    D --> E

    E --> F[Unsafe user decision]
    F --> G[Potential security incident]
```

The effectiveness of phishing depends heavily on whether the recipient accepts a message's claims without independently verifying them.

### Artificial Intelligence and Modern Phishing

The exercise also explored how artificial intelligence changes the characteristics of phishing communications.

AI-generated messages may contain professional language, accurate grammar and personalized information.

Consequently, traditional warning signs such as spelling mistakes and poorly written sentences are no longer sufficient for determining whether an email is malicious.

Security decisions should instead rely on independently verifiable evidence.

---

## Task 3 — Reading the Red Flags

This task focused on identifying observable indicators that may reveal suspicious email activity.

### 1. Sender Identity Verification

An email display name represents the identity presented to the recipient. It does not necessarily establish the authenticity of the sender.

An attacker may choose a display name resembling a trusted organization while using an unrelated email address.

Important information to examine includes:

- Sender display name.
- Actual sender email address.
- Domain associated with the sender.
- Relationship between the sender and the request.

A familiar display name alone should never be considered sufficient proof of authenticity.

### 2. Lookalike Domains

A lookalike domain resembles a legitimate domain but is controlled separately.

Common characteristics include:

- Character substitutions.
- Additional words.
- Missing characters.
- Similar-looking characters.
- Misleading domain structures.

These differences may be difficult to notice during a quick visual inspection.

### 3. Masked Hyperlinks

The visible text of a hyperlink may differ from its actual destination.

A message can appear to reference a legitimate service while directing the recipient to an unrelated website.

The actual destination should be examined before interacting with an unexpected link.

### 4. Urgency and Pressure

Fraudulent communications frequently encourage immediate action.

Examples of pressure include account suspension warnings, unexpected deadlines, financial consequences and limited-time offers.

Urgency is not conclusive evidence of phishing, but it increases the importance of independently verifying the request.

### 5. Generic Greetings

Generic greetings may indicate that a message was distributed to a large audience.

However, personalized greetings are also possible in phishing attacks. Therefore, personalization does not establish legitimacy.

### Phishing Indicator Reference

| Indicator | What to Examine | Recommended Action |
|---|---|---|
| Sender mismatch | Actual email address | Verify the sender independently |
| Lookalike domain | Domain spelling and structure | Compare against a known legitimate domain |
| Masked hyperlink | Actual link destination | Avoid visiting unexpected destinations |
| Urgent request | Context and deadline | Verify before taking action |
| Generic greeting | Relationship with sender | Examine additional evidence |
| Unexpected offer | Legitimacy of the request | Confirm through an established channel |
| Unusual credential request | Reason for requesting sensitive information | Avoid submitting confidential information |

### Link Inspection

The exercise emphasized examining the destination of a hyperlink without visiting it.

On a desktop environment, hovering over a hyperlink can reveal its destination. Mobile applications may provide a link-preview option, depending on the application.

A displayed destination should still be evaluated carefully because redirects and compromised legitimate websites can introduce additional risks.

### Independent Verification

When a communication contains an unexpected or sensitive request, its authenticity should be confirmed through a separate, trusted communication channel.

This could involve an established internal contact, a previously verified telephone number or an official application.

Contact information supplied by the suspicious message should not be treated as an independent source of verification.

---

## Task 4 — The Verdict

### Practical Environment

The practical exercise involved an interactive inbox simulation containing both legitimate and suspicious communications.

The objective was to examine available evidence, assess each message and determine whether it represented a phishing attempt.

### Investigation Methodology

The investigation involved evaluating the following characteristics:

| Investigation Area | Purpose |
|---|---|
| Sender identity | Determine who appears to have sent the message |
| Sender domain | Identify unexpected or deceptive domain names |
| Link destination | Examine where a hyperlink actually leads |
| Message context | Determine whether the request is expected |
| Persuasion indicators | Recognize urgency, authority and rewards |
| Overall legitimacy | Evaluate the available evidence collectively |

### Practical Experience

- Examined messages within a simulated email environment.
- Evaluated sender identities and associated domains.
- Considered hyperlink destinations and message context.
- Identified suspicious communication characteristics.
- Distinguished legitimate messages from potential phishing attempts.
- Reviewed feedback provided by the interactive simulation.
- Successfully completed the guided exercise.

### Investigation Challenges

An important observation from the exercise was that suspicious-looking messages are not necessarily malicious.

Similarly, professionally written emails can still represent phishing attempts.

Security decisions should not rely on a single indicator. The combination of sender information, link destinations, context and independent verification provides a stronger basis for assessment.

### Investigation Outcome

The simulated inbox assessment was completed successfully.

Challenge-specific answers, message classifications and flags have been excluded from this documentation.

---

## Phishing Attack Lifecycle

The following conceptual diagram illustrates how a deceptive communication may lead to a security incident and where defensive controls can intervene.

```mermaid
flowchart LR
    A[Deceptive message] --> B[Email security gateway]
    B --> C{Message blocked?}

    C -->|Yes| D[Quarantine and review]
    C -->|No| E[Recipient inbox]

    E --> F{Recipient identifies risk?}

    F -->|Yes| G[Report suspicious message]
    F -->|No| H[Unsafe interaction]

    H --> I[Potential compromise]

    G --> J[SOC investigation]
    I --> J

    J --> K[Containment and remediation]
```

The diagram demonstrates the importance of layered security. Email filtering may prevent malicious communications from reaching users, while awareness and incident response provide additional defensive opportunities.

---

## Technical Security Analysis

### Human Trust as an Attack Surface

Human trust represents a significant security consideration because legitimate business processes frequently depend on communication, authority and cooperation.

A phishing message attempts to exploit these relationships by presenting a fraudulent request as part of a normal workflow.

### Potential Security Impact

| Threat | Potential Consequence |
|---|---|
| Credential disclosure | Unauthorized account access |
| Fraudulent payment requests | Financial loss |
| Malicious attachments | Potential malware infection |
| Account impersonation | Further social engineering |
| Confidential data disclosure | Privacy and information security incidents |
| Unauthorized instructions | Operational disruption |

### Why Individual Indicators Are Insufficient

A genuine email may contain urgent language.

A malicious email may contain excellent grammar.

A compromised account may send messages from a genuine organizational domain.

Therefore, the absence of obvious warning signs does not prove that a communication is safe.

The investigation process should evaluate multiple sources of evidence before reaching a conclusion.

---

## Detection and Response

### Defensive Decision Workflow

```mermaid
flowchart TD
    A[Suspicious communication received]

    A --> B[Review sender identity]
    B --> C[Examine domain and link destination]
    C --> D[Evaluate request and business context]

    D --> E{Legitimacy established?}

    E -->|Uncertain| F[Verify through trusted channel]
    E -->|Yes| G[Handle through normal procedures]

    F --> H{Request confirmed?}

    H -->|No or unresolved| I[Report to security team]
    H -->|Yes| G

    I --> J[Security investigation]
    J --> K[Containment if required]
    K --> L[Document findings]
```

### Incident Response Considerations

If a phishing attempt is suspected:

1. Avoid interacting with suspicious links or attachments.
2. Preserve the message for security investigation.
3. Report the communication through the organization's approved reporting mechanism.
4. Verify sensitive requests using a trusted independent channel.
5. Notify the security team immediately if credentials or confidential information were disclosed.
6. Follow the organization's containment and recovery procedures.

---

## Defensive Countermeasures

The following section extends the room's foundational concepts into broader cybersecurity practices.

These controls are included as supplementary technical knowledge and were not configured or tested during the guided exercise.

### Email Authentication

| Technology | Purpose |
|---|---|
| SPF | Identifies mail servers authorized to send mail for an envelope sender domain |
| DKIM | Uses cryptographic signatures to verify signed message content |
| DMARC | Evaluates domain alignment and defines policies for authentication failures |

These technologies help organizations reduce certain types of email domain impersonation.

However, they do not prevent every phishing attack, particularly messages originating from compromised legitimate accounts or separately registered lookalike domains.

### Additional Security Controls

| Countermeasure | Security Benefit |
|---|---|
| Email security gateways | Filter suspicious messages |
| Attachment scanning | Identify potentially malicious files |
| URL reputation analysis | Identify known malicious destinations |
| Multi-factor authentication | Reduce risks associated with stolen passwords |
| Phishing-resistant authentication | Improve protection against credential phishing |
| Security awareness training | Improve employee recognition of deceptive messages |
| Payment verification procedures | Reduce fraudulent financial transactions |
| Incident reporting mechanisms | Enable timely investigation and response |
| Least privilege | Limit the potential impact of compromised accounts |

### Defense-in-Depth Model

```mermaid
flowchart TD
    A[Organizational email security]

    A --> B[Preventive controls]
    A --> C[Detective controls]
    A --> D[Responsive controls]

    B --> B1[Email authentication]
    B --> B2[Security filtering]
    B --> B3[Strong authentication]

    C --> C1[User awareness]
    C --> C2[Email monitoring]
    C --> C3[Security alerts]

    D --> D1[Incident reporting]
    D --> D2[Account containment]
    D --> D3[Recovery and investigation]
```

Defense-in-depth combines multiple security controls so that a failure in one layer does not automatically result in a successful compromise.

---

## Tools and Technologies

| Tool or Technique | Application |
|---|---|
| TryHackMe simulated inbox | Guided phishing investigation |
| Web browser | Examination of link destinations |
| Sender identity inspection | Identification of impersonation indicators |
| Domain analysis | Recognition of deceptive addresses |
| Contextual analysis | Evaluation of message legitimacy |
| Independent verification | Validation of unexpected requests |

The exercise focused on manual email analysis rather than advanced command-line tools, automated phishing frameworks or malware analysis.

---

## Real-World Applications

### Security Operations Centre

SOC analysts investigate suspicious email reports, assess potential threats and determine whether additional containment measures are required.

### Incident Response

Phishing analysis contributes to identifying compromised accounts, understanding the initial cause of security incidents and coordinating recovery procedures.

### Threat Intelligence

Suspicious domains, sender addresses and link destinations may provide useful indicators for further investigation and defensive monitoring.

### Identity and Access Management

Understanding phishing helps organizations develop stronger authentication policies and reduce the impact of credential compromise.

### Security Awareness

Employee education improves the ability to recognize suspicious communications and respond appropriately before an incident occurs.

---

## Learning Outcomes

| Skill | Experience Gained |
|---|---|
| Social engineering awareness | Understanding psychological manipulation |
| Email security analysis | Evaluating suspicious communications |
| Domain inspection | Recognizing deceptive domain characteristics |
| Hyperlink analysis | Examining destinations without visiting them |
| Threat identification | Recognizing potential phishing indicators |
| Security decision-making | Evaluating multiple sources of evidence |
| Incident reporting awareness | Understanding appropriate defensive responses |

## Key Takeaways

- Phishing exploits human trust and decision-making.
- Authority, reward and urgency are common persuasion mechanisms.
- Display names do not establish sender authenticity.
- Link destinations should be examined independently of visible link text.
- Professional language and personalization do not guarantee legitimacy.
- Genuine accounts can also be compromised and used for phishing.
- Multiple indicators provide a stronger foundation for security decisions.
- Independent verification is essential for unexpected sensitive requests.
- Technical controls and human awareness must work together.

---

## Conclusion

Day 3 provided a foundational understanding of phishing detection and social engineering from a defensive cybersecurity perspective.

The exercise demonstrated that effective email security requires more than identifying suspicious wording. It requires structured investigation, verification of sender information, assessment of link destinations and consideration of the wider communication context.

These skills establish a foundation for future learning in email forensics, threat intelligence, security operations and incident response.

## References

- [TryHackMe — Gone Phishing](https://tryhackme.com/room/phishing-aoc2026-o2380uhfet)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MITRE ATT&CK — Phishing (T1566)](https://attack.mitre.org/techniques/T1566/)
- [CISA — Cybersecurity Resources](https://www.cisa.gov/)

---

[Return to Advent of Cyber 2026](../README.md)