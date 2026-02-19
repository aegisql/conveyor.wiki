# Build and Test Instructions

## Prerequisites

* Java 21+
* Maven 3.9+

## Build all modules

```bash
mvn clean install
```

## Compile only

```bash
mvn -DskipTests compile
```

## Run tests by module

```bash
mvn -pl conveyor-core test
mvn -pl conveyor-parallel test
mvn -pl conveyor-configurator test
mvn -pl conveyor-service test
```

## Rule for conveyor-core changes

When anything in `conveyor-core` changes, run full `conveyor-core` tests before commit:

```bash
mvn -pl conveyor-core -am test
```

## Conveyor service local run

```bash
mvn -pl conveyor-service -Dspring-boot.run.profiles=demo spring-boot:run
```

## Release flow (1.7.2 line)

```bash
mvn release:clean
mvn release:prepare
mvn release:perform
```

If prepare fails:

```bash
mvn release:rollback
```

Release portal:

* [Sonatype Central](https://central.sonatype.com)
