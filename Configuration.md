# Minimal Database Connection Setup Guide
This guide demonstrates how to set up the minimal structure for connecting to different databases (MongoDB, MySQL, PostgreSQL, SQLite, SQL Server, and Oracle) using the DBConnectionManager class. The setup involves configuring the connection manager, building the query handler, and retrieving entries from the database.

## MongoDB Setup
* Configure the database connection using the connection manager.
* Query the desired collection within the specified database.
* Display the results.

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("your_connection_url")
        .withDb(DBType.MONGO_DB)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("collection_name")
        .use("database_name")
        .buildHandler()
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```

## MySQL Setup
* Configure the database connection using the connection manager.
* Query the desired table within the specified database.
* Display the results.

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("your_connection_url")
        .withUsername("your_username")
        .withPassword("your_password")
        .withDb(DBType.MYSQL)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("mysql_query")
        .buildHandler();
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```

## PostgreSQL Setup
* Configure the database connection using the connection manager.
* Query the desired table within the specified database.
* Display the results.

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("your_connection_url")
        .withUsername("your_username")
        .withPassword("your_password")
        .withDb(DBType.POSTGRESQL)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("postgresql_query")
        .buildHandler();
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```

## SQLite Setup
For SQLite, the setup is similar, but with a file-based database.

Example SQLite Setup:

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("jdbc:sqlite:/path/to/your/database.db")
        .withDb(DBType.SQLITE)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("sqlite_query")
        .buildHandler();
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```

## SQL Server Setup
* Configure the database connection using the connection manager.
* Query the desired table within the specified database.
* Display the results.

Example SQL Server Setup:

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("your_connection_url")
        .withUsername("your_username")
        .withPassword("your_password")
        .withDb(DBType.SQLSERVER)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("sqlserver_query")
        .buildHandler();
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```


## Oracle Setup

* Configure the database connection using the connection manager.
* Query the desired table within the specified database.
* Display the results.

```java
   DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
        .withUrl("your_connection_url")
        .withUsername("your_username")
        .withPassword("your_password")
        .withDb(DBType.ORACLE)
        .buildConnection();

   DBConnector connector = connectionManager.getConnector();
   EventManager eventManager = connectionManager.getEventManager();

   DBQueryBuilder builder = connectionManager.getQueryBuilder();
   DBQueryHandler handler = builder
        .target("oraclesql_query")
        .buildHandler();
        .withConnector(connector)
        .withEventManager(eventManager);

  List<Map<String, Object>> rows1 = handler.getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```



Summary
In each setup, you:

* Configure the database connection using DBConnectionManager.
* Build a query handler with the DBQueryBuilder.
* Retrieve and display the entries using DBQueryHandler.

Make sure to replace the placeholders for your database connection details (like username, password, and database URL) with your actual database credentials. Each database type (MongoDB, MySQL, PostgreSQL, SQLite, SQL Server, Oracle) follows a similar structure, but with specific configurations related to that database.

Let me know if you need any further details or modifications!