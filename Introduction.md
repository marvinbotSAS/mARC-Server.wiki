## What is the mARC Server ?

If the mARC Server had a human job, it would be a librarian. mARC reads text, tries to make sense out of it, enriches his knowledge with it and finally reacts to it. You can ask him questions in natural language. It will answer, unfortunately not in natural language yet, but in a way that can be used in broader applications (machine language). Furthermore, he will learn from the questions you ask him.

The first use-case we can think of is document indexation. Give the mARC a document to read, he will return a description of the document based on his current knowledge. We can then store this description in a database (as an index). Later on, when we are looking for a document, we have mARC read our request (a sentence for instance), he will return a description of our request in the same form as the description of the document, as seen previously. To retrieve a list of documents that are relevant to our request, we simply look in the database for documents that have a description similar to the description of our request (just like a regular index lookup).



