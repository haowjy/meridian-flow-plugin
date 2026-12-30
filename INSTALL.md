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

## Meridian or Mars

If you manage your agents with [Mars](https://github.com/haowjy/mars-agents) (on its own, or through `meridian`, where every command below is `meridian mars ...`), install the plugin into your project once:

```bash
mars init --link claude,codex           # only if the project has no mars.toml yet; name the apps you use
mars add haowjy/meridian-flow-plugin
```

Mars installs the skill and the server into every app the project links (`claude`, `codex`, `opencode`, `agy`, `pi`; add one later with `mars link <app>`). Sessions that Meridian starts use them too. Then sign in once in each app you use, from the project folder:

| App | Sign in |
|---|---|
| Claude Code | Run `claude`, approve the `meridian-flow` server when asked, then `/mcp` and select **meridian-flow**. |
| Codex | Trust the project when Codex asks (it reads `.codex/config.toml` only in trusted projects), then run `codex mcp login meridian-flow`. |
| OpenCode | Starts sign-in itself the first time it connects. |
| Antigravity (`agy`) | Run `agy`, then `/mcp`, select **meridian-flow** and choose **Authenticate**. Until you do, its sessions don't list the server. |
| Pi | Trust the project when Pi asks (it reads `.pi/mcp.json` only in trusted projects), then run `pi mcp login meridian-flow`. |

To use the address that also starts Flow's agents (see [Agents and skills](#agents-and-skills)), give the project its own server under the same name. Mars installs yours in place of the plugin's:

```bash
mkdir -p .mars-src/mcp/meridian-flow
echo 'url = "https://studio.meridian-flow.com/mcp?agents=flow"' > .mars-src/mcp/meridian-flow/mcp.toml
mars sync
```

To make the warning that the plugin's server was skipped go away, add `exclude = ["mcp/meridian-flow"]` under `[dependencies.meridian-flow-plugin]` in `mars.toml`.

---

## Agents and skills

Your app opens a Space as that Space's starting Agent, such as Spark for a book, and can load its writing skills, so there is nothing else to install. To work without them, ask your app to open the Space with "No Agent". It can read your Meridian Flow chats, but it doesn't start replies in Flow, and its own replies don't use your Flow credits. On a paid plan, commands it runs with `bash` use credits, as they do in a Flow chat.

To let your app also start Flow's agents and message your Flow chats, connect it to this address instead, in quotes so your shell keeps the `?`:

```bash
# Claude Code
claude mcp add --transport http meridian-flow "https://studio.meridian-flow.com/mcp?agents=flow"

# Codex
codex mcp add meridian-flow --url "https://studio.meridian-flow.com/mcp?agents=flow"
```

In OpenCode, put the same address in `url`; with Mars, see [Meridian or Mars](#meridian-or-mars). Replies it starts in Flow use your Flow credits or your own provider key. Connect one address or the other: with both, your agent sees every tool twice. The Claude Code plugin connects to the standard address, so remove it if you installed it, and add the server directly.

### Permissions for each agent

The skill has each of your agents open the Space under its own name. If the Space has an Agent by that name, Flow applies that Agent's settings: `explorer` can't edit, and when `reader-sim` (a first-time reader) reads a chapter, the comments in it are left out. It can still find them by searching, and open your story notes, so tell it what to read. An agent with no match can use every tool.

If your subagents don't load skills, add this to `AGENTS.md` (or `CLAUDE.md`) in the folder they run in:

```markdown
Before working on the story, load the `meridian-flow` skill and follow it, in every session and subagent.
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
