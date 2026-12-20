**LAB01-IAA202**

**Lê Nguyễn Thiện Nhân – CE191589**

**Part 1: Liệt kê Risk, Thearts, Vulnerabilites của 7 vùng hạ tầng mạng  (hình 7 vùng trong  slide số 10 Lect01.pptx)**

**1. User Domain**

- **Risks:**

  - Insider threats from malicious or negligent employees

  - Social engineering attacks like phishing

  - Unauthorized access due to weak authentication

- **Threats:**

  - Phishing and spear-phishing

  - Credential theft or reuse

  - Account takeover

- **Vulnerabilities:**

  - Poor password practices (weak or shared passwords)

  - Lack of security awareness and training

  - Insufficient multi-factor authentication (MFA)

**2. Workstation Domain**

- **Risks:**

  - Malware infections (viruses, ransomware, spyware)

  - Data loss due to device theft or failure

  - Unpatched operating systems and software

- **Threats:**

  - Malware attacks (e.g., ransomware, spyware)

  - Unapproved devices or applications (shadow IT)

  - Physical theft or unauthorized access to devices

- **Vulnerabilities:**

  - Lack of endpoint protection (antivirus, anti-malware)

  - Weak encryption on hard drives

  - Lack of regular software updates/patching

  - Use of unauthorized applications

**3. LAN Domain**

- **Risks:**

  - Unauthorized access to internal networks

  - Data interception or eavesdropping (man-in-the-middle attacks)

  - Denial of Service (DoS) attacks on network services

- **Threats:**

  - ARP spoofing or IP address spoofing

  - Eavesdropping or packet sniffing

  - VLAN hopping (unauthorized access to other network segments)

- **Vulnerabilities:**

  - Lack of network segmentation

  - Weak network configurations (open ports, weak firewall rules)

  - Uncontrolled use of wireless networks

**4. LAN-to-WAN Domain**

- **Risks:**

  - Exposing sensitive data while transferring between internal and external networks

  - Attacks through unprotected or poorly configured firewalls

  - Potential unauthorized access via insecure links

- **Threats:**

  - Man-in-the-middle attacks (intercepting data)

  - Data exfiltration or injection

  - Firewall and routing protocol vulnerabilities

- **Vulnerabilities:**

  - Weak or misconfigured firewalls and routers

  - Insufficient encryption on traffic between LAN and WAN

  - Lack of monitoring of traffic leaving the network

**5. WAN Domain**

- **Risks:**

  - Loss of connection or service outages affecting business operations

  - Exposure to external threats such as hackers and cybercriminals

  - Data interception during transmission between sites

- **Threats:**

  - Distributed Denial-of-Service (DDoS) attacks

  - BGP (Border Gateway Protocol) hijacking

  - Data breaches due to insecure communication protocols

- **Vulnerabilities:**

  - Unsecured communication channels (e.g., unsecured VPNs)

  - Lack of redundancy and failover capabilities

  - Inadequate encryption on wide area network (WAN) links

**6. Remote Access Domain**

- **Risks:**

  - Unauthorized access from external locations

  - Insecure remote desktop protocols (RDP)

  - Loss of control over remote devices

- **Threats:**

  - VPN vulnerabilities or improper configurations

  - Phishing or social engineering targeting remote employees

  - Exploitation of unpatched software on remote devices

- **Vulnerabilities:**

  - Weak or absent MFA for remote access

  - Insecure VPNs or RDP configurations

  - Unpatched remote access software

**7. System/Application Domain**

- **Risks:**

  - Exploits targeting application vulnerabilities

  - Data breaches due to application flaws

  - Misconfigurations of servers or databases leading to vulnerabilities

- **Threats:**

  - SQL injection, cross-site scripting (XSS), and other web application attacks

  - Buffer overflow or zero-day vulnerabilities

  - Insider attacks targeting application data

- **Vulnerabilities:**

  - Unpatched systems and applications

  - Poor input validation in web applications

  - Weak authentication mechanisms or insecure APIs

**Part 2: Dựa vào bảng điền vào bảng tên vùng bị ảnh hưởng (tham khảo 7 vùng hạ tầng mạng trong  slide số 10 Lect01.pptx)**

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 56%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>ID</strong></p></th>
<th style="text-align: center;"><p><strong>Risk – Threat – Vulnerability</strong></p></th>
<th style="text-align: center;"><p><strong>Primary Domain Impacted</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><ol type="1">
<li></li>
</ol></td>
<td><p>Unauthorized access from public Internet</p></td>
<td><p>LAN-to-WAN Domain</p></td>
</tr>
<tr>
<td><ol start="2" type="1">
<li></li>
</ol></td>
<td><p>User destroys data in application and deletes all files</p></td>
<td><p>User Domain</p></td>
</tr>
<tr>
<td><ol start="3" type="1">
<li></li>
</ol></td>
<td><p>Hacker penetrates your IT infrastructure and gains access to your internal network</p></td>
<td><p>LAN Domain</p></td>
</tr>
<tr>
<td><ol start="4" type="1">
<li></li>
</ol></td>
<td><p>Intra-office employee romance gone bad</p></td>
<td><p>User Domain</p></td>
</tr>
<tr>
<td><ol start="5" type="1">
<li></li>
</ol></td>
<td><p>Fire destroys primary data center</p></td>
<td><p>System/Application Domain</p></td>
</tr>
<tr>
<td><ol start="6" type="1">
<li></li>
</ol></td>
<td><p>Communication circuit outages</p></td>
<td><p>WAN Domain</p></td>
</tr>
<tr>
<td><ol start="7" type="1">
<li></li>
</ol></td>
<td><p>Workstation OS has a known software vulnerability</p></td>
<td><p>Workstation Domain</p></td>
</tr>
<tr>
<td><ol start="8" type="1">
<li></li>
</ol></td>
<td><p>Unauthorized access to organization-owned workstations</p></td>
<td><p>User Domain</p></td>
</tr>
<tr>
<td><ol start="9" type="1">
<li></li>
</ol></td>
<td><p>Loss of production data</p></td>
<td><p>System/Application Domain</p></td>
</tr>
<tr>
<td><ol start="10" type="1">
<li></li>
</ol></td>
<td><p>Denial of service attack on organization email server</p></td>
<td><p>System/Application Domain</p></td>
</tr>
<tr>
<td><ol start="11" type="1">
<li></li>
</ol></td>
<td><p>Remote communications from home office</p></td>
<td><p>Remote Access Domain</p></td>
</tr>
<tr>
<td><ol start="12" type="1">
<li></li>
</ol></td>
<td><p>LAN server OS has a known software vulnerability</p></td>
<td><p>LAN Domain</p></td>
</tr>
<tr>
<td><ol start="13" type="1">
<li></li>
</ol></td>
<td><p>User downloads an unknown email attachment</p></td>
<td><p>User Domain</p></td>
</tr>
<tr>
<td><ol start="14" type="1">
<li></li>
</ol></td>
<td><p>Workstation browser has software vulnerability</p></td>
<td><p>Workstation Domain</p></td>
</tr>
<tr>
<td><ol start="15" type="1">
<li></li>
</ol></td>
<td><p>Service provider has a major network outage</p></td>
<td><p>WAN Domain</p></td>
</tr>
<tr>
<td><ol start="16" type="1">
<li></li>
</ol></td>
<td><p>Weak ingress/egress traffic filtering degrades performance</p></td>
<td><p>LAN-to-WAN Domain</p></td>
</tr>
<tr>
<td><ol start="17" type="1">
<li></li>
</ol></td>
<td><p>User inserts CDs and USB hard drives with personal photos, music, and videos on organization-owned computers</p></td>
<td><p>Workstation Domain</p></td>
</tr>
<tr>
<td><ol start="18" type="1">
<li></li>
</ol></td>
<td><p>VPN tunneling between remote computer and ingress/egress router</p></td>
<td><p>Remote Access Domain</p></td>
</tr>
<tr>
<td><ol start="19" type="1">
<li></li>
</ol></td>
<td><p>WLAN access points are needed for LAN connectivity within a warehouse</p></td>
<td><p>LAN Domain</p></td>
</tr>
<tr>
<td><ol start="20" type="1">
<li></li>
</ol></td>
<td><p>Need to prevent rogue users from unauthorized WLAN access</p></td>
<td><p>LAN Domain</p></td>
</tr>
</tbody>
</table>

**Part 3: Lập bảng phân tích mức độ ưu tiên các rủi ro, mối đe dọa, và lỗ hổng dựa trên Tác động (Impact: H/M/L) và Khả năng xảy ra (Likelihood: H/M/L), Ưu tiên xử lý (Priority: 1, 2, 3, 4) cho các sự kiện trong part 2 theo template**

<table>
<colgroup>
<col style="width: 17%" />
<col style="width: 23%" />
<col style="width: 18%" />
<col style="width: 21%" />
<col style="width: 18%" />
</colgroup>
<thead>
<tr>
<th><p><strong>ID</strong></p></th>
<th><p><strong>Risk – Threat – Vulnerability</strong></p></th>
<th><p><strong>Impact (H/M/L)</strong></p></th>
<th><p><strong>Likelihood (H/M/L)</strong></p></th>
<th><p><strong>Priority (1, 2, 3, 4)</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><ol type="1">
<li></li>
</ol></td>
<td><p>Unauthorized access from public Internet</p></td>
<td><p>H</p></td>
<td><p>H</p></td>
<td><p>1</p></td>
</tr>
<tr>
<td><ol start="2" type="1">
<li></li>
</ol></td>
<td><p>User destroys data in application and deletes all files</p></td>
<td><p>H</p></td>
<td><p>M</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="3" type="1">
<li></li>
</ol></td>
<td><p>Hacker penetrates your IT infrastructure and gains access to your internal network</p></td>
<td><p>H</p></td>
<td><p>H</p></td>
<td><p>1</p></td>
</tr>
<tr>
<td><ol start="4" type="1">
<li></li>
</ol></td>
<td><p>Intra-office employee romance gone bad</p></td>
<td><p>M</p></td>
<td><p>L</p></td>
<td><p>4</p></td>
</tr>
<tr>
<td><ol start="5" type="1">
<li></li>
</ol></td>
<td><p>Fire destroys primary data center</p></td>
<td><p>H</p></td>
<td><p>L</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="6" type="1">
<li></li>
</ol></td>
<td><p>Communication circuit outages</p></td>
<td><p>M</p></td>
<td><p>M</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="7" type="1">
<li></li>
</ol></td>
<td><p>Workstation OS has a known software vulnerability</p></td>
<td><p>H</p></td>
<td><p>M</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="8" type="1">
<li></li>
</ol></td>
<td><p>Unauthorized access to organization-owned workstations</p></td>
<td><p>H</p></td>
<td><p>M</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="9" type="1">
<li></li>
</ol></td>
<td><p>Loss of production data</p></td>
<td><p>H</p></td>
<td><p>H</p></td>
<td><p>1</p></td>
</tr>
<tr>
<td><ol start="10" type="1">
<li></li>
</ol></td>
<td><p>Denial of service attack on organization email server</p></td>
<td><p>M</p></td>
<td><p>M</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="11" type="1">
<li></li>
</ol></td>
<td><p>Remote communications from home office</p></td>
<td><p>M</p></td>
<td><p>L</p></td>
<td><p>4</p></td>
</tr>
<tr>
<td><ol start="12" type="1">
<li></li>
</ol></td>
<td><p>LAN server OS has a known software vulnerability</p></td>
<td><p>H</p></td>
<td><p>M</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="13" type="1">
<li></li>
</ol></td>
<td><p>User downloads an unknown email attachment</p></td>
<td><p>M</p></td>
<td><p>H</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="14" type="1">
<li></li>
</ol></td>
<td><p>Workstation browser has software vulnerability</p></td>
<td><p>M</p></td>
<td><p>M</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="15" type="1">
<li></li>
</ol></td>
<td><p>Service provider has a major network outage</p></td>
<td><p>M</p></td>
<td><p>M</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="16" type="1">
<li></li>
</ol></td>
<td><p>Weak ingress/egress traffic filtering degrades performance</p></td>
<td><p>M</p></td>
<td><p>H</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="17" type="1">
<li></li>
</ol></td>
<td><p>User inserts CDs and USB hard drives with personal photos, music, and videos on organization-owned computers</p></td>
<td><p>M</p></td>
<td><p>M</p></td>
<td><p>3</p></td>
</tr>
<tr>
<td><ol start="18" type="1">
<li></li>
</ol></td>
<td><p>VPN tunneling between remote computer and ingress/egress router</p></td>
<td><p>H</p></td>
<td><p>M</p></td>
<td><p>2</p></td>
</tr>
<tr>
<td><ol start="19" type="1">
<li></li>
</ol></td>
<td><p>WLAN access points are needed for LAN connectivity within a warehouse</p></td>
<td><p>M</p></td>
<td><p>L</p></td>
<td><p>4</p></td>
</tr>
<tr>
<td><ol start="20" type="1">
<li></li>
</ol></td>
<td><p>Need to prevent rogue users from unauthorized WLAN access</p></td>
<td><p>M</p></td>
<td><p>H</p></td>
<td><p>2</p></td>
</tr>
</tbody>
</table>

