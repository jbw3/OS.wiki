### Basic Commands

Spaces separate arguments:
```
>>> cmd arg1 arg2
```

Commands end at a newline or semicolon:
```
>>> cmd1
>>> cmd2; cmd3
```

A backslash continues a command on the following line:
```
>>> cmd1 arg1 \
... arg2
```

Parenthesis can be used to delimit commands:
```
>>> (cmd1 arg1 arg2)
```

In the following examples, the return value of `cmd2` is the first argument of `cmd1`:
```
>>> cmd1 (cmd2)
>>> cmd1 (cmd2 arg1.1 arg1.2) arg2.1
```

A backslash escapes the following character.
In the following example, the command has three arguments: "(", "\", and "Hello world"
```
>>> cmd \( \\ Hello\ world
```

### Comments

Comments start with an octothorpe (#) and continue to the end of the line:
```
>>> # This is a comment
```

### Variables

Set variables with the equals sign.
Variables can be integers, floats, or strings.
*Should arguments without quotes still be considered strings?*
```
>>> i = 2
>>> f = 2.5
>>> s = "abc"
```

Access variables with the dollar sign ($):
```
>>> cmd $n $s
```

### Return Values

```
>>> rv = cmd arg1 arg2
```