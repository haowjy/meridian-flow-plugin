# Install Meridian Flow in Your Coding Agent

This guide connects your coding agent to [Meridian Flow](https://app.meridian-flow.com) over Streamable HTTP MCP with browser OAuth sign-in.

- **MCP endpoint:** `https://app.meridian-flow.com/mcp`
- **Auth:** Browser OAuth (no API key to copy). Requires an active Meridian Flow subscription.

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
   claude mcp add --transport http meridian-flow https://app.meridian-flow.com/mcp
   ```
2. Install the skill (optional, recommended) by copying `skills/meridian-flow/SKILL.md` from this repo to `~/.claude/skills/meridian-flow/SKILL.md`.
3. Tell the user to run `/mcp` in Claude Code to approve access in their browser.

---

## Codex

1. Add the MCP server:
   ```bash
   codex mcp add meridian-flow --url https://app.meridian-flow.com/mcp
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
      "url": "https://app.meridian-flow.com/mcp"
    }
  }
}
```

OpenCode starts the browser OAuth flow automatically the first time it connects.

---

## Verify it works

After sign-in completes, call `space(command: "list")` (or ask your agent to list your Meridian Flow Spaces).

## Optional: pin a Space per folder (`meridian.toml`)

If you have multiple Spaces and work out of a local folder, create a `meridian.toml` in that folder:

```toml
[flow]
space_id = "<space-id-or-exact-name>"
```

## Disconnect anytime

Open **Settings → Connected apps** in Meridian Flow (or click **Manage** in the **Local edits** header) to disconnect any connected app.
