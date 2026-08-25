# W3-PM2 — Cracking a Protected PDF with Networkwalks Hash Calculator & Password Cracker

## Objective

Recover the password of the attached password-protected PDF file(s) using the **Networkwalks Hash Calculator** and **Networkwalks Password Cracker** web tools, which run entirely in a web browser on Windows (or any operating system).

## Tools & Environment

| Item | Detail |
|---|---|
| Operating System | Windows (works on any OS with a browser) |
| Hash extraction | Networkwalks **Hash Calculator** (`https://networkwalks.com/hash-calculator/`) |
| Cracking tool | Networkwalks **Password Cracker** (`https://networkwalks.com/password-cracker/`) |
| Attack type | Dictionary attack |
| Target files | `My Locked PDF1.pdf`, `My Locked PDF2.pdf`, `My Locked PDF3.pdf` |

## Background

The Networkwalks Hash Calculator generates MD5, SHA-1, SHA-256, SHA-384 and SHA-512 hashes from text or files, and can also extract a crackable hash directly from a password-protected PDF using a `pdf2john`-compatible parser. All processing happens **locally in the browser** — no file is uploaded.

The companion **Password Cracker** tool accepts the extracted PDF hash and runs a dictionary attack against it, displaying the plaintext password once a match is found.

## Step-by-Step Procedure

### 1. Open the Networkwalks Hash Calculator

The Hash Calculator provides three tabs: **Text**, **File**, and **PDF**. The **PDF** tab is used to extract a crackable hash from a protected PDF.

![Hash Calculator home page](screenshots/01-hash-calculator-home-text-tab.png)

### 2. Extract the hash from My Locked PDF1.pdf

The PDF was selected under the **PDF** tab. The tool confirmed the file is encrypted and displayed the extracted hash in `$pdf$...` (pdf2john / hashcat compatible) format, along with its metadata: **Revision R4, Version V4, Key length 128 bit**.

**Hash for My Locked PDF1.pdf:**

```
$pdf$4*4*128*-1060*1*16*55d1a5c14175da449753199e44971d32*32*777fd021a7f3c5ae598c0c6495c7f76e00000000000000000000000000000000*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
```

![PDF1 hash extracted in Networkwalks](screenshots/02-pdf1-hash-extracted-networkwalks.png)

### 3. Run the Password Cracker

The extracted hash was pasted into the Networkwalks **Password Cracker**, which ran a dictionary attack. After trying 91 of 100 candidate passwords at ~8 passwords/second, a match was found.

| Target | Recovered Password |
|---|---|
| `My Locked PDF1.pdf` | **`password1`** |

![PDF1 password cracked](screenshots/03-pdf1-password-cracked-password1.png)

### 4. Verify by opening the PDF

The recovered password unlocked the PDF, which displayed **"Congratulations! You have captured your 1st flag."**

![PDF1 unlocked](screenshots/04-pdf1-unlocked-congratulations.png)

---

## Additional Practice — PDF2 & PDF3

The same two-tool workflow was repeated on two extra protected PDFs.

### My Locked PDF2.pdf

- **Hash (revision -1028):**

```
$pdf$4*4*128*-1028*1*16*0853f2cde0ef15b1c0f93ed229d3b1ad*32*8f13ce5aa39ad974364d36a057da76790021446990b9e4114071a4d9104984c1*32*ceecdac74b19b5a62688d3b3524e1374c955cbb9cc3c45316494d9446ef81af1
```

- Hash extracted in the Hash Calculator (R4 / V4 / 128-bit):

![PDF2 hash extracted](screenshots/05-pdf2-hash-extracted-networkwalks.png)

- Password Cracker found **`password1`** on the same wordlist entry (91/100):

![PDF2 password cracked](screenshots/06-pdf2-password-cracked-password1.png)

- PDF successfully unlocked:

![PDF2 unlocked](screenshots/07-pdf2-unlocked.png)

### My Locked PDF3.pdf

- **Hash (revision -1028):**

```
$pdf$4*4*128*-1028*1*16*34eb542eff4e1b0b32d25ce15a9a7281*32*b77872bfc9a24fb2f845066283a8fc1b0021446990b9e4114071a4d9104984c1*32*e7572256e4b552cd57988f5134214b91920d94d7a6bf550ea94a2995c7f2ab02
```

- Hash extracted in the Hash Calculator:

![PDF3 hash extracted](screenshots/08-pdf3-hash-extracted-networkwalks.png)

- Password Cracker found **`1qaz2wsx`** after trying 35 of 100 candidates — a common keyboard-pattern password:

![PDF3 password cracked](screenshots/09-pdf3-password-cracked-1qaz2wsx.png)

- PDF successfully unlocked, confirming the flag:

![PDF3 unlocked](screenshots/10-pdf3-unlocked-congratulations.png)

## Results Table

| File | Hash Revision | Format | Password | Tried / Total | Status |
|---|---|---|---|---|---|
| `My Locked PDF1.pdf` | R4 / -1060 | PDF 128-bit | `password1` | 91 / 100 | ✅ Cracked |
| `My Locked PDF2.pdf` | R4 / -1028 | PDF 128-bit | `password1` | 91 / 100 | ✅ Cracked |
| `My Locked PDF3.pdf` | R4 / -1028 | PDF 128-bit | `1qaz2wsx` | 35 / 100 | ✅ Cracked |

## Conclusion

This lab demonstrated an entirely browser-based password-cracking workflow: extracting the PDF hash locally with the Networkwalks Hash Calculator and then running a dictionary attack with the Networkwalks Password Cracker. The fact that both `password1` and the keyboard pattern `1qaz2wsx` were cracked within seconds reinforces why such passwords are unsuitable for protecting confidential documents — strong, unique, randomly generated passwords are essential.
