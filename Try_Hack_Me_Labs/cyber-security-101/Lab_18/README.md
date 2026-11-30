# TryHackMe – Nmap: The Basics

## Lab Completion Proof

![Nmap The Basics Lab Completion](screenshot/room-completed.png)

*Screenshot showing successful completion of the Nmap: The Basics room.*

## Overview

In this room, I learned the basics of Nmap, a popular network scanning tool used to discover devices and identify open ports and running services.

I explored different host discovery techniques, TCP and UDP port scanning methods, and how to detect operating systems and service versions.

I also learned how to control scan timing, adjust performance, enable verbose and debugging output, and save scan results in different formats.

## What I Learned

### 1. Nmap Introduction

Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing.

It helps us identify active devices on a network, discover open ports, detect running services, and gather information about target systems.

**Why Nmap is useful:**

- Discovers live hosts on a network.
- Identifies open, closed, and filtered ports.
- Detects running services and their versions.
- Helps identify the operating system of a target.
- Provides information about network security.
- Helps security professionals perform network assessments.

Nmap can be used from the command line and supports different scanning techniques depending on the information we want to collect.

### 2. Nmap Host Discovery

Host discovery is the process of identifying which devices are active or reachable on a network.

Before scanning ports, we can use Nmap to discover live hosts.

**Common host discovery commands:**

| Command | Purpose |
|---|---|
| `nmap 192.168.0.1-10` | Scans an IP address range. |
| `nmap 192.168.0.1/24` | Specifies a subnet as the target. |
| `nmap example.thm` | Scans a hostname. |
| `nmap -sn 192.168.0.1/24` | Discovers live hosts without scanning ports. |
| `sudo nmap -sn 192.168.0.1/24` | Performs host discovery with root privileges. |
| `nmap -sL 192.168.0.1/24` | Lists target IP addresses without scanning them. |
| `nmap -PS22 TARGET` | Uses TCP SYN discovery on port 22. |
| `nmap -PA80 TARGET` | Uses TCP ACK discovery on port 80. |
| `nmap -PU53 TARGET` | Uses UDP discovery on port 53. |

**Examples:**

Scan an IP address range:

```bash
nmap 192.168.0.1-10
```

Scan an entire subnet:

```bash
nmap 192.168.0.1/24
```

Discover live hosts without scanning ports:

```bash
nmap -sn 192.168.0.1/24
```

List target IP addresses without scanning them:

```bash
nmap -sL 192.168.0.1/24
```

Perform TCP SYN host discovery on port 22:

```bash
sudo nmap -PS22 TARGET
```

**Important points:**

- The `-sn` option performs host discovery without a port scan.
- The `-sL` option lists target addresses but does not check whether they are online.
- Running Nmap with `sudo` provides access to raw packet scanning features.
- Host discovery results can depend on firewalls and network configurations.

### 3. Nmap Port Scanning

Port scanning helps identify which network ports are open, closed, or filtered on a target system.

Different services use different ports. For example, SSH commonly uses port 22, HTTP uses port 80, and HTTPS uses port 443.

Nmap provides different scanning techniques to identify these ports.

**Common port scanning commands:**

| Command | Purpose |
|---|---|
| `nmap -sT TARGET` | Performs a TCP Connect Scan. |
| `nmap -sS TARGET` | Performs a TCP SYN Scan (Half-Open Scan). |
| `nmap -sU TARGET` | Performs a UDP Scan. |
| `nmap -F TARGET` | Scans the 100 most common ports. |
| `nmap -p10-1024 TARGET` | Scans ports 10 to 1024. |
| `nmap -p-25 TARGET` | Scans ports 1 to 25. |
| `nmap -p- TARGET` | Scans all 65,535 usable ports. |
| `nmap -p1-1023 TARGET` | Scans well-known ports. |

#### TCP Connect Scan (`-sT`)

A TCP Connect Scan completes the TCP three-way handshake with the target port.

It is useful when raw packet scanning is unavailable, but it can be more noticeable because it completes the connection.

```bash
nmap -sT TARGET
```

#### TCP SYN Scan (`-sS`)

A TCP SYN Scan is also known as a Half-Open Scan.

It sends a SYN packet to the target port and checks the response without completing the full TCP connection.

```bash
sudo nmap -sS TARGET
```

This scan is commonly used because it is efficient and does not complete the TCP handshake.

#### UDP Scan (`-sU`)

A UDP Scan checks for open UDP ports on the target system.

```bash
sudo nmap -sU TARGET
```

UDP scanning can take longer because UDP does not establish connections like TCP, and some ports may not respond.

#### Port Range Scanning

We can specify which ports Nmap should scan.

Scan the first 25 ports:

```bash
nmap -p1-25 TARGET
```

Scan all ports:

```bash
nmap -p- TARGET
```

**Important point:**

Nmap commonly reports ports using states such as open, closed, and filtered. These states help us understand whether a service is accepting connections or whether a firewall is affecting the scan.

### 4. Nmap – OS Detection, Service Detection and Forcing Scans

Nmap provides options to gather more information about the target system.

These options help identify the operating system, running services, and software versions.

**Common options:**

| Option | Purpose |
|---|---|
| `-O` | Detects the target operating system. |
| `-sV` | Detects running services and their software versions. |
| `-A` | Performs an aggressive scan, including OS detection, service detection, scripts, and traceroute. |
| `-Pn` | Skips host discovery and scans the target as if it is online. |

**Examples:**

Detect the operating system:

```bash
sudo nmap -O TARGET
```

Detect service versions:

```bash
nmap -sV TARGET
```

Perform an aggressive scan:

```bash
sudo nmap -A TARGET
```

Skip host discovery:

```bash
nmap -Pn TARGET
```

**Why these options are useful:**

- OS detection helps identify the operating system running on a target.
- Service detection helps identify applications running on open ports.
- Version detection provides information about installed service versions.
- Aggressive scanning combines several information-gathering features.
- `-Pn` is useful when host discovery probes are blocked by a firewall.

### 5. Nmap – Timing and Performance

Nmap provides timing options that allow us to control how quickly scans are performed.

Scan timing can affect the speed, network load, and visibility of a scan.

**Common timing and performance options:**

| Option | Purpose |
|---|---|
| `-T0` to `-T5` | Controls scan timing, from paranoid (slowest) to insane (fastest). |
| `--min-parallelism` | Sets the minimum number of parallel probes. |
| `--max-parallelism` | Sets the maximum number of parallel probes. |
| `--min-rate` | Sets the minimum packet sending rate per second. |
| `--max-rate` | Sets the maximum packet sending rate per second. |
| `--host-timeout` | Sets the maximum time to spend scanning a particular host. |

**Timing templates:**

| Template | Description |
|---|---|
| `-T0` | Paranoid – extremely slow scanning. |
| `-T1` | Sneaky – very slow scanning. |
| `-T2` | Polite – slower scanning with reduced network load. |
| `-T3` | Normal – default timing. |
| `-T4` | Aggressive – faster scanning. |
| `-T5` | Insane – extremely fast scanning. |

**Examples:**

Use aggressive timing:

```bash
nmap -T4 TARGET
```

Set a minimum packet sending rate:

```bash
nmap --min-rate 100 TARGET
```

Set a maximum packet sending rate:

```bash
nmap --max-rate 500 TARGET
```

Set a host timeout:

```bash
nmap --host-timeout 30m TARGET
```

**Important point:**

Faster scans are not always better. Very aggressive timing can overload networks, miss responses, or produce less reliable results. Scan timing should be selected according to the network and assessment requirements.

### 6. Nmap – Verbosity, Debugging and Saving Scan Reports

Nmap provides options to display additional information during a scan and save scan results for later analysis.

#### Verbosity

Verbosity provides more details about what Nmap is doing during a scan.

| Option | Purpose |
|---|---|
| `-v` | Enables verbose output. |
| `-vv` | Increases verbosity. |
| `-v2`, `-v4` | Specifies the verbosity level directly. |

Example:

```bash
nmap -v TARGET
```

#### Debugging

Debugging provides additional technical information about the scanning process.

| Option | Purpose |
|---|---|
| `-d` | Enables debugging output. |
| `-d9` | Enables the maximum debugging level. |

Example:

```bash
nmap -d TARGET
```

#### Saving Scan Reports

Nmap supports different output formats so that scan results can be stored and reviewed later.

| Option | Purpose |
|---|---|
| `-oN filename` | Saves normal output. |
| `-oX filename` | Saves XML output. |
| `-oG filename` | Saves grepable output. |
| `-oA basename` | Saves all three major output formats. |

**Examples:**

Save normal output:

```bash
nmap -oN scan.txt TARGET
```

Save XML output:

```bash
nmap -oX scan.xml TARGET
```

Save grepable output:

```bash
nmap -oG scan.gnmap TARGET
```

Save all three major formats:

```bash
nmap -oA scan_results TARGET
```

**Why saving reports is useful:**

- Keeps a record of scan results.
- Helps compare scans performed at different times.
- Makes it easier to review discovered hosts and services.
- Allows scan results to be used in further analysis and reporting.

## Practical Experience

During this room, I got hands-on experience using Nmap to discover hosts and scan network ports.

I practiced different scanning techniques and learned how to gather information about target systems and their running services.

My practical activities included:

- Scanning IP address ranges and subnets.
- Discovering live hosts using `-sn`.
- Listing target IP addresses using `-sL`.
- Performing TCP SYN, TCP Connect, and UDP scans.
- Scanning specific ports, port ranges, and all ports.
- Detecting operating systems and service versions.
- Using aggressive scans and skipping host discovery with `-Pn`.
- Controlling scan speed using timing templates.
- Adjusting parallelism, packet rates, and host timeouts.
- Using verbosity and debugging options to understand scan activity.
- Saving scan results in normal, XML, and grepable formats.

These activities helped me understand how Nmap can be used to discover devices and collect information about network services.

## SOC Analyst Relevance

Nmap is useful for SOC Analysts because it helps understand network assets, identify exposed services, and investigate unexpected network activity.

- **Host Discovery:** Helps identify active devices on a network.
- **Port Scanning:** Helps identify open ports and potentially exposed services.
- **Service Detection:** Helps identify services and versions that may have known vulnerabilities.
- **OS Detection:** Helps understand the operating systems used by network devices.
- **Scan Timing:** Helps understand how scanning activity can affect network traffic.
- **Scan Reports:** Helps maintain records of network assessments and compare findings.
- **Security Monitoring:** Helps analysts recognize and investigate unexpected scanning activity in network logs.

## Key Takeaways

- Nmap is a network scanning tool used for network discovery and security auditing.
- Host discovery helps identify active devices on a network.
- TCP Connect, TCP SYN, and UDP scans are different port scanning techniques.
- Nmap can detect operating systems, services, and software versions.
- The `-Pn` option skips host discovery.
- Timing options control the speed and performance of scans.
- Verbosity and debugging provide additional information about scanning activity.
- Nmap can save scan reports in normal, XML, and grepable formats.
- Nmap is an important tool for network discovery and security assessments.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Nmap: The Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.