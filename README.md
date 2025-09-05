# Enterprise Cybersecurity Risk Assessment  
Antenna Project cover photo  

📘 **Introduction**  
This project documents the process of conducting a cybersecurity risk assessment for an **enterprise IT environment**. The assessment focuses on identifying, analyzing, and mitigating risks to business-critical assets such as corporate networks, data centers, employee endpoints, and sensitive organizational data.  

By applying Governance, Risk, and Compliance (GRC) principles, this project simulates how IT and security teams manage cybersecurity risks in a real-world enterprise environment.  

---

🎯 **Objectives**  
- Identify and assess cybersecurity risks across enterprise networks, servers, endpoints, and applications.  
- Create documentation to evaluate and prioritize identified risks.  
- Develop mitigation strategies to reduce impact on business continuity.  
- Apply GRC principles to align with compliance frameworks (e.g., NIST CSF, ISO 27001, PCI DSS).  

---

📌 **Prerequisites**  
- Working knowledge of cybersecurity concepts (threats, vulnerabilities, assets).  
- Familiarity with Microsoft Excel/Google Sheets and Word/Google Docs.  
- Understanding of enterprise IT components (servers, AD, VPNs, firewalls, cloud services).  

---

🧭 **Project Scope**  
For this project, you will assess an enterprise IT infrastructure that includes:  
- **Core network infrastructure** (switches, firewalls, routers).  
- **Servers** (Active Directory, file servers, application servers).  
- **Endpoints** (employee laptops, desktops, mobile devices).  
- **Cloud services** (email, SaaS platforms, cloud storage).  
- **Business data** (customer information, financial data, proprietary IP).  

The main goals are to identify potential vulnerabilities, assess the likelihood and impact of risks, and recommend mitigation strategies.  

---

### Part 1: Risk Identification  
**Define the Scope**  
Select enterprise assets and systems that will be included in the assessment.  
Example scope: Corporate AD domain, company file server, employee laptops, and cloud email system.  

**Identify Assets**  
Examples of assets: AD domain controllers, ERP system, HR databases, employee laptops, company Wi-Fi network.  

**Identify Threats**  
Examples: ransomware attacks, phishing campaigns, insider threats, DDoS on web applications.  

**Identify Vulnerabilities**  
Examples: outdated software, weak password policies, misconfigured firewalls, lack of MFA.  

**Document Findings (Risk Identification Table)**  

| Asset              | Threat             | Vulnerability             |  
|--------------------|-------------------|---------------------------|  
| File Server        | Ransomware        | Outdated patches          |  
| Employee Laptops   | Phishing          | No MFA on email accounts  |  
| Company Wi-Fi      | Unauthorized Access | Weak WPA2 password       |  
| Cloud Email        | Data Breach       | Misconfigured permissions |  

---

### Part 2: Risk Analysis and Evaluation  
Evaluate each risk by considering **likelihood** and **impact**.  

**Risk Analysis Table Example**  

| Asset            | Threat         | Vulnerability           | Likelihood (1-5) | Impact (1-5) | Risk Level |  
|------------------|---------------|-------------------------|------------------|--------------|------------|  
| File Server      | Ransomware    | Outdated patches        | 4                | 5            | 20         |  
| Employee Laptops | Phishing      | No MFA on email accounts| 3                | 4            | 12         |  
| Company Wi-Fi    | Unauthorized  | Weak WPA2 password      | 3                | 3            | 9          |  
| Cloud Email      | Data Breach   | Misconfigured access    | 2                | 5            | 10         |  

---

### Part 3: Risk Mitigation and Documentation  
Propose mitigation strategies and re-evaluate risks after applying them.  

**Risk Mitigation Plan Example**  

| Risk ID | Asset            | Threat        | Mitigation Action                  | New Likelihood | New Impact | New Risk Level | Responsible Party | Completion Date |  
|---------|-----------------|---------------|-----------------------------------|----------------|------------|----------------|------------------|----------------|  
| 1       | File Server     | Ransomware    | Apply regular security patches     | 2              | 5          | 10             | IT Ops           | 2025-09-30     |  
| 2       | Employee Laptops| Phishing      | Enable MFA on email accounts       | 1              | 4          | 4              | Security Team    | 2025-09-30     |  
| 3       | Company Wi-Fi   | Unauthorized  | Enforce WPA3 + strong passwords    | 1              | 3          | 3              | Network Admin    | 2025-10-15     |  
| 4       | Cloud Email     | Data Breach   | Configure least-privilege access   | 1              | 4          | 4              | Cloud Admin      | 2025-09-25     |  

---

### Part 4: Final Report and Recommendations  
**Executive Summary**  
Summarize the enterprise assets assessed, key risks, and mitigation strategies.  

**Risk Identification Summary**  
Provide a list of the assets, threats, and vulnerabilities identified.  

**Risk Analysis Summary**  
Highlight the highest priority risks based on likelihood and impact.  

**Mitigation Plan Summary**  
Outline actions, responsible parties, and completion dates.  

**Conclusion**  
Recommend next steps: regular vulnerability scans, quarterly risk reviews, staff awareness training, and compliance audits.  

---

📋 **Deliverables**  
- Risk Identification Table (Excel/Google Sheets)  
- Risk Analysis Table (Excel/Google Sheets)  
- Risk Mitigation Plan (Excel/Google Sheets)  
- Final Risk Assessment Report (Word/Google Docs / PDF)  

