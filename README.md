# Meridian Flow Plugin

Connect Claude Code, Codex, OpenCode, or any remote MCP client to your [Meridian Flow](https://www.meridian-flow.com/) Spaces over OAuth — no API key to copy.

## Quick setup

Paste this into your coding agent:

> Set up Meridian Flow in this coding agent using the guide at https://github.com/haowjy/meridian-flow-plugin/blob/main/INSTALL.md. Install the Meridian Flow plugin, then start the Meridian Flow MCP sign-in so I can approve it in my browser.

Or follow [INSTALL.md](INSTALL.md) manually.

If your setup already starts its own agents and loads its own skills, such as [Meridian CLI](https://github.com/haowjy/meridian-cli) with [creative-writing-skills](https://github.com/haowjy/creative-writing-skills), connect to `https://studio.meridian-flow.com/mcp?agents=local` instead. See [Agents and skills of your own](INSTALL.md#agents-and-skills-of-your-own).

## What's included

- **Remote MCP server (`.mcp.json`)**: Connects to `https://studio.meridian-flow.com/mcp` using Streamable HTTP + OAuth.
- **Meridian Flow skill (`skills/meridian-flow/SKILL.md`)**: Teaches your agent how to open a Space (checking `meridian.toml` first), read/edit chapters and notes, import local files, and respect your Draft / Auto-apply mode.
- **Claude Code plugin manifest (`.claude-plugin/`)**: One-step install for Claude Code.
