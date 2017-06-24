### Implement persistence for builders and building parts

## Normal Scenario
* Every message must be persisted before adding to the input queue. This must be a synchronous operation. Each cart gets a unique TimeUUID identifier, that becomes a storage primary key. Secondary index is the K key.
* Expiration time in the storage can be longer, than expiration time of the builder or message. This will allow to free memory when gap between some of the messages is too long
* Before applying the value to the build, event must be written to the log. (K,L,T,Event)
* If build does not exist, it is, as usually, created by the conveyor, and then, conveyor go's to the storage and asks if there any stored carts (K,L,V,T) for the key. 

## Possible implementations
* File system persistence
* DB persistence
* Queue persistence (RabbitMQ, KAFKA, etc) - use manual acknowledge, ack() when job is done.


### Set limit on number of waiting elements
Make call of add and offer blocking after reaching some capacity limit
[SynchronousQueue](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/SynchronousQueue.html) like interface but with non zero capacity?

### Lambda architecture
&lt;FS&gt; - field separator

&lt;RS&gt; - record separator

timestamp&lt;FS&gt;key&lt;FS&gt;label&lt;FS&gt;value&lt;RS&gt;

...


Can replay any number of times in any order of records.
Several files can be opened in parallel.


