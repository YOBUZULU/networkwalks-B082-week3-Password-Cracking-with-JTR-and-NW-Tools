# W3-PM1 — Cracking a Protected PDF with John the Ripper & Johnny

## Objective

Recover the password of the attached password-protected PDF file(s) using **John the Ripper (JTR)** through the **Johnny** graphical interface on a Windows PC.

## Tools & Environment

| Item | Detail |
|---|---|
| Operating System | Windows (64-bit) |
| Cracking engine | John the Ripper **1.9.0-jumbo-1** OMP (cygwin 64-bit x86_64 AVX2 AC) |
| Executable | `john.exe` |
| GUI frontend | **Johnny** |
| Hash extraction | `pdf2john` (via OnlineHashCrack PDF Hash Extractor) |
| Target files | `My Locked PDF1.pdf`, `My Locked PDF2.pdf`, `My Locked PDF3.pdf` |

## Background

John the Ripper (JTR) is a popular offline password-cracking tool used by security professionals to audit password strength. It supports many hash types, including the password hashes used by PDF, ZIP, and Office documents. **Johnny** is the graphical frontend for JTR; it provides a point-and-click interface so the same cracking operations can be performed without typing long command-line instructions.

Because JTR cannot read a PDF directly, the PDF's password hash must first be extracted into a text file using `pdf2john`. The hash file is then loaded into Johnny, which runs a dictionary attack against it.

## Step-by-Step Procedure

### 1. Configure Johnny to use the John the Ripper executable

Before running an attack, Johnny must be pointed at the JTR engine. The path to `john.exe` was set in **Settings → John the Ripper executable**. Johnny detected the jumbo build successfully.

![Johnny settings showing path to john.exe](screenshots/01-johnny-settings-john-executable-path.png)

### 2. Extract the PDF hash

The target PDF was uploaded to the `pdf2john`-based PDF Hash Extractor. The tool returned a crackable hash in `$pdf$...` format, which was copied into a text file (e.g. `My-Locked-PDF1-hash.txt`).

**Hash for My Locked PDF1.pdf:**

```
$pdf$4*4*128*-1060*1*16*55d1a5c14175da449753199e44971d32*32*777fd021a7f3c5ae598c0c6495c7f76e00000000000000000000000000000000*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
```

![PDF1 hash extracted](screenshots/02-pdf1-hash-extracted-onlinehashcrack.png)

### 3. Load the hash into Johnny and run the attack

The hash file was opened in Johnny via **Open password file**. Johnny automatically identified the hash type as **PDF** and began a dictionary attack.

### 4. Password cracked

Johnny reported **100% (1/1: 1 cracked, 0 left) [format=PDF]** and displayed the recovered password.

| Target | Recovered Password |
|---|---|
| `My Locked PDF1.pdf` | **`password1`** |

![Johnny shows cracked password for PDF1](screenshots/03-pdf1-johnny-cracked-password1.png)

### 5. Verify by opening the PDF

The recovered password was entered into the PDF reader. The file opened and displayed the confirmation message **"Congratulations! You have captured your 1st flag."**

![PDF1 unlocked](screenshots/04-pdf1-unlocked-congratulations.png)

---

## Additional Practice — PDF2 & PDF3

The same procedure was repeated on two extra protected PDFs for further practice.

### My Locked PDF2.pdf

- **Hash (revision -1028):**

```
$pdf$4*4*128*-1028*1*16*0853f2cde0ef15b1c0f93ed229d3b1ad*32*8f13ce5aa39ad974364d36a057da76790021446990b9e4114071a4d9104984c1*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
```

- Hash extraction:

![PDF2 hash extracted](screenshots/05-pdf2-hash-extracted-onlinehashcrack.png)

- Hash saved to a text file for loading into Johnny:

![PDF2 hash in Notepad](screenshots/06-pdf2-hash-saved-notepad.png)

- Cracked in Johnny → password **`password1`**:

![PDF2 cracked in Johnny](screenshots/07-pdf2-johnny-cracked-password1.png)

- PDF successfully unlocked:

![PDF2 unlocked](screenshots/08-pdf2-unlocked.png)

### My Locked PDF3.pdf

- **Hash (revision -1028):**

```
$pdf$4*4*128*-1028*1*16*34eb542eff4e1b0b32d25ce15a9a7281*32*b77872bfc9a24fb2f845066283a8fc1b0021446990b9e4114071a4d9104984c1*32*e7572256e4b552cd57988f5134214b91920d94d7a6bf550ea94a2995c7f2ab02
```

- Hash extraction:

![PDF3 hash extracted](screenshots/09-pdf3-hash-extracted-onlinehashcrack.png)

- The hash was loaded into Johnny and cracked; the PDF opened to the confirmation flag:

![PDF3 unlocked](screenshots/10-pdf3-unlocked-congratulations.png)

## Results Table

| File | Hash Revision | Format | Password | Status |
|---|---|---|---|---|
| `My Locked PDF1.pdf` | R4 / -1060 | PDF 128-bit | `password1` | ✅ Cracked |
| `My Locked PDF2.pdf` | R4 / -1028 | PDF 128-bit | `password1` | ✅ Cracked |
| `My Locked PDF3.pdf` | R4 / -1028 | PDF 128-bit | cracked (see screenshots) | ✅ Cracked |

## Conclusion

The lab demonstrated the complete password-cracking workflow — extracting a hash with `pdf2john`, loading it into the Johnny GUI, running a dictionary attack with John the Ripper, and verifying the recovered password by unlocking the PDF. The passwords were recovered almost instantly because they are common dictionary words, underscoring the importance of using long, unique, non-dictionary passwords to protect sensitive documents.
