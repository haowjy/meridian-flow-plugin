---
name: meridian-flow
description: Read and edit the writer's story in Meridian Flow over the meridian-flow MCP server. Load before any work on a Flow Space, chapter, scene, draft or Work, in the main session and in every subagent that does such work.
---

# Meridian Flow

The story lives in Meridian Flow. Read and change it with the `meridian-flow` tools, not in local files.

1. **Open the Space first.** Call `space_open` with `agent` set to your own agent name, so you get that Agent's permissions. If you have no name, or the Space has no Agent by it, leave `agent` out in the main session to open as the Space's starting Agent, and pass "No Agent" in a subagent. For `space`, use `space_id` from `meridian.toml` if this folder or a parent has one; otherwise pick from `space_list` or ask.
2. **Pass the `chat` it returns on every other Flow call,** and follow the guide that comes with it.
3. **Have each subagent do the same.** Tell it to load this skill and which Space to open. Don't give it your `chat`, or it works with your permissions.
