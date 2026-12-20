# 00 — Technical Foundations & Cybercrime Concepts

> **Week 1** | **Goal:** Build the underlying computing knowledge needed to understand *why* digital artefacts exist, and establish a clear taxonomy of cybercrime.

---

## Key Topics to Cover

### A. Technical Foundations
- Operating system architecture and virtualised forensic workstations
- Storage devices (HDD vs. SSD — especially **TRIM** and wear-levelling behaviour on deletion) and partitioning (`MBR` vs. `GPT`)
- Core file systems overview: `NTFS`, `FAT`, and `ext4` (deletion mechanics and metadata behaviour)
- Hexadecimal, binary, and character encodings (`ASCII`, `UTF-8`, `UTF-16LE`)
- Endianness (Little-endian vs. Big-endian — why it matters when reading raw hex)
- Windows and Linux command-line fundamentals for investigations
- Networking and cryptography basics: TCP/IP, common protocols/ports, cryptographic hashing vs. encryption

### B. Cybercrime Concepts
- Cyber-dependent crime vs. cyber-enabled crime
- Role of a computer system: *Target*, *Tool*, or *Incidental Evidence*
- Major offence categories: unauthorised access, malware/ransomware/botnets, phishing and social engineering, identity theft and financial fraud, cyberstalking/harassment, insider threats, hacktivism, dark web markets, and anonymisation
- Mapping each cybercrime category to the digital artefacts it generates

---

## 1. Summary in My Own Words (Understand)

*(Summarise each concept concisely in 3–5 sentences after studying.)*

### Quick Comparison: Cyber-Dependent vs. Cyber-Enabled Crime

| Dimension | Cyber-Dependent Crime | Cyber-Enabled Crime |
|---|---|---|
| Definition (in my own words) | | |
| Real-world examples | | |
| Typical digital evidence left behind | | |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **What actually happens when a file is deleted on an HDD vs. an SSD?**
  - *(Write your explanation here)*
- **How does endianness affect interpreting multi-byte values in a hex editor (`HxD`)?**
  - *(Add a short worked example converting raw hex bytes)*

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab idea:** Create a small text file and an image inside a VM; inspect them in `HxD` or `xxd` (Linux) to observe raw hex, encoding (`ASCII` vs. `UTF-16LE`), and file headers (magic bytes) after renaming the file extension.
- **Observations / Lab Log Link:** *(e.g. `labs/lab-00-hex-and-encoding.md`)*

---

## 4. Attacker Perspective & Limitations (Attack & Limitations)

- How can an attacker exploit the mismatch between a file's extension and its actual file signature (magic bytes)?
- Why do SSD TRIM and wear-levelling limit deleted-file recovery compared with traditional magnetic HDDs?

---

## 5. Self-Check Questions (Active Recall)

1. Distinguish between *computer as target*, *computer as tool*, and *computer as incidental evidence* using three distinct scenarios.
2. Why is relying solely on file extensions (`.jpg`, `.pdf`, `.docx`) a technical mistake during forensic examination?
3. What is the fundamental difference between cryptographic hashing and encryption, and where is each used in digital forensics?
