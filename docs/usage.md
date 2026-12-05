# Usage

## First time

1. In a session, say `masuk ke akun bot Vizento`. A sign-in page opens in your browser. **You** type the server address, the bot's email or phone number, the code and, if set, the two-step password.
2. Say `Vizento Connect`. Give the @username, email or phone number of **your own** account, confirm the name, then choose a new group or an existing one.
3. Send the six-digit code in that group from your account within 30 minutes.
4. Say `Vizento Start`.

## Commands in a session

| Say | Effect |
|---|---|
| `Vizento Start` | start listening for this project |
| `Vizento Status` | show the connected groups |
| `Vizento Connect` / `Vizento Disconnect` | connect or disconnect a group |
| `Vizento Allow @name` / `Vizento Revoke @name` | allow or remove a member in that group only |
| `Vizento Admin On` / `Off` | whether the group's admins are let in without being listed |
| `Vizento Auto On` / `Off` | work mode (see below) |
| `Vizento Update` | install a newer signed version |
| `Vizento Update Auto On` / `Off` | automatic updating (off by default) |
| `Vizento Rollback` | return to the previous version |

## Which messages reach a session

- Only people you allowed. In a group made by the bot, its admins are let in too (`Vizento Admin Off` stops that); the bot only makes someone an admin when you ask.
- In a group made by the bot: everything they write. In a group that already existed: only messages that mention the bot or reply to it.
- Messages in end-to-end encrypted chats cannot be read by the bot.
- Several projects can share one bot account. Start a message with `#project-name` to send it to that project.

## Work mode

With work mode on, messages from **the account that connected the group** are treated as tasks. Forwarded messages and other people's messages never are. The model is instructed to ask in the chat before committing, pushing, releasing, deleting, sending anything elsewhere or touching secrets. This is an instruction, not a technical barrier. How often your app asks for approval is set by its permission mode, which only you change.

## Claude desktop app and Claude Code

`Vizento Start` runs a small background waiter that wakes the session when a message arrives. Keep the session open. After restarting the app, say `Vizento Start` again.

## Codex in the ChatGPT desktop app

Codex cannot be woken from outside. On `Vizento Start` it waits for messages with the `wait` tool, which keeps that conversation busy, or you can create a scheduled task that checks the inbox.

## Codex CLI

Codex asks for approval before using the `vizento` tools. `codex exec` cannot ask and refuses them. If you accept the consequence — messages are read and answered without a question — you can allow the two tools yourself in `~/.codex/config.toml`:

```toml
[mcp_servers.vizento.tools.wait]
approval_mode = "approve"

[mcp_servers.vizento.tools.reply]
approval_mode = "approve"
```

## Terminal commands

The program is at `~/.vizento-connect/plugins/vizento/bin/vizento-connect`.

| Command | Effect |
|---|---|
| `vizento-connect login-web` | sign in the bot account through the browser |
| `vizento-connect access [list \| pending \| allow <n> \| remove <id>]` | who may reach a session |
| `vizento-connect route [list \| default <route> \| chat <n> <route> \| reset <n>]` | which chat goes to which project |
| `vizento-connect update [check \| apply \| auto_on \| auto_off \| rollback]` | updates |
| `vizento-connect version` | the installed version |

## Environment variables

| Variable | Meaning |
|---|---|
| `VIZENTO_ROUTE` | name of this project's route (default: from the project folder) |
| `VIZENTO_PROJECT` | project name used for new groups |
| `VIZENTO_STATUS` | `text` for a status message instead of reactions, `0` for neither |
| `VIZENTO_CHANNEL_DIR` | where sign-in and settings are kept |
| `VIZENTO_INSTALL_DIR` | where the installer puts the program |
| `VIZENTO_NO_OPEN` | do not open the browser for the sign-in page |
