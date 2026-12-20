Lab 9: PASSWORD CRACKING OF WINDOWS OPERATING SYSTEM

Lê Nguyễn Thiện Nhân – CE191589

<img src="assets/frs_lab9_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:3.04097in" />

<img src="assets/frs_lab9_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:3.6in" />

công cụ **Mimikatz** – một công cụ thường được sử dụng để trích xuất thông tin xác thực từ hệ thống Windows.

Lệnh **lsadump::sam /system:C:\\...\SYSTEM /SAM:C:\\...\SAM** được sử dụng để trích xuất hash mật khẩu từ cơ sở dữ liệu SAM của Windows.

<img src="assets/frs_lab9_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:1.16319in" />

**3dbde697d71690a769204beb12283678**: Giá trị hash NTLM của mật khẩu.

**123**: Mật khẩu plaintext đã bẻ khóa thành công.

What is an NTLM hash?

An **NTLM hash** is a cryptographic representation of a user's password used in Microsoft's NTLM authentication protocol. It is derived using an unsalted **MD4 hash** of the plaintext password, making it vulnerable to attacks like brute force and rainbow table attacks.

What should you do if the password you have obtained is not simple?

If the NTLM hash you obtained corresponds to a **complex password**, you can try the following approaches to crack it:

1.  **Dictionary Attack** – Use a large wordlist with tools like **Hashcat** or **John the Ripper**.

2.  **Hybrid Attack** – Combine dictionary words with brute-force techniques (e.g., adding numbers or special characters).

3.  **Rule-Based Attack** – Apply specific transformation rules to common passwords (e.g., replacing "o" with "0").

4.  **Mask Attack** – If you know the password structure (e.g., "Company123!"), define a pattern to speed up cracking.

5.  **Rainbow Tables** – Use precomputed hashes to check if the password is already cracked.

6.  **Distributed Cracking** – Use multiple GPUs or cloud computing services for faster brute force attempts.

