### Checks?
Checks determine who can use a command.
- `E`: Everyone can use this command!
- `O`: Only the owner can use this command!

### Usage?
Usage tells you how to use the command, obviously. If the column is blank, then it means
that it takes nothing, just call the command by itself (type the name in chat)!

### Commands

| Checks | Name | Usage | Description | Aliases |
|:------:|------|-------|-------------|---------|
| E | d?about | | Shows generic information about me, and who made me. |
| E | d?github |  | Shows Dogbot's GitHub link. |
| E | d?oauth | | Shows my OAuth (invite) link. | `d?invite`
| O | d?stats | | Shows how many servers, channels, members I can see, and my uptime. |
| O | d?eval | ``d?eval `<code>` `` | Evaluates a Python expression. |
| E | d?ping | | Ping! |
| E | d?prefixes | | Shows my command prefixes. |
| O | d?reload | `d?reload <name>` | Reloads an extension. |
| O | d?restart | | Restarts the bot. **Might not work.** | | `d?reboot`
| O | d?shutdown | | Turns off the bot. | | `d?[poweroff,die,getout]`

#### Feedback Commands

| Checks | Name | Usage | Description | Aliases |
|:------:|------|-------|-------------|---------|
| E | d?feedback submit | `d?feedback submit <hello, ...>` | Submits feedback.
| O | d?feedback block | `d?feedback block <someone>` | Blocks someone from submitting feedback.
| O | d?feedback unblock | `d?feedback unblock <someone>` | Unblocks someone from submitting feedback.
| O | d?feedback delete | `d?feedback delete <feedback_id>` | Deletes a feedback.
| O | d?feedback from | `d?feedback from <someone>` | Shows all feedback from someone.
| O | d?feedback purge | `d?feedback purge <someone>` | Deletes all feedback from a specific person.
| O | d?feedback recent | `d?feedback recent [n=5]` | Shows recent feedback.
| O | d?feedback respond | `d?feedback respond <someone> <hello, ...>` | Responds to someone's feedback.
| O | d?feedback stats | | Shows feedback statistics.