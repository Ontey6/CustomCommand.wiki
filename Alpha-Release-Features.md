# About
Alpha release features are features, that are still in alpha development and can either only be downloaded from git-hub or aren't even accessible yet.

# Advanced Coloring - v0.5
Added full component (mini-message) support.

I'll just showcase some of component's capabilities.

## Legacy Color Codes
You need to memorize random characters, and have only limited colors.

Still they are short and efficient to use,
other than mini-message which makes you type out the colors

That is the main reason they are still commonly used

You can use & or § to create these colors:

`&eHello, §bPlayer`

When using &, you can also escape them with &&:

`&e&&e &c&&c`

But because the § codes are standardized in even vanilla minecraft, they are inescapable.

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

`<255,100,0>`

Actually, this plugin translates all possibilities that to specify a color to mini-message.

Just because mini-message blocks legacy codes.

# Argument Tab
Sets the tab to reflect the args

Copy all args with

```yaml
tab: args
```

Or just single arguments

```yaml
tab:
  1: args
  2: players
```