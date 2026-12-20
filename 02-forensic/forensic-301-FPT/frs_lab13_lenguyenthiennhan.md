Lab 13: THE SLEUTH KIT

<img src="assets/frs_lab13_lenguyenthiennhan/media/image1.png" style="width:4.49021in;height:1.87526in" />

**Công cụ fls** (File List) của **Sleuth Kit** được dùng để liệt kê các tệp tin trong một hệ thống tập tin forensics.

**Tùy chọn -d**: Chỉ hiển thị các tệp bị xóa (deleted files).

Các tệp **bị xóa** trong image Ch01InChap01.dd gồm:

- Billing Letter.doc

- confirmation.txt

- letter1.txt

- Regrets.doc

<img src="assets/frs_lab13_lenguyenthiennhan/media/image2.png" style="width:4.79234in;height:3.94847in" />

**Công cụ istat** (Inode Statistics) thuộc bộ **Sleuth Kit**, dùng để xem chi tiết thông tin của một tệp tin dựa trên **entry number (số inode hoặc số entry của FAT)**.

**Tham số Ch01InChap01.dd 13**:

- Ch01InChap01.dd là **ảnh forensic** của một thiết bị lưu trữ.

- 13 là **số entry** trong hệ thống tệp, dùng để tham chiếu đến một tệp cụ thể.

 **Entry 13** chứa tệp tin có tên INCOME.XLS.

 **Tình trạng: "Allocated"**, nghĩa là tệp tin này **chưa bị xóa** (vẫn tồn tại trên hệ thống).

 **Dung lượng: 13,824 bytes**.

 **Thuộc tính:** Là một tập tin thông thường (File, Archive).

<img src="assets/frs_lab13_lenguyenthiennhan/media/image3.png" style="width:5.71955in;height:1.79192in" />

Provide a detailed description of the actions and commands you have used to determine the

number of deleted files in the mounted loop device. Additionally, include screenshots as

evidence of your work, ensuring to avoid using the original .dd image file directly.

1.  Kiểm tra thiết bị chứa thư mục /media/kali/disk

    df -h /media/kali/disk

    <img src="assets/frs_lab13_lenguyenthiennhan/media/image4.png" style="width:5.17781in;height:1.04181in" />

2.  Kiểm tra hệ thống tệp

    fsstat /dev/loop0

    <img src="assets/frs_lab13_lenguyenthiennhan/media/image5.png" style="width:4.82359in;height:4.38603in" />

3.  Liệt kê các tệp tin đã xóa

    fls -r -d /dev/loop0

    <img src="assets/frs_lab13_lenguyenthiennhan/media/image6.png" style="width:3.6776in;height:1.12516in" />

Using The Sleuth Kit, recover all deleted files from the mounted loop device. Please provide a detailed description of the steps and commands you used, along with screenshots as evidence of your work, ensuring to avoid using the original .dd image file directly.

<img src="assets/frs_lab13_lenguyenthiennhan/media/image7.png" style="width:6.5in;height:5.94653in" />

Sử dụng icat để khôi phục sau đó cat để đọc file đã khôi phục

<img src="assets/frs_lab13_lenguyenthiennhan/media/image8.png" style="width:6.4384in;height:4.0839in" />

đây là lệnh để khôi phục cả folder

