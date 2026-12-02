# Changelog

## timebase-historian

### 0.1.0 (preview)

First version.

- A bundled connection to the Historian MCP server: enter the Historian address, sign in to
  Pulse in the browser. No client secret. Needs Historian and Pulse 2.0.2 or later, and a Pulse
  client named `Claude` set to **User access only** with `Historian` in its audiences.
- Skills: `connect`, `find-tags`, `analyze-history`.
- Read only.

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
