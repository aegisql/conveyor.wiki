This is how you can use Java enums to store static immutable SmartLabels - better way to implement the multileton pattern in Java;
```java
public enum UserBuilderStep implements SmartLabel<UserBuilder> {
	SET_FIRST(SmartLabel.of(UserBuilder::setFirst)),
	SET_LAST(SmartLabel.of(UserBuilder::setLast)),
	SET_YEAR(SmartLabel.of(UserBuilder::setYearOfBirth))
	;
	private final SmartLabel<UserBuilder> inner;
	<T> UserBuilderStep(SmartLabel<UserBuilder> inner) {
		this.inner = inner;
	}
	@Override
	public BiConsumer<UserBuilder, Object> get() {
		return inner.get();
	}
}
```
and then use
```java
conveyor.add(1,"John", UserBuilderStep.SET_FIRST);
```