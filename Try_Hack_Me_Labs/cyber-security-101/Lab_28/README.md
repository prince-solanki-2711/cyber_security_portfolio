# TryHackMe – Web Application Basics

## Lab Completion Proof

![Lab Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the Web Application Basics room.*

## Overview

In this room, I learned the basic concepts of how websites and web applications work. I explored the different components of a web application, the structure of URLs, and how HTTP requests and responses are exchanged between a browser and a web server.

I also learned about HTTP methods, headers, request and response bodies, status codes, and important HTTP security headers.

These concepts helped me understand how web applications communicate and how security weaknesses can appear during this communication.

## What I Learned

### 1. Web Application Components

A web application consists of two main parts: the Front End and the Back End.

**Front End**

The Front End is the visible part of a web application that users interact with through a browser.

It mainly uses three technologies:

| Technology | Description |
|---|---|
| HTML | Defines the structure and content of a webpage. |
| CSS | Controls the appearance, colours, fonts, and layout of a webpage. |
| JavaScript | Makes web applications interactive and dynamic. |

**Back End**

The Back End contains components that work behind the scenes to process requests and provide information to users.

Its main components include:

- **Database:** Stores, modifies, and retrieves information.
- **Infrastructure:** Includes web servers, application servers, storage, and networking devices.
- **Web Application Firewall (WAF):** Helps filter dangerous requests before they reach the web server.

**What I understood:**

- The Front End handles what users see and interact with.
- The Back End processes information and handles application operations.
- The database stores application data.
- The WAF helps protect web applications by filtering potentially harmful requests.
- All these components work together to deliver a functional web application.

### 2. Uniform Resource Locator (URL)

URL stands for Uniform Resource Locator. It is used to locate online resources such as webpages, images, and videos.

A URL contains different parts, and each part has a specific purpose.

**Main components of a URL:**

| Component | Description |
|---|---|
| Scheme | Specifies the protocol used to access a resource, such as HTTP or HTTPS. |
| User Information | Can contain authentication details, but including credentials in URLs is unsafe. |
| Host / Domain | Identifies the website or server. |
| Port | Directs communication to a particular service. |
| Path | Identifies a particular resource on the server. |
| Query String | Begins with `?` and passes additional information. |
| Fragment | Begins with `#` and points to a specific section of a webpage. |

**Example URL:**

```text
https://example.com:443/products?id=10#details
```

In this example:

- `https` – Scheme
- `example.com` – Host or domain
- `443` – Port
- `/products` – Path
- `?id=10` – Query string
- `#details` – Fragment

**Important points I learned:**

- HTTP commonly uses port 80.
- HTTPS commonly uses port 443.
- HTTP and HTTPS are commonly used web communication protocols.
- Typosquatting uses similar-looking domain names to trick users into visiting malicious websites.
- Including usernames or passwords in URLs can expose sensitive information.

**What I understood:**

Understanding URL components helps identify where a request is going and what resource it is trying to access. It is also useful for recognizing suspicious URLs and possible phishing attempts.

### 3. HTTP Messages

HTTP stands for Hypertext Transfer Protocol. It is used for communication between a client, such as a web browser, and a web server.

There are two main types of HTTP messages:

1. **HTTP Request:** Sent by the client to the server.
2. **HTTP Response:** Sent by the server back to the client.

An HTTP message consists of four main parts:

| Component | Description |
|---|---|
| Start Line | Contains information about the request or response. |
| Headers | Provide additional information about the HTTP message. |
| Empty Line | Separates the headers from the message body. |
| Body | Contains the actual data being transferred, when present. |

**HTTP Request Structure:**

The request start line contains:

- HTTP Method
- Request Target
- HTTP Version

**HTTP Response Structure:**

The response start line contains:

- HTTP Version
- Status Code
- Reason Phrase

**What I understood:**

- A browser sends an HTTP request when accessing a website.
- The web server processes the request and sends an HTTP response.
- Headers provide additional information about the communication.
- The body contains the actual information being transferred.
- Understanding HTTP messages helps troubleshoot web applications and investigate suspicious web activity.

### 4. HTTP Requests and Methods

An HTTP request is a message sent by a client to a web server to request information or perform an action.

The Request Line is the first part of an HTTP request. It contains the HTTP method, URL path, and HTTP version.

**Common HTTP methods:**

| Method | Description |
|---|---|
| GET | Retrieves information from the server. |
| POST | Sends data to the server. |
| PUT | Creates or completely replaces a resource. |
| DELETE | Removes a resource. |
| PATCH | Partially updates a resource. |
| HEAD | Retrieves response headers without the response body. |
| OPTIONS | Identifies supported communication options and methods. |
| TRACE | Used for diagnostic purposes. |
| CONNECT | Establishes a tunnel through a proxy server. |

**What I understood:**

- GET is commonly used when opening a webpage or retrieving information.
- POST is commonly used when submitting login details or form data.
- PUT and PATCH are used to update resources.
- DELETE is used to remove resources.
- HEAD retrieves headers without returning the response body.
- OPTIONS can help identify the methods supported by a server.
- Understanding HTTP methods helps identify unusual or suspicious web requests.

HTTP versions have also evolved over time to improve communication performance and efficiency.

### 5. HTTP Request Headers and Request Body

HTTP request headers provide additional information about a request sent by the client to the server.

**Important request headers:**

| Header | Description |
|---|---|
| Host | Identifies the intended web server. |
| User-Agent | Provides information about the client or browser. |
| Referer | Indicates where the request originated. |
| Cookie | Contains information previously stored by the browser at the server's request. |
| Content-Type | Specifies the format of the request body. |

**HTTP Request Body**

The request body contains data sent from the client to the server. It is commonly used when submitting forms or sending information to an application.

I learned about different formats used to send request body data:

| Format | Description |
|---|---|
| URL Encoded | Uses key-value pairs separated by `&`. |
| Form Data | Uses boundaries to separate multiple data blocks and supports file uploads. |
| JSON | Stores information using key-value pairs inside curly braces. |
| XML | Stores information using opening and closing tags. |

**Example of URL-encoded data:**

```text
username=admin&password=test123
```

**Example of JSON data:**

```json
{
  "username": "admin",
  "password": "test123"
}
```

**What I understood:**

- Request headers provide information about the client and the request.
- The User-Agent header can help identify the browser or application making a request.
- Cookies may contain session-related information.
- The Content-Type header tells the server how to interpret the request body.
- Different applications use different formats to send data to servers.

### 6. HTTP Responses and Status Codes

An HTTP response is a message sent by the server back to the client after receiving a request.

The Status Line is the first line of an HTTP response. It contains the HTTP version, status code, and reason phrase.

HTTP status codes are three-digit numbers that indicate the result of a request.

**Five categories of HTTP status codes:**

| Status Code Range | Category | Description |
|---|---|---|
| 100–199 | Informational | Provides information about the request process. |
| 200–299 | Successful | Indicates that the request was successful. |
| 300–399 | Redirection | Indicates that further action or redirection is required. |
| 400–499 | Client Error | Indicates an error with the client request. |
| 500–599 | Server Error | Indicates that the server encountered a problem. |

**Important HTTP status codes:**

| Status Code | Meaning | Description |
|---|---|---|
| `100 Continue` | Informational | The server is ready for the remaining request. |
| `200 OK` | Success | The request was successful. |
| `301 Moved Permanently` | Redirection | The resource has permanently moved. |
| `404 Not Found` | Client Error | The requested resource could not be found. |
| `500 Internal Server Error` | Server Error | The server encountered an unexpected problem. |

**What I understood:**

- Status codes help understand what happened after a request was sent.
- A 200 response generally indicates success.
- A 301 response indicates permanent redirection.
- A 404 response means the requested resource was not found.
- A 500 response indicates a server-side problem.
- Repeated 404 responses may indicate directory or resource scanning.
- Unusual redirects and repeated server errors can be useful indicators during security investigations.

### 7. HTTP Response Headers and Response Body

HTTP response headers provide additional information about the response sent by the server.

They are written as key-value pairs and help the browser understand how to handle the response.

**Important response headers:**

| Header | Description |
|---|---|
| Date | Shows when the response was generated. |
| Content-Type | Specifies the format of the response content. |
| Server | Identifies the server software handling the request. |
| Set-Cookie | Sends cookies from the server to the browser. |
| Cache-Control | Controls how responses are stored and reused by caches. |
| Location | Specifies where the browser should redirect. |

**Important cookie security attributes:**

| Attribute | Description |
|---|---|
| HttpOnly | Prevents JavaScript from accessing cookies through browser scripting APIs. |
| Secure | Ensures cookies are sent only over HTTPS. |

**HTTP Response Body**

The response body contains the actual content returned by the server. It may include HTML, JSON, images, or other data.

**Important security concepts:**

- **Open Redirect:** Occurs when an application allows an untrusted redirect destination.
- **Cross-Site Scripting (XSS):** Can occur when an application improperly handles user-generated content, allowing malicious scripts to execute in a user's browser.

**What I understood:**

- Response headers provide useful information about server behaviour.
- Set-Cookie is used to send cookies to the browser.
- HttpOnly and Secure help protect cookies.
- The Location header is commonly used during redirection.
- Incorrect handling of user input can create vulnerabilities such as XSS.
- Examining response headers and bodies helps investigate suspicious redirects, session activity, and web application attacks.

### 8. HTTP Security Headers

HTTP Security Headers improve the security of web applications by providing instructions to browsers about how to handle website content and connections.

I learned about four important security headers.

**1. Content-Security-Policy (CSP)**

CSP controls which sources are allowed to load website resources.

Important CSP directives:

| Directive | Description |
|---|---|
| `self` | Represents the same origin as the website. |
| `script-src` | Controls the sources from which JavaScript can be loaded. |

CSP helps reduce the risk of attacks such as Cross-Site Scripting (XSS).

**2. Strict-Transport-Security (HSTS)**

HSTS instructs browsers to use HTTPS for future connections to a website.

Important HSTS directives:

| Directive | Description |
|---|---|
| `max-age` | Specifies how long the HSTS policy remains active in the browser. |
| `includeSubDomains` | Applies HSTS to all subdomains. |
| `preload` | Indicates an intention to be included in browser HSTS preload lists. |

**3. X-Content-Type-Options**

The header:

```http
X-Content-Type-Options: nosniff
```

Prevents browsers from guessing MIME types and helps ensure that content is handled according to its declared Content-Type.

**4. Referrer-Policy**

Referrer-Policy controls how much information about the previous webpage is shared when navigating to another resource.

Important policies:

| Policy | Description |
|---|---|
| `no-referrer` | Sends no referrer information. |
| `same-origin` | Sends referrer information only to the same origin. |
| `strict-origin` | Sends only the origin when the security level is maintained. |
| `strict-origin-when-cross-origin` | Sends the full URL for same-origin requests and only the origin for secure cross-origin requests. |

**What I understood:**

- CSP helps control which resources a browser can load.
- HSTS helps ensure future connections use HTTPS.
- X-Content-Type-Options helps prevent MIME-type sniffing.
- Referrer-Policy controls how much browsing information is shared.
- Security headers provide additional protection against common web application attacks.

## Practical Experience

During this room, I studied the basic structure and communication process of web applications.

- Learned about Front End and Back End components.
- Explored HTML, CSS, JavaScript, databases, infrastructure, and WAF.
- Studied the different components of a URL.
- Understood how HTTP requests and responses work.
- Learned about HTTP methods such as GET, POST, PUT, PATCH, and DELETE.
- Explored request headers and different request body formats.
- Studied HTTP response headers and status codes.
- Learned about cookies and their security attributes.
- Explored security headers such as CSP, HSTS, X-Content-Type-Options, and Referrer-Policy.
- Understood web application security issues such as XSS and Open Redirect.

## SOC Analyst Relevance

Understanding how websites work is important for a SOC Analyst because web applications are common targets for attackers.

- **HTTP Traffic Analysis:** Helps investigate requests and responses between clients and web servers.
- **URL Analysis:** Helps identify suspicious URLs, phishing links, and unusual query parameters.
- **HTTP Method Monitoring:** Helps identify unexpected or suspicious use of methods such as PUT, DELETE, and POST.
- **Header Analysis:** Helps examine User-Agent, Cookie, Referer, and other headers during investigations.
- **Status Code Analysis:** Helps identify directory scanning, repeated failed requests, unusual redirects, and server errors.
- **Cookie Security:** Helps investigate suspicious session activity and possible cookie-related attacks.
- **XSS Detection:** Helps understand how malicious scripts may be delivered through web applications.
- **Open Redirect Detection:** Helps investigate suspicious redirects to untrusted websites.
- **Security Header Analysis:** Helps identify missing security protections and possible web application weaknesses.

A SOC Analyst should understand normal web traffic patterns so that unusual requests, suspicious responses, and possible web attacks can be identified during security monitoring.

## Key Takeaways

- A web application mainly consists of Front End and Back End components.
- HTML, CSS, and JavaScript are important Front End technologies.
- URLs contain different components that identify a web resource.
- HTTP requests are sent by clients, and HTTP responses are returned by servers.
- HTTP methods define the actions a client wants to perform.
- Request headers and bodies provide information and data to the server.
- HTTP status codes indicate the result of a request.
- Response headers provide information about server behaviour and browser instructions.
- Cookies help maintain information such as session data.
- Security headers such as CSP, HSTS, X-Content-Type-Options, and Referrer-Policy improve web application security.
- Understanding HTTP communication helps SOC analysts investigate suspicious web activity and potential web application attacks.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Web Application Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.