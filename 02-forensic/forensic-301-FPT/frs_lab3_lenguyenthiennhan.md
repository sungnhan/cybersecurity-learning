# LAB 3 — FRS301: Forensic Disk/Volume Acquisition (FTK Imager vs. `dd`)

**Author:** Lê Nguyễn Thiện Nhân  
**Course:** FRS301 (FPT University) — *Maps to COMP1541 Week 3: Evidence Preservation & Acquisition*

---

## Lab Objectives

- Acquire a bit-for-bit **Raw (`dd`) forensic image** from a USB storage device inside an isolated Windows 10 VM using two distinct tools:
  1. **Exterro FTK Imager (GUI)** — commercial-grade free forensic imaging utility.
  2. **`dd` (`rawwrite dd for windows`, CLI)** — low-level block-copy utility.
- Record basic case/evidence metadata and verify image integrity using cryptographic hashes.
- Compare GUI-based forensic acquisition against CLI-based raw acquisition.

---

## Core Knowledge Covered

- **Forensic Imaging (Bit-for-Bit Acquisition):** Creating an exact binary copy (including unallocated space and slack space, not just active files) so analysis is performed only on a verified copy rather than original media (ACPO Principle 1).
- **Raw (`dd`) Image Format:** Uncompressed, bit-for-bit binary copy. It does **not** embed case metadata, compression, or hashes inside the image file itself; FTK Imager writes those separately into an accompanying `.txt` log.
- **Evidence Integrity Verification:** Hashing source and acquired image (`MD5`/`SHA-1`, and **`SHA-256`** under modern standards) to prove the copy is identical and unaltered.
- **Logical Volume vs. Physical Drive:** Acquiring a logical volume (`\\.\Volume{...}`) captures only that partition; acquiring a physical drive (`\\.\PhysicalDriveX`) captures the entire device including partition tables (`MBR`/`GPT`), hidden partitions, and unallocated space outside partitions.
- **Acquisition Documentation (Audit Trail):** Recording case details, examiner identity, tool version, sector count, and hashes to support Chain of Custody and reproducibility (ACPO Principle 3).

---

## Step-by-Step Walkthrough & Annotations

### Step 1 — Creating a Raw (`dd`) Image with Exterro FTK Imager (`4.7.3.81`)

<img src="assets/frs_lab3_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:3.65486in" />

> **Key Operations (`Evidence Item Information`):**
> - Entering `Case Number` (`Lab3`), `Evidence Number` (`Lab3-001`), `Unique Description` (`Acquiring an USB Image`), `Examiner`, and `Notes` (`Image type: dd`).
> - **Why it matters:** Establishes exhibit identification and audit metadata for the acquisition report (`.txt`) and Chain of Custody.

<img src="assets/frs_lab3_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:3.65486in" />

> **Key Operations (`Select Image Destination`):**
> - **Destination Folder & Filename:** Saves output to `C:\FRS301\LeNguyenThienNhan_USB-Image`.
> - **`Image Fragment Size (MB) = 0`:** Disables splitting so the entire image is written as a single `.001` file (useful for small media; larger drives are often split for FAT32 compatibility or transfer resilience).
> - **`Compression = 0` & `Use AD Encryption` unchecked:** Disabled because Raw (`dd`) format does not support built-in compression or encryption (unlike `E01`).

<img src="assets/frs_lab3_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:3.65694in" />

> **Key Operations (`Drive/Image Verify Results`):**
> - **`Sector count: 208896`** (~104,448 KB at 512 bytes/sector) and **`No bad blocks found in image`** confirm a complete read.
> - **`MD5 Hash` (`cdadd6520f8fc853f7b86957aab48df9`) & `SHA1 Hash` (`c2125ee8f276...`) → `Verify result: Match`:** Proves the acquired image matches the source bit-for-bit. *(In modern investigations, supplement with `SHA-256`.)*

<img src="assets/frs_lab3_lenguyenthiennhan/media/image4.png" style="width:6.5in;height:3.36597in" />

> **Key Outputs (`C:\FRS301`):**
> - `LeNguyenThienNhan_USB-Image.001` (`104,448 KB`): The raw binary forensic image.
> - `LeNguyenThienNhan_USB-Image.001.txt` (`2 KB`, extension hidden by Windows Explorer): Plain-text acquisition summary containing case metadata, drive geometry, start/end times, and verification hashes.

---

### Step 2 — Creating a Raw Image with `dd` (`rawwrite dd for windows 0.5`)

<img src="assets/frs_lab3_lenguyenthiennhan/media/image5.png" style="width:6.5in;height:2.86181in" />

> **Key Command:**
> ```cmd
> dd if=\\.\Volume{8ae2b8e5-0000-0000-0000-010000000000} of=C:\FRS301\NhanLNT_USB.img
> ```
> - **`dd --list`** *(visible above the command)*: Enumerates Windows block devices and Volume GUID paths so the exact target device can be identified before copying.
> - **`if=\\.\Volume{...}`** (*input file*): Specifies the source **logical volume** on Windows (note: this acquires the partition only, not the full physical drive `\\.\PhysicalDriveX`).
> - **`of=C:\FRS301\NhanLNT_USB.img`** (*output file*): Destination raw image path.
> - **Operational caveat visible in screenshot:** `NhanLNT_USB.img` still shows `0 KB` and `dd` has not yet printed completion statistics (`records in/out`)—always wait for completion and independently hash the resulting file (e.g., `Get-FileHash -Algorithm SHA256`).

---

## Original Comparison (FRS301)

Compare the two methods of creating evidence image files in Step 1 and Step 2.

**FTK Imager (Windows)** is user-friendly with a GUI, supports E01/raw formats, offers compression, hashing, and detailed logs. Ideal for forensic professionals.

**dd Utility (Linux)** is command-line based, flexible, faster, but lacks built-in verification and logging. Best for advanced users needing raw imaging.

---

## Critical Review & MSc Takeaways (COMP1541)

- **Environment accuracy:** Step 2 actually used `rawwrite dd for windows 0.5` on Windows `cmd.exe`, not Linux `dd`. Evidential reports must always record the exact tool, version, and OS used.
- **Performance nuance:** Plain `dd` without setting a larger block size (e.g., `bs=1M` or `bs=4M`) defaults to `512` bytes and can be **slower**, not faster, than FTK Imager. Forensic variants like **`dc3dd`** or **`dcfldd`** add built-in hashing and logging.
- **Missing safeguards for real investigations:** Always use a **write blocker** before attaching suspect media to Windows, verify raw `dd` output with **`SHA-256`**, and ensure you acquire **Physical Drive** vs. **Logical Volume** intentionally depending on case scope.

### Self-Check Questions
1. Would the `SHA-256` hash of `LeNguyenThienNhan_USB-Image.001` (Step 1) and `NhanLNT_USB.img` (Step 2 via `\\.\Volume{...}`) necessarily match? Why or why not?
2. If you must use plain `dd` in a real case, what extra steps before and after the command are needed to satisfy **ACPO Principle 1 and Principle 3**?

