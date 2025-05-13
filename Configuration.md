# Minimal Database Connection Setup Guide
This guide demonstrates how to set up the minimal structure for connecting to different databases (MongoDB, MySQL, PostgreSQL, SQLite, SQL Server, and Oracle) using the DBConnectionManager class. The setup involves configuring the connection manager, building the query handler, and retrieving entries from the database.

## MongoDB Setup
* Configure the MongoDB connection using the connection manager.
* Query the books collection within the library database.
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
        .target("books")
        .use("library")
        .build();

  List<Map<String, Object>> rows1 = handler.withConnector(connector).withEventManager(eventManager).getEntries();

  for (Map<String, Object> row : rows1) {
     System.out.println(row);
  }


```