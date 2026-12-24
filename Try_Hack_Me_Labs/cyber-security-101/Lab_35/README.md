# TryHackMe – SQLMap: The Basics

## Lab Completion Proof

![Room Completion Screenshot](screenshot/room-completed.png)

*Screenshot showing successful completion of the TryHackMe room.*

## Overview

In this lab, I learned about databases, SQL Injection, and how attackers can exploit insecure SQL queries through user input. I also learned how to use SQLMap, an automated tool that helps identify and exploit SQL Injection vulnerabilities.

The lab helped me understand different SQL Injection techniques, common SQLMap options, and how these attacks can affect web applications and databases.

## What I Learned

### 1. Introduction to SQL Injection

- A **database** stores information in an organized format.
- Websites use databases to store and retrieve user and application information.
- A **DBMS (Database Management System)** is software used to manage databases.
- Examples of DBMS include:
  - MySQL
  - PostgreSQL
  - SQLite
  - Microsoft SQL Server
- **SQL (Structured Query Language)** is used to communicate with relational databases.
- Websites use SQL queries to perform operations such as retrieving, inserting, updating, and deleting data.

**What is SQL Injection?**

SQL Injection is a web application vulnerability that occurs when user input is handled insecurely and allows an attacker to manipulate the structure or logic of an SQL query.

It may allow attackers to bypass login systems, access unauthorized information, or modify database records.

### 2. Understanding SQL Injection

- Websites commonly use SQL queries to verify usernames and passwords on login pages.
- SQL Injection occurs when user input changes the original SQL query instead of being treated as normal data.
- The `AND` and `OR` operators are important when understanding how SQL conditions are evaluated.
- `1=1` is an example of a condition that is always true.
- SQL comments can be used to ignore the remaining part of a query.
- If an application is vulnerable, attackers may exploit SQL Injection to bypass authentication or access unauthorized database information.

**Example of a vulnerable SQL query:**

```sql
SELECT * FROM users
WHERE username = 'admin' AND password = 'password';
```

If an application directly adds user input to this query without proper protection, an attacker may be able to change its logic.

**Prevention:**

- Use parameterized queries or prepared statements.
- Validate user input.
- Avoid building SQL queries through direct string concatenation.
- Apply appropriate database permissions.

Parameterized queries are one of the most important defences because they keep user input separate from the SQL query structure.

### 3. SQLMap – Automated SQL Injection

**What is SQLMap?**

SQLMap is an open-source automated tool used to detect and exploit SQL Injection vulnerabilities in web applications.

It helps security testers identify vulnerable input parameters and retrieve database information during authorized security testing.

**Important SQLMap Commands and Options**

| Command / Option | Purpose |
|---|---|
| `sqlmap --help` | Displays available commands and options. |
| `sqlmap --wizard` | Provides an interactive interface for beginners. |
| `-u` | Specifies a target URL for GET-based testing. |
| `--cookie` | Includes session cookies in HTTP requests. |
| `--dbs` | Retrieves available database names. |
| `-D` | Specifies a particular database. |
| `--tables` | Retrieves table names from the selected database. |
| `-T` | Specifies a particular table. |
| `--dump` | Retrieves records from the selected table. |
| `-r` | Loads a saved HTTP request for testing, including POST requests. |

**Example command structure:**

```bash
sqlmap -u "http://target.com/page.php?id=1" --dbs
```

This command tests the supplied URL for SQL Injection and attempts to retrieve database names if a vulnerability is identified.

To explore a particular database:

```bash
sqlmap -u "http://target.com/page.php?id=1" -D database_name --tables
```

To retrieve records from a selected table:

```bash
sqlmap -u "http://target.com/page.php?id=1" -D database_name -T users --dump
```

For testing with a saved HTTP request:

```bash
sqlmap -r request.txt
```

These commands are for authorized lab testing only. The actual results depend on whether the target is vulnerable and what access is available.

### 4. Types of SQL Injection Detected by SQLMap

SQLMap can identify different types of SQL Injection techniques.

**Boolean-Based Blind SQL Injection**
- The application responds differently depending on whether an SQL condition is true or false.
- Attackers use these differences to infer information from the database.

**Error-Based SQL Injection**
- The application reveals database error messages.
- These errors may expose information about the database structure or query execution.

**Time-Based Blind SQL Injection**
- The attacker uses database response delays to determine whether a condition is true or false.
- It is useful when the application does not display database errors or query results.

**UNION-Based SQL Injection**
- Uses the SQL `UNION` operator to combine results from the original query with results from another query.
- It may allow unauthorized database information to appear in the application's response.

## Practical Experience

During this lab, I learned how SQL Injection works and how SQLMap can automate the testing process.

I explored SQLMap's interactive wizard, target URL testing, session cookie handling, database and table enumeration, and data retrieval options.

I also learned about different SQL Injection techniques, including Boolean-Based Blind, Error-Based, Time-Based Blind, and UNION-Based SQL Injection.

## SOC Analyst Relevance

Understanding SQL Injection is useful for a SOC Analyst because web applications and databases are common targets for attackers.

A SOC Analyst should be able to:

- Recognize suspicious requests containing SQL Injection patterns.
- Identify repeated automated requests against web application parameters.
- Monitor unusual database queries and unauthorized data access.
- Investigate suspicious activity involving login pages and database operations.
- Look for signs of database enumeration or possible data extraction.
- Understand how parameterized queries and input validation help prevent SQL Injection.

**Important:** Automated SQL Injection scanning may generate repeated requests with unusual SQL keywords, operators, and payload patterns. These activities should be investigated to determine whether they are authorized security testing or malicious attempts.

## Key Takeaways

- Databases store and organize information used by websites and applications.
- SQL is used to communicate with relational databases.
- SQL Injection happens when insecurely handled user input changes SQL query logic.
- SQL Injection can lead to authentication bypass and unauthorized database access.
- Parameterized queries are an important defence against SQL Injection.
- SQLMap automates the detection and exploitation of SQL Injection vulnerabilities.
- SQLMap can enumerate databases, tables, and records.
- Understanding SQL Injection helps SOC Analysts recognize suspicious web requests and database activity.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** SQLMap: The Basics
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.