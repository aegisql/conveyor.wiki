# Configuration Files
Configurator supports files in .properties and YAML formats.
## .properties format
Configurator is compatible with Java's [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html) format with some extensions.
* Preserving order of lines in the properties file
* All properties that do not start with **conveyor.** are ignored. 
* Same property can be declared more than once and it will be applied each time. Depending on the property nature, it will either override all previous values, or it's value will be added to the pull of similar objects. Example of such behavior can be the accceptedLabels. Each label can be defined by its own line, but, resulting conveyor will be created with all of them.
### Format of the key.
Property key is a dot separated string with two or mode fields.

conveyor.[name_part_1.][name_part_2.][...]field_name

First field is always a upper or lower case word "conveyor". This default can be changed by re-assigning value of the constant
```java
ConveyorConfiguration.PROPERTY_PREFIX
```
Last field is always a name of the conveyor property we want to set.

All other fields are considered as a name of conveyor we create, and they are optional.

So, minimal number of key parts is two. If key has only two parts, those properties are considered as defaults, and will be applied to all conveyors.

All fields between the firs and the last will be combined in one, and assigned to a conveyor as its name.

### Initializing conveyors
  
## YAML format
## List of supported properties
```properties
#List of supported properties
```