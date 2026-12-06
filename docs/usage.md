# Usage

## First time

1. In a session, say `masuk ke akun bot Vizento`. A sign-in page opens in your browser. **You** type the server address, the bot's email or phone number, the code and, if set, the two-step password.
2. Say `Vizento Connect`. Give the @username, email or phone number of **your own** account, confirm the name, then choose a new group or an existing one.
3. Send the six-digit code in that group from your account within 30 minutes.
4. Say `Vizento Start`.

The bot's sign-in lasts **30 days** (the server's rule). `vizento-connect status` shows when it ends, and from five days before, `status`, the background waiter and the session tell you. Sign in again with `login-web` (or `login`) before then.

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

## Waiting messages and tasks

Messages that nobody has taken wait in a queue on your computer (1,000 per project; when it is full the oldest are let go and their senders are told).

- `inbox` and `wait` give at most 20 messages (about 40,000 characters) at a time, oldest first, and say how many more wait.
- A message is kept until the session shows it has it (any later tool call). If the call is cancelled it goes back. If the session ends or dies without another call, it is given again, marked `redelivered`, and is no longer a task: check what was already done first.
- A message deleted while it waited is not given. One that was edited is given with the new text, marked `edited`.
- Every message carries the time it was sent. A message older than 24 hours is never a task, even in work mode (`VIZENTO_TASK_MAX_HOURS`, `0` for no limit).
- A sender is told once when a message has waited more than five minutes and no session took it (`VIZENTO_IDLE_NOTICE_MINUTES`, `0` for off).
- Reactions (👀 ⏳ ✅) are sent in the background, about 60 a minute after the first 20, so after a large backlog they can trail behind.

## Work mode

With work mode on, messages from **the account that connected the group** are treated as tasks. Forwarded messages and other people's messages never are. The model is instructed to ask in the chat before committing, pushing, releasing, deleting, sending anything elsewhere or touching secrets. This is an instruction, not a technical barrier. How often your app asks for approval is set by its permission mode, which only you change.

## Claude desktop app and Claude Code

`Vizento Start` runs a small background waiter that wakes the session when a message arrives. Keep the session open. After the app is updated or restarted the waiter stops: say `Vizento Start` again in each bot session.

Claude Code in a terminal works the same way. It has been tried with a local stand-in model only; see the [tested table](../README.md#platform-support).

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
| `vizento-connect status` | the bot account and when its sign-in ends, the reading process, waiting messages per project, updates (no tokens) |
| `vizento-connect login-web` | sign in the bot account through the browser |
| `vizento-connect login` | sign in from the terminal, for a computer without a browser (macOS and Linux; on Windows use `login-web`, because the two-step password cannot be hidden) |
| `vizento-connect logout [--local]` | sign the bot out on the server and forget the sign-in here; `--local` only forgets it on this computer |
| `vizento-connect access [list \| pending \| allow <n> \| remove <id>]` | who may reach a session |
| `vizento-connect route [list \| default <route> \| chat <n> <route> \| reset <n>]` | which chat goes to which project |
| `vizento-connect update [check \| apply \| auto_on \| auto_off \| rollback]` | updates |
| `vizento-connect uninstall [--dry-run] [--data]` | take off what the installer added; see [Installation](installation.md#uninstall) |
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
| `VIZENTO_TASK_MAX_HOURS` | how old a message may be and still be a task (default 24, `0` for no limit) |
| `VIZENTO_IDLE_NOTICE_MINUTES` | tell a sender when no session took their message for this long (default 5, `0` for off) |
| `VIZENTO_SIGNIN_DAYS` | how long the server keeps a sign-in, if it is set otherwise (default 30, `0` for no warning) |
