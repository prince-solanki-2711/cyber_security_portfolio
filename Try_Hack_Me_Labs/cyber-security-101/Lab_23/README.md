# TryHackMe – CVE-2024-21413: Microsoft Outlook Moniker Link Vulnerability

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Proof of completion of the CVE-2024-21413 room on TryHackMe.*

## Overview

In this room, I learned about CVE-2024-21413, a security vulnerability in Microsoft Outlook related to specially crafted Moniker Links.

I explored how Outlook handles HTML emails and hyperlinks, how the vulnerability can bypass Protected View, and how Windows may attempt SMB authentication when a victim clicks a malicious link.

I also gained hands-on experience with the exploitation process using Python and Responder to capture a NetNTLMv2 authentication response. Additionally, I learned about attack detection using YARA and Wireshark and different methods to mitigate and prevent this vulnerability.

## What I Learned

### 1. Introduction to CVE-2024-21413

CVE-2024-21413 is a security vulnerability in Microsoft Outlook that involves a security feature bypass through specially crafted Moniker Links.

Outlook supports HTML emails and different types of hyperlinks. Some hyperlinks, known as Moniker Links, can interact with external Windows applications.

The vulnerability allows an attacker to craft a malicious link that can bypass Outlook's Protected View protection under certain conditions.

Important concepts:

| Term | Description |
|---|---|
| CVE-2024-21413 | Microsoft Outlook Moniker Link vulnerability. |
| Microsoft Outlook | Email application that supports HTML emails and hyperlinks. |
| Moniker Link | A special type of link that can interact with external Windows applications. |
| Protected View | Security feature designed to help protect users from potentially unsafe email content and files. |
| `file://` | URI scheme used to access files and network resources. |
| SMB | Server Message Block protocol used for network file sharing and related communication. |
| NetNTLMv2 | Challenge-response authentication mechanism used in Windows network authentication. |

### 2. How the Moniker Link Vulnerability Works

I learned how CVE-2024-21413 uses a specially crafted Moniker Link to bypass Outlook's Protected View.

**Normal Outlook Behaviour**

- Outlook supports HTML emails.
- HTML emails can contain hyperlinks.
- Outlook normally applies security protections when potentially unsafe external applications or resources are opened.
- Protected View helps prevent potentially unsafe content from performing certain actions.

**How the Vulnerability Works**

The vulnerability involves a specially crafted `file://` Moniker Link.

Important points:

- Adding the `!` character followed by additional text to the specially crafted link can bypass the relevant Outlook protection.
- When the victim clicks the link, Windows may attempt to access a remote SMB resource.
- Windows may automatically attempt authentication using the victim's Windows credentials.
- An attacker controlling the remote resource may capture the victim's NetNTLMv2 authentication response.

This vulnerability is also associated with potential Remote Code Execution (RCE) through Windows COM. However, the lesson I completed did not demonstrate that technique.

### 3. Exploiting the Vulnerability and Capturing NetNTLMv2

I gained hands-on experience understanding how the vulnerability can be exploited in the TryHackMe lab environment.

The practical exercise demonstrated how a malicious HTML email containing a specially crafted Moniker Link can trigger Windows authentication activity.

**Tools Used**

| Tool | Purpose |
|---|---|
| Python | Used to create and send the specially crafted email. |
| `smtplib` | Python library used to connect to an SMTP server and send emails. |
| Responder | Used to listen for network authentication requests and capture authentication responses. |
| Microsoft Outlook | Used to receive and interact with the crafted email. |
| AttackBox | TryHackMe environment used to perform the practical exercise. |

**Understanding the Attack Flow**

The complete attack process can be understood as follows:

1. The attacker prepares a malicious HTML email.
2. A Python Proof of Concept (PoC) creates the email containing a Moniker Link.
3. The email is sent to the victim.
4. The SMTP server delivers the email.
5. The victim clicks the malicious hyperlink.
6. Outlook's Protected View protection is bypassed.
7. Windows attempts to access a remote SMB resource.
8. The victim's system attempts SMB authentication.
9. Responder listens for the authentication activity.
10. The NetNTLMv2 authentication response is captured on the AttackBox.

**Important Understanding**

Capturing a NetNTLMv2 response does not mean the attacker has directly obtained the victim's plain-text password.

It is an authentication response that may be subjected to offline password-cracking attempts if the password is weak.

### 4. Understanding Proof of Concept (PoC), Python and Responder

I learned about the tools involved in demonstrating this vulnerability.

**Proof of Concept (PoC)**

A PoC is a practical demonstration showing how a particular vulnerability can be triggered or exploited.

In this lab, a Python PoC was used to prepare and send an HTML email containing a specially crafted Moniker Link.

**Python smtplib**

Python's `smtplib` library is used to communicate with an SMTP server and send emails.

It helped demonstrate how a specially crafted email could be delivered to the target Outlook environment.

**Responder**

Responder is a tool used to listen for network authentication activity and capture certain authentication responses.

In this lab, Responder was used to capture the NetNTLMv2 response generated when Windows attempted SMB authentication.

### 5. Detection Using YARA and Wireshark

I learned about using YARA and Wireshark to help detect and investigate activity related to this vulnerability.

**YARA**

YARA is a pattern-matching tool used to identify files or content based on defined rules.

In cybersecurity, YARA rules can help security analysts identify suspicious files, malicious patterns, and known indicators.

For this vulnerability, YARA can help identify suspicious content associated with specially crafted Moniker Links.

**Wireshark**

Wireshark is a network protocol analyser used to capture and inspect network traffic.

It helps analysts investigate suspicious network activity, including SMB communication and authentication attempts.

In this scenario, Wireshark can help identify:

- Unexpected SMB traffic.
- Connections to suspicious remote systems.
- Network authentication activity.
- Unusual communication triggered after interacting with an email link.

Using YARA and Wireshark together can help investigate suspicious email content and related network activity.

### 6. Mitigation and Prevention

I learned that organisations should apply security updates and follow safe email security practices to reduce the risk of this vulnerability.

**Important Prevention Methods**

- Keep Microsoft Outlook and Microsoft Office updated.
- Apply the security patches released by Microsoft for CVE-2024-21413.
- Avoid clicking suspicious links received through email.
- Be careful when opening unexpected email attachments.
- Use email security solutions to detect suspicious HTML content and links.
- Restrict unnecessary outbound SMB connections to untrusted networks.
- Monitor unusual SMB authentication activity.
- Use strong and unique passwords to reduce the impact of password-cracking attempts.
- Enable multi-factor authentication where supported.

**Why Patching Is Important**

Microsoft released security updates to address this vulnerability. Keeping Outlook and Office updated helps protect systems against known vulnerabilities.

## Practical Experience

During this room, I gained hands-on experience with the exploitation of the Microsoft Outlook Moniker Link vulnerability in the authorised TryHackMe lab environment.

I used Python to prepare and send a specially crafted HTML email containing a Moniker Link. I then used Microsoft Outlook to interact with the email and understand how the vulnerability could bypass Protected View.

I also used Responder to listen for authentication activity and capture the NetNTLMv2 response generated through SMB authentication.

Along with the exploitation process, I learned how YARA and Wireshark can help detect suspicious content and investigate related network activity.

This practical exercise helped me understand how a malicious email can lead to unexpected network authentication activity.

## SOC Analyst Relevance

Understanding CVE-2024-21413 is useful for a SOC Analyst because:

- It helps identify email-based security threats and vulnerability exploitation attempts.
- It helps understand how malicious hyperlinks can trigger unexpected system behaviour.
- It provides knowledge of SMB authentication and NetNTLMv2 responses.
- It helps investigate suspicious outbound SMB connections.
- It helps understand how tools such as Responder can be used during authorised security testing.
- It provides practical experience with Python-based Proof of Concept scripts.
- It helps understand how YARA rules can identify suspicious content.
- It helps analyse network traffic using Wireshark.
- It highlights the importance of patch management and email security controls.

**Important SOC Monitoring Points**

A SOC Analyst should pay attention to:

- Emails containing suspicious `file://` Moniker Links.
- Unexpected SMB connections to external or untrusted systems.
- Unusual NetNTLMv2 authentication activity.
- Suspicious email hyperlinks and HTML content.
- Repeated authentication attempts involving unexpected remote systems.
- Systems running vulnerable or unpatched Outlook versions.

## Key Takeaways

- CVE-2024-21413 is a Microsoft Outlook Moniker Link vulnerability.
- Outlook supports HTML emails and different types of hyperlinks.
- Moniker Links can interact with external Windows applications.
- A specially crafted `file://` Moniker Link can bypass the relevant Protected View protection.
- The `!` character followed by additional text is involved in the bypass.
- SMB may trigger Windows authentication when accessing a remote network resource.
- An attacker may capture the victim's NetNTLMv2 authentication response.
- Python's `smtplib` library can be used to send crafted emails.
- Responder can listen for network authentication activity.
- YARA and Wireshark can help detect and investigate suspicious activity.
- Capturing a NetNTLMv2 response does not directly reveal the plain-text password.
- Applying security updates and monitoring SMB traffic are important prevention measures.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** CVE-2024-21413: Microsoft Outlook Moniker Link Vulnerability
- **Status:** Completed

## Disclaimer

These notes document my learning and hands-on experience from an authorized TryHackMe lab environment and are intended for educational purposes.