# Connect Claude (website and desktop app)

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)

*Article last updated: DD Month 2026*

Claude connects to Home Assistant **from Anthropic's cloud**, even when you use the desktop app, so your Home Assistant must be reachable from the internet over HTTPS (standard port). On the free Claude plan you can add one custom connector.

## Step 1 – Open Add custom connector

▶ **Watch this step:** [Open Add custom connector (0:00)](https://youtu.be/VIDEO_ID?t=0)

**Quickest way:** go to [claude.ai/plugins](https://claude.ai/plugins), click **Add** (top right), then **Add custom connector**.

![Plugins page with the Add menu open](images/claude-4-plugins-add-custom-connector.png)

<details>
<summary>Prefer to click your way there?</summary>

1. Click your name in the bottom left, then **Settings**

   ![Profile menu with Settings highlighted](images/claude-1-profile-menu-settings.png)

2. Click **Plugins**, then the **Connectors** tab

   ![Settings, Plugins, Connectors](images/claude-2-settings-plugins-connectors.png)

3. Scroll to the bottom and click **Browse plugins**, then **Add → Add custom connector**

   ![Browse plugins link](images/claude-3-browse-plugins-link.png)

</details>

> The official docs say to use the **Add** button on the connectors page, but that page doesn't have one. The Add button is on the **Plugins** page.

**Claude Desktop:** PLACEHOLDER: confirm the path in the desktop app and add screenshots.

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

PLACEHOLDER: screenshot of the connected connector in Claude.

## Step 5 – Test it

Start a new chat and ask:

```
Turn on the bedroom light
```

Claude asks permission before using each tool, unless you choose to always allow it. The connector also works in the Claude phone app.

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)
