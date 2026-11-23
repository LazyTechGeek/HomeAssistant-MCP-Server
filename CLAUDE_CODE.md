# Connect Claude Code

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)

*Article last updated: DD Month 2026*

Claude Code is Claude in your terminal. It needs an **HTTPS** address, so use your remote URL.

> PLACEHOLDER: steps from the official docs, still to test.

1. [Install Claude Code](https://claude.com/product/claude-code) and log in.
2. Add Home Assistant (replace the URL with yours):

   ```
   claude mcp add --transport http home-assistant https://EXAMPLE.ui.nabu.casa/api/mcp
   ```

3. Start the login:

   ```
   claude mcp login home-assistant
   ```

4. Log in to Home Assistant in the browser window that opens.
5. In Claude Code, run `/mcp` and choose `home-assistant` to check it's connected and see its tools.

[← Back to overview](README.md) · Other apps: [Claude](CLAUDE_AI.md) · [ChatGPT](CHATGPT.md) · [Claude Code](CLAUDE_CODE.md) · [Codex](CODEX.md) · [OpenCode](OPENCODE.md)
