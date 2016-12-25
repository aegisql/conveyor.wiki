# Demo 2. Example of a simple multi thread Builder
[Demo Code](https://github.com/aegisql/conveyor/tree/master/src/test/java/com/aegisql/conveyor/demo/simple_builder_asynch)
## Goal
Take [Demo 1](https://github.com/aegisql/conveyor/wiki/Demo-1.-Example-of-a-simple-single-thread-Builder) example and place it into a mini-thread environment.
### Product class
### Builder class
### Demo code
### Output
```
0       Person [firstName=null, lastName=null, dateOfBirth=null]
10      Person [firstName=John, lastName=null, dateOfBirth=null]
100     Person [firstName=John, lastName=Silver, dateOfBirth=null]
1000    Person [firstName=John, lastName=Silver, dateOfBirth=Thu Nov 10 00:00:00 EST 1695]
```