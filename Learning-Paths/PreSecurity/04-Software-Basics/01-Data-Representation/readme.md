# Data Representation

**TryHackMe | Pre Security | Module 04 — Software Basics**

## Overview

This room introduces how digital systems represent numbers and RGB colours using bits, bytes and positional number systems. The interactive exercises use a colour decoder and a number-base converter to connect the mathematical concepts with practical examples.

## Lab Information

| Attribute | Details |
|---|---|
| Platform | TryHackMe |
| Learning path | Pre Security |
| Module | Software Basics |
| Room | Data Representation |
| Difficulty | Beginner |
| Environment | Browser-based interactive tools |
| Tools | Color Decoder, Base Converter |
| Status | Practical activities documented; final room completion not shown |

## Learning Objectives

- Understand bits, bytes and positional number systems.
- Represent colours using RGB and hexadecimal notation.
- Convert between decimal, binary, hexadecimal and octal.
- Recognise how hexadecimal is used in packet analysis and file inspection.

## Task 1 — Introduction

Digital computers encode information using binary digits. Physical implementations can use distinct voltage ranges, magnetic states or optical signals. The meaning of a bit pattern depends on how the software interprets it.

| Unit | Size | Possible bit patterns |
|---|---:|---:|
| Bit | 1 bit | 2 |
| Nibble | 4 bits | 16 |
| Byte (octet) | 8 bits | 256 |
| 24-bit RGB value | 3 bytes | 16,777,216 |

For an unsigned value containing `n` bits, there are `2^n` possible patterns, representing integers from `0` to `2^n - 1`.

## Task 2 — Representing Colors

### Additive RGB colour model

RGB uses red, green and blue light intensities. With one bit per channel, each channel can be on or off, giving eight combinations.

| RGB bits | Colour |
|---|---|
| `000` | Black |
| `001` | Blue |
| `010` | Green |
| `011` | Cyan |
| `100` | Red |
| `101` | Magenta |
| `110` | Yellow |
| `111` | White |

### 24-bit colour

In standard 8-bit-per-channel RGB, each channel has 256 possible intensity values (0–255).

```text
Red             Green           Blue
8 bits          8 bits          8 bits
1 byte          1 byte          1 byte
```

Total colour combinations:

`256 × 256 × 256 = 2^24 = 16,777,216`

A six-digit hexadecimal RGB value is written as `#RRGGBB`. Each pair of hexadecimal digits represents one byte.

```mermaid
flowchart TD
    A[24-bit RGB colour] --> R[Red - 8 bits]
    A --> G[Green - 8 bits]
    A --> B[Blue - 8 bits]
    R --> RH[2 hex digits]
    G --> GH[2 hex digits]
    B --> BH[2 hex digits]
```

### Worked example

For revision, consider the independent example `#7B42C8`.

| Channel | Hexadecimal | Binary | Decimal |
|---|---|---|---:|
| Red | `7B` | `01111011` | 123 |
| Green | `42` | `01000010` | 66 |
| Blue | `C8` | `11001000` | 200 |

For red, `7 × 16 + 11 = 123`. The same procedure applies to the other channels. Combining the three values gives RGB `(123, 66, 200)`.

### Practical — Color Decoder

![Color Decoder practical](./screenshots/01-color-decoder.png)

*Figure 1 — Interactive colour decoder showing the hexadecimal input, colour preview, binary channel values and decimal channel values.*

The screenshot records a populated decoder result. The tool separates the six hexadecimal digits into three channels and displays equivalent values in other bases. No terminal commands are necessary.

## Task 3 — Numbers: From Decimal to Hexadecimal

### Positional number systems

| System | Base | Digits |
|---|---:|---|
| Binary | 2 | 0–1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

A digit's contribution is its numeric value multiplied by the base raised to its position, counting from zero on the right.

For example, decimal `374 = 3 × 10² + 7 × 10¹ + 4 × 10⁰`.

### Binary to decimal

Example: `10110110`

| Place value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Bit | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 |

`128 + 32 + 16 + 4 + 2 = 182`

### Decimal to binary

Repeatedly divide by 2 and record the remainders. Read the remainders from bottom to top.

| Division | Quotient | Remainder |
|---|---:|---:|
| 26 ÷ 2 | 13 | 0 |
| 13 ÷ 2 | 6 | 1 |
| 6 ÷ 2 | 3 | 0 |
| 3 ÷ 2 | 1 | 1 |
| 1 ÷ 2 | 0 | 1 |

Decimal `26` is binary `11010` (or `00011010` in an eight-bit field).

### Hexadecimal reference

| Hex | Binary | Decimal | Hex | Binary | Decimal |
|---|---|---:|---|---|---:|
| 0 | 0000 | 0 | 8 | 1000 | 8 |
| 1 | 0001 | 1 | 9 | 1001 | 9 |
| 2 | 0010 | 2 | A | 1010 | 10 |
| 3 | 0011 | 3 | B | 1011 | 11 |
| 4 | 0100 | 4 | C | 1100 | 12 |
| 5 | 0101 | 5 | D | 1101 | 13 |
| 6 | 0110 | 6 | E | 1110 | 14 |
| 7 | 0111 | 7 | F | 1111 | 15 |

One hexadecimal digit represents four bits; two represent one byte.

### Hexadecimal conversions

For `B6`:

- Hex to decimal: `11 × 16 + 6 = 182`.
- Hex to binary: `B` becomes `1011`, and `6` becomes `0110`.
- Binary to hex: group `10110110` into `1011 0110`, giving `B6`.

A useful distinction: `#7B42C8` interpreted as RGB contains three separate channel values, whereas `0x7B42C8` interpreted as an unsigned integer is one numeric value.

### Optional — Octal

Octal uses base 8. Each octal digit corresponds to three binary bits.

Example: `265` in octal:

`2 × 8² + 6 × 8¹ + 5 × 8⁰ = 128 + 48 + 5 = 181`

Binary grouping: `010 110 101`, or `10110101` without the leading zero.

As supplementary cybersecurity context, octal notation is commonly encountered in Unix-style file permissions, such as `0o640`, representing owner read/write, group read and no permissions for others.

### Practical — Base Converter

![Base Converter interface](./screenshots/02-base-converter.png)

*Figure 2 — Base Converter with decimal, binary, octal and hexadecimal input fields.*

The interface provides equivalent representations of a number entered in any supported base. The supplied screenshot shows the interface open with empty fields; it does not establish a particular conversion result. The worked examples above are independent revision examples rather than claimed lab output.

## Task 4 — Conclusion

The same numeric value can be represented in several bases. Binary is useful for understanding individual bits, decimal is convenient for arithmetic, and hexadecimal provides a compact way to read bytes.

## Cybersecurity Relevance

| Area | Application |
|---|---|
| Packet analysis | Interpreting raw bytes, protocol fields and flags in tools such as Wireshark |
| Digital forensics | Reading file signatures and binary artifacts |
| Memory analysis | Interpreting byte values and memory addresses |
| Linux security | Understanding octal permission notation |

For example, the full standard PNG signature is eight bytes:

```text
89 50 4E 47 0D 0A 1A 0A
```

Recognising this signature is a useful preliminary file-format check, but does not prove the entire file is valid. This is supplementary context, not a claim that packet capture or forensic analysis was performed in this room.

## Commands Executed

No terminal commands are shown in the supplied lab evidence. The room uses browser-based tools.

### Supplementary Python practice

These commands can be run separately to reproduce the revision examples. They are not commands claimed to have been executed during the TryHackMe room.

```bash
python -c "n=int('B6',16); print(n, format(n,'08b'), format(n,'o'), format(n,'X'))"
```

Expected output:

```text
182 10110110 266 B6
```

```bash
python -c "s='7B42C8'; v=[int(s[i:i+2],16) for i in (0,2,4)]; print(v); print(' '.join(format(x,'08b') for x in v))"
```

Expected output:

```text
[123, 66, 200]
01111011 01000010 11001000
```

## What Went Wrong

No failed conversions or technical problems are documented in the supplied screenshots. A useful check when working with RGB is to preserve leading zeros so that each channel remains eight bits or two hexadecimal digits.

## Key Takeaway

Understanding bit patterns is more useful than memorising individual conversions. Once I understand place values and bit grouping, hexadecimal output in networking and forensic tools becomes easier to interpret.

## References

- [TryHackMe — Data Representation](https://tryhackme.com/room/datarepresentation)
- [TryHackMe — Software Basics](https://tryhackme.com/module/software-basics)

---

[Return to Software Basics](../readme.md)
