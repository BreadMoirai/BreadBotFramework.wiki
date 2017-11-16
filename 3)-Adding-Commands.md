## Adding Commands with a Consumer
Commands can be created from a `Consumer<CommandEvent>`.
```java
builder.addCommand(event -> event.reply("123"), command -> command.setKeys("test"));
```
There is also `addCommand()`
```java
builder.addCommand(event -> event.reply("123"), command -> command.setKeys("test"));
```
and `createCommand()`
```java
CommandHandleBuilder command = builder.createCommand(event -> event.reply("123"));
command.setKeys("test");
```
`createCommand()` returns the `CommandHandleBuilder` while `addCommand()` returns the `BreadBotClientBuilder` for chaining. 
`addCommand()` has overloaded methods which allow a `Consumer` to be passed as the 2nd parameter to configure the builder.

