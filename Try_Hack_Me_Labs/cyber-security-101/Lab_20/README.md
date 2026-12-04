# TryHackMe – Public Key Cryptography Basics

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Proof of completion of the Public Key Cryptography Basics room on TryHackMe.*

## Overview

In this room, I learned how public key cryptography works and how it helps secure communication between systems. I explored authentication, authenticity, integrity, confidentiality, symmetric and asymmetric encryption, RSA, and Diffie-Hellman key exchange.

I also learned how SSH keys are used for secure remote access, how digital signatures and certificates verify identities, and how PGP and GPG are used for encryption and digital signing.

## What I Learned

### 1. Authentication, Authenticity, Integrity and Confidentiality

I learned about four important security concepts used in cryptography.

| Concept | Purpose | Example |
|---|---|---|
| Authentication | Verifies identity. | Confirming that a user is genuine. |
| Authenticity | Verifies the source. | Checking that a message came from the claimed sender. |
| Integrity | Protects against unauthorised changes. | Detecting modified files. |
| Confidentiality | Protects information from unauthorised access. | Encrypting private messages. |

I also reviewed the two main types of cryptography:

| Type | Description | Example |
|---|---|---|
| Symmetric Cryptography | Uses the same secret key for encryption and decryption. | AES |
| Asymmetric Cryptography | Uses a public key and a private key. | RSA and digital signatures |

### 2. Key Exchange (Symmetric and Asymmetric)

I learned how symmetric and asymmetric cryptography work together to secure communication.

- **Symmetric Encryption:** Uses the same secret key for encryption and decryption.
- **Asymmetric Encryption:** Uses a public key and a private key.
- **Key Exchange:** Allows two parties to establish or securely obtain a shared secret key.

Asymmetric cryptography can help establish a shared key, which can then be used with symmetric encryption to protect the actual communication.

### 3. RSA (Rivest–Shamir–Adleman)

RSA is an asymmetric cryptographic algorithm that uses a public key and a private key.

- The public key is used for encryption in a basic RSA encryption example.
- The private key is used for decryption.
- RSA security is based on the difficulty of factoring a large number into its original prime factors.

**RSA Key Generation**

RSA uses two large prime numbers:

- `p` – First prime number.
- `q` – Second prime number.
- `n` – Calculated by multiplying `p` and `q`.

The keys contain:

| Key | Components |
|---|---|
| Public Key | `n` and `e` |
| Private Key | `n` and `d` |

RSA also uses modulo operations during key generation, encryption, and decryption.

RSA is commonly found in cryptography-related Capture The Flag (CTF) challenges, where understanding its mathematical properties can help solve challenges.

### 4. Diffie-Hellman Key Exchange

I learned about the Diffie-Hellman key exchange method.

Diffie-Hellman allows two parties to establish a shared secret over an insecure communication channel without directly sending the secret key.

The shared secret can then be used with symmetric encryption to protect communication.

It is important to understand that Diffie-Hellman by itself does not authenticate the communicating parties. Authentication needs an additional mechanism to prevent man-in-the-middle attacks.

### 5. SSH Authentication and SSH Keys

SSH (Secure Shell) is used to connect securely to remote machines. It supports password-based authentication and public key authentication.

With SSH key authentication, a key pair is generated:

- **Public Key:** Can be shared and placed on the remote server.
- **Private Key:** Must be kept secret and protected on the client machine.

**Important SSH Commands**

| Command | Description |
|---|---|
| `ssh user@host` | Connect to a remote machine using SSH. |
| `man ssh-keygen` | View the SSH key generation manual. |
| `ssh-keygen -t ed25519` | Generate an Ed25519 key pair. |
| `cat id_ed25519.pub` | Display the public key. |
| `cat id_ed25519` | Display the private key. |
| `ssh-copy-id user@host` | Copy the public key to a remote account. |
| `chmod 600 id_ed25519` | Set secure private key permissions. |
| `ls -l id_ed25519` | Check private key permissions. |
| `ssh -i id_ed25519 user@host` | Connect using a specified private key. |
| `cat ~/.ssh/authorized_keys` | View public keys authorised to access the account. |
| `cat ~/.ssh/known_hosts` | View previously trusted server host keys. |
| `mkdir -p ~/.ssh` | Create the SSH directory if it does not exist. |

I learned that private keys should never be shared with anyone. They should also have proper file permissions to prevent unauthorised access.

### 6. Digital Signatures and Certificates

**Digital Signatures**

A digital signature is a cryptographic method used to verify the authenticity and integrity of data.

- A private key is used to create a digital signature.
- The corresponding public key is used to verify the signature.
- A hash is calculated from the original data and used as part of the signing process.

Digital signatures help confirm that data came from the expected sender and has not been modified after signing.

**Digital Certificates**

A digital certificate helps verify the identity of a website or organisation. It connects an identity with a public key.

Some important terms:

| Term | Description |
|---|---|
| Digital Signature | Cryptographic method to verify authenticity and integrity. |
| Private Key | Used to create a digital signature. |
| Public Key | Used to verify a digital signature. |
| Hash | A fixed-length value calculated from data. |
| Digital Certificate | Helps verify the identity of a website or organisation. |
| CA | Certificate Authority that issues and signs certificates. |
| Root CA | A trusted authority at the top of a certificate trust chain. |
| TLS Certificate | Certificate used to establish a website's identity in HTTPS. |
| Chain of Trust | Sequence of certificate relationships leading to a trusted root CA. |

I learned that when a browser connects to an HTTPS website, it checks the website's TLS certificate and its chain of trust to help verify the website's identity.

### 7. PGP and GPG

PGP stands for Pretty Good Privacy. It is used for encryption, digital signatures, and protecting files and messages.

GPG (GNU Privacy Guard) is an open-source implementation of the OpenPGP standard.

I learned that GPG can be used to generate key pairs, import keys, encrypt and decrypt files, and create digital signatures.

**Important GPG Commands**

| Command | Description |
|---|---|
| `gpg --full-gen-key` | Generates a new GPG key pair. |
| `gpg --import backup.key` | Imports a GPG key. |
| `gpg --decrypt file.gpg` | Decrypts an encrypted file. |
| `gpg2john` | Extracts password-cracking information from a GPG key. |
| `john` | Attempts to crack a passphrase using John the Ripper. |

I also learned that `gpg2john` and `john` can be used in authorised password-recovery and security testing exercises to test the strength of a GPG key's passphrase.

## Practical Experience

During this room, I explored public key cryptography and learned how public and private keys are used in secure communication.

I practised understanding RSA and Diffie-Hellman key exchange, explored SSH key authentication commands, and learned how digital signatures and certificates help verify identities.

I also explored PGP and GPG commands for key generation, importing keys, and decrypting encrypted files.

## SOC Analyst Relevance

Understanding public key cryptography is useful for a SOC Analyst because:

- It helps understand how secure network communication works.
- It helps investigate SSH authentication and identify possible key-related security issues.
- It helps understand digital signatures and certificate validation.
- It provides knowledge of TLS certificates used by HTTPS websites.
- It helps understand encrypted files and communication during security investigations.
- It provides a foundation for analysing cryptography-related CTF challenges and security incidents.

## Key Takeaways

- Authentication verifies identity, while authenticity verifies the source of information.
- Integrity helps detect unauthorised changes, and confidentiality protects information from unauthorised access.
- Symmetric cryptography uses one secret key, while asymmetric cryptography uses a public and private key.
- RSA is an asymmetric algorithm based on the difficulty of factoring large numbers.
- Diffie-Hellman helps two parties establish a shared secret.
- SSH public key authentication provides a way to connect to remote machines securely.
- Digital signatures help verify authenticity and integrity.
- Digital certificates help verify the identity of websites and organisations.
- PGP and GPG are used for encryption and digital signing.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Public Key Cryptography Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.