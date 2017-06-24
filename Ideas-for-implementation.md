# Implement persistence for builders and building parts

## Normal Scenario
* Every message must be persisted before adding to the input queue. This must be a synchronous operation. Each cart gets a unique TimeUUID identifier, that becomes a storage primary key. Secondary index is the K key.
* Expiration time in the storage can be longer, than expiration time of the builder or message. This will allow to free memory when gap between some of the messages is too long
* Before applying the value to the build, event must be written to the log. (K,L,T,Event)
* If build does not exist, it is, as usually, created by the conveyor, and then, conveyor go's to the storage and asks if there any stored carts (K,L,V,T) for the key. It should be fast, if K index has nothing. (use Bloom filters to speed up lookup? May be a simple hash set will also work.)
* When product is created, it is written to the product storage, then, al messages are deleted. We do not need then any more. Both operations are synchronous. Though, cleaning messages might be not.
* Only then we call the ResultConsumer
* If auto acknowledge is enabled, purge result from the storage. Otherwise - wait a=until acknowledge is called explicitly

## Lazy recovery
Conveyor starts recovery when it receives any message for the K key, which has non-expired records in the message log.

## Recovery for ready products
There is a chance for conveyor crash when executing the ResultConsumer chain. In this case, it can be re-xecuted with products stored in the Product storage. Conveyor has not necessarily being involved in the provess, since the ResultConsumer is an external algorithm, anyway.

## Acknowledge process
* Auto-acknowledge should be enables when the ResultConsumer execution is complete. Product then automatically deleted from the product DB
* Ack method for a key or range of keys, or list of keys.

## Possible implementations
* File system persistence
* DB persistence
* Queue persistence (RabbitMQ, KAFKA, etc) - use manual acknowledge, ack() when job is done.

## Storage fileds
### Message log
* TUUID - PK
* K - INDEX
* L
* V
* Expiration Timestamp
* Record Expiration Timestamp
* Creation Timestamp

### Events log
* TUUID - PK
* K - INDEX
* L
* Event
* Record Expiration Timestamp
* Creation Timestamp

### Product storage
* K - PK
* L
* Product
* Expiration Timestamp
* Record Expiration Timestamp
* Creation Timestamp

# Set limit on number of waiting elements
Make call of add and offer blocking after reaching some capacity limit
[SynchronousQueue](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/SynchronousQueue.html) like interface but with non zero capacity?

### Lambda architecture
&lt;FS&gt; - field separator

&lt;RS&gt; - record separator

timestamp&lt;FS&gt;key&lt;FS&gt;label&lt;FS&gt;value&lt;RS&gt;

...


Can replay any number of times in any order of records.
Several files can be opened in parallel.

