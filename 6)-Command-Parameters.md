You can put anything as a Command Parameter. You can pass flags to the parser as a hint. For Members and Channels, passing a flag of `1` indicates that it should only map mentions, otherwise will map mentions, ids, and names.

## Simple Example
```java
breadbotBuilder.registerArgumentMapperSimple(Matcher.class, 
...

@Command
public void test(
```

Here is a compli. We are gonna add a `Matcher` as a parameter that is paired with a `@Pattern` annotation.

