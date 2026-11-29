# ha-mcp: Community MCP Server for Home Assistant

*Draft. Steps are in order. Screenshots and exact wording get filled in one step at a time as each step is tested.*

This is the **community ha-mcp** integration, installed from the Home Assistant Marketplace. It's separate from the built-in MCP Server covered in the [main guide](README.md).

## Contents

1. [Install the MCP integration](#step-1--install-the-mcp-integration)
2. [Restart Home Assistant](#step-2--restart-home-assistant)
3. [Decide which administrator account the server acts as](#step-3--decide-which-administrator-account-the-server-acts-as)
4. [Add the HA-MCP Server integration](#step-4--add-the-ha-mcp-server-integration)
5. [Copy the connect URL](#step-5--copy-the-connect-url)
6. [Paste the URL into your AI agent](#step-6--paste-the-url-into-your-ai-agent)

## Step 1 – Install the MCP integration

In Home Assistant, click **Settings** at the bottom of the left-hand menu.

![Settings in the Home Assistant sidebar](images/ha-mcp-1-settings.png)

On the Settings page, click **Marketplace**.

![Marketplace highlighted in the Settings list](images/ha-mcp-2-marketplace.png)

In the Marketplace, search for **HA-MCP**. It appears under **Available** as **HA-MCP — Manage Home Assistant with AI**. Click it.

![Searching the Marketplace for HA-MCP](images/ha-mcp-3-search.png)

On the HA-MCP page, click **Install**.

![HA-MCP page with the Install button highlighted](images/ha-mcp-4-install.png)

A warning appears. HA-MCP is made by the community and isn't reviewed or supported by the Home Assistant project, so you install it at your own risk. Click **Install** again to confirm.

![Install warning with the Install button highlighted](images/ha-mcp-5-install-warning.png)

Home Assistant then asks what to add. Choose **HA-MCP Server (recommended)**.

![Choosing HA-MCP Server (recommended)](images/ha-mcp-6-choose-server.png)

| Option | What it is | Do you need it? |
|---|---|---|
| **HA-MCP Server** *(recommended)* | The full ha-mcp server, running inside Home Assistant. This is what your AI app connects to. | **Yes**, this is the one most people want. |
| **HA-MCP File & YAML Tools** *(optional)* | Extra tools that let the AI read and edit files and YAML (like `configuration.yaml`). They're off by default and need turning on separately. | **No**, not to get started. Only add it if you later want the AI editing your config files. |

> Want the File & YAML Tools later? Go to **Settings → Devices & services → Add integration**, search for **HA-MCP**, and choose **HA-MCP File & YAML Tools**. You can add it at any time.

## Step 2 – Restart Home Assistant

Restart Home Assistant so the integration loads.

<!-- SCREENSHOT (optional, quick): restart prompt -->

## Step 3 – Decide which administrator account the server acts as

The server acts as a Home Assistant **administrator account**. You have two options:

### Option 1 – A long-lived token on your account

Create a long-lived access token on your own account and use it with the server.

<!-- SCREENSHOT: Profile > Security > Long-lived access tokens -->

### Option 2 – A dedicated administrator account *(recommended)*

Create a separate account just for the AI, or use an existing admin account that isn't your own:

1. Add a **person** with **Allow person to login** on
2. Turn on **Local access only**
3. Turn on **Administrator**

> **Never use your own login for this option.** Create a separate account so you can switch it off or delete it later without affecting your own access.

<!-- SCREENSHOT: Add person dialog with the three options ticked -->

**Name ideas for the demo account** (pick one, and avoid a name that gives away a real account):

- `HA-MCP Demo`
- `AI Assistant Test`
- `MCP Guest Admin`

## Step 4 – Add the HA-MCP Server integration

*Wording from the official quick start; screenshots to be added as it's tested.*

1. If you chose **HA-MCP Server** straight after installing, you're already on this step. Otherwise, go to **Settings → Devices & services → Add integration**, search for **HA-MCP** and choose **HA-MCP Server**.

   <!-- SCREENSHOT: Add integration search with HA-MCP -->
   <!-- SCREENSHOT: choosing HA-MCP Server -->

2. Enter the **username and password** of the dedicated account from Step 3 (HA-MCP creates its own token), **or** paste your long-lived token if you chose Option 1.

   <!-- SCREENSHOT: credentials form (blur anything sensitive) -->

3. Choose how AI apps can connect. Both options start **off**, so turn on at least one:
   - **Remote access through Home Assistant**: for apps like Claude and ChatGPT. **Secret URL** is the simplest; **Home Assistant sign-in** adds a login.
   - **Network access: Local network**: for apps on your own network.

   <!-- SCREENSHOT: connection options -->

4. Click **Submit**.

> **Treat the Secret URL like a password.** Anyone who has it can control your home.

## Step 5 – Copy the connect URL

Copy the **connect URL** shown by the integration.

<!-- SCREENSHOT: Connect URL, with the URL blurred -->

## Step 6 – Paste the URL into your AI agent

Paste the URL into your AI agent. The steps differ by agent:

- Claude: <!-- SCREENSHOTS -->
- ChatGPT: <!-- SCREENSHOTS -->
- Claude Code: <!-- SCREENSHOTS -->
- Codex: <!-- SCREENSHOTS -->

---

*Versions used for the screenshots in this guide (29 November 2026):*

- *Home Assistant installation method: Home Assistant OS*
- *Home Assistant Core: 2026.11.2*
- *Supervisor: 2026.11.0*
- *Operating System: 18.4*
- *Frontend: 20261028.6*
- *HA-MCP: v9.3.0*

*If a screen or setting looks different on your system, it may be because you're on a different version.*
