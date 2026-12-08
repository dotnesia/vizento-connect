# Vizento Connect for Codex

Pair a Vizento group with a Codex project. Receive requests and attachments in the project, then send progress, replies, and files back to the group.

## Install Vizento Connect

1. Install the local executable from the [signed Vizento Connect release](https://github.com/dotnesia/vizento-connect-releases/releases/latest).
2. Open **Vizento Connect** in Codex Desktop and choose **Setup**. You can also run `vizento-connect setup` in your terminal.
3. Choose Codex, sign in to your Vizento bot account, and pair a group with the project you want to use. Check the group and project before activating the route.

If you use the Vizento GitHub marketplace, add the repository in your terminal, then install the plugin from the Vizento marketplace in Codex Desktop:

```sh
codex plugin marketplace add dotnesia/vizento-connect-releases
```

Use one copy of the plugin per Codex profile. If Vizento Connect already appears from the signed installer, you can use that installation.

## Choose how Codex receives messages

| Mode | When to use it |
| --- | --- |
| **App Server on macOS** | Run an enabled route in the background. Select the Git repository the worker should use. Setup starts the route paused so you can review the pairing before activating it. |
| **MCP** | Work in a Codex session you open in the project. Use **Vizento Start** when you are ready to receive messages. |

Use the plugin's **Check Vizento Connect status** prompt or run `vizento-connect status` to check the account and connection. Run `vizento-connect codex status` to check App Server routes. The plugin uses the local executable for setup and status. Manage executable updates through `vizento-connect update`.

[Website](https://vizento.id/) · [Messenger](https://web.vizento.id/) · [Documentation](https://github.com/dotnesia/vizento-connect-releases#quick-start) · [Support](https://vizento.id/help-en.html) · [Privacy](https://vizento.id/privacy-en.html) · [Terms](https://vizento.id/terms-en.html)

See the [Vizento Connect Plugin License](LICENSE) for permissions to use and share this package.
