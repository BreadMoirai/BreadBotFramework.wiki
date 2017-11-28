Aside from configuring the options by directly using the command builder, there are other options available.

Annotations can be added to a method or class to configure its commands.

```java
public class ExampleCommand {

    @MainCommand("key")
    @Name("execute")
    @Group("test")
    @Description("a test command")
    public String execute() {
        return "Success!";
    }

}
```
See [Provided Annotations](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations)
