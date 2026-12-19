# TryHackMe – Hydra

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the Hydra room on TryHackMe.*

## Overview

In this room, I learned about Hydra, a fast network login-cracking tool used to test authentication services with different username and password combinations.

I explored how Hydra works with different protocols, including FTP, SSH, and web application login forms. I also learned how to use password lists, configure Hydra commands, and understand the different command-line options.

This room helped me understand how weak passwords can be discovered through brute-force attacks and why strong passwords and secure authentication mechanisms are important.

## What I Learned

### 1. Hydra Introduction

Hydra is an online password-cracking tool used to test authentication services by trying multiple password combinations.

- Hydra can use a password list to test different passwords against a login service.
- It helps automate the process of testing login credentials.
- It supports several authentication protocols and services.
- It can be used to test services such as SSH, FTP, HTTP login forms, SMTP, and more.
- It is commonly used during authorised penetration testing to identify weak passwords.

**Why is Hydra Important?**

Imagine manually trying different passwords to access an SSH service. This process would take a lot of time.

Hydra automates this process by using a password list and testing multiple password combinations.

**Importance of Strong Passwords**

- Common passwords are easier to guess.
- Default credentials can create security risks.
- Weak passwords make accounts more vulnerable to brute-force attacks.
- Strong passwords should be long, unique, and difficult to guess.

### 2. Using Hydra

In this room, I used the TryHackMe AttackBox, where Hydra was already installed.

**Connecting to the Lab Machine**

1. Start the AttackBox.
2. Start the TryHackMe lab machine.
3. Wait for the machine to finish booting.
4. Access the target machine using its provided IP address.
5. Use Hydra from the AttackBox to perform the lab exercises.

Hydra can also be installed on Linux distributions.

For example, on Ubuntu:

```bash
sudo apt install hydra
```

**Basic Hydra Command**

```bash
hydra -l user -P passlist.txt ftp://MACHINE_IP
```

This command tests the FTP service using a specified username and a password list.

**Understanding the Options**

| Option | Description |
|---|---|
| `-l` | Specifies a single username. |
| `-L` | Specifies a file containing multiple usernames. |
| `-p` | Specifies a single password. |
| `-P` | Specifies a file containing multiple passwords. |
| `-t` | Sets the number of parallel tasks or threads. |
| `-V` | Displays each login attempt in verbose output. |
| `-s` | Specifies a custom port number. |

### 3. Hydra: SSH Brute-Force Testing

SSH (Secure Shell) is a protocol used to access and manage remote systems securely.

Hydra can test SSH authentication using a username and a password list.

**Command Structure**

```bash
hydra -l <username> -P <password_list> <MACHINE_IP> -t 4 ssh
```

**Example**

```bash
hydra -l root -P passwords.txt MACHINE_IP -t 4 ssh
```

**Understanding the Command**

- `hydra` starts the Hydra tool.
- `-l root` specifies the username.
- `-P passwords.txt` provides the password list.
- `MACHINE_IP` specifies the target machine.
- `-t 4` runs four parallel tasks.
- `ssh` specifies the authentication service being tested.

Hydra checks the passwords from the provided list against the SSH login service.

### 4. Hydra: Brute-Force Testing on Web Forms

Hydra can also test web application login forms.

Before using Hydra against a web form, we need to understand how the login request works.

**Important Things to Identify**

- Whether the login form uses the GET or POST method.
- The path of the login page.
- The username and password field names.
- The response returned when login fails.

The browser's Developer Tools Network tab can help identify the request method and form parameters.

**HTTP POST Form Syntax**

```bash
hydra -l <username> -P <wordlist> <MACHINE_IP> http-post-form "<path>:<login_credentials>:<invalid_response>" -V
```

**Example Command**

```bash
hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -V
```

**Understanding the Command**

| Part | Description |
|---|---|
| `-l` | Specifies the username. |
| `-P` | Specifies the password list. |
| `MACHINE_IP` | Specifies the target machine. |
| `http-post-form` | Specifies that the login form uses the POST method. |
| `/` | Specifies the login page path. |
| `username` | Name of the username form field. |
| `password` | Name of the password form field. |
| `^USER^` | Placeholder replaced by the specified username. |
| `^PASS^` | Placeholder replaced by each password from the list. |
| `F=incorrect` | Identifies text in the response that indicates a failed login. |
| `-V` | Displays each login attempt. |

**Custom Port**

If the web server is listening on a non-default port, we can specify it using `-s`.

```bash
hydra -l <username> -P <wordlist> MACHINE_IP http-post-form "/:username=^USER^&password=^PASS^:F=incorrect" -s <port> -V
```

*Important:* The form path, field names, and failure message must match the actual web application. They can differ between login forms.

### 5. Understanding Password Lists

A password list is a file containing multiple possible passwords.

Hydra uses this file to test different password combinations against an authentication service.

For example, a password list might contain:

```text
password123
admin123
welcome123
qwerty123
letmein
```

The `-P` option tells Hydra which password list to use.

```bash
hydra -l user -P passwords.txt MACHINE_IP ssh
```

Hydra checks the passwords from the file against the specified SSH service.

Password lists are useful during authorised security testing because they help identify accounts protected by common or weak passwords.

## Practical Experience

During this room, I used the TryHackMe AttackBox and the deployed lab machine to practise using Hydra.

I learned how to:

- Understand the purpose and working of Hydra.
- Identify different authentication services supported by Hydra.
- Use username and password-list options.
- Understand the basic Hydra command structure.
- Perform password testing against an FTP service.
- Configure Hydra for SSH authentication testing.
- Understand how Hydra works with HTTP POST login forms.
- Identify login request methods and form parameters.
- Use verbose output to observe login attempts.
- Specify a custom port when required.

I also used Hydra in the lab exercises to test Molly's web login and SSH credentials and retrieve the required flags.

## SOC Analyst Relevance

Understanding Hydra is useful for a SOC Analyst because brute-force attacks are common threats against authentication services.

Some important areas include:

- **Brute-Force Detection:** Identifying repeated failed login attempts from the same source IP address.
- **SSH Monitoring:** Investigating unusual SSH authentication attempts and suspicious login activity.
- **Web Application Monitoring:** Identifying repeated login attempts against web application login pages.
- **Password Security:** Understanding why weak and default passwords create security risks.
- **Incident Investigation:** Analysing authentication logs to identify possible password-guessing attacks.
- **Security Improvements:** Recommending account lockout policies, rate limiting, multi-factor authentication (MFA), and strong password policies.

**Possible Indicators of a Brute-Force Attack**

- A large number of failed login attempts.
- Repeated authentication attempts against the same account.
- Login attempts from unusual or unfamiliar IP addresses.
- Attempts against multiple usernames from the same source.
- Successful login following many failed attempts.

A SOC Analyst should investigate these activities to determine whether they are legitimate user mistakes or possible brute-force attacks.

## Key Takeaways

- Hydra is a network login-cracking tool used to test authentication services.
- It supports multiple protocols, including SSH, FTP, and HTTP.
- Password lists contain possible passwords that Hydra can test.
- The `-l` option specifies a username, while `-P` specifies a password list.
- The `-t` option controls the number of parallel tasks.
- Hydra can test web application login forms using `http-post-form`.
- Understanding the login request method, form fields, and failure response is important when testing web forms.
- Weak and default passwords increase the risk of brute-force attacks.
- SOC Analysts should understand how to identify and investigate repeated failed login attempts.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Hydra
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes. Hydra should only be used against systems for which permission has been granted.