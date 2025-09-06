# Where to use
Conditions can only be used in commands or advanced broadcast.

Here we are using Command Conditions, [Advanced Broadcast Conditions](Advanced-Broadcast#Advanced-Broadcast-Conditions) are different.

The commands Field has to be a List.

# Format
Conditions follow the Actionholder Format, so they might look different for you.

Conditions accept the [Config true values](Config#Boolean-True) as true.

Structure:
`<!condition> condition`

Also note that conditions remove all spaces, so for spaces you need to use the placeholder `space`.

Right now, there is a bit of a problem with using args in the format of `argN..` or the all placeholders that return more than one arg.
The problem is, that args are joined with a space, but conditions remove all spaces before and won't remove the argument spaces.
This might be fixed when adding placeholders with arguments.

# How to use
To make conditions effective, you put a command in the next line and it will only be run if the condition passes.

example:

```yaml
re-op:
  commands:
    - '<!condition> <player> == AdminName'
    - 'op <player>'
```

As you see, `==`, an operator is used here.
A full [list of operators](Command-Conditions#Operators) is down below.

but let's say you have 2 admins.
Then you can use the `or` / `||` operator:

```yaml
re-op:
  commands:
    - '<!condition> <player> == AdminName || <player> == Admin2'
    - 'op <player>'
```

Now the condition accepts both names.

But this Command is useless if the player is already OP, so you want to also require the player not to be op.

You can do that by using the `and` / `&&` operator.

But the operator doesn't actually apply, because you need to group the conditions:

```yaml
re-op:
  commands:
    - '<!condition> <player> == AdminName || <player> == Admin2'
    - '<!condition> <player.isOp> == false'
    - 'op <player>'
```

Now the command also requires the player to be OP to try to make the player an op again

I am aware, that this example is not really useful because permission exist, but it covers all three important cases that need to be covered.

# Operators
Here is a full list of operators:

|    Name    |     Description                   |   Compatibility   |
|------------|-----------------------------------|-------------------|
|     ==     | equals                            | String & numbers  |
|     =?=    | equals ignore case                | String & numbers  |
|     !=     | not equals                        | String & numbers  |
|     !?=    | not equals ignore case            | String & numbers  |
|     >=     | left greater than right or equals |      numbers      |
|     >=     | left lower than right or equals   |      numbers      |
|     >      | left greater than right           |      numbers      |
|     >      | left lower than right             |      numbers      |