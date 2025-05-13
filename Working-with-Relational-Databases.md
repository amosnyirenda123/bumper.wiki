# Working with Relational Databases

This page explains how to perform basic CRUD operations on a books table using the shared database interface. The operations are demonstrated on common relational databases such as MySQL, PostgreSQL, SQLite, Oracle, and SQL Server.

## Table Schema
Make sure the following table exists in your relational database:
**NB: Adapt this code to match the relational database you are using.**

_For databases like PostgreSQL or SQLite, adjust AUTO_INCREMENT to SERIAL or AUTOINCREMENT respectively._
```sql
CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    year INT
);

```

## Setup the Connection

```java
DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("jdbc:mysql://localhost:3306/your_database") // Adapt for your RDBMS
        .withUsername("your_username")
        .withPassword("your_password")
        .withDb(DBType.MYSQL) // Change to POSTGRESQL, SQLITE, ORACLE, or SQLSERVER
        .buildConnection();

DBConnector connector = connectionManager.getConnector();
EventManager eventManager = connectionManager.getEventManager();

DBQueryBuilder builder = connectionManager.getQueryBuilder();
DBQueryHandler handler = builder
        .target("books")
        .use("your_database") // Optional depending on setup
        .buildHandler()
        .withConnector(connector)
        .withEventManager(eventManager);

```

## Insert a Book

```java
Map<String, Object> book = new HashMap<>();
book.put("title", "Clean Code");
book.put("author", "Robert C. Martin");
book.put("year", 2008);

boolean inserted = handler.insert(book);

System.out.println(inserted ? "Inserted" : "Not inserted");

```

## Update a Book

```java
Map<String, Object> updates = new HashMap<>();
updates.put("year", 2025);
updates.put("author", "Amos Nyirenda");

boolean updated = handler.update("id", 1 , updates); // 1 is the ID of the book

System.out.println(updated ? "Updated" : "Not Updated");

```

## Delete a Book

```java
boolean deleted = handler.delete("id", 1);
System.out.println(updated ? "Deleted" : "Not Deleted");
```

## Get All Books

```java
List<Map<String, Object>> books = handler.getEntries();

for (Map<String, Object> book : books) {
    System.out.println(book);
}
```
## Get Specific Field Values

```java
List<String> authors = handler.getField("author");
System.out.println("Authors: " + authors);
```
## Get Field Names
```java
List<String> fieldNames = handler.getFieldNames();
System.out.println("Available fields: " + fieldNames);

```

## Notes
* The id column must be present for update and delete operations.
* All query execution passes through an event manager for handling success or failure events.
* The use("database_name") method is optional.




