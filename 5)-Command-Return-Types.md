When defining a method for a command, any return type may be declared.
```java
breadbotBuilder.registerResultHandler(Member.class, 
    (command, event, result) -> event.replyFormat("Who is %s.", result));
```
```java
@MainCommand("whoami?")
public Member example(CommandEvent event) {
    return event.getMember();
}
```

You can find predefined return types 