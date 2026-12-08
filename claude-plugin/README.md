# Vizento Connect for Claude

Pair a Vizento group with a Claude project. Receive messages and attachments, then send progress, replies, and files back to the group from the same session.

![Receive a group request and its attachment in Claude](assets/project-messages.png)

## Install

1. Install the local executable from the [signed Vizento Connect release](https://github.com/dotnesia/vizento-connect/releases/latest). On macOS and Linux:

   ```sh
   curl -fsSL https://github.com/dotnesia/vizento-connect/releases/latest/download/get.sh | sh
   ```

   The installer opens Setup, where you sign in to your Vizento bot account. If you choose **Claude** there, Setup installs the same plugin from its own copy, so you can skip step 2. If you add this marketplace first, Setup keeps it and fills in the executable path for you on every system, Windows included.

2. Add the marketplace and install the plugin. In a Claude Code session:

   ```text
   /plugin marketplace add dotnesia/vizento-connect
   /plugin install vizento@vizento-connect
   ```

   Or in your terminal:

   ```sh
   claude plugin marketplace add dotnesia/vizento-connect
   claude plugin install vizento@vizento-connect
   ```

3. Restart Claude so it starts the plugin's MCP server.

On macOS and Linux the plugin finds the executable where the installer puts it, `~/.vizento-connect/plugins/vizento/bin/vizento-connect`. On Windows, or if you installed it in another folder with `VIZENTO_INSTALL_DIR`, set **Vizento Connect executable** to the full path with `/plugin configure vizento@vizento-connect`. The Windows installer puts it at `%LOCALAPPDATA%\VizentoConnect\plugins\vizento\bin\vizento-connect.exe`; write the path out in full. Claude may report that the option is not set; the default above is used until you change it. Run `/mcp` to check that the `vizento` server is connected.

The plugin is `vizento@vizento-connect` whether it comes from this marketplace or from Setup, so a Claude profile holds one copy. Setup replaces copies under earlier names (`vizento@vizento`, `vizento@vizento-releases`) and keeps pairings and queues.

## Pair and use a project

Open Claude in the project folder and run `/vizento:connect` to pair a group. Use `/vizento:status` to check the pairing and `/vizento:start` when you are ready to receive group messages in the session. Run `/vizento:help` for the command reference or `/vizento:info` for product information and support links.

![Share a reply and a result file back to the paired Vizento group](assets/share-results.png)

The local MCP executable sends and receives data through your configured Vizento server. The default is `web.vizento.id`. Your signed-in bot account and group permissions control access. Manage the executable and its updates through the official Vizento Connect distribution.

[Website](https://vizento.id/) · [Messenger](https://web.vizento.id/) · [Documentation](https://github.com/dotnesia/vizento-connect#quick-start) · [Support](https://vizento.id/help-en.html) · [Privacy](https://vizento.id/privacy-en.html) · [Terms](https://vizento.id/terms-en.html)

See the [Vizento Connect Plugin License](LICENSE) for permissions to use and share this package.
