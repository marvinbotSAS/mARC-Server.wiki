Earlier, we learned that mARC reacts to what it reads and returns a sort of description of the document. It's what we stored in the database during the indexation phase. To find documents based on a request, we will send the request to the mARC Server, it will return a description of the request (as it understood it). We will then use this description to query the database (i.e. get all the documents that have a similar description).

Things might seem blurry now but we're getting there. This description is actually a list of words (that we call _shapes_) and each shape in the list is characterized by two numbers: its _activity_ and its _generality_.  
  
The **activity** of a shape is an indication of how strongly this shape has been activated by the request or document. If you go through a forest on a bulldozer, the trees directly on your path would have the highest activity and the trees far away would have an activity of zero. The activity is a number between 1 and 100 (shapes with 0 activity are not included).  
  
The **generality** of a shape is a global indicator of how connected the shape is in the knowledge. It gives you an indication of how exotic the shape seems for the mARC. For instance, if the mARC read a lot of english, a shape like "the" would have a very big generality while a shape like "quixotic" would have a very low generality. The generality is a number that is not capped.  
  
You can imagine how interesting these two indicators can be to discriminate between shapes. Taking shapes with the highest activities allows you to find the important topics. Removing shapes with too high of a generality allows you to remove common words that offer no interest (for instance "the" can have the highest activity of all but also the highest generality, which indicates it's not very interesting).

This list of shapes is also called a **_context_**. We store a representation of a context when we are indexing documents.  
  
Now have a look at `BasicQuerying.java` especially [lines 85 to 90](https://github.com/marvinbotSAS/mARC-First-Steps/blob/master/src/marcfirststeps/BasicQuerying.java#L85-L90).  

```java
// We start by emptying the contexts that exists in the session
connector.SESSION_Clear("contexts");
// We transform our query into a context
connector.SESSION_StringToContext(query,"false");
// ContextToDoc takes the previous context and looks in the database for similar documents
connector.SESSION_ContextToDoc(); // retrieve documents associated with the query
```
  
You then get a list of documents corresponding to your query.  
