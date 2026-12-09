# Use HA-MCP with Remote Access (Muse)

▶ **Watch the video:** [Remote access & Muse (15:17)](https://youtu.be/GzMvNu_40NM?t=917). The video gives an overview; this guide has the full steps.

*Last updated: 9 December 2026*

This guide connects an AI app that runs **outside** Home Assistant to HA-MCP, so you can chat with it and have it control your home. It assumes you've already installed HA-MCP by following the [HA-MCP guide](HA-MCP.md).

This version covers **Muse** (Meta's AI app, at [muse.ai](https://muse.ai/)). More apps may be added later.

> **Using Assist inside Home Assistant?** You don't need any of this. Assist works with remote access switched off. See [Use HA-MCP with Assist](HA-MCP.md#use-ha-mcp-with-assist).

> **Before you start, a word of caution.** Meta says it doesn't review custom connectors, and that the agent may take unexpected actions. In my test, Muse changed things in Home Assistant **without asking for approval first**. Your chats with Muse (including anything it reads from Home Assistant) are also used to develop and improve AI at Meta. See [Stay in control](#stay-in-control) at the end.

## What you need

- HA-MCP installed: the community version from the Marketplace, not Home Assistant's built-in MCP Server ([HA-MCP guide](HA-MCP.md))
- Home Assistant reachable from the internet over **HTTPS**. Home Assistant Cloud (Nabu Casa) works.
- A free Muse account (sign in with your mobile number or email)

## Contents

1. [Use an account that can sign in remotely](#step-1--use-an-account-that-can-sign-in-remotely)
2. [Turn on remote access in HA-MCP](#step-2--turn-on-remote-access-in-ha-mcp)
3. [Copy the external connect URL](#step-3--copy-the-external-connect-url)
4. [Connect Muse](#step-4--connect-muse)
5. [Confirm it's working](#step-5--confirm-its-working)
6. [Stay in control](#stay-in-control)

## Step 1 – Use an account that can sign in remotely

When you connect Muse, it opens a Home Assistant sign-in page. That sign-in comes from **outside** your home network, so the account you use must **not** be set to **Local access only**. Otherwise it won't work.

**I strongly advise creating a separate account just for this.** Go to **Settings → People → Add person** and fill it in:

| Setting | Value |
|---|---|
| **Display name** | `HA-MCP Remote` |
| **Username** | `ha-mcp-remote` |
| **Password** | A strong password you don't use anywhere else |
| **Allow login** | On |
| **Local access only** | **Off** |
| **Administrator** | On |

Click **Create**.

![Add user form with Local access only turned off](images/ha-mcp-remote-1-user-local-access-off.png)

Anything Muse changes shows up in Home Assistant under this name, and you can disable the account at any time to cut Muse off straight away.

> **What about the `ha-mcp` account from the HA-MCP guide?** It's set to **Local access only**, so it can't sign in here. You *could* edit it and turn **Local access only** off, but I don't recommend it. HA-MCP itself uses that account, and keeping it local-only means its details are useless outside your home if they ever leak.

## Step 2 – Turn on remote access in HA-MCP

1. Go to **Settings → Devices & services** and search for **HA-MCP**. Open **HA-MCP — Manage Home Assistant with AI**.

   ![Devices & services, searching for HA-MCP](images/ha-mcp-remote-2-search.png)

2. On the **HA-MCP Server** entry, click the **cog** (Configure).

   ![The Configure cog on the HA-MCP Server entry](images/ha-mcp-remote-3-configure-cog.png)

3. Check **Authentication mode** is set to **Sign in with Home Assistant (OAuth)**. That's the default, so you probably won't need to change it.

   ![Authentication mode set to Sign in with Home Assistant (OAuth)](images/ha-mcp-remote-4-auth-mode.png)

4. Scroll about halfway down the form to **Remote access via webhook**, tick it, then click **Submit**.

   ![Remote access via webhook ticked, and Submit](images/ha-mcp-remote-5-webhook-ticked.png)

5. Click **Finish**.

   ![Options successfully saved](images/ha-mcp-remote-6-options-saved.png)

> **Why Sign in with Home Assistant?** You'll paste the URL into a chat with Muse. With this mode, the URL alone isn't enough to get in: Home Assistant asks for a username and password too. With the **Secret URL** mode, the link itself is the password, and it would end up in your chat history.

## Step 3 – Copy the external connect URL

Click the **cog** again. Near the top, under **Connect URL(s)**, you'll now see two URLs:

- **External**: starts with `https://` and goes through Home Assistant Cloud (for example `https://….ui.nabu.casa/api/webhook/mcp_…`). **This is the one you need.**
- **Internal**: your local address (for example `http://192.168.…`). Muse can't reach this one.

Copy the **external** URL.

![Connect URLs, with the external one highlighted (blurred)](images/ha-mcp-remote-7-connect-urls.png)

> **Keep this URL private.** It contains your webhook ID. Sign-in still protects it, but don't put it in screenshots or public posts.

## Step 4 – Connect Muse

1. Go to [muse.ai](https://muse.ai/) and sign in (or create a free account).

   ![Muse sign-in page](images/ha-mcp-remote-muse-1-login.png)

   The first time, you'll be asked to accept Meta's terms. Click **Confirm**.

   ![Welcome to Muse](images/ha-mcp-remote-muse-2-welcome.png)

2. Start a **new chat** and send this, with your external URL pasted in place of `PASTE_URL_HERE`:

   ```
   I want to add a custom MCP connector for my Home Assistant.

   Server URL: PASTE_URL_HERE

   It's HA-MCP, a self-hosted MCP server that lets you manage my Home Assistant smart home. It authenticates with OAuth: you sign in with my Home Assistant account. Please set it up and send me the secure connect link.
   ```

   > There's no "Add custom connector" button in Muse's Settings. You set it up by asking in a chat like this.

3. Muse asks **"Allow Muse to share information with…"** your Home Assistant address. Click **Always allow this site**. (If you click **Allow once**, it asks again straight away.)

   ![Allow Muse to share information: Always allow this site](images/ha-mcp-remote-muse-3-always-allow.png)

4. Muse checks your server, then shows a **Ha Mcp** connector card. Click **Connect**.

   ![Ha Mcp connector card with Connect](images/ha-mcp-remote-muse-4-connect-card.png)

5. Read Meta's warning about custom connectors, then click **Connect**.

   ![Meta's custom connector warning](images/ha-mcp-remote-muse-5-warning.png)

6. A Home Assistant sign-in page opens. It says you're about to give **https://agent.meta.ai** access to your Home Assistant. Sign in with the remote account from [Step 1](#step-1--use-an-account-that-can-sign-in-remotely) (for example `ha-mcp-remote`) and click **Log in**.

   ![Home Assistant sign-in page for Muse](images/ha-mcp-remote-muse-6-ha-sign-in.png)

7. You'll briefly see **Connected**, then you're back in the Muse chat. Muse doesn't always confirm on its own, so tell it:

   ```
   I've signed in and it said connected. Please finish the setup: list the tools you can see, and do a harmless read-only test, such as telling me how many lights I have.
   ```

   Muse lists the HA-MCP tools it can see (77 in my test: 31 that only read, 46 that can change things) and tells you how many lights you have. If it gets that right, it's connected.

## Step 5 – Confirm it's working

Run two quick tests. Swap in the name of a light you actually have.

### Test 1: turn a light on or off

Pick something you can see change straight away. Here's an example prompt:

```
Turn off the Kitchen light.
```

![Muse turning off the Kitchen light](images/ha-mcp-remote-muse-7-light-test.png)

In my test it took about 30 seconds the first time, while Muse worked out which entity was my Kitchen light. It saves a memory of that, so it may be quicker next time.

### Test 2: create an automation

Here's an example of the kind of prompt to use:

```
Create an automation called "Muse test" that turns on the Kitchen light at 7am every day. Tell me which entity ID you're using, and leave the automation disabled.
```

![Muse creating the Muse test automation](images/ha-mcp-remote-muse-8-automation-test.png)

Asking for it disabled means nothing fires by surprise. Check it appears in your automations list, then delete it when you're done.

That's it: Muse can now read and control your Home Assistant through HA-MCP.

> **Muse isn't part of Assist.** It isn't a Home Assistant conversation agent, so you talk to it in the Muse website or app, not in Home Assistant's Assist.

## Stay in control

- **Muse acts without asking.** In my test it turned off a light and created an automation with no approval step. Ask it to leave new automations disabled until you've checked them.
- **Limit what it can do** in the **HA-MCP** sidebar panel: turn on **Read Only Mode** so it can look but not change anything, or switch off individual tools on the **Tools** tab.
- **Cut it off completely** by disabling the `ha-mcp-remote` user (**Settings → People**), or by unticking **Remote access via webhook** in HA-MCP's Configure screen.
- **Free plan:** Muse's free plan has a weekly usage limit (see **Settings → General → Usage**).

---

*Versions used for the screenshots in this guide (6 December 2026):*

- *Home Assistant installation method: Home Assistant OS*
- *Home Assistant Core: 2026.12.0*
- *Supervisor: 2026.12.0*
- *Operating System: 18.4*
- *Frontend: 20261125.4*
- *HA-MCP: v9.4.0*
- *Muse: web version (muse.ai), free plan*

*If a screen or setting looks different on your system, it may be because you're on a different version.*
