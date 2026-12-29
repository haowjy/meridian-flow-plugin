---
name: meridian-flow
description: Read and edit documents in Meridian Flow Spaces over the meridian-flow MCP server. Load when the user mentions a Flow Space, chapter, scene, draft, or Work.
---

# Meridian Flow MCP

1. Check for `meridian.toml` in the current directory (or parent repo root) and read `[flow] space_id` if present.
2. Call `space_open` once, passing that `space_id` as `space` (or, with several Spaces and no `space_id`, call `space_list` first and pick or ask the user). It returns the chat's handle, such as `ashen-vale/c14` (keeps working after a Space rename until another Space takes over the old slug), and the guide for that Space.
3. Pass that `chat` on every other Flow tool call (`read`, `ls`, `grep`, `write`, `edit`, `work_read`, `comment_save`, `import`); only `space_open` takes `space`. To work in another Space, open it too and use that chat's ID there.
4. Respect the writer's Draft / Auto-apply setting in Flow. Edits land in the connected-app chat that `space_open` created, where the writer can review, apply, discard, or undo them.
5. To import local files, call `import` with `files` (names and sizes in bytes) and optional `into` (a folder, by the path this chat sees). Send a folder as one ZIP, leaving out what its `.gitignore` lists unless the writer wants it. The answer gives an address for each file: send that file's bytes to it in one HTTP PUT with `Content-Type: application/octet-stream`. Then call `import` with its returned ID, passing the same `chat`: an import belongs to the chat that started it. If the folder was imported before, name its folder in the Space in that file's `updates`, and it is updated instead of copied; a folder inside an imported one isn't found. A loose file (by its name and text) and an unzipped or zipped Flow export (by its marker) are found without `updates`. Set `updates: false` to make a copy of anything. Upload any missing files with the new addresses, or set `skipMissing: true` to land without them. An import lands where this chat's edits go when it starts: in its draft, for the writer to apply or discard, or in Live with Auto-apply. Agent files, pictures taken out of a document and the kept originals always go to Live.
