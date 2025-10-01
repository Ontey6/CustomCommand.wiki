# About
Alpha release features are features, that are still in alpha development and can either only be downloaded from git-hub or aren't even accessible yet.

# Mini-Message Abbreviations - v0.6
everyone likes mini-message, but the click events are really lengthy.

So I added some abbreviations for them:

|   Abbreviation   |          Replacement           |       Description           |
|------------------|--------------------------------|-----------------------------|
| `<cmd:%arg>`     | <click:run_command:%arg>       | Run the command %arg        |
| `<suggest:%arg>` | <click:suggest_command:%arg>   | Suggest the command %arg    |
| `<copy:%arg>`    | <click:copy_to_clipboard:%arg> | Copy the text %arg          |
| `<url:%arg>`     | <click:open_url:%arg>          | Opens the url %arg          |
| `<uurl:%arg>`    | \<u><u><click:open_url:%arg>       | Same as url, but underlined |

They can all be escaped with \<tag> ( e.g. `\<url:modrinth.com/plugin/ccmd/version/0.5>` )

Also, all of them have ending tags: `</tag-name>` ( e.g. `</cmd>`

They all follow this format: `< name splitter quote input quote >`

The splitter is optional when using quotes can be of any of these chars: `+ : ; , = -`

The quotes HAVE TO BE THE SAME, are optional and can be: `" '`

The input may not contain right angle brackets (`>`) or, if unquoted, also no whitespaces (`\s \t \r`)

Here is the regex that it uses:

```regex
# With Quotes
(?<!\\)<name[+:;,=-]?(["'])([^>]+)\1>
<click:run_command:$1$2$1>

# Without Quotes
(?<!\\)<name[+:;,=-]([^>\s]+)>
<click:run_command:$1>

# Ending Tags
(?<!\\)</name>
</click:run_command>

# Escaped (With Quotes, Without Quotes, Ending Tags)
\\<(cmd|suggest|copy|url|uurl)([+:;,=-])?(["'])([^>]+)\1>
<$1$2$3$4$3>

\\<(cmd|suggest|copy|url|uurl)([+:;,=-])([^>\s]+)>
<$1$2$3>

\\</(cmd|suggest|copy|url|uurl)>
</$1>
```

If you spot any error, feel free to leave a comment on bukkit, spigot...

# Fixed Coloring - v0.6
**Changes:**
- Added escaping to all coloring methods
- made legacy colors escapable with \&e too rather than just &&e
- allow spaces in <r,g,b>: <_r,_g,\_b\_> (underscores are possible spaces)

# Updater Join Message
Now sends a message to OP's who join.