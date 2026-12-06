# Installation

## Before you start

1. Install [Claude Code](https://code.claude.com/docs/en/setup) (the `claude` command) and/or Codex (the ChatGPT desktop app or the Codex CLI).
   - On macOS, if there is no `claude` command but the Claude desktop app is installed, the installer tries the program inside the app. That location is not documented by Anthropic and may change, so treat it as a last resort and prefer installing Claude Code.
   - On Windows and Linux the `claude` command is required for Claude.
2. Create a Vizento account **for the bot**, not your personal one. Use **a separate bot account for each computer**: two computers signed in as the same bot both read its chats, and who is allowed and which group goes to which project are kept per computer.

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

The programs are not code-signed for macOS or Windows, so the system may refuse or warn the first time. Check the download against `SHA256SUMS` (see the [README](../README.md#verifying-a-download)), and continue only if it came from this repository. On macOS, if `install.command` is refused, right-click it and choose Open, or remove the download flag from the extracted folder:

```bash
xattr -dr com.apple.quarantine ~/Downloads/vizento-connect-darwin-arm64
```

(use the name of the folder you extracted).

## What the installer changes

| What | Where |
|---|---|
| The program and the Claude plugin files | `~/.vizento-connect` (Windows: `%LOCALAPPDATA%\VizentoConnect`) |
| Claude: a local plugin marketplace and the `vizento` plugin | added with `claude plugin marketplace add` and `claude plugin install` |
| Codex: one `[mcp_servers.vizento]` block | `~/.codex/config.toml`, after a copy of the file; an existing block is left alone |

The extracted folder can be deleted afterwards. Then open a new session; for the ChatGPT desktop app, quit it completely and open it again.

To update by hand, run the installer from a newer zip. Normally `Vizento Update` is enough; see [Updates](updates.md).

## Check that it works

```bash
~/.vizento-connect/plugins/vizento/bin/vizento-connect status
```

shows the version, the bot account and when its sign-in ends, which process reads messages, and how many messages wait for each project. It never prints tokens.

## Where your data is

`~/.claude/channels/vizento/` holds the bot sign-in (`session.json`), who is allowed (`access.json`), which chat goes to which project, and the messages still waiting (`queue/`, as plain files). Set `VIZENTO_CHANNEL_DIR` to use another folder.

## Uninstall

```bash
~/.vizento-connect/plugins/vizento/bin/vizento-connect uninstall --dry-run
```

shows what would be removed. Without `--dry-run` it takes off only what the installer added: the Claude plugin, the `[mcp_servers.vizento]` block in `~/.codex/config.toml` (after a dated copy of the file), and the program folder. The bot's sign-in and permissions stay. Add `--data` to sign the bot out on the server first and then delete them; if signing out fails, nothing is removed.

If the program is already gone, do it by hand:

```bash
claude plugin uninstall vizento@vizento
```

```bash
claude plugin marketplace remove vizento
```

Then remove the `[mcp_servers.vizento]` block from `~/.codex/config.toml`, delete the install folder, and delete `~/.claude/channels/vizento/`. Deleting that folder removes the sign-in from this computer only; also change the bot account's security settings if you suspect the token was copied.
