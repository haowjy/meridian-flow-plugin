# Meridian Flow Plugin

Connect Claude.ai, Gemini, Claude Code, Codex, OpenCode, Antigravity, Pi, or any remote MCP client to your [Meridian Flow](https://www.meridian-flow.com/) Spaces over OAuth — no API key to copy.

## Quick setup

Paste this into your coding agent:

> Set up Meridian Flow in this coding agent using the guide at https://github.com/haowjy/meridian-flow-plugin/blob/main/INSTALL.md. Install the Meridian Flow plugin, then start the Meridian Flow MCP sign-in so I can approve it in my browser.

Or follow [INSTALL.md](INSTALL.md) manually. Using Meridian or Mars? See [Meridian or Mars](INSTALL.md#meridian-or-mars): one command installs it into every app you use, Antigravity and Pi included.

Your app gets your Space's starting Agent and its writing skills. To let it start Meridian Flow's agents too, see [Agents and skills](INSTALL.md#agents-and-skills).

## What's included

- **Remote MCP server (`.mcp.json`)**: Connects to `https://studio.meridian-flow.com/mcp` using Streamable HTTP + OAuth.
- **Meridian Flow skill (`skills/meridian-flow/SKILL.md`)**: Has every session and subagent open a Space first (checking `meridian.toml`), under its own agent name so it gets that Agent's permissions.
- **Plugin manifest (`.claude-plugin/`)**: One-step install for Claude.ai, Claude Code, Codex and Antigravity; Mars and Meridian read it too.
