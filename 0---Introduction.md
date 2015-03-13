### What is the mARC Server ?

If the mARC Server had a human job, it would be a librarian. mARC reads text, tries to make sense out of it, enriches his knowledge with it and finally reacts to it. You can ask him questions in natural language. It will answer, unfortunately not in natural language yet, but in a way that can be used in broader applications (machine language). Furthermore, he will learn from the questions you ask him.

### What can I use it for ?

The first use we can think of is document indexation.  
**Indexing phase : index a document**  
1. Give the mARC a document to read  
2. mARC returns a description of the document based on his current knowledge.  
3. We store this description in a database (index) with a link to the document.  
  
**Query phase : looking for a document**   
1. Give the mARC our request (a sentence for instance) to read.  
2. mARC returns a description of our request (in the same form as the description of the document).  
3. We look in the database for documents that have a description similar to the description of our request (just like a regular index lookup) and retrieve a list of documents that are relevant to our request.  

**Next step: have a look at [how we can communicate with a mARC Server](https://github.com/marvinbotSAS/mARC-Server/wiki/1---Communicating-with-mARC) to try this for real.**