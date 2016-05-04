Basic commands:
```
> cmd arg1 arg2
```

Comments start with an octothorpe (#) and continue to the end of the line:
```
> # This is a comment
```

Variables:
```
> n = 2
> s = "abc"
```

Return value:
```
> rv = cmd arg1 arg2
```

Commands end at newline or semicolon:
```
cmd1
cmd2; cmd3
```

A backslash continues a command on the following line:
```
> cmd1 arg1 \
arg2
```

Parenthesis can be used to delimit commands:
```
> (cmd1 arg1 arg2)
> cmd1 (cmd2 cmd2_arg1 cmd2_arg2) cmd1_arg2 # return value of cmd2 is first argument of cmd1
```