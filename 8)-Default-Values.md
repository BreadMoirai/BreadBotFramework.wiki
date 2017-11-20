* [@MainCommand](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#command-maincommand)
* [@Command](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#command-maincommand)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
* [@Name](https://github.com/BreadMoirai/BreadBotFramework/wiki/8\)-Default-Values#name)
### @Command, @MainCommand
Field: `String[] keys`
Target: Method
Default Value: Name of Method
Function: `command.setKeys(annotation.value())`

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

###
Field: 
Target: 
Default Value: 
Function: 

| Annotation | Fields | Target | Default Value | Function |
|-----------------------|---------------|-------------------------|------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| `@Command` `@MainCommand` | String[] keys | Method | Method name | `command.setKeys(annotation.value())` |
| `@Name` | String name | Method | Method name | `command.setName(annotation.value())` |
| `@Group` | String group | Method, Class, Package  | Package name. If it's `command(s)`, it will be enclosing Package name. | `command.setGroup(annotation.value())` |
| `@Description` | String desc | Method | null | `command.setDescription(annotation.value())` |
| `@RequiredParameters` | int[] indices | Method | {} | ` for (int i : annotation.value()) {     command.configureParameter(i, param -> param.setRequired(true)); ` |