### Implement persistence for builders and building parts
* File system persistence
* DB persistence
* Queue persistence (RabbitMQ, KAFKA, etc) - use manual acknowledge, ack() when job is done.

### Set limit on number of waiting elements
Make call of add and offer blocking after reaching some capacity limit
[SynchronousQueue](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/SynchronousQueue.html) like interface but with non zero capacity?

### Lambda architecture
<FS> - field separator
<RS> - record separator
timestamp<FS>key<FS>label<FS>value<RS>...

Can replay any number of times in any order of records.
Several files can be opened in parallel.


