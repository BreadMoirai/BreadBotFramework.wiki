When defining a method for a command, any return type may be declared.
```java
breadbotBuilder.registerResultHandler(Member.class, 
    (command, event, result) -> event.replyFormat("%s is a member.", result));
```
```java
@MainCommand
public Member whois(Member member) {
    return member;
}
```

You can find predefined return types 