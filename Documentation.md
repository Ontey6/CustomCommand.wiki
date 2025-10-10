# Documentation
Here rests the precise data 

# Fields
Fields are keys in the YAML file that can be either a String or List.

In code, they are Lists, and when the YAML returns a String, they are stored as a singleton list.

Source code v2.0:

```java
@NotNull
public static List<String> getField(YamlConfiguration config, String path) {
   return !config.isList(path) && config.isSet(path) // empty list if not set
     ? config.getString(path)
     : getList(config, path);
}
```

# Stringed Lists
Stringed Lists are lists that stringify different types in a YAML list.
For Example, having a list `[true, 0, yes]` will be taken literally as a String instead of having a null value because it is interpreted as a boolean or integer.

Source code 0.2:
```java
public static List<String> getList(YamlConfiguration config, String path) {
   List<String> out = new ArrayList<>();
   List<?> list = config.getList(path);
   if(list == null || list.isEmpty())
      return out;
   for(Object obj : list)
      out.add(obj == null ? "" : obj.toString());
   return out;
}
```

# Messages
The message is sent to only the sender upon execution.

type: Field

reloadable & hotswappable: true

default: none

# Broadcasts
The broadcast is sent to all players on the server, including the sender, upon execution.

type: Field

reloadable & hotswappable: true

default: none

# Commands
The Commands are run / dispatched as the sender upon execution.

type: Field

reloadable & hotswappable: true

default: none

# Aliases
The aliases the command has; Other commands that do the same as the original one.

type: Field

reloadable: false

default: none

# Args
The Arguments the player has to specify after the command.

type: Field

reloadable & hotswappable: true

default: strict 0 ( no args allowed )

# Permission
The permissions a player needs to run that command.

type: String

reloadable: false

default: `Config.DEFAULT_PERMISSION`

# Requires-Permission
Determines whether players need a command to run the command.

type: boolean

reloadable: false

default: true

# Description
Sets the permission of the command; The description is shown in help and should describe what the command does and what it's used for.

type: Field

reloadable: false

default: `Config.DEFAULT_DESCRIPTION`

# Usage
Sets the usage of the command; The usage is shown in the help and should be a combined signature of that command.

type: Field

reloadable: false

default: `Config.DEFAULT_USAGE`

# Advanced Broadcast
Controls the advanced broadcast, that adds more options to broadcast.

type: section

reloadable & hotswappable: true

default: none

# Namespace
The namespace the command is registered under; The namespace has an extra namespaced command: 'namespace:command'.

type: String

reloadable: false

default: `Config.DEFAULT_NAMESPACE`

# Tab
The tab completer for each argument position; It controls the list that is shown when pressing `TAB` in chat when having the command typed.

type: section

reloadable & hotswappable: true

default: `Command#NO_TAB`

# No Tab
The tab completer that is shown when there is no custom tab.

type: enum (players, none) or Field

reloadable & hotswappable: true

default: players