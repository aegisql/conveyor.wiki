# Visitor

Primary goal of the Reactive Builder project was to provide, well, Asynchronous Builder for some complex data structures. In this article we'll show that Reactive builder is actually closely related to the Visitor pattern.

[Visitor](https://en.wikipedia.org/wiki/Visitor_pattern) pattern is often used when you need to provide different actions on some complex data structure. Developer of the structure does not know what kind of actions will be required. 

Let's extend already familiar User and UserBuilder, and show how we can dynamically provide different processing for same data.

Imagine that we have two services that need the same User information. However, first server needs First name first, and Last name second, all in lower case, while the second one needs Last name first, and all in upper case. Our datasources keep user info as is.

1. Lets create abstract builder
```java
/* 
 * COPYRIGHT (C) AEGIS DATA SOLUTIONS, LLC, 2015
 */
package com.aegisql.conveyor.user;

import java.util.function.Supplier;

public abstract class AbstractSmartUserBuilder implements Supplier<User> {
	String first;
	String last;
	Integer yearOfBirth;
	private boolean ready = false;

	public Integer getYearOfBirth() {
		return yearOfBirth;
	}
	public abstract void acceptYearOfBirth(Integer yob);
	public static void setYearOfBirth(AbstractSmartUserBuilder builder, Integer yob) {
		builder.acceptYearOfBirth(yob);
	}
	public String getFirst() {
		return first;
	}
	public abstract void acceptFirst(String first);
	public static void setFirst(AbstractSmartUserBuilder builder, String first) {
		builder.acceptFirst(first);
	}
	public String getLast() {
		return last;
	}
	public abstract void acceptLast(String last);
	public static void setLast(AbstractSmartUserBuilder builder, String last) {
		builder.acceptLast(last);
	}
	public boolean ready() {
		return ready;
	}
	public void setReady(boolean ready) {
		this.ready = ready;
	}
}
```