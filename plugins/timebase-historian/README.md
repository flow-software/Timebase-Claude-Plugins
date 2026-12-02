# timebase-historian (preview)

Skills that let Claude Code work with the Timebase Historian over the Historian MCP server:
connect, find datasets and tags, and read, summarise and compare process history.

It bundles the Historian connection: you enter your Historian address, sign in to Pulse in the
browser, and have the tools. No client secret is involved. Everything it does only reads.

## Prerequisites

- **Historian and Pulse 2.0.2 or later.** An older Historian does not tell Claude Code where to
  sign in, so the connection cannot complete.
- **One step by a Pulse administrator, once per site:** a client named `Claude`, set to
  **User access only**:
  - Grant types: `authorization_code`, `refresh_token`
  - Scopes: `openid`, `profile`, `offline_access`
  - Redirect URIs: `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback`
  - Audiences: `Historian`

  If the site already has this client for the `timebase-atlas` plugin, add `Historian` to its
  Audiences. One client serves both plugins.
- **A Pulse user account.** Any account can find tags and read history.
- **Two addresses reachable from your machine:** the Historian
  (`https://<historian-host>:4512`) and Pulse's public address, which Claude Code is sent to for
  the sign-in.
- **The Historian and Pulse certificates trusted on your machine.** If the site uses Pulse's own
  root CA, install that CA (from Pulse's Certificates page) in your operating system's trusted
  root store.
- Claude Code, a recent version. The native installer is recommended; an npm install needs
  Node.js 22.15 or later to read the operating system's certificate store.

## Setup

1. Install the plugin, and enter your Historian MCP address when asked
   (`https://<historian-host>:4512/mcp`):

   ```
   /plugin marketplace add flow-software/Timebase-Claude-Plugins
   /plugin install timebase-historian@timebase
   ```

2. Start a new Claude Code session, run `/mcp`, select the Historian entry and choose
   **Authenticate**. Sign in to Pulse in the browser that opens.

3. Ask Claude "what datasets does the Historian have?". If that works you are connected. If
   not, ask Claude to "fix my Historian connection", which loads the `connect` skill.

After seven days without use you are asked to sign in again.

## Skills

| Skill | Use it to |
|---|---|
| `/timebase-historian:connect` | Set up the Historian connection and troubleshoot sign-in and TLS |
| `/timebase-historian:find-tags` | Find datasets and tags, see what a tag measures and its latest value |
| `/timebase-historian:analyze-history` | Read history and work out trends, averages, running and stopped time, changes and comparisons |

Claude also loads a skill by itself when a request matches it.

## How it works with your Historian

- **Read only.** The Historian's MCP server offers no tool that creates, changes or deletes
  anything, so neither does this plugin.
- **Stored points, not calculations.** The Historian returns the points it stored and does no
  averaging or resampling. The `analyze-history` skill does the arithmetic, weighting each value
  by how long it was in force, and says what the answer is based on.
- **The Historian's own guides come first.** The Historian serves short guides to its concepts
  over MCP (`GetSkill`). The skills read those and prefer them over the copy bundled here, so
  the guidance matches the Historian you are connected to.
- **Your identity.** You sign in as yourself. Every signed-in user can read every dataset.
  Historian logs (`GetLogs`) answer administrators only.

## Known limits of the preview

- **Large reads.** A long period over many tags is a large answer, and the Historian has no
  server-side summary yet. The skill reads in slices and narrows the period, but a question
  spanning weeks of fast-changing tags will be slow.
- **Port 8765 is fixed** for the sign-in, and the `timebase-atlas` plugin uses the same one.
  Sign in to one, then the other.
- **Tag search is by name only.** `GetTags` filters on part of the tag name, not on the
  description.
- **Tested on one small dataset.** The skills were run end to end against a Historian holding
  four tags and six hours of data. Large datasets, many datasets and slow links are not yet
  tested.
- **TLS has been confirmed on Windows only**, with the native Claude Code and the Pulse root CA
  in the user's trusted root store, and from the same machine as the Historian and Pulse.

## Evals

Each skill has one scenario in `skills/<skill>/evals/evals.json`.

## Feedback

Open an issue in this repository.
