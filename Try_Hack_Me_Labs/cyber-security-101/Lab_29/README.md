# TryHackMe – JavaScript Essentials

## Lab Completion Proof

![Lab Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the JavaScript Essentials room.*

## Overview

In this room, I learned the fundamentals of JavaScript and how it is used to make websites interactive and dynamic.

I explored variables, data types, functions, loops, control flow, and how JavaScript can be integrated into HTML. I also learned about JavaScript dialogue boxes, minification, obfuscation, and security best practices.

This room helped me understand how JavaScript works inside a browser and how attackers may misuse it to perform attacks such as Cross-Site Scripting (XSS).

## What I Learned

### 1. JavaScript Fundamentals

JavaScript is a programming language mainly used to make websites interactive and dynamic.

I learned some important JavaScript concepts:

**Variables**

Variables are containers used to store data values.

JavaScript provides three ways to declare variables:

| Keyword | Description |
|---|---|
| `var` | Function-scoped variable declaration. |
| `let` | Block-scoped variable declaration. |
| `const` | Block-scoped variable declaration that cannot be reassigned. |

**Data Types**

Data types define the kind of value stored in a variable.

Common JavaScript data types include:

| Data Type | Description | Example |
|---|---|---|
| String | Stores text. | `"Hello"` |
| Number | Stores numeric values. | `25` |
| Boolean | Stores true or false. | `true` |
| Null | Represents an intentional absence of a value. | `null` |
| Undefined | Represents a variable that has not been assigned a value. | `undefined` |
| Object | Stores collections of related data. | `{name: "John"}` |

**Functions**

Functions are reusable blocks of code designed to perform specific tasks.

- Parameters receive input inside a function.
- Arguments are the actual values passed to a function.

**Loops**

Loops allow code to execute repeatedly while a condition is true.

Common JavaScript loops include:

- `for`
- `while`
- `do...while`

**What I understood:**

- Variables store information that can be used later in a program.
- `var`, `let`, and `const` have different scoping and reassignment rules.
- Data types help JavaScript understand what kind of information is being stored.
- Functions help organise code and avoid unnecessary repetition.
- Loops are useful when the same task needs to be performed multiple times.
- Functions and loops can work together to perform repetitive tasks efficiently.

I also learned about the Request-Response Cycle, which describes how a browser sends requests to a server and receives responses.

### 2. Creating Your First JavaScript Program

JavaScript can be executed directly inside a web browser without requiring a separate programming environment.

I learned how to write and execute a simple JavaScript program using the Google Chrome Developer Tools.

**Important concepts:**

- `console.log()` is used to display output in the browser console.
- Variables store values that can be used later in a program.
- `if-else` statements help programs make decisions.
- Functions allow developers to reuse code.
- Chrome Developer Tools provides a Console for writing and executing JavaScript.

**Important shortcut:**

| Shortcut | Description |
|---|---|
| `Ctrl + Shift + I` | Opens Google Chrome Developer Tools. |

**Example: Adding two numbers**

```javascript
let num1 = 10;
let num2 = 20;

let result = num1 + num2;

console.log(result);
```

**Output:**

```text
30
```

**What I understood:**

- JavaScript can be executed directly from the browser Console.
- `console.log()` helps display and debug program output.
- Variables can store values and perform calculations.
- Control flow statements help execute code based on conditions.
- Developer Tools is useful for testing and understanding JavaScript running on a webpage.

### 3. Integrating JavaScript into HTML

JavaScript works together with HTML and CSS to create dynamic and interactive webpages.

I learned that there are two main ways to integrate JavaScript into HTML.

**1. Internal JavaScript**

Internal JavaScript is written directly inside an HTML document using `script` tags.

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Demo</title>
</head>
<body>

    <h2 id="demo">Hello</h2>

    <script>
        document.getElementById("demo").innerHTML = "Hello World!";
    </script>

</body>
</html>
```

**2. External JavaScript**

External JavaScript is stored in a separate file with the `.js` extension.

The `src` attribute is used to connect the JavaScript file to the HTML document.

Example:

**HTML file:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>External JavaScript</title>
</head>
<body>

    <h2 id="demo">Hello</h2>

    <script src="script.js"></script>

</body>
</html>
```

**JavaScript file (script.js):**

```javascript
document.getElementById("demo").innerHTML = "Hello World!";
```

**Important JavaScript functions and properties:**

| Function / Property | Description |
|---|---|
| `document.getElementById()` | Selects an HTML element using its ID. |
| `innerHTML` | Allows JavaScript to change the content inside an HTML element. |

**What I understood:**

- Internal JavaScript is written directly inside the HTML document.
- External JavaScript is stored in a separate `.js` file.
- The `src` attribute connects an external JavaScript file to HTML.
- External JavaScript makes code easier to organise, maintain, and reuse.
- We can identify internal and external JavaScript by inspecting the HTML source code.

### 4. JavaScript Dialogue Boxes

JavaScript provides built-in functions to interact with users through dialogue boxes.

I learned about three commonly used dialogue box functions.

| Function | Description |
|---|---|
| `alert()` | Displays a message with an OK button. |
| `prompt()` | Asks the user to enter information and returns a string or `null`. |
| `confirm()` | Asks the user to confirm an action and returns `true` or `false`. |

**Example: alert()**

```javascript
alert("Welcome to JavaScript!");
```

This displays a message with an OK button.

**Example: prompt()**

```javascript
let name = prompt("Enter your name:");

console.log(name);
```

This asks the user to enter their name and displays the entered value in the Console.

**Example: confirm()**

```javascript
let answer = confirm("Do you want to continue?");

console.log(answer);
```

This displays a confirmation box and returns either `true` or `false`.

**What I understood:**

- `alert()` displays messages to users.
- `prompt()` collects information from users.
- `confirm()` asks users to confirm an action.
- The Chrome Console can be used to execute these functions.
- JavaScript loops can repeatedly execute functions such as `alert()`.

**Security relevance:**

- Malicious HTML files can contain JavaScript that disrupts a user's browsing experience.
- Attackers can exploit JavaScript injection vulnerabilities to perform Cross-Site Scripting (XSS).
- SOC analysts should inspect suspicious HTML files and identify potentially malicious JavaScript.

### 5. JavaScript Control Flow

Control flow determines the order in which JavaScript statements are executed.

Conditional statements allow JavaScript to make decisions based on whether a condition is true or false.

**If-Else Statement**

The `if-else` statement executes different blocks of code depending on the result of a condition.

Example:

```javascript
let age = 20;

if (age >= 18) {
    console.log("You are eligible.");
} else {
    console.log("You are not eligible.");
}
```

**Output:**

```text
You are eligible.
```

I also learned about an age verification example that uses `prompt()` to collect input and `if-else` to check the entered age.

**What I understood:**

- Control flow determines which statements are executed.
- Conditional statements help programs make decisions.
- The `if` block executes when the condition is true.
- The `else` block executes when the condition is false.
- JavaScript can also be used to implement client-side login functionality.

**Important security point:**

Client-side JavaScript code can be inspected and modified by users through browser Developer Tools.

For this reason, authentication should never depend entirely on client-side JavaScript. Real authentication checks must be performed on the server side.

### 6. JavaScript Minification and Obfuscation

I learned about two techniques used to change how JavaScript source code looks: minification and obfuscation.

**Minification**

Minification reduces the size of JavaScript files by removing unnecessary characters, spaces, and comments.

Its main purpose is to improve webpage loading performance.

**Obfuscation**

Obfuscation makes JavaScript code more difficult for humans to understand.

It changes how the code is represented without necessarily changing what the program does.

**Difference between Minification and Obfuscation:**

| Minification | Obfuscation |
|---|---|
| Reduces JavaScript file size. | Makes JavaScript difficult to understand. |
| Mainly improves loading performance. | Mainly makes code analysis more difficult. |
| Removes unnecessary characters and spaces. | Changes the representation of code to make it harder to read. |
| Code can still execute normally. | Code can still execute normally. |

**Important points I learned:**

- Both minified and obfuscated JavaScript can execute normally in a browser.
- JavaScript files can be inspected using Chrome Developer Tools under the Sources tab.
- Online tools can be used to minify, obfuscate, and deobfuscate JavaScript.
- Deobfuscation helps analysts understand complicated JavaScript code.
- Deobfuscation may not recover the original source code perfectly.

**What I understood:**

- Minification mainly improves webpage performance.
- Obfuscation makes source code harder to read.
- Obfuscated JavaScript is not automatically malicious.
- SOC analysts should inspect suspicious JavaScript rather than assuming all obfuscated code is harmful.
- Deobfuscation can help analysts investigate suspicious scripts and understand their behaviour.

### 7. JavaScript Security Best Practices

I learned several security practices that developers should follow when building JavaScript-based web applications.

**Important security practices:**

1. **Server-Side Validation:** Client-side validation should never be the only validation mechanism. Important validation must also be performed on the server side.

2. **Do Not Trust Client-Side Code:** Users can manipulate or disable JavaScript running in their browsers.

3. **Use Trusted Libraries:** External JavaScript libraries should come from trusted sources. Never blindly include libraries with unverified names or publishers.

4. **Protect Sensitive Information:** API keys, access tokens, and credentials should never be hardcoded into client-side JavaScript.

5. **Inspect JavaScript Source Code:** JavaScript source code can be inspected using browser Developer Tools.

6. **Use Minification Carefully:** Minification reduces file size and can improve webpage loading performance.

7. **Understand Obfuscation:** Obfuscation makes JavaScript more difficult to understand but does not make it secure.

**What I understood:**

- Client-side validation can be bypassed, so the server must validate important information.
- Sensitive information should not be exposed in browser-accessible JavaScript.
- Developers should use trusted external libraries.
- Obfuscation is not a replacement for proper security controls.
- Following security best practices helps reduce the attack surface of web applications.

## Practical Experience

During this room, I explored JavaScript fundamentals and how JavaScript works inside a web browser.

- Learned about variables, data types, functions, and loops.
- Practiced writing and executing JavaScript in the Chrome Developer Tools Console.
- Created a simple program to add two numbers.
- Learned how to integrate JavaScript into HTML using internal and external scripts.
- Explored `document.getElementById()` and `innerHTML`.
- Practiced JavaScript dialogue boxes using `alert()`, `prompt()`, and `confirm()`.
- Learned how conditional statements control program execution.
- Explored JavaScript minification and obfuscation.
- Learned how to inspect JavaScript files using the Sources tab.
- Studied JavaScript security best practices and their importance in web application security.

## SOC Analyst Relevance

Understanding JavaScript is useful for a SOC Analyst because JavaScript is widely used in websites and can also be abused by attackers.

- **JavaScript Inspection:** Helps identify suspicious scripts embedded in webpages or HTML files.
- **XSS Investigation:** Helps understand how attackers may inject malicious JavaScript into web applications.
- **Browser Behaviour:** Helps investigate unexpected dialogue boxes, redirects, and suspicious webpage behaviour.
- **Source Code Analysis:** Helps examine internal and external JavaScript files for suspicious functionality.
- **Obfuscated Code Analysis:** Helps understand scripts that have been intentionally made difficult to read.
- **Client-Side Security:** Helps identify weaknesses caused by trusting browser-side validation or authentication.
- **Sensitive Information Exposure:** Helps investigate exposed API keys, access tokens, and credentials in client-side code.
- **Web Traffic Investigation:** Helps understand how JavaScript-based applications interact with servers through HTTP requests and responses.

A SOC Analyst should understand normal JavaScript behaviour so that suspicious scripts, unexpected browser activity, and possible web application attacks can be investigated properly.

## Key Takeaways

- JavaScript makes websites interactive and dynamic.
- Variables, data types, functions, and loops are basic JavaScript concepts.
- JavaScript can be executed directly inside a web browser.
- Internal JavaScript is written inside HTML, while external JavaScript is stored in separate `.js` files.
- `alert()`, `prompt()`, and `confirm()` are used to interact with users.
- Control flow statements help programs make decisions.
- Client-side authentication should never be trusted as the only security mechanism.
- Minification reduces file size, while obfuscation makes code harder to understand.
- Obfuscated JavaScript is not automatically malicious.
- API keys, access tokens, and credentials should not be exposed in client-side code.
- Understanding JavaScript helps SOC analysts investigate XSS and other web application security issues.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** JavaScript Essentials
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.