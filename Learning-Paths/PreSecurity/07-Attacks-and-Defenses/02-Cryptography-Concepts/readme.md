# Cryptography Concepts

> TryHackMe · Pre Security · Module 07 — Attacks and Defenses

[← Module overview](../readme.md) · [Previous room: The CIA Triad](../01-The-CIA-Triad/readme.md)

## Room overview

![Cryptography Concepts room banner](screenshots/01-room-overview.png)

| Detail | Information |
| --- | --- |
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | Attacks and Defenses |
| Room | Cryptography Concepts |
| Estimated duration | 60 minutes |
| Practical | Secret Message Rescue — Caesar cipher |
| Practical result | Mission completed, 100% lab progress |
| Room status | Completed (my progress record) |

## Introduction

After learning about the CIA Triad, I wanted to understand how confidentiality and integrity are protected when data travels across a network. In this room, I learned the basic principles of cryptography, how encryption and decryption work, and why modern systems use different types of cryptographic algorithms.

The room also helped me connect the HTTP concepts I studied earlier with HTTPS. Instead of just knowing that HTTPS is secure, I now have a foundation for understanding what happens when a browser establishes a protected connection.

## Contents

- [Task 1 — Why cryptography matters](#task-1--why-cryptography-matters)
- [Task 2 — Symmetric encryption](#task-2--symmetric-encryption)
- [Task 3 — Sharing keys safely](#task-3--sharing-keys-safely)
- [Task 4 — Conclusion](#task-4--conclusion)
- [Additional technical notes](#additional-technical-notes)
- [Learning outcomes](#learning-outcomes)

## Task 1 — Why cryptography matters

Cryptography uses mathematical techniques to protect information and establish trust in digital communication. Its purpose extends beyond hiding a message: different cryptographic mechanisms can also detect unauthorized changes and authenticate the source of information.

The room introduced a medical clinic scenario in which sensitive patient records need to be transferred between organizations. If data is transmitted without adequate protection, it could be disclosed or modified while travelling through intermediary systems.

| CIA pillar | Relationship with cryptography |
| --- | --- |
| Confidentiality | Encryption restricts access to the contents of data. |
| Integrity | Authenticated encryption, MACs and signatures can detect unauthorized changes. |
| Availability | Cryptography alone cannot guarantee that a service remains reachable. Key loss can also affect availability. |

```mermaid
flowchart TD
    A[Sensitive information] --> B[Cryptographic protection]
    B --> C[Confidentiality]
    B --> D[Integrity and authentication]
    C --> E[Encryption]
    D --> F[Authentication tags and signatures]
    A --> G[Availability controls]
    G --> H[Backups and recovery]
```

I understood that encryption is one component of security, not a complete replacement for access control, monitoring or operational resilience.

## Task 2 — Symmetric encryption

### Core terminology

| Term | Meaning |
| --- | --- |
| Plaintext | Original data before encryption, which may be text or other binary data. |
| Ciphertext | Data produced by an encryption operation. |
| Algorithm | The defined mathematical procedure used to transform data. |
| Key | A value that controls the cryptographic operation. |
| Encryption | Converting plaintext to ciphertext using an algorithm and key. |
| Decryption | Recovering plaintext from ciphertext using the appropriate key. |

### Encryption and decryption

![Encryption process illustrated in the room](screenshots/02-encryption-process.png)

The sender applies an encryption algorithm to the original message with a key. The encrypted result can be transmitted or stored without directly exposing the original content.

![Decryption process illustrated in the room](screenshots/03-decryption-process.png)

The recipient applies the matching decryption operation to recover the original message. In symmetric encryption, both sides use the same secret key.

```mermaid
flowchart LR
    P[Plaintext] --> E[Encrypt]
    K[Shared secret key] --> E
    E --> C[Ciphertext]
    C --> D[Decrypt]
    K --> D
    D --> R[Recovered plaintext]
```

In the lockbox analogy from the room, both people have a copy of the same key. The sender locks the box and the receiver unlocks it. Knowing how the lock works is not equivalent to possessing the key.

### Caesar cipher

The Caesar cipher is a classical substitution cipher. It replaces letters with other letters at a fixed distance in the alphabet. The shift determines the key.

For my reference, I can represent the alphabet using positions from 0 to 25:

```text
A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
0 1 2 3 4 5 6 7 8 9 ...                          25
```

A separate example using the word `DATA` and a shift of 4:

| Original letter | Position | Shifted position | Result |
| --- | ---: | ---: | --- |
| D | 3 | 7 | H |
| A | 0 | 4 | E |
| T | 19 | 23 | X |
| A | 0 | 4 | E |

```text
Plaintext:  DATA
Shift key:  4
Ciphertext: HEXE
```

The wraparound is handled using modulo 26. For example, shifting `Z` by 4 produces `D`.

```text
Encryption: C = (P + K) mod 26
Decryption: P = (C - K) mod 26
```

Here, P and C represent alphabet positions, and K represents the shift. These formulas are supplementary mathematical notes for the same cipher.

### Practical — Secret Message Rescue

![Caesar cipher interactive tool before entering a message](screenshots/04-caesar-cipher-tool.png)

I worked with the interactive Caesar cipher tool, which includes a cipher wheel, a shift slider and separate encryption and decryption options. The practical involved transforming messages and identifying the weakness of a cipher with a very small keyspace.

| Lab stage shown in the exercise | Concept practised |
| --- | --- |
| The Shared Key | Using a common shift value for encryption and decryption |
| Hidden Password | Interpreting a message transformed by the educational cipher |
| Guess the Key | Recognizing how the limited shift space affects security |
| Spot the Weakness | Understanding why the cipher is unsuitable for real-world protection |

I also used the tool for the room's separate encryption and decryption questions. The screenshots show correct responses for both questions, including a successful shift-13 transformation. The exact challenge responses are not included in this report.

```mermaid
flowchart TD
    A[Read the exercise] --> B[Identify the operation]
    B --> C[Select shift key]
    C --> D[Use the cipher tool]
    D --> E[Review the resulting message]
    E --> F[Validate in the lab]
```

### Practical result

![Secret Message Rescue mission completed; flag redacted](screenshots/05-caesar-lab-completion.png)

The interactive mission reached 100% and displayed its completion screen. This is the evidence of my practical work in the room.

### Why Caesar cipher is insecure

The Caesar cipher has only 26 possible shifts, including the identity shift. With 25 nontrivial shifts, the possible keys are extremely limited. It also retains patterns in the original language because each letter is always replaced by the same letter for a given shift.

I learned to distinguish an educational cipher from an algorithm suitable for actual data protection. The Caesar cipher demonstrates the relationship between keys and algorithms, but it should never be used to secure real information.

### Modern symmetric encryption

The room introduced AES (Advanced Encryption Standard) as an example of a modern symmetric algorithm. Symmetric encryption is efficient for large amounts of information, such as files, storage and network traffic.

The main limitation when using symmetric encryption alone is establishing and protecting the shared secret. If a key is exposed, the confidentiality of data protected by that key can be lost.

## Task 3 — Sharing keys safely

### The key distribution problem

A shared symmetric key must be established between the communicating parties. Sending it without protection over an untrusted network would undermine the encryption.

This is where public-key cryptography becomes useful. It allows parties to establish protected communication without exchanging a pre-existing secret in plaintext.

### Asymmetric encryption

Asymmetric encryption uses a pair of mathematically related keys:

- A public key that can be distributed.
- A private key that must remain protected by its owner.

For public-key encryption, a sender encrypts a message with the recipient's authentic public key. The recipient uses the corresponding private key to decrypt it.

![Public and private keys explained through the mailbox analogy](screenshots/06-public-private-key.png)

I understood this through the mailbox analogy: anyone can insert a letter through the slot, but only the owner can unlock the mailbox and retrieve it. The public key is comparable to the accessible slot, while the private key is comparable to the owner's key.

```mermaid
sequenceDiagram
    participant A as Sender
    participant B as Recipient
    B-->>A: Share authenticated public key
    Note over B: Private key stays protected
    A->>A: Encrypt using recipient public key
    A->>B: Send ciphertext
    B->>B: Decrypt using recipient private key
```

The public key must belong to the intended recipient. Without authenticating it, a sender cannot assume that a key received from an untrusted source is legitimate.

### Symmetric vs. asymmetric cryptography

| Feature | Symmetric encryption | Asymmetric encryption |
| --- | --- | --- |
| Keys | One shared secret | Public and private key pair |
| Key distribution | Requires a secure way to establish a secret | Public key can be distributed, but must be authenticated |
| Performance | Efficient for bulk data | Typically more computationally expensive |
| Typical use | File and traffic encryption | Protected key establishment and other public-key operations |
| Example | AES | RSA encryption |

Digital signatures and key agreement are related public-key operations, but they are not the same thing as public-key encryption.

### HTTPS and hybrid cryptography

The room explained why real systems combine symmetric and asymmetric techniques instead of relying on only one approach.

In modern HTTPS, TLS protects HTTP communication between the browser and server. A typical certificate-based TLS 1.3 connection uses authenticated public-key mechanisms and ephemeral key agreement to establish shared secrets. Symmetric traffic keys are then derived and used with authenticated encryption for the application data.

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as HTTPS server
    C->>S: ClientHello and key share
    S->>C: ServerHello and key share
    Note over C,S: Derive handshake keys
    S->>C: Certificate and authentication proof
    C->>C: Validate certificate and server identity
    Note over C,S: Finish handshake and derive traffic keys
    C->>S: Protected HTTP request
    S->>C: Protected HTTP response
```

This is a conceptual illustration of a typical modern handshake, not a captured packet trace from the lab. Some TLS connections use different authentication or resumption mechanisms.

### Digital certificates and Certificate Authorities

A digital certificate binds a public key to an identity, such as a website's domain. A Certificate Authority (CA) can sign a certificate so clients can validate it through a trusted certificate chain.

The room introduced the browser certificate viewer and the information available inside a certificate.

![Historical certificate example provided in the room](screenshots/07-certificate-example.png)

| Field | What it represents |
| --- | --- |
| Subject and subject alternative names | Identity and domain names covered by the certificate |
| Issuer | Authority that issued the certificate |
| Validity period | Dates during which the certificate is valid |
| Public key | Key associated with the certificate subject |
| Fingerprint | Digest used to identify a certificate or public key |

The screenshot is an instructional example, not a current certificate inspection performed by me. Its displayed validity dates are historical.

A browser normally validates the certificate chain, hostname, validity period and relevant security requirements; revocation handling depends on the client and configuration. An HTTPS connection does not automatically mean that the website's content or operator is trustworthy.

## Task 4 — Conclusion

This room connected the previous CIA Triad, data representation, data encoding and HTTP topics with the basic methods used to protect information.

I learned that keeping keys secure matters even if a cryptographic algorithm is strong. Public-key mechanisms help establish trust and keys, while symmetric encryption efficiently protects large amounts of data.

Cryptography also has to work alongside strong authentication, secure key storage, regular updates, user awareness and incident response.

## Additional technical notes

These are reference concepts connected to the room, not additional labs I completed.

### Encoding vs. encryption vs. hashing

| Operation | Purpose | Reversible? | Secret key required? |
| --- | --- | --- | --- |
| Encoding | Change the representation of data | Yes, with the matching decoding method | No |
| Encryption | Protect confidentiality | Yes, with the appropriate key | Yes for decryption of protected data |
| Cryptographic hashing | Produce a fixed-length digest | Not designed to be reversible | No for ordinary hashing |

A hash alone cannot authenticate a message against an attacker who can replace both the message and the hash. An authenticated mechanism such as an HMAC or a digital signature is required for that purpose.

### Key management and secure implementation

| Practice | Reason |
| --- | --- |
| Use established cryptographic libraries | Avoid weaknesses from custom cryptographic implementations |
| Protect secret and private keys | Prevent unauthorized use of the keys |
| Use secure random generation | Avoid predictable keys and other random values |
| Use authenticated encryption | Protect confidentiality and detect tampering |
| Maintain recovery and rotation procedures | Reduce the impact of key loss or exposure |

## Learning outcomes

- Understand the relationship between cryptography and the CIA Triad.
- Identify plaintext, ciphertext, algorithms and cryptographic keys.
- Apply a Caesar cipher in an educational browser lab.
- Recognize the weakness of a small keyspace.
- Explain symmetric and asymmetric encryption and their trade-offs.
- Understand the role of certificates and key establishment in HTTPS.
- Distinguish encoding from encryption and hashing.

## Reflection

The main takeaway for me is that encryption does not depend on keeping the algorithm hidden. It depends on the strength of the algorithm, how its keys are managed and how it is implemented. I also understand why encrypting network traffic and authenticating the other party are separate but related requirements.

This was a guided TryHackMe room. My practical work was performed using the provided interactive cipher tool. I have not implemented AES, RSA or TLS, performed a live certificate audit or captured a TLS handshake as part of this exercise.

## Evidence and references

- Platform: [TryHackMe — Pre Security](https://tryhackme.com/path/outline/presecurity)
- Room: Cryptography Concepts, Attacks and Defenses.
- Selected screenshots are from the room and my interactive exercise. TryHackMe illustrations are credited to TryHackMe.
- The completion flag is redacted, and direct challenge responses are omitted.

---

[← Attacks and Defenses](../readme.md) · [Pre Security overview](../../readme.md)
