In order to simplify the indexation process, the mARC Server has a built in database which we are going to use to store the indexes and execute queries. You could naturally use your own database for this purpose and we will see later how to do such a thing.  

We call the database table containing the documents to index a **Master table**. This table will contain arbitrary columns (the document title and contents for instance) as well as a column that will contain the document index.  

