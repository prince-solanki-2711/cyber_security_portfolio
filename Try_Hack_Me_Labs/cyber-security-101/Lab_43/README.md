# TryHackMe – Vulnerability Scanner Overview

## Lab Completion Proof

![Vulnerability Scanner Overview Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the Vulnerability Scanner Overview room on TryHackMe.*

## Overview

In this room, I learned about vulnerabilities, vulnerability management, and how organizations identify security weaknesses in their systems and networks.

I explored different types of vulnerability scans, commonly used vulnerability scanning tools, and the difference between CVE and CVSS. I also learned about OpenVAS, an open-source vulnerability assessment tool used to scan systems, identify vulnerabilities, and generate reports.

## What I Learned

### 1. Introduction to Vulnerabilities

- A **vulnerability** is a weakness in software, hardware, or system configuration that an attacker may exploit.
- Vulnerabilities can exist in operating systems, applications, servers, and network devices.
- Attackers search for vulnerabilities to compromise systems and networks.
- **Patching** is the process of applying fixes or updates to address known vulnerabilities.
- Vulnerability scanning helps organizations identify security weaknesses before attackers exploit them.
- Vulnerability scanning tools automate the process of examining systems and networks.
- OpenVAS is the vulnerability scanner explored in this room.

Identifying vulnerabilities and applying appropriate patches are important parts of maintaining an organization's security.

### 2. Vulnerability Scanning and Its Types

**Vulnerability Scanning**

- Vulnerability scanning is the process of inspecting digital systems and networks to identify security weaknesses.
- Regular scanning helps organizations discover vulnerabilities before attackers can exploit them.
- Automated vulnerability scanners make the scanning process faster and easier, especially in large networks.
- After vulnerabilities are identified, organizations can apply patches or other appropriate security measures.

**Types of Vulnerability Scanning**

**Authenticated Scanning**

- Authenticated scans use credentials to access the target system.
- They provide deeper visibility into the system.
- They can identify vulnerabilities that may not be visible from an external perspective.

**Unauthenticated Scanning**

- Unauthenticated scans do not require login credentials.
- They identify weaknesses that can be detected without accessing the target system.
- They help understand what an external attacker might discover.

**Internal Scanning**

- Internal scans are performed from inside the organization's network.
- They help identify weaknesses in systems and services accessible within the internal network.

**External Scanning**

- External scans are performed from outside the organization's network.
- They help identify weaknesses in publicly accessible systems and services.

**Important Difference:**

Authenticated vs. unauthenticated describes the access method used during scanning, whereas internal vs. external describes the location from which the scan is performed.

### 3. Vulnerability Management Tools

Automated vulnerability scanners help organizations identify security weaknesses in their systems and networks.

Some commonly used vulnerability scanning tools are:

| Tool | Description |
|---|---|
| Nessus | A vulnerability scanner that provides free and paid versions with different scanning capabilities. |
| Qualys | A cloud-based vulnerability management platform. |
| Nexpose | Provides continuous asset discovery and vulnerability risk scoring. |
| OpenVAS | An open-source vulnerability assessment solution. |

**Vulnerability Scanner Reports**

After completing a scan, vulnerability scanners generate reports containing information such as:

- Discovered vulnerabilities.
- Severity and risk scores.
- Affected systems and services.
- Remediation recommendations.

Organizations select vulnerability scanning tools based on their security requirements, available resources, and infrastructure.

SOC analysts use vulnerability reports to understand security weaknesses, prioritize findings, and support remediation efforts.

### 4. CVE and CVSS

**CVE (Common Vulnerabilities and Exposures)**

- CVE stands for Common Vulnerabilities and Exposures.
- It provides a unique identifier for publicly known vulnerabilities.
- CVE was developed by the MITRE Corporation.
- It helps security professionals identify and refer to specific vulnerabilities.

**CVSS (Common Vulnerability Scoring System)**

- CVSS stands for Common Vulnerability Scoring System.
- It measures the severity of vulnerabilities using a score between 0.0 and 10.0.
- Higher CVSS scores indicate greater severity.
- It helps organizations prioritize vulnerability remediation.

**CVSS Severity Ratings**

| CVSS Score | Severity |
|---|---|
| 0.0 | None |
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

**Difference Between CVE and CVSS**

- **CVE:** Identifies a publicly known vulnerability using a unique identifier.
- **CVSS:** Provides a severity score to help understand how serious a vulnerability is.

For example, a vulnerability may have a CVE identifier such as `CVE-2024-XXXX`, while its CVSS score indicates its severity.

### 5. Introduction to OpenVAS

- OpenVAS is an open-source vulnerability assessment tool.
- It helps organizations identify security weaknesses in systems and networks.
- Docker simplifies OpenVAS installation by allowing it to run inside a container.
- OpenVAS provides a web-based interface for managing vulnerability scans.
- It uses vulnerability tests to examine target systems and identify potential security issues.

**OpenVAS Scanning Process**

1. **Access OpenVAS:** Open the web-based interface to manage vulnerability assessments.
2. **Create a Target:** Provide the target machine's name and IP address.
3. **Configure the Scan:** Select an appropriate scan configuration based on the required scanning scope.
4. **Create a Scan Task:** Create a task using the configured target and scan settings.
5. **Start the Scan:** Run the task to examine the target system for vulnerabilities.
6. **Review Results:** After the scan completes, OpenVAS displays discovered vulnerabilities and their severity.
7. **Investigate Findings:** Open individual findings to examine additional vulnerability details.
8. **Export Reports:** Export vulnerability assessment reports for documentation and further analysis.

**OpenVAS Reports**

OpenVAS reports help security teams understand:

- Which vulnerabilities were discovered.
- Which systems are affected.
- The severity of each finding.
- Recommended actions to reduce or fix the identified risks.

## Practical Experience

During this lab, I explored the OpenVAS vulnerability assessment tool and learned how to perform vulnerability scanning through its web-based interface.

I learned how to:

- Configure a target using its name and IP address.
- Select different scan configurations.
- Create and execute vulnerability scan tasks.
- Review discovered vulnerabilities and their severity.
- Open individual findings to understand their details.
- Export vulnerability assessment reports.

This practical experience helped me understand how vulnerability scanners are used to identify security weaknesses in real-world systems.

## SOC Analyst Relevance

Understanding vulnerability scanning is important for a SOC Analyst because it helps security teams identify weaknesses and reduce the organization's attack surface.

- **Vulnerability Identification:** Understand how scanning tools discover weaknesses in systems and networks.
- **Alert and Risk Prioritization:** Use vulnerability severity scores, including CVSS, to understand which findings need attention.
- **Report Analysis:** Review vulnerability scanner reports to identify affected systems and security risks.
- **Threat Awareness:** Understand how attackers may exploit known vulnerabilities.
- **Remediation Support:** Help security teams track vulnerabilities and support patching efforts.
- **Asset Security:** Understand the importance of regularly scanning systems and maintaining secure configurations.

## Key Takeaways

- A vulnerability is a weakness in software, hardware, or system configuration that an attacker may exploit.
- Vulnerability scanning helps organizations identify security weaknesses before attackers exploit them.
- Authenticated and unauthenticated scans differ in their access methods.
- Internal and external scans differ in their scanning locations.
- Nessus, Qualys, Nexpose, and OpenVAS are commonly used vulnerability scanning tools.
- CVE provides a unique identifier for publicly known vulnerabilities.
- CVSS measures vulnerability severity using a score between 0.0 and 10.0.
- OpenVAS is an open-source vulnerability assessment tool used to scan systems and generate reports.
- SOC analysts use vulnerability reports to understand risks, prioritize findings, and support remediation.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Vulnerability Scanner Overview
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.