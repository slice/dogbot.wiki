## General
### `d?about`
Shows information about me, like my Python version, current git revision, and who made me.

### `d?command_list`
Gives you a link to my command page.

### `d?github`
#### Aliases
- `d?source`

Shows my GitHub link, which contains my source code.

### `d?invite`
#### Aliases
- `d?oauth`

Shows my invite (OAuth) link.

### `d?poll  <conclude_on_votes> <title> <choices...>`
Creates a poll. The `conclude_on_votes` parameter specifies how many votes are required until the poll ends.

### `d?say <text>`
Makes the bot say something.

### `d?rps <opponent>`
Plays rock, paper, scissors with somebody.

### `d?rps exclude`
Excludes yourself from RPS games. If people pester you with RPS games, run this command so that people may no longer challenge you in RPS.

### `d?rps include`
Includes yourself in RPS games. Does the opposite of `rps exclude`.

### `d?stats`
Shows my statistics, like how many channels, servers, and server members I can see.

### `d?ping`
Replies with "Pong!" Mostly just used to check if the bot is online and functioning correctly.

### `d?prefixes`
Shows all of the command prefixes that you can use.

### `d?wacky [someone=yourself]`
Glitches/color shifts someone's avatar badly.

### `d?jumbo <:customemojihere:>`
Enlarges a custom emoji.

### `d?google <query>`
#### Aliases
- `d?goog`
- `d?g`

Searches Google.

### `d?avatar [someone=yourself]`
Gives you a link to/shows you someone's avatar.

### `d?calc <expression>`
Evaluates a simple math expression.

#### Examples
- `d?calc 1 + 1`: Evaluates `1 + 1`.
### `d?earliest`
Shows you who in this server was the earliest to join Discord.

### `d?joined [someone=yourself]`
Shows you when someone joined this server, and when they registered on Discord.

### `d?pick`
#### Aliases
- `d?random`
- `d?choose`

Randomly picks from your choices.

### `d?jisho <word/phrase>`
Searches Jisho (Japanese dictionary) for word definitions.

### `d?anime <query>`
Searches MyAnimeList for anime. If multiple anime are found, you will be prompted to pick from a list.

### `d?remind <humantime> <text>`
Reminds you after a certain amount of time.

### `d?urban <query>`
Searches UrbanDictionary for word definitions.

The first definition found is shown, along with an example and its amount of thumbs up and thumbs down.

## Tagging
### `d?tag <name> [value]`
Creates, views, or overwrites a server-specific tag. See [Tagging](https://github.com/sliceofcode/dogbot/wiki/Tagging).

#### Examples
- `d?tag information This is generic information.`: Creates a tag named `information` with the content "This is generic information."

- `d?tag hello Hello!`: Creates a tag named `hello` with the content "Hello!"

### `d?tag delete <name>`
#### Aliases
- `d?tag remove`
- `d?tag rm`
- `d?tag del`

**You need:** to be able to touch that tag

Deletes a server-specific tag. See [Tagging](https://github.com/sliceofcode/dogbot/wiki/Tagging).

#### Examples
- `d?tag delete name`: Deletes a tag named `name`.
### `d?tag info <name>`
#### Aliases
- `d?tag about`

Views information about a server-specific tag. See [Tagging](https://github.com/sliceofcode/dogbot/wiki/Tagging).

#### Examples
- `d?tag info name`: Shows information about a tag named `name`.
### `d?tag markdown <name>`
#### Aliases
- `d?tag raw`

Views the raw Markdown content of a tag.

#### Examples
- `d?tag markdown name`: Shows the raw Markdown content of a tag named `name`.
## Moderation
### `d?attentionseek [replace=poop emoji]`
**You need:** Manage Server

**Bot needs:** Manage Nicknames

Replaces people whose names start with !, also known as attention seekers because having ! as your name makes you appear at the top of member lists.

### `d?mute <someone> <time>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Roles

You can use this command to temporarily mute someone. The time parameter of the command allows you to specify the amount of time that the person will spend muted, and it uses [human time](https://github.com/sliceofcode/dogbot/wiki/Human-time). If unmute_announce is set, then when the person is eventually unmuted, their unmute will be announced in the channel that the moderator has run d?mute in. For more information, see [Configuration](https://github.com/sliceofcode/dogbot/wiki/Configuration).

### `d?unmute <someone>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Roles

Unmutes a muted member prematurely.

### `d?purge <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages. The command message you sent will be deleted, too.

### `d?purge by <who> <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages from a specific person.

### `d?purge bot <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages from bots.

### `d?purge attachments <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages containing attachments.

### `d?purge embeds <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages containing embeds.

### `d?purge dog <n>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages, Read Message History

Deletes the last `<n>` messages from Dogbot.

### `d?who_kicked <user>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** View Audit Logs

Checks the audit log for who kicked a user.

You may only specify the ID of a user, or their username and DiscordTag. The latter looks like `slice#0594`.

### `d?who_banned <user>`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** View Audit Logs

Checks the audit log for who banned a user.

You may only specify the ID of a user, or their username and DiscordTag. The latter looks like `slice#0594`.

### `d?mute_setup`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Messages

Sets up the "Muted" role if it doesn't exist, and sets up channel overrides for all channels. By default, the channel overrides deny the `Send Messages` permission for all channels.

If you wish to deny the `Read Messages` permission if someone is muted, ensure that `mutesetup_disallow_read` is set before running `d?mute_setup`. If it is set, then you will be prompted for a list of channels that will not have `Read Messages` denied, but still have `Send Messages` denied. This is because some useful channels such as `#announcements` still deserve to be read, for example.

For even more information on this topic, run `d?help mute_setup`. The mute setup process is detailed. **Be sure to read everything.**

### `d?kick`
**You need:** Kick Members

**Bot needs:** Kick Members

Kicks someone from the server.

### `d?ban [days_delete=0]`
**You need:** Ban Members

**Bot needs:** Ban Members

Bans someone.

### `d?vanity <name>`
**You need:** Manage Roles

**Bot needs:** Manage Roles

Creates a vanity role. A vanity role is a role that has no special permissions (no permissions at all, the member inherits their permissions from @everyone).

### `d?block`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Roles

Blocks someone from your channel by creating a permission overwrite. Any existing permission overwrite will be retained.

### `d?unblock`
**You need:** [Dog Moderator](https://github.com/sliceofcode/dogbot/wiki/Moderators)

**Bot needs:** Manage Roles

Unblocks someone from your channel by modifying their permission overwrite. Any other permission overwrite properties that weren't related to the block will be retained.

### `d?modlog_setup`
**You need:** Manage Server

**Bot needs:** Manage Channels

See [Moderator Log](https://github.com/sliceofcode/dogbot/wiki/Moderator-Log).

### `d?enable <command>`
**You need:** Dogbot Moderator

Enables a Dogbot command in this server.

### `d?disable <command>`
**You need:** Dogbot Moderator

Disables a Dogbot command in this server.

## Configuration
### `d?config get <key>`
**You need:** Manage Server

Shows you the value of a configuration key in this server.

### `d?config is_set <key>`
**You need:** Manage Server

Tells you if a configuration key is set in this server.

### `d?config remove <key>`
**You need:** Manage Server

Removes a set configuration key in this server.

### `d?config set <key> [value=on]`
**You need:** Manage Server

Sets a configuration key in this server.

### `d?config list`
**You need:** Manage Server

Shows you the list of set configuration keys in this server.

### `d?config permitted`
**You need:** Manage Server

Shows you the list of permitted configuration keys.

