# Home Assistant + AI: MCP Server Guides

Plug AI directly into Home Assistant so it can control your devices, check your logs for errors, create automations or even redesign your dashboards. There are two main MCP servers for Home Assistant. Pick the guide that matches the one you want.

▶ **Watch the video:** [Give AI the Keys to Your Home Assistant (HA-MCP Setup Guide)](https://youtu.be/eBTRwECvjQY)

## Which one do I need?

| | **HA-MCP** (community, Marketplace) | **Built-in MCP Server** |
|---|---|---|
| Where it comes from | Installed from the Home Assistant **Marketplace** | Already in Home Assistant (Settings → System → AI) |
| Control devices exposed to Assist | ✅ | ✅ |
| Create and edit automations, scripts and dashboards | ✅ | ❌ |
| Read logs, history and system health | ✅ | ❌ |
| Works with Assist (your OpenAI or Anthropic conversation agent) | ✅ | ❌ |
| Works with outside AI apps (Claude, ChatGPT, Claude Code, Codex, Muse) | ✅ with remote access | ✅ |
| Backups before AI changes, per-tool switches, approval rules | ✅ | ❌ |

**In short:** the built-in one is great for controlling devices. HA-MCP lets AI actually build and fix things.

## HA-MCP (community, from the Marketplace)

1. **[Install and set up HA-MCP](HA-MCP.md):** create the account it signs in with, install it from the Marketplace, the key settings, and give your conversation agent access to it. *(This is the one in the video.)*
2. **[Set up an AI conversation agent (Claude, ChatGPT or Gemini)](AI-AGENT.md):** add Anthropic, OpenAI or Google Gemini to Home Assistant, including how to get an API key. Other AI integrations (such as Ollama) work the same way. You need this before HA-MCP works with Assist.
3. **[Use HA-MCP with remote access (Muse)](HA-MCP-REMOTE.md):** connect an AI app outside Home Assistant, like Meta's Muse AI, including the exact prompts.

**Two ways to use HA-MCP:**

- **Inside Home Assistant (Assist):** no remote access needed. HA-MCP plugs into whichever AI conversation agent you've added to Home Assistant (OpenAI, Anthropic, Google Gemini, Ollama and others). Tick **HA-MCP Server (tool search)** in that agent's settings and Assist can use it. See guides 1 and 2.
- **From an AI app outside Home Assistant:** you chat in the app itself (web or desktop), not in Assist. Add HA-MCP to the app as a **custom connector** and turn on **remote access** in HA-MCP. See guide 3.

## Built-in MCP Server

1. **[Set up the built-in MCP Server](BUILT-IN-MCP.md):** enable it, choose what the AI can access, and copy your MCP Server URL.
2. Connect your AI app: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md)

## Got stuck?

Leave a comment on the video or join the [Lazy Tech Geek Discord](https://discord.gg/jEaremqDJd).
