# CS 405 Secure Coding Portfolio – PROSPER ASHANGA

Southern New Hampshire University · CS 405: Secure Coding · December 2026

This repository collects my work from CS 405. The course covered writing secure C++ code, building a security policy for the fictional company Green Pace, and using external testing methods to find vulnerabilities.

## Contents

| Folder | What's inside |
|---|---|
| [`Project-One`](Project-One) | **Green Pace Security Policy.** It covers ten core security principles and ten C/C++ coding standards. Each standard has compliant and noncompliant examples, an SEI CERT risk assessment and automated detection tools. The policy also includes a DevSecOps automation strategy, encryption policies (at rest, in flight, in use) and Triple-A policies. |
| [`Project-Two`](Project-Two) | **Security Policy Presentation.** It contains the slide deck and the narration script. The narrated video is on YouTube: **https://youtu.be/9piP5huAC4o** |
| [`Code`](Code) | **Coding activities**, each as a ZIP file with source code. The ZIPs are listed below. |
| [`Journal`](Journal) | **Portfolio reflection journal** (Word document). |

### Coding activities

| ZIP | Topic |
|---|---|
| `NumericOverflows` | Detecting and preventing integer overflow and underflow |
| `SQLInjection` | Detecting SQL injection and using parameterized queries |
| `BufferOverflow` | Preventing buffer overflows with bounds-checked input |
| `Exceptions` | Custom and standard exception handling, ordered from most to least specific |
| `UnitTesting` | Google Test suite (15 tests, including negative tests) for a `std::vector` collection |
| `Encryption` | XOR encryption and decryption with file input and output |
| `Static Code Analysis` | Cppcheck and Visual Studio code analysis results with a written summary |

## What I learned

- Security works best when it's built in from the start, through a coding standard, compiler warnings and automated tests, not added at the end.
- Rank vulnerabilities by risk (severity, likelihood and remediation cost) and by attack surface, and fix the most exposed ones first.
- Zero trust and least privilege limit how far one compromised component can spread.
- No single tool catches everything. Static analysis, unit tests, dynamic testing and code review each find different problems.

*AI use: I used Claude (Anthropic) to help draft and check this work, and I reviewed it.*
