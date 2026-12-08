# Day 07 — Web Fundamentals and HTTP Communication

### Advent of Cyber 2026 | TryHackMe

## Overview

Understanding how websites operate is a fundamental requirement for web application security. Before investigating vulnerabilities, security professionals must understand how browsers interpret web content, resolve domain names, communicate with servers and transmit user information.

This exercise focused on investigating a simulated suspicious website associated with a phishing campaign.

The practical component introduced the relationship between a website's visible interface, its underlying source code and the network requests exchanged between a browser and a web server.

The investigation covered HTML, CSS, JavaScript, DNS resolution, HTTP methods, request headers, response headers and HTTP status codes.

It also demonstrated how a visually convincing website can be used to collect sensitive organizational information.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Event | Advent of Cyber 2026 |
| Day | 07 |
| Topic | Web Fundamentals |
| Difficulty | Beginner |
| Security Domain | Web Application Security |
| Environment | Interactive Static Website Simulation |
| Investigation Focus | Web Content and HTTP Communication |
| Exercise Type | Guided Practical Investigation |
| Status | Completed |

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [Task 1 — Introduction](#task-1--introduction)
- [Task 2 — How a Web Page Is Made](#task-2--how-a-web-page-is-made)
- [HTML Fundamentals](#html-fundamentals)
- [CSS Fundamentals](#css-fundamentals)
- [JavaScript Fundamentals](#javascript-fundamentals)
- [Practical Website Investigation](#practical-website-investigation)
- [Task 3 — Website Communication](#task-3--website-communication)
- [URL Structure](#url-structure)
- [DNS Resolution](#dns-resolution)
- [HTTP Requests and Responses](#http-requests-and-responses)
- [HTTP Methods](#http-methods)
- [HTTP Headers](#http-headers)
- [HTTP Status Codes](#http-status-codes)
- [HTTP vs HTTPS](#http-vs-https)
- [Security Findings](#security-findings)
- [Defensive Countermeasures](#defensive-countermeasures)
- [Supplementary Technical Research](#supplementary-technical-research)
- [Learning Outcomes](#learning-outcomes)
- [References](#references)

---

## Learning Objectives

- Understand the fundamental building blocks of a web page.
- Recognize the roles of HTML, CSS and JavaScript.
- Understand how browsers retrieve and display website content.
- Examine the relationship between a rendered webpage and its source code.
- Understand URL structure and domain name resolution.
- Explain the HTTP request-response communication model.
- Identify common HTTP methods and their purposes.
- Interpret HTTP request and response headers.
- Understand HTTP status codes.
- Recognize sensitive information collection through deceptive websites.
- Understand the difference between encrypted communication and website trustworthiness.

---

## Task 1 — Introduction

### Investigation Background

The exercise continued the investigation of a phishing campaign explored during previous Advent of Cyber activities.

While earlier exercises focused on suspicious email communications, public information exposure and AI-assisted phishing analysis, this exercise examined the website associated with the campaign.

The objective was to understand what happened after a recipient interacted with the suspicious hyperlink and how the associated webpage collected information.

### Lab Environment

The room provided an interactive static website simulation accessible through the browser.

Unlike earlier Linux-based exercises, this activity did not require an AttackBox, target virtual machine or remote system credentials.

The simulation contained three main investigation views.

| View | Purpose |
|---|---|
| The Site | Displays the webpage from a visitor's perspective |
| The Code | Displays the underlying webpage source |
| The Request | Demonstrates browser-server communication |

### Investigation Architecture

```mermaid
flowchart TD
    A[Interactive Website Simulation]

    A --> B[The Site]
    A --> C[The Code]
    A --> D[The Request]

    B --> E[Visible User Interface]
    C --> F[HTML and CSS]
    D --> G[HTTP Communication]

    E --> H[Security Investigation]
    F --> H
    G --> H

    H --> I[Information Exposure Assessment]
```

These three perspectives provided a foundation for understanding the relationship between website appearance, application functionality and network communication.

---

## Task 2 — How a Web Page Is Made

Web browsers interpret different web technologies to construct and display webpages.

The three fundamental technologies introduced during this task were HTML, CSS and JavaScript.

### Web Technology Architecture

```mermaid
flowchart TD
    A[Web Page]

    A --> B[HTML]
    A --> C[CSS]
    A --> D[JavaScript]

    B --> E[Structure and Content]
    C --> F[Presentation and Styling]
    D --> G[Behaviour and Interactivity]

    E --> H[Browser]
    F --> H
    G --> H

    H --> I[Rendered Web Application]
```

| Technology | Primary Responsibility | Examples |
|---|---|---|
| HTML | Document structure | Headings, forms, paragraphs |
| CSS | Visual presentation | Colours, layouts, fonts |
| JavaScript | Programmable behaviour | Event handling, dynamic content |

A webpage can perform some interactive operations, including basic form submission and navigation, without JavaScript.

---

## HTML Fundamentals

### What Is HTML?

HTML stands for HyperText Markup Language.

It defines the structure and semantic organization of webpage content using elements represented by markup tags.

HTML is a markup language rather than a general-purpose programming language.

### Basic Document Structure

The following is an original example illustrating the HTML concepts introduced during the exercise.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Web Security Notes</title>
</head>
<body>
    <h1>Web Fundamentals</h1>
    <p>Understanding how browsers display information.</p>
    <a href="https://example.com">Example Website</a>
</body>
</html>
```

### Common HTML Elements

| Element | Purpose |
|---|---|
| `<!DOCTYPE html>` | Declares modern HTML document syntax |
| `<html>` | Root element of the document |
| `<head>` | Contains document metadata and resource references |
| `<title>` | Defines the document title |
| `<body>` | Contains the main document content |
| `<h1>` | Represents a top-level heading |
| `<p>` | Represents a paragraph |
| `<img>` | Embeds an image |
| `<a>` | Defines a hyperlink |
| `<form>` | Groups controls for collecting and submitting information |
| `<input>` | Defines an input control |
| `<label>` | Provides a label for a form control |
| `<button>` | Defines an interactive button |

### HTML Attributes

Attributes provide additional information or configuration for HTML elements.

| Attribute | Purpose |
|---|---|
| `href` | Specifies a hyperlink destination |
| `src` | Specifies the location of an external resource |
| `id` | Assigns an element identifier |
| `class` | Assigns reusable classification names |
| `type` | Specifies the behaviour or category of an input |
| `name` | Identifies a form field during submission |
| `method` | Specifies a form submission method |
| `action` | Specifies a form submission destination |

### HTML and Cybersecurity

Examining HTML source code can help analysts understand:

- Form fields and requested information.
- Hyperlink destinations.
- External resource references.
- Client-side application structure.
- Form submission behaviour.
- Potential exposure of sensitive information.

HTML comments and client-side source code should not be used to store confidential information.

Information delivered to a browser may be inspected by the user.

---

## CSS Fundamentals

### What Is CSS?

CSS stands for Cascading Style Sheets.

It controls the presentation and layout of HTML elements.

CSS can modify the appearance of a webpage without changing its underlying document structure.

### CSS Syntax

A CSS rule generally consists of a selector and one or more declarations.

```css
h1 {
    color: navy;
    font-size: 28px;
}
```

| Component | Description |
|---|---|
| Selector | Identifies the elements to style |
| Property | Identifies the visual characteristic being modified |
| Value | Specifies the desired property setting |
| Declaration | Property and value combination |

### Original CSS Example

```css
body {
    background-color: #f4f6f8;
    font-family: Arial, sans-serif;
    color: #222222;
    margin: 40px;
}

h1 {
    color: #243447;
}

p {
    line-height: 1.6;
}
```

### Common CSS Properties

| Property | Function |
|---|---|
| `background-color` | Sets the background colour |
| `color` | Sets text colour |
| `font-family` | Specifies the preferred font |
| `font-size` | Controls text size |
| `text-align` | Controls horizontal text alignment |
| `margin` | Defines external spacing |
| `padding` | Defines internal spacing |
| `border` | Defines element borders |
| `max-width` | Limits element width |

### Hexadecimal Colour Representation

CSS supports hexadecimal colour notation.

A common six-digit representation follows this structure:

```text
#RRGGBB
```

Each pair of hexadecimal digits represents a colour channel.

| Example | Colour |
|---|---|
| `#FF0000` | Red |
| `#00FF00` | Green |
| `#0000FF` | Blue |
| `#FFFFFF` | White |
| `#000000` | Black |

These examples are independent of the challenge-specific colour values.

### CSS and Website Trust

A professionally designed webpage is not necessarily a legitimate webpage.

Visual appearance can imitate trusted organizations through familiar branding, typography and layouts.

Website authenticity must therefore be assessed using additional evidence rather than appearance alone.

---

## JavaScript Fundamentals

### What Is JavaScript?

JavaScript is a programming language commonly used to implement dynamic and interactive website behaviour.

It can respond to user actions, modify webpage content and communicate with external services.

### Common JavaScript Applications

| Application | Purpose |
|---|---|
| Event handling | Respond to user interactions |
| DOM manipulation | Modify document elements |
| Input validation | Provide immediate feedback on user input |
| Dynamic content | Update content without reloading an entire page |
| Network requests | Communicate with application endpoints |
| Application logic | Implement browser-side functionality |

### Illustrative JavaScript Example

```html
<button id="show-message">Display Message</button>

<p id="message"></p>

<script>
    const button = document.getElementById("show-message");

    button.addEventListener("click", function () {
        document.getElementById("message").textContent =
            "Web security starts with understanding the browser.";
    });
</script>
```

This original example demonstrates event handling and DOM manipulation.

### JavaScript and Security

JavaScript introduces important security considerations because it can process information and influence application behaviour within the browser.

Security professionals may examine browser-side scripts when investigating suspicious websites.

Client-side validation alone should not be treated as a security boundary because clients can modify or bypass their local application behaviour.

Server-side validation and authorization remain necessary.

The room introduced JavaScript conceptually. Advanced JavaScript security testing was not part of the guided exercise.

---
## Practical Website Investigation

The interactive lab provided three perspectives for investigating the simulated website: the visitor interface, the underlying source code and the HTTP communication view.

### 1. Visitor Perspective — Website Interface

![Website Interface](./screenshots/01-website-interface.png)

*Figure 1 — Simulated website interface captured during the guided TryHackMe lab.*

The webpage presents an apparently legitimate organizational reward portal while requesting information unrelated to the stated purpose of the website.

#### Security Observations

| Observation | Security Implication |
|---|---|
| Professional visual appearance | Creates an impression of legitimacy |
| Personalized form | Increases perceived authenticity |
| Department information | Exposes organizational structure |
| Internal application details | Reveals technology dependencies |
| System password field | Indicates potential credential harvesting |
| Security software information | Exposes defensive infrastructure |

The visual appearance of a website should not be treated as proof of its legitimacy.

### 2. Developer Perspective — Source Code Analysis

![Source Code Analysis](./screenshots/02-source-code-analysis.png)

*Figure 2 — HTML and CSS inspection within the interactive lab. Challenge-specific values have been redacted.*

The source-code view demonstrates how HTML defines the webpage structure, while CSS controls its visual presentation.

#### Technical Observations

| Component | Purpose |
|---|---|
| HTML document declaration | Establishes document interpretation |
| Style block | Defines visual presentation |
| Form element | Organizes user input controls |
| POST method | Indicates the intended form submission method |
| Action attribute | Specifies the intended submission destination |
| Password input | Masks characters during entry |
| Submit button | Initiates form submission |

Password masking is a visual feature and does not itself provide encryption or prevent the destination server from receiving submitted data.

The source shown in the lab is a simplified educational representation. Actual form submission behaviour depends on the complete implementation, including named form controls and any associated JavaScript.

### 3. Security Analyst Perspective — Network Communication

![HTTP Request and Response](./screenshots/03-http-request-response.png)

*Figure 3 — Simulated DNS resolution and HTTP request-response analysis. Challenge-specific answers and session values have been redacted.*

The analyst view demonstrates the relationship between domain name resolution, browser requests and server responses.

#### Communication Analysis

| Component | Investigation Purpose |
|---|---|
| DNS lookup | Understand domain-to-address resolution |
| HTTP request method | Identify the intended operation |
| Request target | Identify the requested resource |
| Host header | Understand the destination hostname |
| User-Agent | Examine client identification information |
| Accept header | Understand supported response formats |
| Response status | Interpret request processing results |
| Content-Type | Identify the returned resource format |
| Content-Length | Understand response content size |
| Set-Cookie | Recognize browser state-management mechanisms |

### Investigation Workflow

```mermaid
flowchart LR
    A[Website Interface] --> B[Source Code Inspection]
    B --> C[HTTP Communication]
    C --> D[Security Assessment]
    D --> E[Document Findings]
```

### Investigation Outcome

Examining the website from multiple perspectives demonstrated that security analysis requires more than inspecting visible webpage content.

The investigation connected the user interface, underlying application structure and simulated network communication to identify potential information exposure and credential collection risks.

All screenshots were captured from the authorized TryHackMe interactive learning environment. The HTTP communication view is a guided simulation rather than an independently captured network trace.

## URL Structure

### What Is a URL?

A Uniform Resource Locator identifies the location of a resource and the mechanism used to access it.

The following is a generic illustrative example:

```text
https://example.com:443/resources/report?view=summary#details
```

| Component | Example | Purpose |
|---|---|---|
| Scheme | `https` | Specifies the communication scheme |
| Hostname | `example.com` | Identifies the destination host |
| Port | `443` | Identifies the destination service port |
| Path | `/resources/report` | Identifies the requested resource |
| Query | `view=summary` | Supplies additional request parameters |
| Fragment | `details` | Identifies a location within a client-side resource |

URL fragments are normally processed by the browser and are not transmitted as part of an HTTP request target.

### URL Security Considerations

Security analysts should distinguish the actual destination hostname from misleading text elsewhere in a URL.

Relevant checks include:

- Expected domain ownership.
- Unusual hostname spelling.
- Unexpected destination paths.
- Suspicious redirections.
- Requests for unnecessary information.
- Consistency with the organization's official services.

A convincing URL path does not establish that the destination domain is legitimate.

---

## DNS Resolution

### What Is DNS?

DNS stands for Domain Name System.

It is a distributed naming system that allows clients to retrieve information associated with domain names, including IP addresses.

Rather than requiring users to remember numerical IP addresses, DNS allows them to access services through human-readable names.

### Simplified DNS Resolution

When a browser needs to connect to a hostname, it obtains the required address through local caches or DNS resolution mechanisms.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as DNS Resolver
    participant A as Authoritative DNS
    participant S as Web Server

    B->>R: Resolve example.com
    Note over R,A: If an applicable cached answer is unavailable
    R->>A: Obtain address record through DNS hierarchy
    A-->>R: Return address information
    R-->>B: Return resolved IP address
    B->>S: Establish connection
    B->>S: Request web resource
    S-->>B: Return response
```

This diagram simplifies the actual resolution process, which may involve operating system caches, recursive resolvers, root servers, top-level domain servers and authoritative servers.

Not every webpage request requires a fresh DNS lookup.

### Domain Names and IP Addresses

| Component | Function |
|---|---|
| Domain name | Human-readable service identifier |
| DNS resolver | Retrieves or resolves DNS information |
| IP address | Network-layer destination identifier |
| Web server | Processes requests and returns resources |

### Common DNS Record Types

The following record types are supplementary reference material.

| Record | Function |
|---|---|
| A | Maps a name to an IPv4 address |
| AAAA | Maps a name to an IPv6 address |
| CNAME | Defines an alias to another domain name |
| MX | Identifies mail exchange servers |
| TXT | Stores text-based DNS information |
| NS | Identifies authoritative name servers |

### DNS and Cybersecurity

DNS information can assist security teams with:

- Suspicious domain investigation.
- Network traffic analysis.
- Infrastructure identification.
- Malicious domain detection.
- Incident investigation.
- Threat intelligence correlation.

A shared IP address does not necessarily mean that multiple domains have the same owner. Hosting providers and content delivery networks frequently serve multiple domains from shared infrastructure.

The challenge-specific domain and IP address are intentionally excluded.

---

## HTTP Requests and Responses

### What Is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It defines how clients and servers exchange requests and responses for web resources.

HTTP operates at the application layer and provides standardized methods, headers and response status codes.

### Request-Response Communication

A browser typically acts as an HTTP client, while the web server processes requests and returns responses.

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Web Server

    C->>S: HTTP GET request
    S->>S: Process requested resource
    S-->>C: HTTP response with headers and body
    C->>C: Parse and render content
    C->>S: Request additional resources if needed
    S-->>C: Additional resource responses
```

### HTTP Request Structure

An illustrative HTTP/1.1 request:

```http
GET /index.html HTTP/1.1
Host: example.com
Accept: text/html
User-Agent: ExampleBrowser/1.0
```

| Component | Description |
|---|---|
| Request method | Indicates the intended operation |
| Request target | Identifies the requested resource |
| HTTP version | Indicates the HTTP protocol version |
| Headers | Supply additional request information |
| Body | Optional content depending on the request |

### HTTP Response Structure

An illustrative HTTP/1.1 response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 25

<h1>Example response</h1>
```

| Component | Description |
|---|---|
| Protocol version | Identifies the HTTP version |
| Status code | Indicates the result of request processing |
| Reason phrase | Provides a textual HTTP/1.1 status description |
| Response headers | Provide metadata and processing instructions |
| Response body | Contains returned content, when applicable |

The examples are generic and do not reproduce the challenge's captured requests.

HTTP/2 and HTTP/3 use different wire-level representations while retaining HTTP semantics.

---

## HTTP Methods

HTTP methods describe the intended purpose of a request.

| Method | Purpose | Example Use |
|---|---|---|
| GET | Retrieve a resource | Open a webpage |
| POST | Submit data for processing | Submit a form |
| PUT | Create or replace a resource representation | Update an entire record |
| PATCH | Apply partial modifications | Update selected record fields |
| DELETE | Request removal of a resource | Delete an authorized record |
| HEAD | Retrieve response headers without the response body | Examine resource metadata |
| OPTIONS | Request communication options | Discover supported operations |

GET, POST and DELETE were introduced directly during the room. The remaining methods are supplementary reference material.

### GET vs POST

| Attribute | GET | POST |
|---|---|---|
| Intended purpose | Resource retrieval | Submit data for processing |
| Request body | No generally defined semantics | Commonly used |
| Query parameters | Frequently used | May also be present |
| Safe method semantics | Yes | No |
| Encryption | Depends on transport security | Depends on transport security |

POST does not automatically encrypt information.

Both GET and POST require appropriate transport security and secure application handling.

### Form Submission Communication

```mermaid
flowchart TD
    A[Browser loads webpage]
    A --> B[HTTP GET request]
    B --> C[Server returns webpage]
    C --> D[Browser displays form]
    D --> E[User interaction]
    E --> F[HTTP POST request]
    F --> G[Server processes submitted data]
    G --> H[HTTP response]
```

In the guided scenario, the form submission demonstrated how information entered into a webpage could be transmitted to its operator.

---

## HTTP Headers

HTTP headers carry additional information about requests and responses.

### Common Request Headers

| Header | Purpose |
|---|---|
| `Host` | Identifies the requested host in HTTP/1.1 |
| `User-Agent` | Describes characteristics of the client software |
| `Accept` | Indicates preferred response media types |
| `Accept-Language` | Indicates language preferences |
| `Content-Type` | Describes the format of request content |
| `Cookie` | Sends applicable stored cookies |
| `Authorization` | Carries authentication credentials for supported schemes |

### Common Response Headers

| Header | Purpose |
|---|---|
| `Content-Type` | Identifies the returned media type |
| `Content-Length` | Indicates content length in bytes |
| `Set-Cookie` | Instructs the client to store a cookie |
| `Location` | Identifies a related resource or redirect destination |
| `Cache-Control` | Defines caching directives |
| `Server` | May disclose server software information |

The exercise introduced interpreting browser identification information and server responses.

### Security Relevance of Headers

Headers can provide useful context during web traffic investigations.

However, some headers may be controlled, modified or spoofed by clients and intermediaries.

For example, a User-Agent value should not be treated as reliable proof of a specific device or individual.

---

## HTTP Status Codes

HTTP status codes communicate the outcome of a request.

### Status Code Categories

| Range | Category |
|---|---|
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

### Common Status Codes

| Code | Meaning | Description |
|---|---|---|
| 200 | OK | Request succeeded |
| 201 | Created | A resource was created |
| 204 | No Content | Request succeeded without response content |
| 301 | Moved Permanently | Resource has a permanent new location |
| 302 | Found | Temporary redirection |
| 400 | Bad Request | Server cannot process the request as supplied |
| 401 | Unauthorized | Valid authentication credentials are required |
| 403 | Forbidden | Server refuses the requested operation |
| 404 | Not Found | Requested resource is unavailable or undisclosed |
| 429 | Too Many Requests | Request rate exceeds an applicable limit |
| 500 | Internal Server Error | Unexpected server-side failure |
| 502 | Bad Gateway | Invalid response received from an upstream server |
| 503 | Service Unavailable | Service is temporarily unavailable |

### Security Interpretation

HTTP status codes provide useful context during application monitoring.

Repeated authentication failures, unusual request patterns or unexpected server errors may warrant further investigation.

A successful HTTP response does not automatically establish that:

- The website is trustworthy.
- Authentication succeeded.
- Submitted information was processed safely.
- The application is free from vulnerabilities.

Application-level evidence must also be considered.

---

## HTTP vs HTTPS

HTTPS uses HTTP over a TLS-secured communication channel.

TLS provides confidentiality, integrity and server authentication when correctly implemented and validated.

| Attribute | HTTP | HTTPS |
|---|---|---|
| Default port | 80 | 443 |
| Transport encryption | No | Yes |
| Traffic confidentiality | Not provided by HTTP alone | Protected by TLS |
| Data integrity | Not cryptographically protected by HTTP alone | Protected by TLS |
| Server authentication | Not provided by HTTP alone | Supported through certificate validation |

### HTTPS Communication

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as Web Server

    B->>S: Establish TLS connection
    S-->>B: Present certificate and handshake information
    B->>B: Validate certificate and hostname
    Note over B,S: Establish encrypted session
    B->>S: Encrypted HTTP request
    S-->>B: Encrypted HTTP response
```

This is a simplified representation of TLS-based communication.

### HTTPS Does Not Guarantee Legitimacy

A malicious website can also use a valid TLS certificate.

HTTPS protects information in transit between the client and the connected server. It does not guarantee that the server operator has legitimate intentions.

Therefore, website authenticity must be evaluated separately from connection encryption.

---

## Security Findings

The guided investigation illustrated the following potential security risks.

| Observation | Security Concern | Potential Impact |
|---|---|---|
| Unexpected reward-based webpage | Social engineering | Increased user trust |
| Requests for organizational information | Information exposure | Internal infrastructure profiling |
| Authentication information requested | Credential harvesting | Potential unauthorized access |
| Security tool information requested | Defensive infrastructure disclosure | Exposure of internal security capabilities |
| Convincing visual design | Website impersonation | Misplaced user trust |
| Form-based information transmission | Unintended disclosure | Sensitive data reaching an unauthorized operator |

These findings describe the simulated training scenario rather than confirmed incidents affecting a real organization.

---

## Defensive Countermeasures

### Website Verification

- Verify the destination domain before interacting with a webpage.
- Access sensitive organizational services through established official channels.
- Investigate unexpected requests for authentication information.
- Avoid relying exclusively on website appearance or HTTPS indicators.
- Report suspicious websites through approved security procedures.

### Application Security

- Enforce server-side input validation.
- Apply appropriate authentication and authorization controls.
- Protect sensitive information during transmission and storage.
- Avoid embedding credentials in client-side source code.
- Implement appropriate session-management controls.
- Monitor abnormal application request patterns.

### Organizational Controls

| Control | Security Benefit |
|---|---|
| DNS filtering | Helps restrict access to known malicious domains |
| Secure web gateways | Supports monitoring and filtering of web traffic |
| Multi-factor authentication | Reduces some credential compromise risks |
| Email security controls | Helps detect suspicious communications |
| Security awareness | Improves recognition of deceptive websites |
| Centralized monitoring | Supports investigation of abnormal activity |
| Access control | Restricts unauthorized access to sensitive systems |

These controls are defensive recommendations. They were not independently deployed during the exercise.

---

## Supplementary Technical Research

The following material extends the room's introductory concepts and provides references for future practical investigations.

### Browser Developer Tools

Browser developer tools provide several interfaces useful for web application analysis.

| Panel | Purpose |
|---|---|
| Elements | Inspect HTML and applied CSS |
| Network | Examine resource requests and responses |
| Sources | Inspect available client-side source files |
| Console | Examine JavaScript messages and errors |
| Application | Inspect browser storage and cookies |
| Security | Review connection security information |

These are additional learning references rather than claims of completed developer-tool investigations.

### DNS and HTTP Command Reference

| Command | Purpose |
|---|---|
| `nslookup example.com` | Perform a DNS lookup |
| `dig example.com` | Examine DNS information |
| `curl https://example.com/` | Retrieve a web resource |
| `curl -I https://example.com/` | Send a HEAD request and examine response headers |
| `curl -v https://example.com/` | Display verbose connection and request information |

These commands are supplementary examples using a reserved example domain. They were not required during the browser-based room.

### Cookie Security

Cookies allow websites to maintain information across multiple HTTP requests.

Security-related cookie attributes include:

| Attribute | Purpose |
|---|---|
| `Secure` | Restricts cookie transmission to secure connections |
| `HttpOnly` | Restricts access through client-side JavaScript APIs |
| `SameSite` | Controls cookie transmission in certain cross-site contexts |

Cookie attributes contribute to session security but must be combined with secure application design.

### HTTP Security Headers

| Header | Defensive Purpose |
|---|---|
| `Content-Security-Policy` | Restricts permitted content and resource loading |
| `Strict-Transport-Security` | Instructs supporting browsers to use HTTPS |
| `X-Content-Type-Options` | Helps prevent MIME-type sniffing |
| `Referrer-Policy` | Controls referrer information disclosure |
| `Permissions-Policy` | Restricts selected browser features |

These controls extend the header concepts introduced during the room.

### Future Practical Tools

| Tool | Potential Application |
|---|---|
| Wireshark | Network protocol and traffic analysis |
| Burp Suite | Authorized web request inspection and security testing |
| OWASP ZAP | Authorized web application security assessment |
| Browser Developer Tools | Client-side and network inspection |
| curl | HTTP communication from the command line |

These tools provide a natural progression from web fundamentals into more advanced security investigations.

---

## Practical Investigation Summary

| Activity | Coverage |
|---|---|
| Examining a simulated suspicious webpage | Guided practical |
| Understanding HTML document structure | Technical fundamentals |
| Examining webpage styling | Guided practical |
| Understanding JavaScript behaviour | Conceptual |
| Identifying suspicious information requests | Guided practical |
| Understanding DNS resolution | Guided practical and theoretical |
| Examining HTTP communication | Guided practical |
| Interpreting request headers | Guided practical |
| Interpreting HTTP status codes | Guided practical |
| Browser developer tools and advanced headers | Supplementary research |

The exercise used a controlled website simulation. No independent penetration test, live packet capture or exploitation of production systems was performed.

---

## Relationship to Previous Exercises

| Day | Topic | Relationship |
|---|---|---|
| 02 | Password Security | Understanding the consequences of credential disclosure |
| 03 | Phishing Analysis | Identifying deceptive communications and suspicious links |
| 04 | Linux Command Line | Understanding servers and application files |
| 05 | OSINT | Recognizing organizational information exposure |
| 06 | LLM Fundamentals | Understanding AI-assisted security investigations |
| 07 | Web Fundamentals | Understanding the webpage and communication mechanisms |

This exercise connects previous phishing investigations with the technical operation of websites.

---

## Learning Outcomes

| Skill | Knowledge Gained |
|---|---|
| HTML | Understanding webpage structure and form elements |
| CSS | Understanding webpage styling and presentation |
| JavaScript | Recognizing browser-side programmable behaviour |
| URL analysis | Identifying resource and destination components |
| DNS | Understanding domain name resolution |
| HTTP | Understanding request-response communication |
| HTTP methods | Recognizing common application operations |
| HTTP headers | Understanding request and response metadata |
| Status codes | Interpreting server response outcomes |
| HTTPS | Understanding encrypted web communication |
| Website security | Recognizing suspicious information collection |

## Technical Reflection

The central lesson of this exercise is that the visible appearance of a website represents only one part of its operation.

Understanding the underlying document structure and communication protocol provides additional context when investigating suspicious applications.

A webpage can look professional, use HTTPS and return successful HTTP responses while still presenting significant security risks.

Further independent practice with browser developer tools, HTTP inspection utilities and authorized local web applications would strengthen the concepts introduced during this room.

---

## References

- [TryHackMe — Advent of Cyber 2026](https://tryhackme.com/adventofcyber26)
- [MDN Web Docs — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN Web Docs — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [MDN Web Docs — JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
- [MDN Web Docs — HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)
- [OWASP — Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP — Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

---

[Return to Advent of Cyber 2026](../README.md)