# TryHackMe – SOC Fundamentals

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about the Security Operations Center (SOC), its main responsibilities, and how SOC teams protect an organization's network and systems from cyber threats.

I explored the three main pillars of a SOC: People, Processes, and Technology. I also learned about different SOC analyst levels, alert triage, incident response, and the security solutions used by SOC teams to monitor and investigate suspicious activities.

## What I Learned

### 1. Security Operations Center (SOC)

**What is a SOC?**

A Security Operations Center (SOC) is a dedicated facility or team responsible for continuously monitoring an organization's networks, systems, and resources to identify, investigate, and respond to security threats.

- Organizations store confidential and sensitive information in their networks and systems.
- Threat actors continuously search for vulnerabilities that they can exploit.
- A SOC helps protect organizational resources by monitoring security activities.
- Its primary goal is to identify suspicious activities and prevent or minimize damage.
- SOC teams generally operate 24/7 to provide continuous security monitoring.

### 2. SOC – Detection, Response, and the Three Pillars

The two main focuses of a SOC are **Detection** and **Response**.

**Detection**

Detection is the process of identifying suspicious activities, security threats, and possible incidents within an organization's environment.

It includes identifying:

- Security vulnerabilities.
- Unauthorized activities.
- Security policy violations.
- Suspicious network traffic.
- Possible system intrusions.

**Response**

Response focuses on handling detected security incidents and minimizing their impact on the organization.

It includes:

- Investigating security incidents.
- Taking action to contain threats.
- Reducing damage to systems and data.
- Performing root cause analysis to understand how an incident happened.

**The Three Pillars of a SOC**

A mature SOC depends on three important pillars:

**1. People**

People are the security professionals who monitor alerts, investigate suspicious activities, and respond to security incidents.

**2. Processes**

Processes are the defined procedures and workflows that guide the SOC team during alert investigation, incident handling, escalation, and reporting.

**3. Technology**

Technology includes security tools and solutions that help collect information, monitor systems, detect threats, and support incident response.

All three pillars must work together to make SOC operations effective.

### 3. SOC Team – People and Roles

People are an essential part of SOC operations, even when security tasks are automated.

Security solutions can generate false positives and unnecessary alerts, creating alert noise. Human analysts investigate these alerts to determine whether they represent genuine security threats.

**SOC Analyst Level 1 (L1)**

- Performs initial alert triage.
- Reviews incoming security alerts.
- Identifies suspicious activities.
- Collects basic information and evidence.
- Escalates suspicious or complex incidents to higher-level analysts.

**SOC Analyst Level 2 (L2)**

- Performs deeper investigations.
- Correlates information from different security sources.
- Analyzes suspicious activities in more detail.
- Supports incident handling and response.

**SOC Analyst Level 3 (L3)**

- Handles advanced security investigations.
- Performs threat hunting.
- Investigates complex security incidents.
- Provides support for incident response activities.

**Other SOC Roles**

| Role | Responsibilities |
|---|---|
| Security Engineer | Deploys, configures, and maintains security solutions. |
| Detection Engineer | Develops and improves detection rules to identify suspicious activities. |
| SOC Manager | Manages SOC operations and communicates with the CISO (Chief Information Security Officer). |

SOC team structures can vary depending on the organization's size, security requirements, and criticality of its systems.

### 4. SOC – Processes

Processes define how a SOC team handles security alerts and incidents.

**Alert Triage**

Alert triage is one of the most important activities in SOC operations. It is the initial process of reviewing alerts, understanding their severity, and deciding which alerts require further investigation.

It helps SOC analysts prioritize important alerts instead of spending time on every alert equally.

**The 5 Ws of Alert Triage**

SOC analysts use the 5 Ws to understand an alert:

| Question | Meaning |
|---|---|
| What? | What activity or event triggered the alert? |
| When? | When did the suspicious activity occur? |
| Where? | Where did the activity take place? |
| Who? | Who was involved in the activity? |
| Why? | Why might the activity have occurred? |

**Alert Escalation and Reporting**

- If an alert is identified as harmful or requires further investigation, it can be escalated through a ticket.
- Tickets help communicate investigation details to the responsible team.
- Reports should include investigation findings, relevant information, and screenshots as supporting evidence.
- Critical detections may require the incident response process.

**Digital Forensics**

Digital forensics involves collecting and analyzing digital evidence from systems, devices, and networks.

It helps investigators understand what happened during a security incident, identify its root cause, and determine how the incident affected the organization.

### 5. SOC – Technology and Security Solutions

Technology is the third pillar of a SOC. Security solutions help reduce manual effort by collecting information from different systems and providing centralized visibility.

**SIEM – Security Information and Event Management**

- SIEM collects logs from different sources across an organization's network.
- It analyzes and correlates log information.
- It helps identify suspicious activities by connecting related security events.
- It provides centralized visibility for SOC analysts.

**EDR – Endpoint Detection and Response**

- EDR provides real-time and historical visibility into endpoint activities.
- It monitors endpoint behavior to identify suspicious activities.
- It helps security teams investigate threats on devices such as computers and servers.
- It supports response actions against endpoint threats.

**Firewall**

- A firewall monitors incoming and outgoing network traffic.
- It filters traffic based on configured security rules.
- It helps prevent unauthorized network communication.

**Other SOC Security Technologies**

| Technology | Purpose |
|---|---|
| Antivirus | Detects and helps remove malicious software. |
| EPP (Endpoint Protection Platform) | Protects endpoints against different security threats. |
| IDS (Intrusion Detection System) | Monitors network or system activities and detects suspicious behavior. |
| IPS (Intrusion Prevention System) | Detects suspicious activity and can automatically block malicious traffic. |
| XDR (Extended Detection and Response) | Combines security visibility and detection across multiple security layers. |
| SOAR (Security Orchestration, Automation and Response) | Automates and coordinates security workflows and response activities. |

Organizations select security technologies based on their threat surface, security requirements, and available resources.

## Practical Experience

During this lab, I learned how a Security Operations Center works and how its different components support security operations.

I explored the responsibilities of SOC analysts at different levels, understood the importance of alert triage and the 5 Ws, and learned how incidents are escalated and investigated.

I also studied the purpose of security technologies such as SIEM, EDR, Firewalls, IDS, IPS, XDR, and SOAR.

## SOC Analyst Relevance

This lab is directly related to my goal of becoming a SOC Analyst Level 1 because it introduced the basic responsibilities and workflow of a SOC team.

As a SOC Analyst L1, I should be able to:

- Understand the purpose and responsibilities of a SOC.
- Monitor and review security alerts.
- Perform initial alert triage.
- Use the 5 Ws to understand suspicious activities.
- Identify false positives and potentially harmful alerts.
- Collect relevant information and evidence.
- Create tickets and escalate suspicious incidents.
- Understand how SIEM and EDR support security monitoring.
- Communicate investigation findings clearly through reports.

Understanding the three pillars of a SOC also helps me understand how people, processes, and technology work together to protect an organization.

## Key Takeaways

- SOC stands for Security Operations Center.
- A SOC continuously monitors an organization's systems and networks.
- Detection and Response are the two main focuses of SOC operations.
- The three pillars of a SOC are People, Processes, and Technology.
- L1 analysts perform initial alert triage, L2 analysts conduct deeper investigations, and L3 analysts handle advanced investigations and threat hunting.
- Alert triage helps determine the severity and priority of security alerts.
- The 5 Ws help analysts understand security events.
- Digital forensics helps identify the root cause of security incidents.
- SIEM, EDR, Firewalls, IDS, IPS, XDR, and SOAR support security operations.
- All three SOC pillars must work together for effective security.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** SOC Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.