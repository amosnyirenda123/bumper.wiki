## Installation

### Maven

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>com.amosnyirenda</groupId>
    <artifactId>bumper</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Gradle
Add this to your build.gradle dependencies block:

```xml
implementation 'com.amosnyirenda:bumper:1.0.0'
```

### UberJar (Manual Installation)
Download the latest bumper.jar file from the Releases page.
Compile and run your application using:

```xml
javac -cp bumper.jar YourApp.java
java -cp bumper.jar:. YourApp
```
Plain Java Project (Without Maven or Gradle)
Place the bumper.jar in your project’s libs/ directory.

Ensure your IDE or command-line setup includes it in the classpath.


## Supported Databases
- MySQL
- PostgreSQL
- SQLite
- Oracle 
- SQL Server 
- MongoDB 
- Redis 