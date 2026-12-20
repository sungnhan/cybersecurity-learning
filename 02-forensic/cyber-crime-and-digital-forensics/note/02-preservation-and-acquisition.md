# 02 — Evidence Preservation & Acquisition

> **Week 3** | **Goal:** Preserve and acquire digital evidence cleanly without altering originals, verify integrity with cryptographic hashes, and maintain an unbroken chain of custody.

---

## Key Topics to Cover

- Scene documentation: photography, cable/network state, screen contents, power state
- **Order of Volatility** (RFC 3227 — prioritising fragile/volatile data first)
- Live acquisition vs. dead (static) acquisition — decision criteria and trade-offs
- Hardware and software **write blockers** (how they work and their limitations)
- Forensic image formats: **Raw (`DD`)** vs. **`E01` (Expert Witness Format)** vs. **`AFF4`**
- Cryptographic hashing: **`SHA-256`** (primary standard) vs. **`MD5`** (legacy compatibility; why not rely on MD5 alone)
- **Chain of Custody** (mandatory fields and continuity requirements)
- **Contemporaneous notes** (real-time documentation of every action)
- Secure packaging, Faraday bags (for mobile/wireless devices), labelling, and evidence storage

---

## 1. Summary in My Own Words (Understand)

### Comparison: Raw (`DD`) vs. `E01`

| Criterion | Raw (`DD`) | `E01` (Expert Witness Format) |
|---|---|---|
| Underlying data stored | | |
| Compression & segment splitting | | |
| Embedded metadata & integrity hashes | | |
| Pros / Cons in labs and legal proceedings | | |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **At what layer does a hardware write blocker prevent writes?** Why can OS-level `read-only` mounting still risk altering disk state (e.g., journal replay on `ext4`/`NTFS`)?
- **Why must hashes be computed both during acquisition and upon re-opening the image for examination?**

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab idea:** Prepare a blank personal USB drive with test files (keep some, delete one), acquire both a `Raw` image and an `E01` image using **FTK Imager**, verify integrity independently with `SHA-256` (`Get-FileHash` / `sha256sum`), and draft a one-page **Chain of Custody** procedure.
- **Lab Log Link:** *(e.g. `labs/lab-01-usb-acquisition.md`)*

---

## 4. Risks & Limitations (What Can Go Wrong & Limitations)

- What happens if power is abruptly pulled from a live machine using Full Disk Encryption (BitLocker / FileVault)?
- What should an investigator do if the post-acquisition verification hash **does not match** the source hash?
- What are the cryptographic limitations of `MD5`?

---

## 5. Self-Check Questions (Active Recall)

1. List the *Order of Volatility* from most volatile to least volatile.
2. Why do *contemporaneous notes* carry stronger evidential value than notes written from memory at the end of the day?
3. If no hardware write blocker is available in an urgent scenario, what steps and documentation are required to remain defensible?
