This page provides a list of annotations that have been pre-defined. Note that the behavior for any of these annotations can be overridden. For the code used to add the annotations, [see here](https://github.com/BreadMoirai/BreadBotFramework/blob/master/src/main/java/com/github/breadmoirai/breadbot/framework/defaults).

- [@MainCommand](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#command-maincommand)  
- [@Command](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#command-maincommand)  
- [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#name)  
- [@Group](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#group)  
- [@Description](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#description)  
- [@RequiredParameters](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#requiredparameters)  
- [@Delimiter](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#delimiter)
- [@HandleAbsentArgument](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#name)
- [@Flags](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#flags)
- [@Contiguous](https://github.com/BreadMoirai/BreadBotFramework/wiki/9\)-Provided-Annotations#contiguous)
- [@Index](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#index)
- [@MatchRegex](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#matchregex)
- [@RegisterArgumentMapper](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#registerargumentmapper)
- [@Required](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#required)
- [@Type](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#type)
- [@Width](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#width)
### @Command, @MainCommand
**Field:** `String[] keys`  
**Target:** Method  
**Default Value:** Name of Method  
**Function:** [CommandHandleBuilder#setKeys(String... key)](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/framework/CommandHandleBuilder.html#setKeys-java.lang.String...-)

### @Name
**Field:** `String name`  
**Target:** Method  
**Default Value:** Name of Method   
**Function:** [CommandHandleBuilder#setName(String name)](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/framework/CommandHandleBuilder.html#setName-java.lang.String-)  

### @Group
**Field:** `String group`  
**Target:** Package, Class, Method  
**Default Value:** Package name; If the class is in a package that is named `"command(s)"`, it will be set to the name of its package's enclosing package.  
**Function:** [CommandHandleBuilder#setGroup(String group)](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/framework/CommandHandleBuilder.html#setGroup-java.lang.String-)  

### @Description
**Field:** `String group`  
**Target:** Method  
**Default Value:** `null`  
**Function:** [CommandHandleBuilder#setDescription(String description)](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/framework/CommandHandleBuilder.html#setDescription-java.lang.String-) 

### @RequiredParameters
**Field:** `int[] indices`  
**Target:** Method  
**Default Value:** `{}`  
**Function:**   
```java 
for (int i : annotation.indices()) {
    command.configureParameter(i, param -> param.setRequired(true));
}
```
<pre>
for (int i : annotation.indices()) {
    [command](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/framework/CommandHandleBuilder.html)
}
</pre>

### @Delimiter
**Field:** `String regex`; `int limit = 0`
**Target:** Method, Class, Package
**Default Value:** Splits on spaces unless enclosed by quotes or backticks
**Function:** `command.setSplitRegex(annotation.regex(), annotations.limit())`

### @HandleAbsentArgument
**Field:** `Class<? extends AbsentArgumentHandler> handler`
**Target:** Parameter, Method, Class
**Default Value:** 
**Function:** 

### @Flags
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @Contiguous
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @MatchRegex
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @RegisterArgumentMapper
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @Required
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @Type
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

### @Width
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

| Annotation | Fields | Target | Default Value | Function |
|-----------------------|---------------|-------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| `@Command` `@MainCommand` | String[] keys | Method | Method name | `command.setKeys(annotation.value())` |
| `@Name` | String name | Method | Method name | `command.setName(annotation.value())` |
| `@Group` | String group | Method, Class, Package  | Package name. If it's `command(s)`, it will be enclosing Package name. | `command.setGroup(annotation.value())` |
| `@Description` | String desc | Method | null | `command.setDescription(annotation.value())` |
| `@RequiredParameters` | int[] indices | Method | {} | ` for (int i : annotation.value()) {     command.configureParameter(i, param -> param.setRequired(true)); ` |