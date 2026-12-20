# 05 — Memory & Network Forensics

> **Week 5** | **Goal:** Analyse volatile evidence from RAM using Volatility 3 and reconstruct network behaviour from packet captures and infrastructure logs.

---

## Key Topics to Cover

### A. Memory Forensics
- Volatile memory acquisition (tools, minimal footprint, alignment with ACPO Principles 2 & 3)
- Analysing running and hidden processes (`pslist`, `pstree`, `psscan`)
- Identifying injected or malicious code (`malfind`, loaded DLLs, handles)
- Examining active and recently closed network connections (`netscan`)
- Extracting credentials and encryption keys (including modern OS constraints and assumptions)
- In-memory registry artefacts and command-line history
- Hands-on analysis with **Volatility 3**

### B. Network Forensics
- Packet capture (`.pcap` / `.pcapng`) examination in **Wireshark**
- Firewall, proxy, web server, DNS, and DHCP logs
- Reconstructing network sessions (TCP/HTTP/TLS streams, object extraction)
- Identifying Indicators of Compromise (IOCs: IPs, domains, hashes, User-Agents, C2 beaconing)
- Cross-source timeline correlation (host + memory + network)

---

## 1. Summary in My Own Words (Understand)

- **Why is disk forensics alone insufficient without memory and network forensics?**
  - *(Write your explanation: consider fileless malware, in-memory encryption keys, lateral movement, and data exfiltration.)*

### Volatility 3 Reference Table (fill in from hands-on lab work)

| Volatility 3 Plugin | What It Inspects | Anomalies / Indicators to Look For |
|---|---|---|
| `windows.info` | | |
| `windows.pslist` / `pstree` / `psscan` | | |
| `windows.netscan` | | |
| `windows.cmdline` | | |
| `windows.malfind` | | |
| `windows.filescan` / `dumpfiles` | | |

---

## 2. Core Mechanics & Assumptions (How & Assumptions)

- **`pslist` vs. `psscan`:** Why can a hidden process (e.g., via DKOM/rootkit) disappear from `pslist` yet still appear in `psscan`?
- **DHCP & NAT in Network Forensics:** Why is an IP address in a web server log insufficient to identify a specific host without DHCP/NAT logs and synchronised time (`NTP`)?

---

## 3. Hands-On Lab Notes (Implement & Analyse)

- **Safe lab ideas:**
  - *Memory:* Analyse an authorised sample memory dump (e.g., Volatility Foundation samples, CyberDefenders, or Blue Team Labs Online) with **Volatility 3**.
  - *Network:* Inspect a public training PCAP from **Malware-Traffic-Analysis.net** in **Wireshark** (filter DNS, HTTP, TLS SNI, and export transferred objects).
- **Lab Log Links:** *(e.g. `labs/lab-04-volatility-memory.md`, `labs/lab-05-wireshark-pcap.md`)*

---

## 4. Attacker Perspective & Limitations (Attack & Limitations)

- **Encrypted traffic (`HTTPS`/`TLS`, `DoH`, VPN/Tor):** When packet payloads are encrypted, what *metadata* remains useful to a network forensic investigator?
- **Clock skew:** How can unsynchronised clocks across firewalls, DHCP servers, and endpoints distort timeline correlation?

---

## 5. Self-Check Questions (Active Recall)

1. Name three types of forensic evidence that may exist in RAM but never be written to disk.
2. Why is it often necessary to correlate **DNS logs**, **DHCP logs**, and **PCAP/firewall logs** during a data exfiltration investigation?
3. Give an example of an abnormal parent–child process relationship in `pstree` that indicates potential compromise.
