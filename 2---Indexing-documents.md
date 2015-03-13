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

If we wanted to keep a link with an external database, we could add an `document_id` column for instance.
```java
String structure = "title CHAR 254, text STRING, document_id CHAR 30";
```

Edit and launch `CreateAMasterTable.java` to create a master table on your mARC Server.  

### Inserting documents in the table

Now that we have a master table, we can insert documents and tell the mARC to read them, update his knowledge and store a description of the document.  
  
Open `InsertLearnAndIndex.java` to have a look at the process. This is where you want to start hooking up your database and pushing your documents to the marc.


**Next step : [Querying](https://github.com/marvinbotSAS/mARC-Server/wiki/3---Querying)**