# Connect Claude (website and desktop app)

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)

*Article last updated: DD Month 2026*

Claude connects to Home Assistant **from Anthropic's cloud**, even when you use the desktop app, so your Home Assistant must be reachable from the internet over HTTPS (standard port). On the free Claude plan you can add one custom connector.

## Step 1 – Open Add custom connector

▶ **Watch this step:** [Open Add custom connector (0:00)](https://youtu.be/VIDEO_ID?t=0)

The steps are the same on the website ([claude.ai](https://claude.ai)) and in the Claude desktop app. The screenshots are from the website; the desktop app looks almost identical (it just doesn't show the "Claude" title above the menu).

1. In the menu on the top left, click **Plugins**

   ![Claude menu with Plugins highlighted](images/claude-plugins-menu.png)

2. Click **Add** (top right), then **Add custom connector**

   ![Plugins page with the Add menu open](images/claude-plugins-add-custom-connector.png)

> The official docs mention a connectors page. The quickest route is **Plugins → Add**. Going through **Settings → Plugins** shows your connectors but no Add button.

## Step 2 – Name and URL

▶ **Watch this step:** [Name and URL (0:00)](https://youtu.be/VIDEO_ID?t=0)

![Empty Add custom connector form](images/claude-5-add-custom-connector-form.png)

- **Name:** `Home Assistant`
- **MCP server URL:** your URL ending in `/api/mcp` (must start with `https://`)

![Form filled in](images/claude-6-form-filled-example.png)

Click **Continue**.

## Step 3 – Leave the sign-in options as they are

Claude detects the right options and marks them **Detected**:

- **Authentication:** Sign in now
- **OAuth client:** Use Claude's published identity

Don't choose **Register automatically**: Home Assistant doesn't support it. Leave **Request headers** and **Advanced** alone, and click **Add**.

![Authentication and OAuth client options](images/claude-7-auth-options.png)

## Step 4 – Log in to Home Assistant

▶ **Watch this step:** [Log in (0:00)](https://youtu.be/VIDEO_ID?t=0)

Home Assistant's login page opens and tells you that Claude is asking for access. Log in with the account you want Claude to use (see [Step 3 of the overview](README.md#step-3--create-a-dedicated-account-optional-recommended)).

![Home Assistant login page asking to give Claude access](images/claude-8-home-assistant-login.png)

To check it's connected, go to **Plugins** and search for the name you gave it. It shows as a **Custom connector**:

![Home Assistant custom connector found in Plugins](images/claude-connector-search.png)

Click it to open its page. You should see **Connected** with a tick, plus the tools Claude can use, split into **Read-only tools** and **Write/delete tools**:

![Home Assistant connector page showing Connected](images/claude-connector-connected.png)

## Step 5 – Test it

Start a new chat and ask:

```
Turn on the bedroom light
```

Claude asks permission before using each tool, unless you choose to always allow it. The connector also works in the Claude phone app.

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)
