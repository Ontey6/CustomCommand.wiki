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

# Add more action to it
Right now, the user won't know what args they can type.

The solution to that is [Tab](Tab)