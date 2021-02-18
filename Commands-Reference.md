## Index
* [Notes](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Notes)
* [How To Interpret](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#How-To-Interpret)
### Commands:
* [Abbrev](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Abbrev)
* [AnnounceWR](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#AnnounceWR)
* [Commands](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Commands)
* [Donate](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Donate)
* [ExportSettings](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#ExportSettings)
* [Help](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Help)
* [Link](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Link)
* [MeritRole](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#MeritRole)
* [MessageStyle](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#MessageStyle)
* [Page](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Page)
* [PB](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#PB)
* [Prefix](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Prefix)
* [Refresh](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Refresh)
* [Variables](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Variables)
* [WR](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#WR)
* [Wiki](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Wiki)

## Notes
The following notes apply to all commands:
- At the moment argument order for commands doesn't matter, however this might change in a future version if it is found to be problematic.
- Commands or their arguments are not case sensitive.
- Games, levels, categories and variables that contain one or more whitespaces will need to have these replaced with underscores (`_`) for the command to work. e.g. `Any% Glitchless` would become `Any%_Glitchless`.
- When a community is linked to a series, some commands will require a `<game*>` argument to specify which game in the series is meant. **This argument always needs to be provided first.**
- All of the command examples on this page assume a `!` [prefix](https://github.com/noahkra/SRCDiscordBot/wiki/prefixes).

## How To Interpret
Commands are subdivided in subsections: a summary, syntax usage, examples and in some cases notes. Subcommands have their own sections with these subsections.

### Quick Syntax Reference
|Parameter type|Description|
|:-------------|:----------|
|No brackets or braces|Type this text as shown|
|`<game*>`|A required parameter when a community has a series linked.|
|`<parameter>`|A required parameter foro which you must supply an argument.|
|`<parameter...>`|A list parameter, these can be repeated multiple times separated by spaces.|
|`[parameter]`|An optional parameter, these don't have to be used.|
|`parameter\|parameter` `<parameter\|parameter>` etc.|A parameter separated by a `\|` in combination with one of the previous types presents a choice , meaning they're the same as the normal parameter but you must choose one of the options specified|

***
# Commands

# Abbrev
> The `Abbrev` command allows communities to create custom abbreviations for their games, levels, categories or variables. This abbreviation can be used in any command referencing these games, levels, categories or variables.

### Usage
> `!abbrev <abbreviation> <game|category|level|variable=value>`

### Example
> The following example abbreviates [Portal 2](https://www.speedrun.com/portal_2) variable `Quicksaves=No` to `nqs`.
> ```
> !abbrev nqs Quicksaves=No
> ```
> Expected bot reply:
> ```
> SRCDiscordBot: Successfully added nqs as an abbreviation for Quicksaves=No.
> ```

### Notes
> - Abbreviations that are either bot (sub)commands or arguments, or game, category, level, or variable names are not allowed to be used as an abbreviations and will result in the bot returning an error.

## Abbrev remove
> The `Abbrev remove` command removes an abbreviation that was added using the [`Abbrev`](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#Abbrev) command.

### Usage
> `!abbrev remove <abbreviation>`

### Example
> The following example removes the previous example's [Portal 2](https://www.speedrun.com/portal_2) abbreviation `nqs`.
> ```
> !abbrev remove nqs
> ```
> Expected bot reply:
> ```
> SRCDiscordBot: Removed the nqs abbreviation.
> ```



***



# AnnounceWR
> The `AnnounceWR` command will allow communities to setup automatic world record announcements when a new world record has been verified.

### Usage
> `!announceWR <game*> <category> <#Discord Channel> [level] [variables...]`

### Example
> The following example sets up world record announcements for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category in the discord server's `#Worldrecord-Announcements` channel. For this example the server has the [Celeste&nbsp;game&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
> ```
> !announcewr celeste any% #worldrecord-announcements
> ```
> Expected bot reply:
> ```
> SRCDiscordBot: Successfully added world record announcement for Celeste Any% in #Worldrecord-Announcements.
> ```
> After this, the bot will continue to monitor new runs and when a new record shows up it'll announce it in `#Worldrecord-Announcements`. These announcements can be customized using the [`MessageStyle`](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#MessageStyle) command.

## AnnounceWR remove
> The `AnnounceWR remove` command removes an automatic world record announcement that was setup using the [AnnounceWR](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#AnnounceWR) command.

### Usage
> `!announcewr remove <game*> <category> [level] [variables...]`

### Example
> The following example removes the previous example's world record announcement for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category. For this example the server has the [Celeste&nbsp;game&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
> ```
> !announcewr remove celeste any%
> ```
> Expected bot reply:
> ```
> SRCDiscordBot: Removed world record announcements for Celeste Any%.
> ```



***



# Commands
> The `Commands` command, as confusing as it sounds, only posts a link to this wiki page.

### Usage
> `!Commands`

### Example
> ```
> !commands
> ```
> Expected bot reply: 
> ```
> SRCDiscordBot: Here is a link to the command reference: https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference.
> ```
> *Was that really necessary?*

