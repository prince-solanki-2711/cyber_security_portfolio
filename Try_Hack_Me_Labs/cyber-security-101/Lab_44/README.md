# TryHackMe – CyberChef: The Basics

## Lab Completion Proof

![CyberChef The Basics Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the CyberChef: The Basics room on TryHackMe.*

## Overview

In this room, I learned about CyberChef, a web-based application used for data processing and different cybersecurity operations.

I explored the CyberChef interface, its main components, and how to create recipes by combining multiple operations. I also learned about common operations such as Base64 encoding, URL decoding, extracting useful information, and converting timestamps.

## What I Learned

### 1. Introduction to CyberChef

- CyberChef is a web-based application used for different data-processing and cybersecurity operations.
- It acts as a toolbox containing multiple operations.
- It supports encoding, decoding, encryption, decryption, and other data transformations.
- Common operations include Base64, XOR, AES, and RSA.

**What is a Recipe?**

- A recipe is a sequence of operations executed in a specific order.
- The output of one operation can become the input for the next operation.
- Multiple operations can be combined to perform complex data transformations.

For example, a recipe can first decode Base64 data and then extract useful information from the decoded output.

### 2. Accessing CyberChef

CyberChef can be accessed in two ways:

**Online Version**

- CyberChef can be accessed through a web browser.
- It requires an internet connection.
- Official website: https://gchq.github.io/CyberChef

**Local Version**

- CyberChef can also be downloaded and used locally.
- The local version is available through the official GitHub releases page.
- It supports Windows and Linux.
- It is recommended to download the most stable release version.

Using a local copy allows users to work with CyberChef without depending on the online website.

### 3. Understanding the CyberChef Interface

CyberChef has four main areas:

**1. Operations Area**

- Contains different data-processing operations.
- Users can search for operations and select the required one.
- Examples include Base64, URL Decode, XOR, and AES.

**2. Recipe Area**

- Allows users to arrange and configure operations.
- Multiple operations can be added to create a recipe.
- Operations are executed in the order in which they appear.

**3. Input Area**

- Accepts the data that needs to be processed.
- Users can provide text, files, and folders as input.

**4. Output Area**

- Displays the result after processing the input data.
- The output changes according to the selected recipe.

**Important Interface Features**

- **BAKE! Button:** Executes the selected recipe manually.
- **Auto Bake:** Automatically processes the input when changes are made to the recipe or data.
- **Save Recipe:** Allows users to save a recipe for future use.
- **Load Recipe:** Allows users to load an existing recipe.
- **Export Output:** Allows users to export the processed results.

Multiple operations can be combined into one recipe to perform different data-processing tasks.

### 4. Thought Process When Using CyberChef

Before using CyberChef, it is important to understand what needs to be achieved and which operations can help.

Some useful operation categories include:

**Extractors**

- Extractors help identify useful information from input data.
- They can be used to extract IP addresses, URLs, and email addresses.
- This is useful when analysing large amounts of text or logs.

**Date and Time Operations**

- These operations help convert timestamps into readable dates and vice versa.
- A UNIX timestamp represents the number of seconds that have passed since January 1, 1970, UTC.
- CyberChef can convert UNIX timestamps into human-readable date and time formats.

**Data Format Operations**

- These operations convert data between different encoding formats.
- They are useful when working with encoded or transformed data.

**Base64 Encoding**

- Base64 converts binary data into a text-based representation.
- It uses 64 characters.
- Binary data is divided into 6-bit groups, and each group is represented using a Base64 character.
- Base64 is commonly used to represent data in a format that can be handled by text-based systems.

**URL Decode**

- URL Decode converts percent-encoded characters back into their original values.
- It is useful when analysing URLs or web requests containing encoded characters.

**Important Point: Encoding Is Not Encryption**

- Encoding changes the representation of data.
- Encryption protects data by making it unreadable without the appropriate decryption key.
- Base64 is an encoding method, not an encryption method.
- Encoded data can generally be decoded without using a secret key.

## Practical Experience

During this lab, I explored the CyberChef interface and learned how to work with different operations.

I learned how to:

- Access CyberChef through its online and local versions.
- Understand the Operations, Recipe, Input, and Output areas.
- Add and arrange multiple operations inside a recipe.
- Process data using the BAKE! button and Auto Bake.
- Extract useful information such as IP addresses, URLs, and email addresses.
- Convert UNIX timestamps into readable date and time formats.
- Encode and decode data using Base64.
- Decode percent-encoded characters using URL Decode.

## SOC Analyst Relevance

CyberChef is a useful tool for SOC Analysts because security investigations often involve analysing encoded data, logs, network traffic, and suspicious strings.

- **Log Analysis:** Extract useful information such as IP addresses, URLs, and email addresses from logs.
- **Data Decoding:** Decode Base64 and URL-encoded data to understand its original content.
- **Timestamp Analysis:** Convert UNIX timestamps into readable dates to understand when suspicious activities occurred.
- **Incident Investigation:** Process suspicious data and identify useful information during security investigations.
- **Data Transformation:** Combine multiple operations to analyse data in different formats.

CyberChef helps SOC analysts process and understand data more easily during security investigations.

## Key Takeaways

- CyberChef is a web-based toolbox used for data processing and cybersecurity operations.
- It supports encoding, decoding, encryption, decryption, and data transformations.
- A recipe is a sequence of operations executed in order.
- CyberChef has four main areas: Operations, Recipe, Input, and Output.
- The BAKE! button executes a recipe, while Auto Bake processes changes automatically.
- Extractors can identify IP addresses, URLs, and email addresses.
- UNIX timestamps count seconds from January 1, 1970, UTC.
- Base64 converts binary data into a text-based representation and is not encryption.
- URL Decode converts percent-encoded characters into their original values.
- CyberChef is useful for SOC analysts when extracting and understanding information during security investigations.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** CyberChef: The Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.