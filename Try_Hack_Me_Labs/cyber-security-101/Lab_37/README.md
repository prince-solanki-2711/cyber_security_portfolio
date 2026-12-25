# TryHackMe – Digital Forensics Fundamentals

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about Digital Forensics and how investigators collect, examine, and analyze digital evidence to investigate cyber crimes.

I explored the digital forensics process, different types of forensics, evidence acquisition, and the importance of maintaining the integrity of digital evidence. I also learned about Windows forensics, forensic images, memory acquisition, and tools such as FTK Imager, Autopsy, DumpIt, and Volatility.

Additionally, I learned how metadata and EXIF data can provide useful information during a digital investigation.

## What I Learned

### 1. Introduction to Digital Forensics

**What is Digital Forensics?**

Digital forensics is a branch of forensic science that focuses on identifying, collecting, preserving, examining, and analyzing digital evidence to investigate cyber crimes and other incidents involving digital devices.

- Forensics uses scientific methods and procedures to investigate crimes.
- Digital forensics focuses on investigating cyber crimes and examining digital evidence.
- Cyber crime involves criminal activities conducted on or using digital devices.
- Digital evidence can be found on laptops, mobile phones, hard drives, and USB devices.
- Evidence may include documents, photos, videos, messages, and call records.
- Digital forensics teams use specialized tools and procedures to investigate devices.
- The investigation involves evidence collection, storage, analysis, and reporting.
- Proper evidence handling is important because investigation findings may be used in legal proceedings.

### 2. Digital Forensics – Process and Types

**Digital Forensics Process**

NIST (National Institute of Standards and Technology) describes a general digital forensics process consisting of four phases.

**1. Collection**

- Identifying and securely gathering relevant digital evidence.
- Ensuring that evidence is collected using proper procedures.
- Preserving the original data as much as possible.

**2. Examination**

- Examining the collected evidence.
- Filtering large amounts of data.
- Extracting relevant information that may help the investigation.

**3. Analysis**

- Analyzing the extracted information.
- Correlating evidence from different sources.
- Understanding what happened and arranging activities in chronological order.

**4. Reporting**

- Documenting the investigation process.
- Recording the tools and methods used.
- Presenting findings and conclusions in a clear report.

**Types of Digital Forensics**

Digital forensics has different categories depending on the source of evidence.

| Type | Description |
|---|---|
| Computer Forensics | Examines computers, laptops, storage devices, and their digital data. |
| Mobile Forensics | Investigates mobile devices, including messages, call records, photos, and application data. |
| Network Forensics | Analyzes network traffic and communication to investigate suspicious activities. |
| Database Forensics | Examines database records, transactions, and related information. |
| Cloud Forensics | Investigates digital evidence stored or processed in cloud environments. |
| Email Forensics | Examines email messages, headers, attachments, and communication details. |

### 3. Digital Forensics – Evidence Acquisition

**What is Evidence Acquisition?**

Evidence acquisition is the process of securely collecting digital evidence from a device or storage system while maintaining the integrity of the original data.

Important points about evidence acquisition:

- Proper authorization must be obtained before collecting digital evidence.
- Evidence should be collected using approved forensic procedures.
- Evidence collected without proper approval may be inadmissible in court.
- Investigators should avoid modifying the original data during collection.

**Chain of Custody**

Chain of custody is a documented record that tracks the complete history of digital evidence from the time it is collected until it is presented or disposed of.

It includes:

- Evidence details and identification.
- Name of the person who collected the evidence.
- Date and time of collection.
- Evidence storage location.
- Records of who accessed or handled the evidence.

Maintaining the chain of custody helps prove that evidence has been properly handled and has not been improperly modified.

**Write Blocker**

A write blocker is a hardware or software tool that allows investigators to access and read data from a storage device while preventing write operations to the original device.

It helps protect the original evidence from accidental modification during forensic acquisition.

### 4. Digital Forensics – Windows Forensics

Windows computers and laptops are common sources of digital evidence during forensic investigations.

**What is a Forensic Image?**

A forensic image is a bit-by-bit copy of digital data from a storage device or memory source. It allows investigators to examine a copy of the evidence while preserving the original source.

There are two main types of forensic images:

**1. Disk Image**

- Contains non-volatile data from storage devices such as hard drives and SSDs.
- Can contain files, folders, deleted data, and filesystem information.
- Helps investigators examine activities stored on a computer.

**2. Memory Image**

- Contains volatile data captured from RAM.
- May contain running processes, active network connections, and information about currently running applications.
- Memory acquisition should be prioritized when volatile evidence needs to be preserved because it can disappear when the system is powered off.

**Important Windows Forensics Tools**

| Tool | Purpose |
|---|---|
| FTK Imager | Used for acquiring forensic disk images and examining digital evidence. |
| Autopsy | Used for detailed forensic analysis of disk images. |
| DumpIt | Used to acquire Windows memory images. |
| Volatility | Used to analyze memory images and investigate running processes and other memory artifacts. |

These tools help forensic investigators collect and examine digital evidence from Windows systems.

### 5. Digital Forensics – Metadata and EXIF Data

Digital devices and files can leave traces of user activities. Metadata is one of the important sources of information during a digital forensic investigation.

**What is Metadata?**

Metadata is information that describes other data. It provides additional details about a file, such as its creator, creation date, modification date, and other properties.

**PDF Metadata**

PDF files can contain useful metadata, including:

- Creator
- Producer
- Creation date
- Modification date

The `pdfinfo` command-line tool can be used to examine PDF metadata.

Example:

```bash
pdfinfo document.pdf
```

This command displays available metadata information about the PDF file.

**What is EXIF Data?**

EXIF stands for **Exchangeable Image File Format**.

EXIF metadata is information stored inside image files. It can provide details about the camera and the conditions under which a photograph was captured.

EXIF data may contain:

- Camera manufacturer and model.
- Date and time when the photograph was captured.
- Camera settings.
- GPS coordinates, if location information was recorded.

**ExifTool**

ExifTool is a tool used to read and examine metadata from images and other file formats.

Example:

```bash
exiftool image.jpg
```

This command displays available metadata information from the image.

**Importance of EXIF Data in Digital Forensics**

- Camera details can help identify the device used to capture an image.
- Capture dates can help establish a timeline of activities.
- GPS coordinates can help investigators identify where a photograph may have been taken.
- Metadata can provide useful clues during an investigation.

However, metadata can be modified or removed, so investigators must verify its accuracy and integrity before relying on it as evidence.

## Practical Experience

During this lab, I learned how digital forensic investigations are performed and how evidence is collected, examined, analyzed, and reported.

I explored the four phases of the digital forensics process, different types of digital forensics, and the importance of chain of custody and write blockers.

I also learned about disk images, memory images, and commonly used forensic tools such as FTK Imager, Autopsy, DumpIt, and Volatility. Additionally, I studied how to examine PDF metadata using `pdfinfo` and image metadata using `exiftool`.

## SOC Analyst Relevance

Digital forensics is useful for SOC Analysts because it helps investigate security incidents and understand what happened on affected systems.

As a SOC Analyst L1, understanding digital forensics helps me:

- Understand how digital evidence is collected and preserved.
- Recognize the importance of maintaining evidence integrity.
- Understand the chain of custody during investigations.
- Identify useful evidence from Windows systems and storage devices.
- Understand the difference between disk images and memory images.
- Recognize the purpose of tools such as FTK Imager, Autopsy, DumpIt, and Volatility.
- Use metadata and EXIF information as potential clues during investigations.
- Understand how forensic findings can support incident response and root cause analysis.

These concepts are useful when investigating suspicious system activities, malware infections, unauthorized access, and other security incidents.

## Key Takeaways

- Digital forensics focuses on investigating cyber crimes through digital evidence.
- Digital evidence can be collected from computers, mobile phones, hard drives, USB devices, and other sources.
- The four phases of digital forensics are Collection, Examination, Analysis, and Reporting.
- Common types include Computer, Mobile, Network, Database, Cloud, and Email Forensics.
- Chain of custody maintains a documented history of evidence handling.
- Write blockers help prevent modifications to original storage devices.
- Disk images contain non-volatile storage data, while memory images contain volatile RAM data.
- FTK Imager, Autopsy, DumpIt, and Volatility are important digital forensics tools.
- Metadata and EXIF data can provide useful information about digital files.
- `pdfinfo` examines PDF metadata, while `exiftool` examines image metadata.
- Digital evidence must be handled carefully to maintain its integrity and reliability.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** Digital Forensics Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.