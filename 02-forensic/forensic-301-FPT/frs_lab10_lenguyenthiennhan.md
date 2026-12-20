Lab 10: FILE SEARCH BASED ON METADATA

Lê Nguyễn Thiện Nhân – CE191589

<img src="assets/frs_lab10_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:1.84861in" />

Trong kết quả lệnh stat, có bốn thông số thời gian quan trọng liên quan đến tệp NhanLNT_file.txt:

1.  Access: là thời gian truy cập

- Đây là lần cuối cùng tệp được truy cập (đọc), nhưng không sửa đổi nội dung.

- 2025-03-13 03:17:52

- Khi dùng cat NhanLNT_file.txt thời gian này sẽ cập nhật.

2.  Modify (M - Thời gian sửa đổi):

- Đây là lần cuối cùng nội dung tệp được thay đổi.

- 2025-03-13 03:17:41

- Khi echo … \>\> NhanLNT_file.txt

3.  Change (C - Thời gian thay đổi metadata):

- Đây là lần cuối cùng thuộc tính (metadata) của tệp bị thay đổi, như quyền truy cập hoặc chủ sở hữu.

- 2025-03-13 03:17:41

- Khi chạy chmod hoặc chown, thời gian này sẽ cập nhật.

4.  Birth (B - Thời gian tạo tệp):

- Đây là thời điểm tệp được tạo ra lần đầu tiên trên hệ thống

- 2025-03-13 03:17:07

<img src="assets/frs_lab10_lenguyenthiennhan/media/image2.png" style="width:5.66746in;height:4.69857in" />

File /u=r là có quyền chỉ đọc (r) : find -type f -perm /u=r

Cả 3 file đều có quyền đọc

File /u=w là có quyền chỉ ghi (w) : find -type f -perm /u=w

Cả 3 file đều có quyền ghi

File /u=x là có quyền chỉ thực thi (x): find -type f -perm /u=x

Không có nên chmod 100 để tạo ra file có quyền chỉ thực thi là NhanLNT_file.txt

<img src="assets/frs_lab10_lenguyenthiennhan/media/image3.png" style="width:6.26129in;height:1.15641in" />

<img src="assets/frs_lab10_lenguyenthiennhan/media/image4.png" style="width:4.59439in;height:2.05237in" />

- Hai file NhanLNT_TimeStamp.txt và NhanLNT_file.txt đã có thay đổi metadata trong vòng 60 phút qua

<img src="assets/frs_lab10_lenguyenthiennhan/media/image5.png" style="width:5.16739in;height:2.85456in" />

Có 2 file có size nhỏ hơn 500KB là NhanLNT_TimeStamp.txt và NhanLNT_file.txt

Can you recreate the file changing history? Answer and explain.

Yes, file change history can be recreated using version control systems (e.g., Git), forensic tools, or system logs.

**How?**

1.  **Version Control (Git, SVN):** Tracks all modifications, allowing rollback.

2.  **System Logs (Windows Event Viewer, audit logs):** Show file access and edits.

3.  **Backup & Shadow Copies:** Previous file versions may be restored.

4.  **Forensic Tools (Autopsy, FTK, EnCase):** Recover deleted or modified file metadata.

