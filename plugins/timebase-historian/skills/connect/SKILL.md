---
name: connect
description: Connect Claude Code to a Timebase Historian MCP server, or fix a connection that is not working. Use when the user wants to add, set up or sign in to the Historian from Claude Code, when no Historian tools (GetAllDatasets, GetTags, GetDataForMultipleTags) are available in the session, or when a Historian sign-in fails (401, redirect URI error, callback port in use, certificate or TLS error, asked to sign in again, GetLogs refused).
---

# Connect Claude Code to the Timebase Historian

This plugin bundles the Historian connection. The user enters their Historian address once,
signs in to Pulse in the browser, and has the Historian tools. No client secret is involved.
That needs **Historian and Pulse 2.0.2 or later** and one setup step by the site's Pulse
administrator.

The Historian publishes its MCP server at `https://<historian-host>:4512/mcp` (Streamable HTTP).
It is secured by Pulse, the Timebase identity service. Everyone who signs in can read; only a
Pulse administrator can create or change anything.

## Rules for this skill

- **Never ask for, echo or store a client secret, token or password.** The bundled connection
  uses none.
- Do not invent host names, client ids or ports. Ask for the Historian address and use what the
  user gives you.
- A new or changed MCP server is picked up by a new Claude Code session. Tell the user to start
  one.

## Step 1: check what is already there

Look at the tools available in this session. Historian tools are `GetAllDatasets`,
`GetDatasetByName`, `GetTags` and `GetDataForMultipleTags`. Each appears under a server prefix,
so match on the tool name. MCP tools may be deferred: search for them by name before deciding
they are missing.

| What you find | Meaning | Go to |
|---|---|---|
| No Historian tools | No address entered, not connected, or not signed in | Step 2 |
| The four tools, and no `CreateDataset` | Connected, signed in without the administrator role | Step 4 to verify |
| The four tools and `CreateDataset`, `AddTagsToDataset`, `WriteDataToTag` | Connected as an administrator | Step 4 to verify |

The user can run `/mcp` inside Claude Code to see the entry and its state. This plugin's own
connection is listed there as `plugin:timebase-historian:Timebase Historian`.

**More than one Historian connection.** A user may already have Historian servers they added
themselves. Then the same tool name exists under several prefixes, and each prefix may be a
different Historian. Say which connections you see and ask which one the user means before you
call anything. Never mix tools from two connections in one answer.

## Step 2: what the site needs

Ask which Historian version the site runs if you do not know. Do not guess.

**Once per site, by a Pulse administrator.** In Pulse, under Clients, a client with exactly
these values. The id must be `Claude`: the plugin cannot be told another one.

| Field | Value |
|---|---|
| Client id | `Claude` |
| User access only | On |
| Grant types | `authorization_code`, `refresh_token` |
| Scopes | `openid`, `profile`, `offline_access` |
| Redirect URIs | `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback` |
| Audiences | `Historian` |

If the site already has a `Claude` client for the Timebase Atlas plugin, the administrator adds
`Historian` to its Audiences. One client serves both plugins. The audience value is the
Historian's own client id in Pulse, `Historian` unless the site changed it.

**On the user's machine:**

1. **Two addresses reachable, not one.** Claude Code calls the Historian, then follows the
   Historian's discovery document to Pulse for the sign-in. Both the Historian address and
   Pulse's public address must resolve from this workstation.
2. **Both certificates trusted.** See "TLS" below.

## Step 3: connect and sign in

1. Enter the Historian address when the plugin asks for it at install, or later under
   `/plugin`, in this plugin's configuration: `https://<historian-host>:4512/mcp`.
2. Start a new Claude Code session, run `/mcp`, select the Timebase Historian entry and choose
   **Authenticate**. A browser opens on the Pulse sign-in page.
3. Sign in with their own Pulse account.

Port `8765` is fixed. If another program holds it on this machine, stop that program. The
Atlas plugin uses the same port, so sign in to one, then the other, not both at once.

The session renews itself silently. After seven days without use, the user signs in again.

## Step 4: verify

Call `GetAllDatasets`. A list of datasets, or "No datasets exist in the historian" on an empty
one, proves the connection and the token.

## Roles: read versus administrator

What a caller can do depends on who signed in, not on the client.

| Caller | Tools |
|---|---|
| Any signed-in Pulse user | 10 read tools: the four data tools, the skill and agent tools, and `GetLogs` |
| A signed-in user who holds the Pulse Administrator role | All 16: the reads plus `CreateDataset`, `UpdateDataset`, `AddTagsToDataset`, `UpdateTagInDataset`, `WriteDataToTag` and `WriteDataToMultipleTags` |

- The write tools are filtered per caller: a non-administrator does not see them at all, and a
  call by name is refused. "There is no tool to create a dataset" means the session is read
  only.
- **`GetLogs` is listed for everyone but answers administrators only.** For anyone else it
  says it requires the `pulse:administrator` role. That is expected, not a broken connection.
- Granting write access means making that person a Pulse administrator, which carries
  everything else that role carries. That is the site's decision, not something to work
  around.
- There is no tool to delete a dataset, a tag or a value. That is done in the Historian's own
  interface.
- Every signed-in user can read every dataset.

After signing in, report which role the session has: say whether `CreateDataset` is among the
tools.

## Before 2.0.2

An older Historian does not tell Claude Code where to sign in, so the bundled connection stays
at "needs authentication" and cannot complete. There is no workaround in the plugin. The site
needs Historian and Pulse 2.0.2 or later.

## TLS

The Historian and Pulse usually serve HTTPS from a certificate issued by Pulse's own private
root CA. Claude Code trusts the operating system's certificate store, so the fix for a
certificate error is to install the Pulse root CA into this workstation's trusted root store.
The CA is downloadable from Pulse's Certificates page.

- The native Claude Code installer reads the OS store. An npm-installed Claude Code needs
  Node.js 22.15 or later to do so.
- Never suggest disabling certificate verification, and never suggest plain HTTP on `4511` for
  a connection that carries a token.

## Troubleshooting

Match the symptom in [references/troubleshooting.md](references/troubleshooting.md). The most
common causes, in order: the `Claude` client's Audiences do not include `Historian` (401 with a
token that looks valid), the client is missing or not set to User access only, and the redirect
URI does not match exactly.
