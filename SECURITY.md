# Security

## Reporting a vulnerability

Please do not open a public issue. Use **Security → Report a vulnerability** on this repository. If that button is not available, open an issue that only says you have a security report, without details, and wait to be contacted.

## What to keep in mind

Vizento Connect lets chat messages reach an AI session that may read and change files on your computer.

- Allow only people you trust, and review `vizento-connect access list` from time to time.
- Do not run the bot's sessions in a mode that skips all permission prompts.
- Rules such as "ask before pushing" are instructions to a model. Models can be wrong or be misled by text they read, including quoted or pasted content.
- Ordinary Vizento chats are readable by the server. Whoever controls your account or the server could give work to your computer while work mode is on.
- Forwarded message content is sent to your AI provider.
- `~/.claude/channels/vizento/session.json` signs in as the bot account. Protect it like a password. `vizento-connect logout` ends the sign-in on the server; `uninstall --data` signs out first and then deletes it.
- Messages that wait for a session are kept as plain files in `~/.claude/channels/vizento/queue/` until a session has them.
- A bot sign-in ends 30 days after it was made. A copied token stops working then, but treat a suspected copy as a leak right away and sign the bot out.
- Use a bot account that has access to nothing you would not want the sessions to see.

## Releases and updates

Updates are accepted only with a signature of the release key; see [docs/updates.md](docs/updates.md). The programs are not yet code-signed for macOS or Windows. No independent security review has been done.
