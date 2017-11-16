There are two ways of creating commands with identical results.
#### `addCommand()`
```java
builder.addCommand(event -> event.reply("123"), command -> command.setKeys("test"));
```
#### `createCommand()`
```java
CommandHandleBuilder command = builder.createCommand(event -> event.reply("123"));
command.setKeys("test");
```