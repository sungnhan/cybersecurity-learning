Lab 11: INVESTIGATING BROWSER HISTORY

<img src="assets/frs_lab11_lenguyenthiennhan/media/image1.png" style="width:6.5in;height:2.18542in" />

- Hiển thị danh sách tệp với quyền truy cập, kích thước và thời gian chỉnh sửa.

**Các tệp quan trọng:**

- **History (135 KB):** Chứa lịch sử truy cập trang web của Chrome.

- **index.dat (245 KB):** Một tệp dữ liệu bộ nhớ cache cũ (thường được sử dụng bởi Internet Explorer nhưng có thể liên quan đến phân tích).

- **WebCacheV01.dat (33 MB):** Tệp lưu trữ bộ nhớ đệm web, có thể chứa thông tin duyệt web, cookie và dữ liệu phiên làm việc.

<img src="assets/frs_lab11_lenguyenthiennhan/media/image2.png" style="width:6.5in;height:1.97083in" />

Lệnh này áp dụng cho tất cả các tệp **Container**\* trong thư mục IE11.export.

Số dòng dữ liệu tăng lên **10,248**, cho thấy nhiều tệp chứa dữ liệu lịch sử duyệt web.

<img src="assets/frs_lab11_lenguyenthiennhan/media/image3.png" style="width:6.5in;height:6.39306in" />

Tra được lịch sử duyệt web

Discuss the security measures modern browsers use to protect user history. Which of these

measures are most effective and why?

Modern browsers use several security measures to protect user history, including:

1.  **Sandboxing** – Isolates browser processes to prevent malicious access to history.

2.  **Encryption** – Encrypts stored data to protect against unauthorized access.

3.  **Private/Incognito Mode** – Prevents history from being saved.

4.  **Same-Origin Policy (SOP)** – Blocks sites from accessing data from different origins.

5.  **Strict Site Isolation** – Keeps each site’s processes separate to prevent data leaks.

6.  **HTTPS Enforcement** – Ensures encrypted connections to prevent eavesdropping.

7.  **Tracking Protection** – Blocks third-party cookies and trackers.

**Most Effective Measures:**

- **Sandboxing & Site Isolation** effectively contain threats.

- **Encryption** protects history from local threats.

- **HTTPS & Tracking Protection** safeguard data from external attackers.

As a digital forensics expert, how can you find evidence in modern browsers?

As a digital forensics expert, you can find evidence in modern browsers by examining:

1.  **History & Cache** – Recovered from databases (e.g., History in Chrome's SQLite).

2.  **Cookies & Sessions** – Stored in Cookies files, revealing logins and tracking data.

3.  **Download Records** – Found in browser history or Downloads database.

4.  **Form Data & Autofill** – Extracted from encrypted storage.

5.  **Bookmarks & Favicons** – Indicate user interests and activity.

6.  **Local Storage & IndexedDB** – Holds web app data.

7.  **Memory Dumps** – Reveal active sessions and credentials.

8.  **DNS & Network Logs** – Show visited sites even after history deletion.

