# Changelog

## timebase-historian

### 0.2.1 (preview)

- `tag-naming` reads and checks ISA-5.1 tags in more depth: prefixes and suffixes, parsing by
  position, which variable a loop is named for, safety and on/off letters, open, close, run
  and stop modifiers, loop numbering methods, a checklist for new instrument codes, and a list
  of points where published sources disagree.

### 0.2.0 (preview)

- New skills for a Pulse administrator: `manage-tags` (create datasets, add and edit tags)
  and `write-values` (write values to existing tags).
- `connect` explains read versus administrator access.
- A user without the administrator role still gets the read skills only: the Historian hides
  the write tools from them.
- New skill `tag-naming`: reads tag names written as ISA-5.1 instrument codes and ISA-95 or
  ISA-88 equipment paths, and proposes names for new tags. `find-tags`, `analyze-history` and
  `manage-tags` use it. The site's own convention always comes first.
- Every write asks you to confirm in Claude Code, and an unattended run cannot write.

### 0.1.0 (preview)

First version.

- A bundled connection to the Historian MCP server: enter the Historian address, sign in to
  Pulse in the browser. No client secret. Needs Historian and Pulse 2.0.2 or later, and a Pulse
  client named `Claude` set to **User access only** with `Historian` in its audiences.
- Skills: `connect`, `find-tags`, `analyze-history`.
- Read only in this version.

| Plugin | Historian and Pulse |
|---|---|
| 0.1.0 | 2.0.2 or later |

## timebase-atlas

### 0.1.0 (preview)

First version.

- A bundled connection to the Atlas MCP server: enter the Atlas address, sign in to Pulse in
  the browser. No client secret. Needs Atlas and Pulse 2.0.2 or later, and a Pulse client named
  `Claude` set to **User access only**.
- Skills: `connect`, `build-domain`, `build-library`, `map-instances`, `query-atlas`,
  `explain-model`.
- Agents: `domain-analyst`, `architect`, `builder`.

| Plugin | Atlas and Pulse |
|---|---|
| 0.1.0 | 2.0.2 or later for the bundled connection. On 2.0.0 and 2.0.1 the skills and agents work over a connection you add by hand; see the plugin README |
