Lab 7: RECYCLE BIN AND ANTI-FORENSICS

Lê Nguyễn Thiện Nhân – CE191589

<img src="assets/frs_lab7_lenguyenthiennhan/media/image1.png" style="width:6.28213in;height:4.02139in" />

Đây là các file được phục hồi sau khi kiểm tra và copy từ Recycle Bin

Danh sách file trong thư mục này, bao gồm:

- Các file có tên dạng \$I..., \$S..., \$R..., v.v… Đây là những file có vẻ liên quan tới **Alternate Data Streams (ADS)** hoặc file hệ thống của Windows.

- Một số file có phần mở rộng .jpg, .exe, .ini là các định dạng phổ biến:

  - .jpg: hình ảnh.

  - .exe: file thực thi.

  - .ini: file cấu hình.

Examine ‘Recycle Bin’ data in PC. You need to find at least two image files and one folder,then fill in the table accordingly.

| **&I Name** | **Original File ( or Directory ) Patch** |
|----|----|
| \$IU3FKWI.jpg | C:\Users\informant\AppData\Local\Microsoft\Windows\Burn\Burn\Koala.jpg |
| \$IKXD1U3.jpg | C:\Users\informant\AppData\Local\Microsoft\Windows\Burn\Burn\Chrysanthemum.jpg |
| \$IXWGVWC | C:\Users\informant\AppData\Local\Microsoft\Windows\Burn\Burn\prog |
|  |  |

<img src="assets/frs_lab7_lenguyenthiennhan/media/image2.png" style="width:5.91749in;height:2.54202in" />

Regripper là công cụ dùng để phân tích các registry hive của Windows trên môi trường forensic, Chỉ định file hive cần phân tích, cụ thể là hive **SOFTWARE** của Windows (nơi chứa cấu hình phần mềm). Sử dụng plugin **apppaths** để trích xuất thông tin từ nhánh **App Paths** của registry (chứa đường dẫn đến các file thực thi).

Ngày **2015-03-25** có hai sự kiện liên quan đến các file thực thi:

1.  **14:57:31Z**: File Eraser.exe được ghi nhận trong App Paths với đường dẫn:

C:\Program Files\Eraser\Eraser.exe

**11:14:17Z**: File cmmgr32.exe xuất hiện

<img src="assets/frs_lab7_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:1.93472in" />

Fls là công cụ của bộ sleuthkit, dùng để liệt kê (list) các file từ ảnh ổ đĩa forensic.

Ngày **25/03/2015**, người dùng đã tải hoặc sao chép vào máy tính hai công cụ:

1.  **Eraser** – để xóa dữ liệu không thể phục hồi.

2.  **CCleaner** – để dọn dẹp hệ thống và xóa các dấu vết.

What are the challenges you might face when trying to recover data from the Recycle Bin, and how can these challenges impact the success of the recovery process?

**Challenges in Recovering Data from the Recycle Bin and Their Impact:**

1.  **Data Overwriting**: Files may be overwritten → Recovery becomes difficult or impossible.

2.  **Permanent Deletion**: Files deleted from the Recycle Bin → Requires advanced tools, with lower success rates.

3.  **File Fragmentation**: Fragmented files → Partial or corrupted recovery.

4.  **Different OS or Disk Formats**: Incompatible systems → Reduced recovery effectiveness.

5.  **Secure Deletion Tools (e.g., Eraser)**: Files are wiped completely → Recovery is impossible

What are some methods forensic analysts can use to detect and overcome anti-forensic measures that involve the Recycle Bin?

**Methods Forensic Analysts Use to Detect and Overcome Anti-Forensic Measures in the Recycle Bin:**

1.  **File System Analysis**

    - Examine file metadata (timestamps, MFT entries) to trace deleted files, even if Recycle Bin is emptied.

2.  **Data Carving**

    - Recover file fragments directly from unallocated disk space without relying on file system structures.

3.  **Recovery of Alternate Data Streams (ADS)**

    - Check for hidden streams (like Zone.Identifier) that indicate file origins or modifications.

4.  **Registry Analysis**

    - Inspect Windows Registry (e.g., ShellBags, UserAssist) for traces of deleted files or recent activities.

5.  **Shadow Copies & Backups**

    - Extract deleted file copies from system restore points or backups.

6.  **Timeline Correlation**

    - Rebuild activity timelines to identify suspicious deletion patterns and correlate them with other system events.

7.  **Detect Use of Wiping Tools**

    - Look for artifacts of secure deletion software (like Eraser) through installed programs, logs, or execution traces.

