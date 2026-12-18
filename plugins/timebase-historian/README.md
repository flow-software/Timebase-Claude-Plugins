# Timebase Historian

Timebase Historian is a time series historian for industrial manufacturing data management and
DataOps, built for easy adoption, fast industrial data ingestion, and millisecond queries. Run it
on-premises or in your own environment.

Skills that let Claude Code work with the Timebase Historian over the Historian MCP server:
connect, find datasets and tags, read, summarize and compare process history, and, for a Pulse
administrator, create datasets and tags and write values.

It bundles the Historian connection: you enter your Historian address, sign in to Pulse in the
browser, and have the tools. No client secret is involved. What you can do depends on your own
Pulse account: everyone can read, and only an administrator can change anything.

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
- **A Pulse user account.** Any account can find tags and read history. Creating datasets and
  tags and writing values needs an account that holds the Pulse Administrator role.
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

2. Start a new Claude Code session, run `/mcp`, select the Timebase Historian entry and choose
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
| `/timebase-historian:manage-tags` | Administrators: create a dataset, add tags with their type, description and units, edit a tag, change a dataset's retention |
| `/timebase-historian:write-values` | Administrators: write values to existing tags, and check what was actually stored |
| `/timebase-historian:tag-naming` | Read tag names written as instrument codes and equipment paths, and propose names for new tags, using the ISA-5.1, ISA-95 and ISA-88 conventions |

Claude also loads a skill by itself when a request matches it.

## How it works with your Historian

- **Read for everyone, write for administrators.** The Historian shows its six write tools
  only to a user signed in with the Pulse Administrator role. Anyone else does not see them,
  and a call by name is refused. The plugin adds no access of its own.
- **Nothing is changed without a yes, twice.** The two write skills show exactly what will be
  created or written and wait for your agreement. Then the Historian makes Claude Code ask you
  again before each write call, even if you allowed the tool, and that cannot be switched
  off. Afterward the skill reads the result back and reports what is actually there.
- **Your naming convention comes first.** New tags follow the pattern your existing tags use.
  Where there is none, the skills propose one from the ISA conventions and agree it with you
  before creating anything. Existing tags are never renamed.
- **Nothing can be deleted or undone.** There is no tool to delete a dataset, a tag or a value.
  Lowering a dataset's retention removes older history for good, and the skill says so before
  doing it.
- **Stored points, not calculations.** The Historian returns the points it stored and does no
  averaging or resampling. The `analyze-history` skill does the arithmetic, weighting each value
  by how long it was in force, and says what the answer is based on.
- **The Historian's own guides come first.** The Historian serves short guides to its concepts
  over MCP (`GetSkill`). The skills read those and prefer them over the copy bundled here, so
  the guidance matches the Historian you are connected to.
- **Your identity.** You sign in as yourself. Every signed-in user can read every dataset.
  Historian logs (`GetLogs`) answer administrators only.

## Known limits

- **A stored value cannot be corrected.** A write at a timestamp that already holds a value
  does not replace it. A value of the wrong type is stored as empty. The `write-values` skill
  checks for both and reads every write back.
- **Late data takes a moment.** A value older than a tag's latest point is stored when it is
  within the dataset's late-data age, about a minute after the write, and is marked as late.
- **No unattended writes.** Because Claude Code must ask a person before every write, a
  scheduled or scripted run cannot create or write anything.
- **The naming tables are a summary.** `tag-naming` covers the ISA letters and levels in
  common use and always puts your site's own convention first. It is not a copy of the
  standards.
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

## Where your data goes

- **The plugin talks only to your own servers.** It connects Claude Code directly to the
  Historian address you enter, and to your site's Pulse for the sign-in. It contacts no other
  service, and nothing is sent to Flow Software.
- **No telemetry, hooks or scripts.** The plugin is instructions and one MCP
  connection. It stores nothing itself. Claude Code keeps the address and your sign-in.
- **What Claude reads becomes part of your conversation.** That covers the tag names,
  descriptions and values it reads, including any personal details your site keeps there.
  It is processed like the rest of the conversation, under the terms of your own Claude plan or
  provider.
- **Anthropic counts use of plugins installed from its directory.** It shows the publisher
  figures such as installs, versions, how often each skill and MCP server runs, and error rates.

Flow Software's privacy policy: https://flow-software.com/privacy

## Evals

Each skill has one scenario in `skills/<skill>/evals/evals.json`.

## Feedback

Open an issue in this repository: https://github.com/flow-software/Timebase-Claude-Plugins/issues
