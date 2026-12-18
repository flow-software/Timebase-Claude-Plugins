---
name: connect
description: Connect Claude Code to a Timebase Atlas MCP server, or fix a connection that is not working. Use when the user wants to add, set up or sign in to Atlas from Claude Code, when no Atlas tools (ListDomains, ExecuteCypherQuery, DefineOntologyNodes) are available in the session, when only read tools appear and write tools are missing, when a delete or remove tool is denied, or when an Atlas sign-in fails (401, redirect URI error, callback port in use, certificate or TLS error, asked to sign in again).
---

# Connect Claude Code to Timebase Atlas

This plugin bundles the Atlas connection. The user enters their Atlas address once, signs in to
Pulse in the browser, and has the Atlas tools. No client secret is involved. That needs
**Atlas and Pulse 2.0.2 or later** and one setup step by the site's Pulse administrator. On an
older site the user adds the connection by hand instead, with a client of their own.

Atlas publishes its MCP server at `https://<atlas-host>:4552/mcp` (Streamable HTTP). It is
secured by Pulse, the Timebase identity service.

## Rules for this skill

- **Never ask for, echo or store a client secret, token or password.** The bundled connection
  uses none. On the manual route the user types the secret into their own terminal.
- Do not invent host names, client ids or ports. Ask for the Atlas address and use what the user
  gives you.
- A new or changed MCP server is picked up by a new Claude Code session. Tell the user to start
  one.

## Step 1: check what is already there

Look at the tools available in this session. Atlas tools are named by what they do, for example
`ListDomains`, `ListLibraries`, `ExecuteCypherQuery`, `DefineOntologyNodes`. Each appears under a
server prefix that depends on how the connection was added, so match on the tool name, not on a
fixed prefix. MCP tools may be deferred: search for them by name before deciding they are
missing.

| What you find | Meaning | Go to |
|---|---|---|
| No Atlas tools at all | No address entered, not connected, or not signed in | Step 2 |
| Read tools only (`ListDomains`, `ExecuteCypherQuery`, `Get*`, `List*`) and no `CreateDomain` or `Define*` | Signed in without the administrator role | "Roles" below |
| Read and write tools | Fully connected | Step 5 to verify |

The user can run `/mcp` inside Claude Code to see the Timebase Atlas entry and its state. This
plugin's own connection is listed there as `plugin:timebase-atlas:Timebase Atlas`, and its tools
carry the prefix `mcp__plugin_timebase-atlas_Timebase_Atlas__`.

**More than one Atlas connection.** A user may already have Atlas servers they added themselves,
perhaps for another site. Then the same tool name exists under several prefixes, and each prefix
is a different Atlas. Before you report anything or call a tool, say which connections you see
and ask which Atlas the user means. Never mix tools from two connections in one task. A
connection that shows read tools only may be a component token, which can never write; that says
nothing about the plugin's own connection.

## Step 2: which route

Ask which Atlas version the site runs if you do not know. Do not guess.

| Site | Route |
|---|---|
| Atlas and Pulse 2.0.2 or later | The bundled connection, Step 3 |
| Older, or the Pulse administrator will not create the shared client | The manual connection, Step 4 |

Both routes need the same two things on the user's machine:

1. **Two addresses reachable, not one.** Claude Code calls Atlas, then follows Atlas's metadata
   to Pulse for the sign-in. The Atlas address and Pulse's public address (`Auth:PublicAddress`
   in Pulse's settings) must both resolve from this workstation.
2. **Both certificates trusted.** See "TLS" below.

## Step 3: the bundled connection (2.0.2 or later)

**Once per site, by a Pulse administrator.** In Pulse, under Clients, create a client with
exactly these values. The id must be `Claude`: the plugin cannot be told another one. Details are
in [references/pulse-client.md](references/pulse-client.md).

| Field | Value |
|---|---|
| Client id | `Claude` |
| User access only | On |
| Grant types | `authorization_code`, `refresh_token` |
| Scopes | `openid`, `profile`, `offline_access` |
| Redirect URIs | `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback` |
| Audiences | `Atlas` |

**Each user:**

1. Enter the Atlas address when the plugin asks for it at install, or later under `/plugin`,
   in this plugin's configuration: `https://<atlas-host>:4552/mcp`.
2. Start a new Claude Code session, run `/mcp`, select the Timebase Atlas entry and choose
   **Authenticate**. A browser opens on the Pulse sign-in page.
3. Sign in with their own Pulse account. Pulse returns the browser to `localhost:8765` and
   Claude Code completes the exchange.

Port `8765` is fixed for the bundled connection. If another program holds it on this machine,
stop that program or use the manual route with a different port.

The session renews itself silently. After seven days without use, the user signs in again.

## Step 4: the manual connection (older sites)

The user needs a Pulse client of their own, registered by a Pulse administrator: same grant
types, scopes and audience as above, redirect URI `http://localhost:8765/callback`, and
**User access only off**. Then they run this in their own terminal, with their values.
`--client-secret` takes no value: Claude Code prompts for the secret and keeps it in its
credential store, not in a file.

```bash
claude mcp add -s user --transport http \
  --client-id "<client id from Pulse>" --client-secret --callback-port 8765 \
  Timebase-Atlas https://<atlas-host>:4552/mcp
```

- `-s user` is Claude Code's configuration scope, not an OAuth scope.
- The name can hold only letters, numbers, hyphens and underscores, so it is `Timebase-Atlas`
  and not `Timebase Atlas`.
- The callback port must equal the port in the client's redirect URI.
- Do not add an `Authorization` header to the entry. A static header switches the browser
  sign-in off.
- A connection the user added this way takes precedence over the bundled one for the same
  address, so both can exist.

Then a new session, `/mcp`, **Authenticate**, as in Step 3.

## Step 5: verify

Call `ListDomains`. A list of domains, or an empty list on a fresh install, proves the
connection, the token and the read tools. Then report which role the session has:

- `CreateDomain`, `DefineOntologyNodes` and `CompileDomain` are available: administrator.
- They are not: read only.

## Is this Atlas 2.0.2 or later?

Two signs, either is enough:

- The session carries server instructions from Atlas that begin "Timebase Atlas:".
- A read-only session has `GetWorldStatus`.

Below 2.0.2 the plugin's skills and agents still work, with these differences. Tell the user
plainly which apply:

- The bundled connection cannot sign in. Use the manual route.
- Atlas does not ask for confirmation on its own. Do not let Claude Code auto-approve the
  `Delete*`, `Remove*` and `Unload*` tools.
- `GetWorldStatus`, `GetDomainImports` and `GetLibraryImports` are administrator tools.
- The shipped Docker Compose file publishes only `4551`. HTTPS on `4552` must be published
  by hand.

## Roles: read versus administrator

What a caller can do depends on who signed in, not on the client.

| Caller | Tools |
|---|---|
| Any signed-in Pulse user | 40 read tools: list and get ontology, libraries and instance maps, `ExecuteCypherQuery`, `GetWorldStatus`, the skill and agent tools |
| A signed-in user who holds the Pulse Administrator role | All 92 tools: the reads plus every create, define, update, remove, import, compile, unload and delete tool |

- The write tools are filtered per caller: a non-administrator does not see them at all. "There
  is no tool to create a domain" means the session is read only.
- `GetLogs` is listed for everyone but answers only an administrator.
- A read-only user can query a domain somebody else compiled but cannot compile one.
- Granting write access means making that person a Pulse administrator, which carries
  everything else that role carries. That is the site's decision, not something to work around.
- Every signed-in caller can read the whole model.

## Confirmation of deletes

From 2.0.2, Atlas marks every `Delete*`, `Remove*` and `Unload*` tool so that Claude Code asks
the user before each call, even when the tool is allowed by a permission rule. This is intended
and cannot be switched off from the plugin. When Claude Code runs with nobody to answer (a
headless or scheduled run), those calls are denied: say so, and do not look for a way round it.

## TLS

Atlas and Pulse usually serve HTTPS from a certificate issued by Pulse's own private root CA.
Claude Code trusts the operating system's certificate store, so the fix for a certificate error
is to install the Pulse root CA into this workstation's trusted root store, not to turn
verification off. The CA is downloadable from Pulse's Certificates page.

- The native Claude Code installer reads the OS store. An npm-installed Claude Code needs
  Node.js 22.15 or later to do so.
- Both the Atlas address and Pulse's public address must be covered by a trusted certificate.
- Never suggest disabling certificate verification, and never suggest plain HTTP on `4551` for
  a connection that carries a token.

## Troubleshooting

Match the symptom in [references/troubleshooting.md](references/troubleshooting.md). The most
common causes, in order: the `Claude` client is missing or not set to User access only (sign-in
fails), the client lacks the `Atlas` audience (401 with a token that looks valid), the redirect
URI does not match exactly, and the account is not a Pulse administrator (read tools only).
