Lab 12: EMAIL FORENSICS

<img src="assets/frs_lab12_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:1.29653in" />

Tìm kiếm tệp Outlook OST trong ảnh đĩa

**Mục tiêu**: Tìm kiếm email lưu trữ của người dùng **"<iaman.informant@nist.gov>"** trong một ảnh đĩa pháp y.

**Phát hiện quan trọng**: Một tệp .ost có thể chứa dữ liệu email quan trọng cần trích xuất và phân tích.

<img src="assets/frs_lab12_lenguyenthiennhan/media/image2.png" style="width:5.18822in;height:1.76066in" />

Thư mục **iaman.informant@nist.gov.ost.export** chứa hai thư mục con:

1.  **Root - Mailbox**

    - Chứa các thư mục cá nhân của hộp thư, bao gồm:

      - **Inbox (Hộp thư đến)**

      - **Sent Items (Thư đã gửi)**

      - **Drafts (Thư nháp)**

      - **Deleted Items (Thùng rác)**

2.  **Root - Public**

    - Có thể chứa dữ liệu được chia sẻ công khai hoặc thư mục nhóm trong Outlook.

<img src="assets/frs_lab12_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:3.60903in" />

phân tích email đã xuất từ tệp OST để tìm bằng chứng.

**Phát hiện:**

- Một email từ **spy** gửi cho **Iaman** với nội dung: **"How are you doing?"**

- Email có tiêu đề **"Hello, Iaman"**, được gửi vào **ngày 23/03/2015**.

What challenges do forensic investigators face when dealing with encrypted email data, and

how can these challenges be overcome?

**Challenges in Analyzing Encrypted Email Data:**

1.  **Strong Encryption Algorithms** – Modern encryption (PGP, S/MIME) makes decryption nearly impossible without keys.

2.  **Lack of Key Access** – Private keys are often protected by strong passwords or stored on secure devices.

3.  **End-to-End Encryption (E2EE)** – Services like ProtonMail and Tutanota prevent server-side access to email content.

4.  **Steganography & Hidden Data** – Attackers may embed encrypted messages in attachments or images.

5.  **Legal & Ethical Barriers** – Laws restrict forced decryption in many jurisdictions.

**Ways to Overcome These Challenges:**

1.  **Seizing Private Keys** – Extract from suspect devices or memory dumps using forensic tools (e.g., Volatility, Mimikatz).

2.  **Keylogging & Interception** – Use spyware or keyloggers (with legal authorization) to capture passwords.

3.  **Metadata Analysis** – Analyze email headers, timestamps, and sender/receiver details for investigation.

4.  **Brute Force & Dictionary Attacks** – Attempt decryption if weak passwords are used.

5.  **Collaboration with Providers** – Obtain metadata or decrypted copies via legal requests (e.g., subpoenas, court orders).

