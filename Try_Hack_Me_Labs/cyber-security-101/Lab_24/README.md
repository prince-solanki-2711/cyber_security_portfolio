# TryHackMe – Metasploit: Introduction

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Proof of completion of the Metasploit: Introduction room on TryHackMe.*

## Overview

In this room, I learned about Metasploit, a widely used exploitation framework in cybersecurity. I explored its purpose, different versions, modules, and how to interact with the Metasploit console using `msfconsole`.

I also learned about different Metasploit module types, how to search for and select modules, configure module options, execute modules, and manage sessions.

## What I Learned

### 1. Introduction to Metasploit

Metasploit is a widely used exploitation framework in cybersecurity. It provides different tools and modules that help security professionals perform security assessments and penetration testing.

It supports different activities, including:

- Information gathering.
- Scanning and vulnerability identification.
- Exploitation.
- Post-exploitation.

**Metasploit Versions**

Metasploit has two main versions:

| Version | Description |
|---|---|
| Metasploit Pro | Commercial version that provides a graphical user interface (GUI) and additional features. |
| Metasploit Framework | Open-source version that mainly uses a command-line interface (CLI). |

**Important Metasploit Components**

- **msfconsole:** Main command-line interface used to interact with Metasploit.
- **Modules:** Components that provide different functionalities, such as scanning, exploitation, and payload execution.
- **msfvenom:** Standalone tool used to generate and encode payloads.
- **pattern_create:** Tool used to generate unique patterns during exploit development.
- **pattern_offset:** Tool used to identify offsets in generated patterns during exploit development.

### 2. Metasploit Modules

Metasploit uses modules to perform different security testing activities. Each module has a specific purpose.

I learned about the following module types:

| Module | Main Purpose |
|---|---|
| Auxiliary | Performs scanning, information gathering, crawling, and fuzzing. |
| Encoders | Encodes payloads and changes their representation. |
| Evasion | Attempts to bypass security solutions. |
| Exploits | Takes advantage of vulnerabilities in target systems. |
| NOPs | Performs no operation; useful as buffers in exploit development. |
| Payloads | Code that runs on the target system after successful exploitation. |
| Post | Performs activities after successful exploitation. |

**Understanding the Modules**

- **Auxiliary:** Used for activities such as scanning services and gathering information without necessarily exploiting a vulnerability.
- **Encoders:** Changes the representation of payload data. Encoding does not guarantee that security products will fail to detect it.
- **Evasion:** Contains modules designed to attempt to avoid detection by security solutions.
- **Exploits:** Contains code that takes advantage of known vulnerabilities.
- **NOPs:** Contains instructions that perform no operation and can be useful during exploit development.
- **Payloads:** Defines what happens on the target system after an exploit succeeds.
- **Post:** Contains modules used to gather information or perform other activities after gaining access to a system.

### 3. Working with msfconsole

`msfconsole` is the main command-line interface of the Metasploit Framework. It allows users to search for modules, select them, configure options, and execute them.

**Important Commands**

| Command | Description |
|---|---|
| `msfconsole` | Starts the Metasploit console. |
| `help` | Displays available commands. |
| `help set` | Displays help for a specific command. |
| `history` | Displays previously executed commands. |
| `use` | Selects a module. |
| `show options` | Displays the selected module's configuration options. |
| `show payloads` | Displays payloads compatible with the selected exploit. |
| `show` | Displays available modules from the main console. |
| `set` | Configures a module option. |
| `search` | Searches for relevant modules. |
| `info` | Displays detailed information about a module. |
| `back` | Leaves the current module context. |
| `exit` | Closes the Metasploit console. |

**Understanding the Basic Workflow**

The general workflow for using a Metasploit module is:

1. Start the Metasploit console using `msfconsole`.
2. Search for the required module.
3. Select the module using `use`.
4. View its configuration options using `show options`.
5. Configure the required parameters using `set`.
6. Execute the module when appropriate.

For example, the following commands demonstrate the basic module-selection workflow:

```bash
msfconsole
search type:auxiliary
use auxiliary/scanner/portscan/tcp
show options
info
back
```

This example demonstrates selecting and inspecting a TCP port-scanning module without executing a scan.

### 4. Metasploit – Using Modules

After selecting a module, I learned how to configure its options and manage its execution.

**Module Configuration Commands**

| Command | Purpose |
|---|---|
| `show options` | Displays the selected module's parameters. |
| `set PARAMETER VALUE` | Sets a parameter for the current module. |
| `unset PARAMETER` | Removes a parameter from the current module. |
| `unset all` | Clears all current module parameters. |
| `setg PARAMETER VALUE` | Sets a global parameter. |
| `unsetg PARAMETER` | Removes a global parameter. |

**Understanding Module Options**

Each Metasploit module may require different configuration options.

Some common options include:

- **RHOSTS:** Specifies the remote target host or hosts.
- **RPORT:** Specifies the remote target port.
- **LHOST:** Specifies the local host address used by certain payloads.
- **LPORT:** Specifies the local port used by certain payloads.

The available options depend on the selected module.

**Execution and Session Management Commands**

| Command | Purpose |
|---|---|
| `exploit` | Executes the selected exploit. |
| `exploit -z` | Executes the exploit and backgrounds the session when it opens. |
| `run` | Executes the selected module. |
| `check` | Checks vulnerability status if supported by the module. |
| `background` | Backgrounds the current session. |
| `CTRL + Z` | Alternative way to background a session. |
| `sessions` | Lists active sessions. |
| `sessions -i 2` | Interacts with session ID 2. |
| `back` | Leaves the current module context. |

**Understanding Sessions**

A session is an active connection established with a target after successful exploitation or another supported interaction.

Metasploit provides commands to manage these sessions.

For example:

- `sessions` displays active sessions.
- `sessions -i 2` interacts with session ID 2.
- `background` allows the current session to continue running in the background.

Session management is useful when working with multiple targets or when switching between modules.

## Practical Experience

During this room, I explored the Metasploit Framework and learned how to interact with it through `msfconsole`.

I practised searching for modules, selecting a module, viewing its information, and checking its configuration options.

I also learned how to configure module parameters, understand different module types, execute modules, and manage active sessions.

This room helped me understand the basic workflow of Metasploit and how its different components work together during security testing.

## SOC Analyst Relevance

Understanding Metasploit is useful for a SOC Analyst because:

- It helps understand how attackers use exploitation frameworks.
- It provides knowledge of common exploitation techniques and vulnerability testing.
- It helps identify suspicious exploitation activity during security investigations.
- It helps understand payloads and post-exploitation activities.
- It provides knowledge of auxiliary modules used for scanning and information gathering.
- It helps understand how security professionals test vulnerabilities in authorised environments.
- It helps analysts recognise activities that may indicate exploitation attempts against systems.

## Key Takeaways

- Metasploit is an exploitation framework used in cybersecurity.
- Metasploit supports information gathering, scanning, exploitation, and post-exploitation.
- Metasploit Pro is commercial, while Metasploit Framework is open-source.
- `msfconsole` is the main command-line interface.
- Modules provide different functionalities within Metasploit.
- Auxiliary modules are commonly used for scanning and information gathering.
- Exploit modules take advantage of vulnerabilities.
- Payloads define the code that runs on the target system.
- The `search` command helps find relevant modules.
- The `use` command selects a module.
- The `show options` command displays module configuration options.
- The `set` and `unset` commands help configure module parameters.
- Sessions can be managed using commands such as `sessions`, `background`, and `sessions -i`.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Metasploit: Introduction
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.