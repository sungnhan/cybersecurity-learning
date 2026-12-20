Lab 14: MOBILE APP INVESTIGATIONS – MESSAGING

<img src="assets/frs_lab14_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:4.41736in" />

Các file có trong đường dẫn Pixel 3/data/data

<img src="assets/frs_lab14_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:1.62708in" />

- **"Pixel 3/data/data/com.android.providers.telephony/databases"** là đường dẫn đến thư mục cơ sở dữ liệu của ứng dụng điện thoại trên thiết bị Pixel 3.

- **"com.android.providers.telephony"** là một phần của Android Framework, thường chịu trách nhiệm quản lý dữ liệu về cuộc gọi, tin nhắn SMS/MMS.

**Tệp tin được liệt kê:**

- **"mmssms.db"** là tệp cơ sở dữ liệu SQLite chứa dữ liệu về tin nhắn văn bản (SMS) và tin nhắn đa phương tiện (MMS) trên thiết bị Android.

Refer to the message received at 1:04 AM UTC on February 1, 2020. Answer the following questions and include screenshots or other visual evidence to support your answers:

<img src="assets/frs_lab14_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:2.775in" />

Timestamp là 1580519040

<img src="assets/frs_lab14_lenguyenthiennhan/media/image4.png" style="width:6.5in;height:1.70972in" />

➢ Which table describes conversation?

Using table sms

<img src="assets/frs_lab14_lenguyenthiennhan/media/image5.png" style="width:5.25073in;height:2.94833in" />

➢ Who sent the message?\
+13233208934

<img src="assets/frs_lab14_lenguyenthiennhan/media/image6.png" style="width:4.75066in;height:3.2192in" />

➢ What is the message content?

Your Wire code is 172488.

Open https://account.wire.com/v/172488 to verify your number.

<img src="assets/frs_lab14_lenguyenthiennhan/media/image7.png" style="width:6.5in;height:1.98333in" />

➢ Which message app did the sender use to create the message?

com.google.android.apps.messaging

<img src="assets/frs_lab14_lenguyenthiennhan/media/image8.png" style="width:3.49007in;height:3.31296in" />

➢ Has the message been read?

Seen flag = 1

- Has been read

<img src="assets/frs_lab14_lenguyenthiennhan/media/image9.png" style="width:1.05223in;height:2.34408in" />

➢ Does the message have attachments?

No the message doesn’t have any attachments

In this lab, we have used an image file of a mobile phone. Discuss the methods and tools that

could be used to create a similar image file from a mobile device. What considerations should

be taken into account to ensure the integrity and security of the data during this process?

To create a similar image file from a mobile device, the following methods and tools can be used:

**Methods and Tools:**

- **Logical Acquisition**: Extracts specific data (e.g., messages, contacts) using tools like **Cellebrite** or **Oxygen Forensic**.

- **Physical Acquisition**: Creates a full bit-by-bit copy of the device's memory using tools like **Magnet AXIOM** or **Belkasoft**.

- **File System Acquisition**: Captures the file system structure and data using **ADB (Android Debug Bridge)** or **iTunes Backup** for iOS.

**Considerations for Integrity and Security:**

- **Data Integrity**:

  - Use **write-blockers** to prevent data modification.

  - Generate and verify **hash values (MD5/SHA-256)** before and after imaging.

- **Legal Compliance**: Follow **chain of custody** protocols for admissibility in court.

- **Device Handling**: Prevent remote wiping by **airplane mode** or **Faraday bags**.

- **Tool Reliability**: Use **certified forensic tools** to ensure consistent, repeatable results.

In the context of Android operating systems, explain the differences between AOSP apps, Google Mobile Services (GMS) apps, and third-party apps. Include specific examples of apps from eachcategory in your discussion.

In Android, apps fall into three main categories:

**1. AOSP (Android Open Source Project) Apps:**

- **Definition:** Built from the open-source Android framework, available without proprietary Google code.

- **Examples:** **Dialer**, **Messages**, **Browser**, **Calculator**.

- **Purpose:** Basic functionality without Google services.

**2. Google Mobile Services (GMS) Apps:**

- **Definition:** Proprietary Google apps requiring certification for official Android devices.

- **Examples:** **Google Play Store**, **Gmail**, **Google Maps**, **YouTube**.

- **Purpose:** Enhance user experience with Google’s ecosystem.

**3. Third-Party Apps:**

- **Definition:** Developed by independent developers or companies, available via app stores or sideloading.

- **Examples:** **Facebook**, **Spotify**, **TikTok**, **Snapchat**.

- **Purpose:** Offer additional features not natively provided by Android or Google.

