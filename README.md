# Timebase plugins for Claude Code

Plugins that connect [Claude Code](https://claude.com/claude-code) to the
[Timebase](https://docs.timebase.com/) platform.

| Plugin | What it does | Needs |
|---|---|---|
| [Timebase Atlas](plugins/timebase-atlas/README.md) (`timebase-atlas`) | Connects Claude Code to Timebase Atlas over MCP, with skills and agents to build a domain, build a shared library, populate instances, bind them to Historian tags, add calculated properties, query with Cypher, and explain or review a model | Atlas and Pulse 2.0.2 or later |
| [Timebase Historian](plugins/timebase-historian/README.md) (`timebase-historian`) | Connects Claude Code to the Timebase Historian over MCP, with skills to find tags and analyze process history and, for a Pulse administrator, to create datasets and tags and write values | Historian and Pulse 2.0.2 or later |

The plugins are called Timebase Atlas and Timebase Historian; `timebase-atlas` and
`timebase-historian` are the ids the install commands use. Each plugin's own README lists what
has and has not been tested.

## Install

In Claude Code:

```
/plugin marketplace add flow-software/Timebase-Claude-Plugins
/plugin install timebase-atlas@timebase
/plugin install timebase-historian@timebase
```

Install either or both. Each asks for its server's MCP address: `https://<atlas-host>:4552/mcp`
for Atlas, `https://<historian-host>:4512/mcp` for the Historian. Then start a new session, run
`/mcp`, select the entry and choose **Authenticate** to sign in to Pulse in your browser. No
client secret is involved.

Before the first person at a site can sign in, a Pulse administrator registers one client named
`Claude`, set to **User access only**, with the products you use in its audiences (`Atlas`,
`Historian`). The values are in each plugin's README and in
[Atlas MCP Server](https://docs.timebase.com/gage-the-ai-harness/configuring/atlas-mcp-server/)
in the Timebase documentation.

## Rolling it out to a team

An organization can register this marketplace and switch the plugin on for everyone through
Claude Code's managed settings:

```json
{
  "extraKnownMarketplaces": {
    "timebase": {
      "source": { "source": "github", "repo": "flow-software/Timebase-Claude-Plugins" }
    }
  },
  "enabledPlugins": {
    "timebase-atlas@timebase": true,
    "timebase-historian@timebase": true
  }
}
```

Each person still enters the server addresses and signs in with their own Pulse account.

## What the plugins can do

A plugin adds no access of its own. Everything goes through the product's MCP server, as the
person who signed in.

**Historian:**

- Any Pulse user can find tags and read history.
- Only a Pulse administrator can create datasets, add or edit tags, and write values, and
  Claude Code asks before each one.
- Nothing can be deleted through it.

**Atlas:**

- Any Pulse user can read and query the model.
- Only a Pulse administrator can create, change, compile or delete.
- Atlas makes Claude Code ask before every delete, remove and unload, and that cannot be
  switched off.
- Every change is an ordinary Atlas commit in that person's name.

## Feedback

Open an issue in this repository.

## License

[MIT](LICENSE)

The Timebase name and logo, including the `icon.png` files in this repository, are trademarks of
Flow Software. The MIT license covers the code and documentation here. It does not grant
permission to use the name or the logo.
