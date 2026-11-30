# Timebase plugins for Claude Code

Plugins that connect [Claude Code](https://claude.com/claude-code) to the
[Timebase](https://docs.timebase.com/) platform.

| Plugin | What it does | Needs |
|---|---|---|
| [`timebase-atlas`](plugins/timebase-atlas/README.md) | Connects Claude Code to Timebase Atlas over MCP, with skills and agents to build a domain, build a shared library, populate instances, query with Cypher and explain a model | Atlas and Pulse 2.0.2 or later |

This is a preview. The plugin's own README lists what has and has not been tested.

## Install

In Claude Code:

```
/plugin marketplace add flow-software/Timebase-Claude-Plugins
/plugin install timebase-atlas@timebase
```

You are asked for your Atlas MCP address, `https://<atlas-host>:4552/mcp`. Then start a new
session, run `/mcp`, select the Atlas entry and choose **Authenticate** to sign in to Pulse in
your browser. No client secret is involved.

Before the first person at a site can sign in, a Pulse administrator registers one client named
`Claude`, set to **User access only**. The values are in the
[plugin README](plugins/timebase-atlas/README.md#prerequisites) and in
[Atlas MCP Server](https://docs.timebase.com/gage-the-ai-harness/configuring/atlas-mcp-server/)
in the Timebase documentation.

## Rolling it out to a team

An organisation can register this marketplace and switch the plugin on for everyone through
Claude Code's managed settings:

```json
{
  "extraKnownMarketplaces": {
    "timebase": {
      "source": { "source": "github", "repo": "flow-software/Timebase-Claude-Plugins" }
    }
  },
  "enabledPlugins": {
    "timebase-atlas@timebase": true
  }
}
```

Each person still enters the Atlas address and signs in with their own Pulse account.

## What the plugin can do to your model

The plugin adds no access of its own. Everything goes through the Atlas MCP server, as the
person who signed in:

- Any Pulse user can read and query the model.
- Only a Pulse administrator can create, change, compile or delete.
- Atlas makes Claude Code ask before every delete, remove and unload, and that cannot be
  switched off.
- Every change is an ordinary Atlas commit in that person's name.

## Feedback

Open an issue in this repository.

## Licence

[MIT](LICENSE)
