# TryHackMe – Introduction to SIEM

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about SIEM (Security Information and Event Management) and its importance in Security Operations Centers (SOCs).

I explored how SIEM collects logs from different devices and applications, centralizes the information, and analyzes it to identify suspicious activities. I also learned about different log sources, log ingestion methods, SIEM features, and detection rules.

Additionally, I studied how SOC Analysts investigate SIEM alerts, identify false positives and true positives, and take appropriate actions based on their findings.

## What I Learned

### 1. Introduction to SIEM

**What is SIEM?**

SIEM stands for **Security Information and Event Management**.

SIEM is a security solution used in a SOC to collect, centralize, analyze, and correlate logs from different devices and applications to identify suspicious activities and potential security threats.

- Different devices and applications generate logs containing information about their activities.
- Investigating individual logs from multiple devices can be difficult.
- SIEM provides a centralized platform for collecting and analyzing logs.
- SIEM performs log collection, normalization, and correlation.
- It helps detect suspicious activities and generate security alerts.
- SOC Analysts use SIEM to monitor alerts, investigate incidents, and identify potential threats.

**Why is SIEM Important?**

Imagine an organization has hundreds of computers, servers, firewalls, and other network devices.

Each device generates its own logs. Checking every device separately would take a lot of time.

SIEM solves this problem by collecting logs from different sources into one centralized platform. This allows SOC Analysts to search, correlate, and investigate activities more efficiently.

### 2. SIEM – Log Sources and Challenges of Log Management

**What are Log Sources?**

Log Sources are devices, systems, or applications that generate logs containing information about their activities.

Devices connected to a network continuously generate logs, which provide useful information during security investigations.

Log sources are mainly divided into two categories:

**1. Host-Centric Logs**

- These logs record activities related to individual systems and endpoints.
- They provide information about what happens inside a computer or server.
- Examples include authentication activities, file access, and process execution.

**2. Network-Centric Logs**

- These logs record network communication and traffic activities.
- They provide information about communication between devices and services.
- Examples include SSH, FTP, VPN, and web traffic logs.

**Challenges of Log Management**

Investigating isolated logs from multiple devices creates several challenges.

The five major challenges are:

| Challenge | Description |
|---|---|
| Numerous Log Sources | Organizations have many devices and applications generating large amounts of logs. |
| No Centralization | Logs are stored in different locations, making investigation difficult. |
| Limited Context | Individual logs may not provide enough information to understand an incident completely. |
| Limited Analysis | Manually analyzing large amounts of log data takes time and effort. |
| Format Issues | Different devices and applications generate logs in different formats. |

**How SIEM Helps**

- Collects logs from multiple sources into one centralized platform.
- Converts different log formats into a consistent structure.
- Connects related events from different devices.
- Provides additional context during investigations.
- Helps analysts understand the sequence of events during an attack.

For example, a failed login event from a Windows system and a suspicious network connection from a firewall may be related. SIEM can help correlate these events and provide a clearer picture of the activity.

### 3. SIEM – Features and Capabilities

SIEM provides several features that help SOC teams monitor and investigate security activities.

**1. Centralized Log Collection**

- Collects logs from different sources into one location.
- Sources may include endpoints, servers, firewalls, and applications.
- Makes log monitoring and investigation easier.

**2. Parsing**

- Parsing breaks raw log messages into separate fields.
- It helps SIEM identify useful information such as IP addresses, usernames, timestamps, and event IDs.

**3. Normalization**

- Different devices may generate logs in different formats.
- Normalization converts these logs into a consistent format.
- It allows analysts and detection rules to work with information more consistently.

**4. Correlation**

- Correlation connects related events from multiple log sources.
- It helps identify suspicious patterns that may not be visible in individual logs.
- It provides additional context during security investigations.

**5. Real-Time Alerting**

- SIEM monitors incoming logs and evaluates detection rule conditions.
- When the required conditions are satisfied, SIEM generates an alert.
- This helps SOC Analysts identify suspicious activities quickly.

**6. Dashboards**

- Dashboards display important security information in an organized format.
- They help analysts monitor alerts, events, and security activities.
- They provide a quick overview of the organization's security environment.

**Additional SIEM Capabilities**

| Feature | Purpose |
|---|---|
| Threat Intelligence Integration | Uses threat intelligence information to help identify known malicious indicators. |
| Data Retention | Stores logs for a defined period for future investigations and compliance requirements. |
| Powerful Searching | Allows analysts to search and filter large amounts of log data. |

**SOC Analyst Relevance**

SOC Analysts use these SIEM features to monitor alerts, investigate suspicious activities, correlate events, and identify potential security incidents.

### 4. SIEM – Log Sources and Log Ingestion

Different devices generate logs that provide useful information about their activities. These logs must be collected and transferred into the SIEM platform before they can be analyzed.

**Common Log Sources**

**1. Windows Event Viewer**

- Windows records activities performed by users, applications, and the operating system.
- Event Viewer allows analysts to view and investigate these recorded events.
- Windows Security Logs are useful for investigating authentication and security-related activities.

**2. Linux Logs**

- Linux stores many system and application logs inside the `/var/log/` directory.
- These logs help investigate system activities, authentication events, and application behavior.

**3. Cron Logs**

- Cron is used to schedule tasks in Linux.
- Cron logs record information about scheduled task activities.
- They help analysts investigate suspicious or unexpected scheduled tasks.

**4. Apache Access Logs**

- Apache access logs record requests made to a website and the corresponding server responses.
- They help investigate suspicious website requests and web application activities.

**What is Log Ingestion?**

Log Ingestion is the process of collecting logs from different sources and bringing them into a SIEM platform for monitoring and analysis.

**Common Log Ingestion Methods**

**1. Agent / Forwarder**

- An agent or forwarder is software installed on a device.
- It collects logs from that device and forwards them to the SIEM platform.
- It helps automate log collection.

**2. Syslog**

- Syslog is a standard protocol used to transmit log messages.
- It allows network devices and systems to send logs to a centralized logging server or SIEM.

**3. Manual Upload**

- Analysts can manually upload offline log files into a SIEM.
- This method is useful when logs are already stored as files and need to be investigated.

**4. Port-Forwarding**

- Log sources can send data to a SIEM listening on a configured port.
- The SIEM receives the incoming log data through that port.

**SOC Analyst Relevance**

SOC Analysts should understand both log sources and ingestion methods because knowing where logs originate helps them identify the right information during an investigation.

### 5. SIEM – Detection Rules and Alert Investigation

**What are Detection Rules?**

Detection rules are logical conditions configured in a SIEM to identify suspicious activities from collected logs and generate security alerts.

These rules examine log fields and their values to determine whether specific activities match a suspicious pattern.

**Examples of Detection Rules**

- Multiple failed login attempts from the same source.
- Suspicious USB device connections.
- Unusual outbound network traffic.
- Suspicious process execution.
- Attempts to clear Windows event logs.

**Important Windows Event IDs**

| Event ID | Description |
|---|---|
| 104 | Records an event log being cleared. |
| 4688 | Records process creation activity. |

**Detecting Process Execution**

Windows Event ID 4688 records process creation activity.

For example, the `whoami` command displays the current user's identity.

If the relevant process creation auditing is configured, SIEM can examine Event ID 4688 logs to identify the execution of `whoami.exe`.

This can help analysts investigate unexpected command execution on a Windows system.

**Importance of Normalized Logs**

- Different log sources may use different formats.
- Normalization converts their information into a consistent structure.
- Detection rules can then work more consistently across multiple log sources.

**Alert Investigation Process**

When a detection rule identifies suspicious activity, SIEM generates an alert. SOC Analysts must investigate the alert before deciding whether it represents a genuine threat.

The investigation generally involves:

1. Reviewing the generated alert.
2. Examining the associated log events.
3. Checking the detection rule conditions.
4. Collecting additional information and evidence.
5. Determining whether the activity is legitimate or malicious.
6. Classifying the alert and taking appropriate action.

**True Positive**

A True Positive is an alert that is investigated and confirmed to represent genuine suspicious or malicious activity.

- Requires further investigation.
- May require incident response actions.
- Should be documented and escalated when necessary.

**False Positive**

A False Positive is an alert that initially appears suspicious but is confirmed to be legitimate activity.

- Does not represent a genuine security threat.
- May indicate that a detection rule needs tuning.
- Helps security teams improve detection accuracy.

**Role of SOC Analyst L1**

SOC Analysts L1 play an important role in:

- Monitoring SIEM alerts.
- Reviewing associated log events.
- Investigating suspicious activities.
- Checking detection rule conditions.
- Classifying alerts as True Positives or False Positives.
- Documenting investigation findings.
- Escalating confirmed threats to higher-level analysts.

## Practical Experience

During this lab, I learned how SIEM works and why it is an important security solution in a SOC environment.

I explored different log sources, including Windows Event Viewer, Linux logs, Cron logs, and Apache access logs. I also learned about the challenges of managing logs from multiple devices and how SIEM addresses these challenges through centralized collection, parsing, normalization, and correlation.

Additionally, I studied different log ingestion methods, SIEM detection rules, and important Windows Event IDs such as 104 and 4688.

I also learned how SOC Analysts investigate generated alerts and classify them as True Positives or False Positives based on investigation evidence.

## SOC Analyst Relevance

SIEM is one of the most important technologies used by SOC Analysts because it provides centralized visibility into an organization's security activities.

As a SOC Analyst L1, understanding SIEM helps me:

- Understand how logs are collected from different devices and applications.
- Identify host-centric and network-centric log sources.
- Understand the challenges of log management.
- Recognize the importance of parsing and normalization.
- Understand how correlation connects related security events.
- Monitor SIEM dashboards and investigate generated alerts.
- Understand different log ingestion methods.
- Identify suspicious activities using detection rules.
- Investigate Windows Event IDs and process execution logs.
- Classify alerts as True Positives or False Positives.
- Document investigation findings and escalate confirmed incidents.

For example, if a SIEM generates an alert about repeated failed login attempts, I can examine the related authentication logs, identify the source IP address, review the timestamps, and determine whether the activity represents a genuine threat.

## Key Takeaways

- SIEM stands for Security Information and Event Management.
- SIEM is a core security solution used in a SOC.
- SIEM collects, normalizes, and correlates logs from different sources.
- Devices that generate logs are called Log Sources.
- Host-Centric Logs record activities related to individual systems, while Network-Centric Logs record network communication.
- The five major log management challenges are numerous log sources, no centralization, limited context, limited analysis, and format issues.
- Parsing breaks raw logs into separate fields, while normalization converts logs into a consistent format.
- Correlation connects related events from different sources.
- Log ingestion brings logs into a SIEM through agents, Syslog, manual uploads, or port-based communication.
- Detection rules identify suspicious activities and generate alerts.
- Windows Event ID 104 records an event log being cleared, while Event ID 4688 records process creation.
- SOC Analysts investigate alerts, classify them as True Positives or False Positives, document findings, and escalate confirmed threats.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Introduction to SIEM
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.