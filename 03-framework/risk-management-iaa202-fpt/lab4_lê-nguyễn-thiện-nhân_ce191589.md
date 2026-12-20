LÊ NGUYỄN THIỆN NHÂN – CE191589

LAB 4

Perform a Qualitative Risk Assessment for an IT Infrastructure

Part 1: Risk assessment with Quantitative method

Calculate ALE:

AV: \$2,500 (Mail Server cost)

**EF:** 75% (3/4 of the data will be lost)

- SLE= AV×EF = 2500×0.75 = 1875

**ARO:** 95% (0.95 probability of attack per year)

- ALE= SLE×ARO = 1875×0.95 = \$1781.25

Conclusion:

My company should equip the security solution, If the security solution reduces the attack probability significantly, the company avoids an annual loss of \$1,781.25. And the security software just cost \$175. So we can saving (\$1781,25 - \$175).

**Template**

**Vulnerability Assessment Summary Report**

Penetration Tester: Lê Nguyễn Thiện Nhân

Organization: \[Your Organization\]

Date: 7/2/2025

Location: \[Insert Location\]

**1. EXECUTIVE SUMMARY**

The security assessment of the \[Insert System Name\] system has identified multiplevulnerabilities that could impact the confidentiality, integrity, and availability of thesystem. This report outlines the risks found using Nessus scanning, assesses their severity, and provides recommendations for remediation.

**2. INTRODUCTION**

**2.1 System Description**

\- Operating system: Windows 10 (Vmware)

\- Software: Edge, Nessus Scanner, Windows Defender

**2.2 Purpose**

The purpose of this Vulnerability Assessment Summary Report is to document security vulnerabilities discovered through Nessus scanning and recommend corrective actions to mitigate risks.

**2.3 Scope**

\- System Components: Workstation connected to the local -network (LAN) and the Internet.

\- Assessment Software: Nessus Scanner (latest version).

\- Scanning Scope:

- Vulnerabilities in the operating system (OS vulnerabilities).

- Security configuration of Windows Defender.

- Open ports analysis.

- Vulnerabilities in installed software (Chrome, Office, Adobe, etc.).

- Potential threats from malware and remote attacks.

**2.4 Structure**

- The report includes

- Threat identification

- Vulnerability identification

- Risk analysis

- Recommended corrective actions

- Documentation of results

**3. METHODOLOGY**

**3.1 Step 1: Identify Threats**

-Malware: virus, ransomware, troạn, spyware,…

-Unauthorized Access

-Data Breaches

**3.2 Step 2: Identify Vulnerabilities**

Using Nessus scanning, the following vulnerabilities were detected:

**Vulnerability 1:** SMBv1 Enabled – The outdated SMBv1 protocol is enabled, making the system vulnerable to ransomware attacks such as WannaCry.

**Vulnerability 2:** SMB Signing not required – Signing is not required on the remote SMB server. An unauthenticated, remote attacker can exploit this to conduct man-in-the-middle attacks against the SMB server.

**Vulnerability 3:** SSL Certificate Cannot Be Trusted - The server's X.509 certificate cannot be trusted. This situation can occur in three different ways, in which the chain of trust can be broken, as stated below :

\- First, the top of the certificate chain sent by the server might not be descended from a known public certificate authority. This can occur either when the top of the chain is an unrecognized, self-signed certificate, or when intermediate certificates are missing that would connect the top of the certificate chain to a known public certificate authority.

\- Second, the certificate chain may contain a certificate that is not valid at the time of the scan. This can occur either when the scan occurs before one of the certificate's 'notBefore' dates, or after one of the certificate's 'notAfter' dates.

\- Third, the certificate chain may contain a signature that either didn't match the certificate's information or could not be verified. Bad signatures can be fixed by getting the certificate with the bad signature to be re-signed by its issuer. Signatures that could not be verified are the result of the certificate's issuer using a signing algorithm that Nessus either does not support or does not recognize.

If the remote host is a public host in production, any break in the chain makes it more difficult for users to verify the authenticity and identity of the web server. This could make it easier to carry out man-in-the-middle attacks against the remote host.

**3.3 Step 3: Analyze Risk**

Each vulnerability is analyzed based on:

- Likelihood: Probability of exploitation (High/Medium/Low)

- Impact: Potential damage if exploited (High/Medium/Low)

- Risk Level: Combination of likelihood and impact

**3.4 Step 4: Identify Recommended Corrective Actions**

**Vulnerability 1 (SMBv1 Enabled):**

- **Mitigation:** Disable SMBv1 and upgrade to SMBv2 or SMBv3 to enhance security.

**Vulnerability 2 (SMB Signing not required):**

- **Mitigation**: Enforce message signing in the host's configuration. On Windows, this is found in the policy setting 'Microsoft network server: Digitally sign communications (always)'. On Samba, the setting is called 'server signing'. See the 'see also' links for further details.

**Vulnerability 3** **(SSL Certificate Cannot Be Trusted):**

- **Mitigation**: Purchase or generate a proper SSL certificate for this service.

**3.5 Step 5: Document Results**

All findings and recommendations are documented in this report for further action.

**4. RISK ASSESSMENT RESULTS**

| **Identifier** | **Source** | **Risk** | **Impact** | **Likelihood** | **Risk Level** | **Recommendation** |
|----|----|----|----|----|----|----|
| 1 | Nessus | Outdated Windows 10 Version | High | High | High | Update OS patches |
| 2 | Nessus | SMB Signing not required | High | Medium | High | Enforce message signing in the host's configuration. On Windows, this is found in the policy setting 'Microsoft network server: Digitally sign communications (always)'. On Samba, the setting is called 'server signing'. See the 'see also' links for further details. |
| 3 | Nessus | SSL Certificate Cannot Be Trusted | medium | medium | medium | Purchase or generate a proper SSL certificate for this service. |

**5. ACCREDITATION RECOMMENDATION**

Based on the findings, it is recommended that the organization implements the proposed corrective actions to mitigate identified vulnerabilities. Failure to address these risks may result in unauthorized access, data loss, or system downtime.

**6. FUTURE ENHANCEMENTS**

Future security improvements include:

- Implementing multi-factor authentication (MFA)

- Conducting regular vulnerability assessments

- Enhancing network security policies

APPENDICES

- Appendix A: Nessus Scan Report

- Appendix B: Security Patch Recommendations

- Appendix C: Risk Analysis Details

**End of Report**

**3. Part 2: Lab Assessment Questions**

**1. What is the goal or objective of an IT risk assessment?**

The goal of an IT risk assessment is to identify, evaluate, and mitigate potential security risks that could impact an organization's IT infrastructure, data, and operations. It helps determine the likelihood and impact of threats, enabling informed decisions to reduce vulnerabilities, minimize financial loss, ensure compliance, and enhance cybersecurity resilience.

**2. What was your rationale in assigning “1” risk impact/ risk factor value of “Critical” for an identified risk, threat, or vulnerability?**

Assigning a risk impact value of "Critical" (1) is based on the potential severity of consequences if the risk materializes. A risk is labeled "Critical" when it can cause significant financial loss, operational disruption, data breaches, legal penalties, or reputational damage, requiring immediate attention and mitigation to prevent catastrophic outcomes.

**3. Identify a risk mitigation solution for each of the following risk factors:**

- **User downloads and clicks on an unknown e-mail attachment –**

<!-- -->

- Implement Email Security & User Awareness Training

  \+ Deploy anti-phishing and anti-malware email filters.

  \+ Conduct security awareness training to educate users on identifying suspicious emails.

<!-- -->

- **Workstation OS has a known software vulnerability –**

<!-- -->

- Regular Patching & Endpoint Security

  \+ Implement automated OS and software updates.

  \+ Use endpoint protection solutions to detect and mitigate threats.

<!-- -->

- **Need to prevent eavesdropping on WLAN due to customer privacy data access –**

<!-- -->

- Strong Encryption & Secure Access

  \+ Enforce WPA3 encryption for Wi-Fi security.

  \+ Implement VPN for encrypted communication.

  \+ Use network segmentation to isolate sensitive data traffic.

<!-- -->

- **Weak ingress/egress traffic filtering degrades performance –**

<!-- -->

- Enhanced Firewall & Traffic Management

  \+ Deploy Next-Gen Firewalls (NGFWs) with deep packet inspection.

  \+ Implement Intrusion Prevention Systems (IPS) to filter malicious traffic.

  \+ Optimize QoS (Quality of Service) policies for traffic prioritization.

<!-- -->

- **DoS/DDoS attack from the WAN/Internet –**

<!-- -->

- DDoS Protection & Rate Limiting

  \+ Deploy DDoS mitigation services (e.g., Cloudflare, AWS Shield).

  \+ Implement rate limiting, blackhole routing, and traffic filtering.

<!-- -->

- **Remote access from home office –**

<!-- -->

- Secure VPN & Multi-Factor Authentication (MFA)

  \+ Require VPN with strong encryption (IPsec or SSL-VPN).

  \+ Enforce MFA for additional access security.

  \+ Apply Zero Trust Network Access (ZTNA) principles.

<!-- -->

- **Production server corrupts database –**

<!-- -->

- Regular Backups & Database Integrity Checks

  \+ Implement automated database backups with redundancy.

  \+ Use database integrity monitoring tools.

  \+ Apply RAID storage and failover solutions for reliability.

