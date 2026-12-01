# TryHackMe – Cryptography Basics

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Proof of completion of the Cryptography Basics room on TryHackMe.*

## Overview

In this room, I learned the basic concepts of cryptography and how it helps protect information and communication. I explored important cryptography terms, the Caesar Cipher, symmetric and asymmetric encryption, and basic mathematical operations such as XOR and modulo.

## What I Learned

### 1. Cryptography Introduction

Cryptography is the use of techniques to protect information and secure communication. It helps prevent unauthorised people from reading or changing sensitive data.

Some important terms I learned:

| Term | Description |
|---|---|
| Cryptography | Techniques used to secure communication and protect data. |
| Adversary | Someone who attempts to read, modify, or misuse information. |
| Confidentiality | Prevents unauthorised people from reading information. |
| Integrity | Helps detect unauthorised changes to information. |
| Authenticity | Helps verify that a person or system is genuine. |
| Hash Function | Generates a hash value from data. |
| Data at Rest | Data stored on a device or system. |
| Data in Motion | Data being transferred between systems. |
| PCI DSS | Security standard for payment card information. |
| HIPAA | US law concerning health information protection. |
| GDPR | EU regulation concerning personal data protection. |

### 2. Cryptography: Purpose and Real-World Applications

Cryptography is used in many real-world situations to protect sensitive information.

Some common applications include:

- Protecting online transactions and payment information.
- Securing communication between users and websites.
- Protecting stored data on computers and other devices.
- Helping verify that information has not been modified.
- Protecting personal and health information.

I also learned that standards and regulations such as PCI DSS, HIPAA, and GDPR help protect sensitive information in different areas.

### 3. Basic Cryptography Terms

I learned some basic terms that are commonly used in cryptography:

| Term | Description |
|---|---|
| Plaintext | Original readable data before encryption. |
| Ciphertext | Encrypted data that is not easily readable. |
| Cipher | An algorithm or method used for encryption and decryption. |
| Key | A value used by a cryptographic algorithm. |
| Encryption | Converts plaintext into ciphertext. |
| Decryption | Converts ciphertext back into plaintext. |

For example, when sensitive information is sent over an encrypted network connection, it appears as unreadable ciphertext to someone who does not have the required key.

### 4. Caesar Cipher

The Caesar Cipher is a simple substitution cipher that shifts each letter by a fixed number of positions in the alphabet.

For example, if the key is 3:

- Plaintext: `TRYHACKME`
- Key: `3`
- Encryption: Shift each letter three positions to the right.
- Decryption: Shift each letter three positions to the left.

Some important terms:

| Term | Description |
|---|---|
| Caesar Cipher | A substitution cipher that shifts letters by a fixed number of positions. |
| Key | Number of positions by which letters are shifted. |
| Encryption | Shifting letters to the right in this example. |
| Decryption | Shifting letters to the left in this example. |
| Brute Force Attack | Trying all possible keys until the correct result is found. |
| Valid Keys | 25 useful shifts for the standard English alphabet. |
| Weakness | Its small key space makes brute-force attacks easy. |

The Caesar Cipher is not secure for modern communication because an attacker can easily try all possible keys.

### 5. Symmetric and Asymmetric Encryption

I learned about two main types of encryption.

**Symmetric Encryption**

Symmetric encryption uses the same secret key for both encryption and decryption. The key must be shared securely between the communicating parties.

**Asymmetric Encryption**

Asymmetric encryption uses two different but mathematically related keys:

- **Public Key:** Can be shared with everyone.
- **Private Key:** Must be kept secret.

Some important algorithms and terms:

| Algorithm / Term | Description |
|---|---|
| Private Key Cryptography | Another name for symmetric encryption. |
| Public Key Cryptography | Another name for asymmetric encryption. |
| DES | Older symmetric encryption algorithm with a 56-bit key. |
| 3DES | Applies DES three times. It was deprecated in 2019. |
| AES | Modern symmetric encryption standard. |
| RSA | Asymmetric cryptographic algorithm. |
| Diffie-Hellman | Key exchange protocol used to establish a shared secret. |
| ECC | Asymmetric cryptography based on elliptic curve mathematics. |

Symmetric encryption is generally faster for encrypting large amounts of data, while asymmetric encryption helps with tasks such as secure key exchange and digital signatures.

### 6. XOR and Modulo Operations

I learned two important mathematical operations used in cryptography: XOR and modulo.

**XOR Operation**

XOR stands for Exclusive OR. It compares two binary bits and returns:

- `1` when the bits are different.
- `0` when the bits are the same.

XOR truth table:

| A | B | A XOR B |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

Important XOR properties:

- `A ⊕ A = 0`
- `A ⊕ 0 = A`
- XOR is commutative: changing the order does not change the result.
- XOR is associative: changing the grouping does not change the result.

XOR can also be used for a simple encryption and decryption operation:

- Encryption: `C = P ⊕ K`
- Decryption: `P = C ⊕ K`

Here:
- `P` = Plaintext
- `C` = Ciphertext
- `K` = Key

The same key is used for both operations.

**XOR in Python**

Python uses the `^` operator for XOR.

```python
a = 5
b = 3

result = a ^ b

print(result)
```

**Modulo Operation**

Modulo returns the remainder after division.

For example:

```python
print(10 % 3)
```

Output:

```text
1
```

Here, 10 divided by 3 leaves a remainder of 1.

Python uses the `%` operator for modulo.

For a positive divisor `n`, the modulo result ranges from `0` to `n - 1`.

## Practical Experience

During this room, I explored basic cryptography concepts and learned how encryption and decryption work. I also studied the Caesar Cipher and its weakness against brute-force attacks.

I practised understanding XOR and modulo operations, including how these operations can be represented in Python.

## SOC Analyst Relevance

Understanding cryptography is useful for a SOC Analyst because:

- It helps understand why network traffic may appear unreadable in Wireshark.
- It helps identify the purpose of encryption in protecting sensitive information.
- It provides basic knowledge of encryption algorithms and keys.
- It helps understand how cryptography supports confidentiality, integrity, and authenticity.
- It provides a foundation for understanding secure communication protocols.

## Key Takeaways

- Cryptography helps protect data and secure communication.
- Plaintext is readable data, while ciphertext is encrypted data.
- Encryption and decryption use cryptographic algorithms and keys.
- The Caesar Cipher is weak because it has a very small key space.
- Symmetric encryption uses the same key for encryption and decryption.
- Asymmetric encryption uses a public key and a private key.
- XOR and modulo are basic mathematical operations used in cryptography.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Cryptography Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.