# Working with MongoDB
This guide demonstrates how to perform basic MongoDB operations using the unified database interface. The examples use a simple books collection with the following document structure:

```json
{
  "id": "1",
  "author": "George Orwell",
  "title": "1984"
}

```

## Setup
Before using any method, ensure your database connection is correctly configured:
```java
DBConnectionManager connectionManager = new DBConnectionManager.ConnectionBuilder()
    .withUrl("mongodb+srv://your-connection-string") // Replace with your actual MongoDB URL
    .withDb(DBType.MONGO_DB)
    .buildConnection();

DBConnector connector = connectionManager.getConnector();
EventManager eventManager = connectionManager.getEventManager();
DBQueryBuilder builder = connectionManager.getQueryBuilder();
DBQueryHandler handler = builder
    .target("books")       // Collection name
    .use("library")        // Database name
    .buildHandler()
    .withConnector(connector)
    .withEventManager(eventManager);
```

## Insert Books 
### Method 1
```java
Document book1 = new Document("author", "George Orwell").append("title", "1984");
Document book2 = new Document("author", "J.K. Rowling").append("title", "Harry Potter");
boolean inserted = handler.insert(book1, book2);
```

### Method 2

```java
Map<String, Object> book1 = Map.of(
    "author", "J.K. Rowling",
    "title", "Harry Potter and the Sorcerer's Stone"
);

Map<String, Object> book2 = Map.of(
    "author", "J.R.R. Tolkien",
    "title", "The Hobbit"
);

boolean inserted = handler.insert(book1, book2);

```

## Delete a Document

```java
boolean deleted = handler.delete("4857248578274587"); // Deletes the document where _id = "4857248578274587"
```
## Update a Document

```java
Map<String, Object> updatedFields = Map.of(
    "title", "Harry Potter and the Philosopher's Stone"
);

boolean updated = handler.update("3", updatedFields); // Update book with id = "3"

```
## Retrieve Documents

```java
List<Map<String, Object>> entries = handler.getEntries();
for (Map<String, Object> book : entries) {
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

Notes
* The id field is treated as a unique identifier.
* All operations dispatch events via EventManager for logging or UI updates.
* You can mix Map<String, Object> and org.bson.Document in the insert() method.