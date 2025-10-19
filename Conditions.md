# Where to use
Conditions can only be used in commands or advanced broadcast.

Here we are using Command Conditions, [Advanced Broadcast Conditions](Advanced-Broadcast#Advanced-Broadcast-Conditions) are different.

The commands Field has to be a List.

# Format
Conditions follow the Placeholder Format (v0.5), so they might look different for you.

Conditions accept the [Config true values](Config#Boolean-True) as true.

Structure:
`<condition> condition`

Also note that conditions remove all spaces, so for spaces you need to use the placeholder `space`.

# Preconditions
Condition(s) that have to be true in order for the command to execute.

## Usage
```yaml
player-command:
  condition: '<sender.isPlayer>'
  condition-error: ''
```

# Command Conditions

## Usage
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

because of the name checking, this is very secure.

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