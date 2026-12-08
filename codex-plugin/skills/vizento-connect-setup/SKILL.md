---
name: vizento-connect-setup
description: Set up Vizento Connect for a project, select Codex App Server or Claude MCP, and manage the local Codex service on request.
---

# Vizento Connect Setup

Use the installed executable at `~/.vizento-connect/plugins/vizento/bin/vizento-connect` on macOS and Linux, or `%LOCALAPPDATA%\VizentoConnect\plugins\vizento\bin\vizento-connect.exe` on Windows. If `VIZENTO_INSTALL_DIR` is set, resolve `plugins/vizento/bin` under that directory. If the shared executable is absent, check the plugin root (two directories above this skill), then PATH. Use the full path when giving a Terminal command. A GitHub marketplace copy needs the [official release](https://github.com/dotnesia/vizento-connect/releases/latest) installed separately.

- For features, setup instructions, or product links, read `README.md` at the plugin root. Offer [Vizento Messenger](https://web.vizento.id/) for group chat and [Vizento](https://vizento.id/) for product information. This request does not require running setup.
- For status, use `vizento-connect status` for account and queue status. When the user asks about Codex App Server, use `vizento-connect codex status`. Keep status checks read-only.
- For command help, use `vizento-connect help`. In an MCP session, `Vizento Help` returns the same reference. In the interactive installer, select **0. Bantuan perintah**.
- Use `vizento-connect setup --dry-run` to preview the available clients. Give the user the actual executable path and the single `setup` command to run in their Terminal when interaction is required.
- The setup menu detects Codex and Claude, installs the selected integrations, and guides the user through sign-in and group pairing. Browser sign-in is the default. For bot tokens or a self-hosted API, direct the user to the account menu in their terminal. Never ask them to paste credentials into chat. In the menu, choose App Server or MCP for Codex on macOS. Claude uses MCP. For App Server, choose the actual root of the Git repository that group tasks may edit. The service starts paused and the setup menu offers to activate it after pairing.
- If the user already supplied a client, an existing route, and project settings and explicitly asks to apply them, preview and then run `setup --client codex --route <route> --project <git-root>` for App Server or the corresponding `--mode mcp` / `--client claude` selection. Never pair a group, switch an existing route, activate automatic work, or sign in without the user's confirmation.
- Use `codex status`, `codex start`, `codex stop`, `codex open`, or `codex detach --dry-run` from the Vizento executable when requested.
