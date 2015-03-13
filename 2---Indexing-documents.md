In order to simplify the indexation process, the mARC Server has a built in database which we are going to use to store the indexes and execute queries. You could naturally use your own database for this purpose and we will see later how to do such a thing.  

### Creating a database table to host our documents
We call the database table containing the documents to index a **Master table**. This table will contain arbitrary columns (the document title and contents for instance) as well as a column that will contain the document index.  

Let's create a master table with a `title` field (limited to 254 characters) and a `text` field with will contain a string (up to 2GB). It will be named "myTable" but you can name it whatever you want.

```java
ConnectToAmARCServer.doIt(connector, "127.0.0.1", "1254");
String tableName = "myName";
String structure = "title CHAR 254, text STRING";
CreateAMasterTable.main(connector,tableName,structure);
```

Edit and launch `CreateAMasterTable.java` to create a master table on your mARC Server.  

### Inserting our documents in the table

