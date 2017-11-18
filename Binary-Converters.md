# Binary Converters
## ObjectConverter
[ObjectConverter](https://github.com/aegisql/conveyor/blob/master/conveyor-persistence/conveyor-persistence-core/src/main/java/com/aegisql/conveyor/persistence/core/ObjectConverter.java) is a simple interface for bi-directional object conversions
```java
public interface ObjectConverter <O,P> {
	P toPersistence(O obj);
	O fromPersistence(P p);
	String conversionHint();
}
```
| **Class Name** | **From type** | **To Type** |
| --- | --- | --- |