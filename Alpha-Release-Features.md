# About
Alpha release features are features, that are still in alpha development and can either only be downloaded from git-hub or aren't even accessible yet.

# Command Signatures
A more convenient way of setting args by using regex.

## Usage
```yaml
ccmd-with-signatures:
  signatures:
    economy: # name doesn’t matter
      regex: 'eco|economy add|remove|set'
      command:
        message: 'Operation: &e<arg2>'
        commands: 'eco <arg2> <player>'
    message: # actually a bad example but now I already wrote it
      regex: 'msg|message [^\s]+ .*'
      command:
        commands: 'minecraft:tellraw <arg1> “<arg2..>”'
        message: '&e<player> >> <arg1> &f-&8<arg2..>'

# also highly recursive
gamemode:
  aliases: gm
  signatures:
    Main:
      regex: '(survival|creative|adventure|spectator)( \S+)?'
      command:
        condition: '<sender.isPlayer> || <args-length> == 2'
        condition-error: '&cNo player specified!'
        message: '&aChanged your gamemode to &e<arg1>'
        commands: 'minecraft:gamemode <arg1> $(<args-length> == 1 ? <player> : <arg2>)'
    Short:
      regex: '(0|1|2|s|c|a|sp|spec) \S{3,16}'
      command:
        commands:
          - '<condition> <arg1> == 0 || <arg1> == s'
          - 'customcommand:gamemode survival <arg2>'
          - '<condition> <arg1> == 1 || <arg1> == c'
          - 'customcommand:gamemode creative <arg2>'
          - '<condition> <arg1> == 2 || <arg1> == a'
          - 'customcommand:gamemode adventure <arg2>'
          - '<condition> <arg1> == sp || <arg1> == spec'
          - 'customcommand:gamemode spectator <arg2>'
    Short-player:
      regex: '0|1|2|s|c|a|sp|spec'
      command:
        condition: '<sender.isPlayer>'
        condition-error: '&cNo player specified!'
        commands: 'customcommand:gamemode <arg1> <player>'
```

Right now, tab isn’t effected by this and will always use the default command's one

# Warmup and cooldown
Warmups are a delay the command is run after.