---
name: meridian-flow
description: Read and edit the writer's story in Meridian Flow over the meridian-flow MCP server. Load before any work on a Flow Space, chapter, scene, draft or Work, in the main session and in every subagent that does such work.
---

# Meridian Flow MCP

From here on, the story lives in Meridian Flow: read and change it with the `meridian-flow` tools, not in local files.

## Start: every session and every subagent

1. **Find the Space.** Use `[flow] space_id` from `meridian.toml` in this folder or a parent, if there is one. With none and several Spaces, call `space_list` and pick, or ask the user.
2. **Open it before any other Flow tool.** Call `space_open` with that `space`, and with `agent` set to your own agent name (`explorer`, `critic`). Flow then holds this chat to that Agent's permissions: an `explorer` can't edit, for example. With no agent name, or if the Space has no Agent by it, leave `agent` out.
3. **Pass the `chat` it returns** (such as `ashen-vale/c14`) on every other Flow call, and follow the guide that comes with it. To work in another Space, open that one too.

## Subagents

When you start a subagent that needs the story, tell it to load this skill and which Space to open. It opens the Space itself, under its own agent name. Never give it your `chat`: it would work with your permissions.

## While you work

- Respect the writer's Draft / Auto-apply setting in Flow. Edits land in the connected-app chat that `space_open` created, where the writer can review, apply, discard, or undo them.
- To import local files, call `import` with `files` (names and sizes in bytes) and optional `into` (a folder, by the path this chat sees). Send a folder as one ZIP, leaving out what its `.gitignore` lists unless the writer wants it. The answer gives an address for each file: send that file's bytes to it in one HTTP PUT with `Content-Type: application/octet-stream`. Then call `import` with its returned ID, passing the same `chat`: an import belongs to the chat that started it. If the folder was imported before, name its folder in the Space in that file's `updates`, and it is updated instead of copied; a folder inside an imported one isn't found. A loose file (by its name and text) and an unzipped or zipped Flow export (by its marker) are found without `updates`. Set `updates: false` to make a copy of anything. Upload any missing files with the new addresses, or set `skipMissing: true` to land without them. An import lands where this chat's edits go when it starts: in its draft, for the writer to apply or discard, or in Live with Auto-apply. Agent files, pictures taken out of a document and the kept originals always go to Live.
