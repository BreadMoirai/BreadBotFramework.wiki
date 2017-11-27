* [@MainCommand](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#command-maincommand)  
* [@Command](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#command-maincommand)  
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)  
* [@Group](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#group)  
* [@Description](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#description)  
* [@RequiredParameters](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#requiredparameters)  

* [@Flags](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#flags)
* [@HandleAbsentArgument](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
### @Command, @MainCommand
**Field:** `String[] keys`  
**Target:** Method  
**Default Value:** Name of Method  
**Function:** `command.setKeys(annotation.value());`

### @Name
**Field:** `String name`  
**Target:** Method  
**Default Value:** Name of Method   
**Function:** `command.setName(annotation.value())`  

### @Group
**Field:** `String group`  
**Target:** Package, Class, Method  
**Default Value:** Package name; If the class is in a package that is named `"command(s)"`, it will be set to the name of its package's enclosing package.  
**Function:** `command.setGroup(annotation.value())`  

### Description
**Field:** `String group`  
**Target:** Method  
**Default Value:** `null`  
**Function:** `command.setDescription(annotation.value())`  

### @RequiredParameters
**Field:** `int[] indices`  
**Target:** Method  
**Default Value:** `{}`  
**Function:**   
```java 
for (int i : annotation.value()) {
    command.configureParameter(i, param -> param.setRequired(true));
}
```

###  
**Field:**   
**Target:**   
**Default Value:**   
**Function:**    

###
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

###
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

###
**Field:** 
**Target:** 
**Default Value:** 
**Function:** 

###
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