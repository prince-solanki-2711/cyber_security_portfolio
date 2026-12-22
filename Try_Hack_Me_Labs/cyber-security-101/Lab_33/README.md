# TryHackMe – Gobuster: The Basics

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the Gobuster: The Basics room on TryHackMe.*

## Overview

In this room, I learned about Gobuster, an open-source enumeration tool written in Golang. It is commonly used during reconnaissance to discover hidden directories, files, DNS subdomains, and virtual hosts.

I explored three important Gobuster modes: `dir`, `dns`, and `vhost`. I also learned how wordlists are used during enumeration and how different command-line options help customise the scanning process.

Understanding Gobuster is useful in cybersecurity because it helps security professionals discover hidden web resources and identify additional assets that may require security testing.

## What I Learned

### 1. Gobuster: Introduction

- Gobuster is an open-source enumeration tool written in Golang.
- It is used during reconnaissance and penetration testing.
- It helps discover directories, files, DNS subdomains, virtual hosts, and cloud storage resources.
- Enumeration means identifying and listing available resources.
- Brute force means trying different possibilities until a match is found.
- Gobuster uses wordlists to test different paths and names.

**Important Gobuster Modes**

| Mode | Purpose |
|---|---|
| `dir` | Enumerates website directories and files. |
| `dns` | Discovers DNS subdomains. |
| `vhost` | Discovers virtual hosts on a web server. |

**Important Command-Line Options**

| Option | Description |
|---|---|
| `-w` | Specifies the wordlist. |
| `-t` | Controls the number of threads. |

A wordlist is a text file containing possible names or paths that Gobuster tests against a target.

### 2. Gobuster: Directory and File Enumeration (dir Mode)

Gobuster `dir` mode is used to discover hidden directories and files on a website.

Web servers may contain resources that are not directly linked from the homepage. Gobuster uses a wordlist to check whether these resources exist.

**Basic Command Structure**

```bash
gobuster dir -u http://TARGET_IP -w wordlist.txt
```

**Understanding the Command**

- `gobuster` starts the Gobuster tool.
- `dir` selects directory and file enumeration mode.
- `-u` specifies the target URL.
- `-w` specifies the wordlist.

**Important Options**

| Option | Description |
|---|---|
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist. |
| `-t` | Controls the number of threads. |
| `-x` | Searches for specific file extensions. |
| `-r` | Follows HTTP redirects. |

**Searching for Specific File Extensions**

The `-x` option allows us to search for files with specific extensions.

```bash
gobuster dir -u http://TARGET_IP -w wordlist.txt -x php,txt,html
```

This command checks for directories and files with the specified extensions.

For example, it may discover files such as:

- `login.php`
- `backup.txt`
- `index.html`

**Following HTTP Redirects**

The `-r` option tells Gobuster to follow HTTP redirects.

```bash
gobuster dir -u http://TARGET_IP -w wordlist.txt -r
```

**Understanding HTTP Status Codes**

HTTP status codes help us understand how the web server responds to requests.

| Status Code | Meaning |
|---|---|
| `200` | OK – The requested resource was found successfully. |
| `301` | Moved Permanently – The resource has been permanently redirected. |
| `302` | Found – The resource has been temporarily redirected. |
| `403` | Forbidden – Access to the resource is not allowed. |
| `404` | Not Found – The requested resource does not exist. |

**Important Points**

- Gobuster uses wordlists to discover hidden paths and resources.
- It does not automatically perform recursive enumeration.
- Recursive enumeration means scanning discovered directories again to find additional directories and files inside them.
- Using a hostname instead of an IP address can help target the correct virtual host when multiple websites share the same server.

### 3. Gobuster: DNS Subdomain Enumeration (dns Mode)

Gobuster `dns` mode is used to discover subdomains through brute-force enumeration.

A subdomain is an additional part of a domain name that can point to a different service or website.

For example:

- `example.com` – Main domain.
- `admin.example.com` – Admin subdomain.
- `blog.example.com` – Blog subdomain.
- `mail.example.com` – Mail subdomain.

**Why is Subdomain Enumeration Important?**

- It helps identify additional websites and services.
- A subdomain may contain vulnerabilities even when the main domain is properly secured.
- It helps security professionals discover assets that need further testing.
- It provides useful information during reconnaissance.

**Basic Command Structure**

```bash
gobuster dns -d example.com -w wordlist.txt
```

**Understanding the Command**

- `gobuster` starts the Gobuster tool.
- `dns` selects DNS enumeration mode.
- `-d` specifies the target domain.
- `-w` specifies the wordlist.

Gobuster takes each entry from the wordlist and uses it to construct a DNS query.

For example, if the wordlist contains `admin`, Gobuster checks whether `admin.example.com` exists.

**Important Options**

| Option | Description |
|---|---|
| `-d` | Specifies the target domain. |
| `-w` | Specifies the wordlist. |
| `-i` | Displays IP addresses of discovered subdomains. |
| `-c` | Displays CNAME records. |

**Displaying IP Addresses**

```bash
gobuster dns -d example.com -w wordlist.txt -i
```

The `-i` option displays IP addresses associated with discovered subdomains.

**Displaying CNAME Records**

```bash
gobuster dns -d example.com -w wordlist.txt -c
```

The `-c` option displays CNAME records when available.

**Important Points**

- DNS enumeration helps discover additional domain names.
- Each wordlist entry is tested as a possible subdomain.
- Discovered subdomains may point to different servers or services.
- Security professionals should include discovered assets in their authorised security assessments.

### 4. Gobuster: Virtual Host Enumeration (vhost Mode)

Gobuster `vhost` mode is used to discover virtual hosts through brute-force testing.

A virtual host allows multiple websites to run on the same web server or IP address.

For example, a single server may host:

- `admin.example.com`
- `dev.example.com`
- `shop.example.com`

The web server uses the HTTP Host header to determine which website should respond to a request.

**Virtual Hosts vs Subdomains**

Although virtual hosts and subdomains may look similar, they are different concepts.

| DNS Subdomain Enumeration | Virtual Host Enumeration |
|---|---|
| Uses DNS lookups to discover subdomains. | Sends HTTP requests with different Host headers. |
| Uses `dns` mode. | Uses `vhost` mode. |
| Checks whether a hostname can be resolved through DNS. | Checks how the web server responds to different hostnames. |

A virtual host may exist on a web server even when it does not have a publicly configured DNS record.

**Basic Command Structure**

```bash
gobuster vhost -u http://TARGET_IP -w wordlist.txt
```

**Understanding the Command**

- `gobuster` starts the Gobuster tool.
- `vhost` selects virtual host enumeration mode.
- `-u` specifies the target URL.
- `-w` specifies the wordlist.

Gobuster sends HTTP requests using different Host header values to identify possible virtual hosts.

**Important Options**

| Option | Description |
|---|---|
| `-u` | Specifies the target URL. |
| `-w` | Specifies the wordlist. |
| `--domain` | Specifies the domain used to construct hostnames. |
| `--append-domain` | Appends the domain to each wordlist entry. |
| `--exclude-length` | Excludes responses with specified content lengths to reduce false positives. |

**Using the Domain Option**

```bash
gobuster vhost -u http://TARGET_IP --domain example.com -w wordlist.txt
```

The `--domain` option specifies the domain used to construct the hostnames being tested.

**Using the Append Domain Option**

```bash
gobuster vhost -u http://TARGET_IP --domain example.com --append-domain -w wordlist.txt
```

The `--append-domain` option appends the specified domain to each wordlist entry.

For example:

- `admin` becomes `admin.example.com`.
- `dev` becomes `dev.example.com`.
- `mail` becomes `mail.example.com`.

**Filtering Response Lengths**

```bash
gobuster vhost -u http://TARGET_IP --domain example.com -w wordlist.txt --exclude-length 1234
```

The `--exclude-length` option helps remove responses with a specified content length.

This is useful when a web server returns similar default responses for invalid virtual hosts, which can otherwise create false positives.

**Important Points**

- Virtual host enumeration helps discover additional websites hosted on the same server.
- The HTTP Host header plays an important role in this process.
- DNS enumeration and virtual host enumeration use different techniques.
- Response differences should be examined carefully before confirming a virtual host.

## Practical Experience

During this room, I learned how to use Gobuster in the TryHackMe lab environment and explored its main enumeration modes.

I learned how to:

- Understand the purpose of Gobuster during reconnaissance.
- Use wordlists for enumeration.
- Perform directory and file enumeration using `dir` mode.
- Search for files with specific extensions using the `-x` option.
- Understand HTTP status codes returned during enumeration.
- Discover subdomains using `dns` mode.
- Display IP addresses and CNAME records.
- Discover virtual hosts using `vhost` mode.
- Understand the difference between DNS subdomain and virtual host enumeration.
- Use domain-related options and response-length filtering.

## SOC Analyst Relevance

Understanding Gobuster is useful for a SOC Analyst because enumeration is commonly performed during reconnaissance before an attacker attempts to exploit a web application.

Some important areas include:

- **Reconnaissance Detection:** Identifying repeated requests to different directories, files, and subdomains.
- **Web Server Monitoring:** Investigating unusual HTTP requests and responses.
- **Directory Enumeration Detection:** Identifying attempts to discover hidden resources such as admin pages and backup files.
- **DNS Monitoring:** Investigating unusual DNS queries that may indicate subdomain enumeration.
- **Virtual Host Monitoring:** Identifying unusual Host header values in HTTP requests.
- **Threat Investigation:** Analysing source IP addresses, request patterns, and HTTP status codes to understand possible reconnaissance activity.

**Possible Indicators of Enumeration Activity**

- A large number of requests to different website paths.
- Repeated requests resulting in HTTP `404` or `403` responses.
- Requests for common administrative directories.
- Multiple DNS queries for possible subdomains.
- Repeated HTTP requests with different Host header values.

A SOC Analyst should investigate these activities to determine whether they are authorised security testing, automated scanning, or possible malicious reconnaissance.

## Key Takeaways

- Gobuster is an open-source enumeration tool written in Golang.
- It uses wordlists to discover available resources.
- Enumeration means identifying and listing available resources.
- The `dir` mode discovers website directories and files.
- The `dns` mode discovers DNS subdomains.
- The `vhost` mode discovers virtual hosts using HTTP requests and Host headers.
- HTTP status codes help understand how a web server responds.
- DNS subdomains and virtual hosts are different concepts.
- Gobuster can help security professionals identify additional assets and hidden web resources.
- SOC Analysts should understand enumeration patterns to investigate possible reconnaissance activities.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Gobuster: The Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes. Enumeration tools should only be used against systems for which permission has been granted.