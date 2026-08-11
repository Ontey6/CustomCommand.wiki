# Getting Started
This is a guide for getting started with Version 2.0 and above.

## Download plugin
Download the plugin from [Modrinth](https://modrinth.com/plugin/ccmd) and put it into your `/plugins/` folder.

Then, start your server.
Almost immediately when the server starts, a `CustomCommand` folder is created in `/plugins/`.

## Command Files
In `CustomCommand`, there is a `commands` folder.
In there, you can create YAML (`.yml`) files with custom commands.
You may structure the command files by putting them in sub-folders of the `commands` folder.
That just means that `commands/economy-commands/vault.yml` would be recognized as a command file.

## Looking at the examples
When the `commands` folder is newly created, a command file called `examples.yml` is added.
This file contains some examples of commands you can create with the plugin.
You can look at them to find out some things about the commands quickly.

## Creating your own commands
When you've either looked at the examples or the wiki, you can create your own command.
It is recommended that you don't create your own commands in `examples.yml`, but rather create your own command file and create it in there.