# Commands and Permissions

All commands are registered through [ACF](https://github.com/aikar/commands), so `/help` and tab-completion work out of the box.

Unless stated otherwise, commands are registered **on the proxy** and can be used from any backend server. `/staffchat` is the only command registered on the Bukkit side.

---

## Private messages

| Command | Aliases | Permission | Description |
|---|---|---|---|
| `/msg <player> <message>` | `/m` | `fmessage.msg` | Send a private message to a connected player, anywhere on the network |
| `/r <message>` | — | `fmessage.r` | Reply to the last player you exchanged a message with |

Notes:
- The target must be **online on the network**; otherwise you get *"The player is not logged in."*
- `/r` targets the last player you messaged **or** who messaged you. The pairing is kept in memory only and is lost when the proxy restarts.
- Sending is refused in both directions if either player ignores the other.
- Every private message is written to the proxy console using the spy format.

## Ignore list

| Command | Permission | Description |
|---|---|---|
| `/ignore <player>` | `fmessage.ignore` | Ignore a player's messages |
| `/unignore <player>` | `fmessage.unignore` | Stop ignoring a player |

Notes:
- The target must be online when you run the command (their UUID is looked up from the proxy).
- A player holding `fmessage.cannot_ignore` cannot be ignored — use it on your staff ranks.
- Ignores apply to private messages **and** to relayed public chat: an ignored player's chat is replaced by the `ignoreFormat` message on your screen.
- Ignores are stored in the database and persist across restarts.

## Nicknames

| Command | Aliases | Permission | Description |
|---|---|---|---|
| `/nick [nickname]` | `/nickname` | `fmessage.nick` | Set your nickname. **Run it without an argument to remove your nickname.** |

Notes:
- The nickname replaces `{displayName}`, `{sender}` and `{target}` in every FMessage format across the whole network.
- Colour codes in a nickname require `fmessage.nick.colors`.
- Nicknames are stored in the database.

## Groups

| Command | Permission | Description |
|---|---|---|
| `/group create <groupName>` | `fmessage.group.create` | Create a group; you become its owner and first member |
| `/group remove <groupName>` | `fmessage.group.remove` | Delete a group you own, along with its members |
| `/group member add <groupName> <player>` | `fmessage.group.member.add` | Add an online player to a group you own |
| `/group member kick <groupName> <player>` | `fmessage.group.member.kick` | Remove a player from a group you own |
| `/group msg <groupName> <message>` | `fmessage.group.msg` | Send a single message to a group you belong to |
| `/group toggle <groupName>` | `fmessage.group.toggle` | Redirect **all** your public chat into that group; run it again to stop |

Notes:
- `create`, `remove`, `member add` and `member kick` resolve the group by **owner + name**: you can only manage the groups you created.
- `msg` and `toggle` resolve the group by **name only**, and require you to be a member.
- A player can only have one active toggle at a time.
- While a toggle is active, everything you type in chat goes to the group instead of the public chat.
- Group messages use the `group_msg` key of the language file, not a `config.yml` format.

## Staff

| Command | Aliases | Permission | Registered on | Description |
|---|---|---|---|---|
| `/chatspy` | — | `fmessage.chatspy` | proxy | Toggle spy mode: see every private message sent through the proxy |
| `/staffchat <message>` | `/mc` | `fmessage.staffchat` | backend server | Send a message to every staff member on the network |

Notes:
- Spy mode is a per-session toggle held in memory; it resets when the proxy restarts.
- `fmessage.staffchat` is used **both** to send with `/staffchat` and to receive staff messages. A player with the node sees the staff chat.

---

## Permissions without a command

| Permission | Effect |
|---|---|
| `fmessage.colors` | Use `&` colour codes in your chat and private messages |
| `fmessage.nick.colors` | Use `&` colour codes in your nickname |
| `fmessage.cannot_ignore` | This player cannot be ignored by others |
| `fmessage.bypass.flood` | Skip the anti-flood check (7+ identical consecutive characters) |
| `fmessage.bypass.spam` | Skip the anti-caps check (messages with more uppercase than lowercase get lowercased) |
| `fmessage.staffchat` | Receive staff-chat messages (see above) |

The anti-flood and anti-caps checks run on the **backend server**, before the message reaches the proxy — grant the bypass nodes there.

---

## Full permission list

```
fmessage.msg
fmessage.r
fmessage.ignore
fmessage.unignore
fmessage.nick
fmessage.nick.colors
fmessage.colors
fmessage.cannot_ignore
fmessage.group.create
fmessage.group.remove
fmessage.group.member.add
fmessage.group.member.kick
fmessage.group.msg
fmessage.group.toggle
fmessage.chatspy
fmessage.staffchat
fmessage.bypass.flood
fmessage.bypass.spam
```

Remember to grant the proxy-side nodes in your **proxy** permission plugin (e.g. LuckPerms in network mode) and the backend-side nodes (`fmessage.staffchat`, `fmessage.colors`, `fmessage.nick.colors`, `fmessage.bypass.*`) on the **backend servers**.
