# Install Meridian Flow in Your Coding Agent

This guide connects your coding agent to [Meridian Flow](https://studio.meridian-flow.com) over Streamable HTTP MCP with browser OAuth sign-in.

- **MCP endpoint:** `https://studio.meridian-flow.com/mcp`
- **Auth:** Browser OAuth (no API key to copy). Requires a Meridian Flow account.

---

## Claude Code

### Option A: Install as a plugin (recommended)

1. Add the marketplace and install the plugin:
   ```text
   /plugin marketplace add haowjy/meridian-flow-plugin
   /plugin install meridian-flow@meridian-flow-plugin
   ```
2. Run `/mcp` in Claude Code and select **meridian-flow** to sign in in your browser.

### Option B: Add the MCP server directly

1. Run:
   ```bash
   claude mcp add --transport http meridian-flow https://studio.meridian-flow.com/mcp
   ```
2. Install the skill (optional, recommended) by copying `skills/meridian-flow/SKILL.md` from this repo to `~/.claude/skills/meridian-flow/SKILL.md`.
3. Run `/mcp` in Claude Code to approve access in your browser.

---

## Codex

1. Add the MCP server:
   ```bash
   codex mcp add meridian-flow --url https://studio.meridian-flow.com/mcp
   ```
2. Start browser sign-in:
   ```bash
   codex mcp login meridian-flow
   ```
3. (Optional) Copy `skills/meridian-flow/SKILL.md` from this repo into your Codex skills directory.

---

## OpenCode

Add `meridian-flow` to `opencode.json` (project or `~/.config/opencode/opencode.json`):

```json
{
  "mcp": {
    "meridian-flow": {
      "type": "remote",
      "url": "https://studio.meridian-flow.com/mcp"
    }
  }
}
```

OpenCode starts the browser OAuth flow automatically the first time it connects.

---

## Agents and skills of your own

A setup that starts its own agents and loads its own skills, such as [Meridian CLI](https://github.com/haowjy/meridian-cli) with [creative-writing-skills](https://github.com/haowjy/creative-writing-skills), doesn't need Flow's agents and skills. Connect it to this address instead, in quotes so your shell keeps the `?`:

```bash
# Claude Code
claude mcp add --transport http meridian-flow "https://studio.meridian-flow.com/mcp?agents=local"

# Codex
codex mcp add meridian-flow --url "https://studio.meridian-flow.com/mcp?agents=local"
```

In OpenCode, put the same address in `url`. Sign-in works the same way, and so does the skill in this repo.

Flow then leaves out its `spawn` and `skill` tools and doesn't list its subagents or skills. Everything else stays, including `bash`, which runs over your Space's files, and the tools for reading and messaging Flow chats. Connect one address or the other: with both, your agent sees every tool twice. The Claude Code plugin connects to the standard address, so remove it if you installed it, and add the server directly.

### Optional: apply your Space's Agent settings

Your Space can have Agents with the same names as your own, and Flow can apply their settings to yours. Your `explorer` then can't edit, and when your `reader-sim` (a first-time reader) reads a chapter, the comments in it are left out. It can still find them by searching, and open your story notes, so tell it what to read. To turn this on, add these lines to `AGENTS.md` in the folder your agents run in, with your Space's slug (`space_list` shows it):

```markdown
At the start of a session that works on the story, call Flow's `space_open` with `space: "<space-slug>"` and `agent` set to your own agent name, and pass the `chat` it returns on every Flow call. If the Space has no Agent by that name, leave `agent` out.
```

---

## Verify it works

After sign-in completes, call `space_list` (or ask your agent to list your Meridian Flow Spaces).

## Optional: pin a Space per folder (`meridian.toml`)

If you have multiple Spaces and work out of a local folder, create a `meridian.toml` in that folder:

```toml
[flow]
space_id = "<space-id-or-name>"
```

`space_id` accepts a Space's slug, ID, or exact name.

## Disconnect anytime

Open **Settings → Connected apps** in Meridian Flow (or click **Manage** in the connected-app chat header) to disconnect any connected app.
