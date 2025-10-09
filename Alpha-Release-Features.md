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
gamemode:
  command: gm
  signatures:
    abbreviated:
      regex: '0|1|2|s|c|a|sp|spec'
      command:
        commands:
          - 
```

Right now, tab isn’t effected by this and will always use the default command's one