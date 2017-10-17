[1]: <https://github.com/DV8FromTheWorld/JDA/wiki/3)-Getting-Started>
# [Getting Started with JDA][1]

## Creating a basic Ping-Pong bot
```java
//creating the builder
BreadBotClientBuilder builder = new BreadBotClientBuilder();

//adding the command
builder.addCommand("ping", event -> event.reply("pong"));

//building the client
BreadBotClient client = builder.buildInterfaced();

JDA jda = new JDABuilder()
    ...
    .setEventManager(client.getEventManager()) 
       //this is how the builder associates with JDA
    .buildAsync();
```
