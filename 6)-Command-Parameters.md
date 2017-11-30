You can put anything as a Command Parameter.

#### Flags
Note that you can pass flags to the parser as a hint. For Members and Channels, passing a flag of `1` indicates that it should only map mentions, otherwise will map mentions, ids, and names. You can either set this value programmatically with `CommandParameterBuilder#setFlags` or with the `@Flags` annotation.

#### Primitives
Know that using primitives as a parameter incurs the overhead of boxing it and unboxing it. This can be avoided as such.
```java
@Command
public void count(CommandEvent event, @Type(int.class) CommandArgument arg) {
   \\arg::parseInt is guaranteed to not throw a NumberFormatException and is a valid int
   for (int i = 1; i <= arg.parseInt(); i++) {
      event.replyAfter
}
```
## Simple Example
```java
breadbotBuilder.registerArgumentMapperSimple(Matcher.class, 
...

@Command
public void test(
```

Here is a compli. We are gonna add a `Matcher` as a parameter that is paired with a `@Pattern` annotation.

