# Welcome to the Reactive Builder project page.
### _Draft_

## What is Builder?
[Builder Pattern](https://en.wikipedia.org/wiki/Builder_pattern) is a popular object creation software design pattern. You can find more details on the Wikipedia with code examples, diagrams and use cases.

Schema below shows a typical time line for the builder pattern in a single thread app.
<img src=https://github.com/aegisql/conveyor/blob/master/doc/img/builder1.png height=40% width=40% alt="Singl Thread Builder">

It starts with creation of an instance of the Builder. Builder can be empty or provide some reasonable default values for its building parts. Building parts show up in certain order defined by developer of the app. As soon as all necessary building parts arrived, actual building process starts. Result of the building process is some Product object. Builder object after that is usually discard.

Classic Builder schema is usually insensitive to order of its building parts. However, decision when exactly call building process is critically important to obtain correct and consistent results. Knowledge about that exact moment is implicitly present in code which is using the Builder and providing building parts to it.

Some reasons why developers can decide to use builders:

* Avoid “constructor hell”
* Building parts require complex validation
* Building parts require non trivial processing
* Avoid unnecessary dependencies in the Product
* Create immutable objects
* Object [prototyping](https://en.wikipedia.org/wiki/Prototype_pattern)
* Flexible and configurable defaults
* Product [Polymorphism](https://en.wikipedia.org/wiki/Abstract_factory_pattern)


## What is Reactive Builder?

Now imagine that you have to build more than one Product object (usually, much more than one), and that different building parts arrive asynchronously, in parallel from independent sources and threads. It means that at every moment you have several instances of the Builder waiting for their parts in different state of incompletion. You know which parts already arrived, but you cannot make any predictions about size, order and pace of other coming data. You need to make a decision and build the Product as soon as all necessary parts became available or discard the build after certain awaiting time. [Reactive Programming](https://en.wikipedia.org/wiki/Reactive_programming) is a programming paradigm oriented around data flows. Reactive Builder project, thus, is an attempt to create a framework that will take care about most of concerns developers face when trying to combine reactive non-blocking data flows and classic object creating pattern. For this project we use Java 8.

<img src=https://github.com/aegisql/conveyor/blob/master/doc/img/builder2.png height=100% width=100% alt="Reactive Builder">

We can expect some features from the Reactive Builder that will make it useful and convenient.
It is quite obvious that each Builder and its Building parts must possess some ID to bind incoming data with proper instance of the Builder. We can also expect that any failure or interruption in flow of some of the building parts should not affect other good data. Building process will have some well defined life span AKA Time To Live (TTL). There should be no memory leaks. I.e. if builder has not received all necessary data in certain period of time, then the building process should be canceled and all allocated resources properly released. At the same time, user should be able to make his own decision what to do with incomplete builds and its building parts. Data should not be lost if they still have some value for developer. It should be relatively easy to scale the Build process. Also, dependency between reactive part and actual Builder implementation should be reduced to absolute minimum.

The project is relatively compact and should be easy to start using right out of the box. External dependencies limited to the SLF4J Logger library. 

## Let's start
Main class of the Reactive Builder framework is [AssemblingConveyor](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/AssemblingConveyor.java). It is easy to use, but before you can start using it you need to answer some questions.

First set of questions is about generic types required by the AssemblingConveyor constructor.

* Class of a unique identifier for each build
* Class of building part labels
* Class of the Product

As soon as you know the answers you can create an instance of the conveyor.

Example. 

* Every new build will have a unique incremental **Integer** ID
* Building parts will be identified by **String** labels
* Product class is **MyProduct**

With this in mind you can create an instance of the AssemblingConveyor:

```java
AssemblingConveyor<Integer, String, MyProduct> conveyor = new AssemblingConveyor<>();
```

For the keys you can use any type you find appropriate. It can be a numeric type, as in example above, it can be a String, Session ID, UUID, or your own Class. In this case it must follow recommendations for Java [HashMap](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html) keys. i.e. has implemented _equals_ and _hashCode_ methods.

Labels can be of any type. Since number of building parts is usually limited, it is convenient to use enum's 

Assembling conveyor now created, however, it is not very useful at this point, because it is not configured. You have to tell it how exactly you going to build the MyProduct.

**1 - Tell the conveyor how to build the builder.**

Builder is a class that should at some point create an instance of the MyProduct. Java8 has an interface [Supplier<T>](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html) with a method get() that returns your target object. So, your builder must implement the Supplier<MyProduct> interface. e.g. 
```java
public class MyProductBuilder implements Supplier<MyProduct> {
   public MyProductBuilder() {
      //Constructor with no parameters
   }
   public MyProduct get() {
      //Build the MyProduct object here
   }
}
```

Then you can tell your conveyor how to create new builder for every new build.
```java
conveyor.setBuilderSupplier(MyProductBuilder::new);
```
MyProductBuilder::new is itself a Supplier of MyProductBuilder. So, if construction of your builder requires some complex initialization then you can provide any Supplier&lt;Supplier&lt;? extends OUT&gt;&gt; you need to create and activate your builder. &lt;? extends OUT&gt; means that you are not limited with one OUT class. Your builders can produce OUT class and any class derived from it.

**2 - Tell the conveyor how to identify and use Building Parts**

Building Parts can have absolutely any type and value, including null. Builder must provide an interface for each building part it expects. This type of interface is called a [Consumer<T>](https://docs.oracle.com/javase/8/docs/api/java/util/function/Consumer.html). All conventional setters are consumers because they take one value parameter and return nothing. Now, when you know how to put Building Parts into your builder you need to tell the Conveyor about that. The second generic parameter we gave to the Conveyor was for Labels. Lets consider the following example. We need to build an object of type Person. Person has tree mandatory fields: First Name, last Name and Date of birth. 
```java
public class Person {
   private final String firstName; // First building part
   private final String lastName;  // Second building part
   private final Date dateOfBirth; // Third building part
 
   Person(String firstName, String lastName, Date dateOfBirth) {
      this.firstName = firstName;
      this.lastName = lastName;
      this.dateOfBirth = dateOfBirth;
   }
}
```

Note that Person is immutable (all fields declared as final) and has no public constructor. Lets create a builder for it. 

```java
public class PersonBuilder implements Supplier<Person>{
   private String firstName;
   private String lastName;
   private Date dateOfBirth;
 
   public PersonBuilder() {
   }

   public void setFirstName(String firstName) {
      this.firstName = firstName;
   }
   public void setLastName(String lastName) {
      this.lastName = lastName;
   }
   public void setDateOfBirth(Date dateOfBirth) {
      this.dateOfBirth = dateOfBirth;
   }

   @Override
   public Person get() {
      return new Person(firstName,lastName,dateOfBirth); //Create and return a new instance of the Person
   }

}
```
Our builder has tree setters and for this example we assume that each of them is a separate building part.
Now we can tell the conveyor how to find right destinations for building parts.

There are two methods for that. Both use Labels to bind data with corresponding Builders's API

**First method** - Use simple descriptive labels, like Strings or simple enum's with speaking for themselves texts (setter method or field names work well) or numbers or any other type you think will clearly identify your data. Then call the conveyor.setDefaultCartConsumer method that takes a [LabeledValueConsumer](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/LabeledValueConsumer.java) for three parameters. (Java 8 does not have a TriConsumer, so we provided one). Expected parameters are - label, value, and an instance of Builder. 

```java
AssemblingConveyor<Integer, String, Person> conveyor = new AssemblingConveyor<>();

conveyor.setBuilderSupplier(PersonBuilder::new);
conveyor.setDefaultCartConsumer((label, value, builder) -> {
			PersonBuilder personBuilder = (PersonBuilder) builder;
			switch (label) {
			case "FirstName":
				personBuilder.setFirstName((String) value);
				break;
			case "LastName":
				personBuilder.setLastName((String) value);
				break;
			case "DateOfBirth":
				userBuilder.setDateOfBirth((Date) value);
				break;
			default:
				throw new RuntimeException("Unknown label " + label);
			}
		});

```
First method works well if you have small number of Building Parts or when number of different labels is unknown.

**Second method** - use Smart Labels.

Smart Label is any class that implements the [SmartLabel](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/SmartLabel.java) interface.
```java
BiConsumer<B, Object> getSetter();
```
[BiConsumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) getSetter expects two parameters - builder and any object that need to be passed to this builder.

Let's illustrate how to use the Smart Labels. First, builder we made for the first method need to be slightly modified. 

```java
public class PersonBuilder implements Supplier<Person>{
   private String firstName;
   private String lastName;
   private Date dateOfBirth;
 
   public PersonBuilder() {
   }

   public static void setFirstName(PersonBuilder builder, String firstName) {
      builder.firstName = firstName;
   }
   public static void setLastName(PersonBuilder builder, String lastName) {
      builder.lastName = lastName;
   }
   public static void setDateOfBirth(PersonBuilder builder, Date dateOfBirth) {
      builder.dateOfBirth = dateOfBirth;
   }

   @Override
   public Person get() {
      return new Person(firstName,lastName,dateOfBirth); //Create and return a new instance of the Person
   }

}
```
That's it. All setters became static, and since static methods have no _this_ reference, we provided one in a first methods parameter.

Next step, lets create a SmartLabel

```java
public enum  PersonBuilderLabel implements SmartLabel<PersonBuilder> {
	FIRST_NAME(PersonBuilder::setFirstName),
	LAST_NAME(PersonBuilder::setLastName),
	DATE_OF_BIRTH(PersonBuilder::setDateOfBirth);

	BiConsumer<PersonBuilder, Object> setter;

	<T> PersonBuilderLabel(BiConsumer<PersonBuilder,T> setter) {
		this.setter = (BiConsumer<PersonBuilder, Object>) setter;
	}
	@Override
	public BiConsumer< PersonBuilder, Object> getSetter() {
		return setter;
	}
}
```

We created a really simple enum class which is very easy to use, but each label now contains an exact method that has to be applied to the object marked with this label. You do not always have to implement Smart Labels as enums, but enums obviously have a lot ob benefits. You do not have to create new instance every time, they easy to use and naturally immutable.

**3 - Tell the conveyor when the product is ready to be built.**
Each time a portion of data arrives, the conveyor should decide if the Product ready to be built or it should continue to wait. We have to give it a hint. We can assume that readiness evaluation can rely either on information about already collected data, or on data stored in the builder itself. The algorithm we inject into the conveyor is an instance of Java 8 [BiPredicate](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiPredicate.html). BiPredicate takes two parameters and returns a boolean value. Where true means that the builder can finally build the Product and false that it should keep waiting.

**First Method** - Let conveyor hold the readiness algorithm for all Builders
```java
conveyor.setReadinessEvaluator((state, builder) -> {
	return state.previouslyAccepted == 3;
});
```
First parameter is [State](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/State.java). This class keeps some basic information about the build progress. Second parameter is builder and in this example it is not used at all. Use either or both of them to make a decision. In most case answer will be as simple as in example above. It means that State's counter received 3 building parts and that is exactly what we expect. 

**Second method** - Implement readiness predicate as a part of the Builder code

This method is obviously more flexible. It can be finely tuned for each individual instance of the Builder. All you need to do when create your Builder is add 
```java
implements ..., Testing, ...
```
or
```java
implements ..., TestingState, ...
```
The difference between 
[Testing](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/Testing.java) and [TestingState](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/TestingState.java) is that the second one provides access to a [State] (https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/State.java) parameter. This is it. Conveyor will automatically discover when Builder implements one of those interfaces.

**4 - Tell the conveyor what to do with the result**
Just provide a Consumer<OUT>
```java
conveyor.setResultConsumer(result->{
    System.out.println(result.product);
});
```
result is an instance of [ProductBin](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/ProductBin.java) class. Which holds the Product itself, as well as its Key, remaining TTL and status. In this example we just print the result, but in your real application this will be the place where the Product meets its destination. Note that if Result Consumer takes a lot of time to process the Product, it will hold all other builds in the queue. If this happens, try to keep the Product consumer simple. Just put the Product in some balancing output queue and process data in some other place, using several parallel threads or services.

**5 - Tell the conveyor what to do if something go's wrong**

If builder threw an exception or timed out, or data arrived too late, you can tell the conveyor to do something with those unstructured and incomplete data. They will be placed into a [ScrapBin](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/ScrapBin.java) object with context explanation, and then a Scrap Consumer code will be called.
```java
conveyor.setScrapConsumer((scrapBin)->{
	System.out.println(scrapBin);
});
```
It is probably a good idea to at least log the rejected data. So, default Scrap Consumer log's bin into the conveyor's log

**6 - Control data expiration**

Again, we provide several methods to provide full support for timing out and finalizing builds.

**First method** - let conveyor control expiration time.
```java
conveyor.setDefaultBuilderTimeout(1, TimeUnit.SECONDS);
```
Easy. If after one second the builder is still not ready (as it specified by the readiness algorithm described above), then the builder will be taken out of the conveyor and sent to the Scrap Consumer.
Precision of this timer, however, is not guaranteed. You also should tell the conveyor how often it should check for builder expiration. 
```java
conveyor.setExpirationCollectionIdleInterval(500, TimeUnit.MILLISECONDS);
```
If you care about clock precision the Expiration Collection Idle Interval should not exceed the Default Builder Timeout.
If you do not set the Expiration Collection Idle Interval, idle conveyor will never check for expired builds.

There is also an option to give the Builder last chance to produce a valid Product. It is sometimes possible that valid Product can be build even when some Building Parts were not delivered. Delivering of product with missing or default parts can be better than delivering nothing.
```java
conveyor.setOnTimeoutAction((builder)->{
        // We only care about mandatory parts
	if(builder.mandatoryPart != null) {
           builder.ready = true;
        }
});
```
When timeout happens, conveyor will call the OnTimeoutAction algorithm and immediately after that the Readiness Evaluator.
If readiness evaluator return "true" - then the conveyor will build the Product and call the Product Consumer. Otherwise, builder will be evicted and send to the Scrap Consumer with TIME_OUT status. 

**Second Method** - Implement the [Delayed](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Delayed.html) interface in the Builder class. If builder implements the Delayed interface this has higher priority than timeout parameters you pass to the conveyor. You can also implement the [TimeoutAction](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/TimeoutAction.java) interface to make some last moment decisions. Usually in this case Builder should also implement the Test or TestState interface.

There is one more way to control expiration. Building parts can be rejected if they just too old. Previously described methods set Time To Live relative to the moment when the builder was created. However, this could be too late. Data can be accumulated in some message queue for a long tome. When data acquisition is restored it can be too late for the data. It will be just wasting of CPU resources and memory to process them. Conveyor provides a method that allows to control expiration base on Building Part creation timestamp. 
```java
conveyor.rejectUnexpireableCartsOlderThan(5,TimeUnit.SECONDS);
``` 
In this examples, all Building Parts created more than 5 seconds ago will be quickly drained, using Scrap Consumer algorithm.

**7 - Start sending data to the conveyor**

So, to send data to the conveyor you need at least three things. 
* Key to identify the unique build
* Label to identify building part
* Building part object

Additional and important parameter is expiration time. Expiration time can be defined as a timestamp in milliseconds of the certain moment in the future or a relative TTL

Conveyor accepts building parts wrapped into a container implementing [Cart](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/Cart.java) interface.

We provide several versions of the Cart. Most common is the [ShoppingCart](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/ShoppingCart.java)

```java
//Creates unexpireable Cart
public ShoppingCart(K k, V v, L label) 
//Creates Cart with certain time to live
public ShoppingCart(K k, V v, L label, long ttl, TimeUnit timeUnit)
//Creates Cart that will expire at some known moment in the future. 
public ShoppingCart(K k, V v, L label, long expiration) 

//Create new Cart with new value and label keeping same expiration time
public <V1> ShoppingCart <K,V1,L1> nextCart(V1 newValue,L newLabel) 
//Create new Cart with new value keeping same label and same expiration time
//This can be useful when passing sequential data.
public <V1> ShoppingCart <K,V1,L> nextCart(V1 newValue)
```
The Conveyor interface copies a front part of the Java's [Queue](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html) interface
```java
//add command can throw IllegalStateException
public boolean add(IN cart); 
//offer command does not throw exceptions
public boolean offer(IN cart); 
//add management command bypassing main input queue
//can throw IllegalStateException
public boolean addCommand(Cart<K,?,Command> cart); 
```
Conveyor does not implement full Queue interface. Instead it provides user freedom to chose how exactly Products should be treated. 

There are two special type of carts.

**7.1 - Creating Cart**

Above we described how you set the Builder Supplier. If Builder Supplier is available then new Builder will be created each time conveyor detects a new key. You can chose to create new instance of builder without any building parts, before they actually start arriving.

You can use the [CreatingCart](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/CreatingCart.java) It is very similar to the ShoppingCart. The difference is - it's value must be the Builder Supplier.

**7.2 - Commands**

In some cases you can decide to bypass the main input queue. Conveyor interface provides a method
```java
public boolean addCommand(Cart<K,?,Command> cart);
```

There are three commands
* [CancelCommand](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/command/CancelCommand.java) -Immediately remove existing builder and drain unfinished data.
* [TimeoutCommand](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/command/TimeoutCommand.java) - Removes builder from processing, but try to apply onTimeout action as described above, if available. Otherwise works as CancelCommand
* [CreateCommand] (https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/cart/command/CreateCommand.java) -  same as CreatingCart, but bypassing the main input queue.

## Some use cases
### Scalars
If readiness evaluation algorithm always return true
```java
(state,builder) -> true;
```
then the builder will produce results after processing first Cart with data. This is can be useful in some cases. For example, input can be a very bulky and complex XML document, but it actually contains all necessary data to build the Product. The [Scalar](https://github.com/aegisql/conveyor/tree/master/src/main/java/com/aegisql/conveyor/utils/scalar) package helps to make this task easier. Second use case - competitive algorithms or services. The faster win. For the second case you should use CreatingCart to initialize the builder and do not set the Builder Supplier in Conveyor. In this case, only first message will be processed, an the second will be sent to the Scrap consumer.

<img src="https://github.com/aegisql/conveyor/blob/master/doc/img/builder4.png" alt="Scalar" height="70%" width="70%">

Example with a simple Comma Separated Value (CSV) line parser:
```java
static class StringToUserBuulder extends ScalarConvertingBuilder<String, Person > {
	@Override
	public Person get() {
                DateFormat df = new SimpleDateFormat ("yyyy-MM-dd");
		String[] fields = scalar.split(",");
		return new Person(fields[0], fields[1], df.parse(fields[2]));
	}
}
...
ScalarConvertingConveyor<String, String, Person> sc = new ScalarConvertingConveyor<>();
sc.setBuilderSupplier(StringToUserBuulder::new);
AtomicReference<Person> usr = new AtomicReference<>(null);
sc.setResultConsumer(u->{
	usr.set(u.product);
});
String csv = "John,Dow,1990-06-21";
ScalarCart<String,String> c = new ScalarCart<String, String>("test", csv);
sc.add(c);
```
### Collections
Requires two types of labels. One for collection values. And one label for collection completion. Avoid using "magic values", including null. Remember that in Java null is a valid value for most common collections.

<img src="https://github.com/aegisql/conveyor/blob/master/doc/img/builder6.png" alt="Collection">

```java
CollectionConveyor<Integer,Integer> b = new CollectionConveyor<>();

b.setBuilderSupplier( () -> new CollectionBuilder<>(100, TimeUnit.MILLISECONDS) );
b.setScrapConsumer((obj)->{
	System.out.println(obj);
});
b.setResultConsumer((list)->{
	System.out.println(list);
});
b.setExpirationCollectionIdleInterval(100, TimeUnit.MILLISECONDS);
for(int i = 0; i < 100; i++) {
	b.add(new CollectionItemCart<Integer,Integer>(1,i));
}
b.add(new CollectionCompleteCart<Integer,Integer>(1));
```

### Maps
Map Conveyor uses labels as keys to keep values in a map. Useful when you have an open list of possible labels.
Label class should meet expectations of the Map implementation you use in the Builder. Default is HashMap, but you can specify any other Map implementation using appropriate MapBuilder constructor

```java
MapConveyor<Integer, String, String> mc = new MapConveyor<>();
		
mc.setBuilderSupplier( ()-> new MapBuilder<>() );
		
mc.setResultConsumer(bin->{
	System.out.println(bin);
});
		
ShoppingCart<Integer, String, String> c1 = new ShoppingCart<Integer, String, String>(1, "FIRST", "ONE");
ShoppingCart<Integer, String, String> c2 = new ShoppingCart<Integer, String, String>(1, "SECOND", "TWO");
ShoppingCart<Integer, String, String> c3 = new ShoppingCart<Integer, String, String>(1, "THIRD", "THREE");
ShoppingCart<Integer, String, String> c4 = new ShoppingCart<Integer, String, String>(1, null, null);

mc.add(c1);
mc.add(c2);
mc.add(c3);
mc.add(c4);
```

Result of this code is Map&lt;String,String&gt;

### Batches
Interesting use case. Similar to Collection Conveyor, but it does not need a termination cart. Readiness algorithm returns true after collecting curtain number of values or on timeout.
<img src="https://github.com/aegisql/conveyor/blob/master/doc/img/builder5.png" alt="Batch">

```java
BatchConveyor<Integer> b = new BatchConveyor<>();
		
b.setBuilderSupplier( () -> new BatchCollectingBuilder<>(10, 10, TimeUnit.MILLISECONDS) );
b.setScrapConsumer((obj)->{
	System.out.println(obj);
});
b.setResultConsumer((list)->{
	System.out.println(list);
});
b.setExpirationCollectionIdleInterval(100, TimeUnit.MILLISECONDS);
for(int i = 0; i < 102; i++) {
	b.add(new BatchCart<Integer>(i));
}
```

In this example, 10 batches of 10 values will be printed, and the last two elements will be also processed after timeout. So, no values will be lost. Use case: collect more data before writing them into a database or a file.


### Chaining conveyors
Converts output of the first conveyor to a shopping cart of the second conveyor.

### ParallelConveyor
Wrapper that launches several instances of the AssemblingConveyor. Each with its own thread. This allows to scale building on multi-processor computers in case when building takes significant time.

<img src="https://github.com/aegisql/conveyor/blob/master/doc/img/builder3.png" alt="Parallel Conveyor" height="90%" width="90%">

ParallelConveyor has two constructors. One with a single parameter - number of internal Assembling Conveyors
```java
ParallelConveyor<K, L, Cart<K, ?, L>, OUT> conv = new ParallelConveyor<>(4);
```
Second - with a supplier method to create instances of AssemblingConveyor. In case you have to run in parallel a child of the AssemblingConveyor, like discussed here utility conveyors.

Other methods are practically identical of those for the AssemblingConveyor, except for few methods providing access to properties of individual conveyors.

```java
public int getNumberOfConveyors() 
public int getCollectorSize(int idx)
public int getInputQueueSize(int idx)
public int getDelayedQueueSize(int idx) 
public boolean isRunning(int idx)
```

### Caching

Very interesting, and a little unexpected aspect - caching. 
If readiness algorithm always return false
```java
(state,builder) -> false;
``` 
then, builder can be evicted only by timeout (or never, if timeout not set). AssemblingConveyor does not provide any access to the builder, so, we have to extend its functionality. [CachingConveyor](https://github.com/aegisql/conveyor/blob/master/src/main/java/com/aegisql/conveyor/utils/caching/CachingConveyor.java) instead of providing access to builder, which can compromise data integrity, provides access to the Supplier of the Product.
```java
public Supplier<? extends OUT> getProductSupplier(K key)
```
This allows to solve several problems: 
* Builder cannot be accessed directly and its data cannot be modified. You still need to use conveyor interfaces and carts to modify data
* Supplier life span is the same as the life span of the builder. If builder expires  - supplier expires too. Instead of Product it will throw an exception
* Unlike common caches, CachingConveyor allows to update building parts separately, using smart logic. 
* Provides much more flexible and precise expiration policy, which can be, as you already know, controlled by input, conveyor defaults and builders.
* Synchronization only when and where it is required. 
* Naturally suggests using immutable Products.

This is an interesting, previously unforeseen feature of the builder. Need more investigation.

## Interfaces

### Supplier

If the Product class is OUT than the Builder must implement Java 8's [Supplier](https://docs.oracle.com/javase/8/docs/api/java/util/function/Supplier.html) interface with a single method
```java
OUT get();
```
### Conveyor

The Conveyor interface copies a front part of the Java's [Queue](https://docs.oracle.com/javase/8/docs/api/java/util/Queue.html) interface
```java
//add command can throw IllegalStateException
public boolean add(IN cart); 
//offer command does not throw exceptions
public boolean offer(IN cart); 
//add management command bypassing main input queue
//can throw IllegalStateException
public boolean addCommand(Cart<K,?,Command> cart); 
```
Conveyor does not implement full Queue interface. Instead it provides user freedom to chose how exactly Products should be treated. 

### Delayed

Since reactive building is time sensitive, we need to provide a mechanism to control elapsed time. Java has a standard [Delayed](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Delayed.html) interface for that. We'll discuss details of its implementation later. Delayed interface extends [Comparable](https://docs.oracle.com/javase/8/docs/api/java/lang/Comparable.html) and requires implementation of 2 methods.
```java
long getDelay(TimeUnit unit);
int compareTo(Delayed other);
```

### LabeledValueConsumer
Labels used to tag building parts and bind those tags with certain Builder APIs. Java 8 does not have a TriConsumer interface, so we provided one that takes three input parameters. Label, Value and Builder. 
```java
public void accept(L label, V value, B builder);
```
### SmartLabel
Smart labels go one step forward and keep a reference to a piece of Builder's code designated to process corresponding Building part. SmartLabel  provides a method that returns a [BiConsumer](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) for the builder and building part
```java
BiConsumer<B, Object> getSetter();
```
Code which is using Smart Labels is easier to read and support.  SmartLabel implement Serializable interface.

### Testing and TestingState
When Builder implements one of those interfaces, it tells the conveyor to use it for readiness evaluation instead of internal evaluator. This makes easier to implement more individual (object level) approach to readiness evaluation when it is necessary.
The difference is that Testing interface uses very simple method
```java
public boolean test();
```
while TestState accepts additional context parameter
```java
boolean test(State<K,L> state);
```

## Classes
### Cart
Cart is a container class for labeled Building parts. It has very few limitations on types that can be used as a KEY, LABEL or VALUE. KEY Type should follow requirements for HashMap keys. i.e. implement hashCode() and equals() methods. It is recommended that LABEL type implements the SmartLabel interface. Good choice for Smart Label is to create an enumerated type Details will be discussed later. Value can be pretty much anything.

Cart also contains two timestamps. One for the moment the Cart was created. The second one for the time in the future when the Cart will expire, or 0 if Cart never expires.

Cart is immutable and Serializable. It has three constructors and two factories.
```java
//Creates unexpireable Cart
public Cart(K k, V v, L label) 
//Creates Cart with certain time to live
public Cart(K k, V v, L label, long ttl, TimeUnit timeUnit)
//Creates Cart that will expire at some known moment in the future. 
public Cart(K k, V v, L label, long expiration) 

//Create new Cart with new value and label keeping same expiration time
public <L1,V1> Cart<K,V1,L1> nextCart(V1 newValue,L1 newLabel) 
//Create new Cart with new value keeping same label and same expiration time
//This can be useful when passing sequential data.
public <V1> Cart<K,V1,L> nextCart(V1 newValue)

```
### AssemblingConveyor
Main engine class.

It has a single constructor without parameters.

```java
AssemblingConveyor<K, L, Cart<K, ?, L>, OUT> conv = new AssemblingConveyor<>();
```
Assembling Conveyor requires some simple configuration. Until then it will throw [IllegalStateException](https://docs.oracle.com/javase/8/docs/api/java/lang/IllegalStateException.html) on any attempt to work with it.

Running conveyor can by stopped by calling the
```java
public void stop()
```
This command can be called only once. After that conveyor will reject any new incoming messages and drain it internal queues. It is also called if any unhandled [Error](https://docs.oracle.com/javase/8/docs/api/java/lang/Error.html) is thrown inside it. This protects from sending messages to a broken conveyor.

You can check if the conveyor is running by calling.
```java
public boolean isRunning() 
```

Three methods help conveyor health monitoring

```java
//It is important to control the Input queue size
//If building takes a lot of time or if conveyor is flooded with 
//SPAM messages then the input queue can grow
public int getInputQueueSize() 

//Number of Builders waiting for Building parts
//If expiration is not set properly and some builder never get
//all data then they will be never evicted from the collector
//and it will start grow uncontrollably
public int getCollectorSize() 

//If expiration is not set properly and some builder never get
//all data then they will be never evicted from the delayed queue
public int getDelayedQueueSize()
```
**Builder Timeout**

Builder Expiration Timeout can be defined in 3 places
* By implementing [Delayed](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Delayed.html) interface in the Builder class -  this method has the highest priority.
* Expiration time or TTL can be delivered with the first Cart. When conveyor sees a key which it cannot map to existing Builder it will create a new one, with expiration time taken from the Cart.
* If neither Cart nor Builder provide expiration information conveyor will use its default values.
So, it is always a good idea to set some reasonable defaults. Otherwise conveyor can start accumulate broken unfinished Builders.
```java
public void setDefaultBuilderTimeout(long builderTimeout, TimeUnit unit)
public long getDefaultBuilderTimeout()
```
Which way is the best to set the TTL depends on the application's nature. Cart-driven TTL is convenient when TTL can be defined at the query place and time. Builder-driven TTL is useful when decision about expiration depends on all previously collected data. Default TTL is the same for all builders, it's the easiest way and may work well in many cases.

There is one addition method that helps to protect incoming queue from a flood of useless data, esp. when conveyor works with default expiration time. It can happen that input was paused for a long period of time and accumulated lots of data that are useless from the application point of view, because nobody is waiting them. In this case Carts that are too old will be just rejected. The input queue will be drained faster and normal process will restore in a shorter time.

```java
public void rejectUnexpireableCartsOlderThan(long timeout, TimeUnit unit)
```

### Command
SmartLabel created specifically for the management queue Carts
There are tree management commands:
* CREATE_BUILD - starts new build without calling any Builder setters.  
* CANCEL_BUILD - terminates the build without any conditions
* TIMEOUT_BUILD - terminates the build as if it reached it timeout. Gives the build a last chance to produce a Product

### State
Keeps some build context, like access key, start and expiration time, events counter and a map of seen labels with individual counter for each label.
```java
public final K key;
public final long builderCreated;
public final long builderExpiration;
public final long cartCreated;
public final long cartExpiration;
public final int previouslyAccepted;
public final Map<L,Integer> eventHistory; //unmodifiable map
```