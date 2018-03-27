Aside from configuring the options by directly using the command builder, there are other options available.

Annotations can be added to a method or class to configure its commands.
The order in which each annotation's configuration is applied to the object is indeterminable and should not be relied upon.
```java
public class ExampleCommand {

    @MainCommand("key")
    @Name("test")
    @Group("testing")
    @Description("a test command")
    public String execute() {
        return "Success!";
    }

}
```
See [Provided Annotations](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations)

You can create your own annotations that can be used to modify your commands
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface AcceptRoles {

    long roleIds();

}
```
```java
breadbotBuilder.putCommandModifier(AcceptRoles.class, 
  (acceptRoles, commandBuilder) -> commandBuilder.addPreprocessorPredicate("accept_roles",
    (event) -> Arrays.stream(acceptRoles.roleIds())
                 .anyMatch(value -> value == event.getAuthorId()));
```

## @ConfigureCommand
There is an annotation provided that can be used on static methods to configure your commands
This annotation is given special treatment in that it is executed after all other annotation modifiers have been applied.
```java
public class ExampleCommand {

    @MainCommand
    public String execute() {
        return "Success!";
    }


    @ConfigureCommand("execute")
    public static void anyArbitraryMethodName(CommandHandleBuilder command) {
        command.setKeys("key")
          .setName("test")
          .setGroup("testing")
          .setDescription("a test command");
    }

}
```
If a string is not provided to `@ConfigureCommand`, the annotated method will be applied to all commands generated from that class.




