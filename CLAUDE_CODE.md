# Connect Claude Code

[← Back to the built-in MCP guide](BUILT-IN-MCP.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md)

*Article last updated: DD Month 2026*

Claude Code is Claude for your terminal (and the **Code** tab of the Claude desktop app).

> **Already added Home Assistant in Claude?** ([website or desktop app](CLAUDE_AI.md)) Claude Code picks up connectors from your Claude account automatically, so you may not need any of the steps below. Start Claude Code, type `/mcp` and look for **claude.ai Home Assistant**.

The steps below add Home Assistant to Claude Code directly. They were tested on Windows in PowerShell, **without** administrator rights.

## Step 1 – Install Claude Code for the terminal

▶ **Watch this step:** [Install Claude Code (0:00)](https://youtu.be/VIDEO_ID?t=0)

The big **Download** button on [the Claude Code page](https://claude.com/product/claude-code) installs the **Claude desktop app**. That has a Code tab, but it does **not** install the `claude` command these steps need. Install the terminal version instead.

On Windows, open **PowerShell** and run:

```
irm https://claude.ai/install.ps1 | iex
```

On macOS or Linux, use `curl -fsSL https://claude.ai/install.sh | bash`.

![Claude Code installed](images/claude-code-install-success.png)

> **Using the Claude desktop app?** Switch to the Code tab (**Ctrl + Alt + Right**) and click the **Terminal** button at the top (or press **Ctrl + `**) to get a PowerShell window inside the app.
>
> ![Terminal button in the Claude desktop app](images/claude-code-desktop-terminal-button.png)

### "Not in your PATH" warning?

If the installer's **Setup notes** say the install folder isn't in your PATH, typing `claude` will fail with:

![The term 'claude' is not recognized](images/claude-code-not-recognized-error.png)

Fix it by running these two lines (the first saves it for good, the second makes it work in this window straight away):

```
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path","User") + ";$env:USERPROFILE\.local\bin", "User")
$env:Path += ";$env:USERPROFILE\.local\bin"
```

![Adding Claude Code to the PATH](images/claude-code-add-to-path.png)

## Step 2 – Add Home Assistant

▶ **Watch this step:** [Add Home Assistant (0:00)](https://youtu.be/VIDEO_ID?t=0)

At the normal PowerShell prompt (`PS C:\...>`), run this, replacing the address with **your own address ending in `/api/mcp`**:

```
claude mcp add --scope user --transport http home-assistant https://EXAMPLE.ui.nabu.casa/api/mcp
```

- Claude Code needs an **HTTPS** address.
- `--scope user` makes Home Assistant available in Claude Code from any folder. Without it, it only works in the folder you ran the command from.

![Claude Code confirms the server was added](images/claude-code-mcp-added.png)

## Step 3 – Log in to Home Assistant

▶ **Watch this step:** [Log in (0:00)](https://youtu.be/VIDEO_ID?t=0)

```
claude mcp login home-assistant
```

Your browser opens Home Assistant's login page (if it doesn't, the terminal shows a link to open). Log in with the account you want Claude Code to use.

![Home Assistant login page asking to give Claude Code access](images/claude-code-home-assistant-login.png)

![Authentication successful](images/claude-code-auth-successful.png)

Back in the terminal you'll see **Authenticated with "home-assistant"**:

![Authenticated in the terminal](images/claude-code-mcp-login-authenticated.png)

## Step 4 – Start Claude Code and check it's connected

▶ **Watch this step:** [Check it's connected (0:00)](https://youtu.be/VIDEO_ID?t=0)

```
claude
```

The first time, Claude Code asks a few setup questions. Accept the defaults:

- **Theme:** press Enter
- **Login method:** **Claude account with subscription** (or **Anthropic Console account** if you'd rather pay as you go with API credits), then log in and click **Authorize** in your browser
- **Security notes:** press Enter
- **Trust this folder?** The arrow starts on **No, exit**. Press the **down arrow** to **Yes, I trust this folder**, then Enter.

![Trust this folder](images/claude-code-trust-folder.png)

Now type `/mcp` and choose **Manage MCP servers**. **home-assistant** should have a green tick:

![MCP servers list with home-assistant connected](images/claude-code-mcp-list.png)

If you also added Home Assistant in Claude, its copy (**claude.ai Home Assistant**) is hidden automatically because it uses the same address.

PLACEHOLDER: screenshot of the home-assistant server page (address blacked out).

## Step 5 – Test it

Press **Esc** to get back to the prompt and type:

```
Turn on the bedroom light
```

> **Tip:** if it switches the wrong thing, or nothing, use the device's exact name from Home Assistant. Similar names (like a "bedroom light" and bedroom LED strips) can confuse it.

## Switching it off

Every connected MCP server adds its tool descriptions to each request, which uses more of your plan even when you're not controlling anything. When you don't need Home Assistant, type `/mcp` → **Manage MCP servers** → **home-assistant** → **Disable**. A green tick means on, an empty circle means off.

PLACEHOLDER: screenshot of the list with home-assistant disabled.

To leave Claude Code, type `/exit`. To remove Home Assistant completely: `claude mcp remove home-assistant`.

[← Back to the built-in MCP guide](BUILT-IN-MCP.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md)
