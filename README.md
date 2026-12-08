# Vizento Connect

**Work with Claude or Codex from a [Vizento](https://web.vizento.id) chat.** A message you send in Vizento reaches a session running on your own computer. It marks the message as received (👀), works on it (⏳), marks it done (✅) and answers in the same chat. It uses your own Claude or Codex subscription.

[Bahasa Indonesia](README.id.md) · [Installation](docs/installation.md) · [Usage](docs/usage.md) · [Updates](docs/updates.md) · [Security](SECURITY.md) · [Troubleshooting](docs/troubleshooting.md) · [Changelog](CHANGELOG.md)

> **Status: early preview.** Interfaces and behaviour may change. Read [what has been tested](#platform-support) and the [security notes](SECURITY.md) before you use it.

## Plugin marketplaces

Use the [signed Vizento Connect release](https://github.com/dotnesia/vizento-connect/releases/latest) to install the executable. The marketplace packages provide setup and project commands for [Claude](claude-plugin/README.md) and [Codex](codex-plugin/README.md). They use the official local executable.

This repository provides the Vizento marketplace source. Listings in the public Anthropic and OpenAI directories go through their respective review processes.

## Features

- **One program, no runtime to install.** No Node.js, no dependencies.
- **Pairing by code.** Connect a project to a new or existing Vizento group with a six-digit code.
- **Nobody gets in by default.** People are allowed one by one, per group.
- **Progress as reactions** on your message: 👀 received, ⏳ working, ✅ done.
- **Several projects, one bot account.** Each project session takes its own group.
- **Optional work mode.** Your messages in a chosen group become tasks to carry out.
- **Messages are not lost.** A message waits on your computer until a session has it; if the session dies first, it is given again, marked `redelivered`.
- **Signed updates**, installed only when you ask (automatic updating is opt-in), with rollback.
- **Terminal commands:** `status`, `login`, `logout`, `uninstall`. See [Usage](docs/usage.md#terminal-commands).

## How it works

```
Vizento chat  ⇄  Vizento server  ⇄  Vizento Connect (your computer)  ⇄  Claude / Codex session
```

Vizento Connect signs in as a separate bot account and speaks the same API the Vizento apps use. It runs as an MCP server started by Claude or Codex. It does not open any port to the network; the sign-in page is served on `127.0.0.1` only while you sign in.

## Requirements

- [Claude Code](https://code.claude.com/docs/en/setup) (the `claude` command) and/or Codex (ChatGPT desktop app or Codex CLI). On macOS the installer can also use the program inside the Claude desktop app when there is no `claude` command (an undocumented location, a last resort).
- A Vizento account used **only for the bot**, not your personal one, and a separate bot account for each computer.
- A computer that stays on, with the session open, while you want answers.
- The bot's sign-in lasts 30 days (the server's rule); `vizento-connect status` shows when, and you sign in again before then.

## Quick start

1. Download the zip for your system from the [latest release](../../releases/latest) and extract it.
2. Run the installer:

   | System | File |
   |---|---|
   | Linux | `bash install.sh` |
   | Windows | double-click `install.bat` |
   | macOS | double-click `install.command` |

3. Open a new Claude or Codex session in your project folder and say:
   1. `masuk ke akun bot Vizento` (sign in the bot account; you type the code yourself, in your browser)
   2. `Vizento Connect` (pair this project with a group)
   3. `Vizento Start` (start listening)

The program's messages are currently in Indonesian. Details: [Installation](docs/installation.md) and [Usage](docs/usage.md).

## Platform support

| Platform | Package | Tested |
|---|---|---|
| macOS (Apple silicon) | `darwin-arm64` | installer, end-to-end against a test server, live server with the Claude desktop app, updating from this repository |
| Linux arm64 (Ubuntu 24.04) | `linux-arm64` | unit tests, end-to-end against a test server, installing the published zip, updating from this repository; in a container |
| Linux x86-64 | `linux-amd64` | **not yet** |
| Windows x86-64 | `windows-amd64` | **not yet** (builds only) |
| macOS (Intel) | `darwin-amd64` | **not yet** (builds only) |

| Client | Tested |
|---|---|
| Claude desktop app (Code tab) | live use on macOS |
| Claude Code CLI | with a local stand-in model, queue mode; channel mode with a simulated parent process only. **Not yet** with the real `claude` command |
| Codex CLI | with a local stand-in model; `codex exec` needs tools allowed first, see [Usage](docs/usage.md#codex-cli) |
| Codex in the ChatGPT desktop app | **not yet** with this program |

## Verifying a download

Each release lists `SHA256SUMS` for the zip files:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

On Linux you can use `sha256sum -c SHA256SUMS --ignore-missing`. The programs are not yet signed for macOS or Windows, so your system may warn you the first time. Continue only if you downloaded from this repository.

## About this repository

The executable is covered by the [Vizento Connect Binary License](BINARY-LICENSE). Its dependencies remain under their [third-party licenses](THIRD_PARTY_NOTICES.txt). The [Claude](claude-plugin/LICENSE) and [Codex](codex-plugin/LICENSE) packages carry the separate plugin license.

This repository holds the **releases and documentation** of Vizento Connect. The application source code is kept in a separate repository. Vizento grants the permissions described in the licenses above for its own materials.

Claude and Claude Code are products of Anthropic; Codex and ChatGPT are products of OpenAI. Vizento Connect is not affiliated with or endorsed by either. You are responsible for using your subscriptions within their terms.
