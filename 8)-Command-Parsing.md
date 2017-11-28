How the parser here works is that it will separate arguments on whitespace, unless it is enclosed by a pair of quotes or backticks.
For example
`"!key arg1 arg2 "arg3 also arg3" arg 4"`
is parsed to

| Prefix    | "!"                                        |
| Key | "key" |
| Arguments | {"arg1", "arg2", "arg3 also arg3", "arg4"} |