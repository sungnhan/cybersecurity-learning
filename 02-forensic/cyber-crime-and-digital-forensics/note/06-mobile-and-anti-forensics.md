# 06 — Mobile Device Forensics & Anti-Forensics

> **Week 6** | **Goal:** Understand mobile acquisition and data structures (Android/iOS) and learn how to identify and counter anti-forensic techniques.

---

## Key Topics to Cover

### A. Mobile Device Forensics
- Acquisition levels: **Logical** vs. **File-System** vs. **Physical** acquisition (plus Full File System and `BFU` vs. `AFU` states)
- Mobile preservation: network isolation (Airplane Mode / Faraday bag), handling passcodes/biometrics, and power state
- Android and iOS storage architecture (partitions, app sandboxing, File-Based Encryption / Data Protection)
- SQLite database analysis (SMS, call logs, contacts, messaging apps)
- Location artefacts (GPS, Wi-Fi, cell tower records, map caches)
- Application data and cloud backups (iCloud, Google Backup — and legal/jurisdictional boundaries!)

### B. Anti-Forensics
- Steganography and hidden data (LSB, appended trailing data, hidden archives — key for coursework!)
- Encryption and password protection (Full Disk Encryption, VeraCrypt, encrypted archives)
- Password cracking (dictionary, rule-based, brute-force; entropy limits)
- Timestamp manipulation (timestomping)
- Data wiping / secure deletion (overwriting, zeroing, DBAN/shred)
- Log deletion / clearing event logs
- **Detecting evidence of anti-forensic activity** (secondary artefacts left by the anti-forensic tools themselves)

---

## 1. Summary in My Own Words (Understand)

### Mobile Acquisition Levels Comparison

| Acquisition Level | Data Captured | Recovers Deleted Data? | Requirements / Limitations |
|---|---|---|---|
| **Logical** | | | |
| **File-System** | | | |
| **Physical** | | | |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **Why is mobile acquisition more constrained than traditional desktop forensics?** (Hardware-backed encryption, `BFU`/`AFU` states, remote-wipe risk over cellular/Wi-Fi).
- **Cloud backups:** Why can accessing a suspect's cloud account directly from a seized device create major **legal/jurisdictional** issues?
- **Steganography:** What indicators suggest a media file may contain hidden data (unexpected file size, metadata anomalies, trailing bytes after JPEG EOF `FF D9`, statistical anomalies)?

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab ideas:**
  - Examine open forensic SQLite datasets (e.g., Joshua Hickman's mobile images or NIST CFReDS Mobile) in **DB Browser for SQLite**.
  - Practise steganography detection and decoding on self-created test files using **CyberChef**, **ExifTool**, **HxD**, `strings`, and `binwalk`/`steghide`.
  - Create a test password-protected archive in your own lab and practise wordlist-based recovery.
- **Lab Log Link:** *(e.g. `labs/lab-06-stego-and-sqlite.md`)*

---

## 4. Attacker Perspective & Detection (Attack & Detect)

> **Core Insight:** *"Anti-forensics rarely leaves zero trace—it leaves different traces."*

| Anti-Forensic Technique | Attacker Goal | Traces That Help Detect It |
|---|---|---|
| **Timestomping** | | *(Hint: `$SI` vs. `$FN`, `$UsnJrnl`, Event Logs)* |
| **Log Deletion** | | *(Hint: Windows Event ID `1102` / `104`, unexplained log gaps)* |
| **Data Wiping** | | *(Hint: Prefetch/Registry entries for wiping tools, uniform zero/random blocks)* |
| **Steganography** | | *(Hint: tool execution artefacts, file size/EOF anomalies)* |

---

## 5. Self-Check Questions (Active Recall)

1. Why can mishandling a Faraday bag or letting an unlocked seized phone's battery die critically impair forensic access?
2. If you discover that the Windows Security Event Log was recently cleared, should you conclude "no evidence exists"? What should you check next?
3. What is the difference between **encryption** and **steganography**, and why do attackers sometimes combine both?
