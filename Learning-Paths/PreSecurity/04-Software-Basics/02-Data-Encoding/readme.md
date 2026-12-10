# Data Encoding

**TryHackMe | Pre Security | Module 04 — Software Basics**

## Overview

This room builds on Data Representation by examining how characters, punctuation, non-Latin scripts and emoji are represented as numeric values and stored as bytes. The practical exercises involve an ASCII Character Encoder and a Unicode Character Encoder in the browser.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | Software Basics |
| Room | Data Encoding |
| Difficulty | Beginner |
| Environment | Browser-based interactive tools |
| Tools | ASCII Character Encoder, Unicode Character Encoder |
| Status | Tasks 1–3 completed; final acknowledgement not shown (88% in supplied evidence) |

## Learning Objectives

- Understand the difference between representation and encoding.
- Interpret ASCII printable and control characters.
- Explain why Unicode is needed and distinguish code points from encoded bytes.
- Compare UTF-8, UTF-16 and UTF-32.
- Recognise encoding mismatches and their relevance to security analysis.

## Task 1 — Introduction

Data representation describes how information is expressed using numeric values and bits. Character encoding specifies how text is converted to and from numeric byte sequences. The reader must use the appropriate encoding to interpret stored text correctly.

```mermaid
flowchart LR
    A[Text] --> B[Character code points]
    B --> C[Encoding]
    C --> D[Stored bytes]
    D --> E[Decoding]
    E --> F[Text]
```

An incorrect decoder can produce garbled text (mojibake). An analyst needs to distinguish the original bytes from the way a tool displays them.

## Task 2 — ASCII

ASCII (American Standard Code for Information Interchange) uses seven bits, defining 128 values from 0 to 127. ASCII data is commonly stored in eight-bit bytes, with the highest bit set to zero.

| Character | Decimal | Hex | Binary (8-bit) |
|---|---:|---|---|
| `A` | 65 | `41` | `01000001` |
| `B` | 66 | `42` | `01000010` |
| `a` | 97 | `61` | `01100001` |
| `0` | 48 | `30` | `00110000` |
| Space | 32 | `20` | `00100000` |
| LF (line feed) | 10 | `0A` | `00001010` |
| CR (carriage return) | 13 | `0D` | `00001101` |
| DEL (delete) | 127 | `7F` | `01111111` |

Values 0–31 and 127 are control characters, rather than ordinary printable symbols. The digit character `0` is not the numeric value zero; its ASCII code is 48.

### Worked example — text to bytes

The independent example `Lab` followed by a line feed is represented as:

| Text | `L` | `a` | `b` | LF |
|---|---|---|---|---|
| Decimal | 76 | 97 | 98 | 10 |
| Hex | `4C` | `61` | `62` | `0A` |
| Binary | `01001100` | `01100001` | `01100010` | `00001010` |

### Practical — printable characters

The ASCII encoder displays the same character in decimal, hexadecimal, octal and binary. The captured example is the number sign, demonstrating how the numeric bases relate to one character.

![ASCII printable character encoder](./screenshots/01-ascii-printable-character.png)

### Practical — control characters

The second capture shows a non-printable control character (BEL). The question-mark placeholder in the interface is a visual representation, not the actual encoded character. The numeric fields and ASCII name identify the value.

![ASCII control character encoder](./screenshots/02-ascii-control-character.png)

### Limitations of ASCII

ASCII cannot represent most non-English letters. Regional eight-bit character encodings expanded the available character repertoire, but did not all assign the same meaning to bytes above 127.

| Encoding | Purpose |
|---|---|
| ISO-8859-1 (Latin-1) | Many Western European languages |
| ISO-8859-2 (Latin-2) | Many Central and Eastern European languages |
| Windows-1252 | A legacy Windows encoding for Western European text |

Using different encodings to save and open a file can change the displayed characters. Unicode addresses the need for a shared character repertoire.

## Task 3 — Unicode

Unicode assigns code points to characters across writing systems, symbols and emoji. A code point is an abstract numeric identifier, commonly written as `U+` followed by hexadecimal digits. UTF encodings specify how those code points are stored as code units and bytes.

| Character | Unicode code point | Description |
|---|---|---|
| A | `U+0041` | Latin capital A |
| é | `U+00E9` | Latin small e with acute |
| த | `U+0BA4` | Tamil letter TA |
| 🚀 | `U+1F680` | Rocket emoji |

### UTF-8, UTF-16 and UTF-32

| Encoding | Size per Unicode scalar value | Important characteristic |
|---|---|---|
| UTF-8 | 1–4 bytes | ASCII-compatible; variable length |
| UTF-16 | 2 or 4 bytes | One or two 16-bit code units |
| UTF-32 | 4 bytes | Fixed-size code unit |

These sizes exclude optional byte-order marks. A visible character can consist of multiple code points, so a displayed emoji or letter does not always have a fixed byte length.

### Worked example — compare actual encoded bytes

The table uses big-endian UTF-16 and UTF-32, without a byte-order mark, to make byte order explicit.

| Character | UTF-8 bytes | UTF-16BE bytes | UTF-32BE bytes |
|---|---|---|---|
| A | `41` | `00 41` | `00 00 00 41` |
| é | `C3 A9` | `00 E9` | `00 00 00 E9` |
| த | `E0 AE A4` | `0B A4` | `00 00 0B A4` |
| 🚀 | `F0 9F 9A 80` | `D8 3D DE 80` | `00 01 F6 80` |

### UTF-8 byte structure

| Code point range | Byte pattern |
|---|---|
| `U+0000–U+007F` | `0xxxxxxx` |
| `U+0080–U+07FF` | `110xxxxx 10xxxxxx` |
| `U+0800–U+FFFF` (excluding surrogates) | `1110xxxx 10xxxxxx 10xxxxxx` |
| `U+10000–U+10FFFF` | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

The prefix bits identify the sequence length and continuation bytes. UTF-16 uses a surrogate pair for supplementary code points, such as many emoji. Neither half of a surrogate pair is a valid Unicode scalar value by itself.

### Practical — Unicode Character Encoder

The captured interface displays an emoji together with UTF-8 bytes, UTF-16 code units, UTF-32, decimal and binary representations. It demonstrates that the same code point has different byte layouts depending on the encoding. The padded hexadecimal and binary values in the interface represent the code point, not necessarily its UTF-8 bytes.

![Unicode character encoder](./screenshots/03-unicode-character-encoder.png)

## Task 4 — Conclusion

The room connects numeric representation to text interpretation. ASCII covers a small character set, while Unicode supports a much wider repertoire. UTF-8, UTF-16 and UTF-32 encode the same Unicode scalar values using different storage formats.

## Commands and Output — Supplementary Practice

The original room uses graphical browser tools, not a terminal. The following Python examples are supplementary, independently tested while preparing these notes; they are not claimed as commands executed during the room. Run each snippet in Python 3.

### ASCII encoding and decoding

```python
text = "Lab\n"
raw = text.encode("ascii")
print(raw.hex(" "))
print([ord(c) for c in text])
print(bytes.fromhex("4c 61 62 0a").decode("ascii"), end="")
```

Output:

```text
4c 61 62 0a
[76, 97, 98, 10]
Lab
```

### Compare Unicode encodings

```python
for ch in ["A", "é", "த", "🚀"]:
    print(f"U+{ord(ch):04X}", ch.encode("utf-8").hex(" "),
          ch.encode("utf-16-be").hex(" "),
          ch.encode("utf-32-be").hex(" "))
```

Output:

```text
U+0041 41 00 41 00 00 00 41
U+00E9 c3 a9 00 e9 00 00 00 e9
U+0BA4 e0 ae a4 0b a4 00 00 0b a4
U+1F680 f0 9f 9a 80 d8 3d de 80 00 01 f6 80
```

### Reproduce and correct an encoding mismatch

```python
raw = "café".encode("utf-8")
print(raw.hex(" "))
print(raw.decode("latin-1"))
print(raw.decode("utf-8"))
```

Output:

```text
63 61 66 c3 a9
cafÃ©
café
```

The final example deliberately decodes UTF-8 as Latin-1 to demonstrate mojibake. Decoding the original bytes with UTF-8 restores the intended text. This example uses harmless local text only.

## Cybersecurity Relevance

| Area | Why encoding matters |
|---|---|
| Network analysis | A packet viewer may display raw bytes as hex or decoded text; verify the encoding before interpreting content. |
| Digital forensics | Preserve original file bytes and determine their encoding before extracting text. |
| Log analysis | Recognise control characters, line endings and garbled text to avoid misreading records. |
| Application security | Use consistent decoding and validation across application components. |
| Phishing detection | Visually similar characters from different writing systems can make names misleading; inspect code points and verify trusted domains independently. |

## Troubleshooting and Observations

- The supplied screenshots show an opened ASCII lookup hint, but do not establish any failed answer or specific error. No failed lab attempt is claimed.
- Code points are not necessarily the same as encoded bytes; compare the selected encoding and its byte order.
- The ASCII encoder uses a placeholder for a non-printable value. Inspect its name and numeric fields instead of treating the placeholder as the encoded character.

## Key Takeaway

Text is not stored as the shapes seen on a screen. It is represented by numeric character identifiers and encoded byte sequences. Correct interpretation of those bytes is essential before drawing conclusions from files, logs or network traffic.

## References

- [TryHackMe — Data Encoding](https://tryhackme.com/room/dataencoding)
- [Unicode Consortium](https://www.unicode.org/)
- [Python Unicode HOWTO](https://docs.python.org/3/howto/unicode.html)

---

[Return to Software Basics](../readme.md)
