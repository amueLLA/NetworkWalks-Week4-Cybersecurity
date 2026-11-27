# 🏥 Mediroza General Hospital — Black-Box Penetration Test

> **Week 4 Capstone Project — NetworkWalks Cybersecurity Internship**
> *Conducted in a controlled, authorized environment for educational purposes only.*

## 📋 Engagement Overview

| Field | Detail |
| :--- | :--- |
| **Client** | Mediroza General Hospital (Simulated) |
| **Target** | `https://medirozahospital.com` |
| **Engagement Type** | Full Black-Box Penetration Test |
| **Duration** | 5 Days |
| **Authorization** | ✅ Written permission granted by NetworkWalks |

> ⚠️ **Disclaimer:** These techniques must never be applied to any system without explicit written permission from the owner.

---

## 🎯 The Journey: How I Breached Mediroza

This repository documents my actual journey through this assessment. It wasn't a straight line—it involved dead ends, WAF (Web Application Firewall) blocks, tool failures, and a lot of pivoting. Here is how the story unfolded.

### 🛑 Phase 1: Initial Recon & The WAF Wall
I started by mapping the attack surface. I ran standard `nmap` scans and browsed the site manually, which revealed a `/staff/` login portal. 
*   **The Block:** I attempted basic SQL injection (`admin' OR 1=1 #`) and ran `sqlmap`. The Mediroza server responded with aggressive HTTP 403 errors and MySQL syntax warnings. The Web Application Firewall (WAF) was actively stripping the `OR 1=1` payload and blocking my automated tools.
*   **The Pivot:** I moved away from the heavily protected Staff portal and checked `robots.txt`. This was my golden ticket. It revealed three hidden directories: `/patient/`, `/staff/`, and `/old/`. 
*   **The Finding:** Navigating to `/patient/` and `/old/` revealed that **Directory Listing was enabled**. I could see `login.php`, `download.php`, and a massive database backup file.

### 💥 Phase 2: The Manual Bypass (M1)
Since automated tools failed, I went back to manual testing on the `/patient/login.php` portal. I tried Local File Inclusion (LFI) and directory traversal, but the WAF was relentless.
*   **The Breakthrough:** I realized the WAF was blocking `OR 1=1`, but it wasn't blocking MySQL comment syntax. By injecting the payload `admin'-- -` into the username field, I successfully commented out the password check. The server issued a valid session, and I was in.
*   **The Prize:** I retrieved 3 confidential lab reports.

**📸 Proof of Exploitation (M1):**
![M1 SQLi Bypass](screenshots/M1/patient%20login.png)
*Figure 1: SQL Injection authentication bypass using the `admin'-- -` payload.*

![M1 Portal Access](screenshots/M1/m1_exploit.png)
*Figure 2: Unauthorized access to the patient portal dashboard.*

![M1 Stolen PDFs](screenshots/M1/evidence_m1.png)
*Figure 3: The 3 retrieved confidential patient lab reports.*

### 🔐 Phase 3: The Encryption Vault (M2)
The PDFs were heavily encrypted. I couldn't just open them, so I had to crack them. They didn't use the same password, which forced me to change my approach.
*   **PDF 1 & 2:** Cracked easily using `pdfcrack` and the `rockyou.txt` wordlist. 
*   **PDF 3:** This one fought back. It resisted standard dictionary attacks. I had to run a targeted brute-force approach to recover the password (`!@#$%^&`).
*   I used `qpdf` to strip the encryption and `pdftotext` to verify I could read the patient data.

**📸 Proof of Exploitation (M2):**
![M2 Cracking 1](screenshots/M2/report1cracking.png)
*Figure 4: Cracking the encryption on patient report 1.*

![M2 Cracking 2](screenshots/M2/report2cracking.png)
*Figure 5: Cracking the encryption on patient report 2.*

![M2 Cracking 3](screenshots/M2/report3cracking.png)
*Figure 6: Brute-forcing the complex password for patient report 3.*

### 🕵️ Phase 4: The Metadata Pivot (M3)
The instructions hinted that the files contained a clue pointing to a further critical exposure. I ran `exiftool` against the decrypted files.
*   **The Clue:** Inside the metadata of PDF 3, the `Comments` field read: `DB backup moved to /old before site migration, do not delete`.
*   **The Exposure:** I followed the breadcrumb back to the `/old/` directory I found in Phase 1. I downloaded `mediroza_db_backup_2019.sql`. 
*   **The Extraction:** Using `grep`, I parsed the massive SQL dump. I discovered the `staff` table containing 30 employee records with their exact monthly salaries, and the `shareholders` table revealing the hospital's equity structure.

**📸 Proof of Exploitation (M3):**
![M3 Directory Listing](screenshots/M3/m3__backupp.png)
*Figure 7: Unauthenticated directory listing exposing the database backup.*

![M3 Salaries](screenshots/M3/milestone3_1.png)
*Figure 8: Extracted staff salary data and PII.*

![M3 Shareholders](screenshots/M3/milestone3_2.png)
*Figure 9: Extracted shareholder equity register.*

---

## 🛠️ Tools I Used

| Tool | Purpose |
| :--- | :--- |
| `nmap`, `whatweb` | Service detection and technology fingerprinting |
| `ffuf`, `gobuster` | Directory & file enumeration |
| `sqlmap` | Automated SQLi testing (Successfully blocked by WAF) |
| `pdfcrack`, `qpdf` | PDF password cracking and decryption |
| `exiftool` | PDF metadata extraction (My critical M3 pivot) |
| `grep` | Parsing the exposed SQL backup for sensitive data |

---

## ⚠️ Findings Summary

| # | Finding | Risk |
| :--- | :--- | :--- |
| 1 | SQL Injection (Authentication Bypass) on patient portal | 🔴 Critical |
| 2 | Unauthenticated directory listing exposing a full DB backup | 🔴 Critical |
| 3 | Exposed HR database containing staff PII, national IDs & salaries | 🔴 Critical |
| 4 | Exposed shareholder equity register | 🔴 Critical |
| 5 | Weak PDF encryption allowing decryption of patient PII | 🟠 High |
| 6 | Staff login portal — protected by WAF, resisted SQLi/enumeration | ✅ Secure |

---
*Report generated as part of the NetworkWalks Week 4 Internship Capstone.*
