# Changelog

All notable changes to Vizento Connect are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing yet.

## [0.3.0] - not yet released

First public preview.

### Added
- A single program for Linux, Windows and macOS, with no runtime or dependencies.
- Installers: `install.sh`, `install.bat`, `install.command`, with `--dry-run`.
- Setup for Claude Code (a local plugin) and Codex (an MCP server block, after a copy of the configuration).
- Sign-in of the bot account through a page on this computer only.
- Vizento Connect: pairing a project with a new or existing group by a six-digit code.
- Permissions per person and per group; optional access for group admins.
- Work mode for the account that connected a group.
- Progress as reactions (👀 ⏳ ✅), with a status message where reactions are refused.
- Several projects on one bot account, routed by group or `#project`.
- Waiter for desktop sessions, channel delivery for Claude Code channels, and a `wait` tool for Codex.
- Signed updates with `Vizento Update`, optional automatic updating, and rollback.

### Security
- Updates require an Ed25519 signature, a higher version, a matching size and SHA-256, and a program that runs.
- Only one process reads messages and renews the sign-in; a replaced program hands over to a newer one.

### Known limitations
- Windows, Linux x86-64 and Intel Macs are built but not yet tested.
- Programs are not code-signed for macOS or Windows.
- The installer needs the `claude` command; a Claude desktop app alone is not supported.
- Codex in the ChatGPT desktop app cannot be woken from outside.
- The program's own messages are in Indonesian.

[Unreleased]: https://github.com/dotnesia/vizento-connect-releases/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/dotnesia/vizento-connect-releases/releases/tag/v0.3.0
