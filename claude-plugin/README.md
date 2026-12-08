# Vizento Connect for Claude

Pair a Vizento group with a Claude project. Receive messages and attachments, then send progress, replies, and files back to the group from the same session.

![Receive a group request and its attachment in Claude](assets/project-messages.png)

## Install

1. Install the local executable from the [signed Vizento Connect release](https://github.com/dotnesia/vizento-connect-releases/releases/latest).
2. Add Vizento Connect in Claude. For this package, set **Vizento Connect executable** to the full path of the installed program. You can use `vizento-connect` if that command is on Claude's PATH. On Windows, select `vizento-connect.exe`.
3. Sign in to your Vizento bot account through Setup in your terminal.

Use one Vizento plugin installation per Claude profile. If you already installed it with Vizento Connect Setup, keep using the existing installation until you decide to switch to this distribution.

In Claude Code, you can install the plugin from the Vizento release repository:

```text
/plugin install vizento --marketplace dotnesia/vizento-connect-releases
```

Run `/plugin configure vizento@vizento-releases` to set the executable path for the GitHub installation.

## Pair and use a project

Open Claude in the project folder and run `/vizento:connect` to pair a group. Use `/vizento:status` to check the pairing and `/vizento:start` when you are ready to receive group messages in the session. Run `/vizento:help` for the command reference or `/vizento:info` for product information and support links.

![Share a reply and a result file back to the paired Vizento group](assets/share-results.png)

The local MCP executable sends and receives data through your configured Vizento server. The default is `web.vizento.id`. Your signed-in bot account and group permissions control access. Manage the executable and its updates through the official Vizento Connect distribution.

[Website](https://vizento.id/) · [Messenger](https://web.vizento.id/) · [Documentation](https://github.com/dotnesia/vizento-connect-releases#quick-start) · [Support](https://vizento.id/help-en.html) · [Privacy](https://vizento.id/privacy-en.html) · [Terms](https://vizento.id/terms-en.html)

See the [Vizento Connect Plugin License](LICENSE) for permissions to use and share this package.
