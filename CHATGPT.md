# Connect ChatGPT (website and desktop app)

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)

*Article last updated: DD Month 2026*

ChatGPT connects to Home Assistant from the internet, so your Home Assistant must be reachable remotely over HTTPS (standard port).

## Step 1 – Open Add custom MCP server

▶ **Watch this step:** [Open Add custom MCP server (0:00)](https://youtu.be/VIDEO_ID?t=0)

Go to [chatgpt.com/plugins](https://chatgpt.com/plugins), click **Add** (top right), then **Add custom MCP server**.

![ChatGPT Plugins page with the Add menu open](images/chatgpt-plugins-add-custom-mcp.png)

<details>
<summary>Using the ChatGPT desktop app?</summary>

Click your profile picture (bottom left) → **Settings** → **Plugins**, then **Add** → **Add MCP server**.

![ChatGPT desktop Settings, Plugins, Add MCP server](images/chatgpt-desktop-settings-plugins-add-mcp.png)

</details>

## Step 2 – Fill in the form

▶ **Watch this step:** [Fill in the form (0:00)](https://youtu.be/VIDEO_ID?t=0)

- **Name:** `Home Assistant`
- **Connection:** leave **Server URL** selected and enter your address **ending in `/api/mcp`**, for example `https://EXAMPLE.ui.nabu.casa/api/mcp`
- **Authentication:** `OAuth` (leave **Advanced OAuth settings** alone)
- Tick **I understand and want to continue**

![Add custom MCP server form filled in](images/chatgpt-form-filled-example.png)

Click **Create as a plugin**.

> **Check the address carefully.** It must start with `https://` and end with `/api/mcp`. A local address gives a vague "Some app settings were rejected" error, and a missing or wrong ending (nothing, or just `/mcp`) lets you through but then fails to connect.
>
> ![ChatGPT rejecting a local address](images/chatgpt-local-url-error.png)

## Step 3 – Connect and log in

▶ **Watch this step:** [Connect and log in (0:00)](https://youtu.be/VIDEO_ID?t=0)

Click **Connect Home Assistant**.

![Connect Home Assistant button](images/chatgpt-connect-home-assistant.png)

> This screen also explains that ChatGPT may use information from Home Assistant to improve its models if **Improve the model for everyone** is turned on in your ChatGPT data controls. Turn that off if you'd rather it didn't.

Home Assistant's login page opens and tells you ChatGPT is asking for access. Log in with the account you want ChatGPT to use. It needs to be an administrator if you want the full Home Assistant tool set (see [the dedicated account tip](README.md#step-3--create-a-dedicated-account-optional-recommended)).

![Home Assistant login page asking to give ChatGPT access](images/chatgpt-home-assistant-login.png)

When it works, you'll see:

![Primary is now connected](images/chatgpt-connected-success.png)

If you see this instead, your address is wrong. Uninstall the plugin and add it again with `/api/mcp` on the end:

![We couldn't confirm the connection](images/chatgpt-could-not-confirm.png)

## Step 4 – Test it

▶ **Watch this step:** [Test it (0:00)](https://youtu.be/VIDEO_ID?t=0)

In ChatGPT you use the plugin by mentioning it with **@**. The quickest way: on the Plugins page, search for your plugin, click the **⋯** menu and choose **Try now**.

![Plugin found in search](images/chatgpt-plugin-search.png)

![Try now](images/chatgpt-plugin-try-now.png)

A new chat opens with **@Home Assistant** ready. Type your request:

![Test prompt](images/chatgpt-test-prompt.png)

![ChatGPT confirms the bedroom light is off](images/chatgpt-test-working.png)

> If ChatGPT replies that it **couldn't reach** or **couldn't access** Home Assistant, it isn't connected. Check the address in the plugin's **Settings** ends with `/api/mcp`.

## Optional – Choose when ChatGPT asks permission

On the Plugins page, open your plugin → **Settings** → **Permission**:

![ChatGPT plugin permission options](images/chatgpt-plugin-permissions.png)

- **Always ask**: approve everything, including reads
- **Allow read-only tools**: reads freely, asks before changing anything *(a good starting point)*
- **Allow low-risk tools** *(default)*: approves low-risk tools automatically
- **Allow all tools**: never asks

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)
