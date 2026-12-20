# 04 — Windows & Application / Internet Artefacts

> **Week 4 (Part 2)** | **Goal:** Interpret and corroborate user-activity artefacts across Windows internals, web browsers, email, cloud storage, document metadata, and SQLite databases.

---

## Key Topics to Cover

### A. Windows Artefacts
- Registry hives (`SAM`, `SECURITY`, `SOFTWARE`, `SYSTEM`, `NTUSER.DAT`, `UsrClass.dat`)
- Windows Event Logs (`.evtx` — Security, System, Application, PowerShell/Sysmon)
- Program execution: Prefetch (`.pf`), UserAssist, ShimCache / Amcache
- File and folder access: `.lnk` shortcut files, Jump Lists, Shellbags, Recent files & MRU lists
- External devices: USB device history (`USBSTOR`, `MountedDevices`, `setupapi.dev.log`)
- Deletion & accounts: Recycle Bin (`$I` vs. `$R`), user profiles, and logon records

### B. Application & Internet Artefacts
- Browser artefacts: history, cache, downloads, cookies, saved sessions (Chrome/Edge/Firefox)
- Email files (`.eml`, `.msg`, `.pst`, `.ost`) and email headers (tracing origin IP, `SPF`/`DKIM`/`DMARC`)
- Chat and messaging records
- Cloud storage and sync records (OneDrive, Google Drive, Dropbox)
- Document and media metadata (Office XML, PDF, EXIF — via `ExifTool`)
- SQLite databases (schema, `-wal`/journal files, deleted-record recovery)

---

## 1. Artefact Matrix by Investigative Question (Understand)

> *Study tip:* Grouping artefacts by the investigative question they answer makes exam recall and case correlation far easier than memorising flat lists.

| Investigative Question | Primary Artefacts | Location / Format | Key Evidence Extracted |
|---|---|---|---|
| What programs ran, how often, and when? | Prefetch, Event Logs, UserAssist | | |
| What files or folders did the user open/browse? | LNK, Jump Lists, Shellbags, MRU | | |
| Which USB devices were connected to the host? | Registry (`USBSTOR`), `setupapi.dev.log` | | |
| What was deleted via Recycle Bin (original path/name/time)? | `$I` & `$R` files | | |
| What sites were visited, files downloaded, or emails sent? | Browser SQLite, Email headers | | |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **Recycle Bin:** What information is stored in `$I...` vs. `$R...`?
- **Email headers:** Why are `Received:` headers read from **bottom to top**, and which header fields can an attacker trivially spoof?
- **SQLite:** Why can deleted records in browser or chat databases sometimes still be recovered from `-wal` files or freelists?

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab idea:** Use **Eric Zimmerman's Tools** (`PECmd`, `LECmd`, `Registry Explorer`, `EvtxECmd`), **Autopsy**, **ExifTool**, and **DB Browser for SQLite** on an authorised Windows forensic image or your own isolated test VM.
- **Lab Log Link:** *(e.g. `labs/lab-03-windows-artefacts.md`)*

---

## 4. Attacker Perspective & Corroboration (Attack, Limitations & Corroborate)

- **Attribution limits:** Activity under a Windows user account does *not* automatically prove which physical person was at the keyboard. What corroborating evidence is needed?
- If a user clears browser history or deletes a target file, which secondary artefacts might still retain corroborating traces (e.g., LNK, Prefetch, Shellbags, DNS/proxy logs)?

---

## 5. Self-Check Questions (Active Recall)

1. If a file resided on a USB drive that is no longer attached, how can LNK files or Shellbags still show evidence of that file or directory?
2. Why is a single isolated artefact (e.g., one browser history row) weak in court? Give an example of corroborating across 2–3 independent artefacts.
3. When reporting GPS coordinates and timestamps extracted from JPEG EXIF metadata, what technical limitations must an investigator disclose?
