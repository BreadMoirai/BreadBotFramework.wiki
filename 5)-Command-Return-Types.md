When defining a method for a command, any return type may be declared.
```java
breadbotBuilder.registerResultHandler(Member.class, 
    (command, event, result) -> event.replyFormat("Who is %s.", result));
```
```java
@Command("whoami?")
public Member example(CommandEvent event) {
    return event.getMember();
}
```

You can find predefined return types [here](https://github.com/BreadMoirai/BreadBotFramework/blob/master/src/main/java/com/github/breadmoirai/breadbot/framework/defaults/DefaultCommandParameters.java) which can all be overridden.