# Installation

## Before you start

1. Install Claude Code (the `claude` command) and/or Codex. Having only the Claude desktop app, without the `claude` command, is not supported by the installer yet.
2. Create a Vizento account for the bot.

## Install

Download the zip for your system from the [latest release](../../../releases/latest), extract it, and run:

| System | Command |
|---|---|
| Linux | `bash install.sh` |
| Windows | double-click `install.bat` |
| macOS | double-click `install.command` |

To see what would happen without changing anything:

```bash
./vizento-connect install --dry-run
```

## What the installer changes

| What | Where |
|---|---|
| The program and the Claude plugin files | `~/.vizento-connect` (Windows: `%LOCALAPPDATA%\VizentoConnect`) |
| Claude: a local plugin marketplace and the `vizento` plugin | added with `claude plugin marketplace add` and `claude plugin install` |
| Codex: one `[mcp_servers.vizento]` block | `~/.codex/config.toml`, after a copy of the file; an existing block is left alone |

The extracted folder can be deleted afterwards. Then open a new session; for the ChatGPT desktop app, quit it completely and open it again.

## Where your data is

`~/.claude/channels/vizento/` holds the bot sign-in (`session.json`), who is allowed (`access.json`), which chat goes to which project, and messages still waiting. Set `VIZENTO_CHANNEL_DIR` to use another folder.

## Uninstall

```bash
claude plugin uninstall vizento@vizento
```

```bash
claude plugin marketplace remove vizento
```

Then remove the `[mcp_servers.vizento]` block from `~/.codex/config.toml`, delete the install folder, and delete `~/.claude/channels/vizento/`. Deleting that folder removes the sign-in from this computer; also change the bot account's security settings if you suspect the token was copied.
