# TryHackMe – Firewall Fundamentals

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about firewalls and how they protect computers and networks by monitoring and controlling incoming and outgoing network traffic.

I explored different types of firewalls, firewall rules, and their basic components. I also learned how to configure Windows Defender Firewall and Linux Firewall using UFW commands.

Additionally, I performed a practical exercise in Windows Firewall by creating a custom inbound rule to block TCP port 80 and observing how it affected network access.

## What I Learned

### 1. Introduction to Firewalls

**What is a Firewall?**

A firewall is a security device or software that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts like a security guard for digital devices and networks by deciding which network connections should be allowed or blocked.

- Firewalls monitor incoming and outgoing network traffic.
- They use predefined rules to control network communication.
- Their primary purpose is to prevent unauthorized network access.
- They help protect systems from unwanted or suspicious connections.
- Firewalls can provide additional security functionalities beyond basic traffic filtering.
- Windows and Linux provide built-in firewall solutions.
- Firewall logs are valuable for SOC Analysts when investigating suspicious network activities.

**Why are Firewalls Important?**

Imagine a computer receiving network connection requests from different devices. Without proper traffic filtering, unwanted connections may reach services running on that computer.

A firewall checks network traffic against configured rules and allows or blocks connections accordingly.

### 2. Types of Firewalls

Firewalls are categorized into different types based on their functionality and traffic inspection capabilities.

**1. Stateless Firewall**

- A stateless firewall examines each network packet independently.
- It does not maintain information about previous packets or active connections.
- It makes filtering decisions based on predefined rules.
- It is generally simpler and faster but has limited connection awareness.

**2. Stateful Firewall**

- A stateful firewall maintains information about active network connections.
- It uses a state table to track connection information.
- It considers the connection state when making filtering decisions.
- It can identify whether a packet belongs to an established or related connection.

**3. Proxy Firewall**

- A proxy firewall acts as an intermediary between a client and a destination server.
- It receives requests from clients and forwards them to the destination.
- It can inspect application-level traffic.
- It helps control communication between internal users and external services.

**4. Next-Generation Firewall (NGFW)**

- NGFW stands for Next-Generation Firewall.
- It provides advanced security features beyond traditional traffic filtering.
- It may include Deep Packet Inspection (DPI), Intrusion Prevention System (IPS), and heuristic analysis.
- It can also perform SSL/TLS inspection when appropriately configured.

**Firewall Types and OSI Model**

Different firewall technologies inspect traffic at different OSI model layers.

- Stateless and stateful packet filtering commonly operate at the Network and Transport layers.
- Proxy firewalls can inspect Application layer traffic.
- NGFWs can inspect traffic across multiple layers using advanced security features.

**SOC Analyst Relevance**

Understanding different firewall types helps SOC Analysts understand how network traffic is inspected and why a particular connection may have been allowed or blocked.

Firewall logs and filtering decisions can provide useful information during suspicious network activity investigations.

### 3. Firewall Rules and Components

**What are Firewall Rules?**

Firewall rules are predefined conditions that control network traffic according to an organization's security requirements.

They determine whether specific network communication should be allowed, denied, or forwarded.

**Six Basic Components of Firewall Rules**

| Component | Description |
|---|---|
| Source Address | Identifies where the network traffic originates. |
| Destination Address | Identifies where the traffic is going. |
| Port | Specifies the source or destination port used for communication. |
| Protocol | Specifies the network protocol, such as TCP or UDP. |
| Action | Defines what the firewall should do with matching traffic. |
| Direction | Identifies whether the traffic is inbound or outbound. |

**Firewall Actions**

**1. Allow**

- Permits network traffic that matches the firewall rule.
- Allows communication between the specified source and destination.

**2. Deny**

- Blocks network traffic that matches the firewall rule.
- Prevents the specified communication from taking place.

**3. Forward**

- Redirects matching traffic to another destination.
- Can be used when traffic needs to be directed through or within a network.

**Firewall Rule Directions**

**Inbound Rules**

- Control incoming network connections.
- Determine which external or remote devices can communicate with a system.
- Example: Blocking incoming connections to TCP port 80.

**Outbound Rules**

- Control outgoing network connections.
- Determine which connections a system can initiate toward other devices or services.
- Example: Blocking an application from communicating with an external server.

**Forward Rules**

- Control traffic that passes through a firewall and is redirected to another destination.
- Commonly used in network routing and traffic redirection configurations.

**SOC Analyst Relevance**

SOC Analysts use firewall rules and firewall logs to investigate suspicious connections, understand network communication, and determine why traffic was allowed or blocked.

### 4. Windows Defender Firewall

**What is Windows Defender Firewall?**

Windows Defender Firewall is a built-in firewall in the Windows operating system that monitors and controls incoming and outgoing network traffic using configured firewall rules.

It helps protect Windows devices from unauthorized network connections.

**Windows Firewall Network Profiles**

Windows provides different network profiles that allow administrators to apply firewall settings according to the network environment.

| Profile | Description |
|---|---|
| Private | Used for trusted networks, such as a home or private office network. |
| Public | Used for less trusted networks, such as public Wi-Fi. |
| Domain | Used when a computer is connected to an organization's domain network. |

Different firewall settings and rules can be applied depending on the active network profile.

**Application Control**

- Administrators can allow or block specific applications through Windows Firewall.
- This helps control which applications are permitted to communicate over the network.

**Custom Firewall Rules**

Administrators can create custom firewall rules to control network traffic based on:

- Protocols such as TCP and UDP.
- Port numbers.
- IP addresses.
- Inbound or outbound direction.
- Network profiles.

**Practical Exercise – Blocking TCP Port 80**

During the practical exercise, I created a custom inbound firewall rule to block TCP port 80 on the Windows VM.

The following observations were made:

1. I created a custom inbound rule to block TCP port 80.
2. While the rule was enabled, the AttackBox could not access the website hosted on the Windows VM.
3. The website remained accessible locally from the Windows VM.
4. After disabling the firewall rule, access from the AttackBox was restored.

**What I Understood**

This practical exercise helped me understand how inbound firewall rules control incoming network connections.

Blocking TCP port 80 prevented the AttackBox from accessing the website through that port, while disabling the rule restored network access.

### 5. Linux Firewall

Linux provides built-in firewall functionality to control network traffic and protect systems from unauthorized connections.

**Netfilter**

- Netfilter is the underlying Linux framework responsible for packet filtering, Network Address Translation (NAT), and connection tracking.
- It provides the functionality used by Linux firewall tools.

**Common Linux Firewall Utilities**

| Tool | Description |
|---|---|
| iptables | A command-line utility used to configure firewall rules through Netfilter. |
| nftables | A modern framework and toolset used to configure packet filtering and NAT. |
| firewalld | A firewall management service that provides dynamic rule management. |
| UFW | Stands for Uncomplicated Firewall and provides an easier way to manage firewall rules. |

**UFW – Uncomplicated Firewall**

UFW makes it easier to configure and manage firewall rules on Linux systems.

**Important UFW Commands**

**1. Check Firewall Status**

```bash
sudo ufw status
```

- Displays whether the firewall is active or inactive.
- Also displays configured firewall rules.

**2. Enable Firewall**

```bash
sudo ufw enable
```

- Activates the UFW firewall.
- Applies the configured firewall policies and rules.

**3. Disable Firewall**

```bash
sudo ufw disable
```

- Turns off the UFW firewall.

**4. Block Incoming SSH Traffic**

```bash
sudo ufw deny 22/tcp
```

- Blocks incoming TCP traffic on port 22.
- Port 22 is commonly used by SSH.

**5. Display Numbered Firewall Rules**

```bash
sudo ufw status numbered
```

- Displays configured firewall rules with their rule numbers.
- Helps identify a particular rule for removal.

**6. Delete a Firewall Rule**

```bash
sudo ufw delete <rule_number>
```

- Removes the firewall rule associated with the specified number.
- The rule number can be identified using `ufw status numbered`.

**Default Firewall Policies**

UFW allows administrators to define default policies for incoming and outgoing traffic.

For example:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

- `deny incoming` blocks incoming traffic by default unless an appropriate allow rule exists.
- `allow outgoing` permits outgoing traffic by default unless another rule blocks it.

These policies help administrators control how a Linux system communicates with other devices.

## Practical Experience

During this lab, I learned how firewalls protect systems by monitoring and controlling network traffic.

I explored different firewall types, including Stateless, Stateful, Proxy, and Next-Generation Firewalls. I also studied the basic components of firewall rules, different firewall actions, and inbound and outbound traffic control.

In the Windows Firewall practical exercise, I created a custom inbound rule to block TCP port 80 and observed how it affected website accessibility from the AttackBox. I also verified that disabling the rule restored access.

Additionally, I learned about Linux firewall technologies such as Netfilter, iptables, nftables, firewalld, and UFW. I explored UFW commands for checking firewall status, enabling and disabling the firewall, blocking traffic, and managing firewall rules.

## SOC Analyst Relevance

Firewalls are important security solutions in an organization because they help control network communication and prevent unauthorized access.

As a SOC Analyst L1, understanding firewalls helps me:

- Understand how firewalls monitor and filter network traffic.
- Identify different types of firewalls and their capabilities.
- Understand inbound and outbound network connections.
- Read firewall rules to understand why traffic is allowed or blocked.
- Investigate suspicious IP addresses, ports, and protocols.
- Analyze firewall logs during security investigations.
- Identify unusual or unauthorized network communication.
- Understand how Windows and Linux firewalls are configured.
- Recognize suspicious connection attempts and possible firewall policy violations.

For example, if a SIEM generates an alert about repeated connection attempts to a server, I can examine firewall logs to identify the source IP address, destination port, protocol, and firewall action.

This information can help determine whether the connection was allowed or blocked and support further investigation.

## Key Takeaways

- A firewall monitors and controls incoming and outgoing network traffic.
- Firewalls use predefined rules to allow, deny, or forward traffic.
- Common firewall types include Stateless, Stateful, Proxy, and NGFW.
- Stateless firewalls inspect packets independently, while stateful firewalls track active connections.
- Firewall rules contain six basic components: Source Address, Destination Address, Port, Protocol, Action, and Direction.
- Inbound rules control incoming connections, while outbound rules control outgoing connections.
- Windows Defender Firewall provides Private, Public, and Domain network profiles.
- Custom Windows Firewall rules can control traffic based on ports, protocols, IP addresses, and direction.
- Netfilter is the underlying Linux framework responsible for packet filtering, NAT, and connection tracking.
- iptables, nftables, firewalld, and UFW are common Linux firewall utilities.
- UFW provides simple commands for managing Linux firewall rules.
- Firewall logs are valuable for SOC Analysts when investigating suspicious network activities.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Firewall Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.