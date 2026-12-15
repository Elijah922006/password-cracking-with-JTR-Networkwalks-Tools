<h1 align="center">🔓 Password Cracking with JTR & NetworkWalks Tools</h1>

<p align="center"><b>Recovering password-protected PDF passwords using dictionary attacks</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-Cybersecurity-red" alt="Cybersecurity">
  <img src="https://img.shields.io/badge/Skill-Password%20Cracking-red" alt="Password Cracking">
  <img src="https://img.shields.io/badge/Tool-John%20the%20Ripper-red" alt="John the Ripper">
</p>

---

## 📌 Project Overview

Password cracking is the process of recovering a password from stored data or a protected file. Security professionals use it to test how strong a password is and to demonstrate why weak passwords are risky.

When a file like a PDF is locked, its password is stored as a **hash**, a scrambled value that represents the password. To recover it, the hash is extracted from the file and run through a cracking tool that tries words from a wordlist (a **dictionary attack**) until it finds a match.

This project covers two modules:

- **PM1:** Cracking password-protected PDFs using **John the Ripper (JTR)** and its GUI, **Johnny**, across three rounds of increasing password complexity.
- **PM2:** Extracting PDF hashes and cracking all three PDF passwords using browser-based hash extraction and NetworkWalks' own free online **Hash Calculator** and **Password Cracker** tools, then unlocking each PDF to capture the flag.

⚠️ **Disclaimer:** All files cracked here were course-provided lab files for education only. These techniques should never be used on a file or account you don't own or don't have explicit permission to test.

---

## 🎯 Objectives

- Extract a crackable `$pdf$` hash from each password-protected PDF
- Run a dictionary attack against each hash using John the Ripper / Johnny
- Run the same dictionary attack across all three rounds using NetworkWalks' browser-based tools
- Recover the original password and capture the flag inside each unlocked PDF
- Understand how password complexity affects how quickly a password is cracked

---

## 🧩 Part 1 (PM1): Cracking with John the Ripper & Johnny

John the Ripper was installed along with its GUI, **Johnny**, which was pointed to `john.exe`. For each locked PDF, the password hash was extracted (`$pdf$...` format), loaded into Johnny as a password file, and attacked using Johnny's built-in wordlist.

![PDF hash extraction result for Part 1](screenshot/PM1-Hash-Extraction-PDF1.jpg)

### Round 1: Simple password

Johnny recovered the password `password1` from the first hash.

![Johnny crack result - password1](screenshot/Cracked-the-password-PDF-1.png)

Capturing this flag confirmed the password was correct.

![Flag captured - round 1](screenshot/Opened-the-PDF1.png)

### Round 2: Common password pattern

The second PDF's hash was cracked to reveal `password1`, a very common password pattern.

![Johnny crack result - password1](screenshot/Cracked-the-password-PDF-2.png)

![Flag captured - round 2](screenshot/Opened-the-PDF2.png)

### Round 3: Keyboard-pattern password

The third PDF's hash was cracked to reveal `1qaz2wsx`, a keyboard-walk pattern that still appears in common wordlists.

![Johnny crack result - 1qaz2wsx](screenshot/Cracked-the-password-PDF-3.png)

![Flag captured - round 3](screenshot/Opened-the-PDF3.png)

---

## 🧩 Part 2 (PM2): Cracking with NetworkWalks' Own Tools

The same three rounds were completed using browser-based PDF hash extraction and NetworkWalks' free online tools instead of locally installed software:

1. Each locked PDF was uploaded to extract its `$pdf$...` hash (via a browser-based PDF hash extractor / NetworkWalks' **Hash Calculator** at [networkwalks.com/hash-calculator](https://networkwalks.com/hash-calculator/)).
2. The extracted hash was pasted into the NetworkWalks **Password Cracker** ([networkwalks.com/password-cracker](https://networkwalks.com/password-cracker/)), which runs a dictionary attack against it using a built-in wordlist — the same approach John the Ripper uses.
3. Each recovered password was used to unlock the corresponding PDF and capture its flag.

![PDF hash extraction result](screenshot/NW-Hash-Extraction-PDF1.jpg)

### Round 1: Simple password

NetworkWalks Password Cracker matched the first PDF hash to `password1` after 91 attempts.

![NetworkWalks Password Cracker result - round 1 password1](screenshot/NW-Round1-Cracked-PDF1.jpg)

Unlocking the first PDF confirmed the flag `nw{networkwalks_flag1_jtr_270521_1}`.

![Flag captured - NW tools round 1](screenshot/NW-Round1-Opened-PDF1.png)

### Round 2: Common password pattern

NetworkWalks Password Cracker matched the second PDF hash to `password1`.

![NetworkWalks Password Cracker result - round 2 password1](screenshot/NW-Round2-Cracked-PDF2.jpg)

Unlocking the second PDF confirmed the flag `nw{networkwalks_flag_260821_1}`.

![Flag captured - NW tools round 2](screenshot/NW-Round2-Opened-PDF2.png)

### Round 3: Keyboard-pattern password

NetworkWalks Password Cracker matched the third PDF hash to the keyboard-walk password `1qaz2wsx` after 35 attempts.

![NetworkWalks Password Cracker result - round 3 1qaz2wsx](screenshot/NW-Round3-Cracked-PDF3.jpg)

Unlocking the third PDF confirmed the flag `nw{networkwalks_persistence_jtr_270521}`.

![Flag captured - NW tools round 3](screenshot/NW-Round3-Opened-PDF3.jpg)

---

## 📊 Summary

| Round | Method | Password Recovered |
|---|---|---|
| PM1 – Round 1 | John the Ripper + Johnny | `password1` |
| PM1 – Round 2 | John the Ripper + Johnny | `password1` |
| PM1 – Round 3 | John the Ripper + Johnny | `1qaz2wsx` |
| PM2 – Round 1 | Browser Hash Extraction + NetworkWalks Password Cracker | `password1` |
| PM2 – Round 2 | Browser Hash Extraction + NetworkWalks Password Cracker | `password1` |
| PM2 – Round 3 | Browser Hash Extraction + NetworkWalks Password Cracker | `1qaz2wsx` |

All passwords were recovered using the same underlying approach: extract the `$pdf$` hash, then test wordlist entries against it until a match is found.

---

## 🛡️ Why This Matters

- A hash is a **one-way** function; encryption is two-way and reversible with the right key, but a hash cannot be reversed, only guessed against.
- Even "mixed-looking" passwords like `1qaz2wsx` (a keyboard walk) or `password1` (a common pattern plus a digit) are cracked almost instantly, because they already exist in standard wordlists.
- A password's real strength comes from length, randomness, and avoiding predictable patterns, not just mixing in a digit or two.
- Security professionals use this exact process to audit password strength on systems they are authorized to test.

---

## 💡 What I Learned

- How to extract a password hash from a locked PDF using both desktop and browser-based tools.
- How a dictionary attack works: testing wordlist entries one by one against a hash until a match is found.
- How to set up and use John the Ripper's GUI, Johnny, alongside NetworkWalks' online Password Cracker.
- Why predictable patterns (keyboard walks, word-plus-number) offer very little real protection.
- The real-world cost of weak passwords, which is why strong, unique passwords matter for every account.

---

## ⚠️ Disclaimer

This project is for **education and authorized testing only**. The PDF files used were provided by the course specifically for this exercise. Never attempt to extract or crack a password hash from a file, account, or system you do not own or do not have explicit written permission to test.

---

## 👤 Author

**Ajose Mauklo Elijah**

Cybersecurity Student, NetworkWalks B084

LinkedIn: https://www.linkedin.com/in/ajose-mauklo-elijah-58507736a/

GitHub: https://github.com/Elijah922006

---

## 📌 Project Information

**Program Name:** Cybersecurity at Networkwalks | **Batch:** B084 | **Week:** 03 | **Project:** PM1 & PM2 – Password Cracking | **Repository:** GitHub
