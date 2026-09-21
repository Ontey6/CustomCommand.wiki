Cooldowns make certain commands/sections unavailable for a certain amount of time when running it.

So if `/example` had a 10s cooldown and you ran it, you wouldn't be able to run it again for 10s.

# Cooldown logic
- As said, every command section can have it's own cooldown.
  <br>
  These don't depend on their parents' cooldowns.
  <br>
  This just means, that if you had a command `/example` and it's on cooldown for you, you could still run `/example arg1`
  
- They only apply to players, so consoles and command blocks will not have a cooldown.
  This is something I want to change.
  
- Also, cooldowns will not persists between restarts;
  after each restart, cooldowns for all players are reset to 0

# Adding a cooldown
You can specify a duration using the [duration format](Duration-Format)

Example:
```yaml
daily-reward:
  #...
  executes: #...
  cooldown: 1d # Note that this will not persist between restarts
  literal:help:
    executes: #...
```