# Troubleshooting

| Symptom | What to check |
|---|---|
| `Vizento Start` says it is not signed in | Say `masuk ke akun bot Vizento` and finish the page in your browser. |
| No answer to a message | Is a session open and did you say `Vizento Start` in it? Is the computer awake? `Vizento Status` shows the connected groups. |
| A message in an older group is ignored | Mention the bot or reply to it; in groups that existed before, only those reach a session. |
| Someone else is ignored | Allow them with `Vizento Allow @name`. |
| Only 👀 appears | The message is waiting in the queue; no session has taken it yet. |
| `claude` not found during install | Install Claude Code, then run the installer again. |
| Codex: "interactive approval is unavailable in exec mode" | See [Codex CLI](usage.md#codex-cli). |
| Codex block "left unchanged" | An older `[mcp_servers.vizento]` block exists; remove it and run the installer again. |
| The system warns about an unknown program | The programs are not signed yet. Check `SHA256SUMS`, and continue only if you downloaded from this repository. |

When reporting a problem, never include `session.json`, tokens, verification codes or private chat content.
