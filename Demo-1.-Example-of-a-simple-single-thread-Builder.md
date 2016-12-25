# Demo 1. Example of a simple single thread Builder
[Demo code](https://github.com/aegisql/conveyor/tree/master/src/test/java/com/aegisql/conveyor/demo/simple_builder)
## Goal:
Demonstrate a simple single thread Builder implementation.
### Product class:
Person
### Builder class
PersonBuilder
### Demo code
```java
SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd");
PersonBuilder builder   = new PersonBuilder();
// << Builder is created, but it is empty. 
//    Needs three pieces of data to build the person
//    Adding building parts in the same thread
builder.setFirstName("John");
builder.setLastName("Silver");
builder.setDateOfBirth( format.parse("1695-11-10") );
// << Ok, here we know that we ready to build the Person
Person person = builder.get();		
System.out.println( person );
```
### Output
```
Person [firstName=John, lastName=Silver, dateOfBirth=Thu Nov 10 00:00:00 EST 1695]
```