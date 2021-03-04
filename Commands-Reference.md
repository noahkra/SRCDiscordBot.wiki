# Index
* [[Notes|Commands-Reference#Notes]]
* [[How To Interpret|Commands-Reference#How-To-Interpret]]
    * [[Quick Syntax Reference|Commands-Reference#Quick-Syntax-Reference]]
* [[Commands|Commands-Reference#Commands]]
    * [[Abbrev|Commands-Reference#Abbrev]]
    * [[AnnounceWR|Commands-Reference#AnnounceWR]]
    * [[Commands|Commands-Reference#Commands-1]]
    * [[Donate|Commands-Reference#Donate]]
    * [[ExportSettings|Commands-Reference#ExportSettings]]
    * [[Help|Commands-Reference#Help]]
    * [[ImportSettings|Commands-Reference#ImportSettings]]
    * [[Link|Commands-Reference#Link]]
    * [[MeritRole|Commands-Reference#MeritRole]]
    * [[MessageStyle|Commands-Reference#MessageStyle]]
    * [[Page|Commands-Reference#Page]]
    * [[PB|Commands-Reference#PB]]
    * [[Prefix|Commands-Reference#Prefix]]
    * [[Refresh|Commands-Reference#Refresh]]
    * [[Variables|Commands-Reference#Variables]]
    * [[WR|Commands-Reference#WR]]
    * [[Wiki|Commands-Reference#Wiki]]

# Notes
The following notes apply to all commands:
- At the moment argument order for commands doesn't matter, however this might change in a future version if it is found to be problematic.
- Commands or their arguments are not case sensitive.
- Games, levels, categories and variables that contain one or more whitespaces will need to have these replaced with underscores (`_`) for the command to work. e.g. `Any% Glitchless` would become `Any%_Glitchless`.
- When a community is linked to a series, some commands will require a `<game*>` argument to specify which game in the series is meant. **This argument always needs to be provided first.**
- All of the command examples on this page assume a `!` [[prefix|prefixes]].

# How To Interpret
Commands are subdivided into sections: summary, usage, examples and (in some cases) notes. Examples are not included for commands without parameters, since figuring out how to use those shouldn't be too hard. In case the command has a subcommand it will be listed under these with it's own sections.

## Quick Syntax Reference
<ul>

|Parameter type|Description|
|:-------------|:----------|
|No brackets or braces|Type this text as shown|
|`<game*>`|A required parameter when a community has a series linked.|
|`<parameter>`|A required parameter for which you must supply an argument.|
|`<parameter...>`|A list parameter, allows for multiple arguments separated by spaces.|
|`[parameter]`|An optional parameter, these don't have to be used.|
|`parameter\|parameter` `<parameter\|parameter>` etc.|A parameter separated by a `\|` in combination with one of the previous types presents a choice , meaning they're the same as the normal parameter but you must choose one of the options specified|
</ul>

# Commands
## Abbrev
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
- Abbreviations that are either bot (sub)commands or arguments, or game, category, level, or variable names are not allowed to be used as an abbreviations and will result in the bot returning an error.
</ul></ul>

## Abbrev remove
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
> ```
</ul></ul>

&nbsp;
***

## AnnounceWR
<ul>

The `AnnounceWR` command will allow communities to setup automatic world record announcements when a new world record has been verified.

### Usage
<ul>

> `!announceWR <game*> <category> <#Discord Channel> [level] [variables...]`
</ul>

### Example
<ul>

The following example sets up world record announcements for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category in the discord server's `#Worldrecord-Announcements` channel. For this example the server has the [Celeste&nbsp;game&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
> ```
> !announcewr celeste any% #worldrecord-announcements
After this, the bot will continue to monitor new runs and when a new record shows up it'll announce it in `#Worldrecord-Announcements`. These announcements can be customized using the [`MessageStyle`](/noahkra/SRCDiscordBot/wiki/Commands-Reference#MessageStyle) command.
</ul></ul>

## AnnounceWR remove
<ul>

The `AnnounceWR remove` command removes an automatic world record announcement that was setup using the `AnnounceWR` command above.

### Usage
<ul>

`!announcewr remove <game*> <category> [level] [variables...]`
</ul>

### Example
<ul>

The following example removes the previous example's world record announcement for [Celeste](https://www.speedrun.com/celeste)'s `Any%` full-game category. For this example the server has the [Celeste&nbsp;game&nbsp;series](https://www.speedrun.com/celeste_series) linked, so `<game*>` needs to be specified.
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

## ExportSettings
<ul>

Using `ExportSettings` a user with `Administrator` or `Manage Server` permissions can request the server's settings file for safe keeping or for use as a template for other servers. This settings file has all of the server's custom settings stored and can be imported again later using [`ImportSettings`](https://github.com/noahkra/SRCDiscordBot/wiki/Commands-Reference#ImportSettings). 

### Usage
<ul>

`!donate`
</ul></ul>
