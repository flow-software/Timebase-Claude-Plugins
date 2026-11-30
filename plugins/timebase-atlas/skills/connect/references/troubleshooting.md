# Atlas connection troubleshooting

| Symptom | Cause | What to do |
|---|---|---|
| Claude Code connects but lists no tools, or reports `401` | No bearer token was sent, or the token was rejected | Complete the sign-in (`/mcp`, select the entry, **Authenticate**). If it still fails, check the Pulse client's Audiences contain `Atlas`. A missing audience is the most common cause, and it applies to a signed-in user's token too |
| Sign-in fails before a browser opens, with a JSON parsing error mentioning an unexpected `<` | Claude Code asked Pulse for its OAuth discovery document at a standard `/.well-known` address and received Pulse's web page instead. Pulse builds up to 2.0 answer unknown root paths with the interface page | Point Claude Code straight at Pulse's discovery document: add `"authServerMetadataUrl": "https://<pulse-host>:4542/auth/.well-known/openid-configuration"` inside the entry's `oauth` object in the Claude Code configuration, then start a new session |
| Sign-in fails saying the callback port is already in use | Another program listens on the port | Find it (`netstat -ano` on Windows, `lsof -i :<port>` elsewhere) and stop it. The bundled connection is fixed on `8765`; to use another port, add the connection by hand with a client of your own and change the port in its redirect URI and in the Claude Code entry both |
| Pulse shows an invalid redirect URI error in the browser | The registered redirect URI differs from what Claude Code sent | On the `Claude` client register both `http://localhost:8765/callback` and `http://127.0.0.1:8765/callback`, exactly, with no trailing slash. On a client of your own, the port must be the one given to Claude Code |
| Signed in, but only read tools appear (40 tools, or 37 before Atlas 2.0.2; no `CreateDomain` or `Define*`) | The account does not hold the Administrator role in Pulse | The role comes from the user, not the client. Sign in with an administrator account or ask the Pulse administrator for the role |
| Works for about an hour, then every call fails until the user signs in again | The Pulse client lacks `offline_access` in its Scopes or `refresh_token` in its Grant Types, so the session cannot renew | Add both to the client in Pulse and sign in again |
| Asked to sign in again after about a week away | The refresh token expired. From 2.0.2 a refresh token not used within the client's Refresh Token Expiry (seven days by default) is refused | Sign in again. This is expected |
| The bundled connection never signs in: the browser shows a Pulse error, or Claude Code reports the token request was refused | The site has no client named `Claude`, it is not set to User access only, it is disabled, or Pulse is older than 2.0.2 | A Pulse administrator creates or fixes the `Claude` client (see pulse-client.md). On an older site use the manual connection |
| A `Delete*`, `Remove*` or `Unload*` call is denied with "requires permission" although the tool is allowed | From 2.0.2 Atlas marks these tools so Claude Code always asks a person. A headless or scheduled run has nobody to answer, so the call is denied | Run it in an interactive session and approve the prompt. There is no setting that removes it |
| Certificate or TLS error | The Atlas or Pulse certificate is issued by Pulse's private root CA, which this machine does not trust, or the certificate does not cover the name used | Install the Pulse root CA (from Pulse's Certificates page) in the workstation's trusted root store. Check the address used matches a name on the certificate. An npm-installed Claude Code needs Node.js 22.15 or later to read the OS store |
| The browser sign-in page does not load | Pulse's public address does not resolve from this machine | The sign-in goes to Pulse's public address, not to Atlas. That name must resolve from the workstation and be covered by its certificate. This is a site configuration fix for the Pulse administrator |
| A parsing failure, or "response was not valid MCP" | The URL is slightly wrong. Atlas answers an unknown address with its web page rather than a `404` | The address must end in `/mcp`, with no trailing slash and no extra path |
| The connection cannot be negotiated at all | Wrong transport | Use `--transport http` (Streamable HTTP) with `/mcp`. `/mcp/sse` is for older clients only |
| Nothing reaches the endpoint | Port `4552` is blocked or not published from the container | Confirm the port is reachable from this machine. Before 2.0.2 the shipped Compose file publishes `4551` only |
| A tool returns `[tool '...' failed]` | The tool ran and the request failed, for example a domain name that does not exist | Read the rest of the message; Atlas returns failures as readable text. Check names with `ListDomains` or `ListLibraries` |
| `ExecuteCypherQuery` says the domain is not compiled | Queries only run against a compiled domain | An administrator session runs `CompileDomain`; otherwise ask an administrator, or compile in the Atlas web interface |
| A type just added is missing, or data looks out of date | The call ran against the repository's checked-out branch and the change is on another branch | Pass the `branch` argument naming the working branch on every call |
| `GetLogs` answers `requires the pulse:administrator role` | The tool is listed for everyone but answers administrators only | Sign in as an administrator |

Atlas writes a startup log line reading `MCP endpoint mapped at /mcp`. If an administrator cannot
find that line in the Atlas logs, Atlas did not finish starting and the problem is not MCP.

## What MCP does not do

- It reaches no files and runs no commands on the Atlas host. The tools the built-in Atlas
  assistant has for that are not exposed over MCP.
- It cannot list, create or merge branches. Branches are managed in the Atlas web interface or
  API.
- It cannot give a component token write access.
