By default, the prefix is set to the most common one `!`. Mentions are also supported as a prefix.

If one wishes to use a different unmodifiable prefix, one can use `BreadBotClientBuilder#addDefaultPrefixModule(String newPrefix)`

By supplying a [PrefixModule](https://breadmoirai.github.io/BreadBotFramework/com/github/breadmoirai/breadbot/modules/prefix/PrefixModule.html), the prefix is supplied via PrefixModule#getPrefix(Guild)
