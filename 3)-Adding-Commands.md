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
Here we register a command using it's class. In order to create a command from a class, It must be public and there should be a public method that is annotated with `@MainCommand` or `@Command`. There also needs to be a public no-args constructor that the Client can use to instantiate the class. The class must be a concrete class and cannot be Abstract or an Interface.

### Adding Commands with a `Supplier`
Commands can also be registered with a Supplier.
```java
builder.addCommand(TestCommand::new)
```
The supplier will be invoked once to set the default values of builder and invoked again each time the command is called.

### Adding Commands with an 'Object'
Commands can be registered with an Object. The difference here is that the Object is reused each time the command is called.
```java
builder.addCommand(new TestCommand());
```

## addCommand vs CreateCommand
Both methods will inspect the passed object to set default values of the Command.
`createCommand()` returns the `CommandHandleBuilder` while `addCommand()` returns the `BreadBotClientBuilder` for chaining. 
`addCommand()` has overloaded methods which allow a `Consumer` to be passed as the 2nd parameter to configure the builder.
```java
builder.addCommand(event -> event.reply("123"), command -> command.setKeys("test"));
```
```java
CommandHandleBuilder command = builder.createCommand(event -> event.reply("123"));
command.setKeys("test");
```


