Lab 6: FORENSIC READINESS

INSTALLING REGRIPPER AND MOUNTING DISK IMAGES IN KALI LINUX

LÊ NGUYỄN THIỆN NHÂN – CE191589

<img src="assets/frs_lab6_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:4.25694in" />

<img src="assets/frs_lab6_lenguyenthiennhan/media/image2.png" style="width:6.13627in;height:2.35449in" />

<img src="assets/frs_lab6_lenguyenthiennhan/media/image3.png" style="width:5.44868in;height:2.22948in" />

Description:

**Danh sách thiết bị lưu trữ**

- loop0:

  - Loại **loop device** (thiết bị vòng lặp, thường dùng để mount file image).

  - Dung lượng **20G**.

  - Chứa 2 phân vùng:

    - loop0p1: 100M (không mount).

    - loop0p2: 19.9G, đang được mount tại **/mnt/nist_dataleak_pc_dd2**

<img src="assets/frs_lab6_lenguyenthiennhan/media/image4.png" style="width:6.5in;height:6.8875in" />

Description:

**File System Type**: NTFS (Windows XP)

**Metadata Information**:

- Cụm đầu tiên của **MFT (Master File Table)**: 8533

- Cụm đầu tiên của **MFT Mirror**: 2

- Kích thước MFT Entry: 1024 bytes

- Root Directory ở Cluster 5

**Content Information**:

- Kích thước sector: 512 bytes

- Kích thước cluster: 4096 bytes

- Tổng số sector: 204798

<img src="assets/frs_lab6_lenguyenthiennhan/media/image5.png" style="width:6.5in;height:7.09097in" />

Description:

**1. Thông tin hệ thống tệp (FILE SYSTEM INFORMATION)**

- **File System Type**: NTFS (Windows XP).

- **Volume Serial Number**: C8CA0C8DCA0C7A48 (định danh duy nhất của ổ đĩa).

- **OEM Name**: NTFS (hệ thống tệp sử dụng NTFS).

**2. Thông tin metadata (METADATA INFORMATION)**

- **First Cluster of MFT**: 786432 → Cụm đầu tiên của **Master File Table (MFT)**, nơi lưu trữ metadata của file.

- **First Cluster of MFT Mirror**: 2 → MFT Mirror là bản sao dự phòng của MFT.

- **Size of MFT Entries**: 1024 bytes (kích thước mỗi bản ghi MFT).

- **Size of Index Records**: 4096 bytes (kích thước mỗi bản ghi Index).

- **Root Directory**: 5 (cụm chứa thư mục gốc).

**3. Thông tin nội dung (CONTENT INFORMATION)**

- **Sector Size**: 512 bytes.

- **Cluster Size**: 4096 bytes (8 sectors mỗi cluster).

- **Total Cluster Range**: 0 - 5216766 → Tổng số cụm trên ổ đĩa.

- **Total Sector Range**: 0 - 41734142 → Tổng số sector trên ổ đĩa.

<img src="assets/frs_lab6_lenguyenthiennhan/media/image6.png" style="width:6.5in;height:2.92639in" />

What are some potential challenges and considerations to keep in mind when mounting disk images in Kali Linux for forensic analysis, and how can these challenges be mitigated to ensure the integrity of the digital evidence?

**Challenges & Considerations When Mounting Disk Images in Kali Linux for Forensic Analysis**

1.  **Maintaining Evidence Integrity**

    - **Risk:** Accidental modification of the image.

    - **Mitigation:** Use **read-only mount** (mount -o ro) or forensic tools like xmount and ewfmount.

2.  **File System Compatibility**

    - **Risk:** Kali may not support all file systems natively.

    - **Mitigation:** Install necessary drivers (ntfs-3g for NTFS, afflib-tools for AFF, etc.).

3.  **Handling Encrypted or Corrupted Images**

    - **Risk:** Encrypted volumes or corrupted file systems may prevent access.

    - **Mitigation:** Use cryptsetup luksOpen for LUKS, testdisk or ddrescue for recovery.

4.  **Mounting Different Image Formats**

    - **Risk:** Raw (.dd), EWF (.E01), or QCOW2 images require different tools.

    - **Mitigation:** Use ewfmount, qemu-nbd, or mmls from Sleuth Kit.

5.  **Time Stamps & Metadata Preservation**

    - **Risk:** Improper mounting may alter timestamps.

    - **Mitigation:** Use tstat to verify timestamps and preserve access times with noatime mount option.

6.  **Legal & Chain of Custody Issues**

    - **Risk:** Mishandling may make evidence inadmissible.

    - **Mitigation:** Document every step, use cryptographic hashes (md5sum, sha256sum) before and after mounting.

