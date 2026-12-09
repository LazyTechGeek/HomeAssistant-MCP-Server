# Set Up an AI Conversation Agent (Claude or ChatGPT)

▶ **Watch the video:** [Give AI the Keys to Your Home Assistant (HA-MCP Setup Guide)](https://youtu.be/eBTRwECvjQY)

*Last updated: 8 December 2026*

Before HA-MCP can do anything from Assist, Home Assistant needs an **AI conversation agent**: the AI that Assist talks to. This guide adds one using either:

- **Anthropic** (that's **Claude**)
- **OpenAI** (that's **ChatGPT**)

You only need one. Once it's set up, go back to the [HA-MCP guide](HA-MCP.md#use-ha-mcp-with-assist) to give it access to HA-MCP.

## What you need

- An **API key** from Anthropic or OpenAI. Don't have one yet? See [Get an API key](#get-an-api-key).
- A payment method on that account. API keys are **pay-as-you-go** and billed separately from a Claude or ChatGPT subscription, so set a spend limit (covered below).

## Contents

1. [Add the integration](#step-1--add-the-integration)
2. [Claude (Anthropic)](#step-2a--claude-anthropic) **or** [ChatGPT (OpenAI)](#step-2b--chatgpt-openai)
3. [Make it your Assist agent](#step-3--make-it-your-assist-agent)
4. [Get an API key](#get-an-api-key): [Claude](#claude-api-key) · [OpenAI](#openai-api-key)

## Step 1 – Add the integration

1. Go to **Settings**.

   ![Settings in the sidebar](images/agent-1-settings.png)

2. Open **Devices & services**.

   ![Devices & services](images/agent-2-devices-services.png)

3. Click **+ Add integration** (bottom right).

   ![Add integration button](images/agent-3-add-integration.png)

Now follow **either** 2A for Claude **or** 2B for ChatGPT.

## Step 2A – Claude (Anthropic)

1. Search for **Anthropic** and select it.

   ![Searching for Anthropic](images/agent-claude-4-search-anthropic.png)

2. It loads for a moment, then asks for your **API key**. Paste it in and click **Submit**. No key yet? [Get a Claude API key](#claude-api-key), then come back.

   ![API key field](images/agent-claude-6-api-key-field.png)

   ![Key pasted, Submit](images/agent-claude-15-paste-key-submit.png)

3. **Name and assign:** it creates two devices, **Claude AI Task** and **Claude conversation**. You can leave the names, optionally pick an area, then click **Finish**.

   ![Name and assign](images/agent-claude-16-name-and-assign.png)

4. On the Anthropic integration page, the **cog** next to **Claude conversation** opens the agent's settings. This is where you'll tick **HA-MCP Server (tool search)** later.

   ![Anthropic integration page](images/agent-claude-17-anthropic-integration-page.png)

   ![Claude conversation settings: AI tools](images/agent-claude-18-ai-tools.png)

5. **Model (optional):** the default is **Claude Haiku 5.5**, which is quick and cheap. To change it, untick **Recommended model settings** and pick another model. Sonnet is a good middle ground. Bigger models cost more per message.

   ![Model settings](images/agent-claude-19-model-settings.png)

   ![Model list](images/agent-claude-20-model-list.png)

Go to [Step 3](#step-3--make-it-your-assist-agent).

## Step 2B – ChatGPT (OpenAI)

1. Search for **OpenAI** and select it.

   ![Searching for OpenAI](images/agent-openai-4-search-openai.png)

2. Paste your **API key** and click **Submit**. No key yet? [Get an OpenAI API key](#openai-api-key), then come back.

   ![Key pasted, Submit](images/agent-openai-13-paste-key-submit.png)

3. **Name and assign:** OpenAI creates several devices (AI Task, Conversation and more). Leave the names, optionally pick an area, then click **Finish**.

   ![Name and assign](images/agent-openai-14-name-and-assign.png)

4. On the OpenAI integration page, scroll to **OpenAI Conversation** and click its **cog**. That's where you'll tick **HA-MCP Server (tool search)** later.

   ![OpenAI integration page](images/agent-openai-15-openai-integration-page.png)

5. **Model:** new setups default to **gpt-6-luna** with **3000** maximum tokens, which works well. If you set up OpenAI a while ago, untick **Recommended model settings** and check these. An old small model or a low token limit (like 150) causes errors and guessed entity IDs.

   ![OpenAI conversation settings](images/agent-openai-18-new-agent-defaults.png)

## Step 3 – Make it your Assist agent

1. Go to **Settings → Voice assistants**.
2. Open your assistant and set **Conversation agent** to **Claude conversation** or **OpenAI Conversation**.
3. Click **Update**.

Then head back to the [HA-MCP guide](HA-MCP.md#use-ha-mcp-with-assist) and tick **HA-MCP Server (tool search)** in the agent's settings.

---

## Get an API key

Your API key is like a password: anyone with it can run up charges on your account. Copy it somewhere safe, never share it, and set a spend limit.

### Claude API key

1. Go to **[platform.claude.com/keys](https://platform.claude.com/keys/)** and sign in (Google or email).

   ![Claude Console sign-in](images/agent-claude-7-console-sign-in.png)

   ![Choose an account](images/agent-claude-8-choose-google-account.png)

   ![Continue](images/agent-claude-9-continue.png)

2. Click **Create key**, then choose **Continue with an API key**.

   ![Create key](images/agent-claude-10-create-key.png)

   ![Continue with an API key](images/agent-claude-11-continue-with-api-key.png)

3. Give it a name such as **Home Assistant**, and set **Expires** to about a year rather than Never. Never shows a warning, and an expiry date means a forgotten key stops working on its own. Click **Create key**.

   ![Create API key form](images/agent-claude-12-create-api-key-form.png)

   ![Never expires warning](images/agent-claude-12b-expires-never-warning.png)

4. **Copy the key now.** It's only shown once. If you lose it, delete it and create a new one, then update it in Home Assistant (the integration's **⋮ → Reconfigure**).

   ![Save your API key](images/agent-claude-13-save-api-key.png)

   ![Key in the list](images/agent-claude-14-key-created.png)

[← Back to Claude setup](#step-2a--claude-anthropic)

### OpenAI API key

1. Go to **[platform.openai.com/api-keys](https://platform.openai.com/api-keys)** and sign in.

   ![OpenAI Platform sign-in](images/agent-openai-7-platform-sign-in.png)

2. Click **API Keys** in the sidebar, then **Create new secret key** (top right).

   ![API Keys in the sidebar](images/agent-openai-8-sidebar-api-keys.png)

   ![Create new secret key](images/agent-openai-9-create-new-secret-key.png)

3. Fill in the form:
   - **Name:** e.g. Home Assistant
   - **Expiration:** Custom → **365 days** (Never shows a warning)
   - **Monthly spend limit:** **Set hard limit**, e.g. $10
   - **Permissions:** All

   Then click **Create secret key**.

   ![Create secret key form](images/agent-openai-10-create-secret-key-form.png)

   ![Never expires warning](images/agent-openai-10b-expiry-never-warning.png)

4. **Copy the key now.** It's only shown once. If you lose it, create a new one and update it in Home Assistant (the integration's **⋮ → Reconfigure**).

   ![Save your key](images/agent-openai-11-save-your-key.png)

   ![Key in the list](images/agent-openai-12-key-created.png)

[← Back to ChatGPT setup](#step-2b--chatgpt-openai)

---

*Versions used for the screenshots in this guide (December 2026):*

- *Home Assistant installation method: Home Assistant OS*
- *Home Assistant Core: 2026.12.0*
- *Supervisor: 2026.12.0*
- *Operating System: 18.4*
- *Frontend: 20261125.4*

*If a screen or setting looks different on your system, it may be because you're on a different version.*
