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
		return obj.toString();
	}
	@Override
	public Integer fromPersistence(String p) {
		return valueOf(p);
	}
	@Override
	public String conversionHint() {
		return "Integer:String";
	}
}
```
I believe, the idea is clear.

In the conveyor-persistence-core module we provide converters for most of common Java classes, arrays, collections and maps.
### Scalar Types
| **Converter Class Name** | **From type** | **To Type** |
| --- | --- | --- |
| BigDecimalToBytesConverter |  | byte[] |
| BigIntegerToBytesConverter |  | byte[] |
| BooleanToBytesConverter |  | byte[] |
| ByteToBytesConverter |  | byte[] |
| CartToBytesConverter |  | byte[] |
| CharToBytesConverter |  | byte[] |
| ClassToBytesConverter |  | byte[] |
| DateToBytesConverter |  | byte[] |
| DoubleToBytesConverter |  | byte[] |
| EncryptingConverter |  | byte[] |
| EnumToBytesConverter |  | byte[] |
| FloatToBytesConverter |  | byte[] |
| IntegerToBytesConverter |  | byte[] |
| LongToBytesConverter |  | byte[] |
| NullConverter |  | null |
| ObjectToByteArrayConverter |  | byte[] |
| ObjectToJsonBytesConverter |  | byte[] |
| ObjectToJsonStringConverter |  | byte[] |
| SerializableToBytesConverter |  | byte[] |
| ShortToBytesConverter |  | byte[] |
| StringToBytesConverter |  | byte[] |
| UuidToBytesConverter |  | byte[] |
| SqlDateToBytesConverter |  | byte[] |
| SqlTimeToBytesConverter |  | byte[] |
| SqlTimestampToBytesConverter |  | byte[] |
### Arrays

| **Converter Class Name** | **From type** | **To Type** |
| --- | --- | --- |
| BigDecimalsToBytesConverter |  | byte[] |
| BigIntegersToBytesConverter |  | byte[] |
| BoolPrimToBytesConverter |  | byte[] |
| BooleansToBytesConverter |  | byte[] |
| BytesPrimToBytesConverter |  | byte[] |
| BytesToBytesConverter |  | byte[] |
| CharPrimToBytesConverter |  | byte[] |
| CharactersToBytesConverter |  | byte[] |
| ClassesToBytesConverter |  | byte[] |
| DatesToBytesConverter |  | byte[] |
| DoublePrimToBytesConverter |  | byte[] |
| DoublesToBytesConverter |  | byte[] |
| FloatPrimToBytesConverter |  | byte[] |
| FloatsToBytesConverter |  | byte[] |
| IntPrimToBytesConverter |  | byte[] |
| IntegersToBytesConverter |  | byte[] |
| LongPrimToBytesConverter |  | byte[] |
| LongsToBytesConverter |  | byte[] |
| ObjectArrayToByteArrayConverter |  | byte[] |
| ShortPrimToBytesConverter |  | byte[] |
| ShortsToBytesConverter |  | byte[] |
| StringsToBytesConverter |  | byte[] |
| UuidsToBytesConverter |  | byte[] |
| SqlDatesToBytesConverter |  | byte[] |
| SqlTimesToBytesConverter |  | byte[] |
| SqlTimestampsToBytesConverter |  | byte[] |

### Collections
| **Converter Class Name** | **From type** | **To Type** |
| --- | --- | --- |
| CollectionToByteArrayConverter |  | byte[] |
| MapToByteArrayConverter |  | byte[] |

### ConverterAdviser

