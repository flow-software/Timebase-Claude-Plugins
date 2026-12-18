# Timebase Atlas

Timebase Atlas is the knowledge model for industrial manufacturing data - a DataOps modeling tool
that turns tags, rows and topics from across your plant into a knowledge graph people and agents
can actually reason over. Run it on-premises or in your own environment.

Skills and agents that let Claude Code work with Timebase Atlas over the Atlas MCP server:
connect, build a domain, build a shared library, populate instances, bind them to Historian
tags, add calculated properties, query with Cypher, and explain or review an existing model.

It bundles the Atlas
connection: you enter your Atlas address, sign in to Pulse in the browser, and have the tools.
No client secret is involved.

## Prerequisites

- **Atlas and Pulse 2.0.2 or later** for the bundled connection. On an older site you add the
  connection by hand; see "Older sites" below.
- **One step by a Pulse administrator, once per site:** a client named `Claude`, set to
  **User access only**:
  - Grant types: `authorization_code`, `refresh_token`
  - Scopes: `openid`, `profile`, `offline_access`
  - Redirect URIs: `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback`
  - Audiences: `Atlas`
- **A Pulse user account.** Any account can read and query. Creating, changing, compiling or
  deleting anything needs an account that holds the Pulse Administrator role.
- **Two addresses reachable from your machine:** Atlas (`https://<atlas-host>:4552`) and Pulse's
  public address, which Claude Code is sent to for the sign-in.
- **The Atlas and Pulse certificates trusted on your machine.** If the site uses Pulse's own
  root CA, install that CA (from Pulse's Certificates page) in your operating system's trusted
  root store.
- Claude Code, a recent version. The native installer is recommended; an npm install needs
  Node.js 22.15 or later to read the operating system's certificate store.

## Setup

1. Install the plugin, and enter your Atlas MCP address when asked
   (`https://<atlas-host>:4552/mcp`):

   ```
   /plugin marketplace add flow-software/Timebase-Claude-Plugins
   /plugin install timebase-atlas@timebase
   ```

2. Start a new Claude Code session, run `/mcp`, select the Timebase Atlas entry and choose
   **Authenticate**. Sign in to Pulse in the browser that opens.

3. Ask Claude to "list the Atlas domains". If that works you are connected. If not, ask Claude
   to "fix my Atlas connection", which loads the `connect` skill.

After seven days without use you are asked to sign in again.

### Older sites

Before 2.0.2 there is no User access only setting, so the bundled connection cannot sign in. A
Pulse administrator registers a client for you, and you add the connection yourself.
`--client-secret` takes no value: Claude Code prompts for the secret and keeps it in its
credential store.

```bash
claude mcp add -s user --transport http \
  --client-id "<client id from Pulse>" --client-secret --callback-port 8765 \
  Timebase-Atlas https://<atlas-host>:4552/mcp
```

The name can hold only letters, numbers, hyphens and underscores, so the connection is called
`Timebase-Atlas`, not `Timebase Atlas`.

Do not paste a client secret or token into a chat, a file or a commit.

## Skills

| Skill | Use it to |
|---|---|
| `/timebase-atlas:connect` | Set up the Atlas connection, understand read versus administrator access, and troubleshoot sign-in and TLS |
| `/timebase-atlas:build-domain` | Take a domain from interview to an approved plan, a built ontology and a compiled model |
| `/timebase-atlas:build-library` | Create or extend a shared library, with dependencies and layering |
| `/timebase-atlas:map-instances` | Author instance maps: series of instances, relationships between them, static values and live bindings |
| `/timebase-atlas:bind-historian-tags` | Bind properties to Timebase Historian tags: find the tags, build the binding paths for a whole series, check ranges and pins, verify that values arrive |
| `/timebase-atlas:calculate-properties` | Add calculated properties: write a function with a C# body, wire it to a property, compile and check the result |
| `/timebase-atlas:query-atlas` | Answer questions with Cypher: structure, impact traces, live values, history |
| `/timebase-atlas:explain-model` | Explain or review an existing domain or library in plain language |

Claude also loads a skill by itself when a request matches it.

## Agents

| Agent | Role | Writes? |
|---|---|---|
| `domain-analyst` | Digests descriptions, documents and tag lists into a structured domain summary with open questions | No |
| `architect` | Inspects existing domains and libraries and produces a dependency-ordered plan | No |
| `builder` | Executes an approved plan with the write tools and verifies the result | Yes (administrator sign-in) |
| `reviewer` | Checks a plan against what exists before a change, checks the build against the plan after it, or audits an existing domain. Reports findings and fixes nothing | No |

`build-domain` and `build-library` use these agents, and `explain-model` uses `reviewer` for a
full audit. The conversation with you, and every
approval, stays in the main session; nothing is written before you approve a plan.

## Names, and what Atlas itself ships

Atlas has its own assistant, with its own agents and skills, which it also lists over MCP
(`ListAgents`, `ListSkills`).

- **Same job, same name.** `architect`, `builder` and `reviewer` do the job of the Atlas agents
  of those names. Each reads Atlas's own instructions for that agent first (`GetAgent`) and follows them
  where they differ from the copy bundled here, so the guidance matches the Atlas release you
  are connected to. `map-instances` and `query-atlas` do the same with Atlas's `mapper` and
  `investigator` when something behaves unexpectedly.
- **Different content, different name.** Atlas lists skills named `model-domain` and
  `explain-ontology`. They are written for the built-in assistant and rely on tools Claude Code
  does not have, so this plugin's equivalents are named `build-domain` and `explain-model`.
- `domain-analyst` has no counterpart in Atlas.

The bundled guidance was written from the Atlas agents, skills and documentation as of 2.0.1,
with relationships to other domains taken from the development line after it, and can drift from
the product. When a tool description or Atlas's own agent instructions
disagree with a skill here, they are right.

## How it works with your Atlas

- **Tool names.** The skills and agents call Atlas tools by their own names (`ListDomains`,
  `DefineOntologyNodes`, `ExecuteCypherQuery`), whatever prefix the connection gives them.
- **Branches.** Every Atlas tool takes an optional `branch`. Without it a call acts on the
  branch the Atlas repository has checked out. The skills ask which branch to work on before the
  first write and pass it on every call. No MCP tool lists or creates branches; do that in the
  Atlas interface.
- **Compile after edit.** Nothing recompiles when the model changes. The skills compile after
  writing and verify with Cypher.
- **Deletes always ask.** From 2.0.2, Atlas makes Claude Code ask you before every `Delete*`,
  `Remove*` and `Unload*` call, even if you allowed the tool. A headless run is denied those
  calls.
- **Attribution.** Everything is done in the name of the signed-in user and lands as ordinary
  Atlas commits.

## Known limits

- **Other Atlas connections.** If you already added Atlas servers yourself, the same tool
  names exist once per connection. The skills ask which Atlas you mean; the plugin's own
  connection is listed in `/mcp` as `plugin:timebase-atlas:Timebase Atlas`.
- **Port 8765 is fixed** for the bundled connection.
- **Below 2.0.2** the bundled connection cannot sign in, Atlas does not ask for confirmation on
  its own (do not auto-approve the `Delete*`, `Remove*` and `Unload*` tools), and
  `GetWorldStatus`, `GetDomainImports` and `GetLibraryImports` are administrator tools. The
  `connect` skill tells the two apart.
- **No branch protection.** A write that names no branch lands on the checked-out branch.
- **TLS has been confirmed on Windows only**, with the native Claude Code and the Pulse root CA
  in the user's trusted root store, and from the same machine as Atlas and Pulse. A second
  machine, macOS and Linux are not yet tested.
- **Relationships to another domain need a newer Atlas.** The cross-domain fields and the
  `FollowProxyNode` tool are described as they are on the Atlas development line after 2.0.1.
  The skills check that the connected Atlas offers them before using them. They have not been
  tried through this plugin against a released build.
- **`bind-historian-tags` cannot look up a connector's id.** No MCP tool lists the connectors,
  so the id comes from an existing bound property or from you. To find and check tag names it
  uses the Historian tools, from the `timebase-historian` plugin or your own connection.
- **Shipped example libraries cannot be installed over MCP.** Import `atlas-common`,
  `isa95-equipment` and the others in the Atlas interface first.
- **One source for the guidance is not there yet.** Reading Atlas's own agent instructions
  first narrows the gap, but the bundled references are still a second copy.

## Where your data goes

- **The plugin talks only to your own servers.** It connects Claude Code directly to the
  Atlas address you enter, and to your site's Pulse for the sign-in. It contacts no other
  service, and nothing is sent to Flow Software.
- **No telemetry, hooks or scripts.** The plugin is instructions, agents and one MCP
  connection. It stores nothing itself. Claude Code keeps the address and your sign-in.
- **What Claude reads becomes part of your conversation.** That covers the models, instances,
  live values and history read through Atlas, including any names or other personal details your
  site keeps there.
  It is processed like the rest of the conversation, under the terms of your own Claude plan or
  provider.
- **Anthropic counts use of plugins installed from its directory.** It shows the publisher
  figures such as installs, versions, how often each skill and MCP server runs, and error rates.

Flow Software's privacy policy: https://flow-software.com/privacy

## Evals

Each skill has one scenario in `skills/<skill>/evals/evals.json`. The agents have none yet.

## Feedback

Open an issue in this repository: https://github.com/flow-software/Timebase-Claude-Plugins/issues
