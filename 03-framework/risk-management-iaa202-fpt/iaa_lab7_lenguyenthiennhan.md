**LAB 7**

**Perform a Business Impact Analysis for a Mock IT Infrastructure**

**Object of LAB7:**

- Define the goal and objective of a Business Impact Analysis (BIA)

- Identify where a Business Impact Analysis (BIA) fits within a Business Continuity Plan (BCP)

- Identify mission critical applications and access to data requirements for a given scenario

- Perform a Business Impact Analysis (BIA) utilizing a qualitative assessment approach

- Create a Business Impact Analysis executive summary report for management

# Part 1: Perform a Business Impact Analysis for an IT Infrastructure

When performing a BIA, you are trying to assess and align the affected IT systems, applications, and resources to their required recovery time objectives (RTOs). The prioritization of the identified mission critical business functions will define what IT systems, applications, and resources are impacted. The RTO will drive what kind of business continuity and recovery steps are needed to maintain IT operations within the specified time frames.

Performa BIA assessment and fill in the following chart:

<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 24%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<tbody>
<tr>
<td><p>Business Function Or Process</p></td>
<td><p>Business Impact Factor</p></td>
<td><p>Recovery Time Objective</p></td>
<td><p>IT Systems/Apps Infrastructure Impacts</p></td>
</tr>
<tr>
<td><p>Internal and external voice communications with customers in real-time</p></td>
<td><p>High – Essential for customer service and sales</p></td>
<td><p>1h</p></td>
<td><p>VoIP system, Call center software, PBX servers</p></td>
</tr>
<tr>
<td><p>Internal and external e-mail communications with customers via store and forward messaging</p></td>
<td><p>Medium – Important for customer communication but not real-time critical</p></td>
<td><p>4h</p></td>
<td><p>Email servers (Exchange, SMTP), Cloud email services</p></td>
</tr>
<tr>
<td><p>DNS – for internal and<br />
external IP communications</p></td>
<td><p>High – Required for all network services to function</p></td>
<td><p>30m</p></td>
<td><p>DNS servers, Network infrastructure</p></td>
</tr>
<tr>
<td><p>Internet connectivity for email and store and forward customer service</p></td>
<td><p>High – Affects all internet-based communication</p></td>
<td><p>1h</p></td>
<td><p>ISP connection, Routers, Firewalls</p></td>
</tr>
<tr>
<td><p>Self-service website for customer access to<br />
information and personal account information</p></td>
<td><p>Medium – Customers can access later but expect fast recovery</p></td>
<td><p>6h</p></td>
<td><p>Web servers, Customer portal, Cloud hosting</p></td>
</tr>
<tr>
<td><p>e-Commerce site for online customer purchases or scheduling 24x7x365</p></td>
<td><p>Critical – Direct impact on revenue</p></td>
<td><p>15m</p></td>
<td><p>Web servers, Payment gateway, Database servers</p></td>
</tr>
<tr>
<td><p>Payroll and human<br />
resources for employees</p></td>
<td><p>Medium – Important but can be delayed for a short time</p></td>
<td><p>12h</p></td>
<td><p>HRMS, Payroll processing software</p></td>
</tr>
<tr>
<td><p>Real-time customer service via website, e-mail, or telephone requires CRM</p></td>
<td><p>High – Critical for customer support and issue resolution</p></td>
<td><p>1h</p></td>
<td><p>CRM system, Helpdesk software</p></td>
</tr>
<tr>
<td><p>Network management and technical support</p></td>
<td><p>High – Needed to ensure system stability</p></td>
<td><p>30m</p></td>
<td><p>Network monitoring tools, ITSM systems</p></td>
</tr>
<tr>
<td><p>Marketing and events</p></td>
<td><p>Low – Can be resumed later</p></td>
<td><p>24h</p></td>
<td><p>Email marketing tools, CMS</p></td>
</tr>
<tr>
<td><p>Sales orders or customer/student registration</p></td>
<td><p>High – Direct impact on revenue and business operations</p></td>
<td><p>2h</p></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:42%;">
<colgroup>
<col style="width: 42%" />
</colgroup>
<thead>
<tr>
<th>ERP, CRM, Order management system</th>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
<tr>
<td><p>Remote branch office sales order entry to headquarters</p></td>
<td><p>Medium – Affects efficiency but not immediate revenue loss</p></td>
<td><p>6h</p></td>
<td><p>VPN, WAN infrastructure, ERP</p></td>
</tr>
<tr>
<td><p>Voice and e-mail<br />
communications to remote branches</p></td>
<td><p>Medium – Important for business continuity but workarounds exist</p></td>
<td><p>8h</p></td>
<td><p>VoIP, Email servers</p></td>
</tr>
<tr>
<td><p>Accounting and finance support: Accts payable, Accts receivable, etc.</p></td>
<td><p>High – Required for financial operations</p></td>
<td><p>4h</p></td>
<td><table style="width:1%;">
<colgroup>
<col style="width: 1%" />
</colgroup>
<tbody>
</tbody>
</table>
<table style="width:51%;">
<colgroup>
<col style="width: 51%" />
</colgroup>
<thead>
<tr>
<th>ERP, Accounting software (SAP, QuickBooks)</th>
</tr>
</thead>
<tbody>
</tbody>
</table></td>
</tr>
</tbody>
</table>

# Part 2: Craft a Business Impact Analysis Executive Summary

Craft a BIA executive summary, follow this structure and format:

1.  Goals and purpose of the BIA – unique to your scenario

    The primary goal of this Business Impact Analysis (BIA) is to assess the potential impact of disruptions to the IT infrastructure on key business functions. By identifying mission-critical systems, determining acceptable recovery time objectives (RTOs), and prioritizing recovery efforts, the organization can ensure business continuity and minimize financial, operational, and reputational risks. The BIA serves as a foundation for the Business Continuity Plan (BCP) and Disaster Recovery Plan (DRP), ensuring resilience against potential failures or cyber threats.

2.  Summary of Findings – business functions and assessment

The BIA assessment identified several critical business functions that depend on IT infrastructure. The impact of disruptions varies based on the function’s role in business operations:

- **Critical business processes** (e.g., customer service, e-commerce, network operations) require rapid recovery due to direct impacts on revenue, customer satisfaction, and operations.

- **Major business processes** (e.g., email communications, remote branch connectivity, finance) are important for ongoing business operations but can tolerate slightly longer downtimes.

- **Minor business processes** (e.g., marketing, payroll) have a lower immediate impact and can be recovered over a longer timeframe.

The findings emphasize the need for a tiered recovery approach, ensuring that essential systems are restored first to maintain operational efficiency.

3.  Prioritizations – critical, major, and minor classifications

    **Critical (RTO ≤ 1 hour):**

- Internal and external voice communications (VoIP, Call Center Software)

- DNS services for network connectivity

- E-commerce platform for online transactions

- Real-time customer service (CRM, Helpdesk software)

- Internet connectivity for core business functions

> **Major (RTO ≤ 6 hours):**

- Email communications (Internal & External)

- Sales order processing and customer registration (ERP, CRM)

- Self-service customer portal

- Remote branch office sales order entry

- Network management and technical support

> **Minor (RTO \> 6 hours):**

- Payroll and human resources

- Marketing and event management

- Accounting and finance support (Accounts payable, Accounts receivable)

4.  IT systems and applications impacted - to support the defined recovery time objectives

To support defined recovery time objectives, the following IT systems and applications must be considered:

- **Network and Communication Systems:** DNS, VoIP, Call Center software, VPN

- **Customer Interaction Platforms:** CRM, E-commerce platform, Self-service portal

- **Business Operations Software:** ERP, Accounting software, HRMS

- **Infrastructure and Support:** Web servers, Database servers, Cloud hosting, Backup and Disaster Recovery systems

Ensuring redundancy, automated backups, and a well-structured disaster recovery strategy will be key to maintaining business continuity in case of any IT disruptions.

