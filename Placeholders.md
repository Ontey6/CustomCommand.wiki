# Placeholders
Placeholders are like variables that are replaced with something different.

## Player Placeholders

| Name                       | Description                                | Return Type    |
|----------------------------|--------------------------------------------|----------------|
| player.isOp                | Whether the player is operator             | boolean        |
| player.isSleeping          | Whether the player is sleeping             | boolean        |
| player.hasEmptyInventory   | Whether the player’s inventory is empty    | boolean        |
| player.xp-levels           | Current XP levels                          | int            |
| player.xp-cooldown         | XP cooldown                                | int            |
| player.xp-to-level         | XP needed to next level                    | int            |
| player.xp-total            | Total experience                           | int            |
| player.xp                  | Current XP progress (0.0–1.0)              | float          |
| player.health              | Current health                             | double         |
| player.max-health          | Maximum health                             | double         |
| player.uuid                | Player UUID                                | String         |
| player.saturation          | Food saturation level                      | float          |
| player.exhaustion          | Exhaustion level                           | float          |
| player.world               | Current world name                         | String         |
| player.biome               | Biome at player’s location                 | String         |
| player.flySpeed            | Flying speed                               | float          |
| player.flyingSpeed         | Alias of flySpeed                          | float          |
| player.walkSpeed           | Walking speed                              | float          |
| player.walkingSpeed        | Alias of walkSpeed                         | float          |
| player.world-uuid          | UUID of the world                          | String         |
| player.x-precise           | X coordinate (double)                      | double         |
| player.y-precise           | Y coordinate (double)                      | double         |
| player.z-precise           | Z coordinate (double)                      | double         |
| player.x                   | X coordinate (int)                         | int            |
| player.y                   | Y coordinate (int)                         | int            |
| player.z                   | Z coordinate (int)                         | int            |
| player.target-x            | Target block X or "none"                   | int/String     |
| player.target-y            | Target block Y or "none"                   | int/String     |
| player.target-z            | Target block Z or "none"                   | int/String     |
| player.target-name         | Target block type or "AIR"                 | String         |
| player.pitch               | Player pitch                               | float          |
| player.yaw                 | Player yaw                                 | float          |
| player.body-yaw            | Player body yaw                            | float          |
| player.direction           | Cardinal direction from yaw                | String         |
| player                     | Player name                                | String         |

## Console and player placeholders

| Name                       | Description                                | Return Type    |
|----------------------------|--------------------------------------------|----------------|
| sender.isPlayer            | If sender is a player                      | boolean        |
| sender.isConsole           | If sender is console                       | boolean        |
| sender.isCommandBlock      | If sender is a command block               | boolean        |
| plugin.version             | Plugin version                             | String         |
| plugin.papi-active         | Whether PlaceholderAPI is active           | boolean        |
| server-ip                  | Server IP address                          | String         |
| server                     | Server name                                | String         |
| players-online-count       | Online players count                       | int            |
| players-online             | Online players list joined by ", "         | String         |
| space                      | A single space character                   | String         |
| backslash                  | A backslash character                      | String         |
| argN (arg1)...             | The given argument                         | String         |
| argN.. (arg1..)...         | The given argument and every following one | String         |
| arg..N (arg..1)...         | The given argument and all before          | String         |
| argN..N2 (arg1..3)...      | The given arg, all before N2, and N2        | String         |
| args-length                | The amount of args                         | int            |

# Actionholders
Actionholders run something when parsed and return nothing

| Name                       | Description                                |
|----------------------------|--------------------------------------------|
| msg                        | Sends the following text to the sender     |
| broadcast                  | Broadcasts the following text              |
| reload                     | Reloads the plugin                         |