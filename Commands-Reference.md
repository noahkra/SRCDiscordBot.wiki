# Index
* [[Notes|Commands-Reference#Notes]]
* [[How To Interpret|Commands-Reference#How-To-Interpret]]
    * [[Quick Syntax Reference|Commands-Reference#Quick-Syntax-Reference]]
* [[Commands|Commands-Reference#Commands]]
    * [[Abbrev|Commands-Reference#Abbrev-🅰️]]
    * [[AnnounceWR|Commands-Reference#AnnounceWR-🅰️]]
    * [[Commands|Commands-Reference#Commands-1]]
    * [[Donate|Commands-Reference#Donate]]
    * [[ExportSettings|Commands-Reference#ExportSettings-🅰️]]
    * [[Help|Commands-Reference#Help]]
    * [[ImportSettings|Commands-Reference#ImportSettings-🅰️]]
    * [[Link|Commands-Reference#Link-🅰️]]
    * [[MeritRole|Commands-Reference#MeritRole-🅰️]]
    * [[MessageStyle|Commands-Reference#MessageStyle-🅰️]]
    * [[Page|Commands-Reference#Page]]
    * [[PB|Commands-Reference#PB]]
    * [[Prefix|Commands-Reference#Prefix-🅰️]]
    * [[Refresh|Commands-Reference#Refresh-🅰️]]
    * [[Variables|Commands-Reference#Variables-🅰️]]
    * [[WR|Commands-Reference#WR]]
    * [[Wiki|Commands-Reference#Wiki]]

# Notes
The following notes apply to all commands:
- Commands or their arguments are not case sensitive.
- Arguments that contain one or more whitespaces will need to have these replaced with underscores (`_`) for the command to work. e.g. `Any% Glitchless` would become `Any%_Glitchless`.
- When a community is linked to a series, some commands will require a `<game*>` argument to specify which game in the series is meant.
- All of the command examples on this page assume a `!` [[prefix|Community-Settings#Command-Prefixes]].
- Commands marked by an 🅰️ are commands only usable by users with the `Administrator` or `Manage Server` permissions.

# How To Interpret
Commands are subdivided into sections: summary, usage, examples and (in some cases) notes. Examples are not included for commands without parameters, since figuring out how to use those shouldn't be too hard. In case the command has a subcommand it will be listed under these with it's own sections.

## Quick Syntax Reference
<ul>

#### A table of different types of parameters you will find in SRC Discord Bot's commands

|Parameter type|Description|
|:-:|:-|
|No brackets or braces|Type this text as shown|
|`<game*>`|A required parameter when a community has a series linked.|
|`<parameter>`|A required parameter for which you must supply an argument.|
|`[parameter...]`|A list parameter, allows for multiple arguments separated by spaces.|
|`[parameter]`|An optional parameter, these don't have to be used.|
|`<parameter|parameter>`|A required choice parameter for which you must supply an argument.|
|`<"option1"\|"option2">`|A required choice text parameter, you must pick either of these parameters seperated by a `\|` and type them as shown.|
</ul>

# Commands
## Abbrev 🅰️
<ul>

The `Abbrev` command allows communities to create custom abbreviations for their games, levels, categories or variables. This abbreviation can be used in any command referencing these games, levels, categories or variables.

### Usage
<ul>

`!abbrev <abbreviation> <game|category|level|variable=value>`
</ul>

### Example
<ul>

The following example abbreviates [Portal 2](https://www.speedrun.com/portal_2) variable `Quicksaves=No` to `nqs`.
> ```
> !abbrev nqs Quicksaves=No
</ul>

### Notes
- Abbreviations that are either bot (sub)commands, Discord channel or -user mentions, or game-, category-, level-, or variable names are not allowed to be used as an abbreviations and will result in the bot returning an error.
- A future update might add support for abbreviating a series of multiple command arguments.
</ul></ul>

### Abbrev remove 🅰️
<ul>

The `Abbrev remove` command removes an abbreviation that was added using the `Abbrev` command above.

### Usage
<ul>

`!abbrev remove <abbreviation>`
</ul>

### Example
<ul>

The following example removes the previous example's [Portal 2](https://www.speedrun.com/portal_2) abbreviation `nqs`.
> ```
> !abbrev remove nqs
</ul></ul>

&nbsp;
***

## AnnounceWR 🅰️
<ul>

The `AnnounceWR` command will allow communities to set up automatic world record announcements when a new world record has been verified.

### Usage
<ul>

> `!announceWR <game*> <category> <#Discord Channel> [level] [variables...]`
</ul>

### Example
<ul>

The following example sets up world record announcements for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category in the discord server's `#Worldrecord-Announcements` channel. For this example the server has the [Celeste&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
> ```
> !announcewr celeste any% #worldrecord-announcements
After this, the bot will continue to monitor new runs and when a new record shows up it'll announce it in `#Worldrecord-Announcements`. These announcements can be customized using the [`MessageStyle`](/noahkra/SRCDiscordBot/wiki/Commands-Reference#MessageStyle) command.
</ul></ul>

### AnnounceWR remove 🅰️
<ul>

The `AnnounceWR remove` command removes an automatic world record announcement that was set up using the `AnnounceWR` command above.

### Usage
<ul>

`!announcewr remove <game*> <category> [level] [variables...]`
</ul>

### Example
<ul>

The following example removes the previous example's world record announcement for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category. For this example the server has the [Celeste&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
> ```
> !announcewr remove celeste any%
</ul></ul>

&nbsp;
***

## Commands
<ul>

The `Commands` command, as confusing as it sounds, just posts a link to this wiki page.

### Usage
<ul>

`!commands`
</ul></ul>

&nbsp;
***

## Donate
<ul>

The `Donate` command posts a link so you can support the bot and it's creator.

### Usage
<ul>

`!donate`
</ul></ul>

&nbsp;
***

## ExportSettings 🅰️
<ul>

Using the `ExportSettings` command returns the server's Community Settings file for safe keeping or for use as a template for other servers. This settings file has all of the server's custom settings stored and can be imported again later using [`ImportSettings`](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#ImportSettings). For a syntax reference visit the wiki's [[Community Settings|Community-Settings#Settings-Syntax]] page

### Usage
<ul>

`!ExportSettings`
</ul></ul>

&nbsp;
***

## Help
<ul>

The `Help` command posts a link to the [[Getting Started|Getting-Started]] wiki page.

### Usage
<ul>

`!help`
</ul></ul>

&nbsp;
***

## ImportSettings 🅰️
<ul>

Using the `ImportSettings` command a Community Settings file can be uploaded. Uploading this file sets up all of the server's custom settings according to the variables in the file. This file can be obtained from the [`ExportSettings`](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#ExportSettings) command or can be made manually, however it is recommended to set up the community settings using the commands. For a syntax reference visit the wiki's [[Community Settings|Community-Settings#Settings-Syntax]] page.

### Usage
<ul>

`!ExportSettings` with the community settings file attached.
</ul></ul>

&nbsp;
***

## Link 🅰️
<ul>

Using the `Link game` or `Link series` command an SRC game or series can be linked to the community. Commands that query SRC leaderboard times etc. will use the linked (or in case of a `series`, specified) SRC game to do so. 

For both commands abbreviations need to be used, as search the SRC database more accurately. A game or series's abbreviation can be found in the leaderboards url and in some cases is just the full game name. For example: [Minecraft:&nbsp;Java&nbsp;Edition](https://www.speedrun.com/mc) has ``speedrun.com/mc`` as it's url, so it's abbreviation is `mc`.
</ul>

### Link game 🅰️
<ul>

### Usage
<ul>

`!link game <game abbreviation>`
</ul>

### Example
<ul>

The following example links [Super&nbsp;Meat&nbsp;Boy](https://www.speedrun.com/smb)'s leaderboards to the community. In this case the abbreviation is `smb`.
> ```
> !link game smb
</ul></ul>

### Link series 🅰️
<ul>

### Usage
<ul>

`!link series <series abbreviation>`
</ul>

### Example
<ul>

The following example links the [Meat&nbsp;Boy&nbsp;series](https://www.speedrun.com/meat_boy_series) to the community. In this case the abbreviation is `meat_boy_series`.
> ```
> !link series meat_boy_series
</ul>

### Notes
- When a series is linked to a community instead of a game, the `<game*>` argument will be required for commands that query SRC leaderboard times etc. to specify the which game in the series is meant. 
- A future update might add support for having a default game selected in a series-linked community, do that `<game*>` only needs to be specified when needed.
</ul>

&nbsp;
***

## MeritRole 🅰️
<ul>

Communities can set up automatic Discord role assignment based on leaderboard times using the `MeritRole` command.

When an SRC user with a linked Discord account gets a new verified personal best, the bot will check if this personal best meets the requirements of any of the set up merit roles. If it does the bot automatically assigns the role to the user and removes the roles corresponding to slower times<sup>1</sup>.

### Usage
<ul>

`!meritRole <game*> <category> <@discordRoleMention> <hh:mm:ss.ms> IGT|RTA`
</ul>

### Example
<ul>

The following example sets up a merit role called `Flatbed Truck` for [Clustertruck](https://www.speedrun.com/clustertruck)'s `NoUtility` category to get assigned to players that get a new pb that's faster than an `18:30 IGT`. 

*The Discord role in the example was placed in brackets&nbsp;`[]` to simulate it being mentioned, don't actually put them in your command.*
> ```
> !meritRole NoUtility [@Flatbed Truck] 00:18:30.000 IGT
</ul>

### Notes
- The bot does not set up roles, it only assigns them to users. The roles have to be set up beforehand.
- Make sure to always enter all components of the `<hh:mm:ss.ms>` parameter, even if they are zero.
- To add a merit role for having a run on the leaderboards, simply use `00:00:00.000` as the argument for the `<hh:mm:ss.ms>` parameter.
- <span/>1. `-dontremove` can be added to the back of a `MeritRole` command, making it so that the merit role doesn't get removed when a merit role with a faster time is achieved by the player.

</ul>

### MeritRole remove 🅰️
<ul>

Removes the merit role set up using the `MeritRole` command above.

### Usage
<ul>

`!meritRole remove <game*> <category> <@discordRoleMention>`
</ul>

### Example
<ul>

The following example removes the previous example's merit role called `Flatbed Truck` for [Clustertruck](https://www.speedrun.com/clustertruck)'s `NoUtility` category.

*The Discord role in the example was placed in brackets&nbsp;`[]` to simulate it being mentioned, don't actually put them in your command.*
> ```
> !meritRole remove NoUtility [@Flatbed Truck]
</ul></ul>

&nbsp;
***
