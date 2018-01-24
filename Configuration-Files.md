# Configuration Files
Configurator supports files in .properties and YAML formats.
## .properties format
Configurator is compatible with Java's [Properties](https://docs.oracle.com/javase/8/docs/api/java/util/Properties.html) format with some extensions.
* Preserving order of lines in the properties file
* Same property can be declared more than once and it will be applied each time. Depending on the property nature, it will either override all previous values, or it's value will be added to the pull of similar objects. Example of such behavior can be the accceptedLabels. Each label can be defined by its own line, but, resulting conveyor will be created with all of them.  
## YAML format
## List of supported properties
```bash
#List of supported properties
```