# TryHackMe – IDS Fundamentals

## Lab Completion Proof

![IDS Fundamentals Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the IDS Fundamentals room on TryHackMe.*

## Overview

In this room, I learned about Intrusion Detection Systems (IDS), their different types, and how they help security teams identify suspicious activities.

I also explored Snort, an open-source IDS solution used to monitor network traffic. I learned about its operating modes, rule creation, and analysing network traffic using PCAP files.

## What I Learned

### 1. Introduction to Intrusion Detection System (IDS)

- IDS stands for **Intrusion Detection System**.
- It monitors network traffic or individual system activities to identify suspicious behaviour.
- A firewall mainly controls whether network traffic is allowed or denied.
- An IDS helps detect suspicious activities that may occur even after a connection has passed through the firewall.
- IDS detects suspicious activities and generates alerts for security analysts.
- Analysts investigate these alerts to determine whether a response is required.

**Types of IDS based on monitoring:**

- **NIDS (Network Intrusion Detection System):** Monitors network traffic to identify suspicious communication and potential attacks.
- **HIDS (Host Intrusion Detection System):** Monitors activities on an individual system, such as file changes, processes, and system events.

### 2. Types of IDS

IDS solutions can be categorized based on their deployment and detection methods.

**Based on deployment:**

- **HIDS:** Monitors activities on individual systems.
- **NIDS:** Monitors network traffic across a network.

**Based on detection methods:**

**Signature-Based IDS**

- Identifies threats by matching network traffic or system activities against known attack signatures.
- It is effective at detecting known threats.
- It may fail to detect zero-day attacks or new threats when matching signatures are not available.

**Anomaly-Based IDS**

- Identifies suspicious activities by comparing current behaviour with an established normal behaviour baseline.
- It can potentially detect unknown or previously unseen attacks.
- It may generate more false positives when legitimate activities differ from the normal baseline.

**Hybrid IDS**

- Combines signature-based and anomaly-based detection techniques.
- It uses both known attack patterns and unusual behaviour to identify potential threats.

The selection of an IDS depends on the organization's network size, security requirements, threat environment, and available resources.

### 3. Introduction to Snort

- Snort is a widely used open-source IDS solution developed in 1998.
- It monitors network traffic and identifies suspicious activities using detection rules.
- Snort provides built-in rule files containing patterns of known attacks.
- Administrators can also create custom rules to detect specific network activities.

**Three main operating modes of Snort:**

| Mode | Description |
|---|---|
| Packet Sniffer | Displays network packets without performing rule-based IDS detection. |
| Packet Logging | Captures and saves network traffic into PCAP files for later analysis. |
| NIDS Mode | Monitors network traffic and generates alerts when detection rules match. |

**NIDS Mode** is the primary mode used for Snort's intrusion detection functionality.

### 4. Snort – Rule Creation and PCAP Analysis

**How Snort Captures Network Traffic**

- Snort captures network traffic through its configured network interface.
- Promiscuous mode allows a network interface to accept frames addressed to other hosts.
- On a switched network, Snort may need a switch mirror port or network TAP to observe traffic that would otherwise be sent to other ports.
- Snort 3 uses `snort.lua` as its main configuration file.

**Snort Rules**

Snort rules define which network traffic should be detected and what action should be taken when a rule matches.

A Snort rule generally contains:

- **Action:** Defines what Snort should do when the rule matches.
- **Protocol:** Specifies the protocol, such as TCP, UDP, or ICMP.
- **Source:** Defines the source IP address and port.
- **Destination:** Defines the destination IP address and port.
- **Direction:** Specifies the direction of traffic.
- **Metadata:** Provides additional information about the rule.

**Important Rule Metadata**

| Component | Description |
|---|---|
| `msg` | Defines the message displayed when the rule matches. |
| `sid` | Snort Rule ID used to identify a rule. |
| `rev` | Specifies the revision number of the rule. |

Custom rules can be created and stored inside the `local.rules` file.

**Monitoring Live Network Traffic**

- Snort can monitor live network traffic using the `-i` option.
- The `-i` option specifies the network interface through which Snort captures traffic.

**Analysing PCAP Files**

- Snort can analyse previously captured network traffic using the `-r` option.
- PCAP files contain captured network packets that can be examined later.
- Analysing PCAP files helps security analysts investigate suspicious network activities and understand what happened during a security incident.

PCAP analysis is useful in network forensics and incident investigations because analysts can review previously captured traffic instead of depending only on live monitoring.

## Practical Experience

During this lab, I explored Snort and learned how it can be used to monitor network traffic and identify suspicious activities.

I also learned how to:

- Understand the different operating modes of Snort.
- Understand the structure and components of Snort detection rules.
- Create custom detection rules inside `local.rules`.
- Monitor live network traffic through a configured network interface.
- Analyse previously captured network traffic using PCAP files.

## SOC Analyst Relevance

Understanding IDS is important for a SOC Analyst because it helps identify suspicious network activities and potential security threats.

- **Alert Monitoring:** IDS generates alerts when suspicious traffic matches detection rules.
- **Threat Detection:** Helps identify known attacks and unusual network behaviour.
- **Alert Investigation:** Analysts examine IDS alerts to understand the source, destination, and nature of suspicious traffic.
- **Network Forensics:** PCAP analysis helps investigate network communication related to security incidents.
- **Rule Management:** Custom detection rules help security teams monitor activities specific to their organization's environment.
- **Incident Response:** IDS alerts provide useful information that helps analysts decide whether further investigation or response is required.

## Key Takeaways

- IDS monitors network traffic or system activities to identify suspicious behaviour.
- NIDS monitors network traffic, while HIDS monitors individual systems.
- Signature-based, anomaly-based, and hybrid IDS use different detection techniques.
- Snort is an open-source IDS solution that uses rules to identify suspicious network activities.
- Snort provides Packet Sniffer, Packet Logging, and NIDS operating modes.
- Custom Snort rules can be created inside `local.rules`.
- Snort can monitor live traffic and analyse previously captured PCAP files.
- IDS alerts and PCAP analysis are valuable for SOC monitoring and incident investigations.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** IDS Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.