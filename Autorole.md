Autorole allows you to automatically grant users who join a role.

Use `d?autorole add` (or `d?ar add` for short) to designate roles to add for users or bots.

## Examples

```
d?autorole add user human
    Makes Dogbot give a role named "human" to every user who joins the server.
d?ar add user human everyone
    Makes Dogbot give a role named "human" and "everyone" to every user who joins the server.
d?ar add bot robot
    Makes Dogbot give a role named "robot" to every bot who gets added to the server.
d?ar list
    Lists all autoroles in this server.
d?ar delete bot
    Deletes the autoroles for bots.
d?ar delete user
    Deletes the autoroles for users.
```
