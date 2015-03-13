The mARC Server is accessible through a _[socket](http://docs.oracle.com/javase/tutorial/networking/sockets/definition.html)_. We can communicate with him by opening a socket connection, writing to it and reading from it.  
  
The communications on this socket are encoded in a proprietary _protocol_. Every message written to the socket should be in the protocol and every message read from the socket will also be in the same protocol. Learning to read and write (serialize and deserialize) this protocol is not very interesting, that's why we use a _connector_ library to handle the socket connection, read/writes and translating to and from the protocol.  
  
Once our socket is connected, we can start a new _session_ with the mARC Server. The mARC Server can open multiple concurrent sessions and each session will be sandboxed from the others (i.e. the state of one session will not impact the state of other sessions). However, all sessions share the same _knowledge_. This means that if one sessions makes the mARC learn something new, the global knowledge is impacted, and requests from the other sessions will be impacted as well.  
  
**Let's try to connect to a mARC Server using our java connector.**  
  
Start by cloning the ["mARC First Steps" git repository](https://github.com/marvinbotSAS/mARC-First-Steps), containing a sample Netbeans project.  
```
git clone https://github.com/marvinbotSAS/mARC-First-Steps
```
  
The mARC connector that handles the connections and protocol is located in `src/mARC` and `src/marcfirststeps` contains several simple examples of scripts.  
  
Open `src/marcfirststeps/HelloWorld.java` and replace the ip and port (`127.0.0.1` and `1254` in the example) by your mARC Server ip and port.  
Launch the script and you should see `Connection was successfull.` as well as a list of server properties. Congratulations, your first encounter with mARC.  

**Next step : [indexing documents](https://github.com/marvinbotSAS/mARC-Server/wiki/2---Indexing-documents)**