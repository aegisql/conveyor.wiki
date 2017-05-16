# Consumers
Conveyor Framework provides two extensions to standard Java8 [Consumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html) functional interface
[ResultConsumer](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/consumers/result/ResultConsumer.java) and [ScrapConsumer](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/consumers/scrap/ScrapConsumer.java)

The com.aegisql.conveyor.consumers package also contains number of nonblocking consumers that can be used as is, as an example, or as a part of customized solutions. Here is a list of available consumers:

*[IgnoreResult](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/consumers/result/IgnoreResult.java)/[IgnoreScrap](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/consumers/scrap/IgnoreScrap.java)