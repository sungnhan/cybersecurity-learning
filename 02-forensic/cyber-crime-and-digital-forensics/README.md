# COMP1541 — Cyber Crime and Digital Forensics

**Programme:** MSc Computer Forensics and Cyber Security  
**University:** University of Greenwich  
**Module Code:** COMP1541  
**Credits:** 15  
**Status:** Core module  
**Delivery Mode:** Lectures and practical laboratory sessions  

---

## 1. Module Overview

COMP1541 develops the theoretical foundations, legal awareness, and practical investigative skills required to investigate cybercrime and analyse digital evidence.

The module approaches cybercrime as both a **technical** and a **legal/procedural** challenge—covering scenarios where a computer system is the target of an offence, the tool used to commit a crime, or a source of incidental digital evidence (e.g., fraud, espionage, harassment, drug trafficking, or violent offences).

Teaching is strongly applied and follows the full digital forensics lifecycle:

```mermaid
flowchart LR
    A[1. Identification] --> B[2. Preservation]
    B --> C[3. Acquisition]
    C --> D[4. Examination]
    D --> E[5. Analysis]
    E --> F[6. Reporting & Testimony]
```

> **Core Module Principle:** Technical discovery alone is not enough. High-quality forensic work relies on **documented reasoning**—demonstrating what was done, why a method or tool was chosen, how integrity was verified, what limitations exist, and why the findings are reliable and legally defensible.

---

## 2. Module Scope & Key Areas

- **Digital Forensics Fundamentals:** Investigator responsibilities, forensic sub-disciplines (computer, memory, network, mobile), evidence integrity, continuity, reproducibility, and distinguishing factual findings from expert opinion.
- **Cybercrime & Threat Landscape:** Cyber-dependent vs. cyber-enabled crime, unauthorised access, malware/ransomware/botnets, phishing and social engineering, financial fraud, insider threats, dark web anonymisation, and the digital traces each generates.
- **UK Legal, Regulatory & Ethical Context:** Lawful search and seizure, admissibility and weight of digital evidence, privacy and data protection, expert witness duties, confidentiality, and managing cognitive bias.
- **Technical & Investigative Practice:** Forensic acquisition, disk and file-system examination, Windows and application artefacts, volatile memory forensics, network traffic and log analysis, mobile device forensics, anti-forensics detection, and courtroom-ready reporting.

---

## 3. Preparation & Prerequisite Knowledge

Before and during the module, preparation focuses on four foundational pillars:

### 3.1 Computing Foundations
- **Operating Systems & Virtualisation:** Basic OS internals, Windows and Linux command-line fluency, and working inside virtual machines / forensic workstations.
- **Storage & File Systems:** Partitioning (MBR/GPT), HDD vs. SSD behaviour (including file deletion and TRIM), and core file systems (`NTFS`, `FAT`, `ext4`).
- **Low-Level Data Representation:** Hexadecimal, binary, character encodings (`ASCII`, `UTF-8`, `UTF-16LE`), and endianness.
- **Networking & Cryptography Basics:** TCP/IP, common protocols and ports, and the distinction between cryptographic hashing (integrity) and encryption (confidentiality).

### 3.2 Forensic Principles & Standards
- Core rules of handling digital evidence: avoid altering original evidence, work on verified forensic copies, maintain chain of custody and contemporaneous notes, ensure reproducibility, and remain impartial.
- Key frameworks and guidance:
  - **ACPO / NPCC Good Practice Guide for Digital Evidence**
  - **Forensic Science Regulator (FSR) Code of Practice** (UK)
  - **ISO/IEC 27037** (identification, collection, acquisition, and preservation)
  - **NIST SP 800-86** (integrating forensic techniques into incident response)

### 3.3 UK Legal Awareness
Rather than memorising statutory wording verbatim, focus on applying the core principles of:
- **Computer Misuse Act 1990 (CMA 1990)**
- **Police and Criminal Evidence Act 1984 (PACE 1984)**
- **Investigatory Powers Act 2016 (IPA 2016)**
- **Data Protection Act 2018 & UK GDPR**
- **Human Rights Act 1998**

Key questions to understand include when seizure is lawful, how procedural mistakes can undermine technically valid findings, and how an expert witness's duty to the court differs from advocacy.

### 3.4 Cybercrime Foundations
Be able to classify offences as **cyber-dependent** vs. **cyber-enabled**, explain the role of a device (*target*, *tool*, or *incidental evidence*), and connect common attack techniques to the artefacts they leave behind.

---

## 4. Assessment Requirements

COMP1541 is assessed through two equally weighted components (50% each):

| Component | Weight | Format | Key Requirements |
|---|---:|---|---|
| **Digital Forensics Investigation (Coursework)** | 50% | Individual practical investigation and written evidential report | Acquire/verify forensic images, analyse artefacts, recover deleted or hidden data (including anti-forensics such as steganography or password-protected files), reconstruct timelines, produce an evidential report, and defend findings as an expert witness. |
| **Written Examination** | 50% | Two-hour closed-book exam | Scenario-based assessment of forensic process, UK law, tool/technique selection and justification, artefact interpretation, and evidential limitations. |

### Learning Outcome Coverage

| Learning Outcome | Coursework | Examination |
|---|:---:|:---:|
| **LO1** | Yes | Yes |
| **LO2** | Yes | Yes |
| **LO3** | Yes | No |
| **LO4** | No | Yes |
| **LO5** | Yes | Yes |

> **Note:** Learning Outcomes 1, 2, and 5 are assessed across both components. Verify exact LO descriptions, assessment weightings, and deadlines against the current academic year's COMP1541 Module Handbook / Moodle page.

---

## 5. Tools & Practical Environment

University laboratories provide commercial forensic software, while free and open-source tools are ideal for independent practice in safe, isolated lab environments (VMs and authorised forensic images):

- **Free & Open-Source:** Autopsy, The Sleuth Kit (TSK), FTK Imager, Volatility 3, Eric Zimmerman's Windows Forensic Tools, ExifTool, CyberChef, Wireshark, HxD, DB Browser for SQLite.
- **Commercial (Industry / University Labs):** EnCase, FTK, X-Ways Forensics, Cellebrite, Magnet AXIOM.

---

## 6. Repository Structure

Study notes and hands-on laboratory logs are organised inside [`note/`](note/):

- [`note/00-foundations-and-cybercrime.md`](note/00-foundations-and-cybercrime.md) — Computing foundations and cybercrime concepts
- [`note/01-principles-and-uk-law.md`](note/01-principles-and-uk-law.md) — Forensic principles, standards, and UK legal framework
- [`note/02-preservation-and-acquisition.md`](note/02-preservation-and-acquisition.md) — Scene handling, acquisition, hashing, and chain of custody
- [`note/03-disk-and-filesystem.md`](note/03-disk-and-filesystem.md) — Partitioning, NTFS/FAT/ext4 analysis, recovery, carving, and timelines
- [`note/04-windows-and-app-artefacts.md`](note/04-windows-and-app-artefacts.md) — Windows, browser, email, cloud, metadata, and SQLite artefacts
- [`note/05-memory-and-network.md`](note/05-memory-and-network.md) — Volatile memory forensics (Volatility 3) and network/log analysis
- [`note/06-mobile-and-anti-forensics.md`](note/06-mobile-and-anti-forensics.md) — Mobile forensics (Android/iOS) and anti-forensics techniques
- [`note/07-reporting-and-testimony.md`](note/07-reporting-and-testimony.md) — Evidential report writing and expert-witness cross-examination
- [`note/labs/_lab-template.md`](note/labs/_lab-template.md) — Contemporaneous lab notebook template for practical exercises

---

## 7. References

- University of Greenwich — *MSc Computer Forensics and Cyber Security* & *COMP1541 Module Specification / Handbook*
- ACPO / NPCC — *Good Practice Guide for Digital Evidence*
- UK Forensic Science Regulator — *Code of Practice*
- ISO/IEC 27037 — *Information technology — Security techniques — Guidelines for identification, collection, acquisition and preservation of digital evidence*
- NIST SP 800-86 — *Guide to Integrating Forensic Techniques into Incident Response*
