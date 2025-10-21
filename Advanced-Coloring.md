# Advanced Coloring - v0.5
Advanced Coloring can be used in every kind of message; message, broadcast...

Added full component (mini-message) support.

I'll just showcase some of component's capabilities.

## Legacy Color Codes
Big con: You need to memorize random characters, and have only limited colors.

Still they are short and efficient to use,
other than mini-message which makes you type out the colors

That is the main reason they are still commonly used

You can use & or § to create these colors:

`&eHello, §bPlayer`

When using &, you can also escape them with &&:

`&e&&e &c&&c`

This plugin serializes its custom color methods to mini-message, therefore `\§a` will output an escaped `<green>`

## Legacy Hex
If you used another plugin that uses this format frequently,
you can easily use them here too.

They follow the format &#\<hex> or §#\<hex>, where \<hex> is your hex number:

`&#ff0000Red §#00ff00Green &#0000ffBlue`

They can also be escaped with &&# or §§#:

`&&#aa00ff`

## Mini Message
[Mini Message](https://docs.advntr.dev/minimessage/index.html) is a format that lets you create astonishing hex colors and gradients.

You can add simple colors like this:

`<red>` `<green>` `<blue>`

But it also supports hex:

`<#ff00ff>`

This plugin specifically also supports rgb:

`<255,100,0>` or `<0-255-0>`

This is escapable via `\<r,g,b>` or `\<r-g-b>`

Actually, this plugin translates all possibilities that to specify a color to mini-message.

Just because mini-message blocks legacy codes.

## End-Codes
You can also end colors, which is a native mini-message feature I implemented into all coloring methods.

If you have lots of decorations and different colors,
and then want to make something use the default color,
it will get messy.

```
without end codes:
&l&o&e Hello, &r&l&o World

with end codes:
&l&o&e Hello, &/e World
```

**Format**
- &/e
- §/e
- &/#ff00ff
- §/#ff00ff
- \</yellow>
- </#ff00ff>
- </255,0,255>

# Mini-Message Abbreviations - v0.5.1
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