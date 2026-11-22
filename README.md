# Home Assistant MCP Server

Connect an AI app like Claude or ChatGPT to Home Assistant, so you can chat to your smart home: control devices, check your logs, and write automations that already use your real entity IDs. It uses the **Model Context Protocol (MCP) Server** integration that's built into Home Assistant, so there's nothing to install from HACS.

▶ **Watch the video:** [VIDEO TITLE](https://youtu.be/VIDEO_ID)

[![Watch the video](https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg)](https://youtu.be/VIDEO_ID)

*Article last updated: DD Month 2026*

<!-- TOC -->
**Contents**

1. [What you need](#what-you-need)
2. [Enable the MCP Server](#step-1--enable-the-mcp-server)
3. [Decide what the AI can access](#step-2--decide-what-the-ai-can-access)
4. [Create a dedicated account *(optional, recommended)*](#step-3--create-a-dedicated-account-optional-recommended)
5. [Copy your MCP Server URL](#step-4--copy-your-mcp-server-url)
6. [Connect your AI app](#step-5--connect-your-ai-app)
7. [Test it](#step-6--test-it)

- [Ideas to try](#ideas-to-try)
- [Turning it off](#turning-it-off)
- [Troubleshooting](#troubleshooting)
<!-- /TOC -->

## What you need

- Home Assistant 2025.2 or newer
- An AI app that supports MCP (this guide covers Claude, ChatGPT, Claude Code, Codex and OpenCode)
- For cloud apps (Claude, ChatGPT): Home Assistant reachable from the internet over **HTTPS on the standard port**. Home Assistant Link (Nabu Casa) is the easiest. Using DuckDNS? See [Remote access and DuckDNS](#remote-access-and-duckdns).
- An administrator account if you want the AI to see everything (see Step 2)

## Step 1 – Enable the MCP Server

▶ **Watch this step:** [Enable the MCP Server (0:00)](https://youtu.be/VIDEO_ID?t=0)

Go to **Settings → System → AI**. On the **Model Context Protocol** card, click **Enable**.

![Model Context Protocol card with the Enable button](images/enable-mcp-button.png)

You don't need to add OpenAI, Claude or any other AI integration first. Those are for Home Assistant's own AI features (Assist and AI tasks), which is a different thing.

**No card or Enable button?** Go to **Settings → Devices & services → Add integration**, search for **Model Context Protocol**, and add it.

Once it's enabled, the card shows your URLs:

![Model Context Protocol card showing the Main URL and Individual URLs](images/mcp-enabled-urls.png)

- **Main URL** (`/api/mcp`): gives the AI the tool sets you choose with the cog
- **Individual URLs**: one tool set each, for example **Device control** (`/api/mcp/assist`) and **Home Assistant** (`/api/mcp/homeassistant`). Some integrations add their own, like Frigate.

To switch it off later, use the three-dot menu on the card and choose **Disable**.

## Step 2 – Decide what the AI can access

▶ **Watch this step:** [Decide what the AI can access (0:00)](https://youtu.be/VIDEO_ID?t=0)

Click the **cog** next to **Main URL**:

![Main URL options with Expose all AI tools on](images/mcp-options-expose-all-on.png)

- **Expose all AI tools** (on by default): gives the AI every tool set, including ones integrations add later. Turn it off to pick your own.
- **AI tools**: appears when the option above is off.
  - **Device control**: only the devices you've exposed to voice assistants (**Settings → Voice assistants → Expose**). It can control those, nothing else.
  - **Home Assistant**: everything, including unexposed entities, logs, history and integrations. Needs an administrator account.
  - Integrations can add their own sets, for example **Frigate Services**.

  ![AI tools list with Device control, Home Assistant and Frigate Services](images/mcp-options-ai-tools-list.png)

  The **Home Assistant** set can: search all your entities, devices, areas, automations, scripts and scenes; run any action; test templates; list integrations and their errors, and reload them; read your logs; get history statistics; and get system info. It can't create or edit automations or dashboards.
- **Require an administrator account** (on by default): only admins can log in through the Main URL. Always on when the Home Assistant set is exposed.
- **Read-only** (off by default): the AI can look but not touch. It can read states and logs, but can't switch anything or reload integrations.

These options only apply to the **Main URL**. Individual URLs ignore them and are never read-only.

| Setup | Can see | Can change |
|---|---|---|
| Non-admin account (Device control) | Exposed devices only | Those devices |
| Non-admin + read-only | Exposed devices only | Nothing |
| Admin (Home Assistant set) | Everything | Anything |
| Admin + read-only | Everything | Nothing |

> **Tip:** new to this? Start with **Read-only** turned on. Once you trust it, turn it off.

Full details: [official MCP Server documentation](https://www.home-assistant.io/integrations/mcp_server/).

## Step 3 – Create a dedicated account *(optional, recommended)*

▶ **Watch this step:** [Create a dedicated account (0:00)](https://youtu.be/VIDEO_ID?t=0)

Instead of logging your AI app in with your own account, create one just for it:

1. Go to **Settings → People → Users** *(PLACEHOLDER: confirm menu path)* and click **Add user**
2. Name it something obvious, like `MCP Admin`
3. Turn **Administrator** on only if you want the full Home Assistant tool set
4. Make sure **Can only log in from the local network** is **off**, because cloud AI apps connect from the internet

Why bother?

- **Kill switch:** disable the account or change its password and the AI loses access, without touching your own login or other apps
- **See what it did:** changes show in the logbook as made by `MCP Admin`

Using a non-admin account? The Main URL requires an admin by default. Either use the **Device control** URL, or in the Main URL settings tick only **Device control** and turn off **Require an administrator account**.

## Step 4 – Copy your MCP Server URL

Click **copy** next to the URL you want (usually the **Main URL**).

> **Watch out:** the copy button copies the address you're **currently browsing on**. If you're at home on something like `http://192.168.1.10:8123`, you'll get your local address, and cloud apps will reject it.

![Claude rejecting an http address](images/claude-5b-http-url-error.png)

Either open Home Assistant on your remote address and copy it from there, or type it yourself: your remote address followed by `/api/mcp`, for example:

```
https://EXAMPLE.ui.nabu.casa/api/mcp
```

### Remote access and DuckDNS

- **Home Assistant Link (Nabu Casa):** works as it is.
- **DuckDNS:** *(PLACEHOLDER: confirm by testing)* Cloud apps can't connect to an address with a custom port, so `https://example.duckdns.org:8123/api/mcp` won't work. It should work if Home Assistant is reachable on the standard HTTPS port (443), for example through a reverse proxy like Nginx.
- **Local apps** (Claude Code, Codex, OpenCode) run on your computer. Codex and OpenCode can use a local address; Claude Code needs HTTPS.

## Step 5 – Connect your AI app

▶ **Watch this step:** [Connect Claude (0:00)](https://youtu.be/VIDEO_ID?t=0)

Pick your app. Each guide has screenshots and has been tested.

### 🟠 [Claude (website and desktop app) →](CLAUDE_AI.md)

### 🟢 [ChatGPT (website and desktop app) →](CHATGPT.md)

### ⌨️ [Claude Code →](CLAUDE_CODE.md)

### ⌨️ [Codex →](CODEX.md)

### ⌨️ [OpenCode →](OPENCODE.md)

## Step 6 – Test it

▶ **Watch this step:** [Test it (0:00)](https://youtu.be/VIDEO_ID?t=0)

Ask your AI to turn on a light:

```
Turn on the bedroom light
```

If the light comes on, you're done. Your AI app may ask permission the first time it uses a tool.

## Ideas to try

Once it's connected, here are some things to try. Replace the device names with your own.

**Write an automation with your real entity IDs.** Because the AI can see your entities, the YAML comes back ready to paste, with no blanks to fill in.

```
Using my Home Assistant devices and entities, create an automation: when I open my bedroom curtains, turn off the bedroom light. When I close the bedroom curtains, turn on the bedroom light.
```

**Troubleshoot a problem.**

```
I'm having a problem with PLACEHOLDER. Can you check my Home Assistant logs and tell me what's wrong and how to fix it?
```

**Ask about your cameras** (if you use Frigate).

```
PLACEHOLDER: Frigate prompt once tested
```

**Check what's on.**

```
Is anything still on downstairs? Turn it all off.
```

> The AI can't create or edit automations or dashboards directly. It writes the YAML and you paste it in. *(PLACEHOLDER: confirm)*

## Turning it off

- **Pause it:** disable the dedicated account, or turn on **Read-only**
- **Disconnect one app:** remove the connector in that app
- **Switch it off completely:** three-dot menu on the Model Context Protocol card → **Disable**

## Troubleshooting

- **"URL must start with https://"**: you copied your local address. See [Step 4](#step-4--copy-your-mcp-server-url).
- **Can't connect with a DuckDNS address**: remove the custom port. See [Remote access and DuckDNS](#remote-access-and-duckdns).
- **Login keeps failing**: the address you use must match the **External URL** (or **Internal URL**) in **Settings → System → Network**.
- **Locked out after failed logins**: check `ip_bans.yaml` in your config folder, remove your IP address, restart Home Assistant and try again.
- **Using a reverse proxy or tunnel**: make sure Home Assistant trusts forwarded headers (`use_x_forwarded_for` and `trusted_proxies`).
- **ChatGPT: "We couldn't confirm the connection" or "couldn't reach Home Assistant"**: the address must end with `/api/mcp`, not just `/mcp` or nothing. See the [ChatGPT guide](CHATGPT.md#step-3--connect-and-log-in).
- **ChatGPT: "Some app settings were rejected"**: you probably entered a local `http://` address. See [Step 4](#step-4--copy-your-mcp-server-url).
- **Non-admin account refused**: see the note at the end of [Step 3](#step-3--create-a-dedicated-account-optional-recommended).

---

If this helped, you can [buy me a coffee](https://buymeacoffee.com/lazytechgeek). ☕
