# Install Meridian Flow in Claude, Gemini or Your Coding Agent

This guide connects Claude.ai, Claude Desktop, Gemini or your coding agent to [Meridian Flow](https://studio.meridian-flow.com) over Streamable HTTP MCP with browser OAuth sign-in.

- **MCP endpoint:** `https://studio.meridian-flow.com/mcp`
- **Auth:** Browser OAuth (no API key to copy). Requires a Meridian Flow account.

---

## Chat apps (web and desktop)

Add Meridian Flow once in the app's settings; nothing to install on your computer.

### Claude.ai and Claude Desktop

1. In the sidebar, open **Plugins** (or **Customize** → **Plugins**), then **Add** → **Add marketplace** → **Add from a repository**.
2. Enter `haowjy/meridian-flow-plugin`, leave **Sync automatically** on, and choose **Sync**.
3. Open **Meridian flow** and choose **Add**. Sign in when Claude asks. If the **Meridian Flow** connector on the plugin's page doesn't say **Connected**, connect it there.

If you sign in to Claude Code with the same account, the plugin reaches it too.

### Gemini

![Gemini's Connectors page with the four steps circled](docs/images/gemini-connect.png)

1. In Gemini's left sidebar, open **Customize** (1; under **More** if you don't see it), then the **Connectors** tab.
2. Choose **+ Custom** (2).
3. Paste `https://studio.meridian-flow.com/mcp` into **MCP Server URL** (3).
4. Choose **Next** (4), sign in to Meridian Flow, and follow the prompts until Gemini shows it as connected.
5. Optional: on the **Skills** tab, upload [`skills/meridian-flow/SKILL.md`](skills/meridian-flow/SKILL.md) so Gemini knows how to work in a Space.

Custom connectors need a personal Google account; see [Google's requirements](https://support.google.com/gemini/answer/17209137). Type `@` in a chat to pick Meridian Flow, and expect Gemini to ask before each change it makes. If you didn't upload the skill, paste this at the start of a chat:

```text
Use the Meridian Flow connector for my writing. First call space_open, leaving agent out, for the Space I name (or call space_list and ask me which one). Pass the chat it returns on every other Meridian Flow call, and follow the guide that comes with it. Read and change my story with the Meridian Flow tools.
```

---

## Coding agents (terminal and desktop)

Agents that work in a folder on your computer, from a terminal or their desktop app.

### Claude Code

#### Option A: Install as a plugin (recommended)

1. Add the marketplace and install the plugin:
   ```text
   /plugin marketplace add haowjy/meridian-flow-plugin
   /plugin install meridian-flow@meridian-flow-plugin
   ```
2. Run `/mcp` in Claude Code and select **meridian-flow** to sign in in your browser.

#### Option B: Add the MCP server directly

1. Run:
   ```bash
   claude mcp add --transport http meridian-flow https://studio.meridian-flow.com/mcp
   ```
2. Install the skill (optional, recommended) by copying `skills/meridian-flow/SKILL.md` from this repo to `~/.claude/skills/meridian-flow/SKILL.md`.
3. Run `/mcp` in Claude Code to approve access in your browser.

### Codex

#### Option A: Install as a plugin (recommended)

1. Add the marketplace and install the plugin (skill and server):
   ```bash
   codex plugin marketplace add haowjy/meridian-flow-plugin
   codex plugin add meridian-flow@meridian-flow-plugin
   ```
2. Start browser sign-in:
   ```bash
   codex mcp login meridian-flow
   ```

#### Option B: Add the MCP server directly

1. Add the MCP server:
   ```bash
   codex mcp add meridian-flow --url https://studio.meridian-flow.com/mcp
   ```
2. Start browser sign-in:
   ```bash
   codex mcp login meridian-flow
   ```
3. (Optional) Copy `skills/meridian-flow/SKILL.md` from this repo into your Codex skills directory.

### OpenCode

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

### Antigravity

1. Install the plugin (skill and server):
   ```bash
   agy plugin install https://github.com/haowjy/meridian-flow-plugin
   ```
2. In `agy`, open `/plugin`, expand **meridian-flow** under **Installed**, and choose **Sign in**.

### Pi

Pi's package carries the skill; add the server beside it. `pi mcp add` adds it for every folder you open Pi in:

```bash
pi install git:github.com/haowjy/meridian-flow-plugin
pi mcp add meridian-flow --url https://studio.meridian-flow.com/mcp
pi mcp login meridian-flow
```

### Meridian or Mars

If you manage your agents with [Meridian](https://github.com/haowjy/meridian-cli) or [Mars](https://github.com/haowjy/mars-agents), install the plugin once in each project folder you write from. Name the apps you use: Meridian runs only the apps a project links.

```bash
# Meridian
meridian init --link claude,codex --add haowjy/meridian-flow-plugin

# Mars on its own (`init` is safe on a project that already has a mars.toml: it adds the links)
mars init --link claude,codex
mars add haowjy/meridian-flow-plugin
```

The apps you can link are `claude`, `codex`, `opencode`, `agy` (Antigravity) and `pi`; add one later with `mars link <app>` (or `meridian mars link <app>`). The output lists a file for each app, such as `.mcp.json (MCP servers, .claude)`. If it lists none, the project links no app yet. Sessions that Meridian starts get the skill and the server too.

If you already connected Meridian Flow in an app with one of the sections above, remove that first, or the app can keep the old connection beside, or instead of, this one:

- Claude Code: Option A `claude plugin uninstall meridian-flow@meridian-flow-plugin`; Option B `claude mcp remove meridian-flow`
- Codex: Option A `codex plugin remove meridian-flow@meridian-flow-plugin`; Option B `codex mcp remove meridian-flow`
- OpenCode: delete the `meridian-flow` entry from your `opencode.json`
- Antigravity: `agy plugin uninstall meridian-flow`, or `agy mcp remove meridian-flow` if you added the server directly
- Pi: `pi remove git:github.com/haowjy/meridian-flow-plugin` and `pi mcp remove meridian-flow`

**To also start Flow's agents** (see [Agents and skills](#agents-and-skills)), choose that address now, before you sign in: each app signs in to one address. Give the project its own server under the same name, and Mars installs yours in place of the plugin's:

```bash
mkdir -p .mars-src/mcp/meridian-flow
echo 'url = "https://studio.meridian-flow.com/mcp?agents=flow"' > .mars-src/mcp/meridian-flow/mcp.toml
mars sync    # or: meridian mars sync
```

**Then sign in once in each app,** from the project folder:

| App | Sign in |
|---|---|
| Claude Code | Run `claude`, approve the `meridian-flow` server when asked, then `/mcp` and select **meridian-flow**. |
| Codex | Run `codex` once and trust the folder when asked (Codex reads `.codex/config.toml` only in trusted folders), then `codex mcp login meridian-flow`. |
| OpenCode | Starts sign-in itself the first time it connects. |
| Antigravity (`agy`) | Run `agy`, then `/mcp`, select **meridian-flow** and choose **Authenticate**. Until you do, its sessions don't list the server. |
| Pi | Run `pi` once and trust the folder when asked (Pi reads `.pi/mcp.json` only in trusted folders), then `pi mcp login meridian-flow`. |

---

## Agents and skills

Your app opens a Space as that Space's starting Agent, such as Spark for a book, and can load its writing skills, so there is nothing else to install. To work without them, ask your app to open the Space with "No Agent". It can read your Meridian Flow chats, but it doesn't start replies in Flow, and its own replies don't use your Flow credits. On a paid plan, commands it runs with `bash` use credits, as they do in a Flow chat.

To let your app also start Flow's agents and message your Flow chats, connect it to this address instead, in quotes so your shell keeps the `?`:

```bash
# Claude Code
claude mcp add --transport http meridian-flow "https://studio.meridian-flow.com/mcp?agents=flow"

# Codex
codex mcp add meridian-flow --url "https://studio.meridian-flow.com/mcp?agents=flow"

# Antigravity (then sign in: /mcp → meridian-flow → Authenticate)
agy mcp add meridian-flow "https://studio.meridian-flow.com/mcp?agents=flow"

# Pi (replaces the server you added; the package keeps the skill)
pi mcp add meridian-flow --url "https://studio.meridian-flow.com/mcp?agents=flow"
```

In OpenCode, put the same address in `url`. With Meridian or Mars, see [Meridian or Mars](#meridian-or-mars). Replies it starts in Flow use your Flow credits or your own provider key. Connect one address or the other: with both, your agent sees every tool twice. The Claude.ai, Claude Code, Codex and Antigravity plugins connect to the standard address, so remove the plugin if you installed it and add the server directly. Removing the plugin also removes the skill, so copy `skills/meridian-flow/SKILL.md` back into the app's skills folder, as Option B does.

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
