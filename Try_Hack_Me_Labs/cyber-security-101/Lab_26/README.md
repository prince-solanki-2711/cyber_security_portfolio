# TryHackMe – Metasploit: Meterpreter

## Lab Completion Proof

![Lab Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the Meterpreter room.*

## Overview

In this room, I learned about Meterpreter, a powerful Metasploit payload used to interact with a target system after successful exploitation.

I explored how Meterpreter works, its different payload types, commonly used commands, process management, and post-exploitation tools. I also learned how attackers may use Meterpreter to gather system information and access sensitive data.

## What I Learned

### 1. Introduction to Meterpreter

Meterpreter is a Metasploit payload that provides specialised commands for interacting with a target system.

It works as an agent within a Command and Control (C2) architecture, allowing an attacker to communicate with and control a compromised system.

**Important points I learned:**

1. Meterpreter is a Metasploit payload that provides specialised commands for interacting with a target system.
2. It operates as an agent within a Command and Control architecture.
3. Meterpreter is designed to run in memory instead of installing itself as a normal executable file.
4. It uses encrypted TLS communication with the Metasploit server.
5. `getpid` displays the PID of the process associated with Meterpreter.
6. `ps` displays the processes running on the target system.
7. Meterpreter may run within an existing process, such as `spoolsv.exe`, instead of appearing as `meterpreter.exe`.
8. `tasklist /m` can display DLLs loaded by Windows processes.
9. Running in memory and using encryption do not make Meterpreter completely undetectable.
10. SOC analysts should understand process behaviour, memory-based activity, and suspicious encrypted network connections.

**What I understood:**

- Meterpreter provides an interactive way to manage a compromised system.
- PID stands for Process ID, which identifies a running process.
- Meterpreter may operate inside an existing process through process migration.
- Memory-based execution means the payload does not necessarily need to be saved as a normal executable file.
- Encrypted communication protects data in transit but does not automatically make malicious activity invisible.

### 2. Meterpreter Payloads

I learned that Meterpreter supports different payload types and platforms.

Meterpreter payloads can be divided into two main types:

**Staged Payloads**

- A staged payload is delivered in multiple parts.
- The first part is called the stager.
- The stager establishes the connection and helps download the remaining payload, called the stage.

**Inline Payloads**

- An inline payload contains the complete payload in one package.
- It does not require a separate stage to be downloaded.

**Platform support:**

Meterpreter supports several platforms, including:

- Windows
- Linux
- Android
- iOS

**Important commands:**

| Command | Description |
|---|---|
| `msfvenom --list payloads \| grep meterpreter` | Lists Meterpreter payloads available in MSFvenom. |
| `show payloads` | Displays payloads compatible with the selected Metasploit module. |

**What I understood:**

- Payload selection depends on the target operating system, available components, and network connection type.
- Staged payloads use a stager and a stage.
- Inline payloads are delivered in one step.
- Choosing the correct payload is important for successful communication with the target system.

### 3. Meterpreter Commands

Meterpreter provides several built-in commands to interact with a target system.

I learned commands for file management, system information, network information, process management, and session control.

**Important commands:**

| Command | Description |
|---|---|
| `help` | Displays all available Meterpreter commands. |
| `background` | Backgrounds the current session. |
| `exit` | Terminates the Meterpreter session. |
| `pwd` | Displays the current directory. |
| `ls` | Lists files and directories. |
| `download` | Downloads files from the target. |
| `upload` | Uploads files to the target. |
| `ifconfig` | Displays network interfaces. |
| `netstat` | Displays network connections. |
| `ps` | Lists running processes. |
| `getpid` | Displays the current process ID. |
| `getuid` | Displays the current user. |
| `sysinfo` | Displays target system information. |
| `shell` | Opens a system command shell. |
| `hashdump` | Attempts to dump Windows SAM database contents. |

**What I understood:**

- `sysinfo` helps identify the target operating system and system details.
- `getuid` helps identify the account under which Meterpreter is running.
- `ifconfig` and `netstat` help gather network information.
- `download` and `upload` allow file transfers.
- `shell` provides access to the target's normal command-line interface.
- `hashdump` attempts to retrieve Windows account password hashes and generally requires sufficient privileges.

### 4. Working with Meterpreter Commands

I also learned how to manage processes, migrate Meterpreter between processes, search for files, and switch between Meterpreter and a normal system shell.

**Important commands:**

| Command | Description |
|---|---|
| `help` | Displays available Meterpreter commands. |
| `getuid` | Displays the current user account. |
| `ps` | Lists running processes. |
| `migrate PID` | Moves Meterpreter to another process using its PID. |
| `hashdump` | Attempts to retrieve Windows SAM password hashes. |
| `search -f filename` | Searches for a specific file. |
| `shell` | Opens a normal command-line shell. |
| `CTRL + Z` | Returns from the system shell to Meterpreter. |

**What I understood:**

- Process migration allows Meterpreter to move from one process to another.
- The `ps` command helps identify available processes and their PIDs.
- The `search` command helps locate specific files on the target.
- The `shell` command switches to the target's normal command shell.
- Pressing `CTRL + Z` allows me to return from the system shell to Meterpreter.

### 5. Meterpreter – Post-Exploitation Tools

Meterpreter provides additional tools and extensions for performing post-exploitation activities.

I learned that extensions can add more functionality to an existing Meterpreter session.

**Important commands and extensions:**

| Command | Description |
|---|---|
| `load` | Loads an extension into Meterpreter. |
| `load python` | Enables Python-related functionality. |
| `python_execute` | Executes Python code through the Python extension. |
| `load kiwi` | Loads credential-related functionality based on Mimikatz. |
| `help` | Displays additional commands available after loading an extension. |

**What I understood:**

- Extensions provide additional capabilities to Meterpreter.
- The Python extension allows Python-related operations.
- Kiwi provides credential-related functionality based on Mimikatz.
- Kiwi can be used to retrieve credentials, examine Kerberos tickets, and access other authentication-related information.
- Post-exploitation activities may include information gathering, credential discovery, privilege escalation, and lateral movement.

These tools demonstrate how attackers may continue interacting with a compromised system after gaining initial access.

## Practical Experience

During this room, I explored Meterpreter and its different capabilities in the TryHackMe lab environment.

- Learned how Meterpreter works as a Metasploit payload.
- Understood staged and inline payloads.
- Explored Meterpreter payloads for different operating systems.
- Practiced commands for system and network information gathering.
- Learned how to manage files and interact with system shells.
- Explored process identification and process migration.
- Learned about Windows SAM hash dumping.
- Explored extensions such as Python and Kiwi.
- Understood different post-exploitation activities.

## SOC Analyst Relevance

Understanding Meterpreter is important for a SOC Analyst because attackers may use it after successfully exploiting a system.

- **Process Monitoring:** Helps identify suspicious processes and unusual process behaviour.
- **Memory-Based Activity:** Helps understand attacks where malicious tools operate mainly in memory.
- **Network Monitoring:** Helps investigate suspicious encrypted connections associated with Command and Control communication.
- **Process Migration:** Helps identify suspicious activity where an unexpected process is running inside another process.
- **Credential Access:** Helps recognize attempts to access password hashes, credentials, and Kerberos tickets.
- **File Activity:** Helps investigate unusual file uploads and downloads.
- **Post-Exploitation:** Helps understand attacker activities after gaining access, including privilege escalation and lateral movement.

A SOC Analyst should not rely only on process names. It is also important to investigate process behaviour, parent-child relationships, loaded modules, memory activity, user accounts, and network connections.

## Key Takeaways

- Meterpreter is a powerful Metasploit payload used to interact with compromised systems.
- It operates as an agent within a Command and Control architecture.
- Meterpreter is designed to operate in memory and uses encrypted TLS communication.
- Staged and inline payloads work differently.
- Meterpreter provides commands for file management, process management, and system information gathering.
- Process migration allows Meterpreter to move into another running process.
- Extensions such as Python and Kiwi provide additional functionality.
- Post-exploitation activities include information gathering, credential discovery, privilege escalation, and lateral movement.
- Memory-based execution and encryption do not guarantee that malicious activity will remain undetected.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Metasploit: Meterpreter
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.