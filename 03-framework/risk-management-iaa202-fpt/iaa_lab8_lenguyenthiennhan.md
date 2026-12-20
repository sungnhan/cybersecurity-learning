**LAB 8**

**Develop an Outline for a Business Continuity Plan for an IT Infrastructure**

**Object of LAB8:**

- Define the goals and purpose of a Business Continuity Plan (BCP) for an IT infrastructure

- Align the Business Impact Analysis to define the scope of their BCP for an IT infrastructure

- Identify the major parts of a BCP unique to their scenario and IT infrastructure

- Develop a BCP outline for a given scenario and vertical industry

# Part 1: Perform a Business Impact Analysis for an IT Infrastructure

<img src="assets/iaa_lab8_lenguyenthiennhan/media/image1.png" style="width:6.3in;height:3.07986in" />

1.  Create an outline of BCP sections and sub-topics that apply to the Mock IT infrastructure. Include these topics in your outline:

    1.  **Initiation of the** BCP (introduction, definitions, relevant policy statements, BCP organizational structure, BCP declaration, BCP communications, and information sharing)

 **Introduction**

- Purpose: Ensure the continuity of IT services in case of disruptions.

- Scope: Covers network infrastructure, virtualization, remote access, and WAN connectivity.

 **Definitions**

- Business Continuity Plan (BCP), Disaster Recovery Plan (DRP), Recovery Time Objective (RTO), Recovery Point Objective (RPO), etc.

 **Relevant Policies**

- IT security policies, data backup policies, disaster response protocols.

 **BCP Organizational Structure**

- Roles: IT administrators, network engineers, security teams, instructors, and students.

 **BCP Declaration**

- Official statement of commitment to business continuity planning.

 **BCP Communications and Information Sharing**

- Notification procedures in case of an outage.

  1.  **Business Impact Analysis** (risk assessment and analysis prioritizing business functions and operations aligned to IT systems, applications, and resources).

 **Risk Assessment**

- Network failure, cyberattacks, power outages, hardware/software failures.

 **Prioritization of Business Functions**

- **Critical Systems**:

  - **Virtualized Server Farm** (Linux, FTP, Web, E-commerce, DHCP, Windows Apps).

  - **LAN & WAN Connectivity** (Catalyst 2960 switches, Cisco 2811 router).

  - **Remote Access Services** for instructors and students.

- **Non-Critical Systems**:

  - Individual student workstations, instructor workstation.

  1.  **Business Continuity/Disaster Readiness/Recovery** (recovery time objective (RTO), recovery point objective (RPO), business continuity benchmark, disaster recovery planning (DRP) as a subset of a BCP plan, and recovery steps and procedures for mission-critical IT systems, applications, and data).

 **Recovery Time Objective (RTO)**

- Servers: **2 hours**

- Network Connectivity: **1 hour**

- Remote Access: **4 hours**

 **Recovery Point Objective (RPO)**

- Data backup frequency: **Every 12 hours**

 **Disaster Recovery Planning (DRP)**

- **LAN/WAN Failure**:

  - Replace or reconfigure affected switches and routers.

- **Virtualized Server Failure**:

  - Restore from backup or failover to secondary server.

- **Remote Access Failure**:

  - Activate alternative VPN configurations.

  1.  **Develop and implement the plan** (the plan is a living and breathing document that requires annual updates and change control revisions, implementation and the instructions for how to engage the BCP are part of the section).

 **BCP as a Living Document**

- Annual updates and audits.

 **Change Control & Updates**

- Procedures for tracking infrastructure modifications.

 **Implementation Guidelines**

- Checklist for responding to different types of failures.

  1.  **Test and update the plan** (the most important part of a BCP or DRP is to test the plan with a “mock business continuity disruption or disaster scenario; tabletop reviews of the processes and procedures can be conducted to inform all the BCP and DRP team members of their roles, responsibilities, and accountabilities)

 **Mock Business Continuity Disruptions**

- Simulated network failures and cyberattack drills.

 **Tabletop Reviews**

- Role-playing exercises for IT staff.

 **Ongoing Training & Awareness**

- Educating instructors and students on best practices.

