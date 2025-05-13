# Working with Relational Databases

This page explains how to perform basic CRUD operations on a books table using the shared database interface. The operations are demonstrated on common relational databases such as MySQL, PostgreSQL, SQLite, Oracle, and SQL Server.

## Table Schema
Make sure the following table exists in your relational database:
**NB: Adapt this code to match the relational database you are using**
```sql
CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    year INT
);

```

