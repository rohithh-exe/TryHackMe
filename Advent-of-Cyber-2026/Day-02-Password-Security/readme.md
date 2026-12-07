# Day 02 — Password Security

**TryHackMe / Advent of Cyber 2026 / Key Under the Mat**

| Domain | Difficulty | Environment | Status |
| --- | --- | --- | --- |
| Authentication and access security | Beginner | Browser-based interactive lab (PassSec) | Completed |

## Overview

This exercise explored how predictable passwords and credential reuse can lead to unauthorized account access. The focus was on recognizing password weaknesses, understanding common password attacks, and applying stronger authentication practices.

## Password attack techniques

| Technique | How it works | Weakness exploited |
| --- | --- | --- |
| Brute force | Systematically tests possible character combinations | Short passwords and a limited search space |
| Dictionary attack | Tests likely passwords from prepared wordlists | Common words, phrases and predictable substitutions |
| Credential stuffing | Attempts to reuse exposed username-password pairs on other services | Password reuse across accounts |

## Password security principles

- **Length:** Longer passwords generally increase the search space.
- **Unpredictability:** Randomly selected, unrelated words or generated characters are harder to guess than familiar patterns.
- **Uniqueness:** Use a different password for each account to limit the impact of credential exposure.
- **Secure storage:** Use a password manager instead of storing credentials in unprotected notes or text files.

Predictable character substitutions alone are not a reliable substitute for length and randomness.

## Practical exercise — PassSec

Completed three interactive mini-challenges in a guided, browser-based training environment.

| Activity | Security focus | Result |
| --- | --- | --- |
| The Break-In | Recognizing weaknesses in password-based authentication | Completed |
| The Stalker's Notebook | Understanding the risk of personal information in passwords | Completed |
| The Spare Key | Exploring additional authentication protection | Completed |

### Attack and defense model

```mermaid
flowchart LR
    A[Weak or exposed password] --> B[Credential attack]
    B --> C[Account access attempt]
    D[Long, random passwords] -. reduce guessing risk .-> B
    E[Unique passwords] -. limit reuse risk .-> B
    F[Multi-factor authentication] -. adds verification .-> C
```

## Password managers and multi-factor authentication

A password manager helps generate and store unique credentials, reducing the need to memorize or reuse passwords.

Multi-factor authentication (MFA) adds another layer of verification by combining factors from different categories:

| Factor | Examples |
| --- | --- |
| Something you know | Password or PIN |
| Something you have | Authenticator app or hardware security key |
| Something you are | Fingerprint or facial recognition |

MFA reduces the likelihood that a stolen password alone will provide account access.

## Defensive applications

The concepts from this exercise are applicable to identity and access management, account takeover prevention, security awareness training and organizational authentication policies.

Recommended controls include unique, randomly generated passwords, secure credential storage and MFA on sensitive accounts.

## Key takeaways

Password strength depends on more than character complexity. Length, randomness and uniqueness address different weaknesses, while password managers and MFA reduce the risks associated with compromised credentials.

This report records a completed guided learning exercise. Challenge answers, flags and restricted walkthrough details are intentionally excluded.

[Official event](https://tryhackme.com/adventofcyber26) · [Back to Advent of Cyber](../README.md)
