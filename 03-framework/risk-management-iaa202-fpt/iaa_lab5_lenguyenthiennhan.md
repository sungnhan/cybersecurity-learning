**LÊ NGUYỄN THIỆN NHÂN**

**LAB 5**

**Identify Threats and Vulnerabilities in an IT Infrastructure**

**Object of LAB5:**

- Review a ZeNmap GUI (Nmap) network discovery and port scanning report and a Nessus® software vulnerability report from a risk management perspective

- Identify hosts, operating systems, services, applications, and open ports on devices from the ZeNmap GUI (Nmap) scan report from a risk management perspective

- Identify critical, major, and minor software vulnerabilities from the Nessus® vulnerability assessment scan report

- Assess the exploit potential of the identified software vulnerabilities by conducting a high-level risk impact by visiting the Common Vulnerabilities & Exposures (CVE) online listing of software vulnerabilities at <http://cve.mitre.org/>

- Craft an executive summary prioritizing the identified critical and major threats and vulnerabilities and their risk impact on the IT organization

# Required Setup and Tools

Students will need access to the Internet to correlate found software vulnerabilities on the IT infrastructure with the Common Vulnerabilities and Exposures (CVE) online listing located at: <http://cve.mitre.org/>.

# Part 1: Using ZeNmap GUI (Nmap)

Review the ZeNmap GUI (Nmap) network discovery and vulnerability assessment scan report and identify the following:

**1. Date and Time Stamp of the Nmap Host Scan**

- The scan started at: **2025-02-14 00:21 SE Asia Standard Time**

**2. Total Tests or Scripts Ran During the Scan**

- **157** NSE (Nmap Scripting Engine) scripts were loaded for scanning.

**3. Open Ports Discovered in the SYN Stealth Scan**

- **5 open ports** were detected on the targeted host.

**4. Open Ports on the Targeted Host**

- **135/tcp** – Microsoft Windows RPC

- **139/tcp** – NetBIOS Session Service

- **445/tcp** – Microsoft SMB (Server Message Block)

- **902/tcp** – VMware Authentication Daemon (SSL)

- **912/tcp** – VMware Authentication Daemon

**5. Services/Applications on the Targeted Host**

- **135/tcp** → msrpc (Microsoft Windows RPC)

- **139/tcp** → netbios-ssn (NetBIOS session service)

- **445/tcp** → microsoft-ds? (Possibly SMB file sharing)

- **902/tcp** → ssl/vmware-auth (VMware Authentication Daemon 1.10)

- **912/tcp** → vmware-auth (VMware Authentication Daemon 1.0)

**6. MAC Layer Address of the Targeted Host**

- The scan does **not** display the MAC address because it was performed on a local network without an ARP scan.

**7. OS Loaded on the Targeted Host**

- **Microsoft Windows 10 or 11**

- Detected OS versions: **Windows 10 1607 - Windows 11 23H2**

**8. Router Hops to the Targeted Host**

- **0 hops** (The target is within the same local network).

**9. Risk, Threats, or Vulnerabilities Found**

- **SMB (Port 445) is open** → Potential risk if SMBv1 is enabled, as it can be exploited by ransomware (e.g., WannaCry, EternalBlue).

- **RPC (Port 135) is open** → Can be exploited for remote code execution.

- **NetBIOS (Port 139) is open** → May expose sensitive data about network shares if not properly secured.

- **VMware Authentication Daemon (Ports 902, 912) is open** → May allow remote access to virtual machines if not properly configured.

- **SMB Signing is enabled but not required** → May allow MITM (Man-in-the-Middle) attacks.

**10. Verifying the OS, Software, and Security Updates**

To confirm if the OS, software, and applications are up to date:

- **For Windows Updates:**

  - Open **Settings** → **Update & Security** → **Windows Update** → Check for updates.

  - Ensure SMBv1 is disabled for security.

- **For VMware Authentication Daemon:**

  - Check VMware’s official site for the latest security patches: https://www.vmware.com/security/advisories.html

- **For Nmap Identified Services:**

  - Run systeminfo in CMD to check Windows version and build.

  - Run wmic qfe list brief /format:table to check installed patches.

  - Use Get-WindowsUpdate (via PowerShell) to fetch available updates.

  - Verify SMB version using: Get-SmbServerConfiguration \| Select EnableSMB1Protocol, EnableSMB2Protocol.

# Part 2: Using Nessus

Review the Nessus vulnerability assessment scan report and identify the following:

**Date and Time Stamp of the Nessus Host Scan**

- **Start Time:** Today at **12:23 AM**

- **End Time:** Today at **12:29 AM**

- **Total Elapsed Time:** **7 minutes**

**2. Total Vulnerabilities Found Per Host**

- **23 vulnerabilities** detected in total.

**3. Breakdown of Vulnerabilities by Severity**

- **Medium Severity:** 1 vulnerability (SMB Signing Not Required, CVSS 5.3).

- **Info-Level Vulnerabilities:** 22 vulnerabilities.

- **No Critical or High vulnerabilities detected.**

**4. Specific Information Obtained Regarding the Targeted Host**

- **Name:**

- **Operating System:** Windows 11

**5. Risk, Threats, or Vulnerabilities Identified**

- **SMB Signing Not Required (Medium, CVSS 5.3)** → This can expose the system to **MITM (Man-in-the-Middle) attacks**.

- **Multiple SMB Issues** → Possible misconfigurations or outdated versions that might expose the system to exploits like **EternalBlue (MS17-010)**.

- **SSL/TLS Multiple Issues** → The system may have weak encryption protocols or outdated SSL/TLS configurations, making it vulnerable to interception.

- **HTTP Issues** → Potential web-based vulnerabilities that may expose information or lead to exploits.

- **Netstat Portscanner (SSH) Detected** → Indicates that scanning tools were identified, possibly exposing open services.

- **DCE Services Enumeration** → Can expose remote procedure call (RPC) services, potentially leading to privilege escalation.

<!-- -->

- What must you do to confirm or verify if the identified OS, software, application has the latest release and/or software updates and patches?

To confirm if the OS, software, and applications are up to date:

- **For Windows Updates:**

  - Open **Settings** → **Update & Security** → **Windows Update** → Check for updates.

  - Ensure SMBv1 is disabled for security.

- **For VMware Authentication Daemon:**

  - Check VMware’s official site for the latest security patches: https://www.vmware.com/security/advisories.html

- **For Nmap Identified Services:**

  - Run systeminfo in CMD to check Windows version and build.

  - Run wmic qfe list brief /format:table to check installed patches.

  - Use Get-WindowsUpdate (via PowerShell) to fetch available updates.

  - Verify SMB version using: Get-SmbServerConfiguration \| Select EnableSMB1Protocol, EnableSMB2Protocol.

# Part 3: Lab Assessment Questions

1.  What are the differences between ZeNmap GUI (Nmap) and Nessus?

    ZeNmap GUI (which is the graphical interface for **Nmap**) and **Nessus** are both popular network security tools, but they serve different purposes and have distinct functionalities. Here’s a comparison of the two:

    **1. Purpose**

- **ZeNmap (Nmap)**: Primarily a **network scanning** and **port scanning** tool used for network discovery and security auditing.

- **Nessus**: A **vulnerability scanner** that identifies security weaknesses, misconfigurations, and potential exploits in systems.

  **2. Type of Scanning**

<!-- -->

- **ZeNmap (Nmap)**:

  - Focuses on **host discovery**, **port scanning**, **OS detection**, and **service/version enumeration**.

  - Helps in **mapping a network** and understanding the attack surface.

  - Uses different scanning techniques like TCP SYN scan, UDP scan, and OS fingerprinting.

- **Nessus**:

  - Scans for **vulnerabilities** (e.g., outdated software, weak passwords, and configuration issues).

  - Can detect **CVE (Common Vulnerabilities and Exposures)** and exploits.

  - Includes **compliance checks** (e.g., PCI DSS, CIS benchmarks).

  **3. Output & Reporting**

<!-- -->

- **ZeNmap (Nmap)**:

  - Produces **detailed network topology** and service reports.

  - Outputs are mostly in raw format, requiring **manual analysis**.

  - Supports XML, plain text, and HTML output.

- **Nessus**:

  - Generates **detailed security reports** with **risk ratings** and **remediation suggestions**.

  - Provides vulnerability scoring using **CVSS (Common Vulnerability Scoring System)**.

  - Supports **automated report generation**.

  **4. Usage & Target Users**

<!-- -->

- **ZeNmap (Nmap)**:

  - Used by **network administrators, penetration testers**, and **red teamers**.

  - Good for **network reconnaissance** before conducting further security assessments.

  - Requires **manual interpretation** of results.

- **Nessus**:

  - Used by **security analysts, compliance teams, and IT auditors**.

  - More user-friendly with pre-built templates and automated scanning.

  - Ideal for **regular security assessments and compliance checks**.

  **5. Cost & Licensing**

<!-- -->

- **ZeNmap (Nmap)**:

  - **Free and open-source**.

  - Can be used without restrictions.

- **Nessus**:

  - **Commercial product** (paid license required for full functionality).

  - Offers a free **Nessus Essentials** version (limited to 16 IPs).

  **6. Customization & Extensibility**

<!-- -->

- **ZeNmap (Nmap)**:

  - Highly **customizable** with **Nmap Scripting Engine (NSE)** for advanced scanning.

  - Can integrate with tools like **Metasploit**.

- **Nessus**:

  - Provides **built-in vulnerability checks** but limited scripting customization.

  - Can integrate with **SIEMs and security platforms**.

2.  How many total scripts (i.e., test scans) does the Intense Scan using ZenMap GUI perform?

 Tổng số scripts trong Nmap: **600+ (tùy phiên bản)**.

 Số scripts chạy trong **Intense Scan**: **\~50-100 scripts** (tùy vào mục tiêu).

3.  While Nessus provides suggestions for remediation steps, what else does Nessus provide that can help you assess the risk impact of the identified software vulnerability?

    Nessus provides several key features to help assess the **risk impact** of identified software vulnerabilities beyond just **remediation steps**. Here are some of the most important ones:

    **🔹 1. CVSS Score (Common Vulnerability Scoring System)**

- Nessus assigns a **CVSS (Common Vulnerability Scoring System) score** to each vulnerability.

- The score ranges from **0 to 10**, indicating the severity:

  - **Low (0.0 - 3.9)** – Minimal impact

  - **Medium (4.0 - 6.9)** – Moderate risk

  - **High (7.0 - 8.9)** – Significant risk

  - **Critical (9.0 - 10.0)** – Severe risk

- Helps prioritize which vulnerabilities need urgent attention.

  **🔹 2. Vulnerability Details & Plugin Information**

<!-- -->

- Provides **detailed descriptions** of each vulnerability, including:

  - Affected software versions.

  - How the vulnerability can be **exploited**.

  - Links to **official advisories** (e.g., CVE, NIST, vendor patches).

  - The specific Nessus **plugin** that detected it.

  **🔹 3. Exploitability & Threat Intelligence**

<!-- -->

- **Exploit Availability:** Nessus shows if an exploit exists (e.g., from Metasploit, Exploit-DB).

- **Exploitability Ease:** Indicates whether the vulnerability can be **easily exploited** or requires advanced skills.

- **Exploit Framework Links:** If a public exploit is available, Nessus provides direct links.

  **🔹 4. Risk Scoring & Asset Prioritization**

<!-- -->

- Nessus can **correlate vulnerabilities** with business-critical assets.

- Assigns **risk levels** based on:

  - Asset importance (e.g., a web server vs. a personal laptop).

  - Vulnerability severity.

  - Exploitability likelihood.

  **🔹 5. Patch & Mitigation Recommendations**

<!-- -->

- **Patch Management:** Nessus provides links to official **vendor patches**.

- **Temporary Mitigations:** If a patch isn’t available, Nessus suggests **alternative defenses** (e.g., firewall rules, configuration changes).

  **🔹 6. Compliance & Regulatory Impact**

<!-- -->

- Nessus evaluates compliance with **security standards** like:

  - **PCI DSS** (Payment Card Industry Data Security Standard).

  - **HIPAA** (Health Insurance Portability and Accountability Act).

  - **CIS Benchmarks**.

- Highlights vulnerabilities that could cause **non-compliance issues**.

  **🔹 7. Historical Tracking & Trending Analysis**

<!-- -->

- Nessus stores past scan results, allowing you to track **risk trends over time**.

- Helps in evaluating **whether fixes have been applied effectively**.

  **🔹 8. Custom Reports & Risk Dashboards**

<!-- -->

- Nessus provides **customizable reports** with:

  - Risk scores.

  - Vulnerability heatmaps.

  - Patch status overviews.

- Security teams can **prioritize threats based on business risk**.

4.  If Nessus provides a pointer in the vulnerability assessment scan report to look up CVE-2019-1291 when using the CVE search listing, specify what this CVE is, what the potential exploits are, and assess the severity of the vulnerability.

    **Analysis of CVE-2019-1291**

    **1. What is CVE-2019-1291?**

    CVE-2019-1291 is a **Remote Code Execution (RCE) vulnerability** in the **Windows Remote Desktop Client**. This vulnerability occurs when a user connects to a malicious RDP server controlled by an attacker. If successfully exploited, the attacker can execute arbitrary code on the victim’s system without requiring special privileges.

- **Affected Systems:**

  - Windows 7

  - Windows 8.1

  - Windows 10

  - Windows Server 2012, 2016, 2019

  **2. Potential Exploits**

  This vulnerability can be exploited through the following scenario:

1.  An attacker sets up a **malicious Remote Desktop (RDP) server**.

2.  The victim is tricked into connecting to this server (e.g., via phishing emails or social engineering).

3.  Once connected, the malicious server sends a **crafted payload** that exploits the vulnerability in the Remote Desktop Client.

4.  If the exploit is successful, the attacker can execute arbitrary code on the victim’s machine, install malware, or gain full control over the system.

- **Are there public exploits available?**

  - As of now, no public exploits have been reported in Metasploit or Exploit-DB. However, attackers can develop private exploits based on vulnerability research.

**3. Severity Assessment**

CVE-2019-1291 has been assigned a **CVSS v3.1 score of 8.8 (High Severity)**. Below is a detailed breakdown:

<table style="width:92%;">
<colgroup>
<col style="width: 37%" />
<col style="width: 23%" />
<col style="width: 31%" />
</colgroup>
<thead>
<tr>
<th><p>Factor</p></th>
<th><p>Value</p></th>
<th><p>Explanation</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Attack Vector (AV)</p></td>
<td><p>Network</p></td>
<td><p>Can be exploited remotely over the internet.</p></td>
</tr>
<tr>
<td><p>Attack Complexity (AC)</p></td>
<td><p>Low</p></td>
<td><p>Easy to exploit without special conditions.</p></td>
</tr>
<tr>
<td><p>Privileges Required (PR)</p></td>
<td><p>None</p></td>
<td><p>No authentication or privileges required.</p></td>
</tr>
<tr>
<td><p>User Interaction (UI)</p></td>
<td><p>Required</p></td>
<td><p>The victim must connect to the malicious RDP server.</p></td>
</tr>
<tr>
<td><p>Confidentiality (C)</p></td>
<td><p>High</p></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:28%;">
<colgroup>
<col style="width: 28%" />
</colgroup>
<thead>
<tr>
<th>Attackers can steal sensitive data.</th>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><table style="width:15%;">
<colgroup>
<col style="width: 15%" />
</colgroup>
<thead>
<tr>
<th><strong>Integrity (I)</strong></th>
</tr>
</thead>
<tbody>
</tbody>
</table>
<table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table></td>
<td><p>High</p></td>
<td><p>Attackers can modify system data.</p></td>
</tr>
<tr>
<td><table style="width:20%;">
<colgroup>
<col style="width: 20%" />
</colgroup>
<thead>
<tr>
<th><strong>Availability (A)</strong></th>
</tr>
</thead>
<tbody>
</tbody>
</table>
<table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table></td>
<td><p>High</p></td>
<td><p>Can cause system crashes or denial of service.</p></td>
</tr>
</tbody>
</table>

5.  **Mitigation & Remediation**

    **Apply Security Updates:**

- Microsoft has released a security patch to fix this vulnerability.

- Users should update Windows via **Windows Update** or download the patch from the **Microsoft Security Update Guide.**

  **Temporary Mitigation Measures:**

<!-- -->

- Do not connect to untrusted RDP servers.

- Block **port 3389 (RDP)** from unauthorized sources.

- Enable **Network Level Authentication (NLA)** to require authentication before establishing an RDP connection.

