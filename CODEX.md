# Connect Codex

[← Back to the built-in MCP guide](BUILT-IN-MCP.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md)

*Article last updated: DD Month 2026*

Codex is OpenAI's coding assistant for the terminal, and you sign in with your ChatGPT account. These steps were tested on Windows in PowerShell, **without** administrator rights.

## Step 1 – Install Codex

▶ **Watch this step:** [Install Codex (0:00)](https://youtu.be/VIDEO_ID?t=0)

Go to the [Codex CLI page](https://learn.chatgpt.com/docs/codex/cli), choose your platform (Windows, macOS, Linux, npm or Homebrew) and copy the install command. On Windows, paste it into **PowerShell** and press Enter.

PLACEHOLDER: screenshot of the install command.

- The page shows an **Install** and an **Update** command. They're the same, so run it once. Run it again in future to update Codex.
- If it asks **Start Codex now?**, choose **N**. We'll add Home Assistant first.

PLACEHOLDER: screenshot of the "Start Codex now?" prompt.

> **Important:** when it finishes, **close PowerShell and open a new window**. If you don't, typing `codex` gives "The term 'codex' is not recognized".

## Step 2 – Sign in

In the new PowerShell window, type:

```
codex
```

The first time, choose **Sign in with ChatGPT** and log in through your browser. Codex shows its logo, then the main screen:

![Codex ready](images/codex-ready.png)

Type `/quit` to leave Codex again.

## Step 3 – Add Home Assistant

▶ **Watch this step:** [Add Home Assistant (0:00)](https://youtu.be/VIDEO_ID?t=0)

At the normal PowerShell prompt (`PS C:\...>`), **not inside Codex**, run this with **your own address ending in `/api/mcp`**:

```
codex mcp add homeassistant --url https://EXAMPLE.ui.nabu.casa/api/mcp
```

![The codex mcp add command at the PowerShell prompt](images/codex-mcp-add-command.png)

> **Don't type it inside Codex.** If you see "Ask Codex to do anything", you're inside Codex and it would just send the command as a chat message. Type `/quit` first.
>
> ![Wrong: command typed inside Codex](images/codex-wrong-place.png)

Codex opens Home Assistant's login page in your browser. Log in with the account you want Codex to use:

![Home Assistant login page asking to give Codex access](images/codex-home-assistant-login.png)

![Authentication complete](images/codex-auth-complete.png)

Back in PowerShell you'll see **Added global MCP server** and **Successfully logged in**. "Global" means it works from any folder.

![Codex added and logged in](images/codex-mcp-added-logged-in.png)

## Step 4 – Test it

Start Codex and ask:

```
Turn off the bedroom light
```

Codex asks before using a Home Assistant tool. **Allow** approves it once; **Allow for this session** and **Always allow** stop it asking.

![Codex asking permission to use a Home Assistant tool](images/codex-permission-prompt.png)

![Codex confirms the bedroom light is off](images/codex-test-working.png)

> **Tip:** if it switches the wrong thing, use the device's exact name from Home Assistant.
>
> If you've also added Home Assistant as a [ChatGPT plugin](CHATGPT.md), Codex may use that one instead (it shows as `codex_apps.home_assistant`). Both work.

## Removing it

To leave Codex, type `/quit`. To remove Home Assistant from Codex: `codex mcp remove homeassistant`.

[← Back to the built-in MCP guide](BUILT-IN-MCP.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md)
