You can put anything as a Command Parameter.

#### Flags
Note that you can pass flags to the parser as a hint. For Members and Channels, passing a flag of `1` indicates that it should only map mentions, otherwise will map mentions, ids, and names. You can either set this value programmatically with `CommandParameterBuilder#setFlags` or with the `@Flags` annotation.

#### Primitives
Know that using primitives as a parameter incurs the overhead of boxing it and unboxing it. This can be avoided as such.
```java
@Command
public void count(CommandEvent event, @Type(int.class) CommandArgument arg) {
    //@Type should only be used on `CommandArgument` parameters.
    //The annotation retrieves the parser and tests the argument
    //Which in this case is CommandArgument#

    if (arg == null) {
        event.reply("Please provide a valid number");
        return;
    }

    \\arg::parseInt is guaranteed to not throw a NumberFormatException and is a valid int
    int value = arg.parseInt();

    if (value < 1) {
        event.reply("Please provide a positive number");
        return;
    }

    for (int i = 1; i <= value; i++) {
        event.reply(String.valueOf(i))
            .after(i, TimeUnit.SECONDS);
    } 
}
```
## Parameters
The parameters in a method are mapped from the first parameter to the last parameter. If one parameter is mapped from a substring in the input, that substring is considered consumed and unavailable for the next parameters.   
Take the following method declaration
```java
@Command("c")
public void myCommand(String quote, String author, Integer age) {...}
```
Here is some example input.
```

"!c The path is short" Randy 13" -> quote="The path is short", author="Randy", age=13. 
"!c The path is short Randy 13"  -> quote="The",               author="path",  age=13. 
"!c Randy 13 "The path is short" -> quote="Randy",             author="13",    age=null. 
```

### Width
Each parameter has a default width of 1 meaning that they will consume exactly 1 token. 
If the width is set to a positive number, it will consume exactly that many number of tokens otherwise it is set to null.
If the width is set to 0, It will try all combination of contiguous tokens until it matches.
If the width is set to a negative number, It will only try the largest combination of contiguous tokens. 

### Index

## Example 1
```java
breadbotBuilder.registerArgumentMapperSimple(Matcher.class, 
...
@Command
public void test(
```

Here is a compli. We are gonna add a `Matcher` as a parameter that is paired with a `@Pattern` annotation.

