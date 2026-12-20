Lab 4: DISK IMAGE AND PARTITIONS

Please take screenshots of Step 2.4 as evidence. Ensure that your name is visible in the path directory.

<img src="assets/frs_lab4_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:3.66042in" />

Dữ liệu được tổ chức bằng MFT với một bản sao dự phòng (MFT Mirror).

Ổ đĩa có dung lượng khoảng 202750 × 512 = \~103MB.

File System Type: NTFS → Hệ thống tệp được sử dụng là NTFS (New Technology File System), chủ yếu được dùng trên Windows.

Volume Serial Number: E802EB7602EB47E0 → Số serial của volume, giúp nhận dạng ổ đĩa.

OEM Name: NTFS → Tên nhà sản xuất, xác nhận rằng hệ thống tệp này là NTFS.

Volume Name: H_drive → Tên volume của ổ đĩa là H_drive.

Version: Windows XP → Hệ thống này được tạo bởi Windows XP.

<img src="assets/frs_lab4_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:3.65486in" />

File System Type: NTFS → Hệ thống tệp trên phân vùng này là NTFS.

Volume Serial Number: A87E1FCC7E1F9264 → Số serial của volume, giúp nhận diện ổ đĩa.

OEM Name: NTFS → Nhà sản xuất hệ thống tệp.

Volume Name: J_drive → Ổ đĩa này được gán tên là J_drive.

Version: Windows XP → Hệ thống tệp này có nguồn gốc từ Windows XP

<img src="assets/frs_lab4_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:3.65486in" />

File System Type: NTFS → Hệ thống tệp trên phân vùng này là NTFS.

Volume Serial Number: 04DCFFADDCFF9760→ Số serial của volume, giúp nhận diện ổ đĩa.

OEM Name: NTFS → Nhà sản xuất hệ thống tệp.

Volume Name: I_drive → Ổ đĩa này được gán tên là I_drive.

Version: Windows XP → Hệ thống tệp này có nguồn gốc từ Windows XP

Are there any partitions in the partition table that are used for booting? Please explain.

<img src="assets/frs_lab4_lenguyenthiennhan/media/image4.png" style="width:7.92708in;height:2.07292in" />

The partition table provided does not explicitly indicate whether any of the partitions are bootable. However, based on the information given, all partitions use the NTFS file system, which is commonly used for bootable partitions in Windows systems.

To determine if a partition is used for booting, we typically look for:

1.  A **boot flag** (which is not shown in this table). In tools like fdisk, a bootable partition is marked with an asterisk (\*).

2.  A **system partition** (which often contains the bootloader).

3.  The **first partition**, as it's common for bootloaders to be placed there.

Since this table does not indicate which partition is marked as active (bootable), additional information from fdisk -l or bootsect would be needed to confirm if any of these partitions are used for booting.

