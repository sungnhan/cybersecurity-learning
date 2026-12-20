**LAB 10**

**Create a CIRT Response Plan for a Typical IT Infrastructurecture**

**Object of LAB10:**

- Relate how a CIRT plan can help mitigate risks found within the seven domains of a typical IT infrastructure

- Identify where CIRT monitoring and security operations tasks occur throughout an IT infrastructure

- Identify security controls and security countermeasures to mitigate risk throughout the IT infrastructure and to aid in security incident response

- Create a CIRT response plan using the 6-step incident response methodology using the Mock IT Infrastructure

# Part 1: Create a CIRT Response Plan for a Typical IT Infrastructure

Your CIRT response plan must address one of the following:

- Internet ingress/egress Headquarters departmental VLANs on LAN Switch 1 and 2 with clear-text privacy data.

- Remote branch office locations connected through the WAN.

- Data center/server farm.

<img src="assets/iaa_lab10_lenguyenthiennhan/media/image1.png" style="width:6.3in;height:4.03403in" />

For one of the above CIRT response plan items, build a CIRT response plan approach according to the defined 6-step methodology unique to the risks associated with the item:

**Step 1 – Preparation:** To address computer/security incident response for remote branch office locations connected through the WAN, the following tools, applications, laptops, and communication devices are required:

1.  **Security Tools:**

    1.  Firewalls (Cisco ASA 5505)

    2.  Intrusion Detection/Prevention Systems (IDS/IPS)

    3.  Endpoint Detection and Response (EDR) tools

    4.  Log Management and SIEM systems

2.  **Applications:**

    1.  Antivirus and Anti-malware software

    2.  Network Monitoring Tools (e.g., SolarWinds, Wireshark)

    3.  Secure Communication Applications (e.g., encrypted email, secure messaging apps)

3.  **Laptops and Communication Devices:**

    1.  Incident Response Laptops with forensic tools

    2.  Secure VPN for remote access

    3.  Mobile phones with encrypted communication capability

**Step 2 – Identification:** When an incident is reported, it must be identified, classified, and documented. The following steps are crucial:

- **Validating the Incident:**

  - Verify alerts from IDS/IPS and firewall logs.

  - Cross-reference with SIEM logs for anomaly detection.

- **Identifying the Nature of the Incident:**

  - Determine whether the event is a DoS attack, malware infection, or unauthorized access.

  - Classify the incident severity level.

- **Protecting the Evidence:**

  - Preserve logs, network captures, and any affected system snapshots.

  - Follow chain-of-custody procedures.

- **Logging and Reporting:**

  - Document timestamps, affected systems, and response actions.

  - Notify relevant stakeholders (IT management, legal, compliance).

**Step 3 – Containment:** To limit the scope and magnitude of the incident:

- **Network Isolation:**

  - Segment the affected branch location or VLAN.

  - Disable affected ports on LAN Switch 1 and 2.

- **Blocking Malicious Traffic:**

  - Implement firewall rules to block IPs and domains linked to the attack.

- **Endpoint Containment:**

  - Disconnect infected machines from the network.

**Step 4 – Eradication:** To remove the incident and its effects:

- **Malware Removal:**

  - Run antivirus/anti-malware scans on all affected systems.

  - Reimage machines if needed.

- **Patch Management:**

  - Apply security patches and updates to prevent reinfection.

- **Vulnerability Management:**

  - Perform vulnerability scans to ensure no residual weaknesses.

**Step 5 – Recovery:** Restoring normal operations includes:

- **Restoration of Services:**

  - Reconnect sanitized systems to the network.

  - Restore data from backups where necessary.

- **Validation:**

  - Monitor network traffic for any anomalies post-recovery.

- **Recovery Time Objective (RTO):**

  - RTO for branch office recovery is set to **4 hours** to minimize business impact.

  - Justification: Remote office operations can tolerate minimal downtime without affecting critical business functions.

**Step 6 – Post-Mortem Review:** Post-incident analysis ensures continuous improvement:

- **Incident Report:**

  - Document the timeline, root cause, response actions, and impact assessment.

- **Lessons Learned:**

  - Identify gaps in the response process.

  - Propose security policy updates.

- **Security Countermeasures:**

  - Implement improved firewall rules.

  - Enhance employee training on cybersecurity awareness.

- **Configuration Management:**

  - Update network diagrams and asset inventories to reflect changes made during the response.

