# TryHackMe – Metasploit: Exploitation

## Lab Completion Proof

![Lab Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the Metasploit: Exploitation room.*

## Overview

In this room, I learned how to use Metasploit for port scanning, service identification, database management, vulnerability discovery, and exploitation. I also learned how to manage active sessions and generate payloads using MSFvenom.

The lab helped me understand how different Metasploit modules work together during a penetration testing process.

## What I Learned

### 1. Port Scanning and Service Identification

Metasploit provides auxiliary modules that help identify open ports and services running on a target system.

I learned how to search for and use different scanning modules.

**Important commands:**

| Command | Description |
|---|---|
| `search portscan` | Searches for available port-scanning modules. |
| `use auxiliary/scanner/portscan/tcp` | Selects the TCP port scanner. |
| `show options` | Displays the scanner's parameters. |
| `nmap -sS 10.10.12.229` | Runs an Nmap TCP SYN scan from msfconsole. |
| `use auxiliary/scanner/discovery/udp_sweep` | Selects the UDP service discovery module. |
| `run` | Executes the selected auxiliary module. |
| `use auxiliary/scanner/smb/smb_version` | Selects the SMB version scanner. |
| `use auxiliary/scanner/smb/smb_enumshares` | Selects the SMB share enumeration module. |
| `search smb` | Searches for SMB-related modules. |
| `search ssh` | Searches for SSH-related modules. |

**What I understood:**

- Port scanning helps identify open ports on a target.
- Service identification helps determine which services are running.
- SMB scanning can help identify SMB versions and available shares.
- UDP sweeps help discover services communicating over UDP.

### 2. Metasploit Database

Metasploit can use a PostgreSQL database to store information collected during security assessments.

This makes it easier to manage scan results, hosts, services, vulnerabilities, notes, and other collected information.

**Important commands:**

| Command | Description |
|---|---|
| `systemctl start postgresql` | Starts the PostgreSQL service. |
| `sudo -u postgres msfdb init` | Initializes the Metasploit database. |
| `sudo -u postgres msfdb delete` | Deletes the existing Metasploit database. |
| `msfconsole` | Starts the Metasploit console. |
| `db_status` | Checks the database connection. |
| `workspace` | Lists available workspaces. |
| `workspace -a tryhackme` | Creates a workspace named `tryhackme`. |
| `workspace default` | Switches to the default workspace. |
| `workspace -h` | Displays workspace options. |
| `db_nmap -sV -p- TARGET_IP` | Runs an Nmap scan and saves the results in the database. |
| `hosts` | Lists saved hosts. |
| `services` | Lists saved services. |
| `hosts -R` | Loads saved host IP addresses into `RHOSTS`. |
| `services -S netbios` | Searches for NetBIOS services. |
| `db_import FILE` | Imports scan results into the database. |
| `db_export FILE` | Exports database information. |
| `vulns` | Lists stored vulnerabilities. |
| `notes` | Lists stored notes. |
| `loot` | Lists collected loot. |

**What I understood:**

- PostgreSQL is used to store Metasploit assessment data.
- Workspaces help organize information for different projects or targets.
- `db_nmap` saves scan results directly into the Metasploit database.
- The `hosts` and `services` commands help review discovered systems and services.
- The database makes it easier to continue an assessment without repeating the same information-gathering steps.

### 3. Finding Vulnerabilities

I learned how Metasploit uses auxiliary modules to check for possible security weaknesses, including weak or default credentials.

Different module options control which usernames and passwords are tested and how the attempts are performed.

**Important options:**

| Option | Description |
|---|---|
| `RHOSTS` | Target IP address, IP range, CIDR range, or hosts file. |
| `RPORT` | Target VNC service port. The default is 5900. |
| `PASSWORD` | A specific password to test. |
| `PASS_FILE` | File containing passwords, one password per line. |
| `USERNAME` | A specific username to authenticate as. |
| `USER_FILE` | File containing usernames, one username per line. |
| `USERPASS_FILE` | File containing username and password pairs. |
| `BLANK_PASSWORDS` | Tests blank passwords for users. |
| `USER_AS_PASS` | Tests usernames as their own passwords. |
| `BRUTEFORCE_SPEED` | Controls the speed of credential guessing, from 0 to 5. |
| `THREADS` | Number of concurrent threads. Maximum one per host. |
| `STOP_ON_SUCCESS` | Stops guessing when valid credentials are found for a host. |
| `VERBOSE` | Controls whether output is displayed for all attempts. |
| `DB_ALL_CREDS` | Tries username/password combinations stored in the current Metasploit database. |
| `DB_ALL_PASS` | Adds passwords stored in the database to the password list. |
| `DB_ALL_USERS` | Adds usernames stored in the database to the username list. |

**What I understood:**

- `RHOSTS` identifies the target system.
- `USERNAME` and `PASSWORD` allow testing specific credentials.
- `USER_FILE` and `PASS_FILE` allow testing credentials from wordlists.
- `THREADS` controls concurrent attempts.
- `STOP_ON_SUCCESS` can stop further attempts after valid credentials are found.
- Database credential options allow Metasploit to reuse previously collected credentials.

These options are useful when checking for weak authentication and default credentials in an authorized testing environment.

### 4. Exploiting Vulnerabilities and Working with Sessions

I learned how to search for Metasploit exploit modules, configure them, select compatible payloads, and manage sessions created after successful exploitation.

**Important commands:**

| Command | Description |
|---|---|
| `search` | Searches for available Metasploit modules. |
| `info` | Displays detailed information about a module. |
| `use` | Selects a module. |
| `show payloads` | Lists compatible payloads. |
| `set payload` | Selects a payload. |
| `show options` | Displays module and payload options. |
| `set LHOST` | Sets the local listening address. |
| `exploit` | Executes the selected exploit. |
| `CTRL + Z` | Backgrounds an active session. |
| `sessions` | Lists active sessions. |
| `sessions -h` | Displays session management options. |
| `sessions -i 1` | Interacts with session 1. |
| `sessions -k 1` | Terminates session 1. |

**What I understood:**

- An exploit module targets a particular vulnerability.
- A payload determines what happens after successful exploitation.
- `LHOST` specifies the local address used for a reverse connection.
- After successful exploitation, Metasploit may create a session.
- Sessions allow interaction with the compromised system.
- Backgrounding a session allows me to return to the Metasploit console without closing it.

### 5. MSFvenom

MSFvenom is a Metasploit tool used to generate payloads for different operating systems and output formats.

It replaced the older tools `Msfpayload` and `Msfencode`.

**Important points I learned:**

1. MSFvenom generates payloads for different platforms and formats.
2. `msfvenom -l payloads` lists available payloads.
3. `msfvenom --list formats` lists supported output formats.
4. The `-e` option specifies an encoder.
5. Encoding changes the payload representation but does not guarantee antivirus evasion.
6. A reverse payload requires a handler to receive the incoming connection.
7. `exploit/multi/handler` is used to handle connections from separately generated payloads.
8. The handler's payload, `LHOST`, and `LPORT` must match the generated payload's settings.
9. A successful connection may provide a regular command shell or a Meterpreter session.

**What I understood:**

- MSFvenom is useful for generating payloads separately from the exploitation process.
- A reverse payload attempts to connect back to the listening system.
- A handler waits for and manages the incoming connection.
- The payload configuration on both sides must match for the connection to work.
- Meterpreter provides an advanced interactive session with additional capabilities compared to a regular command shell.

## Practical Experience

During this room, I practiced using Metasploit for different stages of a security assessment.

- Used port-scanning and service-identification modules.
- Explored SMB and SSH-related modules.
- Started and configured the Metasploit database.
- Created and switched between workspaces.
- Stored and reviewed host and service scan results.
- Learned how to configure vulnerability-scanning options.
- Explored exploit modules, payload selection, and session management.
- Learned how to generate payloads and configure a handler using MSFvenom.

## SOC Analyst Relevance

Understanding Metasploit is useful for a SOC Analyst because it helps recognize the techniques attackers may use during an attack.

- **Port Scanning:** Helps identify network reconnaissance activities.
- **Service Identification:** Helps understand which services attackers may target.
- **Database Management:** Helps organize information collected during security assessments.
- **Vulnerability Discovery:** Helps understand how attackers identify weak services and authentication.
- **Exploitation:** Helps understand how vulnerabilities can be used to gain unauthorized access.
- **Session Management:** Helps understand what an attacker may do after gaining access.
- **MSFvenom:** Helps recognize generated payloads and understand how reverse connections can appear in network traffic.

This knowledge can help SOC analysts investigate suspicious scanning, exploitation attempts, unusual network connections, and possible post-exploitation activities.

## Key Takeaways

- Metasploit is useful for port scanning, service identification, vulnerability discovery, and exploitation.
- Auxiliary modules help perform scanning and information gathering.
- The Metasploit database stores hosts, services, vulnerabilities, notes, and other collected information.
- Workspaces help organize assessment data.
- Exploit modules target vulnerabilities, while payloads define the actions performed after successful exploitation.
- Sessions allow interaction with systems after successful exploitation.
- MSFvenom generates payloads for different platforms and formats.
- A reverse payload needs a correctly configured handler to receive its connection.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Metasploit: Exploitation
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.