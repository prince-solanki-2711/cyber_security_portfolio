# TryHackMe – Hashing Basics

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Proof of completion of the Hashing Basics room on TryHackMe.*

## Overview

In this room, I learned about hashing and how it is used in cybersecurity to protect passwords and verify data integrity. I explored hash functions, hash collisions, password storage, rainbow tables, and password hash cracking.

I also learned how to recognise password hashes in Linux and Windows, how hashing helps verify file integrity, and the differences between hashing, encoding, and encryption.

## What I Learned

### 1. Introduction to Hashing

Hashing is a process that takes input data and converts it into a fixed-length value called a **hash** or **digest**.

A hash function can process different types of data, such as passwords, files, and messages.

Important characteristics of hashing:

- **Fixed-Length Output:** A hash function produces a fixed-length output for a particular algorithm.
- **Deterministic:** The same input always produces the same hash when using the same hash function.
- **One-Way Process:** A secure cryptographic hash function is designed to make it difficult to recover the original input from its hash.
- **Sensitive to Changes:** Even a small change in the input should produce a different hash value.

Hashing is commonly used for password storage, file integrity checking, and digital signatures.

### 2. Hash Functions, Importance and Hash Collisions

A hash function converts input data into a fixed-length hash value.

For example, the SHA-256 algorithm produces a 256-bit hash regardless of the original input size.

**Why Hashing Is Important**

- Helps verify whether a file has been modified.
- Helps protect passwords when combined with secure password-hashing methods.
- Helps identify files using their hash values.
- Supports digital signatures and data integrity checks.

**Hash Collision**

A hash collision happens when two different inputs produce the same hash value.

Since hash functions produce fixed-length outputs, collisions are mathematically possible.

A secure hash function should make it extremely difficult to find two different inputs that produce the same hash.

### 3. Password Storage and Insecure Password Practices

Websites and applications need a way to store and verify user passwords.

Storing passwords in plain text is an insecure practice because anyone who gains access to the password database can read the original passwords.

**Insecure Password Storage Practices**

- Storing passwords in plain text.
- Using outdated or weak hashing algorithms.
- Using the same hash without adding a salt.
- Using weak or common passwords.
- Using fast general-purpose hash functions directly for password storage.

For example, if a database stores passwords in plain text and an attacker gains access to it, the original passwords can be exposed.

Hashing passwords helps reduce this risk, but a suitable password-hashing algorithm and proper configuration are also necessary.

### 4. Secure Password Storage and Rainbow Tables

I learned that secure password storage requires more than simply applying a normal hash function.

**Salting**

A salt is a random value added to a password before hashing.

It helps ensure that identical passwords produce different stored hash values when different salts are used.

Benefits of salting:

- Prevents identical passwords from having identical stored hashes.
- Makes precomputed rainbow tables much less useful.
- Makes attackers calculate hashes separately for each salt.

**Secure Password Hashing Algorithms**

Some commonly used password-hashing algorithms are:

- Argon2
- bcrypt
- scrypt
- PBKDF2

These algorithms are designed to make password guessing more expensive than using fast general-purpose hash functions such as MD5 or SHA-256 directly.

**Rainbow Tables**

A rainbow table is a precomputed table containing password candidates and their corresponding hash values.

Attackers can use rainbow tables to look up possible passwords from stolen password hashes.

Salting makes rainbow table attacks much less effective because the attacker would need to account for the salt.

### 5. Hash Recognition and Password Hashes in Linux and Windows

I learned that different operating systems and applications store password hashes in different formats.

**Linux Password Hashes**

Linux stores password-related information in different files:

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information. |
| `/etc/shadow` | Stores password hashes and related password information. |

The `/etc/shadow` file is restricted because it contains sensitive password information.

A Linux password hash may contain information about the hashing algorithm, salt, and resulting hash.

**Windows Password Hashes**

Windows uses the Security Account Manager (SAM) database to store local account password hashes.

Important points:

- The SAM database stores local account password hashes.
- Windows commonly uses NTLM password hashing for local account credentials.
- NTLM hashes are not encrypted passwords; they are hash values.
- Access to password hash data is restricted because it is sensitive.

Understanding these locations and formats helps security analysts investigate password-related security issues.

### 6. Cracking Password Hashes

Hash cracking is the process of trying to identify the original password by testing possible password candidates against a stored hash.

Since secure hashing is designed to be one-way, attackers generally do not decrypt a hash. Instead, they guess possible passwords, hash those guesses, and compare the results.

**Common Hash-Cracking Approaches**

- **Dictionary Attack:** Tries passwords from a prepared wordlist.
- **Brute Force Attack:** Tries different combinations of characters.
- **Rainbow Table Attack:** Uses precomputed hash values to look up possible passwords.

**Common Tools**

- **John the Ripper:** A password security auditing and hash-cracking tool.
- **Hashcat:** A password recovery and hash-cracking tool that supports different attack modes.

These tools can be used in authorised security testing to identify weak passwords and evaluate password security.

### 7. File Integrity and HMAC

**File Integrity**

Hashing can be used to check whether a file has changed.

A hash value is calculated for a file and compared with a previously trusted hash value.

- If both hash values match, the file is likely unchanged.
- If the hash values are different, the file may have been modified or corrupted.

For example, SHA-256 can be used to verify downloaded files.

**HMAC (Hash-Based Message Authentication Code)**

HMAC is a method that uses a cryptographic hash function and a secret key to verify message integrity and authenticity.

It helps confirm that:

- The message has not been modified.
- The message was created by someone who knows the shared secret key.

Unlike a normal hash, HMAC requires a secret key.

HMAC is commonly used in secure communication and API authentication.

### 8. Difference Between Hashing, Encoding and Encryption

I learned that hashing, encoding, and encryption are three different processes. They may look similar, but they have different purposes.

| Feature | Hashing | Encoding | Encryption |
|---|---|---|---|
| Purpose | Verify data and protect password storage. | Convert data into another format. | Protect information from unauthorised access. |
| Reversible | Designed to be one-way. | Yes, using the appropriate decoding method. | Yes, using the required decryption key. |
| Key Required | Not normally required for a basic hash function. | No. | Yes. |
| Example | SHA-256, SHA-3 | Base64, URL Encoding | AES, RSA |

**Hashing:** Converts data into a fixed-length hash value. It is designed to be a one-way process.

**Encoding:** Converts data into another format so it can be stored or transmitted in a compatible way. It does not provide security by itself.

**Encryption:** Converts readable information into ciphertext using an encryption algorithm and key. The original information can be recovered through decryption with the required key.

## Practical Experience

During this room, I explored different hashing concepts and learned how hash functions work.

I studied password storage methods, the importance of salts, rainbow table attacks, and different approaches to cracking password hashes.

I also learned where Linux and Windows store password-related hash information and how tools such as John the Ripper and Hashcat are used in authorised password security testing.

Finally, I explored how hashing and HMAC help verify data integrity and learned the differences between hashing, encoding, and encryption.

## SOC Analyst Relevance

Understanding hashing is useful for a SOC Analyst because:

- It helps verify file integrity during security investigations.
- It helps identify suspicious or modified files using hash values.
- It provides knowledge of password storage and common password-related attacks.
- It helps understand how attackers may attempt to crack stolen password hashes.
- It helps investigate compromised Linux and Windows systems.
- It provides a foundation for understanding HMAC and message integrity.
- It helps distinguish between encrypted, encoded, and hashed data during investigations.

## Key Takeaways

- Hashing converts input data into a fixed-length hash value.
- A hash collision occurs when two different inputs produce the same hash.
- Passwords should never be stored in plain text.
- Salting makes password hashes more resistant to rainbow table attacks.
- Argon2, bcrypt, scrypt, and PBKDF2 are commonly used for secure password storage.
- Linux stores password hashes in `/etc/shadow`, while Windows uses the SAM database for local account hashes.
- John the Ripper and Hashcat are commonly used for authorised password security testing.
- Hashing helps verify file integrity.
- HMAC uses a hash function and secret key to verify message integrity and authenticity.
- Hashing, encoding, and encryption have different purposes.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Hashing Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.