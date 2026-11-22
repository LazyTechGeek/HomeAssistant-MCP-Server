# Connect ChatGPT (website and desktop app)

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)

*Article last updated: DD Month 2026*

ChatGPT on chatgpt.com connects from the internet, so your Home Assistant must be reachable remotely over HTTPS.

> PLACEHOLDER: steps below are from the official docs and still need testing and screenshots.

## Step 1 – Add an MCP server

- **chatgpt.com:** go to the plugins page, click **Add**, then **Add custom MCP server**. *(PLACEHOLDER: exact link and screenshot)*
- **ChatGPT desktop app:** **Settings → Plugins**, click **Add**, then **Add MCP server**.

## Step 2 – Fill in the details

- **Name:** `Home Assistant`
- **Connection:** your URL ending in `/api/mcp`
- **Authentication:** OAuth

Click **I understand and want to continue**, then **Create as plugin**.

## Step 3 – Log in to Home Assistant

Click **Continue to Home Assistant** when ChatGPT offers to connect, then log in.

## Step 4 – Test it

```
Turn on the bedroom light
```

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)
