# What is Tab
Tab is a way to make players see what args they can type.

To show it visually, '_' will be the player's cursor here:

`/command _`

Here, the player will see the tab completion that you specified for arg 1.

# How to use
In your command, add a tab section:

```yaml
command:
  tab:
    1: players # all online players
    2: # your own list
      - diamond
      - iron
```

Usually, the suggestions are dynamic, which means,
they will be hid when not matching the user input.

But you can make the always stay with the `static` prefix:

`<static>amount`

`static` follows the placeholder format.

Tab automatically gets sorted, I can't do anything against that.