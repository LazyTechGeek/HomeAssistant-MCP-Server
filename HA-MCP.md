# ha-mcp: Community MCP Server for Home Assistant

▶ **Watch the video:** [Give AI the Keys to Your Home Assistant (HA-MCP Setup Guide)](https://youtu.be/eBTRwECvjQY)

*Article last updated: 11 December 2026*

This is the **community ha-mcp** integration, installed from the Home Assistant Marketplace. It's separate from the built-in MCP Server covered in the [built-in MCP Server guide](BUILT-IN-MCP.md).

> **Why start with the account?** The installer asks for the account's details partway through, so it's smoother to set it up **first** and have it ready.

## Contents

1. [Choose and set up the account the server uses](#step-1--choose-and-set-up-the-account-the-server-uses)
2. [Install HA-MCP from the Marketplace](#step-2--install-ha-mcp-from-the-marketplace)
3. [Fill in the HA-MCP Server settings](#step-3--fill-in-the-ha-mcp-server-settings)
4. [Name and assign](#step-4--name-and-assign)
   - [Use HA-MCP with Assist](#use-ha-mcp-with-assist) (no remote access needed)
5. [Copy the connect URL](#step-5--copy-the-connect-url)
6. [Paste the URL into your AI app](#step-6--paste-the-url-into-your-ai-app)

## Step 1 – Choose and set up the account the server uses

ha-mcp acts as a Home Assistant **administrator**. Anything the AI changes is done as that account. Pick one option:

| | Option A: Dedicated account *(recommended)* | Option B: Long-lived token on your own account |
|---|---|---|
| What you create | A new admin person just for HA-MCP | A token on your own profile |
| What you type into the installer | That account's **user name and password** (used once, then HA-MCP makes its own token) | The **token** |
| Works from outside your home network if it leaks? | No, it's local-only | **Yes** |
| Changes show in the logbook as | The HA-MCP account | You |
| Easy to switch off? | Yes, disable that one account | Delete the token |

### Option A – Dedicated account *(recommended)*

▶ **Watch this step:** [Option A – Dedicated account (3:12)](https://youtu.be/eBTRwECvjQY?t=192)

The official docs say to use **Settings → People → Add person**, but all HA-MCP needs is a **login**, so **Add user** is simpler. (A *person* is only needed if you want to track someone's presence, like who's home.)

Click **Settings** at the bottom of the sidebar.

![Settings in the sidebar](images/ha-mcp-account-1-settings.png)

Scroll to the bottom of Settings and click **People**.

![People in the Settings list](images/ha-mcp-account-2-people.png)

Click the **Users** tab at the top.

![The Users tab](images/ha-mcp-account-3-users-tab.png)

Click **Add user** in the bottom right.

![Add user button](images/ha-mcp-account-4-add-user.png)

Create the account as follows:

| Field | What to enter |
|---|---|
| **Display name** | Anything you'll recognise, for example `HA-MCP` |
| **Username** | For example `ha-mcp`. Note it down: you'll type it into the installer. |
| **Password** / **Confirm password** | A strong password. It's only used once, during setup. |
| **Local access only** | Turn **on** (starts off) |
| **Administrator** | Turn **on** (starts off) |

Then click **Create**.

> **Why "Local access only"?** HA-MCP runs inside Home Assistant itself, so this account never needs to log in from outside your network. Apps like Claude and ChatGPT don't log in as this account: they connect through HA-MCP's own URL. If this account's details ever leaked, nobody could use them from the internet.

![Add user form with Local access only and Administrator turned on](images/ha-mcp-account-5-add-user-form.png)

> **Never use your own login here.** If you want to use your own account, use Option B instead.

### Option B – Long-lived token on your own account

▶ **Watch this step:** [Option B – Long-lived token (4:20)](https://youtu.be/eBTRwECvjQY?t=260)

> **Better: make the token on a dedicated account.** A token always belongs to the account you're logged in as when you create it, so anything the AI does shows as *you*. You don't have to, but it's better to first create a dedicated admin account (the same steps as Option A), log out, log in to Home Assistant as that account, then follow the steps below. The AI's changes then show under that account, and you can disable it without touching your own login. (Thanks to Jason Wienert for pointing this out.)

At the bottom of the sidebar, click your **profile name**.

![Your profile name at the bottom of the sidebar](images/ha-mcp-token-1-profile.png)

At the bottom of your profile page, click **Security**.

![Security in the profile options](images/ha-mcp-token-2-security.png)

Scroll to the bottom of the page to **Long-lived access tokens** and click **Create token**.

![Create token button](images/ha-mcp-token-3-create-token.png)

Give the token a name you'll recognise later, for example `HA-MCP`, and click **Create token**.

![Naming the token HA-MCP](images/ha-mcp-token-4-name.png)

Click **Copy** and paste the token somewhere safe, like a password manager.

> **You'll only see this token once.** If you lose it, delete it and create a new one. **Treat it like a password:** it gives full administrator access to your Home Assistant, from anywhere, for 10 years. Never share it or post it in screenshots.

![Token created, with the Copy button highlighted](images/ha-mcp-token-5-copy.png)

Once you close the box, your new token appears in the list. You can delete it from here at any time with the bin icon, which immediately stops anything using it.

![The HA-MCP token in the list of long-lived access tokens](images/ha-mcp-token-6-created.png)

> **Tip:** while you're on the Security page, check your other tokens and delete any you no longer use, and consider turning on **multi-factor authentication** for your account.

## Step 2 – Install HA-MCP from the Marketplace

▶ **Watch this step:** [Install HA-MCP (5:14)](https://youtu.be/eBTRwECvjQY?t=314)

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

## Step 3 – Fill in the HA-MCP Server settings

### The account

Fill in **one** of these, depending on your choice in Step 1.

**Option A – dedicated account (recommended):** leave **Administrator access token** empty. Enter the account's **user name** (for example `ha-mcp`) and its **password**.

![Option A: user name and password filled in](images/ha-mcp-7a-account-user.png)

> HA-MCP uses the password once to create its own token for this account, then forgets it.

**Option B – token:** paste your token into **Administrator access token**. Leave the user name and password empty.

![Option B: administrator access token filled in](images/ha-mcp-7b-account-token.png)

### How AI apps connect

For this guide, leave both settings on their defaults: **Disabled** and **This machine only (loopback)**. You can change them later in the integration options.

![Remote access and network access options](images/ha-mcp-8-server-form-access.png)

> **Do I need Remote access? Probably not to start with.**
>
> HA-MCP has no AI of its own. It's a toolbox, and an AI uses it. Where that AI lives decides what you need:
>
> | The AI you talk to | Example | Remote access needed? |
> |---|---|---|
> | **Inside Home Assistant**: an AI integration (OpenAI, Google, Anthropic…) set up as your **Assist conversation agent** | Typing or speaking to Assist | **No.** It works with the defaults. You just tick HA-MCP in the agent's settings (see [Use HA-MCP with Assist](#use-ha-mcp-with-assist)). |
> | **Outside Home Assistant**: an AI app or website | Claude or ChatGPT on the web, desktop or phone | **Yes.** The app has to reach HA-MCP over the internet, so switch on a Remote access option. See [Use HA-MCP with Remote Access (Muse)](HA-MCP-REMOTE.md). |

<!-- TO CONFIRM on camera: with Remote access Disabled and no connector, ask ChatGPT/Claude web to do something and show it can't. -->

What the options do:

**Remote access through Home Assistant** lets apps like Claude and ChatGPT connect over the internet, through your Home Assistant address (Home Assistant Link / Nabu Casa works).

| Option | What it means |
|---|---|
| **Disabled** *(default)* | No remote access |
| **Home Assistant sign-in** | The app opens a Home Assistant login and you sign in with an administrator account. Safer. |
| **Legacy OAuth (Client ID and Secret)** | For apps that need a Client ID and Secret pasted in. Most people won't need it. |
| **Secret URL (no sign-in)** | The link itself is the password. Simplest, but anyone who has it can use every tool. |

<!-- DECISION: which option the guide recommends for Claude/ChatGPT, once Dave has tested -->

**Network access** lets devices connect to the server's own port directly, without going through Home Assistant:

| Option | What it means |
|---|---|
| **This machine only (loopback)** *(default)* | Nothing else can connect directly. The safe choice. |
| **Local network** | Other devices at home (for example a PC running Claude Code) can connect, using a secret local URL from the Configure screen |

Click **Submit**.

## Step 4 – Name and assign

Leave the device name as **HA-MCP Server**. Optionally pick an **Area** (I used the room my Home Assistant box is in). Click **Finish**.

![Name and assign, with an area chosen](images/ha-mcp-9-name-and-assign.png)

You'll land on the **HA-MCP Server** device page.

![HA-MCP Server device page](images/ha-mcp-10-device-page.png)

> **"+2 disabled entities"** are the **Access** and **Read Only Mode** switches (Read Only Mode was added in 9.4.0). Both are disabled on purpose, so leave them. If you enable them, they become on/off switches that automations could flip by accident. You can turn Read Only Mode on from the HA-MCP panel instead.

▶ **Watch this step:** [The HA-MCP panel and settings (8:24)](https://youtu.be/eBTRwECvjQY?t=504)

An **HA-MCP** panel also appears in your sidebar. It's where you manage tools and server settings.

![HA-MCP in the sidebar](images/ha-mcp-14-sidebar-panel.png)

Open it to see every tool HA-MCP gives the AI, grouped by area, with a switch for each. The **Read Only Mode** switch at the top stops the AI changing anything: it can look but not touch.

![HA-MCP Settings panel, Tools tab](images/ha-mcp-15-settings-panel.png)

> **Changed a setting? Restart HA-MCP.** Most settings say *Restart required*. When you change one, a **"Saved. Restart required."** message pops up at the bottom. Scroll back to the top and click **Restart HA-MCP Server** in the banner. (Or use **⋮ → Reload** on the HA-MCP entry in **Settings → Devices & services**.) Then start a new conversation with your AI.

![Saved. Restart required.](images/ha-mcp-17a-saved-toast.png)

![Restart HA-MCP Server banner](images/ha-mcp-17-restart-banner.png)

<!-- TO EXPLAIN: other tabs (Server Settings, Backups, Tool Security Policies, Entity Visibility, Accessibility) -->

<!-- TO CONFIRM: any restart prompt after Finish -->

## Use HA-MCP with Assist

▶ **Watch this step:** [OpenAI (11:52)](https://youtu.be/eBTRwECvjQY?t=712) · [Claude (14:40)](https://youtu.be/eBTRwECvjQY?t=880)

If you already have an AI conversation agent in Home Assistant, give it HA-MCP's tools. No remote access needed. Don't have one yet? See [Set up an AI conversation agent (Claude, ChatGPT or Gemini)](AI-AGENT.md). Any AI conversation agent works (Ollama too); those three are just the examples documented.

1. Go to **Settings → Devices & services** and open your AI integration (for example **OpenAI Conversation**, not AI Task).
2. Click the **cog** on the conversation agent your Assist uses.
3. Under **AI tools**, tick **HA-MCP Server (tool search)**. Leave **Device control** ticked.
4. Check **Maximum tokens** isn't tiny. **150 is too low**: it gets cut off halfway through building something. Around **1000** works.
5. Click **Submit**.

![OpenAI agent AI tools, with HA-MCP Server (tool search)](images/ha-mcp-16-agent-ai-tools.png)

▶ **Watch this step:** [Demo: creating an automation with Assist (16:17)](https://youtu.be/eBTRwECvjQY?t=977)

Now ask Assist something like:

```
Create an automation called Bedroom Light Off Hall Light that turns off the hall light when the bedroom light turns on.
```

> **The model matters.** With `gpt-4o-mini`, it guessed made-up entity names (`light.hall_light`) instead of searching, and created an automation with **Unknown entity** errors. A newer, bigger model searched first and got it right first time. Always open the automation and check it.

> **Tip:** give devices **aliases** that match how you talk (entity → **Voice assistants → Add alias**). My hall light is a switch called just "Hall", so I added "Hall light".

<!-- TO ADD: screenshot of the working automation; exact model name that worked -->

## Step 5 – Copy the connect URL

On the device page, click **HA-MCP — Manage Home Assistant with AI**.

![Open the HA-MCP integration](images/ha-mcp-11-open-integration.png)

On the **HA-MCP Server** entry, click the **cog** (Configure).

![Configure the HA-MCP Server entry](images/ha-mcp-12-configure-cog.png)

The Configure screen shows your **Connect URL(s)**: one through Home Assistant Link / Nabu Casa, one for your local network.

![Configure screen with the connect URLs blurred](images/ha-mcp-13-configure-screen.png)

<!-- TO CHECK: install was set to Remote access = Disabled, but this screen shows connect URLs and Authentication mode = "Sign in with Home Assistant (OAuth)". Confirm whether the webhook is actually live. -->

> **Treat this URL like a password**, especially with the Secret URL option.

<!-- SCREENSHOT: Connect URL, with the URL blurred -->

## Step 6 – Paste the URL into your AI app

Paste the URL into your AI app. The steps differ by app:

- Muse: [Use HA-MCP with Remote Access (Muse)](HA-MCP-REMOTE.md)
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
