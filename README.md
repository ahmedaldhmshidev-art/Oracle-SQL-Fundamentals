# Oracle SQL Fundamentals

A practical learning reference documenting fundamental Oracle SQL concepts and database operations through SQL commands, explanations, and real execution screenshots.

This repository contains a collection of practical notes and examples demonstrating the use of Oracle SQL for creating database tables, inserting and retrieving data, filtering records, performing calculations, grouping results, and working with built-in SQL functions.

The purpose of this documentation is to demonstrate foundational knowledge and practical understanding of relational databases and SQL queries.

## Topics Covered

### 1. Database Tables
- Creating tables using `CREATE TABLE`.
- Defining columns and data types.
- Inspecting table structures using `DESC`.

### 2. Data Manipulation
- Inserting records using `INSERT INTO`.
- Inserting values into all columns or specific columns.
- Understanding values and data types.

### 3. Data Retrieval
- Retrieving records using `SELECT`.
- Selecting specific columns.
- Using column aliases.
- Combining columns and text using `CONCAT` and `||`.

### 4. Filtering and Conditions
- Filtering records using `WHERE`.
- Using substitution variables to accept user input.
- Applying conditions with `LIKE`, `BETWEEN`, `IN`, and `IS NULL`.
- Using wildcard characters `%` and `_`.

### 5. Aggregate Functions
- `COUNT()` – Counting records.
- `SUM()` – Calculating totals.
- `AVG()` – Calculating averages.
- `MAX()` – Finding maximum values.
- `MIN()` – Finding minimum values.

### 6. Grouping and Sorting
- Grouping records using `GROUP BY`.
- Filtering grouped results using `HAVING`.
- Sorting query results using `ORDER BY`.
- Understanding ascending and descending order.

### 7. SQL String Functions
- `LOWER()` – Converting text to lowercase.
- `UPPER()` – Converting text to uppercase.
- `INITCAP()` – Capitalizing the first letter of words.
- `CONCAT()` – Combining strings.
- `SUBSTR()` – Extracting part of a string.
- `LENGTH()` – Finding string length.
- `INSTR()` – Finding the position of a character.
- `LPAD()` and `RPAD()` – Padding strings.
- `TRIM()` – Removing specified characters from strings.

### 8. Arithmetic Operations
- Performing calculations directly in SQL queries.
- Applying arithmetic expressions to numeric columns.
- Calculating values such as salary increases.

## Practical Examples

The documentation uses two tables for practical demonstrations:

- **PEOPLE:** A sample table created to practice table creation, inserting records, and retrieving data.
- **EMPLOYEES:** An existing Oracle HR sample table used to practice aggregate functions, grouping, filtering, sorting, and string operations.

Each topic includes SQL statements, explanations of how commands work, and screenshots showing execution results.

## Repository Structure

```text
Oracle-SQL-Fundamentals/
│
├── README.md
│
└── Documentation/
    └── Oracle-SQL-Notes.pdf
```

## Learning Objectives

Through this practical reference, the following foundational skills are demonstrated:

- Understanding relational database tables and their structures.
- Writing basic Oracle SQL statements.
- Inserting and retrieving database records.
- Filtering and organizing query results.
- Applying aggregate functions and grouping data.
- Performing calculations using SQL expressions.
- Manipulating and formatting text using built-in functions.
- Understanding how SQL commands are executed and how their results are displayed.

## Documentation

The complete reference is available in PDF format, containing the original explanations, SQL examples, and execution screenshots.

**[View Oracle SQL Notes](Documentation/Oracle-SQL-Notes.pdf)**

## Note

This document represents a collection of foundational Oracle SQL learning notes and practical exercises. It is intended as a learning reference and a record of acquired knowledge, rather than a comprehensive Oracle Database guide.