# Troubleshooting

| Symptom | What to check |
|---|---|
| `Vizento Start` says it is not signed in | Say `masuk ke akun bot Vizento` and finish the page in your browser. |
| No answer to a message | Is a session open and did you say `Vizento Start` in it? Is the computer awake? `Vizento Status` shows the connected groups. |
| A message in an older group is ignored | Mention the bot or reply to it; in groups that existed before, only those reach a session. |
| Someone else is ignored | Allow them with `Vizento Allow @name`. |
| Only 👀 appears | The message is waiting in the queue; no session has taken it yet. |
| `claude` not found during install | Install Claude Code, then run the installer again. On macOS the installer can also use the program inside the Claude desktop app. |
| The bot stopped answering after about a month | The server ends a bot sign-in 30 days after it was made. `vizento-connect status` shows the date. Sign in again with `login-web`. |
| Nothing arrives after the app was updated or restarted | The waiter stopped. Say `Vizento Start` in each bot session. |
| `status` shows the old version after an update | A running process is still the old program. Reopen the sessions (see [Updates](updates.md)). |
| A message says `redelivered` | A session took it and ended before answering. Check what was already done before acting. |
| A sender was told their message is waiting | No session took it for five minutes: open the bot's session and say `Vizento Start`. |
| macOS: "cannot be opened because the developer cannot be verified" | The programs are not signed yet. Right-click `install.command` and choose Open, or see [Installation](installation.md#install). |
| Two computers answer the same chat | They use the same bot account. Use a separate bot account for each computer. |
| Codex: "interactive approval is unavailable in exec mode" | See [Codex CLI](usage.md#codex-cli). |
| Codex block "left unchanged" | An older `[mcp_servers.vizento]` block exists; remove it and run the installer again. |
| The system warns about an unknown program | The programs are not signed yet. Check `SHA256SUMS`, and continue only if you downloaded from this repository. |

When reporting a problem, never include `session.json`, tokens, verification codes or private chat content.
