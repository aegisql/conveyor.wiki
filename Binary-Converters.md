# Binary Converters
## ObjectConverter
[ObjectConverter](https://github.com/aegisql/conveyor/blob/master/conveyor-persistence/conveyor-persistence-core/src/main/java/com/aegisql/conveyor/persistence/core/ObjectConverter.java) is a simple interface for bi-directional object conversions. Talking specifically about conveyor persistence needs, it is intended to support conversion of data into a storable formats, such as strings and byte arrays, and back.
```java
public interface ObjectConverter <O,P> {
	P toPersistence(O obj);
	O fromPersistence(P p);
	String conversionHint();
}
```
Simple Example
```java
public class IntegerToStringConverter implements ObjectConverter<Integer,String> {
	@Override
	public String toPersistence(Integer obj) {
		if(obj==null) {
			return null;
		}
		return obj.toString();
	}
	@Override
	public Integer fromPersistence(String p) {
		if(p == null) {
			return null;
		}
		return valueOf(p);
	}
	@Override
	public String conversionHint() {
		return "Integer:String";
	}


}
```

In the conveyor-persistence-core module we provide converters for most of common Java classes, arrays, collections and maps.

| **Class Name** | **From type** | **To Type** |
| --- | --- | --- |