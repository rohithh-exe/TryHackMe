# Day 05 — Open-Source Intelligence (OSINT)

### Advent of Cyber 2026 | Open House

## Executive Summary

Open-Source Intelligence (OSINT) is the process of collecting, evaluating and analysing publicly accessible information to produce meaningful intelligence.

In cybersecurity, OSINT is used to understand an organization's digital footprint, identify unintended information exposure, support security investigations and assess potential threats.

This exercise focused on investigating information exposed through a simulated organization's website, examining website indexing instructions, extracting document metadata and correlating publicly available information.

The practical investigation demonstrated how individually harmless pieces of information can collectively create significant security risks.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 05 |
| Room | Open House |
| Difficulty | Beginner |
| Security Domain | Open-Source Intelligence |
| Security Perspective | Reconnaissance and Information Security |
| Environment | Authorized Virtual Lab |
| Investigation Machine | TryHackMe AttackBox |
| Primary Tool | ExifTool |
| Completion | 100% |
| Exercise Type | Guided Practical Investigation |

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — OSINT Investigation](#task-2--osint-investigation)
- [Understanding OSINT](#understanding-osint)
- [Website Reconnaissance](#website-reconnaissance)
- [Understanding robots.txt](#understanding-robotstxt)
- [Metadata Analysis](#metadata-analysis)
- [ExifTool](#exiftool)
- [Username Correlation](#username-correlation)
- [Intelligence Correlation](#intelligence-correlation)
- [Task 3 — What the Town Gave Away](#task-3--what-the-town-gave-away)
- [Tools and Technologies](#tools-and-technologies)
- [Security Findings](#security-findings)
- [Defensive Countermeasures](#defensive-countermeasures)
- [Real-World Applications](#real-world-applications)
- [Learning Outcomes](#learning-outcomes)

---

## Learning Objectives

- Understand the purpose and importance of OSINT.
- Understand why reconnaissance is important in cybersecurity.
- Examine publicly accessible organizational information.
- Identify information exposure through website indexing instructions.
- Understand the purpose and limitations of `robots.txt`.
- Extract metadata from documents using ExifTool.
- Understand the security implications of username reuse.
- Correlate information collected from multiple sources.
- Recognize the relationship between OSINT and social engineering.
- Understand defensive approaches to reducing digital information exposure.

---

## Task 1 — Introduction

### Incident Background

The exercise continued the investigation of a previous phishing incident in which deceptive communications contained personalized information about their recipients.

The objective was to determine how publicly available information could have contributed to the personalization of these messages.

Rather than exploiting a software vulnerability, the investigation focused on information that had already been made accessible through websites and published documents.

### Information as an Attack Surface

Organizations regularly publish information for legitimate operational purposes.

Examples include:

- Employee directories.
- Organizational announcements.
- Public reports.
- Business contact information.
- Department descriptions.
- Public professional profiles.
- Website content.

Although individual records may appear harmless, their combined exposure can reveal organizational relationships, communication patterns and other information relevant to security assessments.

### Lab Environment

The exercise provided two machines:

| Component | Purpose |
|---|---|
| AttackBox | Investigation workstation containing cybersecurity utilities |
| Target Virtual Machine | Hosting the simulated organizational website |
| Web Browser | Reviewing publicly accessible website information |
| Terminal | Running metadata analysis commands |
| ExifTool | Extracting information embedded within documents |

### Lab Architecture

```mermaid
flowchart TD
    A[Authorized investigator] --> B[AttackBox]
    B --> C[Web browser]
    B --> D[Linux terminal]

    C --> E[Simulated organizational website]
    D --> F[ExifTool]

    E --> G[Public website content]
    E --> H[Published documents]

    H --> F
    G --> I[Information assessment]
    F --> I

    I --> J[Security exposure analysis]
```

The investigation was conducted entirely within the authorized TryHackMe environment.

---

## Task 2 — OSINT Investigation

The main practical task introduced publicly accessible information as a source of cybersecurity intelligence.

The investigation covered website information, document metadata, username reuse and the relationship between different information sources.

---

## Understanding OSINT

### What Is Open-Source Intelligence?

OSINT stands for Open-Source Intelligence.

The term refers to intelligence derived from publicly accessible sources rather than confidential or restricted information systems.

OSINT involves more than simply collecting information. The collected material must be evaluated, validated and interpreted before it becomes useful intelligence.

### Data, Information and Intelligence

| Category | Description |
|---|---|
| Data | Individual facts or raw observations |
| Information | Data organized into meaningful context |
| Intelligence | Evaluated information that supports a decision |

For example, the presence of unexpected metadata in a published document is an observation. Understanding how that metadata contributes to organizational information exposure is intelligence.

### Common OSINT Sources

| Source | Information That May Be Available |
|---|---|
| Public websites | Organizational information |
| Published documents | Content and embedded metadata |
| Professional platforms | Employment and professional information |
| Public announcements | Organizational activities |
| Public repositories | Technical documentation and project information |
| Search engines | Indexed web content |
| Public records | Officially accessible information |

The guided exercise primarily focused on a simulated website and a published document. Other sources are included here as supplementary conceptual knowledge.

### OSINT Intelligence Lifecycle

```mermaid
flowchart TD
    A[Define investigation objectives]
    A --> B[Identify authorized information sources]
    B --> C[Collect relevant observations]
    C --> D[Validate source reliability]
    D --> E[Correlate information]
    E --> F[Assess security implications]
    F --> G[Document intelligence findings]

    D -->|Insufficient evidence| B
```

### Passive and Active Reconnaissance

Reconnaissance can be broadly categorized into passive and active approaches.

| Attribute | Passive Reconnaissance | Active Reconnaissance |
|---|---|---|
| Interaction | Avoids direct interaction with the target where possible | Directly interacts with target systems |
| Typical Sources | Public records and existing indexed information | Direct website requests and authorized network probes |
| Visibility | Generally lower | May appear in target logs |
| Objective | Collect existing information | Obtain information through direct observation |

Reading an existing search-engine result is an example of passive collection. Directly requesting a page from a website interacts with that website and may be logged.

The room involved public-information research and direct access to an authorized lab website. It did not involve advanced network scanning.

---

## Website Reconnaissance

### Public Website Information

An organization's website provides information intended for customers, employees and other stakeholders.

During the exercise, the simulated website demonstrated how ordinary organizational content may expose useful contextual information.

### Information Exposure Categories

| Information Category | Potential Security Concern |
|---|---|
| Employee information | Organizational impersonation |
| Job descriptions | Exposure of organizational responsibilities |
| Contact information | Unwanted or fraudulent communications |
| Business announcements | Disclosure of operational context |
| Published documents | Unintended metadata exposure |
| Website structure | Discovery of resources not linked in navigation |

The availability of this information is not automatically a vulnerability. Risk depends on the sensitivity of the information, its accuracy and how it can be combined with other sources.

### Website Navigation and Resource Visibility

A website's navigation menu does not necessarily represent every resource hosted by its web server.

Some resources may not be linked from the main website but may still be accessible through direct requests.

This highlights the difference between:

- A resource that is not advertised.
- A resource that is not indexed by search engines.
- A resource that is protected by authentication and authorization.

Only the last category provides an actual access-control mechanism when implemented correctly.

---

## Understanding robots.txt

### Robots Exclusion Protocol

The `robots.txt` file provides instructions to automated web crawlers about which website resources they should or should not crawl.

It is typically located at the root of a website.

General URL structure:

```text
https://example.com/robots.txt
```

The file is normally publicly accessible.

### Illustrative Structure

The following is an original, generic example unrelated to the challenge environment:

```text
User-agent: *
Disallow: /example/
Allow: /public/
```

### Directive Reference

| Directive | Purpose |
|---|---|
| `User-agent` | Identifies the crawler to which instructions apply |
| `Disallow` | Requests that matching resources are not crawled |
| `Allow` | Permits crawling of matching resources under applicable rules |
| `Sitemap` | May identify the location of a website sitemap |

### Indexing Restrictions vs Access Control

A crawling restriction is not equivalent to authentication or authorization.

A website may request that crawlers avoid certain pages while leaving those pages accessible to ordinary visitors.

```mermaid
flowchart TD
    A[Website resource]

    A --> B[Crawler instructions]
    A --> C[Server-side access control]

    B --> D[Robots exclusion rules]
    D --> E[Voluntary crawler compliance]

    C --> F[Authentication]
    C --> G[Authorization]

    F --> H[Controlled access]
    G --> H
```

### Security Implications

Relying exclusively on crawler instructions to protect sensitive resources creates a false sense of security.

Potential consequences include:

- Unintended public accessibility.
- Disclosure of internal directory names.
- Exposure of unpublished documents.
- Discovery of resources omitted from website navigation.

### Defensive Recommendation

Sensitive content should be protected through server-side access controls.

Appropriate controls may include authentication, authorization, restricted network access and secure document storage.

The exercise demonstrated the limitations of relying on resource obscurity rather than actual access control.

Challenge-specific resource paths have been excluded from this report.

---

## Metadata Analysis

### What Is Metadata?

Metadata is information that describes other data.

A document may contain visible text and images while also storing additional attributes related to its creation, modification and originating software.

These attributes are not always visible when a document is opened normally.

### Common Metadata Categories

| Category | Examples |
|---|---|
| Descriptive metadata | Title, author and keywords |
| Technical metadata | File type, software and encoding |
| Administrative metadata | Creation and modification dates |
| Device metadata | Camera manufacturer and model |
| Location metadata | GPS coordinates when recorded |
| Application metadata | Creator and producer information |

Not every file contains all these fields. Their availability depends on the file format, originating application and processing history.

### Document Metadata

Documents such as PDFs may contain:

- Author information.
- Document title.
- Creation timestamps.
- Modification timestamps.
- Creator application.
- PDF producer.
- Embedded descriptive properties.

### Image Metadata

Images may contain additional attributes such as:

- Camera model.
- Capture date and time.
- Image dimensions.
- Orientation.
- Exposure settings.
- Geographic coordinates, if available.

Image metadata is included as supplementary knowledge. The practical investigation in this room focused on PDF metadata.

### Metadata and Information Exposure

Metadata can unintentionally disclose information that the publisher did not intend to communicate.

For example, a document's visible content may be appropriate for publication while its metadata contains internal identifying information.

### Metadata Exposure Model

```mermaid
flowchart TD
    A[Document creation]

    A --> B[Visible document content]
    A --> C[Embedded metadata]

    B --> D[Document publication]
    C --> D

    D --> E[Public document]

    E --> F[Normal document viewing]
    E --> G[Metadata inspection]

    F --> H[Visible information]
    G --> I[Additional file attributes]

    H --> J[Information exposure assessment]
    I --> J
```

### Security Significance

Metadata analysis contributes to:

- Information exposure assessments.
- Digital forensic investigations.
- Document provenance analysis.
- Data loss prevention.
- Privacy assessments.
- Secure publication reviews.

Metadata should not be treated as conclusive proof of identity or authenticity because it can be edited, removed or falsified.

---

## ExifTool

### Tool Overview

ExifTool is a command-line utility used to read, write and edit metadata across a wide range of file formats.

It supports numerous document, image, audio and video formats.

In this exercise, ExifTool was used to inspect metadata associated with a published PDF document.

### Basic Command Syntax

```bash
exiftool filename
```

### Generic PDF Metadata Inspection

```bash
exiftool example.pdf
```

This command reads available metadata from the specified document and displays it in the terminal.

### Illustrative Output

The following output is a synthetic example for documentation purposes. It is not the actual challenge output.

```text
ExifTool Version Number : [installed version]
File Name               : example.pdf
File Type               : PDF
MIME Type               : application/pdf
Title                   : Example Report
Author                  : Example Author
Creator                 : Document Editor
Producer                : PDF Generator
Create Date             : 2026:01:01 10:00:00
Modify Date             : 2026:01:02 12:00:00
```

### Metadata Field Analysis

| Field | Description | Security Relevance |
|---|---|---|
| File Name | Name assigned to the file | Document identification |
| File Type | Recognized file format | File classification |
| MIME Type | Media type associated with the file | Content identification |
| Author | Author attribute stored in metadata | Potential information exposure |
| Creator | Application or tool associated with creation | Software information |
| Producer | Application responsible for producing the PDF | Document-processing context |
| Create Date | Recorded creation timestamp | Timeline analysis |
| Modify Date | Recorded modification timestamp | Document history |
| Title | Descriptive document title | Document identification |

### Useful ExifTool Commands

The basic metadata extraction command was introduced in the room. The following variations are additional reference material for future investigations.

| Command | Purpose |
|---|---|
| `exiftool example.pdf` | Display available metadata |
| `exiftool -a example.pdf` | Include duplicate tag names |
| `exiftool -G1 example.pdf` | Display metadata group information |
| `exiftool -s example.pdf` | Display technical tag names |
| `exiftool -Author example.pdf` | Display the Author field |
| `exiftool -j example.pdf` | Export metadata as JSON |
| `exiftool -csv example.pdf` | Export metadata in CSV format |
| `exiftool -ver` | Display the installed ExifTool version |

### Structured Metadata Output

ExifTool can export metadata in structured formats for further analysis.

```bash
exiftool -j example.pdf > metadata.json
```

The `-j` option produces JSON output, while the shell redirection operator saves that output into a local file.

Structured output can support automated document inventories, privacy reviews and security reporting.

### Metadata Reliability

Metadata may be useful evidence, but it has important limitations.

| Limitation | Explanation |
|---|---|
| Editable properties | Metadata can be deliberately modified |
| Missing fields | Applications may omit certain attributes |
| Incorrect timestamps | Device clocks may be inaccurate |
| Software transformations | Exporting a document may alter metadata |
| Duplicate fields | Different metadata groups may contain conflicting values |

An investigation should correlate metadata with other evidence before drawing conclusions.

---

## Username Correlation

### Digital Identity and Usernames

A username is an identifier associated with an account or digital identity.

Individuals sometimes reuse usernames across different services because consistent identifiers are convenient and familiar.

The exercise introduced the security and privacy implications of this behaviour using fictional identities within the authorized lab.

### Username Reuse Risks

| Risk | Description |
|---|---|
| Cross-platform correlation | Separate accounts may become associated |
| Reduced anonymity | Activities may become linkable |
| Context aggregation | Information from different sources may reveal additional details |
| Impersonation risk | Exposed identifiers may contribute to fraudulent communications |
| Privacy exposure | Information intended for separate audiences may become connected |

A matching username alone does not prove that two accounts belong to the same individual.

Investigators must account for coincidental matches, shared identifiers, impersonation and outdated information.

### OSINT Tools Introduced

The room introduced additional tools associated with username-based OSINT.

| Tool | Purpose |
|---|---|
| Sherlock | Checks username availability or presence across supported websites |
| WhatsMyName | Uses known website patterns to support username research |
| Web browser | Manual review of accessible information |
| ExifTool | Extraction of embedded file metadata |

Sherlock and WhatsMyName were introduced conceptually. They were not required to be executed as part of the demonstrated practical workflow.

### Responsible Identity Analysis

OSINT should be conducted with appropriate authorization, purpose limitation and respect for privacy.

The presence of publicly accessible information does not automatically authorize its unrestricted collection, redistribution or use.

This report excludes challenge-specific identities, usernames and personal information.

---

## Intelligence Correlation

### From Individual Observations to Intelligence

The central security concept demonstrated in this exercise was that multiple low-sensitivity information sources may collectively create a higher-sensitivity exposure.

This is sometimes described as the mosaic effect.

Information aggregation can reveal relationships that are not apparent when individual records are examined independently.

### Illustrative Correlation Model

```mermaid
flowchart TD
    A[Organizational information] --> E[Evidence assessment]
    B[Website resource information] --> E
    C[Document metadata] --> E
    D[Digital identity observations] --> E

    E --> F[Validate consistency]
    F --> G{Evidence sufficient?}

    G -->|No| H[Record uncertainty]
    G -->|Yes| I[Assess combined exposure]

    I --> J[Document privacy and security risks]
    H --> J

    J --> K[Recommend defensive controls]
```

### Evidence Correlation Principles

| Principle | Description |
|---|---|
| Relevance | Information must support the investigation objective |
| Reliability | Evaluate whether a source is trustworthy |
| Accuracy | Confirm information before treating it as factual |
| Corroboration | Compare findings against independent evidence |
| Recency | Consider whether the information remains current |
| Proportionality | Collect only information necessary for the investigation |
| Uncertainty | Document gaps and alternative explanations |

### Information Exposure and Phishing

Day 5 builds upon the phishing concepts introduced in Day 3.

A security incident may involve multiple weaknesses rather than a single technical vulnerability.

Public information exposure can increase the credibility of deceptive communications, while password reuse and weak authentication can increase the consequences of credential compromise.

| Previous Exercise | Relationship to OSINT |
|---|---|
| Day 01 — User Account Security | Understanding account and privilege exposure |
| Day 02 — Password Security | Understanding authentication-related risks |
| Day 03 — Phishing Analysis | Understanding how contextual information may support social engineering |
| Day 04 — Linux Command Line | Understanding terminal-based investigation tools |
| Day 05 — OSINT | Understanding public-information exposure and intelligence analysis |

This relationship demonstrates why cybersecurity requires multiple defensive layers.

---

## Practical Investigation Summary

The guided practical component involved examining information provided through an authorized simulated website and associated documents.

### Activities Covered

- Reviewing publicly accessible organizational website content.
- Recognizing information exposure associated with website structure.
- Understanding crawler instructions and their limitations.
- Examining a published PDF document.
- Using ExifTool to inspect embedded metadata.
- Understanding username reuse and digital identity correlation.
- Evaluating the combined security implications of accessible information.

### Investigation Scope

| Attribute | Details |
|---|---|
| Environment | Authorized TryHackMe lab |
| Investigation type | Guided OSINT exercise |
| Information sources | Simulated website and published document |
| Primary analysis method | Manual inspection and metadata extraction |
| Outcome | Exercise completed successfully |

The practical exercise demonstrated information exposure rather than unauthorized access to protected infrastructure.

Challenge-specific answers and the exact solution path are intentionally excluded.

---

## Task 3 — What the Town Gave Away

The final task emphasized the cumulative effect of public information exposure.

Organizations may legitimately publish information without fully considering how different records can be combined.

The exercise concluded that information security must include an understanding of what is being published, what is embedded inside published files and how digital identities may become associated across different contexts.

### Principal Security Lessons

- Public information may have unintended security implications.
- Sensitive metadata may remain inside apparently harmless documents.
- Unlinked resources are not necessarily protected resources.
- Username reuse can reduce privacy.
- Information exposure can accumulate over time.
- Removing publicly exposed information does not guarantee that all previous copies disappear.

Effective defensive OSINT involves identifying unnecessary exposure before it contributes to a security incident.

---

## Tools and Technologies

| Technology | Application | Exercise Coverage |
|---|---|---|
| TryHackMe AttackBox | Authorized investigation environment | Practical |
| Linux terminal | Command-line interaction | Practical |
| Firefox | Website examination | Practical |
| ExifTool | Document metadata extraction | Practical |
| Robots Exclusion Protocol | Website crawling instructions | Practical concept |
| PDF metadata | Embedded document information | Practical |
| Sherlock | Username research | Conceptual introduction |
| WhatsMyName | Username research | Conceptual introduction |
| OSINT correlation | Information exposure assessment | Guided investigation |

### Command Reference

| Command | Description |
|---|---|
| `pwd` | Display the current working directory |
| `ls` | List directory contents |
| `cd ~/Downloads` | Navigate to a conventional downloads directory |
| `exiftool example.pdf` | Inspect PDF metadata |
| `exiftool -G1 example.pdf` | Display metadata groups |
| `exiftool -j example.pdf` | Generate structured JSON metadata |
| `exiftool -csv example.pdf` | Generate CSV metadata |

Commands other than the basic ExifTool inspection are supplementary references and are not presented as completed room activities.

---

## Security Findings

The following table summarizes the types of information exposure demonstrated by the guided exercise.

| Finding | Potential Impact | Recommended Control |
|---|---|---|
| Excessive organizational information | Increased exposure to impersonation | Review public information requirements |
| Unprotected website resources | Unintended document accessibility | Implement server-side access controls |
| Sensitive document metadata | Disclosure of internal information | Apply secure publication procedures |
| Username reuse | Reduced separation between digital identities | Use appropriate identity separation |
| Information aggregation | Increased contextual exposure | Perform periodic defensive OSINT reviews |
| Reliance on obscurity | False sense of resource protection | Enforce authentication and authorization |

These findings describe risks illustrated in the training environment. They do not represent confirmed vulnerabilities in a real organization.

---

## Defensive Countermeasures

### 1. Secure Website Configuration

- Protect restricted resources through authentication and authorization.
- Review publicly accessible directories and documents.
- Remove obsolete resources that are no longer required.
- Avoid treating crawler instructions as a security mechanism.
- Periodically assess external information exposure.

### 2. Metadata Management

Organizations should review documents before publishing them externally.

Recommended practices include:

- Identify unnecessary embedded attributes.
- Use approved document-sanitization procedures.
- Preserve required legal and accessibility information.
- Verify that sanitized output does not retain unintended information.
- Retain original evidence securely when required.

Simply removing a visible metadata field may not eliminate all historical document content. For example, some PDF editing operations can retain previous revisions.

### 3. Digital Footprint Management

- Review public organizational profiles.
- Limit unnecessary disclosure of internal responsibilities.
- Separate personal and professional identities where appropriate.
- Review publicly accessible documents and announcements.
- Educate employees about cumulative information exposure.

### 4. Security Awareness

Employees should understand that publicly accessible contextual information can make fraudulent communications appear credible.

Unexpected requests involving payments, authentication or confidential information should be verified through established independent communication channels.

### Secure Publication Workflow

```mermaid
flowchart TD
    A[Document prepared for publication]
    A --> B[Review visible content]
    B --> C[Inspect embedded metadata]
    C --> D{Unnecessary sensitive information?}

    D -->|Yes| E[Apply approved sanitization]
    E --> F[Validate sanitized document]
    D -->|No| F

    F --> G{Publication approved?}

    G -->|No| H[Return for correction]
    H --> B

    G -->|Yes| I[Publish approved document]
    I --> J[Periodic exposure review]
```

### Defensive Control Reference

| Control | Security Benefit |
|---|---|
| Data minimization | Reduces unnecessary information exposure |
| Access control | Restricts protected resources |
| Metadata inspection | Identifies unintended embedded information |
| Document sanitization | Reduces sensitive publication risks |
| Security awareness | Improves resistance to contextual phishing |
| Digital footprint reviews | Identifies accumulating public exposure |
| Data loss prevention | Helps prevent unauthorized information disclosure |

---

## Real-World Applications

### Security Operations Centre

SOC analysts may use publicly accessible intelligence to understand suspicious domains, reported communications and the context of security incidents.

### Threat Intelligence

OSINT contributes to the collection and evaluation of information relevant to an organization's threat landscape.

### Digital Forensics

Metadata can help investigators understand file characteristics, application provenance and recorded timelines.

Metadata findings must be validated alongside other evidence.

### Penetration Testing

Authorized security assessments may include evaluating an organization's externally accessible information to identify unnecessary exposure.

### Data Loss Prevention

Document metadata reviews can help identify information that should not be included in externally published files.

### Privacy and Information Governance

Digital footprint assessments support privacy-conscious information management and responsible publication practices.

### Incident Response

Public-source information may help security teams understand the context of impersonation incidents, phishing campaigns and information exposure.

---

## Learning Outcomes

| Skill | Knowledge or Experience Gained |
|---|---|
| OSINT fundamentals | Understanding publicly accessible intelligence |
| Website reconnaissance | Recognizing exposed organizational information |
| Robots Exclusion Protocol | Understanding crawler instructions and access-control limitations |
| Metadata analysis | Identifying embedded document attributes |
| ExifTool | Performing basic metadata inspection |
| PDF investigation | Understanding document information exposure |
| Username correlation | Recognizing digital identity linkage risks |
| Intelligence evaluation | Understanding evidence reliability and correlation |
| Privacy awareness | Recognizing cumulative digital footprint risks |
| Defensive OSINT | Understanding information exposure reduction |

## Key Takeaways

- OSINT converts publicly accessible information into meaningful intelligence.
- Information collection and intelligence analysis are different activities.
- Public information may create security risks when combined with other sources.
- Website navigation does not determine whether a resource is protected.
- `robots.txt` is not an access-control mechanism.
- Documents can contain metadata beyond their visible content.
- ExifTool provides useful capabilities for metadata inspection.
- Metadata can be modified and should not be treated as conclusive evidence.
- Username reuse can reduce digital identity separation.
- Defensive OSINT can help organizations identify unnecessary information exposure.
- Ethical boundaries and authorization remain essential during intelligence investigations.

---

## Conclusion

Day 5 introduced the foundations of Open-Source Intelligence through a guided investigation of publicly accessible information.

The exercise demonstrated how website content, document metadata and digital identity observations can contribute to a broader understanding of security exposure.

It also emphasized that cybersecurity risks do not always originate from software vulnerabilities. Legitimately published information can create unintended consequences when insufficient attention is given to privacy, metadata and access control.

The knowledge gained provides a foundation for future learning in threat intelligence, digital forensics, reconnaissance, information governance and security operations.

## References

- [TryHackMe — Open House](https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy)
- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [ExifTool — Official Documentation](https://exiftool.org/)
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
- [MITRE ATT&CK — Reconnaissance](https://attack.mitre.org/tactics/TA0043/)
- [MITRE ATT&CK — Gather Victim Identity Information](https://attack.mitre.org/techniques/T1589/)
- [Sherlock — Official Repository](https://github.com/sherlock-project/sherlock)
- [WhatsMyName — Official Repository](https://github.com/WebBreacher/WhatsMyName)

---

[Return to Advent of Cyber 2026](../README.md)