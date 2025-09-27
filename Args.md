# What are args
Args are things that you type after the command:

`/command arg1 arg2 ...`

They are very helpful, so you don't have to make different commands for every action the command should run.

# How to use
In your command, you can just add the listed section `args`:

```yaml
command:
  args:
    1: [] # Anything allowed
    2: # specified list
      - diamond
      - iron
```

# Types
Types give you more specific control about what the user can type

You can apply them by setting them as the argument:

```yaml
args:
  1: int
  2: char
```

All types available:

| Name         | Description                              | Signatures                                |
|--------------|------------------------------------------|-------------------------------------------|
| **STR**      | Anything                                 | `"str"`, `"string"`, `"any"`              |
| **CHAR**     | One singular character                   | `"char"`, `"character"`                   |
| **NUM**      | An integer / decimal number              | `"num"`, `"number"`                       |
| **INT_NUM**  | An integer number                        | `"int-num"`, `"integer-number"`           |
| **INT**      | An integer number in java int's bounds   | `"int"`, `"integer"`                      |
| **DECIMAL**  | A decimal number                         | `"decimal"`                               |
| **DOUBLE**   | A decimal number in java double's bounds | `"double"`                                |
| **BOOLEAN**  | Must equal `true` or `false`             | `"bool"`, `"boolean"`                     |

**Boolean is >v0.5**

# Add more action to it
Right now, the user won't know what args they can type.

The solution to that is [Tab](Tab)