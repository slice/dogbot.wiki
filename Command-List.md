## Checks?
Checks determine who can use a command.
- `E`: Everyone can use this command!
- `O`: Only the owner of the bot can use this command!
- `M`: Moderator (special) command that needs special permissions from you and or the bot. Check the "Notes" column.

## Usage?
Usage tells you how to use the command, obviously. If the column is blank, then it means
that it takes nothing, just call the command by itself (type the name in chat)!

## Commands

| Checks | Usage | Description | Notes/Aliases |
|:------:|-------|-------------|---------------|
| E | `d?about` | Shows generic information about me, and who made me. |
| E | `d?command_list` | Gives you a link to this page! |
| O | `d?update` | Updates my code from GitHub and restarts the bot. |
| E | `d?github` | Shows Dogbot's GitHub link. |
| E | `d?oauth` | Shows my OAuth (invite) link. | `d?invite`
| O | `d?stats` | Shows how many servers, channels, members I can see, and my uptime. |
| O | ``d?eval `<code>` `` | Evaluates a Python expression. Needs backticks. |
| E | `d?ping` | Ping! |
| E | `d?prefixes` | Shows my command prefixes. |
| O | `d?reload <name>` | Reloads an extension. |
| O | `d?restart` | Restarts the bot. | | `d?reboot`
| O | `d?shutdown` | Turns off the bot. | | `d?[poweroff,die,getout]`
| E | `d?dogfact` | Shows you a dog fact! |
| E | `d?shibe` | Shows you a magnificent Shiba Inu! |
| E | `d?wacky [someone=yourself]` | Glitches your (or someone else's) avatar into something special. |
| M | `d?attentionseek [replace=💩]` | Replaces people whose nicknames start with `!`. | You need the "Manage Server" perm. The bot needs the "Manage Nicknames" perm.
| E | `d?avatar [someone=yourself]` | Shows someone's avatar. |
| E | `d?calc <expression>` | Evaluates a simple math expression. |
| E | `d?earliest` | Shows who in this server was the earliest to join Discord. |
| E | `d?joined [someone=yourself]` | Shows when someone joined this server, and Discord. |
| E | `d?pick <choice>, [choice], ...` | Randomly picks from your choices. | `d?[random,choose]`
| E | `d?anime <search>` | Searches for anime.
| E | `d?urban <query>` | Searches for Urban Dictionary definitions.

### Moderation commands

Because Moderation commands are complex, they require their own section. **In order for these commands to work, you must be considered a "dog moderator". See [Moderators](https://github.com/sliceofcode/dogbot/wiki/Moderators) for more information.**

#### `d?mute <someone> <time>`

You can use this command to temporarily mute someone. The time parameter of the command allows you to specify the amount of time that the person has been muted, and it uses [human time](https://github.com/sliceofcode/dogbot/wiki/Human-time). If `unmute_announce` is set, then when the person is eventually unmuted, their unmute will be announced in the channel that the moderator has run `d?mute` in. If you don't want to exclude any channels, just specify "none". For more information, see [Configuration](https://github.com/sliceofcode/dogbot/wiki/Configuration).

The bot also needs the `Manage Roles` permission.

#### `d?unmute <someone>`

Unmutes someone immediately. If they are on a `d?mute` timer, it is cancelled immediately. The bot also needs the `Manage Roles` permission.

#### `d?purge <n>`

Purges the last `<n>` messages. The command message you sent will be deleted, too.

#### `d?mute_setup`

Sets up the "Muted" role if it doesn't exist, and sets up channel overrides for all channels. By default, the channel overrides deny the `Send Messages` permission for all channels.

If you wish to deny the `Read Messages` permission if someone is muted, ensure that `mutesetup_disallow_read` is set before running `d?mute_setup`. If it is set, then you will be prompted for a list of channels that will not have `Read Messages` denied, but still have `Send Messages` denied. This is because some useful channels such as `#announcements` still deserve to be read, for example.

For even more information on this topic, run `d?help mute_setup`. The mute setup process is detailed. **Be sure to read everything.**

The bot also needs the `Manage Roles` and `Manage Roles` permissions.

#### `d?kick <someone>`

**THIS COMMAND IS SPECIAL** and you do not need to be considered a "Dog Moderator". However, you **and the bot** must have the `Kick Members` permission.

Kicks someone from the server.

#### `d?ban <someone>`

**THIS COMMAND IS SPECIAL** and you do not need to be considered a "Dog Moderator". However, you **and the bot** must have the `Ban Members` permission.

Bans someone from the server.

#### `d?vanity <name>`

Creates a vanity role. A vanity role is a role that has no special permissions (no permissions at all, the member inherits their permissions from @everyone).

#### `d?block <someone>`

Blocks someone from your channel by creating a permission overwrite. Any existing permission overwrite will be retained.

#### `d?unblock <someone>`

Unblocks someone from your channel by modifying their permission overwrite. Any other permission overwrite properties that weren't related to the block will be retained.

#### `d?modlog_setup`

See [Moderator Log](https://github.com/sliceofcode/dogbot/wiki/Moderator-Log).

#### `d?enable <name>`

Enables a command in this server.

#### `d?disable <name>`

Disables a command in this server.

### Configuration commands

**All of these commands require the `Manage Server` permission in your server.** See [Configuration](https://github.com/sliceofcode/dogbot/wiki/Configuration) for more help regarding server-specific configuration.

`d?config` is equivalent to `d?cfg` (they are aliases)

| Checks | Usage | Description | Notes/Aliases |
|:------:|-------|-------------|---------------|
| M | d?config get <key> | Views the value of a configuration key in this server.
| M | d?config is_set <key> | Checks if a configuration key is set in this server.
| M | d?config list | Lists all set configuration keys in this server.
| M | d?config permitted | Lists permitted configuration keys.
| M | d?config remove <key> | Removes a set configuration key in this server.
| M | d?config set <key> [value=on] | Sets a configuration key in this server.

### Feedback Commands

| Checks | Usage | Description | Notes/Aliases |
|:------:|-------|-------------|---------------|
| E | d?feedback submit <hello, ...>` | Submits feedback. | This command will not work (or show) if feedback is disabled globally.
| O | d?feedback block <someone> | Blocks someone from submitting feedback.
| O | d?feedback unblock <someone> | Unblocks someone from submitting feedback.
| O | d?feedback delete <feedback_id> | Deletes a feedback.
| O | d?feedback from <someone> | Shows all feedback from someone.
| O | d?feedback purge <someone> | Deletes all feedback from a specific person.
| O | d?feedback recent [n=5] | Shows recent feedback.
| O | d?feedback respond <someone> hello... | Responds to someone's feedback.
| O | d?feedback stats | Shows feedback statistics.