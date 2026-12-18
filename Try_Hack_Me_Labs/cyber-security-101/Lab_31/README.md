# TryHackMe – Burp Suite: The Basics

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the Burp Suite: The Basics room on TryHackMe.*

## Overview

In this room, I learned the fundamentals of Burp Suite, a popular framework used for web application security testing and penetration testing.

I explored its different tools, interface, settings, and Burp Proxy. I also learned how to configure Firefox to send traffic through Burp Suite, intercept HTTP/HTTPS requests, manage testing scope, and configure the Burp CA certificate.

The room also demonstrated how Burp Proxy can be used to modify HTTP requests and bypass client-side filters during an XSS exercise.

## What I Learned

### 1. Burp Suite Basics: Introduction

- Burp Suite is a framework used for web application security testing.
- It provides multiple tools for inspecting and testing web applications.
- It is commonly used during web application penetration testing.
- Burp Proxy is one of its core components.
- Burp Proxy allows testers to intercept, inspect, and modify HTTP requests and responses.
- This room mainly focuses on theoretical knowledge and basic configuration.
- Future rooms in the Burp Suite module provide more practical, hands-on learning.

### 2. Burp Suite Basics: What is Burp Suite?

- Burp Suite is a Java-based framework used for web application penetration testing.
- It is widely used for testing web applications, mobile applications, and APIs.
- Its main functionality is intercepting, viewing, and modifying HTTP/HTTPS traffic.
- It can intercept both requests and responses.

**Burp Suite Editions**

| Edition | Description |
|---|---|
| Community Edition | Free version that provides tools for manual web application testing. |
| Professional Edition | Paid version with advanced features such as automated vulnerability scanning, advanced fuzzing, project saving, and reporting. |
| Enterprise Edition | Focuses on continuous and automated web application vulnerability scanning. |

In this room, I mainly worked with Burp Suite Community Edition.

### 3. Burp Suite Basics: Burp Suite Features

Burp Suite Community Edition provides several tools that help testers perform manual web application testing.

**Important Burp Suite Tools**

| Tool | Purpose |
|---|---|
| Proxy | Intercepts and modifies HTTP/HTTPS traffic. |
| Repeater | Allows testers to modify and resend requests multiple times. |
| Intruder | Sends multiple requests with different values and supports fuzzing and brute-force testing. |
| Decoder | Encodes and decodes different types of data. |
| Comparer | Identifies differences between two sets of data. |
| Sequencer | Analyses the randomness of session tokens and other generated values. |
| Extender | Allows users to add additional functionality through extensions. |

**BApp Store**

- BApp Store provides access to third-party extensions.
- Extensions can add new functionality to Burp Suite.
- Logger++ is an example of an extension that improves logging functionality.

These tools help security testers inspect application behaviour and identify possible vulnerabilities.

### 4. Burp Suite Basics: Starting Burp Suite

TryHackMe provides a pre-installed Burp Suite Community Edition in the AttackBox.

**Initial Setup**

1. Open Burp Suite from the AttackBox.
2. Select the available project type.
3. Keep the default configuration.
4. Click **Start Burp** to open the main interface.

**Burp Suite Dashboard**

The Dashboard is divided into four main sections:

| Section | Purpose |
|---|---|
| Tasks | Manages background activities. |
| Event Log | Displays Burp Suite activities and connections. |
| Issue Activity | Displays vulnerabilities identified by the Professional Edition's automated scanner. |
| Advisory | Provides vulnerability details and suggested remediation. |

- Question mark icons provide help information about different features.
- Exploring the interface and available tools helps build familiarity with Burp Suite.

### 5. Burp Suite Basics: Navigating Burp Suite

Burp Suite navigation is mainly handled through two menu bars.

- **Top Menu Bar:** Used to select different modules, such as Proxy, Target, Intruder, and Repeater.
- **Second Menu Bar:** Contains sub-tabs for the selected module.

Important points:

- Each module provides different tools and settings.
- Tabs can be detached into separate windows.
- Detached tabs can be reattached when needed.
- Keyboard shortcuts help users quickly switch between important modules.

Learning the interface makes working with Burp Suite easier and faster.

### 6. Burp Suite Basics: Burp Suite Settings

Burp Suite provides two main types of settings:

**Global Settings (User Settings)**

- Apply to the entire Burp Suite installation.
- Persist across different sessions.
- Affect the user's overall Burp Suite configuration.

**Project Settings**

- Apply only to the current project.
- Are used to configure project-specific behaviour.
- Burp Suite Community Edition does not support saving projects, so project-specific settings are lost when the application closes.

**Settings Menu**

The Settings button in the top navigation bar opens a separate Settings window.

It contains three useful sections:

| Section | Purpose |
|---|---|
| Search | Finds settings using keywords. |
| Type Filter | Separates User and Project settings. |
| Categories | Helps browse settings by type. |

Individual tools, such as Proxy, also provide shortcuts to their relevant settings sections.

### 7. Burp Suite Basics: Burp Proxy

Burp Proxy is one of the most important components of Burp Suite.

It captures and inspects traffic travelling between a browser and a web server.

**Interception**

- Interception allows testers to hold HTTP requests.
- Requests can be modified before being forwarded to the server.
- Testers can forward or drop intercepted requests.
- Responses can also be intercepted when response interception is configured.

**HTTP History**

- Stores captured HTTP requests and responses.
- Helps testers review previous browser-server communication.

**WebSockets History**

- Stores WebSocket communication.
- Helps inspect messages exchanged through WebSocket connections.

**Important Points**

- Turning interception off does not stop Burp Suite from logging traffic.
- Traffic continues to appear in HTTP History.
- Match and Replace can automatically modify matching traffic using regular expressions (Regex).
- Response interception can be configured through Proxy settings.

### 8. Burp Suite Basics: Configuring the Proxy in Firefox

FoxyProxy is a browser extension that helps configure Firefox to route traffic through Burp Suite.

**Proxy Configuration Used in This Lab**

| Setting | Value |
|---|---|
| Proxy IP Address | `127.0.0.1` |
| Proxy Port | `8080` |

**Configuration Steps**

1. Open Firefox.
2. Configure FoxyProxy to use the Burp Suite proxy.
3. Enter the proxy IP address `127.0.0.1`.
4. Enter the port number `8080`.
5. Save and activate the proxy configuration.
6. Make sure Burp Suite is running.

**Important Points**

- Burp Suite must be running when the FoxyProxy configuration is active.
- Interception must be enabled to manually hold browser requests.
- The browser may appear to hang while a request is waiting for a decision in Burp Proxy.
- Clicking **Forward** sends the intercepted request to its destination.
- Turning interception off allows traffic to pass without manual interruption.
- Closing unnecessary browser tabs helps avoid unrelated background traffic.

### 9. Burp Suite Basics: Target Tab

The Target tab helps testers understand and organise the structure of a web application.

It contains three main sub-tabs:

**Site Map**

- Organises discovered website pages and API endpoints in a tree structure.
- Burp Community can build a site map through manual browsing.
- Burp Professional also provides automated crawling.
- Browsing different linked pages helps populate the site map.
- An unusual endpoint can be investigated by examining its response.

**Issue Definitions**

- Provides descriptions of different web application vulnerabilities.
- Includes references and information that help understand security issues.

**Scope Settings**

- Allows testers to include or exclude specific domains and IP addresses.
- Helps define which targets are part of the authorised testing environment.

Understanding the Target tab helps testers organise their work and investigate interesting endpoints.

### 10. Burp Suite Basics: Burp Browser

Burp Suite includes a built-in Chromium browser called Burp Browser.

**Important Features**

- It is already configured to use Burp Proxy.
- No separate proxy extension or manual configuration is required.
- It can be opened by selecting:

`Proxy → Open Browser`

**Linux Browser Issues**

- Running Burp Suite as root on Linux may cause sandbox-related browser errors.
- Running Burp Suite as a low-privilege user is the recommended solution.
- Disabling the browser sandbox is an alternative, but it reduces browser security.

Burp Browser makes it easier to test web applications because it is already connected to the proxy.

### 11. Burp Suite Basics: Scoping

Scoping defines which websites, domains, and IP addresses are included in security testing.

It helps testers focus on authorised targets and avoid collecting unnecessary traffic.

**Adding a Target to Scope**

1. Open the Target tab.
2. Find the website or target you want to test.
3. Right-click the target.
4. Select **Add To Scope**.

**Scope Settings**

- Allow testers to include specific targets.
- Allow testers to exclude unwanted targets.
- Help control which traffic is considered relevant to the assessment.

**Important Difference: Logging vs Interception**

- Stopping out-of-scope logging does not automatically stop out-of-scope interception.
- Logging and interception are separate behaviours.

To restrict interception to in-scope requests:

1. Open `Proxy → Proxy settings`.
2. Find **Intercept Client Requests**.
3. Configure a rule using:

`And → URL → Is in target scope`

This ensures that the interception rule applies only to requests whose URLs are within the defined target scope.

### 12. Burp Suite Basics: Configuring the Burp Suite CA Certificate

HTTPS uses TLS to protect communication between browsers and web servers.

When Burp Suite intercepts HTTPS traffic, it acts as an intermediary and generates certificates for the websites being accessed. The browser needs to trust Burp Suite's CA certificate to avoid certificate trust errors.

**Why is the Burp CA Certificate Required?**

- Browsers do not automatically trust the PortSwigger CA.
- Importing the certificate allows the browser to trust certificates generated by Burp Suite during HTTPS interception.

**Certificate Configuration Steps**

1. Open Firefox while Burp Suite is running.
2. Visit the following address:

```text
http://burp/cert
```

3. Download the certificate file named:

```text
cacert.der
```

4. Open Firefox certificate settings using:

```text
about:preferences
```

5. Navigate to the certificate management section.
6. Import the downloaded `cacert.der` file.
7. Enable **Trust this CA to identify websites**.

After importing the certificate, Firefox can trust certificates generated by Burp Suite, allowing HTTPS traffic to be inspected through the proxy.

*Security note: Trust the Burp CA only in a controlled testing browser or environment. Remove the trust when it is no longer needed.*

### 13. Burp Suite Basics: Modifying Requests to Bypass Client-Side Filters

In this exercise, I learned how Burp Proxy can be used to modify HTTP requests and test client-side security controls.

**Understanding XSS**

Cross-Site Scripting (XSS) is a vulnerability that allows injected client-side scripts to execute in a user's browser.

**Reflected XSS**

- Reflected XSS occurs when malicious input is returned in the application's response.
- If the application handles the input unsafely, injected JavaScript may execute in the browser.

**Client-Side Filter Bypass**

- The support form initially blocks the test payload using a client-side filter.
- Client-side filters run in the browser and can be manipulated.
- Burp Proxy allows testers to intercept and modify requests before they reach the server.

**Steps Performed in the Lab**

1. Open the support form in the browser.
2. Enter the test input.
3. Intercept the HTTP request using Burp Proxy.
4. Locate the payload in the intercepted request.
5. Modify the request to bypass the client-side filter.
6. Use `Ctrl + U` in Burp Suite to URL-encode the selected text.
7. Click **Forward** to send the modified request to the server.
8. Observe the application's response.

The alert box displaying the following message indicated successful JavaScript execution:

```text
Succ3ssful XSS
```

**Important Security Lessons**

- Client-side validation is not enough to protect an application.
- Attackers can modify requests before they reach the server.
- Server-side validation should be implemented.
- Output encoding helps prevent untrusted input from being interpreted as executable HTML or JavaScript.

## Practical Experience

During this room, I explored Burp Suite Community Edition in the TryHackMe AttackBox and learned how its main tools and settings work.

I practised:

- Navigating the Burp Suite interface and Dashboard.
- Understanding the different Burp Suite tools.
- Configuring Firefox with FoxyProxy.
- Routing browser traffic through Burp Proxy.
- Intercepting, inspecting, and forwarding HTTP requests.
- Exploring HTTP History and WebSockets History.
- Understanding the Target tab and Site Map.
- Adding targets to scope and configuring interception rules.
- Downloading and importing the Burp Suite CA certificate.
- Modifying an intercepted request to bypass a client-side filter in the XSS exercise.

## SOC Analyst Relevance

Burp Suite is mainly used for web application security testing, but understanding its functionality is also useful for a SOC Analyst.

Some important uses include:

- **HTTP Traffic Analysis:** Understanding requests and responses helps investigate suspicious web traffic.
- **Web Attack Investigation:** Knowledge of XSS and request manipulation helps identify possible web application attacks.
- **Suspicious Request Detection:** Modified parameters and unusual requests can provide useful indicators during an investigation.
- **Application Security:** Understanding how client-side filters can be bypassed highlights the importance of server-side security controls.
- **Security Testing:** Burp Suite helps security teams identify and understand web application vulnerabilities.

## Key Takeaways

- Burp Suite is a framework used for web application security testing.
- Burp Proxy allows testers to intercept, inspect, and modify HTTP/HTTPS traffic.
- Community, Professional, and Enterprise editions provide different capabilities.
- Repeater, Intruder, Decoder, Comparer, and Sequencer provide additional testing functionality.
- FoxyProxy helps route Firefox traffic through Burp Suite.
- The Target tab helps organise websites and define testing scope.
- Burp Browser is already configured to use Burp Proxy.
- The Burp CA certificate is required for trusted HTTPS interception.
- Client-side filters can be bypassed by modifying requests.
- Server-side validation and output encoding are important for preventing XSS.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Burp Suite: The Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.