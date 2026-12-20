**LAB 9**

**Develop an Outline for a Business Continuity Plan for an IT Infrastructure**

**Object of LAB9:**

- Relate how to lower RTO with properly documented back-up and recovery steps

- Define a process of defining IT system and application recovery procedures

- Identify a back-up solution for saving all of your Lab Assessment Worksheets on an alternate system than your Student VM workstation and hard drive

- Test and validate your basic back-up and recovery procedures for saving your Lab Assessment Worksheets on an alternate system or solution other than your existing hard drive

- Test the back-up and recovery procedures for RTO compliance

# Part 1: Disaster Recovery Back-up Procedures and Recovery Instructions

**Disaster Recovery Back-up Procedures and Recovery Instructions**

**Objective:**

The goal is to create a reliable backup system for Lab \#1 - \#8 Assessment Worksheets and ensure they can be quickly recovered in case of corruption or loss.

**Backup Procedures**

**Step 1: Define the Recovery Time Objective (RTO)**

- **RTO (Recovery Time Objective):** 15 minutes

- This means that after a disaster (file corruption, accidental deletion, or system failure), you should be able to recover and restore all Lab \#1 - \#8 worksheets within **15 minutes**.

**Step 2: Identify Available Disk Storage Capacity on Your Personal Email**

- Log in to your personal email (e.g., Gmail, Yahoo Mail, Outlook).

- Check the available storage space in your email account.

- Ensure there is enough space to store **all Lab \#1 - \#8 worksheets** as email attachments.

**Step 3: Back-Up the Lab \#1 - \#8 Assessment Worksheets**

1.  **Locate Your Lab Files:**

    - Go to the folder where Lab \#1 - \#8 assessment worksheets are stored.

    - Ensure that all files are unzipped and in their original format (e.g., .docx, .pdf).

2.  **Create an Email Backup:**

    - Open your email account and start a **new email**.

    - Use the subject line: **"Backup: Lab \#1 - \#8 Assessment Worksheets"**.

    - Attach all Lab \#1 - \#8 files to the email.

    - In the recipient field, enter your **own email address** (to send the backup to yourself).

    - Click **Send**.

**Recovery Procedures**

**Step 4: Retrieve the Backup and Verify File Integrity**

1.  **Check Your Email for the Backup Message**

    - Open your inbox and locate the email containing the backup files.

2.  **Download All Attachments**

    - Click on each attachment and download them to your Student VM Hard Drive.

3.  **Verify File Integrity**

    - Open each file using **Microsoft Word** (or the appropriate application).

    - Ensure the content is complete and not corrupted.

**Step 5: Measure the Recovery Time**

- Start a timer when you begin downloading the backup files.

- Stop the timer once all files are restored and verified.

- **Compare the total recovery time with the 15-minute RTO goal.**

**Step 6: Analyze and Improve RTO (If Necessary)**

**Did You Meet the RTO?**

- **Yes:** If recovery was completed within **15 minutes**, the process is effective.

- **No:** If recovery took longer than **15 minutes**, consider the following improvements:

  1.  **Use Cloud Storage**

      - Instead of email backups, use **Google Drive, OneDrive, or Dropbox** for faster access and automatic syncing.

  2.  **Automate Backups**

      - Use scripts or backup software to automatically upload lab files daily.

  3.  **Store Multiple Backups**

      - Keep copies on **USB drives, external hard drives, or a second email account**.

  4.  **Use Compression**

      - Compress files into a **.zip format** before emailing to reduce size and improve download speed.

# Part 2: backup data using shadow copy

Shadow copy is a function on NTFS file system. It helps you backup your data. In this part, you must list step-by-step to enable and use shadow copy on your computer (record video include face step by step).

-Create restore point

\- <img src="assets/iaa_lab9_lenguyenthiennhan/media/image1.png" style="width:6.3in;height:2.78333in" />- System protection

<img src="assets/iaa_lab9_lenguyenthiennhan/media/image2.png" style="width:4.08333in;height:4.10224in" />

-Chọn ổ D

<img src="assets/iaa_lab9_lenguyenthiennhan/media/image3.png" style="width:5.92791in;height:2.57328in" />

-Vào configure, chọn turn on protection, đặt diskspace usage 1%

<img src="assets/iaa_lab9_lenguyenthiennhan/media/image4.png" style="width:6.3in;height:8.1875in" />

-Create

<img src="assets/iaa_lab9_lenguyenthiennhan/media/image5.png" style="width:6.3in;height:7.05347in" />

<img src="assets/iaa_lab9_lenguyenthiennhan/media/image6.png" style="width:6.3in;height:4.70625in" />

