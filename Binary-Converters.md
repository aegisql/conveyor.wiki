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
| BigDecimalToBytesConverter | BigDecimal | byte[] |
| BigIntegerToBytesConverter | BigInteger | byte[] |
| BooleanToBytesConverter | Boolean | byte[] |
| ByteToBytesConverter | Byte | byte[] |
| CartToBytesConverter | Cart | byte[] |
| CharToBytesConverter | Char | byte[] |
| ClassToBytesConverter | Class | byte[] |
| DateToBytesConverter | Date | byte[] |
| DoubleToBytesConverter | Double | byte[] |
| EncryptingConverter | byte[] | encrypted byte[] |
| EnumToBytesConverter | Any **enum** type | byte[] |
| FloatToBytesConverter | Float | byte[] |
| IntegerToBytesConverter | Integer | byte[] |
| LongToBytesConverter | Long | byte[] |
| NullConverter | null value of any type | null |
| ObjectToJsonBytesConverter | Any **Jackson** acceptable object | byte[] |
| ObjectToJsonStringConverter | Any **Jackson** acceptable object | String |
| SerializableToBytesConverter | Any Serializable object | byte[] |
| ShortToBytesConverter | Short | byte[] |
| StringToBytesConverter | String | byte[] |
| UuidToBytesConverter | UUID | byte[] |
| SqlDateToBytesConverter | java.sql.Date | byte[] |
| SqlTimeToBytesConverter | java.sql.Datetime | byte[] |
| SqlTimestampToBytesConverter | java.sql.Timestamp | byte[] |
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
