# 03 — Disk & File System Analysis

> **Week 4 (Part 1)** | **Goal:** Understand partition layouts and file-system internals (`NTFS`, `FAT`, `ext4`), recover deleted files, inspect slack/unallocated space, and construct reliable timelines.

---

## Key Topics to Cover

- Partition and volume analysis (`MBR`, `GPT`, `VBR`)
- **`NTFS`:** Master File Table (`$MFT`), `$STANDARD_INFORMATION` vs. `$FILE_NAME`, resident vs. non-resident attributes, Alternate Data Streams (`ADS`)
- **`NTFS` Journals:** `$LogFile` and `$UsnJrnl` (USN Change Journal)
- **`FAT` (`FAT32` / `exFAT`):** File Allocation Table, directory entries, timestamp/metadata limitations
- **`ext4`:** Superblock, inodes, directory entries, journal
- Deleted-file recovery (metadata-based recovery vs. signature-based file carving)
- Unallocated space and file slack space (RAM slack vs. drive/volume slack)
- File carving (headers/footers and fragmentation limits)
- File-system timeline construction (`MACB` timestamps)

---

## 1. Summary in My Own Words (Understand)

### File System Comparison: `NTFS` vs. `FAT` vs. `ext4`

| Criterion | `NTFS` | `FAT` (`FAT32`/`exFAT`) | `ext4` |
|---|---|---|---|
| Primary metadata structure | `$MFT` | Directory Entries + FAT | Inodes |
| Supported timestamps (`MACB` / `crtime`) | | | |
| Deletion behaviour | | | |
| Key forensic artefacts | `$UsnJrnl`, `$LogFile`, `ADS` | | Journal |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **Resident vs. non-resident data in `NTFS` `$MFT`:** Where is small file content stored, and what does this mean for recovery?
- **Unallocated space vs. file slack space:** Where does residual data live in each area?
- **`MACB` timestamp rules on `NTFS`:** Which timestamps change—and which stay intact—during a *copy*, a *same-volume move*, and a *cross-volume move*?

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab idea:** Use **Autopsy** and **The Sleuth Kit** (`mmls`, `fsstat`, `fls`, `icat`, `mactime`) on an authorised forensic image (or your Week 3 USB image) to:
  1. Inspect partition layout and file-system metadata.
  2. Recover a deleted file via metadata.
  3. Inspect slack/unallocated space and carve a deleted image file.
  4. Generate a `MACB` timeline.
- **Lab Log Link:** *(e.g. `labs/lab-02-disk-and-ntfs.md`)*

---

## 4. Attacker Perspective & Limitations (Attack & Limitations)

- How does **timestomping** manipulate `$STANDARD_INFORMATION`?
- Why does **file carving** frequently fail or produce corrupted output on fragmented drives?
- How can an investigator detect timestamp manipulation (hint: compare `$STANDARD_INFORMATION` with `$FILE_NAME` and `$UsnJrnl`)?

---

## 5. Self-Check Questions (Active Recall)

1. Why can a file deleted from the Recycle Bin often still be recovered intact, and under what conditions does recovery fail?
2. What is the difference between metadata-based file recovery and file carving?
3. Why must timezone settings (`UTC` vs. local time) be verified before correlating file-system timelines?
