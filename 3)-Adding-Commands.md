### Adding Commands with a `Consumer`
Commands can be created from a `Consumer<CommandEvent>`.
```java
builder.addCommand(event -> event.reply("123"), command -> command.setKeys("test"));
```
### Adding Commands with a `Class`
```java
public class TestCommand {

    @MainCommand
    public String test() {
        return "123";
    }

}
```
```java
builder.addCommand(TestCommand.class);
```
Here we register a command using it's class. In order to create a command from a class, It must be public and there should be a public method that is annotated with `@MainCommand` or `@Command`. See the bottom of this page for the difference between the 2 annotations. How does it know the key is `"test"`?
### Adding Commands with a `Supplier`
Commands can also be registered with a Supplier.
```java
builder.addCommand(TestCommand::new)
```
The supplier will be invoked once to set the default values of 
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

