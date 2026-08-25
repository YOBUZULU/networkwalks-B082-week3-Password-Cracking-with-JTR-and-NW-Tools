# Week 3 – Password Cracking Lab

This repository contains the completed Week 3 password-cracking project modules. Both tasks target password-protected PDF files and demonstrate how a weak password can be recovered from a cryptographic hash using a dictionary attack.

## Project Modules

| Module | Tool(s) Used | Platform | Report |
|---|---|---|---|
| **W3-PM1** | John the Ripper (`john.exe`, jumbo build) via the **Johnny** GUI, with `pdf2john` hash extraction | Windows 10 / 64-bit | [W3-PM1-JohnTheRipper-Johnny](./W3-PM1-JohnTheRipper-Johnny/README.md) |
| **W3-PM2** | **Networkwalks Hash Calculator** + **Networkwalks Password Cracker** (browser-based) | Any OS (run in a web browser) | [W3-PM2-Networkwalks](./W3-PM2-Networkwalks/README.md) |

## Summary of Results

| Target File | Extracted Hash Format | Recovered Password | Encryption |
|---|---|---|---|
| `My Locked PDF1.pdf` | `$pdf$4*4*128*-1060*...` | `password1` | PDF R4 / V4, 128-bit |
| `My Locked PDF2.pdf` | `$pdf$4*4*128*-1028*...` | `password1` | PDF R4 / V4, 128-bit |
| `My Locked PDF3.pdf` | `$pdf$4*4*128*-1028*...` | `1qaz2wsx` | PDF R4 / V4, 128-bit |

> The assignment only required cracking **My Locked PDF1.pdf**; PDF2 and PDF3 were completed for additional practice.

## How the Attack Works

1. **Extract the hash** — A PDF does not store the plaintext password; it stores a hash derived from it. A `pdf2john`-compatible extractor reads the encrypted PDF and converts the hash into a text format that John the Ripper / Hashcat can understand (`$pdf$...`).
2. **Run a dictionary attack** — The cracker hashes every word in a wordlist and compares each result to the target hash. A match reveals the original password.
3. **Verify** — The recovered password is used to open the PDF, confirming success.

## Key Takeaway

Both passwords (`password1` and `1qaz2wsx`) appear in common wordlists and were cracked in seconds. This demonstrates why short, dictionary-based, keyboard-pattern passwords offer no real protection — strong passwords should be long, unique, and randomly generated.

## Repository Structure

```
W3-Password-Cracking/
├── README.md
├── W3-PM1-JohnTheRipper-Johnny/
│   ├── README.md
│   ├── My-Locked-PDF1-hash.pdf
│   ├── My-Locked-PDF2-hash.pdf
│   ├── My-Locked-PDF3-hash.pdf
│   └── screenshots/
└── W3-PM2-Networkwalks/
    ├── README.md
    ├── My-Locked-PDF1-hash.pdf
    ├── My-Locked-PDF2-hash.pdf
    ├── My-Locked-PDF3-hash.pdf
    └── screenshots/
```

## Disclaimer

This lab was performed on files provided for authorized security training. Only crack passwords on systems and files you own or have explicit written permission to test.
