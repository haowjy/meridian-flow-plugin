---
name: meridian-flow
description: Read and edit documents in Meridian Flow Spaces over the meridian-flow MCP server. Load when the user mentions a Flow Space, chapter, scene, draft, or Work.
---

# Meridian Flow MCP

1. Check for `meridian.toml` in the current directory (or parent repo root) and read `[flow] space_id` if present.
2. If `space_id` is not set and a Space tool reports multiple Spaces, call `space(command: "list")` once and pick or ask the user which Space to use.
3. Pass `space` (Space ID or exact name) on every Space tool call (`read`, `ls`, `grep`, `write`, `edit`, `work`, `comment`).
4. Respect the writer's Draft / Auto-apply setting in Flow. Edits land in the Space's **Local edits** thread, where the writer can review, apply, discard, or undo them.
