# TryHackMe – SQL Fundamentals

## Lab Completion Proof

![Room Completed](screenshot/room-completed.png)

*Screenshot showing successful completion of the SQL Fundamentals room on TryHackMe.*

## Overview

In this room, I learned the basics of databases and SQL (Structured Query Language). I explored how databases store and organise information, how relational and non-relational databases work, and how SQL is used to create databases, manage tables, and perform different operations on stored data.

I also learned about SQL clauses, operators, and functions that help retrieve, filter, sort, and analyse information.

These concepts are useful in cybersecurity because many applications and security tools depend on databases. Understanding SQL also helps in learning about SQL Injection and investigating suspicious database activity.

## What I Learned

### 1. Databases: Introduction

- A database is an organised collection of information.
- Databases are commonly used in websites, applications, and cybersecurity tools.
- They help store, retrieve, manage, and update information.
- Offensive security professionals use database knowledge to understand vulnerabilities such as SQL Injection.
- Defensive security professionals use databases to investigate suspicious activity and protect information.
- SIEM platforms, authentication systems, and threat detection tools rely on organised data.
- Learning database fundamentals is the first step before learning SQL.

### 2. Databases: Introducing Databases

There are two main types of databases:

**Relational Databases (SQL)**

- Store structured information in tables.
- Tables contain rows and columns.
- Examples include MySQL, Oracle Database, and MariaDB.

**Non-Relational Databases (NoSQL)**

- Support flexible data structures.
- Can store information using documents, key-value pairs, and other formats.
- MongoDB is an example.

**Important Database Terms**

| Term | Meaning |
|---|---|
| Table | Stores related information. |
| Column | Represents a particular field or attribute. |
| Row | Represents an individual record. |
| Data Type | Defines what kind of value a column can store. |
| Primary Key | Uniquely identifies each record in a table. |
| Foreign Key | Connects related tables. |

Understanding these concepts is important for working with SQL and investigating database-related security activity.

### 3. Databases: What is SQL?

- DBMS stands for Database Management System.
- A DBMS acts as an interface between users and databases.
- It allows users to create, manage, retrieve, and update stored information.
- MySQL, MongoDB, Oracle Database, and MariaDB are examples of DBMS software.
- SQL stands for Structured Query Language.
- SQL is used to query, define, and manipulate data in relational databases.

**Benefits of SQL:**

- Speed: Helps retrieve and manage information efficiently.
- Readability: SQL queries are written using understandable commands.
- Reliability: Helps manage structured information consistently.
- Flexibility: Supports different operations on stored data.

**Connecting to MySQL through the Terminal**

```bash
mysql -u root -p
```

- `mysql` starts the MySQL command-line client.
- `-u root` specifies the username as root.
- `-p` asks for the password.

In the TryHackMe exercise, the password provided was:

```text
tryhackme
```

After successful login, the following prompt appears:

```sql
mysql>
```

This indicates that we have entered the MySQL command-line environment and can start executing SQL queries.

### 4. Databases: SQL Database and Table Statements

SQL provides different statements to create and manage databases and tables.

**Create a Database**

```sql
CREATE DATABASE company;
```

Creates a new database named `company`.

**Select a Database**

```sql
USE company;
```

Selects the database we want to work with.

**Create a Table**

```sql
CREATE TABLE employees (
    id INT AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    department VARCHAR(100),
    PRIMARY KEY (id)
);
```

Important concepts:

- `CREATE TABLE` creates a new table.
- `INT` stores integer values.
- `AUTO_INCREMENT` automatically generates increasing numeric values.
- `VARCHAR(255)` stores variable-length text up to 255 characters.
- `NOT NULL` prevents a column from containing NULL values.
- `PRIMARY KEY` uniquely identifies each record.

**Display Available Tables**

```sql
SHOW TABLES;
```

Displays the tables available in the selected database.

**View Table Structure**

```sql
DESCRIBE employees;
```

Displays the columns, data types, and other structural details of the table.

**Modify an Existing Table**

```sql
ALTER TABLE employees
ADD email VARCHAR(255);
```

Adds a new `email` column to the existing table.

**Delete a Table**

```sql
DROP TABLE employees;
```

Deletes the table and its stored records.

**Delete a Database**

```sql
DROP DATABASE company;
```

Deletes the complete database.

*Important:* `DROP` permanently removes the specified database or table. It should be used carefully.

### 5. Databases: CRUD Operations

CRUD stands for:

- Create
- Read
- Update
- Delete

These are the four basic operations used to manage records in a database.

**Create – INSERT INTO**

Used to add new records to a table.

```sql
INSERT INTO employees (name, department)
VALUES ('Rahul', 'IT');
```

Adds a new employee record.

**Read – SELECT**

Used to retrieve information from a table.

```sql
SELECT * FROM employees;
```

Retrieves all columns and records.

To retrieve only specific columns:

```sql
SELECT name, department
FROM employees;
```

**Update – UPDATE**

Used to modify existing records.

```sql
UPDATE employees
SET department = 'Security'
WHERE id = 1;
```

Changes the department of the employee whose ID is 1.

**Delete – DELETE FROM**

Used to remove records from a table.

```sql
DELETE FROM employees
WHERE id = 1;
```

Deletes the record whose ID is 1.

**Important Points:**

- `SET` specifies the new value of a column.
- `WHERE` identifies which records should be updated or deleted.
- An `UPDATE` query without a `WHERE` condition can modify every record in the table.
- A `DELETE` query without a `WHERE` condition can remove every record in the table.

Understanding CRUD operations helps us understand how applications interact with databases and how suspicious database changes can be investigated.

### 6. Databases: SQL Clauses

A clause is a part of an SQL statement that controls how data is retrieved or processed.

**DISTINCT**

Returns only unique values and removes duplicates from the query result.

```sql
SELECT DISTINCT department
FROM employees;
```

Displays each department only once.

**GROUP BY**

Groups records that contain matching values.

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

Groups employees by department and counts the employees in each group.

**ORDER BY**

Sorts records in ascending or descending order.

```sql
SELECT * FROM employees
ORDER BY name ASC;
```

Sorts employee names in ascending order.

```sql
SELECT * FROM employees
ORDER BY name DESC;
```

Sorts employee names in descending order.

**HAVING**

Filters grouped results after aggregation.

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```

Displays departments that have more than two employees.

**WHERE vs HAVING**

| WHERE | HAVING |
|---|---|
| Filters individual records. | Filters grouped results. |
| Applied before grouping. | Applied after grouping. |
| Commonly used with SELECT. | Commonly used with GROUP BY. |

### 7. Databases: SQL Operators

SQL operators help filter and compare database records. They are commonly used with the `WHERE` clause.

**Comparison Operators**

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `!=` or `<>` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

Example:

```sql
SELECT * FROM employees
WHERE id > 5;
```

Retrieves employees whose ID is greater than 5.

**Logical Operators**

- `AND`: Requires all conditions to be true.
- `OR`: Requires at least one condition to be true.
- `NOT`: Reverses a condition.

Example using AND:

```sql
SELECT * FROM employees
WHERE department = 'IT'
AND id > 5;
```

Retrieves employees who belong to the IT department and have an ID greater than 5.

**LIKE**

Used to search for patterns within a column.

```sql
SELECT * FROM employees
WHERE name LIKE 'R%';
```

Finds names that start with the letter R.

- `%` represents zero or more characters.
- `_` represents exactly one character.

**BETWEEN**

Checks whether a value falls within a range, including both boundaries.

```sql
SELECT * FROM employees
WHERE id BETWEEN 1 AND 10;
```

Retrieves records with IDs from 1 to 10, including both 1 and 10.

These operators help retrieve specific information instead of displaying all records.

### 8. Databases: SQL Functions

SQL functions help simplify queries and manipulate or analyse data.

**String Functions**

String functions perform operations on text values.

**CONCAT()**

Combines two or more strings into one.

```sql
SELECT CONCAT('Hello', ' ', 'World');
```

Output:

```text
Hello World
```

**GROUP_CONCAT()**

Combines values from multiple rows into a single string.

```sql
SELECT GROUP_CONCAT(name)
FROM employees;
```

Returns employee names together in one result.

**SUBSTRING()**

Extracts a specific part of a string.

```sql
SELECT SUBSTRING('CyberSecurity', 1, 5);
```

Output:

```text
Cyber
```

**LENGTH()**

Returns the length of a string in bytes, including spaces and punctuation.

```sql
SELECT LENGTH('Hello World');
```

Output:

```text
11
```

**Aggregate Functions**

Aggregate functions perform calculations on multiple rows and return a single result.

| Function | Purpose |
|---|---|
| `COUNT()` | Counts records. |
| `SUM()` | Calculates the total of numerical values. |
| `MAX()` | Finds the highest value or latest date. |

Examples:

```sql
SELECT COUNT(*) FROM employees;
```

Counts the total number of records.

```sql
SELECT SUM(salary) FROM employees;
```

Calculates the total salary.

```sql
SELECT MAX(salary) FROM employees;
```

Finds the highest salary.

## Practical Experience

During this room, I practised database fundamentals and SQL queries in the TryHackMe environment.

I learned how to:

- Understand relational and non-relational databases.
- Connect to the MySQL command-line environment.
- Create and select databases.
- Create tables with different columns and data types.
- View and modify table structures.
- Insert, retrieve, update, and delete records.
- Filter and sort records using SQL clauses and operators.
- Use string and aggregate functions to analyse stored information.

## SOC Analyst Relevance

Understanding SQL and databases is useful for a SOC Analyst because many security systems store and process information using databases.

Some important uses include:

- **SIEM Investigation:** Understanding how security events and logs are organised and queried.
- **Authentication Monitoring:** Investigating suspicious user records and authentication-related activity.
- **SQL Injection Detection:** Understanding SQL queries helps identify suspicious input and possible SQL Injection attempts.
- **Database Activity Monitoring:** Identifying unusual data retrieval, modification, or deletion activities.
- **Threat Investigation:** Using structured information to investigate suspicious activities and security incidents.

## Key Takeaways

- A database is an organised collection of information.
- Relational databases store information in tables, while NoSQL databases support flexible data structures.
- SQL stands for Structured Query Language.
- A DBMS helps users interact with and manage databases.
- SQL statements are used to create and manage databases and tables.
- CRUD represents Create, Read, Update, and Delete.
- SQL clauses and operators help filter, group, and sort information.
- SQL functions help manipulate text and analyse data.
- Understanding SQL is important for learning about SQL Injection and investigating database-related security activities.

## Lab Details

- **Platform:** TryHackMe
- **Learning Path:** Cyber Security 101
- **Room:** SQL Fundamentals
- **Status:** Completed

## Disclaimer

These notes document my learning from an authorized TryHackMe lab environment and are intended for educational purposes.