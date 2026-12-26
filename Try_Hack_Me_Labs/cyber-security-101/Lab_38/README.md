# TryHackMe – Incident Response Fundamentals

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about Incident Response and how organizations handle cybersecurity incidents from detection to recovery.

I explored different types of security incidents, the importance of identifying and classifying alerts, and how SOC teams determine incident severity. I also learned about two widely used Incident Response Frameworks: SANS and NIST.

Additionally, I studied the role of security solutions such as SIEM, Antivirus, and EDR, along with the importance of playbooks and runbooks during incident investigations.

## What I Learned

### 1. Introduction to Incident Response

**What is Incident Response?**

Incident Response is the process of identifying, investigating, managing, and recovering from cybersecurity incidents to minimize their impact on an organization.

- Cybersecurity incidents are events that threaten or affect an organization's systems, networks, or data.
- Preventive security measures cannot guarantee complete protection against cyberattacks.
- Incident Response handles security incidents from preparation through response and recovery.
- Its main purpose is to minimize the impact of cybersecurity incidents.
- Organizations need proper tools, processes, and trained personnel to handle incidents.
- SOC Analysts play an important role in detecting, investigating, and escalating security incidents.

Incident Response helps organizations respond to security threats in a structured way instead of handling them without a proper plan.

### 2. Events, Alerts, False Positives, True Positives, and Severity

**Events**

An event is any activity performed by a process on a computer or network.

- Interactive processes are activities that require user interaction, such as opening applications or browsing websites.
- Non-interactive processes run in the background without requiring direct user interaction.
- Both types of processes generate events while performing their activities.
- Security solutions collect and store these events as logs.

**Alerts**

Security solutions analyze collected logs to identify suspicious activities. When potentially harmful activity is detected, the security solution generates an alert for investigation.

**False Positive**

A false positive is an alert that initially appears suspicious but is later confirmed to be a legitimate activity.

Example: A security solution detects a legitimate application as potentially malicious.

**True Positive**

A true positive is an alert that is investigated and confirmed to represent genuine suspicious or malicious activity.

Example: An alert identifies an unauthorized login attempt that is confirmed through investigation.

**Security Incident**

When harmful activity is confirmed and meets the organization's incident criteria, it may be classified as a security incident.

**Incident Severity**

Severity helps SOC teams understand the impact of an incident and prioritize their response.

The common severity levels are:

| Severity | Description |
|---|---|
| Critical | Extremely serious incidents that may cause major damage or disruption. |
| High | Serious incidents that require urgent investigation and response. |
| Medium | Incidents that require attention but may have a comparatively lower impact. |
| Low | Less serious incidents that still require investigation or monitoring. |

**Role of SOC Analyst L1**

- Reviews incoming security alerts.
- Investigates suspicious activities.
- Determines whether an alert is a false positive or true positive.
- Helps assess incident severity.
- Escalates confirmed or serious incidents to the appropriate team.

### 3. Types of Security Incidents

Cybersecurity incidents can occur in different forms. They are not limited to hacking attempts.

**1. Malware Infection**

- Malware is malicious software designed to harm systems, steal information, or perform unauthorized activities.
- Examples include viruses, worms, Trojans, and ransomware.
- Malware infections can affect individual devices and entire networks.

**2. Security Breach**

- A security breach occurs when an unauthorized person gains access to protected systems or confidential information.
- It may result in data theft, account compromise, or unauthorized system access.

**3. Data Leak**

- A data leak occurs when confidential or sensitive information is exposed to unauthorized individuals.
- It can happen intentionally or accidentally.
- Examples include accidentally sharing confidential files or exposing sensitive information through an insecure system.

**4. Insider Attack**

- An insider attack originates from someone within an organization who misuses their authorized access.
- It may involve employees, contractors, or other trusted individuals.
- Examples include stealing confidential files or intentionally misusing company resources.

**5. Denial of Service (DoS) Attack**

- A DoS attack attempts to make a system or service unavailable to legitimate users.
- It works by exhausting the target's available resources.
- This can prevent users from accessing websites, applications, or network services.

**Important Point**

Different types of security incidents can occur independently or together. Incident severity depends on the actual and potential impact on the organization, not simply the category of the incident.

### 4. Incident Response Frameworks

**What are Incident Response Frameworks?**

Incident Response Frameworks provide structured guidelines for identifying, handling, containing, and recovering from cybersecurity incidents.

Two widely used frameworks are SANS and NIST.

**SANS Incident Response Framework**

The SANS framework contains six phases, commonly remembered using the acronym **PICERL**.

| Phase | Description |
|---|---|
| Preparation | Establishing tools, policies, procedures, and trained personnel before an incident occurs. |
| Identification | Detecting and confirming suspicious activities or security incidents. |
| Containment | Limiting the spread and impact of an incident. |
| Eradication | Removing the threat and its root cause from affected systems. |
| Recovery | Restoring affected systems and services to normal operation. |
| Lessons Learned | Reviewing the incident to identify improvements and prevent similar incidents. |

**NIST Incident Response Framework**

The NIST framework described in this lesson contains four main phases:

1. **Preparation**
   - Establishing incident response capabilities, policies, and resources.

2. **Detection and Analysis**
   - Identifying suspicious activities and analyzing them to confirm security incidents.

3. **Containment, Eradication, and Recovery**
   - Limiting the impact, removing the threat, and restoring affected systems.

4. **Post-Incident Activity**
   - Reviewing the incident, documenting findings, and identifying improvements.

**SANS vs NIST**

- SANS divides the incident response process into six phases.
- NIST groups related activities into four main phases.
- Both provide structured approaches to handling cybersecurity incidents.

**Incident Response Plan (IRP)**

An Incident Response Plan is a formally approved document that defines how an organization prepares for, handles, and recovers from security incidents.

Important components include:

- Roles and responsibilities.
- Incident response methodology.
- Communication plans.
- Escalation paths.

SOC Analysts must understand and follow their organization's Incident Response Plan while investigating and handling security incidents.

### 5. Security Solutions, Playbooks, and Runbooks

Organizations generate huge amounts of events and logs. Manually reviewing all this information is difficult, so security solutions help SOC teams detect and investigate potential incidents.

**SIEM – Security Information and Event Management**

- SIEM collects logs from different systems and devices in a centralized location.
- It correlates information from multiple sources.
- It helps identify suspicious activities and potential security incidents.
- It provides SOC Analysts with centralized visibility into an organization's environment.

**Antivirus**

- Antivirus detects known malicious programs.
- It regularly scans systems for malware.
- It helps prevent and remove malicious software.

**EDR – Endpoint Detection and Response**

- EDR monitors activities on endpoints such as computers and servers.
- It detects suspicious behavior and advanced threats.
- It provides visibility into endpoint activities.
- It supports response actions, including containing threats and helping remove them.

**Playbooks**

A playbook provides structured guidelines for handling a particular type of security incident.

It explains what actions should be performed during an investigation or response process.

Example: A malware incident response playbook may define the steps for identifying an infected system, investigating the alert, and escalating the incident.

**Runbooks**

A runbook provides detailed, step-by-step instructions for performing specific incident response tasks.

It explains how to perform a particular action.

Example: A runbook may provide exact instructions for isolating an endpoint using an EDR solution.

**Difference Between Playbooks and Runbooks**

| Playbook | Runbook |
|---|---|
| Explains what needs to be done. | Explains how to perform the task. |
| Provides structured incident handling guidelines. | Provides detailed operational instructions. |
| Focuses on the overall response process. | Focuses on specific actions and procedures. |

**Role of SOC Analyst L1**

SOC Analysts L1 use security solutions, playbooks, and runbooks to investigate alerts and follow the organization's incident response procedures.

## Practical Experience

During this lab, I learned how cybersecurity incidents are identified, classified, and handled by SOC teams.

I explored the difference between events, alerts, false positives, and true positives. I also learned how incident severity helps security teams prioritize their investigations.

Additionally, I studied different types of security incidents, the SANS and NIST Incident Response Frameworks, and the importance of an Incident Response Plan.

I also learned how SIEM, Antivirus, and EDR support incident detection and response, and how playbooks and runbooks guide SOC Analysts during investigations.

## SOC Analyst Relevance

Incident Response is one of the most important responsibilities of a SOC because detecting a threat is not enough. Security teams must also investigate it and take appropriate actions to minimize its impact.

As a SOC Analyst L1, understanding Incident Response helps me:

- Understand the difference between events, logs, alerts, and incidents.
- Identify false positives and true positives.
- Investigate suspicious activities and determine their severity.
- Understand different types of cybersecurity incidents.
- Perform initial alert triage and collect relevant evidence.
- Follow the organization's Incident Response Plan.
- Understand the SANS and NIST Incident Response Frameworks.
- Use SIEM and EDR information to support investigations.
- Follow playbooks and runbooks during alert handling.
- Escalate confirmed or serious incidents to higher-level analysts.

These concepts help me understand how an L1 analyst contributes to the complete incident response process.

## Key Takeaways

- Incident Response is the process of handling cybersecurity incidents and minimizing their impact.
- Security solutions collect events and logs to identify suspicious activities.
- Alerts are generated when potentially harmful activities are detected.
- False positives are legitimate activities incorrectly identified as suspicious, while true positives represent confirmed threats.
- Incident severity levels are Critical, High, Medium, and Low.
- Common security incidents include malware infections, security breaches, data leaks, insider attacks, and DoS attacks.
- SANS uses six phases remembered as PICERL.
- NIST uses four main phases for incident response.
- An Incident Response Plan defines how an organization handles security incidents.
- SIEM, Antivirus, and EDR help SOC teams detect and investigate threats.
- Playbooks explain what needs to be done, while runbooks explain how to perform specific actions.
- SOC Analysts L1 play an important role in alert investigation, severity assessment, and incident escalation.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Incident Response Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.