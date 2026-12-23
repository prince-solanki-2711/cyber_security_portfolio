# TryHackMe – Shells Overview

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the Shells Overview room on TryHackMe.*

## Overview

In this room, I learned about shells and how they are used to interact with operating systems. I explored different types of shells, including reverse shells, bind shells, and web shells.

I also learned about tools such as Netcat, Ncat, Socat, and Rlwrap, which are used to establish and interact with shell connections. Additionally, I explored different ways of creating shell payloads using Linux utilities and programming languages such as Bash, PHP, and Python.

Understanding shells is important in cybersecurity because attackers may use them to gain remote access, execute commands, steal information, and perform post-exploitation activities.

## What I Learned

### 1. Shells: What is a Shell?

A shell is software that allows users to interact with an operating system. It commonly provides a command-line interface (CLI) through which users can execute commands and manage the system.

In cybersecurity, the term shell can also refer to a session obtained by an attacker on a compromised system.

**Important Points**

- A shell allows users to interact with an operating system.
- Shells commonly provide a command-line interface.
- Attackers may use shell access to execute commands on compromised systems.
- Shell access can allow remote system control and privilege escalation, depending on the permissions available.
- Attackers may use shells to steal data, maintain persistence, and perform post-exploitation activities.

**Pivoting**

Pivoting means using one compromised system to access other systems within a network.

For example, an attacker who gains access to one internal system may use it as a starting point to reach other systems that are not directly accessible from outside the network.

**SOC Analyst Relevance**

SOC Analysts should monitor suspicious shell activity because unexpected command-line access may indicate a system compromise.

### 2. Shells: Reverse Shell

A reverse shell is also known as a connect-back shell.

In a reverse shell, the target system initiates a connection to the attacker's machine. Once the connection is established, the attacker may interact with the target's command-line shell.

<text weight="semibold">How a Reverse Shell Works</text>

1. The attacker prepares a listener on their machine.
2. A payload runs on the target system.
3. The target initiates an outbound connection to the attacker's machine.
4. The listener receives the connection.
5. The attacker gets command-line access, depending on the privileges of the compromised account.

**Netcat Listener**

Netcat is a networking utility that can be used to listen for incoming connections and interact with network services.

The following command shows the basic structure of a Netcat listener:

```bash
nc -lvnp <PORT>
```

**Understanding the Options**

| Option | Description |
|---|---|
| `-l` | Starts listening mode. |
| `-v` | Enables verbose output. |
| `-n` | Disables DNS resolution. |
| `-p` | Specifies the listening port. |

**Named Pipes**

- Named pipes are used for communication between processes.
- They allow one process to send data that another process can receive.
- They can be used to connect processes and exchange data.

**SOC Analyst Relevance**

SOC Analysts should monitor:

- Suspicious outbound network connections.
- Unusual shell processes.
- Unexpected connections from servers to external systems.
- Command execution by unusual processes or accounts.

### 3. Shells: Bind Shell

A bind shell is another type of shell used for remote command execution.

Unlike a reverse shell, a bind shell opens a listening port on the compromised target system. The attacker then initiates a connection to that port.

<text weight="semibold">How a Bind Shell Works</text>

1. A listening service is started on the target system.
2. The target waits for an incoming connection.
3. The attacker connects to the target's listening port.
4. Once the connection is established, the attacker may interact with the target's shell.

**Important Points**

- A bind shell opens a listening port on the target system.
- The attacker initiates the connection.
- Netcat can be used to establish and interact with network connections.
- The target must keep the listening service active.
- An unexpected listening port may indicate suspicious activity.

**Reverse Shell vs Bind Shell**

| Reverse Shell | Bind Shell |
|---|---|
| Target initiates the connection. | Attacker initiates the connection. |
| Listener runs on the attacker's machine. | Listener runs on the target machine. |
| Creates an outbound connection from the target. | Requires an incoming connection to the target. |
| Can be useful when incoming connections to the target are blocked. | May be difficult to use when incoming connections are blocked. |

**SOC Analyst Relevance**

SOC Analysts should monitor unexpected listening ports, suspicious processes, and unusual inbound network connections to identify possible bind shell activity.

### 4. Shells: Shell Listeners

Netcat is not the only utility used to interact with shell connections. Other tools provide additional features and improve the shell interaction experience.

**Netcat (nc)**

- Netcat is a networking utility used to read and write data across network connections.
- It can listen for incoming connections.
- It can also connect to remote network services.
- It is commonly used during networking troubleshooting and authorised security testing.

**Rlwrap**

- Rlwrap improves command-line interaction when using tools such as Netcat.
- It provides command history.
- It supports better command-line editing.
- It makes shell interaction easier.

**Ncat**

- Ncat is an enhanced version of Netcat developed by the Nmap project.
- It supports network communication.
- It provides additional features compared with traditional Netcat.
- It supports SSL encryption through the `--ssl` option.

**Socat**

- Socat stands for Socket Cat.
- It creates communication connections between different data sources.
- It can connect network sockets, files, and other input/output streams.
- It provides flexible options for handling network communication.

**Comparison**

| Tool | Main Purpose |
|---|---|
| Netcat | Establishes and interacts with network connections. |
| Rlwrap | Improves command-line editing and history. |
| Ncat | Enhanced Netcat utility with additional networking features. |
| Socat | Connects different communication sources and streams. |

**SOC Analyst Relevance**

SOC Analysts should be familiar with these tools because attackers may use them to establish remote access or transfer data.

Unusual execution of these utilities should be investigated along with their associated network connections and command-line arguments.

### 5. Shells: Linux Shell Payloads

A shell payload is a command or script used to establish shell access on a system.

During this section, I learned that different Linux utilities and programming languages can support shell communication.

**Bash**

- Bash is a commonly used Linux shell.
- It supports TCP communication.
- It supports file descriptor redirection.
- These features can be used to connect shell input and output to network connections.

**PHP**

PHP provides several functions that can execute operating system commands.

| Function | Purpose |
|---|---|
| `exec()` | Executes an external command. |
| `shell_exec()` | Executes a command and returns its output as a string. |
| `system()` | Executes a command and displays its output. |
| `passthru()` | Executes a command and passes its output directly. |
| `popen()` | Opens a process through a pipe. |

These functions can be dangerous when applications allow untrusted users to control the commands being executed.

**Python**

Python supports network communication through its socket module.

Important concepts:

- `socket` is used to create network connections.
- `os.dup2()` duplicates file descriptors.
- `pty.spawn()` creates a pseudo-terminal.

A pseudo-terminal provides a more interactive terminal-like environment for a process.

**Other Utilities**

The following tools can also support shell communication:

- Telnet
- AWK
- BusyBox

**SOC Analyst Relevance**

SOC Analysts should monitor:

- Suspicious command execution on Linux systems.
- Unexpected use of PHP process-execution functions.
- Unusual Python processes creating network connections.
- Shell processes launched by web server services.
- Unexpected outbound connections from Linux servers.

### 6. Shells: Web Shells

A web shell is a script that allows commands to be executed through a web server.

It is usually written in a programming language supported by the web server, such as PHP, ASP, JSP, or CGI.

Attackers may place web shells on compromised websites to execute commands and manage files remotely.

**How Web Shells Work**

1. An attacker finds a vulnerability in a web application.
2. The attacker uses the vulnerability to upload or place a web shell on the server.
3. The web shell becomes accessible through a hosted URL.
4. The attacker sends requests to the web shell.
5. The web server executes the requested functionality under its available permissions.

**Languages Used to Create Web Shells**

| Language | Description |
|---|---|
| PHP | Commonly used on PHP-based web servers. |
| ASP | Used in Microsoft web server environments. |
| JSP | Used in Java-based web applications. |
| CGI | Allows scripts to interact with web servers. |

**Common Ways Web Shells Are Deployed**

- File Upload Vulnerabilities
- File Inclusion Vulnerabilities
- Command Injection Vulnerabilities

**Examples of Existing PHP Web Shells**

- p0wny-shell
- b374k
- c99

These are examples of existing web shells that can provide command execution and file management capabilities.

**Why Are Web Shells Dangerous?**

- They can provide remote command execution.
- They may allow attackers to manage files on the server.
- They can help attackers maintain access to compromised systems.
- They may be hidden inside a web application's directories.
- They can be used for further post-exploitation activities.

**SOC Analyst Relevance**

SOC Analysts should monitor:

- Suspicious file uploads to web directories.
- Unexpected PHP, ASP, or JSP files.
- Unusual HTTP requests to suspicious scripts.
- Web server processes launching command-line tools.
- Unexpected command execution by web server accounts.
- Unusual outbound connections from web servers.

## Practical Experience

During this room, I learned about different shell types and explored how shell connections can be established and used in cybersecurity.

I learned how to:

- Understand the purpose of a shell.
- Identify the difference between normal shell usage and attacker shell access.
- Understand reverse shells and bind shells.
- Understand how Netcat listeners work.
- Identify the purpose of Rlwrap, Ncat, and Socat.
- Explore Linux shell payload concepts using Bash, PHP, and Python.
- Understand the use of PHP process-execution functions.
- Learn about Python sockets, file descriptors, and pseudo-terminals.
- Understand how web shells work and how attackers may deploy them.
- Identify common web shell examples and their capabilities.

## SOC Analyst Relevance

Understanding shells is important for a SOC Analyst because shell access can be an indication of a compromised system.

Some important areas include:

- **Reverse Shell Detection:** Identifying unusual outbound connections from internal systems.
- **Bind Shell Detection:** Monitoring unexpected listening ports and suspicious network services.
- **Process Monitoring:** Investigating unusual shell processes such as Bash, Sh, or command interpreters.
- **Web Server Monitoring:** Detecting web server processes launching command-line utilities.
- **File Integrity Monitoring:** Identifying unexpected scripts or files inside web application directories.
- **Network Investigation:** Analysing suspicious connections involving tools such as Netcat, Ncat, and Socat.
- **Post-Exploitation Detection:** Identifying suspicious command execution, file access, and lateral movement.

A SOC Analyst should correlate process activity, network connections, file changes, and authentication events to determine whether shell activity is legitimate or malicious.

## Key Takeaways

- A shell allows users to interact with an operating system.
- In cybersecurity, a shell can provide command-line access to a compromised system.
- A reverse shell is initiated by the target system.
- A bind shell listens on the target system for an incoming connection.
- Netcat, Rlwrap, Ncat, and Socat are useful tools for shell and network interaction.
- Bash, PHP, and Python can support shell communication.
- PHP provides functions such as `exec()`, `shell_exec()`, and `system()` for process execution.
- Python provides socket communication, file descriptor handling, and pseudo-terminal functionality.
- A web shell allows commands to be executed through a web server.
- SOC Analysts should monitor suspicious shell processes, unexpected network connections, and unusual files on web servers.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Shells Overview
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes. Shell payloads and remote access techniques should only be tested in systems for which permission has been granted.