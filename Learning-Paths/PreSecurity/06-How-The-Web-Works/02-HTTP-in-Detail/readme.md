# 02 — HTTP in Detail

[← Module 06: How The Web Works](../readme.md) · [Previous: DNS in Detail](../01-DNS-in-Detail/readme.md)

| Field | Details |
| --- | --- |
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | How The Web Works |
| Room | HTTP in Detail |
| Environment | Guided browser-based HTTP request emulator |
| Practical evidence | Five successful simulated requests; one mismatched response observed |
| Status | Practical results captured; final room completion not verified |

## Overview

The previous room introduced how DNS finds information about a named service. HTTP (Hypertext Transfer Protocol) defines how a client requests resources and how a web server responds. This exercise moves from name resolution to the application-layer messages that carry web content and data.

The practical work involved reading a raw HTTP/1.1 request, interpreting the response, using different methods, distinguishing URL query parameters from form data, and checking whether the returned content matched the intended operation. The browser-based emulator displayed both the protocol messages and the rendered HTML result.

This report documents the supplied practical evidence. The conceptual reference sections extend that evidence with standard HTTP fundamentals; they are not a claim that additional room tasks or tools were completed.

## Contents

- [HTTP fundamentals](#http-fundamentals)
- [URL structure](#url-structure)
- [Anatomy of HTTP messages](#anatomy-of-http-messages)
- [Methods and status codes](#methods-and-status-codes)
- [Headers and state](#headers-and-state)
- [Practical exercise](#practical-exercise)
- [Troubleshooting and observations](#troubleshooting-and-observations)
- [Security perspective](#security-perspective)
- [Key takeaways](#key-takeaways)

## HTTP fundamentals

HTTP is an application-layer protocol built around a request-response model. A client, such as a browser, sends a message identifying the resource and desired operation. A server processes the request and sends a response containing a status, metadata and, when appropriate, a body.

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as DNS resolver
    participant S as Web server
    B->>D: Resolve hostname if needed
    D-->>B: Address information
    B->>S: Establish connection (TLS for HTTPS)
    B->>S: HTTP request
    S-->>B: HTTP response
    Note over B: Interpret status, headers and body
```

HTTP/1.1 and HTTP/2 generally use TCP; HTTP/3 uses QUIC over UDP. The screenshots show HTTP/1.1 text messages, not a packet capture or a real transport-layer trace.

| HTTP | HTTPS |
| --- | --- |
| Plain HTTP provides no transport encryption | HTTP protected by TLS |
| Conventional default port 80 | Conventional default port 443 |
| Traffic can be read or altered in transit by an on-path party | TLS provides confidentiality, integrity and normally server authentication |

HTTPS protects the connection, but it does not establish that the application itself is safe or that a user is authorized to perform an action.

## URL structure

A URL identifies a resource and how it can be accessed. Consider an illustrative address unrelated to the challenge answers:

```text
https://portal.example.com:443/articles?category=networking#summary
```

| Component | Example | Meaning |
| --- | --- | --- |
| Scheme | `https` | Protocol used to access the resource |
| Host | `portal.example.com` | Destination hostname |
| Port | `443` | Service endpoint port (optional when using the default) |
| Path | `/articles` | Resource or application route |
| Query | `category=networking` | Data passed in the URL after `?` |
| Fragment | `summary` | Client-side reference; not included in the HTTP request target |

Query parameters are commonly represented as `key=value` pairs joined by `&`. They are distinct from data sent in a request body. A URL is not a suitable place for passwords or tokens because URLs may be retained in logs, browser history and other systems.

## Anatomy of HTTP messages

### HTTP request

An illustrative HTTP/1.1 message:

```http
GET /articles?category=networking HTTP/1.1
Host: portal.example.com
User-Agent: ExampleBrowser/1.0
Accept: text/html

```

The first line contains the method, request target and protocol version. Headers follow, then an empty line separates them from the optional message body. The `Host` field identifies the destination authority and is required in ordinary HTTP/1.1 requests.

### HTTP response

```http
HTTP/1.1 200 OK
Content-Type: text/plain; charset=utf-8
Content-Length: 5

Hello
```

The status line reports the protocol version and status code. Response headers describe the content and server behavior. The body contains the returned representation. In this example `Hello` is five bytes when encoded as UTF-8.

```mermaid
flowchart LR
    subgraph Q[Request]
        A[Request line] --> B[Headers] --> C[Empty line] --> D[Optional body]
    end
    subgraph R[Response]
        E[Status line] --> F[Headers] --> G[Empty line] --> H[Optional body]
    end
    Q -->|Server processes request| R
```

The screenshots demonstrate HTML responses rendered in the emulator's browser pane. The HTTP status and raw body are separate evidence from the visual page.

## Methods and status codes

### HTTP methods

| Method | Intended semantics | Safe | Idempotent |
| --- | --- | --- | --- |
| GET | Retrieve a representation | Yes | Yes |
| HEAD | Retrieve headers as for GET, without the response body | Yes | Yes |
| POST | Submit data for processing | No | Not guaranteed |
| PUT | Create or replace the state of the target resource | No | Yes |
| PATCH | Apply partial modifications | No | Not guaranteed |
| DELETE | Request removal of the association with the target resource | No | Yes |
| OPTIONS | Obtain communication options | Yes | Yes |

Safe means the method's intended semantics are read-only. Idempotent means repeating an identical request should have the same intended effect as making it once; the status or returned body can still differ. For example, a repeated DELETE could report that a resource is no longer present. Actual application implementations can behave differently from intended semantics.

GET, DELETE, PUT and POST are shown in the lab evidence. HEAD, PATCH and OPTIONS are supplementary reference material.

### HTTP status codes

| Class | Meaning | Examples |
| --- | --- | --- |
| 1xx | Informational | 100 Continue |
| 2xx | Successful HTTP processing | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection or cache-related behavior | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Request or client-side problem | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 405 Method Not Allowed, 429 Too Many Requests |
| 5xx | Server-side failure | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

`401` generally means valid authentication credentials are missing; `403` indicates the server refuses the request. `404` can mean a resource was not found or that the server is unwilling to disclose its existence. A `200 OK` alone does not prove successful authentication or a particular application-state change. The response body and relevant application evidence must also be examined.

## Headers and state

| Header | Typical direction | Purpose |
| --- | --- | --- |
| `Host` | Request | Identifies the destination hostname and optional port |
| `User-Agent` | Request | Describes the client software |
| `Accept` | Request | Expresses acceptable response media types |
| `Content-Type` | Either | Identifies the message body's media type |
| `Content-Length` | Either | Declares body length in bytes when applicable |
| `Server` | Response | May identify server software |
| `Date` | Response | Indicates message generation time |
| `Last-Modified` | Response | Indicates when the representation was last modified |
| `Cookie` | Request | Carries previously stored cookies |
| `Set-Cookie` | Response | Instructs the client to store or update a cookie |
| `Authorization` | Request | Carries authentication information for supported schemes |

The captured requests show `Host`, `User-Agent`, `Content-Length` and, for form submissions, `Content-Type`. The responses display server software, timestamps, HTML media type, body length and a last-modified field. Cookies and authorization headers are included as supplementary concepts, not observed lab results.

### Form data and session state

`application/x-www-form-urlencoded` represents form fields using encoded key-value pairs. For example, a fictional preference form might carry `theme=dark&layout=compact`. The body is not encrypted simply because it is URL-encoded or transmitted with POST. TLS is needed to protect it in transit.

HTTP is stateless at the protocol level. Applications can maintain a session through cookies or other mechanisms. A common arrangement is to authenticate a user, issue a session identifier, and validate that identifier on subsequent requests. Cookie attributes such as `Secure`, `HttpOnly` and `SameSite` can reduce certain risks when correctly configured. No session cookie exchange was captured in this exercise.

## Practical exercise

### Lab environment

The interactive emulator presents a method selector, URL field, parameter controls, generated HTTP request, response panel and rendered browser output. The following screenshots are cropped or redacted to exclude challenge flags and form values. All actions shown were performed within the guided simulator; they do not establish that the real TryHackMe website was modified or accessed with these requests.

![HTTP emulator interface](screenshots/01-http-emulator.png)

*Initial emulator interface showing the request and response areas.*

### Exercise 1 — Retrieve a page using GET

The first request retrieved the designated room page. The generated request contained a resource path and no request body (`Content-Length: 0`). The simulator returned `HTTP/1.1 200 OK`, an HTML content type and a page-specific welcome message.

![GET resource request and response](screenshots/02-get-resource.png)

*The request target, response status, headers and rendered HTML are visible; the challenge flag is withheld.*

The key observation is that retrieving a resource involves selecting the intended path and then inspecting the returned representation, rather than relying on the URL alone.

### Exercise 2 — GET with a query parameter

A second request retrieved a specific blog article using a query parameter. The article identifier appeared directly in the request target rather than in the body. The server response contained HTML identifying the selected article and the emulator rendered that response.

![GET query parameter](screenshots/03-get-query-parameter.png)

*The query string forms part of the request line. The body remains empty and the response is successful.*

```mermaid
flowchart LR
    A[Client selects resource] --> B[Path plus query string]
    B --> C[Application processes parameters]
    C --> D[Selected representation]
```

A request target can contain data that affects which representation the server chooses to return. Query values should be interpreted and validated by the application.

### Exercise 3 — DELETE request

The guided exercise used DELETE against a simulated user resource. The response displayed `200 OK` and an application message reporting deletion. This shows the intended distinction between retrieving content and requesting a state-changing operation. The response is evidence of the simulator's reported result, not independent verification of a persistent deletion.

![DELETE request and response](screenshots/04-delete-response.png)

*The method is visible together with the reported deletion result; the challenge flag is redacted.*

Real applications must validate authentication and authorization before processing destructive actions.

### Exercise 4 — PUT with form-encoded data

The next exercise submitted an update to a simulated user resource. Unlike the GET and DELETE examples, this message carried a form-encoded body and a corresponding nonzero content length. The emulator reported that the requested username change succeeded.

![PUT with form-encoded body](screenshots/05-put-form-body.png)

*The request content type and body length are visible. Form values and challenge output are withheld.*

In standard HTTP semantics PUT requests replacement or creation of a resource's state. This teaching emulator demonstrates a particular field update; that is the simulator's behavior, not a universal definition of PUT.

### Exercise 5 — POST form submission

The final practical action submitted a login form through the emulator. The first captured attempt showed a single form field and a response that still described the earlier username update. The later request displayed two separate form fields, a different body length, a new response timestamp, and an application message explicitly reporting successful login.

![Successful POST form submission](screenshots/07-post-success.png)

*The final POST response contains a login success message; the example credentials and challenge flag are redacted.*

The important distinction is that POST sends data for processing. Authentication success depends on the application's validation of that data, not the method or status code alone.

### Practical results summary

| Operation | Body | Observed status | Application-level result |
| --- | --- | --- | --- |
| GET page | None | 200 | Welcome page displayed |
| GET selected article | None; query string used | 200 | Requested article displayed |
| DELETE simulated resource | None | 200 | Deletion reported |
| PUT simulated resource | Form data | 200 | Username update reported |
| POST login | Form data | 200 | Login success reported on later attempt |

## Troubleshooting and observations

![Earlier POST attempt with mismatched response](screenshots/06-post-mismatched-response.png)

*The request is a POST to the login route, but the response content still describes the earlier update. The screenshot is cropped to remove an overlapping desktop notification.*

The earlier POST screenshot shows a body length of 11 bytes, while the later successful request shows 29 bytes. The earlier response has the same timestamp and response length as the preceding PUT result and repeats the update message. This suggests that the visible output may have been retained from the previous operation, but the screenshots do not prove the cause or establish whether that first POST actually reached the emulator's processing logic.

The later screenshot has a different timestamp and a response body that matches the intended login operation. It is stronger evidence of the simulated outcome.

```mermaid
flowchart TD
    A[Inspect request] --> B[Check method, target and fields]
    B --> C[Inspect response status and timestamp]
    C --> D{Does response match intended action?}
    D -->|Yes| E[Record observed outcome]
    D -->|No| F[Review input and response freshness]
    F --> B
```

This is a useful troubleshooting habit: compare the request with the response and avoid interpreting a generic success status as evidence of a specific application result.

## Security perspective

The following are defensive applications of the HTTP concepts, not vulnerabilities tested or attacks performed in this room.

| Concept | Defensive significance |
| --- | --- |
| Request methods | Apply server-side authorization to every relevant operation |
| Query and body fields | Validate input consistently and avoid exposing sensitive values in URLs |
| Authentication | Verify identity independently of the requested operation |
| Authorization | Check whether the authenticated identity may access or change the specific resource |
| HTTPS | Protect requests and responses in transit |
| Session cookies | Protect session identifiers and configure appropriate cookie attributes |
| Status and response bodies | Correlate protocol outcomes with application logs and actual state |
| Server headers | Treat disclosed software versions as clues, not proof of vulnerabilities |

For defensive analysis, browser developer tools can expose a request's method, status, headers and timing. Wireshark can help relate HTTP to the transport layer, subject to encryption and capture permissions. Neither tool was used as part of the supplied evidence. Future practice should take place on a local test service or an explicitly authorized training environment.

## Key takeaways

- DNS provides naming information; HTTP provides the message exchange used by web applications.
- A request consists of a request line, headers and an optional body; a response has a status line, headers and an optional body.
- URL query parameters and form body parameters are different locations for application data.
- HTTP methods express intended operations; the server must independently enforce permission checks.
- Successful transport or HTTP processing does not by itself prove successful application authentication.
- The practical evidence includes five reported successful operations and a useful response mismatch observation.

## Evidence and scope

Seven selected screenshots are included. One additional upload was omitted because it repeats a partial view of the earlier POST attempt. The source images were cropped or permanently redacted to withhold challenge flags and form values. No final 100% completion screenshot was supplied, so this report records practical outcomes rather than claiming verified room completion. No real user accounts or production services were modified as part of the documented simulator work.

**Source:** TryHackMe, HTTP in Detail — Pre Security, How The Web Works; user-provided screenshots of the guided HTTP emulator. Conceptual examples and Mermaid diagrams are original explanatory notes.

[← Return to module index](../readme.md)
