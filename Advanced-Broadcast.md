# What is advanced broadcast
Advanced broadcast, short abc functions as a normal broadcast, but gives you more options.

abc is located in a command and uses the [path specified in the config](Config#Paths).
The path defaults to `%cmd.broadcast`, just like the normal one

Different than normal broadcast, which is a Field, abc is a section with the fields inside it.

# Showcase

```yaml
command:
  broadcast:
    range: 10
    permission: ccmd.abc
    condition: '<player.isOp>'
    broadcast: 'Hello, Admin!'
```

# Range
The range that the message is broadcasted in.

type: int

# Permission
The permission the player whom the broadcast might get needs

type: String

# Broadcast
the actual broadcast sent to all players.

Placeholders are still replaced as the SENDER

type: Field

# Condition
The condition(s) that must apply to the player this might get sent to.

This condition Fields differs from the Command Conditions, Documentation down below.

type: Field

# Advanced Broadcast Conditions
these are not the same as command conditions, and actually much easier.

For this I assume you have read the [Command Conditions](Command-Conditions) documentation.

in the condition's value you just write the condition...

```yaml
condition:
  broadcast:
    condition: '<player.isSleeping>'
    broadcast: 'You are sleeping!'
```

All operators including `or` / `||` stay the same.

only `and` is slightly different.

When making condition a list, it behaves like grouping in command conditions.

```yaml
condition:
  broadcast:
    condition:
      - '<player.isSleeping>'
      - '<player.xp-levels> >= 10'
    broadcast: 'You are sleeping and have got some xp!'
```